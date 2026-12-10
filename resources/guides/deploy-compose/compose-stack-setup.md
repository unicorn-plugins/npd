# Compose 통합 스택 구성 가이드

> 본 가이드는 `skills/deploy-compose/SKILL.md`의 Phase 2 / Step 1·3, Phase 3 / Step 2, Phase 4에서 호출됨.  
> VM 1대에 docker compose 하나로 백킹서비스·백엔드·프론트엔드·AI·웹서버를 배포하는 절차를 정의.

## 목적

- 레지스트리·K8s 없이 VM에서 직접 이미지를 빌드하고 전체 서비스를 기동
- 외부 공개 포트는 웹서버(게이트웨이) 컨테이너만 사용, 나머지 서비스는 compose 내부 네트워크로만 통신
- 기동 순서(백킹서비스 healthy → 마이그레이션 완료 → 앱 → 게이트웨이)를 compose 기능으로 보장

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 개발용 compose | `docker-compose.yml` (프로젝트 루트) | 백킹서비스 정의(이미지·환경변수·healthcheck) 참조 |
| 루트 환경파일 | `.env` (gitignore 대상, 없으면 `.env.example`) | 백킹서비스 자격증명, AI 서비스 키 |
| 백엔드 실행 프로파일 | `{서비스명}/.run/{서비스명}.run.xml` | 서비스별 환경변수 |
| 백엔드 설정 파일 | `application.yml`(JAVA), 설정 클래스(PYTHON) | 실행 프로파일에 없는 `${KEY:기본값}` 항목 |
| Dockerfile | `deployment/container/Dockerfile-{backend,frontend,ai}`, 서비스 자체 `Dockerfile` | 이미지 빌드 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 | git 추적 |
|--------|----------|---------|
| 통합 compose | `deployment/compose/docker-compose.yml` | O |
| 서비스별 환경파일 | `deployment/compose/env/{서비스명}.env` | X (시크릿 포함) |
| 보간용 환경파일 | `deployment/compose/.env` | X (시크릿 포함) |
| 환경파일 예시 | `deployment/compose/env.example/{서비스명}.env` | O (값은 placeholder) |
| DB 초기화 SQL (필요 시) | `deployment/compose/postgres/*.sql` | O |
| 결과 보고서 | `docs/deploy-compose/compose-result.md` | O |

- 웹서버 산출물(`deployment/compose/nginx/`, `runtime/runtime-env.js`)은 `compose-webserver.md`에서 정의

---

## Step A. 배포 정보 수집 (Phase 2 / Step 1)

| 항목 | 수집 방법 | 기본값 |
|------|----------|--------|
| `{ROOT}` | AGENTS.md `ROOT` | - |
| `{VM.HOST}`, `{VM.IP}` | Phase 1 결과 | - |
| `{WEB_PORT}` | 사용자 확인 | 80 |
| `{ACCESS_MODE}` | 사용자 선택: `HTTP`(VM IP) / `HTTPS`(도메인) | HTTP |
| `{SSL_DOMAIN}`, `{SSL_EMAIL}` | `HTTPS` 선택 시 입력 (실습은 `{VM.IP 점→대시}.nip.io` 가능) | - |
| `{PUBLIC_URL}` | `HTTP`: `http://{VM.IP}[:{WEB_PORT}]` (80이면 포트 생략), `HTTPS`: `https://{SSL_DOMAIN}` | - |

- `HTTPS`는 VM 방화벽(보안그룹)에서 80·443 인바운드 허용 필요, `HTTP`는 `{WEB_PORT}`만 허용
- 결과는 `AGENTS.md > ### deploy-compose`에 기록 (SKILL.md 진행상황 템플릿)

### 서비스 목록 산정

