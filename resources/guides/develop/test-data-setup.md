# 테스트 데이터 구성 가이드

> 본 가이드는 `skills/develop/SKILL.md > Phase 2 / Step 4`에서 호출됨.

## 목적

프론트엔드 실연동(Phase 3)·API 테스트·브라우저 테스트·데모에서 공통으로 쓰는 테스트 데이터를 한 곳에 만들고,  
한 명령으로 적재·초기화할 수 있게 함. 이후 모든 Step은 이 데이터를 재사용하고, 부족하면 여기에 추가함.

## 입력

| 산출물 | 파일 경로 | 활용 방법 |
|--------|----------|----------|
| 종합 개발 계획서 | `docs/develop/dev-plan.md` | 1장 서비스 목록, 2장 의존관계, 9장 테스트 시나리오, 10-3 보안(역할) |
| 데이터 설계서 | `docs/design/database/{service-name}.md` | 테이블·관계·상태값(enum) |
| 실제 스키마 | 기동된 DB (JAVA: JPA 생성 결과, PYTHON: Alembic 적용 결과) | 테이블·컬럼명 확정 |
| API 명세 | `docs/design/api/{service-name}-api.yaml` | 필드 제약(길이·형식·enum), 목록 API 페이지 크기 |
| 프로토타입 | `{PROTOTYPE_DIR}/` 하위 샘플 데이터 (예: `common.js`) | 화면에 보이는 값·건수 |
| 백킹서비스 결과서 | `docs/develop/backing-service-result.md`, `docker-compose.yml`, `.env` | DB 컨테이너·DB명·접속 계정 |
| AI 서비스 범위 | `docs/develop/dev-plan.md` 4장·10-4 (RAG 사용 시) | 인덱싱 대상 문서 종류 |
| RAG 원본 문서 확보 방법 | `AGENTS.md > ### develop > RAG 원본 문서` (RAG 사용 시) | 문서 준비 방식 |

## 출력

| 산출물 | 경로 |
|--------|------|
| 테스트 데이터 명세 | `docs/develop/test-data.md` |
| 서비스별 시드 | `test-data/seed/{NN}-{service-name}.sql` (MongoDB는 `.js`) |
| 적재·초기화 스크립트 | `test-data/load.py` (로컬·VM) |
| K8s 적재 Job (K8s 배포 시) | `deployment/k8s/test-data/job-seed.yaml` (8 참조) |
| RAG 문서·평가셋 (해당 시) | `test-data/rag/`(가상 문서·`sources.yaml`), `test-data/rag/eval-set.jsonl` (RAG 참조 1장·8장) |

## 방법론

### 1. 데이터 범위 결정

아래 4가지를 모두 만족하도록 필요한 데이터를 식별하고 명세 3장에 기록.

1. **테스트 시나리오**: `dev-plan.md` 9장의 TC마다 실행에 필요한 데이터 (TC-ID와 매핑)
2. **프로토타입 화면**: 목록·상세·대시보드 화면에 보이는 데이터 (값은 프로토타입 샘플을 우선 재사용)
3. **상태값**: 데이터 설계서의 상태값(enum)마다 1건 이상 (예: 주문 `PENDING`·`PAID`·`CANCELLED`)
4. **역할**: 권한이 다른 역할마다 데이터가 보이는 계정 (4 참조)

### 2. 양과 다양성

| 대상 | 기준 |
|------|------|
| 목록 화면 | 페이지 크기 × 2 + 1건 이상 (3페이지 확인 가능) |
| 정렬·필터 | 정렬 키·필터 조건 값이 서로 다르게 분포 (같은 값만 있으면 검증 불가) |
| 집계·합계 | 명세 3장에 기대값을 계산해 기록 (화면 값과 대조용) |
| 빈 상태 | 데이터가 하나도 없는 계정 1개 (빈 목록 안내 화면 확인) |
| 경계값 | 최대 길이 문자열, 0·최대 수량, 만료 직전·직후 날짜 |

### 3. 서비스 간 공유 ID

다른 서비스가 참조하는 ID(사용자 ID, 상품 ID 등)는 명세 2장에 **고정값으로 먼저 정의**한 뒤 모든 시드에서 같은 값을 사용.

