# 실행 프로파일 작성 가이드 (Python/FastAPI)

> **적용 조건**: `BACKEND_STACK == PYTHON`인 경우에만 적용. JAVA는 `run-profile.md` 사용  
> **준수 표준**: `python-layered-architecture-guide.md`(§5.5 설정 로더는 infrastructure, 비밀값 코드 기재 금지),  
> `python-comment-guide.md`(설정 필드 줄 끝 주석)

## 목적

백킹서비스 설치 결과를 기반으로 각 서비스별 PyCharm Python 실행 구성(`.run.xml`)을 작성하고,  
`app/infrastructure/settings.py`의 환경변수를 매핑함.  
Phase 2(API 계약 기반 병렬 개발) 진입 전에 완료해야 하는 게이트 단계임.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 백킹서비스 설치 결과서 | `docs/develop/backing-service-result.md` | DB/Cache/MQ 연결 정보 참조 |
| 서비스별 설정 로더 | `{service-name}/app/infrastructure/settings.py` | 환경변수 목록 추출 (필드 이름 = 환경변수 이름) |
| 실행 스크립트 | `{service-name}/run_api.py` | 실행 대상(`SCRIPT_NAME`), `SERVER_PORT` 사용 확인 |
| 가상환경 | `{service-name}/.venv/` | 실행 인터프리터 (`backend-env-setup-python.md` 산출물) |
| Docker Compose 파일 | `./docker-compose.yml` | 서비스 포트·호스트 매핑 확인 |
| .env.example | `./.env.example` | 환경변수 기본값 참조 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| 서비스별 실행 프로파일 | `{service-name}/.run/{service-name}.run.xml` |

## 방법론

### 작성 원칙

- **Python 실행 구성**: `type="PythonConfigurationType"` 형식으로 작성 (Gradle 실행 프로파일 아님)
  - `run-backend.py`가 이 형식을 파싱하여 `{service-name}/.venv`의 Python으로 `run_api.py`를 실행함
  - 아래 출력 형식의 옵션 구성을 그대로 사용 (옵션 이름 변경·누락 금지)
- **환경변수 기반 설정**: `settings.py`의 모든 필드와 `SERVER_PORT`를 실행 프로파일의 `<env>`로 주입
- **백킹서비스 일치**: 실행 프로파일의 연결 정보가 `backing-service-result.md`와 정확히 일치
- **가상환경 전제**: 각 서비스 디렉토리에 `.venv`가 있어야 함
  - `.venv`가 없으면 `run-backend.py`가 `SDK_HOME` → 현재 Python 순으로 대체 실행하여 의존성 누락 오류 발생
- **서비스별 병렬 작성**: 서비스 간 독립적이므로 병렬 수행 가능

### 작성 순서

**준비**: 백킹서비스 설치 결과서 분석, 서비스별 `settings.py` 환경변수 확인, `.venv` 존재 확인

```bash
# 서비스별 가상환경 확인 (없으면 backend-env-setup-python.md 3단계 수행)
ls {service-name}/.venv/bin/python          # Windows: {service-name}\.venv\Scripts\python.exe
```

**실행** (서비스별 병렬):

1. **환경변수 목록 추출**
   - `settings.py`의 `BaseSettings` 필드 이름을 대문자로 바꾼 값이 환경변수 이름임 (예: `db_host` → `DB_HOST`)
   - `run_api.py`가 직접 읽는 `SERVER_PORT` 추가
   - 출력 버퍼링 해제용 `PYTHONUNBUFFERED=1` 추가 (로그 파일 즉시 기록)
   ```bash
   grep -nE "^\s{4}[a-z_]+: " {service-name}/app/infrastructure/settings.py
   ```
   - 코드에 하드코딩된 민감 정보(DB 비밀번호, API 키 등)가 있으면 `settings.py` 필드로 전환

2. **연결 정보 매핑**
   - `backing-service-result.md`에서 호스트, 포트, 인증정보 추출
   - docker-compose 환경: `localhost` + 매핑된 포트
   - `.env.example`의 기본값과 대조하여 불일치 확인

3. **Python 실행 구성 XML 작성**
   - `{service-name}/.run/` 디렉토리 생성
   - `{service-name}.run.xml` 작성 (아래 출력 형식 참조)
   - 기존 파일이 있으면 내용을 분석하여 항목 추가/수정/삭제

4. **환경변수 일치 검증**
   - `settings.py`의 기본값 없는(필수) 필드가 모두 실행 프로파일에 존재하는지 확인
   - 실행 프로파일의 DB/Cache/MQ 연결값이 `backing-service-result.md`와 일치하는지 확인

5. **DB 마이그레이션 적용** (DB 사용 서비스)
   - Java의 `JPA_DDL_AUTO=update`에 해당하는 자동 테이블 생성 없음
   - 실행 프로파일과 같은 DB 환경변수를 설정한 상태에서 `alembic upgrade head`를 기동 전에 실행
   - 마이그레이션 스크립트가 아직 없으면(API 구현 전) 이 항목은 `backend-api-dev-python.md` 8단계에서 수행

