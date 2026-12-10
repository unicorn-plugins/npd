---
name: cicd-compose
description: 실습용 CI/CD — GitHub Actions 빌드 검증(테스트 선택) 후 VM 1대 docker compose 자동 재배포 (SonarQube·Jenkins 불필요)
type: orchestrator
user-invocable: true
---

# CI/CD Compose

[NPD CI/CD Compose 활성화]

## 목표

DevOps 엔지니어가 GitHub Actions 파이프라인 1개로 `main` 브랜치 push 시 빌드 검증(테스트 선택) → VM 소스 반영 →  
docker compose 재빌드·재기동 → 외부 스모크 테스트까지 자동 수행되도록 구성함.

- CI 도구는 GitHub Actions만 사용, SonarQube 연동 없음
- 테스트는 선택 (`TEST_MODE`, 기본 `false`): 기본은 컴파일·빌드 오류만 배포 전에 차단
- Jenkins·SonarQube·ArgoCD·K8s·이미지 레지스트리 설치·사용 없음 (`/npd:deploy-compose`가 준비한 VM·Docker만 사용)
- 운영형 CI/CD(K8s·ArgoCD)는 `/npd:cicd` 사용 (본 스킬과 독립)

## 활성화 조건

사용자가 `/npd:cicd-compose` 호출 시 또는 "compose CI/CD", "VM 자동 배포", "GitHub Actions로 VM 배포" 키워드 감지 시.

주의사항: 중간 단계부터 시작할 때도 진행 모드 결정 + 배포 정보 복원을 위해 Phase 0은 항상 수행.

## 선행 조건

- `/npd:deploy-compose` 완료 (`AGENTS.md > ### deploy-compose > 마지막 완료` = `Done`, VM에서 스택 실행 중)
- 소스 저장소가 GitHub에 있고 로컬 `gh` CLI가 해당 저장소 admin 권한으로 로그인됨 (Secrets 등록용)
- VM SSH(22) 포트를 GitHub Actions 러너에서 접속 가능하도록 허용 가능 (Phase 1 / Step 2)

## 작업 환경 변수 로드

AGENTS.md 파일에서 `## 환경변수` 섹션의 환경변수 로딩.  
로딩 실패 시 사용자에게 `/npd:create`을 먼저 수행하라고 안내하고 종료.

### 배포 정보 복원

`AGENTS.md > ### deploy-compose`에서 아래 값을 읽어 사용 (없거나 `Done`이 아니면 `/npd:deploy-compose` 안내 후 종료).

| 항목 | 용도 |
|------|------|
| `BACKEND_STACK` (JAVA \| PYTHON) | 빌드 검증·테스트 단계·배포 스크립트 분기 |
| `VM_HOST` | `~/.ssh/config`에서 IP(`HostName`)·사용자(`User`)·키 파일(`IdentityFile`) 조회 |
| `PUBLIC_URL`, `ACCESS_MODE` | 스모크 테스트 대상 |

- 가이드의 `<!-- IF BACKEND_STACK == ... -->` 블록은 아래 프로토콜 규칙으로 처리 (`BACKEND_STACK`만 사용)  
  `{NPD_PLUGIN_DIR}/resources/guides/develop/conditional-branching-protocol.md`
- AI 서비스는 `BACKEND_STACK`과 무관하게 Python 기준
- `### deploy-compose`·`### deploy`·`### cicd` 섹션은 읽기만 하고 수정하지 않음

## 에이전트 호출 규칙

| 에이전트 | FQN |
|----------|-----|
| devops-engineer | `npd:devops-engineer:devops-engineer` |

### 프롬프트 조립

- `{NPD_PLUGIN_DIR}/resources/guides/combine-prompt.md`에 따라  
  AGENT.md + agentcard.yaml + tools.yaml 합치기
- `Agent(subagent_type=FQN, model=tier_mapping 결과, prompt=조립된 프롬프트)` 호출
- tier → 모델 매핑은 `{NPD_PLUGIN_DIR}/gateway/runtime-mapping.yaml` 참조
- 프롬프트에 "SonarQube·Jenkins·ArgoCD·K8s·레지스트리 절차 수행 금지, 본 스킬 가이드 범위만 수행" 명시

### 서브 에이전트 호출

워크플로우 단계에 `Agent: {agent-name}`이 명시된 경우,  
메인 에이전트는 해당 단계를 직접 수행하지 않고, `{NPD_PLUGIN_DIR}/resources/guides/call-subagent.md`에 따라 서브 에이전트 호출

## 진행상황 업데이트 및 재개

`{PROJECT_DIR}/AGENTS.md`에 각 Phase의 Step 완료 시 저장. 최종 완료 시 `Done`으로 표기.

