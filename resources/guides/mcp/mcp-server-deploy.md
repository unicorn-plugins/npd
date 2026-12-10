# MCP 서버 배포 가이드

## 목적

`/npd:mcp`로 만든 `mcp-server/`를 애플리케이션과 함께 배포함.  
배포 스킬 4종(`deploy`, `deploy-compose`, `cicd`, `cicd-compose`)이 AI 서비스와 같은 위치에서 이 가이드의 해당 절을 수행함.

| 배포 스킬 | 이 가이드에서 수행할 절 |
|-----------|------------------------|
| `/npd:deploy` | 1 → 2 → 3 → 4 → 5 → 6 |
| `/npd:deploy-compose` | 1 → 2 → 3 → 7 |
| `/npd:cicd` | 1 → 8 (deploy에서 만든 매니페스트 재사용) |
| `/npd:cicd-compose` | 1 → 9 |

## 입력 (이전 단계 산출물)

| 산출물 | 경로 | 용도 |
|--------|------|------|
| MCP 서버 소스 | `mcp-server/` (`run_mcp.py`, `app/`, `requirements.txt`, `.env.example`) | 이미지 빌드 |
| MCP 설계서 | `docs/mcp/mcp-design.md` 6장 | 전송·인증 방식 확인 |
| 진행상황 | `AGENTS.md > ### mcp` | 배포 대상 판정 |
| 각 배포 스킬의 정보 블록 | `[실행정보]`, `[배포정보]`, `[CICD정보]` | 레지스트리·도메인·네임스페이스 |

## 출력 (이 단계 산출물)

| 산출물 | 경로 | 작성 절 |
|--------|------|---------|
| Dockerfile | `deployment/container/Dockerfile-mcp` | 3 |
| VM 컨테이너 실행 결과서 | `docs/deploy/run-container-mcp-result.md` | 4 |
| K8s 매니페스트 | `deployment/k8s/mcp-server/{cm,secret,deployment,service}-mcp-server.yaml` | 5 |
| K8s 배포 결과서 | `docs/deploy/deploy-k8s-mcp-result.md` | 5 |
| compose 서비스·환경 파일 | `deployment/compose/docker-compose.yml`, `env/mcp-server.env`, `env.example/mcp-server.env` | 7 |
| CI/CD 파이프라인 | `.github/workflows/mcp-cicd.yaml` 또는 `deployment/cicd/Jenkinsfile-mcp` | 8 |

## 방법론

### 1. 배포 대상 판정

아래 조건을 모두 만족하면 MCP 서버를 배포 대상에 포함함. 하나라도 아니면 제외하고 완료 보고에 사유를 적음.

| # | 조건 | 확인 방법 |
|---|------|-----------|
| 1 | MCP 서버 소스 존재 | `mcp-server/run_mcp.py` 존재 |
| 2 | `/npd:mcp` 검증 완료 | `AGENTS.md > ### mcp > 마지막 완료` = `Done` (아니면 사용자에게 포함 여부 확인) |
| 3 | HTTP 전송 지원 | `### mcp > 전송`이 `stdio+http` 또는 `http` (`stdio`만이면 원격 배포 불가 → 제외) |
| 4 | HTTP 인증 사용 | `### mcp > 인증`이 `jwt` 또는 `oauth` (`service-token`·인증 없음은 공개 배포 금지 → 제외 후 `/npd:mcp` 재수행 안내) |

- 서비스 이름은 `mcp-server`로 고정 (이미지·컨테이너·K8s 리소스·compose 서비스 공통)
- 다른 감지 규칙과의 관계: `mcp-server/`는 `pyproject.toml`·`.run/*.run.xml`이 없어 백엔드로 감지되지 않음.  
  `requirements.txt`가 있으므로 **AI 서비스 감지 대상에서 `mcp-server/`를 반드시 제외**함

### 2. 배포 환경 변수 규칙

MCP 서버는 로컬과 배포 환경에서 아래 값을 다르게 씀. 각 절의 환경 파일·ConfigMap·Secret은 이 표를 따름.

