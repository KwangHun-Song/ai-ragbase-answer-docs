# AI 파이프라인 진행 상황 실시간 표시 — 설계 문서

## 아키텍처

### 변경 전후 비교

```
[현재]
POST /api/ask
  → run_pipeline() 전체 블로킹 (30~90초)
  → 완료 후 _split_into_chunks()로 가짜 스트리밍
  → token 이벤트 (마크다운 구조 파괴됨)

[변경 후]
POST /api/ask
  → [status] analyzing
  → analyzer_node() (~1~3초)
  → [status] retrieving + strategy
  → retriever_node() (~2~5초)
  → [status] generating
  → generator LLM(stream=True) → [token] 즉시 전송 (마크다운 보존)
  → [status] verifying
  → verifier_node() (~20~50초)
  → [sources] [done]
```

---

## 백엔드 설계

### SSE 이벤트 스키마 확장

기존 이벤트(`token`, `sources`, `done`, `error`) 외에 `status` 이벤트 추가:

```python
# status 이벤트 데이터 구조
{
  "stage": "analyzing" | "retrieving" | "generating" | "verifying" | "retry",
  "message": str,          # 사용자에게 표시할 한국어 메시지
  "strategy": str | None,  # retrieving 단계에서만: "simple" | "hybrid" | "graph" | "multi_step"
}
```

### generator.py — stream=True 스트리밍 지원

Generator를 두 가지 모드로 운용한다:
- `generate()`: 기존 인터페이스 유지 (테스트 호환성)
- `generate_stream()`: 토큰을 AsyncGenerator로 yield하는 신규 인터페이스

```python
async def generate_stream(
    question: str,
    chunks: list[SearchResult],
    graph_contexts: list[GraphContext],
    feedback: str | None = None,
) -> AsyncGenerator[str, None]:
    """Generator LLM 호출 (stream=True) — 토큰을 생성 즉시 yield."""
    client = _get_client()
    messages = _build_messages(question, chunks, graph_contexts, feedback)

    stream = await client.chat.completions.create(
        model=_MODEL,
        messages=messages,
        stream=True,
        extra_body={"drop_params": True},
    )

    async for chunk in stream:
        content = chunk.choices[0].delta.content
        if content:
            yield content
```

sources(출처)는 스트리밍 완료 후 별도로 생성한다:

```python
async def extract_sources(
    question: str,
    answer: str,
    chunks: list[SearchResult],
    graph_contexts: list[GraphContext],
) -> list[dict]:
    """스트리밍 완료 후 출처 목록을 추출한다.

    구현: LLM 호출 없이 chunks에서 직접 추출한다 (기존 generate() 내부 로직과 동일).
    chunks의 metadata(page_id, title, url 등)를 정제하여 반환.
    별도 LLM 호출이 없으므로 추가 latency/비용 없음.
    """
    ...
```

### pipeline.py — run_pipeline_streaming() 추가

