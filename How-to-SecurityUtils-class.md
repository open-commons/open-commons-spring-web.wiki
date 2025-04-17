[SecurityUtils 클래스 바로가기](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/utils/SecurityUtils.java)

[HttpServletRequest](https://github.com/javaee/servlet-spec/blob/master/src/main/java/javax/servlet/http/HttpServletRequest.java) 관련 보안 기능을 제공합니다.
제공 기능
- [Authentication](https://github.com/spring-projects/spring-security/blob/5.7.x/core/src/main/java/org/springframework/security/core/Authentication.java) 관련 기능
``` java
  public static Authentication getAuthentication()
  public static String getCurrentPrincipal()
```
- [HttpSession](https://github.com/javaee/servlet-spec/blob/master/src/main/java/javax/servlet/http/HttpSession.java) 관련 기능
``` java
  public static void clearSession()
  public static void clearSession(HttpServletRequest)
  public static HttpSession getHttpSession(boolean)
  public static String getSessionId()
```
- [HttpSession](https://github.com/javaee/servlet-spec/blob/master/src/main/java/javax/servlet/http/HttpSession.java) 기반 문자열 암/복호화 기능
  . 결과물에 [Base64](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/Base64.java) Encoder/Decoder 적용
``` java
  public static String decryptBySessionId(String) throws InternalServerException
  public static String decryptBySessionId(String, String) throws InternalServerException
  public static String encryptBySessionId(String) throws InternalServerException
  public static String encryptBySessionId(String, String) throws InternalServerException
```
