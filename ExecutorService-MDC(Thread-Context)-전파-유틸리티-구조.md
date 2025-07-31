# ExecutorService MDC(Thread Context) 전파 유틸리티 구조

## ✅ 목적

- `MDC` 값 (`feature`, `marker` 등)을 HTTP 요청 처리 스레드 → 비동기/병렬 스레드로 전파
- 다양한 비동기 실행 컨텍스트에서도 로그 분기 및 MDC 일관성 유지
  - `@Async`, `ExecutorService`, `CompletableFuture`, `invokeAll`, `submit`, `invokeAny` 등

---

## 📦 구성 요소 요약

| 분류 | 클래스명 | 역할 |
|------|----------|------|
| MDC 전파 데코레이터 | `MdcTaskDecorator` | Spring `@Async`에서 MDC 캡처 후 실행 시 복원 |
| MDC 래핑 실행자 | `DelegatingExecutorService` | 기존 `ExecutorService` 감싸기, MDC 전파 및 중복 방지 |
| CompletableFuture 도우미 | `CompletableFutureUtils` | MDC 포함한 DSL형 `supplyAsync()`, `runAsync()`, `thenApply()` 제공 |
| 공통 래퍼 마커 | `MdcWrapped*` | 중복 wrap 여부 판단 및 MDC 보관용 추상 클래스들 |

---

## 📂 주요 클래스 구조

```
open.commons.spring.web.concurrent
│
├── DelegatingExecutorService
│   ├── execute()
│   ├── newTaskFor()
│   ├── invokeAny(), invokeAll()
│   ├── wrap(...)
│   ├── decorate(delegate)
│   └── MdcWrapped*, MdcWrappedRunnable
│
├── CompletableFutureUtils
│   ├── runAsync(), supplyAsync()
│   ├── thenApply(), thenCompose()
│   └── decorate ExecutorService
│
├── MdcTaskDecorator
│   └── decorate(Runnable) // @Async용
```

---

## 🧩 메서드 호출 흐름

### `ExecutorService.submit(...)`

```
submit(Runnable/Callable)
 └─> newTaskFor(...) → wrap(...)
      └─> FutureTask
           └─> run()
               └─> wrapped Runnable/Callable.call()
```

### `ExecutorService.invokeAll()`, `invokeAny()`

```
invokeAll(Collection<Callable>)
 └─> newTaskFor(...) → wrap(...)
 └─> execute(RunnableFuture)
```

### 중복 wrap 방지

- `execute(Runnable)` 내부에서 `instanceof MdcWrapped || RunnableFuture` 체크
- 이미 wrap된 경우 재처리 방지

---

## 🧰 MDC 복원/정리 예시

```java
Map<String, String> captured = MDC.getCopyOfContextMap();

Runnable wrapped = () -> {
    Map<String, String> previous = MDC.getCopyOfContextMap();
    MDC.setContextMap(captured);
    try {
        runnable.run();
    } finally {
        if (previous != null) MDC.setContextMap(previous);
        else MDC.clear();
    }
};
```

---

## 🔒 권장 사항 및 확장

- ✅ Spring `ThreadPoolTaskExecutor` 사용 시 `MdcTaskDecorator` 적용
- ✅ 사용자 정의 `ExecutorService`는 `DelegatingExecutorService.decorate()`로 감싸기
- ✅ 중첩 wrap 방지용 `MdcWrapped` 마커 클래스 활용
- 🔜 `WebClient`, `Reactor`, Kafka 등 리액티브 환경은 별도 전략 필요

---
