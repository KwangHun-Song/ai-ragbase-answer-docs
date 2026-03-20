# Query Fusion — 컨셉 문서

## 개요

Adaptive RAG 피처에서 Analyzer가 `expanded_query`를 생성하여 동의어/유관어 확장 검색을 수행한다.
그러나 현재 구현은 확장 쿼리로 **단일 벡터 검색**만 수행한다.

이로 인해 두 가지 상충 문제가 발생한다:

- **원본 쿼리만 사용**: 짧거나 비공식 표현일 경우 관련 문서 미매칭
- **확장 쿼리만 사용**: 너무 광범위해져 원본 쿼리에서 잘 매칭되던 특정 문서를 놓칠 수 있음

Query Fusion은 **원본 쿼리 + 확장 쿼리를 동시에 병렬 검색**하고 결과를 병합하여
두 방식의 장점을 모두 취한다.

---

## 핵심 아이디어

### 문제 상황

```
쿼리: "RS 시스템에 대해 알려줘"
expanded_query: "RS 시스템 리소스 스케줄링 시스템 일정 관리 리소스 배분"

단일 검색(expanded_query only):
  → "리소스 스케줄링", "일정 관리" 등 일반 용어 문서가 상위 점수
  → "RS 시스템"이라는 고유명사로 된 실제 문서는 점수가 낮아질 수 있음

병렬 검색(원본 + 확장):
  → 원본 검색: "RS 시스템" 포함 문서 직접 매칭
  → 확장 검색: 관련 개념 문서까지 포함
  → 두 결과 병합 → "RS 시스템" 문서 상위 보장
```

### 해결책: Reciprocal Rank Fusion (단순화)

두 검색 결과 리스트를 병합할 때 단순히 최고 점수 기준으로 중복을 제거한다.

```
원본 쿼리 검색 결과: [A(0.85), B(0.72), C(0.65), D(0.58)]
확장 쿼리 검색 결과: [E(0.91), A(0.88), F(0.75), B(0.70)]

병합 (중복: page_id+subtitle 기준, 최고 점수 유지):
  A → max(0.85, 0.88) = 0.88
  E → 0.91
  B → max(0.72, 0.70) = 0.72
  ...

정렬 후 top-k: [E(0.91), A(0.88), B(0.72), F(0.75), C(0.65)]
```

---

## 핵심 기능

### 1. 병렬 벡터 검색

원본 쿼리와 확장 쿼리를 `asyncio.gather`로 동시 실행한다.
두 검색이 순차적으로 실행되는 것 대비 레이턴시 증가가 없다.

```
병렬 실행:
  검색 A: vector_search(original_question)  ─┐
  검색 B: vector_search(expanded_query)      ─┤ asyncio.gather
                                              ↓
                                        병합 + 중복 제거 + 정렬
```

### 2. 스마트 중복 제거

청크 식별 기준: `page_id + subtitle` 조합.
동일 청크가 양쪽에 모두 나타나면 더 높은 점수 유지.

### 3. top-k 재조정

두 검색 결과를 합산하면 최대 2k개 후보가 생긴다.
병합 후 점수 내림차순 정렬하여 상위 k개를 최종 결과로 반환한다.

---

## 기대 효과

| 시나리오 | 기존 (expanded 단독) | Query Fusion |
|---------|----------------------|--------------|
| 고유명사 쿼리 ("RS 시스템") | 확장 쿼리에 묻혀 누락 가능 | 원본 검색에서 직접 매칭 |
| 짧은 비공식 표현 ("연차") | expanded_query로만 검색 | 원본 + 확장 양쪽 검색 |
| 이미 구체적인 쿼리 | 불필요한 확장 노이즈 | 원본이 높은 점수로 상위 |
| 일반 질문 | 적절히 작동 | 동일하거나 더 나은 결과 |

---

## 동작 흐름

```
사용자 쿼리
  ↓
[Analyzer] → expanded_query 생성
  ↓
[Retriever] 병렬 검색
  ├── vector_search(original_question)  ─┐
  └── vector_search(expanded_query)      ┤ asyncio.gather
                                         ↓
                               _merge_results(results_a, results_b, k)
                               - 중복 제거 (page_id + subtitle)
                               - 최고 점수 유지
                               - 점수 내림차순 정렬
                               - 상위 k개 반환
  ↓
[Generator] 병합된 상위 k개 청크로 답변 생성
```

---

## 범위 및 제한사항

### 포함 범위

- `retriever.py`: 병렬 검색 + 결과 병합 함수 추가
- `pipeline.py`: state에 original_question 접근 보장

### 제외 범위

- BM25 등 키워드 기반 검색 추가 (별도 인프라 필요)
- Reciprocal Rank Fusion 가중치 튜닝 (현재는 단순 최고 점수)
- 검색 전략별 fusion 비율 조정 (simple 전략은 fusion 불필요할 수 있음)

### 알려진 제한

- `expanded_query == original_question`인 경우(확장 없음) 동일한 검색을 두 번 수행하는 비효율 발생.
  → `expanded_query != original_question`일 때만 fusion 수행하여 방지.
- 그래프 검색(`graph`, `hybrid`, `multi_step`)과의 조합: 벡터 검색 결과 병합 후 그래프 탐색 시드로 활용하므로 자연스럽게 통합됨.