| 변수 | 로컬 (`mcp-server/.env`) | 배포 | 분류 |
|------|-------------------------|------|------|
| `MCP_TRANSPORT` | `stdio` 또는 `streamable-http` | `streamable-http` (이미지 기본값) | 설정 |
| `MCP_HOST` | `127.0.0.1` | `0.0.0.0` (이미지 기본값) | 설정 |
| `MCP_PORT` | `8090` | `8090` | 설정 |
| `MCP_STATELESS_HTTP` | `false` | `true` (이미지 기본값) | 설정 |
| `BACKEND_BASE_URL` | `http://localhost:{port}` | 컨테이너·클러스터 내부 주소 (아래) | 설정 |
| `MCP_AUTH_MODE` | `jwt` 또는 `oauth` | 로컬과 동일 | 설정 |
| `MCP_AUTH_ISSUER_URL` | `http://localhost:{port}` | 외부 백엔드 주소 (예: `https://api.{SSL_DOMAIN}`) | 설정 |
| `MCP_RESOURCE_URL` | `http://localhost:8090/mcp` | 외부 MCP 주소 (아래) | 설정 |
| `OAUTH_ISSUER_URL`, `OAUTH_JWKS_URL` | 인가 서버 주소 | 로컬과 동일 (방식 C만) | 설정 |
| `JWT_SECRET` | 백엔드와 같은 값 | 배포 환경 백엔드와 같은 값 (방식 B만) | **시크릿** |
| `MCP_REQUEST_STATE_KEY` | 선택 | MRTR 사용 시 필수, 32바이트 이상 새로 생성 | **시크릿** |
| `BACKEND_LOGIN_ID`, `BACKEND_LOGIN_PASSWORD` | stdio 테스트 계정 | **배포하지 않음** (stdio 전용) | - |

**환경별 주소**

| 환경 | `BACKEND_BASE_URL` | `MCP_RESOURCE_URL` |
|------|--------------------|--------------------|
| VM 컨테이너 (4절) | `http://{백엔드 컨테이너명}:{백엔드 포트}` (같은 docker 네트워크) | `http://{VM.IP}:8090/mcp` |
| K8s (5절) | `http://{백엔드 Service명}` (Service 포트 80) 또는 게이트웨이 Service | `https://api.{SSL_DOMAIN}/mcp` |
| compose (7절) | `http://{백엔드 compose 서비스명}:{포트}` | `{PUBLIC_URL}/mcp` |

- 백엔드가 서비스별로 나뉘어 있으면 설계서 1장 기준으로 서비스별 URL 변수를 모두 같은 규칙으로 바꿈
- `MCP_REQUEST_STATE_KEY` 생성: `python -c "import secrets; print(secrets.token_urlsafe(32))"`  
  (출력값을 화면·문서에 남기지 않고 바로 파일·Secret에 기록)
- 시크릿 값은 untracked 환경 파일·K8s Secret·CI 시크릿에만 둠. 매니페스트 예시·결과서에는 `<CHANGE_ME>`나 키 이름만 적음

### 3. 이미지 빌드 (Dockerfile-mcp)

**`deployment/container/Dockerfile-mcp`** (빌드 컨텍스트는 저장소 루트):

```dockerfile
# MCP 서버 이미지 (빌드 컨텍스트: 저장소 루트, PROJECT_FOLDER=mcp-server)
ARG PYTHON_VERSION=3.12
FROM python:${PYTHON_VERSION}-slim AS builder
ARG PROJECT_FOLDER=mcp-server
WORKDIR /build
COPY ${PROJECT_FOLDER}/requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:${PYTHON_VERSION}-slim
ARG PROJECT_FOLDER=mcp-server
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MCP_TRANSPORT=streamable-http \
    MCP_HOST=0.0.0.0 \
    MCP_PORT=8090 \
    MCP_STATELESS_HTTP=true
RUN useradd --create-home --uid 10001 mcp
WORKDIR /app
COPY --from=builder /install /usr/local
COPY ${PROJECT_FOLDER}/app ./app
COPY ${PROJECT_FOLDER}/run_mcp.py .
USER mcp
EXPOSE 8090
# Docker 단독 실행 시 헬스 확인용. K8s에서는 Probe가 우선함
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import os,urllib.request;urllib.request.urlopen(f'http://127.0.0.1:{os.environ.get(\"MCP_PORT\",\"8090\")}/health',timeout=2)"
CMD ["python", "run_mcp.py"]
```

