# AI 서비스 GitHub Actions 파이프라인 작성 가이드

## 목적
GitHub Actions 기반 AI 서비스 CI 파이프라인을 구축. CI/CD 분리 구조로, CI는 빌드·푸시·매니페스트 레포지토리 image tag 업데이트까지 수행하고,  
CD는 ArgoCD가 매니페스트 레포지토리 변경을 감지하여 자동 배포. AWS EKS(ECR), Azure AKS(ACR), GCP GKE(Artifact Registry) 전 클라우드를 지원.  

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 컨테이너 레지스트리 | `(런타임 결정)` | 이미지 푸시 대상 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| CI/CD 파이프라인 결과서 | `deployment/cicd/deploy-actions-cicd-ai-result.md` |
| GitHub Actions 워크플로우 | `.github/workflows/ai-cicd.yaml` |

## 방법론

- 사전 준비사항 확인
  프롬프트의 '[실행정보]'섹션에서 아래정보를 확인
  - {AI_SERVICE}: AI 서비스명 (pyproject.toml의 [project] name → [tool.poetry] name → AI 서비스 디렉토리명)
  - {CLOUD}: 클라우드 서비스 (AWS/Azure/GCP)
  - {IMG_REG}: 컨테이너 이미지 레지스트리 주소
  - {MANIFEST_REPO_URL}: 매니페스트 레포지토리 URL
  - {MANIFEST_SECRET_GIT_USERNAME}: 매니페스트 레포지토리 접근용 GitHub Secret (Username)
  - {MANIFEST_SECRET_GIT_PASSWORD}: 매니페스트 레포지토리 접근용 GitHub Secret (Password/Token)

  클라우드별 추가 변수:
  - AWS: {ECR_ACCOUNT}, {ECR_REGION}, {EKS_CLUSTER}
  - Azure: {ACR_NAME}, {RESOURCE_GROUP}, {AKS_CLUSTER}
  - GCP: {GCR_REGION}, {GCR_PROJECT}, {GCR_REPO}, {GKE_CLUSTER}, {GKE_ZONE}

- 서비스명 확인
  AI 서비스 디렉토리의 `pyproject.toml`에서 확인 (deploy `build-image-ai.md`와 동일 규칙).  
  Poetry 2(`poetry init`)는 PEP 621 `[project]` 테이블을, Poetry 1은 `[tool.poetry]` 테이블을 생성하므로 둘 다 확인.
  - {AI_SERVICE}: `[project] name` → `[tool.poetry] name` → (둘 다 없거나 `pyproject.toml`이 없으면) AI 서비스 디렉토리명
  - {ai-서비스-디렉토리}: 프로젝트 루트 기준 AI 서비스 디렉토리 경로.  
    `paths` 트리거·테스트 `working-directory`·SonarQube `projectBaseDir`·이미지 빌드 인자 `PROJECT_FOLDER`에 공통 사용

  예시)
  ```toml
  # Poetry 2 (PEP 621)
  [project]
  name = "phonebill-ai"
  version = "0.1.0"

  # Poetry 1
  [tool.poetry]
  name = "phonebill-ai"
  version = "0.1.0"
  ```

- Python 버전 확인
  {PYTHON_VERSION}(major.minor, 예: `3.12`)은 deploy `build-image-ai.md`와 같은 순서로 결정.

  1. `AGENTS.md`의 `### develop > 기술스택 > Python` 버전
  2. AI 서비스 `pyproject.toml`의 Python 버전 하한  
     - `[project] requires-python` (예: `">=3.12,<4.0"` → `3.12`)  
     - `[tool.poetry.dependencies] python` (예: `"^3.13"` → `3.13`)
  3. 위 값이 모두 없으면 기본값 `3.12`

