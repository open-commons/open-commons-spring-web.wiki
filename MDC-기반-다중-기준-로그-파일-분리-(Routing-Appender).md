# MDC 기반 다중 기준 로그 파일 분리 (Routing Appender)

이 문서는 SpringBoot + Log4j2 환경에서 `MDC` 값을 기반으로 두 개 이상의 기준(`feature`, `tenant` 등)을 조합하여 로그를 분리 기록하는 방법을 설명합니다.

---

## 1. 목적 및 필요성

기존에는 단일 기준(예: `feature`)으로 로그를 분리했다면, 복합적인 기준(예: `feature + tenant`)으로 분리해야 하는 요구사항이 존재합니다.

이를 통해 다음과 같은 장점이 있습니다:

- **멀티 테넌트** 시스템에서 테넌트 단위 로그 파일 기록 가능
- **기능별 + 사용자 구분** 로그 분석 가능
- 로그 검색/보관 효율성 향상

---

## 2. MDC 설정 예

```java
MDC.put("feature", "user");
MDC.put("tenant", "corpA");
```

---

## 3. log4j2.yml 설정 예 (Routing Appender + 다중 MDC)

```yaml
Routing:
  name: FeatureTenantRouting
  Routes:
    pattern: "$${ctx:feature:-default}_$${ctx:tenant:-common}"
    Route:
      - key: "default_common"
        RollingFile:
          name: "Rolling-default_common"
          fileName: "${logpath}/${logfile-name}.log"
          filePattern: "${logpath}/${logfile-name}-%d{yyyy-MM-dd}.log.gz"
          PatternLayout:
            pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
          Policies:
            TimeBasedTriggeringPolicy:
              interval: 1
      - RollingFile:
          name: "Rolling-${ctx:feature}_${ctx:tenant}"
          fileName: "${logpath}/${ctx:feature}_${ctx:tenant}/${logfile-name}-${ctx:feature}_${ctx:tenant}.log"
          filePattern: "${logpath}/${ctx:feature}_${ctx:tenant}/${logfile-name}-${ctx:feature}_${ctx:tenant}-%d{yyyy-MM-dd}.log.gz"
          PatternLayout:
            pattern: "%d{yyyy-MM-dd HH:mm:ss} | %10t | %5p | %m (%C.java:%L)%n"
          Policies:
            TimeBasedTriggeringPolicy:
              interval: 1
```

---

## 4. 주의사항

| 항목 | 설명 |
|------|------|
| `pattern` | 반드시 `$${ctx:...}` 문법 사용 (Log4j2의 delayed evaluation) |
| fallback 값 | `:-default` 또는 `:-common` 방식으로 fallback 설정 가능 |
| 폴더 경로 | 조합된 값으로 디렉토리 경로를 생성하므로 **중복 충돌 방지** 필요 |
| 로그 파일 경로 | 명확한 조합 규칙 지정 (예: `feature_tenant`) |

---

## 5. 정리

| 기능 | 지원 여부 | 설명 |
|------|-----------|------|
| 단일 기준 로그 분리 (feature) | ✅ | 기존 방식 |
| 복수 기준 로그 분리 (feature + tenant) | ✅ | Routing Appender + 복합 key 조합 |
| 3개 이상 기준 | ✅ | 유지보수 측면에서 패턴 설계 주의 필요 |

---

## 적용 환경

- **Spring Boot**: 2.7.15
- **Log4j2**: 2.17.2
- **Logging 구현 방식**: `RoutingAppender` + `MDC(ThreadContext)` 기반 동적 로그 파일 생성

---
