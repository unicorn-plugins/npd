# AI 서비스 설계 가이드

## 목적

논리 아키텍처에서 식별된 AI 서비스의 상세 설계를 수행함. AI 활용 기회 우선순위화, LLM API 연동, 프롬프트 설계, 모델 선정, RAG/Function Calling/MCP 적용, AI 기능 아키텍처 정의, 비용·성능 최적화, 모니터링·품질 관리 전략을 포함함.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 논리 아키텍처 설계서 | `docs/design/logical-architecture.md` | AI 서비스 경계·통신 확인 |
| 핵심솔루션 | `docs/plan/think/핵심솔루션.md` | AI 활용 기회 식별 |
| 유저스토리 | `docs/plan/design/userstory.md` | AI 기능-유저스토리 매핑 |
| 시퀀스 설계서 | `docs/design/sequence/` | AI 호출 흐름 확인 |
| 클래스 설계서 | `docs/design/class/` | AI 클라이언트 클래스 확인 |
| HighLevel 아키텍처 | `docs/design/high-level-architecture.md` | AI 인프라 일치성 확인 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| AI 서비스 설계서 | `docs/design/ai-service-design.md` |

## 방법론

### 1. 준비

- 논리 아키텍처에서 AI 서비스의 경계, 책임, 통신 방식을 확인
- 핵심솔루션과 유저스토리에서 AI가 관여하는 기능을 목록화
- 시퀀스 설계서에서 AI 호출 흐름을 파악

### 2. 실행

#### 2.1 AI 기능 확인 및 우선순위 정리

> **참고**: AI 서비스의 식별과 경계 정의는 논리 아키텍처 설계(Step 2)에서 이미 완료되었으며, 이후 Step 3~8에서 ai-engineer가 참여하여 AI 관련 설계가 반영되었습니다. 이 단계에서는 이전 단계의 결과를 취합하고 우선순위를 정리합니다.

**수행 내용**:

1. `docs/design/logical-architecture.md`에서 식별된 AI 서비스 및 기능 목록 확인
2. 시퀀스 설계서, API 설계서, 클래스 설계서에 반영된 AI 기능 교차 검증
3. 아래 기준으로 우선순위 정리:

| 우선순위 | 기준 |
|:--------:|------|
| **P1 (MVP 필수)** | 핵심 가치 제안에 직결, 기술 복잡도 낮음~중간, ROI 명확 |
| **P2 (MVP 선택)** | 가치 기여하나 핵심은 아님, 구현 여건에 따라 포함 |
| **P3 (향후 확장)** | 기술 성숙도 부족 또는 MVP 일정 초과 |

#### 2.2 AI 기술 아키텍처 설계

AI 서비스의 내부 아키텍처를 설계합니다.

**기반 프레임워크**: LangChain (기본) — `init_chat_model`로 LLM 제공자를 추상화하고, LCEL로 체인을 구성한다. RAG·Function Calling·Agent 등 복합 패턴도 LangChain 생태계 내에서 통합한다.

| 구성요소 | 설명 |
|---------|------|
| LangChain Core | LLM 호출, 체인 구성, 프롬프트 템플릿 |
| LangGraph | 복잡한 AI 워크플로우 (다단계 추론, 상태 관리, 분기/반복) |
| LangSmith | 프롬프트 디버깅, 트레이싱, 모니터링 (선택) |

**2.2.1 LLM API 연동 설계**

사용할 LLM 제공자와 연동 방식을 정의합니다. LangChain의 LLM 추상화를 통해 제공자 전환을 용이하게 합니다.

```
[설계 항목]
- LLM 제공자: OpenAI / Anthropic (Claude) / Google (Gemini) / Azure OpenAI / Groq 등
- LangChain 연동: init_chat_model (model_provider로 제공자 자동 선택) — ChatOpenAI / ChatAnthropic / ChatGoogleGenerativeAI 등 자동 매핑
- API 엔드포인트: 베이스 URL, 배포 이름 (Azure의 경우)
- 인증 방식: API Key / Managed Identity / OAuth
- SDK: LangChain 통합 SDK (langchain-openai / langchain-anthropic / langchain-google-genai 등)
- API 버전: 사용할 API 버전 명시

[LLM Provider 비교 설계 항목]
| 비교 항목 | OpenAI (GPT-4o) | Anthropic (Claude) | Google (Gemini) | Groq |
|----------|:-:|:-:|:-:|:-:|
| 입력 토큰 단가 ($/1M) | | | | |
| 출력 토큰 단가 ($/1M) | | | | |
| 컨텍스트 윈도우 | | | | |
| Rate Limit (RPM/TPM) | | | | |
| 응답 레이턴시 (체감) | | | | |
| 특화 기능 | | | | |
| 멀티모달 지원 | | | | |
| Function Calling 방식 | tools | tools | function_declarations | tools |
| 스트리밍 지원 | O | O | O | O |
```

**2.2.2 프롬프트 엔지니어링 설계**

각 AI 기능별 프롬프트를 설계합니다.

