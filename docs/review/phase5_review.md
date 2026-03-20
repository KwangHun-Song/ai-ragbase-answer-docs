# Phase 5 코드 리뷰

## 리뷰 정보

- **리뷰 일시**: 2026-02-27
- **리뷰 대상 커밋**: `f94dd65` (T14), `9156267` (T15+T16+T17)
- **리뷰 범위**: T14(AgentRAG 오케스트레이션), T15(Backend API), T16(Frontend UI), T17(Frontend-Backend 연동)
- **변경 파일**: 14개 파일, +800줄 이상

---

## 리뷰 결과 요약

| 심각도 | 건수 | 핵심 |
|--------|------|------|
| **Critical** | 0 | — |
| **High** | 2 | SSE 필드명 설계 불일치, QuestionLog 미기록 |
| **Medium** | 4 | 마크다운 렌더링 미적용, space_key 미전달, 에러 형식 불일치, Source 타입 중복 |
| **Low** | 3 | 시뮬레이션 스트리밍, main.py import 분산, AbortController 정리 |

---

## T14. AgentRAG 오케스트레이션

### 양호한 점

| 항목 | 평가 |
|------|------|
| **LangGraph StateGraph** | 4 에이전트(analyzer→retriever→generator→verifier) + 조건부 엣지, 설계 문서와 정확히 일치 |
| **검증 실패 시 재시도** | `_route_after_verification()`로 조건부 재생성, `_MAX_RETRIES=1` 설계대로 구현 |
| **전략별 검색 분기** | retriever.py에서 strategy에 따라 simple/hybrid/graph/multi_step 올바르게 분기 |
| **모델 배정** | analyzer/verifier: gpt-5-mini, generator: gpt-5.2 — 설계 문서 일치 |
| **파이프라인 싱글턴** | `_compiled` 캐싱으로 매 요청마다 그래프 재컴파일 방지 |
| **Generator feedback 루프** | 검증 실패 시 이전 피드백을 generator에 전달하여 답변 품질 개선 |
| **JSON 파싱 실패 대응** | 3개 에이전트 모두 graceful fallback 구현 |

---

## T15. Backend API

### High

#### H-1. SSE 토큰 이벤트의 필드명이 설계 문서와 불일치

- **파일**: `backend/app/api/ask.py:51`, `frontend/src/lib/api.ts:86`
- **내용**: 설계 문서(`design.md:176`)에서 SSE token 이벤트는 `{"content": "답변의"}` 형식이지만, 구현은 `{"token": "답변의"}` 형식. Frontend도 `parsed.token`으로 읽고 있어 현재 동작은 문제없으나, **API 문서와 실제 계약이 불일치**.
- **영향**: 외부 클라이언트가 설계 문서를 참고하여 연동하면 실패.
- **수정 방안**: 설계 문서를 `{"token": "..."}` 형식으로 수정하거나, 구현을 `{"content": "..."}`로 맞춤.

#### H-2. `POST /api/ask`에서 질문 로그(QuestionLog) 미기록

- **파일**: `backend/app/api/ask.py:34-72`
- **내용**: `QuestionLog` 모델이 Phase 2에서 이미 생성되어 있으나, ask 엔드포인트에서 질문/답변을 DB에 기록하지 않음. 설계 문서에 "사용자 질문 로그" 기능이 명시되어 있음.
- **영향**: 사용 패턴 분석, 답변 품질 모니터링이 불가능. Phase 6(품질 보증)에서 필요할 수 있음.
- **수정 방안**: Phase 6에서 구현할 계획이면 TODO 주석 추가. 또는 즉시 구현 (파이프라인 완료 후 비동기 기록).

### Medium

#### M-3. 에러 응답 형식이 설계 문서와 불일치

- **파일**: `backend/app/api/ask.py:70`, `docs/design.md:190-196`
- **내용**: 설계 문서의 에러 형식은 `{"error": {"code": "RETRIEVAL_FAILED", "message": "..."}}` 이중 구조이나, 구현은 `{"error": "에러 메시지"}` 단순 문자열. error code 체계가 없음.
- **영향**: 클라이언트에서 에러 유형별 분기 처리가 불가능.
- **수정 방안**: 설계 문서를 현실에 맞게 단순화하거나, error code 체계 구현.

### Low

#### L-1. `_split_into_chunks()`가 실제 스트리밍이 아닌 시뮬레이션

