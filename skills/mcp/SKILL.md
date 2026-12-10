---
name: mcp
description: 개발 완료된 애플리케이션의 API를 MCP 서버(Python SDK v2, MCP 2026-07-28)로 노출 — 설계·구현·검증·Claude Code 등록
type: orchestrator
user-invocable: true
---

# MCP

[NPD MCP 활성화]

## 목표

AI 엔지니어와 QA 엔지니어가 개발 완료된 애플리케이션의 백엔드 API를 MCP 서버로 노출함.  
Claude Code·Codex 등 MCP 클라이언트가 표준 규칙(`tools/list` → `tools/call`, `resources/read`, `prompts/get`)으로  
애플리케이션 기능을 사용하도록 하는 것이 목적임.

- MCP 명세 2026-07-28(무상태 요청) 기준, MCP Python SDK v2(`MCPServer`, `Client`) 사용
- 백엔드와 별도인 어댑터 서비스(`mcp-server/`)가 백엔드 REST API를 호출 → JAVA·PYTHON 백엔드 모두 동일 적용
- 백엔드·프론트엔드·AI 서비스 코드는 수정하지 않음
- 고급 기능(MRTR·변경 알림·진행률·캐시 힌트)은 설계서에서 필요한 것만 선택. Tasks 확장·폐지 예고 기능 미사용
- 배포는 이 스킬 범위 밖임. 배포 스킬 4종이 `mcp-server-deploy.md`로 함께 배포함 (HTTP 전송 + JWT·OAuth 인증일 때)

## 활성화 조건

사용자가 `/npd:mcp` 호출 시 또는 "MCP 서버 만들기", "앱을 MCP로", "MCP로 노출" 키워드 감지 시.

주의사항: 중간 단계부터 시작할 때도 진행 모드 결정 + [MCP정보] 복원을 위해 Phase 0은 항상 수행.

## 선행 조건

- `/npd:develop` 완료 권장 (`AGENTS.md > ### develop > 마지막 완료` = `Done`)
- 필수 산출물: API 명세 `docs/design/api/*.yaml`, 실행 가능한 백엔드, 테스트 데이터 명세 `docs/develop/test-data.md`
- 로컬 Python 3.11 이상

## 작업 환경 변수 로드

AGENTS.md 파일에서 `## 환경변수` 섹션의 환경변수 로딩.  
로딩 실패 시 사용자에게 `/npd:create`을 먼저 수행하라고 안내하고 종료.

## 에이전트 호출 규칙

| 에이전트 | FQN |
|----------|-----|
| ai-engineer | `npd:ai-engineer:ai-engineer` |
| qa-engineer | `npd:qa-engineer:qa-engineer` |

### 프롬프트 조립

- `{NPD_PLUGIN_DIR}/resources/guides/combine-prompt.md`에 따라  
  AGENT.md + agentcard.yaml + tools.yaml 합치기
- `Agent(subagent_type=FQN, model=tier_mapping 결과, prompt=조립된 프롬프트)` 호출
- tier → 모델 매핑은 `{NPD_PLUGIN_DIR}/gateway/runtime-mapping.yaml` 참조
- 프롬프트에 "`mcp-server/`·`docs/mcp/`·`.mcp.json` 외 파일 수정 금지(백엔드·프론트엔드·AI 서비스 코드 무수정)" 명시

### 서브 에이전트 호출

워크플로우 단계에 `Agent: {agent-name}`이 명시된 경우,  
메인 에이전트는 해당 단계를 직접 수행하지 않고, `{NPD_PLUGIN_DIR}/resources/guides/call-subagent.md`에 따라 서브 에이전트 호출

## 공통 참조 리소스

| 표준 | 경로 |
|------|------|
| 계층 구조 (DIP) | `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md` |
| 주석·docstring | `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md` |
| 테스트코드 | `{NPD_PLUGIN_DIR}/resources/references/standard_testcode.md` + 계층 가이드 §5.8 |

- MCP 서버는 백엔드 스택과 무관하게 Python 표준을 적용함

## 진행상황 업데이트 및 재개

`{PROJECT_DIR}/AGENTS.md`에 각 Phase의 Step 완료 시 저장. 최종 완료 시 `Done`으로 표기.

