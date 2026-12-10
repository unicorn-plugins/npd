# MCP 서버 검증·등록 가이드

> 본 가이드는 `skills/mcp/SKILL.md > Phase 3`(테스트)과 `Phase 4`(클라이언트 등록·결과서)에서 호출됨.

## 목적

구현한 MCP 서버(`mcp-server/`)를 세 단계로 검증하고 MCP 클라이언트에 등록함.
1. **단위 검증**: 가짜 백엔드를 주입한 서버에 프로세스 내부 `Client`로 연결 (`pytest`)
2. **연동 검증**: 실제 백엔드를 켠 상태에서 stdio·HTTP 전송으로 설계서 8장 시나리오 실행
3. **클라이언트 등록**: Claude Code(필수)·Codex(선택)에 등록하고 실제 호출 확인

Inspector·`mcp dev` CLI 대신 SDK v2 `Client` 기반 스크립트로 검증함 (2026-07-28 무상태 요청 기준).

---

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| MCP 설계서 | `docs/mcp/mcp-design.md` | 2~4장 기능 목록, 8장 검증 시나리오, 6장 전송·인증 |
| MCP 서버 | `mcp-server/` | 검증 대상 |
| 테스트 데이터 | `docs/develop/test-data.md`, `test-data/load.py` | 테스트 계정·데이터 적재 |
| 실행 프로파일 | `.run/*.run.xml` 또는 `docs/develop/` 실행 안내 | 백킹서비스·백엔드 기동 |

---

## 출력 (이 단계 산출물)

| 산출물 | 경로 | 설명 |
|--------|------|------|
| 단위 테스트 | `mcp-server/tests/test_mcp_server.py` | 등록·입력 검증·오류·MRTR·리소스·프롬프트 |
| 연동 스모크 스크립트 | `mcp-server/tests/smoke_client.py` | 실제 서버 대상 시나리오 실행 |
| 클라이언트 등록 | `.mcp.json` (프로젝트 루트) | Claude Code 프로젝트 범위 등록 (시크릿 값 없음) |
| 검증 결과서 | `docs/mcp/mcp-test-result.md` | 단위·연동·등록 결과, 미검증 항목 |

---

## 방법론

### 1. 단위 검증 (가짜 백엔드 + 프로세스 내부 연결)

`Client`는 `MCPServer` 객체를 받으면 포트·프로세스 없이 내부에서 연결함.  
가짜 백엔드가 호출 기록을 남기게 해 "검증 실패 시 백엔드를 호출하지 않음"까지 확인함.

**`mcp-server/tests/test_mcp_server.py`** (설계서 2~4장 기준으로 도구별 테스트 추가):

