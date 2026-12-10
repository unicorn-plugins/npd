# MCP 서버 구현 가이드 (Python SDK v2)

> 본 가이드는 `skills/mcp/SKILL.md > Phase 2`에서 호출됨.

## 목적

MCP 설계서(`docs/mcp/mcp-design.md`) 기준으로 백엔드 API를 호출하는 MCP 어댑터 서비스(`mcp-server/`)를 구현함.  
계층 구조는 팀 표준 `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md`(이하 Python 가이드),  
docstring·주석은 `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md`(이하 주석 가이드)를 따름.

**SDK·명세 기준**
- MCP Python SDK v2: 서버 `MCPServer`, 클라이언트 `Client`. 설치 후 확인된 버전을 `requirements.txt`에 고정
- v1 API 사용 금지: `mcp.server.fastmcp.FastMCP`, `ClientSession`(v2에서 import 실패). `initialize()` 호출 없음
- 무상태 요청(2026-07-28): `server/discover`·요청별 `_meta` 처리는 SDK가 담당하므로 별도 구현 불필요
- 폐지 예고 기능 사용 금지: `ctx.info`·`ctx.log`(Logging), Sampling, Roots, 구형 HTTP+SSE 전송
- Python 3.11 이상

---

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| MCP 설계서 | `docs/mcp/mcp-design.md` | 도구·리소스·프롬프트·고급 기능·전송·인증 결정 |
| API 명세 | `docs/design/api/*.yaml` | 호출 경로, 요청·응답 스키마 |
| 인증 가이드 | `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-auth.md` | 설계서 6장 인증 방식 구현 |
| 루트 환경변수 | `.env.example`, `.env` | 백엔드 포트, JWT 설정값 |

---

## 출력 (이 단계 산출물)

| 산출물 | 경로 | 설명 |
|--------|------|------|
| 의존성 | `mcp-server/requirements.txt`, `requirements-dev.txt` | 버전 고정 |
| 설정 | `mcp-server/app/config.py`, `mcp-server/.env.example` | 환경변수 로딩 (값은 `.env`에만) |
| 포트·오류 | `mcp-server/app/application/ports.py`, `errors.py` | `BackendApiPort`, `BackendError` |
| 백엔드 어댑터 | `mcp-server/app/infrastructure/backend_http.py` | httpx 기반 `BackendApiPort` 구현 |
| 인증 어댑터 | `mcp-server/app/infrastructure/auth.py` | 토큰 검증기·토큰 공급자 (`mcp-server-auth.md`) |
| MCP 서버 | `mcp-server/app/presentation/mcp_server.py` | `build_mcp_server()`: 도구·리소스·프롬프트 등록 |
| 조립 지점 | `mcp-server/app/bootstrap.py` | 설정 → 어댑터 → 보안 옵션 → 서버 조립 |
| 실행 스크립트 | `mcp-server/run_mcp.py` | `MCP_TRANSPORT`에 따라 stdio / streamable-http 실행 |
| 사용 안내 | `mcp-server/README.md` | 실행·등록·환경변수 |

---

## 방법론

### 1. 프로젝트 구조

```
mcp-server/
├── app/
│   ├── __init__.py
│   ├── config.py                  # 환경변수 → Settings
│   ├── application/
│   │   ├── __init__.py
│   │   ├── errors.py              # BackendError
│   │   └── ports.py               # BackendApiPort (Protocol)
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   ├── backend_http.py        # httpx 어댑터 (BackendApiPort 구현)
│   │   └── auth.py                # 토큰 검증기·토큰 공급자 (mcp-server-auth.md)
│   ├── presentation/
│   │   ├── __init__.py
│   │   └── mcp_server.py          # MCPServer 도구·리소스·프롬프트 등록
│   └── bootstrap.py               # 조립 지점
├── tests/
│   ├── __init__.py
│   ├── test_mcp_server.py         # 가짜 백엔드 주입, 프로세스 내부 Client 검증
│   └── smoke_client.py            # 실제 서버(stdio/HTTP) 대상 호출 검증
├── run_mcp.py
├── requirements.txt
├── requirements-dev.txt
├── .env.example
└── README.md
```

**계층 규칙** (Python 가이드 §4)
- `presentation/mcp_server.py`는 `BackendApiPort`(application)만 사용. `infrastructure`·`httpx` import 금지
- `httpx`·JWT·`mcp.server.auth`는 `infrastructure/`에서만 import
- 구현체 생성·주입은 `bootstrap.py`에서만 수행 → 테스트에서 가짜 백엔드를 주입 가능

