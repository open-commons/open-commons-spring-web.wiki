# ClientHttpRequestFactory for RestTemplate

**1. appliction.yml 설정하기**
```yml
...
open-commons:
  spring:
    web:
      resttemplate:
        # RestTemplate Http 연결 설정      
        requestfactory:
          bufferRequestBody: true
          connectionRequestTimeout: 3000
          connectionTimeout: 3000
          readTimeout: 10000
...
```