```md
## 워크플로우 진행상황
### mcp
- 진행 모드: {선택값}
- BACKEND_STACK: {JAVA|PYTHON}
- 전송: {stdio+http|stdio|http}
- 인증: {service-token|jwt|oauth}
- MCP_PORT: {8090}
- 노출: 도구 {N}개, 리소스 {N}개, 프롬프트 {N}개 (Phase 1 승인 후)
- 연동 검증 시도: {N}/3
- 마지막 완료 Phase/Step: {Phase X / Step Y}
```

`### mcp`에 진행상황이 있으면 마지막 완료 Step 이후부터 자동 재개.

### [MCP정보] 블록

Phase 0 / Step 4 완료 후 아래 블록을 조립해 Phase 1 이후 모든 Agent 프롬프트에 포함.

```
[MCP정보]
- ROOT: {ROOT}, 서버 이름: {root}-mcp, 위치: mcp-server/
- BACKEND_STACK: {JAVA|PYTHON}
- 백엔드: {서비스명} http://localhost:{port} (dev-plan 포트 표), ...
- 로그인 API: {경로 또는 없음}, 토큰 필드: {accessToken 등}
- 기존 MCP 서버: {없음 | AI 서비스 MCP: {도구 목록}}
- 전송: {stdio+http|stdio|http}, MCP_PORT: {8090}
- 인증: {A service-token | B jwt | C oauth}
- 산출물 범위: mcp-server/, docs/mcp/, .mcp.json (그 외 수정 금지)
```

## 워크플로우

### 개요

```
Phase 0: 사전 확인 (진행 모드·선행 산출물·정보 복원·전송/인증 선택)
   ↓
Phase 1: MCP 설계 (노출 기능 매핑·고급 기능 선택 → 사용자 승인)
   ↓
Phase 2: 구현 (프로젝트 구성·도구/리소스/프롬프트·인증)
   ↓
Phase 3: 검증 (단위 테스트 → 실제 백엔드 연동 stdio·HTTP)
   ↓
Phase 4: 클라이언트 등록·결과서·완료 보고
```

### Phase 0: 사전 확인

#### Step 1. 진행 모드 선택

<!--ASK_USER-->
{"title":"진행 모드 선택","questions":[
  {"question":"진행 모드를 선택하세요.\n- 단계별 승인: 각 Phase 완료 후 확인\n- 자동 진행: 노출 기능 승인·.env 입력·클라이언트 등록만 질문하고 끝까지 진행","type":"radio","options":["단계별 승인","자동 진행"]}
]}
<!--/ASK_USER-->

#### Step 2. 선행 산출물 확인

- `AGENTS.md > ### develop > 마지막 완료`가 `Done`이 아니면 현재 상태를 알리고 계속 진행 여부 확인
- `docs/design/api/*.yaml`, `docs/develop/test-data.md`가 없으면 `/npd:develop` 안내 후 종료
- `mcp-server/`가 이미 있고 `### mcp` 진행상황이 없으면 덮어쓰지 않고 사용자에게 처리 방법 확인

#### Step 3. 정보 복원

- `BACKEND_STACK`: `AGENTS.md > ### develop > 지원 변수`
- 백엔드 서비스·포트: `docs/develop/dev-plan.md` 포트 표, 루트 `.env.example`
- 로그인 API·토큰 필드: `docs/design/api/*.yaml`의 인증 경로와 응답 스키마
- 기존 MCP 서버: `docs/design/ai-service-design.md` 8절, `*/app/presentation/mcp_server.py` 존재 여부
- `MCP_PORT`: 기본 8090, 포트 표와 겹치면 다음 빈 번호

#### Step 4. 전송·인증 방식 선택 + [MCP정보] 조립

<!--ASK_USER-->
{"title":"MCP 전송·인증 방식","questions":[
  {"question":"MCP 서버 전송 방식을 선택하세요.\n- stdio + HTTP: 로컬 Claude Code는 stdio, 공유·배포는 HTTP (권장)\n- stdio만: 개인 PC 로컬 사용·실습\n- HTTP만: 서버로 띄워 여러 클라이언트가 접속","type":"radio","options":["stdio + HTTP (권장)","stdio만","HTTP만"]},
  {"question":"HTTP 요청 인증 방식을 선택하세요. (stdio는 .env 테스트 계정으로 백엔드 로그인)\n- JWT 전달: 백엔드가 발급한 JWT를 검증 후 백엔드로 그대로 전달 (NPD 표준, 권장)\n- OAuth 2.1: 외부 인가 서버(Keycloak 등) 토큰 검증\n- 인증 없음: 127.0.0.1 로컬 실습 전용","type":"radio","options":["JWT 전달 (권장)","OAuth 2.1","인증 없음 (로컬 실습)"]}
]}
<!--/ASK_USER-->

