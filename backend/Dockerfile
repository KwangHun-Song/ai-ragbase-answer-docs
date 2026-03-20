FROM python:3.12-slim

WORKDIR /app

# 의존성 먼저 복사 (레이어 캐시 활용 — 코드 변경 시 pip install 재실행 방지)
COPY requirements.txt .
# chromadb(chroma-hnswlib)가 C++ 컴파일을 필요로 하므로 build-essential 설치 후 제거
RUN apt-get update && apt-get install -y --no-install-recommends build-essential \
    && pip install --no-cache-dir -r requirements.txt \
    && apt-get purge -y build-essential \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/*

# 앱 코드 복사 (불필요한 파일 제외)
COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .

# DB 마이그레이션 후 앱 실행
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

EXPOSE 8000

ENTRYPOINT ["./entrypoint.sh"]