6. **실행 검증**
   - `run-backend.py --list`로 서비스 인식 확인 → 기동 → `/health` 확인 → 중지 (아래 검증 방법)

**검토**: `settings.py` ↔ 실행 프로파일 환경변수 일치 여부, 실행 검증 결과 확인

### 검증 방법

```bash
# 1. XML 형식 확인
python3 -c "import xml.etree.ElementTree as ET; ET.parse('{service-name}/.run/{service-name}.run.xml')"

# 2. 서비스 인식 확인 (프로젝트 루트에서 실행, "run=python .../run_api.py"로 표시되는지 확인)
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py --list

# 3. 기동 → 헬스체크 → 중지
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py {service-name}
curl -s http://localhost:{port}/health      # {"status":"UP"} 응답 확인
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py --stop {service-name}
```

- 기동 실패 시 `logs/{service-name}.log` 확인 (가상환경 미발견 경고, 환경변수 누락 `ValidationError` 등)
- `settings.py` 필수 필드 수 ≤ 실행 프로파일 `<env>` 수 (`PYTHONUNBUFFERED`·`SERVER_PORT` 제외 후 비교)
- DB/Cache/MQ 연결 정보가 `backing-service-result.md`와 일치
- JWT_SECRET 값이 모든 서비스에서 동일

### 병렬 처리 가이드

- 서비스별로 독립 작성 가능 → 서브에이전트 병렬 수행
- 공통 환경변수(JWT_SECRET, REDIS_HOST 등)는 동일 값으로 통일
- 서비스별 `SERVER_PORT`는 서로 겹치지 않게 지정 (`run-backend.py --stop`이 포트 기준으로 프로세스를 찾음)

## 출력 형식

### Python 실행 구성 XML 템플릿

```xml
<component name="ProjectRunConfigurationManager">
  <configuration default="false" name="{service-name}" type="PythonConfigurationType" factoryName="Python">
    <option name="PARENT_ENVS" value="true" />
    <envs>
      <!-- 서버 설정 -->
      <env name="PYTHONUNBUFFERED" value="1" />
      <env name="SERVER_PORT" value="{port}" />

      <!-- 데이터베이스 -->
      <env name="DB_HOST" value="{db-host}" />
      <env name="DB_PORT" value="{db-port}" />
      <env name="DB_NAME" value="{db-name}" />
      <env name="DB_USERNAME" value="{db-name}_user" />
      <env name="DB_PASSWORD" value="{db-password}" />

      <!-- Redis (캐시 사용 서비스) -->
      <env name="REDIS_HOST" value="{redis-host}" />
      <env name="REDIS_PORT" value="{redis-port}" />
      <env name="REDIS_PASSWORD" value="{redis-password}" />
      <env name="REDIS_DATABASE" value="0" />

      <!-- JWT (인증 사용 서비스) -->
      <env name="JWT_SECRET" value="{jwt-secret}" />
      <env name="JWT_ACCESS_TOKEN_EXPIRATION" value="86400" />
      <env name="JWT_REFRESH_TOKEN_EXPIRATION" value="604800" />

      <!-- MQ (비동기 통신 서비스만, MQ 유형에 맞게 선택) -->
      <!-- RabbitMQ -->
      <env name="RABBITMQ_HOST" value="{mq-host}" />
      <env name="RABBITMQ_PORT" value="5672" />
      <!-- Kafka -->
      <env name="KAFKA_BOOTSTRAP_SERVERS" value="{kafka-host}:9092" />

      <!-- AI 연동 (AI 서비스 호출 서비스만) -->
      <env name="AI_SERVICE_URL" value="http://localhost:{ai-port}" />

      <!-- CORS -->
      <env name="CORS_ALLOWED_ORIGINS" value="http://localhost:{frontend-port}" />

      <!-- 로깅 -->
      <env name="LOG_LEVEL" value="INFO" />
    </envs>
    <option name="SDK_HOME" value="" />
    <option name="WORKING_DIRECTORY" value="$PROJECT_DIR$/{service-name}" />
    <option name="IS_MODULE_SDK" value="false" />
    <option name="ADD_CONTENT_ROOTS" value="true" />
    <option name="ADD_SOURCE_ROOTS" value="true" />
    <option name="SCRIPT_NAME" value="$PROJECT_DIR$/{service-name}/run_api.py" />
    <option name="PARAMETERS" value="" />
    <option name="MODULE_MODE" value="false" />
    <method v="2" />
  </configuration>
</component>
```

**옵션 설명 (`run-backend.py` 동작 기준):**

