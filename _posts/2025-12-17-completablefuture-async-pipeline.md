---
title: CompletableFuture로 비동기 파이프라인 만들기
date: 2025-12-17 10:00:00 +0900
categories: [Java, Concurrency]
tags: [java, completablefuture, async, concurrency]
---

## 한 줄 요약
> Java 8의 `CompletableFuture`를 사용하면 여러 비동기 작업을 **논블로킹(Non-blocking)** 방식으로 엮어 **읽기 쉽고 효율적인 비동기 파이프라인**을 구축할 수 있으며, 콜백 지옥(Callback Hell)을 피할 수 있습니다.

---

## 배경
- **문제**: 외부 API를 여러 개 호출하거나, 오래 걸리는 I/O 작업을 순차적으로 처리하는 로직 때문에 시스템 전체 응답 시간이 길어집니다.
- **예시**:
    1. 사용자 ID로 사용자 정보를 조회한다. (API A, 1초 소요)
    2. 조회된 사용자 정보의 주소로 날씨를 조회한다. (API B, 1초 소요)
    3. 사용자 정보의 관심사로 추천 상품 목록을 조회한다. (API C, 1초 소요)
- **전통적인 방식**: 1, 2, 3번 작업을 순차적으로 실행하면 총 3초가 걸립니다. 1번과 3번은 서로 의존성이 없으므로 병렬 처리가 가능하지만, 직접 `Thread`나 `ExecutorService`를 다루고 콜백을 관리하는 것은 복잡하고 가독성이 떨어집니다.

---

## 결론 먼저
- ✅ **`CompletableFuture`란?**: 비동기 작업의 결과를 담는 '미래의 그릇'입니다. 작업이 완료되면 이 그릇에 결과가 담기거나 예외가 발생합니다. `Future`를 더욱 발전시켜 조합, 예외 처리 등 다양한 기능을 제공합니다.
- ✅ **비동기 작업 생성**: `supplyAsync(() -> 작업)`을 사용해 간단히 비동기 작업을 시작하고 `CompletableFuture`를 반환받을 수 있습니다.
- ✅ **파이프라인 구축**:
    - `thenApply(결과 -> 다음 작업)`: 이전 작업의 결과를 받아 새로운 값을 반환하는 동기적인 작업을 연결합니다.
    - `thenCompose(결과 -> 다음 CompletableFuture)`: 이전 작업의 결과를 받아 **비동기 작업**을 연결할 때 사용합니다. (flatMap과 유사)
    - `thenCombine(다른 Future, (결과1, 결과2) -> 최종 결과)`: 두 비동기 작업이 모두 완료되면 그 결과들을 조합합니다.
- ✅ **장점**: 논블로킹 방식으로 여러 작업을 조합하여 전체 실행 시간을 단축하고, 코드가 선언적이고 읽기 쉬워집니다.

---

## 본문

### 1) 기본: CompletableFuture 시작하기

가장 간단한 비동기 작업은 `supplyAsync`로 시작할 수 있습니다. 이 메서드는 `Supplier` (인자 없이 결과만 반환하는 함수형 인터페이스)를 받아 백그라운드 스레드에서 실행하고, 즉시 `CompletableFuture`를 반환합니다.

```java
// "작업"을 별도 스레드에서 실행하고 즉시 CompletableFuture<String>을 반환
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    // 오래 걸리는 작업 (예: 외부 API 호출)
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        throw new IllegalStateException(e);
    }
    return "Hello, Async World!";
});

// 메인 스레드는 다른 작업을 계속 할 수 있음 (Non-blocking)
System.out.println("메인 스레드는 기다리지 않고 다음으로 진행!");

// 작업 결과를 얻고 싶을 때까지 기다림 (Blocking)
String result = future.join();
System.out.println(result);
```
**실행 결과:**
```
메인 스레드는 기다리지 않고 다음으로 진행!
(1초 후)
Hello, Async World!
```
`supplyAsync`는 기본적으로 JVM의 공용 스레드 풀인 `ForkJoinPool.commonPool()`을 사용합니다. 만약 별도의 스레드 풀을 사용하고 싶다면 `supplyAsync(작업, executor)` 형태로 `Executor`를 지정할 수 있습니다.

### 2) 핵심: 비동기 파이프라인 구축하기

`CompletableFuture`의 진가는 여러 작업을 엮을 때 나타납니다.

**시나리오**: 사용자 정보를 가져오고(`getUserInfo`), 그 정보로 사용자의 최신 글 목록을 가져온다(`getLatestPosts`).

