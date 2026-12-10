# ArgoCD 매니페스트 레포지토리 구성 가이드

## 목적
ArgoCD GitOps 방식의 CD를 위해 매니페스트 레포지토리를 구성한다. 환경별(dev/staging/prod) Kustomize 매니페스트를 별도 레포지토리로 관리하고, ArgoCD Application CRD YAML을 생성·등록한다.

> CI 파이프라인(Jenkins/GitHub Actions)의 마지막 단계에서 이 매니페스트 레포지토리의 image tag를 업데이트하면, ArgoCD가 변경을 감지하여 자동 배포한다. CI 파이프라인 작성은 별도 가이드(`deploy-jenkins-cicd-*.md`, `deploy-actions-cicd-*.md`)를 참조한다.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| K8s 클러스터 정보 | `(런타임 결정)` | 배포 대상 |
| 매니페스트 레포지토리 | `(런타임 결정)` | GitOps 대상 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| ArgoCD 준비 가이드 | `deploy-argocd-prepare.md` |
| 매니페스트 레포지토리 구조 | `{MANIFEST_REPO}/` |
| ArgoCD Application YAML | `{MANIFEST_REPO}/argocd/*.yaml` |

## 방법론

### 사전 준비사항 확인
프롬프트의 '[실행정보]'섹션에서 아래정보를 확인
- {CI_TOOL}: CI 도구 (Jenkins / GitHubActions) — 매니페스트 복사 경로 분기에 사용
- {SYSTEM_NAME}: 대표 시스템명
- {FRONTEND_SERVICE}: 프론트엔드 서비스명
- {AI_SERVICE}: AI 서비스명
- {IMG_REG}: Container Image Registry 주소
- {IMG_ORG}: Container Image Organization
- {MANIFEST_REPO_URL}: 매니페스트 레포지토리 URL
- {NAMESPACE}: K8s 네임스페이스
- {ENVIRONMENTS}: 배포 환경 목록 (쉼표 구분, 예: `dev,staging`)
- {BACKEND_STACK}: 백엔드 스택 (JAVA / PYTHON) — 가이드 IF 블록 분기에 사용

예시)
```
[실행정보]
- CI_TOOL: Jenkins
- SYSTEM_NAME: phonebill
- FRONTEND_SERVICE: phonebill-front
- AI_SERVICE: ai-service
- IMG_REG: docker.io
- IMG_ORG: hiondal
- MANIFEST_REPO_URL: https://github.com/cna-bootcamp/phonebill-manifest.git
- NAMESPACE: phonebill
- ENVIRONMENTS: dev,staging
- BACKEND_STACK: JAVA
```

### 작업 편의를 위한 환경변수

> **디렉토리 레이아웃 전제**: 아래 변수는 매니페스트 레포지토리 디렉토리 안에서 작업하는 것을 전제합니다.
> 애플리케이션 소스 코드 레포지토리(`{SYSTEM_NAME}`, `{FRONTEND_SERVICE}`, `{AI_SERVICE}`)는 매니페스트 레포의 **형제(sibling) 디렉토리**에 있다고 가정합니다.
> SKILL.md Step 1이 Step 2보다 먼저 실행되므로, CI 산출물이 아직 없는 경우 복사 대신 직접 생성합니다.

- {BASE_DIR}: ..
- {BACKEND_DIR}: ${BASE_DIR}/${SYSTEM_NAME}
- {FRONTEND_DIR}: ${BASE_DIR}/${FRONTEND_SERVICE}
- {AI_DIR}: ${BASE_DIR}/${AI_SERVICE}
- {MANIFEST_DIR}: .

### 백엔드 서비스명 확인
<!-- IF BACKEND_STACK == JAVA -->
${BACKEND_DIR}/settings.gradle에서 확인.
{SERVICE_NAMES}: include 'common'하위의 include문 뒤의 값임

