# 코딩 컨벤션

## Python

### imports 순서

4개 섹션을 빈 줄로 구분한다.

```python
from __future__ import annotations       # 1. 항상 첫 줄

import json                               # 2. 표준 라이브러리 (알파벳 순)
import logging
from typing import AsyncGenerator, TypedDict

import openai                             # 3. 서드파티 (알파벳 순)
from fastapi import APIRouter
from langgraph.graph import END, START, StateGraph

from app.core.config import get_settings  # 4. 로컬 (app.* 절대 경로)
from app.rag.agents.analyzer import analyze
```

- `from __future__ import annotations`는 **항상 최상단**에 위치 (Python 3.9+ forward reference 지원)
- 모듈 전체 임포트보다 `from X import Y` 선호
- 순환 임포트 방지가 필요한 경우 함수 내부에서 지연 임포트

### 타입 힌트

```python
# ✓ Python 3.10+ 스타일 사용
def fn(x: str | None = None) -> list[SearchResult]: ...
chunks: list[str] = []
meta: dict[str, str] = {}

# ✗ 구식 스타일 사용 금지
from typing import List, Dict, Optional  # 사용하지 않음
def fn(x: Optional[str] = None) -> List[SearchResult]: ...
```

TypedDict는 LangGraph 상태 등 구조화된 딕셔너리에 사용한다.

```python
class PipelineState(TypedDict, total=False):
    """LangGraph 파이프라인의 공유 상태."""
    question: str
    space_key: str | None
    retrieved_chunks: list[SearchResult]
    retry_count: int
```

AsyncGenerator는 스트리밍 함수에 명시한다.

```python
async def generate_stream(...) -> AsyncGenerator[str, None]:
    async for chunk in stream:
        if content := chunk.choices[0].delta.content:
            yield content
```

### 상수 네이밍

| 종류 | 형식 | 예시 |
|------|------|------|
| 모듈 내부 전용 | `_UPPER_SNAKE` | `_MODEL`, `_SYSTEM_PROMPT`, `_MAX_RETRIES` |
| 공개 (외부 import 가능) | `UPPER_SNAKE` | `SKIP_SPACE_KEYS`, `SETTING_VERIFICATION_MODE` |
| 불변 집합 | `frozenset()` | `_VALID_STRATEGIES = frozenset({...})` |

### 싱글턴 패턴 (클라이언트 / 파이프라인)

에이전트(analyzer, generator, verifier)와 파이프라인은 아래 패턴으로 싱글턴을 구현한다.

```python
_client: openai.AsyncOpenAI | None = None

def _get_client() -> openai.AsyncOpenAI:
    global _client  # noqa: PLW0603
    if _client is None:
        from app.core.settings_store import get_setting_sync
        settings = get_settings()
        _client = openai.AsyncOpenAI(
            api_key=get_setting_sync("openai_api_key") or settings.OPENAI_API_KEY,
            base_url=...,
        )
    return _client
```

설정 변경 시에는 `_invalidate_openai_clients()`를 호출해 `_client = None`으로 초기화한다.

### docstring

Google 스타일을 사용한다. 요약은 한국어, 코드·기술명은 원문 유지.

```python
async def retrieve(
    question: str,
    expanded_query: str | None = None,
    strategy: str = "hybrid",
    k: int = 10,
) -> tuple[list[SearchResult], list[GraphContext]]:
    """전략에 따라 벡터/그래프 검색을 수행하고 결과를 반환한다.

    Args:
        question: 사용자 질문 문자열 (원본 쿼리).
        expanded_query: Analyzer가 생성한 확장 쿼리. question과 다를 경우
            원본 + 확장 병렬 검색 후 결과를 병합한다 (Query Fusion).
        strategy: 검색 전략 ("simple", "hybrid", "graph", "multi_step").
        k: 벡터 검색 top-k 개수.

    Returns:
        (벡터 검색 결과 리스트, 그래프 컨텍스트 리스트) 튜플.
    """
```

한 줄 설명만 필요한 경우는 간략히 작성한다.

```python
def _build_context(chunks: list[SearchResult], ...) -> str:
    """검색 결과를 LLM에 전달할 컨텍스트 문자열로 조합한다."""
```

### 로깅

```python
logger = logging.getLogger(__name__)  # 모든 모듈 최상단

# 포맷: %s / %d 형식, f-string 사용 금지 (지연 평가)
logger.info("Vector search returned %d results", len(chunks))
logger.warning("Graph search skipped: no seed page_ids (strategy=%r)", strategy)
logger.exception("Error in ask pipeline")  # 예외: 스택 트레이스 자동 포함
```

레벨 기준:
- `debug`: 개발·디버그 전용
- `info`: 정상 흐름 기록
- `warning`: 복구 가능한 이상 상황
- `exception`: 예외 발생 (스택 트레이스 포함)

### 에러 처리

```python
# JSON 파싱 실패 → 안전한 기본값으로 폴백
try:
    result = json.loads(raw)
except json.JSONDecodeError:
    logger.warning("Failed to parse analyzer response: %s", raw)
    result = {"strategy": "hybrid", "keywords": [], "intent": "unknown"}

# 캐시 업데이트 실패 → 롤백
_cache[key] = value
try:
    async with get_session_ctx() as session:
        await session.execute(...)
except Exception:
    _cache.pop(key, None)  # 롤백
    raise

# SSE 스트리밍 예외 → 클라이언트에 error 이벤트 전송
except Exception:
    logger.exception("Error in ask pipeline")
    yield {"event": "error", "data": json.dumps({"error": "..."}, ensure_ascii=False)}
```

