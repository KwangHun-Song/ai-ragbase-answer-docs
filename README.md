# AI RAGBase Answer

> **Confluence 사내 문서 기반 Multi-Agent RAG Q&A 시스템**
> "단순 RAG의 한계를 넘어 — 검색 품질을 단계적으로 끌어올린 엔지니어링 기록"

<br>

## 시연

![AI RAGBase Answer 시연](assets/demo.gif)

> 전체 시연 영상: [demo1.mp4](assets/demo1.mp4) · [demo2.mp4](assets/demo2.mp4)

<br>

---

## 프로젝트 배경

| 항목 | 내용 |
|------|------|
| **목표** | AI를 활용해 사내 Confluence 문서 검색·답변 품질을 실사용 가능한 수준으로 끌어올리기 |
| **역할** | 풀스택 설계·구현 (1인) |
| **기간** | 2026년 3월 2주 내 |
| **환경** | Docker Compose · AWS Bedrock (LiteLLM 프록시) |

사내에는 수천 개의 Confluence 페이지가 있었지만, 필요한 정보를 찾기 어렵고 문서가 방치되는 문제가 있었습니다. **"AI가 문서를 이해해서 질문에 답해준다면?"** 이라는 목표로 이 프로젝트를 시작했습니다.

<br>

---

## 검색 품질 개선 히스토리

> 기본 RAG를 구현하고 테스트했습니다.

### Phase 1 — 기본 RAG: 벡터 검색만

```
사용자 쿼리 → embed(쿼리) → 코사인 유사도 검색 → Generator
```

**문제**: 쿼리 어휘와 문서 어휘 불일치.

```
"연차" 검색 → "연차유급휴가 발생 기준" 문서 미매칭
"법카 정산" 검색 → "법인카드 사용 정산 절차" 문서 미매칭
"RS 시스템" 검색 → 시스템명이 문서에 그대로 있어도 벡터 거리가 멀면 누락
```

---

### Phase 2 — Contextual Chunk Indexing: 청크 맥락 손실 문제 해결

문서를 청크로 나눌 때 **앞뒤 맥락이 잘리는** 문제가 있었습니다.
예: "이 제도는 3가지 조건을 만족해야 한다" → 어떤 제도인지 청크만 봐서는 알 수 없음.

**해결**: 각 청크에 대해 **LLM이 `subtitle + context_summary`를 생성**하고, 청크 본문 대신 이 요약을 임베딩합니다.

```
[청크 본문]
"이 제도는 3가지 조건을 만족해야 한다..."

      ↓ LLM 처리

[임베딩 대상]
subtitle: "육아휴직 신청 자격 요건"
context_summary: "육아휴직 제도 중 신청 조건을 설명하는 섹션으로,
                  근속 기간, 자녀 연령, 사전 신청 절차를 다룬다."
```

LLM 호출 비용은 `chunk_contexts` DB 캐시로 최소화 (content_hash 기반, 변경 시만 재생성).

---

### Phase 3 — Query Expansion: 동의어·속어를 공식 용어로

**해결**: Analyzer 에이전트가 질문을 LLM으로 분석해 `expanded_query`를 생성합니다.

```
"연차"    → "연차유급휴가 연차 사용 규정 유급휴가 발생 기준"
"법카"    → "법인카드 법인신용카드 사용 규정 정산"
"육아휴직" → "육아휴직 육아휴직 급여 육아기 근로시간 단축 신청"
```

동시에 질문 유형을 분류해 검색 전략을 결정합니다 (`simple` / `hybrid` / `graph` / `multi_step`).

---

### Phase 4 — Query Fusion: 확장이 오히려 고유명사를 희석시키는 문제

**새로운 문제 발견**: 확장 쿼리로만 검색하면 **너무 일반적인 문서가 상위**에 오르고, "RS 시스템"처럼 고유명사가 포함된 실제 문서가 밀려났습니다.

**해결**: 원본 쿼리와 확장 쿼리를 **동시에 병렬 검색**하고, 결과를 score 기준으로 병합합니다.

```python
# asyncio.gather로 레이턴시 추가 없이 병렬 실행
results_orig, results_exp = await asyncio.gather(
    vector_search(query=original_question, k=k),
    vector_search(query=expanded_query, k=k),
)
# page_id + subtitle 기준 중복 제거, 최고 score 유지, top-k 재정렬
chunks = _merge_results(results_orig, results_exp, k=k)
```

```
원본 검색: [RS시스템(0.91), A(0.72), B(0.65)]
확장 검색: [C(0.88),  RS시스템(0.85), D(0.70)]
병합 결과: [RS시스템(0.91), C(0.88), A(0.72), D(0.70), B(0.65)]
                ↑ 고유명사 문서가 최상위 보장
```

---

### Phase 5 — Graph Search: 문서 간 관계까지 탐색

