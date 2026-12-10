# cicd 스킬 Python 백엔드 지원 수정 계획

## 1. 배경 및 목표

### 1.1 선행 작업 (완료)
- design·develop: `BACKEND_STACK`(JAVA | PYTHON) 선택·기록, Python 백엔드는 서비스별 독립 프로젝트  
  (`{서비스}/pyproject.toml` + `app/` + `run_api.py` + `tests/`, `[project.optional-dependencies] dev`에 pytest)
- deploy: `### deploy > BACKEND_STACK` 기록, Python 백엔드 `Dockerfile-backend`(`PROJECT_FOLDER` 빌드 인자),  
  `/health` Probe, DB 사용 서비스는 마이그레이션 Job(`job-migrate-{서비스}.yaml`, `alembic upgrade head`)
- deploy: AI 서비스 구조를 develop과 일치시킴 (`[project] name` 우선, `run_api.py`, poetry·pip 분기)

### 1.2 문제
- cicd 백엔드 가이드 2종(Jenkins·Actions)이 Gradle 전제  
  (`settings.gradle` 서비스 탐색, `gradle:jdk{버전}` 컨테이너, `./gradlew build`, JaCoCo·`sonar` 태스크, JAR 빌드 인자)
- Phase 0 프로젝트 유형 감지가 파일 기준이라 Python 백엔드 프로젝트를 백엔드로 인식하지 못함  
  (`settings.gradle` 없음 → 백엔드 미감지, `pyproject.toml` 존재 → AI 서비스로 오인)
- Phase 1 SonarQube 절의 "백엔드 단위테스트"가 `build.gradle` JaCoCo 설정·`./gradlew` 전제
- 마이그레이션 Job을 ArgoCD로 배포하는 방법 미정의 (Job은 `spec.template` 변경 불가 → 이미지 태그 변경 시 동기화 실패)
- AI 가이드 2종이 deploy 변경 전 구조 기준 (`[tool.poetry] name`만 조회, poetry 고정, `EXPORT_PORT` 빌드 인자)

### 1.3 목표
- `BACKEND_STACK`=PYTHON이면 감지 → 테스트·품질분석 → 이미지 빌드·푸시 → 매니페스트 태그 갱신 → ArgoCD 배포  
  (마이그레이션 포함)가 Python 백엔드 기준으로 진행됨
- `BACKEND_STACK`=JAVA이면 현재 동작·산출물 유지 (회귀 없음)
- AI 가이드를 deploy의 AI 이미지 빌드 방식과 일치시킴 (스택 무관)

---

## 2. 분석 결과

### 2.1 cicd 스킬 흐름
- Phase 0 정보 수집(`[실행정보]`) → Phase 1 도구 설치(Jenkins·SonarQube·ArgoCD) → Phase 2 매니페스트 레포·ArgoCD 구성  
  → Phase 3 파이프라인 작성(백/프론트/AI) → Phase 4 보고
- CI는 빌드·푸시·매니페스트 image tag 변경까지, CD는 ArgoCD (CI에서 `kubectl apply` 금지)
- 백엔드는 시스템 단위 파이프라인 1개(`Jenkinsfile-backend`, `backend-cicd.yaml`)가 서비스 목록을 순회

### 2.2 파일별 Java 종속 지점

