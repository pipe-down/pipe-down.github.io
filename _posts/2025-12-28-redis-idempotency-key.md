---
title: 'Redis로 멱등성(Idempotency) 키 설계하기 (결제/예약)'
date: 2025-12-28 10:00:00 +0900
categories: [Backend, Architecture]
tags: [redis, idempotency, distributed-system, payment]
---

## 한 줄 요약
> **멱등성(Idempotency)**이란 동일한 요청을 여러 번 보내도 단 한 번만 실행됨을 보장하는 성질로, **Redis의 `SETNX` (SET if Not eXists) 명령어**를 활용하면 분산 환경에서도 **결제, 예약, 포인트 적립** 등에서 중복 실행을 효과적으로 방지할 수 있습니다.

---

## 배경
- **문제**: 사용자가 결제 버튼을 여러 번 클릭하거나, 네트워크 타임아웃으로 재요청을 보내는 경우, 동일한 결제가 중복으로 처리될 수 있습니다. 이는 심각한 비즈니스 손실로 이어집니다.
- **상황**: 포인트 적립 API에 중복 요청이 들어와 한 사용자에게 포인트가 두 번 적립되었습니다. 예약 시스템에서는 동일한 좌석이 두 명에게 동시에 배정되는 상황도 발생했습니다.
- **목표**: 멱등성 개념을 이해하고, Redis를 이용해 '요청 고유 키'를 관리함으로써 분산 환경의 여러 서버에서도 동일한 요청이 단 한 번만 처리되도록 보장하는 멱등성 키 시스템을 설계합니다.

---

## 결론 먼저
- ✅ **멱등성이란?**: `f(f(x)) = f(x)`. 연산을 여러 번 적용해도 결과가 달라지지 않는 성질. `GET`, `PUT`, `DELETE`는 멱등성을 가지지만, `POST`나 `PATCH`는 그렇지 않아 별도의 처리가 필요합니다.
- ✅ **멱등성 키 (Idempotency-Key)**: 클라이언트가 생성하는 **요청별 고유 식별자**. (e.g., `UUID`) 이 키를 HTTP 헤더(e.g., `Idempotency-Key: {UUID}`)에 담아 서버에 전송합니다.
- ✅ **Redis `SETNX` 활용**: `SET {key} {value} NX` 명령어는 **key가 존재하지 않을 때만** 값을 설정합니다. 이 명령어의 원자성(Atomic)을 이용하면 여러 서버에서 동시에 요청이 들어와도 단 하나의 서버만 '최초의 요청'으로 인정받게 할 수 있습니다.
- ✅ **구현 로드맵**:
    1. **요청 수신**: 클라이언트로부터 `Idempotency-Key` 헤더를 받는다.
    2. **Redis 확인**: `SET idempotency-key: {key} IN_PROGRESS NX EX {timeout}` 명령어로 키의 존재 여부를 확인하고, '처리 중' 상태로 선점한다.
    3. **분기 처리**:
        - `SETNX` **성공**: 최초 요청. 실제 비즈니스 로직(결제, 예약 등)을 처리한다.
        - `SETNX` **실패**: 중복 요청. Redis에서 기존 요청의 처리 상태(`IN_PROGRESS` or `COMPLETED`)를 확인하고 적절히 응답한다.
    4. **결과 저장**: 비즈니스 로직이 성공하면, `SET idempotency-key: {key} COMPLETED {responseBody}` 형태로 최종 응답을 저장한다.

---

## 본문

### 1) 왜 멱등성이 중요한가? (feat. 중복 결제)

사용자가 모바일 앱에서 '결제하기' 버튼을 눌렀다고 가정해봅시다.
1.  클라이언트 → 서버: `POST /payments` 요청 전송
2.  서버: DB에 결제 기록 저장, PG사 결제 요청 등 처리 중...
3.  클라이언트: 서버로부터 응답이 늦게 오자(네트워크 지연), 타임아웃으로 판단하고 동일한 요청을 다시 보냄.
4.  서버: 두 번째 요청을 받아 또다시 결제 로직 실행. **결과: 중복 결제 발생!**

이러한 문제를 막기 위해, 서버는 두 번째 요청이 첫 번째 요청과 동일하다는 것을 인지하고, 실제 결제 로직을 다시 실행하는 대신 이전에 처리했던 결과를 그대로 반환해야 합니다. 이것이 멱등성 보장의 핵심입니다.

### 2) Redis `SETNX`를 이용한 멱등성 키 구현

Redis의 `SET key value [EX seconds] [PX milliseconds] [NX|XX]` 명령어는 매우 유용한 옵션들을 제공합니다.
- `NX`: **Not eXists**. key가 존재하지 않을 때만 set을 수행합니다.
- `XX`: **eXists**. key가 존재할 때만 set을 수행합니다.
- `EX seconds`: 지정된 시간(초) 후에 key를 자동으로 삭제합니다. (Expire)

이 중 `NX` 옵션이 멱등성 구현의 핵심입니다.

