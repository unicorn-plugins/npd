# design 스킬 Python 백엔드 지원 수정 계획

## 1. 배경 및 목표

### 1.1 문제
- design 스킬과 가이드가 백엔드를 Java/Spring Boot로 전제함  
  (Java 패키지 네이밍 질문, Java 패키지 구조 표준 강제, Spring 샘플·설정 예시, "Spring Boot 우선" 문구)
- 프롬프트로 "파이썬으로 설계"를 지시해도 가이드와 충돌하여 클래스·패키지 설계가 Java 형식으로 생성될 가능성이 높음
- 백엔드 스택이 `AGENTS.md` 진행상황에 기록되지 않아 재개 시 지시가 유실됨
- AI Pipeline 서비스의 Python 구조(Router→PromptBuilder→LLMClient→ResponseParser)가  
  신규 팀 표준(Layered + DIP)과 다름

### 1.2 목표
- Phase 0에서 백엔드 스택(`Java/Spring Boot` | `Python/FastAPI`)을 선택하고 진행상황에 기록
- Python 선택 시 아래 두 표준을 설계 전 단계에서 참조하도록 스킬·가이드 수정
  - `resources/references/python-layered-architecture-guide.md` (Layered + DIP 구조)
  - `resources/references/python-comment-guide.md` (주석·docstring 표준)
- Java 선택 시 기존 동작·산출물을 그대로 유지(회귀 없음)

### 1.3 수정 범위
- 대상: `skills/design/SKILL.md`, `resources/guides/design/*.md`, 신규 샘플 1건
- 제외: develop·deploy·cicd 스킬, 에이전트 정의(§8 후속 과제로 분리)

---

## 2. 참조 문서 요약

### 2.1 python-layered-architecture-guide.md
- 핵심 원칙: 비즈니스 계층이 인터페이스(포트)를 정하고 기술은 포트를 구현함
- 표준 구조: `app/{domain, application(models·ports·services), infrastructure, presentation}`,  
  `app/bootstrap.py`, `tests/`
- 포트: `typing.Protocol` + `@abstractmethod`, 이름은 `{역할}Port`
- 어댑터: infrastructure에 위치, 포트를 명시적 상속(예: `GroqGateway(LanguageModelPort)`)
- import 방향: presentation·infrastructure → application → domain
- 조립: `bootstrap.py`에서만 구현체 생성·주입
- LangGraph 워크플로우·설정 로더도 infrastructure 소속
- §7 DIP 위반 신호 체크리스트 제공

### 2.2 python-comment-guide.md
- 원칙: 코드는 "무엇", 주석은 "왜"
- 모듈·공개 클래스·공개 함수·포트 메서드 docstring 필수, 명사체 종결
- §6 계층별 주석 포인트: 포트 docstring에 입력 전제·반환값·예외·부수효과 계약 전체 기술
- 설계 단계 활용 범위: 포트 계약 Note 작성 기준, HighLevel 6.3 코딩표준 링크  
  (docstring 작성 자체는 develop 단계 소관)

---

## 3. 결정 사항 (권장안, 승인 필요)

| # | 항목 | 권장안 | 대안 |
|---|------|--------|------|
| D1 | 스택 선택 단위 | 프로젝트 단위 1회 선택 | 서비스별 선택(Java·Python 혼합) |
| D2 | Python 설계 아키텍처 패턴 | `Layered (DIP)` 고정, 패턴 질문 생략 | Layered/Clean 선택 유지 |
| D3 | AI Pipeline 구조 | 스택과 무관하게 Python Layered(DIP)로 통일 | 기존 Router→PromptBuilder 구조 유지 |
| D4 | ORG/ROOT 수집 | 두 스택 모두 수집, Python은 질문 문구만 변경 | Python은 ROOT만 수집 |
| D5 | Java 패키지 표준 파일 | 수정하지 않고 Java 선택 시에만 참조 | 파일 안에 Python 섹션 추가 |

