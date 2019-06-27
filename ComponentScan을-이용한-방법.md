## @ComponentScan 어노테이션을 사용하여 패키지를 등록한다.

예) _xxx.xxx.xxx.SpringExampleApplication.Java 파일_
``` java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.http.client.HttpComponentsClientHttpRequestFactory;
import org.springframework.web.client.RestTemplate;

import open.commons.spring.web.config.CustomWebMvcConfigurer;
import open.commons.spring.web.resources.RestTemplateRequestFactoryResource;

@ServletComponentScan
@ComponentScan(basePackages = { "{your-own-bean-packages}", "open.commons.spring.web" })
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

    public static void main(String[] args) {    
        SpringApplication app = new SpringApplication(SpringExampleApplication.class);
        app.run(args);
    }
}
```