#### **구현 로직 (AOP 또는 인터셉터 활용)**

전체 로직을 AOP 어노테이션(`@Idempotent`)으로 만들어 비즈니스 코드와 분리하는 것이 좋습니다.

**1. 어노테이션 정의**
```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Idempotent {
}
```

**2. AOP Aspect 구현**
```java
@Aspect
@Component
@RequiredArgsConstructor
public class IdempotencyAspect {

    private final RedisTemplate<String, Object> redisTemplate;
    private static final String IDEMPOTENCY_KEY_PREFIX = "idempotency-key:";
    
    @Around("@annotation(com.myapp.Idempotent)")
    public Object handleIdempotency(ProceedingJoinPoint joinPoint) throws Throwable {
        
        HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();
        String idempotencyKey = request.getHeader("Idempotency-Key");

        if (idempotencyKey == null || idempotencyKey.isEmpty()) {
            return joinPoint.proceed(); // 키가 없으면 멱등성 체크 스킵
        }

        String redisKey = IDEMPOTENCY_KEY_PREFIX + idempotencyKey;
        ValueOperations<String, Object> ops = redisTemplate.opsForValue();

        // 1. 키를 'IN_PROGRESS' 상태로 선점 시도 (만료 시간 5초)
        Boolean isFirstRequest = ops.setIfAbsent(redisKey, "IN_PROGRESS", 5, TimeUnit.SECONDS);

        if (Boolean.FALSE.equals(isFirstRequest)) {
            // 2. 중복 요청인 경우, 기존 처리 상태 확인
            Object storedResult = ops.get(redisKey);
            if ("IN_PROGRESS".equals(storedResult)) {
                // 다른 스레드가 아직 처리 중 -> 충돌 응답
                throw new ResponseStatusException(HttpStatus.CONFLICT, "Request is already in progress.");
            }
            // 처리가 완료된 경우 -> 저장된 결과 반환
            return storedResult;
        }

        try {
            // 3. 최초 요청인 경우, 실제 비즈니스 로직 실행
            Object result = joinPoint.proceed();
            
            // 4. 결과 저장 (만료 시간 1시간)
            ops.set(redisKey, result, 1, TimeUnit.HOURS);
            return result;
        } catch (Throwable throwable) {
            // 5. 에러 발생 시 키 삭제
            redisTemplate.delete(redisKey);
            throw throwable;
        }
    }
}
```

**3. 컨트롤러에 적용**
```java
@RestController
@RequiredArgsConstructor
public class PaymentController {

    private final PaymentService paymentService;

    @Idempotent // (적용!)
    @PostMapping("/payments")
    public ResponseEntity<PaymentResponse> processPayment(@RequestBody PaymentRequest request) {
        PaymentResponse response = paymentService.process(request);
        return ResponseEntity.ok(response);
    }
}
```
- 이제 클라이언트가 `Idempotency-Key` 헤더를 포함하여 `/payments` API를 호출하면, `IdempotencyAspect`가 먼저 동작하여 중복 요청을 걸러냅니다.

### 3) 고려사항 및 엣지 케이스

- **키 만료 시간(TTL) 설정**:
    - `IN_PROGRESS` 상태의 키 만료 시간은 예상되는 최대 처리 시간보다 약간 길게 설정해야 합니다. 너무 짧으면 처리가 끝나기 전에 키가 만료되어 중복 요청이 허용될 수 있습니다.
    - `COMPLETED` 상태의 키 만료 시간은 비즈니스 정책에 따라 결정합니다. (e.g., 하루 동안 멱등성 보장)

- **원자성 보장**: `SETNX`와 `EXPIRE`를 따로 호출하면 두 명령어 사이에 서버가 다운될 경우 키가 영원히 남을 수 있습니다. 반드시 `SET key value NX EX timeout` 처럼 한 번의 원자적인 명령어로 실행해야 합니다.

- **응답 객체 직렬화**: Redis에 저장하고 다시 읽어오려면 응답 객체(`PaymentResponse`)는 JSON 등으로 직렬화/역직렬화가 가능해야 합니다. (Jackson, Gson 등)

**실전 포인트**:
- **멱등성 키 생성 주체**: 멱등성 키는 반드시 **클라이언트**가 생성해야 합니다. 서버가 생성하면 재시도되는 각 요청을 새로운 요청으로 오인하게 됩니다.
- **어떤 요청에 적용할까?**: 모든 `POST` 요청에 멱등성을 적용할 필요는 없습니다. 금전적 처리, 데이터의 중요한 상태 변경 등 **부수 효과(Side Effect)가 치명적인** 요청에 선별적으로 적용하는 것이 좋습니다.
- 이 구현은 기본적인 개념을 보여주기 위한 것이며, 실제 운영 환경에서는 Redisson 같은 라이브러리의 분산 락(Distributed Lock)과 조합하여 더 정교하게 구현하거나, `Lua Script`를 사용하여 여러 Redis 명령어를 원자적으로 실행하는 것을 고려해볼 수 있습니다.
