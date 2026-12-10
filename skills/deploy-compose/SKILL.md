---
name: deploy-compose
description: 실습용 배포 — VM 1대에 docker compose로 웹서버와 전체 서비스 배포 (레지스트리·K8s 불필요)
type: orchestrator
user-invocable: true
---

# Deploy Compose

[NPD Deploy Compose 활성화]

## 목표

DevOps 엔지니어가 VM 1대에서 docker compose 하나로 백킹서비스·백엔드·프론트엔드·AI 서비스(·MCP 서버)와  
웹서버(nginx 게이트웨이)를 빌드·기동하고, 브라우저로 접속 가능한 상태까지 완료함.

- 이미지 레지스트리·K8s 클러스터·Ingress 불필요 (실습·데모용)
- 운영형 배포(K8s)는 `/npd:deploy`, CI/CD는 `/npd:cicd` 사용 (본 스킬과 독립)
- 본 스킬로 배포한 스택의 자동 재배포(CI/CD)는 `/npd:cicd-compose` 사용

## 활성화 조건

사용자가 `/npd:deploy-compose` 호출 시 또는 "compose 배포", "VM 한 대에 배포", "실습용 배포" 키워드 감지 시.

주의사항: 중간 단계부터 시작할 때도 진행 모드 결정 + 환경 정보 수집을 위해 Phase 0은 항상 수행.

## 선행 조건

- `/npd:create` 완료 (프로젝트 디렉토리 및 AGENTS.md 존재)
- `/npd:develop` 완료 (소스코드, 루트 `docker-compose.yml`·`.env`, 백엔드 실행 프로파일 존재)
- 배포용 VM 1대 (권장 사양은 `compose-stack-setup.md` Step A)

## 작업 환경 변수 로드

AGENTS.md 파일에서 `## 환경변수` 섹션의 환경변수 로딩.  
로딩 실패 시 사용자에게 `/npd:create`을 먼저 수행하라고 안내하고 종료.

### 백엔드 스택 결정 (`BACKEND_STACK`)

Phase 0 시작 시 아래 순서로 `BACKEND_STACK`(JAVA | PYTHON)을 결정하고 `### deploy-compose`에 기록.

1. `AGENTS.md > ### deploy-compose > BACKEND_STACK` (재개 시)
2. `AGENTS.md > ### develop > 지원 변수 > BACKEND_STACK`
3. `AGENTS.md > ### design > BACKEND_STACK` 변환 (`Java/Spring Boot` → `JAVA`, `Python/FastAPI` → `PYTHON`)
4. 파일 감지: 루트 `settings.gradle`·`pom.xml` → `JAVA`,  
   서비스 디렉토리의 `pyproject.toml` + `app/bootstrap.py` → `PYTHON`
5. 판별 불가 시 사용자에게 질문

- 가이드의 `<!-- IF BACKEND_STACK == ... -->` 블록은 아래 프로토콜 규칙으로 처리 (`BACKEND_STACK`만 사용)  
  `{NPD_PLUGIN_DIR}/resources/guides/develop/conditional-branching-protocol.md`
- 모든 devops-engineer 호출 프롬프트에 `BACKEND_STACK` 값과 `[배포정보]` 블록을 함께 명시
- AI 서비스는 `BACKEND_STACK`과 무관하게 Python 기준

## 에이전트 호출 규칙

| 에이전트 | FQN |
|----------|-----|
| devops-engineer | `npd:devops-engineer:devops-engineer` |

### 프롬프트 조립

- `{NPD_PLUGIN_DIR}/resources/guides/combine-prompt.md`에 따라  
  AGENT.md + agentcard.yaml + tools.yaml 합치기
- `Agent(subagent_type=FQN, model=tier_mapping 결과, prompt=조립된 프롬프트)` 호출
- tier → 모델 매핑은 `{NPD_PLUGIN_DIR}/gateway/runtime-mapping.yaml` 참조
- 프롬프트에 "레지스트리·K8s 절차 수행 금지, 본 스킬 가이드 범위만 수행" 명시

