# 백엔드-AI 서비스 연동 가이드 (Python/FastAPI)

> **적용 조건**: `BACKEND_STACK == PYTHON`인 경우에만 적용. JAVA는 `backend-ai-integration.md` 사용  
> **준수 표준**: `python-layered-architecture-guide.md`(§2 필수 규칙, §5.3 포트, §5.5 어댑터, §5.8 테스트, §7 DIP 점검),  
> `python-comment-guide.md`(포트 계약 docstring, infrastructure의 타임아웃·재시도 값 근거 주석)

## 목적

백엔드 서비스에서 AI 서비스를 호출하는 연동 코드를 구현하고, 장애 격리(타임아웃·재시도·서킷브레이커)와  
폴백(Fallback)을 설정함. 호출 기술은 infrastructure 어댑터에, 폴백 판단은 application 서비스에 둠.

## 입력 (이전 단계 산출물)

| 산출물 | 탐색 방법 | 활용 방법 |
|--------|----------|----------|
| 백엔드 API 코드 | `{service-name}/app/` | 연동 코드를 추가할 서비스·포트·조립 위치 확인 (backend-api-dev-python.md 산출물) |
| AI 서비스 실제 코드 | AI 서비스 `app/presentation/`, `app/application/models.py` | 엔드포인트, 요청/응답 스펙 확인 (ai-service-dev.md 산출물) |
| AI 서비스 설계서 | `docs/design/ai-service-design.md` | 연동 설계, 장애 격리 패턴, SKIP 여부 판단 기준 |
| 종합 개발 계획서 (통합 맥락) | `docs/develop/dev-plan.md` | BE↔AI 연동 시나리오, 의존관계 |
| 행위 계약 테스트 | `test/design-contract/integration/*.spec.ts` | BE↔AI 연동 행위 계약 |
| Python 계층 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md` | 포트·어댑터·조립·테스트 작성 표준 |
| Python 주석 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md` | docstring·주석 작성 표준 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| AI 요청·응답 DTO, 연동 오류 | `{service-name}/app/application/models.py` |
| AI 서비스 포트 (`AIServicePort`) | `{service-name}/app/application/ports.py` |
| 폴백 분기 | `{service-name}/app/application/services.py` |
| HTTP 클라이언트 어댑터 | `{service-name}/app/infrastructure/http_ai_service_client.py` |
| 서킷브레이커 (직접 구현 시) | `{service-name}/app/infrastructure/circuit_breaker.py` |
| 연동 설정 | `{service-name}/app/infrastructure/settings.py` (`AI_SERVICE_URL`, 타임아웃·재시도·회로 값) |
| 조립 | `{service-name}/app/bootstrap.py` |
| 통합 테스트 코드 | `{service-name}/tests/test_http_ai_service_client.py`, `{service-name}/tests/test_ai_fallback.py` |

## 방법론

### SKIP 조건

아래 조건 중 하나라도 해당하면 이 가이드 전체를 건너뜀.

1. **`docs/design/ai-service-design.md` 파일이 존재하지 않음** → 전체 SKIP
2. **파일이 존재하나 "AI 서비스 불필요", "해당 없음", "AI 기능 미사용" 등의 결론이 기재됨** → 전체 SKIP

SKIP 여부 확인 절차:
```bash
# 1. 파일 존재 여부 확인
ls docs/design/ai-service-design.md

# 2. 파일 내용에서 SKIP 결론 키워드 검색
grep -i "불필요\|해당 없음\|미사용\|skip" docs/design/ai-service-design.md
```

---

### 작성 원칙

- **DIP 배치**: AI 호출 계약(`AIServicePort`)은 `application/ports.py`, HTTP 호출 구현은 infrastructure 어댑터
  - application·domain에서 `httpx` import 금지, 서비스는 포트만 의존
