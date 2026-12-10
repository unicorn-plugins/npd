# 백엔드 컨테이너이미지 작성가이드

## 목적
백엔드 각 서비스의 컨테이너 이미지를 생성하고 이미지 레지스트리에 푸시한다.   
수행한 명령어를 포함하여 컨테이너 이미지 작성 과정을 결과 파일에 기록한다.

## 입력 (이전 단계 산출물)
| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 기술스택 정보 | `AGENTS.md` | 베이스 이미지 및 빌드 도구 결정 |
| 프로젝트 구조 | `(런타임 결정)` | 서비스명 확인 |

## 출력 (이 단계 산출물)
| 산출물 | 파일 경로 |
|--------|----------|
| 컨테이너 이미지 빌드 가이드 | `docs/deploy/build-image-back.md` |
| 백엔드 Dockerfile | `deployment/container/Dockerfile-backend` |

## 방법론

### 기술스택 확인 및 분기

AGENTS.md의 기술스택 정보를 확인하여 아래 결정 트리를 따른다.

```
1. BACKEND_STACK 확인 (JAVA | PYTHON)
   1-1. 프롬프트로 전달된 값이 있으면 사용
   1-2. AGENTS.md 조회 순서: ### deploy > BACKEND_STACK
        → ### develop > 지원 변수 > BACKEND_STACK
        → ### design > BACKEND_STACK (Java/Spring Boot → JAVA, Python/FastAPI → PYTHON)
   1-3. 값이 없으면 파일 감지
        - 루트 settings.gradle(.kts) 또는 pom.xml 존재 → JAVA
        - 서비스 디렉토리에 pyproject.toml + app/bootstrap.py 존재 → PYTHON
2. IF BACKEND_STACK == JAVA
   2-1. IF build.gradle 또는 build.gradle.kts 존재 → [Gradle 분기]
   2-2. IF pom.xml 존재 → [Maven 분기]
3. IF BACKEND_STACK == PYTHON → [Python 분기]
4. 해당 없으면 사용자에게 확인
```

| 기술스택 | 빌드 도구 | 베이스 이미지 (빌드) | 베이스 이미지 (실행) | 빌드 산출물 |
|----------|----------|---------------------|---------------------|------------|
| Spring Boot (Gradle) | `./gradlew bootJar` | `amazoncorretto:{version}-alpine3.21-jdk` | `amazoncorretto:{version}-alpine3.21-jdk` | `{서비스명}/build/libs/{서비스명}.jar` |
| Spring Boot (Maven) | `./mvnw package` | `amazoncorretto:{version}-alpine3.21-jdk` | `amazoncorretto:{version}-alpine3.21-jdk` | `{서비스명}/target/{서비스명}.jar` |
| Python (FastAPI) | `pip install .` (이미지 빌드 내부) | `python:{version}-slim` | `python:{version}-slim` | 없음 (호스트 빌드 생략) |

> `{version}`은 AGENTS.md의 `### develop > 기술스택 > Java` 버전을 참조하여 결정한다. 기술스택 정보가 없으면 기본값 `21`을 사용한다.
> Amazon Corretto는 AWS 환경에서 검증된 OpenJDK 배포판으로, eclipse-temurin alpine 대비 호환성이 우수하다.

<!-- IF BACKEND_STACK == PYTHON -->
> Python `{version}`(major.minor)은 AGENTS.md `### develop > 기술스택`의 (PYTHON) 백엔드 Python 버전을 사용함.  
> 값이 없으면 서비스 `pyproject.toml`의 `requires-python` 하한, 그것도 없으면 기본값 `3.12` 사용.
<!-- ENDIF -->

### 서비스명 확인

<!-- IF BACKEND_STACK == JAVA -->
#### Gradle 분기
settings.gradle(또는 settings.gradle.kts)에서 확인.

예시) `include` 하위의 4개가 서비스명임.
```
rootProject.name = 'tripgen'

include 'common'
include 'user-service'
include 'location-service'
include 'ai-service'
include 'trip-service'
```