```md
## 워크플로우 진행상황
### cicd-compose
- 진행 모드: {선택값}
- BACKEND_STACK: {JAVA|PYTHON}
- TEST_MODE: {false|true}
- VM_HOST: {값}
- PUBLIC_URL: {값}
- WORKFLOW_FILE: .github/workflows/compose-cicd.yaml
- 실행 시도: {N}/10 (Phase 3, 마지막 실행 ID {RUN_ID})
- 마지막 완료 Phase/Step: {Phase X / Step Y}
```

`### cicd-compose`에 진행상황이 있으면 마지막 완료 Step 이후부터 자동 재개.

### [CICD정보] 블록

Phase 0 / Step 4 완료 후 아래 블록을 조립해 Phase 1 이후 모든 Agent 프롬프트에 포함.

```
[CICD정보]
- ROOT: {ROOT}
- BACKEND_STACK: {JAVA|PYTHON}
- TEST_MODE: {false|true}
- GITHUB_REPO: {org}/{repo} (Private: {true|false}), 기본 브랜치: {main}
- VM.HOST: {값}, VM.IP: {값}, VM.USERID: {값}, VM.KEY파일: {값}
- VM_APP_DIR: workspace/{ROOT} (VM 홈 기준 상대경로)
- PUBLIC_URL: {값}
- 검증 대상: 백엔드 {목록}, 프론트엔드 {디렉토리}, AI {디렉토리}, MCP {mcp-server | 없음}
- 트리거 경로: 백엔드 {목록}, 공통 모듈 {목록}, 추가 경로 {목록 또는 -}
```

## 워크플로우

### 개요

```
Phase 0: 사전 확인 (진행 모드·배포 정보 복원·환경 점검·대상 감지)
   ↓
Phase 1: 배포 접근 설정 (배포 전용 SSH 키·22 포트·GitHub Secrets/Variables)
   ↓
Phase 2: 파이프라인 작성 (workflow·VM 배포 스크립트·로컬 검증)
   ↓
Phase 3: 첫 실행 검증 (커밋·push → 실행 감시 → 실패 시 수정)
   ↓
Phase 4: 결과서·완료 보고
```

### Phase 0: 사전 확인

#### Step 1. 진행 모드 선택

<!--ASK_USER-->
{"title":"진행 모드 선택","questions":[
  {"question":"진행 모드를 선택하세요.\n- 단계별 승인: 각 Phase 완료 후 확인\n- 자동 진행: GitHub Secrets 등록·22 포트 확인만 질문하고 끝까지 진행","type":"radio","options":["단계별 승인","자동 진행"]}
]}
<!--/ASK_USER-->

#### Step 2. 배포 정보 복원

`### deploy-compose` 값 복원 (위 `배포 정보 복원` 절), `~/.ssh/config`에서 `VM_HOST`의 IP·사용자·키 파일 조회.

#### Step 3. 환경 점검

```bash
gh auth status                                   # 로그인 확인
gh repo view --json nameWithOwner,isPrivate,defaultBranchRef,viewerPermission
git status --short                               # 미커밋 변경 확인 (있으면 사용자에게 알림)
ssh {VM_HOST} 'cd ~/workspace/{ROOT} && git status --short && docker compose -f deployment/compose/docker-compose.yml ps --format "{{.Service}} {{.Status}}"'
```

- `viewerPermission`이 `ADMIN`이 아니면 Secrets 등록 불가 → 저장소 관리자에게 Phase 1 / Step 3 수동 등록 요청
- VM 저장소에 추적 파일 변경이 있으면 중단하고 사용자에게 보고 (VM 직접 수정 금지 원칙, `git merge --ff-only` 실패 원인)

#### Step 4. 검증 대상 감지 + 테스트 포함 여부 + [CICD정보] 조립

- 백엔드: JAVA는 루트 Gradle 프로젝트, PYTHON은 `*/.run/*.run.xml`에 `PythonConfigurationType`이 있는 디렉토리
- 프론트엔드: `package.json`과 앱 설정(`next.config.*`·`vite.config.*` 등)이 있는 디렉토리 (`node_modules`·`e2e` 제외)
- AI 서비스: `deployment/compose/docker-compose.yml`의 AI 서비스 `build.context` 디렉토리
- MCP 서버: compose 파일에 `mcp-server` 서비스(`Dockerfile-mcp`)가 있으면 대상  
  (`{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-deploy.md` 9절)
- 트리거 경로: 위 디렉토리 + (JAVA) `settings.gradle`의 공통 모듈 + compose 볼륨·빌드 스크립트·Dockerfile이 참조하는  
  저장소 경로 (`compose-cicd-pipeline.md` 1-6 확인 명령)
- `TEST_MODE`: 아래 질문으로 결정 (자동 진행 모드는 질문 없이 `false`)

