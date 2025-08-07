# 📄 개요

[HandlerInterceptor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java)에서 [HttpServletRequest](https://github.com/jakartaee/servlet/blob/4.0.4/api/src/main/java/javax/servlet/http/HttpServletRequest.java) 정보를 이용하여 URL 기반 Thread 이름을 설정합니다.\
이러한 과정에서 정적자원 및 3rd party 라이브러리 기능을 제공하는 과정에서도 동일하게 작업이 이루어지게 됩니다.
이런 작업은 서비스에 불필요한 부하를 주고 이로 인해 서비스가 제공해야 할 고유의 기능에 악영향을 줄 수 있습니다.\
[HandlerInterceptor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java)구현체에 제외할 URL 패턴을 등록함으로써 이러한 불필요한 작업을 방지하는 것이 목표입니다.

# 🔧 설정
제외시킬 URL은 아래 2가지 방법으로 프로그램에 적용할 수 있습니다.

## ⚙️ "외부 파일" 이용
Spring 기반 프로그램은 application.yml(application.properties 등)을 이용하여 프로그램을 실행하는데 필요한 정보를 설정합니다.

``` yaml
open-commons:
  spring:
    web:
      # {@link HandlerInterceptor}에서 URL 기반으로 {@link Thread} 이름을 설정하는 대상에서 제외하는 URL 패턴
      interceptor-ignore-url-patterns:
        - 
          # FQCN 기반 Java 정규식
          # (package|class|instance):)?)({FQCN}값) 
          target: "open.commons.spring.web.handler.*"
          # URL 경로의 AntPath 패턴 (array) 
          includePathPatterns: 
            - /security/**
          # URL 경로의 AntPath 패턴 (array)
          excludePathPatterns:
            - /index.html
            - /favicon*
```

## ⚙️ "내부 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)" 등록

[InterceptorIgnoreUrlProperties](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/handler/InterceptorIgnoreUrlProperties.java)를 클래스를 이용하여 정보를 설정한 이후에 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)으로 제공합니다.

``` java
@Configuration
public class YourConfiguration{
    @Bean
    InterceptorIgnoreUrlProperties yourInterceptorIgnoreUrlPatterns() {
        InterceptorIgnoreUrlProperties prop = new InterceptorIgnoreUrlProperties();
        prop.setTarget(DefaultGlobalInterceptor.class.getName());
        prop.setExcludePathPatterns(Stream.of("/index.html", "/static/**", "/api-docs/**", "/swagger/**", "/swagger-ui/**").collect(Collectors.toSet()));

        return prop;
    }
}
```

## ⚙️ 데이터 유형
제외시킬 URL 설정 정보는 [InterceptorIgnoreUrlProperties](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/handler/InterceptorIgnoreUrlProperties.java)를 이용해서 처리합니다.

`target`으로 설정되는 값은 `(package|class|intance):({FQCN 표현})` 규칙에 따라서 작성해야 하며, 아래 정규식을 만족해야 합니다.
``` java
"^(?:" +
  "(?i:package):([a-zA-Z_][\\w]*(?:\\.[a-zA-Z_][\\w]*)*)\\.\\*" +
  "|" +
  "(?i:class|instance):([a-zA-Z_][\\w]*(?:\\.[a-zA-Z_][\\w]*)*)\\.([$_a-zA-Z][\\w$]*)" +
  "|" +
  "([a-zA-Z_][\\w]*(?:\\.[a-zA-Z_][\\w]*)*)\\.\\*" +
")$"
```
> [!TIP]
> - FQCN: Full-Qualified Class Name