- 의존성 설치 방식 확인
  AI 서비스 디렉토리의 파일로 CI 설치 방식 결정 (deploy `build-image-ai.md`의 poetry·pip 분기와 동일 기준).

  | 조건 | 의존성 도구 | CI 설치 명령 (dev 의존성 포함) |
  |------|-----------|------------------------------|
  | poetry 프로젝트 (`poetry.lock`·`[tool.poetry`·`poetry-core` 중 하나 존재) | poetry | `poetry install --no-root` |
  | `pyproject.toml` (poetry 미사용) | pip | `pip install -e ".[dev]"` |
  | `requirements.txt`만 존재 | pip | `pip install -r requirements.txt` |

  - 이미지 빌드(`Dockerfile-ai`)는 운영 의존성만 설치(`--only main`)하지만,  
    CI 테스트는 pytest 등 dev 의존성이 필요하므로 `--only main` 미사용
  - `POETRY_VIRTUALENVS_CREATE=false`로 러너 Python에 직접 설치 (`Dockerfile-ai`와 동일)
  - `--no-root`: 프로젝트 패키지 자체는 미설치. `python -m pytest`가 작업 디렉토리 기준으로 `app` 패키지를 import
  - `pytest-cov`는 dev 의존성에 없을 수 있으므로 의존성 설치 후 `pip install pytest-cov`로 별도 설치
  - `poetry build`(wheel 생성)·빌드 아티팩트 업로드는 이미지 빌드에 쓰이지 않으므로 미수행

- 이미지명 확인
  `deployment/k8s/{AI_SERVICE}/` Deployment YAML에서 컨테이너 이미지명 추출.
  - Deployment YAML의 `image:` 필드에서 태그(`:latest` 등)를 제거하여 `{IMG_NAME}` 확보
  - CI 파이프라인에서 `{IMG_NAME}` 뒤에 새 태그(`${environment}-${imageTag}`)를 붙여 빌드·푸시
  - 매니페스트 레포지토리도 동일한 새 태그로 업데이트

  예시) `deployment/k8s/phonebill-ai/` Deployment YAML:
  ```yaml
  image: docker.io/phonebill/phonebill-ai:latest
  ```
  → {IMG_NAME} = `docker.io/phonebill/phonebill-ai` (`:latest` 태그 제거)
  → 빌드 태그: `docker.io/phonebill/phonebill-ai:dev-20260305143022`