- D2 근거: Python 가이드가 Layered + DIP 한 가지만 정의하며, 포트·어댑터 분리로 Clean의 목적을 이미 충족함
- D3 근거: Python 가이드 적용 범위가 "LangGraph 워크플로우 등 모든 파이썬 앱·서비스·에이전트 코드"임
- D4 근거: `{ORG}`·`{ROOT}`가 deploy 가이드(이미지명·네임스페이스 등)에서 사용됨

---

## 4. 공통 변수 및 스택별 참조 매핑

### 4.1 신규 변수
- `{BACKEND_STACK}`: `Java/Spring Boot` | `Python/FastAPI`
- 기록 위치: `{PROJECT_DIR}/AGENTS.md` > `## 워크플로우 진행상황` > `### design`
- 모든 서브 에이전트 호출 프롬프트에 `{BACKEND_STACK}`과 아래 참조 표준 경로를 포함

### 4.2 스택별 참조 표준

| 구분 | Java/Spring Boot | Python/FastAPI |
|------|------------------|----------------|
| 설계 아키텍처 패턴 | Layered / Clean 선택 | Layered (DIP) 고정 |
| 패키지 구조 | `standard_package_structure.md` | `python-layered-architecture-guide.md` §3 |
| 클래스 샘플 | `sample-클래스설계서.puml` | `sample-클래스설계서-python.puml` (신규) |
| 주석 표준 | `standard_comment.md` | `python-comment-guide.md` |
| 테스트 전략 | `standard_testcode.md` | `python-layered-architecture-guide.md` §5.8 |
| 설계 점검 | 기존 품질 기준 | 기존 품질 기준 + Python 가이드 §7(설계 수준 항목) |

- AI Pipeline 서비스는 `{BACKEND_STACK}`과 무관하게 항상 Python 열을 적용(D3)

---

## 5. 파일별 수정 계획

### 5.1 skills/design/SKILL.md

| 위치 | 현재 | 변경 |
|------|------|------|
| 진행상황 템플릿 | ORG·ROOT·CLOUD·패턴 기록 | `BACKEND_STACK: {선택값}` 항목 추가 |
| 워크플로우 개요 | Phase 0 = 패키지 네이밍 + Cloud + 진행 모드 | "백엔드 스택 선택" 추가 |
| Phase 0 / Step 1 (신규) | 없음 | 백엔드 기술스택 선택 ASK_USER(radio 2종), AI 서비스는 Python 고정 안내 |
| Phase 0 / Step 2 (기존 Step 1) | "Java 패키지명" 질문 | 스택별 문구 분기. Python은 "시스템 식별자(이미지명·네임스페이스에 사용)"로 안내 |
| Phase 0 / Step 3·4 | Cloud·진행 모드 | 번호만 재조정 |
| 에이전트 호출 규칙 | 스택 정보 전달 규칙 없음 | "스택 컨텍스트 전달" 소절 추가(§4.1 규칙) |
| Phase 1 / Step 2b | resilience4j·Spring Scheduler 언급 | "`{BACKEND_STACK}` 기준 라이브러리·프레임워크 선택" 으로 중립화 |
| Phase 2 / Step 1 | AI 내부 시퀀스 = Router→PromptBuilder→LLMClient→ResponseParser | Python Layered(DIP) 계층 흐름으로 교체 |
| Phase 2 / Step 3-1 | "패키지 네이밍 정보" | Python은 패키지 네이밍 대신 서비스 디렉토리명 사용 안내 |
| Phase 2 / Step 3-2 | 서비스별 Layered/Clean 결정 | Python: 질문 생략, 전 서비스 `Layered (DIP)` 바인딩·기록. Java: 기존 유지 |
| Phase 2 / Step 3-2a | AI 서비스 제외 사유 = "고유 아키텍처" | "AI 서비스는 Python Layered(DIP) 고정" 으로 사유 변경 |
| Phase 2 / Step 3-3 | GUIDE = class-design.md | 스택별 참조 표준(§4.2)을 GUIDE에 병기 |
| Phase 3 / Step 1-2 | backend-developer 리뷰 항목 | 리뷰 기준을 `{BACKEND_STACK}`로 명시 |
| MUST 규칙 | 1건 | #2 추가: Python 선택 시 Java 전용 참조(패키지 표준·Java 샘플·`java-*.md`) 사용 금지 |
| 검증 프로토콜 | 5항목 | #6 추가: Python 서비스 클래스 설계가 Python 가이드 §7 설계 수준 항목 통과 |

