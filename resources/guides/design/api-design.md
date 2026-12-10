# API 설계 가이드

## 목적

유저스토리와 시퀀스 설계서를 기반으로, 서비스별 독립적인 OpenAPI 3.0 명세를 작성하여 프론트엔드-백엔드 간 계약을 명확히 정의함.

## 입력 (이전 단계 산출물)

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 유저스토리 | `docs/plan/design/userstory.md` | API 선정 기준 |
| 시퀀스 설계서 | `docs/design/sequence/` | API 일관성 확인 |
| Swagger YAML 예제 | `{NPD_PLUGIN_DIR}/resources/samples/sample-swagger-api.yaml` | 참조 |
| API 설계서 예제 | `{NPD_PLUGIN_DIR}/resources/samples/sample-API 설계서.md` | 참조 |
| AI 서비스 설계서 | `docs/design/ai-service-design.md` | AI API 스키마 참조 (Step 9 완료 후 생성됨 — 설계 시점에는 논리 아키텍처의 AI 섹션을 참조) |

## 출력 (이 단계 산출물)

| 산출물 | 파일 경로 |
|--------|----------|
| 서비스별 OpenAPI 명세 | `docs/design/api/{service-name}-api.yaml` |

## 방법론

### 작성 원칙

- 각 서비스 API는 독립적으로 완전한 명세를 포함
- 공통 스키마는 각 서비스에서 필요에 따라 직접 정의
- 서비스 간 의존성을 최소화하여 독립 배포 가능
- 중복되는 스키마가 많아질 경우에만 공통 파일 도입 검토
- Python 서비스(`{BACKEND_STACK}`=Python/FastAPI인 백엔드 서비스, AI 서비스)의 요청·응답 스키마명은  
  클래스 설계의 `application/models.py` DTO(pydantic)명과 일치시킴  
  스키마 `description`은 구현 시 pydantic `Field(description=...)`로 이어짐(`python-comment-guide.md` §4.4)

### AI Pipeline API 설계 원칙

AI Pipeline 서비스의 API는 ai-engineer가 직접 설계하며, 다음 원칙을 준수한다:

- **내부 서비스 간 API**: 백엔드 서비스 → AI Pipeline 호출용 내부 API (Gateway 미경유)
- **요청/응답 스키마**: 논리 아키텍처의 AI 서비스 정의와 일치 (Step 9 완료 후 AI 서비스 설계서로 대체)
- **메타데이터 필수 포함**: 응답에 `source`, `model_used`, `latency_ms`, `token_usage` 메타데이터 포함
- **스트리밍 지원**: SSE(Server-Sent Events) 엔드포인트를 별도로 정의 (해당 시)
- **폴백 응답**: LLM 장애 시 캐시/규칙 기반 폴백 응답 스키마 정의

### 작성 순서

- 준비:
  - 유저스토리, 외부 시퀀스 설계서, 내부 시퀀스 설계서 분석 및 이해
  - Swagger YAML 예제, API 설계서 예제 참조 
- 실행:
  - 병렬 처리 안내에 따라 동시 수행
  - API 선정 원칙에 따라 API 선정
  - 파일 작성 안내에 따라 작성
  - 검증 방법에 따라 작성된 YAML의 문법 및 구조 검증 수행
- 검토:
  - 작성 원칙 준수 검토
  - 수정 사항 선택 및 반영

### API 선정 원칙

- 유저스토리와 매칭 되어야 함. 불필요한 추가 설계 금지
  (유저스토리 ID를 `x-user-story` 확장 필드에 명시)
- 외부 시퀀스 설계서/내부 시퀀스 설계서와 일관성 있게 선정

### 파일 작성 안내

- OpenAPI 3.0 스펙 준용
- **servers 섹션 필수화**
  - 모든 OpenAPI 명세에 servers 섹션 포함
  - SwaggerHub Mock URL을 첫 번째 옵션으로 배치
  - '{org}'는 프로젝트 디렉토리 경로의 마지막 디렉토리명 사용 
