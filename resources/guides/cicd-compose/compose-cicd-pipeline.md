# Compose CI/CD 파이프라인 작성 가이드

> 본 가이드는 `skills/cicd-compose/SKILL.md`의 Phase 2~4에서 호출됨.  
> GitHub Actions workflow 1개로 빌드 검증(선택: 테스트) → VM 소스 반영 → compose 재배포 → 스모크 테스트를 수행하는  
> 절차를 정의.

## 목적

- `main` push 시 자동 배포, 빌드 검증(`TEST_MODE` == true이면 테스트 포함) 실패 시 배포 중단
- VM에서 이미지를 빌드 (레지스트리 미사용, deploy-compose 산출물 그대로 사용)
- 배포 커밋을 정확히 고정 (`github.sha`), VM 로컬 변경은 덮어쓰지 않고 실패로 드러냄
- 저장소 토큰은 job 임시 토큰만 사용, VM 디스크·git 설정·원격 명령줄에 남기지 않음

## 입력

| 항목 | 출처 |
|------|------|
| `[CICD정보]` (ROOT, BACKEND_STACK, TEST_MODE, GITHUB_REPO, 검증 대상) | SKILL.md Phase 0 |
| `deployment/compose/docker-compose.yml`, `nginx/default.conf` | deploy-compose 산출물 |
| JDK 버전 (JAVA) | `gradle/libs.versions.toml`의 `java`, `JavaLanguageVersion.of(N)`, `Dockerfile-backend` 이미지 |
| Python 버전 | AGENTS.md `### develop > 기술스택`, 없으면 서비스 `requires-python` 하한 |
| Node.js 버전 | AGENTS.md `### develop > 기술스택 > Node.js`, 없으면 `Dockerfile-frontend` 기반 이미지 버전 |

## 출력

| 산출물 | 파일 경로 |
|--------|----------|
| workflow | `.github/workflows/compose-cicd.yaml` |
| VM 배포 스크립트 | `deployment/compose/scripts/deploy.sh` |
| 결과서 | `docs/cicd-compose/compose-cicd-result.md` |

---

## Step 1. workflow 작성

### 1-1. 전체 골격

아래 골격을 그대로 사용하고, `# >>> ... <<<` 표시 줄을 1-2~1-6의 내용으로 교체  
(단계·트리거 경로는 들여쓰기 6칸, `services`는 4칸 유지). 감지되지 않은 유형(예: AI 서비스 없음)의 표시 줄은 삭제.

| `TEST_MODE` | `verify` job 구성 | 용도 |
|-------------|------------------|------|
| `false` (기본) | 빌드 검증 단계만 | 실습 기본값: 컴파일·빌드 오류만 배포 전에 차단 |
| `true` | 빌드 검증 단계 + 테스트 단계 | 테스트가 정비된 프로젝트: 테스트 실패 시 배포 차단 |

