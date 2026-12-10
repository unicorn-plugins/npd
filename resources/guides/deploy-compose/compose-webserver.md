# Compose 웹서버(게이트웨이) 구성 가이드

> 본 가이드는 `skills/deploy-compose/SKILL.md`의 Phase 2 / Step 3, Phase 3 / Step 3에서 호출됨.  
> nginx 컨테이너 1개를 유일한 외부 진입점으로 두고, 서비스별 prefix로 프론트엔드·백엔드·AI 서비스에 라우팅하는 절차를 정의.

## 목적

- 단일 오리진(`{PUBLIC_URL}`)으로 프론트엔드와 API를 함께 제공 → 브라우저 CORS 문제 제거
- 서비스별 prefix 라우팅으로 서비스 간 API 경로 중복(예: 두 서비스가 모두 `/api/v1/courses` 사용)과 무관하게 동작
- 도메인 없이 VM IP로 접속(HTTP), 도메인 입력 시 Let's Encrypt 인증서로 HTTPS 선택 적용
- VM 호스트에 nginx·certbot 설치 불필요 (모두 컨테이너)

## 입력

| 항목 | 출처 |
|------|------|
| `{PUBLIC_URL}`, `{WEB_PORT}`, `{ACCESS_MODE}`, `{SSL_DOMAIN}`, `{SSL_EMAIL}` | `compose-stack-setup.md` Step A |
| 서비스 목록·컨테이너 포트 | `compose-stack-setup.md` Step A·B-3 |
| 프론트엔드 런타임 설정 키 | `runtime-env.js` 생성 스크립트·원본, 프론트엔드 소스의 `{SERVICE}_HOST` 참조 |

## 출력

| 산출물 | 파일 경로 |
|--------|----------|
| nginx 설정 (적용본) | `deployment/compose/nginx/default.conf` |
| nginx HTTPS 템플릿 | `deployment/compose/templates/default.https.conf` (`HTTPS` 선택 시) |
| 프론트엔드 런타임 설정 | `deployment/compose/runtime/runtime-env.js` |
| 인증서 저장소 | `deployment/compose/certbot/` (gitignore, `HTTPS` 선택 시) |

- `nginx/` 디렉토리 전체가 컨테이너 `conf.d`로 마운트되므로 `nginx/`에는 적용할 `*.conf`만 둠 (템플릿은 `templates/`)

---

## Step 1. 서비스 prefix 결정

프론트엔드는 `runtime-env.js`의 `{SERVICE}_HOST` + `API_GROUP`으로 API 주소를 만듦 (예: `EDUMNG_HOST` + `/api/v1`).  
서비스마다 prefix를 하나 정하고, 게이트웨이가 prefix를 제거해 서비스로 전달.

| 규칙 | 내용 |
|------|------|
| prefix 이름 | 프론트엔드의 `{SERVICE}_HOST` 키에서 `_HOST`를 뗀 소문자 (예: `ENROLL_HOST` → `/enroll/`) |
| 키 확인 | 프론트엔드 소스에서 `_HOST` 참조(`getServiceBaseUrl('enroll')` 등)와 `runtime-env.js` 생성 스크립트 확인 |
| 프론트엔드가 직접 호출하지 않는 서비스 | prefix 생략 (서비스 간 내부 호출만 사용) |
| `/` | 프론트엔드 |

산정 결과 예시:

| prefix | runtime-env 키 | 서비스 | upstream |
|--------|---------------|--------|----------|
| `/enroll/` | `ENROLL_HOST` | enroll-svc | `enroll-svc:8080` |
| `/edumng/` | `EDUMNG_HOST` | edumng-svc | `edumng-svc:8081` |
| `/ai/` | `AI_HOST` | ai-svc | `ai-svc:8000` |
| `/mcp` (정확히 일치) | - | mcp-server | `mcp-server:8090` (MCP 서버 포함 시, `mcp/mcp-server-deploy.md` 7절) |
| `/` | - | frontend | `frontend:8080` |

---

## Step 2. nginx 설정 작성 (HTTP)

`deployment/compose/nginx/default.conf`

```nginx
upstream frontend   { server {프론트엔드}:8080; }
upstream {서비스명}  { server {서비스명}:{서비스 포트}; }
upstream {AI서비스}  { server {AI서비스}:{APP_PORT}; }

server {
    listen 80;
    server_name _;
    client_max_body_size 20m;

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Let's Encrypt 인증서 발급·갱신용
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # 프론트엔드 런타임 설정 (게이트웨이가 직접 제공, 프론트엔드 프레임워크와 무관)
    location = /runtime-env.js {
        root /usr/share/nginx/runtime;
        add_header Cache-Control "no-store";
    }

    # 운영·문서 엔드포인트 외부 차단 (정규식 location이 prefix location보다 우선)
    location ~ ^/[^/]+/(actuator|health|docs|redoc|openapi\.json|swagger-ui|v3/api-docs) {
        return 404;
    }

    # 서비스별 prefix 라우팅: /{prefix}/api/v1/... → 서비스의 /api/v1/...
    location /{prefix}/ {
        proxy_pass http://{서비스명}/;
    }

    # AI (LLM 장시간 응답·SSE 스트리밍)
    location /ai/ {
        proxy_pass http://{AI서비스}/;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    # 프론트엔드
    location / {
        proxy_pass http://frontend;
    }
}
```

