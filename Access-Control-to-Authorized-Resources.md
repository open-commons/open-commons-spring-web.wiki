> [!WARNING]
> 현재 [@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java) 와 [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java) 관련 내용은 수정 중에 있으므로, 무시하기 바랍니다.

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
- ~~데이터 ([Field](https://docs.oracle.com/javase/8/docs/api/java/lang/reflect/Field.html))~~
  - ~~방식: 권한 조합. SpringSecurity의 ROLE_XXX 형태 및 기타~~
  - ~~적용: [@Controller](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Controller.java), [@RestController](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RestController.java), [@Service](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Service.java) , [@Repository](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Repository.java) , [@Component](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Component.java)~~
  - ~~제어: 메소드 반환 데이터~~

## 🔢 어노테이션
유형별로 어노테이션을 정의하고, [@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java) 기능을 통해 처리합니다.

- REST API 제어
  - 설정: 클래스 및 메소드
    - 클래스: REST API 기능을 제공하는 모든 Public 메소드에 일괄적용
    - 메소드: 메소드별 적용 (클래스에도 적용된 경우 메소드 설정이 우선시 됨)
  - [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)와 [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedMethod.java) 중에 1개를 사용. (2개 동시 사용 불가능)
- 기능 제어
  - 설정: 클래스 및 메소드
    - 클래스: Public 메소드에 일괄 적용
    - 메소드: 메소드별 적용 (클래스에도 적용된 경우 메소드 설정이 우선시 됨)
  - [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedMethod.java)
- ~~데이터 제어~~
  - ~~설정: 데이터 제공 메소드 및 필드~~
    - ~~메소드: [@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java)~~
    - ~~필드: [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java)~~

# 📘개발
각 어노테이션을 사용하는 방법과 권한제어 기능을 제공하는 내용을 다룹니다.

## 🔢 어노테이션 사용법
### 📋 [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedMethod.java)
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
그런데 getInfo(HttpServletRequest, HttpServletResponse)의 메소드에 [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedMethod.java) 어노테이션이 별도로 선언되었기 때문에,\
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
> 사용자 권한을 기반으로 접근을 제한하기 위해서는 [IMethodAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/provider/IMethodAccessAuthorityProvider.java)을 구현해야 하고,\
해당 Bean 이름을 아래와 같이 설정해야 합니다.
> ``` java 
> @AuthroizedMethod( authorityBean = "{사용자 정의 Bean 이름}") 
> ```

### 📋 [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)
[@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)는 클래스와 메소드에 선언할 수 있으며, **클래스와 메소드에 모두 선언된 경우 메소드에 선언된 내용을 적용**합니다.\
단, 메소드에는 반드시 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java)이 선언되어야 적용이 됩니다.\

URL 처리는 클래스에 선언된 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java) 어노테이션의 value() (또는 path()) 정보와 각 메소드에 선언된 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java)
 어노테이션 및 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java) 어노테이션의 method() 확장 어노테이션([@DeleteMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/DeleteMapping.java), [@GetMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/GetMapping.java), [@PatchMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/PatchMapping.java), [@PostMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/PostMapping.java), [@PutMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/PutMapping.java))의 value() (또는 path()) 값이 합쳐진 정보와 [@RequestMapping](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RequestMapping.java)#method() 정보를 이용하여 사용자가 제공하는 권한서비스를 통하여 접근을 제한합니다.

1. 클래스 선언
클래스에만 [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)가 선언되었기 때문에, getInfo(HttpServletRequest, HttpServletResponse, String) 및 getInfo(HttpServletRequest, HttpServletResponse) 2개 메소드에 접근제한이 적용됩니다. 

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
getInfo(HttpServletRequest, HttpServletResponse)에만 [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)가 선언되었기 때문에, getInfo(HttpServletRequest, HttpServletResponse, String) 메소드는 접근제한을 적용받지 않습니다.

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
> 사용자 권한을 기반으로 접근을 제한하기 위해서는 [IRequestAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/provider/IRequestAccessAuthorityProvider.java)을 구현해야 하고,\
해당 Bean 이름을 아래와 같이 설정해야 합니다.
> ``` java 
> @AuthroizedRequest( authorityBean = "{사용자 정의 Bean 이름}") 
> ```