#### Maven 분기
루트 pom.xml의 `<modules>` 섹션에서 확인.

예시)
```xml
<modules>
    <module>common</module>
    <module>user-service</module>
    <module>location-service</module>
    <module>ai-service</module>
    <module>trip-service</module>
</modules>
```
<!-- ELIF BACKEND_STACK == PYTHON -->
#### Python 분기
- 시스템명: AGENTS.md의 `ROOT` 값
- 서비스명: 프로젝트 루트 하위 디렉토리 중 `{서비스명}/.run/{서비스명}.run.xml`이 있고  
  `type="PythonConfigurationType"`인 디렉토리명
- AI 서비스는 실행 구성이 없어 자동 제외됨 (AI 이미지는 `build-image-ai.md`에서 빌드)
- 실행 구성을 찾지 못하면 `docs/develop/dev-plan.md`의 서비스 목록으로 보완

확인 명령 (프로젝트 루트에서 실행)
```bash
grep -l 'type="PythonConfigurationType"' */.run/*.run.xml | cut -d/ -f1
```

예시) `ROOT=tripgen`, 아래 2개가 서비스명임
```
tripgen/
├── user-service/.run/user-service.run.xml          → 서비스
├── location-service/.run/location-service.run.xml  → 서비스
└── ai-service/                                     → 실행 구성 없음, 제외
```
<!-- ENDIF -->

### 실행Jar 파일 설정

<!-- IF BACKEND_STACK == JAVA -->
#### Gradle 분기
실행Jar 파일명을 서비스명과 일치하도록 각 서비스의 build.gradle에 설정한다.
```
bootJar {
    archiveFileName = '{서비스명}.jar'
}
```

#### Maven 분기
실행Jar 파일명을 서비스명과 일치하도록 각 서비스의 pom.xml에 설정한다.
```xml
<build>
    <finalName>{서비스명}</finalName>
</build>
```
<!-- ELIF BACKEND_STACK == PYTHON -->
해당 없음. 실행 JAR 같은 호스트 빌드 산출물이 없으므로 이 절은 건너뜀.
<!-- ENDIF -->

### 애플리케이션 빌드

<!-- IF BACKEND_STACK == JAVA -->
> VM에서 실행한다.

#### Gradle 분기
```
./gradlew clean bootJar -x test
```

#### Maven 분기
```
./mvnw clean package -DskipTests
```
<!-- ELIF BACKEND_STACK == PYTHON -->
해당 없음. 의존성 설치와 패키지 설치는 Dockerfile의 builder 단계(`pip install .`)에서 수행하므로  
호스트(VM)에서 빌드하지 않음.
<!-- ENDIF -->

### Dockerfile 생성

아래 내용으로 `deployment/container/Dockerfile-backend` 생성.

<!-- IF BACKEND_STACK == JAVA -->
#### Gradle 분기
```dockerfile
# Build stage - 호스트에서 빌드된 JAR를 복사
FROM amazoncorretto:{version}-alpine3.21-jdk AS builder
ARG BUILD_LIB_DIR
ARG ARTIFACTORY_FILE
COPY ${BUILD_LIB_DIR}/${ARTIFACTORY_FILE} app.jar

# Run stage
FROM amazoncorretto:{version}-alpine3.21-jdk
ENV USERNAME=appuser
ENV ARTIFACTORY_HOME=/home/${USERNAME}
ENV JAVA_OPTS=""

# 비루트 사용자 생성
RUN adduser -S -G root ${USERNAME} && \
    mkdir -p ${ARTIFACTORY_HOME} && \
    chown ${USERNAME}:root ${ARTIFACTORY_HOME}

WORKDIR ${ARTIFACTORY_HOME}
COPY --from=builder app.jar app.jar
RUN chown ${USERNAME}:root app.jar

USER ${USERNAME}

EXPOSE 8080

# HEALTHCHECK: Docker 단독 실행 시 헬스 확인용. K8s 환경에서는 Probe가 우선함.
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health || exit 1

ENTRYPOINT [ "sh", "-c" ]
CMD ["java ${JAVA_OPTS} -jar app.jar"]
```

