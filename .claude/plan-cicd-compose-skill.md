# cicd-compose 스킬 신설 계획 (VM 1대 docker compose 자동 배포)

## 1. 배경 및 목표

### 1.1 현재 상태
- `/npd:deploy-compose`: VM 1대에 게이트웨이(nginx) + 전체 서비스를 docker compose로 수동 배포  
  (재배포 = VM에서 `git pull` → JAVA는 `docker compose run --rm jar-builder` → `docker compose up -d --build`)
- `/npd:cicd`: K8s 전제 (Jenkins 또는 GitHub Actions CI + SonarQube + ArgoCD + 매니페스트 레포),  
  Phase 1에서 Jenkins·SonarQube·ArgoCD를 클러스터에 설치

### 1.2 목표
- `main` 브랜치 push 시 GitHub Actions가 테스트 후 VM의 compose 스택을 자동 재배포
- CI 도구는 GitHub Actions만 사용, SonarQube 연동 없음
- Jenkins·SonarQube·ArgoCD·K8s 등 추가 설치 없음 (deploy-compose가 준비한 VM·Docker만 사용)
- `BACKEND_STACK`(JAVA | PYTHON) 모두 지원

### 1.3 별도 스킬로 정한 이유 (재검토 결과)

| 기준 | cicd에 통합 | 별도 스킬 `/npd:cicd-compose` |
|------|------------|------------------------------|
| 재사용 가능한 단계 | Phase 0 일부(진행 모드)만 공유. Phase 1 도구 설치, Phase 2 매니페스트 레포·ArgoCD, Phase 3 템플릿 21종이 모두 K8s 전용 | 필요한 단계만 정의 |
| 분기 복잡도 | 모든 Phase에 "compose면 생략" 분기 추가, `[실행정보]` 템플릿 7종에 compose 조합 추가 | 분기 없음 |
| 선행 조건 | `### deploy`(K8s) 필수 → compose 프로젝트는 Phase 0에서 중단됨 | `### deploy-compose` 필수 |
| 회귀 위험 | 방금 Python 지원을 넣은 cicd 가이드 11개를 다시 수정 | 기존 파일은 안내 문구만 추가 |
| 일관성 | - | deploy ↔ deploy-compose 분리와 같은 구조 (deploy-compose ↔ cicd-compose) |

- 결론: **별도 스킬** 권장. 공유 자산(GitHub Actions 문법·테스트 명령)은 cicd 가이드를 참조만 함

---

## 2. 재사용 자산과 신규 작성 범위

### 2.1 재사용 (참조만, 수정 없음)

| 자산 | 활용 |
|------|------|
| deploy-compose 산출물 (`deployment/compose/`, VM의 `~/workspace/{ROOT}`, 미추적 `env/`·`.env`) | 배포 대상 그대로 사용 |
| `AGENTS.md > ### deploy-compose` (VM_HOST, PUBLIC_URL, BACKEND_STACK, ACCESS_MODE) | Phase 0 정보 복원 |
| `deploy-actions-cicd-back.md`의 테스트 단계 (JAVA `setup-java`·Gradle, PYTHON 서비스별 venv·pytest) | 테스트 job 작성 참고 (Sonar 부분 제외) |
| `vm-git-sync.md` | VM 저장소 위치·Private 저장소 처리 참고 |

### 2.2 신규 작성

| 파일 | 내용 |
|------|------|
| `skills/cicd-compose/SKILL.md` | 오케스트레이터 (Phase 0~4) |
| `commands/cicd-compose.md` | 슬래시 명령 진입점 (`commands/deploy-compose.md`와 같은 형식) |
| `resources/guides/cicd-compose/compose-cicd-setup.md` | 배포 전용 SSH 키, GitHub Secrets·Variables, VM 접근 조건 |
| `resources/guides/cicd-compose/compose-cicd-pipeline.md` | workflow 템플릿(`BACKEND_STACK` 분기), VM 배포 스크립트, 결과서 |

### 2.3 기존 파일 수정 (안내만)

| 파일 | 변경 |
|------|------|
| `skills/cicd/SKILL.md` | 선행 조건에 "`### deploy-compose`만 있으면 `/npd:cicd-compose` 안내 후 종료" 1줄 |
| `skills/deploy-compose/SKILL.md` | 완료 보고의 다음 단계에 `/npd:cicd-compose` 안내 |
| `skills/help/SKILL.md`, `README.md` | 명령 표·사용 순서에 `/npd:cicd-compose` 추가 |

---

## 3. 결정 사항 (권장안, 승인 필요)