- **폴백 판단은 application 서비스**: 어댑터는 실패를 연동 오류(`AIServiceUnavailableError`)로 알리기만 함
  - 기본 응답·캐시 응답·오류 전파 중 무엇을 할지는 서비스가 `ai-service-design.md`의 전략에 따라 결정
- **행위 계약 테스트 준수**: `test/design-contract/integration/*.spec.ts`의 BE↔AI 연동 시나리오 기반 구현,  
  `docs/develop/dev-plan.md`의 서비스 간 의존관계 참조
- **장애 격리 패턴 적용**: `ai-service-design.md`에 지정된 서킷브레이커·폴백 전략 준수
- **타임아웃 필수 설정**: LLM 응답 지연이 30초 이상 발생할 수 있으므로 연결·읽기 타임아웃을 명시
- **환경변수 관리**: AI 서비스 URL 하드코딩 금지, `AI_SERVICE_URL` 환경변수로 관리
- **주석 표준**: 포트 docstring에 예외·부수효과, 어댑터에 타임아웃·재시도 값의 근거를 주석으로 기술

### 작성 순서

**준비**

- `docs/design/ai-service-design.md`에서 SKIP 조건 확인 (위 SKIP 조건 절차 수행)
- 설계 산출물 탐색 절차:
  ```
  1. docs/develop/dev-plan.md를 읽어 서비스 목록, 입력 파일 매핑(섹션 8) 확인
  2. 매핑 테이블에 명시된 파일만 로드:
     - AI 서비스 설계: docs/design/ai-service-design.md
  3. AI 서비스 경로 함수 탐색 (FastAPI 데코레이터 기반):
     grep -rnE "@(app|router)\.(get|post|put|patch|delete)\(" --include="*.py" {ai-service-dir}/app/presentation
  4. 행위 계약 테스트 확인: test/design-contract/integration/*.spec.ts
  5. 누락 파일이 있으면 오케스트레이터에 보고 (직접 탐색하지 않음)
  ```
- 탐색한 AI 서비스 경로 함수와 `app/application/models.py`에서 엔드포인트 경로, 요청/응답 필드명·타입 파악
- `test/design-contract/integration/*.spec.ts`에서 BE↔AI 연동 시나리오의 기대 동작 확인
- `ai-service-design.md`에서 폴백 전략, 타임아웃·서킷브레이커 기준값 확인
- 연동 서비스의 DB 접근 방식 확인: AI 호출은 비동기(`async def`)이므로 같은 흐름의 저장소도 비동기 방식 권장  
  (`backend-env-setup-python.md` 준비 단계 표)

**실행**

#### 1단계: 의존성 확인

- `httpx`를 `pyproject.toml`의 런타임 `dependencies`에 추가 (환경 구성 단계에서는 dev 의존성에만 있음)
- 재시도·서킷브레이커 구현 방식 선택

| 방식 | 내용 | 비고 |
|------|------|------|
| 직접 구현 (기본) | 어댑터 안 재시도 루프 + `circuit_breaker.py`의 최소 서킷브레이커 | 추가 의존성 없음, 아래 예시 사용 |
| 라이브러리 사용 | 재시도(예: `tenacity`)·비동기 지원 서킷브레이커 라이브러리 | 라이브러리 선택·API·버전은 구현 시 공식 문서로 확인 |

```bash
cd {service-name}
.venv/bin/python -m pip install -e ".[dev]"      # pyproject.toml 변경 후 재설치
```

#### 2단계: AI 연동 DTO·포트 정의 (`application/`)

준비 단계에서 탐색한 AI 서비스 경로 함수의 실제 요청/응답 필드명·타입을 그대로 맞춤.