예시) include 'common'하위의 서비스명들.
```
rootProject.name = 'phonebill'

include 'common'
include 'api-gateway'
include 'user-service'
include 'order-service'
include 'payment-service'
```
<!-- ELIF BACKEND_STACK == PYTHON -->
${BACKEND_DIR} 하위에서 `.run/*.run.xml`에 `PythonConfigurationType`이 있는 디렉토리명이 서비스명임.
```bash
cd ${BACKEND_DIR} && grep -l 'type="PythonConfigurationType"' */.run/*.run.xml | cut -d/ -f1 | sort -u
```

`{서비스명}/alembic.ini`가 있는 서비스는 DB 사용 서비스로, 마이그레이션 Job 대상임.
<!-- ENDIF -->

### AI 서비스명 확인
${AI_DIR}/pyproject.toml에서 확인.
{AI_SERVICE}: `[tool.poetry] name` 필드값

예시)
```toml
[tool.poetry]
name = "ai-service"
```

> `pyproject.toml`이 없는 경우 AI 서비스 디렉토리명을 서비스명으로 사용

### 매니페스트 레포지토리 초기화 (신규 생성 시)

매니페스트 레포지토리가 아직 없는 경우 아래 단계를 먼저 수행한다.

> **{MANIFEST_REPO_NAME}**: `{MANIFEST_REPO_URL}`에서 레포지토리 이름을 추출한다. 예) `https://github.com/org/phonebill-manifest.git` → `phonebill-manifest`

```bash
# 매니페스트 레포지토리 디렉토리 생성 및 초기화
mkdir {MANIFEST_REPO_NAME} && cd {MANIFEST_REPO_NAME}
git init
git remote add origin {MANIFEST_REPO_URL}

# 초기 커밋 (빈 레포에 push하기 위해)
echo "# {SYSTEM_NAME} Manifest Repository" > README.md
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

> 이미 원격 레포지토리가 존재하는 경우 `git clone {MANIFEST_REPO_URL}`로 클론 후 진행한다.

### 매니페스트 레포지토리 구성

> **참고: Step 순서에 따른 분기**
> - CI 파이프라인(Step 2) 산출물이 **이미 존재하는 경우**: 아래 복사 명령으로 기존 Kustomize 파일을 매니페스트 레포로 복사합니다.
> - CI 파이프라인보다 **먼저 실행하는 경우** (SKILL.md Step 1): 복사 대신 아래 "디렉토리 구조 확인" 섹션의 구조에 맞춰 Kustomize 파일을 직접 생성합니다.

#### 1) 백엔드 매니페스트 복사 (CI 산출물이 존재하는 경우)
```bash
mkdir -p ${MANIFEST_DIR}/${SYSTEM_NAME}
# Jenkins 기반인 경우:
cp -r ${BACKEND_DIR}/deployment/cicd/kustomize ${MANIFEST_DIR}/${SYSTEM_NAME}/
# GitHub Actions 기반인 경우:
cp -r ${BACKEND_DIR}/.github/kustomize ${MANIFEST_DIR}/${SYSTEM_NAME}/
```

#### 2) 프론트엔드 매니페스트 복사 (CI 산출물이 존재하는 경우)
```bash
mkdir -p ${MANIFEST_DIR}/${FRONTEND_SERVICE}
# Jenkins 기반인 경우:
cp -r ${FRONTEND_DIR}/deployment/cicd/kustomize ${MANIFEST_DIR}/${FRONTEND_SERVICE}/
# GitHub Actions 기반인 경우:
cp -r ${FRONTEND_DIR}/.github/kustomize ${MANIFEST_DIR}/${FRONTEND_SERVICE}/
```

#### 3) AI 매니페스트 복사 (CI 산출물이 존재하는 경우)
```bash
mkdir -p ${MANIFEST_DIR}/${AI_SERVICE}
# Jenkins 기반인 경우:
cp -r ${AI_DIR}/deployment/cicd/kustomize ${MANIFEST_DIR}/${AI_SERVICE}/
# GitHub Actions 기반인 경우:
cp -r ${AI_DIR}/.github/kustomize ${MANIFEST_DIR}/${AI_SERVICE}/
```

#### 4) 디렉토리 구조 확인

> `{ENVIRONMENTS}`에 지정된 환경만 overlays 디렉토리 및 ArgoCD Application YAML을 생성.
> 아래는 `ENVIRONMENTS: dev,staging` 예시.
> 각 서비스 디렉토리에는 deployment.yaml, service.yaml 외에 해당 서비스의 configmap.yaml, secret.yaml 포함.
> 공용 리소스(공통 ConfigMap, Secret, ImagePull Secret, Ingress)는 common/ 디렉토리에 배치.

```
{MANIFEST_REPO}/
├── {SYSTEM_NAME}/
│   └── kustomize/
│       ├── base/
│       │   ├── common/
│       │   │   ├── configmap.yaml
│       │   │   ├── secret.yaml
│       │   │   ├── secret-imagepull.yaml
│       │   │   ├── ingress.yaml
│       │   │   └── kustomization.yaml
│       │   ├── {서비스1}/
│       │   │   ├── configmap.yaml
│       │   │   ├── deployment.yaml
│       │   │   ├── secret.yaml
│       │   │   └── service.yaml
│       │   ├── {서비스2}/
│       │   │   ├── configmap.yaml
│       │   │   ├── deployment.yaml
│       │   │   ├── secret.yaml
│       │   │   └── service.yaml
│       │   └── kustomization.yaml
│       └── overlays/
│           ├── dev/
│           │   └── kustomization.yaml
│           └── staging/
│               └── kustomization.yaml
├── {FRONTEND_SERVICE}/
│   └── kustomize/
│       ├── base/
│       │   ├── configmap.yaml
│       │   ├── deployment.yaml
│       │   ├── ingress.yaml
│       │   └── service.yaml
│       └── overlays/
│           ├── dev/
│           └── staging/
├── {AI_SERVICE}/
│   └── kustomize/
│       ├── base/
│       │   ├── configmap.yaml
│       │   ├── deployment.yaml
│       │   ├── secret.yaml
│       │   └── service.yaml
│       └── overlays/
│           ├── dev/
│           └── staging/
└── argocd/
    ├── {SYSTEM_NAME}-dev.yaml
    ├── {SYSTEM_NAME}-staging.yaml
    ├── {FRONTEND_SERVICE}-dev.yaml
    ├── {FRONTEND_SERVICE}-staging.yaml
    ├── {AI_SERVICE}-dev.yaml
    └── {AI_SERVICE}-staging.yaml