<!-- IF BACKEND_STACK == JAVA -->
- 백엔드: 루트 `settings.gradle`의 `include` 항목 중 `.run/{서비스명}.run.xml`이 있는 모듈 (`common` 등 라이브러리 제외)
- DB 사용 여부: 실행 프로파일에 `DB_HOST`가 있으면 DB 사용 (테이블은 JPA `ddl-auto`로 생성, 마이그레이션 서비스 없음)
<!-- ELIF BACKEND_STACK == PYTHON -->
- 백엔드: 루트 하위 디렉토리 중 `.run/{서비스명}.run.xml`에 `PythonConfigurationType`이 있는 디렉토리
  ```bash
  grep -l "PythonConfigurationType" */.run/*.run.xml
  ```
- DB 사용 여부: 서비스 디렉토리에 `alembic.ini`가 있으면 DB 사용 → 마이그레이션 서비스 추가
<!-- ENDIF -->
- 프론트엔드: `package.json`(React/Vue/Next.js) 또는 `pubspec.yaml`(Flutter)이 있는 디렉토리
- AI 서비스: `pyproject.toml` 또는 `requirements.txt`가 있는 AI 디렉토리 (`mcp-server/` 제외)
  (`run_api.py`가 없는 이전 구조면 서비스 자체 `Dockerfile` 재사용, B-5 참조)
- 백킹서비스: 루트 `docker-compose.yml`의 서비스 중 `profiles`가 없는 항목 (mock 제외)
- MCP 서버: `mcp-server/run_mcp.py`가 있고  
  `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-deploy.md` 1절 조건을 만족하면 `mcp-server` 추가  
  (서비스 블록·환경 파일·nginx location·검증은 같은 가이드 7절, VM 사양에 256MB 추가)

### VM 권장 사양

| 구성 | 권장 vCPU / 메모리 | 디스크 |
|------|------------------|--------|
| 백엔드 3개 이하 + 프론트 + AI + DB·Redis | 2 vCPU / 8GB | 30GB 이상 |
| 백엔드 4~6개 + 프론트 + AI + DB·Redis·MQ | 4 vCPU / 16GB | 50GB 이상 |

<!-- IF BACKEND_STACK == JAVA -->
- 산정 기준: 백엔드 1개당 768MB(JVM), 프론트 128MB, AI 1GB, PostgreSQL 512MB, Redis 128MB, MQ 512MB,  
  빌드 시 Gradle·Docker 빌드 캐시 여유 2GB
<!-- ELIF BACKEND_STACK == PYTHON -->
- 산정 기준: 백엔드 1개당 384MB, 프론트 128MB, AI 1GB, PostgreSQL 512MB, Redis 128MB, MQ 512MB,  
  빌드 시 Docker 빌드 캐시 여유 1GB
<!-- ENDIF -->
- 메모리 부족 시 백엔드를 순차 빌드(`docker compose build {서비스명}`)하고 swap 2~4GB 추가

---

## Step B. 통합 compose 작성 (Phase 2 / Step 3)

### B-1. 디렉토리 및 gitignore

```bash
mkdir -p deployment/compose/env deployment/compose/env.example
```

루트 `.gitignore`에 아래 항목이 없으면 추가.

```
deployment/compose/.env
deployment/compose/env/
deployment/compose/certbot/
```

### B-2. 서비스 정의 규칙

