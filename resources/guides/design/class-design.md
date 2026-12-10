# 클래스설계가이드

## 목적
API 설계서와 내부 시퀀스 설계서를 기반으로, 마이크로서비스 아키텍처에 맞는 서비스별 클래스 설계서를 작성한다.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| API 설계서 | `docs/design/api/` | Controller 클래스 메소드 매핑 |
| 내부 시퀀스 | `docs/design/sequence/inner/` | 레이어별 클래스 도출 |
| 이벤트 스토밍 | `docs/plan/think/es/*.puml` | 도메인 모델 확인 |
| 클래스 설계서 예제 (Java) | `{NPD_PLUGIN_DIR}/resources/samples/sample-클래스설계서.puml` | Java 서비스 참조 |
| 클래스 설계서 예제 (Python) | `{NPD_PLUGIN_DIR}/resources/samples/sample-클래스설계서-python.puml` | Python 서비스 참조 |
| Python 아키텍처 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md` | Python 계층·포트·조립 규칙 |
| Python 주석 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md` | 포트 계약 Note 작성 기준(§6) |
| AI 서비스 설계서 | `docs/design/ai-service-design.md` | AI 클래스 구조 참조 (Step 9 완료 후 생성됨 — 설계 시점에는 논리 아키텍처의 AI 섹션을 참조) |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| 공통 컴포넌트 | `docs/design/class/common-base.puml` |
| 서비스별 상세 클래스 | `docs/design/class/{service-name}.puml` |
| 서비스별 요약 클래스 | `docs/design/class/{service-name}-simple.puml` |
| 패키지 구조도 | `docs/design/class/package-structure.md` |

service-name은 영어로 작성 (예: profile, location, itinerary)

스택별 참조 표준은 `common-principles.md`의 "백엔드 스택별 참조 표준"을 따름.  
Python 적용 대상: `{BACKEND_STACK}`=Python/FastAPI인 백엔드 서비스와 모든 AI 서비스
 
## 방법론

### 작성원칙
- **유저스토리와 매칭**되어야 함. **불필요한 추가 설계 금지**
- API설계서와 일관성 있게 설계. Controller에 API를 누락하지 말고 모두 설계
  - Controller 클래스는 API로 정의하지 않은 메소드 생성 안함. 단, 필요한 Private 메소드는 추가함
  - {service-name}-simple.puml파일에 Note로 Controller 클래스 메소드와 API 매핑표 작성: {Methond}: {API Path} {API 제목}
    예) login: /login 로그인
  - Python 서비스는 Controller 대신 presentation 경로 함수(Router) 기준으로 위 규칙을 동일하게 적용
- 내부시퀀스설계서와 일관성 있게 설계
- 각 서비스별 지정된 {설계 아키텍처 패턴}을 적용
- Clean아키텍처 적용 시 Port/Adapter라는 용어 대신 Clean 아키텍처에 맞는 용어(Usecase, Controller, Gateway 등) 사용
  - 예외: Python `Layered Architecture (DIP)`는 표준 명명인 `{역할}Port`(포트)와 어댑터 용어를 사용
- 클래스의 프라퍼티와 메소드를 모두 기술할 것. 단 Java 서비스는 "Getter/Setter 메소드"를 작성하지 않음
- 클래스 간의 관계를 표현: Generalization, Realization, Dependency, Association, Aggregation, Composition
- **마이크로서비스 아키텍처 기반 설계**

### Python 서비스 클래스 설계 원칙 (Layered Architecture + DIP)

Python 적용 대상 서비스는 `python-layered-architecture-guide.md`를 준수함.  
AI Pipeline 서비스는 ai-engineer, 그 외 Python 백엔드 서비스는 architect가 설계함.

**계층 구조와 의존 방향** (가이드 §2~§4)
- 계층: `domain` / `application`(models·ports·services) / `infrastructure` / `presentation` / `bootstrap`
- 의존 방향: presentation·infrastructure → application → domain (역방향 의존 금지)
- 포트는 `application/ports.py`에 위치하며 쓰는 쪽(application)이 소유
- 서비스 생성자 인자는 포트 타입만 사용(구현체 타입 금지), 서비스 내부에서 구현체 생성 금지
- 구현체 생성·주입은 `bootstrap`에서만 수행
- 외부 기술(DB 드라이버·LLM SDK·LangGraph·HTTP 클라이언트 등)은 infrastructure 어댑터에만 배치

**PlantUML 표기 규칙**

| 대상 | 표기 |
|------|------|
| 패키지 | `{service-name}.app.domain` / `.application` / `.infrastructure` / `.presentation` |
| 포트 | `interface {역할}Port <<Protocol>>`, 메서드에 `{abstract}` 표시 |
| 어댑터 | `class {기술}{역할}` + 포트로 향하는 실현 관계(`..|>`) |
| DTO | `class {이름} <<pydantic>>` |
| 값 객체·엔티티 | `class {이름} <<dataclass>>` |
| 생성자 | `+ <<create>> {클래스명}(인자)` (`__init__`은 Creole 밑줄 표기와 충돌하므로 미사용) |
| 도메인 규칙 함수 | `class {모듈명} <<module>>` + 함수 목록 |
| 경로 함수(Router) | `class {이름}Router <<module>>` + 경로 함수 목록 |
| 조립 지점 | `class bootstrap <<module>>` + 어댑터·서비스 생성 의존 관계(`..>`) |