> `{version}`은 AGENTS.md의 `### develop > 기술스택 > Java` 버전을 참조하여 치환한다. 기본값: `amazoncorretto:21-alpine3.21-jdk`.

#### Maven 분기
Gradle 분기와 동일한 Dockerfile을 사용한다. 차이점은 빌드 명령(`./mvnw`)과 산출물 경로(`target/`)뿐이며, Dockerfile의 `BUILD_LIB_DIR` ARG로 흡수된다.
<!-- ELIF BACKEND_STACK == PYTHON -->
#### Python 분기
아래 Dockerfile을 그대로 사용함 (`{version}`만 치환). 모든 Python 백엔드 서비스가 같은 파일을 공유하고  
`PROJECT_FOLDER` 빌드 인자로 서비스 디렉토리를 지정함.
```dockerfile
# Build stage - 서비스 의존성과 패키지를 /install에 설치
FROM python:{version}-slim AS builder
ARG PROJECT_FOLDER
WORKDIR /build
COPY ${PROJECT_FOLDER}/ ./
RUN pip install --no-cache-dir --prefix=/install .

# Run stage
FROM python:{version}-slim
ARG PROJECT_FOLDER
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    USERNAME=k8s \
    APP_HOME=/home/k8s/app

RUN adduser --system --group ${USERNAME} && \
    mkdir -p ${APP_HOME}

WORKDIR ${APP_HOME}
COPY --from=builder /install /usr/local
COPY ${PROJECT_FOLDER}/ ./
RUN chown -R ${USERNAME}:${USERNAME} ${APP_HOME}

USER ${USERNAME}

# HEALTHCHECK: Docker 단독 실행 시 헬스 확인용. K8s 환경에서는 Probe가 우선함
HEALTHCHECK --interval=30s --timeout=3s --start-period=15s --retries=3 \
  CMD python -c "import os, urllib.request; urllib.request.urlopen('http://localhost:' + os.environ.get('SERVER_PORT', '8080') + '/health', timeout=2)" || exit 1

CMD ["python", "run_api.py"]
```

- `{version}`: "기술스택 확인 및 분기"의 Python 버전 결정 규칙 적용 (예: `python:3.12-slim`)
- builder 단계: `pyproject.toml` 기준으로 서비스 패키지와 의존성을 `/install`에 설치함
- run 단계: 서비스 소스 전체(`app/`, `run_api.py`, `alembic/`, `alembic.ini`)를 복사하므로  
  같은 이미지로 앱 실행과 DB 마이그레이션(`python -m alembic upgrade head`) 모두 가능
- 실행 사용자: 비루트 사용자 `k8s`
- 포트: `run_api.py`가 `SERVER_PORT` 환경변수(기본 8080)로 결정하므로 `EXPOSE`를 고정하지 않음
- HEALTHCHECK: `python:*-slim` 이미지에 `wget`·`curl`이 없으므로 Python 표준 라이브러리로 `/health` 호출

#### .dockerignore 확인 (Python 분기)
빌드 컨텍스트가 프로젝트 루트이므로 루트 `.dockerignore`가 필요함.  
프론트엔드 이미지 빌드와 병렬로 수행되어 생성 순서가 보장되지 않으므로 빌드 전에 존재 여부를 확인함.
```bash
test -f .dockerignore && echo "exists" || echo "missing"
```
- 없으면 `{NPD_PLUGIN_DIR}/resources/guides/deploy/build-image-front.md`의 ".dockerignore 생성" 절과  
  동일한 내용으로 프로젝트 루트에 생성
- 있으면 `.venv/`, `**/__pycache__`, `.env*` 제외 패턴 포함 여부 확인 (없으면 추가)
<!-- ENDIF -->

### 컨테이너 이미지 생성

> VM에서 실행한다.

