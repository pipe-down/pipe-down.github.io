---
title: '세션/토큰 저장을 Redis로 할 때 주의점 3가지'
date: 2026-01-01 10:00:00 +0900
categories: [Backend, Architecture]
tags: [redis, session, token, stateless, authentication]
---

## 한 줄 요약
> Redis는 분산 환경에서 세션/토큰을 관리하는 훌륭한 도구이지만, **데이터 유실 가능성**, **적절한 TTL(Time-To-Live) 설정**, **직렬화 방식**이라는 세 가지 핵심 요소를 반드시 고려해야 안정적인 인증 시스템을 구축할 수 있습니다.

---

## 배경
- **문제**: 서버를 스케일 아웃(scale-out)했더니 사용자들이 로그인을 반복해야 하는 문제가 발생했습니다. 로드 밸런서가 요청을 다른 서버로 보낼 때마다 해당 서버에는 세션 정보가 없기 때문입니다.
- **해결책**: 여러 서버가 세션 정보를 공유할 수 있도록 외부 스토리지로 Redis를 도입하기로 결정했습니다.
- **고민**: 그런데 Redis에 세션 데이터를 그냥 저장하기만 하면 될까요? Redis 서버가 다운되면 모든 사용자의 로그인이 풀리는 건 아닐까? Refresh Token은 얼마나 길게 저장해야 할까?

---

## 결론 먼저
- ✅ **주의점 1: 데이터 유실 가능성 (Persistence)**
    - Redis는 인메모리(In-Memory) 데이터베이스라 매우 빠르지만, 서버 장애 시 데이터가 유실될 수 있습니다. **세션/토큰 정보는 최악의 경우 유실되어도 괜찮은 데이터**라는 전제하에 사용해야 합니다.
    - 데이터 보존이 중요하다면, Redis의 **AOF(Append-Only File)** 또는 **RDB(Snapshotting)** 옵션을 활성화하여 디스크에 백업해야 합니다.

- ✅ **주의점 2: TTL(Time-To-Live) 설정의 중요성**
    - 모든 세션/토큰 데이터에는 **반드시 만료 시간(TTL)**을 설정해야 합니다. TTL이 없으면 사용자가 재로그인하지 않는 한 데이터가 영원히 쌓여 메모리 낭비를 초래합니다.
    - **Access Token**: 수명 주기가 짧으므로(e.g., 30분) TTL도 짧게 설정합니다.
    - **Refresh Token**: 수명 주기가 길고(e.g., 2주), Access Token 재발급에만 사용되므로 보안을 위해 신중하게 TTL을 관리해야 합니다.

- ✅ **주의점 3: 객체 직렬화(Serialization) 방식**
    - 세션에 저장되는 사용자 정보 객체(`UserDto` 등)는 Redis에 저장하기 위해 바이트(byte) 형태로 변환(직렬화)되어야 합니다.
    - **Java 기본 직렬화**는 비효율적이고 다른 언어와 호환되지 않으므로, **JSON(Jackson, Gson)** 기반의 직렬화를 사용하는 것이 성능과 확장성 면에서 훨씬 유리합니다.

---

## 본문

### 1) 데이터 유실 가능성: Redis는 만능이 아니다

Redis는 기본적으로 모든 데이터를 메모리에 저장합니다. 만약 Redis 프로세스가 종료되거나 서버가 재부팅되면 메모리의 모든 데이터는 사라집니다.

- **왜 세션 저장소로 괜찮은가?**: 세션 정보는 사용자의 로그인 상태를 유지하기 위한 '휘발성' 데이터입니다. 최악의 경우 Redis 장애로 모든 세션이 사라지더라도, 사용자들이 **다시 로그인**하면 서비스는 정상적으로 동작할 수 있습니다. 즉, 서비스의 핵심 데이터가 아니므로 유실을 감내할 수 있습니다.
- **반면, 사용하면 안 되는 경우**: 사용자 정보, 상품 목록, 주문 내역 등 **유실되면 안 되는 핵심 데이터**의 기본 저장소로 Redis를 사용해서는 안 됩니다. 이런 데이터는 RDBMS(MySQL, PostgreSQL 등)에 저장해야 합니다.

**데이터 보존이 필요하다면? (Persistence)**
- **RDB (Snapshotting)**: 특정 시점의 메모리 상태를 스냅샷으로 찍어 디스크에 저장합니다. `SAVE` 또는 `BGSAVE` 명령으로 수행됩니다.
- **AOF (Append-Only File)**: 모든 쓰기(write) 명령어를 로그 파일에 기록해 둡니다. 서버 재시작 시 이 로그를 순차적으로 재실행하여 데이터를 복구합니다. RDB보다 데이터 유실 가능성이 적지만 파일 크기가 커질 수 있습니다.
- `Spring Boot` + `spring-session-data-redis`를 사용하면, 세션에 대한 CRUD 작업이 Redis에 자동으로 반영됩니다. 이때 Redis의 Persistence 설정을 켜두면 안정성을 높일 수 있습니다.

