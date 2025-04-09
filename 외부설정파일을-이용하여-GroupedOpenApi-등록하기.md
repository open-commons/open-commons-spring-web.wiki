### 목적
GroupedOpenApi 관련 정보를 외부파일에 기록을 함으로써 코드 내에 API 등록을 위한 정적 정보를 배제하고, 사용자 편의성을 증가시키는 것을 목적으로 합니다.

---
### 외부설정파일(application.yml) 작성

``` yaml
open-commons:
  springdoc:
    grouped-open-api:
      # API를 구분하기 위해서 사용하는 값. GroupedOpenApi.group 에 전달되는 값이 아님.
      <group name>:
        # {string}: API Group Name. Swagger UI에서 API 선택창에 보여지는 정보.
        group:
        # {string}: Swagger UI를 통해서 보여지는 정보
        displayName:
        # {array of string}: package 경로 기준으로 등록하는 API 정보
        packagesToScan:
        # {array of string}: package 경로 기준으로 제외하는 API 정보
        packagesToExclude:
        # {array of string}: REST API Path 기준으로 등록하는 API 정보
        pathsToMatch:
        # {array of string}: REST API Path 기준으로 제외하는 API 정보
        pathsToExclude:
        # {array of string}: REST API Header 기준으로 등록하는 API 정보
        headersToMatch:
        # {array of string}: REST API Content-Type 기준으로 등록하는 API 정보
        producesToMatch:
        # {array of string}: REST API 응답 Content-Type 기준으로 등록하는API 정보
        consumesToMatch:
        # {object}: API에 대한 설명으로 공용으로 사용되는 OpenApi 정보를 대체합니다.
        info:
          # {string}
          title:
          # {string}
          description:
          # {string}
          termsOfService: 
          # {object}
          contact:
            # {string}
            name:
            # {string}
            url: 
            # {string}
            email:
            # {hashtable}: 이름만 있고, 작성하지 않은 경우 읽어 들일 때 오류 발생
            extensions:
          # {object}
          license:
            # {string}
            name:
            # {string}
            url:
            # {string}
            identifier:
            # {hashtable}: 이름만 있고, 작성하지 않은 경우 읽어 들일 때 오류 발생
            extensions:
          # {string}
          version:
          # {hashtable}: 이름만 있고, 작성하지 않은 경우 읽어 들일 때 오류 발생
          extensions:
          # {string}
          summary:
        # {object}: 외부 문서 정보
        external-docs:
          # {string}
          description:
          # {string}
          url:
```

---
### GroupedOpenApi 설정 로딩 ([class open.commons.spring.web.oas.OpenApiConfig](https://github.com/open-commons/open-commons-spring-web/blob/0.8.0-SNAPSHOT/src/main/java/open/commons/spring/web/oas/OpenApiConfig.java))
코드 일부
``` java
/*
 * Copyright 2023 Park Jun-Hong_(parkjunhong77@gmail.com)
 * 
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 * 
 *     http://www.apache.org/licenses/LICENSE-2.0
 * 
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

...

package open.commons.spring.web.oas;

import java.util.Map;

import javax.validation.constraints.NotNull;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springdoc.core.GroupedOpenApi;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import open.commons.core.collection.FIFOMap;
import open.commons.core.utils.StringUtils;

import io.swagger.v3.oas.models.ExternalDocumentation;
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;

...

@Configuration(OpenApiConfig.BEAN_QUALIFIER)
public class OpenApiConfig {
    private static Logger logger = LoggerFactory.getLogger(OpenApiConfig.class);

    ...

    public static final String BEAN_QUALIFIER_GROUPED_OPEN_API_PROPERTIES = "open.commons.spring.web.oas.OpenApiConfig#GROUPED_OPEN_API_PROPERTIES";

    ...

    public OpenApiConfig(@Autowired ApplicationContext context) {
        this.context = context;
    }

    ...

    @Bean(BEAN_QUALIFIER_GROUPED_OPEN_API_PROPERTIES)
    @ConfigurationProperties(CONFIGURATION_PROPERTIES_GROUPED_OPEN_API)
    public Map<String, GroupedOpenApiProperties> loadGroupedOpenApiProperties() {
        return new FIFOMap<String, GroupedOpenApiProperties>();
    }

    ...

    public static GroupedOpenApi transform(@NotNull GroupedOpenApiProperties prop, String name) {
        GroupedOpenApi api = GroupedOpenApi.builder()//
                .group(prop.getGroup())//
                .displayName(prop.getDisplayName())//
                .consumesToMatch(prop.getConsumesToMatch())//
                .headersToMatch(prop.getHeadersToMatch())//
                .packagesToExclude(prop.getPackagesToExclude())//
                .packagesToScan(prop.getPackagesToScan())//
                .pathsToExclude(prop.getPathsToExclude())//
                .pathsToMatch(prop.getPathsToMatch())//
                .producesToMatch(prop.getProducesToMatch()) //
                .addOpenApiCustomiser(openapi -> {
                    openapi.setInfo(prop.getInfo());
                    openapi.setExternalDocs(prop.getExternalDocs());
                }) //
                .build();

        if (!StringUtils.isNullOrEmptyString(name)) {
            logger.info("'{}' 를 위한 Grouped Open API가 생성되었습니다.", name);
        }

        return api;
    }
}

```

