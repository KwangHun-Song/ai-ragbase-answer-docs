# 설정 탭 — 설계 문서

## 아키텍처

```
[프론트엔드] SettingsTab
  → GET /api/settings              → 현재 설정 표시
  → GET /api/settings/models       → 사용 가능 모델 목록 조회
  → POST /api/settings             → 설정 저장

[백엔드] settings_store.py
  → app_settings 테이블 (PostgreSQL)에 key-value 저장
  → 에이전트 모델 조회 시 DB 우선, 없으면 .env 폴백

[에이전트] analyzer.py / generator.py / verifier.py
  → settings_store.get_llm_model() 호출 → 동적 모델명 사용
```

---

## 데이터 모델

### PostgreSQL: `app_settings` 테이블 (신규)

```sql
CREATE TABLE app_settings (
    key        VARCHAR(64)  PRIMARY KEY,
    value      TEXT         NOT NULL,
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

저장되는 키:
| key | 설명 | 예시 값 |
|-----|------|---------|
| `connection_mode` | 연결 모드 | `"openai"` \| `"proxy"` |
| `openai_api_key` | OpenAI API 키 | `"sk-..."` |
| `openai_base_url` | 프록시 Base URL | `"https://litellm.example.com"` |
| `llm_model` | LLM 모델명 | `"gpt-5-mini"` |

### Alembic: `0003_add_app_settings.py` (신규)

```python
def upgrade():
    op.create_table(
        "app_settings",
        sa.Column("key", sa.String(64), primary_key=True),
        sa.Column("value", sa.Text, nullable=False),
        sa.Column("updated_at", sa.TIMESTAMP(timezone=True),
                  server_default=sa.func.now(), nullable=False),
    )

def downgrade():
    op.drop_table("app_settings")
```

---

## 백엔드 설계

### settings_store.py (신규)

런타임에 설정을 조회/저장하는 단일 진입점:

```python
_DEFAULTS = {
    "connection_mode": "proxy",   # .env 기본값
    # "llm_model"은 기본값 없음 → get_setting() 반환 None → get_llm_model()에서 .env 폴백
}

# in-memory 캐시: DB 쿼리 최소화 (요청당 analyzer/generator/verifier 각 1회 조회 방지)
_cache: dict[str, str] = {}

async def get_setting(key: str) -> str | None:
    """DB에서 설정 조회. 캐시 우선, 없으면 DB 조회 후 캐시. DB에도 없으면 기본값."""
    if key in _cache:
        return _cache[key]
    async with get_session_ctx() as session:
        result = await session.execute(
            select(AppSettings).where(AppSettings.key == key)
        )
        row = result.scalar_one_or_none()
        if row:
            _cache[key] = row.value
            return row.value
    return _DEFAULTS.get(key)

async def set_setting(key: str, value: str) -> None:
    old_value = _cache.get(key)
    _cache[key] = value  # 캐시 선 업데이트 → 다음 요청에 즉시 반영
    _invalidate_openai_clients()  # 에이전트 싱글턴 클라이언트 무효화
    try:
        async with get_session_ctx() as session:
            await session.execute(
                pg_insert(AppSettings)
                .values(key=key, value=value)
                .on_conflict_do_update(
                    constraint="app_settings_pkey",
                    set_={"value": value, "updated_at": func.now()},
                )
            )
            await session.commit()
    except Exception:
        # DB 실패 시 캐시 롤백 (캐시-DB 불일치 방지)
        if old_value is not None:
            _cache[key] = old_value
        else:
            _cache.pop(key, None)
        raise

def _invalidate_openai_clients() -> None:
    """설정 변경 시 에이전트의 싱글턴 OpenAI 클라이언트를 초기화한다.

    각 에이전트는 모듈 수준 `_client: openai.AsyncOpenAI | None = None` 변수와
    `_get_client()` 헬퍼를 사용한다. `_client = None` 설정 후 다음 LLM 호출 시
    `_get_client()`가 `get_openai_client_kwargs()`로 새 설정을 읽어 클라이언트를 재생성한다.
    """
    from app.rag.agents import analyzer, generator, verifier
    analyzer._client = None   # 에이전트 변수명: _client (not _openai_client)
    generator._client = None
    verifier._client = None

async def get_llm_model() -> str:
    """에이전트가 사용할 LLM 모델명 반환. DB 설정 > .env 순."""
    model = await get_setting("llm_model")
    if model:
        return model
    settings = get_settings()
    return getattr(settings, "LLM_MODEL", "gpt-5-mini")

async def get_openai_client_kwargs() -> dict:
    """OpenAI 클라이언트 초기화 kwargs 반환."""
    mode = await get_setting("connection_mode") or "proxy"
    settings = get_settings()

    if mode == "openai":
        api_key = await get_setting("openai_api_key") or settings.OPENAI_API_KEY
        return {"api_key": api_key, "base_url": None}
    else:  # proxy
        api_key = await get_setting("openai_api_key") or settings.OPENAI_API_KEY
        base_url = await get_setting("openai_base_url") or settings.OPENAI_BASE_URL
        return {"api_key": api_key, "base_url": base_url}
