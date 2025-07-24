# ✅ Null-safe 어노테이션 사용 가이드

본 문서는 Spring 기반 서비스 개발 시 `null` 관련 오류를 사전에 방지하고,  
**정적 분석 + 런타임 유효성 검증을 함께 만족시키기 위한 어노테이션 사용 기준**을 정의합니다.

---

## 🎯 목적

- 모든 개발자가 IDE(예: IntelliJ, Eclipse, VS Code)에서 **정적 분석을 통한 null 경고를 확인할 수 있도록 지원**
- 외부 요청 데이터에 대한 **Bean Validation 기반 유효성 검증을 일관되게 수행**
- 다양한 도구 간 충돌 없이 **가장 범용적인 어노테이션 조합을 제안**

---

## ✅ 어노테이션 선택 기준 요약

| 목적 | 사용 어노테이션 | 설명 |
|------|------------------|------|
| 정적 분석 (IDE 경고 유도) | `@Nonnull` (`javax.annotation`) | 모든 IDE 및 SonarLint, SpotBugs 등에서 인식 |
| 런타임 유효성 검사 | `@NotNull` (`jakarta.validation.constraints`) | `@Valid`, `@Validated`와 함께 Bean Validation 수행 |
| Spring 내부 문서화 | `@NonNull` (`org.springframework.lang`) | Spring 내부 메서드용, 외부 도구에서는 인식 제한 |

---

## 🧩 IDE 대응 표

| 어노테이션 | IntelliJ | Eclipse | VS Code + SonarLint | 비고 |
|------------|----------|---------|----------------------|------|
| `@Nonnull` (`javax.annotation`) | ✅ | ✅ | ✅ | 정적 분석 최우선 권장 |
| `@NotNull` (`jakarta.validation`) | ✅ | ✅ | ✅ | Bean Validation 목적 |
| `@NotNull` (`jetbrains.annotations`) | ✅ 전용 최적화 | ⚠ 일부 인식 | ⚠ 제한적 | JetBrains 특화 |
| `@NonNull` (`springframework.lang`) | ⚠ 제한적 | ❌ | ❌ | 문서화용 보조 어노테이션 |

---

## 🧪 사용 예시

### ✅ API DTO

```java
import jakarta.validation.constraints.NotNull;
import javax.annotation.Nonnull;

public class UserRequest {

    @NotNull(message = "사용자 이름은 필수입니다.")
    @Nonnull
    private String username;

    // getter/setter
}
```

- `@NotNull`: 요청값에 대한 런타임 유효성 검사 수행
- `@Nonnull`: 개발 중 null 전달 시 IDE 경고 유도

---

## 🛠 Maven 의존성 예시

```xml
<!-- JSR-305 for @Nonnull -->
<dependency>
  <groupId>com.google.code.findbugs</groupId>
  <artifactId>jsr305</artifactId>
  <version>3.0.2</version>
</dependency>

<!-- Jakarta Bean Validation -->
<dependency>
  <groupId>jakarta.validation</groupId>
  <artifactId>jakarta.validation-api</artifactId>
  <version>3.0.2</version>
</dependency>
```

---

## 🚫 금지/주의 사항

- `@NonNull` (Spring 전용)은 외부 도구(SonarLint, Eclipse 등)에서 인식되지 않으므로 **정적 분석용으로는 사용하지 말 것**
- `@NotNull`만 사용하는 경우 IDE 경고가 발생하지 않음 → `@Nonnull`과 반드시 병행
- `@NotBlank`, `@NotEmpty`는 문자열/컬렉션 전용으로 구분하여 사용해야 함

---

## ✅ 요약

| 항목 | 권장 |
|------|------|
| 정적 분석 기반 null-safe 체크 | `javax.annotation.Nonnull` |
| Bean Validation (입력값 검증) | `jakarta.validation.constraints.NotNull` |
| Spring 내부 선언 힌트 | `org.springframework.lang.NonNull` (보조 용도) |
| 두 기능 모두 만족 | `@NotNull + @Nonnull` 병행 사용 권장 |

---

> 작성 기준: Spring Boot 2.7+, Jakarta Bean Validation 3.x  
> 적용 대상: 사내 전 프로젝트 공통 null-safe 전략