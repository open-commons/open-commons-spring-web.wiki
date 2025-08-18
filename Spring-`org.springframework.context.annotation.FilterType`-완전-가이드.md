
# Spring `org.springframework.context.annotation.FilterType` 완전 가이드

> 이 문서는 **GitHub Wiki**에 바로 붙여 넣어도 되는 **순수한 Markdown 텍스트**입니다. 코드 블록을 사용하지 않고, 필요한 경우 최소한의 인라인 코드(`like.this`)만 사용했습니다.

## 1) 개요

`FilterType`은 `@ComponentScan` 또는 `@ComponentScans`에서 사용하는 `includeFilters` / `excludeFilters`의 **매칭 전략**을 지정하는 열거형입니다. 각 항목은 스캔 대상 클래스를 **어떤 기준으로 선택/제외**할지를 정의합니다.

- 패키지/경로: `basePackages`, `basePackageClasses`, `value`(deprecated 경로 문자열) 등으로 스캔 범위를 정합니다.
- 기본 필터: `useDefaultFilters=true`(기본값)이면 `@Component` 계열(`@Component`, `@Service`, `@Repository`, `@Controller`, `@Configuration`)이 자동 포함됩니다.
- 커스텀 필터: `includeFilters` / `excludeFilters`의 `type`과 `classes`(또는 `pattern`)를 조합해 세밀하게 제어합니다.

## 2) 항목별 정의와 의미

아래 5가지 상수를 제공합니다.

1. `ANNOTATION`
   - 의미: 지정한 **애노테이션이 선언된 타입**을 매칭합니다. 클래스, 인터페이스, 애노테이션 타입 등에서 **해당 애노테이션의 존재 여부**를 검사합니다.
   - 사용 대상: `classes` 속성에 **애노테이션 타입**을 넣습니다. 예: `org.springframework.stereotype.Service`.
   - 특징/주의
     - 메타 애노테이션(애노테이션 위의 애노테이션)까지 인식하는 경우가 많지만, **사용하는 스프링 버전/구성에 따라** 동작이 달라질 수 있으므로, 직접 부착된 애노테이션을 기준으로 설계하는 것이 안전합니다.
     - `excludeFilters`에 넣으면 특정 애노테이션이 붙은 빈을 제외할 수 있습니다(예: 운영/테스트 분리).

2. `ASSIGNABLE_TYPE`
   - 의미: 지정한 **클래스/인터페이스/추상클래스와 동일하거나 상속/구현 관계**에 있는 타입을 매칭합니다.
   - 사용 대상: `classes` 속성에 **타입(클래스/인터페이스)** 을 넣습니다. 예: `com.example.MyService`, `com.example.BaseRepository`.
   - 특징/주의
     - **구체 타입 일치**뿐 아니라 **상속 계층 전체**가 매칭됩니다. 공통 부모 추상 클래스나 인터페이스로 **범주형 필터**를 만들기에 적합합니다.
     - 여러 구현체를 한 번에 포함/제외하고 싶을 때 유용합니다.

3. `ASPECTJ`
   - 의미: **AspectJ 포인트컷 표현식**으로 타입을 매칭합니다.
   - 사용 대상: `pattern` 속성에 **AspectJ 표현식**을 작성합니다. 예: `com.example..*Service+`(패키지 하위의 `*Service` 및 그 서브타입).
   - 특징/주의
     - 정규식이 아니라 **AspectJ 타입 패턴**입니다. `..`(하위 패키지), `*`(와일드카드), `+`(서브타입 포함) 등을 지원합니다.
     - **표현식 오류**가 나면 스캔 실패 또는 빈 등록 누락이 발생할 수 있으니, 간결하고 명확한 패턴을 권장합니다.