### 2. 환경 구성

```bash
cd mcp-server
python -m venv .venv
# Windows: .venv\Scripts\activate  /  macOS·Linux: source .venv/bin/activate
pip install "mcp[cli]" httpx python-dotenv pytest
python -c "from mcp.server.mcpserver import MCPServer; import importlib.metadata as m; print(m.version('mcp'))"
```

- import 성공으로 v2 확인 후, `pip freeze`로 확인한 실제 설치 버전으로 아래 파일을 작성함

```text
# requirements.txt
mcp[cli]=={확인된 버전}
httpx=={설치된 버전}
python-dotenv=={설치된 버전}
```

```text
# requirements-dev.txt
-r requirements.txt
pytest=={설치된 버전}
```

- `pyjwt`는 `mcp`의 의존성으로 함께 설치됨
- 비동기 테스트는 anyio 내장 pytest 플러그인(`@pytest.mark.anyio`)을 사용하므로 추가 플러그인 불필요

**`mcp-server/.env.example`** (값은 `.env`에만, 커밋 금지):

```dotenv
# 전송: stdio | streamable-http
MCP_TRANSPORT=stdio
MCP_HOST=127.0.0.1
MCP_PORT=8090
# 배포(컨테이너·다중 인스턴스) 시 true (6장)
MCP_STATELESS_HTTP=false
# 백엔드 기본 URL (설계서 1장, 서비스가 여러 개면 서비스별로 추가)
BACKEND_BASE_URL=http://localhost:8081
BACKEND_TIMEOUT_SECONDS=10
# 인증 방식: service-token | jwt | oauth (설계서 6장, mcp-server-auth.md)
MCP_AUTH_MODE=service-token
# MRTR 사용 시 requestState 보호 키 (32바이트 이상, 모든 인스턴스 공유)
# MCP_REQUEST_STATE_KEY=
```

- `MCP_PORT`는 `docs/develop/dev-plan.md` 포트 표와 겹치지 않는 값으로 정함 (기본 8090)
- 인증 관련 변수는 `mcp-server-auth.md`의 방식별 표를 추가함
- `mcp-server/.gitignore`에 `.env`, `.venv/` 추가 (루트 `.gitignore`에 이미 있으면 생략)

### 3. 설정·포트·백엔드 어댑터

**`app/config.py`**:

```python
"""MCP 서버 설정. 모든 값은 환경변수(.env)에서 읽음."""
import os
from dataclasses import dataclass, field
from pathlib import Path

from dotenv import load_dotenv

# 작업 디렉토리와 무관하게 mcp-server/.env를 읽음 (stdio 클라이언트가 다른 경로에서 실행해도 동작)
load_dotenv(Path(__file__).resolve().parent.parent / ".env")


@dataclass(frozen=True)
class Settings:
    """MCP 서버 실행·백엔드 연결·보안 설정."""

    transport: str = field(default_factory=lambda: os.getenv("MCP_TRANSPORT", "stdio"))
    host: str = field(default_factory=lambda: os.getenv("MCP_HOST", "127.0.0.1"))
    port: int = field(default_factory=lambda: int(os.getenv("MCP_PORT", "8090")))
    stateless_http: bool = field(default_factory=lambda: os.getenv("MCP_STATELESS_HTTP", "false").lower() == "true")
    backend_base_url: str = field(default_factory=lambda: os.environ["BACKEND_BASE_URL"])
    backend_timeout: float = field(default_factory=lambda: float(os.getenv("BACKEND_TIMEOUT_SECONDS", "10")))
    auth_mode: str = field(default_factory=lambda: os.getenv("MCP_AUTH_MODE", "service-token"))
    request_state_key: str = field(default_factory=lambda: os.getenv("MCP_REQUEST_STATE_KEY", ""))


def load_settings() -> Settings:
    """환경변수에서 설정을 읽음. 필수 값이 없으면 KeyError로 즉시 실패함."""
    return Settings()
```

- 인증 방식별 필드(`mcp-server-auth.md`)는 같은 형식으로 `Settings`에 추가함

**`app/application/errors.py`**:

```python
"""MCP 서버 업무 오류."""


class BackendError(Exception):
    """백엔드 API 호출 실패. 메시지는 도구 결과(is_error=True)로 클라이언트에 전달됨."""
```