- 자동 진행 모드에서도 질문함 (보안 결정)
- 원격 배포(배포 스킬 4종) 대상이 되려면 HTTP 전송과 JWT 전달·OAuth 인증이 필요함을 함께 안내
- "stdio만" 선택 시 두 번째 답과 무관하게 인증은 A(service-token)
- "OAuth 2.1" 선택 시 인가 서버 발급자 URL·JWKS URL 보유 여부 확인, 없으면 JWT 전달로 변경 제안
- **POST-ACTION**: [MCP정보] 조립, `{PROJECT_DIR}/AGENTS.md`에 `### mcp` 생성·마지막 완료 Phase/Step 업데이트

---

### Phase 1: MCP 설계 → Agent: ai-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-design.md` ← **필수 로드**
- **CONTEXT**: `[MCP정보]` 블록 포함

#### Step 1. MCP 설계서 작성

- **TASK**: 가이드 절차로 노출 기능(Tools·Resources·Prompts) 매핑, 고급 기능 선택, 전송·인증 기록, 검증 시나리오 작성
- **EXPECTED OUTCOME**: `docs/mcp/mcp-design.md` (가이드 7장 양식, 완료 체크리스트 충족)

#### Step 2. 노출 범위 승인 (스킬 레벨에서 질문)

설계서 2~4장(도구·리소스·프롬프트)과 5장(고급 기능), 7장(제외 API)을 표로 요약해 보여준 뒤 질문.

<!--ASK_USER-->
{"title":"MCP 노출 범위 승인","questions":[
  {"question":"AI 에이전트가 사용할 수 있게 되는 기능 목록입니다.\n도구 {N}개(파괴적 도구 {M}개는 실행 전 사용자 확인), 리소스 {N}개, 프롬프트 {N}개\n이대로 구현할까요?","type":"radio","options":["승인","수정 요청 (추가·제외 항목 입력)"]}
]}
<!--/ASK_USER-->

- 자동 진행 모드에서도 질문함 (노출 범위는 사용자 결정)
- "수정 요청": 입력 내용을 ai-engineer에게 전달해 설계서 수정 후 다시 질문 (최대 3회)
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 노출 개수·마지막 완료 Phase/Step 업데이트

---

### Phase 2: 구현 → Agent: ai-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-dev.md` ← **필수 로드**  
  `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-auth.md` ← **필수 로드** (Step 3)
- **CONTEXT**: `[MCP정보]` 블록, `docs/mcp/mcp-design.md`

#### Step 1. 프로젝트 구성

- **TASK**: 개발 가이드 1~2장: 디렉토리 구조, 가상환경, SDK v2 설치·import 확인, 버전 고정, `.env.example`
- **EXPECTED OUTCOME**: `mcp-server/` 골격, `requirements*.txt`(버전 고정), `from mcp.server.mcpserver import MCPServer` 성공

#### Step 2. 도구·리소스·프롬프트 구현

- **TASK**: 개발 가이드 3~6장: 설정, 포트, 백엔드 어댑터, `build_mcp_server()`, 설계서 5장 고급 기능, bootstrap, `run_mcp.py`
- **EXPECTED OUTCOME**: 설계서 2~4장 전 항목 등록, 개발 가이드 완료 체크리스트 grep 점검 0건

#### Step 3. 인증 구현

- **TASK**: 인증 가이드 3~4장: [MCP정보]의 인증 방식만 `auth.py`에 구현, `Settings`·`.env.example` 필드 추가
- **EXPECTED OUTCOME**: `app/infrastructure/auth.py`, `MCP_AUTH_MODE`로 방식 선택, 시크릿 하드코딩 0건
- **POST-ACTION**: `mcp-server/README.md` 작성(개발 가이드 7장), `{PROJECT_DIR}/AGENTS.md`에 마지막 완료 Phase/Step 업데이트

---

### Phase 3: 검증 → Agent: qa-engineer

- **GUIDE**: `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-test.md` ← **필수 로드** (1~3장)
- **CONTEXT**: `[MCP정보]` 블록, `docs/mcp/mcp-design.md` 8장

#### Step 1. 단위 검증

