---
title: 'MSA 데이터 정합성의 열쇠, Outbox 패턴 한 번에 이해하기'
date: 2026-01-07 10:00:00 +0900
categories: [Backend, Architecture]
tags: [msa, outbox-pattern, eventual-consistency, kafka, cdc]
---

## 한 줄 요약
> MSA 환경에서 **DB 트랜잭션과 메시지 발행을 원자적으로 묶을 수 없을 때**, Outbox 패턴은 **DB에 '발행할 이벤트'를 먼저 기록**한 뒤 별도의 프로세스가 이를 읽어 메시지 브로커로 안정적으로 전달함으로써, **최소 한 번의 전달(At-Least-Once Delivery)을 보장**하고 데이터 정합성을 맞추는 핵심적인 설계 패턴입니다.

---

## 배경
- **문제**: 주문(Order) 서비스에서 주문이 생성되면, 배송(Delivery) 서비스에 '배송 시작' 이벤트를 Kafka로 발행해야 합니다. 그런데 주문 정보는 DB에 커밋되었는데, Kafka로 메시지를 발행하기 직전에 서버가 다운되었습니다.
- **결과**: 주문은 생성되었지만 배송은 시작되지 않는, 심각한 데이터 불일치 상태에 빠졌습니다. 반대로, 메시지는 발행했는데 DB 커밋이 실패하면 주문 없는 유령 배송이 생길 수 있습니다.
- **목표**: DB 업데이트와 메시지 브로커로의 발행이라는, **서로 다른 두 시스템에 대한 작업을 어떻게 하나의 원자적인 트랜잭션처럼 처리**할 수 있을지 알아보고, Outbox 패턴이 이 문제를 어떻게 해결하는지 이해합니다.

---

## 결론 먼저: Dual Write 문제와 Outbox 패턴
- ✅ **문제의 본질: Dual Write**
    - 마이크로서비스 아키텍처에서 서비스 A가 자신의 DB를 업데이트하고, 이어서 서비스 B에게 알리기 위해 메시지 브로커(e.g., Kafka)에 메시지를 발행하는 두 가지 쓰기 작업을 하나의 로직에서 수행할 때 발생하는 문제입니다.
    - 이 두 작업은 분산 트랜잭션(2PC)으로 묶지 않는 한, 둘 중 하나만 성공하고 다른 하나는 실패할 수 있는 위험에 항상 노출됩니다.

- ✅ **해결책: Outbox 패턴**
    - **핵심 아이디어**: "외부 시스템에 대한 호출을 로컬 DB 트랜잭션 안에 포함시키자."
    - **동작 방식**:
        1. **하나의 로컬 트랜잭션** 안에서, 서비스의 비즈니스 데이터(e.g., `orders` 테이블)를 저장/수정하고, **동시에** 발행할 이벤트를 별도의 테이블(e.g., `outbox` 테이블)에 `UNPUBLISHED` 상태로 저장합니다.
        2. 이 트랜잭션이 성공적으로 커밋되면, 비즈니스 데이터와 발행할 이벤트가 모두 안전하게 DB에 저장된 것이 보장됩니다.
        3. **별도의 비동기 프로세스**(Message Relay)가 주기적으로 `outbox` 테이블을 폴링(polling)하여 `UNPUBLISHED` 상태의 이벤트를 찾아 메시지 브로커로 발행합니다.
        4. 메시지 발행이 성공하면, 해당 이벤트의 상태를 `PUBLISHED`로 업데이트합니다.

- ✅ **장점**:
    - **신뢰성 있는 전달 보장**: Message Relay는 이벤트 발행에 실패하면 성공할 때까지 재시도하므로, 최소 한 번의 전달(At-Least-Once Delivery)이 보장됩니다.
    - **서비스 간 결합도 감소**: 주문 서비스는 이제 Kafka의 상태에 대해 전혀 신경 쓸 필요 없이, 자신의 DB 트랜잭션에만 집중하면 됩니다.

---

## 본문

### 1) Outbox 패턴의 상세 흐름

**상황**: 사용자가 주문을 생성(`POST /orders`)

**테이블 구조:**
- `orders` 테이블: `order_id`, `product_id`, `status` 등
- `outbox` 테이블: `id`, `aggregate_type`, `aggregate_id`, `event_type`, `payload`, `status` (`UNPUBLISHED`, `PUBLISHED`)

