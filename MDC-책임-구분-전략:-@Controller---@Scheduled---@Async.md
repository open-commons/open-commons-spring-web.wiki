### 📄 `MDC 책임 구분 전략: @Controller / @Scheduled / @Async`

---

#### ✅ 개요

Spring Boot 기반 시스템에서 **기능별 로그 분리**(feature-based log routing)를 구현하려면,  
`MDC` (Mapped Diagnostic Context)를 기반으로 **ThreadContext**에 feature 정보를 주입해야 한다.  

이때 "누가 MDC를 설정할 것인가?"에 대한 명확한 기준이 없으면 로그가 꼬이거나, 전파가 누락되어 예측 불가능한 결과를 낳게 된다.

---

#### ✅ 핵심 용어 정리

| 용어 | 설명 |
|------|------|
| **MDC / ThreadContext** | Log4j2의 쓰레드 로컬 컨텍스트 저장소. 로그 패턴에 값을 삽입하기 위해 사용. |
| **비즈니스 흐름의 시작점** | 외부/내부 여부와 상관없이 처리의 트리거가 되는 최초 진입점 |
| **전파 대상** | 다른 스레드로 분기될 때 기존 MDC 정보를 복사해 전달해야 하는 영역 |

---

#### ✅ 구성요소별 판단 기준

| 구분 대상 | 설명 | MDC 설정 책임 | MDC 전파 책임 |
|-----------|------|----------------|----------------|
| `@Controller`, `@RestController` | HTTP 외부 요청을 처리하는 진입점 | ✅ 설정 | - |
| `@Scheduled` | 내부 트리거 기반 주기 작업 진입점 | ✅ 설정 | - |
| `@Async` | 기존 흐름의 비동기 분기용 메서드 | ❌ 설정하지 않음 | ✅ 기존 MDC를 전파 |
| `ExecutorService` / `CompletableFuture` | 명시적 스레드 분기 | ❌ 설정하지 않음 | ✅ MDC를 명시적으로 전파 |
| WebClient / Reactor 등 | 비동기 리액티브 클라이언트 흐름 | ❌ 설정하지 않음 | ✅ Reactor MDC 연동 필요 |

---

#### ✅ 설계 방향

- `@Controller`, `@Scheduled`에 AOP를 적용하여 `@LogFeature` 기반으로 `MDC.put("feature", xxx)` 설정
- `@Async`나 `ExecutorService` 기반 메서드는 MDC 설정을 하지 않고, 기존 컨텍스트를 **전파만** 한다.
- MDC 전파를 위해 `Runnable`, `Callable` 등에 **ContextWrapper** 유틸을 적용한다.
- Reactor 사용 시 `Hooks.enableAutomaticContextPropagation()` 또는 `Context.write(...)` 등 적용 필요.

---

#### ✅ 정리된 판단 기준

| 메서드 위치 | MDC feature 설정 여부 | 전파 여부 |
|-------------|-----------------------|-------------|
| `@Controller` | ✅ 설정함 | - |
| `@Scheduled` | ✅ 설정함 | - |
| `@Async` 내부 | ❌ 설정 금지 | ✅ 필요 |
| Reactor 내부 | ❌ 설정 금지 | ✅ 필요 |
| `CompletableFuture` 내부 | ❌ 설정 금지 | ✅ 필요 |

---

#### ✅ 참고 코드 예시 (AOP 기반)

```java
@Around("@annotation(logFeature)")
public Object logFeatureStartPoint(ProceedingJoinPoint pjp, LogFeature logFeature) throws Throwable {
    String feature = logFeature.value();
    try {
        MDC.put("feature", feature); // 또는 ThreadContext.put("feature", feature);
        return pjp.proceed();
    } finally {
        MDC.remove("feature");
    }
}
```

---

#### ✅ 전파 유틸 예시

```java
public class MdcRunnable implements Runnable {
    private final Runnable delegate;
    private final Map<String, String> contextMap;

    public MdcRunnable(Runnable delegate) {
        this.delegate = delegate;
        this.contextMap = MDC.getCopyOfContextMap();
    }

    @Override
    public void run() {
        Map<String, String> previous = MDC.getCopyOfContextMap();
        try {
            MDC.setContextMap(contextMap);
            delegate.run();
        } finally {
            if (previous != null) {
                MDC.setContextMap(previous);
            } else {
                MDC.clear();
            }
        }
    }
}
```

---

#### ✅ 결론

- `@Controller`, `@Scheduled`는 명백히 **비즈니스 흐름의 시작점**으로 간주된다.
- `@Async`, `ExecutorService`, `CompletableFuture` 등은 **흐름의 중간 분기점**이며, **MDC 설정 책임이 없어야 한다.**
- 전파 누락이 없는 체계적 MDC 흐름 관리가 가능하려면 책임 분리가 명확해야 한다.