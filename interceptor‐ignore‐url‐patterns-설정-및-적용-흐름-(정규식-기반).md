# interceptor-ignore-url-patterns 설정 및 적용 흐름 (정규식 기반)

## 📌 개요

Spring MVC에서 `HandlerInterceptor` 중 특정 클래스에만  
지정된 URL 예외 패턴(`excludePathPatterns`)을 동적으로 적용하고자 할 때,  
이를 `.yml` 설정과 Java 코드로 분리 구성하여 관리할 수 있습니다.

이 문서는 그 적용 방식과 흐름을 정리합니다.

## ✅ 목적

- `application.yml`에 **FQCN 기반 target 클래스와 제외할 URL 패턴 목록** 정의
- 이를 바탕으로 등록 대상 `HandlerInterceptor` 중 해당 클래스에만  
  `.excludePathPatterns(...)` 적용

## ✅ 설정 예시 (`application.yml`)

```yaml
open-commons:
  spring:
    interceptor-ignore-url-patterns:
      -
        target: "com.yourcompany.interceptor.*"
        patterns:
          - "^/swagger.*"
          - "^/api-docs.*"
      -
        target: "com.yourcompany.interceptor.AdminOnlyInterceptor"
        patterns:
          - "^/admin/health-check$"
```

| 필드 | 설명 |
|------|------|
| `target` | 제외 대상 interceptor 클래스의 FQCN 또는 정규식 (`*` 허용) |
| `patterns` | URL 제외 대상 정규식 (`Pattern.matches(...)` 또는 `AntPathMatcher`도 선택 가능) |

## ✅ 설정 바인딩 클래스

```java
@ConfigurationProperties("open-commons.spring")
public class InterceptorIgnoreUrlProperties {
    private List<IgnoreTarget> interceptorIgnoreUrlPatterns = new ArrayList<>();

    @Data
    public static class IgnoreTarget {
        private String target;
        private List<String> patterns = new ArrayList<>();
    }
}
```

## ✅ 클래스 패턴 매칭 유틸

```java
public class ClassPatternMatcher {
    public static boolean matches(String fqcn, String targetPattern) {
        String regex = targetPattern.replace(".", "\\.")
                                    .replace("*", ".*");
        return Pattern.matches(regex, fqcn);
    }

    public static boolean isValid(String targetPattern) {
        try {
            Pattern.compile(targetPattern.replace(".", "\\.")
                                         .replace("*", ".*"));
            return true;
        } catch (PatternSyntaxException e) {
            return false;
        }
    }
}
```

## ✅ 적용 코드 (`CustomWebMvcConfigurer`)

```java
@Override
public void addInterceptors(InterceptorRegistry registry) {
    Collection<HandlerInterceptor> intcptrs = context.getBeansOfType(HandlerInterceptor.class).values();

    intcptrs.forEach(interceptor -> {
        String fqcn = interceptor.getClass().getName();
        InterceptorRegistration registration = registry.addInterceptor(interceptor);

        for (IgnoreTarget target : properties.getInterceptorIgnoreUrlPatterns()) {
            if (ClassPatternMatcher.matches(fqcn, target.getTarget())) {
                addExcludePatternsToInterceptor(registration, target.getPatterns());
                break;
            }
        }
    });
}
```

## ✅ 시퀀스 다이어그램 (텍스트 기반)

```
+------------------------+       +------------------------+      +-------------------------------+
| application.yml        |       | Spring Boot @Bean       |      | WebMvcConfigurer              |
| interceptor-ignore-url | ====> | InterceptorIgnoreProps  | ===> | addInterceptors(registry)     |
+------------------------+       +------------------------+      +-------------------------------+
                                                                         |
                                                                         v
                                                               Load HandlerInterceptor beans
                                                                         |
                                                                         v
                                                         For each interceptor bean:
                                                              - getClass().getName()
                                                              - check match with .yml pattern
                                                              - if matched → registry.addInterceptor().excludePathPatterns(...)
```

## ✅ 결론

| 항목 | 설명 |
|------|------|
| 대상 구분 방식 | Java 정규식 기반 FQCN (`Pattern.matches(...)`) |
| 적용 시점 | `WebMvcConfigurer.addInterceptors(...)` 내부 |
| URL 매칭 방식 | Java 정규식 (`^/swagger.*`, etc.) 또는 AntPath |
| AspectJ 표현식 사용 여부 | ❌ 불필요 (Interceptor는 JoinPoint 대상 아님) |

## 📝 확장 팁

- `target` 필드에 Bean 이름 기반 매칭도 추가 가능 (`context.getBeansOfType(...)`)
- `patterns` 필드에 AntPath 스타일도 수용하려면 `AntPathMatcher` 유틸 추가 사용
- 추후 특정 Interceptor만 등록하거나 순서를 조절하려면 `.order(...)` 추가 고려

## 📎 관련 클래스 요약

- `InterceptorIgnoreUrlProperties`: 설정 바인딩
- `ClassPatternMatcher`: FQCN 정규식 매칭 유틸
- `CustomWebMvcConfigurer`: 적용 엔트리포인트
- `application.yml`: 선언적 패턴 설정