```python
# app/application/models.py (기존 모듈에 추가)
class AIAnalysisRequest(CamelModel):
    """AI 서비스 분석 요청. AI 서비스 경로 함수의 실제 요청 필드를 그대로 반영함."""

    input_text: str = Field(min_length=1, description="분석 대상 텍스트")
    model_type: str | None = None


class AIAnalysisResponse(CamelModel):
    """AI 서비스 분석 응답. AI 서비스 경로 함수의 실제 응답 필드를 그대로 반영함."""

    result: str
    confidence: float = Field(ge=0.0, le=1.0)


class AIServiceUnavailableError(ProfileError):
    """AI 서비스 장애(타임아웃·연결 실패·5xx·회로 열림). 폴백 판단 대상이며 전파되면 503으로 응답함."""

    def __init__(self, message: str = "AI 서비스를 일시적으로 사용할 수 없음."):
        super().__init__("ai_service_unavailable", message, 503)
```

```python
# app/application/ports.py (기존 모듈에 추가)
class AIServicePort(Protocol):
    """AI 서비스에 분석을 요청하는 계약."""

    @abstractmethod
    async def analyze(self, request: AIAnalysisRequest) -> AIAnalysisResponse:
        """AI 분석을 요청함.

        반환값: AI 서비스가 반환한 분석 결과임(폴백 값을 만들지 않음).
        예외: 타임아웃·연결 실패·5xx·회로 열림이면 AIServiceUnavailableError,
              AI 서비스가 요청을 거부(4xx)하거나 응답 형식이 다르면 ProfileError("ai_contract_violation", 502)를 발생시킴.
        부수효과: 외부 AI 서비스 호출(LLM 비용 발생 가능).
        """
```

- 예시의 `ProfileError`·`CamelModel`은 `backend-api-dev-python.md`의 서비스 공통 오류·기반 모델 (서비스 이름에 맞게 변경)
- 엔드포인트가 여러 개면 포트 메서드를 엔드포인트별로 추가

#### 3단계: 연동 설정 추가 (`infrastructure/settings.py`)

```python
    # AI 연동 서비스 (Settings 클래스 필드)
    ai_service_url: str  # AI_SERVICE_URL, 기본값 없음(하드코딩 금지)
    ai_connect_timeout_seconds: float = 5.0  # 연결 타임아웃(초)
    ai_read_timeout_seconds: float = 60.0  # 읽기 타임아웃(초). LLM 응답 지연(30초 이상) 고려
    ai_max_retries: int = 2  # 일시 오류 재시도 횟수(최초 호출 제외)
    ai_circuit_failure_threshold: int = 5  # 회로를 여는 연속 실패 횟수
    ai_circuit_open_seconds: float = 30.0  # 회로 열림 유지 시간(초), 경과 후 시험 호출 허용
```

- 기준값은 `ai-service-design.md`에 지정된 값을 우선 적용
- 신규 환경변수(`AI_SERVICE_URL`, `AI_*`)는 루트 `.env.example`에 키와 주석으로 등록하고 실행 프로파일에 추가

#### 4단계: 서킷브레이커 구현 (직접 구현 시, `infrastructure/circuit_breaker.py`)

```python
"""AI 서비스 호출용 최소 서킷브레이커."""
import time
from collections.abc import Callable


class CircuitOpenError(Exception):
    """회로가 열려 호출을 차단했음을 알림."""


class CircuitBreaker:
    """연속 실패 횟수 기준 서킷브레이커.

    닫힘: 호출을 허용하고, 연속 실패가 failure_threshold에 도달하면 열림으로 전환함.
    열림: open_seconds 동안 호출을 즉시 차단함.
    반열림: 대기 시간 경과 후 호출을 허용함. 성공하면 닫힘, 실패하면 즉시 다시 열림.
    """

    def __init__(self, failure_threshold: int, open_seconds: float,
                 clock: Callable[[], float] = time.monotonic):
        self.failure_threshold, self.open_seconds, self.clock = failure_threshold, open_seconds, clock
        self.failures = 0
        self.opened_at: float | None = None

    def before_call(self) -> None:
        """호출 가능 여부를 확인함.

        예외: 열림 상태이고 대기 시간이 지나지 않았으면 CircuitOpenError를 발생시킴.
        """
        if self.opened_at is not None and self.clock() - self.opened_at < self.open_seconds:
            raise CircuitOpenError("AI 서비스 회로 열림")

    def record_success(self) -> None:
        """성공을 기록하고 회로를 닫음."""
        self.failures, self.opened_at = 0, None

    def record_failure(self) -> None:
        """실패를 기록함. 연속 실패가 임계값 이상이면 회로를 (다시) 엶."""
        self.failures += 1
        if self.failures >= self.failure_threshold:
            self.opened_at = self.clock()
```

