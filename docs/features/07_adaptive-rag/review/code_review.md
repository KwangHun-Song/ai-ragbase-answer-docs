# Adaptive RAG — 코드 리뷰

**리뷰 일자**: 2026-03-09
**리뷰어**: Claude (claude-sonnet-4-6)
**대상 파일**:
- `backend/app/rag/agents/analyzer.py`
- `backend/app/rag/agents/generator.py`
- `backend/app/rag/pipeline.py`

---

## 전체 평가

**설계 리뷰 권장사항 두 가지 모두 반영됨.** `_is_insufficient()`에 길이 휴리스틱 추가(H-1 대응), `_build_fallback_query()`를 expanded_query 기반으로 보강(H-2 대응). 재검색과 strict 모드 재생성의 중첩을 방지하는 설계도 명확하게 주석으로 설명됨.

---

## 이슈

### [H] 재검색 시 이미 전송된 토큰 취소 불가 — UX 문제

**위치**: `pipeline.py` 277~283번째 줄

```python
if _is_insufficient(full_answer) and retrieval_attempt < _MAX_RETRIEVAL_ATTEMPTS - 1:
    state["expanded_query"] = _build_fallback_query(state)
    continue  # ← 이미 yield된 토큰은 클라이언트에 전송 완료 상태
```

재검색이 트리거되면 클라이언트는 첫 번째 답변의 불완전한 토큰을 이미 화면에 표시한 상태에서 새 토큰 스트림이 이어짐. 사용자에게 첫 답변 잔재 + 새 답변이 연속으로 보이는 혼란스러운 화면이 나타날 수 있음.

**단기 완화 방법**:
재검색 직전 `{"type": "reset"}` 이벤트를 yield하여 프론트엔드가 답변 버퍼를 초기화하게 처리.

```python
if _is_insufficient(full_answer) and retrieval_attempt < _MAX_RETRIEVAL_ATTEMPTS - 1:
    yield {"type": "reset"}   # ← 추가: 프론트엔드 버퍼 초기화 신호
    state["expanded_query"] = _build_fallback_query(state)
    continue
```

프론트엔드 `api.ts`에서 `reset` 이벤트 수신 시 `setAnswer("")` 처리 필요.

---

### [L] `analyzer.py` docstring 미업데이트

**위치**: `analyzer.py` 70~72번째 줄

```python
    Returns:
        {"strategy": str, "keywords": list[str], "intent": str} 형태의 딕셔너리.
        # ← expanded_query 누락
```

실제 반환값에는 `expanded_query`가 추가됐지만 docstring이 구버전 그대로.

**권장 수정**:
```python
    Returns:
        {"strategy": str, "keywords": list[str], "intent": str,
         "expanded_query": str} 형태의 딕셔너리.
```

---

### [L] `_SYSTEM_PROMPT` (비스트리밍) 자기질문 프롬프트 미적용

**위치**: `generator.py` 19~32번째 줄

`_SYSTEM_PROMPT_STREAM`에는 자기질문 추론 지시와 구조화 마크다운 지시가 추가됐으나, 비스트리밍용 `_SYSTEM_PROMPT`는 구버전 그대로.

- 현재 실서비스는 streaming 경로만 사용하므로 즉각적 영향 없음
- 테스트 코드가 `generate()`를 직접 호출하면 실제 동작과 다른 결과 반환
- `_SYSTEM_PROMPT`도 동일한 추론/마크다운 지시로 동기화 권장

---

## 잘 된 점

- `_is_insufficient()`: 패턴 매칭 + 길이 휴리스틱(`len < 100`) 병행으로 미감지 케이스 보완
- `_build_fallback_query()`: `expanded_query` 기반에 `keywords[:3]` 보강 — 설계 리뷰 H-2 반영
  ```python
  extra = " ".join(k for k in keywords[:3] if k not in expanded)
  return f"{expanded} {extra}".strip()
  ```
- 재검색 루프와 strict 재생성 루프가 중첩되지 않도록 구조적으로 분리 (재검색은 Generator 전 단계에서만)
- `PipelineState`에 `keywords`, `intent` 필드도 함께 노출 — 향후 디버깅 및 로깅에 유용
- Analyzer 프롬프트에 한국어 속어 정규화 예시 3개 포함 (연차, 법카, 육아휴직) — LLM 품질 가이드 명확
