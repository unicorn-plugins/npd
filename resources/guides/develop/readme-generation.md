# README.md 생성 가이드

## 목적

개발 완료된 프로젝트의 README.md를 자동 생성한다.
기존 산출물(개발 계획서, 아키텍처 정의서, API 명세, docker-compose 등)에서 정보를 추출하여
프로젝트 루트에 표준 README.md를 작성한다.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 종합 개발 계획서 | `docs/develop/dev-plan.md` | 서비스 개요, 핵심 기능, 서비스 목록 추출 |
| HighLevel 아키텍처 | `docs/design/high-level-architecture.md` | 기술 스택, 아키텍처 다이어그램, 시스템 구성도 추출 |
| API 명세 | `docs/design/api/*.yaml` | 서비스별 주요 엔드포인트 요약 |
| 환경변수 템플릿 | `./.env.example` | 필요 환경변수 목록 |
| 브라우저 테스트 최종 보고서 | `docs/develop/test/final-report.md` | 테스트 결과 요약, 잔여 이슈/개선사항 추출 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| README 파일 | `README.md` |

## 방법론

### 작성 원칙

- **산출물 기반**: 모든 내용은 기존 산출물에서 추출하며, 임의로 생성하지 않는다
- **실행 가능**: 시작하기 섹션은 복사-붙여넣기만으로 서비스를 기동할 수 있어야 한다
- **간결성**: 각 섹션은 핵심만 기술하고, 상세 내용은 docs/ 하위 문서로 링크한다
- **프론트엔드 실행**: `tools/run-frontend.py`가 플랫폼을 자동 감지하므로 플랫폼별 분기 불필요

### 정보 추출 순서

#### 1. 프로젝트 개요 추출

`docs/develop/dev-plan.md`에서:
- 서비스명
- 한 줄 소개
- 핵심 기능 목록 (bullet)

#### 2. 기술 스택 추출

`docs/design/high-level-architecture.md`의 기술스택 섹션에서:
- 백엔드 (언어, 프레임워크, 빌드 도구)
- 프론트엔드 (프레임워크, 상태관리, 스타일링)
- AI 서비스 (해당 시: 프레임워크, LLM 제공자)
- 인프라 (DB, Cache, MQ, 컨테이너)

#### 3. 시작하기 정보 추출

`./.env.example`에서:
<!-- IF BACKEND_STACK == JAVA -->
- 사전 요구사항 (Java, Node.js, Docker 등 — 기술스택에서 유추)
<!-- ELIF BACKEND_STACK == PYTHON -->
- 사전 요구사항 (Python, Node.js, Docker 등 — 기술스택에서 유추)
<!-- ENDIF -->
- 환경변수 설정 방법 (`.env.example` → `.env` 복사 후 값 입력)

`./docker-compose.yml`에서:
- 백킹서비스 기동 명령

실행 프로파일에서:
- 백엔드 서비스 기동 명령

프론트엔드 프로젝트에서:
- 프론트엔드 기동 명령 (`tools/run-frontend.py` 사용)

`docs/develop/test-data.md`에서:
- 테스트 데이터 적재 명령, 테스트 계정 표 (로컬 전용 표시)

#### 4. API 엔드포인트 요약

`docs/design/api/*.yaml`에서:
- 서비스별 엔드포인트 테이블 (Method, Path, 설명)
- 전체를 나열하지 않고 서비스당 주요 5개 이내로 요약
- 상세는 `docs/design/api/` 링크로 안내

#### 5. 아키텍처 요약

`docs/design/high-level-architecture.md`에서:
- 시스템 구성도 (Mermaid 다이어그램이 있으면 그대로 삽입)
- 없으면 서비스 간 관계를 텍스트로 간략 기술

#### 6. 테스트 결과 추출

> **조건**: `docs/develop/test/final-report.md` 파일이 존재할 때만 이 단계를 수행한다.
> 파일이 존재하지 않으면 (Step 5 미수행 시) 테스트 결과 섹션 전체를 출력에서 제외한다.

`docs/develop/test/final-report.md`에서:
- 최종 판정 (PASS / FAIL)
- 총 TC 수 및 PASS율
- 잔여 이슈 (Known Issues) — 있을 경우만
- 잔여 개선사항 (Known Improvements) — 있을 경우만
- Final Report 및 상세 레포트 파일 링크

## 출력 형식