```

### api/settings.py (신규)

```python
router = APIRouter()

@router.get("/api/settings")
async def get_settings_api():
    """현재 설정 반환. API 키는 마스킹 처리."""
    mode = await get_setting("connection_mode") or "proxy"
    api_key_raw = await get_setting("openai_api_key") or ""
    api_key_masked = f"{api_key_raw[:8]}****" if len(api_key_raw) > 8 else "****" if api_key_raw else ""
    base_url = await get_setting("openai_base_url") or ""
    model = await get_llm_model()

    return {
        "connection_mode": mode,
        "api_key_masked": api_key_masked,
        "base_url": base_url,
        "llm_model": model,
        "has_api_key": bool(api_key_raw),
    }

@router.post("/api/settings")
async def save_settings(request: SettingsRequest):
    """설정 저장. 저장 즉시 다음 요청부터 적용."""
    await set_setting("connection_mode", request.connection_mode)
    if request.api_key:  # 빈 문자열이면 기존 키 유지
        await set_setting("openai_api_key", request.api_key)
    if request.base_url is not None:
        await set_setting("openai_base_url", request.base_url)
    if request.llm_model:
        await set_setting("llm_model", request.llm_model)
    return {"status": "saved"}

class ModelsRequest(BaseModel):
    base_url: str | None = None
    api_key: str | None = None   # 요청 body로 전달 (URL/로그 노출 방지)

@router.post("/api/settings/models")
async def list_models(request: ModelsRequest):
    """OpenAI-compatible API에서 사용 가능한 모델 목록을 조회한다.

    API 키를 body로 받아 URL/서버 로그 노출을 방지한다.
    파라미터 우선, 없으면 현재 저장된 설정 사용.
    """
    import openai

    _api_key = request.api_key or await get_setting("openai_api_key") or get_settings().OPENAI_API_KEY
    _base_url = request.base_url or await get_setting("openai_base_url") or get_settings().OPENAI_BASE_URL

    client = openai.AsyncOpenAI(api_key=_api_key, base_url=_base_url or None)
    try:
        models_response = await client.models.list()
        # 전체 모델 반환 (LiteLLM 프록시는 gpt 이외 모델명 사용 가능)
        # gpt 포함 모델을 우선 정렬, 나머지는 알파벳 순
        all_models = sorted(models_response.data, key=lambda m: (0 if "gpt" in m.id.lower() else 1, m.id))
        return {"models": [m.id for m in all_models]}
    except Exception as e:
        raise HTTPException(status_code=502, detail=f"모델 목록 조회 실패: {e}")
```

### 에이전트 모델 동적 적용

`analyzer.py`, `generator.py`, `verifier.py`에서 하드코딩된 모델명을 `settings_store`로 교체:

```python
# 변경 전
MODEL = "gpt-5-mini"

# 변경 후
from app.core.settings_store import get_llm_model, get_openai_client_kwargs

async def analyze(question: str) -> dict:
    model = await get_llm_model()
    response = await client.chat.completions.create(model=model, ...)
```

에이전트 `_get_client()` 헬퍼도 `get_openai_client_kwargs()`를 사용하도록 수정하여
API 키/URL 변경이 다음 LLM 호출 시 적용되도록 한다:

```python
# 각 에이전트의 _get_client() 수정
def _get_client() -> openai.AsyncOpenAI:
    global _client
    if _client is None:
        from app.core.settings_store import get_openai_client_kwargs_sync
        # 또는 startup 시점에 kwargs를 읽어두고 _invalidate 시 None으로 초기화
        settings = get_settings()
        _client = openai.AsyncOpenAI(
            api_key=settings.OPENAI_API_KEY,
            base_url=settings.OPENAI_BASE_URL,
        )
    return _client
```

> **구현 주의**: `_get_client()`는 sync 함수이므로 `get_openai_client_kwargs()`(async)를
> 직접 호출하기 어렵다. 실용적 접근: `_invalidate_openai_clients()` 호출 시 `_client = None`
> 처리만 하고, 재생성 시 `.env` 기반 설정 사용. API 키/URL 변경은 컨테이너 재시작 없이
> `_client = None` → 다음 호출에서 새 `.env`가 아닌 DB 설정을 반영하려면 async 초기화가
> 필요하다. 별도 async `_reset_client()` 함수를 `set_setting()` 내에서 호출하는 방식 검토.

---

## 프론트엔드 설계

### api.ts — 설정 API 함수

```typescript
export interface AppSettings {
  connection_mode: "openai" | "proxy";
  api_key_masked: string;
  base_url: string;
  llm_model: string;
  has_api_key: boolean;
}

