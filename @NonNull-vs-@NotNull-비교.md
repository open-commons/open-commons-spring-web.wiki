# 🔍 @NonNull vs @NotNull 비교

Spring과 Jakarta Bean Validation에서 사용되는 `@NonNull`, `@NotNull` 어노테이션의 의미와 차이를 정리합니다.

---

## ✅ 요약 비교

| 항목 | `@NonNull` (`org.springframework.lang`) | `@NotNull` (`javax.validation.constraints`) |
|------|------------------------------------------|---------------------------------------------|
| 의미 | null 아님을 명시 (IDE 힌트) | null 아님을 검증 (런타임) |
| 검증 시점 | 컴파일 또는 정적 분석 | 런타임 Bean Validation |
| 용도 | 내부 품질, 문서화 | 외부 입력 검증, API 유효성 |
| 검증 수행 여부 | ❌ 없음 | ✅ 있음 |
| 사용 위치 | 메서드 파라미터, 반환값, 필드 | DTO 필드, 컨트롤러 파라미터 |
| 사용 예 | `@NonNull String userId` | `@NotNull String name` |

---

## ✅ 예시 코드

### 1. `@NonNull` 사용 (Spring) – 개발자 코드 수준의 null-safe 힌트

```java
public void process(@NonNull String input) {
    // null 전달 시 IDE는 경고를 표시하지만, 런타임 오류는 발생하지 않음
}
```
> [!NOTE]
> - 런타임 null 체크 X
> - 문서/IDE 수준 힌트 O
---

### 2. `@NotNull` 사용 (Validation) – 입력값 유효성 검증 (JSR-303 Bean Validation)

```java
public class UserRequest {
    @NotNull(message = "이름은 필수입니다.")
    private String name;
}
```

```java
@PostMapping("/api/user")
public ResponseEntity<Void> create(@RequestBody @Valid UserRequest req) {
    ...
}
```

> [!NOTE]
> - 컨트롤러 진입 전에 런타임에서 null 여부 검증
> - 메시지 커스터마이징 가능

---

## 📌 정리

| 언제 사용할까? | 선택 가이드 |
|----------------|-------------|
| 내부 코드 문서화, null-safe 힌트 | `@NonNull` |
| 외부 입력값 유효성 검증 | `@NotNull` |
| 런타임 null 검사 필요 | `@NotNull` 필수 |

---
> [!IMPORTANT]
> 주의: `@NonNull`은 null을 넘겨도 런타임 오류 없이 실행됩니다.  
> 실제 유효성 검사에는 `@NotNull`을 사용해야 합니다.
