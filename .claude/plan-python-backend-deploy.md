# deploy 스킬 Python 백엔드 지원 수정 계획

## 1. 배경 및 목표

### 1.1 선행 작업 (완료)
- design: `BACKEND_STACK`(Java/Spring Boot | Python/FastAPI) 선택·기록, Python은 `ORG`/`ROOT`를 AGENTS.md에 기록
- develop: 지원 변수 `BACKEND_STACK`(JAVA | PYTHON), Python 백엔드는 서비스별 독립 프로젝트  
  (`pyproject.toml` + `app/` 계층 + `run_api.py`, `SERVER_PORT`, `GET /health` → `{"status":"UP"}`)
- develop: AI 서비스 구조를 Layered(DIP)로 변경 (`app.presentation.api:create_app` 팩토리, `APP_PORT` 8000)

### 1.2 문제
- deploy 백엔드 가이드가 Gradle·Spring Boot 전제  
  (`settings.gradle`로 서비스 탐색, 호스트에서 JAR 빌드, `amazoncorretto` 이미지, Actuator Probe)
- AI 배포 가이드가 develop 변경 전 구조 기준 (`uvicorn main:app`, `[tool.poetry] name`)
- `python:*-slim` 이미지에 `wget`이 없어 AI Dockerfile의 HEALTHCHECK가 항상 실패하는 기존 결함 존재

### 1.3 목표
- `BACKEND_STACK`=PYTHON이면 이미지 빌드·컨테이너 실행·K8s 배포가 Python 백엔드 기준으로 진행됨
- `BACKEND_STACK`=JAVA이면 현재 동작·산출물 유지(회귀 없음)
- AI 배포 가이드를 develop의 변경된 AI 구조와 일치시킴(스택 무관)

---

## 2. 분석 결과

### 2.1 deploy 스킬 흐름
- Phase 0 진행 모드 → Phase 1 사전 준비(로컬·VM 도구) → Phase 2 환경 정보 수집(`[실행정보]`)  
  → Phase 3 이미지 빌드·푸시(백/프론트/AI 병렬) → Phase 4 VM 컨테이너 실행 검증 → Phase 5 K8s 배포 → Phase 6 보고
- 백엔드는 Phase 3·4·5에서 각각 `build-image-back.md`, `run-container-back.md`, `deploy-k8s-back.md` 사용
- `build-image-back.md`는 이미 Gradle/Maven 분기 구조 보유 → 같은 위치에 Python 분기 추가 가능

### 2.2 파일별 Java 종속 지점

| 파일 | 종속 내용 | 종속도 |
|------|----------|--------|
| `skills/deploy/SKILL.md` | 스택 변수 없음, 가이드 선택은 공통 | 낮음 |
| `deploy-pre-setup.md` | VM에 JDK 설치·`JAVA_HOME` 등록, 도구 요약표 | 중 |
| `build-image-back.md` | 서비스 탐색(`settings.gradle`), `bootJar`, JAR 복사 Dockerfile, Actuator HEALTHCHECK | 높음 |
| `run-container-back.md` | 서비스 탐색, `.run.xml` Gradle 형식(`env > map > entry`) 파싱, Actuator 확인 | 높음 |
| `deploy-k8s-back.md` | 서비스 탐색, Probe 3종 Actuator 경로 | 중 |
| `backing-service/backing-service-k8s.md` | "Spring JPA DDL_AUTO" 주석(테이블 생성 주체) | 낮음 |
| `backing-service/backing-mq-container.md` | Spring Cloud Stream binder 전환 표·안내 | 중 |
| `build-image-ai.md` | `uvicorn main:app`, `[tool.poetry] name`, `python:3.11` 고정, `wget` HEALTHCHECK | 중(구조 불일치) |
| `run-container-ai.md`, `deploy-k8s-ai.md` | 진입점·포트·`/health` 기준은 develop과 일치 | 확인만 |
| 프론트·nginx·레지스트리·VM 동기화 가이드 | 언어 중립 | 없음 |
| `agents/devops-engineer` | 언어 종속 표현 없음 | 없음 |

### 2.3 Python 백엔드 배포 시 새로 필요한 처리
- 시스템명·서비스 목록: `settings.gradle`이 없음 → 다른 판별 소스 필요
- 이미지 빌드: 호스트 빌드 불필요(Docker 멀티스테이지 안에서 의존성 설치)
- DB 테이블 생성: JPA `ddl-auto` 대신 Alembic 마이그레이션 실행 시점 결정 필요
- 헬스체크: Actuator 대신 `/health` 단일 경로

---

## 3. 결정 사항 (권장안, 승인 필요)

