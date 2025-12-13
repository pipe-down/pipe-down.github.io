---
title: 'JPA 페이징과 Fetch Join을 함께 쓸 때 벌어지는 일과 대안'
date: 2025-12-24 10:00:00 +0900
categories: [JPA, Performance]
tags: [jpa, paging, fetch-join, batch-size, n+1]
---

## 한 줄 요약
> 일대다(OneToMany) 관계의 엔티티를 **컬렉션 페치 조인(Collection Fetch Join)** 하면서 **페이징(Paging)**을 적용하면, DB에서 가져온 데이터가 뻥튀기되어 메모리에서 페이징 처리를 하므로 **데이터가 누락되거나 성능 저하**가 발생할 수 있습니다.

---

## 배경
- **문제**: 게시글 목록을 페이징으로 조회하는 API가 있습니다. N+1 문제를 해결하기 위해 댓글(`Comment`)까지 페치 조인했더니, `size=10`으로 요청했는데 3개의 게시글만 응답으로 오는 등 페이징이 이상하게 동작합니다.
- **분석**: Hibernate가 경고(WARN) 로그를 남깁니다. `HHH000104: firstResult/maxResults specified with collection fetch; applying in memory!` 이 로그의 의미는, DB 레벨에서 페이징을 못하고 모든 데이터를 메모리로 가져와서 페이징을 했다는 뜻입니다.
- **목표**: 컬렉션 페치 조인과 페이징을 함께 사용할 수 없는 이유를 명확히 이해하고, 이 문제를 해결하기 위한 현실적인 대안(배치 사이즈, DTO 직접 조회 등)을 알아봅니다.

---

## 결론 먼저
- ✅ **문제의 원인**: DB는 `JOIN` 시 '다(Many)' 쪽에 맞춰 row 수가 늘어납니다. 게시글 1개에 댓글이 10개라면, `JOIN` 결과는 10개의 row가 됩니다. 이 상태에서 `LIMIT 10`을 걸면, 의도와 달리 게시글 1개에 대한 데이터만 가져오게 되므로 **DB 레벨 페이징의 의미가 깨집니다.**
- ✅ **Hibernate의 동작**: 이 문제를 인지한 Hibernate는 일단 `JOIN`된 모든 데이터를 DB에서 가져온 뒤, 애플리케이션 메모리에서 페이징(offset, limit)을 처리합니다. 데이터가 수백만 건이라면 **OOM(OutOfMemoryError)** 발생의 원인이 됩니다.
- ✅ **대안 1. 배치 사이즈 (Batch Size) 적용 (가장 간단하고 효과적인 해결책)**:
    - 페치 조인을 제거하고, `default_batch_fetch_size` 옵션을 적용합니다.
    - `findAll`로 게시글을 페이징 조회(쿼리 1번)하고, 지연 로딩된 댓글은 `IN` 절을 통해 배치로 조회(쿼리 1번)하므로 N+1 문제가 해결됩니다.
- ✅ **대안 2. DTO로 직접 조회**:
    - 페이징이 포함된 복잡한 조회는 JPA가 엔티티로 영속성 관리하는 것을 포기하고, JPQL이나 QueryDSL을 이용해 처음부터 필요한 데이터만 담는 DTO로 직접 조회하는 것이 효과적일 수 있습니다.

---

## 본문

**테스트 환경**: `Post`(게시글)와 `Comment`(댓글)는 1:N 관계입니다.
- Post 1 : Comment 1, Comment 2
- Post 2 : Comment 3, Comment 4, Comment 5
- Post 3 : Comment 6

### 1) 문제가 발생하는 시나리오

N+1을 해결하기 위해 다음과 같이 컬렉션 페치 조인을 사용한 페이징 쿼리를 작성했습니다.

```java
// PostRepository.java
@Query(value = "select p from Post p join fetch p.comments",
       countQuery = "select count(p) from Post p")
Page<Post> findAllWithComments(Pageable pageable);

// Service
Page<Post> postPage = postRepository.findAllWithComments(Page.of(0, 2)); // 1페이지, 2개씩
```
- **기대**: Post 2개를 가져오고, 각 Post의 댓글들도 함께 조회되길 기대.
- **실제 SQL 결과 (DB 관점)**:

| post_id | post_title | comment_id | comment_content |
|---|---|---|---|
| 1 | "JPA" | 1 | "Good" |
| 1 | "JPA" | 2 | "Nice" |
| 2 | "Spring" | 3 | "Awesome" |
| 2 | "Spring" | 4 | "Great" |
| 2 | "Spring" | 5 | "Wow" |
| 3 | "Test" | 6 | "Okay" |

