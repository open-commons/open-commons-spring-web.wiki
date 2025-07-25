# Log4j2에서 Logger.level과 Appender.Filter의 관계 정리

이 문서는 Log4j2 기반 로깅 설정에서 `Logger.level`과 `Appender.Filter` (ThresholdFilter, LevelRangeFilter 등)의 관계 및 우선순위에 대해 설명합니다.

---

## 1. 기본 개념

- `Logger.level`: **로깅 요청을 수락할 최소 레벨**을 결정
- `Appender.Filters`: **실제로 로그가 기록될 수 있는지 여부**를 추가로 결정

---

## 2. 로그 생성 결정 흐름

```
로그 출력 여부 = Logger.level을 통과하고 AND Appender.Filter도 통과해야 출력됨
```

| 단계 | 필터링 대상 | 조건 | 결과 |
|------|-------------|------|------|
| 1️⃣ | Logger.level | 로그 메시지의 레벨이 Logger.level 이상 | 통과 시 Appender로 전달 |
| 2️⃣ | Appender.Filters | Appender에 필터가 있으면 해당 필터 조건도 만족해야 함 | 최종 출력 결정 |

---

## 3. 예제 시나리오

### ✅ 예시 1: ThresholdFilter 충돌

- `Logger.level = DEBUG`
- `Appender.ThresholdFilter.level = INFO`
- 로그: `logger.debug("디버그 로그")`

**결과**: 출력되지 않음 (`DEBUG`는 Appender에서 차단됨)

---

### ✅ 예시 2: 반대 충돌

- `Logger.level = INFO`
- `Appender.LevelRangeFilter = DEBUG ~ WARN`
- 로그: `logger.debug("디버그 로그")`

**결과**: 출력되지 않음 (`Logger.level` 단계에서 차단됨)

---

### ✅ 예시 3: 모두 통과

- `Logger.level = DEBUG`
- `Appender.LevelRangeFilter = DEBUG ~ WARN`
- 로그: `logger.warn("경고 로그")`

**결과**: 출력됨 (두 조건 모두 통과)

---

## 4. 실무 권장 전략

| 상황 | 설정 추천 |
|------|------------|
| 로그 전반 제한 | `Logger.level`만 사용해도 충분 |
| 로그를 레벨별로 분리 저장 | `Appender.Filters` 적극 활용 |
| 조건 복잡성 최소화 | `Logger.level = DEBUG` + Appender에 필터로 레벨 분기 |

---

## 5. 시각적 비유

> **“Logger는 통과 티켓을 주는 역할이고, Appender.Filter는 입장 허가를 내리는 보안 게이트다.”**

---

## 6. 실무 예제 (레벨별 파일 분리)

```yaml
Loggers:
  Logger:
    - name: "kr.co.ymtech"
      level: debug
      additivity: false
      AppenderRef:
        - ref: ConsoleAppender
        - ref: WarnFileAppender
        - ref: ErrorFileAppender

Appenders:
  Console:
    name: ConsoleAppender
    PatternLayout: { pattern: "%d %p %c{1.} [%t] %m%n" }

  RollingFile:
    name: WarnFileAppender
    fileName: warn.log
    Filters:
      LevelRangeFilter:
        minLevel: WARN
        maxLevel: WARN
        onMatch: ACCEPT
        onMismatch: DENY

  RollingFile:
    name: ErrorFileAppender
    fileName: error.log
    Filters:
      ThresholdFilter:
        level: ERROR
        onMatch: ACCEPT
        onMismatch: DENY
```

- `logger.debug()` → 콘솔만 출력
- `logger.warn()` → 콘솔 + warn.log 출력
- `logger.error()` → 콘솔 + error.log 출력

---

## 7. 요약

| 항목 | 설명 |
|------|------|
| Logger.level | 로그 메시지가 전달될지 여부를 결정 |
| Appender.Filter | 해당 로그가 출력될 Appender를 결정 |
| 우선순위 | 둘 다 만족해야 출력됨 (AND 조건) |
