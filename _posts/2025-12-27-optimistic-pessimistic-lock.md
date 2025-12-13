---
title: '동시성 제어: 비관적 락 vs 낙관적 락, 언제 무엇을 쓸까?'
date: 2025-12-27 10:00:00 +0900
categories: [Database, JPA]
tags: [database, jpa, lock, optimistic-lock, pessimistic-lock, concurrency]
---

## 한 줄 요약
> **비관적 락(Pessimistic Lock)**은 실제 DB 락을 사용하여 동시 수정을 원천 차단하므로 **충돌이 잦을 때** 유리하고, **낙관적 락(Optimistic Lock)**은 버전(version)을 이용해 '나중에 확인'하므로 **충돌이 적고 조회가 많을 때** 성능상 이점이 있습니다.

---

## 배경
- **문제**: 인기 상품의 재고를 차감하는 로직에서 동시성 이슈가 발생했습니다. 여러 사용자가 거의 동시에 주문을 요청하자, 재고가 1개 남은 상황에서 2개의 주문이 모두 성공 처리되어 재고가 음수(-1)가 되었습니다.
- **분석**: `SELECT`로 재고를 확인하고 `UPDATE`로 차감하는 사이에 다른 트랜잭션이 끼어들어 동일한 재고를 읽어갔기 때문입니다. (Race Condition)
- **목표**: 데이터 정합성을 보장하기 위한 DB 락(Lock)의 두 가지 접근 방식, 비관적 락과 낙관적 락의 차이를 이해하고, 어떤 상황에 어떤 락을 선택하는 것이 합리적인지 기준을 세웁니다.

---

## 결론 먼저
- ✅ **비관적 락 (Pessimistic Lock)**
    - **가정**: "충돌은 반드시 일어난다."
    - **동작**: 데이터를 읽는 시점부터 트랜잭션이 끝날 때까지 DB에 실제 락(e.g., `SELECT ... FOR UPDATE`)을 걸어 다른 트랜잭션의 접근을 막습니다.
    - **장점**: 데이터 정합성을 확실하게 보장합니다.
    - **단점**: 락으로 인한 성능 저하, 교착 상태(Deadlock) 발생 가능성이 있습니다.
    - **JPA 구현**: `@Lock(LockModeType.PESSIMISTIC_WRITE)`
    - **추천 상황**: **재고 관리, 티켓 예매, 계좌 이체** 등 충돌이 빈번하고 데이터 정합성이 매우 중요한 경우.

- ✅ **낙관적 락 (Optimistic Lock)**
    - **가정**: "충돌은 거의 일어나지 않는다."
    - **동작**: DB 락을 사용하지 않고, 엔티티에 버전(`@Version`) 필드를 둡니다. 업데이트 시, 내가 읽었던 버전과 현재 DB의 버전이 일치하는지 확인하여 일치할 때만 업데이트를 수행합니다.
    - **장점**: 별도 락을 잡지 않으므로 조회 성능이 좋습니다.
    - **단점**: 업데이트 시 충돌이 감지되면 개발자가 직접 예외 처리 및 재시도 로직을 구현해야 합니다.
    - **JPA 구현**: `@Version` 어노테이션
    - **추천 상황**: **조회**가 대부분이고 수정은 가끔 발생하는 경우. (e.g., 게시물 수정, 사용자 정보 수정)

---

## 본문

### 1) 비관적 락 (Pessimistic Lock): 먼저 잠그고 시작하기

이름 그대로 동시성 문제에 대해 '비관적'입니다. 내가 데이터를 다룰 동안 다른 누구도 건드리지 못하게 미리 막는 방식입니다.

**시나리오**: `Item`의 재고(`stock`)를 1개 차감하는 로직.
```java
// ItemRepository.java
public interface ItemRepository extends JpaRepository<Item, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select i from Item i where i.id = :id")
    Optional<Item> findByIdWithPessimisticLock(@Param("id") Long id);
}

// ItemService.java
@Transactional
public void decreaseStock(Long itemId) {
    // 1. SELECT ... FOR UPDATE 쿼리 실행
    // 이 시점부터 item row에 배타 락(X-Lock)이 걸린다.
    Item item = itemRepository.findByIdWithPessimisticLock(itemId)
            .orElseThrow(() -> new EntityNotFoundException());

    // 2. 다른 트랜잭션은 이 item에 접근 시 락이 해제될 때까지 대기한다.
    if (item.getStock() > 0) {
        item.decreaseStock(1);
    } else {
        throw new BusinessException("재고 부족");
    }
    // 3. 트랜잭션이 커밋되면 락이 해제된다.
}
```
- **동작 흐름 (트랜잭션 A)**:
    1. `findByIdWithPessimisticLock` 호출 시, `SELECT * FROM item WHERE id = ? FOR UPDATE` SQL이 실행됩니다.
    2. DB는 `id`가 일치하는 row에 배타 락을 겁니다.
    3. **(동시 상황)** 트랜잭션 B가 동일한 item에 대해 `FOR UPDATE`로 조회를 시도하면, 트랜잭션 A가 끝날 때까지 **대기 상태**에 빠집니다.
    4. 트랜잭션 A가 재고를 차감하고 커밋하면, 락이 해제됩니다.
    5. 그제서야 트랜잭션 B가 락을 획득하고 로직을 실행합니다. 이 때 B는 A가 이미 차감한 재고를 보게 되므로 데이터 정합성이 유지됩니다.

