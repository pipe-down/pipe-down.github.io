---
title: 'JPA N+1 문제 패턴 3가지와 해결책 (패치 조인, 배치 사이즈, 엔티티 그래프)'
date: 2025-12-23 10:00:00 +0900
categories: [JPA, Performance]
tags: [jpa, n+1, fetch-join, batch-size, entity-graph]
---

## 한 줄 요약
> JPA N+1 문제는 연관된 엔티티를 조회할 때, **최초 쿼리(1) 이후 연관 엔티티 수(N)만큼 추가 쿼리가 발생하는** 성능 저하의 주범입니다. 해결책으로는 **패치 조인(Fetch Join)**, **배치 사이즈(Batch Size)**, **엔티티 그래프(@EntityGraph)**가 있습니다.

---

## 배경
- **문제**: API 응답 시간이 로컬에서는 빨랐는데, 데이터가 많은 운영 환경에서는 수십 초씩 걸리거나 타임아웃이 발생합니다.
- **분석**: JPA가 실행한 SQL 로그를 보니, `findAll()`로 쿼리 한 번만 날린 줄 알았는데, 그 이후에 수십, 수백 개의 추가 쿼리가 발생하고 있습니다.
- **목표**: N+1 문제가 발생하는 대표적인 패턴 3가지를 이해하고, 각 상황에 맞는 해결책(패치 조인, 배치 사이즈, 엔티티 그래프)을 적용하여 불필요한 쿼리를 제거하고 성능을 최적화합니다.

---

## 결론 먼저
- ✅ **N+1 문제란?**: `Team`을 조회하는 1번의 쿼리로 N개의 `Team`을 가져왔는데, 각 `Team`에 속한 `Member`들을 가져오기 위해 N번의 추가 쿼리가 발생하는 현상. 총 `1 + N`번의 쿼리가 실행됩니다.
- ✅ **해결책 1: 패치 조인 (Fetch Join)**
    - **언제**: N+1 문제 해결의 **가장 기본적이고 강력한** 방법. 연관된 엔티티를 **항상 함께** 조회해야 할 때.
    - **방법**: JPQL 쿼리에서 `JOIN FETCH` 키워드를 사용하여, 조회 시 연관 엔티티까지 프록시가 아닌 실제 객체로 함께 가져옵니다.
    - **주의**: 컬렉션 패치 조인(`OneToMany`) 시 페이징 API(`Pageable`)와 함께 사용하면 데이터 정합성 문제가 발생할 수 있습니다. (다음 글 주제)

- ✅ **해결책 2: 배치 사이즈 (@BatchSize)**
    - **언제**: 연관 엔티티가 필요할 때도 있고, 아닐 때도 있어서 **지연 로딩(Lazy Loading)을 유지**하고 싶을 때. 또는 패치 조인을 쓸 수 없는 경우.
    - **방법**: `@BatchSize` 어노테이션이나 `hibernate.default_batch_fetch_size` 설정을 통해, 지연 로딩 시점에 한 번에 N개가 아닌 지정된 size만큼의 ID를 모아 `IN` 절로 조회합니다.
    - **결과**: N번 나가던 쿼리가 `1 + (N / size)`번으로 줄어듭니다.

- ✅ **해결책 3: 엔티티 그래프 (@EntityGraph)**
    - **언제**: 패치 조인처럼 특정 쿼리에서만 연관 엔티티를 함께 조회하고 싶지만, **JPQL을 짜기 번거로울 때**.
    - **방법**: `JpaRepository`의 메서드에 `@EntityGraph(attributePaths = {"...})` 어노테이션을 붙여주면, 해당 메서드 실행 시 지정된 연관 엔티티를 함께 조회(Outer Join)해 옵니다.
    - **장점**: 코드가 간결하고 재사용성이 좋습니다.

---

## 본문

**테스트 환경**: `Team`과 `Member`가 1:N 관계라고 가정합니다.
```java
@Entity
public class Team {
    @Id @GeneratedValue
    private Long id;
    private String name;

    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();
}

@Entity
public class Member {
    @Id @GeneratedValue
    private Long id;
    private String name;

    @ManyToOne(fetch = FetchType.LAZY) // (1) 지연 로딩 설정
    @JoinColumn(name = "team_id")
    private Team team;
}
```
(1) `FetchType.LAZY`: `Member`를 조회할 때 `Team`을 즉시 가져오지 않고, 실제 `team` 객체를 사용하는 시점(e.g., `member.getTeam().getName()`)에 추가 쿼리로 가져오는 설정. N+1 문제의 주요 원인이 됩니다. (하지만 EAGER는 더 큰 문제를 일으키므로 LAZY가 기본입니다.)

### 1) N+1 발생 패턴 및 해결

#### 패턴 1: `findAll` 후 루프에서 지연 로딩 초기화

가장 흔한 N+1 발생 패턴입니다.
```java
// Controller or Service
List<Team> teams = teamRepository.findAll(); // 쿼리 1번 발생
for (Team team : teams) {
    System.out.println("Team: " + team.getName() + ", Members: " + team.getMembers().size()); // (N)번 추가 쿼리 발생
}
```
- `teamRepository.findAll()` 시점에는 `Team`만 조회하는 쿼리 1번이 나갑니다.
- 루프 안에서 `team.getMembers().size()`를 호출하는 순간, 아직 초기화되지 않은 `members` 컬렉션을 가져오기 위해 `Team`의 개수(N)만큼 추가 쿼리가 발생합니다.