- 번호 재조정에 따라 본문의 "Phase 0 / Step N" 참조를 모두 갱신(진행상황 템플릿, Step 3-1, Step 3-2, Phase 3 Step 1-1)
- 재개 시 `BACKEND_STACK` 값이 없으면 Phase 0 / Step 1만 다시 질문

### 5.2 resources/guides/design/common-principles.md
- "백엔드 스택별 참조 표준" 절 신규 추가(§4.2 표 수록)
- 모든 Step이 본 파일을 준수하므로 스택 매핑의 단일 기준점으로 사용

### 5.3 resources/guides/design/logical-architecture-design.md
- AI 서비스 식별 기준 2번 문구 변경  
  현재: "메인 서비스(Java/Spring 등)와 다른 기술 스택(Python/FastAPI 등)이 필요한가?"  
  변경: "메인 서비스 스택(`{BACKEND_STACK}`)과 다른 기술 스택·런타임 특성이 필요한가?"
- Python 백엔드 선택 시 기준 2번은 판단 근거에서 제외됨을 주석으로 명시

### 5.4 resources/guides/design/sequence-inner-design.md
- 레이어 정의에 Python 계층 매핑 추가

| 기존 레이어 | Python Layered(DIP) 참여자 |
|-------------|---------------------------|
| API 레이어 | presentation 경로 함수(Router) |
| 비즈니스 레이어 | application Service, domain 규칙 함수 |
| 데이터 레이어 | 포트(`RepositoryPort` 등) → infrastructure 어댑터 |
| 인프라 레이어 | infrastructure 어댑터(MQ·외부 API·LangGraph) |

- 참여자 이름은 **포트 기준**으로 표기, 구현체는 별칭에 병기  
  (예: `participant "RepositoryPort\n(PostgresRepository)" as repo`) — 주석 가이드 §8 "포트 기준 설명" 준용
- bootstrap은 런타임 호출 흐름이 아니므로 시퀀스 참여자에서 제외
- AI 서비스 레이어(41~42행)와 AI 예시(122~125행)를 Python Layered(DIP) 흐름으로 교체  
  `Router → AIService → LanguageModelPort(Gateway) / CachePort / RetrieverPort`
- 품질 기준 141행: "Python/FastAPI 레이어" → "Python Layered(DIP) 계층 및 import 방향 준수"

### 5.5 resources/guides/design/api-design.md
- 경미한 추가: Python 서비스의 요청·응답 스키마명은 `application/models.py` DTO(pydantic)명과 일치
- 스키마 `description`은 pydantic `Field(description=...)`로 이어짐을 명시(주석 가이드 §4.4)

### 5.6 resources/guides/design/class-design.md

**입력 표**
- 클래스 설계서 예제를 스택별로 분기(Java 샘플 / Python 신규 샘플)

**작성원칙**
- Controller 관련 3개 규칙에 Python 대응 추가: "Python은 presentation 경로 함수 기준으로 동일 적용"
- Clean 용어 규칙(37행)에 예외 명시: "Python Layered(DIP)는 가이드 표준인 `{역할}Port` 명명을 사용"
- Getter/Setter 규칙은 Java 한정으로 표기

**"AI 서비스 클래스 설계 원칙" 절 → "Python 서비스 클래스 설계 원칙"으로 확대**
- 적용 대상: `{BACKEND_STACK}=Python/FastAPI`인 모든 백엔드 서비스 + AI Pipeline 서비스
- 계층 구조·import 규칙: Python 가이드 §3·§4 준용
- PlantUML 표기 규칙

