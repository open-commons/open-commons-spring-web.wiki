
# Spring URI 인코딩 가이드 (JDK 1.8 / Spring Boot 2.7.x)

> **목표:** `RestTemplate`, `DefaultUriBuilderFactory`, `UriComponentsBuilder`를 사용할 때 **경로(Path)** 와 **쿼리(Query)** 에 대해 **원하는 수준의 인코딩**을 정확히 적용하는 방법을 정리합니다.  
> 특히 “경로의 `/` 는 보존, 쿼리 값은 엄격 인코딩” 같은 **컴포넌트별 상이한 정책**을 안전하게 구현하는 패턴을 제시합니다.

---

## TL;DR (핵심 요약)

- **인코딩 책임은 한 곳에서만** 수행하세요. (`DefaultUriBuilderFactory` *또는* `UriComponentsBuilder.encode()` 중 하나)
- `DefaultUriBuilderFactory.EncodingMode` **하나만으로** “경로 슬래시 보존 + 쿼리 값 엄격 인코딩”을 **동시에** 만족시키기 어렵습니다.  
  → **두 단계 빌드**: (1) **경로만** 치환+`encode()` → (2) 쿼리값은 `queryParam(...)` 으로 추가.
- **반복 쿼리 파라미터**는 `build(Map)`이 아니라 `queryParams(MultiValueMap)` 또는 `queryParam(name, Collection)`으로 처리하세요.
- 이미 인코딩된 입력을 다시 인코딩하지 않도록 **이중 인코딩**(double-encoding)을 경계하세요.

---

## 1) `DefaultUriBuilderFactory` 개요

`RestTemplate`에서 URI 템플릿 확장·인코딩 전략을 맡는 핸들러.  
```java
DefaultUriBuilderFactory f = new DefaultUriBuilderFactory();
f.setEncodingMode(DefaultUriBuilderFactory.EncodingMode.XXX);
restTemplate.setUriTemplateHandler(f);
```

### `EncodingMode` 4가지

| 모드 | 템플릿 처리 | 변수값 처리 | 예약문자(`/ ? & = + : @ , ;`) | 주 용도 |
|---|---|---|---|---|
| `TEMPLATE_AND_VALUES` | 템플릿 **pre-encode** | **엄격(Strict)** 인코딩 | **모두 인코딩**(데이터로 간주) | 가장 안전한 일반 케이스 |
| `VALUES_ONLY` | 템플릿 **그대로** | **엄격** 인코딩 | **모두 인코딩** | 템플릿 일부가 이미 인코딩돼 있을 때 |
| `URI_COMPONENT` | 변수 **치환 후** 컴포넌트 인코딩 | 컴포넌트 인코딩 | **예약문자 보존** | 경로의 `/` 를 의미 있게 쓰고 싶을 때 |
| `NONE` | 손대지 않음 | 손대지 않음 | **모두 보존** | 이미 완전 인코딩된 입력을 그대로 보낼 때 |

> **엄격 인코딩**: 비ASCII + 불법문자 + **예약문자까지** 모두 `%XX` 로 변환.  
> **컴포넌트 인코딩**: 비ASCII + 불법문자만 인코딩, **예약문자는 보존**.

### 주의
- `EncodingMode`는 **전역** 동작입니다. 변수별·컴포넌트별(경로/쿼리)로 다르게 적용할 수 없습니다.
- `UriComponentsBuilder.encode()`와 **동시에** 쓰면 **중복 인코딩** 위험이 큽니다.

---

## 2) `UriComponentsBuilder` 개요

- **템플릿 파싱/치환**(`build()`, `expand(...)`)과 **컴포넌트 인코딩**(`encode()`)을 제공.
- **반복 쿼리 파라미터**를 자연스럽게 지원: `queryParams(MultiValueMap)`, `queryParam(name, Collection<?>)`.

### `EncodingHint` 3가지 (개념상 대응)