```
[프롬프트 설계 항목]
- 프롬프트 ID 및 버전: {기능명}-{역할}-v{버전} (예: brif-pro-system-v1.0)
- 시스템 프롬프트: AI 역할, 규칙, 출력 형식 정의
- 사용자 프롬프트 템플릿: 변수({{variable}}) 기반 동적 데이터 주입
- 프롬프트 기법: Zero-shot / Few-shot / Chain-of-Thought 선택 및 근거
- 출력 형식: JSON / 자연어 / 구조화 텍스트
- 파라미터: temperature, max_tokens, top_p 등
- 변수 정의표: 각 변수의 소스, 타입, 예시

[프롬프트 기법 선택 가이드라인]
| 기법 | 적용 시점 | 장점 | 단점 |
|------|---------|------|------|
| Zero-shot | 범용 태스크, 대형 모델 사용 시 | 비용 최소, 프롬프트 간결 | 복잡한 추론에 약함 |
| Few-shot | 특정 출력 형식 보장 필요 시 | 출력 일관성 높음 | 토큰 소비 증가 |
| Chain-of-Thought | 다단계 추론, 수학/논리 문제 | 정확도 향상 | 레이턴시·토큰 증가 |
| System prompt + 구조화 | JSON 출력 강제 필요 시 | 파싱 안정성 | 모델별 지원 차이 |

[파라미터 튜닝 가이드라인]
| 파라미터 | 낮은 값 (0~0.3) | 중간 값 (0.5~0.7) | 높은 값 (0.8~1.0) |
|---------|:-:|:-:|:-:|
| temperature | 분류, 추출, JSON 파싱 | 요약, Q&A | 창작, 브레인스토밍 |
| top_p | 결정론적 출력 | 균형 | 다양한 표현 |
```

**프롬프트 관리 전략**:
- 프롬프트 저장소: 코드 내 하드코딩 금지. 외부 저장소(Blob Storage, DB 등) 권장
- 버전 관리: 프롬프트 변경 시 버전 번호 증가
- 무중단 업데이트: 코드 배포 없이 프롬프트 교체 가능한 구조
- A/B 테스트: variant 프롬프트 동시 운영 지원 구조

**2.2.3 모델 선정**

각 AI 기능별 최적 모델을 선정합니다.

```
[모델 선정 기준]
- 품질: 기능 요구사항을 충족하는 최소 모델 선택 (비용 최적화)
- 레이턴시: 사용자 응답 시간 요구사항 충족 여부
- 비용: 토큰 단가 (입력/출력 별도), 예상 월간 비용
- 제약: 토큰 한도, Rate Limit, 리전 가용성

[선정 결과 형식]
| 기능 | 모델 | 선정 근거 | 입력 단가 | 출력 단가 | 예상 레이턴시 |
|------|------|---------|----------|----------|------------|
```

**모델 폴백 체인**: 주 모델 장애 시 대체 모델 또는 비AI 폴백 정의

**2.2.4 RAG (Retrieval-Augmented Generation) 설계** (해당 시)

외부 지식이 필요한 AI 기능에 대해 RAG 파이프라인을 설계합니다.  
설계 항목·권장 출발값·기본선/확장 구분은 `{NPD_PLUGIN_DIR}/resources/references/rag-indexing-retrieval.md`  
(이하 RAG 참조) 1~3장을 따르며, develop은 여기서 정한 값으로 인덱서·검색기를 구현합니다.

- **원본 문서 확보 방법을 먼저 정함**: 문서 유형·수량·공개 등급을 정리하고 RAG 참조 1.2 추천 규칙으로  
  실제 문서 제공 / 공개 문서 수집 / 가상 문서 합성 / 기존 시스템 추출 중 추천 방법과 사유를 기록  
  (develop Phase 0에서 이 추천값으로 사용자에게 선택받음)
- 원천이 DB 행(정형 데이터)뿐이면 RAG 대신 DB 조회 API·NL2SQL을 우선 검토
- **기본선으로 시작**: 확장 기법(리랭크, 질문유형 판정, 검색결과 판정, 질문 변환, 머리말 삽입,  
  Contextual Retrieval)은 도입 신호(RAG 참조 2장)가 예상될 때만 넣고 근거를 적음

