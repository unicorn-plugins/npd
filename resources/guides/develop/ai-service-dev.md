# AI 서비스 구현 가이드

## 목적

AI 서비스 설계서를 기반으로 Python/FastAPI AI 서비스의 엔드포인트, 프롬프트, LLM 연동을 구현함.  
`ai-service-env-setup.md`에서 확립한 Layered Architecture(DIP 적용) 골격 위에 DTO·포트·서비스(application),  
LLM 게이트웨이·프롬프트·캐시 어댑터(infrastructure), API 진입점(presentation), 조립 지점(bootstrap)을 완성하는 단계임.  
계층 구조·import 규칙은 `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md`(이하 Python 가이드),  
docstring·주석은 `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md`(이하 주석 가이드)를 따름.

**계층 배치 원칙** (설계서 2.7절, Python 가이드 §2·§4)
- 외부 기술(LangChain·LangGraph·LLM SDK·Redis·벡터 DB·httpx·MCP SDK)은 `app/infrastructure/`에만 import
- `app/application/`은 DTO·포트(`Protocol` + `@abstractmethod`)·업무 흐름만 소유하며 외부 기술을 import하지 않음
- 어댑터는 포트를 명시적으로 상속하고, 구현체 생성·주입은 `app/bootstrap.py`에서만 수행
- `app/presentation/`은 요청 변환·서비스 호출·오류 응답만 담당하고 infrastructure를 import하지 않음

---

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| AI 서비스 설계서 | `docs/design/ai-service-design.md` | 프롬프트 설계, 모델 선정, 아키텍처 확인 |
| AI 서비스 API 명세 | `docs/design/api/ai-*-api.yaml` | 엔드포인트 목록, 요청/응답 스키마 확인 |
| 종합 개발 계획서 (통합 맥락) | `docs/develop/dev-plan.md` | AI 서비스 관련 아키텍처 결정사항, 내부 흐름 |
| 행위 계약 테스트 | `test/design-contract/{ai-service-name}/*.spec.ts` | AI 서비스 행위 계약 |
| AI 서비스 프로젝트 골격 | `{service-name}/` | `ai-service-env-setup.md` 완료 산출물 |

---

## 출력 (이 단계 산출물)

| 산출물 | 경로 | 설명 |
|--------|------|------|
| Pydantic 스키마(DTO) | `{service-name}/app/application/models.py` | 요청/응답·오류 데이터 모델 |
| 포트 | `{service-name}/app/application/ports.py` | `LanguageModelPort`, `CachePort` 등 인터페이스(Protocol) |
| 비즈니스 로직 | `{service-name}/app/application/services.py` | 포트 기반 LLM 호출 + 캐싱 + 폴백 흐름 |
| LLM 게이트웨이 | `{service-name}/app/infrastructure/{provider}_gateway.py` | LangChain 기반 `LanguageModelPort` 구현 |
| 프롬프트 템플릿 | `{service-name}/app/infrastructure/prompts.py`, `prompt_templates/` | 기능별 프롬프트 파일 및 로더 |
| 캐시 어댑터 | `{service-name}/app/infrastructure/cache_repository.py` | `CachePort` 구현 (Redis 또는 인메모리) |
| 선택 기능 어댑터 | `{service-name}/app/infrastructure/*.py` | RAG·도구·LangGraph·MCP·멀티모달·외부 데이터·DB (해당 시) |
| API 진입점 | `{service-name}/app/presentation/api.py` | `create_app(service=None)` 엔드포인트 구현 |
| MCP 서버 (해당 시) | `{service-name}/app/presentation/mcp_server.py`, `run_mcp.py` | MCP Python SDK v2 `MCPServer` 진입점 |
| 조립 지점 | `{service-name}/app/bootstrap.py` | 설정 로딩 → 구현체 생성 → 서비스 조립 |
| 테스트 코드 | `{service-name}/tests/` | 가짜 포트 주입 서비스 테스트 + 표현 계층 테스트 |

---

## SKIP 조건

다음 두 조건 중 하나에 해당하면 이 단계 전체를 건너뛴다.

| 순서 | 조건 | 판단 방법 |
|:----:|------|---------|
| 1 | `docs/design/ai-service-design.md` 파일이 존재하지 않음 | 파일 존재 여부 확인 |
| 2 | 파일은 존재하나 결론이 "AI 서비스 불필요", "해당 없음", "AI 기능 미사용" 중 하나 | 설계서 서두·결론 섹션에서 해당 키워드 검색 |

---

## 방법론

### 1단계: 설계서 및 명세 분석

구현 전 아래 항목을 설계서와 명세에서 확인하고 메모한다.

```
[확인 항목]
- 엔드포인트 목록: api/ai-*-api.yaml 전체 경로·메서드·스키마
- 프롬프트 목록: ai-service-design.md 프롬프트 설계 섹션 (system/user/assistant 구조)
- 모델명: 설계서에 명시된 LLM 모델명 (예: gpt-4o, claude-3-5-sonnet-20241022)
- LangChain 패턴 확인: RAG·Function Calling·Agent·LangGraph 사용 여부
- 캐싱 전략: Redis 캐싱 여부 및 TTL
- 스트리밍 여부: SSE(Server-Sent Events) 응답 필요 엔드포인트
- 폴백 전략: LLM 장애 시 기본 응답 방식
- Rate Limiting: 엔드포인트별 호출 제한
- 포트·어댑터 목록: 설계서 2.7절 서비스 구조, 클래스 설계서의 {역할}Port·어댑터 이름
```

### 2단계: Pydantic 스키마 정의

API 명세(`ai-*-api.yaml`)의 각 엔드포인트 요청/응답 스키마를 Pydantic 모델로 정의함.  
DTO와 계층 공통 오류는 application 계층이 소유함 (Python 가이드 §5.2).

**파일 구조**:

```
app/application/
└── models.py        # 공통 오류(ErrorResponse, AIServiceError) + 기능별 요청/응답 모델
```

- 파일이 커지면 같은 폴더 안에서 `{feature}_models.py`로 나눔 (새 계층 폴더는 만들지 않음)

**`app/application/models.py`** (API 명세 스키마를 그대로 옮김):

```python
"""AI 서비스 요청·응답·오류 DTO."""
from pydantic import BaseModel, Field


class AIServiceError(Exception):
    """계층 공통 오류. 오류 코드·메시지·HTTP 상태를 함께 담아 presentation이 응답으로 변환함."""

    def __init__(self, code: str, message: str, status_code: int = 400):
        super().__init__(message)
        self.code, self.message, self.status_code = code, message, status_code


class ErrorResponse(BaseModel):
    """API 오류 응답 본문."""

    error: str
    detail: str | None = None


class TextAnalyzeRequest(BaseModel):
    """텍스트 분석 요청."""

    text: str = Field(..., description="분석할 텍스트", max_length=10000)
    language: str = Field(default="ko", description="입력 텍스트 언어")


class TextAnalyzeResponse(BaseModel):
    """텍스트 분석 결과."""

    summary: str
    keywords: list[str]
    sentiment: str
    tokens_used: int
```

> 필드명·타입·검증 규칙은 반드시 `ai-*-api.yaml` 스키마와 일치시킨다.

### 3단계: LLM 포트와 게이트웨이 구현

LangChain의 `init_chat_model`을 사용하여 LLM 제공자를 추상화함. 단일 팩토리 함수로 OpenAI, Anthropic, Google,  
Groq 등 모든 제공자를 지원하며, LCEL(LangChain Expression Language)로 체인을 구성함.  
application은 `LanguageModelPort`만 알고, LangChain 호출은 infrastructure 게이트웨이 안에만 둠 (Python 가이드 §5.3, §5.5).

**파일 구조**:

```
app/
├── application/
│   └── ports.py                   # LanguageModelPort (+ 이후 단계의 포트)
└── infrastructure/
    └── {provider}_gateway.py      # LanguageModelPort 구현 (예: langchain_gateway.py)
```

- 파일명: `init_chat_model` 하나로 여러 제공자를 다루면 `langchain_gateway.py`,  
  제공자 전용 구현이 필요하면 `openai_gateway.py`처럼 제공자별로 나누고 같은 포트를 상속함

**`app/application/ports.py`** (포트 계약은 주석 가이드 §6 형식):

```python
"""AI 서비스 application 계층 포트 정의."""
from abc import abstractmethod
from collections.abc import AsyncIterator
from typing import Protocol


class LanguageModelPort(Protocol):
    """기능별 프롬프트로 LLM을 호출해 응답 텍스트를 받는 계약."""

    @abstractmethod
    async def complete(self, feature: str, variables: dict[str, str]) -> str:
        """feature 프롬프트에 변수를 채워 LLM을 호출하고 응답 텍스트를 반환함.

        인자: feature는 프롬프트 템플릿 폴더명, variables는 템플릿 변수 값임.
        반환값: LLM 응답 본문 텍스트임. JSON 검증·DTO 변환은 호출한 서비스가 담당함.
        예외: 제공자 호출 실패 시 원인 예외를 그대로 발생시킴(폴백 판단은 서비스가 담당).
        부수효과: 외부 LLM API 호출(토큰 과금 발생).
        """

    @abstractmethod
    def stream(self, feature: str, variables: dict[str, str]) -> AsyncIterator[str]:
        """feature 프롬프트로 LLM을 호출하고 응답 조각을 생성 순서대로 내보냄.

        반환값: 내용이 있는 응답 조각만 내보내는 비동기 반복자임.
        부수효과: 외부 LLM API 호출(토큰 과금 발생).
        """

    @abstractmethod
    async def chat(self, feature: str, history: list[dict[str, str]], user_message: str) -> str:
        """system 프롬프트 + 대화 이력 + 새 사용자 메시지로 LLM을 호출하고 응답 텍스트를 반환함.

        인자: history는 role(user·assistant)과 content 키를 가진 dict 목록이며, 길이 제한은 서비스가 적용함.
        예외: 제공자 호출 실패 시 원인 예외를 그대로 발생시킴.
        부수효과: 외부 LLM API 호출(토큰 과금 발생).
        """
```

**`app/infrastructure/langchain_gateway.py`** (LangChain 통합 LLM 게이트웨이):

```python
"""LangChain init_chat_model 기반 LanguageModelPort 구현."""
from langchain.chat_models import init_chat_model
from langchain_core.output_parsers import StrOutputParser

from app.application.ports import LanguageModelPort
from app.infrastructure.prompts import PromptTemplates
from app.infrastructure.settings import Settings


class LangChainGateway(LanguageModelPort):
    """init_chat_model로 만든 ChatModel에 프롬프트 조합과 LLM 호출을 맡김.

    제공자·모델·생성 옵션(Settings)과 프롬프트 로더(PromptTemplates)는 bootstrap이 주입함.
    응답 검증·폴백 판단은 하지 않음(서비스 담당).
    """

    def __init__(self, settings: Settings, prompts: PromptTemplates, model_factory=init_chat_model):
        self._settings = settings
        self._prompts = prompts
        self._model_factory = model_factory  # 가짜 모델 주입으로 SDK 호출 없이 단위 테스트 가능
        self._model = None

    def _chat_model(self):
        """ChatModel을 처음 사용할 때 한 번만 생성함.

        init_chat_model은 model_provider 값에 따라 내부적으로 적절한 ChatModel
        (ChatOpenAI, ChatAnthropic, ChatGoogleGenerativeAI, ChatGroq 등)을 생성함.
        각 제공자의 API 키는 환경변수에서 자동으로 읽음:
          - openai: OPENAI_API_KEY
          - anthropic: ANTHROPIC_API_KEY
          - google_genai: GOOGLE_API_KEY
          - groq: GROQ_API_KEY
        """
        if self._model is None:
            self._model = self._model_factory(
                model=self._settings.llm_model_name,
                model_provider=self._settings.llm_provider,
                temperature=self._settings.llm_temperature,
                max_tokens=self._settings.llm_max_tokens,
            )
        return self._model

    def _messages(self, feature: str, variables: dict[str, str]) -> list[dict[str, str]]:
        """feature의 system·user 템플릿에 변수를 채워 메시지 목록을 만듦."""
        return [
            {"role": "system", "content": self._prompts.system(feature, **variables)},
            {"role": "user", "content": self._prompts.user(feature, **variables)},
        ]

    async def complete(self, feature: str, variables: dict[str, str]) -> str:
        """LCEL 체인(LLM → 문자열 파서)으로 응답 본문을 반환함."""
        chain = self._chat_model() | StrOutputParser()
        return await chain.ainvoke(self._messages(feature, variables))

    async def stream(self, feature: str, variables: dict[str, str]):
        """ChatModel.astream 응답 조각 중 내용이 있는 조각만 순서대로 내보냄."""
        async for chunk in self._chat_model().astream(self._messages(feature, variables)):
            if chunk.content:
                yield chunk.content

    async def chat(self, feature: str, history: list[dict[str, str]], user_message: str) -> str:
        """system 프롬프트 뒤에 대화 이력과 새 메시지를 붙여 LLM을 호출함."""
        messages = [{"role": "system", "content": self._prompts.system(feature)}]
        messages.extend(history)
        messages.append({"role": "user", "content": user_message})
        result = await self._chat_model().ainvoke(messages)
        return result.content
```

**지원 제공자 및 model_provider 값**:

| LLM 제공자 | `LLM_PROVIDER` 값 | 필요 패키지 | 예시 모델 |
|------------|-------------------|------------|----------|
| OpenAI | `openai` | `langchain-openai` | gpt-4o, gpt-4o-mini |
| Anthropic | `anthropic` | `langchain-anthropic` | claude-sonnet-4-20250514 |
| Google Gemini | `google_genai` | `langchain-google-genai` | gemini-2.0-flash |
| Groq | `groq` | `langchain-groq` | llama-3.3-70b-versatile |

