# Phase 0 사전 설정·진행 모드 가이드

> 본 가이드는 `skills/develop/SKILL.md > Phase 0`에서 호출됨.
> 6개 Step(RAG 사용 시 Step 4-1 추가)의 사용자 입력 수집·환경변수 검증·진행 모드 결정 절차를 정의.

## 입력

- `docs/design/high-level-architecture.md` (Step 1, Step 2, Step 4 판별 소스)
- `docs/design/external-integrations.md` (Step 4 외부 연동 목록, 없으면 Step 4의 대체 식별 사용)
- `docs/design/ai-service-design.md` (Step 4 대체 식별 소스, Step 4-1 RAG 설계 6장)
- 프로젝트 루트 `.env`, `.env.example` (Step 2~4 크리덴셜 적재 위치)

## 공통 원칙

- **자동 진행 보장**: Phase 1 이후 실행 중 사용자 입력이 필요한 항목을 본 Phase에서 사전에 모두 수집
- **'나중에 설정' 옵션**: 크리덴셜 미발급 시 `.env.example`에 키만 빈 값으로 추가하고 후속 Step에서 코드 구현만 진행
- **저장 위치 분리**:
  - 크리덴셜·시크릿 → `{PROJECT_DIR}/.env` (Git 미커밋)
  - 키 템플릿 → `{PROJECT_DIR}/.env.example` (Git 커밋)
  - 진행 모드·개발 범위·지원 변수 → `{PROJECT_DIR}/AGENTS.md > ## 워크플로우 진행상황 > ### develop`

---

## Step 1. 개발 범위 결정

`docs/design/high-level-architecture.md`의 **"14. 구현 로드맵 > 14.1 개발 단계"** 섹션을 읽어 프로젝트별 개발 단계를 추출.

1. 해당 섹션의 테이블(단계, 기간, 주요 산출물, 마일스톤)을 파싱
2. 추출된 단계 목록을 사용자에게 표시하고 이번에 구현할 범위를 선택받음

<!--ASK_USER-->
{"title":"개발 범위 선택","questions":[
  {"question":"HighLevel 아키텍처 정의서(14.1 개발 단계)에서 이번에 구현할 단계를 선택해 주세요.\n\n{추출된 Phase 테이블 표시}\n\n(복수 선택 가능)","type":"checkbox","options":["{Phase 1: 주요산출물 — 마일스톤}","{Phase 2: 주요산출물 — 마일스톤}","{Phase N: ...}"]}
]}
<!--/ASK_USER-->

> **범위 결정 효과**: 선택된 Phase의 **주요 산출물·마일스톤**이 이후 모든 Step의 개발 범위가 됨.
> - Phase 1 / Step 1 (AI 개발 키트 컴파일)은 선택된 Phase 범위 내의 기능만 계획에 포함
> - Phase 1 ~ Phase 4의 각 작업도 선택 범위에 해당하는 기능만 구현
> - 선택하지 않은 Phase의 기능은 모든 Step에서 제외

**저장**: 선택 결과를 `AGENTS.md > ### develop > 개발 범위`에 기록.

---

## Step 2. OAuth2 크리덴셜 확인 (조건부)

1. `docs/design/high-level-architecture.md`의 `보안 요구사항 > 인증/인가` 항목을 읽음
2. 인증 방식을 판별:
   - `JWT`, `토큰 기반`, `자체 인증` → **JWT 인증** → 이 Step 건너뜀
   - `OAuth2`, `소셜 로그인`, `Google`, `카카오`, `네이버`, `OIDC`, `Federated` → **OAuth2 인증** → 아래 진행
   - `JWT` + `OAuth2/소셜` 모두 언급 → **하이브리드** → 아래 진행
3. OAuth2/하이브리드인 경우, `{PROJECT_DIR}/.env` 파일에 해당 Provider의 크리덴셜이 이미 설정되어 있는지 확인
4. 크리덴셜이 없으면 사용자에게 요청:

<!--ASK_USER-->
{"title":"OAuth2 소셜 로그인 크리덴셜 요청","questions":[
  {"question":"설계서에 OAuth2 소셜 로그인({식별된 Provider 목록})이 정의되어 있습니다.\n\n통합 테스트를 위해 각 Provider의 **Client ID**와 **Client Secret**이 필요합니다.\n아직 발급받지 않으셨다면, 아래 가이드를 참조하여 등록해 주세요:\n\nProvider별 앱 등록 가이드: {NPD_PLUGIN_DIR}/resources/guides/develop/oauth-guide.md\n\n{Provider별 필요 환경변수 목록 표시}\n\n크리덴셜을 입력해 주세요. (아직 미발급이면 '나중에 설정'을 선택하세요)","type":"text"}
]}
<!--/ASK_USER-->

5. 사용자가 크리덴셜을 제공하면 `.env` 파일에 반영
6. '나중에 설정'을 선택한 경우: `.env.example`에 해당 환경변수 키를 빈 값으로 추가

> **참조 문서**: `{NPD_PLUGIN_DIR}/resources/guides/develop/oauth-guide.md` — GitHub/Google/Kakao 앱 등록 절차,  
> 필요 환경변수, Redirect URI 패턴, 백엔드(Spring Boot 또는 FastAPI) + 프론트엔드(React/Vue/Flutter) 구현 전체 패턴

---

## Step 3. Gemini API Key 확인

1. `{PROJECT_DIR}/.env` 파일에 `GEMINI_API_KEY`가 이미 설정되어 있는지 확인
2. 설정되어 있지 않으면 사용자에게 요청:

<!--ASK_USER-->
{"title":"Gemini API Key 요청 (이미지 생성용)","questions":[
  {"question":"프론트엔드 개발 시 필요한 이미지(아이콘, 일러스트, 배너 등)를 Nano Banana(Gemini) 도구로 생성합니다.\n\nGemini API Key를 입력해 주세요.\n(Google AI Studio에서 발급: https://aistudio.google.com/apikey)\n\n아직 미발급이면 '나중에 설정'을 선택하세요.","type":"text"}
]}
<!--/ASK_USER-->

3. 사용자가 API Key를 제공하면 `.env` 파일에 `GEMINI_API_KEY={입력값}`을 추가
4. `.env.example`에 `GEMINI_API_KEY=` 항목을 추가 (이미 있으면 생략)

---

## Step 4. 외부 연동 크리덴셜 확인 (조건부)

LLM·외부 API·SaaS 등 프로젝트 밖 시스템의 크리덴셜을 한 번에 확인·요청.  
OAuth2 Provider는 Step 2, 이미지 생성용 `GEMINI_API_KEY`는 Step 3에서 처리하므로 제외.

1. **목록 확보**
   - `docs/design/external-integrations.md`가 있으면 2장·3장 표를 그대로 사용  
     ("외부 연동 없음"이면 이 Step 건너뜀)
   - 없으면(이전 버전 design 산출물) 아래 소스에서 직접 식별해 같은 항목(ID·제공자·용도·호출 서비스·환경변수·발급처·  
     테스트 대체 수단·필수 여부)으로 정리:
     - `docs/design/ai-service-design.md`: LLM 제공자·모델, 웹검색 Tool, 벡터 DB, MCP 서버, LangSmith
     - `docs/design/high-level-architecture.md`: 1.2 외부 시스템 연동, 기술 스택
     - `docs/design/sequence/outer/*.puml`·`inner/*.puml`: 외부 시스템 참여자
     - 식별 결과가 0건이면 이 Step 건너뜀
2. **범위 필터**: Step 1에서 선택한 개발 범위의 서비스·기능이 호출하는 연동만 남김
3. **설정 여부 확인**: 각 환경변수가 `{PROJECT_DIR}/.env`에 값과 함께 있는지 확인  
   (값은 출력·기록하지 않고 존재 여부만 판정)
4. 누락된 항목이 있으면 한 번에 요청:

<!--ASK_USER-->
{"title":"외부 연동 크리덴셜 요청","questions":[
  {"question":"설계서의 외부 연동 중 크리덴셜이 없는 항목입니다:\n\n| ID | 제공자 | 용도 | 필수 | 환경변수 | 발급처 | 테스트 대체 수단 |\n{누락 항목 행}\n\n진행 방법을 선택해 주세요.\n- 직접 입력: `.env`에 직접 값을 넣은 뒤 계속 (권장, 키가 대화에 남지 않음)\n- 여기에 입력: 다음 질문에서 `환경변수=값` 형식으로 입력\n- 나중에 설정: 코드는 실제 연동으로 구현하고 실호출 검증만 미검증으로 남김","type":"radio","options":["직접 .env에 입력 후 계속","여기에 입력","나중에 설정"]}
]}
<!--/ASK_USER-->