export interface SaveSettingsRequest {
  connection_mode: "openai" | "proxy";
  api_key?: string;    // 빈 문자열이면 기존 키 유지
  base_url?: string;
  llm_model?: string;
}

export async function getAppSettings(): Promise<AppSettings> { ... }
export async function saveAppSettings(req: SaveSettingsRequest): Promise<void> { ... }
// POST로 API 키 전달 (GET query param 사용 시 서버 로그에 키 노출됨)
export async function listModels(baseUrl?: string, apiKey?: string): Promise<string[]> {
  const res = await fetch(`${API_BASE_URL}/api/settings/models`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ base_url: baseUrl, api_key: apiKey }),
  });
  if (!res.ok) throw new Error("모델 목록 조회 실패");
  const data = await res.json();
  return data.models;
}
```

### SettingsTab.tsx — UI 설계

```
┌─────────────────────────────────────────────────────┐
│ 설정                                                 │
│                                                     │
│ 연결 방식                                            │
│ ○ OpenAI 직접 연결                                  │
│ ● LiteLLM 프록시                                    │
│                                                     │
│ API 키                                              │
│ [sk-proj-****          ] [변경]                     │
│                                                     │
│ 프록시 URL (프록시 모드만)                            │
│ [https://litellm.example.com                ]       │
│                                                     │
│ LLM 모델                                            │
│ [gpt-5-mini           ▼] [목록 새로고침]             │
│  → 조회된 모델 드롭다운 선택                         │
│                                                     │
│                               [취소] [저장]          │
└─────────────────────────────────────────────────────┘
```

상태 관리:
```typescript
const [mode, setMode] = useState<"openai" | "proxy">("proxy");
const [apiKey, setApiKey] = useState("");         // 입력 중인 값 (저장 전)
const [baseUrl, setBaseUrl] = useState("");
const [model, setModel] = useState("");
const [models, setModels] = useState<string[]>([]);
const [loadingModels, setLoadingModels] = useState(false);
const [saving, setSaving] = useState(false);
```

모델 불러오기:
```typescript
const handleLoadModels = async () => {
  setLoadingModels(true);
  try {
    const result = await listModels(
      mode === "proxy" ? baseUrl : undefined,
      apiKey || undefined,
    );
    setModels(result);
  } catch (e) {
    setError("모델 목록 조회 실패. API 키와 URL을 확인하세요.");
  } finally {
    setLoadingModels(false);
  }
};
```

### page.tsx — 탭에 설정 추가

히스토리 피처(Feature C)와 함께 적용:
```typescript
type Tab = "ask" | "history" | "settings";

// 탭 헤더에 "설정" 탭 추가
<button onClick={() => setActiveTab("settings")}>설정</button>

{activeTab === "settings" && <SettingsTab />}
```

---

## 디렉토리 구조 변경

```
backend/app/
  models/
    app_settings.py             # 신규
  core/
    settings_store.py           # 신규
  api/
    settings.py                 # 신규
  rag/agents/
    analyzer.py / generator.py / verifier.py  # 수정: 동적 모델명
  main.py                       # 수정: settings router 등록
backend/alembic/versions/
  0003_add_app_settings.py      # 신규

frontend/src/
  components/
    SettingsTab.tsx             # 신규
  lib/
    api.ts                      # 수정: 설정 API 함수 추가
  app/
    page.tsx                    # 수정: 설정 탭 추가
```

---

## 알려진 제한사항

| 항목 | 내용 |
|------|------|
| API 키 보안 | DB에 평문 저장. 내부 운영 도구로 허용 (DB 접근 권한 보유 내부 인원에게 노출 가능, 외부 API를 통한 노출은 마스킹으로 방지). 외부 노출 환경에서는 암호화 필요 |
| 에이전트 클라이언트 캐싱 | `set_setting()` 호출 시 `_invalidate_openai_clients()`로 싱글턴 즉시 초기화. 다음 요청에서 새 설정으로 클라이언트 재생성됨 |
| API 키 삭제 불가 | `POST /api/settings`에서 `api_key`가 빈 문자열이면 저장하지 않음. 한 번 저장된 키를 지우는 방법 없음. 키 교체만 가능 |
| 멀티 워커 환경 비호환 | `_cache`는 프로세스 내 메모리. gunicorn 멀티 워커 배포 시 각 워커가 별도 캐시를 가짐. 현재 uvicorn 단일 프로세스 환경에서는 문제없음 |
| 모델 목록 | LiteLLM 프록시가 `/v1/models`를 지원하지 않으면 빈 목록 반환. 수동 입력 폴백 제공 |
| 임베딩 모델 | `text-embedding-3-small` 고정. 변경 시 ChromaDB 전체 재동기화 필요하여 이 피처에서 제외 |
