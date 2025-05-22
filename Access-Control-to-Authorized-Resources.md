# 목적
이번 내용은 자원(REST API, 기능, 데이터)에 대한 접근(또는 사용) 권한을 제어하는 기능을 라이브러리 형태로 제공하는 내용을 다룹니다.
이를 통해서 보안 관련 기능을 개발하는데 있어서 일괄적인 방법을 사용함으로써 기능개선 및 유지보수를 보다 용이하게 할 수 있기를 기대합니다.

# 설계
자원(REST API, 기능, 데이터) 유형별로 제어방식, 적용대상, 제어대상을 정의하고, [@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java) 기능을 통해 구현되었습니다.

## 개념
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
  - 방식: 권한 조합. SpringSecurity의 ROLE_XXX 형태 및 기타
  - 적용: [@Controller](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Controller.java), [@RestController](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-web/src/main/java/org/springframework/web/bind/annotation/RestController.java), [@Service](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Service.java) , [@Repository](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Repository.java) , [@Component](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-context/src/main/java/org/springframework/stereotype/Component.java)
  - 제어: 메소드 반환 데이터

## 어노테이션
유형별로 어노테이션을 정의하고, [@Aspect](https://github.com/eclipse-aspectj/aspectj/blob/V1_9_7/runtime/src/main/java/org/aspectj/lang/annotation/Aspect.java) 기능을 통해 처리합니다.

- REST API 제어
  - 설정: 클래스 및 메소드
    - 클래스: REST API 기능을 제공하는 모든 Public 메소드에 일괄적용
    - 메소드: 메소드별 적용 (클래스에도 적용된 경우 메소드 설정이 우선시 됨)
  - [@AuthorizedRequest](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)와 [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java) 중에 1개를 사용. (2개 동시 사용 불가능)
- 기능 제어
  - 설정: 클래스 및 메소드
    - 클래스: Public 메소드에 일괄 적용
    - 메소드: 메소드별 적용 (클래스에도 적용된 경우 메소드 설정이 우선시 됨)
  - [@AuthorizedMethod](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedRequest.java)
- 데이터 제어
  - 설정: 메소드 및 필드드
    - 메소드: [@AuthorizedResponse](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedResponse.java)
    - 필드: [@AuthorizedField](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/ac/AuthorizedField.java)