```python
from typing import AsyncGenerator

async def run_pipeline_streaming(
    question: str,
    space_key: str | None = None,
) -> AsyncGenerator[dict, None]:
    """
    파이프라인을 단계별로 실행하며 이벤트를 yield한다.

    yield 타입:
      {"type": "status", "stage": str, "message": str, "strategy": str | None}
      {"type": "token",  "content": str}
      {"type": "result", "sources": list, "search_strategy": str, "verification_passed": bool}
    """
    state: PipelineState = {
        "question": question,
        "space_key": space_key,
        "retry_count": 0,
    }

    # Analyzer
    yield {"type": "status", "stage": "analyzing",
           "message": "질문 유형을 분석하고 있습니다...", "strategy": None}
    state.update(await analyzer_node(state))

    # Retriever
    yield {"type": "status", "stage": "retrieving",
           "message": "관련 문서를 검색하고 있습니다...",
           "strategy": state.get("search_strategy")}
    state.update(await retriever_node(state))

    # Generator + Verifier 루프 (최대 _MAX_RETRIES + 1회)
    for attempt in range(_MAX_RETRIES + 1):
        if attempt > 0:
            yield {"type": "status", "stage": "retry",
                   "message": "답변을 개선하고 있습니다...", "strategy": None}
        else:
            yield {"type": "status", "stage": "generating",
                   "message": "답변을 생성하고 있습니다...", "strategy": None}

        # Generator 실시간 스트리밍
        feedback = state.get("validation_feedback") if attempt > 0 else None
        full_answer = ""
        async for token in generate_stream(
            question=state["question"],
            chunks=state.get("retrieved_chunks", []),
            graph_contexts=state.get("graph_context", []),
            feedback=feedback,
        ):
            full_answer += token
            yield {"type": "token", "content": token}

        # Verifier
        yield {"type": "status", "stage": "verifying",
               "message": "답변의 정확성을 검증하고 있습니다...", "strategy": None}
        state["answer"] = full_answer

        # sources 추출 (스트리밍 완료 후)
        sources = await extract_sources(
            question=state["question"],
            answer=full_answer,
            chunks=state.get("retrieved_chunks", []),
            graph_contexts=state.get("graph_context", []),
        )
        state["sources"] = sources

        valid, feedback = await verify(
            question=state["question"],
            answer=full_answer,
            sources=sources,
            chunks=state.get("retrieved_chunks", []),
        )
        state["verification_passed"] = valid
        state["validation_feedback"] = feedback
        state["retry_count"] = attempt + (0 if valid else 1)

        if valid:
            break

    yield {
        "type": "result",
        "sources": state.get("sources", []),
        "search_strategy": state.get("search_strategy", ""),
        "verification_passed": state.get("verification_passed", True),
    }
```

### ask.py — 스트리밍 제너레이터 사용, _split_into_chunks 제거

```python
@router.post("/api/ask")
async def ask(request: AskRequest):
    async def event_generator():
        try:
            from app.rag.pipeline import run_pipeline_streaming

            start = time.monotonic()
            sources = []
            answer_buf = []

            async for event in run_pipeline_streaming(request.question, request.space_key):

                if event["type"] == "status":
                    yield {
                        "event": "status",
                        "data": json.dumps({
                            "stage": event["stage"],
                            "message": event["message"],
                            "strategy": event.get("strategy"),
                        }, ensure_ascii=False),
                    }

                elif event["type"] == "token":
                    answer_buf.append(event["content"])
                    yield {
                        "event": "token",
                        "data": json.dumps({"content": event["content"]}),
                    }

                elif event["type"] == "result":
                    sources = event["sources"]
                    yield {
                        "event": "sources",
                        "data": json.dumps({
                            "sources": sources,
                            "search_strategy": event["search_strategy"],
                            "verification_passed": event["verification_passed"],
                        }),
                    }

            yield {"event": "done", "data": json.dumps({})}

            elapsed_ms = int((time.monotonic() - start) * 1000)
            await _log_question(request.question, "".join(answer_buf), sources, elapsed_ms)

        except Exception:
            logger.exception("Error in ask pipeline")
            yield {
                "event": "error",
                "data": json.dumps(
                    {"error": "답변을 생성하는 데 실패했습니다. 잠시 후 다시 시도해 주세요."},
                    ensure_ascii=False,
                ),
            }

    return EventSourceResponse(event_generator())
```

`_split_into_chunks()` 함수는 완전히 제거한다.

---

## 프론트엔드 설계

### api.ts — onStatus 콜백 추가, 토큰 조합 단순화

```typescript
export interface PipelineStatus {
  stage: "analyzing" | "retrieving" | "generating" | "verifying" | "retry";
  message: string;
  strategy?: string;
}

export interface AskCallbacks {
  onToken: (token: string) => void;
  onSources: (sources: Source[]) => void;
  onStatus: (status: PipelineStatus) => void;  // 신규
  onDone: () => void;
  onError: (error: string) => void;
}

// event 파싱 switch에 추가
case "status":
  callbacks.onStatus({
    stage: parsed.stage,
    message: parsed.message,
    strategy: parsed.strategy,
  });
  break;
```

**page.tsx 토큰 조합**: 실제 스트리밍으로 전환 후 `_split_into_chunks` 제거되므로
토큰을 그대로 이어붙인다:
```typescript
// 변경 전: 공백 삽입 (마크다운 파괴)
onToken: (token) => setAnswer((prev) => prev + (prev ? " " : "") + token)

// 변경 후: 그대로 이어붙임 (마크다운 보존)
onToken: (token) => setAnswer((prev) => prev + token)
```