```python
"""MCP 서버 도구·리소스·프롬프트 등록과 오류·MRTR 처리 검증."""
import pytest
from mcp import Client

from app.application.errors import BackendError
from app.presentation.mcp_server import build_mcp_server

pytestmark = pytest.mark.anyio


class FakeBackend:
    """BackendApiPort 모양의 가짜. 호출 기록을 남기고 경로별 고정 응답을 반환함."""

    def __init__(self, responses: dict[tuple[str, str], object]):
        self.responses = responses
        self.calls: list[tuple[str, str]] = []

    async def _handle(self, method: str, path: str):
        self.calls.append((method, path))
        result = self.responses.get((method, path))
        if isinstance(result, Exception):
            raise result
        return result

    async def get(self, path, params=None):
        return await self._handle("GET", path)

    async def post(self, path, body):
        return await self._handle("POST", path)

    async def delete(self, path):
        return await self._handle("DELETE", path)


def answers(*replies):
    """MRTR 질문에 순서대로 답하는 elicitation 콜백. None이면 거절(decline)."""
    queue = list(replies)

    async def on_elicit(context, params):
        reply = queue.pop(0)
        if reply is None:
            return {"action": "decline"}
        return {"action": "accept", "content": reply}

    return on_elicit


@pytest.fixture
def backend():
    return FakeBackend({
        ("GET", "/api/v1/reservations"): {"items": [
            {"id": 1, "title": "회의실 A", "status": "RESERVED", "reserved_at": "2026-12-01T10:00"}], "total": 1},
        ("GET", "/api/v1/reservations/me/summary"): {"total": 3, "upcoming": 1},
        ("DELETE", "/api/v1/reservations/1"): None,
        ("DELETE", "/api/v1/reservations/404"): BackendError("백엔드 오류 404: 예약 없음"),
    })


async def test_registered_capabilities(backend):
    async with Client(build_mcp_server(backend)) as client:
        tools = [t.name for t in (await client.list_tools()).tools]
        assert tools == ["search_reservations", "cancel_reservation"]  # 설계서 2장 순서
        cancel = next(t for t in (await client.list_tools()).tools if t.name == "cancel_reservation")
        assert list(cancel.input_schema["properties"]) == ["reservation_id"]  # Resolve 인자는 스키마 제외
        assert [p.name for p in (await client.list_prompts()).prompts] == ["monthly_reservation_report"]


async def test_search_returns_structured_content(backend):
    async with Client(build_mcp_server(backend)) as client:
        result = await client.call_tool("search_reservations", {"keyword": "회의"})
    assert not result.is_error
    assert result.structured_content["total"] == 1


async def test_invalid_input_rejected_before_backend(backend):
    async with Client(build_mcp_server(backend)) as client:
        result = await client.call_tool("search_reservations", {"size": 500})
    assert result.is_error
    assert backend.calls == []  # 범위 밖 입력은 백엔드를 호출하지 않음


async def test_backend_error_is_tool_error(backend):
    async with Client(build_mcp_server(backend), elicitation_callback=answers({"confirm": True})) as client:
        result = await client.call_tool("cancel_reservation", {"reservation_id": 404})
    assert result.is_error
    assert "404" in result.content[0].text


async def test_mrtr_accept_then_cancel(backend):
    async with Client(build_mcp_server(backend), elicitation_callback=answers({"confirm": True})) as client:
        result = await client.call_tool("cancel_reservation", {"reservation_id": 1})
    assert not result.is_error
    assert ("DELETE", "/api/v1/reservations/1") in backend.calls


async def test_mrtr_decline_does_not_call_backend(backend):
    async with Client(build_mcp_server(backend), elicitation_callback=answers(None)) as client:
        result = await client.call_tool("cancel_reservation", {"reservation_id": 1})
    assert not result.is_error
    assert ("DELETE", "/api/v1/reservations/1") not in backend.calls


async def test_resource_and_prompt(backend):
    async with Client(build_mcp_server(backend)) as client:
        resource = await client.read_resource("reservation://me/summary")
        prompt = await client.get_prompt("monthly_reservation_report", arguments={"month": "2026-12"})
    assert "3건" in resource.contents[0].text
    assert "search_reservations" in prompt.messages[0].content.text
```

```bash
cd mcp-server
python -m pytest -q
```

**필수 테스트 범위**
- 등록: 도구 이름·순서, 프롬프트·리소스 목록이 설계서와 일치, `Resolve` 인자가 입력 스키마에 없음
- 도구별 정상 호출 1건 이상 + 입력 검증 실패 1건 이상(`is_error=True`, 백엔드 미호출)
- 백엔드 오류(4xx·5xx·연결 실패)가 `is_error=True`로 전달되고 내부 정보(스택트레이스)가 노출되지 않음
- MRTR 적용 도구: 수락 시 실행, 거절·취소 시 백엔드 미호출
- 인증 방식 B·C: `auth.py`의 검증기가 정상 토큰은 `AccessToken`, 변조·만료 토큰은 `None` 반환

### 2. 연동 검증 (실제 백엔드)

**사전 준비**
1. 백킹서비스·백엔드 기동 (`develop` 실행 프로파일 기준), 테스트 데이터 적재 (`python test-data/load.py`)
2. `mcp-server/.env` 작성 (`.env.example` 기준, 값은 사용자 확인 후 입력)
3. 방식 B·C: `mcp-server-auth.md` 5장으로 검증용 토큰을 받아 셸 환경변수 `MCP_TEST_TOKEN`에만 보관

**`mcp-server/tests/smoke_client.py`**:

```python
"""실제 MCP 서버(stdio 또는 HTTP)에 접속해 설계서 8장 시나리오를 실행함.

사용: python tests/smoke_client.py stdio
      python tests/smoke_client.py http [URL]   (토큰은 환경변수 MCP_TEST_TOKEN)
"""
import os
import sys
from pathlib import Path

import anyio
import httpx2
from mcp import Client, StdioServerParameters
from mcp.client.stdio import stdio_client
from mcp.client.streamable_http import streamable_http_client

ROOT = Path(__file__).resolve().parent.parent

# 설계서 8장 시나리오: (ID, 도구, 인자, is_error 기대값)
SCENARIOS = [
    ("MCP-01", "search_reservations", {"keyword": ""}, False),
    ("MCP-02", "search_reservations", {"size": 500}, True),
]


async def on_elicit(context, params):
    """MRTR 질문을 콘솔에 보여주고 자동 수락함(파괴적 도구는 스모크 대상에서 제외 권장)."""
    print(f"  [MRTR] {params.message} -> accept", file=sys.stderr)
    return {"action": "accept", "content": {"confirm": True}}


async def run(client: Client) -> int:
    print("tools    :", [t.name for t in (await client.list_tools()).tools])
    print("resources:", [str(r.uri) for r in (await client.list_resources()).resources])
    print("prompts  :", [p.name for p in (await client.list_prompts()).prompts])
    failed = 0
    for sid, tool, args, expect_error in SCENARIOS:
        result = await client.call_tool(tool, args)
        ok = result.is_error == expect_error
        failed += 0 if ok else 1
        text = result.content[0].text if result.content else ""
        print(f"{sid} {'PASS' if ok else 'FAIL'} {tool}({args}) is_error={result.is_error} {text[:120]}")
    return failed


async def main() -> int:
    mode = sys.argv[1] if len(sys.argv) > 1 else "stdio"
    if mode == "stdio":
        params = StdioServerParameters(command=sys.executable, args=[str(ROOT / "run_mcp.py")],
                                       env={**os.environ, "MCP_TRANSPORT": "stdio"}, cwd=str(ROOT))
        # StdioServerParameters는 stdio_client(...)로 감싸서 전달 (Client에 직접 넘기면 TypeError)
        async with Client(stdio_client(params), elicitation_callback=on_elicit) as client:
            return await run(client)
    url = sys.argv[2] if len(sys.argv) > 2 else "http://127.0.0.1:8090/mcp"
    token = os.getenv("MCP_TEST_TOKEN", "")
    headers = {"Authorization": f"Bearer {token}"} if token else {}
    async with httpx2.AsyncClient(headers=headers) as http:
        async with Client(streamable_http_client(url, http_client=http), elicitation_callback=on_elicit) as client:
            return await run(client)


if __name__ == "__main__":
    sys.exit(1 if anyio.run(main) else 0)
```

- `SCENARIOS`를 설계서 8장 전체로 채움. 파괴적 도구는 테스트 데이터 전용 대상(ID)이 있을 때만 포함
- 실행 결과의 PASS/FAIL을 결과서 2장에 기록함

```bash
cd mcp-server
# stdio: 클라이언트가 서버를 자식 프로세스로 실행 (서버를 따로 켜지 않음)
python tests/smoke_client.py stdio
# HTTP: 터미널 A에서 서버 기동 후 터미널 B에서 실행
MCP_TRANSPORT=streamable-http python run_mcp.py          # 터미널 A (Windows: set MCP_TRANSPORT=... 후 실행)
python tests/smoke_client.py http http://127.0.0.1:8090/mcp   # 터미널 B
```

**HTTP 전송 추가 확인**
- 서버 로그에서 모든 메시지가 `POST /mcp` 한 주소로 들어오는지 확인 (요청마다 독립된 POST, 세션 ID 없음)
- 방식 B·C: `MCP_TEST_TOKEN` 없이 실행 → 연결 실패(401), 변조 토큰 → 401
- 백엔드 접근 로그에 MCP 요청 사용자의 토큰으로 호출된 기록이 있는지 확인 (방식 B·C)

### 3. 실패 처리

| 증상 | 원인 | 조치 |
|------|------|------|
| `ModuleNotFoundError: mcp.server.fastmcp` | v1 코드 | `mcp.server.mcpserver.MCPServer`로 변경 |
| stdio 연결 직후 종료·JSON 파싱 오류 | stdout에 로그·`print` 출력 | `configure_logging()`(stderr) 사용, `print` 제거 |
| `KeyError: 'BACKEND_BASE_URL'` | `.env` 미작성 또는 다른 경로 | `mcp-server/.env` 작성 (`config.py`가 이 경로를 읽음) |
| 모든 도구가 `백엔드 오류 401` | 백엔드 호출 토큰 없음·만료 | 방식 A 로그인 정보, 방식 B·C 요청 토큰 확인 |
| MRTR 재요청이 거부됨 | 서버 재시작·다중 인스턴스에서 임시 키 사용 | `MCP_REQUEST_STATE_KEY` 지정·공유 |
| 도구 목록에 인자가 예상과 다름 | 타입 힌트·기본값 누락 | 타입 힌트·docstring 수정 (스키마 자동 생성) |