| 옵션 | 값 | 동작 |
|------|----|------|
| `type` | `PythonConfigurationType` | Python 실행 구성으로 인식 (Gradle 실행과 구분) |
| `envs/env` | 환경변수 이름·값 | 실행 프로세스에 주입. 값의 `${VAR}`는 OS 환경변수로 치환 |
| `SDK_HOME` | 빈 값 | `WORKING_DIRECTORY/.venv`의 Python을 우선 사용 (없을 때만 `SDK_HOME` → 현재 Python) |
| `WORKING_DIRECTORY` | `$PROJECT_DIR$/{service-name}` | 작업 디렉토리이자 `.venv` 탐색 위치. `$PROJECT_DIR$`는 프로젝트 루트 |
| `SCRIPT_NAME` | `$PROJECT_DIR$/{service-name}/run_api.py` | 실행 스크립트 |
| `PARAMETERS` | 빈 값 | 스크립트 인자 |
| `MODULE_MODE` | `false` | `true`이면 `python -m {SCRIPT_NAME}`으로 실행 |

- 사용하지 않는 카테고리(DB·Redis·JWT·MQ·AI)의 `<env>`는 삭제
- 비밀값을 파일에 남기지 않으려면 값에 `${DB_PASSWORD}`처럼 OS 환경변수 참조 사용 가능 (실행 셸에 해당 변수 필요)

### 환경변수 카테고리별 필수 항목

| 카테고리 | 환경변수 | 적용 조건 |
|---------|---------|----------|
| 서버 | SERVER_PORT, PYTHONUNBUFFERED | 모든 서비스 |
| DB | DB_HOST, DB_PORT, DB_NAME, DB_USERNAME, DB_PASSWORD | DB 사용 서비스 |
| DB 마이그레이션 | 환경변수 없음 — 기동 전 `alembic upgrade head` 실행 (JPA_DDL_AUTO 대체) | DB 사용 서비스 |
| Redis | REDIS_HOST, REDIS_PORT, REDIS_PASSWORD, REDIS_DATABASE | 캐시 사용 서비스 |
| JWT | JWT_SECRET, JWT_ACCESS_TOKEN_EXPIRATION, JWT_REFRESH_TOKEN_EXPIRATION | 인증 사용 서비스 |
| MQ | RABBITMQ_HOST·RABBITMQ_PORT 또는 KAFKA_BOOTSTRAP_SERVERS, EVENT_TOPIC_* | 비동기 통신 서비스만 |
| AI 연동 | AI_SERVICE_URL (+ `settings.py`에 정의한 AI_* 타임아웃·재시도 값 중 기본값을 바꾸는 항목) | AI 서비스 호출 서비스만 |
| CORS | CORS_ALLOWED_ORIGINS | 모든 서비스 |
| 로깅 | LOG_LEVEL | 모든 서비스 |
| 업무 설정 | `settings.py`에 추가한 도메인 상수 (예: MEMBER_CACHE_TTL_SECONDS) | 해당 서비스 |

- Java 전용 키(`SPRING_PROFILES_ACTIVE`, `JPA_DDL_AUTO`, `JPA_SHOW_SQL`, `LOG_LEVEL_ROOT`, `LOG_LEVEL_APP`,  
  `LOG_FILE_PATH`)는 사용하지 않음
- 로그 파일은 `run-backend.py`가 표준 출력을 `logs/{service-name}.log`에 저장하므로 별도 경로 환경변수 불필요

## 품질 기준

- [ ] `type="PythonConfigurationType"` 형식으로 작성 (Gradle 실행 프로파일 아님), 템플릿 옵션 누락 없음
- [ ] `WORKING_DIRECTORY`·`SCRIPT_NAME`이 `{service-name}` 디렉토리와 `run_api.py`를 가리킴
- [ ] 각 서비스 디렉토리에 `.venv` 존재
- [ ] 백킹서비스 설치 결과서의 연결 정보와 정확히 일치
- [ ] `settings.py`의 모든 필수 필드가 실행 프로파일에 매핑됨
- [ ] 환경변수와 실행 프로파일 간 불일치 없음
- [ ] JWT_SECRET 값이 모든 서비스에서 동일
- [ ] `run-backend.py --list`에 서비스가 표시되고, 기동 후 `/health` → `{"status":"UP"}` 응답
- [ ] 민감 정보가 소스 코드(`settings.py` 기본값 등)에 하드코딩되지 않음

## 주의사항

- **Python 실행 구성**으로 작성 (Gradle 실행 프로파일이 아님)
- 실행 전 `{service-name}/.venv`에 의존성 설치 필요 (`backend-env-setup-python.md` 3단계)
- JWT Secret Key는 모든 서비스가 **동일한 값**을 사용해야 함
- DB 테이블은 자동 생성되지 않음. 기동 전 Alembic 마이그레이션 적용 (`alembic upgrade head`)
- `settings.py`의 민감 정보 필드에는 기본값을 두지 않음
- 실행 프로파일에서는 **실제 백킹서비스 연결 정보** 사용
- docker-compose 환경에서는 호스트가 `localhost`
- MQ 환경변수는 설계서에 비동기 통신이 명시된 서비스에만 포함
- 기존 `.run/` 파일이 있으면 분석 후 항목 추가/수정/삭제 (덮어쓰기 금지)
- `{NPD_PLUGIN_DIR}` = `~/.claude/plugins/cache/npd/npd/{version}/`
