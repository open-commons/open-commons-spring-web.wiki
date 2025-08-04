# 📄 개요

[HandlerInterceptor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java)에서 [HttpServletRequest](https://github.com/jakartaee/servlet/blob/4.0.4/api/src/main/java/javax/servlet/http/HttpServletRequest.java) 정보를 이용하여 URL 기반 Thread 이름을 설정합니다.\
이러한 과정에서 정적자원 및 3rd party 라이브러리 기능을 제공하는 과정에서도 동일하게 작업이 이루어지게 됩니다.
이런 작업은 서비스에 불필요한 부하를 주고 이로 인해 서비스가 제공해야 할 고유의 기능에 악영향을 줄 수 있습니다.\
[HandlerInterceptor](https://github.com/spring-projects/spring-framework/blob/5.3.x/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerInterceptor.java)구현체에 제외할 URL 패턴을 등록함으로써 이러한 불필요한 작업을 방지하는 것이 목표입니다.