```
[RAG 설계 항목]
- 원본 문서:
  - 문서 유형·수량·공개 등급: {약관 10건(public), 상담 매뉴얼 5건(internal) 등}
  - 확보 방법(추천): {실제 문서 제공 | 공개 문서 수집 | 가상 문서 합성 | 기존 시스템 추출} — {추천 사유}
  - 개인정보 포함 여부·라이선스: {가명처리 대상 유형 / 공개 문서 라이선스}
- 인덱싱 파이프라인:
  - 문서 로더: {PyMuPDF(AGPL 확인) / pdfplumber / Docling}, OCR: {없음 | 필요 사유}
  - 정제·가명처리: {제거 대상(머리말·꼬리말·쪽 번호) / 개인정보 유형별 처리(유형 토큰·가명 ID·일반화)}
  - 청킹: 1순위 구분자(대상 단위) {제N조 / 상품 / 상담 건}, 2순위 이하 {항·문단 → 문장},
    크기·중첩 {512·128 토큰}, 메타데이터 {source·doc_type·version·access_level·page·section}
  - 임베딩 모델·차원: {OpenAI text-embedding-3-small(1536) / BGE-M3 / KURE-v2 등}
  - 벡터DB: {Chroma(기본) / pgvector / 관리형 DB}, 컬렉션 구성 {1개 + 메타데이터 구분}
  - BM25: 형태소 분석 {Kiwi}, 사용자 사전·별칭 사전 대상 {상품명·기관명 등}
  - 게시: {자동 게시 | 승인 후 게시}, 이전 세대 보관 {3}개, 인덱싱 주기 {배치 / 문서 변경 시}
- 검색 파이프라인:
  - 권한: 역할별 열람 가능 공개 등급 {guest·member: public / staff: public·internal}, 소유자 필드 {owner_id}
  - 검색 방식: {vector | hybrid(가중합 Vector 0.6 + BM25 0.4) | hybrid + 리랭크}, Top-K {5}
  - 리랭크(확장): {bge-reranker-v2-m3 / Cohere rerank API}
  - 질문유형 판정·검색결과 판정·질문 변환(확장): {사용 여부}, 기준값 출발값 {lower 0.3 / upper 0.7}
  - 답변: 문장마다 청크ID·인용문, 인용 검증 실패 시 재작성 {2}회 후 「확인 필요」
- GraphRAG 검토:
  - 적용 여부: {엔티티 간 관계 추론이 필요한 경우 검토}
  - 지식 그래프 구축: {엔티티 추출 → 관계 추출 → 그래프 저장소(Neo4j 등)}
  - 검색 방식: {로컬 검색(엔티티 중심) / 글로벌 검색(커뮤니티 요약) / 하이브리드}
  - 벡터 RAG vs GraphRAG 판단 기준: 단순 유사도 검색이면 벡터 RAG, 다단계 관계 추론이 필요하면 GraphRAG
- 평가: 평가셋 {20~25문항(단순·복합·잡담·범위 밖)}, 합격선 {recall@5 0.8 / 범위 밖 처리 1.0 / 인용 통과율 0.9},
  RAGAS {Faithfulness, Answer Relevancy, Context Precision·Recall}

[RAG 품질 튜닝 전략] — 평가셋에서 신호가 보일 때 하나씩 추가
| 도입 신호 | 기법 |
|----------|------|
| 정답 근거가 후보에는 있으나 상위 Top-K 밖 | 리랭크 (Cross-Encoder) |
| 코드·상품명 질문이 자주 빗나감 | 사용자 사전 보강, 별칭 사전 |
| 인사·잡담에도 검색, 복합 질문에서 한쪽만 답함 | 질문유형 판정 |
| 근거가 질문과 어긋나는데도 답변 생성 | 규칙 채점 + 질문 변환 (Multi-Query / HyDE / Step-Back) |
| 청크만으로는 대상(상품·조항)을 알 수 없음 | 머리말 삽입, Contextual Retrieval |
| 한국어 문서 검색 품질 부족 | 다국어·한국어 임베딩 모델 (multilingual-e5, BGE-M3, KURE-v2) |
```

**2.2.5 Function Calling 설계** (해당 시)

LLM이 외부 도구를 호출해야 하는 기능에 대해 설계합니다.

```
[Function Calling 설계 항목]
- 도구 정의: {함수명, 설명, 파라미터 스키마}
- 호출 방식: {순차 / 병렬 / 자동 선택}
- LLM 제공자별 구현:
  - OpenAI: tools + tool_choice 파라미터
  - Claude: tools 배열 + tool_use 응답
  - Gemini: function_declarations
- 보안: 도구 실행 권한 범위 제한, 입력 검증

[FC 호출 패턴 비교]
| 패턴 | 설명 | 적용 시점 |
|------|------|---------|
| 순차 호출 | 도구 결과를 다음 호출의 입력으로 사용 | 의존적 도구 체인 |
| 병렬 호출 | LLM이 다수 도구를 동시 호출 요청 | 독립적 도구 조합 |
| 스트리밍 FC | 도구 호출 결과를 스트리밍으로 반환 | 실시간 UX |

[Provider별 FC 차이점]
| 항목 | OpenAI | Claude | Gemini |
|------|--------|--------|--------|
| 파라미터 | tools + tool_choice | tools 배열 | function_declarations |
| 응답 형식 | tool_calls[] | tool_use content block | functionCall |
| 병렬 호출 | parallel_tool_calls=true | 자동 병렬 | automatic_function_calling |
| 고유 기능 | 커스텀 도구 스키마 | 서버 사이드 도구 | 자동 함수 호출 |
```

**2.2.6 MCP (Model Context Protocol) 설계** (해당 시)

표준화된 도구 연동이 필요한 경우 MCP 아키텍처를 설계합니다.
기준 명세는 **MCP 2026-07-28 개정판**이며, 개정 전 방식(세션·핸드셰이크 기반)으로 설계하지 않습니다.  

**MCP 적용 판단**
- 적용: 같은 도구·데이터를 여러 AI 앱·에이전트가 공유하거나, 도구·데이터 제공처가 계속 늘어나는 경우  
  (제공처마다 연동 코드를 따로 두지 않고 `tools/list`·`tools/call` 등 표준 요청으로 통일)
- 미적용: 단일 AI 서비스 내부에서만 쓰는 소수 도구 → 2.2.5 Function Calling으로 직접 연동

