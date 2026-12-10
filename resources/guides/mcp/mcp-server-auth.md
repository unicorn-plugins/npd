# MCP 서버 인증 가이드

> 본 가이드는 `skills/mcp/SKILL.md > Phase 2`에서 `mcp-server-dev.md`와 함께 호출됨.

## 목적

MCP 설계서 6장에서 선택한 인증 방식(A·B·C)을 `mcp-server/app/infrastructure/auth.py`로 구현함.  
MCP 서버의 인증 책임은 두 가지로 한정함.
1. **들어오는 요청 검증** (HTTP 전송): `Authorization: Bearer` 토큰의 서명·발급자·대상·만료 확인
2. **백엔드 호출 토큰 공급**: 백엔드 API 호출 시 붙일 토큰 결정

권한 검사(역할·데이터 소유권)는 백엔드가 수행하며 MCP 서버에 중복 구현하지 않음.

---

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| MCP 설계서 | `docs/mcp/mcp-design.md` 6장 | 인증 방식(A·B·C)과 근거 |
| 종합 개발 계획서 | `docs/develop/dev-plan.md` 10-3 | 백엔드 인증 방식(JWT·OAuth2), 역할 |
| 루트 환경변수 | `.env.example` | `JWT_SECRET` 등 백엔드 JWT 설정 이름 |
| 테스트 데이터 명세 | `docs/develop/test-data.md` | 테스트 계정 (방식 A 로그인, 검증용 토큰 발급) |
| API 명세 | `docs/design/api/*.yaml` | 로그인 API 경로·요청·응답의 토큰 필드명 |

---

## 출력 (이 단계 산출물)

| 산출물 | 경로 | 설명 |
|--------|------|------|
| 인증 어댑터 | `mcp-server/app/infrastructure/auth.py` | `build_token_provider()`, `build_auth_options()`, 토큰 검증기 |
| 설정 필드 | `mcp-server/app/config.py` | 방식별 환경변수 필드 추가 |
| 환경변수 예시 | `mcp-server/.env.example` | 방식별 변수 이름 (값 제외) |

---

## 방법론

### 1. MCP 인증·인가 개요 (2026-07-28)

MCP 표준 인증·인가는 **OAuth 2.1**이며 적용 여부는 선택임. MCP 서버는 받은 토큰만 검증하므로  
클라이언트가 어떤 흐름으로 토큰을 받았든 한 서버에 함께 연결 가능함.

| 클라이언트 유형 | 토큰을 받는 흐름 | 실행 위치 | 사용 예 |
|---------------|---------------|---------|--------|
| Public Client (secret 보관 불가) | 인가 코드 + PKCE (사용자 로그인) | 사용자 PC, 브라우저 | Claude Desktop, IDE 플러그인 |
| Confidential Client (secret 보관 가능) | 인가 코드 + PKCE + client secret | 서버(VM·컨테이너) | 사용자가 로그인하는 웹 서비스 |
| Confidential Client | Client Credentials (공식 확장, 사용자 없음) | 서버(VM·컨테이너) | 서비스 간 호출, 배치 작업 |

- **PKCE**: 인가 요청 때 `code_verifier`의 SHA-256 해시(`code_challenge`)를 보내고, 토큰 요청 때 원래 값을 보내  
  가로챈 인가 코드로는 토큰을 받지 못하게 함
- **CIMD**(Client ID Metadata Documents): 앱 정보 문서의 HTTPS 주소를 `client_id`로 사용. 인가 서버가 그 주소에서  
  `client_name`·`redirect_uris`를 읽어 검증함. 신규 연동은 동적 등록(DCR) 대신 CIMD 권장
- **발급자 검증**: 인가 응답에 `iss`가 있으면 클라이언트가 반드시 검증 (RFC 9207)
- PKCE·CIMD·`iss` 검증은 클라이언트와 인가 서버의 책임이며 MCP 서버(리소스 서버)는 토큰 검증만 구현함

### 2. 방식 선택 기준

