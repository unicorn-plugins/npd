# AI 서비스 프로젝트 초기화 가이드

## 목적

종합 개발 계획서를 기반으로 Python/FastAPI 프로젝트를 초기화하고, Layered Architecture(DIP 적용) 계층 구조와  
LangChain 패턴을 적용할 기본 골격을 설정함. 이 단계에서는 비즈니스 로직을 구현하지 않으며,  
실행 가능한 프로젝트 구조 확립에 집중함.  
계층 구조·import 규칙은 `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md`(이하 Python 가이드),  
주석은 `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md`(이하 주석 가이드)를 따름.

---

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 종합 개발 계획서 | `docs/develop/dev-plan.md` | AI 서비스 범위·엔드포인트(섹션 4) |
| AI 서비스 구조 정보 | `docs/develop/dev-plan.md` 섹션 10-4 | 주요 클래스, 의존성 방향, LLM 제공자, 포트 |
| 기술스택 정보 | `docs/develop/dev-plan.md` 섹션 10-5 | Python 버전 |

---

## 출력 (이 단계 산출물)

| 산출물 | 경로 | 설명 |
|--------|------|------|
| 프로젝트 골격 | `{service-name}/` | 설계서 2.7절 Layered(DIP) 디렉토리 구조 |
| 의존성 파일 | `pyproject.toml` 또는 `requirements.txt` | 런타임·개발 의존성 |
| 계층 골격 | `app/domain/`, `app/application/`, `app/infrastructure/`, `app/presentation/` | 계층별 모듈 골격 |
| 설정 로더 | `app/infrastructure/settings.py` | 환경변수 기반 설정 (Pydantic Settings) |
| FastAPI 앱 | `app/presentation/api.py` | `create_app(service=None)` 진입점, `/health` |
| 조립 지점 | `app/bootstrap.py` | 설정 로딩 → 구현체 생성 → 서비스 조립 골격 |
| 실행 스크립트 | `run_api.py` | uvicorn 실행 진입점 (factory 방식) |
| 환경변수 템플릿 | 루트 `.env.example` AI 서비스 섹션 | LLM API 키 등 환경변수 목록 |
| Dockerfile | `Dockerfile` | 로컬 개발용 컨테이너 이미지 |
| Compose 등록 | `docker-compose.yml` | `ai` 프로파일에 서비스 추가 |

---

## SKIP 조건

다음 두 조건 중 하나에 해당하면 이 단계 전체를 건너뛴다.

| 순서 | 조건 | 판단 방법 |
|:----:|------|---------|
| 1 | `docs/design/ai-service-design.md` 파일이 존재하지 않음 | 파일 존재 여부 확인 |
| 2 | 파일은 존재하나 결론이 "AI 서비스 불필요", "해당 없음", "AI 기능 미사용" 중 하나 | 설계서 서두·결론 섹션에서 해당 키워드 검색 |

---

## 방법론

### 1단계: 설계서 분석

설계서에서 아래 항목을 먼저 확인하고 메모한다.

```
[확인 항목]
- service-name: 서비스 디렉토리명 (예: ai-service, recommendation-service)
- Python 버전: `dev-plan.md`의 '10-5. 기술스택 정보' 기준
- 포트: 설계서 또는 아키텍처 명세 기준 (기본 8000)
- LLM 제공자: OpenAI / Anthropic / Google 등 → infrastructure/{provider}_gateway.py 이름 결정
- RAG 여부: infrastructure/rag_*.py 모듈 필요 여부
- Function Calling 여부: infrastructure/tools.py 모듈 필요 여부
- MAS·LangGraph 여부: infrastructure/graph.py 모듈 필요 여부
- MCP 여부: presentation/mcp_server.py(자체 서버), infrastructure/mcp_*_client.py(외부 서버 호출) 필요 여부
- 추가 클라이언트: 벡터 DB, 외부 API 등 → infrastructure 어댑터 모듈로 배치
```

### 2단계: 프로젝트 디렉토리 생성

설계서에서 확인한 `service-name`으로 루트 디렉토리를 생성한다.

```bash
# 프로젝트 루트에서 실행
mkdir -p {service-name}
cd {service-name}
mkdir -p app/domain app/application app/infrastructure app/presentation tests
```

**기본 디렉토리 구조** (설계서 2.7절 구조 기준, Python 가이드 §3):

