---
title: '캐시 전략: Cache-Aside vs Write-Through, 언제 무엇을 쓸까?'
date: 2025-12-30 10:00:00 +0900
categories: [Backend, Architecture]
tags: [cache, redis, cache-aside, write-through, write-back]
---

## 한 줄 요약
> **Cache-Aside**는 애플리케이션이 직접 캐시를 관리하여 **단순하고 유연**하지만 캐시와 DB의 동기화 문제가 발생할 수 있고, **Write-Through**는 캐시가 DB 쓰기를 대신 처리하여 **데이터 정합성**은 높지만 쓰기 지연 시간이 길어지는 트레이드오프가 있습니다.

---

## 배경
- **문제**: DB 부하가 심한 조회 API의 성능 개선을 위해 캐시(Redis)를 도입하려고 합니다. 그런데 데이터를 언제, 어떻게 캐시에 쓰고 읽어야 할지 막막합니다.
- **고민**: 데이터를 DB에 쓸 때 캐시에도 같이 써야 할까? 아니면 캐시에는 데이터가 없을 때만 DB에서 읽어와 채워 넣어야 할까? 캐시와 DB의 데이터가 달라지면 어떡하지?
- **목표**: 대표적인 캐시 쓰기/읽기 전략인 Cache-Aside와 Write-Through의 동작 방식과 장단점을 이해하고, 내 서비스의 특성에 맞는 캐시 전략을 선택하는 기준을 세웁니다.

---

## 결론 먼저

| 구분 | **Cache-Aside (Lazy Loading)** | **Write-Through** |
| --- | --- | --- |
| **핵심 주체** | **애플리케이션** | **캐시 시스템** |
| **읽기 흐름** | 1. 캐시 조회<br>2. Cache Miss 시 DB 조회<br>3. DB 결과를 캐시에 저장 | 1. 캐시 조회<br>2. Cache Miss 시 캐시가 DB 조회 후 반환 |
| **쓰기 흐름** | **DB에만 쓰고, 캐시는 건드리지 않음** (또는 삭제) | 1. 캐시에 쓰기<br>2. 캐시가 DB에 동기적으로 쓰기 |
| **장점** | - **구현이 간단**<br>- 정말 필요한 데이터만 캐싱 (메모리 효율)<br>- 캐시 장애 시에도 DB 조회로 서비스 가능 | - **강력한 데이터 정합성** (캐시-DB 항상 일치)<br>- 애플리케이션 코드 단순 (DB 신경 안 씀) |
| **단점** | - **데이터 최신성 보장 어려움**<br>- 최초 Cache Miss 시 지연 시간 발생 | - **쓰기 지연 시간 증가** (항상 캐시+DB 두 번 씀)<br>- 불필요한 데이터도 캐싱될 수 있음 |
| **추천 상황** | **읽기 중심**의 서비스<br>(뉴스 피드, 상품 목록 등) | **데이터 정합성이 매우 중요**하고, 읽기와 쓰기가 비슷한 비율로 발생하는 서비스 (사용자 프로필, 계좌 정보 등) |

---

## 본문

### 1) Cache-Aside (Lazy Loading): 옆에 비켜두기

가장 널리 사용되는 일반적인 캐시 전략입니다. 이름 그대로 캐시를 '옆에(aside)' 두고, 데이터 처리는 애플리케이션이 주도합니다.

**동작 방식:**
- **읽기 (Read)**
    1.  애플리케이션은 먼저 **캐시**에서 데이터를 찾습니다.
    2.  **Cache Hit**: 데이터가 있으면 캐시의 데이터를 바로 반환합니다.
    3.  **Cache Miss**: 데이터가 없으면 **DB**에서 데이터를 조회합니다.
    4.  조회한 데이터를 **캐시에 저장**하고, 사용자에게 반환합니다. (Lazy Loading)
- **쓰기 (Write)**
    1.  애플리케이션은 **DB에만** 데이터를 씁니다.
    2.  캐시는 그대로 두거나, 해당 키를 삭제(`DELETE`)합니다. (아래 'Cache Invalidation' 참고)

**코드 예시:**
```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final RedisTemplate<String, ProductDto> redisTemplate;
    private final ProductRepository productRepository;

    public ProductDto getProductById(Long productId) {
        String cacheKey = "product:" + productId;
        
        // 1. 캐시 조회
        ProductDto cachedProduct = redisTemplate.opsForValue().get(cacheKey);

        if (cachedProduct != null) {
            return cachedProduct; // 2. Cache Hit
        }

        // 3. Cache Miss -> DB 조회
        Product product = productRepository.findById(productId).orElseThrow();
        ProductDto productDto = ProductDto.from(product);
        
        // 4. 캐시에 저장
        redisTemplate.opsForValue().set(cacheKey, productDto, Duration.ofHours(1));

        return productDto;
    }

    @Transactional
    public void updateProductPrice(Long productId, BigDecimal newPrice) {
        // DB 업데이트
        Product product = productRepository.findById(productId).orElseThrow();
        product.changePrice(newPrice);
        
        // 캐시 처리 (중요!)
        String cacheKey = "product:" + productId;
        redisTemplate.delete(cacheKey); // 캐시의 데이터를 삭제하여 정합성을 맞춘다.
    }
}
```

