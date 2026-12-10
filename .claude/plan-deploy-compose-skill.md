# deploy-compose 스킬 신설 계획 (VM 1대 docker compose 실습 배포)

## 1. 배경 및 목표

### 1.1 현재 상태
- `/npd:deploy`는 이미지 레지스트리 푸시 → VM 컨테이너 검증 → K8s 배포 → VM Nginx(Web Server) 프록시까지  
  수행하는 운영형 흐름 하나만 제공
- 실습 환경에서는 레지스트리·K8s 클러스터·Ingress 준비 비용이 커서 배포 실습의 진입 장벽이 됨

### 1.2 목표
- 신규 스킬 `/npd:deploy-compose`: VM 1대에 docker compose 하나로 백킹서비스·백엔드·프론트엔드·AI·웹서버(nginx)를  
  모두 배포하고 브라우저로 접속 가능한 상태까지 완료
- `/npd:deploy`(K8s)와 `/npd:cicd` 흐름은 변경하지 않음 (회귀 없음)
- 기존 가이드(Dockerfile 작성, VM 준비, 소스 동기화, 백킹서비스)는 복사하지 않고 참조로 재사용
- Java·Python 백엔드(`BACKEND_STACK`) 모두 지원

### 1.3 별도 스킬로 정한 이유 (검토 결과 요약)
- 최종 상태가 다름: K8s 배포는 레지스트리·클러스터·Ingress·Probe가 핵심, compose 배포는 단일 compose 파일과  
  웹서버 컨테이너가 핵심. 통합 시 거의 모든 Phase에 배포 대상 분기가 생기고 스택 분기와 곱해짐
- 운영형 K8s 흐름·cicd 연계(`deployment/k8s/` 전제)에 영향 없음
- 실습생에게 짧고 목적이 분명한 진입점 제공

---

## 2. 재사용 자산과 신규 작성 범위

### 2.1 재사용 (참조, 일부 표시만 추가)

| 자산 | 재사용 범위 | 필요한 수정 |
|------|------------|------------|
| `deploy/phase0-deploy-mode.md` | 진행 모드(단계별 승인/자동) 선택 | 없음 (스킬명 언급 시 범용 표현 확인) |
| `deploy/deploy-pre-setup.md` | 1-4~1-7 (VM 생성 안내·ssh config·SSH 테스트·OS Update·Docker) | 없음 (필요한 절만 로드) |
| `deploy/vm-git-sync.md` | 소스 동기화·`.env` 전송·산출물 커밋 | 없음 |
| `deploy/build-image-{back,front,ai}.md` | Dockerfile·`.dockerignore` 작성 절 | 레지스트리 절에 "사용 시만" 표시 |
| `deploy/backing-service/backing-service-container.md` | 백킹서비스 정의·health check·재구성 | 없음 |
| `deploy/run-container-*.md` | 환경변수 추출 규칙, 백킹서비스 호스트 치환, Python 마이그레이션 | 없음 (규칙만 참조) |
| `deploy/deploy-k8s-back.md` | 서비스별 API 경로 산정 규칙(Ingress path 규칙) | 없음 (nginx location 산정에 같은 규칙 사용) |
| `develop/conditional-branching-protocol.md` | `BACKEND_STACK` IF 블록 처리 | 없음 |

### 2.2 신규 작성

| 파일 | 내용 |
|------|------|
| `skills/deploy-compose/SKILL.md` | 오케스트레이션 스킬 (Phase 0~5) |
| `commands/deploy-compose.md` | 슬래시 명령 진입점 (`commands/deploy.md`와 같은 형식) |
| `resources/guides/deploy-compose/compose-stack-setup.md` | 통합 `docker-compose.yml`·`.env` 작성, 빌드·기동·검증 |
| `resources/guides/deploy-compose/compose-webserver.md` | nginx 게이트웨이 컨테이너 설정(경로 라우팅, 선택 SSL), 프론트엔드 런타임 설정 |

---

## 3. 결정 사항 (권장안, 승인 필요)