| `UriComponentsBuilder.EncodingHint` | 의미 | 비고 |
|---|---|---|
| `ENCODE_TEMPLATE` | 템플릿(고정 문자열) **pre-encode** 가정 | `EncodingMode.TEMPLATE_AND_VALUES`의 “템플릿 pre-encode”와 유사 |
| `FULLY_ENCODED` | **이미 인코딩됨** 가정(추가 인코딩 없음) | `EncodingMode.NONE` 과 유사 |
| `NONE` | 기본 처리(치환 후 필요 시 `encode()` 호출) | `EncodingMode.URI_COMPONENT`와 같이 쓰기 좋음 |

> 실사용에선 버전에 따라 `build(boolean encoded)` 또는 내부 힌트를 사용합니다.  
> `build(true)` 는 “이미 인코딩됨(FULLY_ENCODED)” 과 유사한 효과입니다.

---

## 3) `EncodingMode` ↔ `EncodingHint` 매핑 (가장 가까운 의미)

| `EncodingMode` | 가장 가까운 `EncodingHint` / 호출 흐름 | 설명 |
|---|---|---|
| `TEMPLATE_AND_VALUES` | `ENCODE_TEMPLATE`(+ 값 엄격 인코딩) | 템플릿 pre-encode + 변수값도 엄격 인코딩 |
| `VALUES_ONLY` | **직접 대응 없음** | 템플릿은 그대로, **값만 엄격 인코딩**. UCB만으론 불가 → 값 사전 인코딩 필요 |
| `URI_COMPONENT` | `NONE` + `.encode()` | 변수 치환 후 컴포넌트 인코딩(예약문자 보존) |
| `NONE` | `FULLY_ENCODED` | 아무 인코딩도 하지 않음 |

---

## 4) 경로와 쿼리의 **상반된 인코딩 정책**을 만족하는 2단계 빌드

> 요구: **경로**에서 `/` 는 **보존**, **쿼리 값**은 `+ / = >` **모두 % 인코딩**

```java
import org.springframework.web.util.UriComponentsBuilder;
import java.net.URI;
import java.util.Map;

String httpUrlPath = "https://www.ymtech.co.kr/{team}/members/{code}";
String team = "dev/1";  // 경로: 슬래시 보존
String code = "ZGF0YXMv...MS5wbmc=";  // 경로: '=' 등은 허용, '/' 보존 (세그먼트 분리)

// 1) 경로만 치환 + encode()  → 컴포넌트 인코딩(예약문자 보존) → 경로 '/' 보존
String pathOnly = UriComponentsBuilder.fromUriString(httpUrlPath)
        .build()             // 템플릿 파싱
        .expand(team, code)  // 또는 expand(Map)
        .encode()            // 경로에서 한글·공백 등만 인코딩, '/' 보존
        .toUriString();

// 2) 쿼리는 queryParam(...) 으로 추가  → 값은 엄격 인코딩
URI uri = UriComponentsBuilder.fromUriString(pathOnly)
        .queryParam("key",  "eycB2PU7.../7L+Y...==")
        .queryParam("age",  ">20")
        .queryParam("addr", "대전")
        .queryParam("gender","남자")
        .build()             // 필요 시 .encode() ; 대부분 queryParam가 안전히 처리
        .toUri();

// RestTemplate 호출 시 URI 오버로드 사용(재인코딩 방지)
restTemplate.exchange(uri, HttpMethod.GET, null, String.class);
```

- 이렇게 하면 **경로 슬래시 보존** + **쿼리 값 엄격 인코딩**을 모두 충족합니다.
- `RestTemplate.exchange(URI, …)` 를 쓰면 `UriTemplateHandler`에 의해 **추가 인코딩/치환**이 일어나지 않습니다.

---

## 5) `EncodingMode` 동작 비교 (예제 값으로 직관 잡기)

입력 템플릿/값:
```text
https://.../{team}/members/{code}?key={key}&age={age}&addr={addr}&gender={gender}

team   = "dev/1"
code   = "....../....="     (슬래시와 '=' 포함)
key    = "....+/...=="      (+, /, = 포함)
age    = ">20"
addr   = "대전"
gender = "남자"
```

| 모드 | 경로의 `/` | 쿼리의 `+ / =` | `>` | 한글 |
|---|---|---|---|---|
| `TEMPLATE_AND_VALUES` | `%2F` 로 인코딩됨 | 모두 `%` 인코딩 | `%3E` | `%EB%8C%80...` |
| `VALUES_ONLY` | `%2F` 로 인코딩됨 | 모두 `%` 인코딩 | `%3E` | `%EB%8C%80...` |
| `URI_COMPONENT` | **보존됨** (분절됨) | **보존됨** | `%3E` | `%EB%8C%80...` |
| `NONE` | **보존됨** | **보존됨** | `>` 그대로 | 한글 그대로 (**주의**) |