- 연동 검증 실패 시 원인 수정 → 단위 테스트 → 연동 재실행을 반복 (최대 3회). 백엔드 코드 수정이 필요하면 중단하고 사용자 확인

### 4. 클라이언트 등록

**Claude Code (필수)**: 프로젝트 루트 `.mcp.json`에 등록 (프로젝트 범위, 팀 공유).  
시크릿은 `${환경변수}` 확장으로만 참조하고 값은 기록하지 않음.

stdio 등록 예 (`mcp-server/.venv`의 Python 사용):

```json
{
  "mcpServers": {
    "{root}-mcp": {
      "command": "mcp-server/.venv/Scripts/python.exe",
      "args": ["mcp-server/run_mcp.py"],
      "env": { "MCP_TRANSPORT": "stdio" }
    }
  }
}
```

- macOS·Linux는 `command`를 `mcp-server/.venv/bin/python`으로 지정
- 상대 경로가 동작하지 않는 환경이면 절대 경로로 지정하고 `.mcp.json` 대신 로컬 범위로 등록함  
  `claude mcp add {root}-mcp --scope local -e MCP_TRANSPORT=stdio -- {python 절대경로} {run_mcp.py 절대경로}`

HTTP 등록 예 (서버 기동 상태, 방식 B·C):

```json
{
  "mcpServers": {
    "{root}-mcp": {
      "type": "http",
      "url": "http://127.0.0.1:8090/mcp",
      "headers": { "Authorization": "Bearer ${MCP_TEST_TOKEN}" }
    }
  }
}
```

**등록 확인**
```bash
claude mcp list            # {root}-mcp 상태가 연결됨(Connected)인지 확인
claude mcp get {root}-mcp
```

- 실제 호출 확인은 사용자가 새 Claude Code 세션에서 `/mcp`로 서버·도구를 확인한 뒤  
  설계서 8장의 다중 도구 시나리오를 자연어로 요청해 수행함 (프로젝트 `.mcp.json` 서버는 첫 사용 시 승인 필요)

**Codex (선택)**: `~/.codex/config.toml`에 stdio 서버로 등록

```toml
[mcp_servers.{root}-mcp]
command = "{python 절대경로}"
args = ["{run_mcp.py 절대경로}"]
env = { MCP_TRANSPORT = "stdio" }
```

### 5. 검증 결과서 작성

`docs/mcp/mcp-test-result.md`:

```markdown
# MCP 서버 검증 결과서

## 1. 단위 검증
- 실행: python -m pytest -q → {N} passed, {M} failed
- 범위: 등록 / 정상 / 입력 검증 / 백엔드 오류 / MRTR / 리소스·프롬프트 / 인증 검증기

## 2. 연동 검증
| ID | 전송 | 도구·인자 | 기대 | 결과 | 비고 |
|----|------|---------|------|------|------|

- 인증: 토큰 없음 {401 확인|해당 없음}, 변조 토큰 {401 확인|해당 없음}

## 3. 클라이언트 등록
- Claude Code: {stdio|http} 등록, claude mcp list 상태 {Connected|실패}
- 사용자 호출 확인: {완료(시나리오 ID)|미확인}
- Codex: {등록|미등록}

## 4. 미검증·제약 사항
- {크리덴셜 미설정·백엔드 미기동 등으로 수행하지 못한 항목과 사유}
```

- 수행하지 못한 검증은 "통과"로 기록하지 않고 4장에 사유와 함께 기록함

---

## 완료 체크리스트

- [ ] `python -m pytest -q` 전체 통과
- [ ] 설계서 8장 시나리오를 stdio(지원 시)·HTTP(지원 시)로 실행해 전체 PASS
- [ ] HTTP 인증 사용 시 토큰 없음·변조 토큰 거부 확인
- [ ] `.mcp.json`에 시크릿 값 없음 (`${...}` 참조만)
- [ ] `claude mcp list`에서 연결됨 확인
- [ ] `docs/mcp/mcp-test-result.md` 작성, 미검증 항목 명시
