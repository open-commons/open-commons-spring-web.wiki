# ExceptionHttpStatusBinderProperties 바인딩 가이드 (Spring Boot 2.7.15)

> 목적: `ExceptionHttpStatusBinderProperties`를 **`@ConfigurationPropertiesScan` 없이 등록하는 방법**과 **스캔 방식으로 등록하는 방법**을 비교 정리. GitHub Wiki에 바로 붙여넣어도 되는 순수 마크다운 문서입니다.

---

## 환경

- JDK 1.8
- Spring Boot 2.7.15
- 구성 대상 프로퍼티 prefix: `open-commons.spring.web.exception-httpstatus-binder`
- 핵심 속성: `properties` (Map<String, String>) — 예) 예외 FQCN → HttpStatus 이름

---

## 속성 예시 (application.yml)

```
open-commons:
  spring:
    web:
      exception-httpstatus-binder:
        properties:
          java.lang.UnsupportedOperationException: INTERNAL_SERVER_ERROR
          javax.validation.ConstraintViolationException: BAD_REQUEST
```

---

## 1) `@ConfigurationPropertiesScan` 없이 등록하는 방법

### 1-1. `@EnableConfigurationProperties`로 명시 등록 (권장)

설명
- 순수 POJO에 `@ConfigurationProperties`만 붙여두고, 별도의 `@Configuration` 클래스에서 `@EnableConfigurationProperties`로 등록합니다.
- 스캔 범위와 무관하게 **명시적이고 안정적**입니다.

구현
```
@ConfigurationProperties("open-commons.spring.web.exception-httpstatus-binder")
public class ExceptionHttpStatusBinderProperties {
    private Map<String,String> properties = Collections.emptyMap();
    // getter/setter
}

@Configuration
@EnableConfigurationProperties(ExceptionHttpStatusBinderProperties.class)
public class ExceptionHttpStatusBinderConfig {
}
```

장점
- 스캔 설정이 필요 없음(실수로 스캔 빠지는 이슈 방지)
- 어떤 패키지에 두든 동작 (단, 클래스 로더가 접근 가능해야 함)

주의
- `@ConfigurationProperties` 클래스에는 `@Component`를 붙이지 않는 것이 보통 더 깔끔합니다(역할 분리).

### 1-2. `@Bean` 메서드에 `@ConfigurationProperties`를 붙여 수동 바인딩

설명
- 빈 팩토리 메서드에 `@ConfigurationProperties`를 붙여 인스턴스에 바인딩합니다.
- 직접 반환 타입을 `ExceptionHttpStatusBinderProperties`나 `Map<String,String>` 등으로 둘 수 있습니다.

구현
```
@Configuration
public class ExceptionHttpStatusBinderConfig {

    @Bean("exceptionHttpStatusProps")
    @ConfigurationProperties("open-commons.spring.web.exception-httpstatus-binder")
    public ExceptionHttpStatusBinderProperties exceptionHttpStatusBinderProperties() {
        return new ExceptionHttpStatusBinderProperties();
    }
}
```

장점
- 가장 단순하며 스캔/등록 논리를 분리하지 않아도 됨

주의
- 동일 타입의 추가 인스턴스가 필요할 때는 빈 이름 충돌에 유의

---

## 2) 스캔 방식으로 등록하는 방법

### 2-1. `@ConfigurationPropertiesScan` 사용

설명
- 애플리케이션 실행 클래스(보통 `@SpringBootApplication`)에 스캔을 명시합니다.
- 지정한 패키지 이하에서 `@ConfigurationProperties`가 붙은 **순수 POJO**를 자동 등록합니다.

구현
```
@SpringBootApplication
@ConfigurationPropertiesScan(basePackages = {
  "com.example.props", 
  "open.commons.spring.web"    // 예시
})
public class Application { }
```

장점
- 여러 `@ConfigurationProperties` POJO를 일괄 스캔/등록하기 편리
- 모듈 분리가 잘 되어 있으면 선언 한 줄로 정리 가능

주의
- 스캔 경로에 해당 클래스가 포함되어야 함 (경로 누락 시 바인딩 실패)
- `@ComponentScan`과 달리, `@ConfigurationProperties`만 붙은 POJO는 스캔 설정 없이는 자동 등록되지 않음

### 2-2. `@Component`/`@Configuration`을 같이 붙이는 우회

설명
- `@ConfigurationProperties` 클래스에 `@Component`(또는 `@Configuration`)을 **함께** 붙이면, 일반 `@ComponentScan`의 대상이 되어 스캔 방식처럼 보입니다.
- 그러나 역할 혼합으로 인해 구성 책임이 모호해질 수 있습니다.

권장
- 가능하면 **`@EnableConfigurationProperties` 또는 `@ConfigurationPropertiesScan`**을 사용하고, POJO에는 `@Component`를 붙이지 않는 것을 권장합니다.

---

## 두 접근의 비교

| 항목 | `@EnableConfigurationProperties` (명시 등록) | `@Bean + @ConfigurationProperties` (수동 바인딩) | `@ConfigurationPropertiesScan` (스캔) |
|---|---|---|---|
| 도입 난이도 | 낮음 | 낮음 | 중간 |
| 설정 누락 위험 | 낮음 | 낮음 | 스캔 경로 누락 시 높음 |
| 선언 위치 제어 | 명확 (구성 클래스로 통일) | 명확 (구성 클래스 내) | 전역 스캔 (범위 관리 필요) |
| 다수 POJO 처리 | 보통 | 보통 | 유리 |
| 역할 분리 | 용이 | 용이 | 용이 |
| 권장도 | 높음 | 보통 | 중간 (구조가 큰 프로젝트면 유리) |

---

## 팁 & 베스트 프랙티스

1) 각 방식과 무관하게 **IDE 메타데이터** 생성을 위해 아래 의존성을 추가하세요.
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-configuration-processor</artifactId>
  <optional>true</optional>
</dependency>
```

2) 바인딩 검증을 원한다면 `@Validated`와 JSR-303 애노테이션을 속성에 적용하세요.

3) “설정이 존재할 때만 빈을 만들고 싶다면”  
   - 플래그 방식: `@ConditionalOnProperty(prefix = "...exception-httpstatus-binder", name="enabled", havingValue="true")`  
   - 맵 존재 검사: Binder로 prefix를 `Map<String,String>`으로 바인딩 시도 후 empty 여부 검사(커스텀 Condition)

4) 같은 빈 이름으로 “외부 설정 우선, 없으면 builtin” 패턴
   - 외부 설정이 존재하면 A 빈 생성 (`@Conditional`)
   - 그렇지 않으면 B 빈 생성 (`@ConditionalOnMissingBean(name="...")`)

---

## 빠른 선택 가이드

- 단일/소수의 POJO만 바인딩: **`@EnableConfigurationProperties`** 또는 **`@Bean + @ConfigurationProperties`**  
- 여러 모듈/패키지에 분산된 많은 POJO: **`@ConfigurationPropertiesScan`**  
- 외부 설정 유무에 따라 빈 분기: **커스텀 Condition + OnMissingBean** 조합

---

## 결론

- **작고 명시적인 구성**이 목표라면 `@EnableConfigurationProperties`가 가장 안전합니다.  
- 프로젝트가 커지고 설정 객체가 많아지면 `@ConfigurationPropertiesScan`으로 전환해도 좋습니다.  
- 빈 생성 분기가 필요하면 `Binder` 기반 Condition을 추가해도 됩니다.