# Adaptive RAG — 개발 프로세스

## 전제 조건

- **markdown-rendering 완료 필수** — `generator.py` `_SYSTEM_PROMPT_STREAM`이 이 피처에서 추가 수정됨. 먼저 마크다운 프롬프트 확정 후 자기 질문 지시 추가
- **pipeline-control 완료 필수** — `run_pipeline_streaming()`의 `verification_mode` 분기가 이미 존재하는 상태에서 재검색 루프를 통합
- `PipelineState` TypedDict 구조 숙지 (`pipeline.py`)

---

## 구현 순서

### Step 1 & 2 (병렬 가능) — Analyzer + Retriever

**Step 1. `backend/app/rag/agents/analyzer.py` — expanded_query 추가**

`_SYSTEM_PROMPT`에 `expanded_query` 필드 추가:
- 동의어/유관어 확장 예시 포함 (연차→연차유급휴가, 법카→법인카드)
- `analyze()` 반환값에 `expanded_query` 파싱 추가

`pipeline.py`의 `analyzer_node()`에서:
```python
state["expanded_query"] = analysis.get("expanded_query", question)
```

설계 상세는 design.md "analyzer.py" 섹션 참조.

**검증**:
```bash
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
import asyncio
from app.rag.agents.analyzer import analyze
async def test():
    result = await analyze('연차에 대해 알려줘')
    print('strategy:', result.get('strategy'))
    print('expanded_query:', result.get('expanded_query'))
    assert 'expanded_query' in result, 'expanded_query 필드 없음'
    print('OK')
asyncio.run(test())
"
```

**Step 2. `backend/app/rag/agents/retriever.py` — expanded_query 우선 사용**

```python
search_query = state.get("expanded_query") or question
vec = await embed_query(search_query)
```

설계 상세는 design.md "retriever.py" 섹션 참조.

---

### Step 3. `backend/app/rag/agents/generator.py` — 자기 질문 프롬프트 추가

`_SYSTEM_PROMPT_STREAM`에 추론 지시 추가 (markdown-rendering에서 확정된 프롬프트에 추가):

```python
# Reasoning process (apply internally before writing):
# 1. "What documents are relevant to this question?"
# 2. "What can I directly confirm from the documents?"
# 3. "What can I reasonably infer by combining multiple documents?"
# 4. "What is still uncertain or missing?"
```

- 부분 정보에서 추론 허용 ("추정" / "관련 정보 기준으로" 명시)
- 전혀 관련 없는 경우에만 "정보 없음" 반환

설계 상세는 design.md "generator.py" 섹션 참조.

---

### Step 4. `backend/app/rag/pipeline.py` — 재검색 루프 + PipelineState 확장

1. `PipelineState`에 `expanded_query: str` 필드 추가
2. `_is_insufficient()` 함수 추가 (패턴 매칭 + 길이 휴리스틱 100자)
3. `_build_fallback_query()` 함수 추가 (expanded_query 기반)
4. `run_pipeline_streaming()`에 재검색 루프 추가:
   - Generator 실행 후 `_is_insufficient()` 감지 시 fallback 쿼리로 재검색 (최대 1회)
   - 재검색 후 새 chunks로 Generator 재실행
   - `verification_mode` 분기와 충돌 없이 통합 (재검색은 Generator 전 단계)

설계 상세는 design.md "pipeline.py" 섹션 참조.

**검증**:
```bash
# 쿼리 확장 효과 테스트
curl -s -N -X POST http://localhost:8000/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"연차에 대해 알려줘", "space_key":"GT"}' \
  | grep -E "token|done" | head -20
# 기존 "정보를 찾을 수 없습니다"가 아닌 실제 답변이 생성되는지 확인

# 재검색 트리거 확인 (로그)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "tail -50 /app/logs/app.log | grep -i 'insufficient\|fallback\|재검색'"
```

---

### Step 5. 통합 테스트

```
1. "연차에 대해 알려줘" → 기존엔 빈 답변, 개선 후 연차유급휴가 내용 포함 확인
2. "법카 사용 방법" → "법인카드" 관련 문서 검색 확인
3. 부분 정보 상황 테스트: "포코팡 최근 업데이트" → 추론 기반 답변 생성 확인
4. 재검색 발생 시 응답 지연 허용 범위 확인 (기존 대비 +3~5초 이내)
5. 테스트 코드 mock 업데이트:
   - conftest.py PipelineState 초기화에 expanded_query 추가 여부 확인
   - test_api.py 기존 테스트 통과 확인
```

---

### Step 6. 버전 업데이트 및 배포

```bash
# backend/app/version.py MINOR 버전 올리기 (기능 추가)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
docker compose restart backend
```

---

## 설계 검증

| 설계 항목 | 태스크 반영 여부 | 비고 |
|-----------|-----------------|------|
| Analyzer expanded_query 필드 | ✅ Step 1 | 동의어 예시 포함 |
| analyzer_node() state 저장 | ✅ Step 1 | |
| retriever expanded_query 우선 사용 | ✅ Step 2 | fallback: question |
| generator 자기 질문 프롬프트 | ✅ Step 3 | markdown-rendering 완료 후 |
| PipelineState expanded_query 필드 | ✅ Step 4 | |
| _is_insufficient() 패턴+길이 휴리스틱 | ✅ Step 4 | [H-1] 리뷰 반영 |
| _build_fallback_query() expanded_query 기반 | ✅ Step 4 | [H-2] 리뷰 반영 |
| 재검색 최대 1회 제한 | ✅ Step 4 | LLM 호출 폭발 방지 |
| pipeline-control 분기와 충돌 없음 | ✅ Step 4 | 재검색은 Generator 전 단계 |
| 테스트 mock 업데이트 | ✅ Step 5 | [L-1] 리뷰 반영 |
| HyDE 미포함 | ✅ 범위 제외 | 추후 옵션으로 추가 가능 |

**설계 불일치 없음 — 모든 설계 항목이 태스크에 반영됨.**

---

## 완료 조건

- [ ] `analyze("연차에 대해 알려줘")` 결과에 `expanded_query` 필드 포함
- [ ] "연차에 대해 알려줘" 질문에 연차유급휴가 관련 답변 생성
- [ ] "법카" 같은 약어 질문에 법인카드 문서 매칭 확인
- [ ] Generator가 부분 정보에서 포기하지 않고 추론 시도 확인
- [ ] 재검색 발생 시 응답 시간 +5초 이내
- [ ] 기존 테스트 전체 통과