| 대상 | 표기 |
|------|------|
| 패키지 | `{service-name}.app.domain` / `.application` / `.infrastructure` / `.presentation` |
| 포트 | `interface {역할}Port <<Protocol>>`, 메서드는 `{abstract}` 표시 |
| 어댑터 | `class {기술}{역할}` + `..|>` 포트 실현 관계 |
| DTO | `class {이름} <<pydantic>>` |
| 값 객체 | `class {이름} <<dataclass>>` |
| 도메인 규칙·조립 함수 | `class {모듈명} <<module>>` + 함수 목록 |
| 조립 지점 | `bootstrap <<module>>` → 어댑터·서비스 생성 의존 관계 |

- 포트에는 Note로 계약 기술: 입력 전제·반환값·예외·부수효과(주석 가이드 §6)
- 서비스 생성자 인자는 포트 타입만 사용(구현체 타입 금지)
- 기존 AI 핵심 클래스 구조를 아래 매핑으로 교체

| 기존 클래스 | Python Layered(DIP) 위치 |
|-------------|-------------------------|
| Router | `presentation/api.py` — `create_app(service=None)` |
| (AI 업무 흐름) | `application/services.py` — `AIService` |
| PromptBuilder | `infrastructure` — Gateway 내부 또는 `prompts.py` |
| LLMClient | `infrastructure/{provider}_gateway.py` — `LanguageModelPort` 구현 |
| ResponseParser | Gateway의 구조화 출력 + `application/models.py` DTO 검증 |
| CacheManager | `infrastructure` 캐시 어댑터 — `CachePort` 구현 |
| LangGraph 워크플로우 | `infrastructure/graph.py` — `{이름}GraphPort` 구현 |

**작성순서 3단계(76행)**
- 패키지 구조도 참조 표준을 스택별 분기  
  Python: `python-layered-architecture-guide.md` §3 트리 기준, 서비스별 `{service-name}/app/...` + `tests/`

**품질 기준 추가 (Python 서비스)**
- [ ] 포트가 `application/ports.py`에 위치
- [ ] application·domain에서 infrastructure·외부 기술 의존 관계 없음
- [ ] presentation에서 infrastructure 어댑터 직접 의존 없음(bootstrap 경유)
- [ ] 포트 메서드에 `{abstract}` 표기 및 계약 Note 존재
- [ ] 서비스 생성자 인자가 포트 타입만 사용

### 5.7 resources/guides/design/data-design.md
- 87행 Redis 설정 예시를 스택별로 병기
  - Java: 기존 Spring `application.yml` 유지
  - Python: 환경변수(`REDIS_HOST`·`REDIS_PORT`·`REDIS_DATABASE`)를 `infrastructure/settings.py`에서 로딩하는 방식으로 기술
- 비밀값은 코드에 두지 않는다는 원칙(Python 가이드 §5.5) 병기

### 5.8 resources/guides/design/architecture-highlevel.md
- 6.1.1: "핵심서비스는 Spring Boot 우선 고려" → "`{BACKEND_STACK}` 적용, AI 서비스는 Python/FastAPI"
- 6.2: "Layered 또는 Clean" → "Java는 Layered 또는 Clean, Python은 Layered (DIP)"
- 6.3 코딩표준·테스트 전략 링크를 스택별 분기(§4.2 표)
  - Python 코딩표준: `.../resources/references/python-comment-guide.md`
  - Python 아키텍처·테스트: `.../resources/references/python-layered-architecture-guide.md`

### 5.9 resources/guides/design/ai-service-design.md
- 2.7 "AI 서비스 구조 설계" 디렉토리 예시를 Python 가이드 §3 구조로 교체
- 기존 폴더의 배치 기준을 표로 제시

| 기존 폴더 | 신규 위치 |
|-----------|-----------|
| `main.py`, `routers/` | `app/presentation/`, 루트 `run_*.py` |
| `services/`, `fallback/` | `app/application/services.py` (폴백 분기는 업무 흐름) |
| `models/` | `app/application/models.py` |
| `clients/`, `prompts/`, `cache/` | `app/infrastructure/` 어댑터 |
| `rag/`, `tools/`, `external/`, `multimodal/` | `app/infrastructure/` 어댑터 + `application/ports.py` 포트 |
| `agents/`, `workflows/` | `app/infrastructure/graph.py` 등 |
| `mcp_server/` | `app/presentation/` (외부 진입점) |
| `conversation/` | 상태 모델은 application, 저장소는 infrastructure |
| `config.py` | `app/infrastructure/settings.py` |
| (신규) | `app/bootstrap.py`, `tests/` |

