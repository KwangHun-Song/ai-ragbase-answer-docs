# Markdown Rendering — 설계 문서

## 현재 상태 진단

```
현재 설치 상태:
  react-markdown ^10.1.0  ✅ 설치됨
  remark-gfm              ❌ 미설치 → 표/취소선/autolink 미작동
  @tailwindcss/typography ❌ 미설치 → prose 클래스 스타일 미적용

AnswerDisplay.tsx (파일 확인됨 — frontend/src/components/AnswerDisplay.tsx):
  <div className="prose prose-sm prose-gray max-w-none">  ← typography 플러그인 없어서 무효
    <ReactMarkdown>{answer}</ReactMarkdown>               ← GFM 없이 기본 마크다운만
  </div>
  → page.tsx에서 <AnswerDisplay answer={answer} isLoading={isLoading} />로 사용 중
```

> **[H-1] 컴포넌트 존재 확인**: `AnswerDisplay.tsx` 컴포넌트는 현재 코드에 존재하며
> `page.tsx`에서 import하여 사용 중임. `remark-gfm` 추가만 하면 됨 — 신규 컴포넌트 추출 불필요.

**결과**: 헤딩/목록은 HTML로 변환되나 스타일 없이 plain text처럼 보임. 표는 렌더링 안 됨.

---

> **[M-1] 구현 순서 주의**: `generator.py`의 `_SYSTEM_PROMPT_STREAM`은 이 피처와 Adaptive RAG가
> 각각 수정한다. **Markdown Rendering을 먼저 구현하여 프롬프트를 확정**한 뒤
> Adaptive RAG가 자기 질문 지시를 추가하도록 순서를 지킨다.

---

## 아키텍처 변경 전후

```
[현재]
answer (string)
  → <ReactMarkdown> (remark-gfm 없음)
  → HTML 태그 생성됨
  → prose 클래스 스타일 없음 (typography 플러그인 미설치)
  → 시각적으로 plain text와 거의 동일

[변경 후]
answer (string)
  → <ReactMarkdown remarkPlugins={[remarkGfm]}>
  → HTML 태그 생성 + GFM 표/취소선/autolink 포함
  → prose 클래스가 typography 플러그인으로 스타일 적용
  → GitHub 스타일 마크다운 렌더링
```

---

## 프론트엔드 설계

### 1. 패키지 설치

```bash
cd frontend
npm install remark-gfm @tailwindcss/typography
```

### 2. globals.css — typography 플러그인 등록 (Tailwind v4)

Tailwind v4는 `tailwind.config.ts` 대신 CSS에서 플러그인을 등록한다.

```css
/* globals.css */
@import "tailwindcss";
@plugin "@tailwindcss/typography";   /* ← 추가 */

:root {
  --background: #ffffff;
  --foreground: #171717;
}
/* ... 나머지 유지 */
```

### 3. AnswerDisplay.tsx — remark-gfm 추가

```tsx
"use client";

import ReactMarkdown from "react-markdown";
import remarkGfm from "remark-gfm";

interface AnswerDisplayProps {
  answer: string;
  isLoading: boolean;
}

export default function AnswerDisplay({ answer, isLoading }: AnswerDisplayProps) {
  const hasAnswer = answer.length > 0;

  if (!isLoading && !hasAnswer) return null;

  return (
    <div data-testid="answer" className="rounded-xl bg-white p-6 shadow-sm border border-gray-200">
      <h2 className="mb-4 text-sm font-semibold text-gray-500 uppercase tracking-wide">
        답변
      </h2>

      {isLoading && !hasAnswer ? (
        <LoadingSkeleton />
      ) : (
        <div className="relative">
          <div className="prose prose-sm prose-gray max-w-none leading-7">
            <ReactMarkdown remarkPlugins={[remarkGfm]}>   {/* ← remarkGfm 추가 */}
              {answer}
            </ReactMarkdown>
          </div>
          {isLoading && (
            <span className="inline-block h-4 w-0.5 bg-blue-500 align-middle animate-pulse ml-0.5" />
          )}
        </div>
      )}
    </div>
  );
}
```

### 4. QA 히스토리 탭 동일 적용

`HistoryTab.tsx` 또는 `HistoryItem.tsx`에서 답변을 표시하는 부분도 동일하게 `remarkGfm` 적용.

---

## 백엔드 설계

### generator.py — 스트리밍 프롬프트 확인

현재 `_SYSTEM_PROMPT_STREAM`에 이미 "Format your answer in markdown" 지시 포함됨.
추가로 한국어 답변과 마크다운 구조를 명시적으로 강화한다:

```python
_SYSTEM_PROMPT_STREAM = """\
You are a helpful documentation assistant. Answer the user's question
based ONLY on the provided context from Confluence documents.

Rules:
1. Only use information from the provided context
2. If the context doesn't contain enough information, say so clearly in the same language as the question
3. Format your answer using markdown:
   - Use ## for main sections, ### for subsections
   - Use **bold** for key terms and important values
   - Use bullet lists (-) for enumerations
   - Use tables (| col | col |) when comparing multiple items
   - Use `code` for technical terms, commands, or exact values
4. Answer in Korean unless the question is clearly in another language
5. Start your answer directly without a preamble

Write your answer directly in markdown format (no JSON wrapper)."""
```

---

## 디렉토리 구조 변경

```
frontend/
  package.json            ← remark-gfm, @tailwindcss/typography 추가
  src/
    app/
      globals.css         ← @plugin "@tailwindcss/typography" 추가
    components/
      AnswerDisplay.tsx   ← remarkPlugins={[remarkGfm]} 추가
      HistoryItem.tsx     ← remarkPlugins={[remarkGfm]} 추가 (있는 경우)

backend/app/rag/agents/
  generator.py            ← _SYSTEM_PROMPT_STREAM 강화
```

---

## 알려진 제한사항

| 항목 | 내용 |
|------|------|
| prose 스타일 충돌 | Tailwind v4 + typography 플러그인 조합에서 일부 클래스가 예상과 다르게 동작할 수 있음. 확인 필요. |
| 스트리밍 중 불완전 마크다운 | 토큰이 쌓이는 중간에 `**` 하나만 있는 등 불완전 마크다운 상태가 잠깐 보일 수 있음. react-markdown은 이를 gracefully 처리함. |
| 코드 하이라이팅 | 이번 범위에서는 기본 코드블록 스타일만 적용. syntax highlighting은 추후 `rehype-highlight` 추가로 개선 가능. |