### FastAPI 라우터

```python
router = APIRouter()

@router.get("/api/settings")
async def get_settings_api() -> dict:
    """현재 설정 반환."""
    return {...}

@router.post("/api/settings")
async def save_settings(request: SettingsRequest) -> dict:
    """설정 저장."""
    await set_setting("key", request.value)
    return {"status": "saved"}
```

SSE 스트리밍은 `sse_starlette.EventSourceResponse`와 `async def event_generator()` 패턴을 사용한다.

```python
@router.post("/api/ask")
async def ask(request: AskRequest):
    async def event_generator():
        async for event in run_pipeline_streaming(...):
            if event["type"] == "token":
                yield {"event": "token", "data": json.dumps({"content": event["content"]})}
    return EventSourceResponse(event_generator())
```

---

## TypeScript / React

### 인터페이스

공개 인터페이스는 `export interface`로 선언한다.

```typescript
export interface Source {
  title: string;
  url: string;
  snippet: string;
}

export interface AskCallbacks {
  onToken: (token: string) => void;
  onDone: () => void;
  onError: (error: string) => void;
  onReset?: () => void;          // 선택적 콜백은 ?로 명시
}

export interface AppSettings {
  connection_mode: "openai" | "proxy";  // 리터럴 유니온 타입
  verification_mode: "none" | "soft" | "strict";
  max_retries: string;
}
```

컴포넌트 Props는 파일 내부 `interface`로 선언한다.

```typescript
interface AnswerDisplayProps {
  answer: string;
  isLoading: boolean;
}

export default function AnswerDisplay({ answer, isLoading }: AnswerDisplayProps) { ... }
```

### useState 타입

```typescript
const [activeTab, setActiveTab] = useState<"ask" | "history" | "settings">("ask");
const [sources, setSources] = useState<Source[]>([]);
const [completedStages, setCompletedStages] = useState<Set<string>>(new Set());
```

### SSE 파싱

`EventSource`는 GET 전용이므로 POST SSE는 `fetch + ReadableStream`으로 구현한다.
LF(`\n\n`)와 CRLF(`\r\n\r\n`) 양쪽을 모두 처리한다.

```typescript
const parts = buffer.split(/\r?\n\r?\n/);
buffer = parts.pop() ?? "";

for (const line of trimmed.split(/\r?\n/)) {
  if (line.startsWith("event:")) eventType = line.slice(6).trim();
  else if (line.startsWith("data:")) data = line.slice(5).trim();
}
```

### IME 처리 (한글 입력)

Enter 키 제출 시 반드시 `isComposing` 체크를 포함한다.

```typescript
const handleKeyDown = (e: KeyboardEvent<HTMLTextAreaElement>) => {
  if (e.key === "Enter" && !e.shiftKey && !e.nativeEvent.isComposing) {
    e.preventDefault();
    handleSubmit();
  }
};
```

### useEffect 비동기 패턴

```typescript
useEffect(() => {
  getAppSettings()
    .then((data) => setState(data))
    .catch((e) => setError(e.message))
    .finally(() => setLoading(false));
}, []);
```

---

## 파일 구조 및 네이밍

### 백엔드 (snake_case)

```
backend/app/
├── api/            # FastAPI 라우터 (ask.py, settings.py, history.py)
├── core/           # 설정·DB·공통 유틸 (config.py, database.py, settings_store.py)
├── models/         # SQLAlchemy ORM 모델
├── rag/
│   ├── agents/     # LangGraph 에이전트 (analyzer, generator, verifier, retriever)
│   ├── pipeline.py # LangGraph StateGraph 오케스트레이션
│   ├── vector_search.py
│   ├── graph_search.py
│   ├── chunker.py
│   ├── embedder.py
│   └── summarizer.py
└── sync/           # Confluence 동기화 (scheduler.py, confluence_client.py)
```

### 프론트엔드 (PascalCase 컴포넌트, camelCase 그 외)

```
frontend/src/
├── app/
│   ├── page.tsx          # 메인 페이지
│   └── globals.css
├── components/           # PascalCase 파일명
│   ├── AnswerDisplay.tsx
│   ├── SettingsTab.tsx
│   └── PipelineProgress.tsx
└── lib/
    └── api.ts            # API 클라이언트 + 인터페이스 정의
```

---

## 버전 관리

코드 수정 후 컨테이너 배포 시 반드시 `backend/app/version.py`를 올린다.

| 변경 규모 | 버전 |
|-----------|------|
| 버그 수정, 로그 추가 | PATCH (`x.x.1`) |
| 기능 추가, 성능 개선 | MINOR (`x.1.0`) |
| 파이프라인 구조 변경 | MAJOR (`1.x.0`) |

## 배포 절차

```bash
# 파일 배포 후 반드시 pycache 제거
MSYS_NO_PATHCONV=1 docker cp backend/app/... ai-ragbase-answer-backend-1:/app/app/...
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null"
```

바인드 마운트(`./backend/app:/app/app`)가 활성화된 경우 `docker cp` 없이 코드 수정이 즉시 반영되지만,
프로세스 재시작은 여전히 필요하다.
