# Pipeline Control — 컨셉 문서

## 개요

현재 RAG 파이프라인은 모든 답변에 대해 항상 Verifier 검증 → 실패 시 Generator 재생성 과정을 거친다.
이 과정은 LLM 호출이 최소 2회(Generator + Verifier), 최대 4회(재생성 포함)로 latency와 비용이 증가한다.

실제 사용에서 검증 단계가 오히려 문제가 되는 경우가 있다:
- Verifier가 답변을 과도하게 거부하여 빈 답변 반환
- 검증 실패 → 재생성 → 또 검증 실패 → 최종 빈 답변

이 피처는 Verifier 실행 여부를 설정에서 제어할 수 있도록 하여 사용성과 응답 속도를 개선한다.

---

## 핵심 기능

### 1. Verifier 선택적 실행

Settings에서 검증 모드를 선택할 수 있다:

| 모드 | 동작 | 권장 상황 |
|------|------|-----------|
| `none` (기본값) | Generator 답변을 바로 출력 | 빠른 응답, 일반 사용 |
| `soft` | 검증 실패해도 원본 답변 출력 (경고만 표시) | 품질 모니터링 |
| `strict` | 기존 동작 (검증 실패 시 재생성) | 정확성 최우선 |

**기본값을 `none`으로 변경**: 대부분의 경우 Generator가 충분히 좋은 답변을 생성하므로 검증 없이 출력.

### 2. 재생성 횟수 제어

현재 하드코딩된 최대 재시도 횟수(1회)를 설정에서 조정 가능하게 한다.

```
verification_mode: none | soft | strict
max_retries: 0 | 1 | 2  (기본: 0, none 모드 시 무시)
```

### 3. 기존 Settings Tab 통합

이미 구현된 Settings Tab(`/api/settings`)에 새 설정 항목을 추가한다.
런타임에 즉시 적용되며, DB에 저장되어 재시작 후에도 유지된다.

---

## 동작 흐름

### 모드별 파이프라인

**`none` 모드 (기본값):**
```
Analyzer → Retriever → Generator → 즉시 출력
```

**`soft` 모드:**
```
Analyzer → Retriever → Generator → Verifier
  → 검증 통과: 출력
  → 검증 실패: 원본 답변 출력 (UI에 "검증 미통과" 표시)
```

**`strict` 모드 (현재 동작):**
```
Analyzer → Retriever → Generator → Verifier
  → 검증 통과: 출력
  → 검증 실패: Generator 재실행 (최대 max_retries회)
  → 재생성도 실패: 빈 답변 또는 오류 메시지
```

---

## 주요 구성 요소

| 구성 요소 | 역할 | 변경 여부 |
|-----------|------|-----------|
| `rag/pipeline.py` | verification_mode에 따라 Verifier 노드 분기 | 수정 |
| `agents/verifier.py` | soft 모드 지원 (결과 반영 방식 변경) | 수정 |
| `core/settings_store.py` | `verification_mode`, `max_retries` 설정 추가 | 수정 |
| `api/settings.py` | 새 설정 항목 노출 | 수정 |
| `frontend/src/components/SettingsTab.tsx` | 검증 모드 선택 UI 추가 | 수정 |

---

## 비기능 요구사항

- **Latency 개선**: `none` 모드에서 LLM 호출 1~2회 감소 → 응답 시간 약 2~5초 단축
- **비용 절감**: Verifier 호출 제거로 토큰 비용 약 30~50% 감소
- **설정 즉시 반영**: settings_store 캐시 기반으로 재시작 없이 적용
- **하위 호환성**: 기존 동작(`strict`)을 명시적 설정으로 복원 가능

---

## 범위 및 제한사항

### 포함 범위

- Verifier 모드 설정 (`none` / `soft` / `strict`)
- 최대 재시도 횟수 설정
- Settings Tab UI에 검증 모드 선택 컴포넌트 추가
- 기본값 `none`으로 변경

### 제외 범위

- Verifier 로직 자체 개선 (품질 향상은 별도 작업)
- 질문 유형별 검증 모드 자동 선택 (일괄 설정만 지원)
