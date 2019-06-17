## HOWTO (spring-boot)

**1. @ComponentScan 사용하기**\
@ComponentScan 어노테이션을 사용하여 패키지를 등록한다.

``` java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;
import org.springframework.context.annotation.ComponentScan;

import open.commons.spring5.config.CustomEnumRegister;

@ServletComponentScan
@ComponentScan(basePackages = { "{your-own-bean-packages}", "open.commons.spring.web" })
@SpringBootApplication
public class SpringExampleApplication {

    public static void main(String[] args) {
    
        SpringApplication app = new SpringApplication(SpringExampleApplication.class);
        app.run(args);
    }
}
```

**2. 직접 빈 생성하기**\
패키지 정보를 제공하는 Bean과 Converter 자동등록을 위한 Bean을 생성한다.

``` java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;
import org.springframework.context.annotation.Bean;

import open.commons.spring5.config.CustomEnumRegister;

@ServletComponentScan
@SpringBootApplication
public class SpringExampleApplication {
    /** 패키지 정보를 제공하는 Bean 생성 */
    @Bean
    @ConfigurationProperties(CustomWebMvcConfigurer.APPLICATION_PROPERTIES_PREFIX)
    public EnumPackages getEnumPackages() {
        return new EnumPackages();
    }

    /** Converter 자동 등록을 위한 Bean 생성 */
    @Bean
    public CustomWebMvcConfigurer getCustomWebMvcConfigurer() {
        return new CustomWebMvcConfigurer();
    }

    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(SpringExampleApplication.class);
        app.run(args);
    }
}
```