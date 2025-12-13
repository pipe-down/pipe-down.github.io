---
title: JVM 메모리 구조 한 장 요약
date: 2025-12-13 10:00:00 +0900
categories: [Java, JVM]
tags: [java, jvm, memory]
---

## 한 줄 요약
> JVM 메모리 구조는 크게 클래스 로더, 실행 엔진, 데이터 영역(Runtime Data Areas)으로 나뉘며, 이 중 개발자가 성능 튜닝을 위해 주로 다루는 곳은 **힙(Heap)**과 **스택(Stack)**이 포함된 데이터 영역입니다.

---

## 배경
- **문제**: OutOfMemoryError, Full GC로 인한 STW(Stop-the-World) 등 메모리 관련 장애는 언제나 개발자를 괴롭힙니다.
- **원인**: 이런 문제의 근본 원인을 파악하고 해결하려면 JVM이 메모리를 어떻게 사용하고 관리하는지 알아야 합니다.
- **목표**: JVM의 복잡한 메모리 구조를 핵심 영역 위주로 단순화하여, 메모리 누수나 성능 저하 이슈에 대응할 수 있는 기본기를 다집니다.

---

## 결론 먼저
- ✅ **Method Area (메서드 영역)**: 클래스, 변수, 메서드 등 메타데이터가 저장되는 **공유** 영역. (Java 8부터 Metaspace로 변경)
- ✅ **Heap (힙 영역)**: `new` 키워드로 생성된 객체와 인스턴스가 저장되는 **공유** 영역. GC(Garbage Collection)의 주 대상입니다.
- ✅ **Stack (스택 영역)**: 메서드 호출 시 생성되는 프레임(지역 변수, 파라미터 등)이 저장되는 **스레드별** 영역. 메서드가 끝나면 바로 해제됩니다.
- ✅ **PC Registers (PC 레지스터)**: 스레드별로 현재 실행할 JVM 명령어 주소를 저장합니다.
- ✅ **Native Method Stack**: Java 외의 네이티브(C/C++) 코드를 실행할 때 사용되는 스택입니다.

---

## 본문

### 1) 핵심 영역: Heap vs Stack

JVM 메모리 구조에서 가장 중요한 두 영역은 단연 **힙(Heap)**과 **스택(Stack)**입니다. 두 영역의 차이만 명확히 알아도 메모리 관련 문제의 절반은 해결할 수 있습니다.

| 구분 | Heap (힙) | Stack (스택) |
| --- | --- | --- |
| **저장 대상** | `new`로 생성된 모든 객체, 배열 | 원시 타입(primitive type), 객체 참조 주소, 메서드 정보 |
| **생명 주기** | GC에 의해 수거될 때까지 유지 | 메서드 호출 시작 ~ 종료 시까지 |
| **공유 범위** | 모든 스레드가 공유 (Thread-Safe 하지 않음) | 스레드별로 독립적으로 생성 (Thread-Safe) |
| **관리 주체** | 가비지 컬렉터 (개발자 직접 제어 불가) | JVM (메서드 호출에 따라 자동 관리) |
| **성능 특징** | 상대적으로 느림 (동적 할당) | 매우 빠름 (정적 할당) |

**실전 포인트:**
- **StackOverflowError**: 스택 영역이 꽉 찼을 때 발생합니다. 대부분 재귀 호출이 너무 깊어지거나 무한 루프에 빠졌을 때 발생합니다.
- **OutOfMemoryError: Java heap space**: 힙 영역이 꽉 찼을 때 발생합니다. 대용량 객체를 계속 생성하거나, 참조가 끊기지 않아 GC가 객체를 수거하지 못하는 '메모리 누수'가 주된 원인입니다.

### 2) 힙(Heap)의 세부 구조: Young vs Old

힙 영역은 효율적인 GC를 위해 보통 두 가지 영역으로 나뉩니다.

- **Young Generation**:
    - 새롭게 생성된 객체가 할당되는 영역입니다.
    - 이 영역에서 발생하는 GC를 **Minor GC**라고 합니다.
    - **Eden**: 새로 생성된 객체가 가장 먼저 위치하는 곳.
    - **Survivor 0 / 1**: Eden 영역에서 살아남은 객체들이 이동하는 곳. 둘 중 하나는 반드시 비어있습니다. Survivor 영역을 여러 번 거치고도 살아남은 객체는 Old Generation으로 이동(Promotion)됩니다.

- **Old Generation**:
    - Young Generation에서 오랫동안 살아남은 객체들이 저장되는 영역입니다.
    - 이 영역에서 발생하는 GC를 **Major GC(또는 Full GC)**라고 합니다.
    - Major GC는 Minor GC보다 훨씬 오래 걸리고, 애플리케이션 전체를 멈추는 **STW(Stop-the-World)**를 유발할 수 있어 성능에 치명적입니다.

**실전 포인트:**
- 잦은 Full GC는 성능 저하의 주범입니다. 힙 덤프 분석을 통해 Old Generation에 비정상적으로 많은 객체가 쌓이는 원인을 찾아야 합니다.
- `-Xms`, `-Xmx` 옵션으로 힙 전체 크기를, `-XX:NewRatio` 등의 옵션으로 Young/Old 영역 비율을 조절하여 애플리케이션 특성에 맞게 튜닝할 수 있습니다.

### 3) 예시 코드로 이해하기

```java
public class MemoryExample {

    public static void main(String[] args) {
        int localValue = 10; // 1. Stack에 저장 (지역 변수)
        User user = new User("Alice"); // 2. Heap에 User 객체 생성, user 참조 변수는 Stack에 저장
        user.printName();
    }
}

class User {
    private String name; // 4. Heap에 있는 User 객체 내부에 저장

    public User(String name) {
        this.name = name;
    }

    public void printName() {
        String message = "My name is " + this.name; // 3. Stack에 message 참조 변수, Heap에 문자열 객체 생성
        System.out.println(message);
    }
}
```

**실행 흐름:**
1. `main` 메서드가 호출되면, `main`을 위한 스택 프레임이 **스택 영역**에 생성됩니다.
2. `localValue` 변수는 스택 프레임 안에 직접 저장됩니다.
3. `new User("Alice")` 코드가 실행되면, `User` 객체는 **힙 영역**에 생성되고, 그 객체를 가리키는 참조 주소(`user`)가 스택 프레임 안에 저장됩니다.
4. `printName` 메서드가 호출되면, 새로운 스택 프레임이 스택 영역의 맨 위에 쌓입니다.
5. `message` 참조 변수는 `printName` 스택 프레임에, `"My name is Alice"`라는 문자열 객체는 힙에 생성됩니다.
6. `printName` 메서드가 종료되면, 해당 스택 프레임은 스택에서 제거됩니다.
7. `main` 메서드가 종료되면, 프로그램이 끝나면서 힙에 있던 `User` 객체 등은 GC 대상이 됩니다.