- GitHub Actions 워크플로우 작성
  `.github/workflows/ai-cicd.yaml` 파일 생성 방법을 안내.

  > **⚠️ 주의**: 아래 YAML 코드 블록은 마크다운 리스트 내에 있어 2칸 들여쓰기가 포함되어 있습니다. 파일로 생성할 때 **앞의 2칸 들여쓰기를 제거**하세요. `name:`이 컬럼 0에서 시작해야 합니다.

  주요 구성 요소:
  - **Build & Test**: 의존성 설치(poetry 또는 pip, 실패 시 중단) 및 단위 테스트(pytest), 커버리지 리포트(`coverage.xml`) 생성
  - **SonarQube Analysis**: AI 서비스 코드 품질 분석 및 Quality Gate
  - **Container Build & Push**: 환경별 이미지 태그로 빌드 및 푸시
  - **Update Manifest Repository**: 매니페스트 레포지토리 image tag 업데이트 (ArgoCD GitOps)

  ```yaml
  name: AI Service CI/CD

  on:
    push:
      branches: [ main, develop ]
      paths:
        - '{ai-서비스-디렉토리}/**'
        - 'deployment/container/Dockerfile-ai'
        - '.github/workflows/ai-cicd.yaml'
        - '!**/*.md'
    pull_request:
      branches: [ main ]
    workflow_dispatch:
      inputs:
        ENVIRONMENT:
          description: 'Target environment'
          required: true
          default: 'dev'
          type: choice
          options:
            - dev
            - staging
            - prod
        SKIP_SONARQUBE:
          description: 'Skip SonarQube Analysis'
          required: false
          default: 'true'
          type: choice
          options:
            - 'true'
            - 'false'

  env:
    # ⚠️ 필수 치환: 'Azure' 기본값을 [실행정보]의 CLOUD 값으로 치환하세요.
    # Repository Variables에 CLOUD를 반드시 설정해야 합니다. 미설정 시 Azure로 동작합니다.
    CLOUD: ${{ vars.CLOUD || 'Azure' }}
    REGISTRY: ${{ vars.REGISTRY }}

  jobs:
    build:
      name: Build and Test
      runs-on: ubuntu-latest
      outputs:
        image_tag: ${{ steps.set_outputs.outputs.image_tag }}
        environment: ${{ steps.set_outputs.outputs.environment }}

      steps:
        - name: Check out code
          uses: actions/checkout@v4

        - name: Set up Python {PYTHON_VERSION}
          uses: actions/setup-python@v5
          with:
            python-version: '{PYTHON_VERSION}'
            cache: 'pip'

        - name: Determine environment
          id: determine_env
          run: |
            ENVIRONMENT="${{ github.event.inputs.ENVIRONMENT || vars.ENVIRONMENT || 'dev' }}"
            echo "environment=$ENVIRONMENT" >> $GITHUB_OUTPUT

        - name: Install dependencies
          working-directory: '{ai-서비스-디렉토리}'
          env:
            POETRY_VIRTUALENVS_CREATE: 'false'
          run: |
            # poetry 프로젝트 → poetry, pyproject.toml(poetry 미사용) → pip extras, 그 외 → requirements.txt
            if [ -f pyproject.toml ] &&
               { [ -f poetry.lock ] || grep -qF -e '[tool.poetry' -e 'poetry-core' pyproject.toml; }; then
              pip install poetry
              poetry install --no-root
            elif [ -f pyproject.toml ]; then
              pip install -e ".[dev]"
            else
              pip install -r requirements.txt
            fi
            pip install pytest-cov

        - name: Test with coverage
          working-directory: '{ai-서비스-디렉토리}'
          run: |
            # 테스트 실패 시 경고 후 계속 (SonarQube 단계와 동일 정책), coverage.xml은 실패 시에도 생성
            python -m pytest --cov=app --cov-report=xml \
              || echo "::warning::Tests failed, but continuing pipeline..."

        - name: Add SonarQube host entry
          run: echo "${{ secrets.SONAR_HOST_IP }} mysonar.io" | sudo tee -a /etc/hosts

        - name: SonarQube Analysis & Quality Gate
          continue-on-error: true
          env:
            GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
            SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
            SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
          run: |
            # Check if SonarQube should be skipped
            SKIP_SONARQUBE="${{ github.event.inputs.SKIP_SONARQUBE || 'false' }}"

            if [[ "$SKIP_SONARQUBE" == "true" ]]; then
              echo "⏭️ Skipping SonarQube Analysis (SKIP_SONARQUBE=$SKIP_SONARQUBE)"
              exit 0
            fi

            npm install -g sonarqube-scanner
            sonar-scanner \
              -Dsonar.projectKey={AI_SERVICE}-${{ steps.determine_env.outputs.environment }} \
              -Dsonar.projectName={AI_SERVICE}-${{ steps.determine_env.outputs.environment }} \
              -Dsonar.projectBaseDir={ai-서비스-디렉토리} \
              -Dsonar.sources=app \
              -Dsonar.tests=tests \
              -Dsonar.test.inclusions=**/test_*.py,**/*_test.py \
              -Dsonar.exclusions=**/__pycache__/**,**/venv/**,**/.venv/**,**/dist/** \
              -Dsonar.scm.disabled=true \
              -Dsonar.sourceEncoding=UTF-8 \
              -Dsonar.python.coverage.reportPaths=coverage.xml \
              -Dsonar.language=python \
              -Dsonar.host.url=$SONAR_HOST_URL \
              -Dsonar.token=$SONAR_TOKEN

        - name: Set outputs
          id: set_outputs
          run: |
            # Generate timestamp for image tag
            IMAGE_TAG=$(date +%Y%m%d%H%M%S)
            echo "image_tag=$IMAGE_TAG" >> $GITHUB_OUTPUT
            echo "environment=${{ steps.determine_env.outputs.environment }}" >> $GITHUB_OUTPUT

    release:
      name: Build and Push Docker Image
      needs: build
      runs-on: ubuntu-latest

      steps:
        - name: Check out code
          uses: actions/checkout@v4

        - name: Set environment variables from build job
          run: |
            echo "REGISTRY=${{ vars.REGISTRY }}" >> $GITHUB_ENV
            echo "ENVIRONMENT=${{ needs.build.outputs.environment }}" >> $GITHUB_ENV
            echo "IMAGE_TAG=${{ needs.build.outputs.image_tag }}" >> $GITHUB_ENV

        - name: Set up Docker Buildx
          uses: docker/setup-buildx-action@v3

        - name: Login to Docker Hub (prevent rate limit)
          uses: docker/login-action@v3
          with:
            username: ${{ secrets.DOCKERHUB_USERNAME }}
            password: ${{ secrets.DOCKERHUB_PASSWORD }}

        # Cloud-conditional registry login
        # === AWS ECR ===
        # (CLOUD == AWS일 때 사용)
        - name: Configure AWS credentials
          if: ${{ contains(env.REGISTRY, 'amazonaws.com') }}
          uses: aws-actions/configure-aws-credentials@v4
          with:
            aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
            aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
            aws-region: ${{ vars.ECR_REGION }}

        - name: Login to Amazon ECR
          if: ${{ contains(env.REGISTRY, 'amazonaws.com') }}
          run: |
            aws ecr get-login-password --region ${{ vars.ECR_REGION }} | docker login --username AWS --password-stdin ${{ env.REGISTRY }}

        # === Azure ACR ===
        # (CLOUD == Azure일 때 사용)
        - name: Login to Azure Container Registry
          if: ${{ contains(env.REGISTRY, 'azurecr.io') }}
          uses: docker/login-action@v3
          with:
            registry: ${{ env.REGISTRY }}
            username: ${{ secrets.ACR_USERNAME }}
            password: ${{ secrets.ACR_PASSWORD }}

        # === GCP Artifact Registry ===
        # (CLOUD == GCP일 때 사용)
        - name: Authenticate to Google Cloud
          if: ${{ contains(env.REGISTRY, 'pkg.dev') }}
          uses: google-github-actions/auth@v2
          with:
            credentials_json: ${{ secrets.GCP_SA_KEY }}

        - name: Login to Google Artifact Registry
          if: ${{ contains(env.REGISTRY, 'pkg.dev') }}
          run: |
            gcloud auth configure-docker ${{ vars.GCR_REGION }}-docker.pkg.dev

        - name: Build and push Docker image
          run: |
            docker build \
              --platform linux/amd64 \
              -f deployment/container/Dockerfile-ai \
              --build-arg PROJECT_FOLDER="{ai-서비스-디렉토리}" \
              -t {IMG_NAME}:${{ needs.build.outputs.environment }}-${{ needs.build.outputs.image_tag }} .

            docker push {IMG_NAME}:${{ needs.build.outputs.environment }}-${{ needs.build.outputs.image_tag }}

    update-manifest:
      name: Update AI Service Manifest Repository
      needs: [build, release]
      runs-on: ubuntu-latest

      steps:
      - name: Set image tag environment variable
        run: |
          echo "IMAGE_TAG=${{ needs.build.outputs.image_tag }}" >> $GITHUB_ENV
          echo "ENVIRONMENT=${{ needs.build.outputs.environment }}" >> $GITHUB_ENV

      - name: Update AI Service Manifest Repository
        # ⚠️ 필수 치환 안내:
        #   아래 secrets.GIT_USERNAME, secrets.GIT_PASSWORD는 기본 Secret 이름입니다.
        #   [실행정보]의 MANIFEST_SECRET_GIT_USERNAME / MANIFEST_SECRET_GIT_PASSWORD 값이
        #   다른 이름이면 해당 이름으로 치환하세요.
        #   예) MANIFEST_SECRET_GIT_USERNAME=MY_GIT_USER이면
        #       ${{ secrets.GIT_USERNAME }} → ${{ secrets.MY_GIT_USER }}로 변경
        run: |
          # x-access-token 방식으로 PAT 인증 (특수문자 이슈 방지)
          MANIFEST_REPO_PATH=$(echo "{MANIFEST_REPO_URL}" | sed 's|https://github.com/||')
          git clone https://x-access-token:${{ secrets.GIT_PASSWORD }}@github.com/${MANIFEST_REPO_PATH} manifest-repo
          cd manifest-repo

          curl -sL "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv5.6.0/kustomize_v5.6.0_linux_amd64.tar.gz" | tar xz
          sudo mv kustomize /usr/local/bin/

          cd {AI_SERVICE}/kustomize/overlays/${{ env.ENVIRONMENT }}
          kustomize edit set image {IMG_NAME}={IMG_NAME}:${{ env.ENVIRONMENT }}-${{ env.IMAGE_TAG }}

          cd ../../../..
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Update {AI_SERVICE} ${{ env.ENVIRONMENT }} image to ${{ env.ENVIRONMENT }}-${{ env.IMAGE_TAG }}"
          git push origin main

          echo "매니페스트 업데이트 완료. ArgoCD가 자동으로 배포합니다."

  ```