| # | 항목 | 권장안 | 대안 |
|---|------|--------|------|
| D1 | 스택 판별 | `### develop` 지원 변수 → `### design` 기록값 → 파일 감지 순, `### deploy`에 기록 | 매번 질문 |
| D2 | 가이드 구성 | 별도 파일 없이 기존 백엔드 가이드 3종에 `BACKEND_STACK` IF 블록 추가 | `*-python.md` 신설 |
| D3 | 시스템명·서비스 목록 | 시스템명은 AGENTS.md `ROOT`, 서비스는 Python 실행 구성(`.run/*.run.xml`)이 있는 디렉토리 | dev-plan 서비스 표 파싱 |
| D4 | Dockerfile | `python:{version}-slim` 멀티스테이지, 비루트 사용자, `python run_api.py` 실행 | uvicorn CLI 직접 실행 |
| D5 | 헬스체크 | Docker HEALTHCHECK·K8s Probe 모두 `/health`, HEALTHCHECK는 `wget` 대신 Python 표준 라이브러리 호출 | slim 이미지에 wget 설치 |
| D6 | DB 마이그레이션 | VM: 실행 전 같은 이미지로 `alembic upgrade head` 1회, K8s: 마이그레이션 Job 후 Deployment | K8s initContainer |
| D7 | VM 도구 | JDK 설치는 JAVA일 때만, PYTHON은 추가 설치 없음 | 둘 다 설치 |
| D8 | AI 배포 가이드 | develop 구조에 맞춰 진입점·서비스명·버전·HEALTHCHECK 수정(스택 무관) | 유지 |
| D9 | cicd 스킬 | 이번 범위 외(별도 계획서). 단 `### deploy`에 `BACKEND_STACK`을 기록해 cicd가 재사용 | 이번에 함께 수정 |

- D1 파일 감지: 루트 `settings.gradle`/`pom.xml` → JAVA, 서비스 디렉토리의 `pyproject.toml` + `app/bootstrap.py` → PYTHON
- D2 근거: 레지스트리 로그인·푸시·K8s 공통 매니페스트 등 공유 내용이 많아 파일 분리 시 중복이 큼.  
  분기는 develop과 같은 `<!-- IF BACKEND_STACK == ... -->` 문법 사용
- D3 근거: develop `run-profile-python.md`가 백엔드 서비스마다 `PythonConfigurationType` 실행 구성을 생성함.  
  AI 서비스는 실행 구성이 없어 자연스럽게 제외됨. 디렉토리가 없으면 dev-plan 서비스 표로 보완
- D4 근거: `run_api.py`가 `SERVER_PORT`를 읽는 develop 표준 진입점이므로 로컬·컨테이너 실행 경로가 같음
- D6 근거: 레플리카가 여러 개일 때 initContainer는 마이그레이션이 동시에 실행될 수 있음. Job은 1회 실행 보장
- Python 이미지 버전: AGENTS.md `### develop > 기술스택 > (PYTHON) 백엔드 Python` 값, 없으면 `pyproject.toml`의  
  `requires-python` 하한 사용

---

## 4. 파일별 수정 계획

### 4.1 skills/deploy/SKILL.md

| 위치 | 변경 |
|------|------|
| 작업 환경 변수 로드 | `BACKEND_STACK` 결정 절차(D1) 추가, 서브 에이전트 프롬프트에 값 전달 |
| 진행상황 템플릿 | `BACKEND_STACK: {JAVA|PYTHON}` 항목 추가(cicd 재사용) |
| 가이드 조건 분기 | develop의 `conditional-branching-protocol.md` 참조 절 추가(`BACKEND_STACK`만 사용) |
| Phase 1 | VM 도구 설치에서 JDK는 JAVA일 때만 설치 |
| Phase 3 / Step 2 | 백엔드 주요 산출물에 PYTHON 경우 추가(`Dockerfile-backend`는 동일 경로, 내용만 분기) |
| Phase 5 / Step 2 | PYTHON이면 마이그레이션 Job 매니페스트 산출물 추가 |
| MUST 규칙 | PYTHON이면 Gradle·JDK·Actuator 관련 절차 수행 금지 |
| 완료 조건·검증 | PYTHON 백엔드: `/health` 응답, 마이그레이션 Job 완료 확인 |

### 4.2 deploy-pre-setup.md
- `### JDK (VM)` 절을 `BACKEND_STACK == JAVA` 블록으로 감쌈
- 설치 도구 요약표·완료 보고 표의 JDK 행에 "JAVA만" 표기

### 4.3 build-image-back.md
- 기술스택 결정 트리에 `BACKEND_STACK` 우선 확인 추가, 표에 "Python (FastAPI)" 행 추가
- PYTHON 블록
  - 서비스명 확인: D3 방식
  - 실행JAR 설정·애플리케이션 빌드 절: 해당 없음(호스트 빌드 생략) 명시
  - Dockerfile(`deployment/container/Dockerfile-backend`): builder 단계에서 `pip install --prefix=/install .`  
    (poetry 사용 프로젝트는 poetry 분기), run 단계는 비루트 사용자, `app/`·`run_api.py`·`alembic/`·`alembic.ini` 복사,  
    `EXPOSE ${SERVER_PORT}`, Python 표준 라이브러리 HEALTHCHECK(`/health`), `CMD ["python", "run_api.py"]`
  - 이미지 생성: `--build-arg PROJECT_FOLDER={서비스명}`, 빌드 컨텍스트는 프로젝트 루트
  - 품질 기준·트러블슈팅: Python 항목(의존성 설치 실패, `ModuleNotFoundError: app`, 포트 불일치)