**1단계: 원자적 데이터 저장 (in Order Service)**
```java
@Service
@Transactional
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public void createOrder(OrderRequest request) {
        // 1. 비즈니스 로직 수행 및 데이터 생성
        Order newOrder = new Order(request.getProductId(), "CREATED");
        orderRepository.save(newOrder);

        // 2. 발행할 이벤트 생성 및 Outbox 테이블에 저장
        OrderCreatedEvent event = new OrderCreatedEvent(newOrder.getId(), newOrder.getProductId());
        Outbox outboxEvent = new Outbox(
            "Order",                          // Aggregate Type
            newOrder.getId().toString(),      // Aggregate ID
            "OrderCreated",                   // Event Type
            objectMapper.writeValueAsString(event) // Payload (JSON)
        );
        outboxRepository.save(outboxEvent);

        // 3. 트랜잭션 커밋
        // -> orders 테이블과 outbox 테이블에 데이터가 원자적으로 저장됨
    }
}
```
- `createOrder` 메서드는 단일 DB 트랜잭션으로 묶여 있습니다.
- 만약 `outboxRepository.save()`에서 에러가 나거나, 그 전에 다른 문제로 예외가 발생하면 트랜잭션 전체가 롤백됩니다. `orders` 테이블에도, `outbox` 테이블에도 아무런 데이터가 남지 않습니다.
- 이로써 '주문은 생성됐는데 이벤트는 없는' 상태가 원천적으로 방지됩니다.

### 2) 2단계: 이벤트 발행 및 상태 업데이트 (by Message Relay)

Message Relay는 Outbox 테이블을 주기적으로 읽어 이벤트를 발행하는 독립적인 컴포넌트입니다. 구현 방식은 크게 두 가지입니다.

#### 방식 1: 폴링 발행기 (Polling Publisher)

- 가장 간단한 구현 방식입니다.
- 별도의 스레드 또는 스케줄러(`@Scheduled`)가 주기적으로 Outbox 테이블을 조회하여 아직 발행되지 않은(`UNPUBLISHED`) 이벤트를 가져옵니다.
- 가져온 이벤트를 Kafka 등 메시지 브로커로 발행합니다.
- 발행에 성공하면, 해당 이벤트의 상태를 `PUBLISHED`로 업데이트하거나 row를 삭제합니다.

**코드 예시 (Polling Publisher):**
```java
@Component
@RequiredArgsConstructor
public class OutboxPollingScheduler {
    
    private final OutboxRepository outboxRepository;
    private final KafkaProducer kafkaProducer;

    @Scheduled(fixedRate = 1000) // 1초마다 실행
    @Transactional
    public void pollAndPublish() {
        List<Outbox> unpublishedEvents = outboxRepository.findAllByStatus(Status.UNPUBLISHED, PageRequest.of(0, 100));
        
        for (Outbox event : unpublishedEvents) {
            try {
                kafkaProducer.send("order-events", event.getPayload());
                event.markAsPublished(); // 상태를 PUBLISHED로 변경
            } catch (Exception e) {
                // 로깅 및 재시도 정책 (e.g., 특정 횟수 이상 실패 시 에러 처리)
            }
        }
    }
}
```
- **단점**: DB에 대한 주기적인 폴링 부하가 발생할 수 있습니다.

#### 방식 2: CDC (Change Data Capture) 기반 발행기

- 더 정교하고 효율적인 방식입니다. **Debezium** 같은 CDC 도구를 사용합니다.
- CDC 도구가 데이터베이스의 트랜잭션 로그(e.g., MySQL의 binlog)를 직접 읽습니다.
- `outbox` 테이블에 새로운 row가 `INSERT`되는 것을 감지하면, 해당 데이터를 읽어 Kafka 토픽으로 직접 발행합니다.
- **장점**:
    - 애플리케이션 서버에 부하를 전혀 주지 않습니다.
    - 거의 실시간으로 이벤트를 감지하고 발행할 수 있습니다.
    - Message Relay라는 별도의 애플리케이션 컴포넌트를 개발할 필요가 없습니다.
- **단점**: Debezium, Kafka Connect 등 별도의 인프라 구축 및 운영 복잡성이 추가됩니다.

### 3) 이벤트 수신 측 (Consumer) 고려사항

- Outbox 패턴은 **최소 한 번의 전달(At-Least-Once)**을 보장합니다. Message Relay가 이벤트를 발행하고 `PUBLISHED`로 상태를 업데이트하기 직전에 장애가 발생하면, 재시작 후 동일한 이벤트를 다시 발행할 수 있기 때문입니다.
- 따라서 이벤트를 수신하는 컨슈머(e.g., 배송 서비스)는 동일한 이벤트를 여러 번 받더라도 문제가 없도록 **멱등성(Idempotent)**을 반드시 확보해야 합니다. (e.g., `event_id`를 기준으로 이미 처리한 이벤트인지 확인)

**실전 포인트**:
- Outbox 패턴은 마이크로서비스 환경에서 데이터 정합성을 보장하는 매우 강력하고 표준적인 방법입니다.
- 초기에는 구현이 간단한 '폴링 발행기' 방식으로 시작하고, 시스템 규모가 커지고 실시간성이 중요해지면 'CDC 기반'으로 전환하는 것을 고려해볼 수 있습니다.
- 이벤트 페이로드(`payload`)에는 이벤트 발생 시점의 데이터 스냅샷을 최대한 자세히 담는 것이 좋습니다. 수신 측 서비스가 추가적인 정보를 얻기 위해 다시 API를 호출(callback)하지 않아도 되므로, 서비스 간의 결합도를 낮출 수 있습니다.