### 결과서 작성
`deployment/cicd/deploy-actions-cicd-ai-result.md` 파일 생성.
아래 템플릿에 실제 치환값을 채워 작성.

```markdown
# {AI_SERVICE} AI 서비스 GitHub Actions CI 파이프라인 결과서

## 실행 환경 정보
| 항목 | 값 |
|------|-----|
| CLOUD | {값} |
| IMG_REG | {값} |
| IMG_NAME | {값} |
| MANIFEST_REPO_URL | {값} |
| MANIFEST_SECRET_GIT_USERNAME | {값} |
| MANIFEST_SECRET_GIT_PASSWORD | {값} |

## 클라우드별 추가 정보
(해당 클라우드 섹션만 기재)

**AWS:**
| 항목 | 값 |
|------|-----|
| ECR_ACCOUNT | {값} |
| ECR_REGION | {값} |

**Azure:**
| 항목 | 값 |
|------|-----|
| ACR_NAME | {값} |
| RESOURCE_GROUP | {값} |

**GCP:**
| 항목 | 값 |
|------|-----|
| GCR_REGION | {값} |
| GCR_PROJECT | {값} |
| GCR_REPO | {값} |

## 서비스 정보
| 항목 | 값 |
|------|-----|
| AI_SERVICE | {값} |
| AI 서비스 디렉토리 | {값} |
| PYTHON_VERSION | {값} |
| 의존성 도구 | {poetry 또는 pip} |

## 생성 파일
| 파일 | 설명 |
|------|------|
| `.github/workflows/ai-cicd.yaml` | GitHub Actions 워크플로우 |

## 파이프라인 구성
Build and Test → SonarQube Analysis → Build and Push Docker Image → Update AI Service Manifest Repository

## 변수 치환 내역
| 플레이스홀더 | 치환값 |
|-------------|--------|
| {AI_SERVICE} | {값} |
| {PYTHON_VERSION} | {값} |
| {ai-서비스-디렉토리} | {값} |
| {IMG_REG} | {값} |
| {IMG_NAME} | {값} |
| {MANIFEST_REPO_URL} | {값} |
| {MANIFEST_SECRET_GIT_USERNAME} | {값} |
| {MANIFEST_SECRET_GIT_PASSWORD} | {값} |
```