- `PYTHON_VERSION`: `mcp-server`를 만든 Python의 major.minor (`AGENTS.md > ### develop > 기술스택` 값, 없으면 3.12)
- `.env`는 이미지에 넣지 않음 (루트 `.dockerignore`의 `.env*`로 제외되는지 확인). 설정은 실행 시 환경 변수로 주입
- `/health`는 `mcp-server-dev.md` 4장의 `custom_route`로 제공됨. 없으면 추가 후 빌드
- 빌드·푸시 명령, 태그(`v1.0.0`), 레지스트리 로그인은 `deploy/build-image-ai.md`와 동일하게 수행하고  
  `DOCKER_FILE=deployment/container/Dockerfile-mcp`, `service=mcp-server`, `PROJECT_FOLDER=mcp-server`로 바꿈

```bash
docker build --platform linux/amd64 --build-arg PROJECT_FOLDER=mcp-server \
  -f deployment/container/Dockerfile-mcp -t mcp-server:v1.0.0 .
```

### 4. VM 컨테이너 실행 검증 (`/npd:deploy` Phase 4)

1. 배포용 환경 파일 작성: 로컬 `mcp-server/.env.example`을 기준으로 2절 표의 배포 값으로 `mcp-server/.env.deploy` 작성  
   (`.gitignore`에 `mcp-server/.env*` 제외 패턴이 있는지 확인, 없으면 `!.env.example`과 함께 추가)
2. VM 전송: `scp mcp-server/.env.deploy {VM.HOST}:~/workspace/{ROOT}/mcp-server/.env.deploy`
3. 실행 (백엔드 컨테이너 실행 후):

```bash
IMAGE={REGISTRY_URL}/mcp-server:v1.0.0
docker pull ${IMAGE}
docker run -d --name mcp-server --rm --network {ROOT}_default \
  -p 8090:8090 \
  --env-file ~/workspace/{ROOT}/mcp-server/.env.deploy \
  ${IMAGE}
```

4. 검증 (VM에서):

| # | 확인 | 명령 | 기대 결과 |
|---|------|------|-----------|
| 1 | 컨테이너 상태 | `docker ps --filter name=mcp-server` | `Up (healthy)` |
| 2 | 헬스체크 | `curl -s http://localhost:8090/health` | `{"status":"UP"}` |
| 3 | 인증 거부 | `curl -s -o /dev/null -w '%{http_code}' -X POST http://localhost:8090/mcp` | `401` |
| 4 | 백엔드 연결 | `docker logs mcp-server 2>&1 \| grep -i "connect\|error"` | 백엔드 연결 오류 없음 |

- 도구 호출까지 확인하려면 로컬에서 `mcp-server/tests/smoke_client.py`를 HTTP 모드로 실행  
  (`mcp-server-test.md` 2장, 주소 `http://{VM.IP}:8090/mcp`, 토큰은 셸 환경변수 `MCP_TEST_TOKEN`에만 보관)
- 결과서 `docs/deploy/run-container-mcp-result.md`: 구성 환경, 실행된 컨테이너 표, 환경 변수 **키 목록**(값 제외), 검증 표 결과, 실행 명령어

### 5. Kubernetes 배포 (`/npd:deploy` Phase 5 / Step 2)

`deploy-k8s-ai.md`의 이름·네임스페이스·`imagePullSecrets`·리소스 규칙을 그대로 따르고 아래만 다르게 함.

