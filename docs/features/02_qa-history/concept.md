# 질문/답변 히스토리 탭 — 피처 컨셉

## 개요

사용자가 이전에 했던 질문과 답변을 다시 볼 수 있는 히스토리 탭을 추가한다.
백엔드에는 이미 `QuestionLog` 모델과 DB 저장 로직이 구현되어 있어,
API 엔드포인트와 프론트엔드 UI만 추가하면 된다.

---

## 핵심 기능

### 1. 히스토리 목록 조회

최근 질문/답변 목록을 시간 역순으로 표시한다.
- 질문 텍스트, 질문 시각, 처리 시간 (전체 answer는 항목 클릭 시 확장 표시)
- 최대 50개 표시 (페이지네이션 없이 단순 목록)

### 2. 히스토리 항목 상세 보기

목록에서 항목을 클릭하면 해당 질문의 전체 답변과 출처를 표시한다.
- 마크다운 렌더링 적용
- 출처 링크 표시

### 3. 탭 UI

메인 화면에 "질문하기" / "히스토리" 두 개의 탭을 추가한다.
- "질문하기" 탭: 현재 화면 (QuestionForm + AnswerDisplay + SourceList)
- "히스토리" 탭: 과거 Q&A 목록

---

## 데이터 흐름

```
[프론트엔드] 히스토리 탭 클릭
  → GET /api/history?limit=50
  → 백엔드: QuestionLog 테이블 조회 (최신순)
  → 응답: [{id, question, answer, sources, created_at, processing_time_ms}]
  → 프론트엔드: 목록 렌더링

[프론트엔드] 항목 클릭
  → 해당 항목의 answer, sources를 인라인 확장하여 표시
```

---

## 주요 구성 요소

| 구성 요소 | 역할 | 변경 여부 |
|-----------|------|-----------|
| `backend/app/api/history.py` | `GET /api/history` 엔드포인트 | 신규 |
| `backend/app/main.py` | history router 등록 | 수정 |
| `frontend/src/lib/api.ts` | `getHistory()` 함수 추가 | 수정 |
| `frontend/src/components/HistoryTab.tsx` | 히스토리 목록 컴포넌트 | 신규 |
| `frontend/src/components/HistoryItem.tsx` | 히스토리 항목 (확장/축소) 컴포넌트 | 신규 |
| `frontend/src/app/page.tsx` | 탭 상태 관리, 탭 UI 추가 | 수정 |

---

## 비기능 요구사항

- `QuestionLog` 모델 변경 없음 (이미 구현됨)
- DB 마이그레이션 불필요 (기존 테이블 활용)
- 히스토리는 읽기 전용 (삭제 기능 미포함)
- 페이지 새로고침 시 마지막으로 선택된 탭을 유지하지 않음 (항상 "질문하기" 탭 시작)

---

## 범위

### 포함
- `GET /api/history` 엔드포인트 (limit 파라미터)
- 히스토리 탭 UI (목록 + 상세 확장)
- 마크다운 렌더링, 출처 표시

### 제외
- 히스토리 삭제/수정
- 검색/필터 기능
- 페이지네이션
- 히스토리 공유 기능
