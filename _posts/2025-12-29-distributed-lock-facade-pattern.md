---
title: '분산 락(Distributed Lock) 적용 위치: Facade 패턴을 써야 하는 이유'
date: 2025-12-29 10:00:00 +0900
categories: [Backend, Architecture]
tags: [distributed-lock, redis, redisson, transaction, facade-pattern]
---

## 한 줄 요약
> 분산 락은 DB 트랜잭션의 범위를 넘어서는 외부 시스템과의 동기화가 필요할 때 사용하며, **락 획득/해제 로직과 트랜잭션 로직을 분리**하기 위해 **Facade 패턴**을 적용하는 것이 바람직합니다. `@Transactional` 메서드 안에서 락을 잡으면 안됩니다.

---

## 배경
- **문제**: Redisson을 이용해 분산 락을 적용해서 재고 차감 로직의 동시성 문제를 해결했습니다. 그런데 `@Transactional`이 붙은 서비스 메서드 안에서 락을 획득하고 해제했더니, **락이 너무 빨리 풀려서** 다른 트랜잭션이 커밋되지 않은 데이터를 읽어가는 문제가 다시 발생했습니다.
- **분석**: `@Transactional`은 AOP 프록시를 통해 메서드 실행이 끝나야 트랜잭션을 커밋합니다. 만약 메서드 내부의 `try-finally`에서 락을 해제하면, **DB 커밋이 완료되기 전에 락이 먼저 풀리는** 타이밍 이슈가 발생합니다.
- **목표**: 분산 락과 DB 트랜잭션의 생명주기가 다름을 이해하고, 이 둘을 안전하게 조합하기 위한 Facade 패턴의 필요성과 구현 방법을 알아봅니다.

---

## 결론 먼저
- ✅ **분산 락은 언제 필요한가?**: 여러 서버 인스턴스가 공유 자원(e.g., 특정 상품 재고)에 동시에 접근하는 것을 막고 싶을 때 사용합니다. `synchronized`는 단일 서버 내에서만 유효하지만, 분산 락은 Redis 등을 이용해 여러 서버에 걸쳐 동기화를 보장합니다.
- ✅ **잘못된 접근**: `@Transactional` 메서드 안에서 락을 잡고 해제하는 것.
    - **이유**: `메서드 종료` → `락 해제` → `트랜잭션 커밋` 순서로 동작. 락이 해제된 직후, 아직 커밋되지 않은 시점에 다른 스레드가 락을 잡고 들어오면 데이터 불일치(Dirty Read)가 발생할 수 있습니다.
- ✅ **올바른 해결책: Facade 패턴**:
    1.  **비즈니스 서비스**: 순수하게 `@Transactional`이 적용된 비즈니스 로직만 담당합니다. (e.g., `StockService`)
    2.  **퍼사드(Facade)**: 트랜잭션이 없는 별도의 클래스에서 분산 락을 획득/해제하고, 내부에서 비즈니스 서비스의 `@Transactional` 메서드를 호출합니다.
    - **동작 순서**: `락 획득` → `트랜잭션 시작` → `메서드 실행` → `트랜잭션 커밋` → `락 해제`. 이 순서를 통해 데이터 정합성을 완벽하게 보장할 수 있습니다.

---

## 본문

### 1) 왜 @Transactional 안에서 락을 잡으면 안될까?

Redisson을 이용한 재고 차감 로직을 잘못된 방식으로 구현한 예시입니다.

**잘못된 예시: `StockService`**
```java
@Service
@RequiredArgsConstructor
public class StockService {

    private final RedissonClient redissonClient;
    private final StockRepository stockRepository;

    @Transactional
    public void decrease(Long itemId) {
        RLock lock = redissonClient.getLock("item:" + itemId);
        try {
            // 락 획득 시도 (10초 대기, 15초 후 자동 해제)
            boolean available = lock.tryLock(10, 15, TimeUnit.SECONDS);
            if (!available) {
                System.out.println("락 획득 실패");
                return;
            }

            // 재고 차감 로직
            Stock stock = stockRepository.findById(itemId).orElseThrow();
            stock.decrease(1);

        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } finally {
            // (문제 지점!) 여기서 락을 해제한다.
            if (lock.isLocked() && lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
        // (커밋 시점) 이 메서드가 완전히 종료된 후, AOP에 의해 트랜잭션이 커밋된다.
    }
}
```
**문제 시나리오**:
1.  **스레드 A**: `decrease()` 메서드를 호출하여 락을 획득하고 재고를 5에서 4로 변경합니다.
2.  **스레드 A**: `finally` 블록에 도달하여 **락을 해제**합니다. 하지만 아직 트랜잭션은 커밋되지 않아 DB에는 재고가 여전히 5입니다.
3.  **스레드 B**: 락이 풀린 것을 확인하고 즉시 락을 획득합니다. `stockRepository.findById()`를 호출하여 DB에서 재고를 조회합니다.
4.  **스레드 B**: 트랜잭션 격리 수준이 `READ_COMMITTED`라면, 아직 커밋되지 않은 스레드 A의 변경사항을 읽지 못하고 **재고를 5로 읽어옵니다.**
5.  **스레드 A**: 뒤늦게 트랜잭션을 커밋합니다. DB 재고가 4로 변경됩니다.
6.  **스레드 B**: 읽어온 재고 5를 기반으로 1을 차감하고, 4로 업데이트하며 커밋합니다.
7.  **최종 결과**: 재고가 3이 되어야 하는데 4가 되는, 데이터 불일치 문제가 발생합니다.