아래 명령으로 각 서비스 빌드. shell 파일을 생성하지 말고 command로 수행.
서브에이젼트를 생성하여 병렬로 수행.

<!-- IF BACKEND_STACK == JAVA -->
#### Gradle 분기
```
DOCKER_FILE=deployment/container/Dockerfile-backend
service={서비스명}

docker build \
  --platform linux/amd64 \
  --build-arg BUILD_LIB_DIR="${service}/build/libs" \
  --build-arg ARTIFACTORY_FILE="${service}.jar" \
  -f ${DOCKER_FILE} \
  -t ${service}:v1.0.0 .
```

#### Maven 분기
```
DOCKER_FILE=deployment/container/Dockerfile-backend
service={서비스명}

docker build \
  --platform linux/amd64 \
  --build-arg BUILD_LIB_DIR="${service}/target" \
  --build-arg ARTIFACTORY_FILE="${service}.jar" \
  -f ${DOCKER_FILE} \
  -t ${service}:v1.0.0 .
```
<!-- ELIF BACKEND_STACK == PYTHON -->
#### Python 분기
프로젝트 루트를 빌드 컨텍스트로 사용하고 `PROJECT_FOLDER`에 서비스 디렉토리명을 지정함.
```
DOCKER_FILE=deployment/container/Dockerfile-backend
service={서비스명}

docker build \
  --platform linux/amd64 \
  --build-arg PROJECT_FOLDER="${service}" \
  -f ${DOCKER_FILE} \
  -t ${service}:v1.0.0 .
```
<!-- ENDIF -->

### 이미지 레지스트리 푸시

> `/npd:deploy-compose`(VM 1대 compose 배포)에서는 이 절과 이미지 빌드 명령을 생략 (VM에서 `docker compose build`로 빌드).

빌드된 이미지를 `[실행정보]`의 레지스트리에 태그하고 푸시한다.
레지스트리 로그인은 최초 1회, 태그 및 푸시는 각 서비스별로 수행한다.

#### Cloud 인증 (VM 환경)

VM에서 레지스트리 로그인 전, 해당 Cloud의 CLI 인증이 필요하다.

- **AWS (ECR 사용 시)**:
  - 권장: EC2 Instance Profile (IAM Role 연결) — 별도 인증 불필요
  - 대안: 로컬의 `~/.aws/credentials`를 VM에 복사
    ```bash
    scp ~/.aws/credentials {사용자}@{VM-IP}:~/.aws/credentials
    ```

- **Azure (ACR 사용 시)**:
  - 권장: Managed Identity — 별도 인증 불필요
  - 대안: `az login` 후 credentials 복사

- **GCP (GCR 사용 시)**:
  - 권장: Service Account (Workload Identity) — 별도 인증 불필요
  - 대안: `gcloud auth` credentials 복사

#### 레지스트리 로그인

> VM에서 실행한다.

`[실행정보]`의 `레지스트리유형`에 따라 로그인한다.

- **DockerHub:**
```bash
docker login -u ${IMG_ID} -p ${IMG_PW} docker.io
```

- **ECR:**
```bash
aws ecr get-login-password --region ${ECR_REGION} \
  | docker login --username AWS --password-stdin \
    ${ECR_ACCOUNT}.dkr.ecr.${ECR_REGION}.amazonaws.com
```

- **ACR:**
```bash
az acr login --name ${ACR명}
```

- **GCR:**
```bash
gcloud auth configure-docker ${GCR_REGION}-docker.pkg.dev
```

#### 리포지토리 자동 생성 (ECR / GCR)

ECR과 GCR은 푸시 전 리포지토리가 존재해야 한다. 존재 여부를 확인하고 없으면 생성한다.
DockerHub와 ACR은 푸시 시 자동 생성되므로 별도 작업 불필요.