| 방식 | 전송 | 들어오는 요청 검증 | 백엔드 호출 토큰 | 적합한 경우 |
|------|------|-----------------|---------------|-----------|
| A. 서비스 토큰 | stdio | 없음 (로컬 프로세스) | `.env`의 테스트 계정으로 로그인해 받은 토큰 | 개인 PC 로컬 사용, 실습 |
| B. JWT 전달 | HTTP | 백엔드 JWT 서명·만료 검증 (`JWT_SECRET` 공유) | 클라이언트가 보낸 토큰을 그대로 전달 | 백엔드가 JWT를 발급 (NPD 표준, **권장**) |
| C. OAuth 2.1 | HTTP | 외부 인가 서버 JWKS로 서명·발급자·대상 검증 | 받은 토큰 전달 (백엔드가 같은 인가 서버를 신뢰할 때만) | 조직 SSO, 외부 클라이언트 공개 |

- HTTP 전송에서 인증 없음은 `MCP_HOST=127.0.0.1` 로컬 바인딩 실습에서만 허용
- 방식 C에서 백엔드가 외부 인가 서버 토큰을 신뢰하지 않으면 토큰 교환 설계가 필요하므로 설계서를 재검토함
- 토큰·비밀번호·키는 `.env`에만 기록. 코드·문서·로그·커밋에 값 기록 금지

### 3. 공통 구조

`auth.py`는 `MCP_AUTH_MODE`에 따라 두 함수를 제공함. `bootstrap.py`(`mcp-server-dev.md` 6장)가 호출함.

| 함수 | 반환 | 용도 |
|------|------|------|
| `build_token_provider(settings)` | `async () -> str \| None` | 백엔드 호출 시 붙일 토큰 공급 |
| `build_auth_options(settings)` | `dict` (`token_verifier`, `auth`) 또는 빈 `dict` | `MCPServer` 생성자에 전달할 검증 설정 |

- SDK 규칙: `token_verifier`는 `auth=AuthSettings(...)` 없이 단독 지정 불가
- 요청 처리 중 검증된 토큰은 `mcp.server.auth.middleware.auth_context.get_access_token()`으로 조회함

### 4. 구현

**`mcp-server/.env.example`에 추가** (사용하는 방식만):

```dotenv
# [A] 서비스 토큰 (stdio): 테스트 계정으로 백엔드 로그인
BACKEND_LOGIN_PATH=/api/v1/auth/login
BACKEND_LOGIN_ID=
BACKEND_LOGIN_PASSWORD=
BACKEND_TOKEN_FIELD=accessToken
# [B] JWT 전달 (HTTP): 백엔드와 같은 서명 키
JWT_SECRET=
MCP_AUTH_ISSUER_URL=http://localhost:8081
MCP_RESOURCE_URL=http://localhost:8090/mcp
# [C] OAuth 2.1 (HTTP): 외부 인가 서버
# OAUTH_ISSUER_URL=https://auth.example.com/realms/{realm}
# OAUTH_JWKS_URL=https://auth.example.com/realms/{realm}/protocol/openid-connect/certs
# MCP_RESOURCE_URL=https://mcp.example.com/mcp
```

- 로그인 경로·요청 필드·응답의 토큰 필드명은 API 명세 기준으로 맞춤
- `MCP_RESOURCE_URL`은 클라이언트가 접속하는 MCP 서버 주소(경로 `/mcp` 포함)

**`app/config.py`의 `Settings`에 추가**:

```python
    login_path: str = field(default_factory=lambda: os.getenv("BACKEND_LOGIN_PATH", "/api/v1/auth/login"))
    login_id: str = field(default_factory=lambda: os.getenv("BACKEND_LOGIN_ID", ""))
    login_password: str = field(default_factory=lambda: os.getenv("BACKEND_LOGIN_PASSWORD", ""))
    token_field: str = field(default_factory=lambda: os.getenv("BACKEND_TOKEN_FIELD", "accessToken"))
    jwt_secret: str = field(default_factory=lambda: os.getenv("JWT_SECRET", ""))
    auth_issuer_url: str = field(default_factory=lambda: os.getenv("MCP_AUTH_ISSUER_URL", ""))
    resource_url: str = field(default_factory=lambda: os.getenv("MCP_RESOURCE_URL", ""))
    oauth_issuer_url: str = field(default_factory=lambda: os.getenv("OAUTH_ISSUER_URL", ""))
    oauth_jwks_url: str = field(default_factory=lambda: os.getenv("OAUTH_JWKS_URL", ""))
```