- **TASK**: 검증 가이드 1장: 가짜 백엔드 주입 `tests/test_mcp_server.py` 작성·실행 (필수 테스트 범위 전체)
- **EXPECTED OUTCOME**: `python -m pytest -q` 전체 통과 (실패 시 ai-engineer가 수정 후 재실행)

#### Step 2. `.env` 준비 (스킬 레벨에서 질문)

`mcp-server/.env.example`의 변수 이름과 각 용도를 보여준 뒤 질문.

<!--ASK_USER-->
{"title":"MCP 서버 .env 입력","questions":[
  {"question":"mcp-server/.env에 아래 값이 필요합니다.\n- 백엔드 URL·포트 (기본값 사용 가능)\n- 테스트 계정 아이디·비밀번호 (stdio, docs/develop/test-data.md 계정)\n- JWT_SECRET (JWT 전달 방식, 백엔드와 같은 값)\n값은 대화에 남기지 말고 파일에 직접 입력하는 것을 권장합니다.","type":"radio","options":["직접 입력 완료","기본값·테스트 계정으로 작성 요청"]}
]}
<!--/ASK_USER-->

- "작성 요청": 루트 `.env`·`docs/develop/test-data.md`의 값으로 `mcp-server/.env`를 작성하고 값은 화면에 출력하지 않음

#### Step 3. 연동 검증

- **사전**: 백킹서비스·백엔드 기동, 테스트 데이터 적재 (가동 중이 아니면 develop 실행 프로파일 기준으로 기동)
- **TASK**: 검증 가이드 2장: `tests/smoke_client.py`에 설계서 8장 시나리오 반영 →  
  stdio(지원 시)·HTTP(지원 시) 실행, HTTP 인증 시 토큰 없음·변조 토큰 거부 확인
- **루프**: 실패 시 검증 가이드 3장으로 원인 분석 → ai-engineer 수정 → 단위·연동 재실행, **최대 3회**  
  (백엔드 코드 수정이 필요하면 즉시 중단하고 사용자 확인)
- **EXPECTED OUTCOME**: 시나리오 전체 PASS, 인증 거부 확인
- **POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`에 연동 검증 시도·마지막 완료 Phase/Step 업데이트

---

### Phase 4: 클라이언트 등록·완료

#### Step 1. Claude Code 등록 (스킬 레벨에서 질문)

<!--ASK_USER-->
{"title":"Claude Code 등록","questions":[
  {"question":"MCP 서버를 Claude Code에 등록할까요?\n- 프로젝트 범위(.mcp.json): 저장소에 포함되어 팀이 함께 사용 (시크릿은 ${환경변수} 참조만)\n- 로컬 범위: 내 PC에서만 사용 (claude mcp add --scope local)\n- 등록 안 함: 등록 방법만 README에 안내","type":"radio","options":["프로젝트 범위 (.mcp.json)","로컬 범위","등록 안 함"]}
]}
<!--/ASK_USER-->

- **Agent**: ai-engineer, **GUIDE**: `mcp-server-test.md` 4장 ← **필수 로드**
- **TASK**: 선택 범위로 등록(기존 `.mcp.json`이 있으면 다른 서버 항목을 보존하고 추가) → `claude mcp list`로 연결 확인
- 사용자에게 새 Claude Code 세션에서 `/mcp` 확인 후 설계서 8장 다중 도구 시나리오를 요청해 보도록 안내하고 결과 확인

#### Step 2. 결과서 작성 → Agent: qa-engineer

- **GUIDE**: `mcp-server-test.md` 5장 ← **필수 로드**
- **TASK**: `docs/mcp/mcp-test-result.md` 작성. 수행하지 못한 검증은 4장 미검증 항목에 사유와 함께 기록

#### Step 3. 완료 보고

```
## MCP 서버 구성 완료