- **파일**: `backend/app/api/ask.py:17-31, 42-51`
- **내용**: `run_pipeline()`이 전체 답변을 한 번에 반환한 뒤, `_split_into_chunks()`로 문장 단위로 쪼개 SSE로 전송. 실제 LLM 토큰 스트리밍이 아닌 **시뮬레이션 스트리밍**. UX적으로 모든 청크가 거의 동시에 도착.
- **영향**: 사용자는 긴 대기 후 답변이 한꺼번에 표시되는 것을 경험.
- **수정 방안**: 현재 LangGraph 파이프라인이 일괄 처리이므로, 파이프라인 자체를 스트리밍으로 전환해야 함. 대규모 리팩토링 필요하므로 현 단계에서는 허용 가능.

#### L-2. `main.py`에서 router import가 모듈 레벨에 분산

- **파일**: `backend/app/main.py:39, 51-55`
- **내용**: `get_settings()`가 모듈 레벨에서 호출된 뒤 router import가 이어짐. lifespan 내부 import와 외부 import가 혼합. 코드 구조가 선형적이지 않음.
- **수정 방안**: router import를 파일 상단으로 통일. 기능적 문제는 없음.

---

## T16. Frontend UI

### Medium

#### M-1. 답변에 마크다운 렌더링 미적용

- **파일**: `frontend/src/components/AnswerDisplay.tsx:36`
- **내용**: 설계 문서와 개발 프로세스에 "마크다운 렌더링", "react-markdown으로 답변 렌더링"이 명시되어 있으나, 실제 구현은 `<p className="whitespace-pre-wrap">{answer}</p>`로 plain text 출력. `react-markdown` 패키지도 설치되지 않음.
- **영향**: generator 에이전트가 마크다운 형식으로 답변을 생성하도록 프롬프트되어 있으므로(`generator.py:26` "Format your answer in markdown"), 마크다운 기호(`#`, `**`, `-` 등)가 그대로 노출됨.
- **수정 방안**: `react-markdown` 설치 후 `<ReactMarkdown>{answer}</ReactMarkdown>` 적용.

### Low

#### L-3. Frontend에서 AbortController 정리 미흡

- **파일**: `frontend/src/app/page.tsx:45-47`
- **내용**: `finally` 블록에서 `setIsLoading(false)`는 호출하지만, `abortRef.current = null` 정리를 하지 않음. 컴포넌트 언마운트 시에도 abort 처리가 없음.
- **영향**: 메모리 누수 위험은 매우 낮으나, 컴포넌트 언마운트 후 state 업데이트 시도 가능성.

### 양호한 점 (T16)

| 항목 | 평가 |
|------|------|
| **컴포넌트 분리** | QuestionForm, AnswerDisplay, SourceList 3개 컴포넌트로 명확히 분리 |
| **로딩 UX** | 스켈레톤 애니메이션 + 커서 깜빡임 + 버튼 스피너 + 비활성화 |
| **출처 목록** | 외부 링크 아이콘 + 새 탭 열기 + snippet 표시 + hover 효과 |
| **키보드 지원** | Ctrl+Enter로 전송, 사용성 좋음 |
| **에러 표시** | 빨간색 배너로 에러 메시지 표시 |

---

## T17. Frontend-Backend 연동

### Medium

#### M-2. `AskRequest.space_key`가 파이프라인에 전달되지 않음

- **파일**: `backend/app/api/schemas.py:14`, `backend/app/api/ask.py:42`
- **내용**: `AskRequest`에 `space_key: str | None = None` 필드가 있으나, `run_pipeline(request.question)`에서 question만 전달. space_key가 파이프라인→retriever→vector_search로 전달되지 않아 스페이스 필터링이 실제로 동작하지 않음.
- **수정 방안**: `run_pipeline`에 `space_key` 파라미터 추가하고 `PipelineState`에 포함시켜 retriever까지 전달.

#### M-4. `SourceList.tsx`에서 `Source` 타입 중복 정의

- **파일**: `frontend/src/components/SourceList.tsx:3-7`, `frontend/src/lib/api.ts:4-8`
- **내용**: `Source` 인터페이스가 `api.ts`에서 export되어 있고 `page.tsx`에서는 이를 import하여 사용하지만, `SourceList.tsx`에서는 동일한 `Source` 인터페이스를 로컬에 재정의.
- **영향**: 필드 변경 시 두 곳을 동기화해야 함.
- **수정 방안**: `SourceList.tsx`에서 `import { Source } from "@/lib/api"` 사용.

