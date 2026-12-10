# develop 스킬 Python 백엔드·AI 구조·MCP 2026-07-28 반영 수정 계획

## 1. 배경 및 목표

### 1.1 선행 작업 (design 단계, 완료)
- design 스킬에 `BACKEND_STACK`(Java/Spring Boot | Python/FastAPI) 선택 추가, `AGENTS.md > ### design`에 기록
- Python 백엔드·AI 서비스 설계 표준을 Layered Architecture (DIP)로 통일  
  (`python-layered-architecture-guide.md`, `python-comment-guide.md`)
- AI 서비스 구조를 `app/{domain, application, infrastructure, presentation}` + `bootstrap.py`로 변경
- AI 서비스 설계 가이드의 MCP 설계를 MCP 2026-07-28 개정판 기준으로 변경

### 1.2 문제
- develop 스킬·가이드가 백엔드를 Spring Boot + Gradle로 전제함  
  → Python으로 설계한 산출물이 개발 단계에서 Spring으로 구현되거나 단계가 실패함
- AI 서비스 개발 가이드가 평면 구조(`routers/`, `services/`, `clients/`)로 되어 있어 설계(Layered + DIP)와 불일치
- MCP 구현 가이드가 SDK v1(`FastMCP`, `mcp[cli]`, `mcp dev`) 기준으로 되어 있어 설계(2026-07-28, SDK v2)와 불일치

### 1.3 목표
- `BACKEND_STACK`=PYTHON이면 백엔드 환경 구성·API 구현·AI 연동·실행·테스트가 Python으로 진행됨
- `BACKEND_STACK`=JAVA이면 현재 동작·산출물을 그대로 유지(회귀 없음)
- AI 서비스 구현 구조를 설계와 같은 Layered(DIP)로 변경(스택과 무관)
- MCP 구현을 2026-07-28 개정판·SDK v2 기준으로 변경

---

## 2. 분석 결과

### 2.1 develop 스킬 구조
- Phase 0 사전 설정 → Phase 1 환경 구성(개발 키트 컴파일·백엔드·백킹서비스·프론트·AI·실행 프로파일)  
  → Phase 2 병렬 개발 → Phase 3 통합 연동·API 테스트 → Phase 4 브라우저 테스트·제품 검증 → Phase 5 완료
- **조건 분기 장치 보유**: 가이드 안의 `<!-- IF VAR == VALUE -->` 블록과 지원 변수(PLATFORM·MOCK 등)  
  → `BACKEND_STACK`을 지원 변수로 추가하면 같은 장치로 분기 가능
- **플랫폼별 가이드 분리 선례**: 프론트엔드는 `*-react.md` / `*-vue.md` / `*-flutter.md`로 파일을 나눠 선택

### 2.2 파일별 Java 종속도 (키워드 출현 수 기준)

| 구분 | 파일 | 종속 내용 | 종속도 |
|------|------|----------|--------|
| 스킬 | `skills/develop/SKILL.md` | 공통 참조(Java 주석·패키지 표준), 기술스택 기록, Step 산출물 경로, `./gradlew` | 중 |
| 백엔드 | `backend-env-setup.md` | Gradle Wrapper·멀티모듈·Version Catalog·`application.yml`·공통 모듈 (파일 전체) | 높음 |
| 백엔드 | `backend-api-dev.md` | JPA 엔티티·Service·Controller·JUnit·이벤트 발행(Spring Cloud Stream) (파일 전체) | 높음 |
| 백엔드 | `backend-ai-integration.md` | resilience4j·`AiServiceClient.java`·통합 테스트 (파일 전체) | 높음 |
| 백엔드 | `run-profile.md` | IntelliJ Gradle 실행 프로파일 XML (파일 전체) | 높음 |
| 도구 | `resources/tools/customs/general/run-backend.py` | `.run.xml` 파싱 후 `./gradlew {svc}:bootRun` 실행 | 높음 |
| 백킹 | `backing-rdb-setup.md` | JDBC Driver·Hibernate Dialect·Gradle 의존성·JPA ddl-auto | 중 |
| 백킹 | `backing-nosql-setup.md` | Spring Data MongoDB 설정 | 낮음 |
| 백킹 | `backing-mq-setup.md` | Spring Cloud Stream binder | 중 |
| 테스트 | `test-api.md` | `@RestController` grep, `./gradlew clean build`, JPA 스키마 확인 | 중 |
| 계획 | `dev-plan.md` | 공통 컴포넌트 표(BaseEntity.java 등), 기술스택 표(Java·Spring·Gradle) | 중 |
| 문서 | `readme-generation.md` | 사전 요구사항·기술스택 표기 | 낮음 |
| 인증 | `oauth-guide.md` | 3장 백엔드 구현이 Spring Security 전용 | 높음(해당 시) |
| 프론트 | `frontend-integration-{react,vue,flutter}.md` | 백엔드 엔드포인트 grep(`*.java`), CORS 확인(SecurityConfig.java) | 낮음 |
| 무관 | `backing-service-setup.md`, `design-contract-compile.md`, `test-browser-*.md` 등 | 언어 중립 | 없음 |