- **주의점**: 락을 너무 오래 잡고 있으면 다른 트랜잭션의 대기 시간이 길어져 전체 시스템 성능에 영향을 줍니다. 트랜잭션 범위를 최대한 짧게 유지하는 것이 중요합니다.

### 2) 낙관적 락 (Optimistic Lock): 일단 진행하고 나중에 확인하기

'충돌이 거의 없을 것'이라고 낙관적으로 가정하고, 일단 락 없이 작업을 진행합니다. 대신 마지막에 다른 사람이 먼저 수정했는지 확인하는 절차를 거칩니다.

**시나리오**: `Item` 엔티티에 `@Version` 필드를 추가.
```java
@Entity
public class Item {
    @Id @GeneratedValue
    private Long id;

    private int stock;

    @Version // (1) 버전 관리용 필드 추가
    private Long version;
}
```
- `@Version` 어노테이션을 붙이면, JPA가 해당 엔티티를 업데이트할 때마다 이 `version` 값을 1씩 자동으로 증가시킵니다.

**서비스 로직**:
```java
@Transactional
public void decreaseStock(Long itemId) {
    // 1. item 조회. 이 때 version 값도 함께 조회 (e.g., version = 1)
    Item item = itemRepository.findById(itemId)
            .orElseThrow(() -> new EntityNotFoundException());
    
    // ... 다른 비즈니스 로직 수행 ...

    // 2. 재고 차감
    item.decreaseStock(1);
    // 3. 트랜잭션 커밋 시점
}
```
- **동작 흐름 (트랜잭션 A)**:
    1. `itemRepository.findById(itemId)` 호출하여 `version=1`인 `Item`을 조회합니다.
    2. **(동시 상황)** 트랜잭션 B가 먼저 동일한 `Item`의 재고를 차감하고 커밋합니다. 이 때 DB의 `Item`은 `version`이 `2`로 업데이트됩니다.
    3. 트랜잭션 A가 재고를 차감하고 커밋하려고 하면, JPA는 다음과 같은 `UPDATE` 쿼리를 실행합니다.
        ```sql
        UPDATE item SET stock = ?, version = 2 WHERE id = ? AND version = 1
        ```
    4. `WHERE` 절의 `version = 1` 조건이 DB의 현재 `version(2)`과 맞지 않으므로, 이 `UPDATE` 쿼리는 **아무 row도 수정하지 못합니다 (0 row affected)**.
    5. JPA는 업데이트된 row가 없음을 확인하고 `ObjectOptimisticLockingFailureException` (또는 유사한 예외)를 발생시킵니다.

### 3) 충돌 발생 시 재시도 전략

낙관적 락은 충돌 시 예외가 발생하므로, 후처리가 반드시 필요합니다.

```java
@Service
public class ItemFacade { // (1) 트랜잭션 제어를 위한 Facade 클래스
    @Autowired private ItemService itemService;

    public void decreaseStockWithRetry(Long itemId) {
        int maxRetries = 3;
        int retries = 0;
        while (retries < maxRetries) {
            try {
                itemService.decreaseStock(itemId); // (2) @Transactional 메서드 호출
                return; // 성공 시 종료
            } catch (ObjectOptimisticLockingFailureException e) {
                retries++;
                // (3) 로그 남기기, 약간의 대기 시간(e.g., random backoff) 후 재시도
                Thread.sleep(50); 
            }
        }
        throw new BusinessException("재고 차감에 여러 번 실패했습니다.");
    }
}

@Service
class ItemService { // 실제 로직
    @Transactional
    public void decreaseStock(Long itemId) { /* ... 위와 동일 ... */ }
}
```
- **핵심**: 재시도 로직은 트랜잭션 범위 밖에서 제어되어야 합니다. `@Transactional` 안에서 예외를 잡고 재시도하면, 동일한 트랜잭션 내에서 계속 실패하게 됩니다.
- 위 코드처럼 별도의 Facade 클래스를 두거나, AOP를 이용하여 재시도 로직을 구현하는 것이 일반적입니다. Spring Retry 같은 라이브러리를 사용하면 `@Retryable` 어노테이션으로 더 깔끔하게 구현할 수 있습니다.

**실전 포인트**:
- **비관적 락 vs 낙관적 락 선택 기준**:
    - **충돌 빈도**: 충돌이 잦으면 비관적 락, 거의 없으면 낙관적 락.
    - **성능**: 읽기 작업이 많으면 낙관적 락, 쓰기 작업의 정합성이 더 중요하면 비관적 락.
    - **구현 복잡도**: 단순함은 비관적 락, 재시도 로직까지 고려하면 낙관적 락의 복잡도가 더 높을 수 있습니다.
- 두 방식은 상호 배타적이지 않습니다. 시스템의 특성에 맞게 특정 기능에는 비관적 락을, 다른 기능에는 낙관적 락을 혼용하여 사용하는 것이 현명한 설계입니다.
