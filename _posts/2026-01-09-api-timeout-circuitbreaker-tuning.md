---
title: 'API 타임아웃과 서킷 브레이커, 운영 값은 어떻게 잡아야 할까?'
date: 2026-01-09 10:00:00 +0900
categories: [Backend, Architecture]
tags: [resilience, timeout, circuit-breaker, msa]
---

## 한 줄 요약
> 외부 API 호출의 **타임아웃**은 **P99 Latency(응답 시간 99 percentile)를 기준**으로 설정하고, **서킷 브레이커**는 장애를 빠르게 감지하여 **연쇄 실패(Cascading Failure)를 막는 것**을 목표로, 실패율 임계치와 상태 전이 시간을 신중하게 설정해야 합니다. '감'이 아닌 '데이터' 기반의 튜닝이 핵심입니다.

---

## 배경
- **문제**: 우리 서비스가 호출하는 외부 API(e.g., PG사 결제 API)가 갑자기 느려졌습니다. 우리 서버의 스레드들은 모두 해당 API의 응답을 기다리며 대기(blocking) 상태에 빠졌고, 결국 모든 스레드가 고갈되어 다른 정상적인 요청까지 처리하지 못하는 '연쇄 실패'로 이어졌습니다.
- **고민**: 타임아웃을 1초로 걸었더니, 평소 1.2초 걸리던 정상 요청까지 모두 실패 처리됩니다. 서킷 브레이커를 적용했지만, 너무 민감하게 열려서(open) 장애가 아님에도 API 호출을 차단해버립니다.
- **목표**: 안정적인 시스템을 위한 회복탄력성(Resilience) 패턴의 핵심인 타임아웃과 서킷 브레이커의 역할을 이해하고, 모니터링 데이터에 기반하여 적절한 운영 값을 설정하는 실전적인 가이드를 알아봅니다.

---

## 결론 먼저: 데이터 기반의 설정 원칙

- ✅ **1단계: 기준 지표 수집 (모니터링)**
    - 타임아웃과 서킷 브레이커를 설정하기 전에, 대상 API의 **평상시 응답 시간 분포(Latency Distribution)**를 반드시 측정해야 합니다.
    - **핵심 지표**: 평균(Avg), P50(Median), P95, **P99**, P99.9 응답 시간.

- ✅ **2단계: 타임아웃 (Timeout) 설정**
    - **원칙**: "어쩌다 한 번 느린 정상 요청을 실패시키지 않으면서, 진짜 문제 상황은 빠르게 감지한다."
    - **설정 값**: **P99 응답 시간의 1.5배 ~ 2배** 사이에서 시작하는 것을 권장합니다.
    - **예시**: P99 응답 시간이 800ms라면, 타임아웃은 1.2초 ~ 1.5초 정도로 설정합니다. 이렇게 하면 정상적인 요청의 99% 이상은 성공시키면서, 비정상적으로 길어지는 요청은 빠르게 끊어내 내 시스템의 스레드를 보호할 수 있습니다.

- ✅ **3단계: 서킷 브레이커 (Circuit Breaker) 설정**
    - **원칙**: "외부 시스템이 아프면, 더 이상 때리지(호출하지) 말고 잠시 격리한다."
    - **핵심 파라미터 튜닝**:
        - **`failureRateThreshold` (실패율 임계치)**: `50%`. 일반적으로 50% 이상의 요청이 실패하면 문제가 있다고 판단합니다.
        - **`minimumNumberOfCalls` (최소 호출 수)**: `100`. 서킷을 열지 말지 판단하기 위한 최소한의 통계(모수) 샘플. 너무 작으면 한두 번의 실패로도 서킷이 열릴 수 있습니다.
        - **`waitDurationInOpenState` (Open 상태 유지 시간)**: `60초`. 서킷이 열린 후, 외부 시스템이 복구될 시간을 주는 '격리 시간'. 이 시간 동안은 API 호출이 즉시 실패합니다.
        - **`permittedNumberOfCallsInHalfOpenState` (Half-Open 상태에서의 테스트 호출 수)**: `10`. Open 상태가 끝나면, 시험 삼아 몇 개의 요청을 보내보고 성공하면 서킷을 닫습니다.

---

## 본문

### 1) 타임아웃: 무한정 기다리지 않기

타임아웃은 외부 시스템 호출 시, 지정된 시간 안에 응답이 오지 않으면 해당 호출을 실패로 간주하고 연결을 끊는 가장 기본적인 방어 장치입니다.

- **Connection Timeout**: 외부 서버와 TCP 연결을 맺기까지의 대기 시간. 보통 1~2초로 짧게 설정합니다.
- **Read Timeout (Socket Timeout)**: 연결은 맺어졌으나, 서버가 데이터를 보내주기까지의 대기 시간. 우리가 주로 튜닝하는 타임아웃입니다.

**왜 P99를 기준으로 삼아야 할까?**
- **평균(Average)의 함정**: 평균 응답 시간은 소수의 매우 느린 요청들 때문에 왜곡될 수 있습니다.
- **P50(Median)**: 너무 타이트합니다. 정상 요청의 절반을 실패시킬 수 있습니다.
- **P99 (99th Percentile)**: "정상적인 요청 중 99%는 이 시간 안에 응답이 온다"는 의미입니다. 이 값을 기준으로 하면 대부분의 정상 요청은 보호하면서, 정말로 문제가 생긴 소수의 '꼬리(tail)' 요청만 차단하여 안정성과 사용자 경험의 균형을 맞출 수 있습니다.