### 2.3 AI 서비스 가이드 불일치
| 파일 | 현재 | 설계(변경 후) |
|------|------|---------------|
| `ai-service-env-setup.md` 2단계 | `main.py`, `config.py`, `routers/` 등 평면 구조 | `app/` 4계층, `bootstrap.py`, `run_*.py` |
| `ai-service-dev.md` 2~7단계 | `models/`, `clients/`, `prompts/`, `services/`, `routers/` | 계층별 모듈 + 포트 구현 어댑터 (§5.6) |
| `ai-service-dev.md` 5.1~5.8단계 | `conversation/`, `rag/`, `external/`, `db/` 등 | application 포트 + infrastructure 어댑터 |
| `SKILL.md` Phase 2 / Step 3 | 산출물 `{service-name}/models/`, `clients/`, `routers/` 등 | 계층 경로로 변경 |

### 2.4 MCP 불일치 (`ai-service-dev.md` 5.5단계, 체크리스트)
| 현재 (SDK v1) | 변경 기준 (2026-07-28, SDK v2) |
|---------------|-------------------------------|
| `from mcp.server.fastmcp import FastMCP` | `MCPServer` (`mcp.server.mcpserver`), 클라이언트는 `Client` |
| `mcp_server/server.py` 독립 폴더 | `app/presentation/mcp_server.py` (업무 로직은 application 서비스 호출) |
| `mcp dev`, `mcp install` CLI 실행 | `mcp.run(transport="stdio")` 또는 `transport="streamable-http"`(단일 `/mcp` 경로) |
| `pip install "mcp[cli]"` | SDK v2 설치 방법은 구현 시 공식 문서로 확인 |
| 세션·initialize 전제 | 무상태 요청, `server/discover`(SDK 처리) |
| 없음 | 캐시 힌트(`cache_hints`), MRTR `requestState` 보호 키, 토큰 검증기, 진행률·로그 옵트인 |
| 체크리스트 "Claude 연동 테스트" | `Client`로 `tools/list`·`call_tool`·`read_resource`·`get_prompt` 검증, `is_error` 처리 확인 |

### 2.5 연관 에이전트·레퍼런스
- `agents/backend-developer`: 설명·역할이 "Spring Boot·Gradle 전문가"로 고정 → Python 백엔드 수행 시 역할 충돌
- `agents/ai-engineer`, `agents/qa-engineer`: 언어 종속 표현 없음
- 공통 참조 표준: `standard_comment.md`는 Java 예제 중심(31회), `standard_package_structure.md`는 Java 전용,  
  `standard_testcode.md`는 언어 중립

---

## 3. 결정 사항 (권장안, 승인 필요)

