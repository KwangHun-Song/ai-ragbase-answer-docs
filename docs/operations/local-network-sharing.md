# 사내망 로컬 서버 공유 가이드

> 이 프로젝트는 GitOps 없이 로컬 PC에서 전체 스택을 운영하고,
> 사내망 IP를 팀에 공유하는 방식으로 서비스합니다.

---

## 구조 요약

```
팀원 브라우저
  → http://<YOUR_IP>:3000  (프론트엔드)
  → http://<YOUR_IP>:8000  (백엔드 API)
  → 로컬 PC의 Docker 컨테이너들
       ├── frontend   :3000
       ├── backend    :8000
       ├── postgres   :5432
       ├── chromadb   :8100
       └── neo4j      :7687
```

---

## 최초 설정

### 1. .env 파일 수정

프로젝트 루트의 `.env` 파일에서 아래 두 항목을 IP 주소로 변경합니다.

```env
# 기존 (로컬 개발용)
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
CORS_ORIGINS=http://localhost:3000

# 사내망 공유용으로 변경 (<YOUR_IP> 자리에 실제 IP 입력)
NEXT_PUBLIC_BACKEND_URL=http://<YOUR_IP>:8000
CORS_ORIGINS=http://<YOUR_IP>:3000
```

> 현재 IP 확인: `cmd → ipconfig → 이더넷 어댑터 → IPv4 주소`

### 2. 재빌드 후 실행

```bash
docker compose up -d --build
```

`--build`는 반드시 포함합니다. `NEXT_PUBLIC_BACKEND_URL`은 빌드 시점에 번들에 포함되므로
값이 바뀔 때마다 재빌드가 필요합니다.

### 3. 접속 확인

```bash
# 백엔드 정상 여부
curl http://<YOUR_IP>:8000/health

# 프론트엔드: 브라우저에서 http://<YOUR_IP>:3000
```

### 4. 팀 공유

```
📌 AI 문서 검색 시스템
접속 주소: http://<YOUR_IP>:3000
(사내망에서만 접속 가능)
```

---

## IP 변경 시 대응 절차

IP가 바뀌는 경우:
- PC 재시작 후
- 네트워크 케이블 재연결 후
- 공유기 재시작 후
- DHCP 리스 만료 후 (약 15일 주기)

### 증상

팀원이 기존 주소로 접속 시 "연결할 수 없음" 오류 발생.

### 대응 (5분 소요)

**Step 1. 새 IP 확인**

```
Windows 키 + R → cmd → 엔터
ipconfig
→ "이더넷 어댑터" 아래 IPv4 주소 확인
예: 172.16.51.35
```

**Step 2. .env 파일 수정**

프로젝트 루트 `.env` 파일에서 IP 부분만 교체:

```env
NEXT_PUBLIC_BACKEND_URL=http://172.16.51.35:8000   ← 새 IP
CORS_ORIGINS=http://172.16.51.35:3000              ← 새 IP
```

**Step 3. 재빌드 및 재시작**

```bash
docker compose up -d --build
```

**Step 4. 확인 및 재공유**

```bash
curl http://172.16.51.35:8000/health
# → {"status": "ok", "version": "..."}
```

팀에 새 주소 공유:
```
📌 AI 문서 검색 시스템 주소가 변경되었습니다.
새 주소: http://172.16.51.35:3000
```

---

## PC 절전/종료 시

| 상황 | 결과 |
|------|------|
| PC 절전 모드 | 서비스 일시 중단 (데이터 보존) |
| PC 재시작 | 서비스 중단 → `docker compose up -d`로 복구 |
| PC 종료 | 서비스 중단 → 켠 후 `docker compose up -d`로 복구 |

### PC 켠 후 복구

```bash
# 프로젝트 폴더에서
docker compose up -d
```

`--build` 없이 실행해도 됩니다. IP가 바뀌지 않았다면 이것으로 충분합니다.

---

## 로컬 개발로 돌아갈 때

사내 공유를 중단하고 혼자 개발할 때는 `.env`를 원래대로 되돌립니다.

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
CORS_ORIGINS=http://localhost:3000
```

```bash
docker compose up -d --build
```
