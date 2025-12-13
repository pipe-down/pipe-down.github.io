---
title: 로그 추적(MDC/traceId) 넣는 최소 구현
date: 2025-12-22 10:00:00 +0900
categories: [Spring Boot, Logging]
tags: [spring, logging, mdc, traceid, slf4j]
---

## 한 줄 요약
> SLF4J의 **MDC(Mapped Diagnostic Context)**와 **서블릿 필터(Filter)**를 사용하면, 코드 수정 없이 모든 로그에 **traceId**를 자동으로 포함시켜 분산 환경에서도 특정 요청의 전체 처리 과정을 손쉽게 추적할 수 있습니다.

---

## 배경
- **문제**: MSA(Microservice Architecture) 환경에서 장애가 발생했습니다. 사용자의 요청 하나가 여러 서비스를 거치며 처리되는데, 어느 서비스에서 에러가 났는지 파악하기 위해 각 서버의 로그 파일을 모두 뒤져야 합니다.
- **상황**: 로그는 시간 순서대로 쌓여있을 뿐, 어떤 로그가 어떤 요청에 의해 발생했는지 연결할 방법이 없습니다. 결국 감으로 원인을 추측하거나, 전체 로그를 눈으로 훑으며 야근하게 됩니다.
- **목표**: 모든 로그에 요청별 고유 식별자(`traceId`)를 부여하여, 특정 요청이 남긴 모든 로그를 한 번에 필터링해서 볼 수 있는 최소한의 로그 추적 시스템을 구축합니다.

---

## 결론 먼저
- ✅ **MDC(Mapped Diagnostic Context)**: SLF4J에서 제공하는 기능으로, **스레드 로컬(ThreadLocal)**을 사용하여 현재 스레드의 컨텍스트에 맵(Map) 형태로 데이터를 저장합니다. 여기에 `traceId`를 넣어두면, 이후 해당 스레드에서 발생하는 모든 로그에 `traceId`를 포함시킬 수 있습니다.
- ✅ **구현 전략**:
    1.  **Logback 설정**: `logback-spring.xml`의 로그 패턴에 `%X{key}` 형식을 추가하여 MDC에 저장된 값을 출력하도록 설정합니다. (e.g., `[%X{traceId}]`)
    2.  **서블릿 필터(Filter) 구현**: HTTP 요청이 들어올 때마다 고유한 `traceId`를 생성하여 MDC에 `put`하고, 요청 처리가 끝나면 `remove`합니다.
- ✅ **핵심**: 이 방식을 사용하면 비즈니스 로직(Service, Controller)에는 **단 한 줄의 코드 변경도 없이** 모든 로그에 `traceId`가 자동으로 남게 됩니다.

---

## 본문

### 1) MDC의 동작 원리: 스레드 로컬(ThreadLocal)

WAS(Web Application Server, e.g., 톰캣)는 기본적으로 **'스레드 퍼 리퀘스트(Thread-per-Request)'** 모델로 동작합니다. 즉, 각 HTTP 요청은 별도의 스레드에 할당되어 처리됩니다.

MDC는 이 스레드에 '컨텍스트 맵'을 붙여주는 기술입니다.
- `MDC.put("key", "value")`: 현재 스레드의 컨텍스트 맵에 데이터를 저장합니다.
- `MDC.get("key")`: 현재 스레드의 컨텍스트 맵에서 데이터를 조회합니다.
- `MDC.remove("key")`: 현재 스레드의 컨텍스트 맵에서 데이터를 삭제합니다.
- `MDC.clear()`: 현재 스레드의 컨텍스트 맵을 통째로 비웁니다.

이 스레드 로컬 특성 덕분에, 한 번 `MDC.put()`을 해두면 해당 요청이 처리되는 동안 호출되는 모든 메서드(Controller, Service, Repository 등)에서 `traceId`를 계속 꺼내 쓸 수 있습니다.

### 2) 1단계: Logback 설정 파일 수정

먼저 로그를 출력할 때 MDC의 값을 포함하도록 `logback-spring.xml`을 수정합니다.