- `location /{prefix}/` + `proxy_pass http://{upstream}/;`(끝 `/` 포함) 조합이 prefix를 제거함 — 둘 다 `/`로 끝나야 함
- `upstream` 포트는 컨테이너 내부 포트 (환경파일의 서비스 포트 값)
- 서비스 간 내부 호출은 게이트웨이를 거치지 않고 compose 서비스명으로 직접 호출
- 외부 웹훅(결제·화상회의 등) 수신 주소: `{PUBLIC_URL}/{prefix}/{웹훅 경로}`

---

## Step 3. 프론트엔드 런타임 설정

`deployment/compose/runtime/runtime-env.js` — 원본 키 구조를 유지하고 HOST 값만 변경.

```javascript
window.__runtime_config__ = {
  APP_ENV: "production",
  API_GROUP: "/api/v1",
  // 서비스 HOST = {PUBLIC_URL}/{prefix} (게이트웨이가 prefix 제거 후 전달)
  ENROLL_HOST: "{PUBLIC_URL}/enroll",
  EDUMNG_HOST: "{PUBLIC_URL}/edumng",
  AI_HOST: "{PUBLIC_URL}/ai",
};
```

- 원본이 git 미추적(생성 스크립트 산출물)이면 생성 스크립트·프론트엔드 소스에서 키 목록 확인
- 브라우저에 노출되는 파일이므로 API 키 등 시크릿 값은 비워 둠
- 게이트웨이가 `/runtime-env.js`를 직접 응답하므로 프론트엔드 이미지·컨테이너 변경 불필요 (Next.js 등 SSR 포함)
- 프론트엔드 빌드 시 생성되는 `public/runtime-env.js`가 있어도 게이트웨이 응답이 우선

---

## Step 4. 게이트웨이 서비스 블록

`deployment/compose/docker-compose.yml`에 추가.

```yaml
  gateway:
    image: nginx:stable-alpine
    ports:
      - "${WEB_PORT:-80}:80"
      # - "443:443"            # HTTPS 선택 시 주석 해제
    volumes:
      # 디렉토리 단위 마운트: git pull로 파일이 교체돼도 컨테이너에 반영됨
      - ./nginx:/etc/nginx/conf.d:ro
      - ./runtime:/usr/share/nginx/runtime:ro
      - ./certbot/www:/var/www/certbot:ro
      - ./certbot/conf:/etc/letsencrypt:ro
    mem_limit: 64m
    depends_on:
      {프론트엔드}:
        condition: service_healthy
        restart: true
      {서비스명}:
        condition: service_healthy
        restart: true
    restart: unless-stopped

  certbot:
    image: certbot/certbot
    profiles: ["certbot"]
    volumes:
      - ./certbot/www:/var/www/certbot
      - ./certbot/conf:/etc/letsencrypt
```

- `depends_on`에 모든 프론트엔드·백엔드·AI 서비스 등록 (healthcheck 없는 서비스는 `service_started`)
- `restart: true`: 대상 서비스가 compose로 재생성·재기동되면 게이트웨이도 재기동 → nginx가 바뀐 컨테이너 주소를 다시 조회
- **단일 파일 마운트 금지**: `git pull`은 파일을 새로 만들어 교체하므로 단일 파일 마운트는 이전 내용을 계속 참조함
- `WEB_PORT`는 보간용 `.env`에 기록 (미기록 시 80)
- `certbot`은 `profiles`로 분리되어 `docker compose up`에 포함되지 않음 (Step 5에서 `run`으로만 실행)

### 설정 변경 반영

```bash
docker compose exec gateway nginx -t && docker compose exec gateway nginx -s reload
```

---

## Step 5. HTTPS 적용 (`{ACCESS_MODE}` == HTTPS일 때만, Phase 3 / Step 3)

### 5-1. 사전 조건

- `{SSL_DOMAIN}`의 DNS가 `{VM.IP}`를 가리킴 (`nip.io`는 자동)
- VM 방화벽 80·443 인바운드 허용
- Step 2의 HTTP 설정(`/.well-known/acme-challenge/` 포함)으로 게이트웨이가 80 포트에서 기동 중

### 5-2. 인증서 발급

```bash
cd ~/workspace/{ROOT}/deployment/compose
docker compose run --rm certbot certonly --webroot -w /var/www/certbot \
  -d {SSL_DOMAIN} -m {SSL_EMAIL} --agree-tos --no-eff-email -n
```

- 이메일 미입력 시 `-m {SSL_EMAIL}` 대신 `--register-unsafely-without-email`
- 성공 시 `certbot/conf/live/{SSL_DOMAIN}/fullchain.pem`, `privkey.pem` 생성