- 포트에는 Note로 계약을 기술: 입력 전제·반환값·예외·부수효과 (`python-comment-guide.md` §6)
- 설명과 관계는 구현체가 아닌 포트 이름 기준으로 기술
- 같은 포트를 여러 기술로 구현하면 어댑터를 모두 표기(예: `GroqGateway`, `OllamaGateway` → `LanguageModelPort`)
- 표기 예시: `{NPD_PLUGIN_DIR}/resources/samples/sample-클래스설계서-python.puml`

**AI Pipeline 서비스 클래스 배치**

| 역할 | 위치 |
|------|------|
| API 진입점(Router) | `presentation/api.py` — `create_app(service=None)` |
| AI 업무 흐름·폴백 분기 | `application/services.py` — `AIService` 등 |
| 요청·응답·오류 모델 | `application/models.py` — pydantic DTO, 계층 공통 오류 |
| 프롬프트 조합 | `infrastructure` — Gateway 내부 또는 `prompts.py` |
| LLM 호출 | `infrastructure/{provider}_gateway.py` — `LanguageModelPort` 구현 |
| 응답 파싱·검증 | Gateway의 구조화 출력 + `application/models.py` DTO 검증 |
| AI 응답 캐시 | `infrastructure` 캐시 어댑터 — `CachePort` 구현 |
| LangGraph 워크플로우 | `infrastructure/graph.py` — `{이름}GraphPort` 구현 |
| RAG·Function Calling 도구 | `infrastructure` 어댑터 — `RetrieverPort` 등 포트 구현 |
| 설정 로딩 | `infrastructure/settings.py` |

### 작성순서
- 1단계: 공통 컴포넌트 설계 (순차적)
  - 결과: common-base.puml
  - Python 서비스: 서비스 간 공통 규약(공통 오류 모델, 공통 응답 DTO 형식)만 정의  
    각 서비스는 import 없이 자기 `application/models.py`에 동일 규약을 직접 정의함(서비스 독립성 유지)

- 2단계: 서비스별 병렬 설계 (병렬 실행)
  - 1단계 공통 컴포넌트 참조
  - '!include'는 사용하지 말고 필요한 인터페이스 직접 정의
  - 클래스 설계 후 프라퍼티와 메소드를 생략한 간단한 클래스설계서도 추가로 작성
  - AI Pipeline 서비스: ai-engineer가 Python Layered(DIP) 기반 클래스를 설계 (architect의 백엔드 서비스와 병렬)
  - Python 백엔드 서비스(`{BACKEND_STACK}`=Python/FastAPI): architect가 Python Layered(DIP) 기반 클래스를 설계
  - 결과:
    - {service-name}.puml
    - {service-name}-simple.puml

  - 병렬 처리 기준
    - 서비스 간 의존성이 없는 경우: 모든 서비스 동시 실행
    - 의존성이 있는 경우: 의존성 그룹별로 묶어서 실행
      - 예: A→B 의존 시, A 완료 후 B 실행
      - 독립 서비스 C,D는 A,B와 병렬 실행

- 3단계: 통합 및 검증 (순차적)
  - 모든 클래스와 파일이 포함된 패키지 구조도를 작성(plantuml 스크립트가 아니라 트리구조 텍스트로 작성)  
    - Java 서비스: '패키지구조표준'(`{NPD_PLUGIN_DIR}/resources/references/standard_package_structure.md`) 예시 참조
    - Python 서비스: `python-layered-architecture-guide.md` §3 표준 구조 기준  
      서비스별 `{service-name}/app/{domain, application, infrastructure, presentation}`, `app/bootstrap.py`,  
      `tests/`, 루트 실행 스크립트(`run_*.py`)를 포함
  - 인터페이스 일치성 검증
  - 명명 규칙 통일성 확인
  - 의존성 검증
  - 크로스 서비스 참조 검증
  - **PlantUML 스크립트 파일 검사 실행**

## 품질 기준

- [ ] `!theme mono` 사용
- [ ] API 설계서/내부 시퀀스와 일관성 확인
- [ ] PlantUML 문법 검사 통과
- [ ] ORM 설정 코드 미포함
- [ ] AI Pipeline 서비스 클래스가 Python Layered(DIP) 구조로 설계됨
- [ ] AI 클래스가 논리 아키텍처의 AI 서비스 정의와 일치

**Python 서비스 추가 기준** (`python-layered-architecture-guide.md` §7의 설계 수준 항목)
- [ ] 포트가 `application/ports.py`(application 패키지)에 위치
- [ ] application·domain에서 infrastructure·외부 기술로 향하는 의존 관계 없음
- [ ] presentation에서 infrastructure 어댑터로 향하는 직접 의존 없음(bootstrap 경유)
- [ ] 서비스 생성자 인자가 포트 타입만 사용
- [ ] 포트 메서드에 `{abstract}` 표기 및 계약 Note(입력 전제·반환값·예외·부수효과) 존재
- [ ] 어댑터가 포트에 대한 실현 관계(`..|>`)를 가짐
- [ ] Java 전용 표기(`ResponseEntity`, `com.{ORG}` 패키지, JPA 엔티티 등) 미사용

## 주의사항

- 설계 공통 원칙: `{NPD_PLUGIN_DIR}/resources/guides/design/common-principles.md` 준용
- 유저스토리에 없는 클래스/메소드 추가 금지
- Controller 클래스는 API 정의 기준으로만 메소드 생성 (Private 메소드 예외)
- `!include` 사용 금지 — 필요한 인터페이스는 각 파일에 직접 정의
- Clean 아키텍처 적용 시 Port/Adapter 용어 미사용 (Python Layered(DIP)는 예외)
- Getter/Setter 메소드 작성 금지 (Java 서비스)
- 서비스 간 크로스 참조 금지 (마이크로서비스 독립성 유지)