- `clock` 주입으로 테스트에서 시간 경과를 가짜 시계로 검증 가능
- 서비스 인스턴스(프로세스)마다 회로 상태를 가짐. 다중 인스턴스 공유가 필요하면 설계서 기준으로 별도 검토

#### 5단계: HTTP 클라이언트 어댑터 구현 (`infrastructure/http_ai_service_client.py`)

```python
"""AI 서비스 HTTP 호출 어댑터 (httpx AsyncClient)."""
import asyncio

import httpx
from pydantic import ValidationError

from app.application.models import AIAnalysisRequest, AIAnalysisResponse, AIServiceUnavailableError, ProfileError
from app.application.ports import AIServicePort

from .circuit_breaker import CircuitBreaker, CircuitOpenError

# 게이트웨이·과부하 응답은 일시 오류로 보고 재시도함. 500은 AI 서비스 내부 오류라 재시도하지 않음.
RETRYABLE_STATUS = frozenset({502, 503, 504})


class HttpAIServiceClient(AIServicePort):
    """AIServicePort를 HTTP로 구현함. 타임아웃·재시도·서킷브레이커를 이 어댑터에서 처리함.

    폴백 값은 만들지 않음. 장애는 AIServiceUnavailableError로 알리고 폴백 판단은 application 서비스가 담당함.
    """

    def __init__(self, client: httpx.AsyncClient, breaker: CircuitBreaker, max_retries: int,
                 backoff_seconds: float = 0.5):
        self.client, self.breaker = client, breaker
        self.max_retries, self.backoff_seconds = max_retries, backoff_seconds

    async def analyze(self, request: AIAnalysisRequest) -> AIAnalysisResponse:
        """AI 분석 엔드포인트를 호출함.

        방법: 회로 확인 → 호출 → 연결 실패·타임아웃·502/503/504는 지수 백오프로 max_retries회 재시도함.
        예외: 재시도 소진·5xx·회로 열림은 AIServiceUnavailableError, 4xx·응답 형식 불일치는 ProfileError(502).
        """
        try:
            self.breaker.before_call()
        except CircuitOpenError as error:
            raise AIServiceUnavailableError() from error

        for attempt in range(self.max_retries + 1):
            try:
                response = await self.client.post("/api/v1/analyze", json=request.model_dump(by_alias=True))
            except httpx.TransportError:  # 연결 실패·타임아웃(httpx.TimeoutException 포함)
                response = None
            if response is not None and response.status_code not in RETRYABLE_STATUS:
                return self._handle(response)
            if attempt < self.max_retries:
                await asyncio.sleep(self.backoff_seconds * 2 ** attempt)

        self.breaker.record_failure()
        raise AIServiceUnavailableError()

    def _handle(self, response: httpx.Response) -> AIAnalysisResponse:
        """재시도 대상이 아닌 응답을 결과 또는 연동 오류로 변환함."""
        if response.status_code >= 500:
            self.breaker.record_failure()
            raise AIServiceUnavailableError()
        self.breaker.record_success()  # 4xx도 AI 서비스는 정상 응답한 것이므로 회로 실패로 세지 않음
        if response.is_error:
            raise ProfileError("ai_contract_violation", "AI 서비스가 요청을 거부함.", 502)
        try:
            return AIAnalysisResponse.model_validate(response.json())
        except ValidationError as error:
            raise ProfileError("ai_contract_violation", "AI 서비스 응답 형식이 다름.", 502) from error
```

