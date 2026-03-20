# Phase 6 코드 리뷰 — 품질 보증 (T18~T21)

- **리뷰 일시**: 2026-03-04
- **대상 커밋**: `36bb621` (Phase 6: 품질 보증 — T18 로깅/T19 단위테스트/T20 E2E/T21 Docker 검증)
- **기준 커밋**: `efe0b40`
- **파일 수**: 15개 (1,501줄 추가)
- **판정**: ✅ APPROVED (H-1/H-2/M-1~4/L-3 수정 완료, 단위 테스트 57개 통과)

---

## Spec 충족 여부

| 태스크 | 내용 | 충족 |
|--------|------|------|
| T18 | 구조화 로깅 (structlog + JSON + trace_id ContextVar) | ✅ |
| T19 | 단위 테스트 (conftest + 5개 테스트 파일, 외부 서비스 mock) | ✅ |
| T20 | E2E 테스트 (Playwright + ask.spec.ts) | ✅ |
| T21 | Docker 검증 (healthcheck IP 수정) | ✅ |

---

## 이슈 요약

| 심각도 | 수 |
|--------|-----|
| CRITICAL | 0 |
| HIGH | 2 |
| MEDIUM | 4 |
| LOW | 3 |

---

## HIGH (수정 필요)

### H-1. `test_api.py`와 `conftest.py` 간 app fixture 중복

- **파일**: `backend/tests/test_api.py:18-43`
- **문제**: `test_api.py`가 자체적으로 `app()`/`client()` fixture를 재정의하여 `conftest.py`의 동일 이름 fixture를 shadow함. `test_api.py`의 `app()` fixture에만 `pipeline_mod._compiled = None` 리셋 로직이 존재하여:
  1. `conftest.py`의 `app` fixture를 사용하는 다른 테스트에서 pipeline 싱글턴 상태 누수 가능
  2. fixture 중복으로 유지보수 시 동작 불일치 발생 위험
- **수정**: `conftest.py`의 `app()` fixture에 pipeline 리셋 추가, `test_api.py`의 로컬 fixture 제거

```python
# conftest.py app fixture에 추가:
import app.rag.pipeline as pipeline_mod
pipeline_mod._compiled = None
```

### H-2. `setup_logging()` 모듈 임포트 시 즉시 실행

- **파일**: `backend/app/main.py:17`
- **문제**: `setup_logging()`이 모듈 최상위 레벨에서 호출됨. 테스트에서 `from app.main import app` 실행 시 root logger의 handlers를 clear하고 재설정하여 pytest의 caplog 등 로그 캡처 메커니즘과 충돌 가능
- **수정**: `lifespan()` 내부로 이동 또는 환경변수 guard

```python
# 옵션 1: lifespan 내부
async def lifespan(app: FastAPI):
    setup_logging()
    ...

# 옵션 2: 환경 변수 guard
if os.environ.get("TESTING") != "1":
    setup_logging()
```

---

## MEDIUM

### M-1. `BaseHTTPMiddleware`가 SSE 스트리밍 버퍼링 문제

- **파일**: `backend/app/main.py:22-28`
- **문제**: Starlette의 `BaseHTTPMiddleware`는 내부적으로 응답 body를 버퍼링하여 SSE 스트리밍 응답과 호환성 문제 발생 가능. `/api/ask` 엔드포인트가 SSE를 사용하므로 스트리밍 동작 방해 또는 메모리 소비 증가 위험
- **수정**: 순수 ASGI 미들웨어로 전환

```python
class TraceIdMiddleware:
    def __init__(self, app: ASGIApp):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] == "http":
            headers = dict(scope.get("headers", []))
            trace_id = headers.get(b"x-trace-id", b"").decode() or str(uuid.uuid4())
            set_trace_id(trace_id)
        await self.app(scope, receive, send)
```

### M-2. E2E 테스트에서 고정 타임아웃 사용