> `init_chat_model`은 각 제공자의 system 메시지 처리(Anthropic의 system 파라미터 분리, Google의 system_instruction 등)를 내부적으로 자동 처리한다.

**LCEL 체인 구성** (게이트웨이 내부에서만 사용):

LangChain Expression Language(LCEL)로 프롬프트 → LLM → 파서 체인을 구성함.  
JSON 출력을 게이트웨이에서 바로 dict로 받으려면 `StrOutputParser` 대신 `JsonOutputParser`를 쓰고,  
포트 메서드 반환 타입도 dict로 정의함.

```python
# app/infrastructure/langchain_gateway.py 내부 — 프롬프트 템플릿 객체를 쓰는 LCEL 체인 예시
from langchain_core.output_parsers import JsonOutputParser
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "{system_prompt}"),
    ("human", "{user_input}"),
])
chain = prompt | self._chat_model() | JsonOutputParser()  # JSON 출력 시 (자연어 출력은 StrOutputParser)
result = await chain.ainvoke({"system_prompt": system_prompt, "user_input": user_input})
```

**Runnable 합성 패턴** (게이트웨이 내부에서만 사용):

```python
from langchain_core.runnables import RunnablePassthrough, RunnableLambda

# 전처리 → LLM → 후처리 체인
chain = (
    RunnablePassthrough.assign(
        preprocessed=RunnableLambda(lambda x: preprocess(x["input"]))
    )
    | prompt
    | llm
    | parser
)
```

**`app/infrastructure/settings.py`의 `Settings`에 추가할 LLM 관련 설정**:

```python
# LLM 설정 (설계서 모델 선정 기준으로 기본값 지정)
llm_provider: str = "openai"          # openai | anthropic | google_genai | groq
llm_model_name: str = "gpt-4o"        # 설계서 지정 모델명
llm_max_tokens: int = 1024
llm_temperature: float = 0.7

# LLM API 키 (사용할 제공자의 키만 설정 — LangChain이 환경변수에서 자동 로드)
openai_api_key: str = ""
anthropic_api_key: str = ""
google_api_key: str = ""
groq_api_key: str = ""

# AI 서비스 URL (다른 서비스가 이 AI 서비스를 호출할 때 사용)
ai_service_url: str = "http://localhost:8000"
```

**루트 `.env.example`에 추가할 항목**:

```dotenv
# LLM 제공자 설정 (설계서 기준으로 주석 해제)
LLM_PROVIDER=openai
LLM_MODEL_NAME=gpt-4o
LLM_MAX_TOKENS=1024
LLM_TEMPERATURE=0.7

# LLM API 키 (사용할 제공자의 키만 설정)
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_API_KEY=
GROQ_API_KEY=

# AI 서비스 URL (다른 서비스가 참조할 때 사용)
AI_SERVICE_URL=http://localhost:8000
```

> LangChain 의존성은 `pyproject.toml`에 `langchain`, `langchain-core` 및 사용할 제공자 패키지(`langchain-openai`, `langchain-anthropic`, `langchain-google-genai`, `langchain-groq` 중 해당 패키지)를 추가한다.


### 4단계: 프롬프트 템플릿 작성

설계서의 프롬프트 설계를 파일로 관리함. 템플릿 변수는 Jinja2 문법(`{{ variable }}`)을 사용하거나  
LangChain `PromptTemplate`을 사용함. 프롬프트 조합은 infrastructure 책임이므로 로더와 템플릿 파일을  
`app/infrastructure/` 아래에 두고, 게이트웨이가 로더를 주입받아 사용함 (설계서 2.7절).

**파일 구조**:

```
app/infrastructure/
├── prompts.py                     # 템플릿 로더 (PromptTemplates)
└── prompt_templates/
    └── {feature}/
        ├── system.txt             # 시스템 프롬프트
        └── user.txt               # 유저 프롬프트 템플릿
```

**`app/infrastructure/prompt_templates/{feature}/system.txt`** (설계서 system 프롬프트 그대로):

```
당신은 텍스트 분석 전문가입니다.
주어진 텍스트를 분석하여 핵심 요약, 주요 키워드, 감정 분석 결과를 JSON 형식으로 반환합니다.

응답 형식:
{
  "summary": "요약 내용",
  "keywords": ["키워드1", "키워드2"],
  "sentiment": "positive | negative | neutral"
}
```

**`app/infrastructure/prompt_templates/{feature}/user.txt`** (Jinja2 변수 사용):

```
다음 텍스트를 분석해 주세요.

언어: {{ language }}
텍스트:
{{ text }}
```

**`app/infrastructure/prompts.py`** (템플릿 로더):

```python
"""기능별 프롬프트 템플릿 파일 로더 (Jinja2)."""
from pathlib import Path

from jinja2 import Environment, FileSystemLoader

_TEMPLATE_DIR = Path(__file__).parent / "prompt_templates"


class PromptTemplates:
    """prompt_templates/{feature}/의 system.txt·user.txt를 읽어 변수를 채움.

    LanguageModelPort 구현 게이트웨이가 주입받아 사용함. 프롬프트 문구는 설계서 원문을 그대로 유지함.
    """

    def __init__(self, template_dir: Path = _TEMPLATE_DIR):
        self._env = Environment(loader=FileSystemLoader(str(template_dir)))

    def system(self, feature: str, **variables: str) -> str:
        """feature의 system.txt를 렌더링해 반환함. 변수가 없으면 원문 그대로임."""
        return self._env.get_template(f"{feature}/system.txt").render(**variables).strip()

    def user(self, feature: str, **variables: str) -> str:
        """feature의 user.txt를 Jinja2로 렌더링해 반환함."""
        return self._env.get_template(f"{feature}/user.txt").render(**variables).strip()
```

**LangChain PromptTemplate 사용 시** (게이트웨이 내부):

```python
from langchain_core.prompts import ChatPromptTemplate

analyze_prompt = ChatPromptTemplate.from_messages([
    ("system", "{system_prompt}"),
    ("human", "{user_prompt}"),
])
```

> 프롬프트 내용은 반드시 설계서의 프롬프트 설계 섹션과 일치시킨다. 임의로 내용을 변경하지 않는다.

### 5단계: 비즈니스 로직 서비스 구현

LLM 호출, 응답 파싱, 캐싱, 폴백을 application 서비스에서 관리함.  
서비스 생성자는 구현체가 아닌 포트 타입을 받고, 외부 기술(LangChain·Redis 등)을 import하지 않음 (Python 가이드 §5.4).

**파일 구조**:

```
app/
├── application/
│   ├── ports.py                   # CachePort 추가
│   └── services.py                # 기능별 서비스 (커지면 {feature}_service.py로 분리)
└── infrastructure/
    └── cache_repository.py        # CachePort 구현 (Redis / 인메모리)
```

**`app/application/ports.py`에 추가** (캐시 포트):

```python
class CachePort(Protocol):
    """AI 응답 단기 캐시 계약. 사용자 단위 누적 데이터의 영속 저장에는 사용하지 않음."""

    @abstractmethod
    async def get(self, key: str) -> dict | None:
        """캐시 값을 조회함.

        반환값: 저장된 dict임. 없거나 만료되었으면 None임.
        부수효과: 없음(읽기 전용).
        """

    @abstractmethod
    async def set(self, key: str, value: dict, ttl_seconds: int) -> None:
        """값을 TTL(초)과 함께 저장함.

        인자: ttl_seconds는 단기 캐시 기간임. 90일·1년 같은 장기 TTL로 영속 저장을 흉내내지 않음.
        부수효과: 캐시 저장소 쓰기.
        """
```

**`app/application/services.py`** (캐싱 + 폴백 포함):

```python
"""AI 업무 흐름: 캐시 확인, LLM 호출, 응답 검증, 폴백 분기."""
import hashlib
import json
import logging
from collections.abc import AsyncIterator

from .models import TextAnalyzeRequest, TextAnalyzeResponse
from .ports import CachePort, LanguageModelPort

logger = logging.getLogger(__name__)


class TextAnalyzeService:
    """텍스트 분석 업무 흐름을 제공함.

    LLM 호출은 LanguageModelPort, 응답 캐시는 CachePort에 맡김.
    구현체 생성은 하지 않으며, 조립은 app/bootstrap.py가 담당함.
    """

    FEATURE = "text_analyze"  # 프롬프트 템플릿 폴더명

    def __init__(self, llm: LanguageModelPort, cache: CachePort, cache_ttl_seconds: int = 3600):
        self._llm = llm
        self._cache = cache
        self._cache_ttl_seconds = cache_ttl_seconds

    async def analyze(self, request: TextAnalyzeRequest) -> TextAnalyzeResponse:
        """텍스트를 분석해 요약·키워드·감정을 반환함.

        방법: 캐시 적중 시 LLM을 호출하지 않음. LLM 호출·응답 파싱이 실패하면 폴백 응답을 반환함.
        부수효과: 결과를 CachePort에 TTL과 함께 저장함.
        """
        # 1. 캐시 확인 (Redis 캐싱 전략 적용 시)
        cache_key = self._build_cache_key(request)
        cached = await self._cache.get(cache_key)
        if cached:
            return TextAnalyzeResponse(**cached)

        # 2. LLM 호출 (프롬프트 조합은 LanguageModelPort 구현이 담당, 폴백 포함)
        variables = {"text": request.text, "language": request.language}
        try:
            raw_response = await self._llm.complete(self.FEATURE, variables)
            result = self._parse_response(raw_response)
        except Exception as exc:
            logger.error("LLM 호출 실패: %s", exc)
            result = self._fallback_response()

        # 3. 캐시 저장 (TTL 기본 3600초, bootstrap이 설정값으로 주입)
        await self._cache.set(cache_key, result.model_dump(), ttl_seconds=self._cache_ttl_seconds)

        return result

    async def stream_analyze(self, request: TextAnalyzeRequest) -> AsyncIterator[str]:
        """텍스트 분석 응답을 조각 단위로 내보냄. 스트리밍 엔드포인트에서 사용함."""
        variables = {"text": request.text, "language": request.language}
        async for chunk in self._llm.stream(self.FEATURE, variables):
            yield chunk

    def _build_cache_key(self, request: TextAnalyzeRequest) -> str:
        """입력 텍스트·언어의 해시로 캐시 키를 만듦."""
        content = f"{request.text}:{request.language}"
        return "analyze:" + hashlib.md5(content.encode()).hexdigest()

    def _parse_response(self, raw: str) -> TextAnalyzeResponse:
        """LLM 응답 JSON을 DTO로 검증함. 형식이 맞지 않으면 폴백 응답을 반환함."""
        try:
            data = json.loads(raw)
            return TextAnalyzeResponse(**data, tokens_used=0)
        except (json.JSONDecodeError, ValueError) as exc:
            logger.warning("응답 파싱 실패, 폴백 사용: %s", exc)
            return self._fallback_response()

    def _fallback_response(self) -> TextAnalyzeResponse:
        """LLM 장애 시 반환하는 기본 응답을 만듦."""
        return TextAnalyzeResponse(
            summary="분석에 실패했습니다. 잠시 후 다시 시도해 주세요.",
            keywords=[],
            sentiment="neutral",
            tokens_used=0,
        )
```

> **캐시 vs 영속화 구분**: `CachePort`는 "단기 응답 캐시" 전용임. 사용자 단위 누적 데이터(사용량·비용·이력·피드백 등)는  
> 별도 리포지토리 포트로 DB에 영속화해야 함 (5.8단계 참조). Redis만으로 영속화하는 패턴  
> (`cache.set(key, value, ttl_seconds=90 * 86400)` 같이 TTL을 90일·1년으로 늘려 영구 저장 흉내내기)은 금지함.

> **폴백 응답 상수 외부화 의무**: `_fallback_response()` 내부의 메시지·가격·환율 등 값을 함수 내 리터럴로 박지 말고  
> 환경변수(`Settings`) 또는 DB 설정 테이블 값을 사용함. application은 settings를 import하지 않으므로  
> bootstrap이 `Settings` 값을 서비스 생성자 인자로 주입함. 예) 환율 `1380`, 모델 비용 `0.05`/`0.10` 등은  
> 환경변수 `EXCHANGE_RATE_KRW`, `LLM_COST_PER_1K_INPUT`, `LLM_COST_PER_1K_OUTPUT` 등으로 외부화함.  
> 매월 변경 가능성이 있는 값은 코드 배포 없이 갱신 가능해야 함.

**`app/infrastructure/cache_repository.py`** (설계서에 캐싱 명시 시 Redis, 미사용 시 인메모리):

```python
"""CachePort 구현: Redis 캐시와 인메모리 캐시 어댑터."""
import json
import time

import redis.asyncio as aioredis

from app.application.ports import CachePort


class RedisCacheRepository(CachePort):
    """Redis에 AI 응답을 TTL과 함께 저장함. 연결 URL은 bootstrap이 Settings.redis_url로 주입함."""

    def __init__(self, redis_url: str):
        self._redis_url = redis_url
        self._redis: aioredis.Redis | None = None

    async def _client(self) -> aioredis.Redis:
        """Redis 클라이언트를 처음 사용할 때 한 번만 생성함."""
        if self._redis is None:
            self._redis = aioredis.from_url(self._redis_url, decode_responses=True)
        return self._redis

    async def get(self, key: str) -> dict | None:
        """키의 JSON 값을 dict로 반환함. 없으면 None임."""
        raw = await (await self._client()).get(key)
        return json.loads(raw) if raw else None

    async def set(self, key: str, value: dict, ttl_seconds: int) -> None:
        """값을 JSON으로 직렬화해 TTL과 함께 저장함."""
        await (await self._client()).setex(key, ttl_seconds, json.dumps(value, ensure_ascii=False))


class InMemoryCacheRepository(CachePort):
    """프로세스 메모리 캐시. Redis 미사용 시 bootstrap이 선택함(인스턴스 간 공유 안 됨)."""

    def __init__(self):
        self._store: dict[str, tuple[float, dict]] = {}

    async def get(self, key: str) -> dict | None:
        """만료되지 않은 값만 반환함."""
        entry = self._store.get(key)
        if entry is None or entry[0] < time.monotonic():
            return None
        return entry[1]

    async def set(self, key: str, value: dict, ttl_seconds: int) -> None:
        """값과 만료 시각을 함께 저장함."""
        self._store[key] = (time.monotonic() + ttl_seconds, value)
```