```
[MCP 설계 항목]
- 구성: 호스트(사용자 앱) - 클라이언트(호스트 내부, 서버와 1:1 연결) - 서버(Tools·Resources·Prompts 제공)
- 프로토콜: JSON-RPC 2.0, 프로토콜 버전 2026-07-28
- 전송 방식:
  - stdio: 같은 컴퓨터. 클라이언트가 서버 프로세스를 실행하고 stdin/stdout으로 통신 (로컬 도구)
  - Streamable HTTP: 원격 서버. 단일 엔드포인트(예: /mcp)에 POST, 응답은 JSON 1회 또는 SSE 스트림
- 무상태 요청 (2026-07-28 핵심 변경):
  - initialize 핸드셰이크·Mcp-Session-Id 세션 없음. 요청 하나만으로 처리 가능하게 설계
  - 요청마다 params._meta에 protocolVersion, clientCapabilities, clientInfo 포함 (로그 필요 시 logLevel)
  - 서버 다중화 시 세션 고정(sticky session) 불필요 → 서버 수 증설로 처리량 확장
  - 끊김 복구(Last-Event-ID 재개) 없음 → 클라이언트는 새 요청으로 재시도 (재시도 안전성 고려)
- 서버 정보 확인: server/discover 서버 구현 필수(MUST), 클라이언트 호출은 선택
  (응답: supportedVersions, capabilities, serverInfo, 캐시 힌트)
- 서버 기능(Primitives):
  - Tools: 실행 가능한 도구. 모델이 도구·입력값 제안 → 호스트 앱이 실행 여부 판단
  - Resources: URI로 읽는 데이터·문서. 호스트 앱이 참조 자료 선택
  - Prompts: 입력값을 받아 메시지를 만드는 템플릿. 호스트 앱이 선택하고 입력값 지정
- MCP 서버 목록: {서버명, 전송 방식, 제공 Tools/Resources/Prompts, 인증 방식, 캐시 힌트}
- 캐시 힌트: 목록·읽기 결과에 ttlMs(유효 시간, 밀리초)와 cacheScope(public / private) 지정
  - 적용 대상: server/discover, tools/list, prompts/list, resources/list, resources/templates/list, resources/read
  - 사용자별 데이터는 private, 모든 사용자 공통 데이터만 public
  - 도구 목록 정렬 순서를 일정하게 유지 (클라이언트 캐시·LLM 프롬프트 캐시 적중률 향상)
- 고급 기능:
  - MRTR(Multi Round-Trip Requests): 서버가 추가 입력이 필요하면 결과 대신
    resultType=input_required, inputRequests(예: elicitation/create 폼), requestState를 응답
    → 클라이언트가 입력을 채워 새 JSON-RPC id로 재요청 (inputResponses + requestState)
    - 사용 범위: tools/call, resources/read, prompts/get 에서만
    - requestState: 클라이언트는 열어보지 않고 그대로 반환. 서버는 서명·암호화로 변조를, 만료 시간으로 재사용을 방지
    - 클라이언트 재요청 횟수 상한 지정 (무한 반복 방지)
  - 변경 알림 구독: subscriptions/listen 요청 하나로 스트림 유지
    - 구독 필터: toolsListChanged, promptsListChanged, resourcesListChanged, resourceSubscriptions(지정 URI)
    - 알림에는 변경 사실만 담김 → 수신 측이 tools/list, resources/read 등으로 재조회
  - 진행률·로그: 요청 단위 옵트인. 해당 요청의 응답 흐름으로만 전달 (구독 스트림과 별개)
    - 진행률: 호출마다 progressToken 지정 / 로그: _meta의 logLevel 지정
    - Python SDK v2의 서버 측 로그 헬퍼(`ctx.info` 등)는 폐지 예고(SEP-2577) → 서버 로그는 표준 logging,  
      클라이언트에 보일 상태는 진행률로 전달
  - Tasks 확장(공식 확장, SEP-2663): 수분 이상 작업, 사람 승인 대기, 연결이 자주 끊기는 환경
    - tools/call 즉시 taskId 반환 → tasks/get으로 상태·결과 조회
    - 클라이언트·서버 양쪽이 지원을 선언해야 사용. 적용 전 사용 SDK의 지원 여부 확인
- 인증/인가: 2.2.6.2 참조
- SDK: MCP Python SDK v2 — 서버 MCPServer, 클라이언트 Client
  - initialize 호출 없음. v1 API(FastMCP, ClientSession) 사용 금지 (v2에서 import 실패)
  - 도구·리소스·프롬프트 스키마는 타입 힌트와 docstring에서 자동 생성 → 함수 docstring이 곧 도구 설명
- 호스트 앱 클라이언트 운용: 사용자 세션마다 Client 하나를 유지하여 캐시 재사용
  - 요청마다 새 Client 생성 금지 (캐시가 매번 사라져 모든 요청이 서버로 전달됨)
  - 로그아웃·유휴 만료 시 해당 Client 종료
- Layered(DIP) 배치 (2.7 참조):
  - 자체 MCP 서버: presentation 진입점(mcp_server.py). 업무 로직은 application 서비스를 호출
  - 외부 MCP 서버 호출: application에 포트 정의 → infrastructure 어댑터가 MCP Client로 구현
```

**2.2.6.1 폐지 예고(Deprecated) 기능 대체** — 명세에는 남아 있으나 신규 설계에서는 대체 방법을 사용

| 폐지 예고 기능 | 대체 방법 |
|---------------|----------|
| Roots (roots/list) | 도구 인자, 리소스 URI 또는 서버 설정으로 전달 |
| Sampling (sampling/createMessage) | LLM 제공사 API에 직접 연동 |
| Logging (logging/setLevel) | 요청 _meta의 logLevel. stdio는 stderr, 관측은 OpenTelemetry |
| 구형 HTTP+SSE 전송 | Streamable HTTP |
| OAuth 동적 등록(DCR) | CIMD. 구형 인가 서버 호환 시에만 DCR 유지 |
| initialize 핸드셰이크, ping | 제거. 요청마다 _meta 동봉, 필요 시 server/discover |
| resources/subscribe + GET 스트림 | subscriptions/listen |