**`src/main/resources/logback-spring.xml`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <springProperty scope="context" name="LOG_LEVEL" source="logging.level.root" defaultValue="INFO"/>
    
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <!-- 이 부분을 수정 -->
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level [%X{traceId:-NO_TRACE_ID}] %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="${LOG_LEVEL}">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```
- **`[%X{traceId:-NO_TRACE_ID}]`**:
    - `%X{traceId}`: MDC에서 `traceId`라는 키로 저장된 값을 가져와 출력합니다.
    - `:-NO_TRACE_ID`: 만약 `traceId` 값이 없을 경우, 기본값으로 `NO_TRACE_ID`를 출력합니다.

### 3) 2단계: TraceId를 관리하는 서블릿 필터 구현

이제 모든 HTTP 요청의 시작과 끝에서 `traceId`를 생성하고 제거하는 필터를 만듭니다.

```java
import org.slf4j.MDC;
import org.springframework.stereotype.Component;

import javax.servlet.*;
import java.io.IOException;
import java.util.UUID;

@Component
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) 
            throws IOException, ServletException {
        
        // 1. traceId 생성
        String traceId = UUID.randomUUID().toString().substring(0, 8);
        MDC.put("traceId", traceId);

        try {
            // 2. 다음 필터 또는 서블릿으로 요청 전달
            chain.doFilter(request, response);
        } finally {
            // 3. 요청 처리가 끝나면 MDC에서 traceId 제거
            MDC.remove("traceId");
        }
    }
}
```
**핵심 포인트**:
1.  **`traceId` 생성**: 요청이 들어올 때마다 `UUID`를 이용해 고유한 ID를 생성합니다. (여기서는 8자리로 축약)
2.  **MDC 저장**: 생성한 `traceId`를 MDC에 저장합니다. 이제부터 이 요청을 처리하는 스레드의 모든 로그에 `traceId`가 포함됩니다.
3.  **`finally` 블록에서 제거**: 요청 처리가 성공하든, 예외가 발생하여 끝나든 **반드시** MDC에서 `traceId`를 제거해야 합니다. 그렇지 않으면 WAS의 스레드 풀이 스레드를 재사용할 때, 이전 요청의 `traceId`가 다음 요청의 로그에 남는 심각한 문제가 발생할 수 있습니다.

### 4) 결과 확인

이제 애플리케이션을 실행하고 아무 API나 호출해 보면, 콘솔 로그가 다음과 같이 찍히는 것을 볼 수 있습니다.

```
2025-12-22 10:00:01.123 [http-nio-8080-exec-1] INFO  [a1b2c3d4] com.myapp.controller.MemberController - Member list requested.
2025-12-22 10:00:01.125 [http-nio-8080-exec-1] INFO  [a1b2c3d4] com.myapp.service.MemberService - Finding all members.
2025-12-22 10:00:01.234 [http-nio-8080-exec-2] INFO  [e5f6g7h8] com.myapp.controller.ItemController - Item details requested for id: 1
2025-12-22 10:00:01.236 [http-nio-8080-exec-1] INFO  [a1b2c3d4] com.myapp.repository.MemberRepository - Found 10 members from DB.
2025-12-22 10:00:01.237 [http-nio-8080-exec-2] INFO  [e5f6g7h8] com.myapp.service.ItemService - Finding item with id: 1
```
- `exec-1` 스레드에서 처리된 요청의 모든 로그에는 `[a1b2c3d4]`라는 동일한 `traceId`가 찍힙니다.
- `exec-2` 스레드에서 처리된 다른 요청에는 `[e5f6g7h8]`이라는 다른 `traceId`가 찍힙니다.
- 이제 Logstash, Splunk, ELK 같은 로그 관리 시스템에서 `traceId: a1b2c3d4`로 필터링하면, 특정 요청이 남긴 모든 발자취를 한눈에 볼 수 있습니다.

**실전 포인트 (MSA 확장):**
- MSA 환경에서는 A 서비스가 B 서비스를 HTTP 호출할 때, `traceId`를 HTTP 헤더(e.g., `X-Trace-Id`)에 담아 전파해야 합니다.
- B 서비스는 요청을 받으면 헤더에 `X-Trace-Id`가 있는지 확인하고, 있으면 그 값을 사용하고 없으면 새로 생성하는 로직을 필터에 추가해야 합니다.
- 이런 과정을 자동화해주는 것이 **Spring Cloud Sleuth**, **Zipkin**, **Brave** 같은 분산 추적(Distributed Tracing) 라이브러리입니다. 하지만 그 근본 원리는 오늘 구현한 MDC와 필터를 이용한 방식과 동일합니다.
