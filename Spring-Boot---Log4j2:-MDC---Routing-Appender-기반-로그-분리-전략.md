# Spring Boot + Log4j2: MDC + Routing Appender 기반 로그 분리 전략

## 1. 기능별 로그 파일 분리의 필요성과 장점
### 1.1. 기존 문제점
- 하나의 로그 파일에 모든 로그가 모이면서, 디버깅이나 분석 시 어떤 기능에서 발생한 로그인지 찾기 어려움
- Controller, Service, DAO 계층이 복합적으로 사용되면서 로그 소스 추적이 모호함
- 공통 모듈이나 라이브러리에서 logger를 사용하는 경우, 로그가 기능과 무관한 위치에 기록됨

### 1.2. 해결 목표
- 각 기능(feature) 단위로 로그 파일을 분리하여 기능별 로그 분석 용이성 향상
- 기능 경계가 명확하지 않은 경우에도 Controller 단에서 유연하게 분기
- 기존 Logger 사용 방식(slf4j LoggerFactory 기반)과 호환

### 1.3. 장점
- 하나의 로그 파일에 혼재된 로그로 인한 가독성 저하 문제 해소
- AOP 등을 통해 feature를 동적으로 설정 가능
- 공통 모듈 및 병렬 처리 환경(MDC 전파 포함)에서도 일관된 로그 분기 가능

| 장점 | 설명 |
|------|------|
| **기능 단위 로그 파일 분리** | 사용자/결제/알림 등 기능별로 로그를 별도 파일로 구분 |
| **분석 용이성 향상** | 특정 기능 오류 추적 시 로그 필터링 불필요 |
| **확장성 확보** | 새로운 기능 추가 시 설정 변경 없이도 로그 자동 분리 가능 |
| **비동기 Logger 지원** | AsyncRoot 및 비동기 Appender를 그대로 활용 가능 |

---

## 2. 로그 분기 키(feature) 설정/해제 방법
MDC 또는 ThreadContext 를 이용해서 설정할 수 있습니다.
| 항목 | MDC(org.slf4j.MDC) | ThreadContext(org.apache.logging.log4j.ThreadContext) |
|------|--------------------|---------------------------------------------------------|
| 프레임워크 독립성 | 높음 (SLF4J 기반) | 낮음 (log4j2 종속) |
| 로그 확장성 | 기본적 기능 제공 | Map, Stack 등 다양한 구조 지원 |
| Spring 환경 호환 | 매우 널리 쓰임 | 일부 설정 필요 |
| 추천 | **MDC 사용 권장** (Spring 전반 호환) | 고급 구조 필요 시 병행 고려 |

### 2.1 MDC 사용 권한 (org.slj4j.MDC)
``` java
import org.slf4j.MDC;

MDC.put("feature", "user");
// 로그 출력
MDC.clear();
```

### 2.2 Spring AOP 방석
> 일반적인 방법
```java
@Around("@annotation(FeatureLogging)")
public Object loggingFeature(ProceedingJoinPoint joinPoint) throws Throwable {
  try {
    MDC.put("feature", "user");
    return joinPoint.proceed();
  } finally {
    MDC.remove("feature");
  }
}
```

> 고급 (사용자 정의 Annotation을 적용)

``` java
@Around("@within(org.springframework.web.bind.annotation.RestController)")
public Object injectFeatureToMDC(ProceedingJoinPoint pjp) throws Throwable {
    Class<?> targetClass = pjp.getTarget().getClass();
    Feature feature = targetClass.getAnnotation(Feature.class); // 사용자 정의 어노테이션
    if (feature != null) {
        MDC.put("feature", feature.value());
    }
    try {
        return pjp.proceed();
    } finally {
        MDC.remove("feature");
    }
}
```

### 2.3 `interface` Filter 관련 클래스 이용
> WebFilter 이용
``` java
@WebFilter(urlPatterns = "/*")
public class FeatureContextFilter implements Filter {
  public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException, ServletException {
    try {
      MDC.put("feature", resolveFeatureFrom(req));
      chain.doFilter(req, res);
    } finally {
      MDC.remove("feature");
    }
  }
}
```
> WebRequest 기준
``` java
public class FeatureMdcFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String feature = resolveFeatureFromURI(request.getRequestURI());
        MDC.put("feature", feature);
        try {
            filterChain.doFilter(request, response);
        } finally {
            MDC.remove("feature");
        }
    }
}
```

