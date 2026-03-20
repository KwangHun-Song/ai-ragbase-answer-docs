# 컨테이너 개발 컨벤션

## Python 파일을 컨테이너에 반영할 때

### 필수 순서

```bash
# 1. 파일 복사
MSYS_NO_PATHCONV=1 docker cp <로컬 경로> ai-ragbase-answer-backend-1:<컨테이너 경로>

# 2. pycache 반드시 제거 (이 단계를 빠뜨리면 변경사항이 적용되지 않음)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo 'pyc cache cleared'"

# 3. 프로세스 재시작
```

### 이유

Python은 `.py` 파일을 처음 import할 때 `.pyc` (bytecode) 파일을 `__pycache__/` 디렉터리에 저장합니다.
이후 실행 시 Python은 `.py` 파일의 수정 시간(mtime)과 `.pyc`의 타임스탬프를 비교하여 재컴파일 여부를 결정합니다.

`docker cp`로 파일을 복사하면 mtime이 예상과 다르게 설정될 수 있어, **기존 `.pyc` 캐시가 계속 사용될 수 있습니다**.
결과적으로 파일을 복사했는데도 변경사항이 전혀 반영되지 않는 문제가 발생합니다.

### 자주 쓰는 파일 경로

| 로컬 경로 | 컨테이너 경로 |
|-----------|--------------|
| `backend/app/sync/scheduler.py` | `/app/app/sync/scheduler.py` |
| `backend/app/sync/confluence_client.py` | `/app/app/sync/confluence_client.py` |
| `scripts/run_sync.py` | `/app/scripts/run_sync.py` |
| `scripts/sync_monitor.py` | `/app/scripts/sync_monitor.py` |

### 여러 파일을 한번에 복사할 때

```bash
# 복사
MSYS_NO_PATHCONV=1 docker cp backend/app/sync/scheduler.py ai-ragbase-answer-backend-1:/app/app/sync/scheduler.py
MSYS_NO_PATHCONV=1 docker cp backend/app/sync/confluence_client.py ai-ragbase-answer-backend-1:/app/app/sync/confluence_client.py
MSYS_NO_PATHCONV=1 docker cp scripts/run_sync.py ai-ragbase-answer-backend-1:/app/scripts/run_sync.py

# pycache 일괄 제거 (1번만 실행하면 됨)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null; echo 'pyc cache cleared'"
```

---

## sync 재시작 전체 절차

```bash
# 1. 기존 프로세스 PID 찾기
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "grep -rl run_sync /proc/*/cmdline 2>/dev/null"

# 2. 프로세스 종료
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "kill <PID>"

# 3. 파일 복사 (변경사항이 있을 때)
MSYS_NO_PATHCONV=1 docker cp backend/app/sync/scheduler.py ai-ragbase-answer-backend-1:/app/app/sync/scheduler.py

# 4. pycache 제거
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c \
  "find /app -name '*.pyc' -delete; find /app -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null"

# 5. [진행중] 상태 리셋 (필요 시)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c "
text = open('/app/docs/sync_progress.md', encoding='utf-8').read()
text = text.replace('| [진행중] | SPACE_KEY |', '| [ ] | SPACE_KEY |')
open('/app/docs/sync_progress.md', 'w', encoding='utf-8').write(text)
print('Reset done')
"

# 6. sync 재시작
MSYS_NO_PATHCONV=1 docker exec -d ai-ragbase-answer-backend-1 bash -c \
  "python -u /app/scripts/run_sync.py > /app/sync.log 2>&1"
```

---

## 로그 확인

```bash
# sync 진행 로그 (scheduler/client 로그만)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "grep -a 'app.sync' /app/sync.log"

# 전체 로그 최신 20줄
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "tail -20 /app/sync.log"

# 완료/실패 항목만
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "grep -a '✓\|✗\|완료\|실패' /app/sync.log"
```

---

## 버전 관리

### 개요

`backend/app/version.py`에 버전 정보를 관리한다.
컨테이너에 파일을 업로드할 때 버전을 올려두면, 동기화 재시작 후 실제로 새 코드가 실행되고 있는지 로그로 확인할 수 있다.

```
형식: MAJOR.MINOR.PATCH
  - PATCH: 버그 수정, 로그 추가 등 소규모 변경
  - MINOR: 성능 개선, 기능 추가
  - MAJOR: 파이프라인 구조 변경 등 대규모 변경
```

### 배포 절차

```bash
# 1. version.py 버전 올리기 (로컬)
# backend/app/version.py 에서 __version__ = "1.0.0" → "1.1.0" 등으로 수정

# 2. version.py 컨테이너에 복사
MSYS_NO_PATHCONV=1 docker cp backend/app/version.py ai-ragbase-answer-backend-1:/app/app/version.py

# 3. 나머지 변경 파일 복사 + pycache 제거 (위 절차 참고)

# 4. sync 재시작 후 로그에서 버전 확인
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "head -5 /app/sync.log"
```

### 버전 확인 명령

```bash
# 컨테이너에서 현재 버전 직접 확인
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 python3 -c \
  "from app.version import __version__; print(__version__)"

# sync.log 첫 줄에서 버전 확인 (run_sync.py 시작 시 출력)
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 bash -c "grep -a 'version' /app/sync.log | head -3"
```

### 규칙

- 컨테이너에 파일을 업로드할 때는 **반드시** 버전을 먼저 올린다.
- 동기화 재시작 후 로그 첫 줄에서 버전을 확인하여 새 코드가 반영됐는지 검증한다.
- 버전 변경은 커밋에 포함하여 git 이력으로 추적한다.

---

## Windows Git Bash 주의사항

모든 `docker exec` 명령에 `MSYS_NO_PATHCONV=1`을 붙여야 합니다.
붙이지 않으면 Git Bash가 `/app/...` 경로를 `C:/Program Files/Git/app/...`으로 변환합니다.

```bash
# 잘못된 예
docker exec ai-ragbase-answer-backend-1 tail -f /app/sync.log

# 올바른 예
MSYS_NO_PATHCONV=1 docker exec ai-ragbase-answer-backend-1 tail -f /app/sync.log
```