```
{service-name}/
├── app/
│   ├── __init__.py
│   ├── domain/                    # 순수 업무 규칙 (외부 의존 없음)
│   │   └── __init__.py
│   ├── application/
│   │   ├── __init__.py
│   │   ├── models.py              # 요청·응답·오류 DTO (pydantic)
│   │   ├── ports.py               # LanguageModelPort, CachePort, RetrieverPort 등
│   │   └── services.py            # AI 업무 흐름, 폴백 분기, 멀티턴 대화 흐름
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   ├── {provider}_gateway.py  # LanguageModelPort 구현 (프롬프트 조합·구조화 출력 포함)
│   │   ├── prompts.py             # 프롬프트 템플릿 로더
│   │   ├── cache_repository.py    # CachePort 구현 (AI 응답 캐시)
│   │   └── settings.py            # 환경변수·.env 설정 로딩
│   ├── presentation/
│   │   ├── __init__.py
│   │   └── api.py                 # FastAPI 진입점 — create_app(service=None)
│   └── bootstrap.py               # 구현체 생성·주입 (조립 지점)
├── tests/                         # 가짜 포트 주입 테스트
│   └── __init__.py
├── run_api.py                     # 실행 진입 스크립트 (presentation 또는 bootstrap만 호출)
├── Dockerfile                     # 로컬 개발용 컨테이너 이미지
├── pyproject.toml                 # 의존성 및 프로젝트 메타데이터 (poetry 사용 시)
└── requirements.txt               # 의존성 목록 (pip 사용 시)
```

**설계서에 명시된 경우만 추가하는 모듈** (새 최상위 폴더를 만들지 않고 계층 폴더 안에 파일로 추가):

```
app/
├── infrastructure/
│   ├── rag_*.py                   # RetrieverPort 등 구현: 인덱서·리트리버·임베딩 (설계서 6절 해당 시)
│   ├── tools.py                   # Function Calling 도구 어댑터 (설계서 7절 해당 시)
│   ├── mcp_*_client.py            # 외부 MCP 서버 호출 어댑터 — MCP Client로 포트 구현 (설계서 8절 해당 시)
│   ├── graph.py                   # LangGraph 워크플로우·MAS 에이전트 — {이름}GraphPort 구현 (설계서 9절 해당 시)
│   ├── multimodal_*.py            # VLM/STT/TTS 어댑터 (설계서 11절 해당 시)
│   └── external_*.py              # 외부 데이터 소스 어댑터 (웹검색 등, 설계서 12절 해당 시)
└── presentation/
    └── mcp_server.py              # MCP 서버 진입점 — MCPServer(SDK v2) (설계서 8절 해당 시)
```

- 이 단계에서 생성하는 `.py` 파일은 모듈 docstring(역할 한 줄)만 작성함 (주석 가이드 §2)  
  예: `"""LanguageModelPort, CachePort 등 application 계층 포트 정의."""`
- 실제 포트·서비스·어댑터 구현은 `ai-service-dev.md`에서 수행함
- 파일이 커지면 계층 폴더 안에서 파일을 나누고(예: `application/{기능}_service.py`), 계층 폴더 자체는 새로 만들지 않음

### 3단계: Python 가상환경 설정

**poetry 사용 (권장)**:

```bash
# pyproject.toml 초기화
poetry init --no-interaction \
  --name "{service-name}" \
  --python "^{python-version}"
```

**pip + venv 사용 (대안)**:

```bash
python -m venv .venv
source .venv/bin/activate       # Linux/macOS
# .venv\Scripts\activate        # Windows
```

### 4단계: 의존성 정의 및 설치

설계서에서 확인한 LLM 제공자와 옵션에 따라 의존성을 선택한다.

**기본 의존성 (모든 AI 서비스 공통)**:

```toml
# pyproject.toml — [tool.poetry.dependencies]
python = "^3.11"
fastapi = "^0.115"
uvicorn = {extras = ["standard"], version = "^0.34"}
pydantic = "^2.10"
pydantic-settings = "^2.7"
httpx = "^0.28"
python-dotenv = "^1.0"
```

**LLM 제공자별 의존성 (설계서 기준으로 선택)**:

| 제공자 | 패키지 | LangChain 통합 패키지 |
|--------|--------|----------------------|
| OpenAI | `openai` | `langchain-openai` |
| Anthropic | `anthropic` | `langchain-anthropic` |
| Google Gemini | `google-generativeai` | `langchain-google-genai` |
| Azure OpenAI | `openai` | `langchain-openai` |