```yaml
name: compose-cicd

on:
  push:
    branches: [main]
    paths:
      # >>> 트리거 경로 (1-6) <<<
  workflow_dispatch:
    inputs:
      skip_checks:
        description: '빌드 검증·테스트 생략 (긴급 재배포)'
        type: boolean
        default: false

permissions:
  contents: read

concurrency:
  group: compose-deploy
  cancel-in-progress: false

jobs:
  verify:
    if: ${{ !(github.event_name == 'workflow_dispatch' && inputs.skip_checks) }}
    runs-on: ubuntu-latest
    timeout-minutes: 30
    # >>> 테스트용 백킹서비스 (1-5, TEST_MODE == true이고 필요할 때만) <<<
    steps:
      - uses: actions/checkout@v7

      # >>> 백엔드 단계 (1-2) <<<

      # >>> AI 서비스 단계 (1-3) <<<

      # >>> MCP 서버 단계 (MCP 서버 포함 시, mcp-server-deploy.md 9절) <<<

      # >>> 프론트엔드 단계 (1-4) <<<

  deploy:
    needs: verify
    if: ${{ always() && (needs.verify.result == 'success' || needs.verify.result == 'skipped') }}
    runs-on: ubuntu-latest
    timeout-minutes: 40
    environment: production
    steps:
      - uses: actions/checkout@v7

      - name: SSH 설정
        env:
          VM_SSH_KEY: ${{ secrets.VM_SSH_KEY }}
          VM_KNOWN_HOSTS: ${{ secrets.VM_KNOWN_HOSTS }}
        run: |
          install -m 700 -d ~/.ssh
          printf '%s\n' "$VM_SSH_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key
          printf '%s\n' "$VM_KNOWN_HOSTS" > ~/.ssh/known_hosts
          chmod 644 ~/.ssh/known_hosts

      - name: VM 소스 반영 + compose 재배포
        env:
          GIT_TOKEN: ${{ github.token }}
          VM_TARGET: ${{ vars.VM_USER }}@${{ vars.VM_HOST }}
          APP_DIR: ${{ vars.VM_APP_DIR }}
          BRANCH: ${{ github.ref_name }}
          SHA: ${{ github.sha }}
        run: |
          # 첫 줄 = 토큰(표준입력으로만 전달), 나머지 = VM에서 실행할 스크립트
          {
            printf '%s\n' "$GIT_TOKEN"
            cat <<'REMOTE'
          set -euo pipefail
          APP_DIR="$1"; BRANCH="$2"; SHA="$3"
          cd "$HOME/$APP_DIR"
          case "$(git remote get-url origin)" in
            https://github.com/*) ;;
            *) echo "origin이 https://github.com 주소가 아님"; exit 1 ;;
          esac
          AUTH=$(printf 'x-access-token:%s' "$GIT_TOKEN" | base64 | tr -d '\n')
          unset GIT_TOKEN
          GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.extraHeader \
            GIT_CONFIG_VALUE_0="Authorization: Basic $AUTH" git fetch --quiet origin "$BRANCH"
          unset AUTH
          git merge --ff-only "$SHA"
          test "$(git rev-parse HEAD)" = "$SHA" || { echo "VM HEAD가 배포 커밋과 다름"; exit 1; }
          bash deployment/compose/scripts/deploy.sh
          REMOTE
          } | ssh -i ~/.ssh/deploy_key -o IdentitiesOnly=yes -o BatchMode=yes -o ServerAliveInterval=30 \
                "$VM_TARGET" "read -r GIT_TOKEN && export GIT_TOKEN && bash -s -- '$APP_DIR' '$BRANCH' '$SHA'"

      - name: 스모크 테스트
        env:
          PUBLIC_URL: ${{ vars.PUBLIC_URL }}
        run: |
          code() { curl -s -o /dev/null -w '%{http_code}' --max-time 15 "$PUBLIC_URL$1" || true; }
          for _ in 1 2 3 4 5 6; do [ "$(code /)" = 200 ] && break; sleep 10; done
          fail=0
          for path in / /runtime-env.js; do
            c=$(code "$path"); echo "$path -> $c"; [ "$c" = 200 ] || fail=1
          done
          # 게이트웨이의 서비스 prefix: 응답 코드 200~499면 정상 (502·503·504 = 서비스 비정상)
          while read -r prefix; do
            c=$(code "$prefix"); echo "$prefix -> $c"
            { [ "$c" -ge 200 ] && [ "$c" -lt 500 ]; } || fail=1
          done < <(grep -oE 'location /[a-z0-9-]+/' deployment/compose/nginx/default.conf | awk '{print $2}' | sort -u)
          # MCP 서버 포함 시만: 토큰 없는 요청은 401이어야 함 (인증·라우팅 확인)
          if grep -q 'location = /mcp' deployment/compose/nginx/default.conf; then
            c=$(curl -s -o /dev/null -w '%{http_code}' --max-time 15 -X POST "$PUBLIC_URL/mcp" || true)
            echo "/mcp -> $c"; [ "$c" = 401 ] || fail=1
          fi
          exit $fail
```

- 원격 스크립트(heredoc)는 YAML 블록 들여쓰기가 제거된 뒤 실행되므로 `REMOTE` 종료 줄은 다른 줄과 같은 들여쓰기 유지
- 토큰 전달: 표준입력 첫 줄을 원격 셸의 `read`가 읽고, 나머지를 `bash -s`가 스크립트로 실행
- `GIT_CONFIG_*` 환경변수로 인증 헤더를 1회 주입 → `.git/config`·명령줄 인자에 토큰 미기록
- `environment: production`: GitHub 배포 이력 표시용 (없으면 첫 실행 시 자동 생성)

- 빌드 검증이 실패해도 VM은 영향 없음 (기존 컨테이너 유지), VM 빌드 실패도 `up --build`가 컨테이너 교체 전에 중단