### 서브 에이전트 호출

워크플로우 단계에 `Agent: {agent-name}`이 명시된 경우,  
메인 에이전트는 해당 단계를 직접 수행하지 않고, `{NPD_PLUGIN_DIR}/resources/guides/call-subagent.md`에 따라 서브 에이전트 호출

## 진행상황 업데이트 및 재개

`{PROJECT_DIR}/AGENTS.md`에 각 Phase의 Step 완료 시 저장. 최종 완료 시 `Done`으로 표기.

```md
## 워크플로우 진행상황
### deploy-compose
- 진행 모드: {선택값}
- BACKEND_STACK: {JAVA|PYTHON}
- CLOUD: {AWS|Azure|GCP} (VM 생성 안내용)
- VM_HOST: {값} (Phase 1 완료 후 기록)
- ACCESS_MODE: {HTTP|HTTPS}, WEB_PORT: {값}, SSL_DOMAIN: {값 또는 -}
- PUBLIC_URL: {값}
- 마지막 완료 Phase/Step: {Phase X / Step Y}
```

`### deploy-compose`에 진행상황이 있으면 마지막 완료 Step 이후부터 자동 재개.  
`### deploy`(K8s 배포) 섹션은 읽기·수정하지 않음 (두 배포 방식의 상태 분리).

### [배포정보] 블록

Phase 2 / Step 1 완료 후 아래 블록을 조립해 Phase 2 / Step 2 이후 모든 Agent 프롬프트에 포함.

```
[배포정보]
- ROOT: {ROOT}
- BACKEND_STACK: {JAVA|PYTHON}
- VM.HOST: {값}, VM.IP: {값}, VM.USERID: {값}, VM.KEY파일: {값}
- ACCESS_MODE: {HTTP|HTTPS}, WEB_PORT: {값}, SSL_DOMAIN: {값}, SSL_EMAIL: {값}
- PUBLIC_URL: {값}
- 서비스 목록: 백엔드 {목록}, 프론트엔드 {이름}, AI {이름}, MCP {mcp-server | 제외(사유)}, 백킹서비스 {목록}
```

## 워크플로우

### 개요

```
Phase 0: 진행 모드 선택
   ↓
Phase 1: VM 준비 (VM 접속·Docker 설치)
   ↓
Phase 2: 배포 구성 작성 (배포정보·Dockerfile·통합 compose·웹서버 설정)
   ↓
Phase 3: VM 빌드·기동 (소스 동기화·compose build/up·HTTPS 선택 적용)
   ↓
Phase 4: 외부 접속 검증
   ↓
Phase 5: 완료 보고
```

### Phase 0: 진행 모드 선택

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy/phase0-deploy-mode.md` ← **필수 로드**
- **TASK**: 위 GUIDE에 따라 진행 모드(단계별 승인/자동 진행) 결정 + 자동 진행 시 VM Host 사전 수집,  
  `BACKEND_STACK` 결정
- **EXPECTED OUTCOME**: `AGENTS.md > ### deploy-compose > 진행 모드`, `BACKEND_STACK` 기록
- 가이드의 기록 위치 `### deploy`는 `### deploy-compose`로 대체, 자동 진행 시 수집 항목에  
  `ACCESS_MODE`·`WEB_PORT`·(HTTPS 시) `SSL_DOMAIN`·`SSL_EMAIL` 추가

---

### Phase 1: VM 준비 → Agent: devops-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy/deploy-pre-setup.md` ← **필수 로드**
- **TASK**: 가이드의 아래 절만 수행
  - 1-1 CLOUD 판단 (VM 생성 안내 URL 선택용)
  - 1-4 VM 생성 안내 → 1-5 `~/.ssh/config` 파싱 → 1-6 SSH 접속 테스트
  - 1-7 VM 원격 도구 설치 중 **사전 검증·OS Update·Docker (VM)** 만 설치
