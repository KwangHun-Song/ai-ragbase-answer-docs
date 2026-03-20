# 설정 탭 — 설계 검증

---

## 검증 요약

| 항목 | 결과 |
|------|------|
| 이전 리뷰 이슈 반영 | **6/6 해결** |
| 컨셉 → 설계 일관성 | **불일치 1건 (중간)** |
| 설계 → 개발 프로세스 일관성 | **양호** |
| 완료 조건 충분성 | **미흡 1건** |
| 구현 착수 가능 여부 | **가능 (주의사항 확인 필요)** |

---

## 1. 이전 리뷰 이슈 반영 검증

| 이슈 | 내용 | 반영 여부 |
|------|------|-----------|
| H-1 | 싱글턴 클라이언트 캐싱으로 설정 변경 미반영 | ✅ `_invalidate_openai_clients()`로 즉시 초기화 설계 |
| H-2 | GET /api/settings/models에서 API 키 쿼리 파라미터 노출 | ✅ POST /api/settings/models로 변경, body로 전달 |
| M-1 | get_setting() 매 호출마다 DB 조회 | ✅ `_cache` in-memory 캐시 추가 |
| M-2 | API 키 평문 저장 위험 범위 미명시 | ✅ 알려진 제한사항에 "DB 접근 권한 보유 내부 인원에게 노출 가능" 명시 |
| M-3 | `_DEFAULTS["llm_model"]: None` 불명확 | ✅ design.md에서 `_DEFAULTS`에서 제거하고 주석으로 의도 명시 |
| L-1 | 모델 필터 `"gpt" in m.id.lower()` 유연성 부족 | ✅ 전체 모델 반환 + gpt 계열 우선 정렬로 변경 |

---

## 2. 컨셉 → 설계 불일치

### [M] concept.md 동작 흐름에 GET 방식 잔존

**concept.md 동작 흐름**:
```
[사용자] API 키 입력 → "모델 불러오기" 클릭
  → GET /api/settings/models?base_url=...&api_key=...
```

**design.md 실제 구현**: `POST /api/settings/models` (body로 API 키 전달).

리뷰 H-2 반영 후 design.md는 올바르게 POST로 수정됐지만 concept.md가 업데이트되지 않았다. 두 문서를 동시에 읽는 개발자에게 혼란을 줄 수 있다.

**수정 방향**: concept.md 동작 흐름에서 `GET /api/settings/models?...` → `POST /api/settings/models (body로 키 전달)`로 수정.

---

## 3. 설계 → 개발 프로세스 일관성

### [M] 에이전트 클라이언트 재생성 흐름 불완전

`_invalidate_openai_clients()`가 에이전트의 `_openai_client = None`을 설정하는 것은 설계에 명시되어 있다. 그러나 에이전트가 `_openai_client`가 None일 때 새로 생성하는 로직이 design.md에 설명되어 있지 않다.

현재 에이전트가 다음 패턴을 이미 사용하고 있는지 확인 필요:
```python
def _get_client():
    global _openai_client
    if _openai_client is None:
        _openai_client = openai.AsyncOpenAI(**get_openai_client_kwargs())
    return _openai_client
```

이 패턴이 없으면 `_openai_client = None` 초기화 후 다음 LLM 호출 시 `NoneType has no attribute 'chat'` 오류가 발생한다. development_process.md Step 6에 "모듈 수준 변수명 유지"만 언급되어 있고 재생성 로직은 설명이 없다.

**수정 방향**: design.md에 에이전트 `_get_client()` 헬퍼 패턴을 명시하거나 기존 에이전트 코드에 이미 존재함을 확인하고 기재.

### 설계 ↔ 개발 프로세스 전체 일관성: 양호

Step 1~10의 구현 순서가 설계 아키텍처와 일치한다.

---

## 4. 신규 발견 이슈

### [M] `set_setting()` — DB 실패 시 캐시-DB 불일치