| 대상 | 규칙 |
|------|------|
| 프로젝트 이름 | 최상위 `name: {ROOT}` (소문자·숫자·`-`·`_`만, 대문자는 소문자로 변환) |
| 백킹서비스 | 루트 compose 정의(이미지·`environment`·`healthcheck`) 사용, **`ports` 제거**, 데이터는 named volume |
| 백킹 bind mount | 루트 기준 상대경로를 `../../`로 변경 (예: 초기화 스크립트 `../../docker/postgres/init/...`), 파일 단위 지정 |
| DB 초기화 | 루트 compose와 같은 init 스크립트(DB·서비스 계정·권한) 마운트, 서비스 `DB_USERNAME`은 `{DB명}_user` |
| 외부용 설정 | `localhost` 광고 리스너 등 외부 접속용 설정 제거 (예: Kafka `EXTERNAL` 리스너 → `PLAINTEXT://kafka:9092`만) |
| 이미지 가용성 | `docker compose pull`로 확인, 배포 중단 이미지는 대체 (예: `minio/minio` → `bitnamilegacy/minio`) |
| 백킹 healthcheck | 없으면 추가 (PostgreSQL `pg_isready`, Redis `redis-cli ping`, RabbitMQ `rabbitmq-diagnostics -q ping`) |
| 앱 빌드 | `build.context: ../..`, `dockerfile: deployment/container/Dockerfile-*`, `args`는 각 빌드 가이드의 `--build-arg`와 동일 |
| 앱 이미지 이름 | `{ROOT}/{서비스명}:local` (레지스트리 미사용) |
| 앱 환경변수 | `env_file: [env/{서비스명}.env]` |
| 앱 포트 | `ports` 지정 금지 (게이트웨이만 외부 공개), 컨테이너 포트는 환경파일의 포트 값 |
| 기동 조건 | 백킹서비스는 `condition: service_healthy`, 마이그레이션은 `condition: service_completed_successfully` |
| 재기동 정책 | 상시 서비스 `restart: unless-stopped`, 1회성 서비스 `restart: "no"` |
| 자원 제한 | 서비스별 `mem_limit` 지정 (Step A 산정 기준 값) |
| 게이트웨이 | `compose-webserver.md` 규칙 |

- compose 파일의 `${변수}`는 같은 디렉토리의 `.env`(보간용)에서 치환됨  
  → 백킹서비스 자격증명(`${DB_USERNAME}` 등)은 루트 `.env` 값을 `deployment/compose/.env`로 복사해 사용
- 값에 `$`·공백·`#`이 포함되면 작은따옴표로 감쌈 (예: `DB_PASSWORD='P@ssw0rd$'`, 보간·주석 처리 방지)
  → `.env`·`env/*.env` 모두 적용, `docker compose config`로 값이 그대로인지 확인

### B-3. 서비스별 환경파일 생성 (`env/{서비스명}.env`)

<!-- IF BACKEND_STACK == JAVA -->
- 백엔드: `{서비스명}/.run/{서비스명}.run.xml`의 `env.map` entry(key·value)를 `KEY=VALUE` 형식으로 변환
<!-- ELIF BACKEND_STACK == PYTHON -->
- 백엔드: `{서비스명}/.run/{서비스명}.run.xml`의 `<envs>` 하위 `<env name value>`를 `KEY=VALUE` 형식으로 변환  
  (`PYTHONUNBUFFERED` 포함 전체 항목, `<envs>` 밖의 `<option>`은 제외)
<!-- ENDIF -->
<!-- IF BACKEND_STACK == JAVA -->
- 백엔드 추가 항목: `application.yml`의 `${KEY:기본값}` 중 기본값에 `localhost`가 있고 실행 프로파일에 없는 키
  (서비스 간 URL `*_SVC_URL`, `S3_ENDPOINT_URL` 등)를 찾아 compose 서비스명 주소로 추가
  ```bash
  grep -hoE '\$\{[A-Z_]+:[^}]*localhost[^}]*\}' */src/main/resources/application*.yml | sort -u
  ```
- `JAVA_OPTS=-XX:MaxRAMPercentage=75` 추가 (기본 25%는 `mem_limit` 768MB에서 힙 192MB로 부족)
<!-- ELIF BACKEND_STACK == PYTHON -->
- 백엔드 추가 항목: 설정 클래스(`Settings`)의 필드 기본값에 `localhost`가 있고 실행 프로파일에 없는 키를 같은 방식으로 추가
<!-- ENDIF -->
- AI 서비스: 루트 `.env`에서 AI 서비스가 사용하는 키(`APP_PORT`, LLM API 키, DB·Redis·스토리지 접속 정보 등)만 추출
  (설정 클래스의 필드 목록 기준, 루트 `.env`가 없으면 `.env.example` 값 사용 → LLM 키는 사용자에게 확인)
