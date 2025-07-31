# ExecutorService 에서의 MDC 전파

본 문서는 **Spring Boot (2.7.15)** 환경에서 **log4j2 MDC**를 기반으로 로그 분기 처리를 구현하면서,
비동기 및 멀티 쓰레드 환경에서 MDC 전파를 보장하기 위한 **ExecutorService 중심 구현**의 분석과 해결 과정을 정리한 문서입니다.

---

## 📌 질문 시작점: Q-MDC_전파#3

> **주제**: `ExecutorService`를 사용한 비동기 분기 상황에서 MDC(ThreadContext) 전파 보장

> **배경**: `LogFeatureAspect` 에서 설정한 MDC(`feature`, `marker`)가 `ExecutorService` 기반의 비동기 작업 내부에서 손실되는 문제

> **목표**: `ExecutorService` 기반 처리에서도 MDC 값이 안전하게 전파되고 로그 분기 기준값으로 사용되도록 구현

---

## 🧩 주요 질문 흐름 요약

| 단계 | 질문 요약 | 해결 방향 요약 |
|------|-----------|----------------|
| 1 | 기존 `@Async`에서 사용하던 `MdcTaskDecorator`를 `ExecutorService`에도 적용 가능할까? | 별도 wrapping 필요, TaskDecorator와 다르게 명시적 wrapping 필요 |
| 2 | `ExecutorService`를 wrapping하는 `decorate(...)` 방식 제안됨 | ✅ `MdcExecutorServiceSupport.decorate(...)` 등 |
| 3 | `invokeAll(...)` 호출 시점에는 MDC가 사라져 있는 문제 제기 | MDC 복사 시점을 ExecutorService 내부로 옮겨야 함 |
| 4 | `ExecutorService`를 wrapping한 `DelegatingExecutorService` 구현 제안 | ✅ `AbstractExecutorService` 상속 + `wrap(Runnable|Callable)` |
| 5 | `newTaskFor(...)`을 오버라이딩 해야하는 이유 탐색 | ✅ 내부적으로 `submit(...)`, `invokeAll(...)` 등은 `newTaskFor(...)`로 변환됨 |
| 6 | `invokeAny(...)`는 별도로 wrapping 필요함을 확인 | ✅ 내부적으로 `ExecutorCompletionService`가 별도 `newTaskFor` 사용 |
| 7 | `execute(...)` 에서도 wrapping 여부 체크가 필요 | ✅ `instanceof` 조건으로 중복 wrapping 방지 |
| 8 | 최종 구조 확정 및 `MdcWrappedRunnable` / `MdcWrappedCallable` 마커 클래스 적용 | ✅ 안정적 중복 wrapping 방지 및 재사용성 향상 |

---

## 🧪 최종 구현 요약

### ✅ 핵심 클래스

- `DelegatingExecutorService` : MDC 정보가 안전하게 전파되는 ExecutorService
- `MdcWrapped`, `MdcWrappedRunnable`, `MdcWrappedCallable` : 마커 클래스
- `decorate(ExecutorService)` : 호출 시점의 MDC Context를 복사하여 보관

### ✅ 핵심 로직
- `submit(...)`, `invokeAll(...)`, `invokeAny(...)` 등 모든 메소드에서 wrapping 적용됨
- 내부적으로 `newTaskFor(...)` 오버라이딩 → `FutureTask` wrapping
- `execute(Runnable)` 내부에서도 직접 호출 시 MDC 전파되도록 보장

---

## ⚙️ 호출 흐름 다이어그램

```text
[LogFeatureAspect]
       │
       └─▶ MDC.put("feature", "X")
                │
         (Thread A)
                ▼
     decorate(executor)
           │
           └── DelegatingExecutorService
                     │
         ┌───────────┴─────────────┐
         │                         │
     submit(Runnable)       invokeAll(Collection)
         │                         │
  newTaskFor(...)         newTaskFor(...)
         │                         │
   FutureTask(run)         FutureTask(call)
         │                         │
   execute(Runnable)       execute(Runnable)
         │                         │
   MDC.setContextMap(...)  MDC.setContextMap(...)
```

---

## ✅ 결론

- `DelegatingExecutorService`는 `MDC` 전파 문제를 구조적으로 해결함
- `AbstractExecutorService`를 상속받아 핵심 메소드 오버라이딩 → 중앙 집중식 제어 가능
- `execute(...)` 호출까지 직접 wrapping을 수행함으로써 외부 직접 호출에 대한 보완까지 포함
- 마커 클래스(`MdcWrapped`) 기반 중복 wrapping 방지 구현으로 성능 및 안정성 확보

---

## 📦 향후 확장 고려

- `ScheduledExecutorService` 대응 클래스 구현
- Reactor/Flux 환경의 `Context` 전파 방식과의 통합
- MDC 외에 `ThreadLocal` 값 전파 확장 유틸리티

---