- 서버가 클라이언트에게 묻던 요청(sampling, roots)은 MRTR 응답의 inputRequests 항목으로 표현
- elicitation/create는 유지되며 MRTR의 대표 사례임

**2.2.6.2 인증/인가 설계** (HTTP 전송 시, 적용 여부는 선택)

MCP 표준 인증·인가 방식은 OAuth 2.1임. MCP 서버는 받은 Bearer 토큰만 검증하므로(JWT 로컬 검증 또는 인가 서버 확인)  
아래 클라이언트 유형을 한 서버에 함께 연결할 수 있음.

| 클라이언트 유형 | 토큰 발급 흐름 | 실행 위치 | 사용 예 |
|----------------|---------------|----------|--------|
| Public Client (secret 보관 불가) | 인가 코드 + PKCE (사용자 로그인) | 사용자 PC, 브라우저 | 데스크톱 AI 앱, IDE 플러그인 |
| Confidential Client (secret 보관 가능) | 인가 코드 + PKCE + client secret (사용자 로그인) | 서버(VM, 컨테이너) | 사용자가 로그인하는 웹 서비스 |
| Client Credentials (공식 확장) | client_id + client_secret으로 토큰 발급 (사용자 없음) | 서버(VM, 컨테이너) | 서비스 간 호출, 배치 작업 |

- 2026-07-28 변경 사항 반영  
  - 인가 응답에 iss가 오면 클라이언트가 반드시 발급자 검증 (RFC 9207)
  - 신규 연동은 CIMD(Client ID Metadata Documents) 권장: 앱 정보 문서의 HTTPS 주소를 client_id로 사용  
    문서에 client_id(문서 자신의 주소), client_name, redirect_uris 기재. 인가 서버가 문서를 읽어 앱 정보 검증
  - client_id 사전 등록이 가능하면 사전 등록 값 사용, 불가하면 CIMD 사용
  - 구형 인가 서버에서 DCR을 쓰는 경우 application_type 지정 필수
  - client_id·secret은 발급한 인가 서버에만 사용. 인가 서버가 바뀌면 다시 등록
- 내부 JWT(자체 발급) 방식은 프로토타입·내부 시스템 한정. 운영 HTTP 인가는 OAuth 2.1 기반 명세 준수
- 설계서 기재 항목: 클라이언트 유형, 인가 서버, 토큰 검증 방식(로컬 JWT / 인가 서버 확인), 스코프, 토큰 만료·갱신 방식

**2.2.7 MAS (Multi-Agent System) 설계** (해당 시)

복수 AI 에이전트 협업이 필요한 기능에 대해 설계합니다.

```
[MAS 설계 항목]
- 아키텍처 패턴: {Orchestrator / Choreography / Hierarchical}
- 에이전트 정의: {역할, 도구, 모델}
- 상태 관리: {LangGraph Checkpointer / 외부 DB}
- 내부 통신: {직접 호출 / 메시지 큐 / 이벤트}
- 외부 통신: {API / MCP}
- 프레임워크: {LangGraph / AutoGen / CrewAI / 직접 구현}

[MAS 아키텍처 패턴 비교]
| 패턴 | 설명 | 적용 시점 |
|------|------|---------|
| Orchestrator (중앙 관리) | 하나의 에이전트가 다른 에이전트를 지휘 | 명확한 단계별 워크플로우 |
| Choreography (자율 협업) | 에이전트들이 메시지 기반으로 자율 협업 | 이벤트 기반, 느슨한 결합 |
| Hierarchical (계층적) | 계층별 역할 분리 (관리자 → 실행자) | 복잡한 다단계 작업 |

[LangGraph 워크플로우 설계 항목]
- 상태(State) 정의: TypedDict 기반 그래프 상태
- 노드(Node) 정의: 각 처리 단계
- 엣지(Edge) 정의: 노드 간 전이 조건
- 조건부 분기: should_continue 함수 정의
- Checkpointer: MemorySaver / SqliteSaver / PostgresSaver
- Human-in-the-Loop: interrupt_before / interrupt_after
```

**2.2.8 멀티턴 대화 설계** (해당 시)

대화형 AI 기능에 대해 세션 관리 및 컨텍스트 유지 전략을 설계합니다.

```
[멀티턴 대화 설계 항목]
- 대화 관리 방식: 클라이언트 사이드 / 서버 사이드
  - 클라이언트: 프론트엔드가 전체 대화 이력을 전송 (Stateless 서버)
  - 서버: 세션 ID로 서버가 대화 이력 관리 (Redis/DB 저장)
- 컨텍스트 윈도우 전략:
  - 슬라이딩 윈도우: 최근 N턴만 유지
  - 요약 윈도우: 오래된 대화를 LLM으로 요약 후 컨텍스트에 포함
  - 토큰 기반: 총 토큰 수 제한 내에서 관리
- 세션 저장소: Redis / DB / In-memory
- 세션 TTL: 비활성 세션 만료 시간
```

**2.2.9 멀티모달 AI 설계** (해당 시)

이미지, 문서, 음성 등 다양한 입력을 처리하는 AI 기능을 설계합니다.

