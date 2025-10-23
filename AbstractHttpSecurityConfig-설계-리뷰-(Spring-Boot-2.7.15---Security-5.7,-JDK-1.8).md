# AbstractHttpSecurityConfig 설계 리뷰 (Spring Boot 2.7.15 / Security 5.7, JDK 1.8)

GitHub Wiki: 순수 마크다운(미리보기 이미지 금지). 코드블록 대신 인라인 코드만 사용합니다.

---

## 결론 요약

당신의 아이디어, 즉 `HttpSecurity`의 각 `Customizer<T>`에 1:1로 대응하는 메서드를 선언하고, 템플릿 메서드(`configure(HttpSecurity)`)가 일괄 호출하는 구조는 **현장 적용에 유리**합니다. 단, 현재 초안에는 다음과 같은 **컴파일/동작 오류 가능성**과 **설계 개선 포인트**가 존재합니다. 아래 권고 수정안을 반영하면, “개발자는 필요한 메서드만 오버라이드”하면서도 “설정 순서를 표준화”하고 “콜백 난독화 문제”를 해결할 수 있습니다.

---

## 핵심 이슈와 해결책

1) 메서드 시그니처와 메서드 참조 불일치(컴파일 오류 가능)
- 문제: `HttpSecurity#xxx(Customizer<T>)`는 `void customize(T t)` 시그니처를 요구합니다. 현재 템플릿의 오버라이드 훅들은 `T`를 입력받고 `T`를 반환합니다. 이 상태에서 `http.xxx(this::method)` 형태의 메서드 참조를 넘기면, `void customize(T)`에 `T method(T)`를 바인딩하려는 꼴이라 **타입 미스매치**가 납니다.
- 원인: Java에서 메서드 참조는 반환형까지 정확히 맞아야 하며, `Consumer<T>` 자리(반환형 `void`)에 `Function<T,R>` 메서드 참조를 넣을 수 없습니다.
- 해결: 택1
  - 해결안 A: 모든 훅 메서드의 반환형을 `void`로 바꿈. 예) `protected void httpBasic(HttpBasicConfigurer<HttpSecurity> c)`. 이렇게 하면 `http.httpBasic(this::httpBasic)`이 **메서드 참조만으로** 정확히 매칭됩니다.
  - 해결안 B: 반환형을 유지하고, 템플릿 내부 호출을 **람다**로 감쌉니다. 예) `http.httpBasic(c -> this.httpBasic(c));`. 람다 본문에서 반환값을 단순히 무시하는 방식은 허용됩니다. 다만 일관성과 가독성 면에서 해결안 A가 더 깔끔합니다.

2) `authorizeHttpRequests`와 `authorizeRequests` 동시 호출
- 문제: 두 설정은 개념적으로 중복이며, 하나는 신규(AuthorizationManager 기반), 다른 하나는 구 API(표현식 기반, 5.7에서 사실상 교체 방향)입니다. **둘 다 호출하면 덮어쓰기/충돌** 가능성이 생깁니다.
- 해결: 기본 템플릿에서는 `authorizeHttpRequests`만 호출하고, `authorizeRequests`는 기본 구현을 비워두거나 명시적으로 “미사용” 주석 처리합니다. 구식이 꼭 필요할 때만 하위 클래스에서 해당 훅을 오버라이드하도록 유도하세요.

3) `openidLogin` 사용(폐지됨)
- 문제: OpenID 1.0/2.0은 폐지되었고, OpenID Connect로 대체되었습니다.
- 해결: 기본 템플릿에서 `openidLogin` 라인은 주석 처리 또는 제거. Javadoc에도 “Deprecated, 기본 호출 안함”을 명시하세요.

4) 호출 순서 표준화 필요
- 문제: 현재 일괄 호출 순서가 섞여 있어, 덮어쓰기/우선순위 의도를 파악하기 어렵습니다.
- 해결: 템플릿에서 **의미 있는 단계 순서**를 고정하세요.
  - 1단계: 체인 적용 범위/요청 매처(`requestMatchers` 또는 `securityMatcher` 계열)
  - 2단계: 인증 메커니즘 등록(`httpBasic`, `formLogin`, `oauth2ResourceServer`, `oauth2Login`, `x509`, `jee` 등)
  - 3단계: 예외 처리 일원화(`exceptionHandling`에서 전역 `authenticationEntryPoint`, `accessDeniedHandler` 설정)
  - 4단계: 권한 규칙(`authorizeHttpRequests` 내부 매처는 좁은 규칙 → 넓은 규칙 순)
  - 5단계: 필터 상대 배치(`addFilterBefore/After`는 기준 필터와의 상대 순서 보장 지점에서)
  - 6단계: 세션/헤더/CSRF/CORS/포트매퍼/리멤버미 등 부가 설정

