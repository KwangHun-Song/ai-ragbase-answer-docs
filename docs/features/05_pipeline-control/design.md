# Pipeline Control — 설계 문서

## 현재 상태 진단

```python
# pipeline.py 현재
_MAX_RETRIES = 1  # 하드코딩

# run_pipeline_streaming() 내부
for attempt in range(_MAX_RETRIES + 1):          # 항상 Verifier 실행
    ...
    yield {"type": "status", "stage": "verifying", ...}
    valid, feedback_msg = await verify(...)       # 매번 LLM 호출 (~20~50초)
    if valid:
        break
    # 실패 시 재생성 → 또 Verifier → 최대 2회 LLM 호출 (Generator + Verifier × 2)
```

**문제**: Verifier가 과도하게 거부하거나 latency가 길어지는 경우가 발생함.
기본값을 `none`으로 변경하여 즉시 답변을 출력하고, 필요 시 설정으로 활성화한다.

---

## 아키텍처 변경 전후

```
[현재 — strict 고정]
Generator → Verifier → (실패 시) Generator 재실행 → Verifier → 출력
LLM 호출: 최소 2회, 최대 4회

[변경 후 — none 기본값]
Generator → 즉시 출력
LLM 호출: 1회 (응답 시간 ~2~5초 단축)

[soft 모드]
Generator → Verifier (검증 실패해도 원본 출력, 경고 플래그만 반환)
LLM 호출: 2회 (Verifier 결과 반영 안 함)

[strict 모드 — 기존 동작]
Generator → Verifier → (실패 시) Generator 재실행 → Verifier → 출력
LLM 호출: 최소 2회, 최대 4회
```

---

## 백엔드 설계

### 1. settings_store.py — 신규 설정 키 정의

기존 `get_setting()` / `set_setting()` 함수를 그대로 사용한다.
신규 키를 상수로 정의하고 기본값을 명시한다.

```python
# settings_store.py에 추가

SETTING_VERIFICATION_MODE = "verification_mode"   # "none" | "soft" | "strict"
SETTING_MAX_RETRIES = "max_retries"               # "0" | "1" | "2"

DEFAULTS: dict[str, str] = {
    SETTING_VERIFICATION_MODE: "none",   # 기본값: 검증 없이 즉시 출력
    SETTING_MAX_RETRIES: "0",
}

async def get_verification_mode() -> str:
    """현재 검증 모드 반환. DB 미설정 시 'none' 반환."""
    return (await get_setting(SETTING_VERIFICATION_MODE)) or DEFAULTS[SETTING_VERIFICATION_MODE]

async def get_max_retries() -> int:
    """최대 재시도 횟수 반환. DB 미설정 시 0 반환."""
    val = await get_setting(SETTING_MAX_RETRIES)
    try:
        return int(val or DEFAULTS[SETTING_MAX_RETRIES])
    except ValueError:
        return 0
```

### 2. pipeline.py — verification_mode 분기

`run_pipeline_streaming()`에서 모드에 따라 Verifier 실행 여부를 결정한다.

```python
async def run_pipeline_streaming(
    question: str,
    space_key: str | None = None,
) -> AsyncGenerator[dict, None]:

    from app.core.settings_store import get_verification_mode, get_max_retries

    verification_mode = await get_verification_mode()  # "none" | "soft" | "strict"
    max_retries = await get_max_retries()

    state: PipelineState = {
        "question": question,
        "space_key": space_key,
        "retry_count": 0,
    }

    # Analyzer, Retriever 기존과 동일...

    # Generator 실행
    yield {"type": "status", "stage": "generating", "message": "답변을 생성하고 있습니다...", "strategy": None}
    full_answer = ""
    async for token in generate_stream(...):
        full_answer += token
        yield {"type": "token", "content": token}

    state["answer"] = full_answer
    sources = await extract_sources(...)
    state["sources"] = sources

    # ── 검증 모드 분기 ──────────────────────────────────────────────
    if verification_mode == "none":
        # 검증 없이 즉시 출력
        state["verification_passed"] = True

    elif verification_mode == "soft":
        # 검증하되 실패해도 원본 답변 유지
        yield {"type": "status", "stage": "verifying", "message": "답변을 검증하고 있습니다...", "strategy": None}
        valid, _ = await verify(question, full_answer, sources, state.get("retrieved_chunks", []))
        state["verification_passed"] = valid
        # 실패해도 answer는 유지 (경고만 반환)

    elif verification_mode == "strict":
        # 기존 동작: 실패 시 재생성
        for attempt in range(max_retries + 1):
            if attempt > 0:
                yield {"type": "status", "stage": "retry", "message": "답변을 개선하고 있습니다...", "strategy": None}
                full_answer = ""
                async for token in generate_stream(..., feedback=state.get("validation_feedback")):
                    full_answer += token
                    yield {"type": "token", "content": token}
                state["answer"] = full_answer
                sources = await extract_sources(...)
                state["sources"] = sources

            yield {"type": "status", "stage": "verifying", "message": "답변의 정확성을 검증하고 있습니다...", "strategy": None}
            valid, feedback = await verify(question, full_answer, sources, state.get("retrieved_chunks", []))
            state["verification_passed"] = valid
            state["validation_feedback"] = feedback
            if valid:
                break

    # [H-1] verification_mode를 함께 반환 — 클라이언트가 "검증 안 함"과 "검증 통과"를 구분 가능
    yield {
        "type": "result",
        "sources": state.get("sources", []),
        "search_strategy": state.get("search_strategy", ""),
        "verification_passed": state.get("verification_passed", True),
        "verification_mode": verification_mode,   # "none" | "soft" | "strict"
    }
```

