# Adaptive RAG — 리뷰

**리뷰 일자**: 2026-03-09
**리뷰어**: Claude (claude-sonnet-4-6)
**대상 문서**: concept.md, design.md
**구현 상태**: ❌ 미구현

---

## 현재 코드 상태

| 파일 | 상태 |
|------|------|
| `agents/analyzer.py` | `expanded_query` 필드 없음 — 기존 3개 필드만 (strategy, keywords, intent) |
| `agents/retriever.py` | `expanded_query` 미사용 — `question`으로 직접 embed |
| `agents/generator.py` | 자기 질문 프롬프트 없음 — 기본 프롬프트 그대로 |
| `rag/pipeline.py` | `expanded_query` 상태 필드 없음, 재검색 루프 없음 |

---

## 설계 품질 평가

**전반적으로 양호**. 기존 파이프라인 흐름을 최소한으로 변경하면서 효과를 극대화하는 점이 좋음.

### 잘 된 점

- `expanded_query`를 별도 상태 필드로 추가해 기존 `keywords`/`strategy` 흐름을 깨지 않음
- HyDE를 이번 범위에서 제외하고 텍스트 확장만 적용한 것은 현실적이고 적절한 범위 설정
- 재검색 최대 2회 제한으로 LLM 호출 폭발 방지
- Analyzer 기존 LLM 응답에 필드만 추가하는 방식 — 추가 LLM 호출 없이 latency 증가 최소화

---

## 검토 의견

### [H-1] `_is_insufficient()` 패턴 매칭 취약성

```python
# 설계
patterns = [
    "정보가 없습니다", "찾을 수 없습니다",
    "컨텍스트에 포함되어 있지 않습니다",
    "제공된 문서에는",
]
```

**문제**: LLM이 패턴 외 표현을 사용하면 재검색이 트리거되지 않음.
예: "관련 정보를 확인하기 어렵습니다", "해당 내용은 포함되어 있지 않습니다" 등.
설계 문서도 "단순함"을 인정하고 있으나, 실제로는 재검색이 거의 작동하지 않을 수 있음.

**권장**: 초기 배포 후 Generator 답변을 샘플링하여 실제 "정보 없음" 표현 패턴을 수집, 패턴 목록 보완. 또는 재검색 트리거 조건을 단순화하여 "답변 길이 < N자이면 재검색" 같은 휴리스틱 추가.

---

### [H-2] fallback 쿼리가 expanded_query보다 품질 낮음

```python
# 설계
def _build_fallback_query(state: PipelineState) -> str:
    keywords = state.get("keywords", [])
    return " ".join(keywords) if keywords else state["question"]
```

**문제**: 재검색 시 `keywords`를 단순 join하는 방식은 Analyzer가 이미 생성한 `expanded_query`보다 품질이 낮을 수 있음. `expanded_query`는 동의어/유관어가 포함된 풍부한 쿼리인데, fallback이 오히려 퇴보.

**권장**: fallback 쿼리도 `expanded_query` 기반으로 구성. 예를 들어 `expanded_query + " " + " ".join(keywords[:3])` 형식으로 확장하거나, Analyzer에 fallback 전용 쿼리 생성을 요청.

---

### [M-1] pipeline-control과의 실행 순서 의존성

**문제**: 현재 `run_pipeline_streaming()`은 Generator + Verifier 루프를 이미 포함. 여기에 재검색 루프까지 중첩되면 파이프라인이 복잡해지고, `strict` 모드에서는 최대 `2(재검색) × 2(재생성) = 4회` Generator 호출 가능성.

**권장**: **pipeline-control을 먼저 구현해 Verifier를 `none` 기본값으로 전환한 뒤** Adaptive RAG를 얹는 순서로 진행. Adaptive RAG 구현 시 pipeline-control의 `verification_mode` 분기와 충돌하지 않도록 재검색 루프 위치를 신중히 결정.

---

### [L-1] PipelineState 변경 시 테스트 업데이트 필요

`expanded_query` 필드가 추가되면 `backend/tests/test_api.py`의 mock_pipeline fixture가 영향을 받을 수 있음. 특히 `conftest.py`의 `PipelineState` 초기화 부분 확인 필요.

---

## 구현 시 체크리스트

- [ ] `PipelineState`에 `expanded_query: str` 필드 추가
- [ ] `analyzer.py` `_SYSTEM_PROMPT`에 `expanded_query` 필드 추가 및 예시 보강
- [ ] `analyzer_node()`에서 `state["expanded_query"]` 저장
- [ ] `retriever_node()`에서 `state.get("expanded_query") or question` 사용
- [ ] `generator.py` `_SYSTEM_PROMPT_STREAM`에 자기 질문 추론 지시 추가
- [ ] `pipeline.py`에 `_is_insufficient()`, `_build_fallback_query()` 추가
- [ ] 재검색 루프를 pipeline-control `verification_mode` 분기와 충돌 없이 통합
- [ ] 테스트 mock 업데이트 확인