| # | 항목 | 권장안 | 대안 |
|---|------|--------|------|
| D1 | 스택 분기 방식 | 지원 변수 `BACKEND_STACK`(JAVA / PYTHON) 추가, design의 `AGENTS.md` 기록값을 판별 소스로 사용 | develop에서 다시 질문 |
| D2 | 가이드 구성 | 파일 전체가 Java인 4종은 `*-python.md` 파일 신설(프론트 플랫폼별 분리와 같은 방식), 나머지는 IF 블록 | 모든 파일에 IF 블록 |
| D3 | Python 백엔드 프로젝트 구성 | 서비스별 독립 프로젝트 `{service-name}/` (pyproject.toml + `app/` 계층), 공통 모듈 없음 | 공통 패키지 공유(모노레포) |
| D4 | Python 의존성·가상환경 도구 | AI 서비스 가이드의 기존 방식(pyproject.toml, poetry 또는 pip)과 통일 | uv 등 새 도구 도입 |
| D5 | Python DB 접근 | SQLAlchemy + Alembic (AI 가이드 5.8단계 기존 방식 재사용), infrastructure Repository 어댑터 | 드라이버 직접 사용 |
| D6 | 실행 프로파일·실행기 | `run-backend.py`를 Gradle·Python 겸용으로 확장, `.run/*.run.xml` 경로 유지 | Python 전용 실행기 |
| D7 | AI 서비스 구조 | 스택과 무관하게 Layered(DIP)로 개편 | 기존 평면 구조 유지 |
| D8 | MCP | SDK v2·2026-07-28 기준으로 5.5단계 재작성 | 기존 유지 |
| D9 | 에이전트 | `backend-developer`를 Java·Python 겸임으로 확장(설명·역할 문구) | Python 전용 에이전트 신설 |
| D10 | OAuth (Python) | `oauth-guide.md`에 FastAPI 백엔드 구현 절 추가(IF 블록) | OAuth 사용 프로젝트는 Java만 지원 |

- D1 근거: design에서 이미 선택·기록하므로 재질문 불필요. 값이 없으면(이전 버전 프로젝트) HighLevel 6.1.1에서 판별 후 질문
- D2 근거: Java 4종은 파일 전체가 Gradle·Spring이라 IF 블록이면 문서가 두 배가 되고 가독성이 떨어짐
- D3 근거: design 클래스 설계 규칙("각 서비스는 import 없이 자기 `application/models.py`에 공통 규약 정의")과 일치
- D6 근거: `test-api.md`, `dev-complete.md`, `readme-generation.md`, deploy 가이드가 `run-backend.py` 명령을 그대로 사용 가능
- 라이브러리 선정(재시도·서킷브레이커, FastAPI OAuth, PyCharm 실행 구성 XML 형식, MCP SDK v2 설치)은  
  구현 시 공식 문서(context7)로 확인 후 확정

---

## 4. 공통 규칙

### 4.1 지원 변수 추가 (`conditional-branching-protocol.md`)

| 변수 | 가능한 값 | 판별 소스 | 결정 시점 |
|------|-----------|-----------|----------|
| BACKEND_STACK | JAVA, PYTHON | design 기록값 → 없으면 `high-level-architecture.md` 6.1.1 | Phase 0 시작 시 |

- 값 매핑: `Java/Spring Boot` → `JAVA`, `Python/FastAPI` → `PYTHON`
- AI 서비스 관련 가이드(`ai-service-*.md`)는 `BACKEND_STACK`과 무관하게 Python 규칙 적용

### 4.2 Python 서비스 공통 표준
- 아키텍처·테스트: `python-layered-architecture-guide.md` (§3 구조, §5 계층별 작성, §5.8 테스트, §7 점검)
- 주석: `python-comment-guide.md` (모듈·공개 클래스·공개 함수·포트 docstring 필수, 명사체)
- 정적 점검: Python 가이드 §7.1 금지 import 점검 명령, 타입 검사(mypy 또는 pyright), docstring 점검(ruff D1xx)

---

## 5. 파일별 수정 계획

### 5.1 skills/develop/SKILL.md

| 위치 | 현재 | 변경 |
|------|------|------|
| 공통 참조 리소스 | Java 주석·패키지 표준 고정 | `BACKEND_STACK`별 표준 분기(design `common-principles.md` 표 참조), AI 서비스는 Python 표준 |
| 조건 분기 프로토콜 소개 | 지원 변수 4종 | `BACKEND_STACK` 추가 |
| 진행상황 템플릿 | 기술스택 Java·Spring·Gradle 고정 | 지원 변수에 `BACKEND_STACK` 추가, 기술스택을 스택별 항목으로 분기 |
| Phase 0 | 6 Step | 시작 시 `BACKEND_STACK` 결정·기록 절차 추가(질문은 값이 없을 때만) |
| Phase 1 / Step 2 | Gradle 산출물 고정 | GUIDE 스택별 선택(`backend-env-setup[-python].md`), 산출물 분기 |
| Phase 1 / Step 5 | AI 평면 구조 산출물 | Layered(DIP) 골격으로 산출물 변경 |
| Phase 1 / Step 6 | Gradle `.run.xml` | GUIDE 스택별 선택(`run-profile.md` / `run-profile-python.md`) |
| Phase 2 / Step 1 | `src/main/java/...` 산출물 | GUIDE 스택별 선택(`backend-api-dev[-python].md`), 산출물 분기 |
| Phase 2 / Step 3 | `models/`, `clients/`, `routers/` 등 | Layered(DIP) 계층 경로로 변경 |
| Phase 3 / Step 2 | `AiServiceClient.java` 등 | GUIDE 스택별 선택(`backend-ai-integration[-python].md`), 산출물 분기 |
| Phase 3 / Step 3 | `./gradlew clean build` | 스택별 빌드 확인 명령(PYTHON: 의존성 설치 + pytest + 금지 import 점검) |
| MUST 규칙 | - | `BACKEND_STACK`=PYTHON이면 Java 전용 가이드·레퍼런스(`java-*.md`, `standard_package_structure.md`) 사용 금지 |
| 검증 프로토콜 | - | Python 서비스: pytest 통과, Python 가이드 §7 DIP 점검 통과 |