- 2.8 일치성 검증 항목에 "Python Layered(DIP) 구조 준수" 추가

### 5.10 변경 없음
- `architecture-patterns.md`, `sequence-outer-design.md`, `frontend-design.md`, `physical-architecture-design.md`  
  (Java 종속 표현 없음 확인)

---

## 6. 신규 파일

### 6.1 resources/samples/sample-클래스설계서-python.puml
- 내용: 단일 서비스 예시로 §5.6 표기 규칙 전체를 보여 주는 클래스 다이어그램
- 포함 요소: domain 규칙 모듈, DTO(pydantic), 포트(Protocol·abstract·계약 Note),  
  서비스(포트 주입), 어댑터(Repository·Gateway), presentation 경로 함수, bootstrap 조립 관계
- `!theme mono` 사용, `!include` 미사용(class-design 규칙 준수)

### 6.2 참조 문서 반입
- 현재 위치: `C:\Users\hiond\plugins\npd\resources\references\` (같은 저장소의 다른 클론, 미커밋)
- 작업 저장소 `resources/references/`로 복사 후 함께 커밋

---

## 7. 작업 순서

1. 작업 저장소 `git pull`로 원격 최신화(현재 10커밋 뒤처짐, design `SKILL.md` 원격 변경 3행 존재)
2. Python 참조 문서 2건 반입(§6.2)
3. `common-principles.md` 스택 매핑 추가(§5.2) — 이후 가이드의 기준점
4. `SKILL.md` 수정(§5.1)
5. 가이드 수정: class-design → sequence-inner → ai-service-design → data → highlevel → logical → api
6. Python 샘플 puml 작성 및 PlantUML 문법 검사(§6.1)
7. 검증(§9)

- 3~4는 순차, 5의 가이드별 수정은 상호 독립이므로 병렬 가능

---

## 8. 범위 외 후속 과제

| 항목 | 내용 |
|------|------|
| develop 스킬 | Gradle 멀티모듈 전제 → Python 프로젝트 구성·테스트(pytest·mypy) 분기 필요 |
| backend-developer 에이전트 | "Spring Boot 기반" 정의 → 스택별 역할 확장 또는 Python 백엔드 에이전트 추가 |
| deploy·cicd | `build-image-back.md` 등 Java 빌드 전제 → Python 이미지 빌드 분기 |
| python-comment-guide.md | §0·§6의 `references/layered-architecture-guide.md` 경로를 실제 파일명으로 수정 |
| standard_package_structure.md | 제목에 "Java 전용" 명시(선택) |

- design만 수정하면 Python으로 설계한 산출물이 develop 단계에서 Spring으로 구현됨  
  → design 수정 직후 develop 분기 작업을 이어서 진행 권장

---

## 9. 검증 방법

| # | 시나리오 | 확인 내용 |
|---|----------|-----------|
| 1 | 샘플 프로젝트에서 `/npd:design`, Python 선택 | 패턴 질문 생략, `class/*.puml`·`package-structure.md`가 Python 구조로 생성 |
| 2 | 1의 산출물 정적 점검 | `ResponseEntity`·`src/main/java`·`com.{ORG}` 등 Java 표현 미노출 |
| 3 | 1의 클래스 설계 점검 | §5.6 Python 품질 기준 전 항목 통과 |
| 4 | 1을 중간 중단 후 재개 | `BACKEND_STACK` 유지, 재질문 없음 |
| 5 | 같은 프로젝트에서 Java 선택 | 기존 산출물 구조와 동일(회귀 없음), AI Pipeline만 Python Layered(DIP) |
| 6 | 전체 puml | PlantUML 문법 검사 통과 |
| 7 | 수정한 마크다운 | 명사체, 120자 이내, 줄바꿈 스페이스 2개 규칙 준수 |
