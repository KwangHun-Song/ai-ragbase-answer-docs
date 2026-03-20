# 설정 탭 — 피처 컨셉

## 개요

현재 LLM API 키와 모델 설정은 `.env` 파일에 하드코딩되어 있어 변경 시 컨테이너 재시작이 필요하다.
설정 탭을 통해 UI에서 API 키, LLM 프록시 URL, 사용 모델을 런타임에 변경할 수 있도록 한다.

---

## 핵심 기능

### 1. API 연결 방식 선택

두 가지 모드를 지원한다:

**모드 A — OpenAI 직접 연결**
- OpenAI API 키 입력 (`sk-...`)
- 모델 목록을 OpenAI `/v1/models`로 동적 조회

**모드 B — LiteLLM 프록시 연결**
- 프록시 URL 입력 (예: `https://litellm.example.com`)
- 프록시 API 키 입력
- 모델 목록을 프록시의 `/v1/models`로 동적 조회

### 2. 모델 선택

API 키 입력 후 "모델 목록 불러오기" 버튼으로 사용 가능한 모델을 조회한다.
- GPT 계열 모델 필터링 (`gpt-` 접두사)
- 드롭다운에서 선택
- Analyzer / Generator / Verifier 에이전트 모두 동일 모델 사용 (단일 선택)

### 3. 설정 저장 및 적용

설정을 저장하면 즉시 다음 `/api/ask` 요청부터 적용된다.
- 설정은 PostgreSQL `app_settings` 테이블에 저장 (재시작 후에도 유지)
- `.env`의 기본값보다 DB 설정이 우선 적용
- API 키는 저장 후 마스킹 처리 (`sk-...****`)

---

## 동작 흐름

```
[프론트엔드] 설정 탭 클릭
  → GET /api/settings → 현재 설정 표시

[사용자] API 키 입력 → "모델 불러오기" 클릭
  → POST /api/settings/models {base_url, api_key}  (body로 전달, URL 노출 방지)
  → 백엔드: /v1/models 호출 → 전체 모델 목록 반환 (gpt 계열 우선 정렬)
  → 드롭다운 갱신

[사용자] 모델 선택 → "저장" 클릭
  → POST /api/settings {mode, api_key, base_url, model}
  → 백엔드: app_settings 테이블 upsert
  → 즉시 적용 (다음 /api/ask부터)
```

---

## 주요 구성 요소

| 구성 요소 | 역할 | 변경 여부 |
|-----------|------|-----------|
| `backend/app/models/app_settings.py` | `app_settings` 테이블 모델 | 신규 |
| `backend/alembic/versions/0003_add_app_settings.py` | DB 마이그레이션 | 신규 |
| `backend/app/core/settings_store.py` | 설정 조회/저장 로직, 런타임 오버라이드 | 신규 |
| `backend/app/api/settings.py` | 설정 CRUD + 모델 목록 조회 API | 신규 |
| `frontend/src/lib/api.ts` | 설정 API 함수 추가 | 수정 |
| `frontend/src/components/SettingsTab.tsx` | 설정 탭 UI | 신규 |
| `frontend/src/app/page.tsx` | 탭에 설정 탭 추가 | 수정 |
| `backend/app/rag/agents/*.py` | 설정 스토어에서 모델명 조회 | 수정 |

---

## 비기능 요구사항

- API 키는 DB에 평문 저장 (내부 운영 도구이므로 허용)
- `.env` 기본값은 DB 설정이 없을 때 폴백으로 사용 (하위 호환)
- 잘못된 API 키 입력 시 명확한 오류 메시지 표시
- 모델 목록 조회 실패 시 수동 입력 가능

---

## 범위

### 포함
- API 연결 모드 선택 (OpenAI 직접 / 프록시)
- API 키, Base URL 입력
- 모델 목록 동적 조회 및 드롭다운 선택
- 설정 저장/로드 (PostgreSQL)
- 런타임 즉시 적용

### 제외
- 임베딩 모델 변경 (text-embedding-3-small 고정)
- 에이전트별 개별 모델 설정
- API 키 암호화
- 설정 내보내기/가져오기
