---
title: equals와 hashCode 실전 함정 (feat. HashMap)
date: 2025-12-16 10:00:00 +0900
categories: [Java, Best Practice]
tags: [java, equals, hashcode, hashmap]
---

## 한 줄 요약
> `equals()`만 오버라이딩하고 `hashCode()`를 빠뜨리면 `HashMap`, `HashSet` 등 해시 기반 컬렉션이 **객체를 찾지 못하는** 치명적인 문제가 발생하며, 이는 디버깅하기 매우 어려운 버그로 이어집니다.

---

## 배경
- **문제**: DB에서 분명히 조회해 온 객체인데, `HashMap`의 `get()` 메서드로 `null`이 리턴됩니다. `contains()` 결과도 `false`입니다. 객체를 `Set`에 넣었는데 중복 저장이 되는 현상도 발생합니다.
- **분석**: 눈으로 보기엔 똑같은 데이터인데 왜 못 찾을까? 원인은 객체의 '동등성(equality)'과 '동일성(identity)' 개념을 혼동하고, `equals`와 `hashCode`의 규약을 어겼기 때문입니다.
- **목표**: `equals`와 `hashCode`의 관계와 반드시 함께 오버라이딩해야 하는 이유를 이해하고, 해시 기반 컬렉션에서 발생하는 문제를 통해 실전 함정을 파악합니다.

---

## 결론 먼저
- ✅ **`equals()`와 `hashCode()`의 핵심 규약**:
    1.  `equals()` 비교 결과가 `true`인 두 객체는 **반드시** 동일한 `hashCode()` 값을 반환해야 한다.
    2.  `hashCode()` 값이 다르다면, 두 객체는 `equals()` 비교 시 **반드시** `false`여야 한다. (역은 성립하지 않음)
- ✅ **함정의 핵심**: `equals()`만 재정의하고 `hashCode()`를 그대로 두면(Object 클래스의 `hashCode`는 객체 주소 기반), 내용이 같아도 해시코드가 다른 객체가 만들어집니다.
- ✅ **그 결과**: `HashMap`은 `put()`할 때의 해시코드와 `get()`할 때의 해시코드가 달라져, 같은 내용의 객체라도 다른 버킷(bucket)을 찾아가므로 데이터를 찾지 못합니다.
- ✅ **해결책**:
    1.  `equals()`를 오버라이딩할 땐 **반드시 `hashCode()`도 함께** 오버라이딩한다.
    2.  IDE(IntelliJ, Eclipse)의 자동 생성 기능을 활용하자. (가장 안전하고 쉬운 방법)
    3.  Lombok의 `@EqualsAndHashCode` 어노테이션을 사용하자.
    4.  Java 16+의 `record` 타입을 사용하면 자동으로 구현해준다.

---

## 본문

### 1) 동일성(Identity) vs 동등성(Equality)

- **동일성 (Identity, `==`)**: 두 참조 변수가 **완전히 동일한 메모리 주소**의 객체를 가리키는지 비교합니다.
- **동등성 (Equality, `equals()`)**: 두 객체가 메모리 주소는 다르더라도, **논리적으로 같은 내용**을 가지고 있는지 비교합니다.

```java
String s1 = new String("hello");
String s2 = new String("hello");

System.out.println(s1 == s2);         // false (서로 다른 객체)
System.out.println(s1.equals(s2));    // true (내용은 같음)
```
`Object` 클래스의 기본 `equals()`는 `==`와 동일하게 동작합니다. 우리가 원하는 '내용 비교'를 위해서는 `equals()`를 오버라이딩해야 합니다.

### 2) 함정 시나리오: 왜 HashMap에서 객체를 못 찾을까?

`HashMap`은 `(Key, Value)` 쌍을 저장할 때, Key의 `hashCode()` 값으로 데이터를 저장할 '버킷' 위치를 결정합니다. 데이터를 찾을 때도 마찬가지로 Key의 `hashCode()`로 버킷을 먼저 찾고, 그 안에서 `equals()`로 정확한 데이터를 찾습니다.