**LangChain 기반 의존성**:

```toml
langchain = "^0.3"
langchain-core = "^0.3"
langchain-openai = "^0.3"      # 제공자에 맞춰 교체
langgraph = "^0.2"             # MAS/복합 워크플로우 해당 시
langsmith = "^0.2"             # LangSmith 모니터링 사용 시
```

**RAG 의존성 (설계서 6절 해당 시)**:

```toml
chromadb = "^1.5"              # 벡터 DB (설계서 지정 DB로 교체, 0.x와 API 다름)
bm25s = "^0.3"                 # BM25 색인 (권한 마스크 weight_mask 지원)
kiwipiepy = "^0.25"            # 한국어 형태소 분석 (BM25 토큰화)
langchain-text-splitters = "*" # 청킹 (langchain-core와 같은 계열 버전으로 맞춤)
tiktoken = "*"                 # 청크 크기 토큰 계산
pymupdf = "^2.2"               # PDF 로더 (AGPL: 배포 전 라이선스 확인, 대안 pdfplumber·docling)
pyyaml = "^6.0"                # rag-source/sources.yaml 읽기
# sentence-transformers = "*"  # 리랭크 로컬 실행 시 (설계서에 리랭크가 있을 때만, 모델 약 2GB)
```

- 구현 구조·코드·설정 기준: `{NPD_PLUGIN_DIR}/resources/references/rag-indexing-retrieval.md`(RAG 참조)
- 버전은 작성 시점 기준. 추가 전 context7로 최신 API·버전 확인

**MCP 의존성 (설계서 8절 해당 시)**: MCP Python SDK v2 사용. 설치 패키지·버전은 구현 시 공식 문서로 확인하여 기재  
(v1 전용 설치 방식은 사용하지 않음. 상세는 `ai-service-dev.md` 5.5단계)

**개발 의존성**:

```toml
# [tool.poetry.group.dev.dependencies]
pytest = "^8.0"
pytest-asyncio = "^0.25"
httpx = "^0.28"                # TestClient용 (기본 의존성과 공유)
```

**설치 실행**:

```bash
# poetry
poetry install

# pip
pip install -r requirements.txt
```

### 5단계: 기본 설정 파일 작성

**루트 `.env.example`에 AI 서비스 섹션 추가**:

프로젝트 루트의 `.env.example` 파일에 아래 AI 서비스 관련 환경변수를 추가한다 (이미 `backing-service-setup.md`에서 주석 처리된 섹션이 있으면 주석을 해제하고 값을 채운다):

```dotenv
# ===========================
# AI Service ({service-name})
# ===========================
APP_ENV=development
APP_PORT=8000
LOG_LEVEL=INFO

# LLM 설정 (init_chat_model에서 사용)
LLM_PROVIDER=openai
LLM_MODEL_NAME=gpt-4o
LLM_TEMPERATURE=0.7
LLM_MAX_TOKENS=4096

# LLM API (설계서 LLM 제공자에 맞춰 항목 조정)
OPENAI_API_KEY=your-openai-api-key-here
# ANTHROPIC_API_KEY=your-anthropic-api-key-here
# AZURE_OPENAI_API_KEY=your-azure-key-here
# AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/

# 웹검색 Tool (해당 시)
# TAVILY_API_KEY=your-tavily-api-key-here

# LangSmith (선택)
# LANGCHAIN_TRACING_V2=true
# LANGCHAIN_API_KEY=your-langsmith-key-here
# LANGCHAIN_PROJECT={service-name}

# RAG (해당 시, RAG 참조 6장)
# RAG_SOURCE_DIR=./rag-source
# RAG_INDEX_DIR=./rag-index
# EMBEDDING_MODEL=text-embedding-3-small
# RAG_TOP_K=5
# RAG_SEARCH_MODE=hybrid
# RAG_PSEUDONYM_KEY=your-random-secret-here
```

**`app/infrastructure/settings.py`** (설정 로딩은 infrastructure 계층에 둠, Python 가이드 §5.5):