- UUID: 고정 UUID 사용 (예: `00000000-0000-0000-0000-000000000101`)
- 숫자 ID: 서비스별 대역 분리 (예: 사용자 1001~, 상품 2001~)
- 명시적 ID로 INSERT한 테이블은 시드 끝에서 시퀀스를 최대값으로 맞춤 (앱이 새로 넣을 때 PK 충돌 방지)

```sql
SELECT setval(pg_get_serial_sequence('orders', 'id'), (SELECT MAX(id) FROM orders));
```

### 4. 테스트 계정

- 역할마다 1개 이상 + 빈 상태 계정 1개. 명세 1장에 아이디·역할·용도·비밀번호를 기록
- 비밀번호는 **로컬·테스트 전용 값**이며, 시드에는 앱과 같은 해시 알고리즘 결과만 저장  
  (해시는 앱의 비밀번호 인코더로 생성: JAVA는 `PasswordEncoder` 단위 테스트, PYTHON은 앱의 해시 함수 호출)
- 실제 개인정보 금지: 가상 이름, `@example.com` 메일, `010-0000-0000` 형식 번호
- 소셜 로그인(OAuth2)만 있는 경우: 브라우저 테스트는 수동 로그인 후 `storageState` 저장,  
  API 테스트는 `test-api.md`의 개발 전용 테스트 로그인 사용

### 5. 시드 작성 규칙

- DB(서비스)마다 파일 1개. 파일명 번호 `{NN}`은 적재 순서 (참조되는 서비스가 앞)
- 파일 첫 두 줄에 대상 DB와 적재 여부 판단 테이블을 주석으로 선언 (적재 스크립트·K8s Job이 공통으로 읽음)

```sql
-- db: order
-- check-table: orders
TRUNCATE orders, order_items RESTART IDENTITY CASCADE;
INSERT INTO orders (...) VALUES (...);
```

- 테이블·컬럼명은 **실제 스키마** 기준 (기동된 DB에서 `\d {table}`로 확인, 엔티티·ORM 매핑 추정 금지)
- 멱등 보장: 파일 첫 줄에서 대상 테이블을 비운 뒤 INSERT  
  (PostgreSQL: `TRUNCATE {테이블 목록} RESTART IDENTITY CASCADE;`)
- FK 순서대로 INSERT, DDL(CREATE·ALTER) 금지, `BEGIN`·`COMMIT` 금지 (적재 스크립트가 단일 트랜잭션으로 실행)
- 프론트엔드 코드에 `MOCK_*`·`SAMPLE_*` 상수로 넣던 데이터는 모두 시드로 옮김 (MUST 규칙 5)

### 6. 적재·초기화 스크립트

`test-data/load.py` 하나로 로컬 초기화와 VM 첫 배포 적재를 모두 처리. 아래 스크립트를 그대로 사용  
(PostgreSQL 기준, DB 컨테이너 안에서 `psql` 실행 → 로컬에 DB 클라이언트·비밀번호 불필요).

```python
#!/usr/bin/env python3
"""테스트 데이터 적재.
로컬 초기화:   python3 test-data/load.py [--service NAME]
배포(첫 배포): python3 test-data/load.py --if-empty --compose-file deployment/compose/docker-compose.yml
"""
import argparse, pathlib, re, subprocess, sys

ROOT = pathlib.Path(__file__).resolve().parent.parent
SEED_DIR = ROOT / "test-data" / "seed"
PSQL = 'psql -v ON_ERROR_STOP=1 -q -U "$POSTGRES_USER" -d "$1" '   # 컨테이너 환경변수 사용

def header(path: pathlib.Path, key: str) -> str:
    m = re.search(rf"^-- {key}:\s*(\S+)", path.read_text(encoding="utf-8"), re.M)
    if not m:
        sys.exit(f"{path.name}: '-- {key}:' 헤더 없음")
    return m.group(1)

def psql(base, db, args, sql=None):
    cmd = base + ["sh", "-c", PSQL + args, "_", db]
    return subprocess.run(cmd, input=sql, cwd=ROOT, capture_output=sql is None, text=sql is None)

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--service", help="파일명에 포함된 이름만 적재")
    ap.add_argument("--if-empty", action="store_true", help="check-table에 데이터가 있으면 건너뜀 (배포용)")
    ap.add_argument("--compose-file", help="compose 파일 경로 (기본: 루트 docker-compose.yml)")
    ap.add_argument("--db-service", default="postgres", help="DB compose 서비스명")
    args = ap.parse_args()
    base = ["docker", "compose"]
    if args.compose_file:
        base += ["-f", str(pathlib.Path(args.compose_file).resolve())]
    base += ["exec", "-T", args.db_service]
    for f in sorted(SEED_DIR.glob("*.sql")):
        if args.service and args.service not in f.name:
            continue
        db, table = header(f, "db"), header(f, "check-table")
        if args.if_empty:
            r = psql(base, db, f'-Atc "SELECT EXISTS (SELECT 1 FROM {table})"')
            if r.returncode != 0:
                sys.exit(f"{f.name}: {table} 조회 실패 (앱 기동·마이그레이션 후 재시도)\n{r.stderr}")
            if r.stdout.strip() == "t":
                print(f"건너뜀(데이터 있음): {f.name}")
                continue
        if psql(base, db, "-1 -f -", f.read_bytes()).returncode != 0:
            sys.exit(f"적재 실패: {f.name} (변경 없이 롤백됨)")
        print(f"적재 완료: {f.name}")
```