### 3. api/settings.py — 신규 설정 항목 노출

기존 Settings API에서 `verification_mode`와 `max_retries`를 읽고 쓸 수 있도록 허용한다.

```python
ALLOWED_SETTINGS = {
    "openai_api_key",
    "openai_base_url",
    "connection_mode",
    "llm_model",
    "verification_mode",   # ← 추가
    "max_retries",         # ← 추가
}
```

---

## 프론트엔드 설계

### SettingsTab.tsx — 검증 모드 선택 UI

기존 SettingsTab에 검증 모드 선택 섹션을 추가한다.

```tsx
{/* 기존 API 설정 섹션 아래에 추가 */}
<section>
  <h3 className="text-sm font-semibold text-gray-700 mb-2">파이프라인 설정</h3>

  <div className="space-y-3">
    <div>
      <label className="block text-xs text-gray-500 mb-1">답변 검증 모드</label>
      <select
        value={verificationMode}
        onChange={(e) => setVerificationMode(e.target.value)}
        className="w-full rounded border border-gray-300 px-3 py-2 text-sm"
      >
        <option value="none">검증 안 함 (빠름, 기본값)</option>
        <option value="soft">소프트 검증 (검증하되 답변에 영향 없음, 느림, 모니터링용)</option>
        <option value="strict">엄격 검증 (실패 시 재생성)</option>
      </select>
      <p className="text-xs text-gray-400 mt-1">
        검증 안 함: 가장 빠른 응답. 검증 과정 없이 첫 답변을 즉시 출력합니다.
      </p>
    </div>

    {verificationMode === "strict" && (
      <div>
        <label className="block text-xs text-gray-500 mb-1">최대 재생성 횟수</label>
        <select
          value={maxRetries}
          onChange={(e) => setMaxRetries(e.target.value)}
          className="w-full rounded border border-gray-300 px-3 py-2 text-sm"
        >
          <option value="0">0회 (재생성 없음)</option>
          <option value="1">1회</option>
          <option value="2">2회</option>
        </select>
      </div>
    )}
  </div>
</section>
```

**상태 관리 및 저장**: 기존 Settings 저장 흐름(`PATCH /api/settings`)을 그대로 사용한다.

### PipelineProgress.tsx — soft 모드 검증 실패 표시

`soft` 모드에서 Verifier가 실패하면 `verification_passed: false`가 반환된다.
이를 UI에서 경고로 표시한다.

```tsx
{/* 답변 하단에 조건부 표시 */}
{!verificationPassed && verificationMode !== "none" && (
  <p className="text-xs text-amber-600 mt-2">
    ⚠️ 이 답변은 검증을 통과하지 못했습니다. 내용을 직접 확인해 주세요.
  </p>
)}
```

---

## 디렉토리 구조 변경

```
backend/app/
  core/
    settings_store.py     ← SETTING_VERIFICATION_MODE, get_verification_mode() 추가
  rag/
    pipeline.py           ← verification_mode 분기 로직
  api/
    settings.py           ← ALLOWED_SETTINGS에 두 키 추가

frontend/src/
  components/
    SettingsTab.tsx       ← 검증 모드 선택 UI 추가
  lib/
    api.ts                ← verification_passed 응답 필드 활용 (이미 구현됨)
```

---

## 알려진 제한사항

| 항목 | 내용 |
|------|------|
| 기존 동작 변경 | 기본값이 `strict` → `none`으로 바뀜. 기존 사용자는 Settings에서 `strict`로 복원 가능. |
| soft 모드 verifying 단계 표시 | soft 모드에서도 PipelineProgress에 "검증 중" 단계가 표시됨. 사용자가 추가 대기 시간을 인지할 수 있음. |
| max_retries 범위 | `none`/`soft` 모드에서는 max_retries 무시. UI에서 `strict` 선택 시에만 표시. pipeline.py 코드 주석으로 명시 필요. |
| **[L-2] Adaptive RAG 재검색과의 상호작용** | `strict` 모드 + Adaptive RAG 재검색 동시 활성화 시 최대 `재검색(2회) × 재생성(max_retries+1회)` LLM 호출 가능. **정책**: Adaptive RAG 재검색은 Generator 실행 전 단계에서만 수행하며, `strict` 모드에서도 재검색은 최대 1회로 제한. 두 루프가 중첩되지 않도록 pipeline.py에서 명시적으로 제어. |