| # | 항목 | 권장안 | 대안 |
|---|------|--------|------|
| C1 | 스킬 이름 | `deploy-compose` (`/npd:deploy-compose`) | `deploy-lab`, `deploy-vm` |
| C2 | 이미지 공급 | VM에서 `docker compose build`로 직접 빌드(레지스트리 불필요) | 레지스트리 푸시 후 pull |
| C3 | 산출물 위치 | `deployment/compose/`(compose 파일·nginx conf), Dockerfile은 `deployment/container/` 공유 | 루트 compose 확장 |
| C4 | 웹서버 | nginx 컨테이너 1개를 유일한 외부 진입점으로 사용(80, SSL 시 443), 다른 서비스는 포트 비공개 | VM 호스트에 nginx 설치 |
| C5 | 라우팅 | 단일 오리진 경로 라우팅: `/` → 프론트엔드, API 경로 → 각 백엔드·AI 서비스 | 서브도메인(`api.{도메인}`) 분리 |
| C6 | 프론트엔드 API 주소 | `runtime-env.js` HOST를 웹서버 외부 주소로 설정, 볼륨 마운트 | 빌드 시 고정 |
| C7 | SSL | 기본 HTTP(VM IP). 도메인 입력 시 certbot 인증서 발급 후 nginx에 마운트(선택) | 항상 SSL |
| C8 | 기동 순서 | 백킹 `healthcheck` + 앱 `depends_on` 조건, Python 마이그레이션은 1회성 서비스 | 수동 순차 기동 |
| C9 | 개발용 compose와 관계 | 프로젝트 루트 `docker-compose.yml`(개발용, mock·ai 프로파일)은 변경하지 않고 별도 파일로 작성 | 루트 파일에 배포 프로파일 추가 |
| C10 | 진행상황 | `AGENTS.md > ### deploy-compose` 섹션에 별도 기록, `/npd:deploy`와 독립 | `### deploy` 공유 |

- C2 근거: 실습에서 레지스트리 계정·인증 준비가 가장 큰 진입 장벽. VM 1대이므로 빌드 위치 = 실행 위치
- C5 근거: 같은 오리진으로 호출하므로 CORS 설정이 필요 없고, 도메인 없이 VM IP만으로 접속 가능.  
  경로 산정은 K8s Ingress path 규칙(`deploy-k8s-back.md`)과 같은 방식(Java: `@RequestMapping`, Python: 라우터 prefix)
- C8 근거: 컨테이너 기동 순서와 마이그레이션 1회 실행을 compose 기능만으로 보장  
  (`depends_on` 조건: 백킹은 `service_healthy`, 마이그레이션은 `service_completed_successfully`)
- C10 근거: 두 배포 방식의 상태가 섞이지 않게 함. cicd는 `### deploy`(K8s)만 참조하므로 영향 없음

---

## 4. 스킬 흐름 (`skills/deploy-compose/SKILL.md`)

| Phase / Step | 내용 | 가이드 |
|--------------|------|--------|
| Phase 0 | 진행 모드 선택, `BACKEND_STACK` 결정(deploy 스킬과 같은 판별 순서) | `deploy/phase0-deploy-mode.md` |
| Phase 1 | VM 준비: VM 생성 안내 → ssh config → SSH 테스트 → OS Update·Docker | `deploy-pre-setup.md` 1-4~1-7 (Docker 절만) |
| Phase 2 / Step 1 | 배포 정보 수집: VM IP, 접속 방식(HTTP/도메인+SSL), 외부 포트, 서비스 목록 확인 | `compose-stack-setup.md` |
| Phase 2 / Step 2 | Dockerfile 작성(없으면): 백엔드·프론트·AI | `build-image-*.md`의 Dockerfile 작성 절 (푸시 제외) |
| Phase 2 / Step 3 | compose·`.env`·nginx conf·`runtime-env.js` 작성 | `compose-stack-setup.md`·`compose-webserver.md` |
| Phase 3 / Step 1 | 산출물 커밋 → VM 소스 동기화 + `.env` 전송 | `deploy/vm-git-sync.md` |
| Phase 3 / Step 2 | VM에서 `docker compose build` → `up -d` → 상태·health 확인 | `compose-stack-setup.md` |
| Phase 3 / Step 3 | (도메인 선택 시) SSL 인증서 발급·적용 → nginx 재기동 | `compose-webserver.md` |
| Phase 4 | 외부 접속 검증: 브라우저 주소로 프론트 화면·대표 API·AI `/health` 확인 | `compose-stack-setup.md` |
| Phase 5 | 완료 보고: 접속 주소, 컨테이너 목록, 운영 명령(로그·재기동·중지·재배포) | - |

- 에이전트: devops-engineer (deploy와 동일한 프롬프트 조립 규칙)
- MUST 규칙: K8s·레지스트리 관련 절차 수행 금지, 외부 공개 포트는 웹서버만, 시크릿은 `.env`로만 전달(이미지·compose에 하드코딩 금지)

---

## 5. 신규 가이드 상세

