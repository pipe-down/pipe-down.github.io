---
title: '@Transactional 전파/격리 레벨 실전 예시'
date: 2025-12-19 10:00:00 +0900
categories: [Spring Boot, JPA]
tags: [spring, transaction, jpa, database]
---

## 한 줄 요약
> `@Transactional`의 **전파(Propagation)** 속성은 트랜잭션의 경계를 설정하고, **격리(Isolation)** 속성은 동시성 문제를 제어합니다. 이 둘을 이해하지 못하면 데이터 정합성이 깨지는 심각한 장애로 이어질 수 있습니다.

---

## 배경
- **문제**: 주문 처리 중 외부 API 호출이 실패했는데, 재고 수량만 줄어들고 주문은 실패 상태로 남았습니다. 또는, 조회 API를 호출할 때마다 데이터가 다르게 보이는 현상이 발생합니다.
- **원인**: `@Transactional`을 단순히 '선언하면 작동하는' 마법으로 생각하고, 내부 동작 원리인 전파와 격리 수준에 대한 이해 없이 사용했기 때문입니다.
- **목표**:
    1. **전파 (Propagation)**: 여러 트랜잭션 메서드가 서로 호출될 때, 트랜잭션을 새로 만들지, 기존 트랜잭션에 합류할지 결정하는 규칙을 이해합니다.
    2. **격리 (Isolation)**: 하나의 트랜잭션이 다른 트랜잭션의 변경 내용을 언제, 어떻게 보게 될지 결정하는 규칙을 이해하고, 동시성 이슈(Dirty Read, Phantom Read 등)를 파악합니다.

---

## 결론 먼저
- ✅ **전파(Propagation)의 핵심, `REQUIRED` vs `REQUIRES_NEW`**:
    - **`REQUIRED` (기본값)**: 가장 널리 쓰이며, **"기존 트랜잭션이 있으면 참여하고, 없으면 새로 시작한다"**는 의미입니다. 대부분의 경우 이 설정으로 충분합니다.
    - **`REQUIRES_NEW`**: **"항상 새로운 트랜잭션을 시작한다"**는 의미. 주로 로그를 남기는 등, **주 로직의 성공/실패와 무관하게 반드시 독립적으로 커밋되어야 하는** 작업에 사용됩니다.

- ✅ **격리(Isolation)의 핵심, `READ_COMMITTED` vs `REPEATABLE_READ`**:
    - **`READ_COMMITTED` (대부분의 DB 기본값)**: "커밋된 데이터만 읽는다". 한 트랜잭션 내에서도 다른 트랜잭션이 커밋하면 데이터가 다르게 보일 수 있습니다(Non-Repeatable Read). 대부분의 온라인 서비스(OLTP)에서 **성능과 정합성의 균형점**으로 많이 사용됩니다.
    - **`REPEATABLE_READ`**: "트랜잭션 시작 시점의 데이터만 읽는다". 트랜잭션 동안 데이터 일관성을 보장하지만, Phantom Read 문제가 발생할 수 있습니다. (MySQL InnoDB는 이 레벨에서 Phantom Read를 방지해 줌)

- ✅ **`@Transactional(readOnly = true)`를 생활화하자**: 조회 메서드에는 이 옵션을 붙여주면, JPA에서 스냅샷 생성, 변경 감지(Dirty-checking) 등 불필요한 오버헤드를 줄여 성능을 최적화할 수 있습니다.

---

## 본문

### 1) 전파(Propagation): 트랜잭션의 경계를 그리다

`@Transactional`이 붙은 메서드가 다른 `@Transactional` 메서드를 호출할 때, 이 둘의 트랜잭션 관계를 어떻게 맺을지 결정하는 것이 '전파'입니다.

#### 시나리오 1: 일반적인 서비스 흐름 (REQUIRED)

주문(Order)을 생성하고, 회원(Member)의 포인트를 차감하는 상황을 생각해 봅시다.
```java
@Service
@Transactional
public class OrderService {
    @Autowired private MemberService memberService;
    @Autowired private OrderRepository orderRepository;

    public void placeOrder(Long memberId, Item item) {
        orderRepository.save(new Order(item)); // 1. 주문 저장
        memberService.deductPoints(memberId, item.getPrice()); // 2. 포인트 차감
    }
}

@Service
@Transactional // 기본값: propagation = Propagation.REQUIRED
public class MemberService {
    public void deductPoints(Long memberId, int points) {
        // ... 포인트 차감 로직 ...
    }
}
```
- `OrderService.placeOrder()`가 호출되면 새로운 트랜잭션 A가 시작됩니다.
- `memberService.deductPoints()`가 호출될 때, 이미 트랜잭션 A가 진행 중이므로 `deductPoints` 메서드는 **새 트랜잭션을 만들지 않고 트랜잭션 A에 참여**합니다.
- 따라서 `deductPoints`에서 예외가 발생하면, `placeOrder`에서 저장한 주문 정보까지 **모두 함께 롤백**됩니다. 즉, 하나의 논리적인 작업 단위로 묶입니다.