- 레지스트리 로그인·태그·푸시 절은 공통 유지

### 4.4 run-container-back.md
- 시스템명·서비스명 확인: PYTHON은 D3 방식
- 환경변수 추출: PYTHON은 `.run.xml`의 `<envs><env name value>` 파싱(`PYTHONUNBUFFERED` 포함 그대로 전달)
- 마이그레이션(D6): DB 사용 서비스는 `docker run --rm ... {IMAGE} python -m alembic upgrade head`를 먼저 1회 실행
- 실행 확인·결과서·품질 기준: `/actuator/health` → PYTHON은 `/health` (`{"status":"UP"}`)

### 4.5 deploy-k8s-back.md
- 서비스명 확인: PYTHON은 D3 방식
- Probe: PYTHON은 Startup·Readiness·Liveness 모두 `/health`
- 마이그레이션 Job(D6): DB 사용 서비스에 `job-migrate-{서비스명}.yaml`  
  (같은 이미지, `python -m alembic upgrade head`, `envFrom`은 Deployment와 동일, `backoffLimit`·`ttlSecondsAfterFinished` 지정)
- 배포 순서: ConfigMap·Secret → 마이그레이션 Job 완료 대기(`kubectl wait --for=condition=complete`) → Deployment
- 완료 체크리스트에 Python 항목 추가

### 4.6 backing-service 가이드
- `backing-service-k8s.md`: "Spring JPA DDL_AUTO" 주석을 스택 중립 문장으로 변경  
  ("테이블은 애플리케이션이 생성(JAVA: JPA, PYTHON: Alembic)하며 스키마는 생성하지 않음")
- `backing-mq-container.md`: Spring binder 행·안내를 JAVA 블록으로 감싸고,  
  PYTHON 블록에 "Cloud MQ 전환 = infrastructure 발행 어댑터 교체(bootstrap에서 선택)" 안내 추가

### 4.7 AI 배포 가이드 정합 (D8)
- `build-image-ai.md`
  - 서비스명: `[project] name` 또는 `[tool.poetry] name`, 없으면 디렉토리명
  - Dockerfile: `CMD ["python", "run_api.py"]`(develop의 `run_api.py`가 `APP_PORT` 사용) 또는  
    `uvicorn app.presentation.api:create_app --factory`, `python:3.11` 고정값을 `{version}`으로 통일
  - HEALTHCHECK: Python 표준 라이브러리 호출로 교체(D5)
  - 품질 기준·트러블슈팅 동기화
- `run-container-ai.md`, `deploy-k8s-ai.md`: 진입점·포트·Probe가 develop과 일치하는지 확인 후 필요한 부분만 수정

---

## 5. 범위 외 후속 과제

| 항목 | 내용 |
|------|------|
| cicd 스킬 | `settings.gradle` 서비스 탐색, Jenkins·Actions 백엔드 Gradle 단계, JDK 설치 → Python 분기 필요 |
| 물리 아키텍처 | 백엔드 이미지·리소스 산정에 언어 차이 반영 여부 검토 |

---

## 6. 작업 순서

1. `skills/deploy/SKILL.md` 수정(§4.1)
2. `build-image-back.md` → `run-container-back.md` → `deploy-k8s-back.md` 수정(§4.3~4.5, 앞 단계 산출물을 다음 단계가 사용)
3. `deploy-pre-setup.md`, backing-service 가이드 수정(§4.2, §4.6)
4. AI 배포 가이드 정합(§4.7)
5. 검증(§7)

- 3, 4는 2와 다른 파일이라 병렬 가능

---

## 7. 검증 방법

| # | 시나리오 | 확인 내용 |
|---|----------|-----------|
| 1 | 가이드의 Python 백엔드 Dockerfile 템플릿으로 최소 FastAPI 서비스 로컬 빌드 | 빌드 성공, 비루트 실행, `/health` 응답, HEALTHCHECK `healthy` |
| 2 | 1의 이미지로 `alembic upgrade head` 실행 | 마이그레이션 명령이 이미지 안에서 실행됨 |
| 3 | AI Dockerfile 템플릿 동일 검증 | `create_app` 팩토리 기동, HEALTHCHECK `healthy` |
| 4 | K8s 매니페스트 예시(Deployment·Job·Probe) | `kubectl apply --dry-run=client` 통과(로컬 kubectl 있을 때) |
| 5 | `BACKEND_STACK`=JAVA 분기 | 기존 본문과 동일(분기 블록 밖 내용 변경 없음) |
| 6 | 수정한 마크다운 | CRLF 유지, IF/ENDIF 짝, 명사체·120자·줄바꿈 스페이스 규칙 |