```

<!-- IF BACKEND_STACK == PYTHON -->
> **마이그레이션 Job (선택)**: DB 사용 서비스(`{서비스명}/alembic.ini` 보유)는 서비스 디렉토리에 `job-migrate.yaml` 추가.  
> 원본은 deploy 산출물 `deployment/k8s/{서비스명}/job-migrate-{서비스명}.yaml`이며,  
> 매니페스트 레포에서는 이 가이드의 일반명 규칙에 맞춰 `job-migrate.yaml`로 저장.  
> 동기화 주석은 아래 '마이그레이션 Job 동기화 순서' 참조. DB 미사용 서비스는 Job 없음.

```
│       │   ├── {서비스1}/
│       │   │   ├── configmap.yaml
│       │   │   ├── deployment.yaml
│       │   │   ├── job-migrate.yaml      ← DB 사용 서비스만
│       │   │   ├── secret.yaml
│       │   │   └── service.yaml
```
<!-- ENDIF -->

#### 리소스 파일 설명

| 리소스 파일 | 설명 | 위치 |
|------------|------|------|
| `configmap.yaml` | 서비스별 환경설정 (환경변수, 설정값 등) | 각 서비스 디렉토리, common/ |
| `secret.yaml` | 서비스별 민감정보 (DB 접속정보 등) | 각 서비스 디렉토리, common/ |
| `secret-imagepull.yaml` | 컨테이너 이미지 레지스트리 인증 정보 (네임스페이스 단위 적용) | common/ |
| `ingress.yaml` | 외부 트래픽 라우팅 규칙 | common/ (백엔드 공용), 프론트엔드 base/ (전용) |
| `deployment.yaml` | 서비스 배포 정의 (이미지, 리소스, 볼륨 등) | 각 서비스 디렉토리 |
| `service.yaml` | 서비스 네트워크 노출 (ClusterIP/NodePort 등) | 각 서비스 디렉토리 |

> **common/ 디렉토리 역할**: 전 서비스가 공유하는 공용 리소스를 관리.
> common/은 Kustomize base 디렉토리로서 `base/kustomization.yaml`에서 디렉토리 단위로 참조됨.
> 서비스 디렉토리는 `base/kustomization.yaml`에서 개별 파일을 직접 resources로 참조하므로,
> 서비스 디렉토리에는 별도 kustomization.yaml이 불필요함.

> **ImagePull Secret 범위**: `secret-imagepull.yaml`은 네임스페이스 단위로 적용됨.
> 백엔드 common/에서 1회 생성 시, 같은 네임스페이스의 프론트엔드/AI 서비스도 사용 가능.
> 프론트엔드/AI가 별도 네임스페이스를 사용하는 경우 각각 생성 필요.

> **파일 네이밍**: 가이드에서는 리소스 유형별 일반명(`configmap.yaml`, `secret.yaml`)을 사용.
> 실제 프로젝트에서는 `cm-{서비스명}.yaml`, `secret-{서비스명}.yaml` 등 접두사 사용 가능.
> 네이밍 규칙은 프로젝트 컨벤션에 따라 결정.

#### kustomization.yaml 예시

**`base/kustomization.yaml`** (백엔드 시스템):
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  # 공용 리소스 (디렉토리 단위 참조)
  - common/
  # 서비스별 리소스 (개별 파일 참조)
  - {서비스1}/configmap.yaml
  - {서비스1}/deployment.yaml
  - {서비스1}/secret.yaml
  - {서비스1}/service.yaml
  - {서비스2}/configmap.yaml
  - {서비스2}/deployment.yaml
  - {서비스2}/secret.yaml
  - {서비스2}/service.yaml
```

