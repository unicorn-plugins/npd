# 백엔드 환경 구성 가이드 (Python/FastAPI)

> **적용 조건**: `BACKEND_STACK == PYTHON`인 경우에만 적용. JAVA는 `backend-env-setup.md` 사용  
> **준수 표준**: `python-layered-architecture-guide.md`(§3 구조, §4 import 규칙, §5.6 create_app, §5.7 bootstrap),  
> `python-comment-guide.md`(모듈·공개 클래스·공개 함수 docstring, 명사체)

## 목적

서비스별 독립 Python 프로젝트(`{service-name}/`)의 골격을 구성함.  
`pyproject.toml`, 가상환경(`.venv`), `app/` 4계층 골격, 환경변수 설정 로더, 조립 지점(`bootstrap.py`),  
`/health` 엔드포인트, 실행 스크립트(`run_api.py`)를 작성하고 설치·기동을 검증함.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 종합 개발 계획서 | `docs/develop/dev-plan.md` | 서비스 목록, 아키텍처 패턴(섹션 1) |
| 공통 규약 구성 정보 | `docs/develop/dev-plan.md` 섹션 10-1 | 서비스별 `application/models.py`에 정의할 공통 규약(오류 모델, 공통 응답 등) |
| 기술스택 정보 | `docs/develop/dev-plan.md` 섹션 10-5 | Python·FastAPI 버전, 패키지 도구(poetry 또는 pip) |
| 데이터 설계서 | `docs/design/database/` 하위 `*.md` | 서비스별 DB 유형(드라이버 선택), 캐시 사용 여부 |
| 패키지 구조 | `docs/design/class/package-structure.md` | 서비스별 `app/` 계층 트리 (design 단계에서 Python 트리로 생성) |
| Python 계층 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md` | 계층 구조·import 규칙·조립 방식 |
| Python 주석 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md` | docstring·주석 형식 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| 프로젝트 정의 | `{service-name}/pyproject.toml` |
| 가상환경 | `{service-name}/.venv/` (Git 제외) |
| 계층 골격 | `{service-name}/app/{domain,application,infrastructure,presentation}/` |
| 설정 로더 | `{service-name}/app/infrastructure/settings.py` |
| 조립 지점 | `{service-name}/app/bootstrap.py` |
| FastAPI 진입점 | `{service-name}/app/presentation/api.py` |
| 실행 스크립트 | `{service-name}/run_api.py` |
| 헬스체크 테스트 | `{service-name}/tests/test_health.py` |

## 방법론

### 작성 원칙

- **서비스별 독립 프로젝트**: 루트 빌드 파일·공통 모듈(`common/`) 없음. 서비스 간 코드 import 금지
- **공통 규약 배치**: `dev-plan.md` 섹션 10-1의 공통 컴포넌트(오류 모델, 공통 응답 등)는  
  각 서비스의 `application/models.py`에 정의
- **패키지 이름**: 각 서비스의 최상위 패키지는 `app`으로 고정. Java의 `com.{ORG}.{ROOT}` 그룹명 규칙은 미적용
  - `pyproject.toml`의 `name`은 `{service-name}` 사용
- **계층 구조**: Python 계층 표준 §3 트리를 그대로 사용. 계층 폴더 추가 금지(계층 폴더 안의 파일 분리만 허용)
- **의존성 정의**: PEP 621 `[project]` 형식의 `pyproject.toml` 사용(pip·poetry 공용)
- **가상환경 위치**: `{service-name}/.venv`로 고정. `run-backend.py`가 이 경로의 인터프리터로 서비스를 실행함
- **환경변수 placeholder 원칙**: `settings.py`에는 환경변수 이름과 타입만 정의
  - 연결 정보·비밀값의 기본값 작성 금지. 실제 값은 `.env.example`과 실행 프로파일에서 정의
  - 환경변수 이름은 Java 서비스와 동일하게 유지(`.env.example` 공유)
- **주석 표준**: 모든 모듈(`__init__.py` 포함) 첫 줄에 역할 docstring, 공개 클래스·함수에 docstring 작성

### 작성 순서

**준비**
- Python 버전 확인: `python --version` (`dev-plan.md` 섹션 10-5와 일치 여부 확인)
- 설계 산출물 분석: 서비스 목록, 서비스별 DB 유형·캐시·MQ 사용 여부, 인증 방식
- 서비스별 DB 접근 방식 결정

