# Pipeline Control — 코드 리뷰

**리뷰 일자**: 2026-03-09
**리뷰어**: Claude (claude-sonnet-4-6)
**대상 파일**:
- `backend/app/core/settings_store.py`
- `backend/app/api/settings.py`
- `backend/app/rag/pipeline.py`
- `frontend/src/components/SettingsTab.tsx`
- `frontend/src/lib/api.ts`

---

## 전체 평가

**전반적으로 깔끔한 구현.** 설계 문서의 권장안 H-1(verification_mode를 result 이벤트에 포함)도 반영됨. 기존 settings_store 패턴을 잘 재활용했고, none/soft/strict 분기 로직이 명확하게 분리되어 있음.

---

## 이슈

### [H] `run_pipeline()`이 설정값 무시 — LangGraph 경로와 streaming 경로 불일치

**위치**: `pipeline.py` 27번째 줄, 179번째 줄

```python
_MAX_RETRIES = 1  # 하드코딩, settings_store 미사용

def _route_after_verification(state):
    if state.get("retry_count", 0) > _MAX_RETRIES:  # 설정값 아닌 상수 사용
        ...
```

`run_pipeline_streaming()`은 `get_max_retries()`로 DB 설정값을 읽지만, `run_pipeline()`(LangGraph 경로)은 `_MAX_RETRIES = 1` 하드코딩을 사용함.

- 현재 실서비스 경로는 streaming 쪽이므로 즉각적 영향 없음
- 테스트 코드가 `run_pipeline()`을 경유하면 설정 변경이 테스트에 반영되지 않음
- 추후 `run_pipeline()` 사용 코드 추가 시 혼란 원인

---

### [L] `max_retries` 저장값 유효성 검사 없음

**위치**: `settings.py` 67번째 줄

```python
if request.max_retries is not None:
    await set_setting("max_retries", request.max_retries)  # "abc"도 저장 가능
```

`get_max_retries()`에서 `ValueError` 처리로 런타임 안전성은 확보되어 있으나, DB에 잘못된 값이 저장될 수 있음. `verification_mode`는 `("none", "soft", "strict")` 검증이 있는 반면 `max_retries`는 없어 일관성 부족.

**권장 수정**:
```python
if request.max_retries is not None and request.max_retries in ("0", "1", "2"):
    await set_setting("max_retries", request.max_retries)
```

---

## 잘 된 점

- `SETTING_VERIFICATION_MODE`, `SETTING_MAX_RETRIES` 상수로 키 오타 방지
- `_DEFAULTS`에 기본값 중앙 관리
- `get_verification_mode()`, `get_max_retries()` 헬퍼로 타입 안전성 확보
- verification_mode를 result 이벤트에 포함 — 클라이언트가 "검증 안 함"과 "검증 통과" 구분 가능
- `strict` 모드 재생성과 Adaptive RAG 재검색 루프가 중첩되지 않도록 주석으로 명시
- SettingsTab: `strict` 선택 시에만 `max_retries` UI 노출하는 조건부 렌더링
- api.ts: `verification_mode` 타입 정의 추가