### ~~📋 [@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java)~~
~~[@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java)는 메소드에 선언할 수 있으며, 데이터에 대한 접근제어는 [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java)를 통해서 이루어집니다.~~

~~1. [@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java) 메소드 선언~~\
~~[@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java)가 getInfo(), getInfos(String)에 선언되었기 때문에 각 메소드의 응답데이터(Result<List<Info>>, Result<Info>)는 접근제어를 적용받습니다.~~

``` java
@Service
public class MyService {
  ...
  @AuthorizedResponse
  public Result<List<Info>> getInfo() {
    ...
    return null;
  }

  @AuthorizedResponse
  public Result<Info> getInfo(@NotEmpty String id) {
    ...
    return null;
  }
}
```

~~2. [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java) 필드 선언~~\
~~Info 클래스에는 2개의 필드(addr, mobile)에 [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java)가 선언되어 있어서, 해당 필드는 권한에 따라 데이터가 처리됩니다.~~

- ~~데이터 처리~~
  - ~~addr: 사용자가 **\"ROLE_USER\"** 권한을 가지고 있지 않은 경우 mode() 값이 [Mask](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java).Mode.MASK 이기 때문에, [@Masking](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java).Masking 설정에 따라서 처리가 됩니다.~~
  - ~~mobile: 사용자가 **\"ROLE_USER\"** 또는 **\"ROLE_ADMIN\"** 권한을 하나도 가지고 있지 않은 경우 mode() 값이 [Mask](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java).Mode.NULLIFY 이기 때문에, ```null``` 처리 규칙에 따라서 처리됩니다.~~

``` java
public class Info {
  private String name;
  @AuthorizedField( roles = { "ROLE_USER" }, op = Operator.OR, mode = Mode.MASK, masking = @Masking(min = 10, paddig = 20, prefix = 0.3, suffix = 0.5, sign = '#') )
  private String addr;
  private String email;
  @AuthorizedField( roles = { "ROLE_ADMIN", "ROLE_USER" }, op = Operator.OR, mode = Mode.NULLIFY )
  private String mobile;
}
```
> ~~[!IMPORTANT]~~
> ~~사용자 권한을 기반으로 접근을 제한하기 위해서는 [IFieldAccessAuthorityProvider](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/provider/IFieldAccessAuthorityProvider.java)을 구현해야 하고,~~\
~~해당 Bean 이름을 아래와 같이 설정해야 합니다.~~
> ``` java 
> @AuthroizedField( authorityBean = "{사용자 정의 Bean 이름}") 
> ```

> ~~[!IMPORTANT]~~
> ~~응답데이터 처리는 [IAuthorizedResponseHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/IAuthorizedResponseHandler.java)를 구현한 Bean을 아래와 같이 설정합니다.~~
> ``` java
> @AuthoirzedResponse( dataHandleBean = "{사용자 정의 Bean 이름}")
> ```
> ~~단, 설정하지 않을 경우 라이브러리 내부적으로 [IAuthorizedResponseHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/IAuthorizedResponseHandler.java)을 구현한 [DefaultAuthorizedResponseHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/DefaultAuthorizedResponseHandler.java)가 적용됩니다.~~

> ~~[!IMPORTANT]~~
> ~~응답데이터 타입의 필드 처리는 [IUnauthorizedFieldHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/IUnauthorizedFieldHandler.java)를 구현한 Bean을 아래와 같이 설정합니다.~~
> ``` java
> @AuthorizedField( modeHandleBean = "{사용자 정의 Bean 이름"})
> ```
> ~~단, 설정하지 않을 경우 라이브러리 내부적으로 [IUnauthorizedFieldHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/IUnauthorizedFieldHandler.java)을 구현한 [DefaultUnauthorizedFieldHandler](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/beans/DefaultUnauthorizedFieldHandler.java)가 적용됩니다.~~

~~3. [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java) 메소드 선언~~
> ~~[!WARNING]~~
> ~~UnsupportedOperation~~

## 🔢 적용하기
서비스 실행 클래스에 [EnableAuthorizedResources](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/autoconfigure/EnableAuthorizedResources.java) 어노테이션을 아래와 같이 설정합니다.
``` java
@ComponentScan(...)
@ServletComponentScan
@SpringBootApplication(...)
@EnableWebSecurity
@EnableAuthorizedResources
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