```python
"""환경변수·.env 기반 AI 서비스 설정 로딩."""
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """AI 서비스 실행 설정. 값은 환경변수 또는 루트 .env에서 읽고, bootstrap이 어댑터에 주입함."""

    model_config = SettingsConfigDict(
        env_file="../.env",  # {service-name}/에서 실행할 때 프로젝트 루트 .env를 읽음
        env_file_encoding="utf-8",
        case_sensitive=False,
    )

    # 앱 설정
    app_env: str = "development"
    app_port: int = 8000
    log_level: str = "INFO"

    # LLM 설정 (init_chat_model에서 사용)
    llm_provider: str = "openai"
    llm_model_name: str = "gpt-4o"
    llm_temperature: float = 0.7
    llm_max_tokens: int = 4096

    # LLM API (설계서 LLM 제공자에 맞춰 필드 조정)
    openai_api_key: str = ""
    # anthropic_api_key: str = ""

    # 웹검색 Tool (해당 시)
    tavily_api_key: str = ""

    # LangSmith (선택)
    langchain_tracing_v2: bool = False
    langchain_api_key: str = ""
    langchain_project: str = ""


@lru_cache(maxsize=1)
def load_settings() -> Settings:
    """설정 객체를 생성해 반환함. 프로세스당 한 번만 읽고 이후에는 같은 객체를 반환함."""
    return Settings()
```

- 모듈 수준 전역 `settings = Settings()`를 두지 않음. 설정은 `app/bootstrap.py`만 `load_settings()`로 읽고  
  필요한 값을 어댑터 생성자에 주입함 (application·presentation은 settings를 import하지 않음)

**`.gitignore`에 추가**:

```
.venv/
__pycache__/
*.pyc
.pytest_cache/
```

### 6단계: FastAPI 앱, 조립 지점, 실행 스크립트 작성

**`app/presentation/api.py`** (Python 가이드 §5.6):

```python
"""AI 서비스 FastAPI 진입점. 요청 변환·서비스 호출·오류 응답만 담당함."""
import os

from fastapi import FastAPI


def create_app(service=None) -> FastAPI:
    """FastAPI 앱을 생성함.

    인자: service는 테스트에서 가짜 서비스를 주입할 때 사용함. None이면 첫 요청 시 bootstrap으로 조립함.
    반환값: /health와 업무 엔드포인트가 등록된 FastAPI 앱임.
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

    # 업무 엔드포인트는 ai-service-dev.md 6단계에서 get_service()로 서비스를 받아 이 함수 안에 등록함
    return app
```

**`app/bootstrap.py`** (조립 지점 골격, Python 가이드 §5.7):

```python
"""구현체 생성·주입을 담당하는 유일한 조립 지점."""
from app.infrastructure.settings import load_settings


def create_service():
    """설정 로딩 → 구현체 생성 → 서비스 조립 순서로 애플리케이션 서비스를 반환함.

    방법: 골격 단계에서는 설정 로딩만 수행함. 어댑터 생성과 서비스 조립은 ai-service-dev.md 조립 단계에서 채움.
    예외: 조립 전에 업무 엔드포인트가 호출되면 NotImplementedError를 발생시킴.
    """
    load_settings()
    raise NotImplementedError("서비스 조립은 ai-service-dev.md 조립 단계에서 구현함")
```

**`run_api.py`** (프로젝트 루트, presentation만 호출):

```python
"""{service-name} API 서버 실행 스크립트."""
import os

import uvicorn

if __name__ == "__main__":
    uvicorn.run(
        "app.presentation.api:create_app",
        factory=True,
        host="0.0.0.0",
        port=int(os.getenv("APP_PORT", "8000")),
    )
```

헬스체크 응답 확인:

```bash
python run_api.py
# 개발 중 자동 재시작이 필요하면: uvicorn app.presentation.api:create_app --factory --port 8000 --reload
curl http://localhost:8000/health
# 기대 응답: {"status":"ok"}
```

### 7단계: Dockerfile 작성 및 docker-compose ai 프로파일 등록

**`Dockerfile`** (로컬 개발용):

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# 의존성 파일 복사 및 설치
COPY pyproject.toml ./
# poetry 사용 시
RUN pip install poetry && \
    poetry config virtualenvs.create false && \
    poetry install --no-root

# pip 사용 시 (위 RUN 블록 대신)
# COPY requirements.txt ./
# RUN pip install --no-cache-dir -r requirements.txt

# 소스 복사 (app/ 패키지, run_api.py 포함)
COPY . .

EXPOSE 8000