### 1-2. 백엔드 단계

<!-- IF BACKEND_STACK == JAVA -->
빌드 검증 (항상):

```yaml
      - name: JDK 설정
        uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '{JDK_VERSION}'
          cache: gradle

      - name: 백엔드 빌드 검증 (Gradle)
        run: |
          chmod +x gradlew
          ./gradlew assemble --no-daemon
```

테스트 (`TEST_MODE` == true일 때만 위 단계 뒤에 추가):

```yaml
      - name: 백엔드 테스트 (Gradle)
        run: ./gradlew test --continue --no-daemon
```

- `assemble`: 테스트 없이 컴파일·JAR 생성까지만 수행
- `--continue`: 한 모듈이 실패해도 나머지 모듈 테스트까지 실행해 실패 목록을 한 번에 확인
<!-- ELIF BACKEND_STACK == PYTHON -->
빌드 검증 (항상):

```yaml
      - name: Python 설정
        uses: actions/setup-python@v7
        with:
          python-version: '{PYTHON_VERSION}'
          cache: pip
          cache-dependency-path: '*/pyproject.toml'

      - name: 백엔드 빌드 검증 (문법)
        run: |
          for service in {SERVICE_NAMES}; do
            python -m compileall -q "$service/app"
          done
```

테스트 (`TEST_MODE` == true일 때만 위 단계 뒤에 추가):

```yaml
      - name: 백엔드 테스트 (pytest)
        run: |
          for service in {SERVICE_NAMES}; do
            echo "== $service"
            python -m venv "$RUNNER_TEMP/venv-$service"
            "$RUNNER_TEMP/venv-$service/bin/pip" install -q -e "./${service}[dev]"
            (cd "$service" && "$RUNNER_TEMP/venv-$service/bin/python" -m pytest -q)
          done
```

- `{SERVICE_NAMES}`: 공백 구분 서비스 디렉토리 목록 (예: `user-svc order-svc`)
- 서비스마다 가상환경을 분리해 의존성 버전 충돌 방지, 테스트는 서비스 디렉토리에서 실행(`app` import 기준)
<!-- ENDIF -->

### 1-3. AI 서비스 단계 (스택 무관)

빌드 검증 (항상):

```yaml
      - name: AI 서비스 Python 설정
        uses: actions/setup-python@v7
        with:
          python-version: '{AI_PYTHON_VERSION}'

      - name: AI 서비스 빌드 검증 (문법)
        working-directory: {AI_DIR}
        run: python -m compileall -q -x '/(\.venv|tests)/' .
```

테스트 (`TEST_MODE` == true일 때만 위 단계 뒤에 추가):

```yaml
      - name: AI 서비스 테스트 (pytest)
        working-directory: {AI_DIR}
        env:
          POETRY_VIRTUALENVS_CREATE: 'false'
        run: |
          {AI_INSTALL}
          if [ -d tests ]; then python -m pytest -q; else echo "tests 디렉토리 없음 - 생략"; fi
```

- `{AI_INSTALL}`: AI 서비스 **Dockerfile과 같은 설치 방식** 선택 (compose의 AI 서비스 `build.dockerfile` 확인)  
  운영 이미지와 다른 방식으로 설치하면 의존성 차이로 테스트 결과가 달라짐

| AI Dockerfile 설치 방식 | `{AI_INSTALL}` |
|------------------------|----------------|
| `pip install -r requirements.txt` | `pip install -q -r requirements.txt pytest pytest-asyncio` |
| `poetry install` | `pip install -q poetry && poetry install --no-root` (dev 그룹 포함 설치) |
| `pip install .` (PEP 621 `[project]`) | `pip install -q -e ".[dev]"` |

### 1-4. 프론트엔드 단계 (스택 무관)

```yaml
      - name: Node.js 설정
        uses: actions/setup-node@v7
        with:
          node-version: '{NODE_VERSION}'
          cache: npm
          cache-dependency-path: {FRONTEND_DIR}/package-lock.json

      - name: 프론트엔드 빌드 검증
        working-directory: {FRONTEND_DIR}
        run: |
          npm ci
          npm run build
```

- `TEST_MODE` == true이고 `package.json`에 `test` 스크립트가 있으면 `npm test -- --run`(Vitest) 등 비대화식 실행을  
  `npm run build` 앞에 추가