**`app/infrastructure/auth.py`**:

```python
"""인증 어댑터: 백엔드 호출 토큰 공급과 MCP 요청 토큰 검증(MCP_AUTH_MODE별)."""
import time
from collections.abc import Awaitable, Callable
from typing import Any

import anyio.to_thread
import httpx
import jwt
from mcp.server.auth.middleware.auth_context import get_access_token
from mcp.server.auth.provider import AccessToken
from mcp.server.auth.settings import AuthSettings

from app.config import Settings

TokenProvider = Callable[[], Awaitable[str | None]]
HMAC_ALGORITHMS = ["HS256", "HS384", "HS512"]  # 백엔드 키 길이에 따라 HS 계열 중 하나로 서명됨


class ServiceLoginTokenProvider:
    """[A] 테스트 계정으로 백엔드에 로그인해 토큰을 받고, 만료 60초 전에 다시 로그인함."""

    def __init__(self, settings: Settings):
        self._settings = settings
        self._token: str | None = None
        self._expires_at = 0.0

    async def __call__(self) -> str | None:
        if self._token and time.time() < self._expires_at - 60:
            return self._token
        s = self._settings
        async with httpx.AsyncClient(base_url=s.backend_base_url, timeout=s.backend_timeout) as http:
            response = await http.post(s.login_path, json={"username": s.login_id, "password": s.login_password})
        response.raise_for_status()
        self._token = _find_field(response.json(), s.token_field)
        # 서명 검증 없이 만료 시각만 읽음(검증은 백엔드가 수행). exp가 없으면 10분 사용
        claims = jwt.decode(self._token, options={"verify_signature": False})
        self._expires_at = float(claims.get("exp", time.time() + 600))
        return self._token


class BackendJwtVerifier:
    """[B] 백엔드가 발급한 JWT를 같은 비밀 키로 검증함."""

    def __init__(self, secret: str):
        self._secret = secret

    async def verify_token(self, token: str) -> AccessToken | None:
        try:
            claims = jwt.decode(token, self._secret, algorithms=HMAC_ALGORITHMS)
        except jwt.PyJWTError:
            return None  # SDK가 401 응답으로 변환
        return AccessToken(token=token, client_id="mcp-client", scopes=[],
                           subject=str(claims.get("sub", "")), expires_at=claims.get("exp"), claims=claims)


class OAuthJwtVerifier:
    """[C] 외부 인가 서버 토큰을 JWKS 공개키로 검증하고 발급자·대상(MCP 서버 주소)을 확인함."""

    def __init__(self, jwks_url: str, issuer: str, audience: str):
        self._jwks = jwt.PyJWKClient(jwks_url)
        self._issuer = issuer
        self._audience = audience

    async def verify_token(self, token: str) -> AccessToken | None:
        try:
            # JWKS 조회는 동기 HTTP 호출이므로 스레드에서 실행 (공개키는 PyJWKClient가 캐시)
            key = await anyio.to_thread.run_sync(self._jwks.get_signing_key_from_jwt, token)
            claims = jwt.decode(token, key.key, algorithms=["RS256", "ES256"],
                                issuer=self._issuer, audience=self._audience)
        except jwt.PyJWTError:
            return None
        scopes = str(claims.get("scope", "")).split()
        return AccessToken(token=token, client_id=str(claims.get("azp") or claims.get("client_id") or ""),
                           scopes=scopes, subject=str(claims.get("sub", "")), expires_at=claims.get("exp"),
                           resource=self._audience, claims=claims)


async def forward_request_token() -> str | None:
    """[B·C] 현재 MCP 요청에서 검증된 토큰을 백엔드 호출에 그대로 사용함."""
    access = get_access_token()
    return access.token if access else None


def build_token_provider(settings: Settings) -> TokenProvider:
    """인증 방식에 맞는 백엔드 호출 토큰 공급자를 반환함."""
    if settings.auth_mode == "service-token":
        return ServiceLoginTokenProvider(settings)
    return forward_request_token


def build_auth_options(settings: Settings) -> dict[str, Any]:
    """MCPServer에 전달할 토큰 검증 설정을 반환함. 방식 A는 빈 dict(검증 없음)."""
    if settings.auth_mode == "jwt":
        verifier = BackendJwtVerifier(settings.jwt_secret)
        issuer = settings.auth_issuer_url
    elif settings.auth_mode == "oauth":
        verifier = OAuthJwtVerifier(settings.oauth_jwks_url, settings.oauth_issuer_url, settings.resource_url)
        issuer = settings.oauth_issuer_url
    else:
        return {}
    return {
        "token_verifier": verifier,
        "auth": AuthSettings(issuer_url=issuer, resource_server_url=settings.resource_url),
    }


def _find_field(body: Any, name: str) -> str:
    """로그인 응답에서 토큰 필드를 찾음. 응답이 {data: {...}}로 감싸진 경우도 처리함."""
    if isinstance(body, dict):
        if name in body:
            return str(body[name])
        for value in body.values():
            if isinstance(value, dict) and name in value:
                return str(value[name])
    raise ValueError(f"로그인 응답에 {name} 필드가 없음")
```