# create_app 팩토리를 uvicorn으로 실행 (run_api.py와 같은 진입점)
CMD ["uvicorn", "app.presentation.api:create_app", "--factory", "--host", "0.0.0.0", "--port", "8000"]
```

**`docker-compose.yml`에 ai 프로파일 추가** (기존 파일에 병합):

```yaml
services:
  # 기존 서비스들은 그대로 유지 ...

  {service-name}:
    build:
      context: ./{service-name}
      dockerfile: Dockerfile
    profiles:
      - ai
    ports:
      - "{port}:8000"
    env_file:
      - ./.env
    environment:
      - APP_ENV=development
    # 다른 서비스(DB 등)가 먼저 기동되어야 하는 경우
    # depends_on:
    #   - postgres
    restart: unless-stopped
```

> `{port}`는 `dev-plan.md`의 '10-4. AI 서비스 구조'에서 AI 서비스에 할당된 포트로 교체한다.

### 8단계: 실행 확인

**로컬 직접 실행**:

```bash
cd {service-name}
python run_api.py
```

**Docker Compose ai 프로파일로 실행**:

```bash
docker compose --profile ai up --build
```

**헬스체크 확인**:

```bash
curl http://localhost:{port}/health
# 기대 응답: {"status":"ok"}
```

**계층 규칙 점검** (Python 가이드 §7.1, `{service-name}/`에서 실행, 두 명령 모두 결과가 없어야 통과):

```bash
grep -rnE "^(from|import) (psycopg|langchain|langgraph|httpx|requests|chromadb|bm25s|kiwipiepy|pymupdf|openai|groq)" \
  app/application app/domain
grep -rn "infrastructure" app/presentation app/application app/domain
```

---

## 출력 형식

이 단계 완료 후 아래 체크리스트를 작성하여 `docs/develop/ai-service-env-setup-checklist.md`에 저장한다.

```markdown
# AI 서비스 초기화 체크리스트

> 서비스명: {service-name}
> 작성일: {날짜}
> 기준: docs/design/ai-service-design.md

## 완료 항목
- [ ] SKIP 조건 확인 (설계서 존재 + AI 서비스 필요 판정)
- [ ] 프로젝트 디렉토리 생성 (설계서 2.7절 구조 일치)
- [ ] 계층 폴더 생성 (app/domain, app/application, app/infrastructure, app/presentation, tests)
- [ ] application 골격 생성 (models.py, ports.py, services.py — 모듈 docstring)
- [ ] 가상환경 설정 완료 (poetry 또는 venv)
- [ ] 의존성 정의 및 설치 완료 (pyproject.toml 또는 requirements.txt)
- [ ] 루트 .env.example에 AI 서비스 환경변수 섹션 추가 완료
- [ ] app/infrastructure/settings.py 작성 완료 (Pydantic Settings 기반, load_settings())
- [ ] app/presentation/api.py 작성 완료 (create_app(service=None), bootstrap 지연 import, /health)
- [ ] app/bootstrap.py 존재 확인 (설정 로딩 → 구현체 생성 → 서비스 조립 골격)
- [ ] run_api.py 작성 완료 (uvicorn factory=True)
- [ ] /health 엔드포인트 응답 정상 확인
- [ ] Dockerfile 빌드 성공 (CMD가 app.presentation.api:create_app --factory 실행)
- [ ] docker-compose.yml ai 프로파일에 서비스 등록
- [ ] docker compose --profile ai up으로 기동 확인
- [ ] LLM API 키 하드코딩 없음 (루트 .env 관리 확인)
- [ ] Python 가이드 §7.1 점검 명령 2종 결과 없음 (application·domain 외부 기술 import 없음,
      presentation·application·domain의 infrastructure import 없음)

## RAG 관련 (설계서 6절 해당 시)
- [ ] app/infrastructure/rag_*.py 모듈 생성 (인덱서·리트리버·임베딩 골격, RAG 참조 6장 구조)
- [ ] RAG 의존성 추가 (벡터 DB·BM25·형태소 분석·청킹·로더)
- [ ] `rag-index/`와 실제 문서 `rag-source/`를 `.gitignore`에 추가

## Function Calling 관련 (설계서 7절 해당 시)
- [ ] app/infrastructure/tools.py 모듈 생성

## MCP 관련 (설계서 8절 해당 시)
- [ ] app/presentation/mcp_server.py(자체 서버) 또는 app/infrastructure/mcp_*_client.py(외부 서버 호출) 모듈 생성
- [ ] MCP Python SDK v2 의존성 추가 (패키지·버전은 공식 문서 확인)