벡터 검색은 **개별 문서의 의미적 유사도**를 보지만, Confluence 문서는 계층·링크로 연결돼 있습니다. 관련 페이지가 링크로만 연결된 경우 벡터 검색으로는 찾지 못했습니다.

**해결**: Neo4j에 문서 관계 그래프를 구성하고, 벡터 검색 결과를 시드로 **최대 2 hops** 탐색합니다.

```
벡터 검색 결과 (시드 페이지)
      │
      ├── LINKS_TO → 이 문서가 링크한 페이지
      ├── HAS_PARENT → 상위 문서
      └── HAS_LABEL → 같은 레이블을 가진 관련 문서
```

---

### Phase 6 — Adaptive Re-retrieval: 첫 검색 실패 시 자동 재검색

**문제**: 첫 번째 검색 결과가 부족하면 Generator가 "정보를 찾을 수 없습니다"로 포기했습니다.

**해결**: 스트리밍 답변에서 불충분 패턴을 감지하면 **fallback 쿼리로 재검색** 후 재답변합니다.

```python
if _is_insufficient(full_answer):   # 패턴 매칭 + 길이 휴리스틱(< 100자)
    yield {"type": "reset"}          # 프론트엔드 버퍼 초기화 신호
    state["expanded_query"] = _build_fallback_query(state)  # 키워드 재조합
    continue                         # 재검색 루프
```

---

### Phase 7 — Self-Questioning Generator: 부분 정보에서도 추론

검색 결과가 완벽하지 않아도 **여러 문서를 종합해 추론하도록** Generator 프롬프트를 설계했습니다.

```
[답변 생성 전 내부 추론 지시]
1. "어떤 문서가 이 질문과 관련 있는가?"
2. "문서에서 직접 확인할 수 있는 사실은?"
3. "여러 문서를 종합하면 어떤 결론을 도출할 수 있는가?"
4. "불확실한 부분은 무엇이고 어떻게 표현해야 하는가?"
```

불확실한 추론은 "추정" · "관련 정보 기준으로"로 명시하여 hallucination을 억제합니다.

---

### 결과 — Multi-Agent 파이프라인으로 통합

위 기술들을 **LangGraph StateGraph**로 오케스트레이션합니다. 각 에이전트는 독립적인 책임을 갖고, 검증 실패 시 조건부 엣지로 재생성 루프를 실행합니다.

```
Question
   │
[Analyzer]   질문 분석 · 전략 결정 · expanded_query 생성
   │
[Retriever]  Query Fusion + Graph Search
   │
[Generator]  Self-Questioning 추론 · 스트리밍
   │   ↑ Adaptive Re-retrieval (불충분 시)
[Verifier]   출처 근거 검증 (none / soft / strict 모드)
   │
 답변
```

```python
graph.add_conditional_edges("verifier", _route_after_verification,
                            {"end": END, "retry": "generator"})
```

<br>

---

## AI 활용 개발 방법론

이 프로젝트는 단순히 AI에 구현을 맡기는 방식이 아닌, AI를 **체계적으로 운영**하기 위한 구조를 설계하여 진행했습니다.

### 컨벤션 문서 기반 지시 체계

`docs/convention/` 폴더에 개발 전반의 규칙을 문서화하고, AI 세션마다 이 문서를 참조하도록 구성했습니다. AI가 지켜야 할 코딩 스타일, 커밋 규칙, 배포 절차, 피처 문서 구조 등을 명시적으로 관리하여 세션이 교체되어도 일관성을 유지했습니다.

```
docs/convention/
  workflow_convention.md    # 피처 구현 단계별 절차
  document_convention.md    # 문서 작성 규칙
  commit_convention.md      # 커밋 메시지 형식
```

### 피처 단위 컨텍스트 문서화

핵심 피처는 구현 전에 4단계 문서를 순서대로 작성하여 AI 세션이 교체되어도 직전 맥락을 그대로 이어받을 수 있도록 했습니다.

```
docs/features/<feature>/
  concept.md            # 1단계: 무엇을 왜 만드는가
  design.md             # 2단계: 어떻게 설계하는가 (API, 상태, 데이터 흐름)
  development_process.md # 3단계: 태스크 목록 및 완료 체크리스트
  review/code_review.md  # 코드 리뷰 결과 및 반영 내역
```

이 문서를 새 AI 세션에 전달하면 전체 히스토리 없이도 피처의 의도·설계·진행 상태를 파악하고 바로 이어서 작업할 수 있습니다.

### 별도 세션 코드 리뷰

구현 완료 후 **기존 세션과 분리된 새 AI 세션**에서 컨텍스트 없이 코드 리뷰를 수행했습니다. 구현에 참여하지 않은 세션이 검토하므로 구현 의도에 편향되지 않은 독립적 피드백을 받을 수 있습니다.

