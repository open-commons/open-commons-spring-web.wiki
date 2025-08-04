# 📄 Spring Web 요청 흐름 기반 Thread 이름 설정 전략 (Filter + Interceptor + AOP 조합)

---

## ✅ 목적

HTTP 요청 처리 중 로그 추적, 성능 측정 등을 위해  
요청별 Thread 이름을 IP, 포트, URI 등의 정보로 설정하고자 할 때,  
**어디에서 Thread 이름을 설정하는 것이 가장 합리적인가?**  
이를 판단하기 위한 기준과 구현 예시를 설명합니다.

---

## ✅ 요청 처리 흐름 (Spring Boot + Spring Security 기준)

```plaintext
Client
  ↓
Embedded Tomcat (Servlet Container)
  ↓
Servlet Filter Chain
  ├─> Security Filters (DelegatingFilterProxy → FilterChainProxy)
  ├─> CharacterEncodingFilter, HiddenHttpMethodFilter, ...
  ↓
DispatcherServlet
  ↓
HandlerMapping → HandlerExecutionChain
  ↓
HandlerInterceptor.preHandle()
  ↓
AOP Advice (@Around, @Before)
  ↓
Controller.method()
  ↓
HandlerInterceptor.postHandle()
  ↓
View or @ResponseBody 처리
  ↓
HandlerInterceptor.afterCompletion()
  ↓
Response
```

---

## ✅ Thread 이름 설정 위치 비교

| 항목 | HandlerInterceptor | OncePerRequestFilter |
|------|---------------------|------------------------|
| 실행 시점 | DispatcherServlet 이후 | DispatcherServlet 이전 |
| IP/URI 접근 가능 | ✅ | ✅ |
| 인증 이후 정보 사용 가능 | ✅ | ❌ |
| AOP 적용 포함 여부 | ✅ 이후 포함됨 | ✅ 이후 전체 포함 |
| 전체 요청 범위 적용 | ⚠️ 제한적 | ✅ 모든 레이어 적용됨 |
| MDC, 로그 추적 시작점 적합도 | ⚠️ 보조 | ✅ 최적 |

---

## ✅ 추천 조합 전략

| 구성 요소 | 역할 |
|------------|------|
| 🔹 `OncePerRequestFilter` | 요청 초기 진입 시 IP/URI 기반 Thread 이름 설정 |
| 🔹 `HandlerInterceptor` | 로그인 사용자 정보 등 SecurityContext 보강 |
| 🔹 `@Around` AOP | 특정 비즈니스 메서드 기준 로그 tag 설정 또는 Thread name 보강 |

---

## ✅ 구현 예시

### 🔹 ThreadNamingFilter.java (DispatcherServlet 이전)

```java
public class ThreadNamingFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        String ip = request.getRemoteAddr();
        int port = request.getRemotePort();
        String uri = request.getRequestURI();

        String originalName = Thread.currentThread().getName();
        String newName = String.format("[IP:%s:%d URI:%s] %s", ip, port, uri, originalName);

        Thread currentThread = Thread.currentThread();
        currentThread.setName(newName);

        try {
            filterChain.doFilter(request, response);
        } finally {
            currentThread.setName(originalName);  // 복원 필수
        }
    }
}
```

---

### 🔹 LoggingInterceptor.java (DispatcherServlet 이후, 인증 정보 기반 보강)

```java
public class LoggingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        String username = (auth != null && auth.isAuthenticated()) ? auth.getName() : "anonymous";

        String baseName = Thread.currentThread().getName();
        Thread.currentThread().setName(baseName + " [user:" + username + "]");
        return true;
    }
}
```

---

### 🔹 LoggingAspect.java (비즈니스 메서드 기준 AOP 로깅)

```java
@Aspect
@Component
public class LoggingAspect {

    @Around("@annotation(org.springframework.web.bind.annotation.RequestMapping)")
    public Object logAround(ProceedingJoinPoint pjp) throws Throwable {
        String oldName = Thread.currentThread().getName();
        String tag = "[Method:" + pjp.getSignature().getName() + "]";
        Thread.currentThread().setName(oldName + " " + tag);
        try {
            return pjp.proceed();
        } finally {
            Thread.currentThread().setName(oldName);
        }
    }
}
```

---

## ✅ 결론 요약

| 목적 | 추천 위치 | 이유 |
|------|------------|------|
| IP/URI 기준 thread 이름 설정 | `OncePerRequestFilter` | DispatcherServlet 이전 전체 적용 가능 |
| 인증정보(userId 등) 보강 | `HandlerInterceptor` | SecurityContext 접근 가능 |
| 메서드 단위 trace tag 추가 | AOP `@Around` | 세부 로직 단위 추적 가능 |

---

## ✅ 응답 속도 측정, MDC, 로그 태깅까지 확장하고 싶다면?

- `ThreadNamingFilter`: MDC 초기값 설정, 응답 타임 측정 시작
- `LoggingInterceptor`: 사용자 인증/세션 기반 MDC 필드 추가
- `@Around` AOP: 로그 필드 및 메서드 실행시간 측정

---

이 구조를 활용하면 전체 요청의 흐름에 따라 Thread 이름과 로그 태그를 안정적으로 일관되게 유지할 수 있습니다.