| # | 항목 | 권장안 | 대안 |
|---|------|--------|------|
| D1 | 스킬 구성 | 별도 스킬 `/npd:cicd-compose` (§1.3) | cicd에 모드 추가 |
| D2 | 이미지 빌드 위치 | **VM에서 빌드** (`docker compose up -d --build`, 레지스트리 없음) | Actions에서 빌드 → GHCR 푸시 → VM pull |
| D3 | VM 접근 방식 | **GitHub 호스팅 러너 → SSH** (배포 전용 키) | VM에 self-hosted 러너 설치 |
| D4 | 소스 반영 | VM에서 `git fetch` → `git merge --ff-only`, 배포 커밋이 `github.sha`와 같은지 확인 | `git reset --hard` |
| D5 | Private 저장소 인증 | job의 `GITHUB_TOKEN`(contents: read)을 SSH 표준입력으로 전달, `http.extraHeader`로 1회 사용 | VM에 PAT 저장, 배포 키(Deploy key) 등록 |
| D6 | 배포 게이트 | 빌드 검증 실패 시 배포 중단, 테스트는 `TEST_MODE`(기본 `false`)로 선택 (`skip_checks`로 생략) | 테스트 필수 |
| D7 | 검증 범위 | 빌드: JAVA `assemble`, PYTHON·AI `compileall`, 프론트 `npm run build` / true면 + 테스트 | 백엔드만 |
| D8 | 배포 완료 판정 | VM: `docker compose up -d --build --wait --wait-timeout 300`, 러너: `{PUBLIC_URL}` 스모크 테스트 | `ps` 확인만 |
| D9 | 동시 실행 | `concurrency: compose-deploy` (`cancel-in-progress: false`, 순차 배포) | 최신만 배포 |
| D10 | 롤백 | 잘못된 커밋을 `git revert` 후 push → 파이프라인이 재배포 (GitOps 방식, 결과서에 안내) | 자동 롤백 |
| D11 | 환경파일 | CI는 `env/`·`.env`를 다루지 않음. 변경 시 deploy-compose 방식(로컬 수정 → scp) 유지 | GitHub Secrets에서 생성 |
| D12 | 워크플로우 파일 | `.github/workflows/compose-cicd.yaml` 1개 (test job → deploy job) | 서비스 유형별 파일 분리 |

- D2 근거
  - deploy-compose의 "레지스트리 미사용" 원칙·산출물(compose `build`, `jar-builder`)을 그대로 사용 → 추가 설정 없음
  - GHCR 방식은 compose 파일을 `image:` 기준으로 바꾸고 VM에 레지스트리 로그인이 필요해 deploy-compose 산출물과 어긋남
  - 단점: 빌드 부하가 VM에 걸림 (deploy-compose의 VM 사양 산정에 빌드 여유가 이미 포함됨)
- D3 근거
  - VM에 추가 설치 없음, 러너 관리 불필요, 저장소 공개 여부와 무관하게 안전 (self-hosted 러너는 공개 저장소에서 외부 PR 코드 실행 위험)
  - 전제: VM 보안그룹(방화벽)에서 SSH(22) 인바운드를 GitHub 러너 IP에 허용해야 함  
    (GitHub 러너 IP가 고정되지 않아 실습에서는 `0.0.0.0/0` 허용이 현실적 → 키 인증 전용·비밀번호 로그인 금지 확인)
  - 22 포트 개방이 불가하면 대안(self-hosted 러너)을 가이드에 부록으로 안내
- D4 근거: VM 직접 수정 금지(deploy-compose 규칙)를 강제. VM에 로컬 변경이 있으면 실패로 드러남(`reset --hard`는 조용히 덮어씀)
- D5 근거: 토큰이 job 종료 시 만료되고 VM 디스크·`.git/config`·원격 명령줄에 남지 않음. 공개 저장소도 같은 방식으로 동작
- D8: `--wait`은 healthcheck가 있는 서비스는 healthy, 없는 서비스는 running까지 대기 (Compose 공식 문서 확인).  
  PYTHON `-migrate` 1회성 서비스·`profiles` 서비스 처리 방식은 구현 시 검증 (§9)

---

## 4. 스킬 흐름 (`skills/cicd-compose/SKILL.md`)