- 엔드포인트 경로(`/api/v1/analyze`)는 준비 단계에서 확인한 AI 서비스 실제 경로로 교체
- 재시도는 부작용 없는(멱등) AI 호출에만 적용. 생성·저장 부작용이 있는 호출은 `max_retries=0`
- 요청 본문·응답 원문을 로그에 남기지 않음(개인정보 포함 가능)

#### 6단계: 폴백 분기 구현 (`application/services.py`)

AI 서비스 장애 시 동작은 application 서비스가 결정함. `ai-service-design.md`의 폴백 전략을 우선 적용함.

```python
# app/application/services.py (기존 서비스에 추가)
class ProfileService:
    """회원 조회·등록·분석 유스케이스를 제공함.

    AI 분석은 AIServicePort에 맡기고, AI 장애 시 폴백 여부는 이 서비스가 결정함.
    """

    def __init__(self, repository: MemberRepositoryPort, cache: MemberCachePort, ai: AIServicePort,
                 cache_ttl_seconds: int):
        self.repository, self.cache, self.ai = repository, cache, ai
        self.cache_ttl_seconds = cache_ttl_seconds

    async def analyze_member(self, member_id: str) -> AIAnalysisResponse:
        """회원 소개 문구를 AI로 분석함.

        방법: AI 서비스를 호출하고, AIServiceUnavailableError이면 기본 응답으로 대체함(설계서 폴백 전략: 기본 응답).
        예외: 회원이 없으면 ProfileError("not_found", 404). AI 계약 위반(502)은 폴백하지 않고 그대로 전파함.
        """
        member = await self.repository.find_by_id(member_id)
        if member is None:
            raise ProfileError("not_found", "회원을 찾을 수 없음.", 404)
        try:
            return await self.ai.analyze(AIAnalysisRequest(input_text=member.name))
        except AIServiceUnavailableError:
            logger.warning("AI 서비스 장애로 기본 응답 반환 member_id=%s", member_id)
            return AIAnalysisResponse(result="AI 분석을 일시적으로 사용할 수 없음.", confidence=0.0)
```

- 예시는 비동기 방식 서비스 기준(저장소 포트도 `async def`). `logger`는 모듈 상단에서 `logging.getLogger(__name__)`로 생성

**폴백 패턴 3가지 (요구사항에 따라 선택):**

| 패턴 | 사용 시점 | 서비스 구현 |
|------|---------|------------|
| 기본 응답 반환 | AI 결과 없어도 서비스 지속 가능 | `AIServiceUnavailableError` 처리 후 안전한 기본값(`confidence=0.0` 등) 반환 |
| 캐시된 응답 반환 | 이전 결과 재사용 허용 | 정상 응답 시 `AIResultCachePort.put`, 장애 시 `get`으로 조회, 없으면 기본 응답 |
| 에러 응답 반환 | AI 결과가 필수이며 없으면 오류 처리 | `AIServiceUnavailableError`를 처리하지 않고 전파 → 오류 처리기가 503 응답 |

- 캐시 기반 폴백의 캐시 저장소는 `AIResultCachePort`(application) + Redis 어댑터(infrastructure)로 구현

#### 7단계: 조립 (`bootstrap.py`)

```python
def create_service() -> ProfileService:
    """설정을 읽어 저장소·캐시·AI 어댑터를 생성하고 서비스를 조립함."""
    settings = load_settings()
    ai_http = httpx.AsyncClient(
        base_url=settings.ai_service_url,
        timeout=httpx.Timeout(settings.ai_read_timeout_seconds, connect=settings.ai_connect_timeout_seconds),
    )
    _closers.append(ai_http.aclose)  # 앱 종료 시 close_resources()가 연결 풀을 정리함
    ai = HttpAIServiceClient(
        ai_http,
        CircuitBreaker(settings.ai_circuit_failure_threshold, settings.ai_circuit_open_seconds),
        max_retries=settings.ai_max_retries,
    )
    return ProfileService(repository=..., cache=..., ai=ai, cache_ttl_seconds=settings.member_cache_ttl_seconds)


async def close_resources() -> None:
    """bootstrap이 생성한 외부 연결(HTTP 클라이언트 등)을 모두 종료함."""
    while _closers:
        await _closers.pop()()
```

