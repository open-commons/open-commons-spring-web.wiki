# 📦 개요
`Springframework`에서 [@Async](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Async.java), [@Scheduled](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java)와 같은 어노테이션, 또는 `java.util.concurrent.CompletableFuture`와 같은 병렬처리 기능을 통해서 로직이 실행되는 경우, `java.lang.Thread`가 분기되어 [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java)와 같은 `java.lang.Thread`에서 유지되는 정보들이 전달되지 않습니다.

이에 아래에 기술된 내용을 통해서 새로운 `java.lang.Thread`로 분기되어 메소드가 실행되는 경우에도 [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java)와 같은 정보들을 전달합니다.

# 🧱 [@Async](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Async.java) 어노테이션 지원
[@Async](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Async.java) 어노테이션이 설정된 메소드는 [AsyncConfigurer](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncConfigurer.java)#`getAsyncExecutor()` 메소드가 제공하는 `java.util.concurrent.Executor` 구현체가 실행을 담당합니다.\
`Open-Commons Spring Web`에서는 Springframework 내부 모듈로 [ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java) 클래스를 `java.util.concurrent.Executor` 구현체 역할로 사용하였으며,,
[@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java)를 비롯한 다른 곳으로부터 전달되는 [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java) 정보를 실행하는 메소드에 전달하기 위해서는 [TaskDecorator](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/task/TaskDecorator.java) 객체를 [ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java)`#setTaskDecorator(TaskDecorator)`를 이용하여 설정을 합니다.

아래 코드는 `Open-Commons Spring Web`에서 구현한 [AsyncConfigurer](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncConfigurer.java) 및 [TaskDecorator](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/task/TaskDecorator.java) 구현체의 일부입니다.
> #### [AsyncTaskConfig](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/async/AsyncTaskConfig.java) implements [AsyncConfigurer](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncConfigurer.java)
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
> [AsyncTaskConfig](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/async/AsyncTaskConfig.java) 에서 사용하는 [ThreadPoolTaskExecutorConfig](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/resources/ThreadPoolTaskExecutorConfig.java) 객체는 [ResourceConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/config/ResourceConfiguration.java)`.CONFIGURATION_BUILTIN_THREAD_POOL_TASK_EXECUTOR_CONFIG_ON_ASYNC` 이름으로 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)를 생성하면 [ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java) 객체의 세부사항을 설정할 수 있습니다.

> #### [MdcTaskDecorator]() implements [TaskDecorator](https://github.com/spring-projects/spring-framework/blob/main/spring-core/src/main/java/org/springframework/core/task/TaskDecorator.java)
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

# 🧱 [@Scheduled](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java) 어노테이션 지원
[@Scheduled](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java) 어노테이션이 설정된 메소드는 [SchedulingConfigurer](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/SchedulingConfigurer.java)#`configureTasks(ScheduledTaskRegistrar)` 메소드의 파라미터로 제공하는 [ScheduledTaskRegistrar](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/config/ScheduledTaskRegistrar.java) 객체에 [TaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/TaskScheduler.java) 또는  `java.util.concurrent.ScheduledExecutorService` 구현체를 설정해야 합니다.\

`Open-Commons Spring Web`에서는 Springframework 내부 모듈로 [ThreadPoolTaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.java) 클래스를 [TaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/TaskScheduler.java) 구현체로 사용하였습니다.
[@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java)를 비롯한 다른 곳으로부터 전달되는 [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java) 정보를 실행하는 메소드에 전달하기 위해서, [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#taskScheduler(S)` 메소드를 이용하여 [ThreadPoolTaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.java) 객체를 감싼 [DelegatingTaskScheduler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskScheduler.java) 객체를 생성합니다. 이렇게 생성된 객체를 최종적으로 [ScheduledTaskRegistrar](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/config/ScheduledTaskRegistrar.java)`#setScheduler(Object)`에 설정합니다.

 아래 코드는 `Open-Commons Spring Web`에서 구현한 [SchedulingConfigurer](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/SchedulingConfigurer.java) 및 [TaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/TaskScheduler.java) 구현체의 일부입니다.

> #### [ScheduledTaskConfig](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/ScheduledTaskConfig.java) implements [SchedulingConfigurer](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/scheduling/annotation/SchedulingConfigurer.java)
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
> [ScheduledTaskConfig](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/ScheduledTaskConfig.java) 에서 사용하는 [ThreadPoolTaskSchedulerConfig](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/resources/ThreadPoolTaskSchedulerConfig.java) 객체는 [ResourceConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/config/ResourceConfiguration.java)`.CONFIGURATION_BUILTIN_THREAD_POOL_TASK_SCHEDULER_CONFIG` 이름으로 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)를 생성하면 [ThreadPoolTaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskScheduler.java) 객체의 세부사항을 설정할 수 있습니다.

