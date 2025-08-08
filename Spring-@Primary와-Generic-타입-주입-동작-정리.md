# Spring @Primary와 Generic 타입 주입 동작 정리

## 1. @Primary의 기본 개념
- **역할**: 동일 타입의 Bean이 여러 개 있을 때, 주입 우선순위를 지정하는 메타데이터.
- **작동 시점**: 주입 대상 타입에 맞춰 후보군을 필터링한 후, **후보군 내부에서 동점자 해소**에 사용됨.

---

## 2. 후보군 형성과 @Primary 적용 과정
1. **후보군 형성**
   - Spring은 주입 지점의 타입(`ResolvableType`)과 호환되는 Bean만 후보로 선정.
   - `ResolvableType`은 **제네릭 타입 정보 포함**.
2. **우선순위 결정**
   - 후보군 안에서 하나만 `@Primary` → 그 Bean이 선택됨.
   - 후보군 안에서 둘 이상 `@Primary` → `NoUniqueBeanDefinitionException` 발생.
   - 후보군 안에서 `@Primary`가 없고 Bean이 2개 이상 → `NoUniqueBeanDefinitionException` 발생.

---

## 3. 제네릭 타입과 후보군 필터링
- 제네릭 타입이 **주입 지점 타입과 동일**해야 후보군에 포함됨.
- 제네릭 타입이 다르면 **후보군에서 제외**됨.

예시:
```java
@Bean @Primary
List<AntPathRequest> antPathListBean() { ... }

@Bean
List<InterceptorIgnoreUrlProperties> ignoreUrlListBean() { ... }

// 1) 제네릭 타입까지 명시한 경우
@Autowired
private List<AntPathRequest> filters; 
// → 후보군: antPathListBean 만 포함
// → @Primary 여부와 무관하게 antPathListBean 주입

// 2) Raw 타입으로 주입한 경우
@Autowired
private List rawList;
// → 후보군: antPathListBean, ignoreUrlListBean 모두 포함
// → antPathListBean에만 @Primary 있으면 그쪽이 주입
// → 둘 다 @Primary면 NoUniqueBeanDefinitionException 발생
```

---

## 4. @Primary 적용 범위 오해 정리
- **잘못된 이해**: "@Primary는 Raw 타입만 본다"  
- **정확한 이해**: "@Primary는 **제네릭까지 고려해 형성된 후보군 내부**에서만 동작한다."

---

## 5. @Bean 선언 시 주의사항
1. `@Bean` 애노테이션은 **중복 선언 불가**  
   ```java
   // ❌ 컴파일 에러: @Bean 중복 선언
   @Bean("beanName")
   @Bean
   @Primary
   List<AntPathRequest> myBean() { ... }
   ```

2. Bean 이름 충돌 방지
   - `@Bean("name")`의 값이 다른 메서드의 Bean 이름과 동일하면 `BeanDefinitionOverrideException` 발생.

3. Raw 타입 주입 지양
   - 제네릭 타입을 명시적으로 사용하여 불필요한 후보군 충돌 방지.

---

## 6. 정리 표

| 주입 지점 타입                          | 후보군 필터링 기준                 | @Primary 적용 |
|----------------------------------------|-------------------------------------|---------------|
| `List<AntPathRequest>`                 | 제네릭까지 동일한 Bean만 포함       | 후보군 내부에서만 적용 |
| `List<InterceptorIgnoreUrlProperties>` | 제네릭까지 동일한 Bean만 포함       | 후보군 내부에서만 적용 |
| `List` (Raw)                            | 모든 `List<...>` Bean 포함          | 후보군 내부에서만 적용 |

---

## 7. 실무 권장사항
- Bean 주입 시 제네릭 타입을 명시하여 타입 안전성과 충돌 방지.
- `@Primary`는 동일 타입의 Bean이 반드시 필요한 경우에만 사용.
- Bean 이름은 명확하게 구분하여 충돌을 피하고, 필요 시 `@Qualifier`로 주입 대상을 지정.