**`app/application/ports.py`**:

```python
"""백엔드 API 호출 계약."""
from abc import abstractmethod
from typing import Any, Protocol


class BackendApiPort(Protocol):
    """MCP 도구가 사용하는 백엔드 REST API 호출 계약."""

    @abstractmethod
    async def get(self, path: str, params: dict[str, Any] | None = None) -> Any:
        """GET 요청 후 JSON 본문을 반환함. 실패 시 BackendError를 발생시킴."""

    @abstractmethod
    async def post(self, path: str, body: dict[str, Any]) -> Any:
        """POST 요청 후 JSON 본문(없으면 None)을 반환함. 실패 시 BackendError를 발생시킴."""

    @abstractmethod
    async def delete(self, path: str) -> Any:
        """DELETE 요청 후 JSON 본문(없으면 None)을 반환함. 실패 시 BackendError를 발생시킴."""
```

- PUT·PATCH가 필요한 도구가 있으면 같은 형식으로 메서드를 추가함

**`app/infrastructure/backend_http.py`**:

```python
"""BackendApiPort 구현: httpx 기반 백엔드 REST 호출 어댑터."""
from collections.abc import Awaitable, Callable
from typing import Any

import httpx

from app.application.errors import BackendError
from app.application.ports import BackendApiPort

TokenProvider = Callable[[], Awaitable[str | None]]


class HttpBackendApi(BackendApiPort):
    """백엔드 API를 호출하고 오류 응답을 BackendError로 변환함.

    token_provider가 돌려준 토큰을 Authorization 헤더로 전달함(인증 방식은 mcp-server-auth.md).
    transport는 테스트에서 httpx.MockTransport를 주입할 때만 사용함.
    """

    def __init__(self, base_url: str, timeout: float, token_provider: TokenProvider,
                 transport: httpx.AsyncBaseTransport | None = None):
        self._http = httpx.AsyncClient(base_url=base_url, timeout=timeout, transport=transport)
        self._token_provider = token_provider

    async def _request(self, method: str, path: str, **kwargs: Any) -> Any:
        """공통 요청 처리. 4xx·5xx·연결 실패를 BackendError로 변환함."""
        headers = {}
        token = await self._token_provider()
        if token:
            headers["Authorization"] = f"Bearer {token}"
        try:
            response = await self._http.request(method, path, headers=headers, **kwargs)
        except httpx.HTTPError as exc:
            raise BackendError(f"백엔드 연결 실패: {type(exc).__name__}") from exc
        if response.status_code >= 400:
            raise BackendError(f"백엔드 오류 {response.status_code}: {_error_message(response)}")
        return response.json() if response.content else None

    async def get(self, path: str, params: dict[str, Any] | None = None) -> Any:
        return await self._request("GET", path, params=params)

    async def post(self, path: str, body: dict[str, Any]) -> Any:
        return await self._request("POST", path, json=body)

    async def delete(self, path: str) -> Any:
        return await self._request("DELETE", path)


def _error_message(response: httpx.Response) -> str:
    """백엔드 오류 응답에서 사용자에게 보여줄 메시지만 추출함(스택트레이스·내부 정보 제외)."""
    try:
        body = response.json()
    except ValueError:
        return response.reason_phrase
    if isinstance(body, dict):
        return str(body.get("message") or body.get("detail") or response.reason_phrase)[:200]
    return response.reason_phrase
```

- 백엔드 오류 응답 형식(`message`·`detail` 키)은 API 명세의 오류 스키마에 맞춰 조정함
- 백엔드 서비스가 여러 개면 서비스별 `HttpBackendApi` 인스턴스를 만들어 `build_mcp_server`에 각각 주입함

### 4. MCP 서버 (도구·리소스·프롬프트)

설계서 2~4장 표를 그대로 코드로 옮김. 아래는 예약 서비스 예시이며 이름·경로·스키마는 설계서 기준으로 바꿈.

**`app/presentation/mcp_server.py`**:

```python
"""MCP 서버 진입점. 도구·리소스·프롬프트는 BackendApiPort 호출만 수행함."""
from typing import Annotated, Any

from pydantic import BaseModel, Field
from starlette.requests import Request
from starlette.responses import JSONResponse

from mcp.server import CacheHint
from mcp.server.mcpserver import (
    AcceptedElicitation,
    Context,
    Elicit,
    ElicitationResult,
    MCPServer,
    Resolve,
)

from app.application.ports import BackendApiPort

SUMMARY_URI = "reservation://me/summary"


class Reservation(BaseModel):
    """예약 요약 (API 명세 ReservationResponse 중 에이전트에 필요한 필드만)."""

    id: int
    title: str
    status: str
    reserved_at: str


class ReservationPage(BaseModel):
    """예약 목록 페이지."""

    items: list[Reservation]
    total: int


class CancelConfirm(BaseModel):
    """예약 취소 확인 입력 (MRTR 질문 스키마)."""

    confirm: bool = Field(description="취소를 진행하려면 true")


async def ask_cancel_confirm(reservation_id: int) -> Elicit[CancelConfirm]:
    """취소 전 사용자 확인 질문을 만듦.

    인자: reservation_id는 도구 인자를 이름으로 받은 값임.
    반환값: Elicit 표시. SDK가 input_required 응답으로 바꿔 클라이언트에 질문함.
    """
    return Elicit(f"예약 {reservation_id}을(를) 취소할까요?", CancelConfirm)


def build_mcp_server(backend: BackendApiPort, **server_options: Any) -> MCPServer:
    """MCP 서버를 생성하고 도구·리소스·프롬프트를 등록함.

    인자: backend는 백엔드 API 포트(테스트에서는 가짜 구현)임.
          server_options는 bootstrap이 넘기는 보안 설정(token_verifier, auth, request_state_security)임.
    반환값: 실행 전 MCPServer임. 실행(전송 방식 선택)은 run_mcp.py가 담당함.
    """
    mcp = MCPServer(
        "{root}-mcp",
        instructions="{서비스 한 줄 설명}. 목록은 search_* 도구로 조회하고 변경은 사용자 확인 후 실행됨",
        # 캐시 힌트 (설계서 5장): 공통 목록은 public, 사용자별 읽기는 private
        cache_hints={
            "tools/list": CacheHint(ttl_ms=60_000, scope="public"),
            "resources/read": CacheHint(ttl_ms=5_000, scope="private"),
        },
        **server_options,
    )

    @mcp.custom_route("/health", methods=["GET"])
    async def health(request: Request) -> JSONResponse:
        """컨테이너·K8s 헬스체크(HTTP 전송 전용). custom_route는 인증을 적용하지 않음."""
        return JSONResponse({"status": "UP"})

    @mcp.tool()
    async def search_reservations(keyword: str = "", page: int = 0, size: int = 20) -> ReservationPage:
        """키워드로 로그인 사용자의 예약 목록을 검색함.

        인자: keyword는 제목 검색어(빈 값이면 전체), page는 0부터 시작하는 페이지 번호,
              size는 페이지 크기(1~100)임.
        반환값: 예약 목록과 전체 건수임.
        """
        if page < 0 or not 1 <= size <= 100:
            # 도구 예외는 결과의 is_error=True(HTTP 200)로 전달되고 백엔드는 호출하지 않음
            raise ValueError("page는 0 이상, size는 1에서 100 사이여야 함")
        data = await backend.get("/api/v1/reservations", params={"keyword": keyword, "page": page, "size": size})
        return ReservationPage(items=data["items"], total=data["total"])

    @mcp.tool()
    async def cancel_reservation(
        reservation_id: int,
        confirm: Annotated[ElicitationResult[CancelConfirm], Resolve(ask_cancel_confirm)],
        ctx: Context,
    ) -> str:
        """예약을 취소함. 실행 전 사용자 확인을 받음(파괴적 도구).

        인자: reservation_id는 취소할 예약 ID임. confirm은 SDK가 사용자 답으로 채우며 LLM 입력이 아님.
        반환값: 처리 결과 문장임.
        """
        if not isinstance(confirm, AcceptedElicitation) or not confirm.data.confirm:
            return "사용자가 승인하지 않아 취소하지 않았음"
        await backend.delete(f"/api/v1/reservations/{reservation_id}")
        await ctx.notify_resource_updated(SUMMARY_URI)  # 변경 알림 (설계서 5장 해당 시)
        return f"예약 {reservation_id} 취소 완료"

    @mcp.resource(SUMMARY_URI)
    async def my_reservation_summary() -> str:
        """로그인 사용자의 예약 현황 요약을 반환함."""
        data = await backend.get("/api/v1/reservations/me/summary")
        return f"전체 {data['total']}건, 예정 {data['upcoming']}건"

    @mcp.prompt()
    def monthly_reservation_report(month: str) -> str:
        """월간 예약 현황 보고서 작성 프롬프트를 생성함.

        인자: month는 보고 월(YYYY-MM)임.
        """
        return (
            f"{month} 예약 현황 보고서를 작성해 주세요.\n"
            "search_reservations 도구로 목록을 조회하고 상태별 건수와 특이사항을 정리해 주세요."
        )

    return mcp
```

