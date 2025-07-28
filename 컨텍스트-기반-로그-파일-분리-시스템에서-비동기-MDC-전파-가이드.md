# 컨텍스트 기반 로그 파일 분리 시스템에서 비동기 MDC 전파 가이드

본 문서는 기능 단위로 로그 파일을 분리하는 log4j2 시스템에서, 비동기 처리 흐름 중 MDC(ThreadLocal 기반)가 손실되는 문제를 방지하고, 로그 분리를 정확히 유지하기 위한 가이드입니다.

---

## 📘 1. 개요

- 기능별 로그 파일 분리는 MDC(`feature` 값) 기반 `RoutingAppender`에 의해 구현됨.
- 하지만 MDC는 **ThreadLocal**에 저장되므로, 비동기 실행 시 해당 값이 손실될 수 있음.
- 이를 해결하기 위해 **MDC Context 전파 메커니즘**이 필요함.

---

## 📘 2. 문제가 발생하는 케이스

### 2.1 ExecutorService

```java
ExecutorService executor = Executors.newFixedThreadPool(5);
executor.submit(() -> {
    // MDC 값이 없음 → 로그 분기 실패
    log.info("비동기 작업 중");
});
```

### 2.2 @Async (Spring)

```java
@Async
public void runAsync() {
    // MDC 값이 없음 → 로그 분기 실패
    log.info("비동기 작업 중");
}
```

### 2.3 parallelStream

```java
list.parallelStream().forEach(item -> {
    // MDC 값이 없음 → 로그 분기 실패
    log.info("스트림 처리 중: {}", item);
});
```

---

## 📘 3. 해결 전략

### 3.1 MDC Context 복사 → 비동기 코드에 전파

#### ✅ ExecutorService 예시

```java
Map<String, String> contextMap = MDC.getCopyOfContextMap();

executor.submit(() -> {
    if (contextMap != null) {
        MDC.setContextMap(contextMap);
    }

    log.info("비동기 작업 수행 중");

    MDC.clear();
});
```

#### ✅ parallelStream 예시

```java
Map<String, String> contextMap = MDC.getCopyOfContextMap();

list.parallelStream().forEach(item -> {
    if (contextMap != null) {
        MDC.setContextMap(contextMap);
    }

    log.info("병렬 처리 중: {}", item);

    MDC.clear();
});
```

---

## 📘 4. Spring @Async 사용 시 TaskDecorator 활용

```java
@Configuration
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setTaskDecorator(new MdcTaskDecorator());
        executor.initialize();
        return executor;
    }

    public static class MdcTaskDecorator implements TaskDecorator {
        @Override
        public Runnable decorate(Runnable runnable) {
            Map<String, String> contextMap = MDC.getCopyOfContextMap();
            return () -> {
                try {
                    if (contextMap != null) {
                        MDC.setContextMap(contextMap);
                    }
                    runnable.run();
                } finally {
                    MDC.clear();
                }
            };
        }
    }
}
```

- 위 설정을 통해 `@Async` 메서드 내부에서도 기존 MDC(`feature`) 유지 가능.

---

## 📘 5. 결론 요약

| 항목 | 설명 |
|------|------|
| MDC의 성격 | ThreadLocal 기반 → 스레드 간 공유 안됨 |
| 전파가 필요한 경우 | ExecutorService, parallelStream, @Async 등 |
| 해결 방법 | MDC context 복사 및 수동 전달, TaskDecorator |
| log4j2 RoutingAppender와의 관계 | `ctx:feature` 값이 없으면 로그파일이 잘못되거나 누락될 수 있음 |
| 우선순위 | 요청 시 MDC 설정(AOP/Interceptor) → 비동기 실행 전 MDC 복사 → 실행 후 MDC clear |

---

## 📘 6. 참고 MDC 키 설정 방식

- `log4j2.xml` (예시)

```xml
<Routing name="FeatureRouting">
  <Routes pattern="$${ctx:feature}">
    <Route>
      <RollingFile name="Rolling-${ctx:feature}"
                   fileName="logs/feature-${ctx:feature}.log"
                   filePattern="logs/feature-${ctx:feature}-%d{yyyy-MM-dd}.log.gz">
        <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger - %msg%n"/>
        <Policies>
          <TimeBasedTriggeringPolicy interval="1"/>
        </Policies>
      </RollingFile>
    </Route>
  </Routes>
</Routing>
```

- 코드에서 MDC 값 설정

```java
MDC.put("feature", "user");
```

---
