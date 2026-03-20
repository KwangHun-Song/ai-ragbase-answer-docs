# Markdown Rendering — 코드 리뷰

**리뷰 일자**: 2026-03-09
**리뷰어**: Claude (claude-sonnet-4-6)
**대상 파일**:
- `frontend/src/components/AnswerDisplay.tsx` (신규)
- `frontend/src/components/HistoryItem.tsx`
- `frontend/src/app/page.tsx`
- `frontend/package.json`
- `backend/app/rag/agents/generator.py`

---

## 전체 평가

**설계 문서 대비 완벽히 구현됨. 지적할 이슈 없음.**

설계 리뷰에서 제기한 H-1(AnswerDisplay.tsx 존재 여부 불일치)은 컴포넌트를 신규 분리하는 방향으로 올바르게 해결됨. M-1(generator 프롬프트 충돌 가능성)도 Markdown Rendering이 먼저 적용된 후 Adaptive RAG가 해당 프롬프트를 확장하는 방식으로 자연스럽게 처리됨.

---

## 잘 된 점

- `AnswerDisplay.tsx` 신규 컴포넌트로 분리 후 `page.tsx`에서 사용 — 재사용성 확보
- `remark-gfm ^4.0.1` 설치 및 `AnswerDisplay.tsx`, `HistoryItem.tsx` 양쪽 모두 적용 — 렌더링 일관성
- `@tailwindcss/typography ^0.5.19` 설치 및 `prose prose-sm prose-gray` 클래스 적용
- `generator.py _SYSTEM_PROMPT_STREAM` 구조화 마크다운 지시 강화 (##, **bold**, 표, 코드 등 명시)
- 스트리밍 중 커서 깜빡임 애니메이션 (`animate-pulse`) 유지 — 로딩 UX 유지
- XSS 위험 없음 — `dangerouslySetInnerHTML` 미사용, `react-markdown` 기본 sanitization 활용