<!--ASK_USER-->
{"title":"테스트 포함 여부","questions":[
  {"question":"배포 전에 무엇을 검증할까요?\n- 빌드만 검증: 컴파일·빌드 오류만 차단, 빠름 (실습 권장)\n- 테스트 후 배포: 단위·통합 테스트 실패 시 배포 중단 (테스트가 정비된 프로젝트용)","type":"radio","options":["빌드만 검증 (TEST_MODE=false)","테스트 후 배포 (TEST_MODE=true)"]}
]}
<!--/ASK_USER-->

- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 `### cicd-compose` 생성·마지막 완료 Phase/Step 업데이트

---

### Phase 1: 배포 접근 설정 → Agent: devops-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/cicd-compose/compose-cicd-setup.md` ← **필수 로드**
- **CONTEXT**: `[CICD정보]` 블록 포함

#### Step 1. 배포 전용 SSH 키 생성·등록

- **TASK**: 로컬에 배포 전용 키 생성(이미 있으면 재사용) → VM `authorized_keys`에 공개키 추가 → 새 키로 접속 테스트
- **EXPECTED OUTCOME**: `~/.ssh/{ROOT}-cicd`(개인키), VM에서 새 키 인증 성공
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

#### Step 2. VM SSH 포트 외부 허용 확인 (스킬 레벨에서 질문)

<!--ASK_USER-->
{"title":"VM SSH 포트 허용","questions":[
  {"question":"GitHub Actions 러너가 VM에 SSH로 접속해야 합니다.\nVM 보안그룹(방화벽)에서 22 포트 인바운드를 모든 IP(0.0.0.0/0)에 허용했나요?\n- 러너 IP가 고정되지 않아 전체 허용이 필요함\n- 비밀번호 로그인은 꺼져 있어야 함 (가이드에서 자동 확인)\n설정 방법: compose-cicd-setup.md의 'VM 접근 조건' 절","type":"radio","options":["허용 완료","아직 미완료"]}
]}
<!--/ASK_USER-->

- "아직 미완료": Cloud별 설정 방법을 안내하고 완료 대기 (허용 불가 환경이면 가이드 부록의 self-hosted 러너 방식 안내 후 종료)

#### Step 3. GitHub Secrets·Variables 등록

- 등록 전 이름 목록(값 제외)을 보여주고 승인 요청 (자동 진행 모드에서도 질문)

<!--ASK_USER-->
{"title":"GitHub Secrets 등록","questions":[
  {"question":"{org}/{repo} 저장소에 아래 항목을 등록합니다.\n- Secrets: VM_SSH_KEY(배포 전용 개인키), VM_KNOWN_HOSTS(VM 호스트 키)\n- Variables: VM_HOST, VM_USER, VM_APP_DIR, PUBLIC_URL\n같은 이름이 있으면 덮어씁니다. 진행할까요?","type":"radio","options":["등록","직접 등록 (명령만 안내)"]}
]}
<!--/ASK_USER-->

- **TASK**: 가이드 절차로 `gh secret set`·`gh variable set` 실행 후 `gh secret list`·`gh variable list`로 확인
- **EXPECTED OUTCOME**: Secrets 2개, Variables 4개 등록
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 2: 파이프라인 작성 → Agent: devops-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/cicd-compose/compose-cicd-pipeline.md` ← **필수 로드** (Step 1~3)
- **CONTEXT**: `[CICD정보]` 블록 포함

#### Step 1. workflow·배포 스크립트 작성

- **TASK**: 가이드 템플릿 그대로 사용 + `BACKEND_STACK` 블록 선택 + `{플레이스홀더}` 치환  
  MCP 서버 대상이면 `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-deploy.md` 9절의 verify 단계·트리거 경로·`/mcp` 스모크 확인 추가
- **EXPECTED OUTCOME**: `.github/workflows/compose-cicd.yaml`, `deployment/compose/scripts/deploy.sh`

#### Step 2. 로컬 검증

- **TASK**: YAML 파싱(`actionlint` 있으면 함께), `bash -n deploy.sh`,  
  빌드 검증 명령(`TEST_MODE` == true이면 테스트 포함) 로컬 1회 실행(가능한 범위)
- **EXPECTED OUTCOME**: 문법 오류 0건, 빌드(·테스트) 통과 (실패 시 원인 보고 — 코드 수정은 사용자 확인 후)
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 3: 첫 실행 검증 → Agent: devops-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/cicd-compose/compose-cicd-pipeline.md` ← **필수 로드** (Step 4)
- **TASK**: 산출물 커밋·push (`"cicd-compose: GitHub Actions 파이프라인"`) → `gh run watch`로 실행 감시  
  → 실패 시 가이드 4-1에 따라 로그 분석·수정·재실행을 **성공할 때까지 반복 (첫 실행 포함 최대 10회)**
- **EXPECTED OUTCOME**: verify·deploy job 성공, VM HEAD = push 커밋, 스모크 테스트 통과
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 4: 결과서·완료 보고