### PipelineProgress.tsx — 진행 단계 표시 컴포넌트

```
┌─────────────────────────────────────────┐
│ ✓ 질문 분석 완료                         │  (초록, 완료)
│ ✓ 문서 검색 완료 — hybrid 전략           │  (초록, 완료)
│ ◌ 답변 생성 중...                        │  (파랑 스피너, 진행 중)
│   답변 검증                              │  (회색, 대기)
└─────────────────────────────────────────┘
```

상태별 렌더링:
- **완료**: 체크 아이콘 + 초록 텍스트 + strategy(있으면) 표시
- **진행 중**: 스피너 애니메이션 + 파란 텍스트 + message 표시
- **대기**: 회색 점 + 회색 텍스트
- **retry**: 주황 화살표 + "답변 개선 중"

### page.tsx — 상태 관리

```typescript
const STAGE_ORDER = ["analyzing", "retrieving", "generating", "verifying"] as const;

const [currentStage, setCurrentStage] = useState<string | null>(null);
const [completedStages, setCompletedStages] = useState<Set<string>>(new Set());
const [stageStrategy, setStageStrategy] = useState<string | undefined>();

// handleSubmit 초기화
setCurrentStage(null);
setCompletedStages(new Set());

// onStatus 콜백
onStatus: (status) => {
  setStageStrategy(status.strategy);

  if (status.stage === "retry") {
    // retry: 답변 초기화 + 완료 상태 리셋 후 generating 단계로
    setAnswer("");
    setCompletedStages(new Set());
    setCurrentStage("generating");
  } else {
    setCurrentStage(status.stage);
    // 이전 단계들을 completed로 마킹
    const idx = STAGE_ORDER.indexOf(status.stage as any);
    setCompletedStages(new Set(STAGE_ORDER.slice(0, idx)));
  }
},
onDone: () => {
  setIsLoading(false);
  setCurrentStage(null);
  setCompletedStages(new Set(STAGE_ORDER));  // 전체 완료 표시
},

// Verifier 대기 중 시각적 피드백
const isVerifying = currentStage === "verifying";
// 답변 영역 렌더링 시:
//   className={`... ${isVerifying ? "opacity-50" : ""}`}
//   {isVerifying && <p className="text-sm text-yellow-600">검증 중 — 답변이 변경될 수 있습니다</p>}
```

---

## 디렉토리 구조 변경

```
frontend/src/
  components/
    PipelineProgress.tsx     # 신규
  lib/
    api.ts                   # 수정: onStatus 콜백 추가
  app/
    page.tsx                 # 수정: PipelineProgress 렌더링, 토큰 조합 수정

backend/app/
  rag/
    pipeline.py              # 수정: run_pipeline_streaming() 추가
    agents/
      generator.py           # 수정: generate_stream() 추가, extract_sources() 분리
  api/
    ask.py                   # 수정: 스트리밍 제너레이터 사용, _split_into_chunks 제거
```

---

## 알려진 제한사항

| 항목 | 내용 |
|------|------|
| Verifier 대기 시간 | Generator 스트리밍 완료 후 Verifier가 ~20~50초 실행됨. 이 시간 동안 답변 영역에 `opacity: 0.5` + "검증 중 — 답변이 변경될 수 있습니다" 배너를 표시하여 사용자 혼란 방지 |
| retry 시 답변 교체 | `onStatus`에서 `stage === "retry"` 수신 시 `setAnswer("")` + `setCompletedStages(new Set())` 처리 (위 코드에 반영됨) |
| sources 지연 | sources는 Generator 스트리밍 완료 + Verifier 완료 후에야 전송됨. 답변 표시 후 일정 시간 뒤 출처가 나타남 |
| LiteLLM 프록시 stream 지원 | 구현 전 프록시에 `stream=True` 요청으로 정상 동작 검증 필수. 미지원 시 `stream=False` + `_split_into_paragraphs` 폴백으로 graceful degradation |
| QuestionLog 미기록 위험 | `_log_question()`은 `done` 이벤트 전송 후 호출됨. 클라이언트가 중간에 연결을 끊으면 (브라우저 닫기 등) 해당 Q&A가 DB에 저장되지 않을 수 있음 |