**해결 1-1: 패치 조인 (Fetch Join)**
```java
// TeamRepository.java
@Query("select t from Team t join fetch t.members")
List<Team> findAllWithMembers();
```
- JPQL의 `join fetch`는 SQL의 join과 더불어, 연관된 `members` 엔티티까지 **모두 실제 데이터로 채워서** 가져오라고 JPA에게 알려주는 힌트입니다.
- 실행되는 SQL은 `INNER JOIN` (또는 `OUTER JOIN`) 1번이며, `Team`과 `Member` 데이터를 모두 가져와 영속성 컨텍스트에 채워 넣습니다.
- 따라서 루프에서 `team.getMembers()`를 호출해도 추가 쿼리가 발생하지 않습니다.

**해결 1-2: 엔티티 그래프 (@EntityGraph)**
```java
// TeamRepository.java
@Override
@EntityGraph(attributePaths = {"members"})
List<Team> findAll();
```
- `findAll` 메서드를 오버라이딩하고 `@EntityGraph`를 붙여줍니다.
- `attributePaths`에 함께 조회할 연관 엔티티 필드명(`members`)을 적어주면, JPA가 자동으로 `LEFT OUTER JOIN`을 사용한 쿼리를 생성합니다.
- 패치 조인과 동일한 효과를 내면서 코드도 훨씬 간결합니다.

#### 패턴 2: 컬렉션 DTO 변환 시 지연 로딩 초기화

```java
// Service
List<Team> teams = teamRepository.findAll(); // 쿼리 1번
List<TeamDto> dtos = teams.stream()
        .map(TeamDto::new) // 여기서 N+1 발생
        .collect(Collectors.toList());

// TeamDto.java
public class TeamDto {
    private String teamName;
    private int memberCount;

    public TeamDto(Team team) {
        this.teamName = team.getName();
        this.memberCount = team.getMembers().size(); // 지연 로딩 초기화!
    }
}
```
- 패턴 1과 본질적으로 동일합니다. DTO 생성자 내부에서 지연 로딩된 컬렉션을 사용하면서 N+1이 발생합니다.
- 해결책 역시 **패치 조인** 또는 **엔티티 그래프**를 사용한 리포지토리 메서드를 호출하는 것입니다.

#### 패턴 3: `toString()` 혹은 Lombok의 `@ToString`

디버깅 시 가장 발견하기 어려운 패턴입니다.
```java
// Team.java
@ToString // (주의!)
@Entity
public class Team {
    // ...
    @OneToMany(mappedBy = "team")
    @ToString.Exclude // (필수!) 양방향 연관관계에서는 순환 참조를 막기 위해 한쪽에 Exclude
    private List<Member> members = new ArrayList<>();
}
```
- `log.info("Teams: {}", teams)` 와 같이 로그를 찍는 순간, `teams` 리스트의 각 `Team` 객체에 대해 `toString()`이 호출됩니다.
- 만약 `@ToString`이 연관 필드인 `members`까지 출력하도록 되어 있다면, 로그를 찍는 행위만으로 N+1 문제가 발생할 수 있습니다.
- **해결**: `@ToString`을 사용할 땐 연관관계 필드, 특히 지연 로딩이 걸린 필드는 **반드시 `@ToString.Exclude`**를 붙여서 제외해야 합니다.

### 2) 배치 사이즈(Batch Size)로 지연 로딩 최적화

패치 조인은 강력하지만, 항상 연관 엔티티를 함께 쓰는 게 아니라면 불필요한 데이터를 너무 많이 가져오는 오버헤드가 있습니다. 지연 로딩의 이점을 살리면서 N+1을 완화하는 방법이 바로 배치 사이즈입니다.

**설정 1: application.yml**
```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100 # 전역 설정
```
- 이렇게 설정하면, `team.getMembers()`처럼 지연 로딩이 발생하는 시점에 JPA는 `Team`의 ID를 100개씩 모아서 `IN` 절을 사용한 쿼리를 날립니다.
- 예를 들어 `Team`이 350개라면, 350번의 쿼리가 나가는 대신 `IN (?, ?, ...)` 쿼리가 4번(100개, 100개, 100개, 50개)만 나가게 됩니다.

**설정 2: `@BatchSize` 어노테이션**
```java
// Team.java
@Entity
public class Team {
    // ...
    @BatchSize(size = 100) // 개별 설정
    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();
}
```
- 전역 설정보다 우선하며, 특정 연관관계에만 다른 배치 사이즈를 적용하고 싶을 때 유용합니다.

**실전 포인트:**
- **Fetch Join vs Batch Size**:
    - **Fetch Join**: 1번의 조인 쿼리. 데이터 전송량은 많을 수 있으나 쿼리 횟수가 적음. **대부분의 상황에서 가장 먼저 고려**할 해결책.
    - **Batch Size**: `1 + N/size`번의 `IN` 쿼리. 쿼리 횟수는 좀 더 많지만, 지연 로딩을 유지하여 유연하고, `IN` 절은 DB에서 효율적으로 처리됨. **컬렉션 페치 조인 + 페이징이 불가능한 상황**의 훌륭한 대안.
- N+1 문제는 JPA를 사용한다면 반드시 마주치게 되는 문제입니다. `hibernate.show_sql=true` 옵션과 `p6spy` 같은 라이브러리를 통해 개발 단계에서 JPA가 생성하는 쿼리를 항상 확인하는 습관을 들이는 것이 중요합니다.
