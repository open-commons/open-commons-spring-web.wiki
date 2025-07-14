# 📘 [GlobalServletConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autocofigure/configuration/GlobalServletConfiguration.java)

Servlet 수준에서 사용할 수 있는 기능을 지원하는 설정입니다.

> **코드 일부**
``` java
package open.commons.spring.web.autoconfigure.configuration;

import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.context.annotation.Bean;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;

import open.commons.spring.web.handler.DefaultGlobalInterceptor;

public class GlobalServletConfiguration {
    public GlobalServletConfiguration() {
    }

    @Bean(DefaultGlobalInterceptor.BEAN_QUALIFIER)
    @ConditionalOnMissingBean
    @Order(Ordered.LOWEST_PRECEDENCE)
    DefaultGlobalInterceptor defaultGlobalInterceptor() {
        return new DefaultGlobalInterceptor();
    }
}
```
## 🔢 사용
[EnableOpenCommonsSpringWeb](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/EnableOpenCommonsSpringWeb.java)을 실행클래스에 설정을 함으로써 'Auto Configuration'을 통해서 자동으로 적용됩니다.\
단, [GlobalServletConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autocofigure/configuration/GlobalServletConfiguration.java)을 제외시킬 때는 아래와 같이 설정하기 바랍니다.

``` java
@ComponentScan(basePackageClasses = { ApplicationMain.class})
@ServletComponentScan
@SpringBootApplication
@EnableOpenCommonsSpringWeb(exclude = { GlobalServletConfiguration.class })
public class ApplicationMain {
    public ApplicationMain() {
    }
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(ApplicationMain.class);
        app.run(args);
    }
}
```

## 🔢 지원기능
### 📋 [DefaultGlobalInterceptor](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/handler/DefaultGlobalInterceptor.java)

[AsyncHandlerInterceptor ](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-webmvc/src/main/java/org/springframework/web/servlet/AsyncHandlerInterceptor.java)
HandlerInterceptor 인터페이스를 구현하여 Http 요청 및 응답하는 시점에 Http 요청자 정보를 Thread 에 사용함으로써 정보의 식별을 명확하게 합니다.

이 기능은 [GlobalServletConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autocofigure/configuration/GlobalServletConfiguration.java)에서 메소드 방식을 통해서 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java) 으로 제공되며,\
[@Order](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/annotation/Order.java)([Ordered.LOWEST_PRECEDENCE](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/Ordered.java#L55))과 같이 우선순위를 최하위로 설정함으로써 사용자수준에서의 전역처리를 우선적으로 처리할 수 있도록 지원합니다.


``` java
public class DefaultGlobalInterceptor implements AsyncHandlerInterceptor {

    public static final String BEAN_QUALIFIER = "open.commons.spring.web.handler.DefaultGlobalInterceptor";

    protected final Logger logger = LoggerFactory.getLogger(getClass());

    public DefaultGlobalInterceptor() {
    }

    /**
     *
     * @since 2025. 6. 23.
     * @version 0.8.0
     * @author parkjunhong77@gmail.com
     *
     * @see org.springframework.web.servlet.HandlerInterceptor#afterCompletion(javax.servlet.http.HttpServletRequest,
     *      javax.servlet.http.HttpServletResponse, java.lang.Object, java.lang.Exception)
     */
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {

        AsyncHandlerInterceptor.super.afterCompletion(request, response, handler, ex);

        String otn = ThreadContext.get(BEAN_QUALIFIER);

        if (otn != null) {
            String reqInfo = Thread.currentThread().getName();
            logger.trace("[Restore thread-name] {} -> {}", reqInfo, otn);

            ThreadUtils.setThreadName(otn);
            ThreadContext.clearAll();
        }
    }

    /**
     * @see org.springframework.web.servlet.HandlerInterceptor#preHandle(javax.servlet.http.HttpServletRequest,
     *      javax.servlet.http.HttpServletResponse, java.lang.Object)
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {

        String reqUri = request.getRequestURI();
        reqUri = new StringBuffer(request.getMethod()) //
                .append(' ') //
                .append(request.getRequestURI()) //
                .append(' ') //
                .append(request.getRemoteAddr()) //
                .append(':') //
                .append(String.valueOf(request.getRemotePort())) //
                .toString();

        String threadName = ThreadContext.get(BEAN_QUALIFIER);
        if (threadName == null) {
            threadName = ThreadUtils.setThreadName(reqUri);
            ThreadContext.put(BEAN_QUALIFIER, threadName);

            logger.trace("[Change thread-name] {} -> {}.", threadName, reqUri);
        }

        return true;
    }
}
```