### 2) Facade 패턴으로 락과 트랜잭션 분리하기

이 문제를 해결하기 위해 락과 트랜잭션의 관심사를 분리합니다.

**1. 순수 비즈니스 로직: `StockService`**
- 여기서는 트랜잭션 관리에만 집중하고 락 관련 코드를 모두 제거합니다.
```java
@Service
@RequiredArgsConstructor
public class StockService {
    private final StockRepository stockRepository;

    @Transactional
    public void decrease(Long itemId) {
        Stock stock = stockRepository.findById(itemId)
                .orElseThrow(() -> new EntityNotFoundException());
        stock.decrease(1);
    }
}
```

**2. 락 제어 및 트랜잭션 호출: `StockFacade`**
- Facade는 트랜잭션을 사용하지 않습니다. 오직 락을 제어하고, 내부적으로 `StockService`의 트랜잭션 메서드를 호출하는 역할만 합니다.
```java
@Component
@RequiredArgsConstructor
public class StockFacade {

    private final RedissonClient redissonClient;
    private final StockService stockService;

    public void decreaseStock(Long itemId) {
        RLock lock = redissonClient.getLock("item:" + itemId);
        try {
            boolean available = lock.tryLock(10, 15, TimeUnit.SECONDS);
            if (!available) {
                System.out.println("락 획득 실패");
                return;
            }

            // (핵심) 트랜잭션이 적용된 서비스 메서드 호출
            stockService.decrease(itemId);

        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } finally {
            if (lock.isLocked() && lock.isHeldByCurrentThread()) {
                lock.unlock();
            }
        }
    }
}
```
**개선된 동작 흐름**:
1.  **Facade**: `decreaseStock()`이 호출되면 먼저 **락을 획득**합니다.
2.  **Facade**: `stockService.decrease(itemId)`를 호출합니다.
3.  **AOP Proxy**: `@Transactional`이 붙은 `decrease` 메서드가 호출되었으므로, **새로운 트랜잭션을 시작**합니다.
4.  **Service**: 재고 차감 로직을 실행합니다.
5.  **Service**: 메서드가 정상적으로 종료됩니다.
6.  **AOP Proxy**: 메서드 종료 후 **트랜잭션을 커밋**합니다. DB에 변경사항이 완전히 반영됩니다.
7.  **Facade**: `stockService.decrease()` 호출이 끝나고 `finally` 블록으로 이동하여 **락을 해제**합니다.

이 구조에서는 락이 해제되는 시점에는 이미 DB 커밋이 완료되어 있으므로, 다른 스레드가 락을 획득하고 데이터를 조회해도 정합성이 깨지지 않습니다.

**실전 포인트**:
- **AOP 기반의 분산 락**: Facade 패턴은 개념을 이해하기 좋은 방법이지만, 매번 Facade 클래스를 만드는 것은 번거로울 수 있습니다. 어노테이션 기반의 AOP를 활용하여 락 획득/해제 로직을 공통화하면 훨씬 깔끔하게 코드를 관리할 수 있습니다.
- **`@Transactional`의 self-invocation 문제**: Facade를 쓰는 또 다른 이유는 `@Transactional`의 자기 호출(self-invocation) 문제를 피하기 위함입니다. 만약 `StockService` 내의 트랜잭션이 없는 메서드에서 `decrease()`를 호출했다면, 트랜잭션 프록시를 타지 않아 트랜잭션이 적용되지 않습니다. Facade를 통해 외부에서 호출하면 이 문제를 자연스럽게 해결할 수 있습니다.
- 분산 락은 시스템의 성능과 안정성에 큰 영향을 미칩니다. 락 타임아웃, 재시도 정책, 락의 범위(얼마나 많은 자원을 잠글 것인가) 등을 신중하게 설계해야 합니다.