```
[멀티모달 AI 설계 항목]
- VLM (Vision Language Model): (해당 시)
  - 이미지 분석 대상: {이미지 유형, 분석 목적}
  - 모델: GPT-4o / Gemini Vision / Qwen-VL 등
  - 입력 형식: Base64 / URL / File upload
  - 출력 형식: 구조화 JSON / 자연어 설명

- PDF/문서 처리: (해당 시)
  - 처리 방식: 규칙 기반(PyMuPDF) / AI 기반(IBM Docling)
  - 추출 대상: 텍스트 / 테이블 / 이미지
  - 출력 형식: Markdown / JSON
  - RAG 인덱싱과의 통합: PDF → 청킹 → 임베딩 파이프라인

- STT (Speech-to-Text): (해당 시)
  - API: OpenAI Whisper / Google STT / 로컬 모델
  - 화자 분리(Diarization): 필요 여부
  - 지원 언어 및 파일 형식

- TTS (Text-to-Speech): (해당 시)
  - API: OpenAI TTS / Google TTS / 로컬 모델
  - 음성 모델: 사용할 음성 선택
  - 스트리밍 지원 여부
```

**2.2.10 외부 데이터 소스 통합 설계** (해당 시)

웹검색, YouTube 등 외부 실시간 데이터 소스와의 통합을 설계합니다.

```
[외부 데이터 소스 설계 항목]
- 웹검색: (해당 시)
  - 검색 API: Tavily / DuckDuckGo / Google Custom Search
  - Agent 통합: LangGraph 기반 멀티소스 Agent
  - 캐싱: 검색 결과 캐싱 TTL
  - 안정성: 재시도/폴백/Circuit Breaker

- YouTube/동영상: (해당 시)
  - 트랜스크립트 추출 / 요약
  - 데이터 소스로 RAG 통합

- 멀티소스 RAG:
  - 복수 데이터 소스 조합 전략
  - 소스별 가중치 / 우선순위
```

**2.2.11 Local LLM 설계** (해당 시)

온프레미스 또는 프라이버시 요구사항이 있는 경우 Local LLM 옵션을 설계합니다.

> **참고**: Local LLM은 설계 전용 섹션이며, 개발 가이드에서는 `init_chat_model(model_provider="ollama")`를 통한 연동만 간략히 안내한다 (별도 구현 단계 없음). 인프라 세팅이 프로젝트마다 크게 달라 범용 개발 가이드화가 어렵기 때문이다.

```
[Local LLM 설계 항목] (해당 시)
- 적용 시점: 데이터 프라이버시 / 오프라인 / 비용 절감 요구 시
- 런타임: Ollama / vLLM / llama.cpp
- 모델 선택: 용도별 모델 (코드 생성, 한국어 특화 등)
- 양자화: 4-bit / 8-bit GPTQ/GGUF
- 하드웨어: GPU VRAM 요구사항
- LangChain 연동: init_chat_model(model_provider="ollama")
- 성능 최적화: GPU 레이어, 컨텍스트 크기 지정 등
```

#### 2.3 AI API 설계

AI 서비스가 제공하는 내부 API를 설계합니다.

```
[API 설계 항목]
- 엔드포인트: {HTTP Method} {Path}
- 요청 스키마: JSON 형식, 필수/선택 필드
- 응답 스키마: JSON 형식, AI 생성 결과 + 메타데이터(source, model_used)
- 요청 헤더: trace_id 전파, 사용자 티어, 타임아웃 힌트
- 타임아웃: 기능별 타임아웃 설정 (LLM 모델 성능 고려)
- 비동기 처리: 호출자 ↔ AI 서비스 간 비동기 통신 방식
```

#### 2.4 에러 핸들링 및 복원력 설계

```
[에러 분류 및 처리 전략]
- HTTP 429 (Rate Limit): 즉시 폴백, 재시도 없음
- HTTP 500/503 (서버 오류): 지수 백오프 재시도 (최대 N회) → Circuit Breaker
- HTTP 400 (잘못된 요청): 재시도 없음, 로깅 후 폴백
- Timeout: 즉시 폴백 (사용자 대기 최소화)
- JSON 파싱 실패: 폴백 + 프롬프트 검토 알림

[Circuit Breaker 설정]
- slidingWindowSize: {윈도우 크기}
- failureRateThreshold: {실패율 임계값 %}
- waitDurationInOpenState: {대기 시간}
- permittedCallsInHalfOpenState: {테스트 호출 수}

[폴백 전략]
- 템플릿 기반 폴백: AI 없이 규칙 기반 응답 생성
- 캐시 폴백: 이전 AI 응답 재사용
- Graceful Degradation: 기능 축소 제공 + 사용자 안내 메시지
```

#### 2.5 비용 및 성능 최적화 설계

```
[토큰 사용량 예측]
| 기능 | 모델 | 입력 tokens | 출력 tokens | 일 호출 수 | 월간 비용 |
|------|------|:-----------:|:-----------:|:----------:|:--------:|

[비용 최적화 전략]
- 응답 캐싱: 동일 입력 조건의 AI 응답 캐싱 (키 설계, TTL)
- 배치 처리: 복수 항목을 단일 API 호출로 처리
- 최소 적합 모델: 각 기능에 충분한 최소 모델 선택
- 프롬프트 최적화: 불필요한 토큰 제거, 시스템 프롬프트 공유
- Azure OpenAI Prompt Caching: 동일 prefix 자동 할인 (해당 시)

[성능 최적화 전략]
- 레이턴시 목표: 기능별 p95 응답시간 목표
- 스트리밍: 사용자 체감 응답 속도 개선 (SSE)
- 비동기 호출: 논블로킹 I/O (asyncio, WebClient 등)
- 사전 생성: 스케줄러 기반 AI 응답 미리 생성
```