- **ECR** (서비스별 실행):
```bash
REPO_NAME="${ROOT}/${service}"
aws ecr describe-repositories \
  --repository-names ${REPO_NAME} \
  --region ${ECR_REGION} 2>/dev/null \
|| aws ecr create-repository \
  --repository-name ${REPO_NAME} \
  --region ${ECR_REGION} \
  --image-scanning-configuration scanOnPush=true
```

- **GCR** (최초 1회):
```bash
gcloud artifacts repositories describe ${GCR_REPO} \
  --location=${GCR_REGION} \
  --project=${GCR_PROJECT} 2>/dev/null \
|| gcloud artifacts repositories create ${GCR_REPO} \
  --repository-format=docker \
  --location=${GCR_REGION} \
  --project=${GCR_PROJECT}
```

#### 이미지 태그 및 푸시

> VM에서 실행한다.

각 서비스별로 수행한다. 서브에이전트를 활용하여 병렬 실행 가능.
```bash
service={서비스명}
docker tag ${service}:v1.0.0 ${REGISTRY_URL}/${service}:v1.0.0
docker push ${REGISTRY_URL}/${service}:v1.0.0
```

> `${REGISTRY_URL}`은 `[실행정보]`에서 조립된 값을 사용한다.
> `${ROOT}`는 AGENTS.md의 시스템명을 참조한다.
> AKS 환경에서는 `:latest` 태그가 Deployment Safeguards 정책에 의해 차단되므로 시맨틱 버전 태그(`v1.0.0`)를 사용한다.

## 출력 형식
`docs/deploy/build-image-back.md` 파일에 수행한 명령어를 포함하여 컨테이너 이미지 작성 과정을 단계별로 기록한다.

## 품질 기준
- [ ] Dockerfile이 멀티스테이지 빌드로 구성되어 있는가?
<!-- IF BACKEND_STACK == JAVA -->
- [ ] 실행 스테이지의 베이스 이미지가 `amazoncorretto:{version}-alpine3.21-jdk` 계열인가?
- [ ] 비루트 사용자(`appuser`)로 실행하도록 설정되어 있는가?
<!-- ELIF BACKEND_STACK == PYTHON -->
- [ ] 실행 스테이지의 베이스 이미지가 `python:{version}-slim` 계열인가?
- [ ] 비루트 사용자(`k8s`)로 실행하도록 설정되어 있는가?
- [ ] HEALTHCHECK가 `wget` 없이 Python 표준 라이브러리로 `/health`를 호출하는가?
- [ ] 실행 명령이 `CMD ["python", "run_api.py"]`인가?
- [ ] 프로젝트 루트에 `.dockerignore`가 있고 `.venv/`, `**/__pycache__`, `.env*`가 제외되는가?
- [ ] 호스트 빌드 없이 `--build-arg PROJECT_FOLDER={서비스명}`으로 빌드했는가?
<!-- ENDIF -->
- [ ] 모든 서비스의 이미지 빌드가 성공했는가?
- [ ] 레지스트리 로그인이 성공했는가?
- [ ] (ECR/GCR) 리포지토리 존재 확인 및 자동 생성이 정상 수행되었는가?
- [ ] 모든 서비스 이미지가 레지스트리에 푸시되었는가?
- [ ] 빌드 실패 상태로 다음 단계 미진행

