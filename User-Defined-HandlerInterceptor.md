# 사용자 정의 HandlerInterceptor 사용

@CustomInterceptor 어노테이션을 HandlerInterceptor 인터페이스를 구현한 클래스에 명시한다.

- @CustomInterceptor: 사용자 정의 HandlerInterceptor를 명시하는 어노테이션.

예시)
``` java
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.stereotype.Component;
import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.handler.HandlerInterceptorAdapter;

import open.commons.spring.web.annotation.CustomInterceptor;

@CustomInterceptor
@Component
public class GlobalInterceptor extends HandlerInterceptorAdapter {

    public GlobalInterceptor() {
    }

    /**
     * @see org.springframework.web.servlet.handler.HandlerInterceptorAdapter#postHandle(javax.servlet.http.HttpServletRequest,
     *      javax.servlet.http.HttpServletResponse, java.lang.Object, org.springframework.web.servlet.ModelAndView)
     */
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception {
    }

    /**
     * @see org.springframework.web.servlet.handler.HandlerInterceptorAdapter#preHandle(javax.servlet.http.HttpServletRequest,
     *      javax.servlet.http.HttpServletResponse, java.lang.Object)
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        return super.preHandle(request, response, handler);
    }
}

```