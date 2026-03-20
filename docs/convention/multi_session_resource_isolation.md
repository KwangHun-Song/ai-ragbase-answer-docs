# 멀티 세션 리소스 격리 컨벤션

여러 CLI 세션에서 여러 프로젝트를 동시에 진행할 때 포트, 컨테이너, 프로세스 충돌을 방지하기 위한 지침.

## 1. 포트 할당 규칙

프로젝트별로 고정 포트 범위를 지정하여 충돌을 방지한다.

| 프로젝트 | 서비스 | 호스트 포트 | 비고 |
|----------|--------|------------|------|
| ai-ragbase-answer | Frontend | 3000 | Next.js |
| ai-ragbase-answer | Backend | 8000 | FastAPI |
| ai-ragbase-answer | ChromaDB | 8100 | 벡터 DB |
| ai-ragbase-answer | PostgreSQL | 5432 | 관계형 DB |
| ai-ragbase-answer | Neo4j HTTP | 7474 | 브라우저 콘솔 |
| ai-ragbase-answer | Neo4j Bolt | 7687 | 드라이버 연결 |
| ai-auto-makepr | Web UI | 3737 | — |
| (신규 프로젝트) | — | 3800-3899 | 프로젝트별 순차 할당 |

**규칙:**
- 동일 포트를 여러 프로젝트에서 절대 사용하지 않는다.
- 새 프로젝트의 포트를 정할 때 이 테이블을 먼저 확인하고 업데이트한다.
- 서버를 시작하기 전에 `netstat -ano | grep :<포트>` 로 점유 상태를 확인한다.

## 2. Docker 컨테이너 네이밍

```
<project-name>-<service>
```

**예시:**
- `ai-ragbase-answer-frontend`, `ai-ragbase-answer-backend`
- `ai-ragbase-answer-postgres`, `ai-ragbase-answer-chromadb`, `ai-ragbase-answer-neo4j`

**규칙:**
- 컨테이너 이름에 반드시 프로젝트 이름을 prefix로 포함한다.
- `docker-compose.yml`에 `container_name`을 명시적으로 지정한다.
- 네트워크도 프로젝트별로 분리한다: `<project-name>-network`

## 3. Docker 포트 매핑

호스트 포트를 프로젝트별로 구분한다.

| 서비스 | ai-ragbase-answer | 기타 프로젝트 |
|--------|-------------------|--------------|
| PostgreSQL | 5432 (기본) | 5433, 5434, ... |
| Neo4j HTTP | 7474 (기본) | 7475, 7476, ... |
| Neo4j Bolt | 7687 (기본) | 7688, 7689, ... |
| ChromaDB | 8100 | 8101, 8102, ... |

**규칙:**
- 기본 포트(5432, 7474 등)는 한 프로젝트만 사용한다.
- 나머지 프로젝트는 +1, +2 방식으로 오프셋한다.
- `docker-compose.yml`에서 호스트 포트를 항상 명시한다 (`<host>:<container>`).

## 4. 서버 프로세스 관리

### 시작 전 확인
```bash
# 포트 점유 프로세스 확인
netstat -ano | grep :<PORT>

# 점유 프로세스 강제 종료 (Windows)
cmd //c "taskkill /PID <PID> /F"
```

### 종료 규칙
- 작업 완료 후 반드시 개발 서버를 종료한다.
- 백그라운드 프로세스는 세션 종료 전 정리한다.
- `pkill`은 Windows에서 동작하지 않으므로 `taskkill`을 사용한다.

## 5. 환경 변수 격리

- `.env` 파일은 프로젝트 루트에만 두고 글로벌 환경 변수를 오염시키지 않는다.
- `PORT`, `DATABASE_URL` 등 공통 환경 변수는 반드시 `.env`에 명시하고, 시스템 환경 변수에 의존하지 않는다.
- 서로 다른 프로젝트의 `.env`가 동일한 포트나 DB를 가리키지 않도록 주의한다.

## 6. Git 브랜치 / Worktree 격리

- 같은 레포지토리를 여러 세션에서 동시에 작업할 경우 Git worktree를 사용해 격리한다.
- 서로 다른 세션이 동일 브랜치를 동시에 수정하지 않는다.
- `git stash` 또는 worktree를 사용하여 작업 컨텍스트를 분리한다.

## 7. 임시 파일 격리

- 임시 파일은 프로젝트 디렉토리 내에 생성한다 (`.tmp/`, `.cache/` 등).
- 글로벌 temp 디렉토리(`%TEMP%`)에 프로젝트별 서브디렉토리를 사용한다.
- 테스트 출력, 스크린샷 등은 프로젝트 루트 아래에 저장한다.

## 8. 체크리스트

새 세션을 시작하거나 새 프로젝트를 추가할 때:

- [ ] 이 문서의 포트 테이블에 충돌이 없는지 확인
- [ ] Docker 컨테이너 이름에 프로젝트 prefix 포함 확인
- [ ] Docker 호스트 포트 매핑이 다른 프로젝트와 겹치지 않는지 확인
- [ ] `.env` 파일의 포트/DB URL이 고유한지 확인
- [ ] 이전 세션의 좀비 프로세스가 없는지 확인