또한 URL은 모두 `AntPath` 패턴을 만족해야 하며, [InterceptorIgnoreValidator#isValidAntPath(String)](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/handler/InterceptorIgnoreValidator.java#L121)을 통해서 검증됩니다.

 
# 📄 프로그램 내부 처리

## 🔧 병합
1개 또는 그 이상의 설정은 [GlobalServletConfiguration#interceptorIgnoreUrlPatterns()](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/configuration/GlobalServletConfiguration.java#L106) 메소드를 통해서 하나의 설정으로 병합니다. 

``` java
public class GlobalServletConfiguration {
    
    /** {@link HandlerInterceptor}에서 URL 기반으로 {@link Thread} 이름을 설정하는 대상에서 제외하는 URL 패턴 설정 */
    public static final String BEAN_QUALIFIER_INTERCEPTOR_IGNORE_URL_PATTERNS = "open.commons.spring.web.autoconfigure.configuration.GlobalServletConfiguration#INTERCEPTOR_IGNORE_URL_PATTERNS";
    
    ...
    
    @Bean(BEAN_QUALIFIER_INTERCEPTOR_IGNORE_URL_PATTERNS)
    @Primary
    Set<InterceptorIgnoreUrlProperties> interceptorIgnoreUrlPatterns( //
            @NotNull @Nonnull Map<String, InterceptorIgnoreUrlProperties> singleConfigurations //
            , @NotNull @Nonnull Map<String, List<InterceptorIgnoreUrlProperties>> multiConfigurations) {

        List<InterceptorIgnoreUrlProperties> merged = Stream //
                // 하나의 stream으로 병합
                .of(singleConfigurations.values().stream() //
                        , multiConfigurations.values().stream().flatMap(List::stream) //
                ) //
                .flatMap(s -> s).collect(Collectors.toList());

        // 중복 검증
        // key: FQCN 기반의 target 정보, value: 동일한 target 정보인 InterceptorIgnoreUrlProperties 객체들
        MultiValueMap<String, InterceptorIgnoreUrlProperties> mayBeDuplicated = merged.stream() //
                .collect(Collectors.collectingAndThen(Collectors.groupingBy(InterceptorIgnoreUrlProperties::getTarget) //
                        , LinkedMultiValueMap::new));

        mayBeDuplicated.forEach((k, v) -> {
            if (v.size() > 1) {
                logger.debug("{}에 대한 설정이 {}개 존재합니다. 목록은 다음과 같습니다.\n\t{}\n" //
                        , k // FQCN 값
                        , v.size() // 중복 데이터 개수
                        , String.join("\n\t", v.stream().map(Object::toString).collect(Collectors.toList())) // 모든 설정
                );

            }
        });

        Map<String, InterceptorIgnoreUrlProperties> nego = new HashMap<>();
        InterceptorIgnoreUrlProperties o = null;
        for (InterceptorIgnoreUrlProperties p : merged) {
            o = nego.get(p.getTarget());
            if (o != null) {
                o.addExcludePathPatterns(p.getExcludePathPatterns());
                o.addIncludePathPatterns(p.getIncludePathPatterns());
            } else {
                nego.put(p.getTarget(), p);
            }
        }

        return nego.values().stream().collect(Collectors.toSet());
    }
    
    ...
}
```

## 🔧 사용
병합된 데이터는 [CustomWebMvcConfigurer#setInterceptorIgnoreUrlConfigurations()](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/config/CustomWebMvcConfigurer.java) 메소드를 통해서 전달이 되고, [CustomWebMvcConfigurer#addInterceptors(InterceptorRegistry)](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/config/CustomWebMvcConfigurer.java) 내부에서 [InterceptorIgnoreUrlProperties#getTarget()](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/handler/InterceptorIgnoreUrlProperties.java#L155) 값과 매칭되는  [HandlerInterceptor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java)에 적용이 됩니다.

``` java
public class CustomWebMvcConfigurer implements WebMvcConfigurer {
    
    ...
    
    /**
     * @see org.springframework.web.servlet.config.annotation.WebMvcConfigurer#addInterceptors(org.springframework.web.servlet.config.annotation.InterceptorRegistry)
     */
    @Override
    public void addInterceptors(InterceptorRegistry registry) {

        // Bean 중에서 HandlerIntereceptor 를 구현한 객체를 찾아서.
        Collection<HandlerInterceptor> intcptrs = context.getBeansOfType(HandlerInterceptor.class).values();

        intcptrs.stream() //
                .forEach(intcptr -> {
                    InterceptorRegistration intcptrReg = registry.addInterceptor(intcptr);
                    for (InterceptorIgnoreUrlProperties p : this.interceptorIgnoreUrlConfigurations) {
                        if (InterceptorIgnoreValidator.isAvailable(p, intcptr)) {
                            addIncludePatternsToInterceptor(intcptrReg, p.getIncludePathPatterns().stream().collect(Collectors.toList()));
                            addExcludePatternsToInterceptor(intcptrReg, p.getExcludePathPatterns().stream().collect(Collectors.toList()));
                        }
                    }
                    logger.info("Register a Interceptor. {}.", intcptr);
                });

        WebMvcConfigurer.super.addInterceptors(registry);
    }
    
    ...
    
}
```