- Redis 사용 시 `Settings`에 `redis_url` 필드와 루트 `.env.example`에 `REDIS_URL` 키를 추가함

**토큰 수 제한 (비용 최적화)** — tiktoken은 외부 기술이므로 게이트웨이 모듈 안에 두고 프롬프트 조합 시 적용함:

```python
# app/infrastructure/langchain_gateway.py 내부 보조 함수
import tiktoken


def count_tokens(text: str, model: str = "gpt-4o") -> int:
    """모델 토크나이저 기준 토큰 수를 반환함."""
    enc = tiktoken.encoding_for_model(model)
    return len(enc.encode(text))


def truncate_to_token_limit(text: str, max_tokens: int = 8000, model: str = "gpt-4o") -> str:
    """max_tokens를 넘는 부분을 잘라낸 텍스트를 반환함."""
    enc = tiktoken.encoding_for_model(model)
    tokens = enc.encode(text)
    if len(tokens) <= max_tokens:
        return text
    return enc.decode(tokens[:max_tokens])
```

### 5.1단계: 멀티턴 대화 서비스 구현 (해당 시)

설계서에 대화형 AI 기능(챗봇 등)이 포함된 경우, 세션 관리 및 대화 이력 유지를 구현함.  
대화 흐름(슬라이딩 윈도우·폴백)은 application 서비스, 이력 저장소는 infrastructure 어댑터가 담당함.

**파일 구조**:

```
app/
├── application/
│   ├── ports.py                       # ConversationStorePort 추가
│   └── services.py                    # ConversationService 추가 (커지면 conversation_service.py로 분리)
└── infrastructure/
    └── redis_conversation_store.py    # ConversationStorePort 구현 (Redis)
```

**`app/application/ports.py`에 추가**:

```python
class ConversationStorePort(Protocol):
    """세션별 대화 이력 저장 계약."""

    @abstractmethod
    async def get_history(self, session_id: str) -> list[dict[str, str]]:
        """세션의 대화 이력을 조회함.

        반환값: role·content 키를 가진 dict 목록임. 이력이 없거나 만료되었으면 빈 리스트임.
        부수효과: 없음(읽기 전용).
        """

    @abstractmethod
    async def save_history(self, session_id: str, history: list[dict[str, str]], ttl_seconds: int) -> None:
        """세션의 대화 이력 전체를 TTL과 함께 덮어씀.

        부수효과: 이력 저장소 쓰기.
        """
```

**`app/infrastructure/redis_conversation_store.py`** (Redis 기반 세션 저장소):

```python
"""ConversationStorePort 구현: Redis 세션 이력 저장소."""
import json

import redis.asyncio as aioredis

from app.application.ports import ConversationStorePort


class RedisConversationStore(ConversationStorePort):
    """chat:{session_id} 키에 대화 이력을 JSON으로 저장함. 연결 URL은 bootstrap이 주입함."""

    def __init__(self, redis_url: str):
        self._redis_url = redis_url
        self._redis: aioredis.Redis | None = None

    async def _client(self) -> aioredis.Redis:
        """Redis 클라이언트를 처음 사용할 때 한 번만 생성함."""
        if self._redis is None:
            self._redis = aioredis.from_url(self._redis_url, decode_responses=True)
        return self._redis

    async def get_history(self, session_id: str) -> list[dict[str, str]]:
        """세션 이력을 조회함. 없으면 빈 리스트를 반환함."""
        raw = await (await self._client()).get(f"chat:{session_id}")
        return json.loads(raw) if raw else []

    async def save_history(self, session_id: str, history: list[dict[str, str]], ttl_seconds: int) -> None:
        """세션 이력을 TTL과 함께 저장함."""
        await (await self._client()).setex(
            f"chat:{session_id}", ttl_seconds, json.dumps(history, ensure_ascii=False)
        )
```

**`app/application/services.py`에 추가** (슬라이딩 윈도우 + 세션 관리):

```python
from .ports import ConversationStorePort, LanguageModelPort


class ConversationService:
    """멀티턴 대화 흐름을 제공함.

    이력 저장은 ConversationStorePort, LLM 호출은 LanguageModelPort에 맡김.
    구현체 생성은 하지 않으며, 조립은 app/bootstrap.py가 담당함.
    """

    def __init__(self, llm: LanguageModelPort, store: ConversationStorePort, feature: str,
                 max_turns: int = 10, history_ttl_seconds: int = 3600):
        self._llm = llm
        self._store = store
        self._feature = feature  # system 프롬프트 템플릿 폴더명
        self._max_turns = max_turns  # 슬라이딩 윈도우 크기 (설계서 기준)
        self._history_ttl_seconds = history_ttl_seconds

    async def chat(self, session_id: str, user_message: str) -> str:
        """세션 이력을 반영해 응답을 생성하고 이력을 갱신함.

        방법: 최근 max_turns 턴만 LLM에 전달함. LLM 호출 실패 시 안내 문구로 응답함.
        부수효과: ConversationStorePort에 갱신된 이력을 저장함.
        """
        # 1. 대화 이력 조회
        history = await self._store.get_history(session_id)

        # 2. 슬라이딩 윈도우 적용 (최근 N턴만 유지)
        if len(history) > self._max_turns * 2:
            history = history[-(self._max_turns * 2):]

        # 3. LLM 호출 (system 프롬프트 + 이력 + 새 메시지 조합은 LanguageModelPort 구현이 담당)
        try:
            response = await self._llm.chat(self._feature, history, user_message)
        except Exception as exc:
            logger.error("LLM 호출 실패: %s", exc)
            response = "죄송합니다. 일시적인 오류가 발생했습니다."

        # 4. 이력 업데이트 및 저장
        history.append({"role": "user", "content": user_message})
        history.append({"role": "assistant", "content": response})
        await self._store.save_history(session_id, history, ttl_seconds=self._history_ttl_seconds)

        return response
```

### 5.2단계: RAG 파이프라인 구현 (해당 시)

설계서에 RAG가 포함된 경우, 문서 인덱싱 → 검색 → 생성 파이프라인을 구현함.  
인덱싱·검색은 `RetrieverPort` 등을 구현한 infrastructure 어댑터(`rag_*.py`), 생성 흐름은 application 서비스가 담당함.

**파일 구조**:

```
app/
├── application/
│   ├── ports.py                   # RetrieverPort, DocumentIndexerPort 추가
│   └── services.py                # RagAnswerService 추가
└── infrastructure/
    ├── rag_embeddings.py          # 임베딩 모델 생성
    ├── rag_indexer.py             # 문서 인덱싱 (Load → Split → Embed → Store)
    └── rag_retriever.py           # 검색 (Dense / 하이브리드 / 리랭킹)
```

**`app/application/ports.py`에 추가**:

```python
class RetrieverPort(Protocol):
    """질의와 관련된 문서 조각을 검색하는 계약."""

    @abstractmethod
    async def retrieve(self, query: str) -> list[str]:
        """질의와 관련도가 높은 문서 조각 본문을 반환함.

        반환값: 관련도 순 문서 본문 목록임. 결과가 없으면 빈 리스트임.
        부수효과: 없음(읽기 전용).
        """


class DocumentIndexerPort(Protocol):
    """문서를 청킹·임베딩해 벡터 DB에 저장하는 계약."""

    @abstractmethod
    def index(self, file_path: str) -> int:
        """문서를 인덱싱하고 저장한 청크 수를 반환함.

        부수효과: 벡터 DB 쓰기.
        """
```

**`app/infrastructure/rag_embeddings.py`** (임베딩 모델 설정):

```python
"""RAG 임베딩 모델 생성."""
from langchain_openai import OpenAIEmbeddings


def create_embeddings(api_key: str) -> OpenAIEmbeddings:
    """인덱서·리트리버가 공유하는 임베딩 모델을 생성함. 모델은 설계서 임베딩 선정 기준으로 교체함."""
    return OpenAIEmbeddings(model="text-embedding-3-small", openai_api_key=api_key)
```

**`app/infrastructure/rag_indexer.py`** (문서 인덱싱 파이프라인):

```python
"""DocumentIndexerPort 구현: PDF 로드 → 청킹 → 임베딩 → Chroma 저장."""
from langchain_community.document_loaders import PyMuPDFLoader
from langchain_community.vectorstores import Chroma
from langchain_text_splitters import RecursiveCharacterTextSplitter

from app.application.ports import DocumentIndexerPort


class ChromaDocumentIndexer(DocumentIndexerPort):
    """문서를 청킹해 Chroma 컬렉션에 저장함. 임베딩 모델과 컬렉션 정보는 bootstrap이 주입함."""

    def __init__(self, embeddings, collection_name: str, persist_directory: str = "./chroma_db"):
        self._embeddings = embeddings
        self._collection_name = collection_name
        self._persist_directory = persist_directory

    def index(self, file_path: str) -> int:
        """문서를 로드하고 벡터 DB에 인덱싱한 뒤 청크 수를 반환함."""
        # 1. Load: 문서 로더 (설계서 데이터 소스 참조)
        documents = PyMuPDFLoader(file_path).load()

        # 2. Split: 청킹 (설계서 청킹 전략 참조)
        splitter = RecursiveCharacterTextSplitter(
            chunk_size=1000,
            chunk_overlap=200,
            separators=["\n\n", "\n", ".", " "],
        )
        chunks = splitter.split_documents(documents)

        # 3. Embed + Store: 임베딩 → 벡터 DB 저장
        Chroma.from_documents(
            documents=chunks,
            embedding=self._embeddings,
            collection_name=self._collection_name,
            persist_directory=self._persist_directory,
        )
        return len(chunks)
```

**`app/infrastructure/rag_retriever.py`** (검색 파이프라인):

```python
"""RetrieverPort 구현: Dense 또는 하이브리드(Dense + BM25) 검색."""
from langchain.retrievers import EnsembleRetriever
from langchain_community.retrievers import BM25Retriever
from langchain_community.vectorstores import Chroma

from app.application.ports import RetrieverPort


class ChromaRetriever(RetrieverPort):
    """Chroma 벡터 검색을 수행함. bm25_documents가 있으면 BM25와 결합한 하이브리드 검색을 수행함."""

    def __init__(self, embeddings, collection_name: str, top_k: int = 5,
                 bm25_documents: list | None = None, persist_directory: str = "./chroma_db"):
        vectorstore = Chroma(
            collection_name=collection_name,
            embedding_function=embeddings,
            persist_directory=persist_directory,
        )
        dense = vectorstore.as_retriever(search_kwargs={"k": top_k})
        if bm25_documents:
            bm25 = BM25Retriever.from_documents(bm25_documents, k=top_k)
            self._retriever = EnsembleRetriever(retrievers=[dense, bm25], weights=[0.5, 0.5])
        else:
            self._retriever = dense

    async def retrieve(self, query: str) -> list[str]:
        """검색 결과 Document의 본문만 반환함."""
        docs = await self._retriever.ainvoke(query)
        return [doc.page_content for doc in docs]
```

**`app/application/services.py`에 추가** (RAG 생성 흐름):

```python
from .ports import LanguageModelPort, RetrieverPort


class RagAnswerService:
    """검색 결과를 컨텍스트로 질문에 답하는 흐름을 제공함.

    검색은 RetrieverPort, 생성은 LanguageModelPort에 맡김.
    """

    FEATURE = "rag_answer"  # system.txt: "다음 컨텍스트를 참고하여 질문에 답하세요.\n\n{{ context }}"

    def __init__(self, retriever: RetrieverPort, llm: LanguageModelPort):
        self._retriever = retriever
        self._llm = llm

    async def answer(self, question: str) -> str:
        """질문과 관련된 문서를 검색해 컨텍스트로 넣고 답변을 생성함."""
        docs = await self._retriever.retrieve(question)
        context = "\n\n".join(docs)
        return await self._llm.complete(self.FEATURE, {"context": context, "question": question})
```

- `prompt_templates/rag_answer/user.txt`에는 `{{ question }}`을 둠

### 5.3단계: Function Calling 구현 (해당 시)

설계서에 Function Calling이 포함된 경우, 도구 정의 및 호출 로직을 구현함.  
LangChain 도구는 외부 기술이므로 `app/infrastructure/tools.py`에 두고, 게이트웨이(`bind_tools`)나  
LangGraph 그래프(`graph.py`)가 사용함. application은 도구 모듈을 import하지 않음.  
도구가 외부 API·DB를 호출하면 해당 어댑터(포트 구현)를 통해 호출함.

**파일 구조**:

```
app/infrastructure/
└── tools.py         # Function Calling 도구 어댑터 (커지면 {feature}_tools.py로 분리)
```

**방식 A: LangChain @tool 데코레이터** (권장 — LangChain 사용 시):

```python
"""Function Calling 도구 정의 (LangChain @tool). docstring이 LLM에 전달되는 도구 설명임."""
from langchain_core.tools import tool


@tool
def search_location(query: str, category: str = "all") -> str:
    """위치 정보를 검색함.

    인자: query는 검색 키워드, category는 카테고리 필터(all, restaurant, hotel, attraction)임.
    반환값: 검색 결과 JSON 문자열임.
    """
    # 실제 API 호출 로직
    return f"'{query}' 검색 결과: ..."


@tool
def get_weather(city: str) -> str:
    """도시의 현재 날씨를 조회함.

    인자: city는 도시명임.
    반환값: 날씨 정보 JSON 문자열임.
    """
    return f"{city} 날씨: 맑음, 20°C"
```

