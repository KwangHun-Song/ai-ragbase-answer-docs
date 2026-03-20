# 설정 탭 — 컨셉/설계 리뷰

---

## 총평

런타임 설정 변경 기능은 운영 편의성을 크게 향상시킨다. key-value 테이블 설계는 유연하며, `.env` 폴백 처리로 하위 호환성도 확보했다. 단, 에이전트 싱글턴 클라이언트 캐싱 문제가 "런타임 즉시 적용"이라는 핵심 기능과 정면으로 충돌하며, GET 엔드포인트를 통한 API 키 노출도 개선이 필요하다.

---

## 이슈 목록

### [H] 고심도

#### H-1. 에이전트 싱글턴 클라이언트 — 설정 변경 미반영

**설계 문서 알려진 제한사항**: "현재 `_openai_client` 싱글턴을 사용하는 에이전트는 설정 변경 시 클라이언트 재생성 필요."

이것은 피처의 핵심 기능인 "런타임 즉시 적용"과 직접 충돌한다. `analyzer.py`, `generator.py`, `verifier.py`는 각각 모듈 수준 `_openai_client` 싱글턴을 캐싱한다. 설정 저장 후 다음 요청에서 새 API 키가 적용되려면 싱글턴이 재생성되어야 하는데, 현재 설계에는 이 재생성 트리거가 없다.

"요청마다 클라이언트 생성" 방식은 매 요청마다 `openai.AsyncOpenAI()` 인스턴스를 생성하므로 성능 영향이 있다(connection pool 재생성). "설정 변경 감지" 방식은 `settings_store`에서 변경 이벤트를 에이전트에 전파해야 하는데 설계에서 구체화되지 않았다.

**수정 방향**: 두 가지 중 하나를 설계에 명시한다:
1. `get_openai_client_kwargs()`를 에이전트의 각 LLM 호출 직전에 호출하고, 키가 변경됐을 때만 클라이언트를 재생성한다 (간단한 해시 비교).
2. `settings_store.set_setting()` 호출 시 모듈 수준 `_openai_client = None`으로 초기화하는 함수를 에이전트에 노출하고 호출한다.

---

#### H-2. `GET /api/settings/models`에서 API 키가 쿼리 파라미터로 전달

**설계 문서 151~172번 줄**:
```python
@router.get("/api/settings/models")
async def list_models(
    base_url: str | None = None,
    api_key: str | None = None,  # ← 쿼리 파라미터
):
```

API 키가 URL 쿼리 파라미터로 전달되면:
- HTTP 서버 액세스 로그에 URL 전체가 기록됨
- 브라우저 히스토리에 저장됨
- CDN/Proxy/Load Balancer 로그에 노출됨

**수정 방향**: 모델 목록 조회를 POST로 변경하거나, 요청 헤더(`Authorization`)로 전달한다. 또는 현재 저장된 설정을 그대로 사용하는 파라미터 없는 GET 엔드포인트로 단순화한다.

---

### [M] 중간

#### M-1. `get_setting()` 매 호출마다 DB 조회

**설계 문서 71~80번 줄**:
```python
async def get_setting(key: str) -> str | None:
    async with get_session_ctx() as session:
        result = await session.execute(
            select(AppSettings).where(AppSettings.key == key)
        )
```

에이전트가 매 요청마다 `get_llm_model()` → `get_setting("llm_model")` → DB 조회를 수행한다. `/api/ask` 1회 요청당 analyzer, generator, verifier가 각각 모델명을 조회하면 요청당 3회 DB 쿼리가 추가된다.

**수정 방향**: 앱 시작 시 설정을 메모리에 로드하고, `set_setting()` 호출 시 캐시를 무효화하는 in-memory 캐시를 추가한다:
```python
_cache: dict[str, str] = {}

async def get_setting(key: str) -> str | None:
    if key in _cache:
        return _cache[key]
    # DB 조회 후 캐시 저장
    ...

async def set_setting(key: str, value: str) -> None:
    _cache[key] = value  # 캐시 즉시 업데이트
    # DB upsert
```

---

#### M-2. API 키 평문 저장의 위험 범위 미명시

컨셉 문서: "API 키는 DB에 평문 저장 (내부 운영 도구이므로 허용)."

수용 가능한 결정이나, 평문 저장의 위험 범위(DB 접근 권한자, 백업 파일, DB 로그)가 명시되지 않았다. 또한 `GET /api/settings`의 응답에서 `api_key_masked` 필드만 반환하므로 API를 통한 직접 노출은 방지되어 있으나, DB 직접 접근 시 평문으로 읽힌다.

**수정 방향**: 컨셉 문서에 "DB 접근 권한이 있는 내부 인원에게 노출 가능, 외부 사용자에게는 마스킹 처리됨"이라는 위험 수용 선언을 추가한다.

---

#### M-3. `_DEFAULTS`의 `llm_model: None` 의미 불명확

**설계 문서 66~70번 줄**:
```python
_DEFAULTS = {
    "connection_mode": "proxy",
    "llm_model": None,   # ← None이면 .env의 에이전트별 모델 사용
}
```

`get_setting("llm_model")`이 DB에 없으면 `_DEFAULTS["llm_model"]` = `None` 반환. `get_llm_model()`에서 `if model: return model` → None이므로 `.env` 폴백. 동작은 올바르나, `_DEFAULTS` dict에 `None` 값을 포함시키는 이유가 불명확하다. `_DEFAULTS`에 없으면 자연스럽게 `None`이 반환되는 것과 같다.

**수정 방향**: `_DEFAULTS`에서 `"llm_model": None` 항목을 제거하거나 주석으로 의도를 명시한다.

---

### [L] 경미

#### L-1. 모델 목록 필터 `"gpt" in m.id.lower()`의 유연성 부족

LiteLLM 프록시를 통해 접근하는 모델명은 `gpt-5-mini`, `gpt-4o-mini` 등 표준 GPT 이름이 아닐 수 있다. 또한 향후 Claude, Gemini 등 다른 모델을 프록시를 통해 사용하게 되면 필터로 걸러진다.

**수정 방향**: 필터를 적용하되 "gpt가 없는 모델"도 전체 목록에 포함하거나, 필터 조건을 설정 가능하게 만든다.

---

## 잘 된 점

- key-value 단일 테이블 설계로 향후 설정 항목 추가가 용이
- `.env` 기본값 폴백으로 기존 배포 환경 하위 호환 유지
- `api_key_masked` 반환으로 API를 통한 키 직접 노출 방지
- `connection_mode` 분리(openai/proxy)로 두 가지 운용 시나리오를 명확히 구분
- `has_api_key` 플래그로 클라이언트가 키 설정 여부를 별도 조회 없이 확인 가능
- Alembic `downgrade` 경로가 설계에 포함됨
