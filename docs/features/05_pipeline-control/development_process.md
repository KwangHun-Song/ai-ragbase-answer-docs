# Pipeline Control — 개발 프로세스

## 전제 조건

- **markdown-rendering 완료 후** 구현 권장 (구현 순서 독립적이나, markdown-rendering이 더 단순하므로 먼저 완료)
- **adaptive-rag보다 먼저 구현 필수** — adaptive-rag 재검색 루프가 pipeline-control의 `verification_mode` 분기에 의존
- 기존 `settings_store.py` 패턴(`get_setting`, `set_setting`) 숙지

---

## 구현 순서

### Step 1 & 2 (병렬 가능) — 백엔드 설정 확장

**Step 1. `backend/app/core/settings_store.py` — 신규 설정 키 추가**

```python
SETTING_VERIFICATION_MODE = "verification_mode"
SETTING_MAX_RETRIES = "max_retries"

DEFAULTS = {
    SETTING_VERIFICATION_MODE: "none",
    SETTING_MAX_RETRIES: "0",
}

async def get_verification_mode() -> str: ...
async def get_max_retries() -> int: ...
```

설계 상세는 design.md "settings_store.py" 섹션 참조.

**검증**:
```bash
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
import asyncio
from app.core.database import init_engine
async def test():
    await init_engine()
    from app.core.settings_store import get_verification_mode, get_max_retries
    mode = await get_verification_mode()
    retries = await get_max_retries()
    print(f'mode={mode}, retries={retries}')
    assert mode == 'none', f'기본값 오류: {mode}'
    assert retries == 0, f'기본값 오류: {retries}'
    print('OK')
asyncio.run(test())
"
```

**Step 2. `backend/app/api/settings.py` — ALLOWED_SETTINGS 확장**

```python
ALLOWED_SETTINGS = {
    ...,
    "verification_mode",
    "max_retries",
}
```

설계 상세는 design.md "api/settings.py" 섹션 참조.

---

### Step 3. `backend/app/rag/pipeline.py` — verification_mode 분기

`run_pipeline_streaming()`에 모드 분기 추가:
- `none`: Verifier 호출 생략, `verification_passed = True`
- `soft`: Verifier 실행하되 answer 유지, `verification_passed` 기록만
- `strict`: 기존 루프 그대로 (단, `max_retries` 설정값 사용)
- result 이벤트에 `verification_mode` 필드 추가

설계 상세는 design.md "pipeline.py" 섹션 참조.

**검증**:
```bash
# none 모드 테스트 — verifying 이벤트 없어야 함
curl -s -N -X POST http://localhost:8000/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"연차에 대해 알려줘"}' | grep "event:"
# 출력: event: status (analyzing/retrieving/generating), event: token..., event: sources, event: done
# "verifying" stage가 없어야 함
```

---

### Step 4. `frontend/src/components/SettingsTab.tsx` — 검증 모드 UI

검증 모드 선택 섹션 추가:
- `<select>` 드롭다운: none / soft / strict
- `strict` 선택 시에만 `max_retries` 드롭다운 표시 (조건부 렌더링)
- soft 모드 설명: "검증하되 답변에 영향 없음 (느림, 모니터링용)"

설계 상세는 design.md "SettingsTab.tsx" 섹션 참조.

---

### Step 5. 통합 테스트

```
1. Settings 탭에서 모드 변경 → 저장 → 다시 질문
   - none: verifying 단계 없이 빠르게 답변 출력
   - strict: verifying 단계 표시 + 기존 동작
2. soft 모드에서 검증 실패 시 "검증 미통과" 경고 표시 확인
3. strict 선택 시에만 max_retries 옵션 표시 확인
4. 설정 저장 후 컨테이너 재시작 없이 즉시 적용되는지 확인
```

---

### Step 6. 버전 업데이트 및 배포

```bash
# backend/app/version.py MINOR 버전 올리기 (기능 추가)
# 바인드 마운트이므로 파일 수정 즉시 반영
# pycache 정리 후 컨테이너 재시작
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
docker compose restart backend
```

---

## 설계 검증

| 설계 항목 | 태스크 반영 여부 | 비고 |
|-----------|-----------------|------|
| SETTING_VERIFICATION_MODE 상수 | ✅ Step 1 | 기본값 "none" |
| get_verification_mode() 헬퍼 | ✅ Step 1 | |
| get_max_retries() 헬퍼 | ✅ Step 1 | ValueError 처리 포함 |
| ALLOWED_SETTINGS 확장 | ✅ Step 2 | |
| pipeline.py none 모드 분기 | ✅ Step 3 | Verifier 생략 |
| pipeline.py soft 모드 분기 | ✅ Step 3 | answer 유지 |
| pipeline.py strict 모드 분기 | ✅ Step 3 | 기존 동작 + max_retries 설정값 |
| result 이벤트 verification_mode 필드 | ✅ Step 3 | [H-1] 리뷰 반영 |
| SettingsTab 검증 모드 UI | ✅ Step 4 | |
| soft 선택 시 설명 명확화 | ✅ Step 4 | [M-1] 리뷰 반영 |
| strict 시에만 max_retries 노출 | ✅ Step 4 | 조건부 렌더링 |
| Adaptive RAG 상호작용 정책 | ✅ design.md 알려진 제한사항 | 구현 시 주석 명시 |

**설계 불일치 없음 — 모든 설계 항목이 태스크에 반영됨.**

---

## 완료 조건

- [ ] `get_verification_mode()` 기본값 `"none"` 반환 확인
- [ ] `none` 모드에서 SSE 응답에 `"verifying"` 이벤트 없음
- [ ] `strict` 모드에서 기존 Verifier 동작 그대로 유지
- [ ] Settings UI에서 모드 변경 → 즉시 반영 확인
- [ ] `strict` 선택 시에만 max_retries 옵션 표시
- [ ] result 이벤트에 `verification_mode` 필드 포함
- [ ] 기존 테스트 통과 (`verification_passed` 동작 영향 확인)
