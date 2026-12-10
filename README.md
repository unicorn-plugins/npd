# NPD — New Product Development

> 사람과 AI가 협업하여 새로운 프로젝트의 기획-설계-개발-배포 전 과정을 지원하는 Claude Code 플러그인

---

## 개요

NPD는 PO·서비스기획자·아키텍트·도메인전문가·AI엔지니어·백엔드·프론트엔드·QA·DevOps 등 9개 전문가 AI 에이전트가 협업하여
새로운 소프트웨어 제품의 전체 개발 수명주기를 지원하는 플러그인임.

MVP 주제를 입력하면 도메인 전문가 에이전트를 자동 생성하고,
모노레포 기반 프로젝트 구조를 생성하며, 기획→설계→개발→배포 전 과정을 AI와 함께 수행함.

**주요 기능:**
- MVP 주제 입력 시 도메인 전문가(`domain-expert-{서비스명}`) 에이전트 자동 동적 생성
- 복수 서비스 병행 개발 시 서비스별 독립 domain-expert 관리 (서비스별 프로젝트 디렉토리에 생성)
- Spring Boot 또는 Python(FastAPI) 백엔드 + 모노레포 패턴 기반 프로젝트 구조 자동 생성
- GitHub 레포 자동 생성 (`create_repo` 도구 연동)
- 기획 단계: 상위기획→도메인검토→기획구체화→기술검토→AI기회발굴→유저스토리 순 6개 산출물 자동 생성
- 설계 단계: 아키텍처→논리설계→시퀀스→API→클래스/데이터→AI연동 설계 7개 산출물
- 개발 단계: 공통모듈→DB→백엔드→프론트→AI기능→테스트 순 구현
- 배포 단계: Docker 빌드→컨테이너 검증→K8s 배포→CI/CD 파이프라인 자동 구성
- MCP 단계: 개발한 애플리케이션 API를 MCP 서버(Python SDK v2, MCP 2026-07-28)로 노출하고 Claude Code에 등록  
  (HTTP 전송·JWT/OAuth 인증이면 deploy·deploy-compose·cicd·cicd-compose가 MCP 서버를 함께 배포)

---

## 설치
1.아래 링크에서 Claude Desktop, Claude Code CLI, Git Client 설치      
<a href="https://github.com/unicorn-plugins/npd/blob/main/resources/guides/setup/prepare.md" target="_blank">설치 가이드 보기</a>   

2.작업 공간 디렉토리 작성     
프로젝트들을 모아 놓은 상위 작업 공간 'workspace'를 작성    

```
cd ~
mkdir workspace
```

3.NPD플러그인 레포지토리 Clone     
```
cd workspace
git clone https://github.com/unicorn-plugins/npd 
```

4.NPD플러그인 설치     
```
cd npd
claude plugin marketplace add ./
claude plugin install npd@npd
```

---

## 업그레이드

```bash
claude plugin update npd@npd
```

---

## 사용법

### 권장 사용 순서

```
0. /npd:prepare  → 로컬 개발 환경 사전준비 (기본 프로그램, Claude Code + OMC 설치 안내)
2. /npd:create   → 새 프로젝트 생성 (디렉토리 생성 + AGENTS.md 생성 + GitHub 레포)
3. /npd:plan     → 기획 단계 (PO·서비스기획자·아키텍트·도메인전문가·AI엔지니어 협업)
4. /npd:design   → 설계 단계 (아키텍트·AI엔지니어 협업)
5. /npd:develop  → 개발 단계 (백엔드·프론트엔드·AI엔지니어·QA 협업)
6. /npd:deploy   → 배포 단계 (DevOps 엔지니어)
6. /npd:deploy-compose → 실습용 배포 단계 (VM 1대 docker compose, deploy 대안)
7. /npd:cicd     → CI/CD 파이프라인 구축 단계 (DevOps 엔지니어)
7. /npd:cicd-compose → 실습용 CI/CD 단계 (GitHub Actions → VM docker compose, deploy-compose 후 cicd 대안)
(선택) /npd:mcp → 개발 완료 후 애플리케이션 API를 MCP 서버로 노출 (AI 엔지니어·QA, 배포 단계 전에 수행하면 함께 배포)
```

### 명령어 목록

