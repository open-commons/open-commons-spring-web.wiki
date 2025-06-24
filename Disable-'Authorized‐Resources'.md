# 📘 Lv.1
## 🔢 Lv.2
### 📋 Lv.3

# 📘 목적
이번 내용은 [데이터 필드 접근권한](https://github.com/open-commons/open-commons-spring-web/wiki/Access-Control-to-Authorized-Resources#-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%95%84%EB%93%9C-%EC%A0%91%EA%B7%BC%EA%B6%8C%ED%95%9C-authorizedobject--authorizedfield) 및 [데이터 필드 접근권한 확장 (메타설정)](https://github.com/open-commons/open-commons-spring-web/wiki/Access-Control-to-Authorized-Resources#-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%95%84%EB%93%9C-%EC%A0%91%EA%B7%BC%EA%B6%8C%ED%95%9C-%ED%99%95%EC%9E%A5-%EB%A9%94%ED%83%80%EC%84%A4%EC%A0%95)을 통해서 외부로 제공되는 데이터에 대해서 보안을 적용하는 설정(이하 Authorized-Resources)을 Http 요청별로 일시적으로 해제하는 기능을 다룹니다. 이를 통해서 기본적으로 민감한 데이터에 대해서 보안을 적용하고, 요청별로 해제함으로써 보다 유연한 데이터 제공기능을 지원합니다.

# 📘 설계
[Authorized-Resources](https://github.com/open-commons/open-commons-spring-web/wiki/Access-Control-to-Authorized-Resources)는 [AuthorizedObject]()와 [AuthorizedField]() 어노테이션을 데이터 유형(class) 및 데이터 필드(field)에 선언을 함으로써 평문 데이터의 제공이 아니라 변형된 형태의 데이터를 제공합니다.\
[Authorized-Resources](https://github.com/open-commons/open-commons-spring-web/wiki/Access-Control-to-Authorized-Resources)를 일시적으로 해제하는 방법은 Http 요청시 헤더에 `'X-Disable-Authorized-Resources': 'true'` 를 추가하는 것입니다.\
Http 요청을 처리하는 [AuthorizedResourceFilter](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/servlet/filter/AuthorizedResourceFilter.java) 에서 헤더에 `X-Disable-Authorized-Resources` 이 존재여부와 설정값이 `true`인 겻을 확인하면, [IAuthorizedResourceAuthenticationPause](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IAuthorizedResourceAuthenticationPause.java#L38)를 구현한 Bean 객체를 통해서 허용여부를 결정합니다. 허용이 결정되는 경우, [AuthorizedResourceContext](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/thread/AuthorizedResourceContext.java)이 `public static void setDisableAuthentication()` 메소드를 통해서 '일시해제 상태'를 설정합니다.
이후 Http 요청에 대한 데이터의 serialize를 담당하는 [AuthorizedObjectJackson2HttpMessageConverter](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/jackson/AuthorizedObjectJackson2HttpMessageConverter.java) 의 `private ObjectMapper resolveMapper(Object, Class<?>, MediaType)` 메소드 내부에서 [AuthorizedResourceContext](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/thread/AuthorizedResourceContext.java)의 `public static boolean isDisableAuthentication()` 메소드 값을 확인해서 'Authorized-Resource'를 처리하는 [ObjectMapper](https://github.com/FasterXML/jackson-databind/blob/2.x/src/main/java/com/fasterxml/jackson/databind/ObjectMapper.java)[^1]가 아닌 [ObjectMapper](https://github.com/FasterXML/jackson-databind/blob/2.x/src/main/java/com/fasterxml/jackson/databind/ObjectMapper.java)를 제공함으로써 평문 데이터를 제공하게 됩니다.

[^1]: ObjectMapper에 [AuthorizedFieldSerializerModifier](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/jackson/AuthorizedFieldSerializerModifier.java)와 [AuthorizedFieldSerializer](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/jackson/AuthorizedFieldSerializer.java)를 module로 적용함.
``` java
 @Bean(BEAN_QUALIFIER_AUTHORIZED_OBJECT_MAPPER)
    @ConditionalOnBean(value = { IFieldAccessAuthorityProvider.class, IUnauthorizedFieldHandler.class })
    ObjectMapper authorizedObjectMapper(ApplicationContext context, @NotNull IAuthorizedResourcesMetadata authorizedResourcesMetadata,
            @NotNull IObjectMapperDecorationConsolidator objectMapperConsolidator) {
        // #1. ObjectMapper 생성
        ObjectMapper mapper = Jackson2ObjectMapperBuilder.json().build();
        // #2. AuthorizedObject 처리 모듈 등록
        SimpleModule module = new SimpleModule();
        module.setSerializerModifier(new AuthorizedFieldSerializerModifier(context, authorizedResourcesMetadata));
        mapper.registerModule(module);
        // #3. 사용자 모듈 등록
        objectMapperConsolidator.configureFeature(mapper);

        logger.info("[authorized-resources] authorized-object-mapper={}", mapper);

        return mapper;
    }
```

