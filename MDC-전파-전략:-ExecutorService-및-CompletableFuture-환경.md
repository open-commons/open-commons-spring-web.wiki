# MDC 전파 전략: ExecutorService 및 CompletableFuture 환경

## 📌 목적
Spring 기반 응용 프로그램에서 비동기/병렬 처리 시 로그 분기를 위한 MDC (Mapped Diagnostic Context)를 안정적으로 전파하는 방법을 정리합니다.

---

## ✅ 구분1) @Async 메소드의 MDC 전파 구조 검토

- `@LogFeature` + AOP 기반 MDC 설정 (`LogFeatureAspect`)
- `@Async` 메소드 실행 시 Spring의 `TaskDecorator` 구현체인 `MdcTaskDecorator`를 통해 context를 전파
- AOP 종료 시점에 `MDC.clear()` 되더라도, 데코레이터 내부에서 MDC 복사본이 존재하므로 안전하게 처리됨

✔ **정확하고 안정적인 구조**

---

## ✅ 구분2) ExecutorService 사용 시 MDC 손실 가능성

- `submit()` 또는 `execute()`는 즉시 실행이 아닌 큐에 등록
- AOP 종료 후 MDC가 clear되면, 실제 작업 시 MDC가 존재하지 않음
- 이로 인해 로그가 잘못된 위치 (default log)로 분기되거나 `marker` 정보 누락

✔ **wrap() 유틸리티를 통해 사전 MDC 스냅샷을 함께 전달해야 안전함**

---

## ✅ 구분3) MdcTaskDecorator 와 MDC 유지 여부

- `MdcTaskDecorator`는 `Runnable`을 감싸기 때문에 `ThreadPoolTaskExecutor.submit(...)`에서 유효
- 단, 직접적인 `CompletableFuture.supplyAsync(...)` 또는 `ExecutorService.submit(...)`에는 동작하지 않음

✔ **명시적인 래핑이 필요한 구조**

---

## ✅ 구분4) ExecutorService 직접 사용 시 추가 설정 여부

- `ThreadPoolTaskExecutor`는 `ExecutorService`를 구현하므로 재사용 가능
- 하지만 task 단위에서 MDC 전달을 보장하기 위해 `wrap(...)`을 통해 직접 감싸는 것이 안전

---

## 🧾 종합 요약 및 권고사항

| 항목 | 상태 | 권고 |
|------|------|------|
| `@Async` + `MdcTaskDecorator` | ✅ 완벽 | 기존 구조 유지 |
| `ExecutorService.submit()` | ⚠️ 위험 | `wrap(Runnable)` 또는 `decorate(ExecutorService)` 사용 |
| `CompletableFuture` | ⚠️ 위험 | `wrap(Supplier)` 반드시 사용 |
| `AOP 종료 후 MDC.clear()` | ✅ 문제없음 | MDC snapshot 후 전달 |
| `ThreadPoolTaskExecutor` 공통 Bean 사용 | ✅ 잘 설계됨 | 재사용 가능 구조 유지 |
| `CompletableFuture`가 여러 task를 처리할 때 | ⚠️ 주의 | 각각 `wrap(...)` 필수 |
| 추가 구현 필요 여부 | ✅ 필요 | `MdcExecutorServiceSupport` 클래스 도입 권장 |

---

## 🛠 보완할 추천 작업

### 1. MdcExecutorServiceSupport 클래스 도입

```java
public class MdcExecutorServiceSupport {
    public static Runnable wrap(Runnable task) { ... }
    public static <T> Callable<T> wrap(Callable<T> task) { ... }
    public static <T> Supplier<T> wrap(Supplier<T> supplier) { ... }
    public static ExecutorService decorate(ExecutorService delegate) { ... }
}
```

### 2. CompletableFutureUtils 유틸 추가 (선택)

```java
public class CompletableFutureUtils {
    public static <T> CompletableFuture<T> supplyAsyncWithMdc(Supplier<T> supplier, Executor executor) {
        return CompletableFuture.supplyAsync(MdcExecutorServiceSupport.wrap(supplier), executor);
    }
}
```

---