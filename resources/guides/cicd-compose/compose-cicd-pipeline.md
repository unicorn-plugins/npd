# Compose CI/CD 파이프라인 작성 가이드

> 본 가이드는 `skills/cicd-compose/SKILL.md`의 Phase 2~4에서 호출됨.  
> GitHub Actions workflow 1개로 테스트 → VM 소스 반영 → compose 재배포 → 스모크 테스트를 수행하는 절차를 정의.

## 목적

- `main` push 시 자동 배포, 테스트 실패 시 배포 중단
- VM에서 이미지를 빌드 (레지스트리 미사용, deploy-compose 산출물 그대로 사용)
- 배포 커밋을 정확히 고정 (`github.sha`), VM 로컬 변경은 덮어쓰지 않고 실패로 드러냄
- 저장소 토큰은 job 임시 토큰만 사용, VM 디스크·git 설정·원격 명령줄에 남기지 않음

## 입력

| 항목 | 출처 |
|------|------|
| `[CICD정보]` (ROOT, BACKEND_STACK, GITHUB_REPO, 테스트 대상) | SKILL.md Phase 0 |
| `deployment/compose/docker-compose.yml`, `nginx/default.conf` | deploy-compose 산출물 |
| JDK 버전 (JAVA) | `gradle/libs.versions.toml`의 `java`, 루트 `build.gradle`의 `JavaLanguageVersion.of(N)`,  
  또는 `Dockerfile-backend` 기반 이미지 버전 |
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

아래 골격을 그대로 사용하고, `# >>> ... <<<` 표시 줄을 1-2~1-4의 내용으로 교체  
(단계는 들여쓰기 6칸, `services`는 4칸 유지). 감지되지 않은 유형(예: AI 서비스 없음)의 표시 줄은 삭제.

```yaml
name: compose-cicd

on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '**/*.md'
  workflow_dispatch:
    inputs:
      skip_tests:
        description: '테스트 생략 (긴급 재배포)'
        type: boolean
        default: false

permissions:
  contents: read

concurrency:
  group: compose-deploy
  cancel-in-progress: false

jobs:
  test:
    if: ${{ !(github.event_name == 'workflow_dispatch' && inputs.skip_tests) }}
    runs-on: ubuntu-latest
    timeout-minutes: 30
    # >>> 테스트용 백킹서비스 (1-4, 필요 시) <<<
    steps:
      - uses: actions/checkout@v7

      # >>> 백엔드 테스트 단계 (1-2) <<<

      # >>> AI 서비스 테스트 단계 (1-3) <<<

      # >>> 프론트엔드 빌드 단계 (1-3) <<<

  deploy:
    needs: test
    if: ${{ always() && (needs.test.result == 'success' || needs.test.result == 'skipped') }}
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
          exit $fail
```

- 원격 스크립트(heredoc)는 YAML 블록 들여쓰기가 제거된 뒤 실행되므로 `REMOTE` 종료 줄은 다른 줄과 같은 들여쓰기 유지
- 토큰 전달: 표준입력 첫 줄을 원격 셸의 `read`가 읽고, 나머지를 `bash -s`가 스크립트로 실행
- `GIT_CONFIG_*` 환경변수로 인증 헤더를 1회 주입 → `.git/config`·명령줄 인자에 토큰 미기록
- `environment: production`: GitHub 배포 이력 표시용 (없으면 첫 실행 시 자동 생성)

### 1-2. 백엔드 테스트 단계

<!-- IF BACKEND_STACK == JAVA -->
```yaml
      - name: JDK 설정
        uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '{JDK_VERSION}'
          cache: gradle

      - name: 백엔드 테스트 (Gradle)
        run: |
          chmod +x gradlew
          ./gradlew test --continue --no-daemon
```

- `--continue`: 한 모듈이 실패해도 나머지 모듈 테스트까지 실행해 실패 목록을 한 번에 확인
- 테스트 리포트는 실패 시에만 필요하면 `actions/upload-artifact`로 `**/build/reports/tests/` 업로드 추가
<!-- ELIF BACKEND_STACK == PYTHON -->
```yaml
      - name: Python 설정
        uses: actions/setup-python@v7
        with:
          python-version: '{PYTHON_VERSION}'
          cache: pip
          cache-dependency-path: '*/pyproject.toml'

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

### 1-3. AI 서비스·프론트엔드 단계 (스택 무관)

```yaml
      - name: AI 서비스 Python 설정
        uses: actions/setup-python@v7
        with:
          python-version: '{AI_PYTHON_VERSION}'

      - name: AI 서비스 테스트 (pytest)
        working-directory: {AI_DIR}
        env:
          POETRY_VIRTUALENVS_CREATE: 'false'
        run: |
          {AI_INSTALL}
          if [ -d tests ]; then python -m pytest -q; else echo "tests 디렉토리 없음 - 생략"; fi

      - name: Node.js 설정
        uses: actions/setup-node@v7
        with:
          node-version: '{NODE_VERSION}'
          cache: npm
          cache-dependency-path: {FRONTEND_DIR}/package-lock.json

      - name: 프론트엔드 빌드
        working-directory: {FRONTEND_DIR}
        run: |
          npm ci
          npm run build