5. **선택별 처리**
   - **직접 .env에 입력 후 계속**: 사용자 완료 응답 후 3을 다시 수행. 여전히 빈 항목은 '나중에 설정'으로 처리
   - **여기에 입력**: 입력받은 값을 `.env`에 반영 (응답·로그·산출물에 값 재출력 금지)
   - **나중에 설정**: 해당 항목을 미설정으로 기록
6. 모든 항목의 환경변수 키를 `.env.example`에 빈 값으로 추가 (이미 있으면 생략)
7. **상태 기록**: `AGENTS.md > ### develop > 외부 연동`에 `{EXT-ID}({제공자}): 설정|미설정` 목록 기록 (값 기록 금지)

> **미설정 항목 처리 원칙** (Phase 2 이후 공통):
> - 클라이언트 코드·설정·폴백은 실제 연동 기준으로 완성 (스텁·mock 고정 응답으로 대체 금지)
> - 실호출 통합 테스트만 생략하고, 결과 문서와 Final Report에 "미검증(크리덴셜 미설정)"으로 기록
> - Phase 3 진입 전과 Phase 4 시작 전에 `.env`를 다시 확인해 설정된 항목은 실호출 검증 수행

---

## Step 4-1. RAG 원본 문서 확보 (조건부)

RAG 품질의 상한은 원본 문서가 결정하므로, 개발 시작 전에 문서 확보 방법을 정하고 사용자에게 추천.  
확보 방법별 기준·추천 규칙은 `{NPD_PLUGIN_DIR}/resources/references/rag-indexing-retrieval.md`(RAG 참조) 1장을 따름.

1. **판별**: `docs/design/ai-service-design.md`에 `## 6. RAG 설계`가 있고, Step 1 개발 범위에 RAG를 쓰는 기능이  
   포함되면 진행. 아니면 이 Step 건너뜀
2. **확보 여부 확인**: `{PROJECT_DIR}/rag-source/sources.yaml`이 있고 목록의 파일이 모두 있으면  
   `확보`로 기록하고 건너뜀
3. **추천값 결정**:
   - 설계서 6.1에 원본 문서 확보 방법이 있으면 그 값을 추천
   - 없으면 RAG 참조 1.2 추천 규칙 적용 (실제 문서 반출 가능 → 실제 문서 제공, 공개본 존재 → 공개 문서 수집,  
     둘 다 불가·MVP·데모 → 가상 문서 합성, 원천이 DB·API의 서술형 본문 → 기존 시스템 추출)
   - 원천이 DB 행(정형 데이터)뿐이면 RAG 대신 DB 조회 API를 우선 검토하도록 추천 사유에 함께 표시
4. 사용자에게 확보 방법 선택 요청 (추천 항목 맨 앞, 라벨 끝에 `(권장)`):

<!--ASK_USER-->
{"title":"RAG 원본 문서 확보","questions":[
  {"question":"AI 서비스 설계서의 RAG 기능({RAG 기능명})이 검색할 원본 문서가 필요합니다.\n\n- 필요한 문서 유형: {설계서 6.1 문서 유형·수량}\n- 추천: {추천 방법} — {추천 사유}\n\n| 방법 | 적합한 경우 | 확인 사항 |\n|------|-----------|----------|\n| 실제 문서 제공 | 약관·매뉴얼·FAQ·사내 규정 보유 | 개인정보, 외부 반출 허용 범위 |\n| 공개 문서 수집 | 같은 성격의 공개본 존재 | 라이선스, 출처 URL |\n| 가상 문서 합성 | 실제 문서 없음·반출 불가, MVP·데모 | 실존 기업·인물명 미사용 |\n| 기존 시스템 추출 | 공지·게시글 등이 DB·API에 존재 | 추출 권한, 가명처리 |\n\n확보 방법을 선택해 주세요. (문서 유형별로 다르면 '기타'에 적어 주세요)","type":"radio","options":["{추천 방법} (권장)","{나머지 방법 1}","{나머지 방법 2}","{나머지 방법 3}"]}
]}
<!--/ASK_USER-->

