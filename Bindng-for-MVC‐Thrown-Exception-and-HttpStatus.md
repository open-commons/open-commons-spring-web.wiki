# 📦 'MVC-Thrown Global Exception' Handling Architecture

`open-commons-spring-web` 공통 라이브러리의 전역 예외 처리 구조를 설명합니다.

---

## 🧱 Architecture Overview

```
Throwable
│
├─▶ @ResponseStatus (Optional)
│
├─▶ ExceptionHttpStatusBinder (yml 동적 매핑)
│
├─▶ ExceptionMetadataResolver (우선순위 결합)
│
└─▶ DefaultGlobalExceptionHandler (extends ResponseEntityExceptionHandler)
```

---

## 🧩 구성 요소

### 1. `@ResponseStatus`

- 예외 클래스에 선언적으로 HTTP 상태코드를 설정
- 커스텀 예외에 주로 사용

```java
@ResponseStatus(HttpStatus.BAD_REQUEST)
public class InvalidInputException extends RuntimeException {}
```

---

### 2. `exception-httpstatus-binder` (open-commons.yml)

```yaml
open-commons:
  spring:
    web:
      exception-httpstatus-binder:
        properties:
          java.lang.IllegalArgumentException: BAD_REQUEST
          java.lang.NullPointerException: INTERNAL_SERVER_ERROR
          com.example.auth.UnauthorizedException: UNAUTHORIZED
```

---

### 3. `ExceptionMetadataResolver`

- 우선순위 기반으로 HttpStatus, logLevel, messageCode 결정
    1. exception-httpstatus-binder
    2. @ResponseStatus
    3. fallback: INTERNAL_SERVER_ERROR

---

### 4. `DefaultGlobalExceptionHandler`

- Spring MVC 기본 예외 + 커스텀 예외 대응
- 응답 일관성을 위해 `createEntity()` 사용
- 4xx, 5xx 예외 분리 핸들링

---

# 📑 응답 포맷 명세 (Response Format Specification)

## ✅ 공통 응답 구조 (`FIFOMap<String, Object>` 기반)

| 필드 | 타입 | 설명 |
|------|------|------|
| `timestamp` | `long` | 예외 발생 시점 (UNIX ms) |
| `status` | `string` | HTTP 상태 코드 및 설명 |
| `uri` | `string` | 요청 URI |
| `session` | `string` | 세션 ID |
| `headers` | `Map<String, Object>` | 요청 헤더 |
| `parameters` | `Map<String, String[]>` | 요청 파라미터 |
| `exception.type` | `string` | 예외 클래스 |
| `exception.cause` | `string` | 예외 메시지 |

## 📌 예시

```json
{
  "timestamp": 1716887000000,
  "status": "404/Not Found",
  "uri": "/api/users/99",
  "session": "A12BC34D",
  "headers": {
    "accept": "application/json",
    "authorization": "Bearer ***"
  },
  "parameters": {
    "userId": ["99"]
  },
  "exception": {
    "type": "com.example.exception.UserNotFoundException",
    "cause": "해당 사용자를 찾을 수 없습니다."
  }
}
```

---

# 🌐 메시지 국제화 구조 (i18n)

## ✅ 메시지 파일 구조

다국어 메시지는 Spring Boot의 `MessageSource`를 사용하여 처리합니다.

```
src/main/resources/
├── messages.properties
├── messages_ko.properties
└── messages_en.properties
```

## ✅ 메시지 키 예시

```properties
# messages.properties
error.user.notfound=사용자를 찾을 수 없습니다.
error.validation.invalid.email=유효하지 않은 이메일 형식입니다.
error.server.internal=내부 시스템 오류가 발생했습니다.
```

## ✅ 예외 클래스에 메시지 코드 매핑 예시

```java
@ResponseStatus(code = HttpStatus.NOT_FOUND, reason = "error.user.notfound")
public class UserNotFoundException extends RuntimeException {}
```

또는 open-commons.yml:
```yaml
# 
open-commons:
  spring:
    web:
      exception-httpstatus-binder:
        properties:
          com.example.exception.UserNotFoundException: NOT_FOUND
          com.example.exception.IllegalAccessException: UNAUTHORIZED
```

## ✅ 메시지 출력 예

```java
String localizedMessage = messageSource.getMessage(
    messageCode, null, messageCode, request.getLocale()
);
```

## ✅ 처리하는 클래스. ([DefaultGlobalExceptionHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/method/annotation/DefaultGlobalExceptionHandler.java))

[DefaultGlobalExceptionHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/method/annotation/DefaultGlobalExceptionHandler.java)는 [@ControllerAdvice](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/ControllerAdvice.java)가 적용되어 전역 처리를 담당합니다.\
단, [@Order](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/annotation/Order.java)([Ordered.LOWEST_PRECEDENCE](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/Ordered.java#L55))과 같이 우선순위를 최하위로 설정함으로써 사용자수준에서의 전역처리를 우선적으로 처리할 수 있도록 지원합니다.

``` java
@ControllerAdvice
@Order(Ordered.LOWEST_PRECEDENCE)
public class DefaultGlobalExceptionHandler extends ResponseEntityExceptionHandler {

    public static final String BEAN_QUALIFIER = "open.commons.spring.web.servlet.method.annotation.DefaultGlobalExceptionHandler";

    public static final TripleFunction<WebRequest, Exception, HttpStatus, FIFOMap<String, Object>> FN_CREATE_ENTITY_DEFAULT = WebUtils::createEntity;

    /** {@link RequestBody} 정보 생성 함수 */
    private final TripleFunction<WebRequest, Exception, HttpStatus, FIFOMap<String, Object>> FN_CREATE_ENTITY;

    /** {@link Throwable}과 {@link HttpStatus} 매핑 정보 */
    private ExceptionHttpStatusBinder exceptionHttpStatusBinder;

    {이하 중략}
}
```





---

# 🛠 향후 고려 사항

| 항목 | 설명 |
|------|------|
| `logLevel` 확장 | 예외별 로그 레벨 선언 또는 설정 가능 |
| `messageCode` 통합 | 예외 응답에 i18n 키 포함 |
| `ExceptionMetadataFactory` | 다양한 source 기반 메타데이터 생성 |
| `ErrorCodeEnum` | REST API 표준화에 유리한 에러코드 체계 도입 |

---

## 🔢 적용하기
서비스 실행 클래스에 [EnableOpenCommonsSpringWeb ](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/EnableOpenCommonsSpringWeb.java) 어노테이션을 아래와 같이 설정합니다.
``` java
@ComponentScan(...)
@ServletComponentScan
@SpringBootApplication(...)
@EnableWebSecurity
@EnableOpenCommonsSpringWeb 
public class ApplicationMain {

    public ApplicationMain() {
    }

    public static void main(String[] args) {
        ...
        SpringApplication app = new SpringApplication(ApplicationMain.class);
        ...
        app.run(args);
        ...
    }
}
```
