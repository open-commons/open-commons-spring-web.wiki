# Unified Exception→HTTP Status Wiring (Spring Boot 2.7.15, JDK 1.8)

GitHub Wiki: 순수 마크다운(미리보기 이미지 금지).  
아래는 **하나의 정책 컴포넌트(ExceptionHttpStatusBinder)** 로 MVC(@ControllerAdvice)와 Spring Security(EntryPoint/DeniedHandler/FailureHandler/Filter)를 **통일**하는 설계/배선 가이드입니다.

---

## 1) 단일 정책 컴포넌트(Binder) 정의

역할
- 예외 타입을 인지해서 HttpStatus(숫자/사유어구)와 에러 바디(JSON) 규격을 결정
- 선택: 로깅 규칙(MDC 키), 헤더(WWW-Authenticate 등), 캐시 금지 헤더까지 일관되게 결정

핵심 설계 포인트
- 스레드세이프(무상태)로 구현
- 매핑 규칙은 구성 가능(Map 또는 Strategy). 운영 중 핫스왑이 필요하면 외부 설정 소스 연계(예: Refreshable) 고려
- 입력: Throwable, HttpServletRequest(선택), Authentication(선택), Path, TraceId(MDC)
- 출력: status(int), reason(String), body(String or Object), headers(Map<String,String>)

---

## 2) MVC 어댑터(@ControllerAdvice)에서 Binder 호출

아이디어
- 기존 사용 중인 ExceptionHttpStatusBinder를 그대로 주입 받아, 예외 수신 시 Binder 결과대로 ResponseEntity를 작성
- body 포맷(JSON 스키마)을 Binder 결과로 통일

``` java
@Order(Ordered.HIGHEST_PRECEDENCE)
@RestControllerAdvice
public class GlobalExceptionHandler {

  private final ExceptionHttpStatusBinder binder;

  public GlobalExceptionHandler(ExceptionHttpStatusBinder binder) {
    this.binder = binder;
  }

  @ExceptionHandler(Throwable.class)
  public ResponseEntity<Object> handle(Throwable ex, HttpServletRequest req) {
    BindResult r = binder.bind(ex, req, null);
    HttpHeaders headers = new HttpHeaders();
    r.headers().forEach(headers::add);
    return new ResponseEntity<>(r.body(), headers, HttpStatus.valueOf(r.status()));
  }
}
```

---

## 3) Security 어댑터 A: AuthenticationEntryPoint

인증 전 실패(AuthenticationException) → Binder로 상태코드/바디/헤더 결정

``` java
public class BinderAuthenticationEntryPoint implements AuthenticationEntryPoint {

  private final ExceptionHttpStatusBinder binder;

  public BinderAuthenticationEntryPoint(ExceptionHttpStatusBinder binder) {
    this.binder = binder;
  }

  @Override
  public void commence(HttpServletRequest req, HttpServletResponse res, AuthenticationException ex) throws IOException {
    BindResult r = binder.bind(ex, req, null);
    r.headers().forEach(res::setHeader);
    res.setStatus(r.status());
    res.setContentType("application/json");
    res.getWriter().write(r.bodyAsString());
  }
}
```

---

## 4) Security 어댑터 B: AccessDeniedHandler

인증됨 + 권한 부족(AccessDeniedException) → Binder로 통일

``` java
public class BinderAccessDeniedHandler implements AccessDeniedHandler {

  private final ExceptionHttpStatusBinder binder;

  public BinderAccessDeniedHandler(ExceptionHttpStatusBinder binder) {
    this.binder = binder;
  }

  @Override
  public void handle(HttpServletRequest req, HttpServletResponse res, AccessDeniedException ex) throws IOException {
    BindResult r = binder.bind(ex, req, SecurityContextHolder.getContext().getAuthentication());
    r.headers().forEach(res::setHeader);
    res.setStatus(r.status());
    res.setContentType("application/json");
    res.getWriter().write(r.bodyAsString());
  }
}
```

---

## 5) Security 어댑터 C: AuthenticationFailureHandler (formLogin 경로 한정)

폼 로그인 필터(UsernamePasswordAuthenticationFilter)의 실패 시에도 동일 Binder 호출

``` java
public class BinderAuthenticationFailureHandler implements AuthenticationFailureHandler {

  private final ExceptionHttpStatusBinder binder;

  public BinderAuthenticationFailureHandler(ExceptionHttpStatusBinder binder) {
    this.binder = binder;
  }

  @Override
  public void onAuthenticationFailure(HttpServletRequest req, HttpServletResponse res, AuthenticationException ex) throws IOException {
    BindResult r = binder.bind(ex, req, null);
    r.headers().forEach(res::setHeader);
    res.setStatus(r.status());
    res.setContentType("application/json");
    res.getWriter().write(r.bodyAsString());
  }
}
```

---

## 6) 선택: 사전 차단 필터(OncePerRequestFilter)

특정 스킴(Authorization: Basic/Bearer) 또는 특정 경로(/login POST 등)에서 정책적으로 즉시 차단

``` java
public class BinderPreBlockFilter extends OncePerRequestFilter {

  private final ExceptionHttpStatusBinder binder;
  private final Predicate<HttpServletRequest> blockRule;

  public BinderPreBlockFilter(ExceptionHttpStatusBinder binder, Predicate<HttpServletRequest> blockRule) {
    this.binder = binder;
    this.blockRule = blockRule;
  }

  @Override
  protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) throws ServletException, IOException {
    if (blockRule.test(req)) {
      BindResult r = binder.bind(new LoginMethodDisabledException("Disabled by policy"), req, null);
      r.headers().forEach(res::setHeader);
      res.setStatus(r.status());
      res.setContentType("application/json");
      res.getWriter().write(r.bodyAsString());
      return;
    }
    chain.doFilter(req, res);
  }
}
```