**`common/kustomization.yaml`**:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - configmap.yaml
  - secret.yaml
  - secret-imagepull.yaml
  - ingress.yaml
```

<!-- IF BACKEND_STACK == PYTHON -->
**`base/kustomization.yaml`** (PYTHON, DB 사용 서비스의 Job 추가):
```yaml
resources:
  - common/
  - {서비스1}/configmap.yaml
  - {서비스1}/deployment.yaml
  - {서비스1}/job-migrate.yaml    # DB 사용 서비스만
  - {서비스1}/secret.yaml
  - {서비스1}/service.yaml
  ...
```

#### 마이그레이션 Job 동기화 순서 (ArgoCD 주석)

CI는 `kubectl`을 사용하지 않으므로 "설정 → 마이그레이션 → 배포" 순서를 ArgoCD 동기화 주석으로 보장.  
주석은 매니페스트 레포 사본에만 추가하고 deploy의 `deployment/k8s/` 원본은 변경하지 않음.

| 리소스 | 주석 | 효과 |
|--------|------|------|
| ConfigMap·Secret (common/·서비스별, ImagePull Secret 포함) | `argocd.argoproj.io/sync-wave: "-2"` | 가장 먼저 적용 |
| Job (`job-migrate.yaml`) | `argocd.argoproj.io/hook: Sync`<br>`argocd.argoproj.io/sync-wave: "-1"`<br>`argocd.argoproj.io/hook-delete-policy: BeforeHookCreation` | 설정 적용 후 실행, 완료까지 대기, 동기화마다 재생성 |
| Deployment·Service·Ingress | 주석 없음 (기본 wave 0) | 마이그레이션 성공 후 적용 |

- Job의 `spec.ttlSecondsAfterFinished` 삭제 (deploy 원본에 있음).  
  ArgoCD가 훅 결과를 읽기 전에 Job이 삭제되면 동기화가 훅을 계속 대기함. 훅 정리는 `hook-delete-policy`로 처리
- 이미지는 Deployment와 같은 이미지명 유지  
  → CI의 `kustomize edit set image`가 Job 이미지도 함께 변경하므로 CI 수정 불필요
- 동기화마다 Job이 재실행되나, `alembic upgrade head`는 반영할 리비전이 없으면 변경 없이 종료

설계 근거:
- PreSync 훅 미사용: 첫 동기화 때 ConfigMap·Secret보다 먼저 실행되어 `envFrom` 대상이 없어 실패
- 일반 리소스(훅 아님)로 두지 않음: Job의 `spec.template`은 변경 불가이므로 CI가 image tag를 바꾸면  
  `field is immutable` 오류로 동기화 실패
- Sync 훅 + wave: 같은 Sync phase 안에서 훅과 일반 리소스가 wave 순서로 진행되며,  
  ArgoCD는 앞 wave가 Healthy(Job은 완료)가 된 뒤 다음 wave를 적용

예시) `{서비스1}/job-migrate.yaml`
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate-{서비스1}
  namespace: {NAMESPACE}
  annotations:
    argocd.argoproj.io/hook: Sync
    argocd.argoproj.io/sync-wave: "-1"
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 2
  # ttlSecondsAfterFinished 사용 금지 (훅 정리는 hook-delete-policy)
  template:
    spec:
      restartPolicy: Never
      imagePullSecrets:
        - name: {SYSTEM_NAME}                            # Deployment와 동일
      containers:
        - name: migrate
          image: {IMG_REG}/{IMG_ORG}/{서비스1}:latest    # Deployment와 같은 이미지명
          imagePullPolicy: Always
          command: ["python", "-m", "alembic", "upgrade", "head"]
          envFrom:                                       # Deployment와 동일
            - configMapRef:
                name: cm-common
            - configMapRef:
                name: cm-{서비스1}
            - secretRef:
                name: secret-common
            - secretRef:
                name: secret-{서비스1}
```