```markdown
# {서비스명}

> {한 줄 소개}

## 주요 기능

- {기능 1}
- {기능 2}
- ...

## 기술 스택

| 영역 | 기술 |
|------|------|
<!-- IF BACKEND_STACK == JAVA -->
| 백엔드 | {Java 17, Spring Boot 3.x, Gradle} |
<!-- ELIF BACKEND_STACK == PYTHON -->
| 백엔드 | {Python 3.11, FastAPI, SQLAlchemy, Alembic} |
<!-- ENDIF -->
| 프론트엔드 | {React 18, TypeScript, Tailwind CSS} |
| AI 서비스 | {Python 3.11, FastAPI, LangChain} |
| 데이터베이스 | {PostgreSQL 16} |
| 캐시 | {Redis 7} |
| 컨테이너 | {Docker Compose} |

## 시작하기

### 로컬 수행

#### 사전 요구사항

<!-- IF BACKEND_STACK == JAVA -->
- Java {version}
- Node.js {version}
- Docker & Docker Compose
- Python {version} (AI 서비스 해당 시)
<!-- ELIF BACKEND_STACK == PYTHON -->
- Python {version}
- Node.js {version}
- Docker & Docker Compose
- 백엔드 서비스별 의존성 설치: 각 `{service-name}/`에서 `python -m venv .venv` 후 `.venv`에 설치  
  (`pip install -e .` 또는 `poetry install` + `virtualenvs.in-project true`, run-backend.py가 `.venv` Python 사용)
<!-- ENDIF -->

#### 실행

```bash
# 1. 백킹서비스 기동
docker compose up -d

# 2. 백엔드 서비스 기동
python3 tools/run-backend.py --config-dir . --delay 5

# 3. AI 서비스 기동 (해당 시)
docker compose --profile ai up -d

# 4. 테스트 데이터 초기화·적재 (로컬 전용, 다시 실행하면 초기 상태로 복원)
python3 test-data/load.py

# 5. 프론트엔드 기동
python3 tools/run-frontend.py start --background   # 백그라운드 시작
python3 tools/run-frontend.py status                # 상태 확인
```
  
#### 중지

```bash
# 프론트엔드 중지
python3 tools/run-frontend.py stop

# 백엔드 서비스 중지
python3 tools/run-backend.py --stop

# 백킹서비스 + AI 서비스 중지
docker compose down
```

#### 테스트 계정 (로컬 전용)

| 아이디 | 비밀번호 | 역할 | 용도 |
|--------|----------|------|------|
| {docs/develop/test-data.md 1장의 계정} | {로컬 전용 값} | {역할} | {용도} |

## 테스트 결과
<!-- 이 섹션은 docs/develop/test/final-report.md가 존재할 때만 포함한다. 미존재 시 섹션 전체를 제외한다. -->

| 항목 | 결과 |
|------|------|
| 전체 TC | {X}개 PASS / {X}개 |
| 브라우저 E2E | PASS |
| PO 제품 검증 | Critical/Major 0건 |
| SP 제품 검증 | Critical/Major 0건 |

**상세 보고서**: [Final Report](docs/develop/test/final-report.md)

{잔여 이슈가 있을 경우에만}
### Known Issues
| # | 심각도 | 설명 |
|---|--------|------|
| 1 | Minor | {설명} |

{잔여 개선사항이 있을 경우에만}
### Known Improvements
| # | 관점 | 설명 |
|---|------|------|
| 1 | PO | {설명} |

> 상세 테스트 레포트: [docs/develop/test/](docs/develop/test/)

## 라이선스

This project is proprietary and confidential.
```

## 품질 기준

### 완료 체크리스트
- [ ] `README.md`가 프로젝트 루트에 생성됨
- [ ] 프로젝트 소개 및 주요 기능이 dev-plan.md 기반으로 작성됨
- [ ] 기술 스택이 high-level-architecture.md 기반으로 정확하게 나열됨
- [ ] 프로젝트 구조가 실제 디렉토리와 일치
- [ ] 시작하기 섹션의 명령이 실제 실행 가능
- [ ] 환경변수 목록이 .env.example과 일치
- [ ] API 엔드포인트가 API 명세와 일치
- [ ] AI 서비스 섹션은 해당 시에만 포함
- [ ] 프론트엔드 기동/중지 명령이 `tools/run-frontend.py`를 사용함
- [ ] 테스트 결과 섹션이 final-report.md 기반으로 작성됨 (해당 시)
- [ ] Known Issues/Improvements가 final-report.md와 일치 (해당 시)
- [ ] Final Report 링크가 정상 동작 — 상대 경로 (해당 시)

## 주의사항

- 기존 `README.md`가 있으면 덮어쓰지 말고 사용자에게 확인할 것
- docs/ 하위 문서 링크는 상대 경로 사용
- Mermaid 다이어그램 삽입 시 ```mermaid 코드 블록 사용
- .env 파일의 실제 값(비밀번호, API 키 등)을 README에 포함하지 않을 것
- AI 서비스가 없는 프로젝트는 관련 섹션을 모두 제외할 것
