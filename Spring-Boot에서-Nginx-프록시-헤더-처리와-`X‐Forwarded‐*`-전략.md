# Spring Boot에서 Nginx 프록시 헤더 처리와 `X-Forwarded-*` 전략

## 🔍 목적

Nginx를 리버스 프록시로 사용하면서 Spring Boot 웹서비스에서 **실제 클라이언트 IP, 포트, Host, 프로토콜 정보**를 정확히 추출하고,  
리다이렉트 등 내부 URL 생성 시 정확한 정보를 사용하도록 구성한다.

---

## ✅ 1. Nginx `$remote_addr`, `$remote_port` 의미

| 변수 | 의미 | 설명 |
|-------|------|------|
| `$remote_addr` | 클라이언트 IP | 클라이언트 ↔ Nginx 사이의 연결에서 클라이언트의 IP |
| `$remote_port` | 클라이언트 포트 | 클라이언트 ↔ Nginx 사이의 연결에서 클라이언트의 포트 (ephemeral port) |

> ✅ 따라서, proxy_set_header 에서 이 값을 사용하는 경우 **백엔드는 클라이언트 정보를 얻을 수 있다.**

---

## ✅ 2. `X-Forwarded-*` 헤더의 역할

| 헤더 | 설명 | 예시 |
|------|------|------|
| `X-Forwarded-For` | 원래 클라이언트 IP 주소 | `203.0.113.42` |
| `X-Forwarded-Host` | 원래 요청의 Host | `example.com` |
| `X-Forwarded-Proto` | 원래 요청의 프로토콜 | `https` |
| `X-Forwarded-Port` | 원래 요청의 포트 | `443` |

> ✅ 위 헤더들은 Spring Boot가 "신뢰할 수 있는 프록시로부터 전달됨"을 전제로 설정 시 적용된다.

---

## ✅ 3. Spring Boot의 설정

```yaml
server:
  forward-headers-strategy: framework
```

- Spring Boot 2.4 이상에서 사용 가능
- DispatcherServlet, Spring Security 등에서 URL 생성 시 위 헤더를 자동 반영

---

## 🚨 4. 문제 발생 예시: 잘못된 `X-Forwarded-Port`

```nginx
proxy_set_header X-Forwarded-Port $remote_port;
```

- `$remote_port`는 클라이언트 브라우저의 랜덤 포트 (ex: 53123)
- 이 값이 `X-Forwarded-Port`로 전달되면 Spring Boot는 이를 **서버 포트로 오해**
- 결과:
  - `https://example.com/login` → ❌ `https://example.com:53123/login` 으로 redirect 오류

---

## ✅ 5. 해결 방법

```nginx
# 잘못된 설정 제거 또는 수정
# proxy_set_header X-Forwarded-Port $remote_port;

# 또는 강제 고정
proxy_set_header X-Forwarded-Port 443;
```

---

## ✅ 6. Spring이 신뢰하는 헤더 이름 (변경 불가)

Spring Boot의 내부 URI 재구성 / 리다이렉트 처리에서 신뢰하는 헤더는 다음과 같다:

- `X-Forwarded-For`
- `X-Forwarded-Host`
- `X-Forwarded-Proto`
- `X-Forwarded-Port`

> ⚠️ **헤더 이름은 고정되어 있음**  
> `X-Client-IP`, `X-Custom-Port` 등은 Spring이 인식하지 못하며, 직접 코딩하여 처리해야 함

---

## ✅ 7. 직접 제어가 필요한 경우

- `HandlerInterceptor`, `Filter`, `MDC` 등에서 `request.getHeader("X-Custom-...")` 방식으로 처리
- Spring의 `server.forward-headers-strategy` 에는 영향을 주지 않음

---

## ✅ 8. 요약

| 항목 | 내용 |
|------|------|
| `$remote_addr`, `$remote_port` | 클라이언트 ↔ Nginx 정보 (Spring ↔ Nginx 아님) |
| Spring이 신뢰하는 헤더 | `X-Forwarded-For`, `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Forwarded-Port` |
| 리다이렉트 오류 원인 | 잘못된 `X-Forwarded-Port` 값 전달 |
| 해결법 | 해당 헤더 제거하거나 443 등으로 고정 |
| 사용자 정의 헤더 사용 | 가능하나 직접 코드로 `request.getHeader(...)` 처리 필요 |