- **생략**: 1-2 로컬 도구(kubectl·kubens·helm·Cloud CLI), 1-3 Cloud CLI 로그인,  
  1-7의 Cloud CLI·kubectl·kubens·helm
- **JDK**: 설치 생략 (JAVA는 compose `jar-builder` 컨테이너에서 JAR 빌드, VM 패키지 저장소의 JDK 버전과 무관)
- **EXPECTED OUTCOME**: VM 접속 정보(`VM.HOST`, `VM.IP`, `VM.USERID`, `VM.KEY파일`) 수집,  
  VM에 Docker·docker compose 설치, AGENTS.md `### deploy-compose > VM_HOST` 기록
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

> **자동 진행 모드 동작**: `<!--ASK_USER-->`를 생략하고 deploy 스킬 Phase 1의 자동 처리 규칙 중  
> CLOUD·VM 준비·VM 선택·SSH 실패 규칙만 적용 (CLI 로그인 규칙 제외)

---

### Phase 2: 배포 구성 작성

#### Step 1. 배포 정보 수집 + [배포정보] 조립

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy-compose/compose-stack-setup.md` ← **필수 로드** (Step A)
- **TASK**: 접속 방식(HTTP/HTTPS)·웹 포트·도메인 수집, 서비스 목록 산정, VM 사양 점검, `[배포정보]` 조립
- **EXPECTED OUTCOME**: `[배포정보]` 블록, AGENTS.md `### deploy-compose` 갱신
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

<!--ASK_USER-->
{"title":"접속 방식 선택","questions":[
  {"question":"배포한 서비스에 어떻게 접속할까요?\n- HTTP: http://{VM.IP}로 접속, 도메인·인증서 불필요 (실습 권장)\n- HTTPS: 도메인 입력 후 Let's Encrypt 인증서 발급 ({IP}.nip.io 가능)","type":"radio","options":["HTTP (VM IP)","HTTPS (도메인)"]}
]}
<!--/ASK_USER-->

- `HTTPS` 선택 시 도메인·이메일(선택)을 추가로 질문, 웹 포트는 기본 80 (변경 요청 시에만 질문)

#### Step 2. Dockerfile 작성 → Agent: devops-engineer (서비스 유형별 병렬)

`deployment/container/Dockerfile-{backend,frontend,ai}`가 이미 있으면(예: `/npd:deploy` 수행 이력) 재사용하고 생략.

| 서비스 | GUIDE | 수행 범위 |
|--------|-------|----------|
| 백엔드 | `{NPD_PLUGIN_DIR}/resources/guides/deploy/build-image-back.md` | 스택 판단 ~ Dockerfile 작성 |
| 프론트엔드 | `{NPD_PLUGIN_DIR}/resources/guides/deploy/build-image-front.md` | 기술스택 확인 ~ Dockerfile 작성 |
| AI | `{NPD_PLUGIN_DIR}/resources/guides/deploy/build-image-ai.md` | 서비스명·Python 버전 결정 ~ Dockerfile 작성 |
| MCP (포함 시) | `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-deploy.md` | 1~3절 (`Dockerfile-mcp` 작성) |

- **생략**: 각 가이드의 이미지 빌드(`docker build`)·레지스트리 인증·푸시 절 (빌드는 Phase 3 / Step 2의 `docker compose build`)
- **EXPECTED OUTCOME**: Dockerfile 3종(MCP 포함 시 4종), 루트 `.dockerignore`, 프론트엔드 `nginx.conf`
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

#### Step 3. 통합 compose·웹서버 설정 작성 → Agent: devops-engineer

- **GUIDE**:
  - `{NPD_PLUGIN_DIR}/resources/guides/deploy-compose/compose-stack-setup.md` ← **필수 로드** (Step B)
  - `{NPD_PLUGIN_DIR}/resources/guides/deploy-compose/compose-webserver.md` ← **필수 로드** (Step 1~4)
  - MCP 포함 시 `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-deploy.md` ← **필수 로드**  
    (7절: 서비스 블록·`env/mcp-server.env`·`location = /mcp`)
