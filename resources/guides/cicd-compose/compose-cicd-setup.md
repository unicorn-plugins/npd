# Compose CI/CD 배포 접근 설정 가이드

> 본 가이드는 `skills/cicd-compose/SKILL.md`의 Phase 1에서 호출됨.  
> GitHub Actions 러너가 VM에 SSH로 접속해 배포할 수 있도록 배포 전용 키·네트워크·Secrets를 준비하는 절차를 정의.

## 목적

- 배포 전용 SSH 키로 러너 → VM 접속 (개인 접속 키·Cloud 키를 GitHub에 올리지 않음)
- VM 호스트 키를 고정해 중간자 공격 방지 (`StrictHostKeyChecking=no` 미사용)
- workflow가 읽을 값을 GitHub Secrets·Variables로 등록

## 입력

| 항목 | 출처 |
|------|------|
| `{ROOT}`, `{VM.HOST}`, `{VM.IP}`, `{VM.USERID}`, `{PUBLIC_URL}` | `[CICD정보]` |
| `{org}/{repo}` | `[CICD정보] > GITHUB_REPO` |

## 출력

| 산출물 | 위치 | 비고 |
|--------|------|------|
| 배포 전용 키 | 로컬 `~/.ssh/{ROOT}-cicd`, `~/.ssh/{ROOT}-cicd.pub` | git 미추적, 저장소 밖 |
| VM 공개키 등록 | VM `~/.ssh/authorized_keys` | 1줄 추가 |
| GitHub Secrets | `VM_SSH_KEY`, `VM_KNOWN_HOSTS` | 값은 출력·기록 금지 |
| GitHub Variables | `VM_HOST`, `VM_USER`, `VM_APP_DIR`, `PUBLIC_URL` | |

---

## Step 1. 배포 전용 SSH 키 생성·등록

### 1-1. 키 생성 (이미 있으면 재사용)

```bash
KEY=~/.ssh/{ROOT}-cicd
[ -f "$KEY" ] || ssh-keygen -t ed25519 -N "" -C "{ROOT}-cicd" -f "$KEY"
```

- 암호 없는 키 (러너에서 비대화식 사용), 이 키는 배포 용도로만 사용
- Windows PowerShell에서는 `-N '""'`로 빈 암호 전달

### 1-2. VM에 공개키 추가 (중복 방지)

기존 접속 설정(`ssh {VM.HOST}`)으로 접속해 추가.

```bash
PUB=$(cat ~/.ssh/{ROOT}-cicd.pub)
ssh {VM.HOST} "mkdir -p ~/.ssh && chmod 700 ~/.ssh && touch ~/.ssh/authorized_keys && \
  chmod 600 ~/.ssh/authorized_keys && (grep -qxF '$PUB' ~/.ssh/authorized_keys || echo '$PUB' >> ~/.ssh/authorized_keys)"
```

### 1-3. 새 키로 접속 테스트

```bash
ssh -i ~/.ssh/{ROOT}-cicd -o IdentitiesOnly=yes -o BatchMode=yes {VM.USERID}@{VM.IP} 'echo ok && docker compose version'
```

- `ok`와 compose 버전 출력 시 성공
- `permission denied (docker)`: VM 사용자가 `docker` 그룹에 없음 → deploy-compose Phase 1의 Docker 설치 절 재확인

---

## Step 2. VM 접근 조건

### 2-1. SSH(22) 인바운드 허용

GitHub 호스팅 러너의 IP는 고정되지 않으므로 22 포트를 전체(`0.0.0.0/0`)에 허용해야 함.  
SKILL.md Phase 1 / Step 2에서 사용자가 직접 설정·확인.

| Cloud | 설정 위치 |
|-------|----------|
| AWS | EC2 > 인스턴스 > 보안 탭 > 보안 그룹 > 인바운드 규칙 편집 > SSH, 소스 `0.0.0.0/0` |
| Azure | VM > 네트워킹 > 인바운드 포트 규칙 추가 > 대상 포트 22, 원본 `Any` |
| GCP | VPC 네트워크 > 방화벽 > 규칙 만들기 > TCP 22, 소스 IPv4 범위 `0.0.0.0/0`, 대상 태그 = VM 태그 |

### 2-2. 키 인증 전용 확인 (자동 확인)

```bash
ssh {VM.HOST} 'sudo sshd -T 2>/dev/null | grep -iE "^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin)"'
```