## MAS 관련 (설계서 9절 MAS 해당 시)
- [ ] app/infrastructure/graph.py 모듈 생성
- [ ] langgraph 의존성 추가
```

---

## 품질 기준

| 항목 | 기준 |
|------|------|
| FastAPI 앱 구조 | 설계서 2.7절 서비스 구조와 디렉토리 일치 (app/ 4계층 + bootstrap.py + run_api.py) |
| 계층 골격 | `app/domain`, `app/application`, `app/infrastructure`, `app/presentation`, `app/bootstrap.py` 존재 |
| 진입점 | `create_app(service=None)`이 서비스 주입을 허용하고, 미주입 시에만 bootstrap을 지연 import |
| /health 엔드포인트 | `{"status": "ok"}` 응답 정상 반환 |
| DIP 점검 | Python 가이드 §7.1 점검 명령 2종 결과 없음, 포트가 `infrastructure/`에 없음 |
| Dockerfile 빌드 | `docker build` 오류 없이 완료 |
| ai 프로파일 기동 | `docker compose --profile ai up` 서비스 정상 기동 |
| LLM API 키 관리 | 코드 내 하드코딩 없음, 루트 .env로만 관리 |
| .env 버전 관리 | 루트 .gitignore 등록 확인, 루트 .env.example에 AI 서비스 섹션 포함 |
| 의존성 파일 | 설계서 LLM 제공자 반영, LangChain 의존성 포함 |

---

## 주의사항

- **LLM API 키 하드코딩 금지**: 키는 반드시 루트 `.env`에서 관리하고 코드에 직접 기재하지 않는다. 루트 `.env.example`의 AI 서비스 섹션에 키 이름만 포함하고 실제 값은 제외한다.

- **비즈니스 로직 구현 금지**: 이 단계에서는 프로젝트 골격만 설정함.  
  계층 모듈(`application/models.py`, `ports.py`, `services.py`, infrastructure 어댑터 등)에는 모듈 docstring만 두고  
  실제 구현은 `ai-service-dev.md` 단계에서 수행함.

- **계층 규칙 (Python 가이드 §2, §7)**: 아래 항목 중 하나라도 해당하면 DIP 위반이므로 수정 후 완료 처리함  
  - application·domain에 LangChain·httpx·redis·벡터 DB 등 외부 기술 import 존재
  - 포트(Protocol)가 `infrastructure/`에 위치
  - presentation이 infrastructure 구현체·설정을 직접 import (bootstrap 경유가 아님)
  - bootstrap 외 위치에서 구현체 생성

- **새 최상위 폴더 금지**: RAG·도구·MCP·LangGraph·멀티모달·외부 데이터 등 선택 기능은 `rag/`, `tools/`, `agents/` 같은  
  최상위 폴더가 아니라 `app/infrastructure/` 안의 모듈(`rag_*.py`, `tools.py`, `graph.py` 등)로 추가함.

- **docker-compose.yml ai 프로파일**: Dockerfile은 `{service-name}/` 하위에 위치하고, `docker-compose.yml`의 `ai` 프로파일에 등록한다. `backing-service-setup.md`에서 DB 등 외부 의존 서비스가 정의된 경우 `depends_on`으로 연결한다.

- **포트 충돌 방지**: 서비스 포트는 `dev-plan.md`의 '10-4. AI 서비스 구조'에서 AI 서비스에 할당된 포트를 사용한다. 다른 서비스와 겹치지 않도록 확인한다.

- **Python 버전 일치**: `pyproject.toml`의 Python 버전 제약과 `Dockerfile`의 베이스 이미지 버전을 `dev-plan.md`의 '10-5. 기술스택 정보'와 일치시킨다.

- **LangChain 기반 통일**: 모든 AI 서비스는 LangChain의 `init_chat_model`을 사용하여 LLM 제공자를 추상화함.  
  단, `init_chat_model` 등 LangChain 호출은 `app/infrastructure/{provider}_gateway.py` 안에만 두고  
  application은 `LanguageModelPort`만 사용함. 단순 호출이든 복합 패턴(RAG, Function Calling, Agent)이든 동일하게 적용함.

- **설계서 우선**: 이 가이드의 디렉토리 구조와 의존성은 기본 예시다. 실제 `ai-service-design.md`에 다른 구조나 프레임워크가 명시된 경우 설계서를 따른다.
