# 📘 개요
REST API 서비스와 연동하는 기능을 개발하는데 있어서, 일원화된 방식으로 REST API 정보를 기술하고 처리하는 기능을 지원합니다.

## 🔢 구성
REST API 정보를 기술하는 클래스와 이러한 정보를 처리하여 실제 REST API 서비스와 연동하는 클래스로 이루어집니다.

### 📋 REST API 모델
REST API는 아래 `yaml 형식`을 참조해서 기술합니다.
``` yaml
your-service:
  - 
    # string: API 식별정보
    id: {식별정보}
    # string: API 설명
    title: {설명}
    # string: Http 메소드 ( GET | POST | PUT | PATCH | DELETE | HEAD | CONNECT | OPTIONS | TRACE )
    method: {Http Method}
    # string: API Endpoint
    path: {URL PATH}     
    # array of string: 헤더 목록
    headers:
      - "Content-Type: application/json"
    queries:
      - 
        # string: 파라미터 이름
        name: {파라미터 이름}
        # boolean, ( true | false ): 필수 여부
        required: {필수 여부}
```

`yaml 형식'에 따라 기술된 REST API 정보는 [IdBasedRestApiDecl](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/IdBasedRestApiDecl.java) 클래스와 연결되어 처리됩니다.
``` java
// IdBasedRestApiDecl 클래스 setter 메소드 
public class IdBasedRestApiDecl {

    ...
    
    setHeaders(List<String>) { ... }
    setId(String) { ... }
    setMethod(HttpMethod) { ... }
    setPath(String) { ... }
    setQueries(List<QueryParam>) { ... }
    setTitle(String) { ... }
    
}
```

`yaml 형식`에 맞게 기술된 정보를 [IdBasedRestApiDecl](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/IdBasedRestApiDecl.java)로 로딩하여 [@Configuration](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Configuration.java) 클래스에서 [@Bean](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/context/annotation/Bean.java)으로 제공해야 합니다.\
아래 예시코드에서처럼 서로 다른 그룹 또는 카테고리의 API(`QUALIFIER_REST_API_1`, `QUALIFIER_REST_API_2`)를 하나의 형태(`BEAN_QUALIFIER_REST_API`)로 제공할 수도 있습니다.
``` java
// @Configuration 클래스 예시
@Configuration
public class YourRestApiConfig {

    /** ETRI 벡앤드 REST API 정보 */
    public static final String BEAN_QUALIFIER_REST_API = "...";

    // -*- begin: REST API 세부정보 -*-
    /** REST API 1 */
    public static final String QUALIFIER_REST_API_1 = "...";
    /** REST API 2 */
    public static final String QUALIFIER_REST_API_2 = "...";
    // -*- end: REST API 세부정보 -*-

    // -*- begin: REST API 세부정보 항목이름 -*-
    /** REST API 1 */
    public static final String PROPERTY_REST_API_1_LOGIN = "your-restapi.api1";
    /** REST API 2 */
    public static final String PROPERTY_REST_API_2_DASHBOARD = "your-restapi.api2";
    // -*- end: REST API 세부정보 -*-

    public YourRestApiConfig() {
    }

    @Bean(name = QUALIFIER_REST_API_1)
    @ConfigurationProperties(value = PROPERTY_REST_API_1)
    public List<IdBasedRestApiDecl> load_1_RestApi() {
        return new ArrayList<>();
    }

    @Bean(name = QUALIFIER_REST_API_2)
    @ConfigurationProperties(value = PROPERTY_REST_API_2)
    public List<IdBasedRestApiDecl> load_2_RestApi() {
        return new ArrayList<>();
    }
	
