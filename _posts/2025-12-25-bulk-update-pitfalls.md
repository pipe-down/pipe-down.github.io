---
title: 'JPA 벌크 연산의 함정: 영속성 컨텍스트를 무시한다'
date: 2025-12-25 10:00:00 +0900
categories: [JPA, Performance]
tags: [jpa, bulk-operation, persistence-context, dirty-checking]
---

## 한 줄 요약
> JPA의 벌크 연산(JPQL UPDATE/DELETE)은 영속성 컨텍스트를 거치지 않고 **DB에 직접 쿼리를 실행**하므로, 영속성 컨텍스트에 남아있는 **엔티티와 DB의 데이터가 달라지는 문제**가 발생할 수 있습니다.

---

## 배경
- **문제**: 모든 상품의 가격을 10% 인상하는 벌크 업데이트를 실행한 후, 특정 상품 정보를 조회했더니 가격이 인상되지 않은 채로 보입니다. 하지만 DB를 직접 확인하면 가격이 정상적으로 인상되어 있습니다.
- **원인**: 벌크 연산은 1차 캐시, 쓰기 지연, 변경 감지(Dirty Checking) 등 **영속성 컨텍스트의 관리를 전혀 받지 않기 때문**입니다. JPA는 영속성 컨텍스트에 이미 해당 엔티티가 존재하면 DB를 조회하지 않고 1차 캐시에서 객체를 그대로 반환하므로, 데이터 불일치 문제가 발생합니다.
- **목표**: 벌크 연산의 동작 방식을 이해하고, 데이터 정합성이 깨지는 시나리오를 통해 문제 해결 방법을 알아봅니다.

---

## 결론 먼저
- ✅ **벌크 연산이란?**: `UPDATE`, `DELETE` 쿼리 한 번으로 여러 row를 수정/삭제하는 JPQL 쿼리. 수백, 수천 건의 데이터를 하나씩 조회해서 수정하는 것(`Dirty Checking`)보다 훨씬 효율적이라 대용량 데이터 처리에 필수적입니다.
- ✅ **치명적인 문제**: 벌크 연산은 DB에 직접 실행된다. 즉, 영속성 컨텍스트(1차 캐시)는 이 변경 사실을 **전혀 알지 못합니다.**
- ✅ **해결책 1: 벌크 연산 먼저 실행**: 트랜잭션 내에서 다른 로직보다 벌크 연산을 가장 먼저 실행하여, 데이터가 영속성 컨텍스트에 로드되기 전에 DB 상태를 변경합니다.
- ✅ **해결책 2: 영속성 컨텍스트 초기화 (`clearAutomatically = true`)**:
    - **가장 확실하고 권장되는 방법**입니다. `@Modifying(clearAutomatically = true)` 옵션을 사용하면, 벌크 쿼리 실행 직후 **영속성 컨텍스트를 자동으로 초기화**해줍니다.
    - 이후 해당 엔티티를 조회하면, 1차 캐시가 비어있으므로 DB에서 변경된 최신 데이터를 다시 읽어옵니다.
- ✅ **`flushAutomatically = true`**: `clearAutomatically`와 함께 사용하는 옵션으로, 벌크 연산 전에 영속성 컨텍스트의 변경 사항(쓰기 지연 SQL)을 DB에 먼저 `flush`하여 데이터 정합성을 맞춥니다. (기본값)

---

## 본문

### 1) 변경 감지(Dirty Checking) vs 벌크 연산

JPA의 기본 업데이트 방식은 **변경 감지**입니다.
1. `@Transactional` 범위 내에서 엔티티를 조회하면, 해당 엔티티는 영속성 컨텍스트의 1차 캐시에 스냅샷과 함께 저장됩니다.
2. 개발자가 엔티티의 Setter 등을 이용해 상태를 변경합니다.
3. 트랜잭션이 커밋되는 시점에, JPA는 1차 캐시의 엔티티와 최초의 스냅샷을 비교합니다.
4. 변경이 감지되면(`Dirty`), 해당 엔티티에 대한 `UPDATE` 쿼리를 만들어 DB에 전송합니다.

이 방식은 직관적이지만, 수만 건의 데이터를 수정하려면 수만 개의 엔티티를 조회하고, 메모리에 올리고, 일일이 `UPDATE` 쿼리를 생성해야 하므로 매우 비효율적입니다.

반면, **벌크 연산**은 이런 과정 없이 `UPDATE ... SET ... WHERE ...` 쿼리 한 방으로 끝냅니다.

```java
// ItemRepository.java
@Modifying
@Query("update Item i set i.price = i.price * 1.1 where i.stockQuantity < :stock")
int increasePriceByStock(@Param("stock") int stock);
```

### 2) 데이터 불일치 시나리오

벌크 연산과 영속성 컨텍스트가 어떻게 충돌하는지 코드로 살펴보겠습니다.