#### 2.6 모니터링 및 품질 관리 설계

```
[모니터링 지표]
| 지표 | 설명 | 목표값 | Alert 기준 |
|------|------|:------:|----------|
| AI 응답 성공률 | 폴백 제외 AI 생성 비율 | > 95% | < 90% |
| 평균 응답 레이턴시 | AI 전체 응답시간 | p95 < {N}초 | p95 > {N}초 |
| Circuit Breaker 상태 | Open 전환 횟수 | 0회/일 | Open 발생 |
| 토큰 사용량 | 일일 모델별 소비량 | 예산 내 | 90% 초과 |
| 파싱 실패율 | AI 응답 스키마 불일치 | < 1% | > 5% |

[품질 추적]
- 프롬프트 버전별 성능 비교 (레이턴시, 성공률, 토큰 효율)
- A/B 테스트: 프롬프트 변경 시 점진적 배포 및 비교 평가
- 사용자 행동 기반 품질 신호 (클릭률, 완료율 등 간접 지표)

[장애 대응 시나리오]
| 시나리오 | 감지 방법 | 자동 대응 | 수동 대응 |
|---------|---------|---------|---------|
```

#### 2.7 AI 서비스 구조 설계

AI 서비스의 내부 디렉토리 구조와 컴포넌트를 설계합니다.
구조는 `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md`(Layered + DIP)를 따릅니다.  

- 외부 기술(LLM SDK, LangChain·LangGraph, 벡터 DB, HTTP 클라이언트)은 `infrastructure`에만 배치
- `application`은 포트(Protocol)와 업무 흐름만 소유하며 외부 기술을 import하지 않음
- 구현체 선택(예: LLM 제공자 전환)은 `bootstrap.py`에서만 수행
- 파일이 커지면 계층 폴더 안에서 파일을 나누고, 계층 폴더 자체는 새로 만들지 않음

```
[서비스 구조 예시]
{service-name}/
├── app/
│   ├── domain/                    # 순수 업무 규칙 (외부 의존 없음)
│   ├── application/
│   │   ├── models.py              # 요청·응답·오류 DTO (pydantic)
│   │   ├── ports.py               # LanguageModelPort, CachePort, RetrieverPort 등
│   │   └── services.py            # AI 업무 흐름, 폴백 분기, 멀티턴 대화 흐름
│   ├── infrastructure/
│   │   ├── {provider}_gateway.py  # LanguageModelPort 구현 (프롬프트 조합·구조화 출력 포함)
│   │   ├── prompts.py             # 프롬프트 템플릿 로더
│   │   ├── cache_repository.py    # CachePort 구현 (AI 응답 캐시)
│   │   ├── rag_*.py               # RetrieverPort 등 구현: 인덱서·리트리버·임베딩 (해당 시)
│   │   ├── tools.py               # Function Calling 도구 어댑터 (해당 시)
│   │   ├── mcp_*_client.py        # 외부 MCP 서버 호출 어댑터 — MCP Client로 포트 구현 (해당 시)
│   │   ├── graph.py               # LangGraph 워크플로우·MAS 에이전트 — {이름}GraphPort 구현 (해당 시)
│   │   ├── multimodal_*.py        # VLM/STT/TTS 어댑터 (해당 시)
│   │   ├── external_*.py          # 외부 데이터 소스 어댑터 (웹검색 등, 해당 시)
│   │   └── settings.py            # 환경변수·.env 설정 로딩
│   ├── presentation/
│   │   ├── api.py                 # FastAPI 진입점 — create_app(service=None)
│   │   └── mcp_server.py          # MCP 서버 진입점 — MCPServer(SDK v2) (해당 시)
│   └── bootstrap.py               # 구현체 생성·주입 (조립 지점)
├── tests/                         # 가짜 포트 주입 테스트
└── run_api.py                     # 실행 진입 스크립트 (presentation 또는 bootstrap만 호출)
```

#### 2.8 HighLevel 아키텍처 일치성 검증

AI 서비스 설계가 기존 산출물과 일치하는지 검증합니다.

```
[검증 항목]
| 기존 산출물 항목 | 본 설계서 구현 | 일치 여부 |
|---------------|-------------|:--------:|
```

- 2.7 구조가 `python-layered-architecture-guide.md` §7 DIP 위반 신호에 해당하지 않는지 함께 확인

### 3. 검토

- 모든 AI 기능이 유저스토리와 매핑되는지 확인
- 논리 아키텍처의 AI 서비스 경계와 일치하는지 확인
- 폴백 전략이 모든 장애 시나리오를 커버하는지 확인
- 비용 예측이 예산 범위 내인지 확인
- HighLevel 아키텍처 정의서와 일치성 검증

## 출력 형식