## 출력 형식

- 결과서: `deployment/cicd/deploy-actions-cicd-ai-result.md`
- GitHub Actions 워크플로우: `.github/workflows/ai-cicd.yaml`

## 품질 기준

- [ ] CI/CD 분리 원칙 준수 (CI: 빌드·푸시·매니페스트 tag 업데이트, CD: ArgoCD 자동 배포)
- [ ] 시크릿 하드코딩 금지
- [ ] 매니페스트 레포지토리 업데이트 정상 동작 확인

## 주의사항

GitHub Actions CI 파이프라인 구축 작업을 누락 없이 진행하기 위한 체크리스트.

### 사전 준비 체크리스트
- [ ] 서비스명 확인 완료 (`[project] name` → `[tool.poetry] name` → 디렉토리명)
- [ ] Python 버전·의존성 설치 방식(poetry/pip) 확인 완료
- [ ] 실행정보 섹션에서 CLOUD, IMG_REG 확인 완료
- [ ] K8s Deployment YAML에서 이미지명(IMG_NAME) 확인 완료
- [ ] MANIFEST_REPO_URL, MANIFEST_SECRET_GIT_USERNAME, MANIFEST_SECRET_GIT_PASSWORD 확인 완료

### GitHub Actions 설정 및 스크립트 체크리스트
- [ ] GitHub Actions 워크플로우 파일 `.github/workflows/ai-cicd.yaml` 생성 완료
- [ ] 워크플로우 주요 내용 확인
  - Build, SonarQube, Docker Build & Push, Update AI Service Manifest Repository 단계 포함
  - Python 버전 확인: `python-version: '{PYTHON_VERSION}'`
  - Build & Test: `working-directory`가 AI 서비스 디렉토리, 설치 방식별 명령 실행, `pytest --cov=app --cov-report=xml`로 `coverage.xml` 생성
  - 설치 실패 시 워크플로우 중단, 테스트 실패 시 경고 후 계속 (`pytest || true` 미사용)
  - SonarQube: `projectBaseDir`=AI 서비스 디렉토리, `sonar.sources=app`, 커버리지 경로 `coverage.xml`
  - 이미지 빌드 인자가 `Dockerfile-ai` ARG와 일치: `PROJECT_FOLDER`만 사용 (`EXPORT_PORT` 미사용)
  - 변수 참조 문법 확인: `${{ needs.build.outputs.* }}` 사용
  - 서비스명이 실제 프로젝트 서비스명으로 치환되었는지 확인
  - **github.event.inputs.SKIP_SONARQUBE 기반 조건부 실행 확인**
  - **클라우드별 조건부 registry login 확인**: CLOUD 변수 기반 (AWS/Azure/GCP)
  - **플레이스홀더 사용 확인**: {IMG_REG}, {IMG_NAME}, {AI_SERVICE} 등
- [ ] 매니페스트 레포지토리 업데이트 job (update-manifest) 정상 동작 확인
- [ ] ArgoCD가 매니페스트 레포지토리 변경을 감지하여 자동 배포되는지 확인

### 참고 사항
- `pytest --cov` 옵션은 `pytest-cov` 패키지 필요. dev 의존성에 없을 수 있으므로 Install 단계에서 별도 설치.  
  미설치 시 `unrecognized arguments` 에러 발생
- `ModuleNotFoundError: No module named 'app'`: `working-directory`를 AI 서비스 디렉토리로 지정하고  
  `python -m pytest`로 실행 (`--no-root` 설치라 `app`은 작업 디렉토리 기준으로 import됨)
- `poetry install --no-dev` 옵션 오류: Poetry 2에서 삭제된 옵션. CI는 dev 의존성이 필요하므로 `poetry install --no-root` 사용
- 포트는 빌드 인자가 아닌 런타임 환경변수 `APP_PORT`(기본 `8000`)로 결정. `--build-arg EXPORT_PORT` 미사용
