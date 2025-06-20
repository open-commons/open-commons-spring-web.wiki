# 📘 목적
이번 내용은 자원(REST API, 기능, 데이터)에 대한 접근(또는 사용) 권한을 제어하는 기능을 라이브러리 형태로 제공하는 내용을 다룹니다.
이를 통해서 보안 관련 기능을 개발하는데 있어 일괄적인 방법을 사용하고, 이를 통해 기능개선 및 유지보수를 보다 용이하게 할 수 있기를 기대합니다.

# 📘설계
자원(REST API, 기능, 데이터) 유형별로 제어방식, 적용대상, 제어대상을 정의하고, [@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java) 기능을 통해 구현되었습니다.

## 🔢 개념
자원(REST API, 기능, 데이터) 유형에 따라서 접근제어에 대한 방식을 다르게 적용합니다.

- REST API ([Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html))
  - 방식: HTTP 메소드 + URL 조합 
  - 적용: [@Controller](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Controller.java), [@RestController](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RestController.java)
  - 제어: 메소드
- 기능 ([Method](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Method.html))
  - 방식: 권한 조합. SpringSecurity의 ROLE_XXX 형태 및 기타
  - 적용: [@Controller](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Controller.java), [@RestController](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RestController.java), [@Service](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Service.java) , [@Repository](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Repository.java) , [@Component](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Component.java)
  - 제어: 메소드
- 데이터 ([Field](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Field.html))
  - 방식: 데이터 유형정보(<code>{Object}.class.toString()</code>), 필드이름 (<code>Field.getName()</code>)
  - 적용: [@Controller](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Controller.java) 또는 [@RestController](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RestController.java)
  - 제어: REST API 메소드 반환 데이터

## 🔢 어노테이션
유형별로 어노테이션을 정의하고, [@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java) 기능을 통해 처리합니다.

