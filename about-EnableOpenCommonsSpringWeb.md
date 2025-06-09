# 📘 [EnableOpenCommonsSpringWeb](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/EnableOpenCommonsSpringWeb.java)

"Open-Commons Spring Web" 패키지에서 제공하는 기능을 활성화 시키는 어노테이션입니다.\
기본적으로 META-INF/spring.factories 파일에 작성된 Configuration 클래스들을 처리합니다.

> **2025년 6월 9일 기준 'META-INF/spring.factories' 파일 내용.**
``` properteis
open.commons.spring.web.autoconfigure.EnableOpenCommonsSpringWeb=\
  open.commons.spring.web.autoconfigure.configuration.AuthorizedResourcesConfiguration,\
  open.commons.spring.web.autoconfigure.configuration.GlobalServletConfiguration  
```
> **Configuration 클래스 바로가기**
- [AuthorizedResourcesConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autocofigure/configuration/AuthorizedResourcesConfiguration.java)
- [GlobalServletConfiguration  ](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autocofigure/configuration/GlobalServletConfiguration.java)

## 🔢 Auto Configuration 제외
포함되어 있는 'auto configuration'을 제외하고 싶은 경우, exclude() 속성을 이용하여 제외시킬 수 있습니다.
> **예제코드**
``` java
@ComponentScan(basePackageClasses = { ApplicationMain.class, BasePackageMarker.class })
@ServletComponentScan
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class, ErrorMvcAutoConfiguration.class })
@EnableAsync
@EnableWebSecurity
@EnableOpenCommonsSpringWeb(exclude = { GlobalServletConfiguration.class })
public class ApplicationMain {

    public static final Logger logger = LoggerFactory.getLogger(ApplicationMain.class);

    public ApplicationMain() {
    }

    public static void main(String[] args) {

        SpringApplication app = new SpringApplication(ApplicationMain.class);

        app.addListeners(new SpringApplicationListener() {

            /**
             * @since 2025. 2. 3.
             * @author Park_Jun_Hong (jhpark@ymtech.co.kr)
             *
             * @see open.commons.spring.web.listener.SpringApplicationListener#onApplicationReadyEvent(org.springframework.boot.context.event.ApplicationReadyEvent)
             */
            @Override
            public void onApplicationReadyEvent(ApplicationReadyEvent event) {
                logger.info(" * * * * * Ready to serve");
            }

            /**
             * @since 2025. 2. 3.
             * @author Park_Jun_Hong (jhpark@ymtech.co.kr)
             *
             * @see open.commons.spring.web.listener.SpringApplicationListener#onServletWebServerInitializedEvent(org.springframework.boot.web.servlet.context.ServletWebServerInitializedEvent)
             */
            @Override
            public void onServletWebServerInitializedEvent(ServletWebServerInitializedEvent event) {
                logger.info(" * * * * * 'Web Server' Started. port={}", event.getWebServer().getPort());
            }
        });

        app.run(args);

        logger.info("[ R U N ] * * * * *");
    }
}
```
## 🔢 지원설정 (2025/06/09 기준)

현재 지원하는 자동설정은 다음과 같습니다.

- [권한에 따른 자원 접근 제어](https://github.com/open-commons/open-commons-spring-web/wiki/Access-Control-to-Authorized-Resources)
- [전역 예외처리](https://github.com/open-commons/open-commons-spring-web/wiki/Bindng-for-Exception-and-HttpStatus)
- [사용자 정의 Handler Interceptor](https://github.com/open-commons/open-commons-spring-web/wiki/User-Defined-HandlerInterceptor)