### 5.2 resources/guides/develop/conditional-branching-protocol.md
- 지원 변수 표에 `BACKEND_STACK` 추가(§4.1)
- "백엔드 스택 판별" 절 신설: design 기록값 매핑, HighLevel 6.1.1 키워드 매핑(Spring·Java → JAVA, FastAPI·Python → PYTHON)
- 산출물 절에 `BACKEND_STACK` 추가

### 5.3 신규 Python 백엔드 가이드 (D2)

| 신규 파일 | 대응 Java 가이드 |
|-----------|-----------------|
| `backend-env-setup-python.md` | `backend-env-setup.md` |
| `backend-api-dev-python.md` | `backend-api-dev.md` |
| `backend-ai-integration-python.md` | `backend-ai-integration.md` |
| `run-profile-python.md` | `run-profile.md` |

- `backend-env-setup-python.md`: 서비스별 `pyproject.toml`, 가상환경, `app/` 계층 골격,  
  `infrastructure/settings.py`(환경변수 placeholder), `bootstrap.py` 골격, `/health`, 설치·기동 검증
- `backend-api-dev-python.md`: domain → application(DTO·포트·서비스) → infrastructure(SQLAlchemy·Alembic)  
  → presentation(`create_app(service=None)`) → bootstrap 순서,  
  pytest(가짜 포트 주입, `TestClient`), 이벤트 발행 어댑터(MQ 해당 시), 기동 검증
- `backend-ai-integration-python.md`: application의 `AIServicePort`, infrastructure HTTP 어댑터  
  (타임아웃·재시도·서킷브레이커), 폴백은 application 서비스 분기, 통합 테스트
- `run-profile-python.md`: `.run/{service-name}.run.xml`에 Python 실행 구성(uvicorn + 환경변수),  
  환경변수 카테고리 표는 `run-profile.md`와 공유

- 공통 작성 원칙: 각 파일 첫머리에 "Python 가이드 §N 준수" 명시, 예시 코드는 Python 가이드·주석 가이드 형식
- 패키지 구조 입력: `docs/design/class/package-structure.md`(design에서 Python 트리로 생성됨)

### 5.4 기존 Java 백엔드 가이드
- `backend-env-setup.md`, `backend-api-dev.md`, `backend-ai-integration.md`, `run-profile.md`  
  → 본문 변경 없음. 첫머리에 "`BACKEND_STACK`=JAVA 전용, PYTHON은 `*-python.md` 사용" 안내 1줄 추가

### 5.5 IF 블록 적용 가이드

| 파일 | PYTHON 분기 내용 |
|------|-----------------|
| `backing-rdb-setup.md` | JDBC·Hibernate·Gradle 표 대신 SQLAlchemy 연결 URL·드라이버 표, 테이블 생성은 Alembic 마이그레이션 |
| `backing-nosql-setup.md` | Spring Data MongoDB 설정 대신 Python 클라이언트 연결 환경변수 |
| `backing-mq-setup.md` | Spring Cloud Stream binder 대신 infrastructure 메시지 발행 어댑터(포트 뒤에 브로커 교체) |
| `test-api.md` | API 목록은 `/openapi.json` 또는 라우터 grep, 빌드 확인은 설치 + pytest, 스키마는 Alembic 결과 |
| `dev-plan.md` | 공통 컴포넌트 표(서비스별 `application/models.py` 공통 규약), 기술스택 표(Python·FastAPI·SQLAlchemy·패키지 도구) |
| `readme-generation.md` | 사전 요구사항·기술스택 표기 |
| `oauth-guide.md` | "3P. 백엔드 구현 (FastAPI)" 절 추가: 공급자 콜백·JWT 발급을 presentation·infrastructure 어댑터로 배치(D10) |
| `frontend-integration-{react,vue,flutter}.md` | 엔드포인트 grep 대상(`*.py`), CORS 확인 위치(FastAPI 미들웨어 설정) |

