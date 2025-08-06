# 📦 개요
`Springframework`에서 [@Async](), [@Scheduled]()와 같은 어노테이션, 또는 `java.util.concurrent.CompletableFuture`와 같은 병렬처리 기능을 통해서 프로그램 로직을 담당하는 `Thread`에서 분기하여, 프레임워크 내부에서 클래스의 메소드를 실행하는 것을 지원합니다. 이러한 지원은 `java.util.Executor` 에 의해서 가능합니다.


# [@Async]() 어노테이션 지원
[@Async]() 어노테이션이 설정된 메소드는 [AsyncConfigurer]()#`getAsyncExecutor()` 메소드가 제공하는 `java.util.concurrent.Executor` 구현체가 실행을 담당합니다.\
`Open-Commons Spring Web`에서는 Springframework 내부 모듈로 [ThreadPoolTaskExecutor]() 클래스를 `java.util.concurrent.Executor` 구현체 역할로 사용하였으며,,
[Aspect]()를 비롯한 다른 곳으로부터 전달되는 [MDC]() 정보를 실행하는 메소드에 전달하기 위해서는 [TaskDecorator]() 객체를 [ThreadPoolTaskExecutor]()`#setTaskDecorator(TaskDecorator)`를 이용하여 설정을 합니다.

아래 코드는 `Open-Commons Spring Web`에서 구현한 [AsyncConfigurer]() 및 [TaskDecorator]() 구현체의 일부입니다.
> #### [AsyncTaskConfig]() implements AsyncConfigurer
> ``` java
> @Configuration
> public class AsyncTaskConfig implements AsyncConfigurer {
> 
>     private final ThreadPoolTaskExecutorConfig config;
>
>     ...
> 
>     @Override
>     public Executor getAsyncExecutor() {
>         // (C)ontext (S)haring (T)hread
>         ThreadPoolTaskExecutor executor = ResourceConfiguration.createThreadPoolTaskExecutor(this.config, "@async");
>         executor.initialize();
> 
>         logger.info("[async-exeuctor-service] Registered! -> {}", executor);
> 
>         return executor;
>     }
> }
> ```

> [!TIP]
> [AsyncTaskConfig]() 에서 사용하는 [ThreadPoolTaskExecutorConfig]() 객체는 [ResourceConfiguration]()`.CONFIGURATION_BUILTIN_THREAD_POOL_TASK_EXECUTOR_CONFIG_ON_ASYNC` 이름으로 [@Bean]()를 생성하면 [ThreadPoolTaskExecutor]() 객체의 세부사항을 설정할 수 있습니다.

> #### [MdcTaskDecorator]() implements TaskDecorator
> ``` java
> public class MdcTaskDecorator implements TaskDecorator {
> 
>     ...
> 
>     @Override
>     public Runnable decorate(Runnable runnable) {
>         Map<String, String> context = MDC.getCopyOfContextMap();
>         if( context != null) {
>             context.put(MdcWrappedJob.MDC_PROPERTY_THREAD_SYMBOL, threadNameSymbol);
>         }
>         return MdcWrappedJob.wrap(context, runnable, false);
>     }
> }
> ```

# [@Scheduled]() 어노테이선 지원
[@Scheduled]() 어노테이션이 설정된 메소드는 [SchedulingConfigurer]()#`configureTasks(ScheduledTaskRegistrar)` 메소드의 파라미터로 제공하는 [ScheduledTaskRegistrar]() 객체에 [TaskScheduler]() 또는  `java.util.concurrent.ScheduledExecutorService` 구현체를 설정해야 합니다.\

