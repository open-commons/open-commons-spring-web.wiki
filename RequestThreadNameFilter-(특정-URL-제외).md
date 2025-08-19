# 📄 개요

[OncePerRequestFilter](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/filter/OncePerRequestFilter.java)에서 [HttpServletRequest](https://github.com/jakartaee/servlet/blob/4.0.4/api/src/main/java/javax/servlet/http/HttpServletRequest.java) 정보를 이용하여 URL 기반 Thread 이름을 설정합니다.\
이러한 과정에서 정적자원 및 3rd party 라이브러리 기능을 제공하는 과정에서도 동일하게 작업이 이루어지게 됩니다.
이런 작업은 서비스에 불필요한 부하를 주고 이로 인해 서비스가 제공해야 할 고유의 기능에 악영향을 줄 수 있습니다.\
[OncePerRequestFilter](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/filter/OncePerRequestFilter.java)구현체에 제외할 URL 정보를 등록함으로써 이러한 불필요한 작업을 방지하는 것이 목표입니다.

# 📄 `Thread` 이름 설정
`외부요청`을 받은 이후부터 응답을 주기까지 사용되는 `Thread`이름은 [RequestThreadNameFilter#doFilterInternal(...)](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/RequestThreadNameFilter.java#L100)에서 처리를 합니다.

``` java
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {

        String reqUri = new StringBuffer(request.getMethod()) //
                .append(' ') //
                .append(URLDecoder.decode(request.getRequestURI(), "UTF-8")) //
                .append(' ') //
                .append(ProxyHeaderUtil.getClientRealIP(request, this.proxyHeader)) //
                .append(':') //
                .append(ProxyHeaderUtil.getClientRealPort(request, this.proxyHeader)) //
                .toString();

        final String threadName = ThreadUtils.setThreadName(reqUri);
        this.threadLocalContext.set(THREAD_NAME_DEFAULT, threadName);
        this.threadLocalContext.set(THREAD_NAME_INTERCEPTED_URL, reqUri);

        try {
            filterChain.doFilter(request, response);
        } finally {
            String otn = (String) this.threadLocalContext.get(THREAD_NAME_DEFAULT);

            if (otn != null) {
                ThreadUtils.setThreadName(otn);
                this.threadLocalContext.clear();
            }
        }
    }
```

# 📄 URL 제외 설정
제외시킬 URL은 아래 2가지 방법으로 프로그램에 적용할 수 있습니다.

## 🔧 "외부 파일" 이용
Spring 기반 프로그램은 application.yml(application.properties 등)을 이용하여 프로그램을 실행하는데 필요한 정보를 설정합니다.

``` yaml
open-commons:
  spring:
    web:
      once-per-request-should-not-filters:
        -
          # AntPath 패턴, @Nonnull
          pattern: /index.html
          # org.springframework.http.HttpMethod, @Nullable
          httpMethod: GET # default: null
          caseSensitive: false #default: false
        -
          # AntPath 패턴, @Nonnull
          pattern: /favicon*
          # org.springframework.http.HttpMethod, @Nullable
          httpMethod: GET # default: null
          caseSensitive: false #default: false
```

## 🔧 "내부 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)" 등록

[AntPathRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/AntPathRequest.java)를 클래스를 이용하여 정보를 설정한 이후에 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)으로 제공합니다.

``` java
@Configuration
public class YourConfiguration{
    @Bean
    List<AntPathRequest> swaggerOncePerRequestShouldNotFilters() {
        return Stream //
                .of( //
                        new AntPathRequest("/index.html", HttpMethod.GET) //
                        , new AntPathRequest("/static/**", HttpMethod.GET) //
                        , new AntPathRequest("/api-docs/**") //
                        , new AntPathRequest("/swagger/**", HttpMethod.GET)//
                        , new AntPathRequest("/swagger-ui/**", HttpMethod.GET) //
                )//
                .collect(Collectors.toList());
    }
}
```

## 🔧 데이터 유형
제외시킬 URL 설정 정보는 [AntPathRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/AntPathRequest.java)를 이용해서 처리합니다.

`pattern`으로 설정되는 값은 `AntPath` 패턴을 만족해야 하며, [PathUtils#isValidAntPath(String)](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/utils/PathUtils.java#L70)을 통해서 검증됩니다.

 
# 📄 프로그램 내부 처리

## 🔧 병합
1개 또는 그 이상의 설정은 [GlobalServletConfiguration#oncePerRequestShouldNotFilters()](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/configuration/GlobalServletConfiguration.java#L168) 메소드를 통해서 하나의 설정으로 병합니다. 

``` java
public class GlobalServletConfiguration {
    
        /** {@link OncePerRequestFilter}에서 제외시킬 {@link HttpServletRequest} 패턴 */
    public static final String BEAN_QUALIFIER_REQUEST_FILTER_SHOULD_NOT_PATTERNS = "open.commons.spring.web.autoconfigure.configuration.GlobalServletConfiguration#REQUEST_FILTER_SHOULD_NOT_PATTERNS";
    
    ...
    
    @Bean(BEAN_QUALIFIER_REQUEST_FILTER_SHOULD_NOT_PATTERNS)
    @Primary
    List<AntPathRequest> oncePerRequestShouldNotFilters( //
            @NotNull @Nonnull Map<String, AntPathRequest> single//
            , @NotNull @Nonnull Map<String, List<AntPathRequest>> multi) {
        return Stream //
                .of(single.values().stream() //
                        , multi.values().stream().flatMap(List::stream) //
                ) //
                .flatMap(s -> s).collect(Collectors.toList());
    }
    
    ...
}
```

## 🔧 사용
병합된 데이터는 [RequestThreadNameFilter#setIgnoredUrl(List<AntPathRequest>)](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/RequestThreadNameFilter.java) 메소드를 통해서 전달이 되고, [RequestThreadNameFilter#shouldNotFilter(HttpServletRequest)](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/RequestThreadNameFilter.java#L167) 내부에서 [AntPathRequestMatcher.matches(HttpServletRequest)](https://github.com/spring-projects/spring-security/blob/5.7.x/web/src/main/java/org/springframework/security/web/util/matcher/AntPathRequestMatcher.java)의 결과에 따라 처리됩니다.

``` java
public class RequestThreadNameFilter extends OncePerRequestFilter {
    
    ...
    
    @Autowired
    public void setIgnoredUrl(@Qualifier(GlobalServletConfiguration.BEAN_QUALIFIER_REQUEST_FILTER_SHOULD_NOT_PATTERNS) List<AntPathRequest> ignoredUrl) {
        if (ignoredUrl != null) {
            this.ignoredUrl = ignoredUrl;
        }
    }
    
    ...
    
    /**
     * @see org.springframework.web.filter.OncePerRequestFilter#shouldNotFilter(javax.servlet.http.HttpServletRequest)
     */
    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) throws ServletException {
        return this.ignoredUrl.stream().anyMatch(p -> new AntPathRequestMatcher(p.getPattern(), p.getHttpMethodString(), p.isCaseSensitive()).matches(request));
    }
}
```

# 📄 RequestThreadNameFilter 등록
[RequestThreadNameFilter](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/RequestThreadNameFilter.java)는 [OncePerRequestFilter](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/filter/OncePerRequestFilter.java)을 구현한 클래스로써, 일반적인 [Filter](https://github.com/jakartaee/servlet/blob/master/api/src/main/java/jakarta/servlet/Filter.java)처럼 등록을 하게 되면, 
`Spring Security Filter` 뒤에 위치하게 됩니다. 이렇게 되면 `Spring Security Filter` 내부에서 호출되거나 실행되는 메소드의 `java.lang.Thread` 이름을 제어를 할 수 없게 됩니다.

> [!TIP] 
> ✅ 시퀀스 다이어그램: 요청 처리 시 Filter Chain 동작 흐름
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

이런 절차에 따른 처리를 회피하기 위해서 아래와 같이 [FilterRegistrationBean]()을 사용해서 [RequestThreadNameFilter](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/RequestThreadNameFilter.java)를 가장 앞쪽에 위치시킵니다.
``` java
public class GlobalServletConfiguration {
    
    ...
    
    @Bean
    FilterRegistrationBean<RequestThreadNameFilter> threadNamingFilter(RequestThreadNameFilter filter) {
        FilterRegistrationBean<RequestThreadNameFilter> registration = new FilterRegistrationBean<>();
        registration.setFilter(filter);
        registration.setOrder(Ordered.HIGHEST_PRECEDENCE); // 우선순위 최상단
        registration.addUrlPatterns("/*");
        return registration;
    }
    
    ...
    
}
```

## ✅ Spring Boot 기본 Filter Chain 순서

`Spring Boot + Spring Security` 환경에서의 `[Filter](https://github.com/jakartaee/servlet/blob/master/api/src/main/java/jakarta/servlet/Filter.java)` 순서는 대체로 다음과 같습니다.  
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

## ✅ 사용자 정의 Filter 등록 방식 비교

| 등록 방식 | 클래스 | 설명 | Security FilterChain 앞 등록 가능? |
|-----------|--------|------|-----------------------------|
| `@Bean` | `Filter` | 단순 Spring Bean으로 등록, 우선순위 미제어 | ❌ |
| `@Bean` + `FilterRegistrationBean` | `Filter` | 명시적으로 우선순위 지정 및 URL 매핑 설정 | ✅ |
| `@WebFilter` + `@ServletComponentScan` | `Filter` | Java EE 기반, 서블릿 컨테이너 레벨에서 등록 | ✅ |

> [!IMPORTANT]
> [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java) 유형의 클래스를 Security FilterChain보다 앞에 위치시키려면 반드시 `FilterRegistrationBean.setOrder(...)`를 사용해야 함.