```
구현 세션  →  코드 작성 완료
                │
          새 AI 세션 (컨텍스트 없음)
                │
          docs/features/<feature>/review/code_review.md 생성
          (High/Medium/Low 심각도 분류, 구체적 수정안 포함)
                │
          구현 세션  →  리뷰 피드백 반영 → 커밋
```

실제 반영 사례: `reset` 이벤트 누락, `max_retries` 유효성 검사 누락, docstring 불일치 등이 이 과정에서 발견되어 수정됐습니다.

### 사용한 Claude Code 스킬

- `superpowers:brainstorming` — 컨셉 설계 전 요구사항 탐색
- `superpowers:writing-plans` — 구현 계획 수립
- `superpowers:requesting-code-review` — 코드/설계 리뷰 요청
- `superpowers:receiving-code-review` — 리뷰 피드백 검증 및 반영
- `superpowers:subagent-driven-development` — 태스크 단위 병렬 서브에이전트 실행
- `superpowers:verification-before-completion` — 완료 선언 전 증거 기반 검증

---

### 결과

| 항목 | 일반적인 AI 활용 | 이 프로젝트 |
|------|-----------------|------------|
| 세션 교체 시 | 컨텍스트 재설명 필요 | 문서 전달로 즉시 이어서 작업 |
| 코드 품질 | 구현한 세션이 자체 검토 | 별도 세션의 독립 리뷰 |
| 일관성 유지 | 세션마다 규칙이 달라질 수 있음 | 컨벤션 문서로 고정 |
| 작업 추적 | 구두 지시 | 태스크 체크리스트 + 문서 업데이트 |

<br>

---

## 시스템 아키텍처

```
Confluence REST API
        │  병렬 페치 (Semaphore 10) + content_hash 증분 동기화
        ▼
┌────────────────────────────────────────────────┐
│  Sync Pipeline (APScheduler)                    │
│  Chunking → LLM Context Summary → Embedding    │
│          → ChromaDB  /  Neo4j  /  PostgreSQL   │
└────────────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────────────┐
│  RAG Pipeline (LangGraph)   FastAPI SSE        │
│  Analyzer → Retriever → Generator → Verifier  │
└────────────────────────────────────────────────┘
        │
        ▼
   Next.js Frontend (실시간 스트리밍)
```

**5개 Docker 서비스**: `postgres` · `chromadb` · `neo4j` · `backend` · `frontend`

<br>

---

## 기술 스택

### Backend

| 기술 | 용도 |
|------|------|
| **Python 3.12** · **FastAPI** | API 서버, 비동기 SSE 스트리밍 |
| **LangGraph** | Multi-Agent 상태 그래프 오케스트레이션 |
| **OpenAI SDK** (LiteLLM → AWS Bedrock) | LLM 추론 (Analyzer, Generator, Verifier) |
| **ChromaDB** | 벡터 임베딩 저장 · 코사인 유사도 검색 |
| **Neo4j** (async) | 문서 관계 그래프 저장 · 탐색 |
| **PostgreSQL** · **SQLAlchemy** · **Alembic** | 메타데이터, 설정, 질의 히스토리 |
| **APScheduler** | 정기 Confluence 증분 동기화 |
| **httpx** | 비동기 Confluence REST API 클라이언트 |

### Frontend

| 기술 | 용도 |
|------|------|
| **Next.js 15** · **TypeScript** | React 앱 프레임워크 |
| **Tailwind CSS v4** · **@tailwindcss/typography** | 스타일링, 마크다운 렌더링 |
| **react-markdown** · **remark-gfm** | LLM 응답 마크다운 렌더링 |

### Infrastructure

| 기술 | 용도 |
|------|------|
| **Docker Compose** | 전체 스택 컨테이너화 (5개 서비스) |
| **AWS Bedrock** (LiteLLM 프록시) | 사내 LLM 게이트웨이 |
| **Confluence REST API v2** | 문서 소스 |

<br>

---

## 실행 방법

### 사전 요구사항

- Docker Desktop
- `.env` 파일 설정 (Confluence URL/토큰, LLM API 키)

### 전체 스택 실행

```bash
docker compose up -d
# 브라우저: http://localhost:3000
```

### Confluence 동기화

```bash
# 증분 동기화 (변경된 페이지만)
docker exec -d ai-ragbase-answer-backend-1 bash -c \
  "python -u /app/scripts/run_sync.py > /app/logs/sync.log 2>&1"

# 실패 스페이스 재시도
docker exec -d ai-ragbase-answer-backend-1 bash -c \
  "python -u /app/scripts/run_sync.py --retry-failed > /app/logs/sync.log 2>&1"
```

### 백엔드 테스트

```bash
docker exec ai-ragbase-answer-backend-1 bash -c \
  "cd /app && python -m pytest backend/tests/ -v"
```
