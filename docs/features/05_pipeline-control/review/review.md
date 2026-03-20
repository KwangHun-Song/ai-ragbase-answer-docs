# Pipeline Control — 리뷰

**리뷰 일자**: 2026-03-09
**리뷰어**: Claude (claude-sonnet-4-6)
**대상 문서**: concept.md, design.md
**구현 상태**: ❌ 미구현 (strict 모드 하드코딩)

---

## 현재 코드 상태

| 파일 | 상태 |
|------|------|
| `rag/pipeline.py` | `_MAX_RETRIES = 1` 하드코딩, 항상 Verifier 실행 (strict 고정) |
| `core/settings_store.py` | `verification_mode`, `max_retries` 키 없음 |
| `api/settings.py` | `ALLOWED_SETTINGS`에 두 키 없음 |
| `components/SettingsTab.tsx` | 검증 모드 UI 없음 |

---

## 설계 품질 평가

**세 피처 중 가장 임팩트가 크고 변경 범위가 명확한 설계**. 현재 실제 문제(Verifier 과도 거부 → 빈 답변, 응답 지연)를 직접 해결하며, 기존 settings_store 패턴을 재활용해 코드 변경이 최소화됨.

### 잘 된 점

- 현재 문제(Verifier 과도 거부 → 빈 답변)를 정확히 짚고 있음
- `none` / `soft` / `strict` 3단계 모드로 점진적 품질 제어 가능
- 기본값을 `none`으로 변경 — 즉각적인 응답 속도 개선 (LLM 호출 1~2회 감소)
- 기존 `settings_store.get_setting()` / `set_setting()` 패턴 그대로 재활용
- `ALLOWED_SETTINGS`에만 키 추가하면 되는 간단한 API 확장
- `strict` 선택 시에만 `max_retries` UI를 노출하는 조건부 렌더링 — 깔끔한 UX

---

## 검토 의견

### [H-1] `verification_passed: True` (none 모드)의 의미 모호성

```python
# 설계 — none 모드
if verification_mode == "none":
    state["verification_passed"] = True  # 검증 안 했는데 통과로 표시
```

**문제**: 검증을 수행하지 않았음에도 `verification_passed: true`를 반환하면 클라이언트 입장에서 "검증 통과"로 오해할 수 있음. 특히 `soft` 모드와 비교했을 때 `none` 모드가 오히려 더 신뢰도 높은 것처럼 보이는 역설.

**권장안 A (하위 호환)**: `verification_passed: true`를 그대로 유지하되, `result` 이벤트에 `verification_mode` 필드를 함께 반환해 클라이언트가 맥락을 파악할 수 있게 함.
```python
yield {
    "type": "result",
    "verification_mode": verification_mode,   # ← 추가
    "verification_passed": state.get("verification_passed", True),
    ...
}
```

**권장안 B**: `verification_passed: None`으로 반환하나, 프론트엔드 타입 및 기존 동작 변경 필요.

현 단계에서는 **권장안 A**가 변경 최소화 측면에서 적절.

---

### [M-1] `soft` 모드의 실용성 재검토

```
soft 모드: 검증하되 실패해도 원본 답변 출력 + "검증 미통과" 경고 표시
```

**문제**: `soft` 모드에서 Verifier LLM 호출이 발생해 약 20~50초 추가 대기가 생기는데, 결과가 답변에 영향을 주지 않으므로 사용자 경험 대비 비용이 큼. "검증 미통과" 경고가 표시되어도 사용자가 취할 수 있는 행동이 없으면 혼란만 유발.

**권장**: `soft` 모드는 내부 품질 모니터링 목적으로만 활용하고, Settings UI에서는 설명을 "검증하되 답변에 영향 없음 (느림, 모니터링용)"으로 명시하여 일반 사용자가 혼동하지 않도록 안내.

---

### [L-1] `max_retries` DB 저장값 타입 안전성

```python
# 설계
async def get_max_retries() -> int:
    val = await get_setting(SETTING_MAX_RETRIES)
    try:
        return int(val or DEFAULTS[SETTING_MAX_RETRIES])
    except ValueError:
        return 0
```

설계가 `ValueError` 처리를 포함하고 있어 기본적인 안전성은 갖췄음. 다만 `max_retries`가 `none`/`soft` 모드에서는 무시된다는 점을 pipeline.py 코드 주석에 명시하면 유지보수 시 혼란 방지 가능.

---

### [L-2] Adaptive RAG 재검색 루프와의 상호작용 미정의

Adaptive RAG 설계에서 `_MAX_RETRIEVAL_ATTEMPTS = 2` 재검색 루프가 추가될 예정. Pipeline Control의 `strict` 모드 + Adaptive RAG 재검색이 동시에 활성화되면:

```
재검색(2회) × 재생성(max_retries+1회) × Verifier(2회) = 최대 8회 LLM 호출
```

현재 설계 문서에서 이 조합에 대한 언급이 없음.

**권장**: Adaptive RAG 구현 시 두 루프의 상한을 명확히 정의하거나, `strict` 모드에서는 재검색을 비활성화하는 정책 결정 필요.

---

## 구현 시 체크리스트

- [ ] `settings_store.py`에 `SETTING_VERIFICATION_MODE`, `SETTING_MAX_RETRIES` 상수 정의
- [ ] `get_verification_mode()`, `get_max_retries()` 헬퍼 함수 추가
- [ ] `api/settings.py` `ALLOWED_SETTINGS`에 두 키 추가
- [ ] `pipeline.py` `run_pipeline_streaming()`에 `verification_mode` 분기 로직 추가
- [ ] `none` 모드: Verifier 호출 생략
- [ ] `soft` 모드: Verifier 실행하되 answer 유지, `verification_passed` 기록만
- [ ] `strict` 모드: 기존 루프 그대로 (단, `max_retries` 설정값 사용)
- [ ] result 이벤트에 `verification_mode` 필드 추가 (권장안 A)
- [ ] `SettingsTab.tsx`에 검증 모드 선택 `<select>` 추가
- [ ] `strict` 선택 시에만 `max_retries` `<select>` 표시
- [ ] `soft` 모드 경고 문구 UI 추가 (`PipelineProgress` 또는 답변 하단)
- [ ] 기존 테스트에서 `verification_passed` 동작 영향 확인