- `_closers`는 bootstrap 모듈 수준 목록(`list[Callable[[], Awaitable[None]]]`)
- `httpx.AsyncClient`는 요청마다 만들지 않고 한 번 생성하여 재사용 (연결 풀 유지)
- `create_app`에 lifespan을 등록하여 종료 시 `close_resources()` 호출 (주입된 가짜 서비스일 때는 호출하지 않음)
- lifespan 작성에 `contextlib.asynccontextmanager`, `collections.abc.AsyncIterator` import 필요

```python
# app/presentation/api.py (create_app 안)
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    """종료 시 bootstrap이 만든 외부 연결을 정리함. 테스트에서 주입한 서비스는 정리 대상이 아님."""
    yield
    if service is None:
        from app.bootstrap import close_resources

        await close_resources()

app = FastAPI(title="profile", version="1.0.0", lifespan=lifespan)
```

#### 8단계: 통합 테스트 작성

`httpx.MockTransport`로 AI 서비스를 대역하여 어댑터의 실제 HTTP 처리(직렬화·상태코드·타임아웃·재시도·회로)를 검증함.

```python
"""HttpAIServiceClient 통합 테스트. httpx.MockTransport로 AI 서비스를 대역함."""
import httpx
import pytest

from app.application.models import AIAnalysisRequest, AIServiceUnavailableError
from app.infrastructure.circuit_breaker import CircuitBreaker
from app.infrastructure.http_ai_service_client import HttpAIServiceClient

REQUEST = AIAnalysisRequest(input_text="테스트 입력")


def make_client(handler, *, max_retries=0, failure_threshold=2):
    http = httpx.AsyncClient(transport=httpx.MockTransport(handler), base_url="http://ai-service.test")
    breaker = CircuitBreaker(failure_threshold=failure_threshold, open_seconds=30)
    return HttpAIServiceClient(http, breaker, max_retries=max_retries, backoff_seconds=0)


async def test_analyze_success_returns_response():
    """정상 응답을 DTO로 변환함."""
    def handler(request: httpx.Request) -> httpx.Response:
        assert request.url.path == "/api/v1/analyze"
        return httpx.Response(200, json={"result": "분석 완료", "confidence": 0.95})

    response = await make_client(handler).analyze(REQUEST)
    assert response.result == "분석 완료"
    assert response.confidence == 0.95


async def test_analyze_server_error_raises_unavailable():
    """5xx 응답은 AIServiceUnavailableError로 알림(폴백 판단 대상)."""
    with pytest.raises(AIServiceUnavailableError):
        await make_client(lambda request: httpx.Response(500)).analyze(REQUEST)


async def test_analyze_timeout_retries_then_raises_unavailable():
    """타임아웃은 max_retries회 재시도 후 AIServiceUnavailableError로 알림."""
    calls = []

    def handler(request: httpx.Request) -> httpx.Response:
        calls.append(request)
        raise httpx.ReadTimeout("응답 지연", request=request)

    with pytest.raises(AIServiceUnavailableError):
        await make_client(handler, max_retries=2).analyze(REQUEST)
    assert len(calls) == 3


async def test_circuit_opens_after_threshold_and_blocks_calls():
    """연속 실패가 임계값에 도달하면 회로가 열려 AI 서비스를 호출하지 않음."""
    calls = []

    def handler(request: httpx.Request) -> httpx.Response:
        calls.append(request)
        return httpx.Response(503)

    client = make_client(handler, failure_threshold=2)
    for _ in range(3):
        with pytest.raises(AIServiceUnavailableError):
            await client.analyze(REQUEST)
    assert len(calls) == 2
```