| 파일 | 종속 내용 | 종속도 |
|------|----------|--------|
| `skills/cicd/SKILL.md` | 스택 변수 없음, `SYSTEM_NAME`·`SERVICE_NAMES` 출처가 `settings.gradle`, JaCoCo 기대결과 | 중 |
| `phase0-presetup.md` | Step 4 복원 항목에 스택 없음, Step 5 유형 감지·`SYSTEM_NAME` 파싱이 `settings.gradle` 기준 | 높음 |
| `cicd-runinfo-templates.md` | 템플릿에 스택 항목 없음 | 낮음 |
| `cicd-pre-setup.md` | Phase 3 SonarQube 후속: 루트 `build.gradle` JaCoCo 설정, `./gradlew` 단위테스트·H2 설정 | 높음 |
| `deploy-jenkins-cicd-back.md` | 서비스 탐색, JDK 버전, `gradle` 컨테이너, Build·Sonar 단계, JAR 빌드 인자, 체크리스트 | 높음 |
| `deploy-actions-cicd-back.md` | 서비스 탐색, `setup-java`, Gradle Build·Sonar, JAR 아티팩트 업로드·다운로드, JAR 빌드 인자 | 높음 |
| `deploy-argocd-cicd.md`, `phase2-argocd-setup.md` | 매니페스트 구조에 Job 없음, Job 동기화 규칙 없음 | 중 |
| `phase3-pipeline-creation.md` | Phase 0 유형 감지 규칙 요약을 그대로 인용 (`settings.gradle` 기준) | 낮음 |
| `deploy-{jenkins,actions}-cicd-ai.md` | `[tool.poetry] name`, poetry 고정, `pytest \|\| true`, `EXPORT_PORT` 인자 | 중 |
| 프론트엔드 가이드 2종 | 언어 중립 | 없음 |

### 2.3 Python 백엔드 CI에서 새로 필요한 처리
- 서비스마다 의존성이 독립 → 서비스별 가상환경에서 설치·테스트 (한 환경에 섞으면 버전 충돌 가능)
- 커버리지: `pytest-cov`가 develop `dev` 의존성에 없음 → CI에서 추가 설치
- 품질분석: Gradle `sonar` 태스크 대신 `sonar-scanner` CLI (AI 가이드에 이미 쓰는 방식)
- 이미지 빌드: 호스트 빌드 산출물(JAR) 없음 → 빌드 인자만 `PROJECT_FOLDER`로 교체, Actions 아티팩트 전달 불필요
- 마이그레이션: CI가 `kubectl`을 쓰지 않으므로 ArgoCD 동기화 순서로 "설정 → 마이그레이션 → 배포" 보장 필요

---

## 3. 결정 사항 (권장안, 승인 필요)

| # | 항목 | 권장안 | 대안 |
|---|------|--------|------|
| C1 | 스택 판별 | `### deploy > BACKEND_STACK` → `### develop` 지원 변수 → 파일 감지 순, `### cicd`·`[실행정보]`에 기록 | 매번 질문 |
| C2 | 가이드 구성 | 별도 파일 없이 기존 가이드에 `BACKEND_STACK` IF 블록 추가 (deploy와 같은 방식) | `*-python.md` 신설 |
| C3 | 시스템명·서비스 목록 | 시스템명은 AGENTS.md `ROOT`, 서비스는 `PythonConfigurationType` 실행 구성 보유 디렉토리 | `deployment/k8s/` 하위 |
| C4 | 유형 감지 | PYTHON이면 C3 서비스 = 백엔드, AI는 `### deploy`·`### develop`의 AI 서비스 디렉토리만 | 사용자 확인 |
| C5 | 빌드·테스트 | 서비스별 `python -m venv` → `pip install -e ".[dev]" pytest-cov` → 컴파일 검사, 테스트는 Sonar 단계에서 수행 | 단일 환경 설치 |
| C6 | 품질분석 | `sonar-scanner` CLI, 서비스별 `projectBaseDir`, `coverage.xml`, projectKey 규칙은 JAVA와 동일 | Sonar 생략 |
| C7 | 이미지 빌드 | 같은 `Dockerfile-backend`, `--build-arg PROJECT_FOLDER=${service}`, Podman·Kaniko 구조 유지 | - |
| C8 | 마이그레이션 Job | ArgoCD Sync 훅 + sync-wave로 순서 보장 (아래 상세) | PreSync 훅, initContainer |
| C9 | SonarQube 사전작업 | PYTHON 블록: `build.gradle` 수정 대신 서비스별 테스트·커버리지 리포트 생성 확인 | - |
| C10 | AI 가이드 | deploy `build-image-ai.md`와 일치하도록 서비스명·설치 도구·빌드 인자·테스트 수정 (스택 무관) | 유지 |