`Open-Commons Spring Web`에서는 Springframework 내부 모듈로 [ThreadPoolTaskScheduler]() 클래스를 [TaskScheduler]() 구현체로 사용하였습니다.
[Aspect]()를 비롯한 다른 곳으로부터 전달되는 [MDC]() 정보를 실행하는 메소드에 전달하기 위해서, [DelegatingExecutorSupportor]()`#taskScheduler(S)` 메소드를 이용하여 [ThreadPoolTaskScheduler]() 객체를 감싼 [DelegatingTaskScheduler]() 객체를 생성합니다. 이렇게 생성된 객체를 최종적으로 [ScheduledTaskRegistrar]()`#setScheduler(Object)`에 설정합니다.

 아래 코드는 `Open-Commons Spring Web`에서 구현한 [SchedulingConfigurer]() 및 [TaskScheduler]() 구현체의 일부입니다.

> #### [ScheduledTaskConfig]() implements SchedulingConfigurer
> ``` java
> public class ScheduledTaskConfig implements SchedulingConfigurer {
>
>     private final ThreadPoolTaskSchedulerConfig config;
>
>     ...
>
>     @Override
>     public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
> 
>         // 작업 실행 Executor
>         ThreadPoolTaskScheduler delegate = ResourceConfiguration.createThreadPoolTaskScheduler(config);
>         delegate.initialize();
>         // MDC를 전파할 수 있는 ExecutorService
>         TaskScheduler decorator = DelegatingExecutorSupportor.taskScheduler(delegate);
>         // 등록
>         taskRegistrar.setScheduler(decorator);
> 
>         logger.info("[delegating-scheduled-executor-service] Registered! -> {}", decorator);
>     }
> }
> ```

> [!TIP]
> [ScheduledTaskConfig]() 에서 사용하는 [ThreadPoolTaskSchedulerConfig]() 객체는 [ResourceConfiguration]()`.CONFIGURATION_BUILTIN_THREAD_POOL_TASK_SCHEDULER_CONFIG` 이름으로 [@Bean]()를 생성하면 [ThreadPoolTaskScheduler]() 객체의 세부사항을 설정할 수 있습니다.

> #### [DelegatingTaskScheduler]()<S extends TaskScheduler & AsyncListenableTaskExecutor> extends DelegatingTaskExecutor<S> implements TaskScheduler
> ``` java
> @Configuration
> public class DelegatingTaskScheduler <S extends TaskScheduler & AsyncListenableTaskExecutor> extends DelegatingTaskExecutor<S> implements TaskScheduler
> 
>     ...
> 
>    @Override
>    public ScheduledFuture<?> schedule(Runnable task, Date startTime) { ... }
>
>    @Override
>    public ScheduledFuture<?> schedule(Runnable task, Trigger trigger) {
>        return this.delegate.schedule(wrap(task), trigger);
>    }
>
>    @Override
>    public ScheduledFuture<?> scheduleAtFixedRate(Runnable task, Date startTime, long period) { ... }
>
>    @Override
>    public ScheduledFuture<?> scheduleAtFixedRate(Runnable task, long period) {
>        return this.delegate.scheduleAtFixedRate(wrap(task), period);
>    }
>
>    @Override
>    public ScheduledFuture<?> scheduleWithFixedDelay(Runnable task, Date startTime, long delay) { ... }
>
>    @Override
>    public ScheduledFuture<?> scheduleWithFixedDelay(Runnable task, long delay) {
>        return this.delegate.scheduleWithFixedDelay(wrap(task), delay);
>    }
>
>    protected Runnable wrap(Runnable runnable) {
>        String tn = findSpecifiedThreadName(runnable);
>        Map<String, String> executorMDC = MdcWrappedJob.getCopyOfContextMap(symbol);
>        if (executorMDC == null) {
>            executorMDC = new HashMap<>();
>        }
>        executorMDC.put(LogFeatureAspect.FORWARDED_THREAD_NAME, tn);
>        Runnable wrapped = MdcWrappedJob.wrap(executorMDC, runnable, true);
>
>        logger.trace("Wrap {} to 'executor' MDC.", runnable);
>
>        return wrapped;
>    }
>
>    protected static String findSpecifiedThreadName(Runnable runnable) {
>        // ScheduledMethodRunnable
>        if (runnable instanceof ScheduledMethodRunnable) {
>            ScheduledMethodRunnable r = (ScheduledMethodRunnable) runnable;
>            LogFeature anno = AnnotationUtils.findAnnotation(r.getMethod(), LogFeature.class);
>            if (anno != null) {
>                return StringUtils.isNullOrEmptyString(anno.thread()) ? null : anno.thread().trim();
>            } else {
>                return null;
>            }
>        } else {
>            return null;
>        }
>    }
> }
> ```

