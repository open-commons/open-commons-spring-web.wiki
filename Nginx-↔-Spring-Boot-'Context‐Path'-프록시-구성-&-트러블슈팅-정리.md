# Nginx ↔ Spring Boot (test-svc) 프록시 구성 & 트러블슈팅 정리


## 목표
- **외부 URL:** `https://your-domain/test-svc/...`
- **내부 Spring Boot 수신 경로:** `/...` (prefix 제거)
- **앱이 생성하는 링크/정적 자원 URL:** `/test-svc/...` (prefix 반영)

---

## 핵심 개념 요약
1. **프리픽스 제거:** Nginx에서 `/test-svc/` 접두어를 제거해 백엔드로 전달  
   → `proxy_pass http://test-svc/;` (끝에 `/` 포함) 조합이 중요.

2. **프리픽스 알림:** 백엔드가 링크/리소스 URL 생성 시 `/test-svc`를 알 수 있도록  
   → `X-Forwarded-Prefix: /test-svc` + Spring Boot `forward-headers-strategy: framework`

3. **리다이렉트 이슈 회피:** `/test-svc` (끝 슬래시 없음) 접근 시 **외부 3xx 없이 내부 처리**하거나, 절대 URL 리다이렉트 시에도 **443 포트가 노출되도록** 보정.

4. **브라우저 301/308 캐시** 주의: 과거 잘못된 리다이렉트(`:8443` 포함)가 캐시되면 주소창 포트가 바뀌어 보일 수 있음.

---

## 최종 Nginx 설정(test-svc 관련) 예시

``` nginx

upstream test-svc-backend {
  server 127.0.0.1:9900;
}

server {
  # 실제 환경: 8443 수신 (firewalld와 같은 서비스가 443 → 8443 포워딩)
  # 권장: 가능하면 Nginx가 443도 직접 listen 하도록 추가
  # HTTP/2 를 적용하고 싶으면 마지막에 `http2` 추가
  # listen 443  ssl;
  listen 8443 ssl;
  server_name your-domain;

  # 선택: 절대/상대 리다이렉트 동작 제어
  # absolute_redirect off;   # 상대 경로 Location 유지
  # port_in_redirect off;  # 절대 URL Location 생성 시 포트 제거

  client_max_body_size 1024G;

  # SSL
  # 공인인증서 인증 파일
  ssl_certificate /etc/nginx/cert/your-domain.crt;
  # 공인인증서 인증 키 파일
  ssl_certificate_key /etc/nginx/cert/your-domain.key;
  ssl_protocols TLSv1.2 TLSv1.3;
  ssl_prefer_server_cipher on;

  # 1) /test-svc/** → 백엔드로 프록시 (접두어 제거)
  location ^~ /test-svc/ {
    # http:// 다음에 오는 값은 `upstream` 과 매칭되는 값이며, 끝에 / 로 추가함으로써 접두어 제거
    proxy_pass http://test-svc-backend/;   
    # 업스트림 Location 재작성 금지
    proxy_redirect off;

    # 프록시 헤더: 앱이 외부 주소/포트/프리픽스 인지
    proxy_set_header Host        $host;
    proxy_set_header X-Real-IP       $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto   $scheme;   # https
    proxy_set_header X-Forwarded-Host  $host;   # your-domain
    proxy_set_header X-Forwarded-Port  443;     # 외부 포트 고정
    proxy_set_header X-Forwarded-Prefix  /test-svc;   # 프리픽스
    proxy_set_header X-Client-Port     $remote_port;
  }

  # 2) /ng-erp (슬래시 없음) → 외부 리다이렉트 없이 내부 재매칭
  location = /test-svc { 
    rewrite ^ /test-svc/ last;
  }

  # (선택) 다른 경로는 필요에 따라 위와 같은 방식으로 설정
  # 기본경로(/)를 다른 서비스와 연결하기  위해서 사용하지 않는 경우
  # 명확히 차단/리디렉트
  location / { return 404; }
}
```

### Why?
- `location ^~ /test-svc/` + `proxy_pass http://test-svc/;` 로 **/test-svc/ 접두어 제거**
- `X-Forwarded-Prefix: /test-svc` 로 **앱이 외부 경로를 인지** (링크/정적 경로 생성에 반영)
- `/test-svc`는 **내부 rewrite**로 처리 → **브라우저 3xx 없음** → 주소창 포트 변조 방지
- `proxy_redirect off;` 로 업스트림 `Location` 자동 재작성 방지

> 참고: 가능하면 Nginx가 **443을 직접 listen** 하도록 권장(포워딩 제거). 절대 URL 생성 경로에서도 포트가 443으로 고정되니 안정적.

---

## Spring Boot 설정
```yaml
# Spring Boot 2.7.x
server:
  servlet:
  context-path: /      # 또는 항목 제거(기본 /)
  forward-headers-strategy: framework  # X-Forwarded-* 해석
```

- 이렇게 하면 컨트롤러 매핑은 `/sched/...` 등 **프리픽스 없이 단순**하게 유지.
- 하지만 `request.getContextPath()`는 `/test-svc`로 보정되어, 템플릿/리다이렉트/리소스 URL 생성 시 **외부 경로가 /test-svc/...로 출력**.