- C1 근거: deploy가 이미 `BACKEND_STACK`을 기록하므로 cicd는 복원만 하면 됨. 파일 감지는 루트 `settings.gradle`·`pom.xml`  
  → JAVA, `*/.run/*.run.xml`의 `PythonConfigurationType` → PYTHON
- C3 근거: deploy D3와 같은 규칙 → deploy가 만든 K8s 매니페스트의 서비스 목록과 일치
- C5 근거: Java의 "Build(테스트 제외) → Sonar 단계에서 테스트" 구조를 그대로 따라 `SKIP_SONARQUBE`의 의미 유지.  
  컴파일 검사는 `python -m compileall -q app`, 실패 시 파이프라인 중단
- C6 근거: AI 가이드의 sonar-scanner 컨테이너·옵션 재사용. 제외 경로는 `**/alembic/**`, `**/__pycache__/**`, `**/.venv/**`
- C8 상세 (Argo CD 공식 문서 확인: 훅과 리소스는 같은 phase 안에서 wave 순서로 진행, 훅 Job은 매 동기화 재생성 가능)

| 리소스 | 주석 | 효과 |
|--------|------|------|
| ConfigMap·Secret (공통·서비스) | `argocd.argoproj.io/sync-wave: "-2"` | 가장 먼저 적용 |
| `job-migrate-{서비스}` | Sync 훅, wave `-1`, `hook-delete-policy: BeforeHookCreation` | 설정 후 실행·완료 대기, 매번 재생성 |
| Deployment·Service·Ingress | 기본값(0) | 마이그레이션 성공 후 적용 |

- C8 근거: PreSync 훅은 첫 동기화 때 ConfigMap·Secret보다 먼저 실행되어 `envFrom` 대상이 없어 실패.  
  일반 리소스로 두면 Job `spec.template` 변경 불가 오류. `kustomize edit set image`는 Job 이미지도 함께 변경하므로 CI 수정 불필요
- C8 적용 위치: 매니페스트 레포 base(Phase 2)에 Job 파일 포함·주석 추가. deploy의 `deployment/k8s/` 원본은 변경하지 않음  
  (deploy는 `kubectl wait`로 순서 보장, ArgoCD 주석은 `kubectl apply`에 영향 없지만 역할 분리를 위해 매니페스트 레포에만 추가)

---

## 4. 파일별 수정 계획

### 4.1 skills/cicd/SKILL.md

| 위치 | 변경 |
|------|------|
| 작업 환경 변수 로드 | `BACKEND_STACK` 결정 절차(C1) 추가, 서브 에이전트 프롬프트에 값 전달 |
| 변수명 규약 | `SYSTEM_NAME`·`SERVICE_NAMES` 출처에 PYTHON 규칙(C3) 추가, `{PYTHON_VERSION}` 출처를 서비스 `requires-python`까지 확장 |
| 가이드 조건 분기 | develop의 `conditional-branching-protocol.md` 참조 절 추가 (`BACKEND_STACK`만 사용) |
| 진행상황 템플릿 | `BACKEND_STACK: {JAVA|PYTHON}` 항목 추가 |
| Phase 1 기대결과 | "JaCoCo 리포트" → JAVA: JaCoCo, PYTHON: 서비스별 `coverage.xml` |
| Phase 2 | PYTHON이면 매니페스트 레포에 마이그레이션 Job·sync-wave 주석 포함 (C8) |
| MUST 규칙 | PYTHON이면 Gradle·JDK·JaCoCo 절차 수행 금지, Job은 Sync 훅으로만 배포 |
| 완료 조건·검증 | PYTHON: 파이프라인에 `gradlew` 없음, Job 주석 존재, ArgoCD 동기화 후 Job `Complete`·Pod Ready |

### 4.2 phase0-presetup.md · cicd-runinfo-templates.md
- Step 4: 복원 항목 표에 `BACKEND_STACK` 추가 (없으면 C1 파일 감지)
- Step 5
  - 백엔드 감지: `settings.gradle`·`build.gradle`(JAVA) 또는 C3 서비스 존재(PYTHON)
  - AI 감지: PYTHON이면 백엔드 서비스 디렉토리를 제외한 AI 서비스 디렉토리만 (C4)
  - `SYSTEM_NAME`: PYTHON은 AGENTS.md `ROOT`
  - AI 서비스명: `[project] name` → `[tool.poetry] name` → 디렉토리명 (deploy와 동일)