| Phase / Step | 내용 | 사용자 입력 |
|--------------|------|------------|
| 0 / 1 | 진행 모드 선택 (단계별 승인 / 자동 진행) | 선택 |
| 0 / 2 | `### deploy-compose` 복원 (`마지막 완료` = Done 확인, 아니면 `/npd:deploy-compose` 안내 후 종료) | - |
| 0 / 3 | 사전 확인: `gh auth status`(저장소 admin 권한), `git remote`, VM SSH 접속, VM 스택 `docker compose ps` | - |
| 0 / 4 | 서비스 유형 감지 (compose 파일의 서비스 + `BACKEND_STACK`) → `[실행정보]` 조립 | - |
| 1 / 1 | 배포 전용 SSH 키 생성 (로컬 `~/.ssh/{ROOT}-cicd`, ed25519, 암호 없음) → VM `authorized_keys`에 공개키 추가 | - |
| 1 / 2 | VM 22 포트 외부 허용 확인 (Cloud별 보안그룹 안내) | 확인 |
| 1 / 3 | GitHub Secrets·Variables 등록 (`gh secret set`, `gh variable set`) | 등록 승인 |
| 2 / 1 | workflow·배포 스크립트 작성 (`compose-cicd-pipeline.md`) | - |
| 2 / 2 | 로컬 검증 (`actionlint` 가능 시, `bash -n`, YAML 파싱) | - |
| 3 / 1 | 커밋·push → 첫 실행 감시 (`gh run watch`) | - |
| 3 / 2 | 실패 시 원인 분석·수정·재실행 (최대 3회) | - |
| 4 / 1 | 결과서 `docs/cicd-compose/compose-cicd-result.md` 작성·커밋, 완료 보고 | - |

- 진행상황: `AGENTS.md > ## 워크플로우 진행상황 > ### cicd-compose`  
  (진행 모드, BACKEND_STACK, VM_HOST, PUBLIC_URL, WORKFLOW_FILE, 마지막 완료 Phase/Step)
- 에이전트: devops-engineer (Phase 1~3), Phase 0·4는 스킬 레벨
- MUST 규칙
  - SonarQube·Jenkins·ArgoCD·K8s 관련 설치·설정·단계 금지
  - workflow에 시크릿 하드코딩 금지, `StrictHostKeyChecking=no` 금지 (`VM_KNOWN_HOSTS` 사용)
  - CI에서 `env/`·`.env` 생성·수정 금지 (D11)
  - `docker compose down -v` 등 데이터 삭제 명령 금지
  - deploy-compose 산출물(compose·nginx·Dockerfile) 수정이 필요하면 사용자 확인 후 별도 커밋

---

## 5. 신규 가이드 상세

### 5.1 compose-cicd-setup.md (Phase 1)
- 배포 전용 키
  - `ssh-keygen -t ed25519 -N "" -C "{ROOT}-cicd" -f ~/.ssh/{ROOT}-cicd` (이미 있으면 재사용)
  - 공개키를 VM `~/.ssh/authorized_keys`에 중복 없이 추가 (기존 접속 키로 SSH)
  - 개인키는 GitHub Secret으로만 사용, 저장소·문서에 기록 금지
- GitHub Secrets·Variables

| 이름 | 종류 | 값 |
|------|------|----|
| `VM_SSH_KEY` | Secret | 배포 전용 개인키 |
| `VM_KNOWN_HOSTS` | Secret | `ssh-keyscan -t ed25519 {VM.IP}` 결과 (호스트 키 고정) |
| `VM_HOST` | Variable | VM 공인 IP |
| `VM_USER` | Variable | VM 사용자 (`### deploy-compose`·`~/.ssh/config`) |
| `VM_APP_DIR` | Variable | `~/workspace/{ROOT}` |
| `PUBLIC_URL` | Variable | `### deploy-compose > PUBLIC_URL` |

- VM 접근 조건: Cloud별 보안그룹·NSG·방화벽 규칙에서 22 허용 방법, `PasswordAuthentication no` 확인 명령
- 부록: 22 포트를 열 수 없을 때 self-hosted 러너 방식 요약 (공개 저장소에서는 비권장)

### 5.2 compose-cicd-pipeline.md (Phase 2~4)
- workflow 골격 (`.github/workflows/compose-cicd.yaml`)
  - 트리거: `push`(main, `paths` 포함 목록: 서비스·공통 모듈·빌드 파일·`deployment/**`·workflow·참조 경로,  
    `'!**/*.md'`), `workflow_dispatch`(`skip_checks`)
  - `permissions: contents: read`, `concurrency` (D9)
  - `test` job: 변경과 무관하게 전체 테스트 (단순성 우선)