---

## 템플릿/정적 리소스 작성 원칙
### Thymeleaf
```html
<link rel="stylesheet" th:href="@{/static/css/app.css}">
<script th:src="@{/static/js/app.js}"></script>
<a th:href="@{/sched/v1/attendances/users}">링크</a>
```
→ `@{...}`가 컨텍스트(`/test-svc`)를 자동 반영.

### JSP
```jsp
<link rel="stylesheet" href="<c:url value='/static/css/app.css'/>">
<script src="<c:url value='/static/js/app.js'/>"></script>
```

### 순수 JS(템플릿에서 주입)
```html
<meta name="app.basePath" th:content="${#httpServletRequest.contextPath}">
<script>
  const BASE = document.querySelector('meta[name="app.basePath"]')?.content || '';
  const api = (p) => `${BASE}${p.startsWith('/') ? p : '/' + p}`;
  // 예: fetch(api('/api/user'));
</script>
```

---

## 로그에 컨텍스트(/test-svc) 제외하고 기록하기
`request.getRequestURI()`에는 컨텍스트가 포함됩니다. **로그에는 컨텍스트를 제거**해서 기록하는 예:

```java
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
    throws ServletException, IOException {

    // #1. Servlet 경로 (Context Path 제외)
    String servletPath = request.getServletPath();
    // #2. remote host, remote port 정보 추가
    String reqUri = new StringBuffer(request.getMethod()) //
        .append(' ') //
        .append(servletPath) //
        .append(' ') //
        .append(ProxyHeaderUtil.getClientRealIP(request, this.proxyHeader)) //
        .append(':') //
        .append(ProxyHeaderUtil.getClientRealPort(request, this.proxyHeader)) //
        .toString();

    final String threadName = ThreadUtils.setThreadName(reqUri);
    this.threadLocalContext.set(THREAD_NAME_DEFAULT, threadName);
    this.threadLocalContext.set(THREAD_NAME_INTERCEPTED_URL, reqUri);
    MDC.put(THREAD_NAME_INTERCEPTED_URL, reqUri);

    try {
      filterChain.doFilter(request, response);
    } finally {
      String otn = (String) this.threadLocalContext.get(THREAD_NAME_DEFAULT);

      if (otn != null) {
        ThreadUtils.setThreadName(otn);
        this.threadLocalContext.clear();
      }

      MDC.clear();
    }

}
```

> 대안: `request.getServletPath()`(+ `getPathInfo()`) 사용 시 보통 컨텍스트 제외 경로를 바로 얻을 수 있음.

---

## 진단/테스트 팁

### 1) 어떤 vhost가 응답하는지 보기
```nginx
add_header X-Debug "test-svc-block" always;
```
```bash
curl -Ik https://your-domain/test-svc --resolve your-domain:443:10.12.1.11 -v
```

### 2) 리다이렉트/포트 노출 검사
- 브라우저 개발자도구 → 네트워크 탭 `Preserve log` 켜고 시작 URL 접근
- **첫 3xx**가 있는지, **Location**에 `:8443`가 있는지 확인
- 캐시 이슈 의심 시 **시크릿 창 + Disable cache**로 재시도

### 3) 브라우저 301/308 캐시 제거
- 시크릿 창, 캐시/쿠키 삭제
- 크롬: `chrome://net-internals/#hsts` → 도메인 삭제

### 4) 443 직접 listen 권장
가능하면 firewalld의 443→8443 포워딩을 제거하고, Nginx가 443을 직접 listen 하도록 변경:
```nginx
server {
  listen 443  ssl http2;
  listen 8443 ssl http2;  # 선택
  server_name your-domain;
  ...
}
```
firewalld 정리:
```bash
sudo firewall-cmd --permanent --remove-forward-port=port=443:proto=tcp:toport=8443:toaddr=
sudo firewall-cmd --reload
```

---

## 결론 체크리스트
- [x] `location ^~ /test-svc/` + `proxy_pass http://test-svc/;` (슬래시 규칙 OK)
- [x] `X-Forwarded-Prefix: /test-svc` + `server.forward-headers-strategy=framework`
- [x] `/test-svc` → **내부 rewrite** (외부 3xx 회피) _또는_ 443 기준 절대 리다이렉트
- [x] `proxy_redirect off;` (업스트림 Location 재작성 방지)
- [x] 템플릿/JS는 **컨텍스트 인지 URL** 사용(Thymeleaf `@{...}`, `<c:url>`, 주입된 `contextPath`)
- [x] 브라우저 301/308 캐시 제거
- [x] (가능하면) Nginx가 443도 직접 listen

---

## 부록: 흔한 함정
- `proxy_pass http://test-svc;` (끝 `/` 없음) → **접두어 제거 안 됨**
- 템플릿/JS에서 절대경로를 하드코딩 (`href="/static/..."`) → `/test-svc` 우회
- 다른 vhost가 매칭되어 `/` 리다이렉트 동작을 받음 → `server_name` 정확히 지정
- 과거 리다이렉트 캐시로 주소창이 `:8443`로 자동 변경