- 선행 조건: 백킹서비스 기동 + 테이블 생성 완료 (JAVA: 서비스 1회 기동, PYTHON: `alembic upgrade head`)
- `--if-empty` 없이 실행하면 항상 초기화 후 적재 (로컬 테스트 재실행용), 있으면 비어 있는 DB에만 적재 (배포용)
- 적재는 DB 관리자 계정(`POSTGRES_USER`)으로 수행. 서비스 계정 소유 테이블도 초기화 가능
- MySQL/MariaDB는 `PSQL`을 `mysql -u root -p"$MYSQL_ROOT_PASSWORD" "$1"`(MariaDB: `mariadb`, `$MARIADB_ROOT_PASSWORD`)로,  
  `-1 -f -`는 빈 인자로, `-Atc`는 `-N -e`로 교체
- 캐시를 쓰는 서비스는 적재 후 관련 캐시 키를 비우는 단계 추가 (로컬 Redis에 한함)
- RAG 사용 시: AI 서비스 인덱서 명령(`python -m app.rag_index_cli`)을 실행하는 단계 추가  
  (`RAG_SOURCE_DIR`이 가리키는 문서 폴더 기준, 변경 없는 문서는 재처리하지 않으므로 반복 실행 가능)

### 7. 배포 환경 적재 (첫 배포에만)

배포 서버에도 테스트 데이터를 적재. 단, **비어 있는 DB에만** 적재해 재배포 때 사용자가 만든 데이터를 지우지 않음.

| 배포 방식 | 적재 시점 | 명령 |
|-----------|-----------|------|
| VM (`/npd:deploy-compose`) | compose 기동·healthy 확인 직후 | `python3 test-data/load.py --if-empty --compose-file deployment/compose/docker-compose.yml` |
| VM 자동 재배포 (`/npd:cicd-compose`) | `deploy.sh`의 기동 성공 직후 | 위와 동일 (`test-data/load.py`가 있을 때만) |
| K8s (`/npd:deploy`) | 백엔드 Deployment Ready·마이그레이션 Job 완료 후 | 8의 적재 Job 1회 실행 |

- 앱 기동 시 시드가 자동 실행되지 않게 함 (`spring.sql.init`·`data.sql`·기동 훅으로 적재 금지)
- `test-data/`는 서비스 이미지 빌드 컨텍스트에 포함하지 않음
- 배포 DB를 테스트 데이터 상태로 되돌리려면 사용자 확인 후 `--if-empty` 없이 실행

### 8. K8s 적재 Job

시드 파일을 ConfigMap으로 올리고, PostgreSQL 이미지의 Job이 Bitnami 차트 Secret의 관리자 비밀번호로 적재.

```bash
kubectl create configmap test-data-seed -n {NAMESPACE} --from-file=test-data/seed/ --dry-run=client -o yaml \
  | kubectl apply -f -
kubectl delete job test-data-seed -n {NAMESPACE} --ignore-not-found
kubectl apply -f deployment/k8s/test-data/job-seed.yaml -n {NAMESPACE}
kubectl wait --for=condition=complete job/test-data-seed -n {NAMESPACE} --timeout=300s
kubectl logs job/test-data-seed -n {NAMESPACE}
```