    @Bean(name = BEAN_QUALIFIER_REST_API)
    public List<IdBasedRestApiDecl> loadRestApi( //
            @NotNull @Qualifier(QUALIFIER_REST_API_1) List<IdBasedRestApiDecl> api1//
            , @NotNull @Qualifier(QUALIFIER_REST_API_2) List<IdBasedRestApiDecl> api2//
    ) {

        List<IdBasedRestApiDecl> apiInfo = Stream.of(api1, api2) //
                .filter(api -> api != null) //
                .flatMap(api -> api.stream()) //
                .collect(Collectors.toList());
        return apiInfo;
    }
}
```
이렇게 제공된 `REST API 정보`는 아래에서 설명할 [IIdBasedRestApiService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/IIdBasedRestApiService.java) 인터페이스를 구현한 [AbstractIdBasedRestApiService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/AbstractIdBasedRestApiService.java) 클래스에 생성자 파라미터로 제공되어집니다.

> [!IMPORTANT]
> 쿼리 파라미터 클래스: [QueryParam](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/QueryParam.java)

### 📋 REST API 연동 기능
REST API 서버와 연동하는 기능은  [IIdBasedRestApiService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/IIdBasedRestApiService.java) 인터페이스를 구현한 [AbstractIdBasedRestApiService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/AbstractIdBasedRestApiService.java) 클래스가 지원을 합니다.\
[IIdBasedRestApiService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/IIdBasedRestApiService.java)는 REST API 서버와 연동하기 위해서 사용하는 파라미터에 따라서 `160여개에 달하는 메소드를 제공`합니다. [AbstractIdBasedRestApiService](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/rest/AbstractIdBasedRestApiService.java)는 이러한 메소드를 모두 구현하여 지원합니다. 제공하는 메소드 유형은 아래와 같습니다. REST API가 제공하는

1. 데이터 유형을 그대로 제공하는 `executeAsRaw(...)` 형태의 메소드들과
2. 연동결과 및 오류를 처리하여 [Result<?>](https://github.com/open-commons/open-commons-core/blob/main/src/main/java/open/commons/core/Result.java)로 형태로 제공하는 `execute(...)` 형태의

메소드들이 존재합니다. 각 메소드 유형은 REST API 서버에 연동하는 정보들의 유/무에 따라서 아래 순서에 맞추어 사용하면 됩니다.

> [!IMPORTANT]
> REST API 서버와 연동하는 파라미터의 순서는 다음과 같습니다.
> | # | 내용 | 타입 | 필수여부 | 비고 |
> |---|---|---|---|---|
> | 1 | id | String | 필수 | REST API 식별정보 |
> | 2 | request body | Object | 선택 | 요청 데이터 |
> | 3 | response type | Class<?> | 필수 | 응답 데이터 유형 (일반) |
> |||[ParameterizedTypeReference<?>](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/core/ParameterizedTypeReference.java) | 필수 | 응답 데이터 유형 (Generic 유형) |
> | 4 | headers | [HttpHeaders](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/http/HttpHeaders.java) | 선택 | 헤더 |
> | 5 | query | [MultiValueMap<String, Object>](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-core/src/main/java/org/springframework/util/MultiValueMap.java) | 선택 | 쿼리 파라미터 |
> | 6 | fragment | String | 선택 | 문서 내 특정 위치 |
> | 7 | onSuccess | Function<[ResponseEntity&lt;?&gt;](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/http/ResponseEntity.java), ?> | 선택 | 성공시 데이터 제공 함수 |
> | 8 | onError | Function<Exception, ?> | 선택 | 오류 발생시 처리 함수 |

REST API 서버와 연동하는 기능은 아래 2개의 클래스가 통신부분의 핵심을 제공합니다.
- [AbstractRestApiClient](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/rest/service/AbstractRestApiClient.java)
- [RestUtils2](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/rest/RestUtils2.java)

REST API 서버의 연결정보는 [AbstractRestApiClient#getBaseUrl()](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/rest/service/AbstractRestApiClient.java#L2736) 메소드를 `overriding`하여 서비스에 맞추어 제공할 수 있습니다.
``` java
// REST API 서버 연동 서비스 예시
public class YourRestApiService extends AbstractIdBasedRestApiService implements IIdBasedRestApiService {

    public EtriBackendRestApiService( //
            @Qualifier(...) @NotNull RestTemplate restTemplate //
            , @Qualifier(...) List<IdBasedRestApiDecl> restApis //
    ) {
        super(restTemplate, restApis);
    }

    @Override
    @NotEmpty
    protected String getBaseUrl() {
        return {your-backend-restapi-server-url};
    }
}
```