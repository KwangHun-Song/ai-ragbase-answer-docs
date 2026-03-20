# RAG 정교화 — 컨텍스트 인덱싱 피처 컨셉

## 개요

현재 RAG 시스템은 Confluence 페이지를 HTML 파싱 → 헤딩 기반 청킹 → 원본 텍스트 임베딩의 순서로 동작한다.
문제는 전체 청크의 56%가 200 토큰 미만의 짧은 단편으로, 단편 텍스트만으로는 임베딩이 문맥을 충분히 담지 못해 검색 품질이 낮다.

이 피처는 **Contextual Chunk Indexing** 기법을 도입하여 "검색은 요약으로 빠르게, 읽기는 원본으로 깊게" 하는 스마트 인덱싱을 구현한다.
Anthropic의 Contextual Retrieval 연구에서 검증된 방식으로, 검색 실패율을 약 49% 낮출 수 있다.

---

## 핵심 기능

### 1. 컨텍스트 인덱싱 (Contextual Indexing)

청크마다 AI(gpt-5-mini)가 두 가지 정보를 생성한다:

- **페이지 소제목(subtitle)**: "이 페이지는 X에 관한 문서입니다" 형태의 한 문장 설명. 페이지 전체 내용을 기반으로 생성.
- **청크 맥락 요약(context_summary)**: 페이지 전체 내용을 참고하여 "이 섹션은 Y의 맥락에서 Z를 설명합니다" 형태의 2~3문장 요약.

검색 시에는 `subtitle + context_summary`를 임베딩한 벡터로 검색하고,
LLM에 전달할 때는 원본 청크 전체를 사용한다.

### 2. 소형 문서 통째 저장 (Small Document Passthrough)

페이지 전체 크기가 **2048 토큰 이하**이면 분할하지 않고 페이지 전체를 단일 청크로 저장한다.
실제 데이터 기준으로 전체 페이지의 97.3%가 이에 해당한다.

### 3. 전체 재동기화 (Full Re-sync)

새로운 인덱싱 방식 적용을 위해 기존 ChromaDB 데이터를 초기화하고 모든 페이지를 재동기화한다.
변경 없는 페이지는 PostgreSQL에 저장된 기존 요약을 재활용하여 불필요한 LLM 호출을 방지한다.

---

## 동작 흐름

### 동기화 시 (Sync)

```
Confluence 페이지 본문 수신
  ↓
[소형 판단] ≤ 2048 토큰?
  → Yes: 단일 청크 (분할 없음)
  → No: 기존 헤딩 기반 청킹
  ↓
[요약 생성] subtitle, context_summary 생성 (LLM: gpt-5-mini)
  → 이미 생성된 경우(content_hash 동일) PostgreSQL 캐시 재사용
  ↓
[임베딩] embed(subtitle + "\n" + context_summary)
  ↓
[저장] ChromaDB
  - vector: 요약 임베딩
  - document: 원본 청크 텍스트 (전달용)
  - metadata: page_id, title, url, breadcrumb, subtitle, context_summary
```

### 검색 시 (Query)

```
사용자 질문
  ↓
embed(질문)
  ↓
ChromaDB 유사도 검색 (요약 벡터와 비교)
  ↓
매칭된 청크의 원본 document 반환
  ↓
LLM Generator에 원본 텍스트 전달
```

---

## 주요 구성 요소

| 구성 요소 | 역할 | 변경 여부 |
|-----------|------|-----------|
| `chunker.py` | 소형 문서 통째 저장 임계값 추가 | 수정 |
| `summarizer.py` (신규) | LLM으로 subtitle + context_summary 생성 | 신규 |
| `embedder.py` | 임베딩 대상을 원본 → 요약 텍스트로 변경 | 수정 |
| `scheduler.py` | 동기화 파이프라인에 summarizer 단계 추가 | 수정 |
| PostgreSQL DB | subtitle, context_summary 캐시 저장 | 마이그레이션 |
| ChromaDB | document=원본, vector=요약 임베딩 | 스키마 확장 |

---

## 비기능 요구사항

- **동기화 비용**: 청크당 LLM 호출 1회 추가. 변경된 페이지만 재처리하여 불필요한 비용 방지.
- **동기화 속도**: summarizer는 embedder와 동일한 Semaphore(10) 병렬 처리.
- **캐시 전략**: content_hash 기반으로 변경 없는 페이지의 요약 재사용 (LLM 호출 0회).
- **검색 정확도**: 요약+소제목을 임베딩하므로 짧은 청크의 문맥 손실 문제 해소.
- **검색 품질 검증**: 재동기화 전후 동일한 질문 셋(최소 10개)으로 top-5 검색 결과를 비교하는 수동 검증을 수행한다. 요약-질문 임베딩 공간 불일치로 인해 품질이 개선되지 않을 경우 쿼리 확장(HyDE) 등 보완 방안을 검토한다.
- **후방 호환성**: Neo4j 그래프 구조 변경 없음. 기존 검색 전략(simple/hybrid/graph/multi_step) 유지.

---

## 범위 및 제한사항

### 포함 범위

- Contextual Chunk Indexing (subtitle + context_summary 생성 및 인덱싱)
- 소형 문서 통째 저장 (≤ 2048 토큰)
- PostgreSQL 요약 캐시 테이블 추가
- 전체 재동기화 스크립트 (`--force` 플래그)

### 제외 범위

- Neo4j 그래프 구조 변경 없음
- AgentRAG 파이프라인(Analyzer/Retriever/Generator/Verifier) 변경 없음
- 프론트엔드 변경 없음
- HyDE(질문 시점 가상 답변 생성) 방식 미적용