**방식별 확인 사항**
- A: 로그인 요청 본문 키(`username`·`password`)를 API 명세에 맞춤. 테스트 계정은 `docs/develop/test-data.md` 재사용
- A: stdio 전용임. `MCP_TRANSPORT=streamable-http`와 함께 쓰면 모든 HTTP 사용자가 같은 계정으로 동작하므로 금지
- B: `JWT_SECRET`은 백엔드(`jwt.secret` 또는 `JWT_SECRET`)와 같은 값. 백엔드가 비대칭 키(RS256)를 쓰면  
  `BackendJwtVerifier`를 공개키·`RS256` 검증으로 바꿈
- C: `OAuthJwtVerifier`의 `audience`는 MCP 서버 주소(`MCP_RESOURCE_URL`). 인가 서버에 이 주소를 리소스(audience)로 등록
- 토큰 검증 실패 시 `None` 반환 → SDK가 401 응답. 예외를 그대로 올리지 않음

### 5. 검증용 토큰 준비 (방식 B)

```bash
# 테스트 계정으로 백엔드 로그인 → 응답의 토큰을 환경변수로만 보관 (파일·문서에 기록 금지)
curl -s -X POST http://localhost:8081/api/v1/auth/login -H "Content-Type: application/json" \
  -d '{"username":"{테스트 계정}","password":"{비밀번호}"}'
```

- 받은 토큰은 셸 환경변수 `MCP_TEST_TOKEN`으로만 보관하고 `mcp-server-test.md` 3장 HTTP 검증과 클라이언트 등록에 사용
- 토큰 없이·변조 토큰으로 호출했을 때 거부(401)되는지 함께 확인함

---

## 완료 체크리스트

- [ ] 설계서 6장의 방식만 구현되고 `MCP_AUTH_MODE`로 선택됨
- [ ] HTTP 전송 + 방식 B·C에서 `token_verifier`와 `auth`가 함께 지정됨
- [ ] 토큰 없음·변조 토큰 요청이 거부됨 (HTTP 전송 시)
- [ ] 백엔드 호출에 올바른 토큰이 전달됨 (A: 로그인 토큰, B·C: 요청 토큰)
- [ ] MCP 서버에 권한(역할·소유권) 검사 로직 없음 (백엔드 위임)
- [ ] 토큰·비밀번호·키 값이 코드·문서·로그·커밋에 없음