5) `addFilterBefore/After`와 `authenticationProvider` 배선 훅 누락
- 문제: 많은 팀이 `providers`/`filters` 추가를 자주 바꿉니다. 현재 템플릿은 `Customizer<T>` 대응에 초점이어서 **프로바이더/필터 추가를 표준화하는 훅**이 없습니다.
- 해결: 두 가지 훅을 표준 제공하세요.
  - `protected void authenticationProviders(HttpSecurity http)`
  - `protected void filters(HttpSecurity http)`
  - 템플릿의 마지막 또는 적절한 단계에서 위 두 훅을 호출해 일괄 등록하게 하면, 개발자가 오버라이드 위치를 헷갈리지 않습니다.

6) 반환값 체이닝과 가독성
- 문제: 현재 훅 메서드가 `T`를 반환하는 스타일이라면, 일부 개발자는 “반환받아 추가 체이닝”을 시도할 수 있어 패턴이 흐트러집니다.
- 해결: 훅은 **반드시 `void`** 로 만들고, “설정만 하고 반환하지 않는다(Consumer 패턴)”는 규칙을 문서화하세요. 그러면 “콜백 난독화”가 사라집니다.

7) 템플릿 메서드 접근 제한자
- 현재 `configure(HttpSecurity)`가 `protected final` 인 것은 좋습니다. 순서 고정을 의도하셨다면 유지하세요. 다만 “특정 팀에서 순서를 변경해 실험해야 하는” 요구가 있으면, `protected` 로 두되 내부 단계별 훅을 더 잘게 나누어 “선택적 오버라이드”로 유연성을 제공하세요.

8) 디폴트 구현의 “no-op” + 로깅
- 팀 협업 시 “무슨 훅이 호출되었는지”가 중요합니다. 각 훅의 디폴트 구현에서 `logger.trace("httpBasic(): no-op")` 같은 초경량 로그를 남기면, 설정 문제를 빠르게 추적할 수 있습니다(프로덕션에서는 TRACE 비활성).

9) 문서 주석의 정확성
- 예: `authorizeRequests`의 Javadoc 링크가 `HttpSecurity#authorizedRequests`로 표기되어 있는데, 실제 메서드는 `authorizeRequests`입니다. Javadoc 링크를 실제 시그니처와 일치시키세요.

---

## 권고 템플릿(시그니처 가이드)

반환형
- 모든 오버라이드 훅: `void`

대표 훅 시그니처 예시(인라인 표현)
``` Java
- protected void requestMatchers(HttpSecurity.RequestMatcherConfigurer c)
- protected void httpBasic(HttpBasicConfigurer<HttpSecurity> c)
- protected void formLogin(FormLoginConfigurer<HttpSecurity> c)
- protected void oauth2ResourceServer(OAuth2ResourceServerConfigurer<HttpSecurity> c)
- protected void exceptionHandling(ExceptionHandlingConfigurer<HttpSecurity> c)
- protected voi authorizeHttpRequests(AuthorizeHttpRequestsConfigurer<HttpSecurity>.AuthorizationManagerRequestMatcherRegistry r)`
- protected void sessionManagement(SessionManagementConfigurer<HttpSecurity> c)
- protected void headers(HeadersConfigurer<HttpSecurity> c)
- protected void csrf(CsrfConfigurer<HttpSecurity> c)
- protected void cors(CorsConfigurer<HttpSecurity> c)
- 추가 훅: 
  - protected void authenticationProviders(HttpSecurity http)
  - protected void filters(HttpSecurity http)
``` 
템플릿 메서드 내부 호출 순서(인라인 표현)
``` Java
- http.requestMatchers(this::requestMatchers)
- 인증 메커니즘들:
  - http.httpBasic(this::httpBasic)
  - http.formLogin(this::formLogin)
  - http.oauth2ResourceServer(this::oauth2ResourceServer) 등
- http.exceptionHandling(this::exceptionHandling)
- http.authorizeHttpRequests(this::authorizeHttpRequests)
- this.authenticationProviders(http)
- this.filters(http)
- 세션/헤더/CSRF/CORS 등 나머지
```

이 패턴이면, 모든 호출이 `Customizer<T>`의 `void customize(T)`에 정확히 매칭됩니다.

---

## 회귀 테스트 체크리스트
- 메서드 참조 컴파일 여부: 모든 `http.xxx(this::yyy)` 라인에서 컴파일 OK
- `authorizeHttpRequests`만 사용 시 권한 규칙 정상 적용, `authorizeRequests` 오버라이드 시 중복 호출 방지
- `defaultAuthenticationEntryPointFor`와 매처 우선순위 검증(Authorization 헤더 vs URL)
- `filters(HttpSecurity)`에서 `addFilterBefore/After` 상대 순서 확인
- `authenticationProviders(HttpSecurity)`에서 등록 순서/우선순위 확인
- TRACE 로깅으로 어떤 훅이 실제 호출되는지 확인

---

## 요약

- 현재 구조는 재사용성과 팀 일관성 확보에 매우 적합합니다.
- 컴파일 레벨의 메서드 참조 불일치, 중복 API 호출, 호출 순서 표준화 등만 다듬으면 “한 곳에서 읽히는 보안 설정 템플릿”이 됩니다.
- 반환형을 `void`로 정규화하고, `providers/filters` 전용 훅을 추가하며, 호출 순서를 단계화하면 가장 깔끔합니다.

끝.