`deployment/k8s/test-data/job-seed.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: test-data-seed
spec:
  backoffLimit: 0
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: seed
          image: postgres:16-alpine
          env:
            - name: PGHOST
              value: "{DB 릴리즈명}-postgresql"          # 예: postgres-postgresql
            - name: PGUSER
              value: postgres
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: "{DB 릴리즈명}-postgresql"
                  key: postgres-password
          command: ["/bin/sh", "-c"]
          args:
            - |
              set -e
              for f in /seed/*.sql; do
                db=$(sed -n 's/^-- db: *//p' "$f" | head -1)
                table=$(sed -n 's/^-- check-table: *//p' "$f" | head -1)
                if [ "$(psql -d "$db" -Atc "SELECT EXISTS (SELECT 1 FROM $table)")" = t ]; then
                  echo "건너뜀(데이터 있음): $f"; continue
                fi
                psql -v ON_ERROR_STOP=1 -1 -q -d "$db" -f "$f"
                echo "적재 완료: $f"
              done
          volumeMounts:
            - name: seed
              mountPath: /seed
      volumes:
        - name: seed
          configMap:
            name: test-data-seed
```

- Job은 `--if-empty`와 같이 데이터가 있는 DB는 건너뜀 → 재실행해도 안전
- 시드 합계가 ConfigMap 한도(1MiB)를 넘으면 서비스별 ConfigMap으로 분리
- 관리형 DB(RDS 등)를 쓰면 `PGHOST`·Secret을 해당 DB 접속 정보로 교체

## 출력 형식 (`docs/develop/test-data.md`)

```markdown
# 테스트 데이터 명세

> 로컬 초기화·적재: `python3 test-data/load.py`, 배포 서버는 첫 배포 때 자동 적재(비어 있는 DB만)

## 1. 테스트 계정
| 아이디 | 비밀번호 | 역할 | 용도 |
|--------|----------|------|------|
| {user1@example.com} | {로컬 전용 값} | {USER} | 일반 시나리오 |
| {empty@example.com} | {로컬 전용 값} | {USER} | 빈 상태 화면 |

## 2. 공유 ID
| 이름 | 값 | 정의 서비스 | 참조 서비스 |
|------|----|-------------|-------------|

## 3. 데이터 구성
| 서비스 | 테이블 | 건수 | 포함 상태값·경계값 | 관련 TC·화면 | 기대 집계값 |
|--------|--------|------|-------------------|--------------|-------------|

## 4. 적재 순서·명령
| 순서 | 시드 파일 | 대상 DB | 선행 조건 |
|------|----------|---------|----------|
```

## 검증 방법

1. `python3 test-data/load.py`를 **2회 연속** 실행해 두 번 모두 성공, 테이블 건수가 같음 (멱등)
1-1. `--if-empty`로 다시 실행하면 모든 파일이 "건너뜀(데이터 있음)"으로 끝남
2. 서비스별 대표 목록 API를 테스트 계정 토큰으로 호출해 명세 3장 건수와 일치
3. 시드로 넣은 행이 있는 테이블에 앱 API로 1건 생성 성공 (시퀀스 충돌 없음)
4. 공유 ID를 참조하는 상세 API(예: 주문 상세의 사용자 정보)가 정상 응답

## 품질 기준

- [ ] `dev-plan.md` 9장 TC 전체가 명세 3장의 데이터와 매핑됨
- [ ] 역할별 계정 + 빈 상태 계정 존재, 비밀번호는 로컬 전용 값으로 명세 1장에만 기록
- [ ] 목록 화면 데이터가 3페이지 이상, 상태값(enum) 전체 포함
- [ ] 서비스 간 참조 ID가 명세 2장 고정값과 일치
- [ ] 모든 시드 파일에 `-- db:`·`-- check-table:` 헤더 존재
- [ ] 검증 방법 1~4 통과
- [ ] 프론트엔드 `MOCK_*`·`SAMPLE_*` 데이터가 시드로 이전됨

## 주의사항

- 실제 고객·직원 데이터, 운영 DB 덤프 사용 금지
- 시드를 API 테스트·브라우저 테스트 전용으로 따로 만들지 않음. 부족한 데이터는 이 시드에 추가하고 명세 갱신
- 적재 스크립트에 접속 비밀번호를 하드코딩하지 않음 (`.env`에서 읽기, `docker compose exec`로 컨테이너 내부 접속)