**폴백 테스트 (`tests/test_ai_fallback.py`):** 가짜 `AIServicePort`를 서비스에 주입하여 폴백 분기를 검증함.

```python
class FakeAI:
    def __init__(self, error=None):
        self.error, self.calls = error, []

    async def analyze(self, request):
        self.calls.append(request)
        if self.error:
            raise self.error
        return AIAnalysisResponse(result="분석 완료", confidence=0.9)


async def test_analyze_member_returns_default_when_ai_unavailable():
    """AI 장애 시 설계서 폴백 전략(기본 응답)을 반환함."""
    service = ProfileService(FakeRepository(MEMBER), FakeCache(), FakeAI(AIServiceUnavailableError()), 60)
    response = await service.analyze_member("M-0001")
    assert response.confidence == 0.0
```

- 타임아웃 테스트는 실제 대기 없이 `httpx.ReadTimeout`을 발생시켜 검증(테스트 실행 시간 단축)
- 회로 반열림 전환은 `CircuitBreaker(clock=가짜 시계)`로 시간 경과를 조작하여 검증

#### 9단계: 테스트·정적 점검 실행

```bash
cd {service-name}
# Windows는 .venv/bin/python 대신 .venv\Scripts\python.exe 사용

# 통합 테스트
.venv/bin/python -m pytest -q tests/test_http_ai_service_client.py tests/test_ai_fallback.py

# 전체 테스트
.venv/bin/python -m pytest -q

# 정적 점검
.venv/bin/python -m ruff check app tests
.venv/bin/python -m mypy

# DIP 금지 import 점검 (python-layered-architecture-guide §7.1, 결과 없어야 통과)
grep -rnE "^(from|import) (httpx|requests|tenacity)" app/application app/domain
grep -rn "infrastructure" app/presentation app/application app/domain
```

**검토**
- AI 서비스 정상 호출 시 응답 DTO 변환 확인
- AI 서비스 5xx 오류 시 `AIServiceUnavailableError` → 서비스 폴백 응답 반환 확인
- 타임아웃 발생 시 재시도 후 폴백 동작 확인
- 서킷브레이커 회로 열림·차단 전환 확인

---

### 검증 방법

```bash
cd {service-name}
# 테스트·정적 점검
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check app tests
.venv/bin/python -m mypy

# URL 하드코딩 점검 (결과 0건, URL은 AI_SERVICE_URL 환경변수로만 주입)
grep -rnE "https?://" app/

# 실연동 확인 (AI 서비스와 백엔드 서비스를 모두 기동한 상태)
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py {service-name}
curl -s -i http://localhost:{port}/{AI 연동 API 경로}
```

## 출력 형식

### 패키지 구조 예시

```
{service-name}/
├── app/
│   ├── application/
│   │   ├── models.py                       ← AIAnalysisRequest, AIAnalysisResponse, AIServiceUnavailableError 추가
│   │   ├── ports.py                        ← AIServicePort 추가 (캐시 폴백 시 AIResultCachePort)
│   │   └── services.py                     ← AI 호출 + 폴백 분기 추가
│   ├── infrastructure/
│   │   ├── settings.py                     ← ai_service_url, 타임아웃·재시도·회로 설정 추가
│   │   ├── circuit_breaker.py              ← CircuitBreaker, CircuitOpenError (직접 구현 시)
│   │   └── http_ai_service_client.py       ← HttpAIServiceClient(AIServicePort)
│   ├── presentation/
│   │   └── api.py                          ← AI 연동 경로 함수, lifespan(close_resources)
│   └── bootstrap.py                        ← httpx.AsyncClient·CircuitBreaker·어댑터 생성, close_resources
└── tests/
    ├── test_http_ai_service_client.py      ← httpx.MockTransport 통합 테스트
    └── test_ai_fallback.py                 ← 가짜 AIServicePort 주입 폴백 테스트
```