---

## 7) SecurityFilterChain 배선(요청 매처별로 EntryPoint 분기 + 공통 Binder)

핵심
- Authorization 헤더 경로와 /login 같은 URL 경로를 **서로 다른 EntryPoint**로 분기할 수 있음
- 그 EntryPoint들 내부에서는 **모두 같은 Binder**를 호출 → 정책 일원화
- fallback 기본 EntryPoint도 Binder 기반으로

``` java
@Configuration
public class SecurityConfig {

  @Bean
  public SecurityFilterChain securityFilterChain(HttpSecurity http,
                                                 ExceptionHttpStatusBinder binder,
                                                 BinderAuthenticationFailureHandler failureHandler) throws Exception {

    AuthenticationEntryPoint binderEP = new BinderAuthenticationEntryPoint(binder);
    AccessDeniedHandler binderADH = new BinderAccessDeniedHandler(binder);

    // 헤더 기반 매처(Authorization 존재 시)
    RequestMatcher headerAuth = new RequestHeaderRequestMatcher("Authorization");

    // URL 기반 매처(/login 같은 폼 로그인 엔드포인트)
    RequestMatcher formLoginMatcher = new AntPathRequestMatcher("/login", "POST");

    http
      .csrf().disable()
      .authorizeHttpRequests(a -> a
        .antMatchers("/public/**").permitAll()
        .anyRequest().authenticated()
      )
      .exceptionHandling(e -> e
        .defaultAuthenticationEntryPointFor(binderEP, headerAuth)
        .defaultAuthenticationEntryPointFor(binderEP, formLoginMatcher)
        .authenticationEntryPoint(binderEP) // fallback
        .accessDeniedHandler(binderADH)
      )
      .httpBasic(Customizer.withDefaults()) // 필요 시 커스텀 EP로 교체
      .oauth2ResourceServer(o -> o
        .authenticationEntryPoint(binderEP)
        .accessDeniedHandler(binderADH)
      )
      .formLogin(f -> f
        .loginPage("/login") // 필요 시
        .failureHandler(failureHandler)
      );

    // 선택: 사전 차단 필터(정책이 확실할 때)
    // http.addFilterBefore(new BinderPreBlockFilter(binder, MyBlockRules::shouldBlock), UsernamePasswordAuthenticationFilter.class);

    return http.build();
  }
}
```

---

## 8) 예외→상태 매핑 규칙 샘플 (Binder 내부 전략)

권장 기본
- AuthenticationException: 401(기본), 전용 예외(예: LoginMethodDisabledException)면 403 또는 404
- AccessDeniedException: 403
- MethodArgumentNotValidException, BindException: 400
- HttpRequestMethodNotSupportedException: 405
- HttpMediaTypeNotSupportedException: 415
- 기타: 500

보안 은닉이 필요하면 404로 낮추는 정책을 예외 단위로 허용

---

## 9) 에러 JSON 스키마(예)

- timestamp: ISO-8601
- path: 요청 경로
- status: 숫자 코드
- error: 사유어구(예: FORBIDDEN)
- code: 내부 도메인 에러코드(선택)
- message: 사용자 메시지(민감·구체 정보 제거)
- requestId / traceId: MDC
- cause: 예외 클래스(운영/내부 전용 플래그로 노출 통제)

Binder는 위 스키마를 공통으로 만들어 각 어댑터가 그대로 쓰도록 body를 리턴

---

## 10) 로깅 & 헤더

- 모든 어댑터에서 Binder의 LogSpec을 따라 동일하게 기록
- MDC: requestId, userId, clientIp, authScheme, method, uri 등
- 캐시 금지 헤더, 보안 헤더, WWW-Authenticate 헤더(필요 시만) 통일

---

## 11) 테스트 매트릭스

케이스
- URL(formLogin) 정상/비활성화/잘못된 자격 증명
- Authorization: Basic/Bearer 존재/누락/만료/비활성화
- 인증됨 + 권한 부족(AccessDenied)
- 잘못된 메서드/미디어 타입/바인딩 오류
- 예외 누락 시 fallback 500 되는지

검증 포인트
- 상태코드(403/404/401/400/405/415/500 등)
- 본문 스키마 일치
- 헤더 일치(특히 WWW-Authenticate 유무)
- 로깅 라인(한 줄 규격, MDC 포함)

---

## 12) 자주 나는 실수와 회피

- Provider에서 RuntimeException 던져 500 유도 → 반드시 AuthenticationException/AccessDeniedException 계열 사용
- Response commit 후 추가 쓰기 → EntryPoint/Handler에서 return 전에 정확히 종료
- BasicEntryPoint의 기본 헤더로 브라우저 팝업 뜸 → Binder 정책으로 WWW-Authenticate 제거
- 여러 EntryPoint간 충돌 → defaultAuthenticationEntryPointFor 우선순위와 fallback 명확히

---

## 13) 체크리스트

- [ ] ExceptionHttpStatusBinder: 무상태/스레드세이프, 규칙/포맷/헤더/로깅 통합
- [ ] @ControllerAdvice에서 Binder 호출
- [ ] AuthenticationEntryPoint, AccessDeniedHandler, AuthenticationFailureHandler에서 Binder 호출
- [ ] 요청 매처로 헤더/URL 경로 분기(defaultAuthenticationEntryPointFor)
- [ ] (선택) 사전 차단 필터 적용
- [ ] JSON 에러 포맷, 헤더, 로깅(MDC) 통일
- [ ] 통합 테스트(상태/바디/헤더/로그) 통과

끝.
