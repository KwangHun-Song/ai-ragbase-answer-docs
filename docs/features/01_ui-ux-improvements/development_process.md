# UI/UX 개선 — 개발 프로세스

## 전제 조건

- 없음. 다른 피처와 독립적으로 구현 가능.

---

## 구현 순서

### Step 1. `backend/app/api/ask.py` — 단락 기반 분할로 교체

**목표**: `_split_into_chunks()` → `_split_into_paragraphs()`

```
1. _split_into_chunks() 함수 제거
2. _split_into_paragraphs() 함수 추가
3. 호출부 수정:
   - chunks = _split_into_chunks(answer) 제거
   - paragraphs = _split_into_paragraphs(answer) + enumerate 루프로 교체
```

변경 내용은 design.md "1. ask.py — _split_into_chunks 단락 기반 변경" 참조.

**검증**:
```bash
# 컨테이너에 배포 후 /api/ask 호출 → 응답 토큰이 \n\n 포함 여부 확인
curl -X POST http://localhost:8000/api/ask -d '{"question":"테스트"}'
```

---

### Step 2. `frontend/src/app/page.tsx` — 토큰 조합 로직 수정

**목표**: 공백 삽입 없이 그대로 이어붙이기

```
onToken: (token) => setAnswer((prev) => prev + (prev ? " " : "") + token)
→
onToken: (token) => setAnswer((prev) => prev + token)
```

---

### Step 3. `frontend/src/components/QuestionForm.tsx` — Enter 제출 / IME 처리

**목표**: Ctrl+Enter → Enter 제출, 한국어 IME 조합 중 제출 방지

```
1. handleKeyDown: e.ctrlKey || e.metaKey → !e.shiftKey && !e.nativeEvent.isComposing
2. 타입 변경: KeyboardEvent<HTMLTextAreaElement> → React.KeyboardEvent<HTMLTextAreaElement>
3. placeholder 텍스트 수정: "Ctrl+Enter로 전송" → "Enter로 전송, Shift+Enter로 줄바꿈"
4. 안내 텍스트 수정: "Ctrl+Enter로 전송" → "Enter로 전송 · Shift+Enter로 줄바꿈"
```

---

### Step 4. `frontend/src/components/QuestionForm.tsx` — 제출 후 입력창 유지

**목표**: `setQuestion("")` 제거

```
handleSubmit 내 setQuestion("") 한 줄 제거
```

---

### Step 5. E2E 테스트 수정

대상 파일: `frontend/tests/` 또는 `e2e/` 디렉토리

```
1. Control+Enter → Enter로 변경
2. 제출 후 입력창 비움 검증 → toHaveValue(question) 또는 해당 검증 제거
```

> **IME 테스트 범위**: Playwright는 한국어 IME 조합 시뮬레이션을 지원하지 않는다.
> `isComposing` 관련 동작은 E2E 자동화 대신 브라우저 수동 검증 항목으로 처리한다.
> (완료 조건 "한국어 IME Enter 시 제출 안 됨" 항목은 수동 확인 필요)

**E2E 실행**:
```bash
npx playwright test
```

---

### Step 6. 버전 업데이트 및 배포

```bash
# backend/app/version.py MINOR 버전 올리기
# 컨테이너 배포
MSYS_NO_PATHCONV=1 docker cp backend/app/api/ask.py ai-ragbase-answer-backend-1:/app/app/api/ask.py
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo done"
```

---

## 완료 조건

- [ ] 마크다운 응답이 제목/수평선/볼드 등 정상 렌더링
- [ ] Enter로 제출 동작
- [ ] Shift+Enter로 줄바꿈 동작
- [ ] 한국어 입력 중 받침 확정 Enter 시 제출 안 됨
- [ ] 제출 후 입력창에 이전 질문이 남아 있음
- [ ] E2E 테스트 통과

---

## 참고

`pipeline-progress-streaming` 피처 구현 후 `_split_into_paragraphs`는 제거된다 (실제 토큰 스트리밍으로 대체).
