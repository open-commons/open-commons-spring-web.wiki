# 🚀 ProfilesOn 사용법 가이드

`open.commons.spring.web.context.annotation.ProfilesOn` 애노테이션은  
Spring Boot의 활성 프로파일(`Environment#getActiveProfiles()`) 정보를 기반으로  
**특정 API 메소드의 실행 여부를 동적으로 제어**하기 위한 기능입니다.  

이 문서는 다음 구현을 기준으로 작성되었습니다:

- 🧩 `open.commons.spring.web.aspect.ProfilesOnAspect`
- 🏷️ `open.commons.spring.web.context.annotation.ProfilesOn`
- ⚙️ Spring Boot 2.7.x

---

# 📘 1. 기본 개념

## 📌 1.1 `ProfilesOn` 어노테이션

`ProfilesOn` 은 아래 3가지 속성으로 구성됩니다:

| 속성명 | 타입 | 설명 |
|--------|-------|--------|
| `standards` | `String[]` | 비교 기준이 되는 프로파일 목록 |
| `rule` | `DecisionRule` | 현재 프로파일과 `standards` 비교 규칙 (`ALL`, `EQ`, `BEGIN`, `END`, `REGEX`) |
| `strategy` | `Strategy` | 비교 결과에 따른 실행 정책 (`ALLOW`, `DENY`, `NONE`) |

---

## ⚙️ 1.2 `ProfilesOnAspect` 동작 요약

`ProfilesOnAspect` 는 다음 단계로 작동합니다:

1. **프로파일 로딩**  
   - `Environment#getActiveProfiles()` 로 현재 프로파일 조회  
   - 값이 없으면 `getDefaultProfiles()` 사용  

2. **HTTP 요청 도착 → AOP 적용**  
   - 메소드에 선언된 `ProfilesOn` 어노테이션 검색  
   - `strategy` 가 `NONE` → **메소드 무조건 실행**  
   - 그 외(`ALLOW`, `DENY`) →  
     - 현재 프로파일 vs `standards` 비교 (`rule` 적용)  
     - `decideExecution()` 으로 최종 실행 여부 결정  
     - 실행 불가 → ❌ `ProfileOnDeniedException` 발생  

---

# 🧮 2. `DecisionRule` 비교 규칙

ProfilesOnAspect 의 비교 규칙은 다음과 같습니다:

| 규칙 | 설명 | 예시 |
|------|--------|-------|
| `ALL` | 항상 `true` | 어떤 프로파일이어도 조건 만족 |
| `EQ` | 현재 프로파일 중 하나라도 `standards` 와 일치하면 `true` | profiles=`["release"]`, standards=`["release","dev"]` → `true` |
| `BEGIN` | 프로파일이 기준 문자열로 시작하면 `true` | profiles=`["prod-api"]`, standards=`["prod"]` → `true` |
| `END` | 프로파일이 기준 문자열로 끝나면 `true` | profiles=`["service-blue"]`, standards=`["blue"]` → `true` |
| `REGEX` | 프로파일이 정규식에 매칭되면 `true` | profiles=`["opgw01"]`, standards=`["opgw.*"]` → `true` |

---

# 🧭 3. `Strategy` 실행 규칙

`matched = decideByRule(...)` 결과에 따라 다음과 같이 판단합니다:

| Strategy | matched = true | matched = false |
|----------|----------------|-----------------|
| **ALLOW** | ✔ 실행 | ❌ 거부 |
| **DENY**  | ❌ 거부 | ✔ 실행 |
| **NONE**  | ↪ 항상 실행 | ↪ 항상 실행 |

---

# 📝 4. 예시 코드 및 동작 시나리오

## 🔍 4.1 예시 코드

```Java
@Operation(summary = "데이터 검증")
@GetMapping(path = "/validate", produces = MediaType.APPLICATION_JSON_VALUE)
@ProfilesOn(standards = { "release", "default" }, rule = DecisionRule.EQ, strategy = Strategy.DENY)
public ResponseEntity<Result<Integer>> validate(HttpServletRequest request, HttpServletResponse response) {
    this.myservice.validateCurrentStatus();
    return ResponseEntity.ok(Result.success(1));
}
```

👉 설정 의미  
- `standards = ["release", "default"]`  
- `rule = EQ`  
- `strategy = DENY`  

즉,

> **운영 계열 프로파일에서는 실행을 막고, 그 외에서는 실행을 허용한다.**

---

## 🎯 4.2 프로파일 값에 따른 실행 결과

기준 설정:

- `standards = { "release", "default" }`
- `rule = EQ`
- `strategy = DENY`

즉, matched = true → 실행 차단  
matched = false → 실행 허용

아래 표는 각 profiles 값에 대한 실제 동작을 나타냅니다.

| 활성 프로파일 (profiles) | rule(EQ) 비교 결과 | Strategy(DENY) | 최종 실행 여부 |
|---------------------------|--------------------|----------------|----------------|
| `["release"]` | `matched = true` | 차단 | ❌ 실행 거부 |
| `["default"]` | `matched = true` | 차단 | ❌ 실행 거부 |
| `["release","dev"]` | `matched = true` | 차단 | ❌ 실행 거부 |
| `["dev"]` | `matched = false` | 허용 | ✔ 실행 |
| `["local","dev"]` | `matched = false` | 허용 | ✔ 실행 |


---

# 🛠️ 4.3 `Strategy.ALLOW` 예시

```Java
@ProfilesOn(standards = { "dev", "local" },
            rule = DecisionRule.EQ,
            strategy = Strategy.ALLOW)
```

이 경우:

- `dev`, `local` 에서는 실행 ✔
- 운영 계열에서는 실행 ❌

---

# 🎯 5. 적용 대상

`ProfilesOnAspect` 포인트컷은 다음을 대상으로 합니다:

- 🧭 `@RestController`, `@Controller` 내부 메소드  
- 🔗 모든 요청 매핑 메소드 (`@GetMapping`, `@PostMapping` 등)  
- 🏷️ `@ProfilesOn` 이 선언된 메소드  

즉, **HTTP API 실행 제어를 위한 목적**으로 설계되었습니다.

---

# 🧩 6. 권장 사용 패턴

### 🚫 운영 차단 API

```Java
@ProfilesOn(standards = { "release" }, rule = DecisionRule.EQ, strategy = Strategy.DENY)
```

### 🔐 특정 배포그룹 허용

```Java
@ProfilesOn(standards = { "opgw", "internal" }, rule = DecisionRule.BEGIN, strategy = Strategy.ALLOW)
```

### 💤 적용 보류

- `strategy = NONE`  
- 또는 애노테이션 제거  

---

# ⚠️ 7. 예외 처리 흐름

실행 차단 시:

- `ProfileOnDeniedException` 발생  
- OCSW 공통 예외 처리기(`DefaultGlobalExceptionHandler`)가 처리  
- 표준 JSON 오류 응답 반환  

즉, **일관된 방식으로 프로파일 기반 접근 제어를 표현할 수 있다.**

---

# 🏁 8. 요약

- `ProfilesOn` 은 Spring Profile 기반 API 실행 제어 기능  
- `rule` 은 비교 방식, `strategy` 는 실행 여부 결정  
- 운영/개발 환경별 실행 정책을 쉽게 구성 가능  
- 공통 예외 처리 흐름과 자연스럽게 연동됨  

---
