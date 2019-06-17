# 사용자 정의 ApplicationListener

**1. 클래스 만들기**

[SpringApplicationListener](https://github.com/parkjunhong/open-commons-spring-web/blob/master/src/main/java/open/commons/spring/web/listener/SpringApplicationListener.java)를 상속받아 클래스를 구현한다.

UserDefinedApplicationListener.java
```java
import open.commons.spring.web.listener.SpringApplicationListener;

public class UserDefinedApplicationListener extends SpringApplicationListener {
    public UserDefinedApplicationListener() {
    }
}
```

**2. SringApplication**에 적용하기

UserDefinedApplication.java
```java
public class UserDefinedApplication {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(UserDefinedApplication.class);
        app.addListener(new UserDefinedApplicationListener());
        app.run(args);
    }
}
```