### 서버
- 위치: mcp-server/ (MCP Python SDK v2 {버전}, 명세 2026-07-28)
- 노출: 도구 {N}개, 리소스 {N}개, 프롬프트 {N}개 (설계서: docs/mcp/mcp-design.md)
- 전송: {stdio / Streamable HTTP http://127.0.0.1:{MCP_PORT}/mcp}, 인증: {방식}

### 검증
- 단위: {N} passed / 연동: 시나리오 {N}건 {PASS/FAIL} (docs/mcp/mcp-test-result.md)

### 사용
- 실행: cd mcp-server && python run_mcp.py (MCP_TRANSPORT=streamable-http로 HTTP)
- Claude Code: {등록 범위}, 확인: claude mcp list
- 미검증 항목: {목록 또는 없음}

### 배포
- 전송에 HTTP가 있고 인증이 JWT 전달·OAuth면 /npd:deploy, /npd:deploy-compose, /npd:cicd, /npd:cicd-compose가
  MCP 서버를 함께 배포함 (resources/guides/mcp/mcp-server-deploy.md)
- stdio만 또는 인증 없음이면 배포 대상에서 제외됨
```

**POST-ACTION**: `{PROJECT_DIR}/AGENTS.md`의 `### mcp`를 `Done`으로 표기. 커밋은 사용자 확인 후 수행

---

## MUST 규칙

| # | 규칙 |
|---|------|
| 1 | `<!--ASK_USER-->` 발견 시 AskUserQuestion 도구를 호출할 것 (텍스트 출력 금지). Phase 0 / Step 4, Phase 1 / Step 2, Phase 3 / Step 2, Phase 4 / Step 1은 자동 진행 모드에서도 질문 |
| 2 | `Agent: {agent-name}`이 명시된 Phase는 메인 에이전트가 직접 수행 금지. 프롬프트 조립 규칙에 따라 서브에이전트 호출 |
| 3 | 가이드가 명시된 Step은 해당 가이드를 **반드시 Read로 로드한 뒤** 절차 수행 |
| 4 | MCP Python SDK v2(`mcp.server.mcpserver.MCPServer`, `mcp.Client`)만 사용. v1 API(`FastMCP`, `ClientSession`) 사용 금지 |
| 5 | 폐지 예고 기능(Sampling, Roots, `ctx.info`·`ctx.log` Logging, 구형 HTTP+SSE)과 Tasks 확장 사용 금지 |
| 6 | 수정 범위는 `mcp-server/`, `docs/mcp/`, `.mcp.json`으로 한정. 백엔드·프론트엔드·AI 서비스 코드 수정 금지 |
| 7 | 토큰·비밀번호·키 값을 코드·문서·로그·`.mcp.json`·커밋·대화 출력에 기록 금지 (`.env`에만, `.mcp.json`은 `${변수}` 참조) |
| 8 | 권한(역할·소유권) 검사는 백엔드에 위임. MCP 서버는 토큰 유효성만 확인 |
| 9 | stdio 전송에서 stdout 출력 금지 (로그는 stderr) |
| 10 | 연동 검증 실패 시 수정·재실행 **최대 3회**. 수행하지 못한 검증을 통과로 보고하지 않음 |

## 완료 조건

- [ ] Phase 0 완료 (진행 모드, 선행 산출물 확인, 전송·인증 결정, `[MCP정보]` 조립)
- [ ] Phase 1 완료 (`docs/mcp/mcp-design.md` 작성, 노출 범위 사용자 승인)
- [ ] Phase 2 완료 (`mcp-server/` 구현, SDK 버전 고정, 인증 구현, README 작성)
- [ ] Phase 3 완료 (단위 테스트 전체 통과, 연동 시나리오 전체 PASS 또는 미검증 사유 기록)
- [ ] Phase 4 완료 (클라이언트 등록 또는 미등록 선택, 결과서 작성, 완료 보고, `### mcp` `Done` 표기)

## 검증 프로토콜

1. `cd mcp-server && python -c "from mcp.server.mcpserver import MCPServer"` 성공, `requirements.txt`에 `mcp` 버전 고정
2. `python -m pytest -q` 전체 통과
3. `grep -rnE "fastmcp|ClientSession|ctx\.(info|log|debug|warning|error)\(|print\(" mcp-server/app/` 결과 0건
4. `grep -rn "httpx\|app.infrastructure" mcp-server/app/presentation/` 결과 0건
5. 설계서 2~4장 도구·리소스·프롬프트 이름 = `tests/smoke_client.py` 출력의 목록
6. 이번 실행으로 변경된 파일(`git status --short` 실행 전후 비교)이 `mcp-server/`, `docs/mcp/`, `.mcp.json`, `AGENTS.md`뿐임
7. `.mcp.json`(존재 시)에 `Bearer ` 뒤 리터럴 토큰 없음 (`${...}` 참조만)
8. `claude mcp list`에서 `{root}-mcp` 연결됨 (등록 선택 시)