design.md 코드:
```python
async def set_setting(key: str, value: str) -> None:
    _cache[key] = value          # 1. 캐시 먼저 업데이트
    _invalidate_openai_clients() # 2. 클라이언트 무효화
    async with get_session_ctx() as session:
        await session.execute(pg_insert(...).on_conflict_do_update(...))
        await session.commit()   # 3. DB 저장 (실패 가능)
```

DB 저장 실패(네트워크 오류, PostgreSQL 다운 등) 시 캐시는 새 값으로, DB는 이전 값으로 불일치 상태가 된다. 재시작 후 DB에서 로드하면 이전 값이 복원되어 설정이 "사라진" 것처럼 보인다.

**수정 방향**: 캐시 업데이트를 DB 저장 성공 후로 이동하거나, 실패 시 캐시 롤백:
```python
old_value = _cache.get(key)
try:
    # DB 저장
    _cache[key] = value
except Exception:
    if old_value is not None:
        _cache[key] = old_value
    else:
        _cache.pop(key, None)
    raise
```

### [M] `get_openai_client_kwargs()` 사용처 불명확

`get_openai_client_kwargs()`가 settings_store.py에 정의되어 있으나, 에이전트에서 실제로 이 함수를 호출하는지 design.md에 명시되지 않았다. development_process.md Step 6의 에이전트 변경 예시는 `get_llm_model()`만 사용한다.

API 키/프록시 URL 변경이 에이전트에 실제로 적용되려면:
1. `set_setting()` → `_invalidate_openai_clients()` → `_openai_client = None`
2. 다음 LLM 호출 시 `_get_client()` → `get_openai_client_kwargs()`로 새 설정 읽기

이 흐름이 완결되려면 에이전트의 `_get_client()` 내에서 `get_openai_client_kwargs()`를 호출해야 하는데, 이 부분이 설계에 누락되어 있다.

### [L] API 키 삭제 방법 미제공

`POST /api/settings`에서 `api_key`가 빈 문자열이면 저장하지 않는다 (`if request.api_key:`). 한 번 저장된 API 키를 지우는 방법이 없다. 사용 시나리오(키 로테이션, 삭제)에서 불편하다.

**수정 방향**: 알려진 제한사항에 "API 키는 빈 문자열로 덮어쓰기 불가. 삭제 기능 미포함"으로 명시.

### [L] `_cache` 멀티 워커 환경 비호환

`_cache`는 모듈 수준 dict로, 단일 프로세스 내에서만 공유된다. gunicorn 멀티 워커 배포 시 각 워커가 별도 캐시를 가져 설정 변경이 모든 워커에 즉시 반영되지 않는다. 현재 uvicorn 단일 프로세스 환경에서는 문제없으며, 알려진 제한사항에 이미 명시할 여지가 있다.

---

## 5. 완료 조건 충분성 검토

development_process.md 완료 조건:
- [x] Alembic 마이그레이션 성공 — 명확
- [x] `GET /api/settings` 응답 정상 — 명확
- [x] 설정 저장 후 다음 /api/ask에 새 모델 적용 — 명확
- [x] API 키 변경 후 에이전트가 새 클라이언트 사용 — **에이전트 `_get_client()` 패턴 확인 필요**
- [x] `POST /api/settings/models` URL에 키 미노출 — 명확
- [x] SettingsTab 저장/취소 동작 — 명확

**누락된 조건**:
- "잘못된 API 키 입력 시 모델 목록 조회 실패 오류 메시지 표시" — concept.md 비기능 요구사항에 있으나 완료 조건에 없음

---

## 6. 구현 착수 조건

**착수 가능**: 단, 아래 항목 선행 확인 필요:

1. **에이전트 `_get_client()` 패턴 확인** — `analyzer.py`, `generator.py`, `verifier.py`에서 `_openai_client is None`일 때 재생성하는 로직 존재 여부. 없으면 Step 6 구현 범위에 추가 필요.
2. **concept.md 동작 흐름 GET → POST 수정** (문서 정합성)
3. `qa-history` 피처 완료 후 구현 권장 (page.tsx 탭 구조 공유)