### 5.4단계: LangGraph 워크플로우 구현 (해당 시)

설계서에 복잡한 AI 워크플로우(다단계 추론, 상태 분기, 반복)가 포함된 경우, LangGraph StateGraph를 구현함.  
LangGraph는 기술이므로 application에 실행 포트(`{이름}GraphPort`)를 정의하고  
`app/infrastructure/graph.py`가 `StateGraph`로 구현함 (Python 가이드 §5.5). MAS 에이전트도 같은 모듈에 둠.

**파일 구조**:

```
app/
├── application/
│   └── ports.py                   # {이름}GraphPort 추가 (예: AnalysisGraphPort)
└── infrastructure/
    └── graph.py                   # StateGraph 구성·실행 — {이름}GraphPort 구현
```

**`app/application/ports.py`에 추가**:

```python
class AnalysisGraphPort(Protocol):
    """다단계 분석 워크플로우 실행 계약."""

    @abstractmethod
    async def run(self, input_data: dict, thread_id: str) -> str | None:
        """워크플로우를 끝까지 실행하고 최종 결과를 반환함.

        인자: thread_id는 체크포인트(대화 이력 보존) 구분 키로, 세션 ID를 전달함.
        반환값: 최종 생성 결과임. 생성 단계에 도달하지 못하면 None임.
        """
```

**`app/infrastructure/graph.py`** (StateGraph 기본 패턴):

```python
"""AnalysisGraphPort 구현: LangGraph StateGraph 워크플로우."""
from typing import TypedDict

from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import END, StateGraph

from app.application.ports import AnalysisGraphPort, LanguageModelPort


class AgentState(TypedDict):
    """그래프 상태 정의 (설계서 State 항목 참조)."""

    messages: list[dict]
    next_action: str
    result: str | None


class AnalysisGraph(AnalysisGraphPort):
    """분석 → 생성 노드로 구성된 워크플로우를 실행함. LLM은 LanguageModelPort로 주입받음."""

    def __init__(self, llm: LanguageModelPort):
        self._llm = llm
        self._app = self._create_workflow()

    async def _analyze_node(self, state: AgentState) -> AgentState:
        """분석 노드: LLM으로 입력을 분석함."""
        # LLM 호출 로직 (self._llm 사용)
        state["next_action"] = "generate"
        return state

    async def _generate_node(self, state: AgentState) -> AgentState:
        """생성 노드: 분석 결과를 기반으로 응답을 생성함."""
        state["result"] = "생성된 결과"
        return state

    @staticmethod
    def _should_continue(state: AgentState) -> str:
        """조건 분기: 다음 노드를 결정함."""
        if state["next_action"] == "generate":
            return "generate"
        return END

    def _create_workflow(self):
        """노드·엣지·체크포인터를 구성해 컴파일된 그래프를 반환함."""
        graph = StateGraph(AgentState)

        # 노드 추가
        graph.add_node("analyze", self._analyze_node)
        graph.add_node("generate", self._generate_node)

        # 엣지 정의
        graph.set_entry_point("analyze")
        graph.add_conditional_edges("analyze", self._should_continue)
        graph.add_edge("generate", END)

        # Checkpointer (대화 이력 보존용)
        return graph.compile(checkpointer=MemorySaver())

    async def run(self, input_data: dict, thread_id: str) -> str | None:
        """thread_id 단위로 체크포인트를 유지하며 워크플로우를 실행함."""
        config = {"configurable": {"thread_id": thread_id}}
        result = await self._app.ainvoke(
            {"messages": [input_data], "next_action": "", "result": None},
            config=config,
        )
        return result["result"]
```

- 서비스는 `AnalysisGraphPort`만 받아 `await graph.run(input_data, thread_id=session_id)`로 호출함

### 5.5단계: MCP 구현 (해당 시, MCP 2026-07-28 / Python SDK v2)

설계서 8절(MCP 설계)에 자체 MCP 서버 또는 외부 MCP 서버 호출이 포함된 경우 구현함.  
적용 기능(전송 방식, 캐시 힌트, MRTR, 변경 알림, 진행률·로그, 인증)은 `docs/design/ai-service-design.md` 8절과  
설계 가이드(`resources/guides/design/ai-service-design.md`) 2.2.6절 기준으로 결정하고, 설계서에 없는 기능은 구현하지 않음.

**SDK·명세 기준**
- MCP Python SDK v2 사용: 서버 `MCPServer`, 클라이언트 `Client`
- 설치: `pip install "mcp[cli]"` (공식 문서 기준). 설치 후 `from mcp.server.mcpserver import MCPServer`  
  import 성공으로 v2 여부 확인, 확인된 버전을 `pyproject.toml`에 고정
- v1 API 사용 금지: `mcp.server.fastmcp.FastMCP`(v2에서 import 시 `ModuleNotFoundError`), `ClientSession` 기반 코드.  
  `mcp dev`·`mcp install` CLI 대신 아래 `Client` 기반 검증 사용
- 무상태 요청: initialize 핸드셰이크·세션 ID 없음. `server/discover`는 SDK가 처리하므로 별도 구현 불필요
- 폐지 예고 기능 사용 금지 (설계 가이드 2.2.6.1 대체 방법 적용)  
  - Sampling → LLM 제공사 API 직접 연동 (`LanguageModelPort`)
  - Roots → 도구 인자·리소스 URI·서버 설정으로 전달
  - logging/setLevel → 요청 `_meta`의 logLevel (stdio 서버는 stdout에 로그 출력 금지, stderr 사용)
  - 구 HTTP+SSE 전송 → Streamable HTTP

**파일 배치** (설계서 2.7절)

| 구분 | 위치 | 역할 |
|------|------|------|
| 자체 MCP 서버 | `app/presentation/mcp_server.py` | `MCPServer` 생성, 도구·리소스·프롬프트 등록. 업무는 application 서비스 호출만 수행 |
| 서버 조립 | `app/bootstrap.py` | 설정 로딩 → 서비스 조립 → 보안 설정 생성 → MCP 서버 생성 |
| 실행 스크립트 | `run_mcp.py` (프로젝트 루트) | 전송 방식에 따라 `mcp.run(...)` 실행 |
| 외부 MCP 서버 호출 | `app/application/ports.py` + `app/infrastructure/mcp_{대상}_client.py` | 포트 정의 → MCP `Client` 어댑터가 구현 |

#### 5.5.1 자체 MCP 서버

**`app/presentation/mcp_server.py`**:

```python
"""AI 서비스 MCP 서버 진입점. 도구·리소스·프롬프트는 application 서비스 호출만 수행함."""
import logging

from mcp.server import CacheHint
from mcp.server.mcpserver import Context, MCPServer

logger = logging.getLogger(__name__)


def build_mcp_server(service, **server_options) -> MCPServer:
    """MCP 서버를 생성하고 도구·리소스·프롬프트를 등록함.

    인자: service는 application 서비스(테스트에서는 가짜 서비스)임.
          server_options는 bootstrap이 넘기는 보안 설정(token_verifier 등)으로 MCPServer 생성자에 전달함.
    반환값: 실행 전 MCPServer임. 실행(전송 방식 선택)은 run_mcp.py가 담당함.
    """
    mcp = MCPServer(
        "{service-name}-mcp",
        # 캐시 힌트 (설계서 8.2 기준): 모든 사용자 공통 목록은 public, 사용자별 읽기 결과는 private
        cache_hints={
            "tools/list": CacheHint(ttl_ms=60_000, scope="public"),
            "resources/read": CacheHint(ttl_ms=10_000, scope="private"),
        },
        **server_options,
    )

    @mcp.tool()
    async def search_knowledge(query: str, ctx: Context) -> str:
        """지식 베이스에서 질의와 관련된 정보를 검색함.

        인자: query는 검색 질의 문장이며 빈 문자열은 허용하지 않음.
        반환값: 관련 문서를 근거로 생성한 답변 텍스트임.
        """
        if not query.strip():
            # 도구 예외는 결과의 is_error=True(HTTP 200)로 클라이언트에 전달됨
            raise ValueError("query는 빈 문자열일 수 없음")
        # 진행률은 클라이언트가 해당 요청에서 옵트인한 경우에만 전송됨
        await ctx.report_progress(0, 1)
        # ctx.info 등 로그 헬퍼는 폐지 예고(SEP-2577) → 서버 로그는 표준 logging 사용
        logger.info("지식 베이스 검색 시작")
        answer = await service.answer(query)
        await ctx.report_progress(1, 1)
        return answer

    @mcp.resource("config://settings")
    async def get_settings() -> str:
        """AI 서비스의 현재 모델 설정 요약을 반환함."""
        return service.settings_summary()

    @mcp.prompt()
    async def analyze_prompt(topic: str) -> str:
        """주제에 맞는 분석 프롬프트를 생성함.

        인자: topic은 분석 주제임.
        """
        return f"{topic}에 대해 상세히 분석해 주세요."

    return mcp
```

- 도구·리소스·프롬프트 스키마와 설명은 타입 힌트와 docstring에서 자동 생성됨  
  → docstring을 주석 가이드 형식(명사체, `인자:`·`반환값:`)으로 작성하고, 도구 목록 정렬 순서를 일정하게 유지
- 무상태 구현: 도구는 이전 요청의 세션 상태에 의존하지 않고 요청 인자만으로 처리함.  
  끊김 시 클라이언트가 같은 요청을 재시도하므로 쓰기 도구는 멱등성(같은 요청 반복 시 결과 동일)을 고려함
- 서비스 메서드 이름(`answer`, `settings_summary`)은 예시이며 설계서 기준으로 정함

**설계서에 명시된 경우만 추가하는 기능**:

| 기능 | 구현 방법 |
|------|----------|
| 변경 알림 | 리소스를 바꾸는 도구에서 `await ctx.notify_resource_updated("config://settings")` 발송. 수신 측은 재조회 |
| MRTR | `requestState` 보호 키(32바이트 이상)를 환경변수(`MCP_REQUEST_STATE_KEY`)로 외부화. 보호 객체는 bootstrap이 생성 |
| 인증 | HTTP 전송 시 `MCPServer(..., token_verifier=..., auth=AuthSettings(...))`로 토큰 검증기 연결 (설계 가이드 2.2.6.2) |
| Tasks 확장 | 사용 SDK의 지원 여부를 공식 문서로 확인한 뒤 적용 |

- 토큰 검증기(로컬 JWT 검증 또는 인가 서버 확인)는 SDK의 `TokenVerifier` 인터페이스를 구현한 infrastructure 어댑터로  
  두고 bootstrap이 주입함. `token_verifier`는 `auth` 설정 없이 단독으로 지정할 수 없음
- MRTR 보호 키를 지정하지 않으면 SDK가 프로세스 한정 임시 키를 사용함(단일 프로세스만 유효).  
  서버를 여러 인스턴스로 운영하면 모든 인스턴스가 같은 `MCP_REQUEST_STATE_KEY`를 공유해야 함
- MRTR에서 도구가 추가 입력(elicitation)을 요청하는 API는 SDK v2 공식 문서로 확인함

**`app/bootstrap.py`에 추가** (MCP 서버 조립):

```python
from mcp.server.mcpserver import MCPServer, RequestStateSecurity

from app.presentation.mcp_server import build_mcp_server


def create_mcp_server() -> MCPServer:
    """설정 로딩 → 서비스 조립 → 보안 설정 생성 → MCP 서버 생성 순서로 조립함.

    방법: MCP_REQUEST_STATE_KEY가 있으면 MRTR requestState 보호 설정을 만들어 서버에 연결함.
    """
    settings = load_settings()
    server_options = {}
    if settings.mcp_request_state_key:  # MRTR 사용 시 (설계서 8.3)
        # 서명·암호화 키(32바이트 이상)는 환경변수로만 주입, 모든 인스턴스가 같은 키 공유
        server_options["request_state_security"] = RequestStateSecurity(
            keys=[settings.mcp_request_state_key]
        )
    # HTTP 전송 + 인증 적용 시: server_options에 token_verifier(검증기 어댑터)와 auth(AuthSettings)를 함께 지정
    return build_mcp_server(create_service(), **server_options)
```

**`run_mcp.py`** (프로젝트 루트, bootstrap만 호출):

```python
"""{service-name} MCP 서버 실행 스크립트."""
import os

from app.bootstrap import create_mcp_server

if __name__ == "__main__":
    server = create_mcp_server()
    transport = os.getenv("MCP_TRANSPORT", "stdio")  # 설계서 8.1 전송 방식: stdio | streamable-http
    if transport == "stdio":
        server.run(transport="stdio")  # 클라이언트가 이 프로세스를 실행하고 stdin/stdout으로 통신
    else:
        server.run(
            transport="streamable-http",
            host="0.0.0.0",
            port=int(os.getenv("MCP_PORT", "8001")),
            streamable_http_path="/mcp",  # 단일 엔드포인트
        )
```

**루트 `.env.example`에 추가할 항목**:

```dotenv
# MCP 서버 (설계서 8절 해당 시)
MCP_TRANSPORT=stdio              # stdio | streamable-http
MCP_PORT=8001                    # streamable-http 사용 시 (설계서 포트로 교체)
# MCP_REQUEST_STATE_KEY=         # MRTR 사용 시 requestState 보호 키 (실제 값은 .env에만)
```

- `Settings`에 `mcp_request_state_key: str = ""` 필드를 추가함 (MRTR 사용 시)

#### 5.5.2 외부 MCP 서버 호출 (해당 시)

외부 MCP 서버의 도구·리소스를 사용하는 경우 application에 포트를 정의하고,  
`app/infrastructure/mcp_{대상}_client.py` 어댑터가 MCP `Client`로 구현함 (설계서 2.2.6 호스트 앱 클라이언트 운용).