- runinfo 템플릿 7종 공통 항목에 `BACKEND_STACK` 1줄 추가

### 4.3 cicd-pre-setup.md (Phase 3 SonarQube 후속)
- "Backend 루트 build.gradle 수정", "백엔드 단위테스트 실행 및 에러 해결"을 JAVA 블록으로 감쌈
- PYTHON 블록
  - 서비스별 가상환경 생성 → `pip install -e ".[dev]" pytest-cov` → `pytest --cov=app --cov-report=xml`
  - 성공 기준: 서비스별 `coverage.xml` 생성, 테스트 실패 0건
  - 트러블슈팅: `ModuleNotFoundError: app`(작업 디렉토리), DB 필요한 테스트(테스트용 SQLite·환경변수), `pytest-asyncio` 모드
  - `.gitignore`에 `coverage.xml`, `.coverage` 추가

### 4.4 deploy-jenkins-cicd-back.md
- 시스템명·서비스명 확인, JDK 버전 확인 → JAVA 블록, PYTHON 블록은 C3 규칙·Python 버전 확인
- PYTHON Jenkinsfile 차이 (나머지 구조·Podman/Kaniko·매니페스트 갱신·Job 생성은 공통)

| 영역 | JAVA | PYTHON |
|------|------|--------|
| 빌드 컨테이너 | `gradle:jdk{버전}` + gradle 캐시 볼륨 | `python:{버전}-slim` + pip 캐시 볼륨, `sonar-scanner` 컨테이너 추가 |
| Build 단계 | `./gradlew build -x test` | 서비스별 venv 설치 + `compileall` (C5) |
| Sonar 단계 | `gradlew test jacocoTestReport sonar` | 서비스별 `pytest --cov` → `sonar-scanner` (C6), Quality Gate 처리 동일 |
| 이미지 빌드 인자 | `BUILD_LIB_DIR`, `ARTIFACTORY_FILE` | `PROJECT_FOLDER=${service}` |
| Testcontainers 환경변수 | 유지 | 제거 |

- 결과서 템플릿·체크리스트: `JDK_VERSION` → 스택별 버전 항목, Gradle 확인 항목 JAVA 한정

### 4.5 deploy-actions-cicd-back.md
- 사전 확인 절: 4.4와 같은 분기
- PYTHON workflow 차이

| 영역 | JAVA | PYTHON |
|------|------|--------|
| 환경 준비 | `setup-java` + gradle 캐시 | `setup-python` + `cache: pip`, `cache-dependency-path: '*/pyproject.toml'` |
| Build | `./gradlew build -x test` | 서비스 순회 venv 설치 + `compileall` |
| Sonar | `gradlew ... sonar` | 서비스별 `pytest --cov` → sonar-scanner (AI 가이드와 동일 방식) |
| 아티팩트 | JAR 업로드·다운로드 | 업로드·다운로드 step 제거 (이미지 job이 소스로 직접 빌드) |
| 이미지 빌드 인자 | `BUILD_LIB_DIR`, `ARTIFACTORY_FILE` | `PROJECT_FOLDER=$service` |

- `paths` 트리거 필터: PYTHON은 `*/app/**`, `*/pyproject.toml`, `*/alembic/**` 포함

### 4.6 deploy-argocd-cicd.md · phase2-argocd-setup.md
- 매니페스트 구조도에 PYTHON 선택 항목 `{서비스}/job-migrate.yaml` 추가, `base/kustomization.yaml` 예시에 포함
- C8 주석 규칙 절 신설 (ConfigMap·Secret wave -2, Job Sync 훅 wave -1, `BeforeHookCreation`)
- 검증: `kubectl kustomize`로 Job에 새 이미지 태그·주석이 들어가는지 확인
- 트러블슈팅: Job 실패 시 동기화 중단·Deployment 미갱신(의도된 동작), `argocd app get`·Job 로그 확인 방법

