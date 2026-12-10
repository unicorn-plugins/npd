# Compose 웹서버(게이트웨이) 구성 가이드

> 본 가이드는 `skills/deploy-compose/SKILL.md`의 Phase 2 / Step 3, Phase 3 / Step 3에서 호출됨.  
> nginx 컨테이너 1개를 유일한 외부 진입점으로 두고, 경로 기반으로 프론트엔드·백엔드·AI 서비스에 라우팅하는 절차를 정의.

## 목적

- 단일 오리진(`{PUBLIC_URL}`)으로 프론트엔드와 API를 함께 제공 → 브라우저 CORS 문제 제거
- 도메인 없이 VM IP로 접속(HTTP), 도메인 입력 시 Let's Encrypt 인증서로 HTTPS 선택 적용
- VM 호스트에 nginx·certbot 설치 불필요 (모두 컨테이너)

## 입력

| 항목 | 출처 |
|------|------|
| `{PUBLIC_URL}`, `{WEB_PORT}`, `{ACCESS_MODE}`, `{SSL_DOMAIN}`, `{SSL_EMAIL}` | `compose-stack-setup.md` Step A |
| 서비스 목록·컨테이너 포트 | `compose-stack-setup.md` Step A·B-3 (`SERVER_PORT`, `APP_PORT`) |
| 프론트엔드 런타임 설정 원본 | `{프론트엔드}/public/runtime-env.js` (Flutter: `web/runtime-env.js`) |

## 출력

| 산출물 | 파일 경로 |
|--------|----------|
| nginx 설정 | `deployment/compose/nginx/default.conf` (현재 적용본) |
| nginx HTTPS 설정 | `deployment/compose/nginx/default.https.conf` (`HTTPS` 선택 시) |
| 프론트엔드 런타임 설정 | `deployment/compose/runtime-env.js` |
| 인증서 저장소 | `deployment/compose/certbot/` (gitignore, `HTTPS` 선택 시) |

---

## Step 1. API 경로 산정

서비스별로 외부에 노출할 API 경로 prefix를 산정. K8s Ingress path 규칙(`deploy/deploy-k8s-back.md`)과 같은 방식.

<!-- IF BACKEND_STACK == JAVA -->
- 각 서비스 Controller 클래스의 `@RequestMapping`과 메소드 매핑 정보를 읽어 prefix 산정
<!-- ELIF BACKEND_STACK == PYTHON -->
- 각 서비스 `app/presentation/`의 경로 데코레이터(`@app.get`, `@router.post` 등)와  
  `APIRouter(prefix=...)`·`include_router(prefix=...)` 정보를 읽어 prefix 산정
<!-- ENDIF -->
- AI 서비스: FastAPI router prefix 확인
- 서비스 간 prefix가 겹치면 더 긴(구체적인) prefix로 분리 (nginx는 가장 긴 prefix location 우선 적용)
- `/health`, `/actuator`, `/docs`, `/openapi.json`은 외부 노출 대상에서 제외

산정 결과 예시:

| prefix | 서비스 | upstream |
|--------|--------|----------|
| `/api/v1/auth` | auth | `auth:8081` |
| `/api/v1/members` | member | `member:8082` |
| `/api/v1/ai` | ai-service | `ai-service:8000` |
| `/` | frontend | `frontend:8080` |

---

## Step 2. nginx 설정 작성 (HTTP)

`deployment/compose/nginx/default.conf`

```nginx
upstream frontend   { server {프론트엔드}:8080; }
upstream {서비스명}  { server {서비스명}:{SERVER_PORT}; }
upstream {AI서비스}  { server {AI서비스}:{APP_PORT}; }

server {
    listen 80;
    server_name _;
    client_max_body_size 20m;

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Let's Encrypt 인증서 발급·갱신용 (HTTPS 선택 시 사용, HTTP 모드에서도 유지 가능)
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    # 백엔드 API (Step 1 산정 결과마다 1개)
    location /api/v1/{리소스} {
        proxy_pass http://{서비스명};
    }

    # AI API (LLM 장시간 응답·SSE 스트리밍)
    location /api/v1/ai {
        proxy_pass http://{AI서비스};
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_read_timeout 300s;
    }

    # 프론트엔드 (SPA)
    location / {
        proxy_pass http://frontend;
    }
}
```

- `proxy_pass`에 URI(끝의 `/` 포함)를 붙이지 않음 → 요청 경로를 그대로 전달 (prefix 제거·rewrite 금지)
- `upstream`의 포트는 컨테이너 내부 포트 (`env/{서비스명}.env`의 `SERVER_PORT`·`APP_PORT`)
- 서비스 간 내부 호출은 게이트웨이를 거치지 않고 compose 서비스명으로 직접 호출

---

## Step 3. 프론트엔드 런타임 설정

`{프론트엔드}/public/runtime-env.js`를 복사해 `deployment/compose/runtime-env.js`를 작성하고,  
서비스별 HOST 값을 모두 `{PUBLIC_URL}`로 변경.

