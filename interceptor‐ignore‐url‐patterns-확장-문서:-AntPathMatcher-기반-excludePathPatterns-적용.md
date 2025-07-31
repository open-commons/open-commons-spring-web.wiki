# interceptor-ignore-url-patterns 확장 문서: AntPathMatcher 기반 excludePathPatterns 적용

---

## 📌 개요

Spring MVC에서 `HandlerInterceptor`를 등록하면서  
**URL 제외 패턴(`excludePathPatterns`)을 동적으로 적용**하려는 상황에서,  
기존 Java 정규식 기반 방식 대신 **Spring 표준 AntPath 스타일**을 적용하도록 확장한 구조를 문서화합니다.

---

## ✅ 목표

- `.yml` 설정에서 사용자 친화적인 AntPath 문법으로 제외 URL 지정
- `WebMvcConfigurer.addInterceptors()`에서 자동 적용
- 필요 시 정규식 패턴(`Pattern.matches`)과 혼용 가능

---

## ✅ YAML 설정 예시

```yaml
open-commons:
  spring:
    interceptor-ignore-url-patterns:
      -
        target: com.yourcompany.interceptor.*"
        patterns:
          - "/swagger-ui/**"
          - "/api-docs/**"
          - "/static/**"
      -
        target: "com.yourcompany.interceptor.AdminOnlyInterceptor"
        patterns:
          - "/admin/health-check"
```

| 필드 | 설명 |
|------|------|
| `target` | 적용 대상 HandlerInterceptor 클래스명 (FQCN, 정규식 가능) |
| `patterns` | 제외할 URL 목록 (AntPath 형식) |

---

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

---

## ✅ AntPathMatcher 기반 유틸

```java
public class PathPatternUtils {

    private static final AntPathMatcher matcher = new AntPathMatcher();

    public static boolean matches(String pattern, String path) {
        return matcher.match(pattern, path);
    }

    public static boolean isValid(String pattern) {
        return pattern != null && pattern.startsWith("/");
    }
}
```

---

## ✅ 적용 로직 (`CustomWebMvcConfigurer` 내부)

```java
protected void addExcludePatternsToInterceptor(InterceptorRegistration registration, List<String> patterns) {
    for (String pattern : patterns) {
        if (PathPatternUtils.isValid(pattern)) {
            registration.excludePathPatterns(pattern);
            logger.info("[ADD] exclude.path={}", pattern);
        } else {
            logger.warn("[SKIP] invalid pattern: {}", pattern);
        }
    }
}
```

---

## ✅ 전체 적용 흐름 요약

```
application.yml
    ↓
InterceptorIgnoreUrlProperties
    ↓
WebMvcConfigurer.addInterceptors
    ↓
  for each HandlerInterceptor:
    - getClass().getName()
    - check match with .yml target (FQCN pattern)
    - if matched:
        - apply excludePathPatterns(...) using Ant-style path
```

---

## ✅ 확장안: 정규식 + AntPath 혼용

```yaml
interceptor-ignore-url-patterns:
  -
    target: "com.yourcompany.interceptor.*"
    patterns-ant:
      - "/swagger-ui/**"
    patterns-regex:
      - "^/api-docs.*"
```

> 이렇게 분리하면 보다 유연한 구성이 가능

---

## ✅ 결론

| 항목 | AntPath 기반 excludePathPatterns |
|------|-------------------------------|
| 설정 난이도 | ✅ 매우 쉬움 (`/swagger/**`) |
| 표준 연동성 | ✅ Spring MVC `excludePathPatterns` 완전 호환 |
| 정규식 혼용 | 가능 (`patterns-regex` 분리) |
| 검증 유틸 | `PathPatternUtils.isValid(...)` 로 기본 검증 처리 가능 |

---

## 📎 관련 클래스 요약

- `InterceptorIgnoreUrlProperties`: 설정 바인딩 클래스
- `ClassPatternMatcher`: FQCN 매칭용 정규식 유틸
- `PathPatternUtils`: URL 패턴 유효성 검증 + AntPathMatcher 사용
- `CustomWebMvcConfigurer`: 실제 excludePathPatterns 적용 지점

---

## ✅ 예시 로그 출력

```
[ADD] exclude.path=/swagger-ui/**
[ADD] exclude.path=/api-docs/**
[SKIP] invalid pattern=: null
```