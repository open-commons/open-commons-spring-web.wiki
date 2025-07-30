# Spring MVC Interceptor: addPathPatterns vs excludePathPatterns 동작 방식 정리

---

## ✅ 개요

Spring MVC에서 `InterceptorRegistry.addInterceptor(...)` 사용 시  
`addPathPatterns(...)`와 `excludePathPatterns(...)`의 역할, 처리 순서, 우선순위에 대해 정리합니다.

---

## ✅ 핵심 개념

| 메서드 | 역할 | 의미 |
|--------|------|------|
| `addPathPatterns(...)` | 포함할 URL 경로 지정 | *"이 경로에는 인터셉터를 적용하라."* |
| `excludePathPatterns(...)` | 제외할 URL 경로 지정 | *"이 경로는 인터셉터 적용 대상에서 제외하라."* |

---

## ✅ 처리 순서 및 우선순위

Spring은 다음과 같은 순서로 인터셉터를 적용할지를 판단합니다:

1. `addPathPatterns(...)` 조건에 포함되는지 확인
2. **그 후** `excludePathPatterns(...)` 조건에 포함되는지 확인
3. 최종 적용 여부는 다음과 같이 결정:

```
최종 적용 URL = addPathPatterns 결과 ∩ NOT(excludePathPatterns 결과)
```

즉, **제외 경로가 우선**이며, 포함되었더라도 `excludePathPatterns(...)`에 매칭되면 인터셉터는 적용되지 않습니다.

---

## ✅ 코드 예시

```java
registry.addInterceptor(new MyInterceptor())
        .addPathPatterns("/api/**")
        .excludePathPatterns("/api/public/**");
```

| 요청 경로 | 적용 여부 | 이유 |
|-----------|-----------|------|
| `/api/test` | ✅ 적용됨 | 포함 `/api/**` O, 제외 `/api/public/**` X |
| `/api/public/info` | ❌ 제외됨 | 포함 O, 제외 `/api/public/**`에 해당 |
| `/swagger-ui/index.html` | ❌ 적용 안됨 | 포함 경로 아님 |

---

## ✅ 다이어그램: 처리 순서 시각화

```plaintext
[요청 URL: /api/public/info]
        │
        ▼
[addPathPatterns 검사]
  └─ 패턴: "/api/**" → ✅ 포함
        │
        ▼
[excludePathPatterns 검사]
  └─ 패턴: "/api/public/**" → ✅ 제외
        │
        ▼
[결론]
  └─ 인터셉터 적용 ❌ (제외됨)
```

```plaintext
[요청 URL: /api/user/profile]
        │
        ▼
[addPathPatterns 검사]
  └─ 패턴: "/api/**" → ✅ 포함
        │
        ▼
[excludePathPatterns 검사]
  └─ 패턴: "/api/public/**" → ❌ 미포함
        │
        ▼
[결론]
  └─ 인터셉터 적용 ✅
```

---

## ✅ 포함 vs 제외의 명칭 의미

- `addPathPatterns(...)` → "이 경로에는 **적용해라**" → 화이트리스트 개념
- `excludePathPatterns(...)` → "이 경로에는 **적용하지 마라**" → 블랙리스트 개념

> 둘을 함께 사용하면 "지정한 경로 중에서도 특정 일부는 제외"라는 고급 필터링이 가능

---

## ✅ 참고: Spring 내부 처리 (예시)

```java
// 내부적으로 MappedInterceptor에서 pathMatcher 사용
for (String pattern : this.excludePatterns) {
    if (this.pathMatcher.match(pattern, requestUri)) {
        return false; // 인터셉터 제외
    }
}
```

---

## ✅ 결론 요약

| 항목 | 설명 |
|------|------|
| 포함 조건 | `addPathPatterns(...)`에 해당해야 함 |
| 제외 조건 | `excludePathPatterns(...)`에 해당되면 무조건 제외됨 |
| 우선순위 | ✅ `excludePathPatterns(...)`이 우선 |
| 기본 동작 | `addPathPatterns` 생략 시, **모든 경로가 포함 대상** |

---

## 📎 실무 팁

- Swagger, actuator, 정적 리소스 등은 일반적으로 `excludePathPatterns(...)` 처리
- `addPathPatterns(...)`는 인증이 필요한 API만 제한 적용할 때 사용
- 순서를 잘못 지정하면 예상과 다른 인터셉터 미적용 이슈 발생 가능