- 공통 치환 규칙

| 키 | 변경 전 | 변경 후 |
|----|--------|--------|
| `DB_HOST`, `REDIS_HOST`, `MQ_HOST`(`RABBITMQ_HOST`) | `localhost`·IP | 백킹서비스의 compose 서비스명 (예: `postgres`) |
| 서비스 간 호출 URL (`*_SERVICE_URL`, `*_HOST` 등) | `http://localhost:{포트}` | `http://{대상 서비스명}:{포트}` |
| CORS 허용 목록(`ALLOWED_ORIGINS` 포함 키) | 개발 주소 | 기존 값 + `{PUBLIC_URL}` |
| 포트 키(`SERVER_PORT`, `{서비스}_PORT`, `APP_PORT`) | 개발 값 | 그대로 유지 (서비스 간 충돌 없음, upstream·healthcheck 포트) |
| 메시지 브로커 주소(`*_BOOTSTRAP_SERVERS` 등) | `localhost:{외부포트}` | `{브로커 서비스명}:{내부포트}` (예: `kafka:9092`) |

- 시크릿(비밀번호·API 키·JWT 시크릿)은 환경파일에만 기록, compose 파일·이미지에 하드코딩 금지
- 같은 키 구조로 값만 `<CHANGE_ME>`로 바꾼 `env.example/{서비스명}.env`를 함께 작성 (재배포·인수인계용)

### B-4. 백엔드 서비스 블록

<!-- IF BACKEND_STACK == JAVA -->
```yaml
  {서비스명}:
    build:
      context: ../..
      dockerfile: deployment/container/Dockerfile-backend
      args:
        BUILD_LIB_DIR: "{서비스명}/build/libs"
        ARTIFACTORY_FILE: "{서비스명}.jar"
    image: {ROOT}/{서비스명}:local
    env_file: [env/{서비스명}.env]
    mem_limit: 768m
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:{서비스 포트}/actuator/health || exit 1"]
      interval: 10s
      timeout: 3s
      start_period: 90s
      retries: 3
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped

  # JAR 빌드 전용 (1회성, up에 미포함): docker compose run --rm jar-builder
  jar-builder:
    image: amazoncorretto:{version}-alpine3.21-jdk
    profiles: ["build"]
    working_dir: /workspace
    command: ["sh", "-c", "./gradlew clean {:서비스명:bootJar 나열} -x test --no-daemon"]
    volumes:
      - ../..:/workspace
      - gradle-cache:/root/.gradle
```

- `jar-builder`: VM에 JDK를 설치하지 않고 컨테이너에서 Gradle Wrapper로 JAR 생성
  (`{version}`은 `Dockerfile-backend`와 같은 Java 버전, 최상위 `volumes:`에 `gradle-cache:` 선언)
- `args`는 `build-image-back.md`의 `docker build --build-arg` 값과 동일하게 지정
- 이미지 HEALTHCHECK는 8080 포트 고정이므로 compose `healthcheck`에 서비스 포트 값을 직접 기재
  (포트 키 이름이 서비스마다 다를 수 있음: `SERVER_PORT`, `ENROLL_SVC_PORT` 등)
- 루트 `.dockerignore`가 `**/build`를 제외하면 `!**/build/libs/` 예외 필요 (없으면 JAR `COPY` 실패)
<!-- ELIF BACKEND_STACK == PYTHON -->
```yaml
  {서비스명}-migrate:
    build:
      context: ../..
      dockerfile: deployment/container/Dockerfile-backend
      args:
        PROJECT_FOLDER: {서비스명}
    image: {ROOT}/{서비스명}:local
    command: ["python", "-m", "alembic", "upgrade", "head"]
    env_file: [env/{서비스명}.env]
    depends_on:
      postgres:
        condition: service_healthy
    restart: "no"

  {서비스명}:
    image: {ROOT}/{서비스명}:local
    env_file: [env/{서비스명}.env]
    mem_limit: 384m
    depends_on:
      postgres:
        condition: service_healthy
      {서비스명}-migrate:
        condition: service_completed_successfully
    restart: unless-stopped
```