**작성 규칙**
- docstring은 주석 가이드 형식(명사체, `인자:`·`반환값:`)으로 작성. 도구 설명·입력 스키마가 여기서 자동 생성됨
- `Resolve`로 채우는 인자(`confirm`)와 `ctx`는 입력 스키마에서 제외됨 → LLM은 `reservation_id`만 채움
- 도구 정의 순서를 설계서 2장 표 순서와 같게 유지 → `tools/list` 정렬 순서 일정
- 입력 검증 실패·백엔드 오류는 예외로 발생시킴 → 클라이언트는 `is_error=True` 결과로 받고 계속 진행
- 사용자 ID·테넌트 ID를 도구 인자로 받지 않음 (토큰으로 백엔드가 판별)
- 반환 모델은 API 응답에서 에이전트에 필요한 필드만 담음. pydantic 모델 반환 시 `structured_content`가 생성되고,  
  `dict` 반환은 텍스트(JSON 문자열)로만 전달되므로 목록·상세는 모델로 반환함
- 쓰기 도구는 무상태 재시도에 대비해 멱등성을 고려함 (같은 요청이 두 번 와도 결과가 같도록 백엔드 API 선택)
- `ctx.info`·`ctx.log`는 폐지 예고(SEP-2577)이므로 사용하지 않음. 서버 로그는 `logging` 모듈(stderr)로 기록

### 5. 고급 기능 (설계서 5장에 있는 것만)

| 기능 | 구현 방법 |
|------|----------|
| MRTR 사용자 확인 | 4장 `cancel_reservation` 패턴: 질문 함수가 `Elicit(문구, 스키마)` 반환, 도구 인자는 `Annotated[..., Resolve(질문 함수)]` |
| MRTR 단계 질문 | 질문 함수가 앞 질문 결과를 `Annotated[모델, Resolve(앞 질문 함수)]` 인자로 받아 다음 질문 생성 |
| 거절·취소 분기 | 인자 타입을 `ElicitationResult[모델]`로 두고 `AcceptedElicitation` 여부로 분기. 모델 타입만 쓰면 거절 시 `is_error=True` |
| 변경 알림 | 리소스를 바꾸는 도구에서 `await ctx.notify_resource_updated(URI)`, 도구 목록 변경 시 `await ctx.notify_tools_changed()` |
| 진행률 | `await ctx.report_progress(현재, 전체, 메시지)`. 클라이언트가 해당 호출에 `progress_callback`을 준 경우에만 전송됨 |
| 캐시 힌트 | `MCPServer(cache_hints={메서드: CacheHint(ttl_ms=..., scope=...)})` |

**MRTR requestState 보호**
- `requestState`는 클라이언트를 거쳐 돌아오므로 SDK가 서명·암호화(AES-256-GCM)·만료로 보호함
- 보호 키를 지정하지 않으면 프로세스 한정 임시 키 사용 → 서버 재시작·다중 인스턴스에서 재요청이 거부됨
- HTTP 전송이거나 인스턴스가 2개 이상이면 `MCP_REQUEST_STATE_KEY`(32바이트 이상)를 지정하고 모든 인스턴스가 공유
- 키 생성: `python -c "import secrets; print(secrets.token_urlsafe(32))"` → `.env`에만 기록

### 6. 조립 지점과 실행 스크립트

**`app/bootstrap.py`**:

```python
"""조립 지점: 설정 → 인증 어댑터 → 백엔드 어댑터 → 보안 옵션 → MCP 서버."""
import logging
import sys
from typing import Any

from mcp.server.mcpserver import MCPServer, RequestStateSecurity

from app.config import Settings, load_settings
from app.infrastructure.auth import build_auth_options, build_token_provider
from app.infrastructure.backend_http import HttpBackendApi
from app.presentation.mcp_server import build_mcp_server


def configure_logging() -> None:
    """로그를 stderr로만 출력함(stdio 전송에서 stdout은 프로토콜 전용)."""
    logging.basicConfig(stream=sys.stderr, level=logging.INFO,
                        format="%(asctime)s %(levelname)s %(name)s - %(message)s")
    logging.getLogger("httpx").setLevel(logging.WARNING)


def create_mcp_server(settings: Settings | None = None) -> MCPServer:
    """설정에 따라 어댑터와 보안 옵션을 만들어 MCP 서버를 조립함."""
    settings = settings or load_settings()
    backend = HttpBackendApi(settings.backend_base_url, settings.backend_timeout,
                             token_provider=build_token_provider(settings))
    server_options: dict[str, Any] = dict(build_auth_options(settings))  # token_verifier, auth (HTTP 인증 시)
    if settings.request_state_key:  # MRTR 사용 시 (설계서 5장)
        server_options["request_state_security"] = RequestStateSecurity(keys=[settings.request_state_key])
    return build_mcp_server(backend, **server_options)
```

- `build_token_provider`·`build_auth_options`는 `mcp-server-auth.md` 방식별 구현을 사용함

**`run_mcp.py`** (bootstrap만 호출):

```python
"""MCP 서버 실행 스크립트. MCP_TRANSPORT로 stdio / streamable-http를 선택함."""
from app.bootstrap import configure_logging, create_mcp_server
from app.config import load_settings

if __name__ == "__main__":
    configure_logging()
    settings = load_settings()
    server = create_mcp_server(settings)
    if settings.transport == "stdio":
        server.run(transport="stdio")  # 클라이언트가 이 프로세스를 실행하고 stdin/stdout으로 통신
    else:
        server.run(
            transport="streamable-http",
            host=settings.host,
            port=settings.port,
            streamable_http_path="/mcp",  # 모든 메시지가 이 한 주소로 POST됨
            stateless_http=settings.stateless_http,  # 배포(다중 인스턴스) 시 true
        )
```

**바인딩 주소와 인스턴스 규칙**
- `MCP_HOST=127.0.0.1`(로컬 기본값)이면 SDK가 DNS 리바인딩 보호를 자동으로 켜서 Host 헤더가 `localhost`·`127.0.0.1`인  
  요청만 받음 → 리버스 프록시(nginx·Ingress) 뒤에서는 요청이 거부됨
- 컨테이너 배포 시 `MCP_HOST=0.0.0.0`, `MCP_STATELESS_HTTP=true`로 실행하고 앞단에 HTTPS 프록시를 둠 (인증 방식 B·C 필수).  
  `stateless_http=true`면 서버 메모리에 연결 상태를 두지 않으므로 인스턴스를 여러 개로 늘려도 동작함
- 배포 절차는 `{NPD_PLUGIN_DIR}/resources/guides/mcp/mcp-server-deploy.md` 참조

### 7. README 작성

`mcp-server/README.md`에 아래 항목을 명사체로 작성함.
- 개요: 노출 도구·리소스·프롬프트 표 (설계서 2~4장 요약)
- 실행: 가상환경·설치·`python run_mcp.py` (stdio / streamable-http)
- 환경변수: 이름·설명·예시 (값 제외)
- 클라이언트 등록: Claude Code·Codex 등록 방법 (`mcp-server-test.md` 4장 결과)
- 테스트: `pytest`, `python tests/smoke_client.py`

---

## 완료 체크리스트

- [ ] `from mcp.server.mcpserver import MCPServer` import 성공, `requirements.txt`에 버전 고정
- [ ] 설계서 2~4장의 도구·리소스·프롬프트가 모두 등록되고 이름·순서가 설계서와 일치
- [ ] `presentation`에서 `httpx`·`app.infrastructure` import 0건  
  (`grep -rn "httpx\|app.infrastructure" mcp-server/app/presentation/`)
- [ ] v1·폐지 예고 API 사용 0건 (`grep -rnE "fastmcp|ClientSession|ctx\.(info|log|debug|warning|error)\(" mcp-server/app/`)
- [ ] URL·포트·토큰·키 하드코딩 0건 (모두 `.env`·`Settings`)
- [ ] `app/` 하위 stdout 출력(`print`) 0건 (`grep -rn "print(" mcp-server/app/`)
- [ ] MRTR 사용 시 `MCP_REQUEST_STATE_KEY` 외부화
- [ ] HTTP 전송 시 `GET /health` 200 (배포 헬스체크용, 인증 없이 응답)
- [ ] `mcp-server/README.md` 작성