| 리소스 | 파일 | 내용 |
|--------|------|------|
| ConfigMap | `cm-mcp-server.yaml` | 2절 "설정" 변수 (K8s 열의 값) |
| Secret | `secret-mcp-server.yaml` | `JWT_SECRET`(방식 B), `MCP_REQUEST_STATE_KEY`(MRTR) — `stringData`, 실제 값은 apply 직전에만 채움 |
| Deployment | `deployment-mcp-server.yaml` | `image: {REGISTRY_URL}/mcp-server:v1.0.0`, `containerPort: 8090`, `envFrom`: `cm-mcp-server`, `secret-mcp-server` |
| Service | `service-mcp-server.yaml` | `ClusterIP`, port 80 → targetPort 8090 |

- `cm-common`·`secret-common`은 참조하지 않음 (DB 접속 정보가 필요 없음, MCP 서버는 백엔드 API만 호출)
- Probe: startup·readiness·liveness 모두 `httpGet /health` port 8090
- replicas: `[실행정보] > 서비스 리소스`의 `mcp-server` 값 (기본 2). `MCP_STATELESS_HTTP=true`라 여러 개여도 동작함.  
  MRTR을 쓰면 모든 Pod가 같은 `MCP_REQUEST_STATE_KEY`를 공유해야 함 (Secret 하나로 주입)

**Ingress**: 별도 Ingress를 만들지 않고 백엔드 Ingress(`{ROOT}`, host `api.{SSL_DOMAIN}`)에 경로를 추가함

```yaml
          - path: /mcp
            pathType: Exact
            backend:
              service:
                name: mcp-server
                port:
                  number: 80
          # 방식 C(OAuth)만: 클라이언트가 401 응답 후 조회하는 보호 리소스 메타데이터
          - path: /.well-known/oauth-protected-resource/mcp
            pathType: Exact
            backend:
              service:
                name: mcp-server
                port:
                  number: 80
```

- rewrite-target 계열 annotation 사용 금지 (`/mcp` 경로가 그대로 전달되어야 함)
- 응답 스트림(SSE) 끊김 방지: Azure(`webapprouting`, nginx 기반)는 백엔드 Ingress에  
  `nginx.ingress.kubernetes.io/proxy-buffering: "off"`, `nginx.ingress.kubernetes.io/proxy-read-timeout: "300"` 추가.  
  AWS ALB·GKE는 별도 설정 없음 (유휴 타임아웃 기본 60초 이내 응답 기준)
- 배포: `kubectl apply -f deployment/k8s/mcp-server`, 이후 백엔드 Ingress 재적용

**검증**

| # | 확인 | 기대 결과 |
|---|------|-----------|
| 1 | `kubectl get pods -l app=mcp-server -n {NAMESPACE}` | 모든 Pod `Running`·`READY 1/1` |
| 2 | `kubectl exec deploy/mcp-server -n {NAMESPACE} -- python -c "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8090/health').read())"` | `{"status":"UP"}` |
| 3 | Pod 안에서 `BACKEND_BASE_URL` 헬스 호출 | 200 |

- 결과서 `docs/deploy/deploy-k8s-mcp-result.md`: 매니페스트 목록, 환경 변수 매핑 표(키·객체명만), 검증 결과

### 6. 외부 프록시와 최종 확인 (`/npd:deploy` Phase 5 / Step 3)

`nginx-proxy-setup.md`의 `api.{SSL_DOMAIN}` HTTPS server 블록에 아래 location을 `location /` **앞에** 추가함.

```nginx
    # MCP Streamable HTTP: 응답 스트림을 버퍼링하지 않음
    location = /mcp {
        proxy_pass ${PROXY_TARGET};
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_read_timeout 300s;
    }
```

- 외부 확인: `curl -s -o /dev/null -w '%{http_code}' -X POST https://api.{SSL_DOMAIN}/mcp` → `401`
- 도구 호출 확인: 로컬 `smoke_client.py`를 `https://api.{SSL_DOMAIN}/mcp`로 실행 → 시나리오 PASS
- 완료 보고에 MCP 접속 주소와 Claude Code 등록 예시를 포함