**`app/application/ports.py`에 추가**:

```python
class WeatherLookupPort(Protocol):
    """외부 날씨 정보 조회 계약."""

    @abstractmethod
    async def lookup(self, session_id: str, city: str) -> str:
        """사용자 세션 기준으로 도시 날씨를 조회함.

        반환값: 날씨 정보 텍스트임.
        예외: 외부 도구가 오류 결과를 반환하면 AIServiceError("external_tool_error")를 발생시킴.
        부수효과: 외부 MCP 서버 호출.
        """

    @abstractmethod
    async def close_session(self, session_id: str) -> None:
        """로그아웃·유휴 만료된 사용자 세션의 연결을 종료함."""
```

**`app/infrastructure/mcp_weather_client.py`**:

```python
"""WeatherLookupPort 구현: 외부 날씨 MCP 서버 호출 어댑터."""
from contextlib import AsyncExitStack

from mcp import Client
from mcp.client.streamable_http import streamable_http_client

from app.application.models import AIServiceError
from app.application.ports import WeatherLookupPort


class McpWeatherClient(WeatherLookupPort):
    """외부 MCP 서버의 get_weather 도구를 호출함.

    사용자 세션마다 Client 하나를 유지해 캐시 힌트를 재사용함. 요청마다 새 Client를 만들지 않음.
    서버 URL은 bootstrap이 Settings에서 읽어 주입함.
    """

    def __init__(self, server_url: str):
        self._server_url = server_url
        self._sessions: dict[str, tuple[AsyncExitStack, Client]] = {}

    async def _client_for(self, session_id: str) -> Client:
        """사용자 세션의 Client를 반환함. 없으면 한 번만 연결함(initialize 호출 없음)."""
        if session_id not in self._sessions:
            stack = AsyncExitStack()
            client = await stack.enter_async_context(Client(streamable_http_client(self._server_url)))
            self._sessions[session_id] = (stack, client)
        return self._sessions[session_id][1]

    async def lookup(self, session_id: str, city: str) -> str:
        """get_weather 도구 결과의 텍스트 항목을 이어 붙여 반환함."""
        client = await self._client_for(session_id)
        result = await client.call_tool("get_weather", {"city": city})
        if result.is_error:
            raise AIServiceError("external_tool_error", "외부 MCP 도구 호출 실패", status_code=502)
        return "\n".join(getattr(item, "text", "") for item in result.content)

    async def close_session(self, session_id: str) -> None:
        """세션의 Client 연결을 닫고 목록에서 제거함."""
        entry = self._sessions.pop(session_id, None)
        if entry is not None:
            await entry[0].aclose()
```

#### 5.5.3 실행·검증

- 실행: `python run_mcp.py` (`MCP_TRANSPORT`로 stdio / streamable-http 선택)
- 검증: SDK v2 `Client`로 `list_tools`·`call_tool`·`read_resource`·`get_prompt`를 호출하고,  
  잘못된 입력에서 결과의 `is_error`가 True인지 확인함 (Inspector·`mcp dev` 대신 사용)
- `Client`는 transport(`stdio_client(...)`, `streamable_http_client(URL)`) 외에 `MCPServer` 객체도 받아  
  프로세스 내부에서 연결하므로, 가짜 서비스를 주입한 서버를 pytest로 검증 가능

**`tests/test_mcp_server.py`** (가짜 서비스 주입, 프로세스 내부 연결):

```python
"""MCP 서버의 도구·리소스·프롬프트 등록과 is_error 전달 규칙 검증."""
import pytest
from mcp import Client

from app.presentation.mcp_server import build_mcp_server


class FakeKnowledgeService:
    """MCP 서버가 호출하는 application 서비스 모양의 가짜."""

    async def answer(self, query):
        return f"{query} 답변"

    def settings_summary(self):
        return "model=fake"


@pytest.mark.asyncio
async def test_mcp_server_primitives():
    async with Client(build_mcp_server(FakeKnowledgeService())) as client:
        tools = await client.list_tools()
        assert "search_knowledge" in [tool.name for tool in tools.tools]

        result = await client.call_tool("search_knowledge", {"query": "환불 규정"})
        assert not result.is_error

        error = await client.call_tool("search_knowledge", {"query": ""})
        assert error.is_error  # 도구 예외가 오류 결과로 전달되고 클라이언트는 계속 진행함

        await client.read_resource("config://settings")
        await client.get_prompt("analyze_prompt", arguments={"topic": "매출"})
```

**실제 전송 방식 연동 확인** (`python -m tests.mcp_smoke_check`, 파일명이 `test_`로 시작하지 않아 pytest 수집 대상 아님):

```python
"""MCP 서버 전송 연동 확인 스크립트 (stdio 실행 또는 Streamable HTTP 연결)."""
import asyncio

from mcp import Client, StdioServerParameters
from mcp.client.stdio import stdio_client
from mcp.client.streamable_http import streamable_http_client


async def main(use_http: bool = False) -> None:
    """서버에 연결해 도구 목록과 도구 호출 결과를 출력함."""
    transport = (
        streamable_http_client("http://localhost:8001/mcp")  # MCP_TRANSPORT=streamable-http로 기동한 서버
        if use_http
        else stdio_client(StdioServerParameters(command="python", args=["run_mcp.py"]))
    )
    async with Client(transport) as client:  # initialize 호출 없음 (무상태 요청)
        print("tools:", await client.list_tools())
        print("result:", await client.call_tool("search_knowledge", {"query": "환불 규정"}))


if __name__ == "__main__":
    asyncio.run(main())
```

- 반환 객체의 세부 구조(필드명 등)는 SDK v2 공식 문서로 확인함
- 업무 로직 검증은 MCP 서버가 아니라 application 서비스 테스트(가짜 포트 주입)에서 수행함

### 5.6단계: 멀티모달 처리 구현 (해당 시)

설계서에 이미지 분석(VLM), PDF 처리, STT/TTS가 포함된 경우 구현함.  
application에 기능별 포트를 정의하고 `app/infrastructure/multimodal_*.py` 어댑터가 구현함.

**파일 구조**:

```
app/
├── application/
│   └── ports.py                   # ImageAnalyzerPort, PdfExtractorPort, SpeechToTextPort 등 추가
└── infrastructure/
    ├── multimodal_vlm.py          # 이미지 분석
    ├── multimodal_pdf.py          # PDF 텍스트/테이블 추출
    ├── multimodal_stt.py          # 음성→텍스트
    └── multimodal_tts.py          # 텍스트→음성
```

**`app/application/ports.py`에 추가** (예시):

```python
class ImageAnalyzerPort(Protocol):
    """이미지 분석 계약."""

    @abstractmethod
    async def analyze_image(self, image_path: str, prompt: str) -> str:
        """이미지를 프롬프트 지시에 따라 분석한 결과 텍스트를 반환함.

        부수효과: 외부 VLM API 호출(과금 발생).
        """


class PdfExtractorPort(Protocol):
    """PDF 내용 추출 계약."""

    @abstractmethod
    def extract_text(self, file_path: str) -> str:
        """PDF 전체 페이지의 텍스트를 페이지 순서대로 이어 반환함."""

    @abstractmethod
    def extract_tables(self, file_path: str) -> list[list]:
        """PDF의 모든 테이블을 행 목록으로 반환함. 테이블이 없으면 빈 리스트임."""


class SpeechToTextPort(Protocol):
    """음성→텍스트 변환 계약."""

    @abstractmethod
    async def transcribe(self, audio_path: str, language: str = "ko") -> str:
        """음성 파일을 텍스트로 변환함.

        부수효과: 외부 STT API 호출(과금 발생).
        """
```

**`app/infrastructure/multimodal_vlm.py`** (VLM — 이미지 분석):

```python
"""ImageAnalyzerPort 구현: OpenAI Vision 이미지 분석."""
import base64

from openai import AsyncOpenAI

from app.application.ports import ImageAnalyzerPort


class OpenAIImageAnalyzer(ImageAnalyzerPort):
    """GPT-4o Vision으로 이미지를 분석함. API 키·모델은 bootstrap이 주입함."""

    def __init__(self, api_key: str, model: str = "gpt-4o"):
        self._client = AsyncOpenAI(api_key=api_key)
        self._model = model

    async def analyze_image(self, image_path: str, prompt: str) -> str:
        """이미지를 base64로 인코딩해 프롬프트와 함께 전달하고 분석 결과를 반환함."""
        with open(image_path, "rb") as f:
            image_data = base64.b64encode(f.read()).decode("utf-8")

        response = await self._client.chat.completions.create(
            model=self._model,
            messages=[{
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {"type": "image_url", "image_url": {
                        "url": f"data:image/png;base64,{image_data}"
                    }},
                ],
            }],
            max_tokens=1024,
        )
        return response.choices[0].message.content
```

**`app/infrastructure/multimodal_pdf.py`** (PDF 텍스트 추출):

```python
"""PdfExtractorPort 구현: PyMuPDF 기반 PDF 텍스트·테이블 추출."""
import pymupdf  # PyMuPDF

from app.application.ports import PdfExtractorPort


class PyMuPdfExtractor(PdfExtractorPort):
    """PyMuPDF로 PDF 내용을 추출함."""

    def extract_text(self, file_path: str) -> str:
        """PDF에서 텍스트를 추출함."""
        doc = pymupdf.open(file_path)
        text = ""
        for page in doc:
            text += page.get_text() + "\n"
        doc.close()
        return text

    def extract_tables(self, file_path: str) -> list[list]:
        """PDF에서 테이블을 추출함."""
        doc = pymupdf.open(file_path)
        tables = []
        for page in doc:
            page_tables = page.find_tables()
            for table in page_tables:
                tables.append(table.extract())
        doc.close()
        return tables
```

**`app/infrastructure/multimodal_stt.py`** (STT — 음성→텍스트):

```python
"""SpeechToTextPort 구현: OpenAI Whisper API."""
from openai import AsyncOpenAI

from app.application.ports import SpeechToTextPort


class WhisperSpeechToText(SpeechToTextPort):
    """Whisper API로 음성 파일을 텍스트로 변환함. API 키는 bootstrap이 주입함."""

    def __init__(self, api_key: str):
        self._client = AsyncOpenAI(api_key=api_key)

    async def transcribe(self, audio_path: str, language: str = "ko") -> str:
        """음성 파일을 텍스트로 변환함 (Whisper API)."""
        with open(audio_path, "rb") as f:
            transcript = await self._client.audio.transcriptions.create(
                model="whisper-1",
                file=f,
                language=language,
            )
        return transcript.text
```

### 5.7단계: 외부 데이터 소스 통합 구현 (해당 시)

설계서에 웹검색, YouTube 등 외부 데이터 소스 통합이 포함된 경우 구현함.  
application에 포트를 정의하고 `app/infrastructure/external_*.py` 어댑터가 구현함. 제공자 선택은 bootstrap에서 수행함.

**파일 구조**:

```
app/
├── application/
│   └── ports.py                   # WebSearchPort, TranscriptPort 추가
└── infrastructure/
    ├── external_web_search.py     # 웹검색 어댑터
    └── external_youtube.py        # YouTube 트랜스크립트 추출
```

**`app/application/ports.py`에 추가**:

```python
class WebSearchPort(Protocol):
    """웹검색 계약."""

    @abstractmethod
    async def search(self, query: str) -> str:
        """질의로 웹을 검색해 결과 텍스트를 반환함.

        부수효과: 외부 검색 API 호출.
        """


class TranscriptPort(Protocol):
    """동영상 자막(트랜스크립트) 조회 계약."""

    @abstractmethod
    def get_transcript(self, video_id: str, language: str = "ko") -> str:
        """동영상 자막 본문을 반환함. 자막을 가져올 수 없으면 빈 문자열임."""
```

**`app/infrastructure/external_web_search.py`** (LangChain 도구 기반):

```python
"""WebSearchPort 구현: LangChain 검색 도구(Tavily / DuckDuckGo)."""
from langchain_community.tools import DuckDuckGoSearchResults
from langchain_community.tools.tavily_search import TavilySearchResults

from app.application.ports import WebSearchPort


class LangChainWebSearch(WebSearchPort):
    """설정된 제공자의 검색 도구로 웹검색을 수행함. 제공자·API 키는 bootstrap이 주입함."""

    def __init__(self, provider: str = "tavily", tavily_api_key: str = ""):
        if provider == "tavily":
            self._tool = TavilySearchResults(max_results=5, api_key=tavily_api_key)
        elif provider == "duckduckgo":
            self._tool = DuckDuckGoSearchResults(max_results=5)
        else:
            raise ValueError(f"지원하지 않는 검색 제공자: {provider}")

    async def search(self, query: str) -> str:
        """검색 도구 결과를 문자열로 반환함."""
        return str(await self._tool.ainvoke(query))
```

**`app/infrastructure/external_youtube.py`** (YouTube 트랜스크립트):

```python
"""TranscriptPort 구현: youtube-transcript-api."""
from youtube_transcript_api import YouTubeTranscriptApi

from app.application.ports import TranscriptPort


class YouTubeTranscript(TranscriptPort):
    """YouTube 동영상의 자막을 조회함."""

    def get_transcript(self, video_id: str, language: str = "ko") -> str:
        """YouTube 동영상의 트랜스크립트를 추출함. 지정 언어가 없으면 영어 자막을 사용함."""
        try:
            transcript = YouTubeTranscriptApi.get_transcript(video_id, languages=[language, "en"])
            return " ".join(entry["text"] for entry in transcript)
        except Exception:
            return ""
```

**LangGraph 기반 멀티소스 Agent 예시** (`app/infrastructure/graph.py`에 추가, `{이름}GraphPort` 구현):