```javascript
window.__runtime_config__ = {
  API_GROUP: "/api/v1",
  // 모든 서비스 HOST = 게이트웨이 외부 주소 (경로로 라우팅)
  AUTH_HOST: "{PUBLIC_URL}",
  MEMBER_HOST: "{PUBLIC_URL}",
  AI_HOST: "{PUBLIC_URL}",
};
```

- `API_GROUP` 등 HOST 외 항목은 원본 값 유지
- 브라우저가 직접 호출하므로 compose 서비스명(`http://member:8082`) 사용 금지
- 이 파일은 프론트엔드 컨테이너에 볼륨 마운트(`compose-stack-setup.md` B-5)되므로 수정 후 이미지 재빌드 불필요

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
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certbot/www:/var/www/certbot:ro
      - ./certbot/conf:/etc/letsencrypt:ro
    mem_limit: 64m
    depends_on:
      {프론트엔드}:
        condition: service_started
        restart: true
      {서비스명}:
        condition: service_healthy
        restart: true
      {AI서비스}:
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
- `WEB_PORT`는 보간용 `.env`에 기록 (미기록 시 80)
- `certbot`은 `profiles`로 분리되어 `docker compose up`에 포함되지 않음 (Step 5에서 `run`으로만 실행)
- `HTTP` 모드에서는 `certbot` 서비스와 certbot 볼륨 2줄을 생략 가능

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

### 5-3. HTTPS 설정 작성

`deployment/compose/nginx/default.https.conf` — Step 2 설정의 `location` 블록을 443 server로 옮기고 80은 리다이렉트.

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

    # Step 2의 백엔드·AI·프론트엔드 location 블록 그대로
}
```

### 5-4. 전환

```bash
cp nginx/default.https.conf nginx/default.conf
# docker-compose.yml gateway의 "443:443" 주석 해제
docker compose up -d gateway            # 포트 변경 반영 (재생성)
docker compose exec gateway nginx -t    # 설정 검증
```

- `runtime-env.js`의 HOST와 백엔드 CORS 허용 목록이 `https://{SSL_DOMAIN}`인지 확인, 변경 시 해당 서비스 재기동

### 5-5. 인증서 갱신 (90일 만료)

VM crontab에 등록 (`crontab -e`).

```
0 3 * * 1 cd ~/workspace/{ROOT}/deployment/compose && docker compose run --rm certbot renew -q && docker compose exec gateway nginx -s reload
```

---

## 검증

```bash
docker compose exec gateway nginx -t
curl -I {PUBLIC_URL}/                         # 200
curl -s -o /dev/null -w "%{http_code}\n" {PUBLIC_URL}{대표 API 경로}
# HTTPS 선택 시
curl -I http://{SSL_DOMAIN}/                  # 301 → https
```

## 품질 기준

- [ ] 외부 공개 포트는 게이트웨이(`{WEB_PORT}`, HTTPS 시 443)만 존재
- [ ] 모든 백엔드·AI API prefix에 location이 있고 `proxy_pass`에 URI 미포함
- [ ] `runtime-env.js`의 모든 HOST가 `{PUBLIC_URL}`
- [ ] AI location에 `proxy_buffering off`, `proxy_read_timeout` 지정
- [ ] (HTTPS) 80 → 443 리다이렉트, 갱신 cron 등록

## 트러블슈팅

| 증상 | 원인 | 해결 |
|------|------|------|
| 게이트웨이 기동 실패 `host not found in upstream` | upstream 서비스명 오타 또는 서비스 미정의 | `docker compose logs gateway`, 서비스명 확인 |
| 502 Bad Gateway | upstream 포트 불일치 또는 대상 서비스 비정상 | 환경파일 포트와 upstream 포트 일치 확인, 대상 서비스 상태 확인 |
| 재배포 후 502 | 게이트웨이가 이전 컨테이너 주소 보유 | `docker compose restart gateway` (`depends_on.restart: true` 누락 확인) |
| API 404 (프론트엔드 index.html 응답) | 해당 prefix location 누락 | Step 1 산정 결과와 location 대조 |
| 브라우저가 `localhost`로 API 호출 | `runtime-env.js` 미마운트 또는 HOST 미변경 | `curl {PUBLIC_URL}/runtime-env.js` 내용 확인 |
| AI 응답이 끊기거나 한 번에 도착 | 버퍼링·타임아웃 기본값 | AI location 설정 확인 |
| certbot `Connection refused`·`Timeout` | 80 포트 차단 또는 DNS 불일치 | 방화벽 80 허용, `nslookup {SSL_DOMAIN}` |
| 413 Request Entity Too Large | 업로드 크기 제한 | `client_max_body_size` 상향 |

## 주의사항

- VM 호스트에 nginx가 이미 80 포트를 사용 중이면 게이트웨이 기동 실패 → 호스트 nginx 중지 또는 `{WEB_PORT}` 변경
- `/.well-known/acme-challenge/` location은 갱신에 필요하므로 HTTPS 전환 후에도 80 server에 유지
- 인증서(`certbot/conf`)는 git에 커밋하지 않음