- `package-lock.json`이 없으면 `cache`·`cache-dependency-path` 삭제, `npm ci` 대신 `npm install`

### 1-5. 테스트용 백킹서비스 (`TEST_MODE` == true이고 필요할 때만)

테스트가 `localhost`의 Redis·PostgreSQL 등에 접속하면 job `services`로 제공 (러너에서 직접 실행하는 job은 `ports` 매핑 필수).  
테스트 로그의 `Connection refused`(6379·5432 등)로 판단. 먼저 테스트 코드의 mock 누락 여부를 확인 (mock 대상이면 테스트 수정).

```yaml
    services:
      redis:
        image: redis:7-alpine
        ports: ['6379:6379']
        options: >-
          --health-cmd "redis-cli ping" --health-interval 5s --health-timeout 3s --health-retries 10
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U test" --health-interval 5s --health-timeout 3s --health-retries 10
```

- 필요한 서비스만 남김, 테스트 전용 계정·비밀번호만 사용 (운영 환경파일 값 사용 금지)
- Testcontainers 테스트는 GitHub 호스팅 러너의 Docker로 별도 설정 없이 실행됨
- 시드 데이터(예: 객체 스토리지 파일)가 필요한 통합 테스트는 workflow에서 맞추지 않고 사용자에게 보고  
  (테스트 코드 수정·제외는 사용자 확인 후)

### 1-6. 트리거 경로 (`paths`)

배포 결과에 영향을 주는 경로만 포함 목록으로 지정 (목록 밖 경로만 바뀐 push는 파이프라인 미실행).

<!-- IF BACKEND_STACK == JAVA -->
```yaml
      - '{BACKEND_PATH}/**'
      - 'build.gradle'
      - 'settings.gradle'
      - 'gradle/**'
      - 'gradlew'
```

- `{BACKEND_PATH}`: 서비스 디렉토리마다 1줄 + `settings.gradle`의 `include` 중 서비스가 아닌 공통 모듈(예: `common`)도 1줄씩
<!-- ELIF BACKEND_STACK == PYTHON -->
```yaml
      - '{BACKEND_PATH}/**'
```

- `{BACKEND_PATH}`: 서비스 디렉토리(`{SERVICE_NAMES}`)마다 1줄
<!-- ENDIF -->

공통 (스택 무관, 위 백엔드 줄 뒤에 추가):

```yaml
      - '{AI_DIR}/**'
      - 'mcp-server/**'        # MCP 서버 포함 시만
      - '{FRONTEND_DIR}/**'
      - 'deployment/**'
      - '.github/workflows/compose-cicd.yaml'
      - '{EXTRA_PATH}'
      - '!**/*.md'
```

- `{EXTRA_PATH}`: 위 목록 밖에서 빌드·기동이 참조하는 경로 (없으면 줄 삭제, 여러 개면 1줄씩). 아래 명령으로 확인

```bash
# compose 볼륨이 마운트하는 deployment/ 밖 파일 (예: ../../docker/postgres/init/... → 'docker/postgres/**')
grep -nE '^\s+- +\.\./\.\./' deployment/compose/docker-compose.yml
# 프론트엔드 빌드 스크립트가 참조하는 저장소 경로 (예: bash ../tools/... → 'tools/**')
grep -nE '\.\./' {FRONTEND_DIR}/package.json
# Dockerfile이 COPY하는 경로 중 위 목록 밖 경로
grep -nE '^COPY' deployment/container/Dockerfile-* {AI_DIR}/Dockerfile 2>/dev/null
```

- `'!**/*.md'`: 마지막 줄에 두어 포함 경로 안의 문서만 바뀐 push 제외 (`paths`는 뒤쪽 패턴이 우선)
- 감지되지 않은 유형(AI·프론트엔드 없음)의 줄은 삭제
- 목록 밖 경로를 고친 뒤 반영이 필요하면 `gh workflow run compose-cicd.yaml`로 수동 실행

---

## Step 2. VM 배포 스크립트 작성

`deployment/compose/scripts/deploy.sh` — CI와 VM 수동 재배포가 같은 스크립트 사용.