#### 시나리오 2: 실패와 상관없이 로그 남기기 (REQUIRES_NEW)

주문 처리 중 예외가 발생하더라도, 실패 로그는 반드시 DB에 남겨야 하는 상황입니다.
```java
@Service
@Transactional
public class OrderService {
    @Autowired private LogService logService;

    public void placeOrder(...) {
        try {
            // ... 주문 로직 ...
            throw new RuntimeException("재고 부족!");
        } catch (Exception e) {
            logService.logError(e.getMessage()); // 실패 로그 기록
            throw e;
        }
    }
}

@Service
public class LogService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logError(String message) {
        // ... 로그를 DB에 저장 ...
    }
}
```
- `placeOrder`의 트랜잭션(A)이 진행 중 `logError`가 호출되면, `REQUIRES_NEW` 설정에 따라 기존 트랜잭션 A는 잠시 멈추고, **완전히 새로운 트랜잭션 B가 시작**됩니다.
- `logError` 메서드가 성공적으로 실행되면 트랜잭션 B는 **즉시 커밋**됩니다.
- 그 후 `placeOrder`에서 예외를 다시 던지면 트랜잭션 A는 롤백됩니다.
- **결과**: 주문 로직은 롤백되었지만, 실패 로그는 DB에 안전하게 기록되었습니다.

### 2) 격리(Isolation): 동시성 이슈와 싸우다

격리 수준은 여러 트랜잭션이 동시에 실행될 때 서로에게 얼마나 영향을 미칠지를 결정합니다. 격리 수준이 낮을수록 동시성은 높아지지만 데이터 정합성 문제가 발생할 수 있고, 높을수록 정합성은 보장되지만 동시성이 떨어져 성능이 저하될 수 있습니다.

#### Dirty Read (격리 수준: `READ_UNCOMMITTED`)
- **현상**: 트랜잭션 A가 데이터를 수정하고 아직 커밋하지 않았는데, 트랜잭션 B가 그 데이터를 읽어가는 현상. 트랜잭션 A가 롤백되면 트랜잭션 B는 '더러운' 데이터를 읽은 셈이 됩니다.
- **해결**: `READ_COMMITTED` 이상의 격리 수준을 사용합니다. 대부분의 DB 기본값이라 거의 발생하지 않습니다.

#### Non-Repeatable Read (격리 수준: `READ_COMMITTED`)
- **현상**: 트랜잭션 A가 특정 row를 두 번 읽는 사이에, 트랜잭션 B가 그 row를 수정하고 커밋하면, 트랜잭션 A가 두 번째 읽을 때 데이터가 다르게 보이는 현상.
- **실전 예시**: 상품 정보를 조회해서 화면에 보여준 뒤, 사용자가 '구매' 버튼을 눌러 구매 로직을 실행하는 사이에 다른 관리자가 상품 가격을 변경하고 커밋. 사용자는 10,000원짜리 상품을 보고 구매했지만, 실제로는 12,000원이 결제될 수 있습니다.
- **해결**: `REPEATABLE_READ` 격리 수준을 사용하거나, 조회 시 `SELECT ... FOR UPDATE` 같은 락(lock)을 사용해 다른 트랜잭션의 수정을 막습니다.

#### Phantom Read (격리 수준: `REPEATABLE_READ`)
- **현상**: 트랜잭션 A가 특정 조건으로 여러 row를 조회했는데, 트랜잭션 B가 그 조건에 맞는 새로운 row를 추가하고 커밋하면, 트랜잭션 A가 다시 같은 조건으로 조회했을 때 이전에는 없던 '유령' 같은 row가 나타나는 현상.
- **실전 예시**: 관리자가 '오늘의 모든 주문'을 조회하여 통계를 내는 중에, 새로운 주문이 들어와 커밋되면, 통계 작업 중간에 데이터가 추가되어 집계가 부정확해질 수 있습니다.
- **해결**: `SERIALIZABLE` 격리 수준을 사용하거나, 범위에 갭 락(gap lock)을 거는 DB(e.g., MySQL InnoDB)를 사용합니다.

**실전 포인트:**
- **`@Transactional`은 public 메서드에만 적용됩니다.** `protected`, `private` 메서드나 `self-invocation`(클래스 내부에서 자신의 다른 메서드를 호출)의 경우 AOP 프록시를 타지 않아 트랜잭션이 적용되지 않으니 주의해야 합니다.
- 대부분의 서비스에서는 DB의 기본 격리 수준인 `READ_COMMITTED`를 그대로 사용하고, 동시성 이슈가 우려되는 특정 로직에만 더 높은 격리 수준을 적용하거나 낙관적/비관적 락을 사용하는 것이 일반적인 전략입니다.
