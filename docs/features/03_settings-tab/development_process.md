# 설정 탭 — 개발 프로세스

## 전제 조건

- `qa-history` 피처 완료 후 구현 권장 (page.tsx 탭 구조 공유)
- PostgreSQL 접근 가능 (Alembic 마이그레이션 실행 필요)

---

## 구현 순서

### Step 1. `backend/app/models/app_settings.py` (신규)

SQLAlchemy 모델 정의:

```python
class AppSettings(Base):
    __tablename__ = "app_settings"
    key: Mapped[str] = mapped_column(String(64), primary_key=True)
    value: Mapped[str] = mapped_column(Text, nullable=False)
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now(), nullable=False
    )
```

`backend/app/models/__init__.py`에 import 추가.

---

### Step 2. `backend/alembic/versions/0003_add_app_settings.py` (신규)

```bash
# Alembic 마이그레이션 파일 작성 후 실행
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "cd /app && alembic upgrade head"
```

upgrade/downgrade 상세는 design.md "Alembic" 섹션 참조.

---

### Step 3. `backend/app/core/settings_store.py` (신규)

핵심 모듈:

```
1. _cache: dict[str, str] = {} — in-memory 캐시
2. get_setting(key) — 캐시 우선, DB 폴백, _DEFAULTS 폴백
3. set_setting(key, value) — 캐시 갱신 + DB upsert + _invalidate_openai_clients()
4. get_llm_model() — DB 설정 > .env 폴백
5. get_openai_client_kwargs() — mode에 따라 클라이언트 kwargs 반환
6. _invalidate_openai_clients() — 에이전트 싱글턴 초기화
```

설계 상세는 design.md "settings_store.py" 섹션 참조.

---

### Step 4. `backend/app/api/settings.py` (신규)

```
1. GET /api/settings — 현재 설정 반환 (API 키 마스킹)
2. POST /api/settings — 설정 저장
3. POST /api/settings/models — 모델 목록 조회 (body로 API 키 전달)
```

> **주의**: `GET /api/settings/models` 대신 `POST` 사용. API 키를 query param으로 전달하면 서버 로그에 노출됨.

---

### Step 5. `backend/app/main.py` — 라우터 등록

```python
from app.api.settings import router as settings_router
app.include_router(settings_router)
```

**검증**:
```bash
curl http://localhost:8000/api/settings
curl -X POST http://localhost:8000/api/settings/models -H "Content-Type: application/json" -d '{}'
```

---

### Step 6. 에이전트 모델명 동적화

`analyzer.py`, `generator.py`, `verifier.py` 각각:

```python
# 변경 전
MODEL = "gpt-5-mini"

# 변경 후
from app.core.settings_store import get_llm_model

async def analyze(question: str) -> dict:
    model = await get_llm_model()
    response = await client.chat.completions.create(model=model, ...)
```

> **싱글턴 클라이언트**: `_openai_client` 변수가 있으면 `_invalidate_openai_clients()`에서 초기화 가능하도록 모듈 수준 변수명 유지.

---

### Step 7. `frontend/src/lib/api.ts` — 설정 API 함수 추가

```
1. AppSettings, SaveSettingsRequest 인터페이스 추가
2. getAppSettings(), saveAppSettings(), listModels() 함수 추가
   - listModels(): POST /api/settings/models (body로 키 전달)
```

---

### Step 8. `frontend/src/components/SettingsTab.tsx` (신규)

```
1. mount 시 getAppSettings() 호출 → 현재 설정 표시
2. 연결 방식 라디오 버튼
3. API 키 입력 (마스킹 표시, 변경 시만 전송)
4. 프록시 URL 입력
5. LLM 모델 드롭다운 + "목록 새로고침" 버튼 (POST /api/settings/models)
6. 저장/취소 버튼
```

설계 상세는 design.md "SettingsTab.tsx" 섹션 참조.

---

### Step 9. `frontend/src/app/page.tsx` — 설정 탭 추가

```
1. Tab 타입에 "settings" 추가
2. 탭 헤더에 "설정" 버튼 추가
3. {activeTab === "settings" && <SettingsTab />} 조건부 렌더링
```

---

### Step 10. 버전 업데이트 및 배포

```bash
# backend/app/version.py MINOR 버전 올리기
# 변경된 파일 모두 컨테이너에 복사
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
```

---

## 완료 조건

- [ ] Alembic 마이그레이션 성공 (`app_settings` 테이블 생성)
- [ ] `GET /api/settings` 응답 정상
- [ ] 설정 저장 후 다음 `/api/ask` 요청에 새 모델 적용
- [ ] API 키 변경 후 에이전트가 새 클라이언트 사용 (싱글턴 갱신)
- [ ] `POST /api/settings/models` URL에 키 미노출
- [ ] SettingsTab에서 저장/취소 정상 동작
- [ ] 잘못된 API 키로 "목록 새로고침" 시 오류 메시지 표시 (502 에러 처리)