| 방식 | 선택 기준 | SQLAlchemy 구성 |
|------|----------|----------------|
| 동기 (기본) | 일반 CRUD 서비스 | `create_engine` + `Session`, 경로 함수는 `def` |
| 비동기 | AI 서비스 호출·MQ 발행 등 비동기 I/O를 같은 요청 흐름에서 함께 쓰는 서비스 | `create_async_engine` + `AsyncSession`, 경로 함수는 `async def` |

**실행** (서비스별 반복, 서비스 간 병렬 가능)

#### 1단계: 서비스 디렉토리·계층 골격 생성

`docs/design/class/package-structure.md`의 서비스별 트리를 기준으로 아래 골격을 생성함.

```
{service-name}/
├── app/
│   ├── __init__.py
│   ├── domain/
│   │   └── __init__.py
│   ├── application/
│   │   ├── __init__.py
│   │   ├── models.py           DTO(pydantic)·오류 모델·공통 규약
│   │   ├── ports.py            포트(Protocol + @abstractmethod)
│   │   └── services.py         비즈니스 흐름
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   └── settings.py         환경변수 로딩 (pydantic-settings)
│   ├── presentation/
│   │   ├── __init__.py
│   │   └── api.py              create_app(service=None, config=None), /health
│   └── bootstrap.py            조립 지점
├── tests/
│   └── test_health.py
├── .run/                       실행 프로파일 (run-profile-python.md 단계에서 작성)
├── run_api.py
└── pyproject.toml
```

```bash
cd {service-name}
mkdir -p app/domain app/application app/infrastructure app/presentation tests .run
```

빈 모듈도 모듈 docstring 한 줄을 반드시 포함함.

```python
"""profile 서비스 도메인 규칙(엔티티·값 객체·순수 함수) 패키지."""
```

`application/models.py`·`application/services.py` 골격:

```python
"""profile 서비스 요청·응답·오류 모델(DTO)과 공통 규약."""
from pydantic import BaseModel, Field


class ProfileError(Exception):
    """계층 공통 오류. 오류 코드·메시지·HTTP 상태를 함께 담음."""

    def __init__(self, code: str, message: str, status_code: int = 400):
        super().__init__(message)
        self.code, self.message, self.status_code = code, message, status_code


class ApiConfig(BaseModel):
    """API 진입점 설정. bootstrap이 환경변수에서 읽어 presentation에 전달함."""

    cors_allowed_origins: list[str] = Field(default_factory=list)  # 허용 Origin 목록, 비어 있으면 CORS 미허용
    log_level: str = "INFO"
```

```python
"""profile 서비스 비즈니스 흐름."""


class ProfileService:
    """회원 프로파일 유스케이스를 제공함.

    포트 구현체는 생성자로 주입받으며 직접 생성하지 않음. 조립은 app/bootstrap.py가 담당함.
    """
```

- 서비스 클래스의 포트 인자와 메서드는 API 구현 단계(`backend-api-dev-python.md`)에서 채움
- 예시의 `profile`·`ProfileService`·`ProfileError`는 서비스 이름에 맞게 변경

#### 2단계: pyproject.toml 작성

설계 산출물에서 확인한 DB·캐시 사용 여부에 따라 필요한 의존성만 포함함.

```toml
[project]
name = "{service-name}"
version = "0.1.0"
description = "{서비스 설명}"
requires-python = ">={python-version}"
dependencies = [
    "fastapi>={버전}",
    "uvicorn[standard]>={버전}",
    "pydantic>={버전}",
    "pydantic-settings>={버전}",
    # DB 사용 서비스
    "sqlalchemy>={버전}",
    "alembic>={버전}",
    "{DB 드라이버}>={버전}",
    # 캐시 사용 서비스
    "redis>={버전}",
]

[project.optional-dependencies]
dev = [
    "pytest>={버전}",
    "pytest-asyncio>={버전}",
    "httpx>={버전}",      # FastAPI TestClient 의존성
    "mypy>={버전}",       # 또는 pyright
    "ruff>={버전}",
]

[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
include = ["app*"]      # tests·alembic 폴더를 패키지로 수집하지 않음

[tool.pytest.ini_options]
testpaths = ["tests"]
pythonpath = ["."]
asyncio_mode = "auto"

[tool.ruff]
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "I", "D1"]   # D1: docstring 누락 점검 (python-comment-guide §10.1)
ignore = ["D105", "D107"]        # 매직 메서드·__init__ docstring은 클래스 docstring으로 대체

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["D101", "D102", "D103"]   # 테스트 가짜 클래스·함수는 이름으로 의도가 드러나면 생략 허용

[tool.mypy]
files = ["app"]
plugins = ["pydantic.mypy"]
ignore_missing_imports = true
```

