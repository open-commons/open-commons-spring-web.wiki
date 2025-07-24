# 🧩 VS Code에서 Java 정적 분석 설정법 요약

이 문서는 VS Code 환경에서 Java 프로젝트의 **null 안정성**과 **정적 분석 품질**을 높이기 위한 설정 방법을 정리합니다.  
특히 `@NonNull`, `@Nullable`, `@NotNull` 등 어노테이션 기반 null 검사와 관련 도구 사용 방법을 중심으로 설명합니다.

---

## ✅ 1. 필수 확장 프로그램 (Extension)

| 확장 이름 | 설명 |
|-----------|------|
| **Java Extension Pack** | VS Code 공식 Java 개발 환경 구성 도구 모음 (Language Support 포함) |
| **SonarLint** | 코드 실시간 정적 분석 및 null-safe 검사 (JetBrains/JSR 어노테이션 인식) |
| **Error Lens** (선택) | 경고 및 오류를 에디터 내 시각적으로 강조 |
| **CheckStyle for Java** (선택) | 코드 스타일 기반 정적 분석 도구 |
| **SpotBugs** (선택) | FindBugs 기반 정적 분석기 (null 관련 경고 포함) |

> [!IMPORTANT]
> 👉 핵심은 SonarLint + Java Extension Pack의 조합입니다.

---

## ✅ 2. 정적 분석 대상 어노테이션

| 어노테이션 | 패키지 | 지원 여부 | 비고 |
|------------|--------|-----------|------|
| `@NonNull` | `org.springframework.lang` | ⚠ 제한적 (IDE에 따라 다름) |
| `@Nonnull` | `javax.annotation` | ✅ SonarLint, SpotBugs 공식 지원 |
| `@NotNull` / `@Nullable` | `org.jetbrains.annotations` | ✅ IntelliJ + SonarLint 최적화 |
| `@Nullable` | (위 모든 패키지에 존재) | ✅ IDE 경고 유도 |

> ✅ **정적 분석용 어노테이션은 반드시 분석 도구가 인식할 수 있는 패키지를 선택**해야 효과를 볼 수 있습니다.

---

## ✅ 3. SonarLint 설정 (`settings.json`)

```json
{
  "sonarlint.ls.javaHome": "/your/java/path",
  "sonarlint.analyzerProperties": {
    "sonar.java.source": "17",
    "sonar.java.checks.suppressedBy": "annotations",
    "sonar.java.nullityAnnotations": "javax.annotation.Nonnull,javax.annotation.Nullable,org.jetbrains.annotations.NotNull,org.jetbrains.annotations.Nullable"
  }
}

```
> [!NOTE]
> 💡 위 설정은 SonarLint가 인식할 null-safe 어노테이션을 명시적으로 지정해 줍니다.

> [!CAUTION]
> ⚠ org.springframework.lang.NonNull은 SonarLint 공식 지원 대상은 아님 → 가능한 경우 javax.annotation.Nonnull 병행 사용 권장

---

## ✅ 4. 어노테이션 의존성 예시 (Maven)

```xml
<!-- JetBrains NotNull/Nullable -->
<dependency>
  <groupId>org.jetbrains</groupId>
  <artifactId>annotations</artifactId>
  <version>24.0.1</version>
</dependency>

<!-- javax.annotation (JSR-305) -->
<dependency>
  <groupId>com.google.code.findbugs</groupId>
  <artifactId>jsr305</artifactId>
  <version>3.0.2</version>
</dependency>
```

---

## ✅ 5. 예시 코드

```java
public class UserService {

    public void saveUser(@Nonnull String name) {
        // null 전달 시 SonarLint 또는 SpotBugs가 경고함
    }

    @org.jetbrains.annotations.Nullable
    public String getNickname() {
        return null; // IDE 경고 유도
    }
}
```

---

## 📌 권장 어노테이션 선택 가이드

| IDE 또는 도구 | 권장 어노테이션 패키지 |
|---------------|-------------------------|
| IntelliJ 기반 | `org.jetbrains.annotations` |
| Eclipse 기반 | `javax.annotation` (`@Nonnull`) |
| Spring 환경 | `org.springframework.lang.NonNull` (⚠ 보조용) |
| VS Code + SonarLint | `javax.annotation`, `jetbrains.annotations` ✅ |

---

## ✅ 정리
- VS Code는 기본 Java Extension Pack + SonarLint 조합으로 정적 분석 가능
- 어노테이션은 javax.annotation.Nonnull, org.jetbrains.annotations.NotNull 등 표준 인식 가능한 어노테이션 사용이 유리
- springframework.lang.NonNull은 문서화 및 내부 개발 시 용도로는 유용하지만 VS Code에서는 경고 발생 대상이 아님

---

## 🧩 참고 팁
- `@NonNull`은 **컴파일 시 null-safe를 보장하지 않으며**, IDE 정적 검사에 도움을 줍니다.
- 정적 분석 외에도 **런타임 검증(@NotNull)** 은 `jakarta.validation.constraints` 기반으로 병행 사용하는 것이 이상적입니다.

---

> 목적: VS Code에서 null-safe Java 코딩을 위한 정적 분석 최적화 가이드