### 5.1 compose-stack-setup.md
- **입력**: 개발 산출물(서비스 디렉토리, 실행 프로파일 `.run/*.run.xml`, AI `.env` 키), 루트 개발용 `docker-compose.yml`의 백킹서비스 정의
- **서비스 목록 산정**: 백엔드는 deploy 가이드 규칙 재사용(JAVA: `settings.gradle`, PYTHON: Python 실행 구성 디렉토리), 프론트·AI는 디렉토리
- **compose 구성 규칙**
  - 백킹서비스: 개발용 정의를 가져오되 외부 포트 비공개, 볼륨 영속화, `healthcheck` 필수
  - 백엔드·AI: `build: { context: ../.., dockerfile: deployment/container/Dockerfile-*, args: { PROJECT_FOLDER: ... } }`,  
    환경변수는 실행 프로파일·`.env`에서 가져와 `env_file` + `environment`로 지정, 백킹서비스 호스트는 compose 서비스명으로 치환
  - PYTHON 백엔드 DB 서비스: `{서비스명}-migrate` 1회성 서비스(`python -m alembic upgrade head`) + 본 서비스 `depends_on` 조건
  - 프론트엔드: `runtime-env.js` 볼륨 마운트
  - 자원 제한: 서비스별 `mem_limit` 권장값과 VM 권장 사양 산정표(서비스 수 기준)
  - 재기동 정책: `restart: unless-stopped`
- **실행·검증**: `docker compose config`(문법) → `build` → `up -d` → `ps`(healthy) → 서비스별 health → 실패 시 `logs`
- **운영 명령**: 재배포(`git pull` 후 `up -d --build`), 개별 재기동, 중지(`down`, 볼륨 보존), 초기화(`down -v`, 데이터 삭제 경고)
- **출력**: `docs/deploy-compose/compose-result.md`

### 5.2 compose-webserver.md
- nginx 공식 이미지 + `deployment/compose/nginx/default.conf` 마운트
- location 규칙: `/` → 프론트엔드(컨테이너 8080), 백엔드·AI API 경로 → 각 서비스(`proxy_pass http://{서비스명}:{포트}`),  
  경로 산정은 Ingress path 규칙과 동일, 긴 LLM 응답 대비 AI 경로 `proxy_read_timeout`·SSE 버퍼링 해제
- `runtime-env.js`: 서비스별 HOST를 웹서버 외부 주소로 설정(C6)
- SSL(선택): 도메인(실습은 `{IP}.nip.io` 가능) 입력 시 certbot 인증서 발급 → 인증서 볼륨 마운트 → 443 server 블록·80→443 리다이렉트
- 검증: `curl -I http://{VM.IP}/`, 대표 API 경로 응답, AI `/health`

---

## 6. 기존 파일 수정 (최소)

| 파일 | 수정 |
|------|------|
| `build-image-back.md`, `build-image-front.md`, `build-image-ai.md` | 레지스트리 로그인·푸시 절 첫머리에 "deploy-compose에서는 생략" 한 줄 |
| `skills/help/SKILL.md` | 명령 목록·흐름에 `/npd:deploy-compose`(실습용 VM 단일 배포) 추가 |
| `README.md` | 스킬 목록에 추가, deploy와의 차이 한 줄 |
| `.claude-plugin/plugin.json` | 버전 갱신 여부는 커밋 시 결정(이번 작업 범위 외) |

---

## 7. 범위 외

| 항목 | 내용 |
|------|------|
| CI/CD | compose 배포용 파이프라인(예: 푸시 시 VM에서 `up -d --build`)은 후속 과제 |
| 다중 VM·고가용성 | 실습용 단일 VM 전제. 운영 배포는 `/npd:deploy` 사용 |
| 백업·모니터링 | 볼륨 백업, 로그 수집은 안내 수준만 |

---

## 8. 작업 순서

1. 신규 가이드 2종 작성(§5) — 스킬이 참조하는 규칙의 기준
2. `skills/deploy-compose/SKILL.md`, `commands/deploy-compose.md` 작성(§4)
3. 기존 파일 최소 수정(§6)
4. 검증(§9)

---

## 9. 검증 방법

| # | 시나리오 | 확인 내용 |
|---|----------|-----------|
| 1 | 샘플 compose(DB·Python 백엔드+마이그레이션·정적 프론트·nginx) 로컬 기동 | `config` 통과, 기동 순서·마이그레이션 1회, 전부 healthy |
| 2 | 1의 nginx 경유 접속 | `/` 프론트 응답, API 경로 프록시 응답, 웹서버 외 포트 비공개 |
| 3 | 스킬 문서 점검 | Phase·가이드 참조 경로 존재, deploy·cicd 파일 미변경(§6 표시 외) |
| 4 | 마크다운 규칙 | CRLF, 명사체, 120자, 줄바꿈 스페이스 |