```

- `{AI_INSTALL}`: AI 서비스 **Dockerfile과 같은 설치 방식** 선택 (compose의 AI 서비스 `build.dockerfile` 확인)
  운영 이미지와 다른 방식으로 설치하면 의존성 차이로 테스트 결과가 달라짐

| AI Dockerfile 설치 방식 | `{AI_INSTALL}` |
|------------------------|----------------|
| `pip install -r requirements.txt` | `pip install -q -r requirements.txt pytest pytest-asyncio` |
| `poetry install` | `pip install -q poetry && poetry install --no-root` (dev 그룹 포함 설치) |
| `pip install .` (PEP 621 `[project]`) | `pip install -q -e ".[dev]"` |

- 프론트엔드에 `test` 스크립트가 있으면 `npm test -- --run`(Vitest) 등 비대화식 실행을 빌드 앞에 추가
- `package-lock.json`이 없으면 `cache`·`cache-dependency-path` 삭제, `npm ci` 대신 `npm install`

### 1-4. 테스트용 백킹서비스 (필요 시)

테스트가 `localhost`의 Redis·PostgreSQL 등에 접속하면 job `services`로 제공 (러너에서 직접 실행하는 job은 `ports` 매핑 필수).
테스트 로그의 `Connection refused`(6379·5432 등)·`Failed to load ApplicationContext`로 판단.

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

echo "== 이미지 빌드 + 재기동 (healthy 대기 최대 ${WAIT_TIMEOUT}초)"
if ! docker compose up -d --build --remove-orphans --wait --wait-timeout "$WAIT_TIMEOUT"; then
  echo "!! 기동 실패 - 상태와 비정상 서비스 로그"
  docker compose ps -a
  docker compose ps -a --format '{{.Service}}|{{.Status}}' \
    | grep -E 'unhealthy|Restarting|starting|Exited \([1-9]' | cut -d'|' -f1 \
    | while read -r svc; do
        echo "---- $svc"
        docker compose logs --no-log-prefix --tail=100 "$svc"
      done
  exit 1
fi

docker compose ps --format '{{.Service}} {{.Status}}'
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

- 테스트 명령(1-2·1-3)을 로컬에서 1회 실행해 통과 확인 (가능한 범위)
- 테스트가 실패하면 원인을 보고하고 사용자 확인 후 수정 (파이프라인을 통과시키려고 테스트를 삭제·생략하지 않음)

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

- 실패 시 `gh run view "$RUN_ID" --log-failed`로 원인 확인 → 수정 커밋·push (최대 3회)
- 성공 후 확인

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
| 트리거 | push to main (docs·md 제외), 수동 실행(skip_tests) |
| 배포 대상 | {VM.HOST} ({VM.IP}) `~/workspace/{ROOT}` |
| 서비스 주소 | {PUBLIC_URL} |
| BACKEND_STACK | {JAVA|PYTHON} |

## 파이프라인 단계
test({테스트 대상}) → deploy(SSH → git fetch·ff-only → deploy.sh) → 스모크 테스트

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
| 수동 재배포 | `gh workflow run compose-cicd.yaml` (테스트 생략: `-f skip_tests=true`) |
| 롤백 | `git revert {커밋}` → push (파이프라인이 이전 상태로 재배포) |
| 환경파일 변경 | 로컬 `deployment/compose/env/` 수정 → scp → VM에서 `bash deployment/compose/scripts/deploy.sh` |
| 배포 키 교체 | 새 키 생성 → VM 등록 → `VM_SSH_KEY` 재등록 → 이전 공개키를 `authorized_keys`에서 삭제 |
```

---

## 품질 기준

- [ ] workflow에 SonarQube·Jenkins·ArgoCD·kubectl 없음, 시크릿 하드코딩 없음
- [ ] `permissions: contents: read`, `concurrency` 지정
- [ ] 테스트 실패 시 deploy job 미실행 (`skip_tests` 수동 실행만 예외)
- [ ] VM 소스 반영이 `merge --ff-only` + HEAD = `github.sha` 확인
- [ ] 토큰이 표준입력으로만 전달되고 VM `.git/config`에 미기록
- [ ] `deploy.sh`가 `--wait` 실패 시 로그 출력 후 종료 코드 1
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
| `no space left on device` | 빌드 캐시·이미지 누적 | VM에서 `docker builder prune -f`, 디스크 증설 |
| 테스트 `Connection refused` (6379·5432 등) | 테스트가 localhost 백킹서비스 필요 | 1-4 `services` 추가 |
| `The Poetry configuration is invalid` | `pyproject.toml`이 Poetry 2 형식 위반 | Dockerfile 설치 방식(1-3 표)으로 `{AI_INSTALL}` 재선택 |
| Gradle·pip 다운로드 실패 | 일시적 네트워크 오류 | 재실행 (`gh run rerun {RUN_ID}`) |
| 스모크 테스트 502 | 게이트웨이가 이전 컨테이너 주소 보유 | `depends_on.restart: true` 확인, VM에서 `docker compose restart gateway` |