예시) ConfigMap·Secret 주석 (common/·서비스별 `configmap.yaml`, `secret.yaml`, `secret-imagepull.yaml` 공통)
```yaml
metadata:
  name: cm-{서비스1}
  annotations:
    argocd.argoproj.io/sync-wave: "-2"
```

#### 마이그레이션 Job 검증

매니페스트 레포 Push 전에 Kustomize 결과에서 Job 포함·주석·이미지 확인:
```bash
# Job 포함 및 주석 확인 (주석은 알파벳순 출력: hook, hook-delete-policy, sync-wave)
kubectl kustomize {SYSTEM_NAME}/kustomize/overlays/dev | grep -A6 "kind: Job"

# ConfigMap·Secret wave 확인
kubectl kustomize {SYSTEM_NAME}/kustomize/overlays/dev | grep -c 'sync-wave: "-2"'

# 이미지 변경 반영 확인: Deployment와 Job의 이미지 태그가 같아야 함
cd {SYSTEM_NAME}/kustomize/overlays/dev
kustomize edit set image {이미지명}={이미지명}:dev-verify
kubectl kustomize . | grep "image:"
git checkout -- kustomization.yaml    # 검증용 변경 원복
cd -
```

> `kustomize` CLI가 없으면 overlay `images:` 항목의 태그가 Deployment와 Job 모두에 적용되는지 `grep "image:"`로 확인.

#### 트러블슈팅 (마이그레이션 Job)

| 증상 | 원인 | 조치 |
|------|------|------|
| 동기화 `Failed`, Deployment 이미지 미갱신 | 마이그레이션 Job 실패로 Sync phase 중단 (스키마 미반영 상태의 새 버전 배포를 막는 의도된 동작) | `argocd app get {SYSTEM_NAME}-{env}`로 실패 리소스 확인, `kubectl logs job/migrate-{서비스명} -n {NAMESPACE}`로 원인 확인 후 수정·재동기화 |
| `field is immutable` (Job `spec.template`) | Job에 훅 주석 누락 → 일반 리소스로 갱신 시도 | `hook: Sync`, `hook-delete-policy: BeforeHookCreation` 추가. 기존 Job은 `kubectl delete job migrate-{서비스명} -n {NAMESPACE}` 후 재동기화 |
| Job Pod `CreateContainerConfigError` (ConfigMap·Secret 없음) | ConfigMap·Secret wave 주석 누락 또는 PreSync 훅 사용 | ConfigMap·Secret에 `sync-wave: "-2"`, Job은 `hook: Sync` 확인 |
| 동기화가 Job 단계에서 계속 대기 | Job의 `ttlSecondsAfterFinished`로 ArgoCD가 결과를 읽기 전에 Job 삭제 | `ttlSecondsAfterFinished` 삭제 후 재동기화 |

