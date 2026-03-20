# Query Fusion — 설계 문서

## 아키텍처 변경 전후

```
[현재]
retriever_node()
  search_query = expanded_query or question   ← 단일 쿼리
  chunks = await vector_search(search_query)

[변경 후]
retriever_node()
  if expanded_query != original_question:
    # 병렬 검색
    results_orig, results_exp = await asyncio.gather(
        vector_search(original_question),
        vector_search(expanded_query),
    )
    chunks = _merge_results(results_orig, results_exp, k=k)
  else:
    # 확장 없음 → 단일 검색 유지
    chunks = await vector_search(original_question)
```

---

## 백엔드 설계

### 1. retriever.py — 병렬 검색 + 병합

#### 변경 대상 함수

`retrieve()` 함수 내 벡터 검색 부분을 수정한다.

#### 병합 함수

```python
def _merge_results(
    results_a: list[SearchResult],
    results_b: list[SearchResult],
    k: int,
) -> list[SearchResult]:
    """두 벡터 검색 결과를 병합하고 중복을 제거하여 top-k를 반환한다.

    중복 기준: page_id + subtitle 조합.
    중복 시 더 높은 score를 가진 결과를 유지.
    """
    best: dict[str, SearchResult] = {}

    for result in results_a + results_b:
        key = (
            result.metadata.get("page_id", "")
            + "::"
            + result.metadata.get("subtitle", "")
        )
        if key not in best or result.score > best[key].score:
            best[key] = result

    merged = sorted(best.values(), key=lambda r: r.score, reverse=True)
    return merged[:k]
```

#### retrieve() 수정

```python
async def retrieve(
    question: str,
    expanded_query: str | None = None,  # ← 신규 파라미터
    strategy: str = "hybrid",
    k: int = 10,
    min_score: float = 0.3,
    max_hops: int = 2,
    space_key: str | None = None,
) -> tuple[list[SearchResult], list[GraphContext]]:
    chunks: list[SearchResult] = []
    graph_contexts: list[GraphContext] = []

    # 벡터 검색 (simple, hybrid, multi_step)
    if strategy in ("simple", "hybrid", "multi_step"):
        use_expanded = expanded_query and expanded_query != question
        if use_expanded:
            # Query Fusion: 원본 + 확장 병렬 검색
            results_orig, results_exp = await asyncio.gather(
                vector_search(query=question, k=k, min_score=min_score, space_key=space_key),
                vector_search(query=expanded_query, k=k, min_score=min_score, space_key=space_key),
            )
            chunks = _merge_results(results_orig, results_exp, k=k)
            logger.info(
                "Query Fusion: orig=%d, exp=%d → merged=%d",
                len(results_orig), len(results_exp), len(chunks),
            )
        else:
            chunks = await vector_search(query=question, k=k, min_score=min_score, space_key=space_key)
            logger.info("Vector search returned %d results", len(chunks))

    # 그래프 검색 (graph, hybrid, multi_step)
    if strategy in ("graph", "hybrid", "multi_step"):
        ...  # 기존 로직 동일 (시드는 병합된 chunks 사용)
```

#### 파라미터 전달 경로

`retriever_node()`에서 `retrieve()`를 호출할 때 `expanded_query`를 전달한다.

```python
# pipeline.py retriever_node()
async def retriever_node(state: PipelineState) -> dict:
    chunks, graph_contexts = await retrieve(
        question=state["question"],           # 원본 쿼리
        expanded_query=state.get("expanded_query"),  # ← 확장 쿼리 추가
        strategy=state.get("search_strategy", "hybrid"),
        space_key=state.get("space_key"),
    )
    ...
```

---

## 파라미터 설계

### k 값 처리

- 원본 검색: `k=10`
- 확장 검색: `k=10`
- 병합 후: 최대 20개 후보 → 상위 `k=10` 반환

### min_score

양쪽 검색 모두 동일한 `min_score=0.3` 적용.
병합 단계에서 추가 필터링 없음 (이미 min_score로 필터됨).

---

## 디렉토리 구조 변경

```
backend/app/rag/
  agents/
    retriever.py    ← _merge_results() 추가, retrieve()에 expanded_query 파라미터 추가
  pipeline.py       ← retriever_node()에서 expanded_query 전달
```

---

## 영향 분석

### 기존 기능 영향

| 항목 | 영향 |
|------|------|
| `expanded_query`가 없는 경우 | 기존 단일 검색 동일하게 동작 |
| `expanded_query == question`인 경우 | 단일 검색으로 폴백 (불필요한 중복 검색 방지) |
| 그래프 검색 | 병합된 chunks를 시드로 사용 → 자연스럽게 통합 |
| 적응적 재검색(`_build_fallback_query`) | fallback query도 expanded_query로 전달되므로 동일하게 fusion 적용됨 |
| 테스트 | `retrieve()` 시그니처 변경 (선택적 파라미터 추가) → 기존 테스트 영향 없음 |

### 레이턴시 영향

| 케이스 | 변화 |
|--------|------|
| 확장 없는 경우 | 변화 없음 |
| 확장 있는 경우 | `asyncio.gather` 병렬 실행 → 순차 대비 추가 시간 없음 |

### 비용 영향

- 임베딩 API 호출: 확장 있는 경우 2배 (원본 + 확장)
- 임베딩 비용은 LLM 대비 미미함

---

## 알려진 제한사항 및 설계 결정

| 항목 | 결정 | 이유 |
|------|------|------|
| `simple` 전략도 fusion 적용 | 적용 | 단일 쿼리 검색이 충분할 수 있으나 비용 대비 품질 향상 기대 |
| 가중치 없이 score 기준 단순 병합 | 단순 병합 | RRF 공식보다 직관적이고 score 의미가 유지됨 |
| `graph` 전략의 시드 벡터 검색 | fusion 미적용 | graph 전략은 seed 확보용 내부 검색 → 별도 처리 복잡도 대비 효과 불확실 |