### 5.6 AI 서비스 가이드 구조 개편 (D7)

**`ai-service-env-setup.md`**
- 2단계 디렉토리 구조를 design `ai-service-design.md` 2.7과 동일한 Layered(DIP) 트리로 교체
- 5단계 설정: `config.py` → `app/infrastructure/settings.py`
- 6단계 FastAPI 앱: `main.py` → `app/presentation/api.py`의 `create_app(service=None)` + 루트 `run_api.py`
- 7단계 Dockerfile: 실행 진입점 경로 변경
- 체크리스트·품질 기준: 계층 폴더·bootstrap 존재 확인 추가

**`ai-service-dev.md`**

| 단계 | 현재 경로 | 변경 경로 |
|------|----------|----------|
| 2단계 스키마 | `models/base.py` | `app/application/models.py` |
| 3단계 LLM | `clients/llm.py` | `ports.py`의 `LanguageModelPort` + `app/infrastructure/{provider}_gateway.py` |
| 4단계 프롬프트 | `prompts/loader.py` | `app/infrastructure/prompts.py` |
| 5단계 서비스 | `services/`, `clients/redis_client.py` | `app/application/services.py` + 캐시 어댑터(`CachePort`) |
| 5.1 멀티턴 | `conversation/` | 흐름은 application, 저장소는 infrastructure 어댑터 |
| 5.2 RAG | `rag/indexer.py`, `rag/retriever.py` | `app/infrastructure/rag_*.py`(`RetrieverPort` 구현) |
| 5.3 Function Calling | 도구 정의 | `app/infrastructure/tools.py` |
| 5.4 LangGraph | 워크플로우 | `app/infrastructure/graph.py`(`{이름}GraphPort` 구현) |
| 5.5 MCP | `mcp_server/server.py` | §5.7 참조 |
| 5.6 멀티모달 | `multimodal/` | `app/infrastructure/multimodal_*.py` |
| 5.7 외부 데이터 | `external/` | `app/infrastructure/external_*.py` |
| 5.8 영속화 | `db/` | `app/infrastructure` Repository 어댑터 + Alembic |
| 6단계 라우터 | `routers/` | `app/presentation/api.py` |
| 7단계 테스트 | `tests/conftest.py` | 가짜 포트 주입 서비스 테스트 + `create_app(FakeService())` 표현 계층 테스트 |
| (신규) 조립 | 없음 | `app/bootstrap.py`(설정 로딩 → 구현체 생성 → 서비스 조립) |

- 각 단계 예시 코드: 외부 SDK import는 infrastructure에만, docstring은 주석 가이드 형식(명사체)
- 품질 기준에 Python 가이드 §7 DIP 위반 신호 점검과 자동 점검 명령 추가

### 5.7 MCP 구현 재작성 (`ai-service-dev.md` 5.5단계, D8)
- 배치: 자체 MCP 서버는 `app/presentation/mcp_server.py`, 도구·리소스·프롬프트 함수는 application 서비스 호출만 수행
- 서버: SDK v2 `MCPServer`, `@mcp.tool()`·`@mcp.resource(URI)`·`@mcp.prompt()`  
  (스키마는 타입 힌트·docstring에서 생성되므로 docstring을 주석 가이드 형식으로 작성)
- 전송: 설계서 기준으로 `mcp.run(transport="stdio")` 또는 `transport="streamable-http"`(단일 `/mcp` 경로)
- 무상태: 세션 상태에 의존하지 않는 도구 구현, 재시도 안전성(멱등성) 고려
- 오류: 입력 검증 실패는 예외 → 결과의 `is_error`로 전달됨을 전제로 구현
- 설계서 해당 시 구현 항목  
  - 캐시 힌트: `cache_hints`(목록 public, 사용자별 읽기 private)
  - MRTR: `requestState` 보호 키 환경변수(예: `MCP_REQUEST_STATE_KEY`) 외부화, 만료 시간 지정
  - 변경 알림: 리소스 변경 시 `notify_resource_updated` 발송
  - 진행률·로그: `ctx.report_progress`, `ctx.info` (클라이언트 옵트인 시에만 전송됨)
  - 인증: HTTP 전송 시 토큰 검증기 연결(설계서 2.2.6.2 클라이언트 유형 기준)