- `build`는 마이그레이션 서비스에만 지정, 본 서비스는 같은 이미지(`image`)를 재사용 (빌드 1회)
- DB 미사용 서비스(`alembic.ini` 없음)는 `-migrate` 서비스와 해당 `depends_on` 항목 생략, 본 서비스에 `build` 지정
- 마이그레이션은 `up` 실행마다 1회 수행되며 이미 적용된 리비전은 건너뜀(멱등)
- 이미지의 HEALTHCHECK(`/health`)가 그대로 compose 상태(`healthy`)로 표시됨
<!-- ENDIF -->

### B-5. 프론트엔드·AI 서비스 블록

```yaml
  {프론트엔드}:
    build:
      context: ../..
      dockerfile: deployment/container/Dockerfile-frontend
      args:
        PROJECT_FOLDER: {프론트엔드}
        BUILD_FOLDER: deployment/container
    image: {ROOT}/{프론트엔드}:local
    healthcheck:
      test: ["CMD-SHELL", "wget -q --spider http://localhost:8080/ || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 3
    mem_limit: 128m      # Next.js(SSR)는 384m
    restart: unless-stopped

  {AI서비스}:
    build:
      context: ../..
      dockerfile: deployment/container/Dockerfile-ai
      args:
        PROJECT_FOLDER: {AI서비스}
    image: {ROOT}/{AI서비스}:local
    env_file: [env/{AI서비스}.env]
    volumes:
      - {AI서비스}-data:/home/k8s/app/chroma_db
    mem_limit: 1g
    restart: unless-stopped
```

- AI 서비스 `volumes`는 로컬 벡터DB(Chroma 등) 사용 시에만 지정, 경로는 `APP_HOME`(`/home/k8s/app`) 기준 설정값과 일치  
  (최상위 `volumes:`에 `{AI서비스}-data:` 선언, 쓰기 오류 시 Dockerfile에서 해당 디렉토리를 만들고 `chown` 후 재빌드)
- AI 서비스가 백킹서비스(Redis 등)를 사용하면 `depends_on` 조건 추가
- AI 서비스가 `run_api.py` 없는 이전 구조(`main.py` + `requirements.txt`)이고 자체 `Dockerfile`이 있으면 재사용
  (`build.context: ../../{AI서비스}`, `dockerfile: Dockerfile`, healthcheck는 compose에 Python urllib 명령으로 지정)
- `runtime-env.js`는 게이트웨이가 제공하므로 프론트엔드에 마운트하지 않음 (`compose-webserver.md` Step 3)

#### Next.js(SSR) 프론트엔드 Dockerfile

`build-image-front.md`는 정적 빌드(Vite·Vue·Flutter)만 다루므로 Next.js는 아래 Dockerfile 사용.

```dockerfile
FROM node:{version}-alpine AS builder
ARG PROJECT_FOLDER
WORKDIR /app
COPY ${PROJECT_FOLDER}/package*.json ./
RUN npm ci
COPY ${PROJECT_FOLDER}/ .
ENV NEXT_TELEMETRY_DISABLED=1
# npm run build의 prebuild 훅(빌드 컨텍스트 밖 스크립트 호출 등)을 피하기 위해 next build 직접 실행
RUN node_modules/.bin/next build && npm prune --omit=dev

FROM node:{version}-alpine
WORKDIR /app
ENV NODE_ENV=production NEXT_TELEMETRY_DISABLED=1 PORT=8080 HOSTNAME=0.0.0.0
COPY --from=builder --chown=node:node /app/package*.json ./
COPY --from=builder --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/.next ./.next
COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/next.config.* ./
USER node
EXPOSE 8080
CMD ["node_modules/.bin/next", "start"]
```

