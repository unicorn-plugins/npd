# 내부 시퀀스 설계 가이드

## 목적

마이크로서비스 내부의 레이어별 처리 흐름(API → 비즈니스 → 데이터 → 인프라)을 시나리오 단위로 설계하여, 서비스 구현의 기준이 되는 내부 시퀀스 다이어그램을 작성함.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 유저스토리 | `docs/plan/design/userstory.md` | 시나리오 도출 |
| 논리 아키텍처 | `docs/design/logical-architecture.md` | 서비스 내부 레이어 확인 |
| 사용자 플로우 프리젠테이션 | `docs/plan/design/uiux/prototype/flow-script.html` | 사용자 인터랙션 파악 |
| 외부 시퀀스 다이어그램 | `docs/design/sequence/outer/{플로우명}.puml` | 외부 시퀀스 참조 |
| 시퀀스설계서(내부) 예제 | `{NPD_PLUGIN_DIR}/resources/samples/sample-시퀀스설계서(내부).puml` | 참조 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| 내부 시퀀스 다이어그램 | `docs/design/sequence/inner/{서비스명}-{시나리오}.puml` |

## 방법론

### 작성 원칙

- **유저스토리와 매칭**되어야 함. **불필요한 추가 설계 금지**
- **외부 시퀀스 설계서에서 설계한 플로우와 일치**해야 함
- UI/UX 설계서의 '사용자 플로우' 참조하여 설계
- 마이크로서비스 내부의 처리 흐름을 표시
- 요청/응답을 **한글로 표시**
- Repository CRUD 처리를 한글로 설명하고 **SQL은 사용하지 말 것**
- **각 서비스-시나리오별로 분리하여 각각 작성**
- 각 서비스별 주요 시나리오마다 독립적인 시퀀스 설계 수행
- 표현 요소
  - **API 레이어**: 해당 시나리오의 모든 관련 엔드포인트
  - **비즈니스 레이어**: Controller → Service → Domain 내부 플로우
  - **데이터 레이어**: Repository, Cache, External API 접근
  - **인프라 레이어**: 메시지 큐, 이벤트, 로깅 등
  - **AI 서비스 레이어** (AI Pipeline 서비스 해당 시 — ai-engineer가 직접 설계):
    - Python Layered(DIP) 기반 내부 구조: Router → AIService → 포트(`LanguageModelPort`·`CachePort` 등) → 어댑터
    - AI 특유 참여자: `LanguageModelPort`(Gateway 어댑터, 외부 LLM API 호출), `CachePort`(AI 응답 캐시),  
      `RetrieverPort`·`{이름}GraphPort`(RAG·LangGraph 사용 시)
    - 프롬프트 조합·응답 파싱은 Gateway 어댑터 내부 처리로 Note에 기술
    - 비동기 LLM 호출과 스트리밍 응답 처리 표현
- **Python 서비스 계층 매핑** (Python 적용 대상: `{BACKEND_STACK}`=Python/FastAPI인 백엔드 서비스와 모든 AI 서비스)

  | 레이어 | Python Layered(DIP) 참여자 |
  |--------|---------------------------|
  | API 레이어 | presentation 경로 함수(Router) |
  | 비즈니스 레이어 | application Service, domain 규칙 함수 |
  | 데이터 레이어 | 포트(`RepositoryPort` 등) — infrastructure 어댑터가 구현 |
  | 인프라 레이어 | 포트(메시지 큐·외부 API·LangGraph 등) — infrastructure 어댑터가 구현 |

  - 참여자 이름은 **포트 기준**으로 표기하고 구현체는 괄호로 병기  
    예) `participant "RepositoryPort\n(PostgresRepository)" as repo`
  - Service는 포트만 호출하며 어댑터를 직접 호출하지 않음
  - `bootstrap`(조립 지점)은 런타임 호출 흐름이 아니므로 참여자에서 제외
- 다이어그램 구성
  - **참여자(Actor)**: Controller, Service, Repository, Cache, External API
    (Python 서비스는 Router, Service, 포트 참여자)
  - **생명선(Lifeline)**: 각 참여자의 활동 구간
  - **메시지(Message)**: 동기(→)/비동기(-->) 호출 구분
  - **활성화 박스**: 처리 중인 시간 구간 표시
  - **노트**: 중요한 비즈니스 로직이나 기술적 고려사항 설명
- 참여자가 서비스 내부가 아닌 다른 마이크로서비스, 외부 시스템, 인프라 컴포넌트면 참여자 이름 끝에 "(E)"를 붙임
  - 예) `database "Redis Cache(E)" as cache`

### 작성 순서

- 준비:
  - 유저스토리, 외부 시퀀스 설계서 분석 및 이해
  - 사용자 플로우 프리젠테이션을 웹브라우저에서 실행하여 서비스 이해
