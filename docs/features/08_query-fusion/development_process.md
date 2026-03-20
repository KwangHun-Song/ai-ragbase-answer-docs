# Query Fusion — 개발 프로세스

## 구현 태스크

### T1: retriever.py — _merge_results() 추가 + retrieve() 수정

**파일**: `backend/app/rag/agents/retriever.py`

**변경 내용**:

1. `import asyncio` 추가 (없는 경우)
2. `_merge_results()` 함수 추가:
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

3. `retrieve()` 시그니처에 `expanded_query: str | None = None` 파라미터 추가

4. 벡터 검색 로직 수정 (strategy in "simple"/"hybrid"/"multi_step"):
   ```python
   use_fusion = expanded_query and expanded_query != question
   if use_fusion:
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
   ```

5. docstring의 Args 섹션에 `expanded_query` 파라미터 설명 추가

---

### T2: pipeline.py — retriever_node()에 expanded_query 전달

**파일**: `backend/app/rag/pipeline.py`

**변경 내용**:

`retriever_node()` 내 `retrieve()` 호출 시 `expanded_query` 인수 추가:

```python
async def retriever_node(state: PipelineState) -> dict:
    chunks, graph_contexts = await retrieve(
        question=state["question"],
        expanded_query=state.get("expanded_query"),   # ← 추가
        strategy=state.get("search_strategy", "hybrid"),
        space_key=state.get("space_key"),
    )
    ...
```

`run_pipeline_streaming()` 내 `retriever_node()` 직접 호출 부분도 동일하게 반영
(retriever_node를 통해 간접 호출하므로 자동 적용됨).

---

## 구현 순서

```
T1: retriever.py 수정
  ↓
T2: pipeline.py 수정
  ↓
배포 및 검증
```

T1 → T2 순서 의존성 있음 (T2는 T1 완료 후 실행).

---

## 배포 및 검증 체크리스트

### 배포
- [ ] `backend/app/rag/agents/retriever.py` 컨테이너 배포
- [ ] `backend/app/rag/pipeline.py` 컨테이너 배포
- [ ] pycache 제거
- [ ] `backend/app/version.py` 버전 업 (MINOR: 검색 품질 개선)

### 기능 검증
- [ ] "RS 시스템에 대해 알려줘" → RS 시스템 관련 문서 검색됨 확인
- [ ] "연차" → expanded_query 확장 + fusion으로 연차유급휴가 문서 검색됨 확인
- [ ] expanded_query가 없는 경우(이미 구체적인 쿼리) → 단일 검색으로 폴백 확인 (로그)
- [ ] 로그에서 "Query Fusion: orig=X, exp=Y → merged=Z" 확인

### 로그 확인 명령어
```bash
MSYS_NO_PATHCONV=1 docker logs ai-ragbase-answer-backend-1 --tail=50 | grep -E "Query Fusion|Vector search"
```

---

## 완료 기준

- [ ] Query Fusion 로직이 expanded_query가 있을 때만 활성화됨
- [ ] 병렬 검색 결과가 score 기준으로 올바르게 병합됨
- [ ] 기존 단일 검색 케이스(확장 없음)에서 동작 변화 없음
- [ ] 버전 업 완료 및 커밋