5. **선택별 처리**
   - **실제 문서 제공**: `{PROJECT_DIR}/rag-source/`에 파일을 넣도록 안내 (대화창에 원문 붙여넣기 대신 파일로).  
     `rag-source/`를 `.gitignore`에 추가. 파일이 아직 없으면 `미확보`로 기록하고, 개발·테스트는 가상 문서로 진행
   - **공개 문서 수집**: 사용자가 준 URL, 또는 AI가 찾은 후보의 출처·라이선스를 표로 제시하고 승인받은 문서만  
     Phase 2 / Step 4에서 내려받음 (라이선스가 재사용을 막으면 제외)
   - **가상 문서 합성**: Phase 2 / Step 4에서 RAG 참조 1.2 합성 기준(실제 문서 구조 모방, "가상" 표기)으로  
     `test-data/rag/`에 작성
   - **기존 시스템 추출**: 추출 대상 테이블·API와 가명처리 대상을 기록하고, Phase 2 / Step 3에서 추출 스크립트 작성
6. **상태 기록**: `AGENTS.md > ### develop > RAG 원본 문서`에 `{방법}: {확보|미확보} ({위치})` 기록  
   (실제 문서의 내용·개인정보는 기록 금지)

> 어떤 방법이든 평가셋(RAG 참조 8장, 20~25문항)의 정답 근거를 모두 담는 양을 목표로 하고,  
> 문서마다 확보 방법·라이선스·공개 등급을 `rag-source/sources.yaml`(가상 문서는 `test-data/rag/sources.yaml`)에 기록.

---

## Step 5. 테스트 모드 선택

<!--ASK_USER-->
{"title":"테스트 모드 선택","questions":[
  {"question":"브라우저 테스트(Phase 4)를 어떻게 진행할까요?","type":"radio","options":["자동 테스트 (AI가 Playwright Test Suite로 자동 수행)","수동 테스트 (사람이 브라우저에서 직접 테스트, AI가 수정 지원)"]}
]}
<!--/ASK_USER-->

**저장**: 선택 결과(`AUTO` 또는 `MANUAL`)를 `AGENTS.md > ### develop > 지원 변수 > TEST_MODE`에 기록.

---

## Step 6. 진행 모드 선택

<!--ASK_USER-->
{"title":"진행 모드 선택","questions":[
  {"question":"각 단계 완료 후 승인을 받고 진행할까요, 자동으로 진행할까요?","type":"radio","options":["단계별 승인","자동 진행"]}
]}
<!--/ASK_USER-->

- **단계별 승인** 선택 시 → 각 스텝 완료 후 아래 ASK_USER로 승인 요청을 표시하고 응답에 따라 분기:
  - **승인** → 다음 스텝 진행
  - **재작업 요청** → 사용자 피드백을 받아 현재 스텝 재수행
  - **중단** → 현재까지 산출물 보존 후 스킬 종료
- **자동 진행** 선택 시 → 승인 없이 연속 실행

승인 요청 ASK_USER 형식:

<!--ASK_USER-->
{"title":"단계 승인","questions":[
  {"question":"{완료된 스텝명} 단계가 완료되었습니다. 결과 파일({생성된 파일 경로})을 검토하고 {다음 스텝명} 단계로 계속 진행할 지 승인해 주십시오.","type":"radio","options":["승인","재작업 요청","중단"]}
]}
<!--/ASK_USER-->

**저장**: 선택 결과를 `AGENTS.md > ### develop > 진행 모드`에 기록.

---

## 산출물

- `AGENTS.md > ## 워크플로우 진행상황 > ### develop` 섹션:
  - `진행 모드: {단계별 승인|자동 진행}`
  - `개발 범위: {선택된 Phase 목록}`
  - `지원 변수 > TEST_MODE: {AUTO|MANUAL}`
- `AGENTS.md > ### develop > 외부 연동`: `{EXT-ID}({제공자}): 설정|미설정` (Step 4)
- `AGENTS.md > ### develop > RAG 원본 문서`: `{방법}: {확보|미확보} ({위치})` (Step 4-1, RAG 사용 시)
- `{PROJECT_DIR}/.env`: 사용자가 제공한 크리덴셜 (OAuth2/Gemini/외부 연동)
- `{PROJECT_DIR}/.env.example`: 누락된 크리덴셜의 키 등록 (빈 값)