```python
from langgraph.graph import END, StateGraph

from app.application.ports import SearchAgentGraphPort, WebSearchPort


class SearchAgentGraph(SearchAgentGraphPort):
    """검색 → 종합 노드로 멀티소스 답변을 생성함. 검색은 WebSearchPort로 주입받음."""

    def __init__(self, web_search: WebSearchPort):
        self._web_search = web_search
        self._app = self._create_graph()

    async def _search_node(self, state: dict) -> dict:
        """검색 노드: 질의로 웹검색 결과를 수집함."""
        state["search_results"] = await self._web_search.search(state["query"])
        return state

    async def _synthesize_node(self, state: dict) -> dict:
        """종합 노드: 검색 결과를 LLM으로 종합함."""
        state["answer"] = "종합된 답변..."
        return state

    def _create_graph(self):
        """검색 → 종합 순서의 그래프를 컴파일함."""
        graph = StateGraph(dict)
        graph.add_node("search", self._search_node)
        graph.add_node("synthesize", self._synthesize_node)
        graph.set_entry_point("search")
        graph.add_edge("search", "synthesize")
        graph.add_edge("synthesize", END)
        return graph.compile()

    async def run(self, query: str) -> str:
        """질의에 대한 종합 답변을 반환함."""
        result = await self._app.ainvoke({"query": query})
        return result["answer"]
```

- `SearchAgentGraphPort`(`run(query) -> str`)는 5.4단계와 같은 형식으로 `ports.py`에 정의함

### 5.8단계: 영속화 (관계형 DB 연동)

#### 적용 조건

설계서 또는 API 명세에 다음 중 하나라도 해당하면 본 단계를 수행한다.

- 응답 결과를 사용자 단위로 조회·집계해야 함 (피드백·사용량·비용·이력 등)
- 90일 이상 보존이 요구되는 데이터가 있음
- 다른 서비스에서 같은 데이터를 조회해야 함
- 감사 추적(audit trail)이 요구됨

> **Redis 캐시만으로 충분한 경우**: 단일 응답에 대한 단기 캐싱, 세션·중복 호출 방지 목적이면 캐시만 사용 가능함.  
> 단 "장기 보관 또는 집계가 필요"하면 반드시 DB로 영속화함.  
> `cache.set(key, value, ttl_seconds=90 * 86400)`처럼 TTL을 90일로 늘려 영구 저장을 흉내내는 패턴은 금지함.

#### 구현 절차

application에 리포지토리 포트를 정의하고, SQLAlchemy 엔진·ORM 모델·리포지토리 어댑터는 infrastructure에 둠.  
서비스는 포트와 application DTO만 다루고 ORM 모델·세션을 import하지 않음.

```
app/
├── application/
│   ├── models.py                          # FeedbackEntry 등 영속 대상 DTO 추가
│   └── ports.py                           # FeedbackRepositoryPort 추가
└── infrastructure/
    ├── database.py                        # SQLAlchemy 엔진·세션 팩토리
    ├── orm_models.py                      # SQLAlchemy 매핑
    └── postgres_feedback_repository.py    # FeedbackRepositoryPort 구현 ({기술}_{대상}_repository.py)
alembic/, alembic.ini                      # 마이그레이션
```

**5.8.1 ORM 의존성 추가** — `pyproject.toml`(또는 `requirements.txt`)에 SQLAlchemy 2.x async + DB 드라이버를 추가한다.

```toml
# pyproject.toml 예시
[project]
dependencies = [
    "sqlalchemy[asyncio]>=2.0",
    "asyncpg>=0.29",        # PostgreSQL 사용 시
    "alembic>=1.13",
]
```

**5.8.2 세션 팩토리 구성** — `app/infrastructure/database.py`에 `async_sessionmaker` 생성 함수를 구현함.  
DB URL은 bootstrap이 `Settings.database_url`(환경변수 `DATABASE_URL`)에서 읽어 전달함.

```python
"""SQLAlchemy 비동기 엔진·세션 팩토리 생성."""
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine


def create_session_factory(database_url: str) -> async_sessionmaker[AsyncSession]:
    """DB URL로 엔진을 만들고 세션 팩토리를 반환함. 프로세스당 한 번 bootstrap에서 호출함."""
    engine = create_async_engine(database_url, echo=False)
    return async_sessionmaker(engine, expire_on_commit=False, class_=AsyncSession)
```

**5.8.3 모델 정의** — 설계서 DB 스키마에 맞춰 `app/infrastructure/orm_models.py`에 SQLAlchemy 모델을 작성함.  
timestamp(`created_at`, `updated_at`) 필수.

```python
"""AI 서비스 SQLAlchemy ORM 매핑."""
from datetime import datetime

from sqlalchemy import DateTime, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    """ORM 모델 공통 기반. Alembic target_metadata로 사용함."""


class FeedbackRecord(Base):
    """feedback 테이블 매핑."""

    __tablename__ = "feedback"
    id: Mapped[str] = mapped_column(String, primary_key=True)
    user_id: Mapped[str] = mapped_column(String, index=True)
    feature: Mapped[str] = mapped_column(String, index=True)
    payload: Mapped[str] = mapped_column(String)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
```

**5.8.4 리포지토리 포트와 어댑터** — `ports.py`에 리포지토리 포트를, `app/infrastructure/{기술}_{대상}_repository.py`에  
포트를 상속한 어댑터를 작성함. 어댑터가 DTO ↔ ORM 모델 변환을 담당함.

```python
# app/application/models.py에 추가
class FeedbackEntry(BaseModel):
    """영속 대상 피드백 DTO."""

    id: str
    user_id: str
    feature: str
    payload: str


# app/application/ports.py에 추가
class FeedbackRepositoryPort(Protocol):
    """피드백 영속 저장·조회 계약."""

    @abstractmethod
    async def save(self, entry: FeedbackEntry) -> None:
        """피드백 한 건을 저장하고 커밋함.

        부수효과: DB 쓰기.
        """

    @abstractmethod
    async def find_by_user(self, user_id: str) -> list[FeedbackEntry]:
        """사용자의 피드백 목록을 반환함. 없으면 빈 리스트임."""
```

```python
"""FeedbackRepositoryPort 구현: PostgreSQL(SQLAlchemy async)."""
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker

from app.application.models import FeedbackEntry
from app.application.ports import FeedbackRepositoryPort
from app.infrastructure.orm_models import FeedbackRecord


class PostgresFeedbackRepository(FeedbackRepositoryPort):
    """요청마다 세션을 열어 피드백을 저장·조회함. 세션 팩토리는 bootstrap이 주입함."""

    def __init__(self, session_factory: async_sessionmaker[AsyncSession]):
        self._session_factory = session_factory

    async def save(self, entry: FeedbackEntry) -> None:
        """DTO를 ORM 모델로 변환해 저장함."""
        async with self._session_factory() as session:
            session.add(FeedbackRecord(**entry.model_dump()))
            await session.commit()

    async def find_by_user(self, user_id: str) -> list[FeedbackEntry]:
        """사용자 피드백을 조회해 DTO 목록으로 반환함."""
        async with self._session_factory() as session:
            result = await session.execute(
                select(FeedbackRecord).where(FeedbackRecord.user_id == user_id)
            )
            return [
                FeedbackEntry(id=r.id, user_id=r.user_id, feature=r.feature, payload=r.payload)
                for r in result.scalars()
            ]
```

**5.8.5 마이그레이션** — Alembic으로 초기 마이그레이션을 생성함. 마이그레이션 파일은 Git 커밋 대상임.

```bash
alembic init alembic
# alembic.ini 의 sqlalchemy.url을 환경변수에서 읽도록 수정
# alembic/env.py의 target_metadata = app.infrastructure.orm_models.Base.metadata 로 지정
alembic revision --autogenerate -m "initial schema"
alembic upgrade head
```

**5.8.6 서비스 코드 통합** — `app/application/services.py`에서 (a) DB 영속화는 항상 수행,  
(b) 캐시는 짧은 TTL의 응답 캐시 용도로만 사용하도록 분리함. "Redis만 저장, DB 미저장" 패턴은 금지.

```python
# app/application/services.py 예시
import uuid


class FeedbackService:
    """피드백 저장 흐름을 제공함. 영속화는 FeedbackRepositoryPort, 단기 캐시는 CachePort에 맡김."""

    def __init__(self, repo: FeedbackRepositoryPort, cache: CachePort):
        self._repo = repo
        self._cache = cache

    async def submit(self, request: FeedbackRequest) -> FeedbackResponse:
        """피드백을 DB에 영속화한 뒤 단기 캐시에 저장함."""
        entry = FeedbackEntry(
            id=str(uuid.uuid4()),
            user_id=request.user_id,
            feature=request.feature,
            payload=request.payload,
        )
        await self._repo.save(entry)                                              # 1순위: DB 영속화 (필수)
        await self._cache.set(f"feedback:{entry.id}", entry.model_dump(), ttl_seconds=3600)  # 2순위: 캐시 (선택)
        return FeedbackResponse(id=entry.id)
```

#### 금지 사항

- Redis TTL을 90일·1년 등으로 늘려 영구 저장 흉내내기
- DB 저장 없이 Redis에만 저장하고 "데이터 영속화 완료"로 보고
- 서비스(application)에서 ORM 모델·SQLAlchemy 세션을 직접 import (반드시 리포지토리 포트 경유)

#### 품질 기준

| 항목 | 기준 |
|------|------|
| DB 영속화 실연동 | `pytest` 통합 테스트에서 (a) API 호출 → (b) DB에 row 존재 → (c) 다음 API 호출에서 DB에서 조회됨을 한 사이클로 검증 |
| 영속화 누락 검출 | 설계서에서 영속 대상으로 명시된 도메인이 모두 모델·리포지토리에 매핑됨 |
| 마이그레이션 커밋 | Alembic 초기 마이그레이션 파일이 `alembic/versions/`에 커밋되어 있음 |
| 환경 변수 등록 | `DATABASE_URL` 등 본 단계에서 도입한 변수가 `.env.example`에 키 템플릿으로 등록 |

### 6단계: API 진입점 구현 (presentation)

API 명세(`ai-*-api.yaml`)의 각 엔드포인트를 `app/presentation/api.py`의 `create_app(service=None)` 안에 구현함.  
경로 함수에는 요청 변환·서비스 호출·오류 응답 변환만 두고 업무 판단·LLM 호출을 넣지 않음 (Python 가이드 §5.6).  
presentation은 infrastructure(게이트웨이·프롬프트·설정)를 import하지 않음.

**파일 구조**:

```
app/presentation/
└── api.py           # create_app(service=None): /health + 기능별 APIRouter
```

- 엔드포인트가 많아지면 같은 폴더 안에서 `{feature}_api.py`로 나누고 `create_app`에서 등록함

**`app/presentation/api.py`**:

```python
"""AI 서비스 FastAPI 진입점. 요청 변환·서비스 호출·오류 응답만 담당함."""
import logging
import os

from fastapi import APIRouter, FastAPI, HTTPException, status
from fastapi.responses import StreamingResponse

from app.application.models import AIServiceError, TextAnalyzeRequest, TextAnalyzeResponse

logger = logging.getLogger(__name__)


def create_app(service=None) -> FastAPI:
    """FastAPI 앱을 생성하고 엔드포인트를 등록함.

    인자: service는 테스트에서 가짜 서비스를 주입할 때 사용함. None이면 첫 요청 시 bootstrap으로 조립함.
    """
    # 설정 로더를 import하지 않으려고(계층 규칙) 문서 공개 여부만 APP_ENV에서 직접 판단함
    app_env = os.getenv("APP_ENV", "development")
    app = FastAPI(
        title="{service-name}",
        version="0.1.0",
        docs_url="/docs" if app_env != "production" else None,
    )
    cached_service = service

    def get_service():
        """주입된 서비스를 우선 반환하고, 없으면 bootstrap으로 한 번만 조립함."""
        nonlocal cached_service
        if cached_service is None:
            from app.bootstrap import create_service  # 지연 import: 가짜 주입 테스트에서 실제 구현체 생성 방지
            cached_service = create_service()
        return cached_service

    @app.get("/health", tags=["health"])
    async def health_check() -> dict:
        """서비스 기동 여부를 반환함."""
        return {"status": "ok"}

    router = APIRouter(prefix="/api/v1", tags=["{feature}"])

    @router.post(
        "/analyze",
        response_model=TextAnalyzeResponse,
        status_code=status.HTTP_200_OK,
        summary="텍스트 분석",
        description="텍스트를 LLM으로 분석하여 요약, 키워드, 감정 결과를 반환한다.",
    )
    async def analyze_text(request: TextAnalyzeRequest) -> TextAnalyzeResponse:
        """분석 요청을 서비스에 전달함. AIServiceError는 오류 코드의 HTTP 상태, 그 외 예외는 500으로 변환함."""
        try:
            return await get_service().analyze(request)
        except AIServiceError as exc:
            raise HTTPException(status_code=exc.status_code, detail=exc.message) from exc
        except Exception as exc:
            logger.error("텍스트 분석 오류: %s", exc)
            raise HTTPException(
                status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
                detail="LLM 서비스 오류가 발생했습니다.",
            ) from exc

    @router.post(
        "/analyze/stream",
        summary="텍스트 분석 (스트리밍)",
        description="스트리밍 응답이 필요한 엔드포인트. 설계서에 명시된 경우에만 구현한다.",
    )
    async def analyze_text_stream(request: TextAnalyzeRequest) -> StreamingResponse:
        """서비스가 내보내는 응답 조각을 SSE(Server-Sent Events) 형식으로 전달함."""

        async def event_stream():
            async for chunk in get_service().stream_analyze(request):
                yield f"data: {chunk}\n\n"
            yield "data: [DONE]\n\n"

        return StreamingResponse(event_stream(), media_type="text/event-stream")

    app.include_router(router)
    return app
```

