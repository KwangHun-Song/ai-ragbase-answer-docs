# AI 파이프라인 진행 상황 실시간 표시 — 개발 프로세스

## 전제 조건

- `ui-ux-improvements` 피처 완료 후 구현 (ask.py의 `_split_into_paragraphs` 제거 예정)
- `settings-tab` 피처 완료 후 구현 권장 (generator.py에 `get_llm_model()` 이미 적용된 상태로 작업)
- **구현 전 필수**: LiteLLM 프록시 `stream=True` 지원 검증

```bash
# LiteLLM 프록시 streaming 지원 검증
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
import asyncio, openai, os
async def test():
    client = openai.AsyncOpenAI(
        api_key=os.environ['OPENAI_API_KEY'],
        base_url=os.environ['OPENAI_BASE_URL'],
    )
    stream = await client.chat.completions.create(
        model='gpt-5-mini',
        messages=[{'role':'user','content':'hello'}],
        stream=True,
        extra_body={'drop_params': True},
    )
    async for chunk in stream:
        print(chunk.choices[0].delta.content, end='', flush=True)
asyncio.run(test())
"
```

> 출력이 토큰 단위로 순차 출력되면 지원됨. 오류 또는 전체 응답이 한 번에 오면 폴백 설계 필요.

---

## 구현 순서

### Step 1. `backend/app/rag/agents/generator.py` — generate_stream() 추가

```
1. generate_stream() async generator 함수 추가 (stream=True)
2. extract_sources() 함수 분리 (chunks 기반, LLM 호출 없음)
3. 기존 generate() 유지 (테스트 호환성)
```

설계 상세는 design.md "generator.py" 섹션 참조.

**검증**:
```bash
# generate_stream() 단독 테스트
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
import asyncio
from app.rag.agents.generator import generate_stream
async def test():
    async for token in generate_stream('테스트', [], []):
        print(token, end='', flush=True)
asyncio.run(test())
"
```

---

### Step 2. `backend/app/rag/pipeline.py` — run_pipeline_streaming() 추가

```
1. run_pipeline_streaming() async generator 추가
2. Analyzer → status yield → Retriever → status yield → Generator 스트리밍 → Verifier 루프
3. retry 시 status("retry") yield 후 generate_stream() 재실행
4. 기존 run_pipeline() 유지
```

설계 상세는 design.md "pipeline.py" 섹션 참조.

---

### Step 3. `backend/app/api/ask.py` — 스트리밍 제너레이터로 교체

```
1. run_pipeline_streaming() 사용으로 교체
2. _split_into_chunks() 완전 제거
3. _split_into_paragraphs() 제거 (ui-ux-improvements에서 추가된 것)
4. status 이벤트 SSE 전송 추가
```

설계 상세는 design.md "ask.py" 섹션 참조.

**검증**:
```bash
# SSE 스트림 확인
curl -X POST http://localhost:8000/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"테스트"}' \
  --no-buffer | head -50
# event: status, event: token 순서로 출력되는지 확인
```

---

### Step 4. `frontend/src/lib/api.ts` — onStatus 콜백 추가

```
1. PipelineStatus 인터페이스 추가
2. AskCallbacks에 onStatus 추가
3. SSE 파싱 switch에 "status" 케이스 추가
```

설계 상세는 design.md "api.ts" 섹션 참조.

---

### Step 5. `frontend/src/components/PipelineProgress.tsx` (신규)

진행 단계 표시 컴포넌트:

```
1. props: completedStages, currentStage, stageStrategy
2. STAGE_ORDER: ["analyzing", "retrieving", "generating", "verifying"]
3. 각 단계별 상태 렌더링: 완료(체크+초록) / 진행중(스피너+파랑) / 대기(회색) / retry(주황)
```

설계 상세는 design.md "PipelineProgress.tsx" 섹션 참조.

---

### Step 6. `frontend/src/app/page.tsx` — 상태 관리 추가

```
1. currentStage, completedStages, stageStrategy 상태 추가
2. onStatus 콜백 구현:
   - "retry": setAnswer("") + setCompletedStages(new Set()) + setCurrentStage("generating")
   - 그 외: STAGE_ORDER.indexOf() 기반 completedStages 갱신
3. onDone: setCompletedStages(new Set(STAGE_ORDER))
4. PipelineProgress 컴포넌트 렌더링 (isLoading 중)
5. Verifier 대기 중 답변 영역 opacity: 0.5 + "검증 중" 배너 (currentStage === "verifying")
```

설계 상세는 design.md "page.tsx" 섹션 참조.

---

### Step 7. 통합 테스트

```
1. 브라우저에서 질문 전송 → 진행 단계 표시 확인
2. 각 단계 완료 시 체크마크 표시 확인
3. Generator 스트리밍 중 토큰이 실시간으로 표시되는지 확인
4. Verifier 대기 중 답변 영역 흐리게 표시 확인
5. retry 시 답변 초기화 후 재생성 확인 (Verifier 강제 실패 케이스)
```

---

### Step 8. 버전 업데이트 및 배포

```bash
# backend/app/version.py MAJOR 버전 올리기 (파이프라인 구조 변경)
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/pipeline.py ai-ragbase-answer-backend-1:/app/app/rag/pipeline.py
MSYS_NO_PATHCONV=1 docker cp backend/app/rag/agents/generator.py ai-ragbase-answer-backend-1:/app/app/rag/agents/generator.py
MSYS_NO_PATHCONV=1 docker cp backend/app/api/ask.py ai-ragbase-answer-backend-1:/app/app/api/ask.py
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
```

---

## 폴백 계획 (LiteLLM stream=True 미지원 시)

`stream=True` 검증 실패 시 아래 방식으로 graceful degradation:

```python
# generator.py
async def generate_stream(...) -> AsyncGenerator[str, None]:
    try:
        # stream=True 시도
        stream = await client.chat.completions.create(..., stream=True, ...)
        async for chunk in stream:
            if content := chunk.choices[0].delta.content:
                yield content
    except Exception:
        # 폴백: _split_into_paragraphs로 시뮬레이션
        answer = await generate(...)  # 기존 generate() 호출
        for i, para in enumerate(_split_into_paragraphs(answer)):
            yield para if i == 0 else "\n\n" + para
```

---

## 완료 조건

- [ ] LiteLLM 프록시 `stream=True` 지원 검증 완료
- [ ] 진행 단계(분석/검색/생성/검증)가 순서대로 표시됨
- [ ] Generator 답변이 토큰 단위로 실시간 표시됨
- [ ] Verifier 대기 중 "검증 중" 시각적 피드백 표시
- [ ] retry 시 이전 답변 초기화 후 재생성
- [ ] `_split_into_chunks` / `_split_into_paragraphs` 완전 제거
- [ ] 기존 테스트 (`run_pipeline()` 경로) 통과