> #### [DelegatingTaskScheduler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskScheduler.java)<S extends [TaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/TaskScheduler.java) & [AsyncListenableTaskExecutor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/task/AsyncListenableTaskExecutor.java)> extends [DelegatingTaskExecutor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskExecutor.java)&lt;S&gt; implements [TaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/TaskScheduler.java)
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

# 🧱 `java.util.concurrent.CompletableFuture` 지원
`java.util.concurrent.CompletableFuture` 클래스는 사용자가 제공하는 `java.util.concurrent.Executor` 객체를 사용하기 위해서 아래와 같은 메소드를 제공합니다.

> #### 객체 제공 메소드
- `acceptEitherAsync(CompletionStage<? extends T>, Consumer<? super T>, Executor)`
- `applyToEitherAsync(CompletionStage<? extends T>, Function<? super T, U>, Executor)`
- `handleAsync(BiFunction<? super T, Throwable, ? extends U>, Executor)`
- `runAfterBothAsync(CompletionStage<?>, Runnable, Executor)`
- `runAfterEitherAsync(CompletionStage<?>, Runnable, Executor)`
- `thenAcceptAsync(Consumer<? super T>, Executor)`
- `thenAcceptBothAsync(CompletionStage<? extends U>, BiConsumer<? super T, ? super U>, Executor)`
- `thenApplyAsync(Function<? super T, ? extends U>, Executor)`
- `thenCombineAsync(CompletionStage<? extends U>, BiFunction<? super T, ? super U, ? extends V>, Executor)`
- `thenComposeAsync(Function<? super T, ? extends CompletionStage&lt;U&gt;>, Executor)`
- `thenRunAsync(Runnable, Executor)`
> #### static 메소드
- `whenCompleteAsync(BiConsumer<? super T, ? super Throwable>, Executor)`
- `runAsync(Runnable, Executor)`
- `supplyAsync(Supplier&lt;U&gt;, Executor)`

`Open-Commons Spring Web`에서는 [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java) 정보를 전달하기 위해서 아래와 같은 클래스를 제공합니다.
- [DelegatingExecutorService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorService.java): `java.util.concurrent.ExecutorService`를 이용한 `Delegating` 클래스
- [DelegatingScheduledExecutorService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingScheduledExecutorService.java): `java.util.concurrent,ScheduledExecutorService`를 이용한 `Delegating` 클래스
- [DelegatingTaskExecutor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskExecutor.java): [AsyncListenableTaskExecutor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/task/AsyncListenableTaskExecutor.java)를 이용한 `Delegating` 클래스
- [DelegatingTaskScheduler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskScheduler.java): [TaskScheduler](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/TaskScheduler.java) & [AsyncListenableTaskExecutor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/task/AsyncListenableTaskExecutor.java)를 이용한 `Delegating` 클래스

각 클래스는 아래 메소드를 통해서 제공합니다.
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#executorService(ExecutorService)`: [DelegatingExecutorService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorService.java) 제공
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#executorService(ExecutorService, String)`: [DelegatingExecutorService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorService.java) 제공
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#scheduledExecutorService(ScheduledExecutorService)`: [DelegatingScheduledExecutorService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingScheduledExecutorService.java) 제공 
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#scheduledExecutorService(ScheduledExecutorService, String)`: [DelegatingScheduledExecutorService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingScheduledExecutorService.java) 제공 
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#taskExecutor(AsyncListenableTaskExecutor)`: [DelegatingTaskExecutor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskExecutor.java) 제공
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#taskExecutor(AsyncListenableTaskExecutor, String)`: [DelegatingTaskExecutor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskExecutor.java) 제공
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#taskScheduler(S)`: [DelegatingTaskScheduler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskScheduler.java) 제공
- [DelegatingExecutorSupportor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingExecutorSupportor.java)`#taskScheduler(S, String)`: [DelegatingTaskScheduler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/concurrent/DelegatingTaskScheduler.java) 제공