---
### GroupedOpenApi 등록 예제

"각 GroupedOpenApi 마다 정보를 받아서 사용."

``` java
...

package this.is.your.package.config;

import java.util.Map;

import javax.validation.constraints.NotNull;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springdoc.core.GroupedOpenApi;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import open.commons.spring.web.oas.GroupedOpenApiProperties;
import open.commons.spring.web.oas.OpenApiConfig;

@Configuration
public class GroupedOpenApiConfig {
    private static final String API_NAME_SYSTEM_API = "system-api";
    private static final String API_NAME_OPEN_API = "open-api";

    private Logger logger = LoggerFactory.getLogger(getClass());

    @Bean
    public GroupedOpenApi openApi(@Qualifier(OpenApiConfig.BEAN_QUALIFIER_GROUPED_OPEN_API_PROPERTIES) @NotNull Map<String, GroupedOpenApiProperties> props) {
        GroupedOpenApiProperties prop = props.get(API_NAME_OPEN_API);
        if (prop == null) {
            logger.warn("'{}'를 위한 설정이 존재하지 않습니다.", API_NAME_OPEN_API);
            return null;
        }

        return OpenApiConfig.transform(prop, API_NAME_OPEN_API);
    }

    @Bean
    public GroupedOpenApi systemApi(@Qualifier(OpenApiConfig.BEAN_QUALIFIER_GROUPED_OPEN_API_PROPERTIES) @NotNull Map<String, GroupedOpenApiProperties> props) {
        GroupedOpenApiProperties prop = props.get(API_NAME_SYSTEM_API);
        if (prop == null) {
            logger.warn("'{}'를 위한 설정이 존재하지 않습니다.", API_NAME_SYSTEM_API);
            return null;
        }

        return OpenApiConfig.transform(prop, API_NAME_SYSTEM_API);
    }
}
```

"Bean 생성시 생성자를 통해서 전달받고 사용하는 방법"
``` java
...

package this.is.your.package.config;

import java.util.Map;

import javax.validation.constraints.NotNull;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springdoc.core.GroupedOpenApi;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import open.commons.spring.web.oas.GroupedOpenApiProperties;
import open.commons.spring.web.oas.OpenApiConfig;

@Configuration
public class GroupedOpenApiConfig {
    private static final String API_NAME_SYSTEM_API = "system-api";
    private static final String API_NAME_OPEN_API = "open-api";

    private Logger logger = LoggerFactory.getLogger(getClass());

    private final Map<String, GroupedOpenApiProperties> groupedOpenApiProps;

    public GroupedOpenApiConfig(@Qualifier(OpenApiConfig.BEAN_QUALIFIER_GROUPED_OPEN_API_PROPERTIES) @NotNull Map<String, GroupedOpenApiProperties> groupedOpenApiProps) {
        if( groupedOpenApiProps == null ) {
          groupedOpenApiProps = new HashMap<>();
        }
        this.groupedOpenApiProps = groupedOpenApiProps;
    }

    @Bean
    public GroupedOpenApi openApi() {
        GroupedOpenApiProperties prop = this.groupedOpenApiProps.get(API_NAME_OPEN_API);
        if (prop == null) {
            logger.warn("'{}'를 위한 설정이 존재하지 않습니다.", API_NAME_OPEN_API);
            return null;
        }

        return OpenApiConfig.transform(prop, API_NAME_OPEN_API);
    }

    @Bean
    public GroupedOpenApi systemApi() {
        GroupedOpenApiProperties prop = this.groupedOpenApiProps.get(API_NAME_SYSTEM_API);
        if (prop == null) {
            logger.warn("'{}'를 위한 설정이 존재하지 않습니다.", API_NAME_SYSTEM_API);
            return null;
        }

        return OpenApiConfig.transform(prop, API_NAME_SYSTEM_API);
    }
}

```

---
### 관련 클래스
\- [class open.commons.spring.web.oas.GroupedOpenApiProperties](https://github.com/open-commons/open-commons-spring-web/blob/0.8.0-SNAPSHOT/src/main/java/open/commons/spring/web/oas/GroupedOpenApiProperties.java) <br>
org.springdoc.core.GroupedOpenApi (springdoc-openapi-common-1.7.0) 클래스를 지원합니다.
