# 통합 동기화 가이드 (Integration Sync Guide)

## 1. 사전 조건

### 환경변수 설정

`.env` 파일에 다음 값들이 설정되어 있어야 합니다:

```env
# Confluence 연결
CONFLUENCE_BASE_URL=https://your-domain.atlassian.net
CONFLUENCE_USERNAME=your-email@example.com
CONFLUENCE_API_TOKEN=your-api-token
CONFLUENCE_SPACES=DEV,HR  # 기본 동기화 대상 (선택적 동기화 시 무시 가능)

# 외부 서비스
OPENAI_API_KEY=sk-your-openai-api-key-here
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/ragbase
CHROMA_HOST=localhost
CHROMA_PORT=8000
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your-password
```

### Docker 서비스 기동

```bash
docker compose up -d
```

필수 서비스가 모두 healthy 상태인지 확인:

```bash
docker compose ps
```

| 서비스     | 포트  | 용도              |
|-----------|-------|-------------------|
| postgres  | 5432  | 페이지 메타데이터    |
| chromadb  | 8000  | 벡터 임베딩 저장    |
| neo4j     | 7687  | 지식 그래프         |
| backend   | 8080  | FastAPI 서버       |
| frontend  | 3000  | React UI          |

## 2. 스페이스 목록 조회

동기화 전에 Confluence에 어떤 스페이스가 있는지, 각 스페이스에 페이지가 몇 개인지 확인합니다.

```bash
curl -s http://localhost:8080/api/spaces | python -m json.tool
```

응답 예시:

```json
[
  {"key": "DEV", "name": "Development", "page_count": 42},
  {"key": "HR", "name": "Human Resources", "page_count": 15},
  {"key": "OPS", "name": "Operations", "page_count": 8}
]
```

## 3. 동기화할 스페이스 선택

응답을 확인한 후, 동기화할 스페이스를 선택합니다. 전체 동기화는 시간이 걸릴 수 있으므로 소규모 스페이스부터 테스트하는 것을 권장합니다.

## 4. 동기화 실행

### 선택적 동기화 (권장)

특정 스페이스만 동기화:

```bash
curl -X POST http://localhost:8080/api/sync \
  -H "Content-Type: application/json" \
  -d '{"space_keys": ["DEV"]}'
```

### 전체 동기화

`CONFLUENCE_SPACES` 환경변수에 설정된 모든 스페이스 동기화:

```bash
curl -X POST http://localhost:8080/api/sync
```

응답 예시:

```json
{
  "message": "Sync triggered successfully",
  "results": {
    "spaces": [
      {
        "space_key": "DEV",
        "total_pages": 42,
        "processed": 42,
        "changed": 42,
        "embedded": 156,
        "status": "completed"
      }
    ]
  }
}
```

## 5. 동기화 상태 확인

```bash
curl -s http://localhost:8080/api/sync/status | python -m json.tool
```

응답 예시:

```json
{
  "last_sync": {
    "status": "completed",
    "started_at": "2026-02-27T10:00:00",
    "completed_at": "2026-02-27T10:05:30",
    "processed_pages": 42,
    "error_message": null
  }
}
```

## 6. 데이터 검증 체크리스트

### PostgreSQL — 페이지 메타데이터

```bash
docker compose exec postgres psql -U ragbase -c "SELECT space_key, COUNT(*) FROM confluence_pages GROUP BY space_key;"
```

### ChromaDB — 벡터 임베딩

```bash
curl -s http://localhost:8000/api/v1/collections | python -m json.tool
```

컬렉션의 `count`가 0보다 큰지 확인합니다.

### Neo4j — 지식 그래프

Neo4j Browser (`http://localhost:7474`)에서 확인:

```cypher
// Space 노드 수
MATCH (s:Space) RETURN count(s);

// Page 노드 수
MATCH (p:Page) RETURN count(p);

// Chunk 노드 수
MATCH (c:Chunk) RETURN count(c);

// 관계 확인
MATCH ()-[r]->() RETURN type(r), count(r);
```

## 7. RAG 파이프라인 테스트

실제 데이터가 저장된 후 질문-응답 파이프라인을 테스트합니다:

```bash
curl -X POST http://localhost:8080/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "동기화된 페이지의 주요 내용은 무엇인가요?"}'
```

특정 스페이스로 범위를 좁혀서 테스트:

```bash
curl -X POST http://localhost:8080/api/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "개발 가이드라인이 뭐야?", "space_key": "DEV"}'
```

응답에 `sources`가 포함되고 `verification_passed: true`이면 파이프라인이 정상 작동하는 것입니다.

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `GET /api/spaces` 빈 배열 | Confluence 인증 실패 | `.env`의 URL, 사용자명, API 토큰 확인 |
| 동기화 후 ChromaDB 비어있음 | OpenAI API 키 누락/만료 | `OPENAI_API_KEY` 확인 |
| Neo4j 그래프 노드 없음 | Neo4j 연결 실패 | `NEO4J_URI`, 인증 정보 확인 |
| `embedded: 0` 응답 | 모든 페이지가 이미 동기화됨 | content_hash가 변경된 페이지만 재임베딩 |
