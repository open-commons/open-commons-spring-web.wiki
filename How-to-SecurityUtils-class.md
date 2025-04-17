[SecurityUtils 클래스 바로가기](https://github.com/open-commons/open-commons-spring-web/blob/main/src/main/java/open/commons/spring/web/utils/SecurityUtils.java)

[HttpServletRequest](https://github.com/javaee/servlet-spec/blob/master/src/main/java/javax/servlet/http/HttpServletRequest.java) 관련 보안 기능을 제공합니다.

- [Authentication](https://github.com/spring-projects/spring-security/blob/5.7.x/core/src/main/java/org/springframework/security/core/Authentication.java) 관련 기능
``` java
  // Security 인증 제거
  public static void clearAuthentication()
  // Security 인증 객체 제공 
  public static Authentication getAuthentication() 
  // 로그인 식별정보(예를 들어 ID) 제공
  public static String getCurrentPrincipal() 
```

- [HttpSession](https://github.com/javaee/servlet-spec/blob/master/src/main/java/javax/servlet/http/HttpSession.java) 관련 기능
``` java
  // 현재 요청에 대한 HttpSession 제거 
  public static void clearSession() 
  // 전달받은 요청에 대한 HttpSession 제거
  public static void clearSession(HttpServletRequest) 
  // 현재 HttpSession 제공
  public static HttpSession getHttpSession() 
  // 현재 HttpSession 제공, 파라미터가 true인 경우에 HttpSesstion이 없는 경우 생성해서 제공
  public static HttpSession getHttpSession(boolean) 
  // 주어진 요청에 대한 HttpSession 제공, 파라미터가 true인 경우에 HttpSesstion이 없는 경우 생성해서 제공
  public static HttpSesstion getHttpSession(HttpServletRequest, boolean) 
  // 현재 요청에 대한 HttpSession ID 제공
  public static String getSessionId() 
  // 현재 요청에 대한 HttpSession ID 제공, 요청에 세션이 HttpSession이 없는 경우 생성해서 제공
  public static String getSessionId(boolean) 
  // 주어진 요청에 대한 HttpSession ID 제공
  public static String getSessionId(HttpServletRequest) 
  // 주어진 요청에 대한 HttpSession ID 제공, 요청에 세션이 HttpSession이 없는 경우 생성해서 제공
  public static String getSessionId(HttpServletRequest, boolean)
```

- [HttpSession](https://github.com/javaee/servlet-spec/blob/master/src/main/java/javax/servlet/http/HttpSession.java) 기반 문자열 암/복호화 기능
  . 결과물에 [Base64](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/Base64.java) Encoder/Decoder 적용
``` java
  // 문자열 복호화 
  public static String decryptBySessionId(String) throws InternalServerException 
  // 문자열 복호화 
  public static String decryptBySessionId(String, String) throws InternalServerException
  // 문자열 암호화
  public static String encryptBySessionId(String) throws InternalServerException  
  // 문자열 암호화
  public static String encryptBySessionId(String, String) throws InternalServerException 
```