- `{version}`은 AGENTS.md `### develop > 기술스택 > Node.js` 메이저 버전
- 루트 `.dockerignore`에 `**/node_modules`, `**/.next` 포함

### B-6. 파일 골격

```yaml
name: {ROOT}

services:
  # 백킹서비스 (ports 없음)
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ../../docker/postgres/init/01-init-databases.sh:/docker-entrypoint-initdb.d/01-init-databases.sh:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 20
    mem_limit: 512m
    restart: unless-stopped

  # 백엔드 (B-4), 프론트엔드·AI (B-5), 게이트웨이 (compose-webserver.md)

volumes:
  postgres-data:
```

- 이미지 버전·DB 이름·자격증명 변수명은 루트 `docker-compose.yml`과 동일하게 유지
- healthcheck의 컨테이너 내부 변수는 `$${...}`로 이스케이프(compose 보간 방지)

---

## Step C. 빌드·기동·검증 (Phase 3 / Step 2)

### C-1. VM 환경파일 전송

`vm-git-sync.md` 모드 B 수행 후, git 미추적 환경파일을 VM에 복사.

```bash
scp deployment/compose/.env {VM.HOST}:~/workspace/{ROOT}/deployment/compose/.env
scp -r deployment/compose/env {VM.HOST}:~/workspace/{ROOT}/deployment/compose/
```

### C-2. 문법 검증

```bash
ssh {VM.HOST}
cd ~/workspace/{ROOT}/deployment/compose
docker compose config -q && echo CONFIG_OK
```

- 실패 시 보간 변수 누락(`.env`)·들여쓰기·`env_file` 경로 확인

### C-3. 빌드

<!-- IF BACKEND_STACK == JAVA -->
```bash
docker compose run --rm jar-builder   # 컨테이너에서 JAR 생성 (VM JDK 불필요)
docker compose build
```
<!-- ELIF BACKEND_STACK == PYTHON -->
```bash
docker compose build
```

- 호스트에 Python·JDK 설치 불필요, 의존성 설치는 Dockerfile 빌드 단계에서 수행
<!-- ENDIF -->
- 메모리 부족(`Killed`, exit 137) 시 서비스별 순차 빌드: `docker compose build {서비스명}`

### C-4. 기동 및 상태 확인

```bash
docker compose up -d
docker compose ps -a
```

| 서비스 유형 | 정상 상태 |
|-----------|----------|
| 백킹서비스 | `Up (healthy)` |
| 백엔드·AI | `Up (healthy)` (이미지 HEALTHCHECK 기준) |
| 프론트엔드 | `Up` |
| 마이그레이션(`-migrate`) | `Exited (0)` |
| 게이트웨이 | `Up`, `PORTS`에 `0.0.0.0:{WEB_PORT}->80/tcp` |

- 게이트웨이 외 서비스의 `PORTS`에 `0.0.0.0:` 매핑이 없어야 함
- 실패 시 `docker compose logs --tail=100 {서비스명}`으로 원인 확인

### C-4b. 테스트 데이터 적재 (첫 배포)

`test-data/load.py`가 있으면 기동·healthy 확인 후 실행. 비어 있는 DB에만 적재하므로 재배포 때 데이터 유지  
(`{NPD_PLUGIN_DIR}/resources/guides/develop/test-data-setup.md` 7).

```bash
cd ~/workspace/{ROOT}
python3 test-data/load.py --if-empty --compose-file deployment/compose/docker-compose.yml
```

- 출력이 "적재 완료" 또는 "건너뜀(데이터 있음)"이면 정상
- "조회 실패"면 테이블 미생성 상태: 백엔드·마이그레이션 로그 확인 후 재실행
- 테스트 계정은 결과서에 `docs/develop/test-data.md` 1장 참조로 안내 (비밀번호를 결과서에 복사하지 않음)

