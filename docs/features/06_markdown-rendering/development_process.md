# Markdown Rendering — 개발 프로세스

## 전제 조건

- **pipeline-control, adaptive-rag보다 먼저 구현** (generator.py `_SYSTEM_PROMPT_STREAM`을 이 피처에서 확정한 뒤 adaptive-rag가 추가 수정)
- 프론트엔드 개발 서버(`npm run dev`) 실행 가능 상태

---

## 구현 순서

### Step 1 & 2 (병렬 가능) — 패키지 설치 + globals.css 수정

**Step 1. 패키지 설치**
```bash
cd frontend
npm install remark-gfm @tailwindcss/typography
```

**Step 2. `frontend/src/app/globals.css` — typography 플러그인 등록**

```css
@import "tailwindcss";
@plugin "@tailwindcss/typography";   /* ← 추가 */
```

설계 상세는 design.md "globals.css" 섹션 참조.

---

### Step 3 & 4 (병렬 가능) — 컴포넌트 수정

**Step 3. `frontend/src/components/AnswerDisplay.tsx` — remarkGfm 추가**

```tsx
import remarkGfm from "remark-gfm";
// ...
<ReactMarkdown remarkPlugins={[remarkGfm]}>{answer}</ReactMarkdown>
```

설계 상세는 design.md "AnswerDisplay.tsx" 섹션 참조.

**Step 4. `frontend/src/components/HistoryItem.tsx` — remarkGfm 동일 적용**

히스토리 탭 답변 표시 부분도 동일하게 수정하여 렌더링 일관성 유지.

---

### Step 5. `backend/app/rag/agents/generator.py` — 프롬프트 강화

`_SYSTEM_PROMPT_STREAM`에 마크다운 구조화 지시 추가:
- `##` 대제목, `###` 소제목 사용 지시
- `**bold**` 핵심 용어 강조 지시
- 표, 목록, 코드블록 사용 규칙 추가
- 한국어 우선 답변 명시

설계 상세는 design.md "generator.py" 섹션 참조.

**검증**:
```bash
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
from app.rag.agents.generator import _SYSTEM_PROMPT_STREAM
print(_SYSTEM_PROMPT_STREAM[:300])
"
# 마크다운 구조화 지시(##, **bold**, 표 등)가 포함됐는지 확인
```

---

### Step 6. 통합 테스트

```
1. 브라우저에서 질문 전송 → 답변이 마크다운으로 렌더링되는지 확인
   - 헤딩(##, ###)이 시각적으로 구분됨
   - **굵은 텍스트**가 bold로 표시됨
   - 목록(-)이 bullet point로 표시됨
   - 표(|col|col|)가 테이블로 렌더링됨
2. QA 히스토리 탭에서도 동일하게 렌더링되는지 확인
3. 스트리밍 중 깜빡임 또는 레이아웃 깨짐 없는지 확인
4. 빌드 오류 없는지 확인: npm run build
```

---

### Step 7. 버전 업데이트 및 배포

```bash
# backend/app/version.py PATCH 버전 올리기 (프롬프트 수정)
# 프론트엔드는 바인드 마운트 없으므로 컨테이너 재빌드 필요
docker compose up -d --build frontend
```

---

## 설계 검증

| 설계 항목 | 태스크 반영 여부 | 비고 |
|-----------|-----------------|------|
| remark-gfm 설치 | ✅ Step 1 | |
| @tailwindcss/typography 설치 | ✅ Step 1 | |
| globals.css @plugin 추가 | ✅ Step 2 | Tailwind v4 방식 |
| AnswerDisplay.tsx remarkGfm | ✅ Step 3 | |
| HistoryItem.tsx remarkGfm | ✅ Step 4 | |
| generator.py 프롬프트 강화 | ✅ Step 5 | |
| XSS 방지 | ✅ react-markdown 기본 동작 | 별도 코드 불필요 |
| 스트리밍 중 불완전 마크다운 | ✅ Step 6 테스트 항목 | 허용 가능한 제한사항 |

**설계 불일치 없음 — 모든 설계 항목이 태스크에 반영됨.**

---

## 완료 조건

- [ ] `npm install remark-gfm @tailwindcss/typography` 완료
- [ ] `globals.css`에 `@plugin "@tailwindcss/typography"` 추가됨
- [ ] 답변 영역에서 헤딩/굵기/목록/표 정상 렌더링 확인
- [ ] 히스토리 탭 답변도 동일하게 렌더링 확인
- [ ] 스트리밍 중 레이아웃 깨짐 없음
- [ ] `generator.py` 프롬프트에 마크다운 구조화 지시 포함
- [ ] `npm run build` 오류 없음
