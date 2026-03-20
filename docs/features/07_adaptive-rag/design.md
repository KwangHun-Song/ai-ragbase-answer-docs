# Adaptive RAG — 설계 문서

## 아키텍처 변경 전후

```
[현재]
사용자 쿼리 "연차에 대해 알려줘"
  → embed("연차에 대해 알려줘")
  → 코사인 유사도 검색
  → "연차유급휴가" 관련 청크 미매칭 → 결과 빈약
  → Generator: "정보가 없습니다"

[변경 후]
사용자 쿼리 "연차에 대해 알려줘"
  → Analyzer: 쿼리 확장 → "연차유급휴가 연차 사용 규정 유급휴가"
  → embed(확장된 쿼리)
  → 코사인 유사도 검색 → 관련 청크 매칭
  → Generator: 자기 질문 프롬프트로 부분 정보에서 추론
  → 불충분 시 다른 키워드로 재검색 (최대 2회)
  → 답변 생성
```

---

## 백엔드 설계

### 1. analyzer.py — 쿼리 확장 추가

Analyzer LLM 응답에 `expanded_query` 필드를 추가한다.
기존 `strategy`, `keywords`, `intent`는 유지하며 필드만 추가한다.

**프롬프트 변경:**

```python
_SYSTEM_PROMPT = """\
You are a question analysis expert for a Confluence documentation RAG system.
Analyze the user's question and determine the optimal search strategy.

Return a JSON object with:
- "strategy": one of "simple", "hybrid", "graph", "multi_step"
  - "simple": factual lookup, single document likely sufficient
  - "hybrid": requires combining information from multiple documents
  - "graph": requires understanding document relationships or navigation structure
  - "multi_step": requires multi-turn reasoning across related topics
- "keywords": list of key search terms extracted from the question
- "intent": brief description of what the user is looking for
- "expanded_query": an expanded search query that includes synonyms and related terms
  in Korean. Normalize informal/abbreviated terms to official terminology.
  Examples:
    "연차" → "연차유급휴가 연차 사용 규정 유급휴가 발생 기준"
    "법카" → "법인카드 법인신용카드 사용 규정 정산"
    "육아휴직" → "육아휴직 육아휴직 급여 육아기 근로시간 단축 신청"
  If no expansion needed (query is already specific), return the original question.

Rules:
- Default to "hybrid" if unsure
- Use "graph" when the question asks about relationships between pages or topics
- Use "multi_step" only when explicit multi-step reasoning is needed
- Always respond with valid JSON only, no markdown formatting"""
```

**반환값 변경:**

```python
# 기존
{"strategy": "hybrid", "keywords": ["연차"], "intent": "..."}

# 변경 후
{"strategy": "hybrid", "keywords": ["연차"], "intent": "...",
 "expanded_query": "연차유급휴가 연차 사용 규정 유급휴가 발생 기준"}
```

**pipeline.py 상태 전달:**

```python
# analyzer_node()에서 state에 expanded_query 포함
state["expanded_query"] = analysis.get("expanded_query", question)
```

---

### 2. retriever.py — 확장 쿼리 기반 검색

현재 `embed_query(question)`을 `embed_query(expanded_query)`로 교체한다.
`expanded_query`가 없으면 원본 `question`을 fallback으로 사용한다.

```python
async def retriever_node(state: PipelineState) -> dict:
    question = state["question"]
    # 확장 쿼리 우선 사용, 없으면 원본 질문
    search_query = state.get("expanded_query") or question

    vec = await embed_query(search_query)
    # ... 이하 기존 검색 로직 동일
```

**변경 파일:** `backend/app/rag/agents/retriever.py`

---

### 3. generator.py — 자기 질문(Self-Questioning) 프롬프트

`_SYSTEM_PROMPT_STREAM`에 추론 지시를 추가한다.
검색 결과가 불완전해도 포기하지 않고 문서들을 종합하여 추론한다.

```python
_SYSTEM_PROMPT_STREAM = """\
You are a helpful documentation assistant. Answer the user's question
based ONLY on the provided context from Confluence documents.

Reasoning process (apply internally before writing):
1. "What documents are relevant to this question?"
2. "What can I directly confirm from the documents?"
3. "What can I reasonably infer by combining multiple documents?"
4. "What is still uncertain or missing?"

Rules:
1. Use ONLY information from the provided context
2. If exact information is missing but related information exists,
   synthesize and infer — clearly marking inferred parts as "추정" or "관련 정보 기준으로"
3. If NO related information exists at all, say so clearly
4. Format your answer using markdown:
   - Use ## for main sections, ### for subsections
   - Use **bold** for key terms and important values
   - Use bullet lists (-) for enumerations
   - Use tables when comparing multiple items
5. Answer in Korean unless the question is in another language
6. Start your answer directly without preamble

Write your answer directly in markdown format (no JSON wrapper)."""
```

---

### 4. pipeline.py — 적응적 재검색 루프