- **TASK**: 통합 compose·서비스별 환경파일·보간용 `.env`·nginx 설정·`runtime-env.js` 작성, `.gitignore` 갱신
- **EXPECTED OUTCOME**: `deployment/compose/` 하위 산출물 (compose 파일, `nginx/default.conf`, `runtime/runtime-env.js`,  
  `env.example/`), git 미추적 `env/`·`.env`
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 3: VM 빌드·기동 → Agent: devops-engineer

#### Step 1. 산출물 커밋 + VM 소스 동기화 + 환경파일 전송 (PREV_ACTION)

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy/vm-git-sync.md` ← **필수 로드**
- **모드**: 모드 A (로컬 커밋·푸시 후 VM clone/pull) + 모드 B-2 (루트 `.env` scp)
- **commit message**: `"deploy-compose: 배포 구성 (Dockerfile, compose, nginx)"`
- **추가 TASK**: `compose-stack-setup.md` C-1에 따라 `deployment/compose/.env`·`env/`를 VM으로 scp
- **EXPECTED OUTCOME**: VM `~/workspace/{ROOT}`에 최신 소스 + 환경파일 적재
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

#### Step 2. compose 빌드·기동 (TASK)

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy-compose/compose-stack-setup.md` ← **필수 로드** (Step C)
- **TASK**: VM에서 `docker compose config` → (JAVA: `docker compose run --rm jar-builder`) → `build` → `up -d`  
  → 상태·내부 health·백엔드 로그 오류(`ERROR`·DDL 실패) 확인  
  → `test-data/load.py`가 있으면 테스트 데이터 적재 (C-4b, 비어 있는 DB에만)
- **EXPECTED OUTCOME**: 상시 서비스 `Up`(healthcheck 보유 시 `healthy`), PYTHON 마이그레이션 `Exited (0)`,  
  외부 공개 포트는 게이트웨이만
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

#### Step 3. HTTPS 적용 (`ACCESS_MODE` == HTTPS일 때만)

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy-compose/compose-webserver.md` ← **필수 로드** (Step 5)
- **TASK**: 인증서 발급 → HTTPS 설정 전환 → 443 포트 공개 → 갱신 cron 등록
- **EXPECTED OUTCOME**: `https://{SSL_DOMAIN}` 접속 가능, HTTP → HTTPS 리다이렉트
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 4: 외부 접속 검증 → Agent: devops-engineer

#### Step 1. 접속 검증

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy-compose/compose-stack-setup.md` ← **필수 로드** (Step D)
- **TASK**: 로컬 PC에서 `{PUBLIC_URL}` 프론트엔드·`runtime-env.js`·대표 API 응답 확인, 결과서 작성  
  (MCP 포함 시 `mcp-server-deploy.md` 7절 검증: `POST {PUBLIC_URL}/mcp` 401, 스모크 클라이언트 PASS)
- **EXPECTED OUTCOME**: `docs/deploy-compose/compose-result.md` 작성

#### Step 2. 결과 커밋 (POST_ACTION)

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/deploy/vm-git-sync.md` ← **필수 로드**
- **모드**: 모드 C (산출물 커밋, 결과서를 로컬에서 작성했으면 로컬 커밋·푸시로 대체)
- **commit message**: `"deploy-compose: 배포 결과서"`
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 5: 완료 보고

