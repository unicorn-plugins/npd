# 백엔드 API 구현 가이드 (Python/FastAPI)

> **적용 조건**: `BACKEND_STACK == PYTHON`인 경우에만 적용. JAVA는 `backend-api-dev.md` 사용  
> **준수 표준**: `python-layered-architecture-guide.md`(§2 필수 규칙, §5 계층별 작성, §5.8 테스트, §7 DIP 점검),  
> `python-comment-guide.md`(docstring 형식, §6 계층별 주석 포인트)

## 목적

API 설계서 기반으로 서비스별 domain·application·infrastructure·presentation 계층과 조립 지점을 구현하고  
가짜 포트 주입 단위 테스트를 작성함.

## 입력 (이전 단계 산출물)

| 산출물 | 탐색 방법 | 활용 방법 |
|--------|----------|----------|
| 종합 개발 계획서 (통합 맥락) | `docs/develop/dev-plan.md` | 서비스 목록, 개발 순서, 의존성, 아키텍처 결정사항 |
| API 설계서 | `docs/design/api/` 하위 `*.yaml` | 엔드포인트·스키마 구현 기준 |
| 데이터 설계서 | `docs/design/database/` 하위 `*.md` | 테이블 컬럼, 관계, 인덱스, 제약조건 |
| 패키지 구조 | `docs/design/class/package-structure.md` | 서비스별 `app/` 계층 트리 |
| 클래스 설계서 | `docs/design/class/` 하위 | 포트·어댑터·DTO 이름과 관계 |
| 행위 계약 테스트 | `test/design-contract/{service-name}/` | **행위 참고 자료** — alt/else 분기를 참고하여 구현 시 누락 방지 |
| 서비스 프로젝트 골격 | `{service-name}/pyproject.toml`, `{service-name}/app/` | 환경 구성 단계 산출물 (`backend-env-setup-python.md`) |
| 백킹서비스 연결 정보 | `.env.example` | DB/Redis/MQ 연결 설정 |
| Python 계층 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md` | 계층·포트·조립·테스트 작성 표준 |
| Python 주석 표준 | `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md` | docstring·주석 작성 표준 |
| 테스트 코드 표준 | `{NPD_PLUGIN_DIR}/resources/references/standard_testcode.md` | 테스트 작성 공통 원칙 |
| 서비스 실행기 | `{NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py` | 서비스 기동 검증 |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| API 구현 코드 | `{service-name}/app/` (domain, application, infrastructure, presentation, `bootstrap.py`) |
| DB 마이그레이션 | `{service-name}/alembic/`, `{service-name}/alembic.ini` (DB 사용 서비스) |
| 단위 테스트 코드 | `{service-name}/tests/` |
| 패키지 구조도 | `docs/develop/dev/{service-name}-package-structure.md` |

## 방법론

### 작성 원칙

- **계층·DIP 필수 규칙** (Python 계층 표준 §2)
  - 포트는 `application/ports.py`에 두고 쓰는 쪽(application)이 소유
  - 구현체 생성·주입은 `app/bootstrap.py`에서만 수행
  - import 방향은 presentation·infrastructure → application → domain만 허용
- **아키텍처 패턴**: Python 백엔드는 dev-plan의 패턴 표기(Layered/Clean)와 무관하게 Layered(DIP) 단일 구조 적용
  - Java Clean 아키텍처의 UseCase·Gateway 용어 대신 클래스 설계서의 `{역할}Port`·`{기술}{대상}` 이름 사용
- **주석 표준**: 모듈·공개 클래스·공개 함수·포트 메서드 docstring 필수, 명사체 (`python-comment-guide.md`)
  - 포트 docstring에 입력 전제·반환값·예외·부수효과를 모두 기술
- **API 설계서 일관성**: API 설계서의 모든 엔드포인트(경로·메서드·상태코드·스키마)를 누락 없이 presentation에 구현
- **행위 계약 참고**: `test/design-contract/{service-name}/`의 각 it() 케이스를 참고하여 alt/else 분기 누락 방지  
  (테스트 실행은 불요)
- **인증 방식은 설계서에서 확인 후 적용**: `dev-plan.md` 섹션 10-3과 API 설계서 `components/securitySchemes` 확인
- **DB 접근 방식**: 환경 구성 단계에서 정한 서비스별 방식(동기 기본 / 비동기) 유지
  - 비동기 포트(MQ 발행·AI 호출)를 같은 요청 흐름에서 쓰는 서비스는 비동기 방식으로 통일
- **단위 테스트**: 포트 모양의 가짜(덕 타이핑)를 주입하여 DB·브로커 없이 검증 (Python 계층 표준 §5.8)

### 작성 순서

**준비**

**설계 산출물 탐색 절차:**
```
1. docs/develop/dev-plan.md를 읽어 서비스 목록, 입력 파일 매핑(섹션 8) 확인
2. 매핑 테이블에 명시된 파일만 로드:
   - API 명세: docs/design/api/{service-name}-api.yaml
   - DB 설계: docs/design/database/{service-name}.md
   - 패키지 구조: docs/design/class/package-structure.md
3. 행위 계약 테스트 확인: test/design-contract/{service-name}/*.spec.ts
4. 누락 파일이 있으면 오케스트레이터에 보고 (직접 탐색하지 않음)
```

- 서비스별 설계 산출물 분석: API 설계서, 데이터 설계서, 행위 계약 테스트 순서로 파악
- 서비스 간 의존성 분석: `dev-plan.md` 기반으로 독립 서비스와 의존 서비스 구분 (병렬 처리 가이드 참조)
- 패키지 구조도 작성: 클래스 설계서와 일치하도록 모든 모듈·클래스를 포함한 트리 텍스트로 작성
  - 결과 파일: `docs/develop/dev/{service-name}-package-structure.md` (출력 형식 예시 참조)

**실행 (서비스별 반복, 계층 순서: domain → application → infrastructure → presentation → bootstrap)**

이하 예시는 `sample-클래스설계서-python.puml`의 회원 프로파일 서비스(`profile`) 기준이며, 이름은 설계서에 맞게 변경함.

#### 1단계: domain 구현 (`app/domain/`)

데이터 설계서·클래스 설계서의 엔티티·값 객체·업무 규칙을 순수 Python으로 작성함.

- 엔티티·값 객체: `@dataclass(frozen=True)` 또는 `Enum`
- 업무 규칙: 입출력·네트워크·파일 접근 없는 순수 함수
- import 허용 범위: 표준 라이브러리만 (pydantic·SQLAlchemy 포함 외부 기술 금지)

```python
"""회원 엔티티와 회원 등급 규칙."""
from dataclasses import dataclass
from datetime import date
from enum import Enum


class MemberGrade(Enum):
    """회원 등급. 누적 이용 금액 기준으로 결정됨."""

    BASIC = "BASIC"
    SILVER = "SILVER"
    GOLD = "GOLD"


@dataclass(frozen=True)
class Member:
    """회원 엔티티. 저장소 기술과 무관한 업무 표현임."""

    member_id: str
    name: str
    email: str
    grade: MemberGrade
    joined_at: date


def decide_grade(total_amount: int, gold_threshold: int, silver_threshold: int) -> MemberGrade:
    """누적 이용 금액으로 회원 등급을 결정함.

    인자: 임계값은 설정에서 주입받음(도메인 상수 외부화). 금액 단위는 원임.
    """
    if total_amount >= gold_threshold:
        return MemberGrade.GOLD
    if total_amount >= silver_threshold:
        return MemberGrade.SILVER
    return MemberGrade.BASIC
```

#### 2단계: application 구현 (`app/application/`)

##### 2-1. DTO·오류 모델 (`models.py`)

API 설계서의 `components/schemas`를 pydantic 모델로 옮김.

| OpenAPI 스키마 | pydantic 표현 |
|---------------|--------------|
| `type: string` / `integer` / `number` / `boolean` | `str` / `int` / `float` / `bool` |
| `format: date` / `date-time` | `datetime.date` / `datetime.datetime` |
| `enum: [...]` | `Literal[...]` 또는 `Enum` |
| `required`에 포함 | 기본값 없는 필드 |
| `nullable: true` 또는 비필수 | `타입 \| None = None` |
| `pattern`, `minLength`·`maxLength` | `Field(pattern=..., min_length=..., max_length=...)` |
| `minimum`, `maximum` | `Field(ge=..., le=...)` |
| `description` | `Field(description=...)` (OpenAPI 문서에 노출) |
| camelCase 속성명 | `ConfigDict(alias_generator=to_camel, populate_by_name=True)` |

```python
"""profile 서비스 요청·응답·오류 모델(DTO)과 공통 규약."""
from pydantic import BaseModel, ConfigDict, Field
from pydantic.alias_generators import to_camel


class ProfileError(Exception):
    """계층 공통 오류. presentation이 status_code와 오류 응답 본문으로 변환함.

    오류 코드: not_found(404), duplicate_email(409), invalid_request(400)
    """

    def __init__(self, code: str, message: str, status_code: int = 400):
        super().__init__(message)
        self.code, self.message, self.status_code = code, message, status_code


class CamelModel(BaseModel):
    """API 설계서의 camelCase 속성명과 Python snake_case 필드를 연결하는 공통 기반 모델."""

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)


class MemberCreateRequest(CamelModel):
    """회원 등록 요청 (POST /members)."""

    name: str = Field(min_length=1, max_length=50, description="회원 이름")
    email: str = Field(max_length=100, description="이메일, 서비스 내 중복 불가")


class MemberResponse(CamelModel):
    """회원 조회·등록 응답."""

    member_id: str
    name: str
    email: str
    grade: str


class ErrorResponse(CamelModel):
    """오류 응답 본문. API 설계서의 공통 오류 스키마와 필드를 일치시킴."""

    code: str
    message: str
```

- `dev-plan.md` 섹션 10-1의 공통 규약(오류 응답, 페이지 응답 등)은 서비스마다 이 파일에 정의 (서비스 간 공유 모듈 없음)
- 환경 구성 단계에서 만든 `ApiConfig`는 그대로 유지

##### 2-2. 포트 (`ports.py`)

```python
"""profile 서비스 애플리케이션 포트(Protocol) 정의."""
from abc import abstractmethod
from typing import Protocol

from app.domain.member import Member


class MemberRepositoryPort(Protocol):
    """회원 정보를 영속 저장소에서 조회·저장하는 계약."""

    @abstractmethod
    def find_by_id(self, member_id: str) -> Member | None:
        """회원 1건을 조회함.

        인자: member_id는 도메인 검증을 통과한 값만 전달함.
        반환값: 회원이 없으면 None임.
        부수효과: 없음(읽기 전용).
        """

    @abstractmethod
    def save(self, member: Member) -> Member:
        """회원 1건을 저장함.

        반환값: 저장소가 부여한 값(식별자 등)이 반영된 회원임.
        예외: email 중복 시 ProfileError("duplicate_email", 409)를 발생시킴.
        부수효과: 저장소에 회원 1건 기록.
        """


class MemberCachePort(Protocol):
    """회원 조회 결과를 임시 보관하는 계약."""

    @abstractmethod
    def get(self, member_id: str) -> Member | None:
        """캐시된 회원을 반환함. 캐시 미스·캐시 장애 시 None을 반환하여 조회 흐름을 막지 않음."""

    @abstractmethod
    def put(self, member: Member, ttl_seconds: int) -> None:
        """회원을 캐시에 저장함. ttl_seconds 경과 후 자동 만료됨."""
```

- 포트 메서드에 `@abstractmethod` 필수 (누락 시 구현을 빠뜨린 메서드가 오류 없이 `None` 반환)
- 인자·반환 타입은 domain·DTO·표준 타입만 사용 (SQLAlchemy 모델·Redis 타입 등 외부 SDK 타입 금지)

##### 2-3. 서비스 (`services.py`)

`dev-plan.md`의 서비스별 내부 흐름과 행위 계약 테스트의 it() 케이스를 참고하여 구현함.

```python
"""profile 서비스 비즈니스 흐름."""
from app.domain.member import Member

from .models import MemberResponse, ProfileError
from .ports import MemberCachePort, MemberRepositoryPort


class ProfileService:
    """회원 조회·등록 유스케이스를 제공함.

    저장소·캐시는 생성자로 주입받은 포트(MemberRepositoryPort, MemberCachePort)에 맡김.
    구현체 생성은 하지 않으며, 조립은 app/bootstrap.py가 담당함.
    """

    def __init__(self, repository: MemberRepositoryPort, cache: MemberCachePort, cache_ttl_seconds: int):
        self.repository, self.cache, self.cache_ttl_seconds = repository, cache, cache_ttl_seconds

    def get_member(self, member_id: str) -> MemberResponse:
        """회원을 조회함.

        방법: 캐시를 먼저 조회하고, 미스이면 저장소에서 읽어 캐시에 저장함.
        예외: 회원이 없으면 ProfileError("not_found", 404)를 발생시킴.
        """
        member = self.cache.get(member_id) or self.repository.find_by_id(member_id)
        if member is None:
            raise ProfileError("not_found", "회원을 찾을 수 없음.", 404)
        self.cache.put(member, self.cache_ttl_seconds)
        return self._to_response(member)

    def _to_response(self, member: Member) -> MemberResponse:
        """도메인 엔티티를 응답 DTO로 변환함."""
        return MemberResponse(member_id=member.member_id, name=member.name,
                              email=member.email, grade=member.grade.value)
```

- 서비스 안에서 구현체 생성·외부 기술 import 금지 (pydantic 등 데이터 검증 라이브러리만 허용)
- 비즈니스 예외는 `models.py`의 계층 공통 오류 사용
- 여러 저장소 변경을 한 트랜잭션으로 묶어야 하면 `UnitOfWorkPort`를 포트로 정의하고 infrastructure에서 구현
- 비동기 방식 서비스는 포트·서비스 메서드를 `async def`로 정의

#### 3단계: infrastructure 구현 (`app/infrastructure/`)

외부 라이브러리 import는 이 계층에만 둠. 어댑터는 포트를 명시적으로 상속함.

##### 3-1. DB 연결 (`database.py`)

```python
"""SQLAlchemy 엔진·세션 팩토리 생성."""
from sqlalchemy import URL, create_engine
from sqlalchemy.orm import Session, sessionmaker

from .settings import Settings


def create_database_url(settings: Settings) -> URL:
    """환경변수 설정으로 SQLAlchemy 연결 URL을 만듦.

    방법: 비밀번호의 특수문자가 깨지지 않도록 문자열 조합 대신 URL.create를 사용함.
    """
    return URL.create(
        "postgresql+psycopg",  # DB 유형·드라이버에 맞춰 교체 (backend-env-setup-python.md 드라이버 표)
        username=settings.db_username,
        password=settings.db_password.get_secret_value(),
        host=settings.db_host,
        port=settings.db_port,
        database=settings.db_name,
    )


def create_session_factory(settings: Settings) -> sessionmaker[Session]:
    """커넥션 풀을 가진 엔진과 세션 팩토리를 생성함. 애플리케이션 수명 동안 하나만 사용함."""
    engine = create_engine(create_database_url(settings), pool_pre_ping=True)
    return sessionmaker(engine, expire_on_commit=False)
```

- 비동기 방식은 `sqlalchemy.ext.asyncio`의 `create_async_engine`·`async_sessionmaker`·`AsyncSession` 사용

##### 3-2. ORM 매핑 (`orm_models.py`)

데이터 설계서의 테이블·컬럼·제약조건과 일치시킴.

```python
"""profile 서비스 SQLAlchemy 테이블 매핑."""
from datetime import date, datetime

from sqlalchemy import String, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    """ORM 매핑 기반 클래스. Alembic 자동 생성의 메타데이터 기준임."""


class TimestampMixin:
    """생성·수정 시각 공통 컬럼. 서비스마다 이 파일에 정의함(공통 모듈 없음)."""

    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())


class MemberRow(TimestampMixin, Base):
    """members 테이블 행."""

    __tablename__ = "members"

    member_id: Mapped[str] = mapped_column(String(22), primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
    email: Mapped[str] = mapped_column(String(100), unique=True)
    grade: Mapped[str] = mapped_column(String(10))
    joined_at: Mapped[date]
```

- PK 전략·연관관계(1:N, N:M)·인덱스는 데이터 설계서 기준 (`ForeignKey`, `relationship`, `Index`)
- `nullable`·길이·`unique` 제약은 데이터 설계서의 제약조건과 일치

##### 3-3. Repository 어댑터 (`{기술}_{대상}_repository.py`)

```python
"""PostgreSQL 기반 회원 저장소 어댑터."""
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session, sessionmaker

from app.application.models import ProfileError
from app.application.ports import MemberRepositoryPort
from app.domain.member import Member, MemberGrade

from .orm_models import MemberRow


class PostgresMemberRepository(MemberRepositoryPort):
    """MemberRepositoryPort를 SQLAlchemy 세션으로 구현함."""

    def __init__(self, session_factory: sessionmaker[Session]):
        self.session_factory = session_factory

    def find_by_id(self, member_id: str) -> Member | None:
        """회원 1건을 조회함. 없으면 None을 반환함."""
        with self.session_factory() as session:
            row = session.get(MemberRow, member_id)
            return self._to_domain(row) if row else None

    def save(self, member: Member) -> Member:
        """회원 1건을 저장함.

        예외: email unique 제약 위반 시 ProfileError("duplicate_email", 409)로 변환함.
        """
        try:
            with self.session_factory.begin() as session:  # 블록 종료 시 commit, 예외 시 rollback
                session.add(MemberRow(member_id=member.member_id, name=member.name, email=member.email,
                                      grade=member.grade.value, joined_at=member.joined_at))
        except IntegrityError as error:
            raise ProfileError("duplicate_email", "이미 등록된 이메일임.", 409) from error
        return member

    @staticmethod
    def _to_domain(row: MemberRow) -> Member:
        """ORM 행을 도메인 엔티티로 변환함."""
        return Member(member_id=row.member_id, name=row.name, email=row.email,
                      grade=MemberGrade(row.grade), joined_at=row.joined_at)
```

- 행위 계약 테스트의 조회 조건은 `select(...).where(...)` 문으로 구현
- ORM 행 객체를 어댑터 밖으로 반환하지 않음 (domain 엔티티 또는 DTO로 변환)

##### 3-4. Alembic 마이그레이션 (DB 사용 서비스)

테이블은 Alembic 마이그레이션으로 생성함 (Java의 `JPA_DDL_AUTO=update` 대체).

```bash
cd {service-name}
.venv/bin/python -m alembic init alembic          # 비동기 방식: alembic init -t async alembic
```

`alembic/env.py`에서 메타데이터와 연결 URL을 연결함.

```python
from app.infrastructure.database import create_database_url
from app.infrastructure.orm_models import Base
from app.infrastructure.settings import load_settings

# 연결 URL은 alembic.ini에 쓰지 않고 환경변수 설정에서 읽음. configparser 보간을 피하려고 %를 이스케이프함.
url = create_database_url(load_settings()).render_as_string(hide_password=False)
config.set_main_option("sqlalchemy.url", url.replace("%", "%%"))
target_metadata = Base.metadata
```

```bash
# 마이그레이션 생성 (생성된 스크립트는 데이터 설계서와 대조 후 커밋)
.venv/bin/python -m alembic revision --autogenerate -m "create profile tables"
# 적용 (실행 프로파일의 DB 환경변수 필요)
.venv/bin/python -m alembic upgrade head
```

- `alembic.ini`의 `sqlalchemy.url`에 실제 접속 정보 기재 금지
- `env.py`의 `load_settings()`는 `Settings` 전체 필수 값을 요구하므로, 마이그레이션 실행 시 실행 프로파일과 같은  
  환경변수를 설정하거나 DB 전용 설정 클래스를 분리하여 사용

##### 3-5. 캐시 어댑터 (캐시 사용 서비스)

```python
"""Redis 기반 회원 캐시 어댑터."""
import json
import logging

import redis

from app.application.ports import MemberCachePort
from app.domain.member import Member

logger = logging.getLogger(__name__)


class RedisMemberCache(MemberCachePort):
    """MemberCachePort를 Redis로 구현함. 캐시 장애는 조회 실패로 전파하지 않음."""

    def __init__(self, client: redis.Redis):
        self.client = client

    def get(self, member_id: str) -> Member | None:
        """캐시된 회원을 반환함. 미스·장애 시 None을 반환함."""
        try:
            raw = self.client.get(f"member:{member_id}")
        except redis.RedisError:
            # 캐시는 보조 수단이므로 장애 시 저장소 조회로 진행함(포트 계약). 원인 파악을 위해 경고 로그를 남김.
            logger.warning("회원 캐시 조회 실패", exc_info=True)
            return None
        return self._from_json(raw) if raw else None
```

- `_from_json`·`put` 등 나머지 메서드도 같은 원칙으로 구현
- Redis 클라이언트는 bootstrap에서 생성하여 주입 (`redis.Redis(host=..., port=..., password=..., db=...)`)

#### 4단계: presentation 구현 (`app/presentation/api.py`)

API 설계서의 모든 엔드포인트를 `create_app` 안에 경로 함수로 구현함.

```python
"""profile 서비스 FastAPI 진입점. 요청 변환·서비스 호출·오류 응답만 담당함."""
import logging

from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse

from app.application.models import ApiConfig, ErrorResponse, MemberCreateRequest, MemberResponse, ProfileError
from app.application.services import ProfileService


def create_app(service: ProfileService | None = None, config: ApiConfig | None = None) -> FastAPI:
    """FastAPI 앱을 생성함.

    인자: service·config를 주입하면 그대로 사용하고, 없으면 bootstrap으로 조립함.
    반환값: 경로·CORS·오류 처리기가 등록된 FastAPI 앱임.
    """
    if config is None:
        from app.bootstrap import load_api_config

        config = load_api_config()
    logging.basicConfig(level=config.log_level)
    app = FastAPI(title="profile", version="1.0.0")
    app.add_middleware(CORSMiddleware, allow_origins=config.cors_allowed_origins, allow_credentials=True,
                       allow_methods=["*"], allow_headers=["*"])
    cached_service = service

    def get_service() -> ProfileService:
        """주입된 서비스를 우선 반환하고, 없으면 최초 호출 시 한 번만 조립함."""
        nonlocal cached_service
        if cached_service is None:
            from app.bootstrap import create_service

            cached_service = create_service()
        return cached_service

    @app.exception_handler(ProfileError)
    async def handle_profile_error(request: Request, error: ProfileError) -> JSONResponse:
        """서비스 오류를 status_code와 공통 오류 응답 본문으로 변환함."""
        body = ErrorResponse(code=error.code, message=error.message).model_dump(by_alias=True)
        return JSONResponse(status_code=error.status_code, content=body)

    @app.get("/health")
    def health() -> dict[str, str]:
        """기동 확인용 헬스체크."""
        return {"status": "UP"}

    @app.get("/members/{member_id}", response_model=MemberResponse,
             responses={404: {"model": ErrorResponse}}, tags=["회원"])
    def get_member(member_id: str) -> MemberResponse:
        """회원 조회 (operationId: getMember)."""
        return get_service().get_member(member_id)

    return app
```

**경로 함수 작성 기준:**
- 경로·메서드·`status_code`·`response_model`·`responses`·`tags`는 API 설계서와 일치
- 경로 함수 안에는 요청 변환·서비스 호출·오류 응답만 둠 (업무 판단 금지)
- 오류 변환: 계층 공통 오류 → `exception_handler`로 HTTP 상태·오류 본문 변환
  - 요청 검증 실패(422)를 설계서의 400 형식으로 바꿔야 하면 `RequestValidationError` 처리기 추가
- 엔드포인트가 많으면 `presentation/{resource}_routes.py`에 `APIRouter`로 분리하고 `create_app`에서 `include_router`
- 비동기 방식 서비스는 경로 함수를 `async def`로 정의하고 서비스 메서드를 `await`
- OpenAPI 문서는 FastAPI가 `/docs`, `/openapi.json`으로 자동 제공 (별도 Swagger 설정 불필요)

**CORS 설정 필수 준수사항:**
- 허용 Origin은 `CORS_ALLOWED_ORIGINS` 환경변수 → `settings.py` → bootstrap(`ApiConfig`) 경로로만 주입
- `allow_origins=["http://localhost:3000"]` 같은 하드코딩 금지
- 운영 환경에서 `CORS_ALLOWED_ORIGINS` 변경만으로 허용 도메인 제어 가능해야 함

**인증 구현:**

먼저 인증 방식을 식별함:
1. `docs/develop/dev-plan.md` 섹션 10-3의 인증 방식 확인
2. API 설계서(`docs/design/api/*.yaml`)의 `components/securitySchemes` 확인
3. 클래스 설계서의 인증 관련 포트·어댑터 확인

**[JWT 인증인 경우]**

| 구성 요소 | 위치 | 역할 |
|----------|------|------|
| `Principal` | `application/models.py` | 인증 주체 DTO (`user_id`, `username`, `authority`) |
| `TokenVerifierPort` | `application/ports.py` | 토큰 검증 계약 (`verify(token) -> Principal`, 실패 시 401 오류) |
| `AuthService` | `application/services.py` | 토큰 검증 흐름 (포트 호출) |
| `JwtTokenVerifier` | `infrastructure/jwt_token_verifier.py` | JWT 라이브러리로 서명·만료 검증 (`JWT_SECRET` 사용) |
| 인증 의존성 | `presentation/api.py` | `HTTPBearer`로 Bearer 토큰 추출 → `AuthService.verify` 호출 |

- `create_app(service=None, config=None, auth=None)` 형태로 `AuthService`도 주입 가능하게 열어 둠
- 공개 경로(`/health`, `/docs`, `/openapi.json`, 설계서의 비인증 API)는 인증 의존성 미적용
- JWT 라이브러리 선택(PyJWT 등)과 API 사용법은 구현 시 공식 문서로 확인
- `JWT_SECRET`은 모든 서비스가 동일 값 사용

**[OAuth2/OIDC 소셜 로그인인 경우]** (Google, 카카오, 네이버 등)

> **전제 조건**: OAuth2 Provider의 Client ID/Secret이 `.env`에 설정되어 있어야 통합 테스트 가능  
> 오케스트레이터(SKILL.md)가 Step 3 진입 전에 사용자에게 크리덴셜을 요청함  
> - 크리덴셜이 `.env`에 있으면: 코드 구현 + 통합 테스트 모두 수행  
> - "코드 구현만 진행" 지시를 받으면: 코드 구현만 수행, 결과에 "OAuth2 크리덴셜 미설정으로 통합 테스트 생략" 기재
>
> 구현 패턴: `{NPD_PLUGIN_DIR}/resources/guides/develop/oauth-guide.md`의 FastAPI 백엔드 구현 절

- 공급자 콜백 경로는 presentation, 공급자 토큰 교환·사용자 정보 조회는 infrastructure 어댑터(`OAuthProviderPort` 구현)
- 설계서에 명시된 Provider만 구현, Client ID/Secret은 환경변수로 주입

**[JWT + OAuth2 하이브리드인 경우]**
- OAuth2 인증 성공 후 application 서비스가 `TokenIssuerPort`로 자체 JWT 발급
- API 호출은 JWT(Bearer)로 인증, 로그인은 OAuth2로 처리

#### 5단계: bootstrap 구현 (`app/bootstrap.py`)

```python
"""profile 서비스 조립 지점. 설정 로딩 → 구현체 생성 → 서비스 조립을 이곳에서만 수행함."""
import redis

from app.application.models import ApiConfig
from app.application.services import ProfileService
from app.infrastructure.database import create_session_factory
from app.infrastructure.postgres_member_repository import PostgresMemberRepository
from app.infrastructure.redis_member_cache import RedisMemberCache
from app.infrastructure.settings import load_api_settings, load_settings


def load_api_config() -> ApiConfig:
    """API 진입점 설정(CORS·로그 레벨)을 읽어 application DTO로 변환함."""
    settings = load_api_settings()
    origins = [origin.strip() for origin in settings.cors_allowed_origins.split(",") if origin.strip()]
    return ApiConfig(cors_allowed_origins=origins, log_level=settings.log_level)


def create_service() -> ProfileService:
    """설정을 읽어 저장소·캐시 어댑터를 생성하고 서비스를 조립함.

    예외: 필수 환경변수가 없으면 ValidationError를 발생시킴(누락 환경변수 이름이 메시지에 포함됨).
    """
    settings = load_settings()
    password = settings.redis_password.get_secret_value() if settings.redis_password else None
    redis_client = redis.Redis(host=settings.redis_host, port=settings.redis_port,
                               password=password, db=settings.redis_database)
    return ProfileService(
        repository=PostgresMemberRepository(create_session_factory(settings)),
        cache=RedisMemberCache(redis_client),
        cache_ttl_seconds=settings.member_cache_ttl_seconds,
    )
```

- 구현체 선택 기준(설정값별 어댑터)은 이 파일에만 둠
- 도메인 상수(가격·수수료·임계값·TTL 등)는 `settings.py` 필드(환경변수)로 정의하여 서비스에 주입  
  (예: `member_cache_ttl_seconds`)
- 클라이언트(엔진·Redis·HTTP·브로커)는 한 번만 생성하여 재사용. 종료 정리가 필요하면 `create_app`의 lifespan에서 처리

#### 6단계: 단위 테스트 작성 (`tests/`)

Python 계층 표준 §5.8과 테스트코드표준(`standard_testcode.md`)을 준용함.

**가짜 주입 원칙:**
- 서비스 테스트: 포트 모양의 가짜(상속 없이 메서드 모양만 맞춤)를 주입하여 업무 규칙만 검증
- 표현 계층 테스트: 가짜 서비스를 `create_app(FakeService(), ApiConfig())`에 주입하고 `TestClient`로 검증
- 가짜는 호출 기록(`calls`)을 남겨 "캐시 적중 시 저장소를 부르지 않음" 같은 행위까지 확인
- `unittest.mock`은 가짜 작성이 과도한 경우에만 보조로 사용

**서비스 테스트 예시:**
```python
"""ProfileService 업무 규칙 테스트."""
from datetime import date

import pytest

from app.application.models import ProfileError
from app.application.services import ProfileService
from app.domain.member import Member, MemberGrade

MEMBER = Member("M-0001", "홍길동", "user@example.com", MemberGrade.BASIC, date(2026, 1, 1))


class FakeRepository:
    def __init__(self, member=None):
        self.member, self.calls = member, []

    def find_by_id(self, member_id):
        self.calls.append(("find_by_id", member_id))
        return self.member

    def save(self, member):
        self.calls.append(("save", member))
        return member


class FakeCache:
    def __init__(self, member=None):
        self.member, self.puts = member, []

    def get(self, member_id):
        return self.member

    def put(self, member, ttl_seconds):
        self.puts.append((member, ttl_seconds))


def test_get_member_cache_hit_never_calls_repository():
    """캐시 적중 시 저장소를 조회하지 않음."""
    repository = FakeRepository()
    response = ProfileService(repository, FakeCache(MEMBER), 60).get_member("M-0001")
    assert response.member_id == "M-0001"
    assert repository.calls == []


def test_get_member_not_found_raises_404():
    """저장소에 회원이 없으면 not_found(404) 오류를 발생시킴."""
    with pytest.raises(ProfileError) as error:
        ProfileService(FakeRepository(), FakeCache(), 60).get_member("M-9999")
    assert error.value.status_code == 404
```

**표현 계층 테스트 예시:**
```python
"""profile API 경로·오류 응답 테스트."""
from fastapi.testclient import TestClient

from app.application.models import ApiConfig, MemberResponse, ProfileError
from app.presentation.api import create_app


class FakeService:
    def __init__(self, error=None):
        self.error, self.calls = error, []

    def get_member(self, member_id):
        self.calls.append(member_id)
        if self.error:
            raise self.error
        return MemberResponse(member_id=member_id, name="홍길동", email="user@example.com", grade="BASIC")


def test_get_member_returns_camel_case_body():
    """응답 본문이 API 설계서의 camelCase 속성명을 따름."""
    response = TestClient(create_app(FakeService(), ApiConfig())).get("/members/M-0001")
    assert response.status_code == 200
    assert response.json()["memberId"] == "M-0001"


def test_get_member_not_found_maps_to_404():
    """서비스 not_found 오류가 404와 공통 오류 본문으로 변환됨."""
    service = FakeService(ProfileError("not_found", "회원을 찾을 수 없음.", 404))
    response = TestClient(create_app(service, ApiConfig())).get("/members/M-9999")
    assert response.status_code == 404
    assert response.json()["code"] == "not_found"
```

**테스트 작성 기준:**
- 파일: `tests/test_{대상}.py` (예: `test_profile_service.py`, `test_presentation.py`)
- 함수: `test_{행위}_{조건}_{기대결과}` 형식, 이름으로 드러나지 않는 규칙은 한 줄 docstring
- 비동기 서비스·포트 테스트는 `async def test_...` 작성 (`asyncio_mode = "auto"` 설정 기준)
- 어댑터 테스트(선택): 실제 DB가 필요하면 docker-compose 백킹서비스 또는 testcontainers 사용
- 테스트에 실제 비밀값·개인정보 사용 금지 (가짜 값 `M-0001` 등만 사용)

#### 7단계: 정적 점검·테스트 실행 및 오류 해결

```bash
cd {service-name}
# Windows는 .venv/bin/python 대신 .venv\Scripts\python.exe 사용

# 의존성 동기화 (pyproject.toml 변경 시)
.venv/bin/python -m pip install -e ".[dev]"

# 단위 테스트
.venv/bin/python -m pytest -q

# 정적 점검: docstring 누락(D1)·import 정렬, 타입 검사
.venv/bin/python -m ruff check app tests
.venv/bin/python -m mypy                  # pyright 사용 시: pyright app

# DIP 금지 import 점검 (python-layered-architecture-guide §7.1, 결과 없어야 통과)
grep -rnE "^(from|import) (psycopg|sqlalchemy|redis|httpx|requests|aiokafka|aio_pika|jwt)" app/application app/domain
grep -rn "infrastructure" app/presentation app/application app/domain
```

- 오류 발생 시 메시지를 분석하여 해결 후 재실행
- 테스트 실패 시 프로덕션 코드의 로직을 수정하여 해결 (테스트 코드를 우회하는 방식 금지)
- §7.1 두 번째 명령은 주석의 단어도 검출하므로 presentation·application·domain 주석에 `infrastructure` 단어 미사용

**검토**
- 단위 테스트 전체 통과 여부 확인
- ruff·mypy(또는 pyright)·§7.1 점검 통과 여부 확인
- Python 계층 표준 §7 DIP 위반 신호 체크리스트 점검
- API 설계서 엔드포인트 누락 여부 확인

#### 참고: 행위 계약 테스트 활용

> **이 단계는 실행하지 않음.** 행위 계약 테스트는 참고 자료로만 활용함.

`test/design-contract/{service-name}/*.spec.ts`의 it() 케이스를 참고하여:
- 구현해야 할 API 행위(alt/else 분기)가 누락되지 않았는지 확인
- 각 분기의 기대 HTTP 상태코드와 응답 구조를 참조

실제 검증은 Step 4(API 테스트 + 브라우저 테스트)에서 수행함.

#### 7.5단계: 이벤트 발행 (메시지 브로커 연동)

Java 가이드 5.5단계에 대응하는 단계임.

##### 적용 조건

설계서(`docs/design/sequence/inner/*.puml` 또는 API 설계서) 또는 통합 맥락(`dev-plan.md`)에  
이벤트 발행 흐름이 명시된 경우에만 수행함. 명시되지 않은 서비스는 본 단계 스킵.

##### 판별 방법

- `dev-plan.md`의 "비동기 통신 정의" 섹션에서 발행 토픽 목록 확인
- 시퀀스 다이어그램에서 `-->>` 또는 `Producer` / `Publisher` 키워드 확인
- API 설계서 응답 명세에 "비동기 처리 완료 시 X 이벤트 발행" 같은 주석 확인

##### 구현 절차

**7.5.1 의존성 추가** — `pyproject.toml`의 `dependencies`에 설계서가 지정한 브로커의 클라이언트 라이브러리 추가

| 브로커 | 후보 라이브러리 | 비고 |
|--------|----------------|------|
| Kafka | `aiokafka`(비동기), `confluent-kafka` | 선택 라이브러리·버전·API는 구현 시 공식 문서로 확인 |
| RabbitMQ | `aio-pika`(비동기), `pika` | 선택 라이브러리·버전·API는 구현 시 공식 문서로 확인 |

**7.5.2 설정 외부화** — 브로커 연결 정보·토픽명을 `settings.py` 필드로 정의하고 `.env.example`에 키 등록

```python
    # MQ 사용 서비스 (Settings 클래스 필드)
    kafka_bootstrap_servers: str  # KAFKA_BOOTSTRAP_SERVERS (RabbitMQ는 rabbitmq_host·rabbitmq_port)
    event_topic_member_registered: str = "member.registered.v1"  # EVENT_TOPIC_MEMBER_REGISTERED
```

- 토픽명·컨슈머 그룹 ID는 모두 환경변수로 외부화 (토픽명 기본값은 비밀값이 아니므로 허용)

**7.5.3 발행 포트 정의** — `application/ports.py`에 `EventPublisherPort` 정의

```python
class EventPublisherPort(Protocol):
    """도메인 이벤트를 메시지 브로커로 발행하는 계약."""

    @abstractmethod
    async def publish(self, topic: str, key: str, payload: dict) -> None:
        """이벤트 1건을 발행함.

        인자: key는 같은 집합체(aggregate)의 순서를 보장하는 파티션 키임. payload는 JSON 직렬화 가능한 dict임.
        예외: 브로커 전송이 확정되지 않으면 ProfileError("event_publish_failed", 503)를 발생시킴.
        부수효과: 브로커 토픽에 메시지 1건 기록.
        """
```

**7.5.4 발행 어댑터 구현** — `infrastructure/{브로커}_event_publisher.py`에 포트 상속 어댑터 작성.  
**`logger.info()`만 수행하는 스텁 구현 금지**. 실제 브로커 전송을 호출하고 전송 결과를 확인함.

```python
"""Kafka 이벤트 발행 어댑터 (aiokafka 선택 시 예시, API는 구현 시 공식 문서로 확인)."""
import json

from aiokafka import AIOKafkaProducer
from aiokafka.errors import KafkaError

from app.application.models import ProfileError
from app.application.ports import EventPublisherPort


class KafkaEventPublisher(EventPublisherPort):
    """EventPublisherPort를 Kafka로 구현함. 프로듀서 시작·종료는 앱 lifespan에서 호출함."""

    def __init__(self, bootstrap_servers: str):
        self.bootstrap_servers = bootstrap_servers
        self.producer: AIOKafkaProducer | None = None

    async def start(self) -> None:
        """브로커 연결을 시작함.

        방법: 프로듀서는 실행 중인 이벤트 루프가 필요하므로 생성자가 아닌 이곳(lifespan 시작)에서 생성함.
        """
        self.producer = AIOKafkaProducer(bootstrap_servers=self.bootstrap_servers, acks="all")
        await self.producer.start()

    async def stop(self) -> None:
        """대기 중인 메시지를 전송하고 연결을 종료함."""
        if self.producer is not None:
            await self.producer.stop()

    async def publish(self, topic: str, key: str, payload: dict) -> None:
        """이벤트 1건을 발행하고 브로커 확인(ack)까지 대기함.

        예외: start() 전 호출이면 RuntimeError, 전송 실패 시 ProfileError("event_publish_failed", 503).
        """
        if self.producer is None:
            raise RuntimeError("KafkaEventPublisher.start()가 호출되지 않음")
        try:
            await self.producer.send_and_wait(topic, json.dumps(payload).encode("utf-8"), key=key.encode("utf-8"))
        except KafkaError as error:
            raise ProfileError("event_publish_failed", "이벤트 발행 실패.", 503) from error
```

- 서비스는 `EventPublisherPort`만 알고, 토픽명은 bootstrap이 설정에서 읽어 서비스 생성자로 주입
- 프로듀서 `start`·`stop`은 `create_app`의 lifespan에서 호출하도록 bootstrap이 정리 함수를 함께 제공

**7.5.5 트랜잭션 안전성 (Outbox 패턴)** — 비즈니스 변경과 이벤트 발행을 함께 보장해야 하는 경우 적용

1. outbox 테이블을 Alembic 마이그레이션으로 추가 (`id`, `aggregate_id`, `event_type`, `payload`, `created_at`, `published_at`)
2. 비즈니스 트랜잭션 안에서 outbox 행을 함께 저장 (`UnitOfWorkPort` 또는 Repository 어댑터의 같은 세션)
3. 별도 릴레이(프로젝트 루트 `run_outbox_relay.py` 등 실행 스크립트)가 미발행 행을 읽어  
   `EventPublisherPort`로 발행 후 `published_at` 갱신

단순 통보성 이벤트(트랜잭션 강제 보장 불요)는 서비스에서 커밋 성공 후 `publish`를 호출하는 방식으로 단순화 가능.

**7.5.6 통합 테스트 작성** — 실제 브로커로 발행·수신 한 사이클 검증

- 브로커 준비: testcontainers-python의 Kafka/RabbitMQ 모듈 또는 docker-compose 백킹서비스 브로커  
  (testcontainers 모듈 API는 구현 시 공식 문서로 확인)
- 테스트 흐름: 컨슈머 준비 → 서비스 메서드 호출(실제 발행 어댑터 주입) → 토픽에서 메시지 수신 + 페이로드 스키마 검증
- 브로커가 필요한 테스트는 `@pytest.mark.integration`으로 구분하여 단위 테스트와 분리 실행

##### 금지 사항

- `logger.info("[EVENT] ...")`만 호출하고 실제 발행하지 않는 스텁 메서드
- 모듈·함수 주석에 "Phase 3에서 Kafka 연동 완성" / "추후 구현" 같은 미루기 표기
- 토픽명을 코드 리터럴로 박기 (`"order.created.v1"` 등) — 반드시 `settings.py` 필드에서 주입

##### 품질 기준

| 항목 | 기준 |
|------|------|
| 이벤트 발행 실연동 | 통합 테스트에서 실제 브로커로 토픽 수신 확인 |
| 스텁 잔존 검출 | `grep -rnE "log(ger\|ging)?\.info\(.*\[EVENT\]" {service-name}/app/` 결과 0건 |
| 토픽명 외부화 | 브로커 토픽명·키 정책이 `settings.py` 필드에 집중 |
| 환경 변수 등록 | 본 단계에서 도입한 `KAFKA_BOOTSTRAP_SERVERS`, `EVENT_TOPIC_*` 등이 `.env.example`에 키 템플릿으로 등록 |

#### 8단계: 서비스 기동 검증

테스트를 통과해도 런타임에 환경변수 누락·DB 연결 실패·조립 오류가 발생할 수 있음.  
`run-backend.py`로 실제 서비스 기동을 확인함.

이 도구는 `{service-name}/.run/{service-name}.run.xml`(PythonConfigurationType)에서 환경변수를 추출하고  
`{service-name}/.venv`의 Python으로 `run_api.py`를 실행함. `run_api.py`를 직접 실행하면 환경변수가 누락되므로  
반드시 이 도구를 사용함.

**마이그레이션 적용 (DB 사용 서비스, 기동 전):**
```bash
cd {service-name}
# 실행 프로파일과 같은 DB 환경변수를 설정한 상태에서 실행
.venv/bin/python -m alembic upgrade head
```

**서비스 기동:**
```bash
# 개별 서비스 기동
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py {service-name}
```

**기동 확인:**
```bash
curl -s http://localhost:{port}/health
# {"status":"UP"} 응답 확인

# 핵심 API 1개 이상 실호출 (2xx 응답 확인)
curl -s -i http://localhost:{port}/{핵심 API 경로}
```

- `/health`는 서비스 조립 없이 응답하므로, 핵심 API 실호출로 bootstrap 조립·DB 연결까지 확인

**기동 실패 시:** 로그(`logs/{service-name}.log`)에서 에러를 분석하여 코드 수정 후 재시도함.

**서비스 중지:**
```bash
# 개별 서비스 중지
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py --stop {service-name}

# 전체 서비스 중지
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py --stop
```

### 병렬 처리 가이드

`dev-plan.md`의 서비스 목록을 분석하여 의존 관계를 파악함.

- **독립 서비스**: 다른 서비스의 API를 직접 호출하지 않는 서비스 → 서브에이전트로 병렬 구현
- **의존 서비스**: 선행 서비스의 API를 호출하는 서비스 → 선행 서비스 테스트 통과 후 구현 시작
- Python 서비스는 코드를 공유하지 않으므로(공통 모듈 없음) 의존 관계는 API 호출 관계만으로 판단

```
예시 (3개 서비스, user-service가 공통 의존):
  [user-service] ──완료 후──→ [order-service]
  [product-service] ──────────────────────────→ (병렬)
```

의존성 분석 방법은 `common-principles.md`의 의존성 분석 가이드를 적용함.

### 검증 방법

```bash
cd {service-name}
# 단위 테스트·정적 점검
.venv/bin/python -m pytest -q
.venv/bin/python -m ruff check app tests
.venv/bin/python -m mypy

# DIP 금지 import 점검 (결과 없어야 통과)
grep -rnE "^(from|import) (psycopg|sqlalchemy|redis|httpx|requests|aiokafka|aio_pika|jwt)" app/application app/domain
grep -rn "infrastructure" app/presentation app/application app/domain

# 미완성 마커 점검 (결과 0건)
grep -rnE "TODO|FIXME|HACK" app/

# 서비스 기동 검증 (run-backend.py 사용)
python3 {NPD_PLUGIN_DIR}/resources/tools/customs/general/run-backend.py {service-name}
curl -s http://localhost:{port}/health
```

## 출력 형식

### 서비스별 패키지 구조 예시

> 회원 프로파일 서비스(`profile`) 예시. 클래스 설계서·`package-structure.md`의 이름과 일치시킴.  
> `docs/develop/dev/{service-name}-package-structure.md`에 같은 형식의 트리로 기록함.

```
profile/
├── app/
│   ├── __init__.py
│   ├── domain/
│   │   ├── __init__.py
│   │   ├── member.py                       ← Member(dataclass), MemberGrade(Enum)
│   │   └── member_rules.py                 ← validate_member_id, validate_email, decide_grade
│   ├── application/
│   │   ├── __init__.py
│   │   ├── models.py                       ← ProfileError, ApiConfig, CamelModel, 요청·응답·오류 DTO
│   │   ├── ports.py                        ← MemberRepositoryPort, MemberCachePort, TokenVerifierPort
│   │   └── services.py                     ← ProfileService, AuthService
│   ├── infrastructure/
│   │   ├── __init__.py
│   │   ├── settings.py                     ← ApiSettings, Settings, load_api_settings, load_settings
│   │   ├── database.py                     ← create_database_url, create_session_factory
│   │   ├── orm_models.py                   ← Base, TimestampMixin, MemberRow
│   │   ├── postgres_member_repository.py   ← PostgresMemberRepository(MemberRepositoryPort)
│   │   ├── redis_member_cache.py           ← RedisMemberCache(MemberCachePort)
│   │   ├── jwt_token_verifier.py           ← [JWT 인증 시] JwtTokenVerifier(TokenVerifierPort)
│   │   └── kafka_event_publisher.py        ← [이벤트 발행 시] KafkaEventPublisher(EventPublisherPort)
│   ├── presentation/
│   │   ├── __init__.py
│   │   └── api.py                          ← create_app(service=None, config=None, auth=None), 경로 함수
│   └── bootstrap.py                        ← load_api_config, create_service, create_auth_service
├── alembic/
│   ├── env.py                              ← Base.metadata, 환경변수 기반 연결 URL
│   └── versions/
│       └── {revision}_create_profile_tables.py
├── alembic.ini
├── tests/
│   ├── test_health.py
│   ├── test_member_rules.py                ← domain 규칙 테스트
│   ├── test_profile_service.py             ← 가짜 포트 주입 서비스 테스트
│   └── test_presentation.py                ← create_app(FakeService()) + TestClient
├── .run/
│   └── profile.run.xml                     ← run-profile-python.md 산출물
├── run_api.py
└── pyproject.toml
```

## 품질 기준

- [ ] API 설계서(준비 단계에서 식별한 파일)의 모든 엔드포인트 구현 (누락 없음)
- [ ] 계층 순서(domain → application → infrastructure → presentation → bootstrap)에 맞게 배치
- [ ] 포트는 `application/ports.py`에 위치, 모든 포트 메서드에 `@abstractmethod`, 어댑터는 포트 명시적 상속
- [ ] 구현체 생성은 `bootstrap.py`에서만 수행 (서비스·경로 함수 안 생성 없음)
- [ ] 단위 테스트 작성 완료 (가짜 포트 주입 서비스 테스트 + `create_app(FakeService())` 표현 계층 테스트)
- [ ] 단위 테스트 전체 통과
- [ ] `ruff check`(D1 docstring 규칙 포함)·`mypy`(또는 `pyright`) 통과
- [ ] Python 계층 표준 §7.1 자동 점검 명령 결과 없음, §7 DIP 위반 신호 없음
- [ ] DB 사용 서비스는 Alembic 마이그레이션으로 테이블 생성 (`alembic upgrade head` 성공)
- [ ] 서비스 기동 확인 (`/health` → `{"status":"UP"}`)
- [ ] 인증 처리(설계서 기반 — JWT/OAuth2/하이브리드) 포함, 공개 경로 구분
- [ ] CORS Origin이 `CORS_ALLOWED_ORIGINS` 환경변수로 주입됨 (하드코딩 없음)
- [ ] 주석 표준에 맞는 docstring 작성 (포트 docstring에 입력 전제·반환값·예외·부수효과)
- [ ] **TODO/FIXME/HACK 0건**: `grep -rnE "TODO|FIXME|HACK" {service-name}/app/` 결과 0건
- [ ] **핵심 API 실호출 검증**: 서비스 기동 후 최소 1개 핵심 API에 `curl` 호출하여 정상 응답(2xx) 확인
- [ ] **행위 계약 참고 확인**: `test/design-contract/{service-name}/*.spec.ts`의 it() 케이스와 구현된 API 행위 대조
- [ ] **도메인 상수 외부화**: 가격·수수료·환율·임계값 등 비즈니스 상수는 `settings.py` 필드(환경변수) 또는  
  DB 설정 테이블로 관리. 코드 리터럴 금지
- [ ] **ID 생성 일관성**: 동일 도메인 식별자는 단일 함수(domain 규칙 모듈)에서만 생성
- [ ] **외부 연동 구현**: `dev-plan.md` 10-6에서 이 서비스가 호출하는 외부 연동은 infrastructure 어댑터로 실제 구현하고  
  키·URL은 `settings.py` 환경변수로 주입. 크리덴셜 미설정 항목은 실호출 테스트만 생략하고 결과에 `미검증({EXT-ID})` 기록
- [ ] **환경 변수 명세 동기화**: 본 단계에서 신규 도입한 환경 변수는 즉시 루트 `.env.example`에 키와 주석 형태로 등록
- [ ] **이벤트 스텁 잔존 검출**: `grep -rnE "log(ger|ging)?\.info\(.*\[EVENT\]" {service-name}/app/` 결과 0건  
  (7.5단계 적용 서비스에 한함)

## 주의사항

- **TODO/FIXME/HACK 금지**: 모든 코드는 완전하게 구현. 주석 표준 §7의 표시 태그도 이 단계 산출물에는 남기지 않음
- **런타임 에러 워크어라운드 금지**: 예외를 `except Exception: pass`로 삼키거나, 기능을 비활성화하거나,  
  하드코딩 값으로 대체하는 우회 해결 금지. 근본 원인을 분석하여 정상 동작하도록 수정
- **Phase 미루기 금지**: "Phase 3에서 Kafka 연동 완성", "추후 구현" 같은 표기를 남기고 스텁만 두는 것 금지.  
  설계서에 외부 의존성 사용이 명시되었으면 실제 클라이언트 코드와 통합 테스트까지 완료 (SKILL.md MUST 4번)
- **이벤트 발행 스텁 금지**: 발행 메서드가 `logger.info("[EVENT] ...")`만 호출하면 안 됨 (7.5단계 참조)
- **도메인 상수 외부화**: 매월 변경 가능성이 있는 값은 코드 배포 없이 갱신 가능해야 함
- **ID 생성 일관성**: 서비스마다 `hash(email)` 같은 임의 방식으로 생성하면 동일 입력에 다른 ID가 발급되어  
  데이터 무결성이 깨짐
- **서비스 기동 검증 필수**: 테스트 통과만으로는 완료가 아님. `run-backend.py`로 실제 기동하여 `/health`가  
  `{"status":"UP"}`을 반환하고 핵심 API가 2xx로 응답해야 함
- **DIP 위반 금지**: application·domain에 SQLAlchemy·Redis·httpx·브로커 라이브러리 import 금지,  
  presentation이 infrastructure 구현체를 직접 import 금지(bootstrap 경유)
- Java 전용 가이드·레퍼런스(`java-*.md`, `standard_package_structure.md`, `standard_comment.md`의 Javadoc 규칙) 사용 금지
- 인증 방식은 설계서(`high-level-architecture.md` 보안 요구사항 + API 설계서 securitySchemes)에서 확인 후 적용.  
  무조건 JWT로 구현하지 않음
- 테스트 실패 시 테스트 코드를 우회하는 방식이 아닌 프로덕션 코드의 로직을 수정하여 해결
- Windows에서는 `.venv/bin/python` 대신 `.venv\Scripts\python.exe` 사용
- 참조: Python 계층 표준 — `{NPD_PLUGIN_DIR}/resources/references/python-layered-architecture-guide.md`
- 참조: Python 주석 표준 — `{NPD_PLUGIN_DIR}/resources/references/python-comment-guide.md`
- 참조: 테스트코드표준 — `{NPD_PLUGIN_DIR}/resources/references/standard_testcode.md`
- `{NPD_PLUGIN_DIR}` = `~/.claude/plugins/cache/npd/npd/{version}/`