### C-5. 내부 health 확인

게이트웨이를 거치지 않고 컨테이너 내부에서 확인.

<!-- IF BACKEND_STACK == JAVA -->
```bash
docker compose exec {서비스명} wget -qO- http://localhost:{SERVER_PORT}/actuator/health
```

- 기대 응답: `{"status":"UP"...}`
<!-- ELIF BACKEND_STACK == PYTHON -->
```bash
docker compose exec {서비스명} python -c \
  "import urllib.request;print(urllib.request.urlopen('http://localhost:{SERVER_PORT}/health').read())"
```

- 기대 응답: `{"status":"UP"}`
<!-- ENDIF -->
- AI 서비스: 같은 Python 명령으로 `http://localhost:{APP_PORT}/health` → `{"status":"ok"}`

---

## Step D. 외부 접속 검증 (Phase 4)

```bash
# 로컬 PC에서 실행
curl -I {PUBLIC_URL}/                      # 200, 프론트엔드
curl -s {PUBLIC_URL}/runtime-env.js        # HOST 값이 {PUBLIC_URL}/{prefix}
curl -s -o /dev/null -w "%{http_code}\n" {PUBLIC_URL}/{prefix}{대표 API 경로}   # 200·401·403 (5xx면 로그 확인)
curl -s -o /dev/null -w "%{http_code}\n" {PUBLIC_URL}/{prefix}/actuator/health  # 404 (외부 차단)
```

- 브라우저로 `{PUBLIC_URL}` 접속 → 로그인·주요 화면 1개 이상 동작 확인
- 개발자도구 Network 탭에서 API 요청 주소가 `{PUBLIC_URL}/{prefix}`로 시작하는지 확인 (`localhost` 호출이면 `runtime-env.js` 오류)

---

## 운영 명령

| 작업 | 명령 (`deployment/compose`에서 실행) |
|------|------|
| 재배포 (소스 변경 반영) | `git pull` → (JAVA: `docker compose run --rm jar-builder`) → `docker compose up -d --build` |
| 서비스 1개 재배포 | `docker compose up -d --build {서비스명}` |
| 로그 | `docker compose logs -f --tail=100 {서비스명}` |
| 재기동 | `docker compose restart {서비스명}` |
| 중지 (데이터 보존) | `docker compose down` |
| 초기화 (**DB 데이터 삭제**) | `docker compose down -v` — 실행 전 사용자 확인 필수 |
| 미사용 이미지 정리 | `docker image prune -f` (태그 없는 이미지만 삭제) |

---

## 출력 형식

`docs/deploy-compose/compose-result.md`

```markdown
# Compose 배포 결과서

## 구성 환경
- VM: {VM.HOST} ({VM.IP}), 접속 주소: {PUBLIC_URL}
- BACKEND_STACK: {JAVA|PYTHON}

## 서비스 목록
| 서비스 | 유형 | 이미지 | 상태 | 비고 |
|--------|------|--------|------|------|
| postgres | 백킹 | postgres:16-alpine | healthy | |
| {서비스명}-migrate | 마이그레이션 | {ROOT}/{서비스명}:local | Exited (0) | PYTHON만 |
| {서비스명} | 백엔드 | {ROOT}/{서비스명}:local | healthy | |
| gateway | 웹서버 | nginx | Up | {WEB_PORT}(·443) 공개 |

## 검증 결과
- 프론트엔드 `{PUBLIC_URL}/`: {응답코드}
- 대표 API `{경로}`: {응답코드}
- 외부 공개 포트: 게이트웨이만 ({포트})

## 운영 명령
(위 "운영 명령" 표 요약)
```

---

## 품질 기준