> 위 표만으로도 “두 단계 빌드”가 필요한 이유가 드러납니다.

---

## 6) 반복 쿼리 파라미터(MultiValue)

- **이렇게 하세요**
  ```java
  MultiValueMap<String,String> params = new LinkedMultiValueMap<>();
  params.add("status", "inprogress");
  params.add("status", "completed");

  String url = UriComponentsBuilder.fromHttpUrl("https://ex/api/progress")
      .queryParams(params)                 // status가 2번 반복됨
      .build()
      .toUriString();
  // .../progress?status=inprogress&status=completed
  ```

- **이렇게 하지 마세요**
  - `build(Map)` / `buildAndExpand(Map)` 에 컬렉션을 넣어 **자동 전개될 거라 기대**하지 않기.  
    → 리스트 `toString()` 이 들어가거나 이스케이프돼 버립니다.

---

## 7) 모드/힌트 선택 체크리스트

- 템플릿 안에 **한글/공백** 같은 고정 문자열이 있다 → `TEMPLATE_AND_VALUES` 또는 UCB `ENCODE_TEMPLATE` 고려.
- **값만** 엄격 인코딩하고 싶다 → `VALUES_ONLY` 또는 값 사전 인코딩 후 UCB 사용.
- 경로의 `/` 를 **보존**하고 싶다 → `URI_COMPONENT` (또는 두 단계 빌드의 1단계).
- 입력이 이미 완전 인코딩되어 있다 → `NONE` / UCB `build(true)` (단, 미인코딩 문자가 있으면 실패 가능).
- **중복 인코딩**을 피하려면 **하나의 경로**로만 인코딩을 수행하세요.

---

## 8) 실전 팁

- **인코딩은 한 곳에서만**: `DefaultUriBuilderFactory`를 쓴다면 UCB의 `.encode()`는 피하고, 반대로 UCB로 마무리했다면 `RestTemplate.exchange(URI, …)`을 써서 재인코딩을 피합니다.
- **에러 디버깅**: 최종 URI 문자열을 로그로 남겨 실제 전송 값(특히 `%2F`, `%2B`, `%3D`)을 눈으로 확인하세요.
- **XML 응답 매핑**: (보너스) 서버가 `text/xml` 을 반환하면 `Jaxb2RootElementHttpMessageConverter`나 `MappingJackson2XmlHttpMessageConverter`를 `RestTemplate`에 추가하세요.

---

## 9) 부록 — 값만 엄격 인코딩하고 싶을 때 (UCB 단독 사용)

UCB에는 “값만”을 위한 힌트가 없으니, **사전 인코딩**해서 넣는 패턴:
```java
String safe = UriUtils.encodeQueryParam(rawValue, StandardCharsets.UTF_8.name());
String url = UriComponentsBuilder.fromHttpUrl("https://ex/api")
    .queryParam("key", safe)   // 이미 인코딩된 값
    .build(true)               // FULLY_ENCODED 로 간주
    .toUriString();
```

---

## 10) 참고 코드 스니펫 — 두 단계 빌드 템플릿 예제 (최종)

```java
String baseTpl = "https://www.ymtech.co.kr/{team}/members/{code}";
Map<String,Object> pathVars = Map.of(
    "team", "dev/1",
    "code", "ZGF0YXMv...MS5wbmc="
);
String pathOnly = UriComponentsBuilder.fromUriString(baseTpl)
    .build()
    .expand(pathVars)
    .encode()
    .toUriString();

URI uri = UriComponentsBuilder.fromUriString(pathOnly)
    .queryParam("key",  "....+.../....==")
    .queryParam("age",  ">20")
    .queryParam("addr", "대전")
    .queryParam("gender","남자")
    .build()
    .toUri();

restTemplate.exchange(uri, HttpMethod.GET, null, String.class);
```

---

*마지막 업데이트: 2025-08-27 (KST)*