```markdown
# AI 서비스 설계서

> 작성자: {닉네임} ({역할})
> 작성일: {날짜}
> 근거: {참조 산출물 목록}

## 1. AI 기능 확인 및 우선순위
### 1.1 이전 단계 식별 AI 기능 목록
### 1.2 우선순위 정리 (P1/P2/P3)
### 1.3 MVP vs 향후 확장 구분

## 2. AI 모델 선정
### 2.1 기능별 모델 매핑
### 2.2 모델 선정 근거
### 2.3 LLM API 배포 설정

## 3. AI API 연동 설계
### 3.1 LLM API 엔드포인트
### 3.2 요청/응답 스키마
### 3.3 Rate Limiting 및 토큰 사용량 관리
### 3.4 에러 핸들링 및 재시도 전략
### 3.5 비용 최적화 전략

## 4. 프롬프트 설계
### 4.1 {기능1} 프롬프트
### 4.2 {기능2} 프롬프트
### 4.N 프롬프트 버전 관리 전략

## 5. AI 기능 아키텍처
### 5.1 AI 파이프라인 전체 흐름도 (Mermaid)
### 5.2 {기능1} AI 흐름 (Mermaid Sequence)
### 5.N AI 서비스 구조

## 6. RAG 설계 (해당 시)
### 6.1 원본 문서와 인덱싱 파이프라인 (문서 유형·확보 방법 추천·정제·청킹·임베딩·벡터DB·BM25·게시)
### 6.2 검색 파이프라인 (권한·검색 방식·융합·리랭크·판정·인용 답변)
### 6.3 평가 및 튜닝 (평가셋·합격선·도입 신호별 확장 기법)

## 7. Function Calling 설계 (해당 시)
### 7.1 도구 정의 및 호출 패턴
### 7.2 Provider별 구현 방식

## 8. MCP 설계 (해당 시, MCP 2026-07-28 기준)
### 8.1 MCP 적용 범위 및 서버 목록 (전송 방식, 무상태 요청, server/discover)
### 8.2 서버 기능 정의 (Tools, Resources, Prompts, 캐시 힌트)
### 8.3 고급 기능 (MRTR, 변경 알림 구독, 진행률·로그, Tasks 확장)
### 8.4 인증·인가 (클라이언트 유형, OAuth 2.1 흐름, CIMD)
### 8.5 폐지 예고 기능 대체 확인

## 9. MAS 설계 (해당 시)
### 9.1 에이전트 정의 및 아키텍처 패턴
### 9.2 LangGraph 워크플로우

## 10. 멀티턴 대화 설계 (해당 시)

## 11. 멀티모달 AI 설계 (해당 시)
### 11.1 VLM / PDF / STT / TTS

## 12. 외부 데이터 소스 통합 설계 (해당 시)
### 12.1 웹검색 / YouTube / 멀티소스 RAG

## 13. Local LLM 설계 (해당 시)

## 14. 성능 및 비용 최적화
### 14.1 토큰 사용량 예측
### 14.2 캐싱 전략 상세
### 14.3 배치 처리 가능 영역

## 15. 모니터링 및 품질 관리
### 15.1 AI 응답 품질 모니터링 지표
### 15.2 프롬프트 성능 추적
### 15.3 A/B 테스트 전략
### 15.4 장애 대응 시나리오

## 16. HighLevel 아키텍처 일치성 검증

## 17. 구현 우선순위 및 일정
```

## 품질 기준

### 완료 체크리스트
- [ ] 모든 AI 기능이 유저스토리 ID와 매핑됨
- [ ] 논리 아키텍처의 AI 서비스 경계와 일치
- [ ] 모델 선정 근거가 명확함 (비용, 레이턴시, 품질)
- [ ] 모든 프롬프트에 버전 ID가 부여됨
- [ ] 모든 AI API에 요청/응답 스키마가 정의됨
- [ ] 폴백 전략이 모든 장애 시나리오를 커버함
- [ ] 비용 예측이 예산 범위 내임
- [ ] Circuit Breaker 설정이 명시됨
- [ ] 모니터링 지표와 Alert 기준이 정의됨
- [ ] HighLevel 아키텍처 정의서와 일치성 검증 완료
- [ ] RAG/FC/MCP/MAS 해당 시 설계 포함
- [ ] RAG 해당 시 원본 문서 확보 방법(추천·사유)·권한 규칙·평가셋 합격선 명시 (RAG 참조 3장 항목)
- [ ] MCP 설계가 2026-07-28 명세 기준임 (무상태 요청, server/discover 구현, 폐지 예고 기능 미사용, SDK v2)
- [ ] 멀티턴 대화 설계 포함 (해당 시)
- [ ] 멀티모달 AI 설계 포함 (VLM/PDF/STT/TTS — 해당 시)
- [ ] 외부 데이터 소스 통합 설계 포함 (웹검색/YouTube — 해당 시)
- [ ] Local LLM 설계 포함 (해당 시)
- [ ] LLM Provider 비교표 작성 완료
- [ ] 프롬프트 기법 선택 근거 명시

## 주의사항

- **"AI를 위한 AI" 금지**: 측정 가능한 사용자 가치가 있는 AI 기능만 설계
- **최소 적합 모델 원칙**: 기능 요구사항을 충족하는 가장 저렴한 모델 선택
- **폴백 필수**: AI 장애 시에도 서비스 연속성 보장 (비AI 폴백)
- **프롬프트 하드코딩 금지**: 외부 저장소 기반 관리 권장
- **비용 통제**: Rate Limiting + 토큰 사용량 모니터링 필수
- 설계 공통 원칙: `{NPD_PLUGIN_DIR}/resources/guides/design/common-principles.md` 준용