- **example 데이터 권장**
  - 스키마에 example을 추가하여 Swagger UI에서 테스트할 수 있게 함
- 작성 형식
  - YAML 형식의 OpenAPI 3.0 명세
  - 각 API별 필수 항목:
    - `summary`: API 목적 설명
    - `operationId`: 고유 식별자
    - `x-user-story`: 유저스토리 ID
    - `x-controller`: 담당 컨트롤러
    - `tags`: API 그룹 분류
    - `requestBody`/`responses`: 상세 스키마
  - 각 서비스 파일에 필요한 모든 스키마 포함:
    - `components/schemas`: 요청/응답 모델
    - `components/parameters`: 공통 파라미터
    - `components/responses`: 공통 응답
    - `components/securitySchemes`: 인증 방식

### 파일 구조

```
docs/design/backend/api/
├── {service-name}-api.yaml      # 각 마이크로서비스별 API 명세
└── ...                          # 추가 서비스들

예시:
├── profile-service-api.yaml     # 프로파일 서비스 API
├── order-service-api.yaml       # 주문 서비스 API
└── payment-service-api.yaml     # 결제 서비스 API
├── ai-pipeline-api.yaml         # AI Pipeline 서비스 API (ai-engineer 설계)
```

- 파일명 규칙
  - 서비스명은 kebab-case로 작성
  - 파일명 형식: `{service-name}-api.yaml`
  - 서비스명은 유저스토리의 '서비스' 항목을 영문으로 변환하여 사용

### 병렬 처리

- **의존성 분석 선행**: 병렬 처리 전 반드시 의존성 파악
- **순차 처리 필요 시**: 무리한 병렬화보다는 안전한 순차 처리
- **검증 단계 필수**: 병렬 처리 후 통합 검증

### 검증 방법

- swagger-cli를 사용한 자동 검증 수행
- 검증 명령어: `swagger-cli validate {파일명}`
- swagger-cli가 없을 경우 자동 설치:

```bash
# swagger-cli 설치 확인 및 자동 설치
command -v swagger-cli >/dev/null 2>&1 || npm install -g @apidevtools/swagger-cli

# 검증 실행
swagger-cli validate docs/design/api/{service-name}-api.yaml
```

- 검증 항목:
  - OpenAPI 3.0 스펙 준수
  - YAML 구문 오류
  - 스키마 참조 유효성
  - 필수 필드 존재 여부

## 출력 형식
```yaml
openapi: 3.0.0
info:
  title: {서비스명} API
  version: 1.0.0
servers:
  - url: https://mock.swaggerhub.com/{org}/{service}/1.0.0
    description: Mock Server
paths:
  /{resource}:
    post:
      summary: {API 목적}
      operationId: {고유 식별자}
      x-user-story: {유저스토리 ID}
      x-controller: {컨트롤러명}
      tags:
        - {태그명}
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/{RequestSchema}'
      responses:
        '200':
          description: 성공
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/{ResponseSchema}'
components:
  schemas:
    {RequestSchema}:
      type: object
      properties:
        {field}:
          type: string
          example: {예시값}
```

## 품질 기준

### 완료 체크리스트

- [ ] OpenAPI 3.0 준수
- [ ] 서비스별 독립 파일
- [ ] swagger-cli validate 통과
- [ ] 파일명 kebab-case
- [ ] 유저스토리에 없는 API 추가 금지
- [ ] servers 섹션 포함
- [ ] 모든 API에 `x-user-story` 필드 명시
- [ ] example 데이터 포함
- [ ] AI Pipeline API에 메타데이터(source, model_used) 포함
- [ ] AI API 스키마가 논리 아키텍처의 AI 서비스 정의와 일치

## 주의사항
- 설계 공통 원칙: `{NPD_PLUGIN_DIR}/resources/guides/design/common-principles.md` 준용
- 유저스토리와 매칭되지 않는 API 추가 금지
- 시퀀스 설계서와 API 명세 간 일관성 유지
- 최종 완료 후 Swagger Editor(https://editor.swagger.io/)에서 생성된 YAML 파일을 붙여 확인 및 테스트