## 트러블슈팅
| 증상 | 원인 | 해결 |
|------|------|------|
| `./gradlew: Permission denied` | gradlew 실행 권한 없음 | `chmod +x gradlew` |
| `./mvnw: Permission denied` | mvnw 실행 권한 없음 | `chmod +x mvnw` |
| `Could not resolve dependencies` | 의존성 다운로드 실패 | 네트워크 확인, 프록시 설정 확인, `./gradlew --refresh-dependencies` |
| `no match for platform` | 플랫폼 불일치 | `--platform linux/amd64` 확인. Apple Silicon은 로컬 테스트 시 `--platform linux/arm64` 사용 가능 |
| `COPY failed: file not found` | 빌드 산출물 경로 오류 | Gradle: `build/libs/` 확인, Maven: `target/` 확인 |
| `denied: requested access to the resource is denied` | 레지스트리 인증 실패 | 레지스트리 로그인 상태 확인, 토큰/권한 점검 |
| `repository does not exist` (ECR) | ECR 리포지토리 미생성 | `aws ecr describe-repositories` 확인 후 `create-repository` 실행 |
| `docker push` 타임아웃 | 네트워크 또는 이미지 크기 문제 | 네트워크 확인, 이미지 크기 최적화 |
| SSH 연결 끊김 (빌드 중 갑자기 종료) | VM 메모리 부족 (OOM Killer) | VM 스펙 업그레이드 (최소 4GB 권장, t3a.xlarge 16GB 검증됨) |
| `docker push` 시 `use of closed network connection` | 로컬 → Cloud 레지스트리 네트워크 불안정 | 동일 Cloud 내부 VM에서 push 수행 |
| VM에서 `docker: command not found` | Docker 미설치 | VM에 Docker 설치: `sudo yum install -y docker && sudo systemctl start docker` (Amazon Linux) |
| 빌드 시간이 과도하게 길다 | VM 최초 빌드 시 Docker 레이어 캐시 없음 | 정상 동작임. 2회차부터 캐시 적용. BuildKit 활성화: `DOCKER_BUILDKIT=1 docker build ...` |
| (Python) `pip install .` 실패 | 의존성 이름·버전 오류, 네트워크·프록시 문제 | `pyproject.toml` 확인, 로컬 `.venv`에서 `pip install .` 재현 |
| (Python) README 파일 없음 오류 | `readme` 파일이 `.dockerignore`의 `*.md`로 제외됨 | `readme` 제거 또는 `!{서비스명}/README.md` 추가 |
| (Python) `No module named 'app'` | 소스 미복사 (`PROJECT_FOLDER` 오류 등) | `docker run --rm {이미지} ls`로 `app/` 확인 |
| (Python) 포트 접속 불가·Probe 실패 | `SERVER_PORT`(기본 8080)와 `-p`·`targetPort`·Probe 포트 불일치 | 모든 포트를 `SERVER_PORT` 값으로 통일 |
| (Python) 로컬과 의존성 버전 다름 (poetry) | `pip install .`은 `poetry.lock` 미반영 | `pyproject.toml`에 필요한 버전 범위 명시 |

## 주의사항
- shell 파일을 생성하지 말고 command로 직접 수행
- 각 서비스는 서브에이전트를 생성하여 병렬로 빌드
- 빌드 실패 시 반드시 원인을 파악하고 해결한 후 다음 단계 진행
<!-- IF BACKEND_STACK == JAVA -->
- Dockerfile의 ARG 이름(`BUILD_LIB_DIR`, `ARTIFACTORY_FILE`)은 CI/CD 파이프라인 가이드와 공유되므로 변경 금지
<!-- ELIF BACKEND_STACK == PYTHON -->
- Dockerfile의 ARG 이름(`PROJECT_FOLDER`)은 AI 서비스 Dockerfile과 같은 이름이므로 변경 금지
<!-- ENDIF -->
- 이미지 태그는 `:v1.0.0`을 사용한다. AKS Deployment Safeguards가 `:latest` 태그를 차단하므로 시맨틱 버전 태그를 부여한다. CI/CD 환경에서의 태그 전략은 CI/CD 파이프라인 가이드에서 관리
<!-- IF BACKEND_STACK == JAVA -->
- VM에서 빌드 시 Docker와 JDK가 설치되어 있어야 한다
<!-- ELIF BACKEND_STACK == PYTHON -->
- VM에는 Docker만 필요함. 의존성 설치는 이미지 빌드 안에서 수행되므로 JDK·Python 툴체인 설치 불필요
- poetry-core 빌드 백엔드 프로젝트도 `pip install .`로 설치되나 `poetry.lock`은 반영되지 않음
<!-- ENDIF -->
- VM 최소 스펙: 4GB RAM 이상 권장 (메모리 부족 시 OOM으로 SSH 끊김 발생)