### 6.1단계: 조립 지점 구현 (bootstrap)

`app/bootstrap.py`에서 설정 로딩 → 구현체 생성 → 서비스 조립 순서로 구현함 (Python 가이드 §5.7).  
구현체 선택·생성은 이 파일에만 두며, 기술 교체(LLM 제공자·캐시 저장소 등) 시 이 파일만 수정함.  
`ai-service-env-setup.md` 골격의 `NotImplementedError`는 실제 조립 코드로 교체함.

**`app/bootstrap.py`**:

```python
"""구현체 생성·주입을 담당하는 유일한 조립 지점."""
from app.application.ports import CachePort, LanguageModelPort
from app.application.services import TextAnalyzeService
from app.infrastructure.cache_repository import InMemoryCacheRepository, RedisCacheRepository
from app.infrastructure.langchain_gateway import LangChainGateway
from app.infrastructure.prompts import PromptTemplates
from app.infrastructure.settings import Settings, load_settings


def create_language_model(settings: Settings) -> LanguageModelPort:
    """LanguageModelPort 구현체를 생성함.

    방법: init_chat_model이 LLM_PROVIDER 값으로 제공자를 고름. 제공자 전용 게이트웨이를 추가하면
          이 함수에서만 settings.llm_provider로 분기함.
    """
    return LangChainGateway(settings, PromptTemplates())


def create_cache(settings: Settings) -> CachePort:
    """REDIS_URL이 있으면 Redis 캐시, 없으면 인메모리 캐시 어댑터를 선택함."""
    if settings.redis_url:
        return RedisCacheRepository(settings.redis_url)
    return InMemoryCacheRepository()


def create_service() -> TextAnalyzeService:
    """설정 로딩 → 구현체 생성 → 서비스 조립 순서로 애플리케이션 서비스를 반환함."""
    settings = load_settings()
    return TextAnalyzeService(create_language_model(settings), create_cache(settings))
```

- 선택 기능 어댑터(`RedisConversationStore`, `ChromaRetriever`, `AnalysisGraph`, `McpWeatherClient`,  
  `PostgresFeedbackRepository` 등)도 이 파일에서 생성해 해당 서비스 생성자에 주입함
- 기능 서비스가 여러 개면 application에 서비스 묶음(예: `AIServices` dataclass)을 정의해 `create_service()`가 반환하고,  
  `api.py`는 `get_service().text_analyze.analyze(...)`처럼 사용함
- 비밀값·비즈니스 상수(폴백 값, TTL, 가격 등)는 `Settings`에서 읽어 생성자 인자로 전달함

### 7단계: 테스트 작성 (pytest)

포트 모양의 가짜(덕 타이핑, 상속 없음)를 주입해 실제 LLM·Redis·DB 없이 검증함 (Python 가이드 §5.8).  
가짜는 호출 기록(`calls`)을 남겨 "캐시 적중 시 LLM을 부르지 않았는지" 같은 행위까지 확인함.

**파일 구조**:

```
tests/
├── __init__.py
├── fakes.py                  # 포트·서비스 모양의 가짜 구현
├── test_services.py          # 가짜 포트 주입 서비스 단위 테스트
└── test_presentation.py      # create_app(FakeService()) 표현 계층 테스트 (TestClient)
```

**`tests/fakes.py`**:

```python
"""테스트용 가짜 포트·서비스 (상속 없이 모양만 맞춤)."""
from app.application.models import TextAnalyzeResponse


class FakeLanguageModel:
    """LanguageModelPort 모양의 가짜. 호출 기록을 남기고, error가 있으면 예외를 발생시킴."""

    def __init__(self, response: str = "", error: Exception | None = None):
        self.response, self.error = response, error
        self.calls: list[tuple] = []

    async def complete(self, feature, variables):
        self.calls.append(("complete", feature, variables))
        if self.error:
            raise self.error
        return self.response

    async def stream(self, feature, variables):
        self.calls.append(("stream", feature, variables))
        for chunk in self.response.split():
            yield chunk

    async def chat(self, feature, history, user_message):
        self.calls.append(("chat", feature, list(history), user_message))
        if self.error:
            raise self.error
        return self.response


class FakeCache:
    """CachePort 모양의 인메모리 가짜."""

    def __init__(self):
        self.store: dict[str, dict] = {}

    async def get(self, key):
        return self.store.get(key)

    async def set(self, key, value, ttl_seconds):
        self.store[key] = value


class FakeConversationStore:
    """ConversationStorePort 모양의 인메모리 가짜."""

    def __init__(self):
        self.histories: dict[str, list[dict]] = {}

    async def get_history(self, session_id):
        return list(self.histories.get(session_id, []))

    async def save_history(self, session_id, history, ttl_seconds):
        self.histories[session_id] = list(history)


class FakeTextAnalyzeService:
    """TextAnalyzeService 모양의 가짜. 표현 계층 테스트에서 create_app에 주입함."""

    async def analyze(self, request):
        return TextAnalyzeResponse(summary="테스트 요약", keywords=["키워드1"], sentiment="positive", tokens_used=0)

    async def stream_analyze(self, request):
        yield "테스트"
```

**`tests/test_services.py`** (서비스 단위 테스트):

```python
"""application 서비스의 캐시·폴백·슬라이딩 윈도우 규칙 검증."""
import pytest

from app.application.models import TextAnalyzeRequest
from app.application.services import ConversationService, TextAnalyzeService
from tests.fakes import FakeCache, FakeConversationStore, FakeLanguageModel

LLM_JSON = '{"summary": "테스트 요약", "keywords": ["키워드1"], "sentiment": "positive"}'


@pytest.mark.asyncio
async def test_analyze_returns_fallback_on_llm_error():
    service = TextAnalyzeService(FakeLanguageModel(error=RuntimeError("LLM 연결 오류")), FakeCache())

    result = await service.analyze(TextAnalyzeRequest(text="테스트", language="ko"))

    assert result.sentiment == "neutral"
    assert "실패" in result.summary


@pytest.mark.asyncio
async def test_cache_hit_never_calls_llm():
    """같은 입력의 두 번째 요청은 캐시에서 응답하고 LLM을 호출하지 않음을 보증함."""
    llm = FakeLanguageModel(response=LLM_JSON)
    service = TextAnalyzeService(llm, FakeCache())
    request = TextAnalyzeRequest(text="테스트", language="ko")

    await service.analyze(request)
    await service.analyze(request)

    assert len(llm.calls) == 1


@pytest.mark.asyncio
async def test_conversation_sliding_window():
    """슬라이딩 윈도우가 MAX_TURNS 이상에서 정상 작동하는지 확인함."""
    llm = FakeLanguageModel(response="응답")
    service = ConversationService(llm, FakeConversationStore(), feature="chat", max_turns=10)

    # MAX_TURNS * 2 이상의 메시지를 전송하여 윈도우 동작 확인
    for i in range(15):
        await service.chat("test-session", f"메시지 {i}")

    # LLM에 전달된 이력 수가 MAX_TURNS * 2 이하인지 확인 (system·새 메시지는 게이트웨이가 추가)
    _, _, last_history, _ = llm.calls[-1]
    assert len(last_history) <= 10 * 2
```

**`tests/test_presentation.py`** (엔드포인트 테스트):

```python
"""create_app에 가짜 서비스를 주입해 요청 검증·응답 변환 규칙 검증."""
from fastapi.testclient import TestClient

from app.presentation.api import create_app
from tests.fakes import FakeTextAnalyzeService


def client() -> TestClient:
    return TestClient(create_app(FakeTextAnalyzeService()))


def test_analyze_success():
    response = client().post("/api/v1/analyze", json={"text": "테스트 텍스트입니다.", "language": "ko"})
    assert response.status_code == 200
    body = response.json()
    assert "summary" in body
    assert "keywords" in body
    assert "sentiment" in body


def test_analyze_invalid_input():
    response = client().post("/api/v1/analyze", json={"language": "ko"})  # text 누락 — 검증 실패
    assert response.status_code == 422


def test_health():
    response = client().get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"
```

**테스트 실행**:

```bash
cd {service-name}
pytest tests/ -v
```

**신규 패턴별 테스트 가이드라인** (해당 시):

설계서에 포함된 신규 패턴에 대해 아래 테스트를 추가함. 서비스 규칙은 가짜 포트 주입으로,  
어댑터는 SDK 생성 함수(`model_factory` 등)에 가짜를 주입해 검증함.

```
[추가 테스트 패턴]
- 멀티턴 대화: 세션 유지 확인, 슬라이딩 윈도우 동작 확인, 세션 만료 테스트
- RAG: 검색 결과 relevancy 테스트, 인덱싱 파이프라인 테스트, 빈 결과 처리
- Function Calling: 도구 호출 정확성 테스트, 파라미터 검증, 알 수 없는 도구 처리
- LangGraph: 상태 전이 테스트, 조건 분기 테스트, Checkpointer 동작 확인
- MCP: Client로 list_tools·call_tool·read_resource·get_prompt 확인, 잘못된 입력의 is_error 결과 확인
- 멀티모달: VLM 이미지 분석 결과 형식 확인, PDF 텍스트 추출 정확성, STT 결과 검증
- 외부 데이터: 웹검색 결과 캐싱 테스트, API 장애 시 폴백 테스트
```

### 8단계: 실행 확인

**로컬 직접 실행**:

```bash
cd {service-name}
python run_api.py
# 개발 중 자동 재시작: uvicorn app.presentation.api:create_app --factory --port 8000 --reload
```

**API 동작 확인**:

```bash
# 헬스체크
curl http://localhost:8000/health

# 구현된 엔드포인트 테스트
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "테스트 텍스트입니다.", "language": "ko"}'
```

**계층 규칙 점검** (Python 가이드 §7.1, `{service-name}/`에서 실행, 두 명령 모두 결과가 없어야 통과):

```bash
# application·domain의 외부 기술 import 검출 (redis·mcp 등 사용 기술이 더 있으면 패턴에 추가)
grep -rnE "^(from|import) (psycopg|langchain|langgraph|httpx|requests|chromadb|openai|groq)" app/application app/domain
# presentation·application·domain의 infrastructure 의존 검출
grep -rn "infrastructure" app/presentation app/application app/domain
```

**정적 점검** (권장):

```bash
mypy app   # 또는 pyright
ruff check --select D100,D101,D102,D103 app   # 모듈·공개 클래스·공개 함수 docstring 누락 검사
```

**Docker Compose ai 프로파일로 실행**:

```bash
docker compose --profile ai up --build
```

**AI 서비스 URL 환경변수 확인**: 다른 서비스(백엔드 API 등)에서 AI 서비스를 호출할 때는 `AI_SERVICE_URL` 환경변수를 사용한다.

```dotenv
# backend/.env 또는 docker-compose.yml environment 블록
AI_SERVICE_URL=http://{service-name}:8000   # Docker 네트워크 내부 호출
# AI_SERVICE_URL=http://localhost:8000      # 로컬 직접 실행 시
```

---

## 출력 형식

이 단계 완료 후 아래 체크리스트를 작성하여 `docs/develop/ai-service-dev-checklist.md`에 저장한다.

