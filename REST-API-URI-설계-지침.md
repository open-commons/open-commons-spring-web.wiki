# 📘REST API URI 설계 지침

REST API에서 **URI(Uniform Resource Identifier)**는 자원의 위치를 식별하고, 클라이언트가 해당 자원에 접근할 수 있도록 설계된 핵심 요소입니다. URI 설계는 가독성, 일관성, 유지보수성에 큰 영향을 미치므로, 아래의 표준 구문 및 스펙에 따라 설계하는 것이 권장됩니다.

---

## 1. URI 기본 형식 (표준 구문)

`scheme://host[:port]/path[?query#fragment]`

예시:

https://api.example.com:443/users/123?include=posts#section

| 구성 요소 | 설명 |
|-----------|------|
| `scheme`    | 프로토콜 (`http`, `https`) |
| `host`      | 도메인 이름 또는 IP 주소 |
| `port`      | 선택적 포트 번호 (기본 포트 생략 가능) |
| `path`      | 자원 경로 (REST 자원 URI) |
| `query`     | 선택적 파라미터 (필터, 정렬 등) |
| `fragment`  | 문서 내 특정 위치 (REST에서는 거의 사용하지 않음) |

---

## 2. REST URI 설계 원칙

### 2.1 자원(Resource)은 명사로 표현

- 자원 이름은 **명사**로 표현하고 복수형 사용을 권장합니다.

예시:

`/users`           → 사용자 목록  
`/users/123`       → 특정 사용자  
`/project`         → (지양) 단수형 자원명은 혼란을 줄 수 있음

---

### 2.2 HTTP 메서드에 따른 역할 구분

| 메서드 | 의미           | 예시             |
|--------|----------------|------------------|
| `GET`    | 자원 조회      | `GET /users`       |
| `POST`   | 자원 생성      | `POST /users`      |
| `PUT`    | 자원 전체 수정 | `PUT /users/123`   |
| `PATCH`  | 자원 일부 수정 | `PATCH /users/123` |
| `DELETE` | 자원 삭제      | `DELETE /users/123`|

---

### 2.3 계층적 구조 표현

- 관계가 있는 자원은 **계층 구조**로 표현합니다.

예시:

`/users/123/posts`         → 사용자 123의 게시글  
`/projects/456/tasks`      → 프로젝트 456의 작업 목록

---

### 2.4 동사는 URI에 사용하지 않음

- 행위는 HTTP 메서드로 표현하고, URI에는 **명사만** 사용합니다.

> [!Note]
> 권장:
`POST /login`

> [!Warning]
> 지양:
`/doLogin`


---

### 2.5 쿼리 파라미터는 필터링, 정렬, 페이징에 사용

예시:

`GET /products?category=book&sort=price,desc&page=2&size=50`
|목적 | URI 예시 |
|-- | -- |
| 필터링 | `/products?category=book` |
| 정렬 | `/products?sort=price,desc` |
| 페이징 | `/products?page=2&size=50` |

---

### 2.6 확장자는 사용하지 않음

> [!Note]
> 권장:
`Accept: application/json`

> [!Warning]
> 지양:
`/users.json`

---

### 2.7 하이픈(-)과 소문자 사용

- URI는 소문자로 작성하며, 단어 구분은 **하이픈(-)** 을 사용합니다.


> [!Note]
> 권장:
`/user-profile`

> [!Warning]
> 지양:
`/userProfile`
`/user_profile`

---

### 2.8 응답 포맷 지정은 Accept 헤더로 처리

`Accept: application/json`  
`Accept: application/xml`

---

## 3. 잘 설계된 URI 예시

| 목적                     | URI 예시                      |
|--------------------------|-------------------------------|
| 전체 사용자 조회         | `GET /users`                    |
| 특정 사용자 조회         | `GET /users/42`                 |
| 사용자 생성             | `POST /users`                   |
| 사용자 삭제             | `DELETE /users/42  `            |
| 특정 사용자의 주문 목록 | `GET /users/42/orders`          |
| 특정 주문 조회          | `GET /users/42/orders/1031`     |
| 주문 상태 변경          | `PATCH /orders/1031/status`     |

---

## 4. 참고 스펙 및 가이드

- RFC 3986 – URI Generic Syntax  
  https://datatracker.ietf.org/doc/html/rfc3986

- RESTful API Design Guidelines (Microsoft)  
  https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design

- Google API Design Guide  
  https://cloud.google.com/apis/design/