- 기대값: `passwordauthentication no`, `kbdinteractiveauthentication no`, `permitrootlogin no`(또는 `prohibit-password`)
- `passwordauthentication yes`이면 사용자에게 보고하고 변경 여부 확인  
  (변경: `/etc/ssh/sshd_config.d/`에 `PasswordAuthentication no` 추가 후 `sudo systemctl reload ssh`)

### 2-3. 러너 관점 접속 확인

22 포트가 외부에 열렸는지 로컬이 아닌 외부 기준으로 확인할 방법이 없으므로, Phase 3 첫 실행의  
SSH 단계 성공으로 최종 확인함. 타임아웃이면 2-1 설정 재확인.

---

## Step 3. GitHub Secrets·Variables 등록

SKILL.md Phase 1 / Step 3에서 사용자 승인 후 실행. 저장소 경로는 `-R {org}/{repo}`로 고정.

### 3-1. Secrets

```bash
gh secret set VM_SSH_KEY -R {org}/{repo} < ~/.ssh/{ROOT}-cicd
ssh-keyscan -t ed25519 {VM.IP} 2>/dev/null | gh secret set VM_KNOWN_HOSTS -R {org}/{repo}
```

- `ssh-keyscan` 결과가 비면 22 포트 차단 또는 IP 오류 → 등록 중단
- 호스트 키 확인: `ssh-keygen -lf <(ssh-keyscan -t ed25519 {VM.IP} 2>/dev/null)` 지문이  
  로컬 `~/.ssh/known_hosts`의 지문(`ssh-keygen -F {VM.IP} -l`)과 같은지 대조

### 3-2. Variables

```bash
gh variable set VM_HOST    -R {org}/{repo} --body "{VM.IP}"
gh variable set VM_USER    -R {org}/{repo} --body "{VM.USERID}"
gh variable set VM_APP_DIR -R {org}/{repo} --body "workspace/{ROOT}"
gh variable set PUBLIC_URL -R {org}/{repo} --body "{PUBLIC_URL}"
```

- `VM_APP_DIR`은 VM 홈 기준 상대경로 (`~` 미사용, 원격 셸에서 `$HOME/$VM_APP_DIR`로 사용)

### 3-3. 확인

```bash
gh secret list -R {org}/{repo}
gh variable list -R {org}/{repo}
```

- `viewerPermission`이 `ADMIN`이 아니면 위 명령이 403으로 실패 → 저장소 관리자에게 3-1·3-2 명령 전달  
  (개인키 값은 메신저 등으로 전달하지 않고 관리자가 직접 생성하도록 1-1부터 안내)

---

## 품질 기준

- [ ] 배포 전용 키로 `BatchMode=yes` 접속 성공, VM에서 `docker compose` 실행 가능
- [ ] VM 비밀번호 로그인 비활성 확인
- [ ] Secrets 2개, Variables 4개 등록, 값이 화면·파일·커밋에 남지 않음
- [ ] `VM_KNOWN_HOSTS` 지문이 기존 접속 기록과 일치

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| `Permission denied (publickey)` | 공개키 미등록, 사용자명 오류 | 1-2 재실행, `VM_USER` 확인 |
| `ssh-keyscan` 결과 없음 | 22 포트 차단 또는 IP 오류 | 2-1 확인, `VM_HOST` 확인 |
| `HTTP 403` (`gh secret set`) | 저장소 admin 권한 없음 | 관리자에게 등록 요청 |
| VM 재생성 후 `Host key verification failed` | 호스트 키 변경 | 3-1의 `VM_KNOWN_HOSTS` 재등록 |

---

## 부록. 22 포트를 열 수 없을 때 (self-hosted 러너)

- VM에 GitHub Actions self-hosted 러너를 설치하면 VM → GitHub 방향(443 아웃바운드)만 사용
- 설치: 저장소 Settings > Actions > Runners > New self-hosted runner 안내 명령을 VM에서 실행, 서비스 등록(`svc.sh install`)
- workflow 변경: `deploy` job의 `runs-on: [self-hosted, linux]`, SSH 단계 대신 `$HOME/{VM_APP_DIR}`에서 직접 실행
- **공개 저장소 비권장**: 외부 포크의 PR이 러너에서 코드를 실행할 수 있음 (Private 저장소에서만 사용)
- 본 스킬의 기본 흐름이 아니므로 사용자 요청 시에만 적용