```java
@Service
@Transactional
public class ItemService {
    @Autowired private ItemRepository itemRepository;

    public void updateAndFind() {
        // 1. ID가 1인 상품을 조회. 영속성 컨텍스트에 로드됨 (가격: 10000원)
        Item item1 = itemRepository.findById(1L).orElseThrow();
        System.out.println("조회 시점 가격: " + item1.getPrice()); // 출력: 10000

        // 2. 벌크 연산 실행: 모든 상품 가격 10% 인상.
        // DB의 item1 가격은 11000원이 되었지만, 영속성 컨텍스트의 item1은 여전히 10000원.
        itemRepository.increaseAllPrice();

        // 3. 다시 ID가 1인 상품 조회
        Item item2 = itemRepository.findById(1L).orElseThrow();
        System.out.println("벌크 연산 후 조회 시점 가격: " + item2.getPrice()); // 출력: 10000 (!!!)

        // 4. item1과 item2는 동일한 객체
        System.out.println("item1 == item2 : " + (item1 == item2)); // 출력: true
    }
}

// ItemRepository.java
@Modifying
@Query("update Item i set i.price = i.price * 1.1")
void increaseAllPrice();
```
- **실행 분석**:
    1. `itemRepository.findById(1L)` 호출 시, `item1` 엔티티가 영속성 컨텍스트의 1차 캐시에 저장됩니다.
    2. `increaseAllPrice()`가 실행되면, JPQL은 DB의 모든 `Item` 가격을 1.1배 인상하는 `UPDATE` 쿼리를 날립니다. 이 과정은 영속성 컨텍스트와 아무런 상호작용이 없습니다.
    3. `itemRepository.findById(1L)`를 다시 호출하면, JPA는 DB를 확인하기 전에 1차 캐시를 먼저 봅니다. 1차 캐시에 ID가 1L인 `item1`이 이미 존재하므로, DB를 조회하지 않고 캐시에 있던 `item1` 객체를 그대로 반환합니다.
    4. **결과**: `item2`는 DB의 최신 상태(11000원)가 아닌, 1차 캐시의 구버전 상태(10000원)를 가진 `item1`과 동일한 객체가 됩니다. 데이터 불일치가 발생한 것입니다.

### 3) 해결책: `@Modifying` 옵션 활용하기

`@Modifying` 어노테이션의 옵션을 사용하면 이 문제를 간단하게 해결할 수 있습니다.

```java
// ItemRepository.java
@Modifying(clearAutomatically = true, flushAutomatically = true) // (1)
@Query("update Item i set i.price = i.price * 1.1")
void increaseAllPrice();
```
- **`clearAutomatically = true` (권장)**:
    - 이 옵션을 주면, 벌크 쿼리 실행 직후 **영속성 컨텍스트(1차 캐시)를 전부 초기화(`em.clear()`)**합니다.
    - 위 시나리오에서 `increaseAllPrice()` 실행 후 영속성 컨텍스트가 비워지므로, `findById(1L)`를 다시 호출하면 1차 캐시에 엔티티가 없어 DB를 조회하게 됩니다.
    - DB에서 최신 데이터(가격: 11000원)를 가져와 새로운 영속성 컨텍스트에 올리므로, 데이터 정합성이 보장됩니다.

- **`flushAutomatically = true` (기본값)**:
    - 벌크 연산을 실행하기 전에, 영속성 컨텍스트에 있는 변경 사항(아직 커밋되지 않은 `UPDATE`, `INSERT` 등)을 DB에 먼저 `flush`합니다.
    - 예를 들어, 벌크 연산 전에 특정 상품의 이름을 변경(`item.setName(...)`)했다면, 이 변경사항이 벌크 연산 쿼리에 영향을 줄 수 있으므로 `flush`를 통해 DB와 영속성 컨텍스트의 싱크를 맞추는 역할을 합니다.

**수정된 서비스 로직:**
```java
@Service
@Transactional
public class ItemService {
    public void updateAndFind() {
        Item item1 = itemRepository.findById(1L).orElseThrow();
        System.out.println("조회 시점 가격: " + item1.getPrice()); // 출력: 10000

        // clearAutomatically=true 옵션이 있는 벌크 연산
        itemRepository.increaseAllPrice(); 
        // 이 시점에 영속성 컨텍스트가 초기화됨

        Item item2 = itemRepository.findById(1L).orElseThrow();
        System.out.println("벌크 연산 후 조회 시점 가격: " + item2.getPrice()); // 출력: 11000 (정상)

        System.out.println("item1 == item2 : " + (item1 == item2)); // 출력: false (서로 다른 객체)
    }
}
```
**실전 포인트**:
- 벌크 연산은 대량의 데이터를 빠르고 효율적으로 처리할 수 있는 강력한 도구입니다.
- 하지만 영속성 컨텍스트를 우회하는 특성을 반드시 이해해야 합니다.
- **결론**: JPQL로 `UPDATE`, `DELETE` 쿼리를 작성할 땐, 습관적으로 **`@Modifying(clearAutomatically = true)`**를 붙여주는 것이 데이터 정합성 오류를 예방하는 가장 안전한 방법입니다.