```bash
#!/usr/bin/env bash
# compose 스택 재배포 (CI·수동 공용). 사용: bash deployment/compose/scripts/deploy.sh
set -euo pipefail
cd "$(dirname "$0")/.."                       # deployment/compose
WAIT_TIMEOUT="${WAIT_TIMEOUT:-300}"

echo "== compose 설정 검증"
docker compose config -q

# >>> JAR 빌드 (JAVA만, 아래 BACKEND_STACK 블록) <<<

fail() {
  echo "!! 기동 실패 - 상태와 비정상 서비스 로그"
  docker compose ps -a
  docker compose ps -a --format '{{.Service}}|{{.Status}}' \
    | grep -E 'unhealthy|Restarting|starting|Exited \([1-9]' | cut -d'|' -f1 \
    | while read -r svc; do
        echo "---- $svc"
        docker compose logs --no-log-prefix --tail=100 "$svc"
      done
  exit 1
}

# 이미 unhealthy인 컨테이너는 이미지가 같으면 up이 재생성하지 않고 의존 서비스 기동을 막으므로 먼저 제거
# (컨테이너만 제거, 볼륨·데이터 유지 → 아래 up이 의존 순서대로 다시 생성)
mapfile -t BAD < <(docker compose ps --format '{{.Service}}|{{.Status}}' | grep 'unhealthy' | cut -d'|' -f1)
if [ "${#BAD[@]}" -gt 0 ]; then
  echo "== 비정상 컨테이너 제거 후 재생성: ${BAD[*]}"
  docker compose rm -s -f "${BAD[@]}"
fi

echo "== 이미지 빌드 + 재기동 (healthy 대기 최대 ${WAIT_TIMEOUT}초)"
docker compose up -d --build --remove-orphans --wait --wait-timeout "$WAIT_TIMEOUT" || fail

docker compose ps --format '{{.Service}} {{.Status}}'
# 테스트 데이터: 비어 있는 DB에만 적재 (재배포 때 기존 데이터 유지, test-data-setup.md 7)
if [ -f ../../test-data/load.py ]; then
  echo "== 테스트 데이터 적재 (비어 있는 DB만)"
  python3 ../../test-data/load.py --if-empty --compose-file docker-compose.yml \
    || { echo "!! 테스트 데이터 적재 실패"; exit 1; }
fi
echo "== 사용하지 않는 이미지 정리 (볼륨은 유지)"
docker image prune -f >/dev/null
echo "== 배포 완료: $(git rev-parse --short HEAD)"
```

<!-- IF BACKEND_STACK == JAVA -->
JAR 빌드 표시 줄을 아래로 교체.

```bash
echo "== JAR 빌드 (jar-builder 컨테이너)"
docker compose run --rm jar-builder
```
<!-- ELIF BACKEND_STACK == PYTHON -->
JAR 빌드 표시 줄 삭제 (마이그레이션은 compose의 `{서비스명}-migrate` 서비스가 `up` 시 자동 수행).
<!-- ENDIF -->

- `--wait`: healthcheck가 있는 서비스는 `healthy`, 1회성 서비스(PYTHON `-migrate`)는 `Exited (0)`,  
  나머지는 `running`까지 대기. `profiles` 서비스(`jar-builder`·`certbot`)는 대상 아님
- 비정상 서비스가 있으면 종료 코드 1 → workflow 실패로 표시
- 배포 전 이미 `unhealthy`인 서비스는 컨테이너만 제거(`rm -s -f`) 후 `up`이 재생성  
  (예: DB가 없을 때 기동돼 스키마 생성에 실패한 앱 컨테이너, 볼륨·데이터는 유지)
- `--remove-orphans`: compose 파일에서 삭제된 서비스의 컨테이너 정리
- 데이터 삭제 명령(`down -v`, `volume rm`) 사용 금지
- 줄바꿈: Windows에서 작성해도 VM에서 실행되도록 루트 `.gitattributes`에 `*.sh text eol=lf` 추가  
  (CRLF로 커밋되면 VM에서 `$'\r': command not found` 오류)

---

## Step 3. 로컬 검증

```bash
# 1) workflow 문법
actionlint .github/workflows/compose-cicd.yaml 2>/dev/null \
  || python -c "import yaml,sys; yaml.safe_load(open(sys.argv[1], encoding='utf-8')); print('yaml ok')" .github/workflows/compose-cicd.yaml
# 2) 배포 스크립트 문법
bash -n deployment/compose/scripts/deploy.sh && echo "deploy.sh ok"
# 3) 금지 항목
grep -niE "sonar|jenkins|argocd|kubectl|StrictHostKeyChecking=no" .github/workflows/compose-cicd.yaml || echo "금지 항목 없음"
```