| 명령어 | 설명 |
|--------|------|
| `/npd:prepare` | 로컬 개발 환경 사전준비 (기본 프로그램, Claude Code + OMC 설치 안내) |
| `/npd:help` | 이 도움말 출력 |
| `/npd:create` | 새 프로젝트 생성 (디렉토리 생성 + AGENTS.md 생성 + GitHub 레포) |
| `/npd:plan` | 기획 단계 AI 협업 (PO·서비스기획자·아키텍트·도메인전문가·AI엔지니어) |
| `/npd:design` | 설계 단계 AI 협업 (아키텍트·AI엔지니어) |
| `/npd:develop` | 개발 단계 AI 협업 (백엔드·프론트엔드·AI엔지니어·QA) |
| `/npd:deploy` | 수동 배포 단계 AI 협업 (DevOps 엔지니어) |
| `/npd:deploy-compose` | 실습용 배포: VM 1대에 docker compose로 웹서버·전체 서비스 배포 (레지스트리·K8s 불필요) |
| `/npd:cicd` | 자동 배포 단계 AI 협업 (DevOps 엔지니어) |
| `/npd:cicd-compose` | 실습용 CI/CD: GitHub Actions로 빌드 검증(테스트 선택) 후 VM 1대 docker compose 자동 재배포 (SonarQube·Jenkins·ArgoCD 불필요) |
| `/npd:mcp` | 애플리케이션 API를 MCP 서버로 노출: 설계·구현(Python SDK v2)·검증·Claude Code 등록 (develop 완료 후) |
| `/npd:design-physical-architecture` | 물리 아키텍처 설계 |

### 시작 하기
1.개발할 프로젝트 디렉토리 생성    
```
cd ~/workspace   
mkdir {project directory} 
cd {project directory}
```
2.Claude Desktop 실행   
플러그인을 인식시키기 위해 Claude Desktop이 이미 실행되어 있다면    
완전 종료(상단 맨 왼쪽 메뉴에서 파일 > 종료) 후 재시작 하세요.             
    
3.로컬 개발 환경 사전준비 체크 
```
/npd:prepare
```

1. 프로젝트 초기화 명령 수행    
```
/npd:create
```

5.기획-설계-개발-배포 스킬 수행    
이후 각 단계 명령어를 실행하여 작업 수행      
  
---

## 에이전트 구성

| 에이전트 | Tier | 담당 단계 | 역할 |
|----------|------|----------|------|
| `orchestrator` | HIGH | 전체 | 단계 전환 판단, 에이전트 간 핸드오프 |
| `product-owner` | HIGH | 기획 | 비즈니스 가치 판단, MVP 범위 정의 |
| `service-planner` | MEDIUM | 기획 | 사용자 경험 설계, 유저스토리 작성 |
| `architect` | HIGH | 기획·설계 | 아키텍처 설계, 기술 실현 가능성 검토 |
| `domain-expert` | HIGH | 기획 | 도메인 특화 지식 (plan의 MVP정의 시 동적 생성) |
| `ai-engineer` | HIGH | 기획·설계·개발·MCP | AI/ML 기회 발굴 및 구현, MCP 서버 설계·구현 |
| `backend-developer` | MEDIUM | 개발 | Spring Boot 또는 Python(FastAPI) 백엔드 개발 |
| `frontend-developer` | MEDIUM | 개발 | 프론트엔드 개발 |
| `qa-engineer` | MEDIUM | 개발·MCP | 테스트 및 버그 리포트, MCP 서버 검증 |
| `devops-engineer` | MEDIUM | 배포 | Docker·K8s·CI/CD |

---

## 워크플로우 
각 이미지를 새로운 탭에 열어 확대하여 보십시오.  

- [사전준비 체크](docs/workflow-images/01.prepare.png)
- [프로젝트 초기화](docs/workflow-images/02.create.png)
- [기획](docs/workflow-images/03.plan.png)
- [설계](docs/workflow-images/04.design.png)
- 개발: 
  - [전체](docs/workflow-images/05.develop.png)
  - [개발키트(설계서 요약) 생성](docs/workflow-images/05.develop-1.devkit.png)
  - [개발키트 생성](docs/workflow-images/05.develop-2.prepare.png)
  - [백엔드/프론트엔드/AI 개발 및 단위 테스트](docs/workflow-images/05.develop-3.dev.png)
  - [백엔드/프론트엔드/AI 통합 및 시스템 테스트](docs/workflow-images/05.develop-4.integration.png)
  - [E2E 테스트 및 완료](docs/workflow-images/05.develop-5.test.png)
- [수동배포](docs/workflow-images/06.deploy.png)
- 자동배포: 
  - [전체](docs/workflow-images/07.cicd.png)
  - [도구셋업](docs/workflow-images/07.cicd-1.setup_tools.png)
  - [매니페스트 레포지토리 생성](docs/workflow-images/07.cicd-2.manifest_repo.png)
  - [파이프라인 개발](docs/workflow-images/07.cicd-3.pipeline.png)

---

## 라이선스

MIT License — Copyright (c) 2026 Unicorn Inc.
