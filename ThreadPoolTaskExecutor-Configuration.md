# ThreadPoolTaskExecutor Configuration

**1. application.yml 설정하기 **
```yml
...
open-commons:
  spring:
    async:
      thread-pool-task-executor:
        corePoolSize: 5 # default: 1
        keepAliveSeconds: 60 # default: 60
        maxPoolSize: 30 # default: Integer.MAX_VALUE 
        queueCapacity: 10 # default: Integer.MAX_VALUE
        allowCoreThreadTimeOut: false # default: false
        awaitTerminationSeconds: 0 # default: 0
        waitForTasksToCompleteOnShutdown: false # default: false
        daemon: false # default: false
        threadGroupName: my-group
        threadNamePrefix: my-service
        threadPriority: 5 # MIN: 1, NORMAL: 5, MAX: 10
...
```