**DB 드라이버 선택:**

| DB 유형 | SQLAlchemy URL 스킴 | 동기 드라이버 | 비동기 드라이버 |
|---------|--------------------|--------------|----------------|
| PostgreSQL | `postgresql+psycopg` | `psycopg[binary]` | `psycopg[binary]` (같은 패키지) |
| MySQL·MariaDB | `mysql+pymysql` / `mysql+aiomysql` | `pymysql` | `aiomysql` |
| MongoDB | SQLAlchemy·Alembic 미사용 | `pymongo` | `pymongo` 비동기 API (구현 시 공식 문서로 확인) |
| 기타 | SQLAlchemy dialect 문서 기준 | 구현 시 공식 문서로 확인 | 구현 시 공식 문서로 확인 |

- **`{버전}` 플레이스홀더를 실제 버전으로 교체**: [PyPI](https://pypi.org)에서 최신 stable 확인(rc·beta 제외)
- 플레이스홀더를 남긴 채 설치하면 설치가 실패함
- `requires-python`은 `dev-plan.md` 섹션 10-5의 Python 버전과 일치

#### 3단계: 가상환경 생성 및 의존성 설치

**pip + venv (기본)**:

```bash
cd {service-name}
python -m venv .venv

# Linux/macOS
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -e ".[dev]"

# Windows
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

**poetry (dev-plan에 poetry 지정 시)**:

```bash
cd {service-name}
poetry config virtualenvs.in-project true --local   # 가상환경을 {service-name}/.venv에 생성
poetry install --all-extras
```

- poetry의 PEP 621 지원 범위·extras 설치 옵션은 사용 버전 공식 문서로 확인
- 루트 `.gitignore`에 `.venv/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/` 추가

#### 4단계: 설정 로더 작성 (`app/infrastructure/settings.py`)

환경변수 이름과 타입만 정의함. 연결 정보·비밀값에는 기본값을 두지 않음.

```python
"""profile 서비스 환경변수 설정 로더.

실제 값은 실행 프로파일(.run.xml)과 .env.example에서 주입함. 이 파일에는 이름과 타입만 정의함.
"""
from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class ApiSettings(BaseSettings):
    """API 진입점 설정. 백킹서비스 연결 정보 없이도 /health가 동작하도록 Settings와 분리함."""

    model_config = SettingsConfigDict(extra="ignore")

    cors_allowed_origins: str = ""  # CORS_ALLOWED_ORIGINS, 쉼표 구분 Origin 목록
    log_level: str = "INFO"  # LOG_LEVEL


class Settings(BaseSettings):
    """백킹서비스 연결 설정. 필수 값이 없으면 조립 시 ValidationError로 누락을 알림."""

    model_config = SettingsConfigDict(extra="ignore")

    # DB 사용 서비스 (필드 이름은 대문자 환경변수 DB_HOST 등과 대소문자 무시로 매핑됨)
    db_host: str
    db_port: int
    db_name: str
    db_username: str
    db_password: SecretStr

    # 캐시 사용 서비스
    redis_host: str
    redis_port: int
    redis_password: SecretStr | None = None
    redis_database: int = 0

    # 인증 사용 서비스
    jwt_secret: SecretStr
    jwt_access_token_expiration: int  # 액세스 토큰 만료 시간(초)
    jwt_refresh_token_expiration: int  # 리프레시 토큰 만료 시간(초)


def load_api_settings() -> ApiSettings:
    """API 진입점 설정을 환경변수에서 읽어 반환함."""
    return ApiSettings()


def load_settings() -> Settings:
    """백킹서비스 연결 설정을 환경변수에서 읽어 반환함.

    예외: 필수 환경변수가 없으면 pydantic ValidationError를 발생시킴.
    """
    return Settings()
```

- 서비스가 사용하지 않는 카테고리(DB·캐시·인증)의 필드는 제외
- 비밀값은 `SecretStr`로 선언하여 로그·repr에 노출되지 않게 함
- 목록형 값은 문자열로 받아 bootstrap에서 분리(pydantic-settings는 복합 타입을 JSON으로 해석함)
- `SERVER_PORT`는 `run_api.py`가 직접 읽으므로 `settings.py`에 정의하지 않음

#### 5단계: 조립 지점 골격 작성 (`app/bootstrap.py`)

```python
"""profile 서비스 조립 지점. 설정 로딩 → 구현체 생성 → 서비스 조립을 이곳에서만 수행함."""
from app.application.models import ApiConfig
from app.application.services import ProfileService
from app.infrastructure.settings import load_api_settings


def load_api_config() -> ApiConfig:
    """API 진입점 설정(CORS·로그 레벨)을 읽어 application DTO로 변환함."""
    settings = load_api_settings()
    origins = [origin.strip() for origin in settings.cors_allowed_origins.split(",") if origin.strip()]
    return ApiConfig(cors_allowed_origins=origins, log_level=settings.log_level)


def create_service() -> ProfileService:
    """포트 구현체를 생성해 서비스를 조립함."""
    return ProfileService()
```

- presentation은 infrastructure 타입을 직접 받지 않음. bootstrap이 application DTO(`ApiConfig`)로 변환해 전달
- `create_service()`의 설정 로딩·어댑터 생성은 API 구현 단계에서 추가

#### 6단계: FastAPI 진입점 작성 (`app/presentation/api.py`)

```python
"""profile 서비스 FastAPI 진입점. 요청 변환·서비스 호출·오류 응답만 담당함."""
import logging

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.application.models import ApiConfig
from app.application.services import ProfileService


def create_app(service: ProfileService | None = None, config: ApiConfig | None = None) -> FastAPI:
    """FastAPI 앱을 생성함.

    인자: service·config를 주입하면 그대로 사용하고, 없으면 bootstrap으로 조립함(테스트는 가짜 주입).
    반환값: 경로·CORS 미들웨어가 등록된 FastAPI 앱임.
    """
    if config is None:
        from app.bootstrap import load_api_config  # 지연 import: 주입 시 환경변수를 읽지 않음

        config = load_api_config()
    logging.basicConfig(level=config.log_level)

    app = FastAPI(title="profile", version="0.1.0")
    app.add_middleware(
        CORSMiddleware,
        allow_origins=config.cors_allowed_origins,  # CORS_ALLOWED_ORIGINS, 하드코딩 금지
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    cached_service = service

    def get_service() -> ProfileService:
        """주입된 서비스를 우선 반환하고, 없으면 최초 호출 시 한 번만 조립함."""
        nonlocal cached_service
        if cached_service is None:
            from app.bootstrap import create_service

            cached_service = create_service()
        return cached_service

    @app.get("/health")
    def health() -> dict[str, str]:
        """기동 확인용 헬스체크. 백킹서비스 연결 여부는 확인하지 않음."""
        return {"status": "UP"}

    return app
```

- `/health`는 서비스 조립(`get_service`)을 호출하지 않으므로 백킹서비스 연결 정보 없이도 응답함
- 업무 경로 함수는 API 구현 단계에서 `get_service()`를 통해 서비스를 호출하도록 추가

#### 7단계: 실행 스크립트 작성 (`run_api.py`)

프로젝트 루트(`{service-name}/`)에 아래 표준 형식으로 작성함.

```python
"""profile API 서버 실행 스크립트."""
import os

import uvicorn

if __name__ == "__main__":
    uvicorn.run(
        "app.presentation.api:create_app",
        factory=True,
        host="0.0.0.0",
        port=int(os.getenv("SERVER_PORT", "8080")),
    )
```

#### 8단계: 헬스체크 테스트 작성 (`tests/test_health.py`)

```python
"""표현 계층 헬스체크 테스트."""
from fastapi.testclient import TestClient

from app.application.models import ApiConfig
from app.presentation.api import create_app


class FakeService:
    """서비스 모양의 가짜. 헬스체크가 서비스 조립 없이 동작함을 확인하는 용도."""


def test_health_returns_up_without_backing_services():
    """환경변수·백킹서비스 없이 /health가 UP을 반환함."""
    app = create_app(FakeService(), ApiConfig())
    response = TestClient(app).get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "UP"}
```

#### 9단계: 설치·기동 검증

아래 검증 방법의 명령을 서비스별로 실행함.

**검토**
- 설치·import·테스트·정적 점검·기동 성공 여부 확인
- Python 계층 표준 §7 DIP 위반 신호 점검
- 주석 표준(모듈 docstring) 준수 여부 검토

### 검증 방법

```bash
cd {service-name}
# Windows는 .venv/bin/python 대신 .venv\Scripts\python.exe 사용

# 1. 의존성 설치 확인
.venv/bin/python -m pip check

# 2. import 확인 (계층 모듈 로딩)
.venv/bin/python -c "import app.bootstrap, app.presentation.api"

# 3. 테스트 수집·실행
.venv/bin/python -m pytest --collect-only -q
.venv/bin/python -m pytest -q

# 4. 정적 점검 (docstring 누락·import 정렬, 타입 검사)
.venv/bin/python -m ruff check app tests
.venv/bin/python -m mypy            # pyright 사용 시: pyright app

# 5. DIP 금지 import 점검 (python-layered-architecture-guide §7.1, 두 명령 모두 결과 없어야 통과)
grep -rnE "^(from|import) (psycopg|sqlalchemy|redis|httpx|requests|aiokafka|aio_pika)" app/application app/domain
grep -rn "infrastructure" app/presentation app/application app/domain

# 6. 기동 확인 (실행 프로파일 작성 전이므로 직접 실행, 확인 후 프로세스 종료)
SERVER_PORT={port} .venv/bin/python run_api.py &
curl -s http://localhost:{port}/health      # {"status":"UP"} 응답 확인
```

- 5번 두 번째 명령은 주석·docstring의 단어도 검출하므로 presentation·application·domain 주석에  
  `infrastructure` 단어를 쓰지 않음
- 실행 프로파일 작성 후에는 `run-backend.py`로 기동함 (`run-profile-python.md` 참조)

## 출력 형식

- **pyproject.toml**: `[project]` 런타임 의존성, `[project.optional-dependencies].dev`, `[tool.ruff]`, `[tool.mypy]`,  
  `[tool.pytest.ini_options]` 포함, 버전 플레이스홀더 없음
- **app/**: Python 계층 표준 §3 트리, 모든 모듈에 역할 docstring
- **settings.py**: `ApiSettings`(CORS·로그) + `Settings`(백킹서비스 연결), 이름·타입만 정의, 비밀값은 `SecretStr`
- **bootstrap.py**: `load_api_config()`, `create_service()`
- **api.py**: `create_app(service=None, config=None)`, `GET /health` → `{"status": "UP"}`
- **run_api.py**: 표준 형식(`factory=True`, `SERVER_PORT` 환경변수)

## 품질 기준

- [ ] 서비스마다 독립 `pyproject.toml` 존재, 공통 모듈·루트 빌드 파일 없음
- [ ] `pyproject.toml`에 버전 플레이스홀더 없이 실제 버전 기입 완료
- [ ] `{service-name}/.venv` 생성 및 `pip install -e ".[dev]"`(또는 poetry 설치) 성공
- [ ] `app/` 4계층 골격과 `bootstrap.py` 존재, 계층 폴더 추가 없음
- [ ] `settings.py`에 환경변수 placeholder만 정의 (연결 정보·비밀값 하드코딩 없음)
- [ ] `create_app(service=None, config=None)` 형식, CORS Origin은 `CORS_ALLOWED_ORIGINS`에서 주입
- [ ] `pytest` 통과 (`/health` → `{"status": "UP"}`)
- [ ] `ruff check` 통과 (D1 규칙: 모듈·공개 클래스·공개 함수 docstring 누락 없음)
- [ ] `mypy`(또는 `pyright`) 통과
- [ ] Python 계층 표준 §7.1 자동 점검 명령 결과 없음
- [ ] `run_api.py` 직접 기동 후 `curl /health` 응답 확인

## 주의사항

- Python·FastAPI 버전은 `dev-plan.md`의 '10-5. 기술스택 정보' 참조
- Java 전용 산출물(`gradlew`, `settings.gradle`, `build.gradle`, `application.yml`, `common/`) 생성 금지
- Java 전용 레퍼런스(`java-*.md`, `standard_package_structure.md`) 사용 금지
- Windows에서는 `.venv/bin/python` 대신 `.venv\Scripts\python.exe` 사용
- 가상환경은 반드시 `{service-name}/.venv`에 생성 (다른 위치면 `run-backend.py`가 현재 Python으로 실행해 의존성 누락)
- 환경변수 실제 값은 이 단계에서 설정하지 않음 (`backing-service-setup.md` 단계에서 `.env.example`로 통일)
- `/health`는 인증 대상에서 제외하는 공개 경로
- 참조 파일 경로는 `{NPD_PLUGIN_DIR}`을 절대 경로로 치환하여 사용