| 대상 | JAVA | PYTHON |
|------|------|--------|
| 백엔드 | `setup-java`(JDK 버전) + `./gradlew test` | `setup-python` + 서비스별 venv `pip install -e ".[dev]"` + `pytest` |
| AI 서비스 | 스택 무관: poetry/pip 분기 후 `pytest` (cicd AI 가이드 규칙) | 동일 |
| 프론트엔드 | `setup-node` + `npm ci` + 빌드 명령 (Next.js·Vite 등 package.json 기준) | 동일 |

  - `deploy` job (`needs: test`, `environment: production`)
    1. `~/.ssh`에 `VM_SSH_KEY`·`VM_KNOWN_HOSTS` 기록 (권한 600)
    2. `ssh` 표준입력으로 토큰 전달 → VM에서 `git fetch` + `merge --ff-only` + HEAD = `github.sha` 확인
    3. VM에서 `bash deployment/compose/scripts/deploy.sh` 실행
    4. 러너에서 스모크 테스트: `{PUBLIC_URL}/` 200, `/runtime-env.js` 200, 백엔드 prefix 경로 5xx 아님
- VM 배포 스크립트 `deployment/compose/scripts/deploy.sh`
  - `set -euo pipefail`, `docker compose config -q`
  - JAVA: `docker compose run --rm jar-builder`
  - `docker compose up -d --build --remove-orphans --wait --wait-timeout 300`
  - 실패 시 `docker compose ps` + 비정상 서비스 로그 마지막 100줄 출력 후 종료 코드 1
  - 성공 시 `docker image prune -f` (디스크 확보, 볼륨은 건드리지 않음)
  - 수동 실행 가능 (VM에서 직접 재배포할 때도 같은 스크립트 사용)
- 결과서 템플릿: 실행 URL, 소요 시간, 단계별 결과, Secrets 목록(값 제외), 롤백 방법(D10), 운영 명령
- 트러블슈팅: SSH 타임아웃(22 차단), `Host key verification failed`, `Not possible to fast-forward`,  
  `--wait` 타임아웃, 디스크 부족, Gradle·pip 의존성 다운로드 실패

---

## 6. 범위 외

| 항목 | 내용 |
|------|------|
| SonarQube·Jenkins·ArgoCD | 요청에 따라 제외 |
| 다중 환경(dev/staging/prod) | VM 1대 단일 환경만 지원 |
| 무중단 배포 | 재생성 중 짧은 중단 허용 (실습 범위) |
| 자동 롤백 | D10의 revert 방식만 안내 |
| 이미지 레지스트리 | D2 대안으로만 기록 |

---

## 7. 작업 순서

1. `skills/cicd-compose/SKILL.md`, `commands/cicd-compose.md` 작성
2. `compose-cicd-setup.md` → `compose-cicd-pipeline.md` 작성
3. 기존 파일 안내 추가 (§2.3)
4. 로컬 검증 (§9 1~4)
5. edumng 실 VM 검증 (§9 5, 사용자 승인 후)

- 1과 2는 내용이 맞물려 순차 진행, 3은 병렬 가능

---

## 8. 산출물 (대상 프로젝트)

| 산출물 | 경로 | git 추적 |
|--------|------|---------|
| workflow | `.github/workflows/compose-cicd.yaml` | O |
| VM 배포 스크립트 | `deployment/compose/scripts/deploy.sh` | O |
| 결과서 | `docs/cicd-compose/compose-cicd-result.md` | O |
| 배포 전용 키 | 로컬 `~/.ssh/{ROOT}-cicd`, VM `authorized_keys` | X |
| GitHub Secrets·Variables | 저장소 설정 | - |

---

## 9. 검증 방법

| # | 시나리오 | 확인 내용 |
|---|----------|-----------|
| 1 | workflow 템플릿 (JAVA·PYTHON) | `actionlint`(가능 시) 또는 YAML 파싱, `run` 스크립트 `bash -n` |
| 2 | `deploy.sh`를 로컬 Docker의 샘플 compose 스택에 실행 | `--wait` 성공, healthcheck 실패 서비스가 있으면 종료 코드 1·로그 출력 |
| 3 | PYTHON 샘플(`-migrate` 1회성 서비스 포함)에 `up --wait` | 1회성 서비스 `Exited (0)`일 때 `--wait` 성공 여부 확인 (실패 시 대기 대상 서비스 지정 방식으로 변경) |
| 4 | 토큰 전달 방식 | VM `.git/config`·셸 기록에 토큰 미기록 (`grep` 확인) |
| 5 | edumng + trekking 실 VM (승인 필요) | push → 테스트 → 배포 → 스모크 통과, 실패 커밋 push 시 배포 중단, revert로 복구 |
| 6 | 수정한 마크다운 | CRLF, 명사체·120자·줄바꿈 스페이스 규칙 |

- 5번은 VM 22 포트 외부 개방, GitHub Secrets 등록, 배포 키 추가, edumng 커밋·push를 수반하므로 실행 전 사용자 승인
