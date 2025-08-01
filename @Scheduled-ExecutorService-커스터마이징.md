# @Scheduled ExecutorService 커스터마이징

## 🔍 개요

Spring Framework 2.7.15에서 `@Scheduled` 어노테이션을 사용하는 경우, 기본적으로 내부 `ScheduledExecutorService`가 사용됩니다.  
하지만 로그 MDC(Thread Context) 전파나 스레드 이름 설정 등 고급 처리가 필요한 경우에는 직접 커스터마이징이 필요합니다.

---

## ✅ 커스터마이징 방법 요약

| 항목              | 설명                                                                 |
|-------------------|----------------------------------------------------------------------|
| 대상              | `@Scheduled` 어노테이션이 적용된 메소드                            |
| 처리 주체         | `ScheduledAnnotationBeanPostProcessor`                              |
| 설정 방법         | `SchedulingConfigurer` 구현                                           |
| 등록 가능한 실행기 | `TaskScheduler`, `ScheduledExecutorService`, `ExecutorService` 등    |

---

## 🛠️ 설정 방법 (예제)

```java
@Configuration
@EnableScheduling
public class ScheduledTaskConfig implements SchedulingConfigurer {

    @Override
    public void configureTasks(ScheduledTaskRegistrar registrar) {
        ExecutorService rawExecutor = Executors.newScheduledThreadPool(4); // 기본 실행기

        // MDC 전파용 데코레이터 적용
        ExecutorService decorated = DelegatingExecutorService.decorate(rawExecutor);

        registrar.setScheduler(decorated);
    }
}
```

- `DelegatingExecutorService`는 MDC(ContextMap)를 전파하는 유틸리티입니다.
- 위 설정을 통해 모든 `@Scheduled` 작업에 동일한 MDC 정보가 유지되도록 할 수 있습니다.

---

## 🧰 고급 설정: 스레드 이름 설정 포함 예제

```java
public static ExecutorService buildSchedulerExecutor() {
    ThreadFactory factory = new ThreadFactory() {
        private final AtomicInteger count = new AtomicInteger(1);

        @Override
        public Thread newThread(Runnable r) {
            Thread thread = new Thread(r, "scheduled-task-" + count.getAndIncrement());
            thread.setDaemon(true);
            return thread;
        }
    };

    ScheduledExecutorService executor = Executors.newScheduledThreadPool(4, factory);

    return DelegatingExecutorService.decorate(executor);
}
```

- 커스텀 `ThreadFactory`를 사용하여 스레드 이름을 설정합니다.
- 데몬 스레드 설정도 가능하며, 운영 환경에서 예외 추적에 유리합니다.

---

## 📝 참고사항

- `@Async`와 달리, `@Scheduled`는 `AsyncConfigurer`가 아닌 `SchedulingConfigurer`로 제어합니다.
- `setScheduler(...)`에 직접 `ExecutorService` 또는 `ScheduledExecutorService`를 전달해야 MDC 전파가 가능합니다.
- `DelegatingExecutorService`는 `AbstractExecutorService`를 상속받아 구현되며, 내부 MDC 컨텍스트를 스레드 안전하게 전파합니다.

---

## 📚 관련 클래스

- `DelegatingExecutorService`  
  ⇒ `ExecutorService`를 감싸며, 작업 실행 시 MDC를 자동으로 설정/복원합니다.
- `SchedulingConfigurer`  
  ⇒ Spring에서 `@Scheduled` 처리 로직에 사용자 정의 실행기를 주입할 수 있게 해주는 인터페이스입니다.

---

## 🏁 결론

- 실서비스에서는 로그 추적을 위해 `@Scheduled` 실행에도 MDC 전파가 필수입니다.
- `SchedulingConfigurer + DelegatingExecutorService` 조합은 가장 유연하고 강력한 구조입니다.