- [ ] `docker compose config -q` 통과
- [ ] 게이트웨이 외 서비스에 `ports` 없음
- [ ] 모든 백킹서비스에 `healthcheck`, 앱의 `depends_on`이 `service_healthy` 조건
- [ ] 시크릿이 compose 파일·git 추적 파일에 없음 (`env/`, `.env`는 gitignore)
- [ ] 백킹서비스 호스트가 compose 서비스명으로 치환됨
<!-- IF BACKEND_STACK == PYTHON -->
- [ ] DB 사용 서비스마다 `-migrate` 서비스와 `service_completed_successfully` 조건이 있음
- [ ] Gradle·JDK·Actuator 관련 절차 미사용
<!-- ENDIF -->
- [ ] 모든 상시 서비스 `Up`(healthcheck 보유 시 `healthy`), 마이그레이션 `Exited (0)`

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `variable is not set. Defaulting to a blank string` | 보간용 `.env` 누락 | `deployment/compose/.env` 복사 확인 |
| `env file ... not found` | `env/` 미전송 | C-1 `scp -r` 재실행 |
| `-migrate` `Exited (1)` | DB 접속 정보 오류·리비전 충돌 | `docker compose logs {서비스명}-migrate` 확인, `DB_HOST`가 서비스명인지 확인 |
| `dependency failed to start` | 백킹서비스 unhealthy | `docker compose logs postgres`, healthcheck 명령·자격증명 확인 |
| 빌드 중 `Killed` / exit 137 | VM 메모리 부족 | 순차 빌드, swap 추가, VM 사양 상향 |
| 앱 컨테이너 반복 재시작 | 환경변수 누락·DB 접속 실패 | `docker compose logs {서비스명}` 확인 |
| DB 비밀번호 변경이 반영 안 됨 | 기존 volume에 초기 자격증명 저장됨 | 데이터 삭제 가능 시 `down -v` 후 재기동 (사용자 확인) |
| `pull access denied` | 이미지 배포 중단·비공개 전환 | 대체 이미지로 교체, 데이터 경로·환경변수 차이 확인 |
| JAR `COPY` 실패 `not found` | `.dockerignore`의 `**/build`가 JAR 제외 | `!**/build/libs/` 예외 추가 |
| 프론트 빌드 `bash: not found`(exit 127) | `prebuild` 훅이 컨테이너에 없는 도구·컨텍스트 밖 파일 사용 | 프레임워크 빌드 명령 직접 실행 |
| `relation "{스키마}.{테이블}" does not exist` | 엔티티 지정 스키마 미생성 | `postgres/*.sql`에 `CREATE SCHEMA` 추가, 기존 DB는 `psql` 적용 |
| 서비스 간 호출 실패 `Connection refused` | 설정 파일 기본값(localhost) 사용 | B-3 추가 항목으로 서비스 URL 지정 |
| Java 컨테이너 OOM·반복 재시작 | JVM 기본 힙(25%) 부족 | `JAVA_OPTS=-XX:MaxRAMPercentage=75`, `mem_limit` 상향 |

## 주의사항

- 프로젝트 루트 `docker-compose.yml`(개발용)은 수정하지 않음
- 레지스트리 로그인·푸시, K8s 관련 절차는 수행하지 않음
- `docker compose down -v`는 DB 데이터를 삭제하므로 사용자 확인 없이 실행 금지
- 같은 VM에서 개발용 백킹서비스(루트 compose)가 실행 중이면 컨테이너·volume 이름이 달라 데이터가 공유되지 않음
- DB 초기화 스크립트(`docker-entrypoint-initdb.d`)는 volume이 비어 있을 때만 실행되므로, 추가 시 기존 DB에는 `psql`로 직접 적용
- 테스트 데이터를 배포 DB에 다시 덮어쓰기(`--if-empty` 없이 실행)는 사용자 확인 후에만 수행
- 스키마 미생성처럼 애플리케이션 결함으로 보이는 문제는 배포 구성으로 우회하되 결과서에 기록하고 develop 단계 보완 요청
- 설정·SQL 파일은 로컬에서 수정·커밋 후 VM `git pull`로 반영 (VM 직접 수정 금지)