### 2) TTL 설정: 메모리 누수를 막는 생명선

만료 시간이 없는 키는 누군가 명시적으로 삭제해주지 않는 한 Redis 메모리에 영원히 남게 됩니다. 이는 심각한 메모리 낭비로 이어져 결국 장애의 원인이 됩니다.

**Access Token vs Refresh Token의 TTL 관리**

- **Access Token**:
    - **목적**: 실제 API 요청의 인증에 사용.
    - **특징**: 수명이 짧다 (보통 30분 ~ 1시간). 탈취되더라도 피해를 최소화하기 위함.
    - **Redis 저장**: `Key: "access_token:{jwt_value}"`, `Value: "user_id:{userId}"`, `TTL: 30분`
    - 이렇게 저장해두면, 특정 사용자를 강제로 로그아웃 시키고 싶을 때 해당 Access Token 키를 삭제하기만 하면 됩니다.

- **Refresh Token**:
    - **목적**: Access Token이 만료되었을 때, 새로운 Access Token을 발급받기 위해 사용.
    - **특징**: 수명이 길다 (보통 1주 ~ 2주).
    - **Redis 저장**: `Key: "refresh_token:{userId}"`, `Value: "{jwt_value}"`, `TTL: 2주`
    - `userId`를 키로 사용하면, 한 사용자는 단 하나의 Refresh Token만 가질 수 있게 하여 동시 로그인을 제어하거나, 비밀번호 변경 시 기존 Refresh Token을 무효화하기 편리합니다.

**Spring Session의 TTL 관리**
- `spring-session-data-redis`를 사용하면 `application.yml`에서 세션의 기본 TTL을 설정할 수 있습니다.
    ```yaml
    spring:
      session:
        timeout: 1800 # 초 단위 (30분)
        store-type: redis
    ```
- 이 라이브러리는 세션이 만료되면 Redis에서 자동으로 데이터를 삭제해줍니다.

### 3) 직렬화: 성능과 확장성을 잡는 열쇠

Java 객체를 네트워크로 전송하거나 디스크/메모리에 저장하려면 바이트 스트림으로 변환하는 '직렬화' 과정이 필요합니다.

**Java 기본 직렬화 (비권장)**
- `implements Serializable` 인터페이스를 구현하는 방식.
- **단점**:
    1.  **무겁고 느리다**: 클래스의 메타데이터까지 포함하여 결과물의 바이트 크기가 큽니다.
    2.  **호환성 문제**: 오직 Java 환경에서만 해석할 수 있습니다. 나중에 Python이나 Node.js 서버가 해당 Redis 데이터를 읽어야 할 경우 문제가 됩니다.
    3.  **유지보수 어려움**: `serialVersionUID`를 관리해야 하는 등 번거롭습니다.

**JSON 직렬화 (권장)**
- Jackson 또는 Gson 라이브러리를 사용하여 객체를 JSON 문자열로 변환하고, 이를 Redis에 저장하는 방식.
- **장점**:
    1.  **가볍고 빠르다**: 사람이 읽을 수 있는 텍스트 기반이라 용량이 작고 파싱 속도가 빠릅니다.
    2.  **언어 독립적**: 모든 현대 프로그래밍 언어가 JSON을 지원하므로 시스템 확장성이 매우 좋습니다.
    3.  **유연성**: 필드 추가/삭제 등 객체 구조가 변경되어도 하위 호환성을 유지하기 용이합니다.

**Spring Boot에서 JSON 직렬화 설정하기**
- `RedisTemplate`의 직렬화 방식을 `GenericJackson2JsonRedisSerializer`나 `StringRedisSerializer`로 설정하여 간단하게 변경할 수 있습니다.
```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        // Key는 String, Value는 JSON으로 직렬화
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
}
```

**실전 포인트**:
- **Redis를 캐시로만 쓸 것인가, 세션 스토어로 쓸 것인가?**: 단순히 DB 조회 결과를 캐싱하는 용도라면 데이터 유실은 큰 문제가 안되지만, 사용자의 로그인 상태를 관리하는 세션 스토어로 쓴다면 최소한의 안정성(Persistence, HA 구성)을 확보하는 것을 고려해야 합니다.
- **보안**: Redis는 매우 빠르지만, 기본적으로 네트워크 보안이 취약할 수 있습니다. 방화벽을 통해 허용된 서버만 Redis에 접근하도록 하고, 필요하다면 비밀번호를 설정하는 등 보안 조치를 잊지 말아야 합니다.