**Cache Invalidation (캐시 무효화) 문제:**
- `updateProductPrice`에서 DB만 수정하고 캐시를 그대로 두면, 캐시와 DB의 데이터가 달라집니다. (e.g., DB 가격은 11000원, 캐시 가격은 10000원)
- 이를 해결하기 위해 DB 업데이트 후 **반드시 캐시의 해당 데이터를 삭제(`DELETE`)**해야 합니다. 그러면 다음 조회 시 Cache Miss가 발생하여 DB에서 최신 데이터를 다시 읽어와 캐시에 저장하게 됩니다.
- **`UPDATE` 대신 `DELETE`를 하는 이유**: 만약 DB 업데이트 후 캐시를 `UPDATE`하는 로직이라면, 여러 스레드가 경쟁적으로 캐시를 업데이트하다가 순서가 꼬여 예전 데이터가 캐시에 남는 Race Condition이 발생할 수 있습니다. `DELETE`는 멱등성을 가지므로 더 안전합니다.

### 2) Write-Through: 알아서 써주기

애플리케이션은 캐시에만 데이터를 쓰고, 캐시가 알아서 DB에까지 써주는 방식입니다.

**동작 방식:**
- **읽기 (Read)**
    - Cache-Aside와 동일합니다. 캐시에 없으면 캐시가 DB에서 읽어와 반환합니다.
- **쓰기 (Write)**
    1.  애플리케이션은 **캐시에만** 데이터를 씁니다.
    2.  캐시는 데이터를 저장한 후, **동기적으로 DB에도** 해당 데이터를 씁니다.
    3.  DB 쓰기까지 완료되어야 애플리케이션에 응답이 돌아옵니다.

**구현:**
- Write-Through는 보통 애플리케이션 레벨에서 직접 구현하기보다, JPA 2차 캐시(e.g., Ehcache, Infinispan)나 일부 상용 캐시 솔루션이 제공하는 기능을 활용하는 경우가 많습니다.
- Spring의 `@Cacheable`, `@CachePut` 등을 사용하면 유사하게 구현할 수 있지만, 캐시와 DB 쓰기의 동기화를 보장하는 로직은 직접 구현해야 합니다.

**장단점 분석:**
- **장점**: 캐시와 DB의 데이터가 항상 일치하므로 **데이터 정합성**이 매우 높습니다. 애플리케이션은 DB에 대해 신경 쓸 필요 없이 캐시에만 읽고 쓰면 되므로 코드가 단순해집니다.
- **단점**: 모든 쓰기 작업이 캐시와 DB를 모두 거치므로 **쓰기 지연 시간(latency)이 길어집니다.** Cache-Aside보다 구조가 복잡하고, 자주 쓰이지 않는 데이터까지 캐시에 저장되어 메모리 낭비가 발생할 수 있습니다.

### 3) 또 다른 전략: Write-Back (Write-Behind)

- **동작**: 애플리케이션은 **캐시에만 데이터를 쓰고 바로 응답**합니다. 캐시는 일정 시간 동안 데이터를 모아두었다가 **비동기적으로 DB에 한 번에** 씁니다.
- **장점**: 쓰기 성능이 매우 빠릅니다. DB에 대한 쓰기 작업을 배치(batch) 처리하므로 DB 부하를 줄일 수 있습니다.
- **단점**: 캐시와 DB의 데이터 불일치 시간이 존재합니다. 캐시가 DB에 쓰기 전에 장애가 발생하면 데이터가 유실될 수 있습니다.
- **추천 상황**: 대용량 로그 수집, 실시간 통계 집계 등 데이터의 일시적인 유실이 허용되고 쓰기 성능이 매우 중요한 시스템에 적합합니다.

**실전 포인트**:
- **어떤 전략을 선택할 것인가?**: 대부분의 웹 애플리케이션 환경에서는 **Cache-Aside** 전략이 가장 합리적이고 널리 쓰입니다. 구현이 간단하고, 캐시와 DB의 결합도가 낮아 유연하게 대처할 수 있기 때문입니다.
- 데이터 정합성이 원자 단위로 매우 중요하고(e.g., 금융 거래), 쓰기보다 읽기가 훨씬 많지 않다면 Write-Through를 고려해볼 수 있습니다.
- 캐시 전략을 선택하기 전, 내 서비스의 읽기/쓰기 패턴(Read/Write Ratio)과 데이터 정합성 요구사항을 먼저 분석하는 것이 중요합니다.
