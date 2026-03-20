# AI RAGBase Answer - 설계 검증 결과

## 검증 일시

2026-02-27

## 1. 컨셉 ↔ 설계 일관성

| 컨셉 항목 | 설계 반영 | 상태 |
|-----------|-----------|------|
| 웹 UI에서 자연어 질문 | Frontend(Next.js) + `/api/ask` | OK |
| 컨플루언스 문서에서 검색 | Confluence REST API + APScheduler | OK |
| 답변 + 출처 링크 제공 | 응답 형식에 sources 포함 | OK |
| RAG 구성 | ChromaDB + Neo4j + AgentRAG | OK |
| 사내 전용 (인트라넷) | 네트워크 수준 접근 제어, 별도 인증 없음 | OK |
| 동시 접속 50명 | Uvicorn 비동기 처리 | OK |
| 응답 속도 3초/15초 | SSE 스트리밍으로 첫 토큰 빠르게 출력 | OK |
| 대상 스페이스 설정 | CONFLUENCE_SPACES 환경 변수 | OK |
| 한국어/영어 지원 | 컨셉에 명시, 설계에서 LLM에 위임 | OK |

## 2. 설계 ↔ 개발 프로세스 일관성

| 설계 구성 요소 | 담당 태스크 | 상태 |
|---------------|------------|------|
| Docker Compose (5개 서비스) | T1 | OK |
| Frontend (Next.js + TS + Tailwind) | T3, T16 | OK |
| Backend (FastAPI + Uvicorn) | T2, T15 | OK |
| PostgreSQL | T4 | OK |
| ChromaDB | T5 | OK |
| Neo4j | T6 | OK |
| Confluence REST API | T7 | OK |
| 구조 인식 청킹 | T8 | OK |
| APScheduler | T9 | OK |
| 임베딩 (text-embedding-3-small, 1536차원) | T10 | OK |
| GraphRAG (Neo4j 그래프 구축) | T11 | OK |
| 벡터 검색 | T12 | OK |
| 그래프 검색 | T13 | OK |
| AgentRAG (LangGraph, gpt-5.2/gpt-5-mini) | T14 | OK |
| SSE 스트리밍 | T15, T17 | OK |
| 에러 응답 형식 | T15 | OK |
| 인증 (환경 변수) | T0 | OK |
| 로깅 | T18 | OK |
| 단위 테스트 (pytest) | T19 | OK |
| E2E 테스트 (Playwright) | T20 | OK |

## 3. 검증 결론

- 설계 문서의 모든 구성 요소가 개발 프로세스 태스크에 매핑되어 있다
- 시간 산출 근거가 정확하다
- 컨셉의 비기능 요구사항(동시접속, 응답속도)이 설계의 기술 선택(비동기 처리, SSE 스트리밍)과 부합한다
- **설계 검증 통과** — 바이브코딩 진행 가능