# `java.util.concurrent.CompletableFuture` 지원
`java.util.concurrent.CompletableFuture` 클래스는 사용자가 제공하는 `java.util.concurrent.Executor` 객체를 사용하기 위해서 아래와 같은 메소드를 제공합니다.

> #### 객체 제공 메소드
- acceptEitherAsync(CompletionStage<? extends T>, Consumer<? super T>, Executor)
- applyToEitherAsync(CompletionStage<? extends T>, Function<? super T, U>, Executor)
- handleAsync(BiFunction<? super T, Throwable, ? extends U>, Executor)
- runAfterBothAsync(CompletionStage<?>, Runnable, Executor)
- runAfterEitherAsync(CompletionStage<?>, Runnable, Executor)
- thenAcceptAsync(Consumer<? super T>, Executor)
- thenAcceptBothAsync(CompletionStage<? extends U>, BiConsumer<? super T, ? super U>, Executor)
- thenApplyAsync(Function<? super T, ? extends U>, Executor)
- thenCombineAsync(CompletionStage<? extends U>, BiFunction<? super T, ? super U, ? extends V>, Executor)
- thenComposeAsync(Function<? super T, ? extends CompletionStage<U>>, Executor)
- thenRunAsync(Runnable, Executor)
> #### static 메소드
- whenCompleteAsync(BiConsumer<? super T, ? super Throwable>, Executor)
- runAsync(Runnable, Executor)
- supplyAsync(Supplier<U>, Executor)

`Open-Commons Spring Web`에서는 [MDC]() 정보를 전달하기 위해서 아래와 같은 클래스를 제공합니다.
- [DelegatingExecutorService](): `java.util.concurrent.ExecutorService`를 이용한 `Delegating` 클래스
- [DelegatingScheduledExecutorService](): `java.util.concurrent,ScheduledExecutorService`를 이용한 `Delegating` 클래스
- [DelegatingTaskExecutor](): [AsyncListenableTaskExecutor]()를 이용한 `Delegating` 클래스
- [DelegatingTaskScheduler](): [TaskScheduler]() & [AsyncListenableTaskExecutor]()를 이용한 `Delegating` 클래스

각 클래스는 아래 메소드를 통해서 제공합니다.
- [DelegatingExecutorSupportor]()`#executorService(ExecutorService)`: [DelegatingExecutorService]() 제공
- [DelegatingExecutorSupportor]()`#executorService(ExecutorService, String)`: [DelegatingExecutorService]() 제공
- [DelegatingExecutorSupportor]()`#scheduledExecutorService(ScheduledExecutorService)`: [DelegatingScheduledExecutorService]() 제공 
- [DelegatingExecutorSupportor]()`#scheduledExecutorService(ScheduledExecutorService, String)`: [DelegatingScheduledExecutorService]() 제공 
- [DelegatingExecutorSupportor]()`#taskExecutor(AsyncListenableTaskExecutor)`: [DelegatingTaskExecutor]() 제공
- [DelegatingExecutorSupportor]()`#taskExecutor(AsyncListenableTaskExecutor, String)`: [DelegatingTaskExecutor]() 제공
- [DelegatingExecutorSupportor]()`#taskScheduler(S)`: [DelegatingTaskScheduler]() 제공
- [DelegatingExecutorSupportor]()`#taskScheduler(S, String)`: [DelegatingTaskScheduler]() 제공