> `argocd` CLI가 없으면 아래 명령으로 확인.  
> `kubectl get application {SYSTEM_NAME}-{env} -n argocd -o jsonpath='{.status.operationState.message}'`  
> 실패한 Job은 다음 동기화에서 재생성(`BeforeHookCreation`)되기 전까지 남아 있어 로그 확인 가능.
<!-- ENDIF -->

### ArgoCD Application YAML 생성

서비스별 x 환경별 ArgoCD Application CRD YAML 파일을 자동 생성한다.

**생성 위치**: 매니페스트 레포지토리 루트의 `argocd/` 디렉토리
**생성 파일명**: `argocd/{service}-{env}.yaml`

#### Application YAML 템플릿

**백엔드 시스템용 (환경별 1개, 시스템 단위):**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: {SYSTEM_NAME}-{env}
  namespace: argocd
spec:
  project: default
  source:
    repoURL: {MANIFEST_REPO_URL}
    targetRevision: HEAD
    path: {SYSTEM_NAME}/kustomize/overlays/{env}
  destination:
    server: https://kubernetes.default.svc
    namespace: {NAMESPACE}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

**프론트엔드 서비스용:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: {FRONTEND_SERVICE}-{env}
  namespace: argocd
spec:
  project: default
  source:
    repoURL: {MANIFEST_REPO_URL}
    targetRevision: HEAD
    path: {FRONTEND_SERVICE}/kustomize/overlays/{env}
  destination:
    server: https://kubernetes.default.svc
    namespace: {NAMESPACE}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

**AI 서비스용:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: {AI_SERVICE}-{env}
  namespace: argocd
spec:
  project: default
  source:
    repoURL: {MANIFEST_REPO_URL}
    targetRevision: HEAD
    path: {AI_SERVICE}/kustomize/overlays/{env}
  destination:
    server: https://kubernetes.default.svc
    namespace: {NAMESPACE}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

#### 생성 규칙
- **백엔드**: Kustomize overlay가 모든 서비스를 포함하므로, **환경별 1개 Application**을 생성한다 (서비스별이 아닌 시스템 단위). Application 이름: `{SYSTEM_NAME}-{env}`
- **프론트엔드**: `{FRONTEND_SERVICE}` 환경별 1개 Application 생성. Application 이름: `{FRONTEND_SERVICE}-{env}`
- **AI**: `{AI_SERVICE}` 환경별 1개 Application 생성. Application 이름: `{AI_SERVICE}-{env}`
  - 설계 근거: AI 서비스는 프론트엔드와 동일하게 단일 서비스 단위로 독립 Kustomize 구조를 사용하므로, 시스템 단위가 아닌 서비스 단위 Application으로 관리
- 환경(env): `{ENVIRONMENTS}`에 지정된 환경만 생성 (기본값: `dev`)
- **총 생성 수**: (백엔드 1 + 프론트엔드 1 + AI 1) x {ENVIRONMENTS 개수}

> **설계 근거**: 백엔드 Kustomize overlay(`{SYSTEM_NAME}/kustomize/overlays/{env}`)는 `../../base`를 참조하여 모든 서비스를 포함합니다. 서비스별로 ArgoCD Application을 생성하면 동일한 리소스를 중복 관리하게 되므로, 시스템 단위로 1개 Application을 생성합니다.

### ArgoCD 매니페스트 레포지토리 인증 등록

Private 레포지토리인 경우, ArgoCD가 매니페스트 레포를 감시(poll)할 수 있도록 인증 정보를 등록해야 한다.

```bash
# 방법 1: argocd CLI 사용 (argocd CLI가 설치된 경우)
argocd repo add {MANIFEST_REPO_URL} \
  --username {Git사용자명} \
  --password {Git토큰} \
  --insecure-skip-server-verification

# 방법 2: kubectl로 Secret 직접 생성
kubectl create secret generic manifest-repo-cred -n argocd \
  --from-literal=type=git \
  --from-literal=url={MANIFEST_REPO_URL} \
  --from-literal=username={Git사용자명} \
  --from-literal=password={Git토큰}
kubectl label secret manifest-repo-cred -n argocd argocd.argoproj.io/secret-type=repository
```

