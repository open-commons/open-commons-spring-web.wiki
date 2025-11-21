# 'OCSW 공통 예외 처리' 클래스 설계 평가

> OCSW: Open-Commons-Spring-Web

---

# 1. DefaultGlobalExceptionHandler

## 1.1 개요
- Spring MVC의 **전역 예외 처리기(Global Exception Handler)** 역할을 수행한다.
- 예외 → HttpStatus 결정 → 응답 바디 생성의 전체 흐름을 일관성 있게 관리한다.
- `ResponseEntityExceptionHandler` 를 상속하여 Spring 기본 처리 흐름을 확장한다.

## 1.2 특징
- `@ControllerAdvice`, `@Order(LOWEST_PRECEDENCE)` 로 등록되어 MVC 최종단 예외 처리기 역할 수행.
- `@ExceptionHandler(Throwable.class)` 를 통해 모든 예외를 일괄 처리.
- HttpStatus 결정은 `ExceptionHttpStatusUtils.resolveResponseStatus()` 에 위임.
- 응답 바디는 `TripleFunction<WebRequest, Exception, HttpStatus, FIFOMap>` 타입의 함수로 생성.
  - 기본 구현은 `WebUtils.createEntity`
  - 생성자 인자로 다른 함수 전달 가능 → 응답 바디 커스터마이징 가능
- `handleExceptionInternal` override:
  - body가 null이면 다시 `FN_CREATE_ENTITY` 로 채운 뒤 `super` 호출 → 항상 일관된 응답 구조 유지
- `JsonMappingException` 전용 핸들러 별도 존재
- `ConstraintViolationException`, `UnsupportedOperationException` 에 대한 fallback 로직 포함 (과거 호환 목적)

## 1.3 설계 평가

### 장점
- **예외 처리 집중화**: 모든 Throwable을 한 곳에서 처리하여 누락 방지
- **상태코드 결정과 바디 생성 분리**: 유연하며 테스트 가능
- **커스터마이징 용이**: 바디 생성 함수를 주입받도록 설계됨
- **OCSW 공통 Web 구조와 자연스럽게 통합**

### 개선 포인트
- `ConstraintViolationException`, `UnsupportedOperationException` fallback 로직은 실제 운영 필요성 검토 가능
- `ExceptionHttpStatusBinder` 필드 nullable 성을 더 명확히 표현 가능
- 계층 기반 매핑이 필요한 경우 `binder` 측 확장 고려 가능

---

# 2. ExceptionHttpStatusUtils

## 2.1 개요
예외 클래스의 HttpStatus 결정을 **일관된 규칙**으로 수행하는 유틸리티.

## 2.2 동작 규칙(우선순위)
1. **ExceptionHttpStatusBinder(설정 기반 매핑)**  
2. **예외 클래스에 선언된 @ResponseStatus**  
3. **defaultStatus** (fallback)

## 2.3 특징
- `resolveResponseStatus(binder, ex, defaultStatus)` 한 메서드로 로직을 완전히 캡슐화.
- `AnnotatedElementUtils.findMergedAnnotation` 사용하여 계층적 @ResponseStatus 지원.

## 2.4 설계 평가

### 장점
- HttpStatus 결정 로직의 **단일 진입점** 역할.
- binder → annotation → default 우선순위가 명확.
- binder가 없거나 설정되지 않았을 때의 fallback도 자연스럽게 동작.

### 개선 포인트
- 상위 예외 타입까지 fallback 매핑을 확장하는 옵션이 존재하면 더 강력해짐.

---

# 3. ExceptionHttpStatusBinder

## 3.1 개요
설정 파일(yml/property) 기반으로 **예외 FQCN → HttpStatus** 매핑을 제공하는 구성 요소.

## 3.2 주요 동작
- 입력된 `Map<String, String>` 을 기반으로 @PostConstruct 단계에서 다음을 검증:
  - 문자열로 받은 예외 클래스가 실제 Throwable 서브타입인지
  - HttpStatus 값이 유효한지 (`HttpStatus.valueOf`)
  - 기존 매핑 중복 시 WARN 로그 출력
- 모든 검증 완료 후 `mappings` 초기화
- 오류 발생 시:
  - `loggingAndClear(...)` → 에러 로그 + `mappings.clear()` + `valid=false`
  - 마지막에 `valid==false` 면 `IllegalArgumentException`  발생 → **Fail-Fast**

## 3.3 런타임 동작
- `resolveHttpStatus(exClass, defaultStatus)` 호출 시:
  - binder 매핑 → @ResponseStatus → default 순서로 HttpStatus 반환

## 3.4 설계 평가

### 장점
- 운영 중에 예외 상태코드를 설정 파일로 관리 가능
- 잘못된 설정은 부팅 시 Fail-Fast → 안정성 강화
- 초기화 후 read-only → 동시성 안전
- OCSW 구조의 예외 응답 체인과 잘 통합됨

### 개선 포인트
- properties 필드의 raw 타입을 `Map<String, String>` 으로 변경 가능
- 상속 기반 예외 매핑(부모 예외를 통한 fallback)이 필요하면 확장 가능
- 예외 클래스 상속 계층을 활용한 fallback 매핑이 필요하다면 확장 기능 추가 가능
- `ExceptionUtils.newException(...)` 의존 → JDK 기본 예외 생성 옵션 고려 가능

---

# 4. 전체 구조 종합 평가

세 클래스는 서로 단독 역할을 가짐과 동시에 완벽하게 서로 보완함.

| 구성 요소 | 역할 | 보완 관계 |
|----------|------|-----------|
| **DefaultGlobalExceptionHandler** | 전체 예외 처리 출구 | 상태 결정 + 응답 바디 생성 조정 |
| **ExceptionHttpStatusUtils** | HttpStatus 결정 로직 | Handler가 상태코드를 일관되게 가져갈 수 있도록 지원 |
| **ExceptionHttpStatusBinder** | 설정 파일 기반 HttpStatus 매핑 | Utils가 해석할 수 있는 외부 구성 제공 |

## 전체적 장점
- 예외 처리 체인의 책임이 명확히 분리되어 응집도가 높음
- 확장성:
  - 새로운 예외 추가 시 @ResponseStatus 또는 binder 설정만 추가하면 즉시 시스템에 반영
- 운영 친화적:
  - 운영 환경에서 상태코드를 재정의할 수 있는 구조

## ProfileOnDeniedException 과의 궁합
- `@ResponseStatus(FORBIDDEN)` 를 적용하면 즉시 403 반환  
- binder 에 등록하면 운영 환경에서 다른 상태코드로 overriding 가능  
  → 기존 시스템 흐름과 완벽히 호환됨
- 확장 가능성:
  - 운영/개발 환경별 다른 상태코드 매핑 가능
  - 에러 바디에 추가 필드(`strategy`, `matcher`, `standards`, `activeProfiles`) 포함 가능  
    → `WebUtils.createEntity(...)` 확장으로 처리

---

# 5. 결론

'OCSW 예외 처리' 구조는 **책임 분리·확장성·운영 편의성**의 3박자를 충족하는 안정적 구조로 설계되어 있으며,  
향후 AOP 기반 컨트롤 제어(`ProfileOnDeniedException`) 같은 신규 기능도 자연스럽게 편입되는 구조임을 확인할 수 있다.