```
## Compose 배포 완료

### 배포 환경
- VM: {VM.HOST} ({VM.IP}), BACKEND_STACK: {JAVA|PYTHON}

### 접속 정보
- 서비스 주소: {PUBLIC_URL}
- MCP 서버: {PUBLIC_URL}/mcp (포함 시)

### 서비스 상태
- {서비스명}: {healthy|Up} ... (docker compose ps 요약)

### 운영 명령 (VM의 ~/workspace/{ROOT}/deployment/compose에서)
- 재배포: git pull && docker compose up -d --build
- 로그: docker compose logs -f {서비스명}
- 중지: docker compose down (데이터 보존)

### 다음 단계
- push 시 자동 테스트·재배포: /npd:cicd-compose (GitHub Actions)
```

**POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`의 `### deploy-compose`를 `Done`으로 표기

---

## MUST 규칙

| # | 규칙 |
|---|------|
| 1 | `<!--ASK_USER-->` 발견 시 AskUserQuestion 도구를 호출할 것 (텍스트 출력 금지, 자동 진행 모드 제외) |
| 2 | `Agent: {agent-name}`이 명시된 Step은 메인 에이전트가 직접 수행 금지. 프롬프트 조립 규칙에 따라 서브에이전트 호출 |
| 3 | `[배포정보]` 블록을 Phase 2 / Step 2 ~ Phase 4의 모든 Agent 호출 프롬프트에 포함 |
| 4 | 가이드가 명시된 Step은 해당 가이드를 **반드시 Read로 로드한 뒤** 절차 수행 (SKILL.md 요약만 보고 수행 금지) |
| 5 | 이미지 레지스트리 로그인·푸시, K8s(kubectl·helm·Ingress) 관련 절차 수행 금지 |
| 6 | 외부 공개 포트는 게이트웨이만 허용, 백킹서비스·앱 서비스에 `ports` 지정 금지 |
| 7 | 시크릿은 git 미추적 환경파일(`deployment/compose/env/`, `.env`)로만 전달, compose 파일·이미지·커밋에 포함 금지 |
| 8 | `docker compose down -v` 등 데이터 삭제 명령은 사용자 확인 없이 실행 금지 |
| 9 | **스택 일관성**: `BACKEND_STACK` == PYTHON이면 Gradle·JDK·Actuator 절차 사용 금지, PYTHON 분기만 수행 |
| 10 | 프로젝트 루트 `docker-compose.yml`(개발용)과 `AGENTS.md > ### deploy` 섹션 수정 금지 |

## 완료 조건

- [ ] Phase 0 완료 (진행 모드·`BACKEND_STACK` 기록)
- [ ] Phase 1 완료 (VM 접속 정보 수집, VM Docker 설치)
- [ ] Phase 2 / Step 1~3 완료 (`[배포정보]` 조립, Dockerfile 3종(MCP 포함 시 4종), `deployment/compose/` 산출물)
- [ ] Phase 3 / Step 1~2 완료 (VM 동기화·환경파일 전송, compose 빌드·기동), HTTPS 선택 시 Step 3 완료
- [ ] Phase 4 완료 (외부 접속 검증, 결과서 커밋)
- [ ] Phase 5 완료 보고, `### deploy-compose` `Done` 표기

## 검증 프로토콜

1. Phase 3 / Step 2 → `docker compose ps -a`에서 상시 서비스 `Up`(healthcheck 보유 시 `healthy`),  
   PYTHON 마이그레이션 `Exited (0)`, 게이트웨이 외 `0.0.0.0:` 포트 매핑 없음
2. PYTHON 백엔드 → 컨테이너 내부 `GET /health` 응답 `{"status":"UP"}`
3. Phase 4 → `curl -I {PUBLIC_URL}/` 200, 대표 API 200·401·403(5xx 아님), `runtime-env.js` HOST가 `{PUBLIC_URL}/{prefix}`,  
   `{PUBLIC_URL}/{prefix}/actuator/health` 404
4. HTTPS 선택 시 → `http://{SSL_DOMAIN}` 301 리다이렉트, `https://{SSL_DOMAIN}` 200
5. MCP 포함 시 → `mcp-server` `healthy`, 토큰 없는 `POST {PUBLIC_URL}/mcp` 401