### 2.4 직접 메소드 내에서 설정
``` java
MDC.put("feature", "user");
logger.info("사용자 기능 시작");
MDC.remove("feature");
```

## 3. Log Context 전파시 주의사항.
|항목|설명|
|---|---|
|기본 쓰레드|같은 쓰레드에서의 요청~응답 간 MDC에서 유지됨|
|ExecutorService | 별도 쓰레드로 분기되면 MDC가 전파되지 않음|
|WebFlux / CompletableFuture | MDC 자동 전파되지 않음. MDCContextExecutor, DecorationExecutorService 등 커스터마이징 필요|

## 🔚 결론

- 기능 단위로 로그를 분리해야 한다면 `RoutingAppender` + `MDC` 조합은 최적
- log4j2 2.17.2 환경에서는 `$${ctx:feature:-default}` 형태로 `Routing` 처리 필요
- 기본 로그 파일 설정을 생략하면 `${ctx:feature}.log` 같은 예상치 못한 로그 파일 생성됨
- `feature` 값을 필터, AOP, 서비스 메소드 등 다양한 위치에서 설정 가능

> [!IMPORTANT]
> - RoutingAppender 내부에서 feature 값이 없는 경우를 위해 반드시 pattern: "$${ctx:feature:-default}"와 Route.key=default를 함께 설정해야 합니다.
> - AsyncLogger 사용 시 includeLocation: true 를 설정하지 않으면 로그에 클래스 정보가 표시되지 않습니다.

---

## 🛠 log4j2.yml 설정 예시
[RollingFileAppender](https://github.com/apache/logging-log4j2/blob/2.x/log4j-core/src/main/java/org/apache/logging/log4j/core/appender/RollingFileAppender.java)에 대한 세부설정은 필요에 따라 변경하기 바랍니다.

아래 설정은 로그를 분리하는 속성 이름을 `feature`로 한 예시입니다.

```yaml
Configuration:
  monitorInterval: 10
  Properties:
    Property:
      - name: logpath
        value: ${sys:user.home}/your-service/logs/your-service
      - name: logfile-name
        value: your-service

  Appenders:
    Console:
      - name: ConsoleByPattern
        target: SYSTEM_OUT
        PatternLayout:
          pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
    Routing:
      name: FeatureRouting
      Routes:
        pattern: "$${ctx:feature:-default}"
        Route:
          - key: "default"
            RollingFile:
              name: "Rolling-default"
              fileName: "${logpath}/${logfile-name}.log"
              filePattern: "${logpath}/${logfile-name}-%d{yyyy-MM-dd}.log.gz"
              PatternLayout:
                pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
              Policies:
                TimeBasedTriggeringPolicy:
                  interval: 1
          - RollingFile:
              name: "Rolling-${ctx:feature}"
              fileName: "${logpath}/${ctx:feature}/${logfile-name}-${ctx:feature}.log"
              filePattern: "${logpath}/${ctx:feature}/${logfile-name}-${ctx:feature}-%d{yyyy-MM-dd}.log.gz"
              PatternLayout:
                pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
              Policies:
                TimeBasedTriggeringPolicy:
                  interval: 1

  Loggers:
    AsyncRoot:
      level: WARN
      includeLocation: true
      AppenderRef:
        - ref: ConsoleByPattern
        - ref: FeatureRouting
    Logger:
      - name: com.yourcompany.yourservice
        level: DEBUG
        includeLocation: true
        additivity: false
        AppenderRef:
          - ref: ConsoleByPattern
          - ref: FeatureRouting
```

---

## 🛠 Maven 의존성 설정 (log4j2 + slf4j)

``` xml
<!-- ************** -->
<!-- begin: logging / log4j2 -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
<dependency>
  <groupId>org.apache.logging.log4j</groupId>
  <artifactId>log4j-api</artifactId>
</dependency>
<dependency>
  <groupId>org.apache.logging.log4j</groupId>
  <artifactId>log4j-core</artifactId>
</dependency>
<dependency>
  <groupId>org.apache.logging.log4j</groupId>
  <artifactId>log4j-slf4j-impl</artifactId>
</dependency>
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>jcl-over-slf4j</artifactId>
</dependency>
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>jul-to-slf4j</artifactId>
</dependency>
<dependency>
  <groupId>com.lmax</groupId>
  <artifactId>disruptor</artifactId>
</dependency>
<!-- end: logging -->
<!-- ************** -->
```