- 빌드 검증 명령(`TEST_MODE` == true이면 테스트 포함)을 로컬에서 1회 실행해 통과 확인 (가능한 범위)
- 빌드·테스트가 실패하면 원인을 보고하고 사용자 확인 후 수정 (통과시키려고 테스트를 삭제·생략하지 않음)

---

## Step 4. 첫 실행 검증 (Phase 3)

```bash
git add .github/workflows/compose-cicd.yaml deployment/compose/scripts/deploy.sh .gitattributes
git commit -m "cicd-compose: GitHub Actions 파이프라인"
git push origin main
sleep 5
RUN_ID=$(gh run list --workflow compose-cicd.yaml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch "$RUN_ID" --exit-status
```

### 4-1. 실패 시 성공할 때까지 반복 (최대 10회)

실행이 실패하면 아래 순서를 반복. 첫 실행 포함 **최대 10회**, 10회째도 실패하면 중단하고 사용자에게 보고.

1. 원인 확인: `gh run view "$RUN_ID" --log-failed` (실패 job·step·마지막 오류 메시지)
2. 원인별 조치

| 원인 유형 | 조치 | 다음 실행 |
|----------|------|----------|
| 일시적 오류 (다운로드·네트워크·러너 타임아웃) | 수정 없음 | `gh run rerun "$RUN_ID" --failed` |
| workflow·`deploy.sh` 오류 | 가이드 템플릿과 대조해 수정 | 수정 커밋·push |
| 빌드 오류 (컴파일·의존성·프론트엔드 빌드) | 원인 코드·설정 수정 | 수정 커밋·push |
| 테스트 실패 (`TEST_MODE` == true) | 테스트 설정·mock 누락 등 원인 수정 (테스트 삭제·`@Disabled` 금지) | 수정 커밋·push |
| VM 기동 실패 (`deploy.sh` 로그) | 출력된 서비스 로그로 원인 수정, VM 상태 확인 | 수정 커밋·push 또는 `gh run rerun` |

3. 새 실행 ID로 `gh run watch "$RUN_ID" --exit-status` 재감시, 시도 횟수를 AGENTS.md `### cicd-compose > 실행 시도`에 기록

- 시도마다 원인·조치를 한 줄로 기록해 결과서에 포함 (같은 원인이 반복되면 다른 접근으로 전환)
- **즉시 중단·사용자 확인** (횟수와 무관): Secrets·방화벽 등 사용자 권한이 필요한 조치, 운영 코드의 기능 변경,  
  데이터 삭제(`down -v`, 볼륨 삭제)가 필요한 경우, VM에 다른 사용자의 작업 흔적이 있는 경우
- 커밋 메시지: `"cicd-compose: 파이프라인 수정 ({원인 요약}, 시도 {N}/10)"`

### 4-2. 성공 후 확인

```bash
ssh {VM.HOST} 'cd ~/workspace/{ROOT} && git rev-parse HEAD && grep -c x-access-token .git/config || true'
curl -I {PUBLIC_URL}/
```

- VM HEAD가 push 커밋과 같고, `.git/config`의 `x-access-token` 개수가 0이면 정상

---

## Step 5. 결과서 작성 (Phase 4)

`docs/cicd-compose/compose-cicd-result.md`

```markdown
# Compose CI/CD 결과서

## 구성
| 항목 | 값 |
|------|-----|
| workflow | `.github/workflows/compose-cicd.yaml` |
| 트리거 | push to main (`paths` 포함 경로 변경 시), 수동 실행(skip_checks) |
| 배포 대상 | {VM.HOST} ({VM.IP}) `~/workspace/{ROOT}` |
| 서비스 주소 | {PUBLIC_URL} |
| BACKEND_STACK | {JAVA|PYTHON} |
| TEST_MODE | {false|true} |

## 파이프라인 단계
verify(빌드 검증{, 테스트}) → deploy(SSH → git fetch·ff-only → deploy.sh) → 스모크 테스트

## 첫 실행 결과
| 항목 | 값 |
|------|-----|
| 실행 URL | {run URL} |
| 결과·소요 시간 | {success, N분} |
| 배포 커밋 | {sha} |

## 등록한 Secrets·Variables (값 제외)
- Secrets: VM_SSH_KEY, VM_KNOWN_HOSTS
- Variables: VM_HOST, VM_USER, VM_APP_DIR, PUBLIC_URL

## 운영
| 작업 | 방법 |
|------|------|
| 수동 재배포 | `gh workflow run compose-cicd.yaml` (검증 생략: `-f skip_checks=true`) |
| 롤백 | `git revert {커밋}` → push (파이프라인이 이전 상태로 재배포) |
| 환경파일 변경 | 로컬 `deployment/compose/env/` 수정 → scp → VM에서 `bash deployment/compose/scripts/deploy.sh` |
| 배포 키 교체 | 새 키 생성 → VM 등록 → `VM_SSH_KEY` 재등록 → 이전 공개키를 `authorized_keys`에서 삭제 |
```

