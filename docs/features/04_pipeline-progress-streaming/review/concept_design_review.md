# AI 파이프라인 진행 상황 실시간 표시 — 컨셉/설계 리뷰

---

## 총평

문제 정의(블로킹 응답, 마크다운 파괴)가 명확하고, `run_pipeline_streaming()` async generator 패턴으로 단계별 이벤트를 yield하는 설계는 SSE 아키텍처에 자연스럽게 맞다. 단, 스트리밍 완료 후 sources를 별도로 처리하는 흐름과 retry 시 프론트엔드 상태 초기화 처리에 설계상 공백이 있다. 가장 큰 위험 요인은 LiteLLM 프록시의 streaming 지원 여부가 미검증된 상태라는 점이다.

---

## 이슈 목록

### [H] 고심도

#### H-1. LiteLLM 프록시 streaming 지원 미검증

**컨셉 문서 알려진 제한사항**: "LiteLLM 프록시가 `stream=True`를 지원하는지 확인 필요."

이 피처의 핵심 기능(Generator 실시간 토큰 스트리밍)은 LiteLLM 프록시가 `stream=True`를 정상 지원해야만 동작한다. 미지원 시 피처 전체가 무력화된다. 현재 `analyzer.py`, `generator.py`, `verifier.py`에서 `temperature` 제거 이력이 있는 것으로 보아 LiteLLM 호환성 이슈가 실제로 발생한 전례가 있다.

**수정 방향**: 구현 전 LiteLLM 프록시에 `stream=True` 요청을 보내 정상 동작을 검증한다. 미지원 시 `stream=False` + `_split_into_paragraphs` 폴백으로 graceful degradation을 설계에 포함해야 한다.

---

#### H-2. `extract_sources()` 분리 후 구현 방식 미명시

**설계 문서 79~85번 줄**:

```python
async def extract_sources(
    question: str,
    answer: str,
    chunks: list[SearchResult],
    graph_contexts: list[GraphContext],
) -> list[dict]:
    """스트리밍 완료 후 출처 목록을 추출한다."""
    # 기존 generate()의 sources 추출 로직 분리
    ...
```

현재 `generate()`가 sources를 어떻게 생성하는지(LLM 호출로 추출하는지, chunks에서 직접 추출하는지)가 설계에서 명시되지 않았다. 만약 별도 LLM 호출로 sources를 추출한다면, `run_pipeline_streaming()` 루프에서 retry마다 추가 LLM 호출이 발생한다 (stream 1회 + sources 추출 1회 = 2배). latency와 비용 영향이 크다.

**수정 방향**: `extract_sources()` 구현 방식(LLM 호출 vs chunks 기반 추출)을 설계에 명시한다. LLM 호출이라면 이를 design.md의 비용/latency 추정에 반영해야 한다.

---

### [M] 중간

#### M-1. retry 시 프론트엔드 답변 초기화 처리 미명시

**설계 문서 알려진 제한사항**: "retry 시 답변 교체 — 검증 실패 후 재생성 시 기존 스트리밍된 답변을 지우고 새 답변을 스트리밍. `setAnswer("")` 처리 필요."

`setAnswer("")` 처리가 필요하다고만 언급되고 어디서 처리할지 명시되지 않았다. `onStatus` 콜백에서 `stage === "retry"` 수신 시 page.tsx가 `setAnswer("")`를 호출해야 하는데, 설계된 `onStatus` 핸들러 코드(313~325번 줄)에는 이 처리가 없다.

**수정 방향**: `page.tsx`의 `onStatus` 핸들러에 retry 시 answer 초기화 로직을 명시적으로 추가한다:
```typescript
onStatus: (status) => {
  if (status.stage === "retry") {
    setAnswer("");  // 기존 답변 초기화
  }
  ...
}
```

---

#### M-2. Verifier 대기 중 답변 상태 UX 모호성

**설계 문서 알려진 제한사항**: "Verifier 대기 시간 — Generator 스트리밍 완료 후 Verifier가 ~20~50초 실행됨. 이 시간 동안 '답변 검증 중' 상태만 표시되며 이미 스트리밍된 답변이 화면에 보임."

스트리밍 완료된 답변이 화면에 표시된 채로 20~50초간 "검증 중" 스피너가 보이면, 사용자는 답변이 완료됐다고 착각하고 읽기 시작할 수 있다. 검증 실패 후 답변이 교체되면 혼란을 준다.

**수정 방향**: Verifier 실행 중 답변 영역에 시각적 피드백 추가를 설계에 포함한다. 예) 답변 블록을 흐리게(opacity 낮게) 처리하거나 "검증 중 — 답변이 변경될 수 있습니다" 배너 표시.

---

#### M-3. `completedStages` 업데이트 시 "retry" stage edge case

**설계 문서 303~319번 줄**:

```typescript
const STAGE_ORDER = ["analyzing", "retrieving", "generating", "verifying"] as const;

onStatus: (status) => {
  setCurrentStage(status.stage);
  const idx = STAGE_ORDER.indexOf(status.stage as any);
  setCompletedStages(new Set(STAGE_ORDER.slice(0, idx)));
},
```

`status.stage === "retry"` 수신 시 `STAGE_ORDER.indexOf("retry")` = `-1`. `STAGE_ORDER.slice(0, -1)` = `["analyzing", "retrieving", "generating"]`(verifying 제외한 전체)가 완료로 표시된다. 의도와 다를 수 있다.

**수정 방향**: `"retry"` 케이스를 별도로 처리한다:
```typescript
if (status.stage === "retry") {
  setCompletedStages(new Set()); // 완료 상태 초기화
  setCurrentStage("generating");
}
```

---

### [L] 경미

#### L-1. `run_pipeline_streaming()` 내 LangGraph 제거 여부 미명시

현재 `pipeline.py`는 LangGraph를 사용하는 것으로 추정된다. 새 `run_pipeline_streaming()`이 LangGraph를 우회하여 에이전트를 직접 호출하는지, LangGraph를 streaming 모드로 사용하는지 설계에서 명시되지 않았다. 기존 `run_pipeline()`과 `run_pipeline_streaming()`의 동시 유지로 코드 중복이 발생할 수 있다.

**수정 방향**: 기존 `run_pipeline()`을 `run_pipeline_streaming()`으로 통합하거나, 테스트 전용으로 유지할 경우 그 이유를 명시한다.

---

## 잘 된 점

- 기존 `token`, `sources`, `done`, `error` 이벤트 구조를 유지하여 하위 호환성 보장
- `status` 이벤트의 `strategy` 필드로 검색 전략을 UI에 표시하는 아이디어가 실용적
- `PipelineProgress.tsx`의 단계별 상태(완료/진행중/대기/retry) 렌더링 설계가 명확함
- `_split_into_chunks` 제거와 실제 스트리밍 전환의 연관성을 명확히 설명
- `generate()` 기존 인터페이스 유지로 테스트 호환성 확보