### 4.7 AI 가이드 정합 (C10, 스택 무관)
- `deploy-{jenkins,actions}-cicd-ai.md`
  - 서비스명: `[project] name` → `[tool.poetry] name` → 디렉토리명
  - Python 버전: `requires-python` 또는 `[tool.poetry.dependencies] python` 하한
  - 설치: poetry 프로젝트는 `poetry install`, 아니면 `pip install -e ".[dev]"` (deploy `build-image-ai.md` 분기와 동일)
  - 테스트: `pytest || true` → `pytest --cov=app --cov-report=xml` (실패 처리는 Sonar 단계 정책과 동일하게 경고 후 계속)
  - 이미지 빌드 인자: deploy `Dockerfile-ai`의 ARG 목록과 일치시킴 (`EXPORT_PORT` 사용 여부 확인 후 정리)

### 4.8 phase3-pipeline-creation.md
- 인용한 유형 감지 규칙을 §4.2 규칙으로 갱신, PYTHON 확인 항목(파이프라인에 `gradlew` 미포함) 추가

---

## 5. 범위 외 후속 과제

| 항목 | 내용 |
|------|------|
| deploy-compose | VM compose 배포는 CI/CD 대상 아님 (변경 없음) |
| 다중 레포 | 백엔드 서비스가 서비스별 레포로 분리된 경우의 파이프라인 구성 (현재 가이드도 단일 레포 전제) |
| 테스트 DB | Python 통합 테스트용 DB(Testcontainers 등) 표준화는 develop 범위 |

---

## 6. 작업 순서

1. `skills/cicd/SKILL.md`, `phase0-presetup.md`, `cicd-runinfo-templates.md` 수정 (§4.1~4.2, 스택 판별 기반)
2. `cicd-pre-setup.md` 수정 (§4.3)
3. `deploy-jenkins-cicd-back.md` → `deploy-actions-cicd-back.md` 수정 (§4.4~4.5, Jenkins 템플릿을 기준으로 Actions 정렬)
4. `deploy-argocd-cicd.md`, `phase2-argocd-setup.md` 수정 (§4.6)
5. AI 가이드 2종, `phase3-pipeline-creation.md` 수정 (§4.7~4.8)
6. 검증 (§7)

- 2, 4, 5는 3과 다른 파일이라 병렬 가능

---

## 7. 검증 방법

| # | 시나리오 | 확인 내용 |
|---|----------|-----------|
| 1 | 최소 FastAPI 서비스 2개로 Python Build·테스트 명령 로컬 실행 | 서비스별 venv 설치 성공, `compileall` 통과, `coverage.xml` 생성 |
| 2 | `sonar-scanner` 컨테이너로 1의 서비스 분석 (로컬 SonarQube 컨테이너) | 서비스별 프로젝트 생성, 커버리지 반영 |
| 3 | Python `Dockerfile-backend`를 `PROJECT_FOLDER` 인자로 빌드 | 이미지 빌드 성공 (deploy 가이드 템플릿 그대로) |
| 4 | 매니페스트 레포 예시로 `kubectl kustomize` + `kustomize edit set image` | Job·Deployment 이미지가 함께 변경, 주석 유지 |
| 5 | (클러스터 있을 때) ArgoCD에 예시 앱 동기화 2회 | 1회차: 설정 → Job 완료 → 배포, 2회차: Job 재생성 후 새 이미지로 실행 |
| 6 | Jenkinsfile·workflow 템플릿 | Groovy 변수 문법 규칙, YAML 문법(`actionlint` 가능 시) |
| 7 | `BACKEND_STACK`=JAVA 분기 | 분기 블록 밖 내용 변경 없음 (기존 본문과 diff 비교) |
| 8 | 수정한 마크다운 | CRLF 유지, IF/ENDIF 짝, 명사체·120자·줄바꿈 스페이스 규칙 |

- 실제 Jenkins·GitHub Actions 실행 검증은 클러스터·CI 도구가 준비된 프로젝트에서 별도 수행 (5번 포함)