- 실행:
  - 시나리오 분류 가이드에 따라 각 서비스별로 시나리오 분류
  - 내부 시퀀스 설계서 작성
    - 병렬 수행 가이드에 따라 동시 수행
    - **PlantUML 스크립트 파일 생성 즉시 검사 실행**
- 검토:
  - 작성 원칙 준수 검토

### 시나리오 분류 가이드

- 시나리오 식별 방법
  - **유저스토리 기반**: 각 유저스토리를 기준으로 시나리오 도출
  - **비즈니스 기능 단위**: 하나의 완전한 비즈니스 기능을 수행하는 단위로 분류
- 시나리오별 설계 원칙
  - **단일 책임**: 하나의 시나리오는 하나의 명확한 비즈니스 목적을 가짐
  - **완전성**: 해당 시나리오의 모든 API와 내부 처리를 포함
  - **독립성**: 각 시나리오는 독립적으로 이해 가능해야 함
  - **일관성**: 동일한 아키텍처 레이어 표현 방식 사용
- 시나리오 명명 규칙
  - **entity action 형태 사용**: 한글로 작성 (예: 사용자 등록, 주문 처리)
  - **동사형 액션**: 실제 수행하는 작업을 명확히 표현
  - **일관된 용어**: 프로젝트 내에서 동일한 용어 사용

### 병렬 수행

- **서브 에이전트를 활용한 병렬 작성 필수**
- 서비스별 독립적인 에이전트가 각 내부 시퀀스 설계를 동시에 작업
- 모든 설계 완료 후 전체 검증

## 출력 형식

```plantuml
!theme mono

title {서비스명} - {시나리오명}

participant "Controller" as ctrl
participant "Service" as svc
participant "Repository" as repo
database "DB" as db
database "Redis Cache(E)" as cache

-> ctrl : {API 요청 설명}
activate ctrl
ctrl -> svc : {비즈니스 로직 호출}
activate svc
svc -> repo : {데이터 조회/저장 설명}
activate repo
repo -> db : {CRUD 설명 (한글)}
db --> repo : {결과 반환}
deactivate repo
svc --> ctrl : {처리 결과}
deactivate svc
[<-- ctrl : {응답 반환}
deactivate ctrl
```

Python 서비스 내부 시퀀스 예시 (AI Pipeline, Python Layered(DIP) — ai-engineer 설계):

```plantuml
!theme mono

title AI Pipeline - {시나리오명}

participant "Router" as router
participant "AIService" as svc
participant "CachePort\n(RedisCacheRepository)" as cachep
participant "LanguageModelPort\n(GroqGateway)" as llm
database "Redis Cache(E)" as cache
participant "LLM API(E)" as llmapi

-> router : {API 요청 설명}
activate router
router -> svc : {요청 DTO 전달}
activate svc
svc -> cachep : {캐시 조회 설명}
activate cachep
cachep -> cache : {캐시 키 조회 (한글)}
cache --> cachep : {조회 결과}
deactivate cachep
alt 캐시 미스
  svc -> llm : {LLM 처리 요청}
  activate llm
  note right of llm : 프롬프트 조합·구조화 출력 파싱은\nGateway 어댑터 내부에서 처리
  llm -> llmapi : {LLM API 호출}
  llmapi --> llm : {생성 결과}
  llm --> svc : {응답 DTO}
  deactivate llm
  svc -> cachep : {결과 캐시 저장}
end
svc --> router : {응답 DTO}
deactivate svc
[<-- router : {응답 반환}
deactivate router
```

## 품질 기준

### 완료 체크리스트

- [ ] MVP Must Have 유저스토리 전체 커버
- [ ] `!theme mono` 사용
- [ ] 한국어로 작성
- [ ] PlantUML 문법 검사 통과
- [ ] 외부 참여자는 이름 끝에 "(E)" 표시
- [ ] SQL 미사용 (Repository CRUD 한글 설명)
- [ ] 서비스-시나리오별 독립 파일 작성
- [ ] AI Pipeline 서비스의 내부 시퀀스가 Python Layered(DIP) 계층에 맞게 작성됨 (ai-engineer 설계)
- [ ] Python 서비스는 Service가 포트만 호출하고, 참여자가 포트 이름 기준으로 표기됨

## 주의사항

- 유저스토리에 없는 시나리오 추가 금지
- 외부 시퀀스 설계서의 플로우와 일관성 유지
- 서비스명은 영어로, 시나리오명은 한글로 작성
- 파일명 형식: `{서비스명}-{시나리오}.puml`
- 설계 공통 원칙: `{NPD_PLUGIN_DIR}/resources/guides/design/common-principles.md` 준용