```bash
claude mcp add --transport http --scope local {root}-mcp https://api.{SSL_DOMAIN}/mcp \
  --header "Authorization: Bearer ${MCP_TEST_TOKEN}"
```

### 7. compose 배포 (`/npd:deploy-compose`)

`compose-stack-setup.md`·`compose-webserver.md`의 규칙(빌드 컨텍스트, 포트 비공개, `env/` 분리, `mem_limit`)을 그대로 따름.

**서비스 블록** (`deployment/compose/docker-compose.yml`, AI 서비스 블록 다음):

```yaml
  mcp-server:
    build:
      context: ../..
      dockerfile: deployment/container/Dockerfile-mcp
      args:
        PROJECT_FOLDER: mcp-server
    image: {ROOT}/mcp-server:local
    env_file: [env/mcp-server.env]
    depends_on:
      {백엔드 서비스}:
        condition: service_healthy
    mem_limit: 256m
    restart: unless-stopped
```

- `ports` 지정 금지 (게이트웨이 nginx만 외부 노출), 헬스체크는 이미지 `HEALTHCHECK` 사용
- 게이트웨이 서비스의 `depends_on`에 `mcp-server: {condition: service_healthy, restart: true}` 추가
- VM 사양 산정에 256MB 추가

**환경 파일**
- `deployment/compose/env/mcp-server.env` (untracked): 2절 compose 열의 값. `JWT_SECRET`은 백엔드 env 파일과 같은 값
- `deployment/compose/env.example/mcp-server.env` (tracked): 같은 키, 시크릿은 `<CHANGE_ME>`
- VM 전송은 기존 `scp -r deployment/compose/env ...` 단계에 포함됨

**게이트웨이 nginx** (`deployment/compose/nginx/default.conf`, HTTP·HTTPS server 블록 모두):

```nginx
upstream mcp-server { server mcp-server:8090; }

    location = /mcp {
        proxy_pass http://mcp-server/mcp;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_read_timeout 300s;
    }
```

- `runtime-env.js`에는 추가하지 않음 (프론트엔드가 호출하지 않음)
- 방식 C(OAuth)면 `location = /.well-known/oauth-protected-resource/mcp`도 같은 upstream으로 연결

**검증** (VM에서, `compose-stack-setup.md` Step C 상태 확인 다음)

| # | 확인 | 기대 결과 |
|---|------|-----------|
| 1 | `docker compose ps mcp-server` | `Up (healthy)` |
| 2 | `curl -s -o /dev/null -w '%{http_code}' -X POST {PUBLIC_URL}/mcp` | `401` |
| 3 | 로컬 `smoke_client.py`를 `{PUBLIC_URL}/mcp`로 실행 | 시나리오 PASS |

- `docs/deploy-compose/compose-result.md` 서비스 표에 `mcp-server | MCP | {ROOT}/mcp-server:local | {상태} | /mcp` 행 추가

### 8. K8s CI/CD (`/npd:cicd`)

AI 서비스 가이드(`deploy-actions-cicd-ai.md`, `deploy-jenkins-cicd-ai.md`)를 복제하고 아래 치환표대로 바꿈.

| 항목 | AI 서비스 | MCP 서버 |
|------|-----------|----------|
| 서비스명 (`{AI_SERVICE}`) | pyproject 이름 | `mcp-server` |
| 서비스 디렉토리 | `{ai-서비스-디렉토리}` | `mcp-server` |
| Dockerfile | `deployment/container/Dockerfile-ai` | `deployment/container/Dockerfile-mcp` |
| 의존성 설치 | poetry / pip | `pip install -r requirements-dev.txt pytest-cov` |
| 테스트 | `python -m pytest --cov=app` | 동일 (`app`, `tests` 구조 같음) |
| 파이프라인 파일 | `ai-cicd.yaml` / `Jenkinsfile-ai` | `mcp-cicd.yaml` / `Jenkinsfile-mcp` |
| Jenkins Job | `{SYSTEM_NAME}-ai` | `{SYSTEM_NAME}-mcp` |
| 트리거 paths | `{ai-dir}/**`, `Dockerfile-ai` | `mcp-server/**`, `deployment/container/Dockerfile-mcp`, `.github/workflows/mcp-cicd.yaml` |
| 이미지 태그 | `{env}-{yyyyMMddHHmmss}` | 동일 |
| 결과서 | `docs/cicd/deploy-*-cicd-ai-result.md` | `docs/cicd/deploy-*-cicd-mcp-result.md` |