```markdown
# AI 서비스 구현 체크리스트

> 서비스명: {service-name}
> 작성일: {날짜}
> 기준: docs/design/ai-service-design.md

## 완료 항목

### Pydantic 스키마 (app/application/models.py)
- [ ] SKIP 조건 확인 (설계서 존재 + AI 서비스 필요 판정)
- [ ] 모든 엔드포인트의 요청/응답 모델 정의 (api/ai-*-api.yaml 기준)
- [ ] 필드 검증 규칙 적용 (max_length, constraints 등)
- [ ] 계층 공통 오류(AIServiceError 등) 정의

### LLM 포트·게이트웨이
- [ ] app/application/ports.py에 LanguageModelPort 정의 (Protocol + @abstractmethod, 계약 docstring)
- [ ] app/infrastructure/{provider}_gateway.py가 LanguageModelPort를 명시적으로 상속
- [ ] LangChain init_chat_model 호출이 게이트웨이 안에만 존재
- [ ] LLM_PROVIDER / LLM_MODEL_NAME 환경변수 설정
- [ ] LLM API 키 하드코딩 없음 (.env 관리 확인)
- [ ] LCEL 체인 구성 확인 (프롬프트 → LLM → 파서)

### 프롬프트 템플릿
- [ ] 기능별 system.txt / user.txt 파일 작성 (app/infrastructure/prompt_templates/)
- [ ] 프롬프트 내용이 설계서 프롬프트 설계와 일치
- [ ] Jinja2 또는 LangChain PromptTemplate 로더 구현 (app/infrastructure/prompts.py)
- [ ] 변수 치환 정상 동작 확인

### 비즈니스 로직 (app/application/services.py)
- [ ] 설계서의 모든 기능에 대한 서비스 클래스 구현 (생성자 인자는 포트 타입만)
- [ ] 캐싱 전략 구현 (CachePort + Redis 또는 인메모리 어댑터)
- [ ] 에러 핸들링 및 폴백 응답 구현
- [ ] 토큰 수 제한 적용 (비용 최적화)

### API 진입점 (app/presentation/api.py)
- [ ] 설계서 모든 엔드포인트 구현 (ai-*-api.yaml 기준)
- [ ] create_app(service=None) 구조, 서비스 미주입 시에만 bootstrap 지연 import
- [ ] 라우터 prefix / tags 명세 일치
- [ ] 스트리밍 엔드포인트 구현 (설계서 스트리밍 명시 시)
- [ ] 에러 응답 상태 코드 명세 일치

### 조립 지점 (app/bootstrap.py)
- [ ] 설정 로딩 → 구현체 생성 → 서비스 조립 순서 구현 (골격의 NotImplementedError 제거)
- [ ] 구현체 생성이 bootstrap에만 존재 (서비스·API 내부 생성 없음)

### 계층 구조·DIP (Python 가이드 §7)
- [ ] application·domain에 외부 기술(langchain·langgraph·redis·httpx·openai·mcp 등) import 없음
- [ ] 포트가 app/application/ports.py에만 위치 (infrastructure에 없음)
- [ ] presentation이 infrastructure를 import하지 않음 (bootstrap 경유)
- [ ] domain이 app 내부 다른 계층·외부 기술을 import하지 않음
- [ ] 모든 포트 메서드에 @abstractmethod 적용
- [ ] Python 가이드 §7.1 점검 명령 2종 결과 없음
- [ ] 모듈·공개 클래스·공개 함수·포트 메서드 docstring 작성 (주석 가이드, 명사체)

### 테스트
- [ ] tests/fakes.py: 포트·서비스 모양의 가짜 구현 (호출 기록 포함)
- [ ] 가짜 포트 주입 서비스 단위 테스트 (LLM 오류 폴백, 캐시 적중 시 LLM 미호출 포함)
- [ ] create_app(FakeService()) 표현 계층 테스트 (엔드포인트 성공/실패 케이스)
- [ ] pytest 전체 통과 확인

### 실행 검증
- [ ] python run_api.py 실행 시 모든 엔드포인트 정상 응답
- [ ] docker compose --profile ai up 정상 기동
- [ ] AI_SERVICE_URL 환경변수로 외부 호출 연동 확인

### 스트리밍 (해당 시)
- [ ] LangChain astream() 기반 SSE 스트리밍 구현 (게이트웨이 stream → 서비스 → presentation SSE 변환)

### 멀티턴 대화 (해당 시)
- [ ] 세션 관리 구현 (ConversationStorePort + Redis 또는 인메모리 어댑터)
- [ ] 슬라이딩 윈도우 동작 확인

### RAG 파이프라인 (해당 시)
- [ ] 인덱싱 파이프라인 구현 (Load → Split → Embed → Store, app/infrastructure/rag_indexer.py)
- [ ] 검색 파이프라인 구현 (Dense 또는 하이브리드, RetrieverPort 구현)
- [ ] RAGAS 평가 실행 (Faithfulness, Answer Relevancy)

### Function Calling (해당 시)
- [ ] 도구 정의(app/infrastructure/tools.py) 및 호출 정확성 확인
- [ ] 병렬/순차 호출 패턴 테스트

### LangGraph (해당 시)
- [ ] StateGraph 구성 및 상태 전이 확인 (app/infrastructure/graph.py, {이름}GraphPort 구현)
- [ ] Checkpointer 동작 확인

### MCP (해당 시)
- [ ] MCP Python SDK v2 사용 (MCPServer·Client), v1 API(FastMCP·ClientSession) 미사용
- [ ] `mcp[cli]` 설치 버전이 v2임을 import로 확인하고 의존성에 고정
- [ ] 서버 로그는 표준 logging 사용 (`ctx.info` 등 폐지 예고 로그 헬퍼 미사용)
- [ ] 자체 서버가 app/presentation/mcp_server.py에 위치, 도구·리소스·프롬프트가 application 서비스 호출만 수행
- [ ] 전송 방식이 설계서와 일치 (stdio 또는 streamable-http 단일 /mcp 경로)
- [ ] 무상태 구현 (세션 상태 비의존, 재시도 시 멱등성 고려)
- [ ] Client로 list_tools·call_tool·read_resource·get_prompt 검증 완료
- [ ] 잘못된 입력에서 결과 is_error=True 반환 확인
- [ ] 설계서 해당 기능 구현: 캐시 힌트 / MRTR 보호 키 환경변수(MCP_REQUEST_STATE_KEY) 외부화·만료 시간 /
      변경 알림(notify_resource_updated) / 진행률·로그 / HTTP 토큰 검증기
- [ ] 외부 MCP 서버 호출은 포트 + app/infrastructure/mcp_*_client.py 어댑터, 사용자 세션별 Client 유지
- [ ] 폐지 예고 기능(Sampling·Roots·logging/setLevel·구 HTTP+SSE) 미사용

### 멀티모달 (해당 시)
- [ ] VLM / PDF / STT / TTS 파이프라인 동작 확인 (app/infrastructure/multimodal_*.py, 포트 구현)

### 외부 데이터 소스 (해당 시)
- [ ] 웹검색 도구 연동 확인 (app/infrastructure/external_*.py, 포트 구현)
- [ ] YouTube 트랜스크립트 추출 확인

### 영속화 (해당 시 — 5.8단계 적용)
- [ ] SQLAlchemy 모델 정의 (설계서 스키마와 일치, app/infrastructure/orm_models.py)
- [ ] 리포지토리 포트·어댑터 적용 (서비스가 ORM 모델·세션을 직접 다루지 않음)
- [ ] Alembic 초기 마이그레이션 생성·커밋
- [ ] 통합 테스트에서 (a) API 호출 → (b) DB row 존재 → (c) 다음 조회에서 DB 응답 한 사이클 검증
- [ ] `DATABASE_URL` 환경변수가 `.env.example`에 키 템플릿으로 등록

### 환경 변수 외부화
- [ ] **시크릿**: `Settings` 필수 필드로 강제, 기본값(`"change-me-in-production"` 등) 없음
- [ ] **비즈니스 상수**: 환율·가격·임계값 등이 환경변수 또는 DB 설정 테이블로 외부화 (코드 리터럴 0건)
- [ ] **`/health`**: Redis·DB·LLM 의존성 ping 결과를 응답 본문에 포함 (단순 `{"status": "ok"}` 스텁 금지)
```

---

## 품질 기준

| 항목 | 기준 |
|------|------|
| 엔드포인트 완전성 | `ai-*-api.yaml`의 모든 경로·메서드 구현 |
| 프롬프트 일치 | 설계서 프롬프트 설계 섹션과 내용 동일 |
| LLM API 키 관리 | 코드 내 하드코딩 없음, `.env`로만 관리 |
| 에러 핸들링 | 모든 엔드포인트에 try-except 및 폴백 응답 구현 |
| 테스트 통과 | `pytest tests/ -v` 전체 PASS |
| 캐싱 적용 | 설계서 캐싱 전략 명시 시 Redis 연동 또는 인메모리 캐시 구현 |
| 스트리밍 응답 | 설계서 스트리밍 명시 엔드포인트에 SSE 구현 |
| TODO/FIXME 0건 | `grep -rn "TODO\|FIXME\|HACK" ai-service/` 결과 0건 |
| 서비스 기동 확인 | `python run_api.py` 실행 → `/health` 정상 응답 |
| 핵심 API 실호출 | 최소 1개 핵심 엔드포인트에 `curl` 호출 → 정상 응답(2xx) 확인 |
| 계층 구조 | 설계서 2.7절 구조 일치, 포트는 `application/ports.py`, 외부 기술은 `infrastructure`에만 존재 |
| DIP 점검 | Python 가이드 §7 체크리스트 위반 0건, §7.1 점검 명령 2종 결과 없음 |
| 조립 지점 | 구현체 생성이 `app/bootstrap.py`에만 존재, 서비스 생성자 인자는 포트 타입 |
| docstring | 모듈·공개 클래스·공개 함수·포트 메서드 docstring 존재 (`ruff check --select D100,D101,D102,D103 app` 통과) |
| MCP (해당 시) | SDK v2 `MCPServer`·`Client` 사용, `Client` 검증(list_tools·call_tool·read_resource·get_prompt·is_error) 통과 |
| DB 영속화 (해당 시) | 사용자 단위 누적 데이터가 Redis뿐 아니라 관계형 DB에도 영속화됨 (5.8단계 통합 테스트 통과) |
| 시크릿 외부화 | `Settings` 필수 필드, 기본값 없음. `change-me-in-production` 같은 placeholder 0건 |
| 비즈니스 상수 외부화 | 환율·가격·임계값이 환경변수 또는 DB로 관리 (코드 리터럴 0건) |
| `/health` 의존성 검증 | Redis·DB·LLM ping 결과를 응답에 포함 (`{"status": "ok"}` 스텁 금지) |

---

## 주의사항

- **TODO/FIXME/HACK 금지**: 모든 코드는 완전하게 구현한다. "TODO: 나중에 구현", "FIXME: 임시 처리" 등의 미완성 마커를 남기지 않는다. 구현이 어려운 부분이 있으면 우회하지 말고 근본 원인을 해결한다.

- **런타임 에러 워크어라운드 금지**: 런타임 에러 발생 시 try-except로 삼키거나, 기능을 비활성화하거나, 하드코딩 값으로 대체하는 등의 우회 해결을 금지한다. 반드시 근본 원인을 분석하고 정상 동작하도록 수정한다.

- **서비스 기동 검증 필수**: `pytest` 통과만으로는 완료가 아니다. 실제 서비스를 기동하여 `/health`가 정상 응답을 반환하고, 최소 1개 핵심 API가 동작해야 한다.

- **LLM API 키 하드코딩 금지**: 키는 반드시 `.env`에서 `app/infrastructure/settings.py`의 `Settings` 클래스를 통해 읽고  
  bootstrap이 어댑터에 주입함. `os.environ["OPENAI_API_KEY"]` 직접 호출이나 문자열 리터럴 삽입은 금지됨.

- **테스트 시 LLM 가짜 주입 필수**: 실제 LLM API를 호출하는 테스트는 CI 비용과 속도 문제를 유발함.  
  `tests/fakes.py`의 `FakeLanguageModel`(LanguageModelPort 모양의 가짜)을 서비스에 주입하고,  
  표현 계층은 `create_app(FakeService())`로 테스트함. 프롬프트 품질 검증이 필요한 경우에만 별도 수동 테스트로 수행함.

- **계층 규칙 (Python 가이드 §2, §7)**: 포트는 `application/ports.py`(Protocol + `@abstractmethod`)에만 두고,  
  어댑터는 포트를 명시적으로 상속함. application·domain에서 외부 기술 import, 서비스·API 내부의 구현체 생성,  
  presentation의 infrastructure import가 하나라도 있으면 DIP 위반이므로 수정 후 완료 처리함.

- **Rate Limiting 고려**: LLM API 제공자마다 분당 호출 제한(RPM)이 존재한다. 대량 요청이 예상되는 엔드포인트에는 `slowapi` 등 미들웨어로 Rate Limiting을 적용한다.

- **응답 캐싱 전략**: 동일 입력에 대한 반복 LLM 호출은 비용을 증가시킨다. 입력 해시를 캐시 키로 사용하고 Redis TTL(기본 3600초)로 만료를 관리한다. 실시간성이 필요한 엔드포인트는 캐싱에서 제외한다.

- **설계서 우선**: 이 가이드의 코드 예시는 일반적인 패턴을 보여준다. 설계서(`ai-service-design.md`)에 다른 클래스명, 메서드 시그니처, 프롬프트 구조가 명시된 경우 설계서를 따른다.

- **AI_SERVICE_URL 환경변수**: 다른 마이크로서비스(백엔드 API 등)에서 AI 서비스를 호출할 때 URL을 하드코딩하지 않고 `AI_SERVICE_URL` 환경변수로 관리한다. Docker Compose 내부 네트워크에서는 서비스명을 호스트로 사용한다 (예: `http://{service-name}:8000`).

- **시크릿 기본값 금지**: `service_jwt_secret = "change-me-in-production"`처럼 기본값을 코드에 두지 말 것. `Settings` 클래스에서 필수 필드(`...` 또는 `Field(..., env=...)`)로 지정하여 환경변수 미설정 시 기동 실패하도록 한다. 기본값이 있으면 운영 환경에 placeholder가 그대로 배포될 위험이 있다.

- **건강 체크 실연동**: `/health` 엔드포인트는 `{"status": "ok"}` 스텁 금지. Redis·DB·LLM 의존성 ping을 수행하고 결과를 응답에 포함한다 (예: `{"status": "degraded", "components": {"redis": "ok", "db": "ok", "llm": "degraded"}}`). 의존성 중 하나라도 실패하면 상위 `status`를 `degraded`로 반환한다.

- **가격·환율 외부화**: 토큰당 가격, 통화 환율 등은 환경변수 또는 DB 설정 테이블로 관리한다. 매월 변경 가능성이 있으므로 코드 배포 없이 갱신 가능해야 한다. 코드 리터럴(`cost_usd * 1380`, `groq_cost_per_1k_input = 0.05` 등) 금지.

- **DB 영속화 의무**: 사용자 단위 누적 데이터(피드백·사용량·비용·이력 등)는 Redis 캐시뿐만 아니라 반드시 관계형 DB(SQLAlchemy + PostgreSQL 등)에도 영속화한다. Redis TTL을 90일·1년으로 늘려 영구 저장 흉내내기 금지 (5.8단계 참조).

- **Phase 미루기 금지**: 모듈 docstring·주석에 "Phase 3에서 LLM 연동 완성", "추후 구현" 같은 표기를 남기고 스텁만 두는 것은 금지한다. 본 단계에서 외부 의존성 사용이 설계서에 명시되었다면 실제 클라이언트 코드와 통합 테스트까지 완료한다 (SKILL.md MUST 4번).

- **LangChain 기반 프레임워크**: LLM 호출은 LangChain의 `init_chat_model` 기반 게이트웨이(`LanguageModelPort` 구현)로  
  구현하며, 제공자별 직접 클라이언트 구현은 불필요함. RAG, Function Calling, Agent, LangGraph 등 복합 패턴도  
  LangChain 생태계 내에서 통합하되, LangChain·LangGraph 코드는 `app/infrastructure/`에만 둠.

- **MCP SDK 버전**: MCP는 2026-07-28 개정판·Python SDK v2 기준으로 구현함. v1 API(`FastMCP`, `ClientSession`)와  
  v1 CLI(`mcp dev`, `mcp install`)는 사용하지 않음 (5.5단계 참조).
