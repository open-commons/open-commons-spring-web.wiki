# 🧩 Spring Boot Filter Chain 순서 정리 및 Filter 등록 방식 비교

---

## ✅ Spring Boot 기본 Filter Chain 순서

Spring Boot + Spring Security 환경에서의 Filter 순서는 대체로 다음과 같습니다.  
(순서는 `Ordered` 기준 숫자가 작을수록 먼저 실행)

| 순서 | 필터 이름 | 클래스 | 비고 |
|------|-----------|--------|------|
| 1 | `CharacterEncodingFilter` | `org.springframework.web.filter.CharacterEncodingFilter` | 인코딩 설정 |
| 2 | `HiddenHttpMethodFilter` | `org.springframework.web.filter.HiddenHttpMethodFilter` | PUT/DELETE 지원 |
| 3 | `FormContentFilter` | `org.springframework.web.filter.FormContentFilter` | Form 파라미터 처리 |
| 4 | `RequestContextFilter` | `org.springframework.web.filter.RequestContextFilter` | RequestContextHolder 지원 |
| 5 | `SecurityFilterChain` | `org.springframework.security.web.FilterChainProxy` | Spring Security의 모든 필터 포함 |
| 6 | `HttpPutFormContentFilter` | `org.springframework.web.filter.HttpPutFormContentFilter` | PUT 본문 처리 |
| 7 | `WebMvcMetricsFilter` | `org.springframework.boot.actuate.metrics.web.servlet.WebMvcMetricsFilter` | Metrics 수집 |
| 8 | `ServletWebServerApplicationContext` 등록 필터 | `FilterRegistrationBean` 또는 `@WebFilter` 기반 | 사용자 정의 필터 |

---

## ✅ 사용자 정의 Filter 등록 방식 비교

| 등록 방식 | 클래스 | 설명 | Security FilterChain 앞 등록 가능? |
|-----------|--------|------|-----------------------------|
| `@Bean` | `Filter` | 단순 Spring Bean으로 등록, 우선순위 미제어 | ❌ |
| `@Bean` + `FilterRegistrationBean` | `Filter` | 명시적으로 우선순위 지정 및 URL 매핑 설정 | ✅ |
| `@WebFilter` + `@ServletComponentScan` | `Filter` | Java EE 기반, 서블릿 컨테이너 레벨에서 등록 | ✅ |

---

## ✅ 시퀀스 다이어그램: 요청 처리 시 Filter Chain 동작 흐름

```plaintext
Client
  │
  ▼
[Embedded Servlet Container (Tomcat)]
  │
  ▼
[FilterRegistrationBean 필터] ← 사용자 정의 (우선순위: HIGHEST_PRECEDENCE)
  │
  ▼
[Spring Security Filter (DelegatingFilterProxy → FilterChainProxy)]
  │
  ▼
[Spring Boot 기본 Servlet Filters]
  │
  ▼
[DispatcherServlet]
  │
  ▼
[HandlerInterceptor / AOP / Controller]
```

---

## ✅ 실무 추천 가이드

| 목적 | 위치 | 등록 방식 | 비고 |
|------|------|-----------|------|
| 요청 초입에서 Thread 이름 설정 | FilterChain 최상단 | `FilterRegistrationBean` + `HIGHEST_PRECEDENCE` | MDC 초기화 |
| 인증 후 사용자 기반 로깅 | DispatcherServlet 이후 | `HandlerInterceptor` | SecurityContext 접근 가능 |
| 메서드 단위 trace 및 tag 설정 | DispatcherServlet 이후 | `@Around` AOP | 비즈니스 메서드 단위 |

---

## ✅ 결론

- Spring Boot는 기본 Servlet Filter와 Security Filter를 포함한 복잡한 체인을 자동 구성
- **Security FilterChain보다 앞에 위치시키려면 반드시 `FilterRegistrationBean.setOrder(...)`를 사용해야 함**
- DispatcherServlet 이전/이후를 명확히 나눠 필요한 정보를 적절히 설정하도록 전략 분리 필요