**매니페스트 저장소** (`deploy-argocd-cicd.md`)
- `mcp-server/kustomize/base/`: 5절 매니페스트를 옮김 (`configmap.yaml`, `secret.yaml`, `deployment.yaml`, `service.yaml`).  
  Ingress 경로는 백엔드 Ingress(`{SYSTEM_NAME}/kustomize/base`)에 이미 포함되어 있으므로 옮기지 않음
- `mcp-server/kustomize/overlays/{env}/`: AI 서비스 overlay와 같은 구성 (이미지 태그·replicas 패치)
- ArgoCD Application `mcp-server-{env}`: AI 서비스 템플릿에서 `{AI_SERVICE}` → `mcp-server`
- Secret의 실제 값은 매니페스트 저장소에 커밋하지 않음. 기존 백엔드·AI Secret과 같은 방식으로 관리

### 9. compose CI/CD (`/npd:cicd-compose`)

`compose-cicd-pipeline.md`의 `verify` 잡에 AI 서비스 단계(1-3) 다음으로 MCP 단계를 추가함.

```yaml
      # >>> MCP 서버 단계 <<<
      - uses: actions/setup-python@v7
        with:
          python-version: '{MCP_PYTHON_VERSION}'
      - name: MCP 서버 빌드 확인
        working-directory: mcp-server
        run: python -m compileall -q -x '/(\.venv|tests)/' .
      # TEST_MODE == true일 때만
      - name: MCP 서버 테스트
        working-directory: mcp-server
        run: |
          pip install -q -r requirements-dev.txt
          python -m pytest -q
```

- 트리거 경로(1-6)에 `'mcp-server/**'` 추가 (`deployment/**`에 `Dockerfile-mcp`가 이미 포함됨)
- `deploy.sh`는 compose 전체를 다시 올리므로 변경 없음
- 스모크 테스트 단계에 추가: `curl -s -o /dev/null -w '%{http_code}' -X POST "$PUBLIC_URL/mcp"`가 `401`이 아니면 실패  
  (기존 `location /prefix/` 검사 정규식은 `location = /mcp`를 잡지 않으므로 별도 확인 필요)

## 완료 체크리스트

- [ ] 1절 조건 확인 결과(포함·제외와 사유)를 완료 보고에 기록
- [ ] `Dockerfile-mcp` 빌드 성공, 이미지에 `.env` 미포함 (`docker run --rm {이미지} ls -a /app`)
- [ ] 배포 환경에서 `MCP_HOST=0.0.0.0`, `MCP_STATELESS_HTTP=true`, `MCP_TRANSPORT=streamable-http`
- [ ] `BACKEND_BASE_URL`이 내부 주소, `MCP_RESOURCE_URL`이 외부 주소(`/mcp` 포함)
- [ ] `/health` 200, 토큰 없는 `POST /mcp` 401
- [ ] 프록시 경로에 `proxy_buffering off` 적용 (nginx 계열)
- [ ] 시크릿 값이 tracked 파일·결과서·로그에 없음 (`git grep -n "JWT_SECRET=\|MCP_REQUEST_STATE_KEY=" -- ':!*.example*'` 결과에 실제 값 없음)
- [ ] 스모크 클라이언트로 외부 주소 도구 호출 확인 (수행하지 못하면 결과서에 미검증 사유 기록)