- **파일**: `frontend/e2e/ask.spec.ts:98`
- **문제**: `waitForTimeout(2000)` 고정 대기는 CI/느린 환경에서 flaky test 원인
- **수정**: 조건 기반 assertion으로 교체

### M-3. E2E 테스트 locator가 지나치게 일반적

- **파일**: `frontend/e2e/ask.spec.ts:17,23,34,37`
- **문제**: `button[type='submit'], button` 등 generic locator → UI 변경 시 잘못된 요소 선택 위험
- **수정**: 프론트엔드에 `data-testid` 속성 추가 후 E2E에서 사용

### M-4. `conftest.py`의 unreachable yield 패턴

- **파일**: `backend/tests/conftest.py:82-84`
- **문제**: `_empty_aiter()`에서 `return` 후 `yield` 사용 → 코드 의도 불명확, linter 경고 가능
- **수정**: `if False: yield` 패턴으로 명시화

---

## LOW

### L-1. `conftest.py`의 공유 fixture 대부분 미사용

- **파일**: `backend/tests/conftest.py:52-168`
- **문제**: `mock_chroma`, `mock_neo4j` 등 fixture가 정의되어 있으나 테스트 파일들이 각자 로컬 mock 사용
- **수정**: 테스트를 conftest fixture 기반으로 리팩터링하거나, 미사용 fixture 제거

### L-2. `test_api.py`에서 SSE 파싱 boilerplate 반복

- **파일**: `backend/tests/test_api.py:75-189`
- **문제**: 7개 테스트에서 `patch("app.rag.pipeline.run_pipeline", ...)` + `client.post(...)` 동일 패턴 반복
- **수정**: 클래스 레벨 fixture 또는 헬퍼 메서드로 추출

### L-3. `pytest.ini`에 `filterwarnings` 미비

- **파일**: `backend/pytest.ini`
- **문제**: `asyncio_mode = auto`만 설정, deprecation warning 필터 없음
- **수정**: `filterwarnings` 추가

```ini
[pytest]
asyncio_mode = auto
testpaths = tests
filterwarnings =
    ignore::DeprecationWarning:pytest_asyncio
```

---

## 잘 된 부분

- 모든 외부 서비스 (OpenAI, ChromaDB, Neo4j, PostgreSQL) mock 격리 우수
- structlog + JSON + trace_id ContextVar 전파 설계 적절
- chunker 엣지 케이스 (빈 HTML, 공백, 테이블, 긴 텍스트) 충실한 커버리지
- Pipeline retry, max retry, 라우팅 핵심 로직 검증 충실
- Docker healthcheck `localhost` → `127.0.0.1` Alpine 호환 수정
- Playwright: `fullyParallel: false`, `workers: 1`로 E2E 안정성 확보
- 보안: 하드코딩된 secret, API key 노출, 주입 취약점 없음

---

## 수정 이력

| 일시 | 수정 내용 |
|------|----------|
| 2026-03-04 | H-1: conftest app fixture에 pipeline 리셋 추가, test_api.py 로컬 fixture 제거 |
| 2026-03-04 | H-2: setup_logging() 모듈 레벨 → lifespan 내부 이동 |
| 2026-03-04 | M-1: TraceIdMiddleware BaseHTTPMiddleware → 순수 ASGI 미들웨어로 전환 |
| 2026-03-04 | M-2: waitForTimeout(2000) 제거 → expect(submitBtn).toBeDisabled() 조건 검사 |
| 2026-03-04 | M-3: QuestionForm/AnswerDisplay에 data-testid 추가, E2E locator 업데이트 |
| 2026-03-04 | M-4: _empty_aiter() `return; yield` → `if False: yield` 패턴 |
| 2026-03-04 | L-3: pytest.ini filterwarnings 추가 |
| 2026-03-04 | 검증: 단위 테스트 57개 전체 통과 (9.50s) |