- 위 결과에서 `LIMIT 2`를 걸면, `post_id=1`인 데이터 2건만 가져오게 됩니다. `post_id=2`인 데이터는 아예 조회 대상에서 제외됩니다.
- JPA(Hibernate)는 이런 데이터 불일치를 막기 위해, DB에서 `LIMIT`을 사용하지 않고 **6건의 데이터를 모두 애플리케이션으로 가져옵니다.** 그리고 **메모리에서** offset=0, size=2에 맞는 Post 2개(`Post 1`, `Post 2`)를 추려내어 반환합니다.
- **결과**:
    - **WARN 로그**: `firstResult/maxResults specified with collection fetch; applying in memory!`
    - **성능 문제**: 데이터가 많아지면 모든 데이터를 메모리에 올리다가 OOM 발생.
    - **데이터 중복**: `Post` 객체는 `post_id`가 같으면 같은 인스턴스로 취급되지만, 컬렉션(`comments`)은 중복될 수 있습니다. `DISTINCT`를 사용하면 중복 문제는 해결되지만, 근본적인 메모리 페이징 문제는 그대로입니다.

### 2) 대안 1: 배치 사이즈(Batch Size)로 해결 (권장)

가장 간단하고, 대부분의 상황에서 효과적인 방법입니다. 지연 로딩을 유지하면서 성능을 잡습니다.

**1. `join fetch` 제거**: 리포지토리 쿼리를 평범한 `findAll`로 되돌립니다.
```java
// PostRepository.java
// 평범한 JpaRepository의 findAll(pageable)을 사용
```

**2. `application.yml`에 배치 사이즈 설정**:
```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100 # 한 번에 IN 절로 조회할 ID 개수
```

**3. 서비스 로직 실행**:
```java
// Service
Page<Post> postPage = postRepository.findAll(PageRequest.of(0, 10));

// DTO 변환 또는 로직 처리
List<PostDto> dtos = postPage.getContent().stream()
    .map(PostDto::new) // DTO 생성자에서 post.getComments() 호출
    .collect(Collectors.toList());
```

**동작 방식**:
1.  `postRepository.findAll()` 시점: `Post`를 조회하는 페이징 쿼리 1번이 실행됩니다. (e.g., `select * from post limit 10`)
2.  `map(PostDto::new)`에서 각 `post.getComments()`를 호출하는 시점:
    - 첫 번째 `Post`의 댓글을 가져오기 위해 지연 로딩이 발생합니다.
    - 이때 Hibernate는 나머지 9개 `Post`의 댓글도 곧 필요할 것을 알고, 10개의 `post_id`를 모아 **`IN` 절 쿼리**를 1번만 날립니다. (e.g., `select * from comment where post_id in (?, ?, ..., ?)` )
3.  **결과**: 총 2번의 쿼리로 페이징과 N+1 문제를 모두 해결했습니다. DB와 애플리케이션 양쪽의 부하를 모두 줄이는 균형 잡힌 방법입니다.

### 3) 대안 2: DTO로 직접 조회 (성능 최적화)

엔티티로 조회한 뒤 DTO로 변환하는 과정 자체가 오버헤드라고 판단될 때, 또는 여러 테이블을 복잡하게 조인해야 할 때 유용합니다.

**1. JPQL에서 DTO 생성자 직접 호출**:
```java
// PostWithCommentCountDto.java
@Getter
public class PostWithCommentCountDto {
    private Long id;
    private String title;
    private Long commentCount;

    public PostWithCommentCountDto(Long id, String title, Long commentCount) {
        this.id = id;
        this.title = title;
        this.commentCount = commentCount;
    }
}

// PostRepository.java
@Query("select new com.myapp.PostWithCommentCountDto(p.id, p.title, size(p.comments)) from Post p")
Page<PostWithCommentCountDto> findAllAsDto(Pageable pageable);
```
- JPQL의 `new` 키워드를 사용해 조회 결과를 즉시 DTO로 만듭니다.
- 댓글 내용 전체가 아닌, 댓글 개수(`size(p.comments)`)만 필요할 때 효과적입니다.

**2. QueryDSL 사용**:
- JPQL보다 타입-세이프하고 동적 쿼리 작성이 용이합니다. 복잡한 조회 조건이 필요하다면 QueryDSL로 DTO를 조회하는 것이 유지보수에 유리합니다.

**실전 포인트**:
- **`ToOne` 관계는 괜찮다**: `ManyToOne`, `OneToOne` 관계는 `JOIN`해도 데이터 뻥튀기가 발생하지 않으므로, 페치 조인과 페이징을 함께 사용해도 문제가 없습니다. 문제는 오직 **`OneToMany`** 관계인 '컬렉션'을 페치 조인할 때만 발생합니다.
- **성능 vs 복잡도**: '배치 사이즈' 방식이 엔티티 모델을 그대로 활용할 수 있어 가장 간단합니다. 'DTO 직접 조회'는 성능을 극한으로 끌어올릴 수 있지만, JPQL/QueryDSL 코드가 늘어나고 엔티티의 장점(변경 감지 등)을 활용할 수 없어 복잡도가 올라갑니다. 프로젝트의 요구사항에 맞춰 적절한 방법을 선택해야 합니다.