### 연동 구성 체크리스트

```
[ ] httpx 런타임 의존성 추가 (pyproject.toml dependencies)
[ ] AIServicePort 정의 (application/ports.py, @abstractmethod, 계약 docstring)
[ ] AI 요청·응답 DTO 정의 (AI 서비스 실제 필드와 일치)
[ ] HTTP 어댑터 구현 (infrastructure, 포트 명시적 상속)
[ ] 연결 타임아웃 설정 (권장: 5초)
[ ] 읽기 타임아웃 설정 (권장: 60초 이상 — LLM 응답 지연 고려)
[ ] 재시도 설정 (일시 오류만, 지수 백오프, 멱등 호출에만 적용)
[ ] 서킷브레이커 설정
    [ ] 회로를 여는 연속 실패 횟수
    [ ] 회로 열림 유지 시간
[ ] 폴백 분기 구현 (application 서비스, 설계서 전략 기준)
[ ] AI_SERVICE_URL 환경변수 바인딩 (settings.py, 기본값 없음)
[ ] httpx.MockTransport 통합 테스트 작성 (정상/오류/타임아웃/회로 열림)
[ ] 가짜 AIServicePort 폴백 테스트 작성
[ ] 테스트 전체 통과, ruff·mypy·§7.1 점검 통과
```

## 품질 기준

- [ ] AI 서비스 정상 호출 성공 (MockTransport 통합 테스트 통과)
- [ ] 서킷브레이커 동작 확인 (연속 실패 시 회로 열림, 호출 차단)
- [ ] 폴백 응답 정상 반환 (5xx·타임아웃·회로 열림 케이스 모두 통과)
- [ ] 타임아웃 설정 적용 확인 (연결·읽기 타임아웃)
- [ ] 폴백 판단이 application 서비스에만 존재 (어댑터는 연동 오류만 발생)
- [ ] application·domain에 `httpx` import 없음 (Python 계층 표준 §7.1 점검 통과)
- [ ] 테스트 전체 통과, `ruff check`·`mypy`(또는 `pyright`) 통과
- [ ] AI_SERVICE_URL 환경변수 바인딩 확인 (하드코딩 없음)

## 주의사항

- AI 서비스가 존재하지 않거나 불필요한 경우 이 가이드 전체를 SKIP (위 SKIP 조건 절차 수행)
- AI 서비스 URL은 하드코딩 금지. `AI_SERVICE_URL` 환경변수 → `settings.py` → bootstrap 경로로만 주입
- 타임아웃 설정 필수: LLM 응답은 30초 이상 소요될 수 있으므로 읽기 타임아웃을 60초 이상으로 설정
- 재시도 총 소요 시간(읽기 타임아웃 × 시도 횟수 + 백오프)이 클라이언트(프론트엔드·게이트웨이) 타임아웃보다  
  짧도록 `AI_MAX_RETRIES`를 조정
- 폴백 전략은 `ai-service-design.md`에 명시된 전략을 우선 적용
- 테스트에서는 `backoff_seconds=0`, 가짜 시계, `httpx.ReadTimeout` 발생으로 실제 대기 없이 검증
- 재시도·서킷브레이커 라이브러리를 쓰는 경우 라이브러리 import도 infrastructure 어댑터에만 둠
- Java 전용 구성(resilience4j, FeignClient, WebClient, WireMock, `application.yml`) 사용 금지
- 참조: Python 계층 표준 — `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md`
- 참조: Python 주석 표준 — `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md`
- 참조: 테스트코드표준 — `{NPD_PLUGIN_DIR}/resources/references/standard_testcode.md`
- `{NPD_PLUGIN_DIR}` = `~/.claude/plugins/cache/npd/npd/{version}/`