---

## 품질 기준

- [ ] workflow에 SonarQube·Jenkins·ArgoCD·kubectl 없음, 시크릿 하드코딩 없음
- [ ] `permissions: contents: read`, `concurrency` 지정
- [ ] `paths`에 백엔드·AI·프론트엔드·`deployment/`·workflow 파일·`{EXTRA_PATH}` 포함, 마지막 줄 `'!**/*.md'`
- [ ] 빌드 검증(TEST_MODE == true이면 테스트) 실패 시 deploy job 미실행 (`skip_checks` 수동 실행만 예외)
- [ ] VM 소스 반영이 `merge --ff-only` + HEAD = `github.sha` 확인
- [ ] 토큰이 표준입력으로만 전달되고 VM `.git/config`에 미기록
- [ ] `deploy.sh`가 `--wait` 실패 시 로그 출력 후 종료 코드 1
- [ ] `test-data/load.py`가 있으면 `deploy.sh`가 기동 후 `--if-empty`로 적재 (재배포 시 "건너뜀")
- [ ] `.gitattributes`에 `*.sh text eol=lf` 존재
- [ ] 스모크 테스트가 `/`·`/runtime-env.js`·서비스 prefix 확인

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| SSH 단계 `Connection timed out` | VM 22 포트가 러너에 막힘 | `compose-cicd-setup.md` Step 2-1 |
| `Host key verification failed` | `VM_KNOWN_HOSTS` 불일치 (VM 재생성 등) | setup 가이드 3-1 재등록 |
| `Permission denied (publickey)` | 배포 키 미등록·사용자명 오류 | setup 가이드 1-2, `VM_USER` 확인 |
| `origin이 https://github.com 주소가 아님` | VM 저장소를 SSH 주소로 clone | VM에서 `git remote set-url origin https://github.com/{org}/{repo}.git` |
| `Not possible to fast-forward` | VM 저장소에 직접 커밋·수정 존재 | VM 변경을 확인해 로컬 저장소로 옮긴 뒤 VM에서 정리 (사용자 확인) |
| `application not healthy after 300s` | 서비스 기동 실패·느린 기동 | 출력된 로그 확인, 느린 경우 `WAIT_TIMEOUT` 상향 |
| `$'\r': command not found` | `deploy.sh`가 CRLF로 커밋됨 | `.gitattributes`에 `*.sh text eol=lf` 추가 후 `git add --renormalize .` 커밋 |
| `dependency failed to start ... is unhealthy` | 배포 전부터 unhealthy (이미지 동일) | `deploy.sh` 자동 재생성 (수동: `rm -s -f {서비스}` 후 `up -d`) |
| push 후 파이프라인 미실행 | 변경 경로가 `paths` 포함 목록 밖 | 1-6 규칙으로 경로 추가, 당장은 `gh workflow run` |
| `no space left on device` | 빌드 캐시·이미지 누적 | VM에서 `docker builder prune -f`, 디스크 증설 |
| 테스트 `Connection refused` (6379·5432 등) | mock 누락 또는 localhost 백킹서비스 필요 | mock 확인 후 1-5 `services` 추가 |
| `The Poetry configuration is invalid` | `pyproject.toml`이 Poetry 2 형식 위반 | 1-3 표에서 Dockerfile 설치 방식으로 재선택 |
| Gradle·pip 다운로드 실패 | 일시적 네트워크 오류 | 재실행 (`gh run rerun {RUN_ID}`) |
| 스모크 테스트 502 | 게이트웨이가 이전 컨테이너 주소 보유 | `depends_on.restart: true` 확인, VM에서 `docker compose restart gateway` |