4. `REGEX`
   - 의미: **정규표현식(Regex)** 으로 **클래스의 정규화된 이름(FQCN)** 을 매칭합니다.
   - 사용 대상: `pattern` 속성에 **Java 정규식**을 작성합니다. 예: `^com\.example\..*Controller$`.
   - 특징/주의
     - 클래스 이름 전체가 매칭 대상입니다(FQCN). 패키지/클래스 구분점 `.` 을 이스케이프해야 합니다(`\.`).
     - 동적으로 네이밍 규칙이 자주 변하는 프로젝트에서 강력하지만, **과도하게 광범위한 패턴**은 원치 않는 매칭을 유발할 수 있습니다.

5. `CUSTOM`
   - 의미: `TypeFilter`를 **직접 구현**해 임의의 로직으로 매칭합니다.
   - 사용 대상: `classes` 속성에 **`org.springframework.core.type.filter.TypeFilter` 구현체**를 넣습니다.
   - 특징/주의
     - `MetadataReader`와 `MetadataReaderFactory`를 활용하여 클래스 메타데이터(애노테이션, 슈퍼타입, 인터페이스, 메서드 시그니처 등)를 빠르게 검사할 수 있습니다.
     - **클래스 로딩 없이 메타데이터만** 읽는 방식으로 성능을 확보할 수 있으나, 구현 복잡도가 있습니다.
     - 팀 규칙(네이밍, 패키징, 커스텀 애노테이션 조합)을 **정형화된 정책**으로 강제하고 싶을 때 최적입니다.

## 3) 선택(포함) vs 제외(배제)

- `includeFilters`: **기본 스캔 규칙 + 포함 필터**가 결합됩니다. 기본 규칙을 끄고 싶으면 `useDefaultFilters=false`로 설정하세요.
- `excludeFilters`: 최종 후보에서 **제외**합니다. 포함과 제외가 충돌하는 경우 보통 **제외가 우선**하도록 구성하는 것이 안전합니다(중복 등록/예상치 못한 충돌 방지).

## 4) 언제 무엇을 써야 하나 (의사결정 가이드)

- **특정 애노테이션 기반 정책**: `ANNOTATION`
  - 예: `@Controller`만 스캔하거나, `@BetaFeature`가 붙은 빈을 테스트에서 제외.
- **공통 부모 타입/인터페이스 기반**: `ASSIGNABLE_TYPE`
  - 예: `BaseJob`을 상속한 잡 구현체만 수집.
- **패키지/이름 규칙을 포괄적으로**: `ASPECTJ`
  - 예: `..*Service+` 패턴으로 서비스 계층과 그 하위 타입 포함.
- **정규식으로 세밀 제어**: `REGEX`
  - 예: `.*(Controller|Advice)$` 이름 규칙.
- **비즈니스 규칙 복합 매칭**: `CUSTOM`
  - 예: `@Internal && package.startsWith("com.example.internal") && !@Deprecated` 같은 조합 논리.

## 5) 실무 팁과 함정

- 기본 필터 끄기: 스캔 대상을 전면 재정의하려면 `useDefaultFilters=false`. 그 후 `includeFilters`로 필요한 것만 추가.
- 범위 좁히기: `basePackages`를 **최소화**하면 스캔 성능과 의도치 않은 빈 등록 위험을 줄일 수 있습니다.
- 중복 방지: 동일 타입이 여러 경로에서 매칭될 수 있습니다. **제외 필터**로 명시적으로 정리하거나, 컴포넌트 스캔 범위를 명확히 분리하세요.
- 테스트 프로파일: `@ActiveProfiles("test")` 등과 함께, 테스트 전용 `excludeFilters`로 외부 의존 빈(예: 실 DB 커넥터)을 차단하면 테스트 안정성이 올라갑니다.
- `CUSTOM` 구현 시
  - `TypeFilter#match`에서 `MetadataReader.getAnnotationMetadata()` / `getClassMetadata()`를 적극 활용하면 **클래스 로딩 없이** 빠른 매칭이 가능합니다.
  - 너무 많은 I/O나 리플렉션을 사용하면 스캔 시점이 **지연**될 수 있습니다.