#### Step 1. 결과서 작성·커밋 → Agent: devops-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/cicd-compose/compose-cicd-pipeline.md` ← **필수 로드** (Step 5)
- **TASK**: `docs/cicd-compose/compose-cicd-result.md` 작성 후 커밋·push (`docs/`·`.md`는 `paths` 밖이라 배포 미실행)

#### Step 2. 완료 보고

```
## CI/CD Compose 구성 완료

### 파이프라인
- workflow: .github/workflows/compose-cicd.yaml (push to main → verify → deploy → smoke)
- TEST_MODE: {false|true}
- 첫 실행: {run URL} ({성공/실패}, 소요 {분})

### 배포 대상
- VM: {VM.HOST} ({VM.IP}), 서비스 주소: {PUBLIC_URL}

### 운영
- 수동 실행: gh workflow run compose-cicd.yaml (검증 생략: -f skip_checks=true)
- 테스트 켜기: /npd:cicd-compose 재실행 후 TEST_MODE=true 선택
- 롤백: git revert {커밋} → push (파이프라인이 재배포)
- 환경파일 변경: 로컬 수정 → scp → VM에서 bash deployment/compose/scripts/deploy.sh
```

**POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`의 `### cicd-compose`를 `Done`으로 표기

---

## MUST 규칙

| # | 규칙 |
|---|------|
| 1 | `<!--ASK_USER-->` 발견 시 AskUserQuestion 도구를 호출할 것 (텍스트 출력 금지). Phase 1 / Step 2·3은 자동 진행 모드에서도 질문 |
| 2 | `Agent: {agent-name}`이 명시된 Phase는 메인 에이전트가 직접 수행 금지. 프롬프트 조립 규칙에 따라 서브에이전트 호출 |
| 3 | 가이드가 명시된 Step은 해당 가이드를 **반드시 Read로 로드한 뒤** 절차 수행 |
| 4 | SonarQube·Jenkins·ArgoCD·K8s·이미지 레지스트리 관련 설치·설정·파이프라인 단계 금지. CI 도구는 GitHub Actions만 사용 |
| 5 | 시크릿(개인키·토큰)을 workflow·스크립트·문서·커밋·로그에 기록 금지. `StrictHostKeyChecking=no` 사용 금지 |
| 6 | CI에서 `deployment/compose/env/`·`.env` 생성·수정 금지 (환경파일은 VM에만 존재) |
| 7 | `docker compose down -v`, `docker volume rm`, `git reset --hard` 등 데이터·변경 삭제 명령 사용 금지 |
| 8 | deploy-compose 산출물(compose·nginx·Dockerfile) 수정이 필요하면 사용자 확인 후 별도 커밋 |
| 9 | **스택 일관성**: `BACKEND_STACK` == PYTHON이면 Gradle·JDK 단계 사용 금지, PYTHON 블록만 사용 |
| 10 | 파이프라인 실패 시 성공할 때까지 수정·재실행 반복, **최대 10회** (사용자 권한·기능 변경·데이터 삭제가 필요하면 즉시 중단·확인) |

## 완료 조건

- [ ] Phase 0 완료 (진행 모드, 배포 정보 복원, 환경 점검, `TEST_MODE` 결정, `[CICD정보]` 조립)
- [ ] Phase 1 완료 (배포 전용 키 등록, 22 포트 허용 확인, Secrets 2개·Variables 4개 등록)
- [ ] Phase 2 완료 (workflow·`deploy.sh` 작성, 로컬 검증 통과)
- [ ] Phase 3 완료 (첫 실행 verify·deploy 성공, 스모크 테스트 통과)
- [ ] Phase 4 완료 (결과서 커밋, 완료 보고, `### cicd-compose` `Done` 표기)

## 검증 프로토콜

1. `grep -niE "sonar|jenkins|argocd|kubectl|StrictHostKeyChecking=no" .github/workflows/compose-cicd.yaml` 결과 0건,  
   `on.push.paths`에 `[CICD정보] > 트리거 경로` 전부와 `deployment/**`·workflow 파일·`'!**/*.md'` 존재
2. `gh secret list` → `VM_SSH_KEY`, `VM_KNOWN_HOSTS`  
   `gh variable list` → `VM_HOST`, `VM_USER`, `VM_APP_DIR`, `PUBLIC_URL`
3. `gh run list --workflow compose-cicd.yaml -L 1` → `completed success`
4. `ssh {VM_HOST} 'cd ~/workspace/{ROOT} && git rev-parse HEAD'` = 로컬 `git rev-parse origin/main`
5. `ssh {VM_HOST} 'cd ~/workspace/{ROOT} && grep -c x-access-token .git/config'` → 0 (토큰 미저장)
6. `curl -I {PUBLIC_URL}/` 200
