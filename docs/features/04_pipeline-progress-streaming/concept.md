# AI 파이프라인 진행 상황 실시간 표시 — 피처 컨셉

## 개요

현재 `/api/ask` 엔드포인트는 두 가지 문제가 있다.

1. **블로킹 응답**: `run_pipeline()` 전체가 완료된 후에야 SSE 이벤트를 전송한다.
   사용자는 30~90초 동안 스피너만 보며 기다린다.

2. **가짜 스트리밍**: 답변 생성 완료 후 텍스트를 문장 단위로 분할하여 순차 전송하는 방식이다.
   `_split_into_chunks()`가 마크다운 구조(`\n\n`, `---`, 목록)를 파괴하는 부작용이 있다.

이 피처는 파이프라인을 단계별로 실행하며 각 에이전트의 출력을 생성 즉시 스트리밍하고,
사용자에게 AI의 진행 과정을 실시간으로 보여준다.

---

## 핵심 기능

### 1. 단계별 진행 상태 스트리밍

파이프라인 4단계(Analyzer → Retriever → Generator → Verifier)가 시작될 때 `status` 이벤트를 전송한다.

```
[status] stage: analyzing   — Analyzer 시작
[status] stage: retrieving  — Retriever 시작 (검색 전략 포함)
[status] stage: generating  — Generator 시작
  → Generator 실제 토큰 실시간 스트리밍 (stream=True)
[status] stage: verifying   — Verifier 시작
[status] stage: retry       — 검증 실패 시 재생성 (선택적)
[token × N]                 — 최종 답변 토큰
[sources]                   — 출처 목록
[done]                      — 완료
```

### 2. AI 사고 과정 실시간 출력

에이전트가 LLM 응답을 생성하는 과정을 토큰 단위로 즉시 전송한다.

**Generator 실제 스트리밍**: `stream=True`로 Generator LLM 호출 시 생성되는 토큰을
즉시 `token` 이벤트로 전송한다. 현재의 문장 분할 방식(`_split_into_chunks`)을 제거하므로
마크다운 구조(`\n\n`, `---`, 목록)가 그대로 보존된다.

**Analyzer/Verifier 진행 상황**: Analyzer가 검색 전략을 결정하는 과정, Verifier가 답변을
검증하는 과정은 `status` 이벤트로 전달한다. 두 에이전트는 구조화된 JSON을 반환하므로
생성 중인 텍스트를 그대로 노출하기 어렵다. 대신 최종 결과(전략명, 검증 결과 요약)를
`status` 이벤트의 `message` 필드에 포함하여 사용자에게 전달한다.

### 3. 비동기 병렬 파이프라인

현재 파이프라인은 각 노드가 순차적으로 실행된다. Retriever는 Analyzer 완료 후,
Generator는 Retriever 완료 후 실행된다(의존성 상 불가피).

단, SSE 이벤트 전송은 각 노드가 시작되는 시점에 즉시 yield되므로
사용자는 다음 단계 전환을 실시간으로 확인할 수 있다.
또한 Generator 스트리밍 중에도 이벤트 루프가 블로킹되지 않아
SSE 연결이 끊기지 않는다.

---

## 동작 흐름 (변경 후)

```
POST /api/ask
  ↓
[SSE] status: {stage: "analyzing", message: "질문 유형을 분석하고 있습니다..."}
  ↓ analyzer_node() 실행 (비동기, ~1~3초)
[SSE] status: {stage: "retrieving", message: "관련 문서를 검색하고 있습니다...", strategy: "hybrid"}
  ↓ retriever_node() 실행 (비동기, ~2~5초)
[SSE] status: {stage: "generating", message: "답변을 생성하고 있습니다..."}
  ↓ generator LLM 호출 (stream=True) — 토큰 생성 즉시 전송
[SSE] token: "라인..."
[SSE] token: " 포코포코..."
[SSE] token: "\n\n제공된..."   ← \n\n 보존 → 마크다운 단락 구분 유지
  ...
[SSE] status: {stage: "verifying", message: "답변의 정확성을 검증하고 있습니다..."}
  ↓ verifier_node() 실행 (비동기, ~20~50초)
    → 검증 통과: sources 전송 후 done
    → 검증 실패: status: {stage: "retry"} → generator 재실행
[SSE] sources
[SSE] done
```

---

## 마크다운 렌더링 문제 해결

Generator 실제 스트리밍으로 전환하면 `_split_into_chunks()` 제거가 가능하다.
현재 이 함수가 문장 경계로 텍스트를 분리하여 `\n\n`, `---` 등 마크다운 구조를 파괴하는
것이 마크다운 렌더링 실패의 직접적 원인이다.

```
[현재] answer → _split_into_chunks() → ["문장1", "문장2", ...] → 공백 조합 → 마크다운 파괴
[변경 후] generator LLM(stream=True) → token 청크 → 그대로 이어붙임 → 마크다운 보존
```

---

## 주요 구성 요소

| 구성 요소 | 역할 | 변경 여부 |
|-----------|------|-----------|
| `backend/app/api/ask.py` | 파이프라인 단계별 호출, status 이벤트 전송, `_split_into_chunks` 제거 | 수정 |
| `backend/app/rag/pipeline.py` | `run_pipeline_streaming()` async generator 추가 | 수정 |
| `backend/app/rag/agents/generator.py` | `stream=True` LLM 호출, 토큰 yield | 수정 |
| `frontend/src/lib/api.ts` | `onStatus` 콜백 추가 | 수정 |
| `frontend/src/components/PipelineProgress.tsx` | 진행 단계 표시 컴포넌트 | 신규 |
| `frontend/src/app/page.tsx` | status 상태 관리, PipelineProgress 렌더링, 토큰 조합 단순화 | 수정 |

---

## 비기능 요구사항

- 기존 `token`, `sources`, `done`, `error` 이벤트 구조 유지 (하위 호환)
- `status` 이벤트는 신규 추가이므로 기존 클라이언트와 호환
- Generator 스트리밍 중 SSE 연결 유지 (이벤트 루프 블로킹 없음)
- 단계별 진행 표시로 체감 대기 시간 대폭 감소

---

## 범위

### 포함
- 백엔드: `status` SSE 이벤트 전송 (4단계 + retry)
- 백엔드: Generator `stream=True` 실제 토큰 스트리밍
- 백엔드: `_split_into_chunks` 제거
- 프론트엔드: `PipelineProgress` 컴포넌트
- 프론트엔드: `onStatus` 콜백

### 제외
- Analyzer/Verifier의 LLM 내부 토큰 스트리밍 (JSON 구조 생성 특성상 노출 불필요)
- 단계별 소요 시간 숫자 표시