## 6) 항목별 비교 표

| 구분 | 기준 | 설정 위치 | 장점 | 단점/주의 | 대표 사용처 |
|---|---|---|---|---|---|
| ANNOTATION | 애노테이션 존재 여부 | `classes`(애노테이션 타입) | 선언적, 명확 | 메타 조합이 복잡하면 한계 | 계층별 스테레오타입 또는 커스텀 태그 기반 스캔 |
| ASSIGNABLE_TYPE | 상속/구현 관계 | `classes`(타입) | 추상화 레벨로 제어 | 계층이 광범위하면 과포함 | 특정 베이스 타입 구현체 모듈화 |
| ASPECTJ | AspectJ 타입 패턴 | `pattern` | 패키지/이름 규칙에 강함 | 정규식 아님(혼동 주의), 표현식 검증 필요 | 레이어링/네이밍 정책에 맞춘 대량 매칭 |
| REGEX | FQCN 정규표현식 | `pattern` | 정규식의 유연성 | 과매칭 위험, 이스케이프 번거로움 | 이름 규칙 정교 제어 |
| CUSTOM | 임의 로직 | `classes`(TypeFilter 구현) | 최강의 표현력 | 구현 비용/복잡도 | 조직 표준/보안 규칙 강제, 대규모 모듈 정책 |

## 7) 문제 해결 체크리스트

1. 스캔 범위가 지나치게 넓지 않은가? `basePackages`를 축소.
2. 기본 필터와 포함/제외 필터가 충돌하지 않는가? 의도대로 `useDefaultFilters` 설정.
3. `ASPECTJ` vs `REGEX`를 혼동하지 않았는가? 표현식 문법을 재확인.
4. `CUSTOM` 필터가 클래스 로딩을 유발하지 않는가? `MetadataReader` 사용 여부 점검.
5. 테스트/운영 프로파일에서 동일한 스캔 규칙을 재사용할 때 **환경 차이**로 누락/과포함이 없는가?

## 8) 버전/호환성 비고 (Spring Framework 5.x / Spring Boot 2.7.x 맥락)

- 본 항목은 Spring 4.x 이후로 안정적으로 유지되어 왔으며, Spring Boot 2.7.15/2.7.18에서도 동일한 의미를 가집니다.
- Spring Boot 3.x(Framework 6.x)로의 마이그레이션 시에도 `FilterType` 의미 자체는 변하지 않으나, 클래스/패키지 이동(Jakarta 전환)으로 **애노테이션 FQCN**이 바뀌는 경우가 있으니 주의하십시오.

## 9) 단계별 적용 가이드 (Step-by-Step)

1. 스캔 범위 결정: `basePackages`를 최소 단위로 설정.
2. 기본 필터 정책 선택: 기본 스테레오타입을 유지하면 `useDefaultFilters=true`(기본). 전면 재정의 시 `false`.
3. 포함 규칙 설계: 가장 단순한 기준부터(`ANNOTATION`/`ASSIGNABLE_TYPE`) → 필요 시 `ASPECTJ`/`REGEX`로 확장.
4. 제외 규칙 설계: 테스트 더블, 샘플, 내부 전용 구현 등 제외 목록을 명시.
5. 커스텀 필요성 평가: 네이밍/패키지/애노테이션 조합만으로 해결 불가하면 `CUSTOM`(`TypeFilter`)로 구현.
6. 검증: 작은 샘플 모듈에서 먼저 적용 후, 실제 모듈로 확대. 충돌/누락을 로그로 점검.
7. 문서화: 팀 규칙을 README/Wiki로 고정하여 신규 모듈/인원이 일관되게 적용.

---

작성자 노트: 본 문서는 Spring 2.7.15 환경(Swagger v3, SpringDoc 1.7, Maven, Ubuntu 20.04/CentOS 7)을 기준으로 설명을 정리했습니다.
