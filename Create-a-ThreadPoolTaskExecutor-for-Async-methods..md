# 비동기 메소드 실행을 위한 Executor 설정하기

**1. [ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java)에 적용되는 값을 설정하기**\
[application.yml 설정하기](https://github.com/parkjunhong/open-commons-spring-web/wiki/ThreadPoolTaskExecutor-Configuration)

**2.Bean 생성하기**\
[ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java) 빈 생성을 위한 설정.

_xxx.xxx.xxx.SpringExampleApplication.java 파일_
``` java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;
import org.springframework.context.annotation.Bean;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import open.commons.concurrent.DefaultThreadFactory;

@ServletComponentScan
@SpringBootApplication
public class SpringExampleApplication {

    public static final String THREAD_POOL_BEAN_QUALIFIER = "xxx.xxx.xxx.SpringExampleApplication#ThreadPoolTaskExecutor";

    @Autowired
    private RestTemplateRequestFactoryResource reqFactoryResource;

    @Autowired
    private ThreadPoolTaskExecutorConfig taskExecConfig;

    @Bean(name = THREAD_POOL_BEAN_QUALIFIER, destroyMethod = "destroy")
    public ThreadPoolTaskExecutor getThreadPoolTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        
        String threadPrefix = taskExecConfig.getThreadNamePrefix(); 
        executor.setThreadFactory(new DefaultThreadFactory(threadPrefix == null ? "async-method": threadPrefix));

        executor.setCorePoolSize(taskExecConfig.getCorePoolSize());
        executor.setKeepAliveSeconds(taskExecConfig.getKeepAliveSeconds());
        executor.setMaxPoolSize(taskExecConfig.getMaxPoolSize());
        executor.setQueueCapacity(taskExecConfig.getQueueCapacity());
        executor.setAllowCoreThreadTimeOut(taskExecConfig.isAllowCoreThreadTimeOut());
        executor.setAwaitTerminationSeconds(taskExecConfig.getAwaitTerminationSeconds());
        executor.setWaitForTasksToCompleteOnShutdown(taskExecConfig.isWaitForTasksToCompleteOnShutdown());
        executor.setDaemon(taskExecConfig.isDaemon());
        executor.setThreadPriority(taskExecConfig.getThreadPriority());

        return executor;
    }


    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(SpringExampleApplication.class);
        app.run(args);
    }
}
```

**3. 비동기 실행 메소드**\
[ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java)를 이용하여 실행되는 메소드를 정의.

_xxx.xxx.xxx.ExampleService_
```java

import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

import xxx.xxx.xxx.SpringExampleApplication;

@Service(ExampleService.BEAN_QUALIFIER)
public class ExampleService {
    public static final String BEAN_QUALIFIER = "xxx.xxx.xxx.ExampleService";

    @Async(SpringExampleApplication.THREAD_POOL_BEAN_QUALIFIER)
    public void executeAsync(){
        // here is your code...
    }
}
```