- 외부 MCP 서버 호출: application 포트 + `app/infrastructure/mcp_*_client.py` 어댑터, 사용자 세션별 `Client` 유지
- 실행·검증: v1 CLI(`mcp dev`, `mcp install`) 제거. `Client(stdio_client(...))` 또는  
  `Client(streamable_http_client(URL))`로 `list_tools`·`call_tool`·`read_resource`·`get_prompt` 검증
- 설치: SDK v2 설치 패키지·버전은 구현 시 공식 문서로 확인하여 기재
- 체크리스트 교체: "Claude 연동 테스트" → 위 Client 검증 항목, 폐지 예고 기능(Sampling·Roots·logging/setLevel) 미사용 확인

### 5.8 연관 에이전트 (D9)
- `agents/backend-developer/AGENT.md`, `agentcard.yaml`: 설명·역할을 "Spring Boot(Gradle) 또는 Python(FastAPI) 백엔드"로 확장
- 수행 원칙에 "`BACKEND_STACK`에 해당하는 가이드·표준만 사용" 추가

---

## 6. 범위 외 후속 과제

| 항목 | 내용 |
|------|------|
| deploy 스킬 | `build-image-back.md`, `run-container-back.md`, `deploy-k8s-back.md` 등 Java 이미지 빌드 전제 → Python 분기 필요 |
| cicd 스킬 | `deploy-argocd-cicd.md`의 `settings.gradle` 기반 서비스 목록 → Python 분기 필요 |
| 공통 참조 | `standard_comment.md`(Java 예제 중심)에 Python은 `python-comment-guide.md` 사용 안내 추가 |
| Tasks 확장 | MCP Tasks는 SDK 정식 지원 후 구현 가이드 추가 |

---

## 7. 작업 순서

1. `conditional-branching-protocol.md`에 `BACKEND_STACK` 추가(§5.2) — 이후 모든 분기의 기준
2. `SKILL.md` 수정(§5.1)
3. AI 서비스 가이드 개편(§5.6) + MCP 재작성(§5.7) — 스택과 무관하게 적용되므로 우선 진행
4. 신규 Python 백엔드 가이드 4종 작성(§5.3)
5. `run-backend.py` Python 실행 지원 확장(D6) — 4의 `run-profile-python.md`와 형식 일치
6. IF 블록 가이드 수정(§5.5), Java 가이드 첫머리 안내(§5.4)
7. 에이전트 수정(§5.8)
8. 검증(§8)

- 3, 4, 6은 서로 다른 파일이라 병렬 가능. 5는 4의 실행 구성 형식 확정 후 진행

---

## 8. 검증 방법

| # | 시나리오 | 확인 내용 |
|---|----------|-----------|
| 1 | Python 설계 산출물이 있는 샘플 프로젝트에서 `/npd:develop` 실행 | Phase 1~3이 Python 가이드로만 진행, Gradle·Java 파일 미생성 |
| 2 | 1의 백엔드 서비스 점검 | pytest 통과, Python 가이드 §7.1 금지 import 점검 명령 결과 없음 |
| 3 | 1에서 `run-backend.py` 실행·중지 | Python 서비스 기동·`/health` 응답·중지 정상 |
| 4 | Java 설계 산출물 프로젝트에서 실행 | 기존과 동일한 Gradle 산출물(회귀 없음) |
| 5 | AI 서비스 생성 결과 | `app/` 계층 구조, bootstrap 조립, 가짜 포트 테스트 통과 |
| 6 | MCP 서버 해당 프로젝트 | SDK v2 `Client`로 tools/resources/prompts 호출 성공, v1 import 없음 |
| 7 | 이전 버전 프로젝트(design에 `BACKEND_STACK` 없음) | HighLevel 판별 또는 질문으로 결정 후 `AGENTS.md`에 기록 |
| 8 | 수정한 마크다운 | 명사체, 120자 이내, 줄바꿈 스페이스 2개 규칙 준수 |
