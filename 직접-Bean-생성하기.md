## Bean과 Converter 자동등록을 위한 Bean 생성 메소드를 이용한다.

예제코드)\
_RestTemplate에 사용될 ClientHttpRequestFactory 정보 설정_
```java
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;
import org.springframework.http.client.ClientHttpRequestFactory;
import org.springframework.web.client.RestTemplate;

import open.commons.spring.web.resources.RestTemplateRequestFactoryResource;

@Configuration
public class ExampleConfiguration{
    @Bean
    @Primary
    @ConfigurationProperties("open-commons.spring.web.resttemplate.requestfactory")
    public RestTemplateRequestFactoryResource getRestTemplateRequestFactoryResource() {
        return new RestTemplateRequestFactoryResource();
    }
}
```

_xxx.xxx.xxx.SpringExampleApplication.Java 파일_
``` java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;
import org.springframework.context.annotation.Bean;
import org.springframework.http.client.HttpComponentsClientHttpRequestFactory;
import org.springframework.web.client.RestTemplate;

import open.commons.spring.web.config.CustomWebMvcConfigurer;
import open.commons.spring.web.resources.RestTemplateRequestFactoryResource;

@ServletComponentScan
@SpringBootApplication
public class SpringExampleApplication {

    /** RestTemplate ClientHttpRequestFactory 설정 정보 */
    @Autowired
    private RestTemplateRequestFactoryResource reqFactoryResource;

    @Bean
    public RestTemplate getRestTemplate() {
        HttpComponentsClientHttpRequestFactory reqFactory = new HttpComponentsClientHttpRequestFactory();
        reqFactory.setBufferRequestBody(reqFactoryResource.isBufferRequestBody());
        reqFactory.setConnectionRequestTimeout(reqFactoryResource.getConnectionRequestTimeout());
        reqFactory.setConnectTimeout(reqFactoryResource.getConnectionTimeout());
        reqFactory.setReadTimeout(reqFactoryResource.getReadTimeout());

        return new RestTemplate(reqFactory);
    }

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