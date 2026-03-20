# 질문/답변 히스토리 탭 — 개발 프로세스

## 전제 조건

- `ui-ux-improvements` 피처 완료 후 구현 권장 (page.tsx 탭 구조 공유)
- `QuestionLog.created_at` 필드 존재 확인 완료 (마이그레이션 불필요)

---

## 구현 순서

### Step 1. `backend/app/api/history.py` (신규)

`GET /api/history` 엔드포인트 구현:

```
1. history.py 파일 신규 생성
2. QuestionLog 조회: order_by(desc(created_at)).limit(limit)
3. 응답: id, question, answer, sources, processing_time_ms, created_at
```

설계 상세는 design.md "API 엔드포인트" 섹션 참조.

---

### Step 2. `backend/app/main.py` — 라우터 등록

```python
from app.api.history import router as history_router
app.include_router(history_router)
```

**검증**:
```bash
# 컨테이너 배포 후
curl http://localhost:8000/api/history?limit=5
```

---

### Step 3. `frontend/src/lib/api.ts` — getHistory() 추가

```
1. HistoryItem, HistoryResponse 인터페이스 추가
2. getHistory(limit = 50) 함수 추가
```

설계 상세는 design.md "api.ts" 섹션 참조.

---

### Step 4. `frontend/src/components/HistoryItem.tsx` (신규)

아코디언 항목 컴포넌트:

```
1. 헤더: 날짜(toLocaleString("ko-KR")), 처리 시간(초), 질문(line-clamp-2)
2. 확장 영역: ReactMarkdown으로 answer 렌더링, SourceList 재사용
3. useState(expanded) 토글
```

설계 상세는 design.md "HistoryItem.tsx" 섹션 참조.

---

### Step 5. `frontend/src/components/HistoryTab.tsx` (신규)

목록 컴포넌트:

```
1. useEffect(() => { getHistory()... }, []) — 마운트 시 getHistory() 호출
2. loading / error / 빈 목록 상태 처리
3. HistoryItemComponent 목록 렌더링
```

---

### Step 6. `frontend/src/app/page.tsx` — 탭 UI 추가

```
1. Tab 타입에 "history" 추가
2. 탭 헤더 버튼 추가
3. {activeTab === "history" && <HistoryTab />} 조건부 렌더링
```

> **조건부 렌더링 의도**: `HistoryTab`을 unmount/remount하여 탭 전환마다 최신 데이터를 자동 조회한다.

---

### Step 7. E2E 테스트 (선택)

```
1. 히스토리 탭 클릭 → 목록 표시 확인
2. 항목 클릭 → 답변/출처 확장 확인
3. 빈 목록 상태 메시지 확인
```

---

### Step 8. 버전 업데이트 및 배포

```bash
# backend/app/version.py MINOR 버전 올리기
MSYS_NO_PATHCONV=1 docker cp backend/app/api/history.py ai-ragbase-answer-backend-1:/app/app/api/history.py
MSYS_NO_PATHCONV=1 docker cp backend/app/main.py ai-ragbase-answer-backend-1:/app/app/main.py
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
```

---

## 완료 조건

- [ ] `GET /api/history` 응답 정상 (최신순 50건)
- [ ] 히스토리 탭 클릭 시 목록 표시
- [ ] 항목 클릭 시 답변/출처 확장
- [ ] 빈 목록 시 안내 메시지 표시
- [ ] 날짜가 한국어 형식으로 표시
