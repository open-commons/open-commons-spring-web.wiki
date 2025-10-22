# MVC와 Security를 아우르는 단일 예외→HTTP Status 매핑 전략 (Spring Boot 2.7.15)

## 결론 요약

1. Spring MVC와 Spring Security는 예외를 서로 다른 경로로 처리한다.
   - MVC: DispatcherServlet → HandlerExceptionResolver(@ControllerAdvice 포함)
   - Security: ExceptionTranslationFilter → AuthenticationEntryPoint / AccessDeniedHandler
2. 이 둘을 프레임워크 내부에서 “하나의 최종 처리 지점”으로 완전히 통합하는 공식 훅은 없다.
3. 대신 “단일 정책(매핑) 컴포넌트”를 만들어, MVC와 Security의 진입점들에서 공통으로 호출하게 하는 방식이 가장 현실적이고 안정적이다.
4. 즉, 단일 소스(예: ExceptionHttpStatusBinder)를 정의하고, 아래 어댑터들이 이를 공통 참조하도록 배선한다.

---

## 권장 아키텍처(단일 소스 + 다중 어댑터)

단일 매핑 소스
- Exception→HttpStatus 정책을 수행하는 컴포넌트 하나를 만든다.
- 예: ExceptionHttpStatusBinder (이미 사용 중인 컴포넌트를 그대로 재사용)

어댑터(진입점) — 모두 동일 정책을 참조
1) MVC 어댑터
   - @ControllerAdvice (또는 커스텀 HandlerExceptionResolver)
   - 동작: 예외를 받으면 Binder로 상태코드 결정 후 ResponseEntity 작성

2) Security 어댑터 A: AuthenticationEntryPoint
   - 트리거: AuthenticationException (인증 전 단계 실패)
   - 동작: Binder로 상태코드 결정(기본 401, 전용 예외면 403 또는 404 등) 후 바디/헤더 작성

3) Security 어댑터 B: AccessDeniedHandler
   - 트리거: AccessDeniedException (인증됨 + 권한 부족)
   - 동작: Binder로 상태코드 결정(기본 403) 후 바디/헤더 작성

4) Security 어댑터 C: AuthenticationFailureHandler (폼 로그인 경로 한정)
   - 트리거: UsernamePasswordAuthenticationFilter 실패
   - 동작: Binder 결과를 반영해 상태코드 및 바디 작성

5) 선택: 사전 차단 필터(OncePerRequestFilter)
   - 목적: 특정 스킴이나 엔드포인트를 정책적으로 즉시 차단
   - 동작: 조건 만족 시 Binder 결과대로 상태코드 세팅 후 체인 중단

6) 선택: ErrorController/BasicErrorController 커스터마이징
   - 목적: MVC 경로의 마지막 fallback 에러 포맷 통일
   - 주의: Security에서 이미 응답이 커밋되면 도달하지 않음

---

## 중요한 사실(왜 “완전한 한 군데”가 어려운가)

- MVC는 컨트롤러 이후 계층이며, Security는 컨트롤러 이전(필터 체인)에 있다.
- Security 예외는 ExceptionTranslationFilter가 먼저 가로채므로, MVC의 @ControllerAdvice까지 전달되지 않는다.
- Spring Boot의 기본 에러 페이지(ErrorController)는 Security가 응답을 커밋하기 전에만 관여 가능하다.
- 따라서 “하나의 엔드포인트에서 모든 예외를 자동으로”는 구조적으로 불가하며, “하나의 정책을 여러 진입점에서 공통 호출”하는 패턴이 유일하게 일관성을 담보한다.

---

## 매핑 규칙 설계 팁

권장 기본 규칙
- AuthenticationException: 기본 401, 전용 정책에 따라 403 또는 404로 오버라이드 가능
- AccessDeniedException: 403
- 기타 런타임 예외: 500 (필요 시 400, 422 등으로 확장)

전용 예외 케이스
- LoginMethodDisabledException: 403 또는 404 (은닉 목적이면 404)
- TokenExpiredException: 401 (WWW-Authenticate 헤더 여부는 정책에 따름)
- InvalidScopeException: 403 또는 400 (내부 규약에 맞춰 통일)

출력 포맷
- JSON 바디 스키마를 통일: timestamp, path, error, message, code(내부코드), requestId(MDC) 등
- Content-Type, 캐시 금지 헤더, WWW-Authenticate 헤더(필요 시만)를 정책으로 정의

로깅
- 모든 어댑터에서 동일한 로깅 유틸 호출: MDC에 requestId, user, clientIp, authScheme 등을 설정
- 민감 정보는 바디/로그에 노출 금지

---

## SecurityFilterChain 배선 가이드(개념 정리)

- ExceptionHandling
  - authenticationEntryPoint: 기본 EP
  - accessDeniedHandler: 권한 부족 EP
  - defaultAuthenticationEntryPointFor(EP, 요청 매처): 매처별 다른 EP 적용
    - 예시 매처: RequestHeaderRequestMatcher("Authorization") → 헤더 인증 경로 전용
    - 예시 매처: URL 패턴 매처 → /login 같은 폼 로그인 경로 전용

- 인증 메커니즘별
  - formLogin: 실패 핸들러에서 같은 Binder 호출
  - httpBasic: 기본 EntryPoint 대신 커스텀 EntryPoint로 교체
  - oauth2ResourceServer (Bearer/JWT): authenticationEntryPoint 및 accessDeniedHandler 지정

요점: 어떤 경로(헤더/URL/기타)로 들어오든 “해당 진입점에서” ExceptionHttpStatusBinder를 호출하라.

---

## 궁금하다!!!

Q. “최종적으로 1군데에서 처리할 수는 없어?”  
A. 프레임워크 상의 단일 훅은 없다. 하지만 “Exception→HttpStatus 정책은 한 군데(Binder)에서 정의”하고, MVC와 Security의 진입점들이 그 정책을 공통 호출하도록 만들면 결과적으로 “한 군데의 정책으로 전체를 지배”할 수 있다.

Q. “ExceptionHttpStatusBinder를 Security 영역에서도 쓸 수 있나?”  
A. 그렇다. AuthenticationEntryPoint, AccessDeniedHandler, AuthenticationFailureHandler, (선택)사전필터에서 동일 Binder를 호출하면 된다. 권장 접근이다.

Q. “스프링 내부에 최종 매핑 테이블이 있나?”  
A. 없다. MVC와 Security가 각자 처리한다. Spring Boot의 ErrorController는 마지막 보루일 뿐, Security에서 이미 커밋되면 관여하지 못한다.

---

## 체크리스트

- 단일 매핑 소스(ExceptionHttpStatusBinder)를 프로젝트 공용 빈으로 노출했는가
- @ControllerAdvice에서 Binder를 호출하는가
- Security에서
  - AuthenticationEntryPoint가 Binder를 호출하는가
  - AccessDeniedHandler가 Binder를 호출하는가
  - (폼 로그인 시) AuthenticationFailureHandler가 Binder를 호출하는가
  - (선택) 사전 차단 필터가 Binder를 호출하는가
- JSON 에러 포맷과 헤더, 로깅 정책을 공통 유틸로 통일했는가
- 매처별 EntryPoint 구성으로 헤더 vs URL 경로를 확실히 분기했는가

끝.
