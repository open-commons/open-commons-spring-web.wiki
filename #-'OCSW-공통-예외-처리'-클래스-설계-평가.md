# OCSW 공통 예외 처리 설계 평가

## 📘 1. [DefaultGlobalExceptionHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/method/annotation/DefaultGlobalExceptionHandler.java)

### 📝 1.1 개요

* Spring MVC의 **전역 예외 처리기(Global Exception Handler)** 역할을 수행합니다.
* 예외 처리의 전체 흐름(예외 → HttpStatus 결정 → 응답 바디 생성)을 일관성 있게 관리합니다.
* `ResponseEntityExceptionHandler` 를 상속하여 Spring 기본 처리 흐름을 더욱 확장합니다.

### ⭐ 1.2 주요 특징

* `@ControllerAdvice`, `@Order(LOWEST_PRECEDENCE)` 로 MVC 최종단 예외 처리기로 동작합니다.
* `@ExceptionHandler(Throwable.class)` 를 통해 **모든 예외를 일괄 처리**합니다.
* HttpStatus 결정은 `ExceptionHttpStatusUtils.resolveResponseStatus()` 에 위임합니다.
* 응답 바디 생성은 `TripleFunction<WebRequest, Exception, HttpStatus, FIFOMap>` 타입의 함수로 처리하며, 기본 구현은 `WebUtils.createEntity` 입니다.
* `handleExceptionInternal` 메서드는 body가 null이면 다시 기본 생성 로직을 적용하여 **일관된 응답 구조를 유지**합니다.
* `JsonMappingException` 전용 핸들러 및 `ConstraintViolationException`, `UnsupportedOperationException` fallback 로직 포함.

### 📌 1.3 설계 평가

#### 👍 장점

* **예외 처리 집중화** → 모든 Throwable 처리 누락 방지
* **상태코드 결정과 응답 바디 생성의 분리** → 테스트 및 유지보수 용이
* **커스터마이징 용이** → 생성자 인자로 바디 생성 함수를 주입 가능
* OCSW Web 구조와 높은 호환성

#### 🔧 개선 포인트

* 불필요해진 fallback 로직 제거 고려 가능
* `ExceptionHttpStatusBinder` 의 optional 속성을 더 명확하게 표현 가능
* 계층 기반 매핑에 대한 확장성 고려 가능

---

## ⚙️ 2. [ExceptionHttpStatusUtils](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/utils/ExceptionHttpStatusUtils.java)

### 📝 2.1 개요

예외 클래스의 HttpStatus를 **일관된 규칙**으로 결정하는 핵심 유틸리티입니다.

### 🔍 2.2 동작 규칙 (우선순위)

1. 설정 기반 매핑 → **ExceptionHttpStatusBinder**
2. 예외 클래스의 `@ResponseStatus`
3. 기본 HttpStatus (fallback)

### ⭐ 2.3 특징

* 단일 메서드: `resolveResponseStatus(binder, ex, defaultStatus)` 로 모든 로직을 캡슐화
* `AnnotatedElementUtils.findMergedAnnotation` 사용해 계층적 @ResponseStatus 지원

### 📌 2.4 설계 평가

#### 👍 장점

* 상태코드 결정 구조가 명확하고 확장성 높음
* binder → annotation → default 의 우선순위가 직관적

#### 🔧 개선 포인트

* 상위 예외 클래스 매핑 fallback 옵션이 존재한다면 더욱 활용성 증가 가능

---

## 📦 3. [ExceptionHttpStatusBinder](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/binder/ExceptionHttpStatusBinder.java)

### 📝 3.1 개요

설정 파일(yml/property) 기반으로 **예외 FQCN → HttpStatus** 매핑을 수행하는 구성 요소입니다.

### 📁 3.2 초기화 동작

* 입력된 `Map<String, String>` 기반으로 다음을 검증합니다:

  * 문자열로 받은 예외 클래스 존재 여부 및 Throwable 상속 여부
  * HttpStatus 값 유효성
  * 중복 매핑 존재 시 WARN 로그 출력
* 오류 발생 시:

  * `loggingAndClear(...)` → 오류 로그 출력 + 매핑 삭제 + `valid=false`
  * 마지막에 `valid==false` → `IllegalArgumentException` 발생 (**Fail-Fast**)

### 🔄 3.3 런타임 동작

* `resolveHttpStatus(exClass, defaultStatus)` 호출 시:

  * binder 매핑 → @ResponseStatus → default 순서로 HttpStatus 반환

### 📌 3.4 설계 평가

#### 👍 장점

* 운영환경에서 예외 상태코드를 즉시 변경 가능 (설정 기반)
* 부팅 단계 Fail-Fast → 안정성 강화
* 초기화 이후 read-only → 동시성 안전

#### 🔧 개선 포인트

* raw 타입을 명확한 제네릭 타입으로 변경 고려 가능
* 예외 상속 계층 기반 fallback 매핑 확장 가능

---

## 🧩 4. 전체 구조 종합 평가

세 컴포넌트는 각자 독립적인 책임을 가지면서도 서로 긴밀하게 보완합니다.

| 구성 요소                             | 역할            | 보완 관계                      |
| --------------------------------- | ------------- | -------------------------- |
| **DefaultGlobalExceptionHandler** | 전체 예외 처리 출구   | 상태코드 결정 + 응답 생성 조율         |
| **ExceptionHttpStatusUtils**      | HttpStatus 결정 | Handler가 일관된 상태코드를 사용하게 해줌 |
| **ExceptionHttpStatusBinder**     | 설정 기반 매핑 제공   | Utils가 해석 가능한 외부 구성 제공     |

### ✔ 전체 장점

* 책임 기반 구조로 설계가 명확하고 유지보수 용이
* 새로운 예외 추가 시 binder 또는 @ResponseStatus 만 추가해도 적용됨
* 운영환경에서 설정 기반 상태코드 재정의 가능

---

## 🔐 ProfileOnDeniedException 적용성

* `@ResponseStatus(FORBIDDEN)` 적용 시 즉시 403 반환
* binder 로 override 가능 → 운영/개발 환경별 재정의 용이
* 에러 바디에 `strategy`, `matcher`, `standards`, `activeProfiles` 추가 가능
  → `WebUtils.createEntity(...)` 확장으로 쉽게 적용 가능

---

## 🎯 결론

OCSW 예외 처리 구조는 **확장성·안정성·운영 편의성**을 모두 충족하는 설계입니다.
향후 AOP 기반 제어(`ProfileOnDeniedException`) 같은 신규 기능도 무리 없이 편입 가능합니다.