Generator가 첫 번째 결과로 답변이 불충분하다고 판단하면 다른 키워드로 추가 검색한다.
이를 위해 Generator가 `needs_more_context` 신호를 보낼 수 있도록 확장한다.

**구현 방식**: Generator 스트리밍 답변에서 특정 패턴 감지 시 재검색 트리거.

```python
_MAX_RETRIEVAL_ATTEMPTS = 2  # 재검색 최대 횟수

# pipeline 내 retrieval 루프 (재검색 지원)
for retrieval_attempt in range(_MAX_RETRIEVAL_ATTEMPTS):
    state.update(await retriever_node(state))

    # Generator 실행 후 결과 평가
    answer = await generate_with_stream(state)

    # "정보가 없습니다" 패턴 감지 시 fallback 키워드로 재검색
    if _is_insufficient(answer) and retrieval_attempt < _MAX_RETRIEVAL_ATTEMPTS - 1:
        # keywords를 다르게 조합하여 재검색
        state["expanded_query"] = _build_fallback_query(state)
        continue
    break

def _is_insufficient(answer: str) -> bool:
    """Generator가 정보 부족으로 답변 못 했는지 감지.

    [H-1] 패턴 매칭 + 길이 휴리스틱 병행:
    - LLM이 패턴 외 표현을 사용할 경우를 대비해 답변 길이가 매우 짧으면 재검색.
    - 초기 배포 후 실제 "정보 없음" 표현을 샘플링하여 패턴 목록 보완.
    """
    patterns = [
        "정보가 없습니다", "찾을 수 없습니다",
        "컨텍스트에 포함되어 있지 않습니다",
        "제공된 문서에는",
        "확인하기 어렵습니다", "포함되어 있지 않습니다",
        "관련 정보를 찾지 못했습니다",
    ]
    if any(p in answer for p in patterns):
        return True
    # 길이 휴리스틱: 100자 미만이면 정보 부족으로 간주
    if len(answer.strip()) < 100:
        return True
    return False

def _build_fallback_query(state: PipelineState) -> str:
    """재검색용 fallback 쿼리 생성.

    [H-2] expanded_query를 기반으로 하되, keywords로 보강:
    expanded_query는 동의어/유관어가 풍부하므로 이를 기반으로 유지.
    keywords를 추가하여 다른 각도에서 검색.
    """
    expanded = state.get("expanded_query", "")
    keywords = state.get("keywords", [])
    if expanded and keywords:
        # expanded_query + 상위 3개 keyword 조합
        extra = " ".join(k for k in keywords[:3] if k not in expanded)
        return f"{expanded} {extra}".strip()
    return expanded or " ".join(keywords) or state["question"]
```

> **[M-1] 구현 순서 의존성**: `run_pipeline_streaming()`은 pipeline-control 피처로 이미 변경됨.
> Adaptive RAG의 재검색 루프는 **pipeline-control 구현 완료 후** `verification_mode` 분기와
> 충돌하지 않도록 통합한다. `strict` 모드에서 재검색+재생성이 중첩되지 않도록
> 재검색은 Generator 실행 전 단계에서만 수행한다.
>
> **주의**: 재검색은 latency를 증가시키므로 최대 1회(총 2회 검색)로 제한한다.

---

## 상태 흐름 변경

```python
# PipelineState 신규 필드 추가
class PipelineState(TypedDict, total=False):
    question: str
    space_key: str | None
    search_strategy: str
    keywords: list[str]
    intent: str
    expanded_query: str          # ← 신규: 확장된 검색 쿼리
    retrieved_chunks: list
    graph_context: list
    answer: str
    sources: list
    verification_passed: bool
    validation_feedback: str | None
    retry_count: int
```

---

## 디렉토리 구조 변경

```
backend/app/rag/
  agents/
    analyzer.py     ← _SYSTEM_PROMPT에 expanded_query 필드 추가
    retriever.py    ← expanded_query 우선 사용
    generator.py    ← _SYSTEM_PROMPT_STREAM에 추론 지시 추가
  pipeline.py       ← expanded_query 상태 전달, 재검색 루프 추가
```

---

## 알려진 제한사항

| 항목 | 내용 |
|------|------|
| Latency 증가 | 쿼리 확장은 Analyzer LLM 응답에서 처리하므로 추가 LLM 호출 없음. 단, 재검색 발생 시 약 3~5초 추가. |
| HyDE 미포함 | HyDE(가상 문서 임베딩)는 별도 LLM 호출 필요. 이번 구현에서는 텍스트 기반 확장만 적용. HyDE는 추후 옵션으로 추가 가능. |
| 확장 품질 의존성 | expanded_query 품질이 Analyzer LLM에 의존. 모델이 "법카 → 법인카드" 같은 속어 정규화를 잘 못 할 수 있음. |
| 재검색 패턴 감지 | `_is_insufficient()` 의 텍스트 패턴 매칭 방식은 단순함. LLM 기반 평가로 개선 가능하나 비용 증가. |