등록 확인:
```bash
# argocd CLI
argocd repo list
# 또는 ArgoCD UI > Settings > Repositories에서 확인
```

> Public 레포지토리인 경우 이 단계를 건너뛸 수 있다.

### ArgoCD Application 등록

생성된 YAML을 K8s 클러스터에 적용하여 ArgoCD Application을 등록한다.

```bash
kubectl apply -f argocd/
```

> 이 `kubectl apply`는 ArgoCD Application CRD 등록용이며, 애플리케이션 배포용 kubectl apply가 아님.

등록 확인:
```bash
kubectl get applications -n argocd
```

### CI 파이프라인의 매니페스트 업데이트 스크립트 참조

CI 파이프라인(Jenkins/GitHub Actions)의 마지막 단계에서 매니페스트 레포지토리의 image tag를 업데이트하는 로직이 필요하다. 각 CI 도구별 가이드에 해당 스크립트가 포함되어 있다:

| CI 도구 | 백엔드 가이드 | 프론트엔드 가이드 | AI 가이드 | 참조 스테이지/잡 |
|---------|-------------|----------------|----------|-----------------|
| Jenkins | `deploy-jenkins-cicd-back.md` | `deploy-jenkins-cicd-front.md` | `deploy-jenkins-cicd-ai.md` | `Update Manifest Repository` stage |
| GitHub Actions | `deploy-actions-cicd-back.md` | `deploy-actions-cicd-front.md` | `deploy-actions-cicd-ai.md` | `update-manifest` job |

> CI 파이프라인 작성 시 위 가이드의 해당 스테이지/잡을 참조하여 manifest repo image tag 업데이트를 포함한다.

## 결과서 작성

작업 결과를 `deploy-argocd-prepare.md` 파일에 다음 항목을 포함하여 작성한다.

- 매니페스트 레포지토리 구성 완료 내역
- ArgoCD Application YAML 생성 목록
- ArgoCD Application 등록 결과
- ArgoCD가 감시할 레포지토리 및 경로 정보

## 품질 기준
- [ ] CI/CD 분리 원칙 준수 (CI: 빌드·푸시·manifest tag 업데이트, CD: ArgoCD 자동 배포)
- [ ] 매니페스트 레포지토리 구성 (Kustomize base/overlays 구조, 서비스별 ConfigMap/Secret 포함)
- [ ] 공용 리소스 구성 (common/ 디렉토리에 공통 ConfigMap, Secret, ImagePull Secret, Ingress 포함)
<!-- IF BACKEND_STACK == PYTHON -->
- [ ] DB 사용 서비스의 `job-migrate.yaml`을 base에 포함하고 `base/kustomization.yaml` resources에 등록
- [ ] ConfigMap·Secret wave `-2`, Job Sync 훅·wave `-1`·`BeforeHookCreation` 주석 추가
- [ ] Job `ttlSecondsAfterFinished` 삭제
- [ ] `kubectl kustomize` 결과에서 Job 주석과 Deployment와 같은 이미지 태그 확인
<!-- ENDIF -->
- [ ] ArgoCD Application YAML 서비스별 x `{ENVIRONMENTS}` 환경별 생성
- [ ] ArgoCD Application 등록 완료
- [ ] 시크릿 하드코딩 금지

## 주의사항
- 매니페스트 레포지토리는 애플리케이션 소스 코드와 별도의 Git 레포지토리로 관리한다
- ArgoCD Application의 `syncPolicy.automated`를 설정하여 자동 동기화를 활성화한다
- `kubectl apply -f argocd/`는 ArgoCD Application CRD 등록 전용이다. 애플리케이션 배포에 kubectl apply를 사용하지 않는다
- CI 파이프라인에서의 manifest repo 업데이트 스크립트는 각 CI 도구별 가이드를 참조한다
- Kustomize 파일 생성 시 `commonLabels`는 deprecated이므로 `labels`를 사용한다