**잘못된 예시 (Blocking Hell):**
```java
// 각 작업이 1초씩 걸린다고 가정
UserInfo userInfo = getUserInfo("userId").join();      // 여기서 1초 대기 (Blocking)
List<Post> posts = getLatestPosts(userInfo).join(); // 여기서 1초 대기 (Blocking)
// 총 2초 소요
```

**좋은 예시 (`thenCompose`):**
`thenCompose`는 한 비동기 작업의 결과를 다음 비동기 작업의 입력으로 사용할 때 씁니다.
```java
CompletableFuture<List<Post>> postsFuture = getUserInfo("userId")
    .thenCompose(userInfo -> getLatestPosts(userInfo));

List<Post> posts = postsFuture.join(); // 마지막에 한 번만 대기
// 총 1초 소요 (파이프라인 내부에서 논블로킹으로 연결됨)
```
- `getUserInfo`가 완료되면, 그 결과(`userInfo`)가 `thenCompose`의 람다 표현식으로 전달됩니다.
- 람다 표현식은 `getLatestPosts(userInfo)`를 호출하여 새로운 `CompletableFuture`를 반환합니다.
- `thenCompose`는 이 새로운 `Future`를 전체 파이프라인의 다음 단계로 반환하여, 마치 `flatMap`처럼 중첩된 `Future`를 벗겨내 줍니다.

### 3) 여러 작업 병렬 실행 후 조합하기 (`thenCombine`)

서로 의존성이 없는 두 작업을 병렬로 실행하고, 두 결과가 모두 준비되면 이를 조합하고 싶을 때 `thenCombine`을 사용합니다.

**시나리오**: 사용자 정보(`getUserInfo`)와 인기 상품 목록(`getPopularItems`)을 동시에 조회한 후, 이를 조합하여 페이지를 렌더링한다.

```java
CompletableFuture<UserInfo> userInfoFuture = getUserInfo("userId");
CompletableFuture<List<Item>> popularItemsFuture = getPopularItems();

CompletableFuture<Page> pageFuture = userInfoFuture
    .thenCombine(popularItemsFuture, (userInfo, items) -> new Page(userInfo, items));

Page page = pageFuture.join();
// 총 1초 소요 (두 작업이 병렬로 실행됨)
```
- `userInfoFuture`와 `popularItemsFuture`가 동시에 실행됩니다.
- 둘 다 완료되면, `thenCombine`의 두 번째 인자인 람다 표현식이 실행됩니다.
- 이 람다는 두 `Future`의 결과(`userInfo`, `items`)를 인자로 받아 `Page` 객체를 생성하여 최종 결과로 반환합니다.

### 4) 예외 처리 및 고급 기능

- **예외 처리 (`exceptionally`)**: 파이프라인 중간에 예외가 발생했을 때 복구 로직을 제공합니다.
    ```java
    getUserInfo("invalidUserId")
        .exceptionally(ex -> new UserInfo("Guest")) // 예외 발생 시 Guest 유저 정보 반환
        .thenAccept(userInfo -> System.out.println("Welcome, " + userInfo.getName()));
    ```
- **여러 작업 중 하나라도 완료되면 실행 (`anyOf`)**:
    여러 외부 API 중 가장 빨리 응답 오는 결과를 사용하고 싶을 때 유용합니다.
    ```java
    CompletableFuture.anyOf(api1Future, api2Future, api3Future)
        .thenAccept(result -> System.out.println("가장 빠른 결과: " + result));
    ```
- **모든 작업이 완료될 때까지 대기 (`allOf`)**:
    반환값이 없는 여러 비동기 작업을 모두 실행 완료하고 싶을 때 사용합니다.
    ```java
    CompletableFuture.allOf(task1, task2, task3)
        .thenRun(() -> System.out.println("모든 작업 완료!"));
    ```

**실전 포인트:**
- **I/O Bound 작업에 최적**: `CompletableFuture`는 DB 조회, 외부 API 호출 등 대기 시간이 긴 I/O 작업에서 스레드 자원을 효율적으로 사용하는 데 가장 큰 효과를 발휘합니다.
- **스레드 풀 관리**: 무거운 작업을 많이 처리한다면, 애플리케이션의 특성에 맞는 별도의 `ExecutorService`를 생성하여 `supplyAsync` 등에 명시적으로 주입하는 것이 좋습니다. 이는 JVM의 공용 스레드 풀 고갈을 막고 안정성을 높입니다.
