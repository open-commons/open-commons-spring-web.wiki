# 📄 개요
이 문서는 사용자 정의 어노테이션([@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java))을 이용하여 많은 양의 로그들을 특정한 설정에 따라 서로 다른 파일로 작성되는 내용을 기술합니다. 이러한 설정에 따른 로그파일 분기는 외부요청으로 인해서 생성되는 로그 뿐만 아니라, 스케쥴링과 같이 내부요청으로 인해서 생성되는 로그에 대해서도 적용됩니다.

# 📄 클래스 ([@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java))
[@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java) 어노테이션은 아래 4개의 속성을 제공합니다.

- feature: 로그파일을 분기하는 기준이 되는 정보로써, 서비스의 기능이나 범위를 기술합니다.
- marker: 로그내용에 기록되는 정보로써, 특정 기능이나 내용을 기술합니다. log4j에 외부 설정(`%X{marker}`)으로 전달됩니다.
- thread: 실행되는 메소드의 Thread 이름에 사용되는 값으로써, 비동기 및 `java.util.Executor` 등으로 실행되는 메소드에서 사용됩니다.
- target: [@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java)이 데이터 유형(일명 클래스)에 적용된 경우에 한해, 로그파일 분기가 적용되는 메소드의 범위를 설정합니다.
  - [Target.All](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java#L155): 모든 메소드
  - [Target.SPECIFIED](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java#L157): [@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java) 어노테이션이 설정된 메소드.


# 📄 사용법 ([@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java))
[@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java) 설정은 클래스와 메소드에 설정할 수 있습니다. 클래스와 메소드에 모두 설정된 경우 메소드에 설정된 값이 사용됩니다.

## 🔧 외부요청에 의한 메소드 실행
외부요형에 의해서 메소드가 실행되는 경우 비즈니스 로직의 시작은 [@Controller](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Controller.java) 또는 [@RestController](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RestController.java) 어노테이션이 정의된 클래스(이하 `controller`)에 정의된 메소드입니다.\
아래 코드의 경우 `AdminController` 클래스에 설정된 `LogFeature#feature()`, `LogFeature#marker()` 값은 `IUserService`의  `getUsers()`, `getUser(String)` 메소드가 내부에서도 [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java)를 통해서 전달되며,\
로그가 생성되는 시점에 `LogFeature#feature()`는 `${ctx:feature}`, `LogFeature#marker()`는 `%X{marker}`의 값으로 사용됩니다.

``` java
@RestController
@RequestMapping("/api/admin")
@Validated
@LogFeature(feature="admin", marker="common")
public class AdminController {

    private final IUserService userService;
    
    public AdminController(@Qualifier(UserService.BEAN_QUALIFIER) IUserService userService) {
        this.userService = userService;
    }

    @RequestMapping(path="/users/{user-id}", produces = MediaType.APPLICATION_JSON_VALUE)
    @LogFeature(marker = "개별")
    public ResponseEntity<UserDTO> getUser(HttpServletRequest request, HttpServletResponse response //
        , @PathVariable @NotBlank @Nonnull String userId) { //
        return ResponseEntity.ok(this.userService.getUser(userId));
    }
    
    @RequestMapping(path="/users", produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<UserDTO> getUser(HttpServletRequest request, HttpServletResponse response //
    ) { //
        return ResponseEntity.ok(this.userService.getUsers());
    }
}

```

> [!WARNING]
> `controller` 타입과 메소드에 모두 [@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java)가 설정하는 경우 반드시 `LogFeature#feature()` 값을 동일하게 설정해야 합니다.\
> 서로 다른 경우 `controller` 타입에 설정된 `feature`값으로 기능을 표현하는데, 메소드의 `feature` 값이 다르다면 실제 로그는 `controller`에 설정된 `feature`에 해당하는 로그파일이 아니라, 메소드의 `feature`에 해당하는 로그파일에 생성되기 때문입니다.

> [!NOTE]
> `LogFeature#feature()` 값은 로그파일을 분기하기 위해서 사용되고, `LogFeature#marker()` 값은 로그에  출력하기 위해서 사용됩니다.\
> 이런 이유로 `LogFeature#feature()`는 `${ctx:feature}`, `LogFeature#marker()` 값은 `%X{marker}` (확장 변수) 로 사용됩니다.


### ⚙️ Aspect 정의
외부요청에 의해서 실행되는 메소드에 대한 `AOP`는 아래와 같이 설정되었습니다.
``` java
@Aspect
@Order(AbstractAuthorizedResourceAspect.ORDER_REQUEST + 1)
public class LogFeatureAspect extends AbstractAspectPointcuts {

    ...
    
    @Around(" ( withinAllControllerStereotypeComponent() || withinComponentStereotypeComponent() ) " //
            + " && ( annotationLogFeature() || withinLogFeature() ) ")
    public final Object handleExternalRequest(ProceedingJoinPoint pjp) throws Throwable {
    
    ...
    
    }
    
}
```


## 🔧 내부트리거에 의한 메소드 실행
내부요청에 으해서 메소드가 실행되는 경우는 일반적으로 [@Scheduled](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java) 와 같은 어노테이션이 설정된 메소드입니다.\
아래 코드의 경우 `ScheduledComponent` 클래스의 `createDailyStatistic()` 메소드가 [@Scheduled](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java) 어노테이션 설정에 따라서 실행이 되고, [@Aspect]() 설정에 따라서 처리가 됩니다.\
로그파일은 `LogFeature#feature()` 값에 따라서 분기가 되고, 로그내용에 `LogFeature#marker()` 값이 `%X{marker}`에 전달이 됩니다.\

``` java
@Component
public class ScheduledComponent {
	
	...
	
	@Scheduled(cron="5 0 * * * * ")
	@LogFeature(marker="statistic", marker="daily", thread="statistic-generator")
	public void createDailyStatistic(){	
		...
	}
}
```
> [!NOTE]
> '내부요청'인 경우 '외부요청'과는 다르게 `LogFeature#thread()` 값이 `Thread` 이름으로 사용됩니다.\
> Springframework가 내부적으로 [@Scheduled](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java) 어노테이션이 설정된 메소드를 실행시키는 'java.util.ScheduledExecutorService`에 설정된 `Thread` 이름이 아니라, `LogFeature#thread()` 값으로 변경되어 처리가 됩니다.

### ⚙️ Aspect 정의
외부요청에 의해서 실행되는 메소드에 대한 `AOP`는 아래와 같이 설정되었습니다.
``` java
@Aspect
@Order(AbstractAuthorizedResourceAspect.ORDER_REQUEST + 1)
public class LogFeatureAspect extends AbstractAspectPointcuts {

    ...
    
    @Around(" withinComponentStereotypeComponent() " //
            + " && annotationScheduled() " //
            + " && annotationLogFeature() ")
    public final Object handleInternalTrigger(ProceedingJoinPoint pjp) throws Throwable {
    
    ...
    
    }
    
}
```

# 📄 로그파일 분기 설정 (log4j2.yml)
[@LogFeature](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/log/LogFeature.java) 어노테이션을 이용하여 기능에 따른 로그파일을 분기하는 설정을 했을 경우 실제 파일 분기는 log4j2 설정에 따라 이루어집니다.

## log4j2.yml 설정
`LogFeature#feature()` 값은 `${ctx:feature} 값으로 매핑이 되며, `LogFeature#marker()` 값은 `%X{marker}`에 매핑이 됩니다.

`Configuration.Appenders` (이하 'Appenders')에 표준 출력을 위해서 `Console` 설정을 하고, [MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java)에 설정된 `feature` 값에 따라서 파일을 분기하기 위해서 `'Appenders'.Routing` 설정을 합니다.

[MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java) `feature` 값 유무에 따라 정상적으로 로그를 출력하기 위해 기본설정(`'Appenders'.Routing.Routes.Route.[0].key="Default"`)을 하고,\
[MDC](https://github.com/qos-ch/slf4j/blob/master/slf4j-api/src/main/java/org/slf4j/MDC.java) `feature`값에 따라서 로그를 출력하기 위해 `'Appenders'.Routing.Routes.Route.[1].RollingFile.name="Rolling-${ctx:feature}"` 설정을 합니다.

``` yaml
Configuration:
  monitorInterval: 10
  Properties:
    Property:
      - name: logpath
        value: ${sys:user.home}/your-service/logs/your-service
      - name: logfile-name
        value: your-service

  Appenders:
    Console:
      - name: ConsoleByPattern
        target: SYSTEM_OUT
        PatternLayout:
          pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
    Routing:
      name: FeatureRouting
      Routes:
        pattern: "$${ctx:feature:-default}"
        Route:
          - key: "default"
            RollingFile:
              name: "Rolling-default"
              fileName: "${logpath}/${logfile-name}.log"
              filePattern: "${logpath}/${logfile-name}-%d{yyyy-MM-dd}.log.gz"
              PatternLayout:
                pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
              Policies:
                TimeBasedTriggeringPolicy:
                  interval: 1
          - RollingFile:
              name: "Rolling-${ctx:feature}"
              fileName: "${logpath}/${ctx:feature}/${logfile-name}-${ctx:feature}.log"
              filePattern: "${logpath}/${ctx:feature}/${logfile-name}-${ctx:feature}-%d{yyyy-MM-dd}.log.gz"
              PatternLayout:
                pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
              Policies:
                TimeBasedTriggeringPolicy:
                  interval: 1

  Loggers:
    AsyncRoot:
      level: WARN
      includeLocation: true
      AppenderRef:
        - ref: ConsoleByPattern
        - ref: FeatureRouting
    Logger:
      - name: com.yourcompany.yourservice
        level: DEBUG
        includeLocation: true
        additivity: false
        AppenderRef:
          - ref: ConsoleByPattern
          - ref: FeatureRouting
```