### 5-3. HTTPS 템플릿 작성

`deployment/compose/templates/default.https.conf` — Step 2 설정의 location 블록을 443 server로 옮기고 80은 리다이렉트.

```nginx
# upstream 블록은 Step 2와 동일

server {
    listen 80;
    server_name {SSL_DOMAIN};

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }
    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name {SSL_DOMAIN};

    ssl_certificate     /etc/letsencrypt/live/{SSL_DOMAIN}/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/{SSL_DOMAIN}/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    client_max_body_size 20m;

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Step 2의 runtime-env.js·차단·prefix·프론트엔드 location 블록 그대로
}
```

### 5-4. 전환

```bash
cp templates/default.https.conf nginx/default.conf
# runtime/runtime-env.js의 HOST를 https://{SSL_DOMAIN}/{prefix}로 변경
# docker-compose.yml gateway의 "443:443" 주석 해제
docker compose up -d gateway            # 포트 변경 반영 (재생성)
docker compose exec gateway nginx -t
```

- 백엔드 CORS 허용 목록에 `https://{SSL_DOMAIN}` 추가 후 해당 서비스 재기동 (`docker compose up -d {서비스명}`)
- 변경 파일은 로컬에서 수정·커밋 후 VM `git pull`로 반영 (VM 직접 수정 시 다음 pull에서 충돌)

### 5-5. 인증서 갱신 (90일 만료)

VM crontab에 등록 (`crontab -e`).

```
0 3 * * 1 cd ~/workspace/{ROOT}/deployment/compose && docker compose run --rm certbot renew -q && docker compose exec gateway nginx -s reload
```

---

## 검증

```bash
docker compose exec gateway nginx -t
curl -I {PUBLIC_URL}/                                   # 200
curl -s {PUBLIC_URL}/runtime-env.js | grep HOST         # {PUBLIC_URL}/{prefix}
curl -s -o /dev/null -w "%{http_code}\n" {PUBLIC_URL}/{prefix}/actuator/health   # 404 (차단)
curl -s -o /dev/null -w "%{http_code}\n" {PUBLIC_URL}/{prefix}{API_GROUP}/{대표 경로}  # 200·401·403
# HTTPS 선택 시
curl -I http://{SSL_DOMAIN}/                            # 301 → https
```

## 품질 기준

- [ ] 외부 공개 포트는 게이트웨이(`{WEB_PORT}`, HTTPS 시 443)만 존재
- [ ] 프론트엔드가 호출하는 모든 서비스에 prefix location이 있고 `location`·`proxy_pass` 모두 `/`로 끝남
- [ ] `runtime-env.js`의 모든 HOST가 `{PUBLIC_URL}/{prefix}`, 시크릿 값 없음
- [ ] actuator·문서 경로 외부 요청이 404
- [ ] nginx·runtime 설정이 디렉토리 단위로 마운트됨
- [ ] AI location에 `proxy_buffering off`, `proxy_read_timeout` 지정
- [ ] (HTTPS) 80 → 443 리다이렉트, 갱신 cron 등록

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| 게이트웨이 기동 실패 `host not found in upstream` | upstream 서비스명 오타 또는 서비스 미정의 | `docker compose logs gateway`, 서비스명 확인 |
| 502 Bad Gateway | upstream 포트 불일치 또는 대상 서비스 비정상 | 환경파일 포트와 upstream 포트 일치 확인 |
| 재배포 후 502 | 게이트웨이가 이전 컨테이너 주소 보유 | `docker compose restart gateway` (`depends_on.restart: true` 확인) |
| 설정을 바꿨는데 반영 안 됨 | 단일 파일 마운트 + `git pull` 교체 | 디렉토리 마운트로 변경 후 `docker compose up -d gateway` |
| API 404 (프론트엔드 HTML 응답) | prefix location 누락 또는 `/` 누락 | Step 1 결과와 location 대조 |
| API가 서비스에서 404 | prefix가 제거되지 않음 (`proxy_pass` 끝 `/` 누락) | `proxy_pass http://{upstream}/;` 확인 |
| 브라우저가 `localhost`로 API 호출 | `runtime-env.js` 미적용 | `curl {PUBLIC_URL}/runtime-env.js` 내용 확인 |
| AI 응답이 끊기거나 한 번에 도착 | 버퍼링·타임아웃 기본값 | AI location 설정 확인 |
| certbot `Connection refused`·`Timeout` | 80 포트 차단 또는 DNS 불일치 | 방화벽 80 허용, `nslookup {SSL_DOMAIN}` |
| 413 Request Entity Too Large | 업로드 크기 제한 | `client_max_body_size` 상향 |

## 주의사항

- VM 호스트에 nginx가 이미 80 포트를 사용 중이면 게이트웨이 기동 실패 → 호스트 nginx 중지 또는 `{WEB_PORT}` 변경
- `/.well-known/acme-challenge/` location은 갱신에 필요하므로 HTTPS 전환 후에도 80 server에 유지
- 인증서(`certbot/conf`)는 git에 커밋하지 않음
