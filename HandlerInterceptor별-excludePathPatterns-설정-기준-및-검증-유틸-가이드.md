# HandlerInterceptor별 excludePathPatterns 설정 기준 및 검증 유틸 가이드

---

## ✅ 개요

이 문서는 Spring Boot에서 `HandlerInterceptor` 별로 `excludePathPatterns(...)`를 설정할 때  
사용자 정의 설정(`application.yml`) 기반으로 **`target`과 `patterns` 필드의 의미**,  
그리고 **유효성 검증 유틸 구현 방식**을 정리합니다.

---

## ✅ 1. target과 patterns의 기술 기준

| 항목 | 기술 방식 | 예시 | 사용 유틸 |
|------|-----------|------|-----------|
| `target` | FQCN 기반 Java 정규식 | `com.yourcompany.interceptor.*`<br>`.*Global.*` | `Pattern.matches(...)` |
| `patterns` | URL 경로의 AntPath 패턴 | `/swagger-ui/**`<br>`/static/**`<br>`/api-docs/**` | `AntPathMatcher.match(...)` |

---

## ✅ 2. 이유 및 배경

- **`target`은 클래스 이름 (FQCN)** → Java 정규식이 가장 유연하고 정확하게 표현 가능
- **`patterns`는 URL 경로** → Spring MVC는 기본적으로 AntPathMatcher 기반 경로 매칭을 사용

> ✅ 따라서 `target`: 정규식, `patterns`: AntPath 스타일을 사용하는 것이 가장 자연스럽고 일관된 설계입니다.

---

## ✅ 3. 설정 예시 (`application.yml`)

```yaml
open-commons:
  spring:
    interceptor-ignore-url-patterns:
      -
        target: "com.yourcompany.interceptor.*"
        patterns:
          - "/swagger-ui/**"
          - "/api-docs/**"
      -
        target: "com.yourcompany.interceptor.AdminOnlyInterceptor"
        patterns:
          - "/admin/health-check"
```

---

## ✅ 4. 유효성 검증 유틸

```java
public class InterceptorIgnoreValidator {

    // target 정규식 검증
    public static boolean isValidTargetRegex(String target) {
        try {
            Pattern.compile(target.replace(".", "\\.")
                                  .replace("*", ".*"));
            return true;
        } catch (PatternSyntaxException ex) {
            return false;
        }
    }

    // pattern (URL) AntPath 유효성 검증
    public static boolean isValidAntPath(String pattern) {
        return pattern != null && pattern.startsWith("/");
    }

    // target 에 대응하는 실제 빈 존재 여부 확인
    public static void validateTargetAgainstBeans(String target, Collection<HandlerInterceptor> interceptors) {
        boolean matched = interceptors.stream().anyMatch(intcptr ->
            Pattern.matches(target.replace(".", "\\.")
                                  .replace("*", ".*"),
                            intcptr.getClass().getName())
        );

        if (!matched) {
            System.out.println("⚠️ [WARN] No registered interceptor matched for target: " + target);
        }
    }
}
```

---

## ✅ 5. 유효성 검증 시점 권장

| 검증 항목 | 검증 시점 |
|-----------|------------|
| `target` 정규식 문법 | Bean 생성 시점 or 설정 초기화 시점 |
| `patterns` URL 문법 | Interceptor 등록 직전 |
| 실제 클래스 존재 여부 | `addInterceptors(...)`에서 Bean 목록과 비교 |

---

## ✅ 6. 결론 요약

| 항목 | 내용 |
|------|------|
| `target` 표현 | Java 정규식 기반 FQCN |
| `patterns` 표현 | Spring AntPath URL 스타일 |
| 검증 필요 여부 | ✅ 필수 (정책 실패 방지) |
| 적용 위치 | Interceptor 등록 전 동적 필터링 |

---

## ✅ 7. 확장 아이디어

- `patterns-ant` vs `patterns-regex` 분리하여 혼용 지원 가능
- Swagger, actuator, health-check 등에 대해 전역 공통 패턴 구성 가능
- 테스트 도구 CLI 또는 웹뷰 형태로 만들어 관리자 설정 검증 UI 구성 가능

---

## 📎 관련 도구 요약

| 클래스 | 역할 |
|--------|------|
| `InterceptorIgnoreUrlProperties` | YAML 설정 바인딩용 |
| `ClassPatternMatcher` | FQCN 정규식 매칭 유틸 |
| `InterceptorIgnoreValidator` | 유효성 검증 유틸 |
| `CustomWebMvcConfigurer` | Interceptor 등록 적용 위치 |