이제 `equals()`만 오버라이딩한 `Member` 클래스로 실험해 보겠습니다.

**잘못된 예시:**
```java
class Member {
    private String email;

    public Member(String email) { this.email = email; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Member member = (Member) o;
        return Objects.equals(email, member.email);
    }

    // hashCode() 오버라이딩을 깜빡했다!
}

// 테스트
Map<Member, String> map = new HashMap<>();
Member key1 = new Member("test@email.com");
map.put(key1, "Alice");

Member key2 = new Member("test@email.com"); // 내용은 같지만 다른 객체
System.out.println("key1.equals(key2): " + key1.equals(key2)); // true
System.out.println("key1.hashCode(): " + key1.hashCode());   // e.g., 1163157884
System.out.println("key2.hashCode(): " + key2.hashCode());   // e.g., 1956725890 (다름!)

System.out.println("map.get(key2): " + map.get(key2)); // null
```
**실행 결과 분석:**
1.  `map.put(key1, "Alice")`: `key1`의 해시코드(`1163157884`)에 해당하는 버킷에 "Alice"를 저장합니다.
2.  `map.get(key2)`: `key2`의 해시코드(`1956725890`)를 이용해 버킷을 찾아갑니다.
3.  `key1`과 `key2`는 `equals()` 결과는 `true`이지만, `hashCode()`가 다르므로 서로 다른 버킷을 찾아가게 됩니다.
4.  결국 `key2`의 해시코드로 찾아간 버킷에는 아무 데이터도 없으므로 `null`이 반환됩니다. `equals()`는 비교해 볼 기회조차 얻지 못합니다.

### 3) 올바른 해결책: hashCode() 함께 구현하기

위 문제를 해결하려면 규약에 맞게 `hashCode()`도 오버라이딩해야 합니다. `equals()` 비교에 사용된 필드(`email`)를 `hashCode()` 생성에도 사용해야 합니다.

**올바른 예시:**
```java
class Member {
    private String email;

    // constructor, equals ...

    @Override
    public int hashCode() {
        return Objects.hash(email); // equals()에서 사용한 필드로 해시코드 생성
    }
}

// 테스트
Map<Member, String> map = new HashMap<>();
Member key1 = new Member("test@email.com");
map.put(key1, "Alice");

Member key2 = new Member("test@email.com");
System.out.println("key1.equals(key2): " + key1.equals(key2)); // true
System.out.println("key1.hashCode(): " + key1.hashCode());   // e.g., 51003598
System.out.println("key2.hashCode(): " + key2.hashCode());   // e.g., 51003598 (같음!)

System.out.println("map.get(key2): " + map.get(key2)); // "Alice"
```
**실행 결과 분석:**
1.  `key1`과 `key2`는 이제 동일한 해시코드를 반환합니다.
2.  `map.get(key2)`를 호출하면 `key2`의 해시코드로 `key1`이 저장된 버킷을 정확히 찾아갑니다.
3.  해당 버킷 안의 데이터들 중 `key2`와 `equals()`가 `true`인 키를 찾아 최종적으로 "Alice"를 반환합니다.

**실전 포인트:**
- **JPA Entity와 `equals`/`hashCode`**: JPA Entity를 `HashMap`의 키나 `HashSet`의 원소로 사용할 때 특히 주의해야 합니다. 식별자(`@Id`) 필드만으로 `equals`/`hashCode`를 구현하는 것이 일반적입니다. 아직 DB에 저장되지 않은 프록시 객체 등을 다룰 때 문제가 생길 수 있으므로, 비즈니스 키(e.g. `email`)가 있다면 그것을 기반으로 구현하는 것도 좋은 전략입니다.
- **`Objects.hash(...)`**: Java 7 이상부터 제공되는 `Objects.hash()` 유틸리티 메서드를 사용하면 `null`-safe 하고 간편하게 해시코드를 생성할 수 있으니 직접 구현보다 활용을 권장합니다.