- REST API 제어 ([바로가기](#-rest-api-접근권한-authorizedrequest))
  - 설정: 클래스 및 메소드
    - 클래스: REST API 기능을 제공하는 모든 Public 메소드에 일괄적용
    - 메소드: 메소드별 적용 (클래스에도 적용된 경우 메소드 설정이 우선시 됨)
  - 관련 어노테이션: [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedRequest.java)
- 기능 제어  ([바로가기](#-메소드-접근권한-authorizedmethod))
  - 설정: 클래스 및 메소드
    - 클래스: Public 메소드에 일괄 적용
    - 메소드: 메소드별 적용 (클래스에도 적용된 경우 메소드 설정이 우선시 됨)
  - 관련 어노테이션: [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedMethod.java)
- 데이터 제어 ([바로가기](#-데이터-필드-접근권한-authorizedobject--authorizedfield))
  - 설정: 데이터 유형 및 필드
    - 유형: 데이터 유형에 선언함으로써 모든 필드에 대해서 일괄 적용.
    - 필드: 각 필드별로 데이터 처리를 별도로 선언.
  - 관련 어노테이션: [@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java), [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)
- 데이터 제어 확장([바로가기](#-데이터-필드-접근권한-확장-메타설정))
  - 설정: 데이터 유형 및 필드
    - 유형: 데이터 유형에 선언함으로써 모든 필드에 대해서 일괄 적용.
    - 필드: 각 필드별로 데이터 처리를 별도로 선언.
  - 관련 기능: '외부설정 (예: applicatio.yml 등)'에 접근권한을 설정하고 이를 처리함.

# 📘개발
각 어노테이션을 사용하는 방법과 권한제어 기능을 제공하는 내용을 다룹니다.

## 🔢 권한 설정
### 📋 REST API 접근권한 ([@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedRequest.java))
[@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedRequest.java)는 클래스와 메소드에 선언할 수 있으며, **클래스와 메소드에 모두 선언된 경우 메소드에 선언된 내용을 적용**합니다.\
단, 메소드에는 반드시 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java)이 선언되어야 적용이 됩니다.

URL 처리는 클래스에 선언된 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java) 어노테이션의 value() (또는 path()) 정보와 각 메소드에 선언된 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java)
 어노테이션 및 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java) 어노테이션의 method() 확장 어노테이션([@DeleteMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/DeleteMapping.java), [@GetMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/GetMapping.java), [@PatchMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/PatchMapping.java), [@PostMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/PostMapping.java), [@PutMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/PutMapping.java))의 value() (또는 path()) 값이 합쳐진 정보와 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java)#method() 정보를 이용하여 사용자가 제공하는 권한서비스를 통하여 접근을 제한합니다.

1. 클래스 선언
클래스에만 [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedRequest.java)가 선언되었기 때문에, getInfo(HttpServletRequest, HttpServletResponse, String) 및 getInfo(HttpServletRequest, HttpServletResponse) 2개 메소드에 접근제한이 적용됩니다. 

- 권한서비스에 전달되는 정보
  - getInfo(HttpServletRequest, HttpServletResponse, String): [RequestMethod](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMethod.java).GET, /my/info
  - getInfo(HttpServletRequest, HttpServletResponse): [RequestMethod](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMethod.java).GET, /my/info/{id}

``` java
@RestController
@RequestMapping("/my")
@AuthorizedRequest( authorityBean = UrlAuthorityProvider.BEAN_QUALIFIER )
public class MyController {
  ...
  @GetMapping(path = "/info", produces = MediaType.APPLICATION_JSON_VALUE)
  public ResponseEntity<Result<List<Info>>> getInfos(HttpServletRequest request, HttpServletResponse response) {
    ...
    return null;
  }

  @GetMapping(path = "/info/{id}", produces = MediaType.APPLICATION_JSON_VALUE)
  public ResponseEntity<Result<Info>> getInfo(HttpServletRequest request, HttpServletResponse response, @PathVariable("id") @NotEmpty String id) {
    ...
    return null;
  }
}
```

2. 메소드 선언\
getInfo(HttpServletRequest, HttpServletResponse)에만 [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedRequest.java)가 선언되었기 때문에, getInfo(HttpServletRequest, HttpServletResponse, String) 메소드는 접근제한을 적용받지 않습니다.

- 권한서비스에 전달되는 정보
  - getInfo(HttpServletRequest, HttpServletResponse): [RequestMethod](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMethod.java).GET, /my/info/{id}

``` java
@RestController
@RequestMapping("/my")
public class MyController {
  ...
  @GetMapping(path = "/info", produces = MediaType.APPLICATION_JSON_VALUE)
  public ResponseEntity<Result<List<Info>>> getInfos(HttpServletRequest request, HttpServletResponse response) {
    ...
    return null;
  }

  @GetMapping(path = "/info/{id}", produces = MediaType.APPLICATION_JSON_VALUE)
  @AuthorizedRequest( authorityBean = UrlAuthorityProvider.BEAN_QUALIFIER )
  public ResponseEntity<Result<Info>> getInfo(HttpServletRequest request, HttpServletResponse response, @PathVariable("id") @NotEmpty String id) {
    ...
    return null;
  }
}
```

> [!IMPORTANT]
> 사용자 권한을 기반으로 접근을 제한하기 위해서는 [IRequestAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IRequestAccessAuthorityProvider.java)을 구현해야 하고,\
해당 Bean 이름을 아래와 같이 설정해야 합니다.
> ``` java 
> @AuthroizedRequest( authorityBean = "{사용자 정의 Bean 이름}") 
> ```

### 📋 메소드 접근권한 ([@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedMethod.java))
@AuthorizedMethod는 클래스와 메소드에 선언할 수 있으며, **클래스와 메소드에 모두 선언된 경우 메소드에 선언된 내용을 적용**합니다.

1. 클래스 선언\
사용자가 **\"ROLE_ADMIN\"** 또는 **\"ROLE_USER\"** 권한을 가지고 있는 경우, getInfo(HttpServletRequest, HttpServletResponse, String), getInfo(HttpServletRequest, HttpServletResponse) 2개의 메소드에 대해서 접근을 할 수 있습니다.
``` java
@RestController
@RequestMapping("/my")
@AuthorizedMethod ( roles = { "ROLE_ADMIN", "ROLE_USER" }, op = Operator.OR, authorityBean = InfoAuthorityProvider.BEAN_QUALIFIER )
public class MyController {
  ...
  @GetMapping(path = "/info", produces = MediaType.APPLICATION_JSON_VALUE)
  public ResponseEntity<Result<List<Info>>> getInfos(HttpServletRequest request, HttpServletResponse response) {
    ...
    return null;
  }

  @GetMapping(path = "/info/{id}", produces = MediaType.APPLICATION_JSON_VALUE)
  public ResponseEntity<Result<Info>> getInfo(HttpServletRequest request, HttpServletResponse response, @PathVariable("id") @NotEmpty String id) {
    ...
    return null;
  }
}
```
2. 메소드 선언\
getInfo(HttpServletRequest, HttpServletResponse, String) 메소드를 접근하기 위해서는 사용자는 **\"ROLE_ADMIN\"** 권한을 가져야 하고,\
getInfo(HttpServletRequest, HttpServletResponse) 메소드를 접근하기 위해서는 **"ROLE_ADMIN\"** 또는 **\"ROLE_USER\"** 권한을 가져야 합니다.
``` java
@Service
public class MyService {
  ...
  @AuthorizedMethod ( roles = { "ROLE_ADMIN"}, op = Operator.OR, authorityBean = InfoAuthorityProvider.BEAN_QUALIFIER )
  public Result<List<Info>> getInfo() {
    ...
    return null;
  }

  @AuthorizedMethod ( roles = { "ROLE_ADMIN", "ROLE_USER" }, op = Operator.OR, authorityBean = InfoAuthorityProvider.BEAN_QUALIFIER )
  public Result<Info> getInfo(@NotEmpty String id) {
    ...
    return null;
  }
}
```
3. 클래스 + 메소드 선언\
클래스에 선언된 정보에 따라서 getInfo(HttpServletRequest, HttpServletResponse, String), getInfo(HttpServletRequest, HttpServletResponse)에 접근하기 위해서는 사용자는 **\"ROLE_ADMIN\"** 권한이 있어야 합니다.
그런데 getInfo(HttpServletRequest, HttpServletResponse)의 메소드에 [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedMethod.java) 어노테이션이 별도로 선언되었기 때문에,\
getInfo(HttpServletRequest, HttpServletResponse) 메소드에 대한 접근은 **"ROLE_ADMIN\"** 뿐만 아니라 **\"ROLE_USER\"** 권한도 가능합니다.
``` java
@Service
@AuthorizedMethod ( roles = { "ROLE_ADMIN" }, op = Operator.OR, authorityBean = InfoAuthorityProvider.BEAN_QUALIFIER )
public class MyService{
  ...
  public Result<List<Info>> getInfos() {
    ...
    return null;
  }

  @AuthorizedMethod ( roles = { "ROLE_ADMIN", "ROLE_USER" }, op = Operator.OR, authorityBean = InfoAuthorityProvider.BEAN_QUALIFIER )
  public Result<Info> getInfo(@NotEmpty String id) {
    ...
    return null;
  }
}
```
> [!IMPORTANT]
> 사용자 권한을 기반으로 접근을 제한하기 위해서는 [IMethodAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IMethodAccessAuthorityProvider.java)을 구현해야 하고,\
해당 Bean 이름을 아래와 같이 설정해야 합니다.
> ``` java 
> @AuthroizedMethod( authorityBean = "{사용자 정의 Bean 이름}") 
> ```

### 📋 데이터 필드 접근권한 ([@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java) + [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java))
[@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java)는 데이터 유형에 설정할 수 있으며, 이를 통해서 해당 객체가 **권한제어 대상**이라는 것을 적용하고, 데이터에 대한 접근제어는 [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)를 통해서 이루어집니다.

[@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java)과 [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)는 같은 항목을 같습니다.\
같은 항목이 2개의 어노테이션에 설정이 되어 있는 경우, [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)에 설정된 값을 사용합니다.

``` java
public @interface AuthorizedObject {

    /**
     * 접근권한을 검증하는 Bean 정보를 설정합니다. <br>
     * 설정되는 Bean은 반드시 {@link IFieldAccessAuthorityProvider}를 구현해야 합니다.
     *
     * @see IFieldAccessAuthorityProvider
     */
    String authorityBean() default "";

    ...

    /**
     * 권한제어 기능을 제공하는 Bean 이름(식별정보)을 설정합니다. <br>
     * 설정되는 Bean은 반드시 {@link IUnauthorizedFieldHandler}를 구현해야 합니다.
     */
    String fieldHandleBean() default "";
}

public @interface AuthorizedField {

    /**
     * 접근권한을 검증하는 Bean 정보를 설정합니다. <br>
     * 설정되는 Bean은 반드시 {@link IFieldAccessAuthorityProvider}를 구현해야 합니다.
     *
     * @see IFieldAccessAuthorityProvider
     */
    String authorityBean() default "";

    ...

    /**
     * 권한제어 기능을 제공하는 Bean 이름(식별정보)을 설정합니다. <br>
     * 설정되는 Bean은 반드시 {@link IUnauthorizedFieldHandler}를 구현해야 합니다.
     */
    String fieldHandleBean() default "";

    /**
     * 데이터 처리 방식 <br>
     * 데이터 유형(class)와 필드(field)에 값에 따라 {@link #authorityBean()}의 결과를 이용하지 않고, 강제적으로 처리 방식을 설정할 때 이용합니다.
     */
    int handleType() default NO_ASSINGED_HANDLE_TYPE;
}
```

> [!Important]
> [AuthorizedField#handleType()](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)의 값이 설정된 경우  [IFieldAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IFieldAccessAuthorityProvider.java)를 거치지 않고 바로 설정된 값이 [IUnauthorizedFieldHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IUnauthorizedFieldHandler.java)에 전달됩니다.


1. [@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java) 선언\
[@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java)가 선언되었고, 권한소유판단 기능을 제공하는 서비스와 권한제어처리 기능을 제공하는 서비스가 설정되었습니다.

- 권한소유판단 서비스 선언: authorityBean = AuthorizedFieldProvider.BEAN_QUALIFIER
- 권한제어처리 서비스 선언: fieldHandleBean = UnauthorizedFieldHandler.BEAN_QUALIFIER

``` java
@AuthorizedObject(authorityBean = AuthorizedFieldProvider.BEAN_QUALIFIER, fieldHandleBean = UnauthorizedFieldHandler.BEAN_QUALIFIER)
public class UserResponseDTO {
  private String id;
  private String title;
  @AuthorizedField
  private String email;

  ...
}
```

2. [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java) 필드\
UserResponseDTO 클래스의 <code>email</code> 필드에 [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)가 선언되어 있어서, 해당 필드는 권한에 따라 데이터가 처리됩니다.

- 데이터 처리
  - email: [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java) (authorityBean = AuthorizedFieldProvider.BEAN_QUALIFIER) 에 따라서 Bean 이름이 **AuthorizedFieldProvider.BEAN_QUALIFIER** 인 컴포넌트에 의해서 권한소유를 판단합니다.\
그리고 만약에 접근권한이 없는 경우 UserResponseDTO에 선언된 @AuthorizedObject(authorityBean = AuthorizedFieldProvider.BEAN_QUALIFIER, fieldHandleBean = UnauthorizedFieldHandler.BEAN_QUALIFIER)에 따라서 Bean 이름이 **UnauthorizedFieldHandler.BEAN_QUALIFIER**인 컴포넌트에 의해서 처리가 됩니다.

``` java
@AuthorizedObject(authorityBean = AuthorizedFieldProvider.BEAN_QUALIFIER, fieldHandleBean = UnauthorizedFieldHandler.BEAN_QUALIFIER)
public class UserResponseDTO {

  private String id;
  private String title;
  @AuthorizedField(authorityBean = AuthorizedFieldProvider.BEAN_QUALIFIER)
  private String email;
  
  ...
}
```
> [!IMPORTANT]
> 사용자 권한을 기반으로 접근을 제한하기 위해서는 [IFieldAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IFieldAccessAuthorityProvider.java)을 구현해야 하고,\
해당 Bean 이름을 아래와 같이 설정해야 합니다.
> ``` java 
> @AuthroizedField( authorityBean = "{사용자 정의 Bean 이름}") 
> ```

> [!IMPORTANT]
> 응답데이터 처리는 [IUnauthorizedFieldHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IUnauthorizedFieldHandler.java)를 구현한 Bean을 아래와 같이 설정합니다.
> ``` java
> @AuthoirzedObject( fieldHandleBean= "{사용자 정의 Bean 이름}")
> ```

### 📋 데이터 필드 접근권한 확장 (메타설정)
신규 클래스에 대해서는 [@AuthorizedObject](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedObject.java), [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/AuthorizedField.java)를 이용해서 데이터 필드에 대한 접근권한을 설정할 수 있습니다.\
그러나 기존에 있던 클래스에 대해서는 데이터 접근권한을 적용하는데 어려움이 있어, 이를 해소하기 위해서 springboot 응용프로그램의 설정파일(application.yml, application.properties, 등)이나 메타클래스를 이용하여 기술함으로써 동일한 기능을 지원합니다.

**파일 설정**\
[메타설정 정의]\
`open-commons.application.authorized-resources`

[메타설정 속성]\
'authorizedObjectMetadata' 이름으로 '외부설정이름' 하위에 작성을 합니다.

``` yaml
open-commons:
  application:
    authorized-object-metadata:
      -
        type: {string: Class Full Qualified Name}
        authorityBean: {string:Bean Name}
        fieldHandleBean: {string:Bean Name}
        fields:
          - 
            name: {string:Field Name}
            authorityBean: {string:Bean Name}
            fieldHandleBean: {string:Bean Name}
            handleType: {number:Data Handle Type}
```

|속성|데이터 유형|설명|비고|
|---|---|---|---|
| Full Qualified Name | string | 클래스 전체 경로|예) kr.co.company.dto.UserDTO|
| Bean Name | string |  Bean 이름 | 일반적인 문자열을 사용할 수 있으며, 소스코드 내의 변수를 사용할 경우 'classpath:'를 이용하여 양식에 맞추어 작성.<br/>일반적인 방법으로 정의) defaultMemberService<br/>classpath를 이용하여 정의) classpath:kr.co.company.service.impl.MemberService.BEAN_QUALIFIER<br/>-                         kr.co.company.service.impl.MemberService 클래스의 public static 변수인 BEAN_QUALIFIER 값을 Bean 이름으로 사용.|
| Data Handle Type | number | 데이터 처리 방식 | 처리 로직에서 숫자값으로 정의했기 때문에, 처리 방식에 따라 서로 다른 값을 적용 |

**메타설정(application.yml) 예시**
``` yaml
open-commons:
  application:
    authorized-object-metadata:
      -
        type: kr.co.ymtech.gis.controller.v1.system.dto.AbstractUserDTO
        authorityBean: 
        fieldHandleBean: 
        fields:
          - 
            name: id
            authorityBean: classpath:open.commons.spring.web.beans.authority.forced.ForcedUnintelligibleJudge.BEAN_QUALIFIER
            fieldHandleBean: open.commons.spring.web.beans.authority.forced.ForcedUnintelligibleHandler
            handleType: 9
```
**`{Bean Name}` 설명**
- `authorizedObjectMetadata[0].fieids[0].authorityBean`: 'classpath:'로 시작하는 정보를 설정했기 때문에, Bean 이름은 `open.commons.spring.web.beans.authority.forced.ForcedUnintelligibleJudge` 클래스의 `BEAN_QUALIFIER 변수에 정의된 값
- `authorizedObjectMetadata[0].fieids[0].fieldHandleBean`: 일반적인 문자열을 설정했기 때문에, Bean 이름은 'open.commons.spring.web.beans.authority.forced.ForcedUnintelligibleHandler'

'classpath:' 형식으로 `{Bean Name}`을 설정하는 경우 코드에서 `{Bean Name}` 이 변경되더라도 해당 변수의 값을 사용하기 때문에 '외부설정 파일'을 내용을 변경하지 않아도 됩니다.

**클래스 설정**
아래 코드는 3가지가 모두 동일하게 동작하는 코드입니다.

> 직접 생성
``` java
@Configuration
public class AuthorizedObjectConfiguration {
    @Bean
    AuthorizedObjectMetadata processSystemDTO() {

        AuthorizedMetadataBuilder.Builder builder = AuthorizedMetadataBuilder.builder();

        AuthorizedObjectMetadata meta = builder.object()//
                .type(AbstractUserDTO.class).fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                .field(b -> b //
                        .name("id") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .build();

        return meta;
    }

    @Bean
    AuthorizedObjectMetadata processGrafanaResonseDTO() {

        AuthorizedMetadataBuilder.Builder builder = AuthorizedMetadataBuilder.builder();

        AuthorizedObjectMetadata meta = builder.object()//
                .type(GrafanaResponseDTO.class).fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                .field(b -> b //
                        .name("userId") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .field(b -> b //
                        .name("uuid") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .build();

        return meta;
    }

    @Bean
    AuthorizedObjectMetadata processGrafanaDetailsResponseDTO() {

        AuthorizedMetadataBuilder.Builder builder = AuthorizedMetadataBuilder.builder();

        AuthorizedObjectMetadata meta = builder.object()//
                .type(GrafanaDetailsResponseDTO.class).fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                .field(b -> b //
                        .name("userId") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .field(b -> b //
                        .name("uuid") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .build();

        return meta;
    }
}
```

> Builder (개별 생성)
```
@Configuration
public class AuthorizedObjectConfiguration {
    @Bean
    List<AuthorizedObjectMetadata> processSystemDTO2() {

        AuthorizedMetadataBuilder.Builder builder = AuthorizedMetadataBuilder.builder();

        AuthorizedObjectMetadata userDto = builder.object()//
                .type(AbstractUserDTO.class).fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                .field(b -> b //
                        .name("id") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .build();

        AuthorizedObjectMetadata grafanaResDto = builder.object()//
                .type(GrafanaResponseDTO.class).fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                .field(b -> b //
                        .name("userId") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .field(b -> b //
                        .name("uuid") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .build();

        AuthorizedObjectMetadata grafanaDetailsResDto = builder.object()//
                .type(GrafanaDetailsResponseDTO.class).fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                .field(b -> b //
                        .name("userId") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .field(b -> b //
                        .name("uuid") //
                        .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION)) //
                .build();

        return Arrays.asList(userDto, grafanaResDto, grafanaDetailsResDto);
    }
}
```

> Builder (일괄 생성)
```
@Configuration
public class AuthorizedObjectConfiguration {
    @Bean
    List<AuthorizedObjectMetadata> processGrafanaRequestDTO() {

        AuthorizedMetadataBuilder.Builder builder = AuthorizedMetadataBuilder.builder();

        List<AuthorizedObjectMetadata> meta = builder.objects() //
                .object(ob -> ob //
                        .type(AbstractUserDTO.class)//
                        .fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                        .field(fb -> fb //
                                .name("id") //
                                .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION) //
                        ) //
                ) //
                .object(ob -> ob //
                        .type(GrafanaResponseDTO.class) //
                        .fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                        .field(b -> b //
                                .name("userId") //
                                .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION) //
                        ) //
                        .field(b -> b //
                                .name("uuid") //
                                .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION) //
                        ) //
                ) //
                .object(ob -> ob //
                        .type(GrafanaDetailsResponseDTO.class) //
                        .fieldHandleBean(SystemMessagePostProcessor.BEAN_QUALIFIER) //
                        .field(b -> b //
                                .name("userId") //
                                .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION) //
                        ) //
                        .field(b -> b //
                                .name("uuid") //
                                .handleType(SystemMessagePostProcessor.HANDLE_TYPE_UUID_BY_SESSION) //
                        ) //
                ) //
                .build();

        return meta;
    }
}
```




**관련 클래스**
- [AuthorizedMetadata](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/metadata/AuthorizedMetadata.java): 메타데이터 상위 클래스
- [AuthorizedFieldMetadata](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/metadata/AuthorizedFieldMetadata.java): 필드 메타데이터 클래스
- [AuthorizedObjectMetadata](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/metadata/AuthorizedObjectMetadata.java): 데이터 유형 메타데이터 클래스
- [AuthorizedResourcesMetadataConfiguration](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/configuration/AuthorizedResourcesMetadataConfiguration.java): 메타데이터 설정 클래스
- [IAuthorizedResourcesMetadata](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/IAuthorizedResourcesMetadata.java): 메타데이터 기능 제공 인터페이스
- [AuthorizedResourcesMetadata](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/authority/AuthorizedResourcesMetadata.java): 메타데이터 기능 제공 구현 클래스
- [AuthorizedMetadataBuilder](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/authority/metadata/AuthorizedMetadataBuilder.java): Authorized(Object/Field) Metadata Builder 클래스 

## 🔢 적용하기
서비스 실행 클래스에 [EnableOpenCommonsSpringWeb ](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/EnableOpenCommonsSpringWeb.java) 어노테이션을 아래와 같이 설정합니다.
``` java
@ComponentScan(...)
@ServletComponentScan
@SpringBootApplication(...)
@EnableWebSecurity
@EnableOpenCommonsSpringWeb 
public class ApplicationMain {

    public ApplicationMain() {
    }

    public static void main(String[] args) {
        ...
        SpringApplication app = new SpringApplication(ApplicationMain.class);
        ...
        app.run(args);
        ...
    }
}
```
