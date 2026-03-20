# AI 파이프라인 진행 상황 실시간 표시 — 설계 검증

---

## 검증 요약

| 항목 | 결과 |
|------|------|
| 이전 리뷰 이슈 반영 | **5/5 해결** |
| 컨셉 → 설계 일관성 | **경미한 불일치 1건** |
| 설계 → 개발 프로세스 일관성 | **양호** |
| 완료 조건 충분성 | **양호** |
| 구현 착수 가능 여부 | **가능 (조건부)** |

---

## 1. 이전 리뷰 이슈 반영 검증

| 이슈 | 내용 | 반영 여부 |
|------|------|-----------|
| H-1 | LiteLLM stream=True 미검증 | ✅ development_process.md에 검증 스크립트 포함, design.md에 폴백 계획 명시 |
| H-2 | extract_sources() 구현 방식 미명시 | ✅ design.md에 "LLM 호출 없이 chunks에서 직접 추출" 명시 |
| M-1 | retry 시 setAnswer("") 처리 누락 | ✅ design.md onStatus 코드에 `setAnswer("")` + `setCompletedStages(new Set())` 명시 |
| M-2 | Verifier 대기 중 UX 모호성 | ✅ design.md 알려진 제한사항에 opacity:0.5 + 배너 명시, development_process.md Step 6 반영 |
| M-3 | completedStages "retry" edge case | ✅ design.md onStatus에 retry 분기 별도 처리 명시 |

---

## 2. 컨셉 → 설계 불일치

### [M] concept.md `thinking` 이벤트 미반영

**concept.md 기술 내용**:
> "Analyzer/Verifier 사고 과정을 `thinking` 이벤트로 전송한다."

**design.md 실제 구현**: `thinking` 이벤트가 없다. Analyzer/Verifier 결과는 `status` 이벤트로 처리한다.

concept.md에서 이미 `thinking` 이벤트 대신 `status` 이벤트를 사용하는 것이 합리적임을 설명하고 있으나, 앞부분의 언급이 삭제되지 않아 모순이 남아 있다. 구현 방향(status 이벤트)은 올바르나 concept.md 정리가 필요하다.

---

## 3. 설계 → 개발 프로세스 일관성

### [L] Verifier 대기 중 opacity 처리 미반영 (design.md)

design.md 알려진 제한사항에 "답변 영역에 opacity:0.5 + 배너 표시"를 명시했으나, page.tsx 코드 예시에는 해당 처리 코드가 없다. development_process.md Step 6에는 `currentStage === "verifying"` 조건으로 opacity 처리가 언급되어 있다. 설계 코드와 개발 프로세스 설명이 불일치하므로 구현 시 개발자가 두 문서를 모두 확인해야 한다.

**수정 방향**: design.md page.tsx 예시 코드에 아래 추가:
```typescript
// Verifier 대기 중 시각적 피드백
const isVerifying = currentStage === "verifying";
// 답변 영역: className에 isVerifying ? "opacity-50" : "" 추가
// + "검증 중 — 답변이 변경될 수 있습니다" 배너 조건부 렌더링
```

### [L] 루프 외부 `full_answer = ""` 초기화 중복

design.md pipeline.py 코드:
```python
full_answer = ""       # ← 루프 외부
for attempt in ...:
    full_answer = ""   # ← 루프 내부에도 존재
```

루프 외부의 초기화는 불필요하다. 실행상 문제는 없으나, 독자에게 혼란을 줄 수 있다.

---

## 4. 신규 발견 이슈

### [M] `_log_question` 호출 위치 — 연결 중단 시 미기록 위험

**design.md ask.py 코드**:
```python
async def event_generator():
    try:
        ...
        async for event in run_pipeline_streaming(...):
            yield ...
        yield {"event": "done", ...}
        elapsed_ms = ...
        await _log_question(...)   # ← 모든 yield 이후
    except Exception:
        ...
```

SSE generator 특성상 `_log_question()`은 클라이언트가 `done` 이벤트를 수신한 후에야 실행된다. 클라이언트가 중간에 연결을 끊으면(브라우저 닫기, 네트워크 오류 등) `_log_question()`이 호출되지 않아 답변이 DB에 기록되지 않는다.

기존 구현에서도 동일한 패턴이었다면 새로운 문제는 아니지만, 문서에 명시할 필요가 있다.

**수정 방향**: 알려진 제한사항 테이블에 추가:
> "로그 기록 시점: 클라이언트가 연결 중단 시 QuestionLog가 저장되지 않을 수 있음"

### [L] `state["retry_count"]` 의미 불명확

design.md:
```python
state["retry_count"] = attempt + (0 if valid else 1)
```

`attempt`(0-based)와 `retry_count` 간 계산이 문서에 설명 없이 등장한다. 검증 성공 시 attempt=0이면 retry_count=0, 실패 완료 시 `_MAX_RETRIES+1`이 된다. 이 값이 어디서 사용되는지(QuestionLog 저장 시?) design.md에 명시되지 않았다.

---

## 5. 완료 조건 충분성 검토

development_process.md 완료 조건:
- [x] LiteLLM stream=True 검증 — **필수 선행 조건으로 적절**
- [x] 진행 단계 순서 표시 — 명확
- [x] 토큰 실시간 표시 — 명확
- [x] Verifier 대기 중 피드백 — 명확
- [x] retry 시 답변 초기화 — 명확
- [x] `_split_into_chunks` / `_split_into_paragraphs` 완전 제거 — 명확
- [x] 기존 테스트 통과 — **단위 테스트 및 E2E 테스트 범위 미명시**

**추가 제안**: "E2E 테스트: Playwright로 `event: status` 이벤트 수신 여부 확인" 항목 추가.

---

## 6. 구현 착수 조건

**착수 가능**: 단, 아래 전제 조건 선행 필수:
1. **LiteLLM stream=True 검증 스크립트 실행** — 결과에 따라 폴백 구현 여부 결정
2. `ui-ux-improvements` 피처 완료 후 구현 (ask.py `_split_into_paragraphs` 제거 연계)
3. concept.md의 `thinking` 이벤트 언급 정리 (문서 정합성)