### 2) 서킷 브레이커: 연쇄 실패를 막는 전기 차단기

타임아웃만으로는 부족합니다. 외부 API가 완전히 다운되면, 모든 요청이 타임아웃 시간까지 기다렸다가 실패하게 됩니다. 결국 모든 스레드가 타임아웃을 기다리며 고갈되는 현상은 막을 수 없습니다.

서킷 브레이커는 이러한 상황을 감지하여, 외부 API 호출 시도를 **일시적으로 완전히 차단**하고 즉시 실패를 반환함으로써 내 시스템의 자원을 보호합니다.

**서킷 브레이커의 3가지 상태:**
1.  **`CLOSED` (닫힘)**: 평상시 상태. 모든 요청이 정상적으로 외부 API로 전달됩니다. 실패 카운트를 계속 기록합니다.
2.  **`OPEN` (열림)**: 실패율이 임계치를 넘으면 서킷이 열립니다. 이 상태에서는 정해진 시간(`waitDurationInOpenState`) 동안 API 호출을 시도조차 하지 않고 즉시 `CallNotPermittedException` 예외를 발생시킵니다. (Fallback 로직이 있다면 실행됨)
3.  **`HALF-OPEN` (반-열림)**: Open 상태에서 정해진 시간이 지나면, 서킷이 이 상태로 바뀝니다. 시험적으로 몇 개의 요청(`permittedNumberOfCallsInHalfOpenState`)을 보내봅니다.
    - 이 테스트 요청들이 **성공하면** → `CLOSED` 상태로 전환 (서비스 복구)
    - 이 테스트 요청들이 **실패하면** → 다시 `OPEN` 상태로 전환 (격리 시간 연장)

**구현: Resilience4j 예시**
- 가장 널리 쓰이는 Java용 회복탄력성 라이브러리입니다.

**`build.gradle`**
```groovy
implementation 'io.github.resilience4j:resilience4j-spring-boot2:1.7.0'
implementation 'org.springframework.boot:spring-boot-starter-aop'
```

**`application.yml`**
```yaml
resilience4j.circuitbreaker:
  instances:
    paymentApi: # 서킷 브레이커 이름
      registerHealthIndicator: true
      failureRateThreshold: 50
      minimumNumberOfCalls: 100
      automaticTransitionFromOpenToHalfOpenEnabled: true
      waitDurationInOpenState: 60s
      permittedNumberOfCallsInHalfOpenState: 10
      slidingWindowType: COUNT_BASED
      slidingWindowSize: 100
```
- `slidingWindowSize: 100`: 최근 100개의 호출을 기준으로 실패율을 계산합니다. `minimumNumberOfCalls`와 같은 값으로 설정하는 것이 직관적입니다.

**서비스에 적용:**
```java
@Service
public class PaymentService {

    private final PaymentApiClient paymentApiClient;

    // ...

    @CircuitBreaker(name = "paymentApi", fallbackMethod = "fallbackProcessPayment")
    public PaymentResponse processPayment(PaymentRequest request) {
        // 외부 PG사 API 호출
        return paymentApiClient.requestPayment(request);
    }

    // Fallback 메서드: 서킷이 열렸을 때 대신 실행될 로직
    private PaymentResponse fallbackProcessPayment(PaymentRequest request, Throwable t) {
        log.warn("Payment API 서킷이 열렸습니다. Fallback 로직 실행.", t);
        // e.g., '결제 대기' 상태로 주문을 저장하고, 나중에 재시도하도록 함
        return PaymentResponse.createPendingResponse(request.getOrderId());
    }
}
```

**실전 포인트**:
- **타임아웃 vs 서킷 브레이커**: 타임아웃은 **단일 요청**의 대기 시간을 제어하고, 서킷 브레이커는 **여러 요청**의 통계를 바탕으로 **외부 시스템 전체**의 장애를 판단합니다. 둘은 상호 보완적이므로 함께 사용해야 합니다.
- **Fallback의 중요성**: 서킷이 열렸을 때 사용자에게 무작정 에러를 보여주는 것보다, "잠시 후 다시 시도해주세요" 메시지를 보여주거나, 비동기 처리로 전환하는 등 부분적으로라도 기능을 제공하는 것이 좋습니다.
- **동적 튜닝**: 여기서 제시된 값들은 '시작을 위한 좋은 기본값'일 뿐입니다. 실제 운영 환경의 트래픽 패턴과 비즈니스 중요도에 따라 이 값들은 지속적으로 모니터링하고 튜닝해야 합니다. 예를 들어, 핵심적인 API일수록 서킷을 더 보수적으로 열고, 덜 중요한 API는 더 너그럽게 설정할 수 있습니다.
- **재시도(Retry)와의 조합**: 타임아웃으로 인한 일시적인 네트워크 오류는 재시도(Retry) 패턴으로 해결할 수 있습니다. 하지만 서킷이 열린 상태에서는 재시도를 하면 안 됩니다. `Retry` → `CircuitBreaker` → `Timeout` 순서로 방어막을 구축하는 것이 일반적입니다.