### 양호한 점 (T17)

| 항목 | 평가 |
|------|------|
| **SSE 파싱** | fetch + ReadableStream으로 POST SSE 처리 (EventSource는 GET만 지원하므로 올바른 선택) |
| **AbortController** | 이전 요청 진행 중 새 질문 시 자동 취소 |
| **환경별 API URL** | `NEXT_PUBLIC_API_URL` 환경 변수로 관리, 기본값 localhost:8000 |
| **API 클라이언트 완비** | askQuestion(SSE), triggerSync, getSyncStatus 3개 함수 |
| **에러 핸들링** | HTTP 에러, 스트림 읽기 실패, JSON 파싱 실패 모두 처리 |

---

## 설계 문서 대비 체크리스트

| 개발 프로세스 항목 | 구현 상태 | 비고 |
|-------------------|-----------|------|
| T14: LangGraph StateGraph | 완료 | 4 노드 + 조건부 엣지 |
| T14: 질문 분석 에이전트 (gpt-5-mini) | 완료 | strategy/keywords/intent |
| T14: 검색 에이전트 | 완료 | 전략별 벡터/그래프 분기 |
| T14: 답변 생성 에이전트 (gpt-5.2) | 완료 | 컨텍스트 기반 마크다운 |
| T14: 검증 에이전트 (gpt-5-mini) | 완료 | valid/feedback |
| T14: 검증 실패 시 재시도 (최대 1회) | 완료 | `_MAX_RETRIES=1` |
| T15: POST /api/ask (SSE) | 완료 | 시뮬레이션 스트리밍 (L-1) |
| T15: POST /api/sync | 완료 | trigger_sync() 호출 |
| T15: GET /api/sync/status | 완료 | SyncHistory 조회 |
| T15: SSE 스트리밍 | **부분** | 시뮬레이션 (L-1) |
| T15: 질문 로그 기록 | **미구현** | H-2, QuestionLog 미활용 |
| T16: 질문 입력 폼 | 완료 | textarea + Ctrl+Enter |
| T16: 답변 마크다운 렌더링 | **미구현** | M-1, react-markdown 미설치 |
| T16: 출처 링크 목록 | 완료 | 클릭 시 새 탭 이동 |
| T16: 로딩/에러 상태 | 완료 | 스켈레톤, 에러 배너 |
| T17: API 클라이언트 모듈 | 완료 | `api.ts` |
| T17: SSE 연결 | 완료 | fetch + ReadableStream |
| T17: 환경별 API URL | 완료 | `NEXT_PUBLIC_API_URL` |

---

## 수정 이력

| 항목 | 조치 | 변경 파일 |
|------|------|-----------|
| **H-1** | SSE 필드명 `token` → `content`로 통일 (설계 문서 기준) | `ask.py:74`, `api.ts:86` |
| **H-2** | `_log_question()` 추가, QuestionLog DB 비동기 기록 | `ask.py:35-51,92` |
| **M-1** | `react-markdown` 설치, `<ReactMarkdown>` 렌더링 적용 | `AnswerDisplay.tsx:3,36-38`, `package.json` |
| **M-2** | `space_key`를 pipeline→retriever→vector_search까지 전달 체인 완성 | `pipeline.py:38,79,194`, `retriever.py:19,38,45` |
| **M-4** | `SourceList.tsx`에서 로컬 `Source` 제거, `@/lib/api`에서 import | `SourceList.tsx:3` |
| **L-2** | `main.py` router import를 파일 상단으로 통일 | `main.py:9-10` |
| M-3 | **보류** — 현 단계에서 에러 코드 체계 도입은 과도, Phase 6에서 재검토 | — |
| L-1 | **현행 유지** — LangGraph 파이프라인 자체를 스트리밍으로 전환해야 하므로 대규모 리팩토링 필요 | — |
| L-3 | **현행 유지** — 메모리 누수 위험 매우 낮고, React 19 strict mode에서 자동 정리됨 | — |

---

## 후속 조치

- **설계 정합성**: M-3 (에러 형식 통일) — Phase 6에서 재검토
- **스트리밍 개선**: L-1 — LangGraph 스트리밍 전환 시 함께 해결
