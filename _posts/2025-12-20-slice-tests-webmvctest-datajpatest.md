---
title: '슬라이스 테스트: @WebMvcTest vs @DataJpaTest 언제 쓸까?'
date: 2025-12-20 10:00:00 +0900
categories: [Spring Boot, Test]
tags: [spring, test, webmvctest, datajpatest, mockito]
---

## 한 줄 요약
> **`@WebMvcTest`**는 컨트롤러 계층만, **`@DataJpaTest`**는 JPA 리포지토리 계층만 잘라내어 테스트하는 **슬라이스 테스트(Slice Test)**입니다. 모든 빈을 띄우는 무거운 `@SpringBootTest` 대신 사용하여 **빠르고 집중적인 단위 테스트**를 작성할 수 있습니다.

---

## 배경
- **문제**: 테스트 코드 하나 실행하는 데 10초 이상 걸립니다. 전체 테스트를 실행하면 커피 한 잔 마시고 와야 합니다. 테스트가 느리니 TDD는커녕 테스트 코드 작성 자체가 부담스럽습니다.
- **원인**: 모든 테스트에 `@SpringBootTest`를 남용하고 있기 때문입니다. `@SpringBootTest`는 실제 운영 환경과 유사하게 모든 빈(Bean)을 스프링 컨테이너에 등록하는 **통합 테스트(Integration Test)**용 어노테이션이라 무겁고 느립니다.
- **목표**: 스프링 부트가 제공하는 슬라이스 테스트 어노테이션을 이해하고, 각 계층(Controller, Repository)에 맞는 테스트를 작성하여 테스트 속도를 높이고 테스트의 격리성과 집중도를 향상시킵니다.

---

## 결론 먼저
- ✅ **`@SpringBootTest` (통합 테스트)**:
    - **언제**: 여러 계층(Controller-Service-Repository)이 얽힌 실제 시나리오를 검증할 때.
    - **특징**: 모든 빈을 로드하므로 무겁고 느리지만, 실제 환경과 가장 유사하게 동작.
    - **주의**: 단위 테스트에 남용하지 말 것!

- ✅ **`@WebMvcTest` (MVC 슬라이스 테스트)**:
    - **언제**: **컨트롤러(Controller) 계층**의 동작(요청/응답, 데이터 변환 등)을 검증할 때.
    - **특징**: MVC 관련 빈(`Controller`, `Filter`, `Converter` 등)만 로드. `@Service`, `@Repository` 등은 로드하지 않음.
    - **핵심**: 의존 관계인 서비스는 **`@MockBean`**으로 가짜(Mock) 객체를 만들어 주입해야 함.

- ✅ **`@DataJpaTest` (JPA 슬라이스 테스트)**:
    - **언제**: **리포지토리(Repository) 계층**의 CRUD, 쿼리 메서드 동작을 검증할 때.
    - **특징**: JPA 관련 빈(`Repository`, `EntityManager` 등)만 로드. 기본적으로 인메모리(in-memory) DB(H2 등)를 사용.
    - **핵심**: 각 테스트 종료 시 **자동으로 롤백**되므로 테스트 간 데이터 격리가 보장됨.

---

## 본문

### 1) `@WebMvcTest`로 컨트롤러 날렵하게 테스트하기

`@WebMvcTest`는 웹 계층, 즉 컨트롤러의 단위 테스트에 최적화되어 있습니다.

**시나리오**: `GET /api/members/{id}` 요청 시 올바른 회원 정보를 JSON으로 반환하는지 테스트.

```java
// MemberController.java
@RestController
public class MemberController {
    private final MemberService memberService;

    public MemberController(MemberService memberService) { this.memberService = memberService; }

    @GetMapping("/api/members/{id}")
    public ResponseEntity<MemberResponse> findMember(@PathVariable Long id) {
        Member member = memberService.findById(id);
        return ResponseEntity.ok(MemberResponse.from(member));
    }
}
```

**테스트 코드 (`@WebMvcTest`):**
```java
@WebMvcTest(MemberController.class) // (1) MemberController만 테스트 대상으로 지정
class MemberControllerTest {

    @Autowired
    private MockMvc mockMvc; // (2) HTTP 요청을 흉내 내는 객체

    @Autowired
    private ObjectMapper objectMapper; // JSON 직렬화/역직렬화

    @MockBean // (3) MemberService는 가짜(Mock) 객체로 대체
    private MemberService memberService;

    @Test
    void findMemberById() throws Exception {
        // given: 준비
        Long memberId = 1L;
        MemberResponse response = new MemberResponse("test@email.com", "Alice");
        
        // (4) memberService.findById(1L)이 호출되면, 위에서 만든 response 객체를 반환하라고 설정
        given(memberService.findById(memberId)).willReturn(response.toEntity());

        // when: 실행
        ResultActions result = mockMvc.perform(
            get("/api/members/{id}", memberId)
                .contentType(MediaType.APPLICATION_JSON)
        );

        // then: 검증
        result.andExpect(status().isOk())
              .andExpect(jsonPath("$.email").value("test@email.com"))
              .andExpect(jsonPath("$.name").value("Alice"));
    }
}
```
**핵심 포인트:**
1.  **`@WebMvcTest(MemberController.class)`**: 여러 컨트롤러 중 `MemberController`만 테스트하겠다고 명시.
2.  **`MockMvc`**: 실제 서버를 띄우지 않고, 서블릿 컨테이너를 모킹(mocking)하여 HTTP 요청/응답을 테스트할 수 있게 해줍니다.
3.  **`@MockBean`**: `@WebMvcTest`는 `@Service`를 로드하지 않으므로, 컨트롤러가 의존하는 `MemberService`는 `null`이 됩니다. `@MockBean`을 사용하면 스프링이 `MemberService`의 가짜 객체를 만들어 컨테이너에 등록해주므로 의존성 주입 에러가 발생하지 않습니다.
4.  **`given(...).willReturn(...)`**: Mockito 라이브러리의 기능. 가짜 객체인 `memberService`가 특정 메서드 호출에 대해 어떤 결과를 반환할지 미리 정의합니다. 이로써 우리는 **서비스 계층의 동작과 무관하게 컨트롤러의 역할(요청을 받아 적절한 응답을 만드는지)에만 집중**할 수 있습니다.

### 2) `@DataJpaTest`로 리포지토리 정밀하게 테스트하기

`@DataJpaTest`는 JPA 리포지토리의 쿼리가 의도대로 동작하는지 검증하는 데 사용됩니다.

**시나리오**: `MemberRepository`에 직접 작성한 쿼리 메서드 `findByEmail()`이 잘 동작하는지 테스트.

```java
// MemberRepository.java
public interface MemberRepository extends JpaRepository<Member, Long> {
    Optional<Member> findByEmail(String email);
}
```

**테스트 코드 (`@DataJpaTest`):**
```java
@DataJpaTest // (1) JPA 관련 설정만 로드
class MemberRepositoryTest {

    @Autowired
    private MemberRepository memberRepository;

    @Autowired
    private TestEntityManager entityManager; // (2) 테스트용 EntityManager

    @Test
    void findByEmail() {
        // given: 준비
        Member newMember = new Member("test@email.com", "Alice");
        entityManager.persist(newMember); // (3) 테스트 데이터를 DB에 저장
        entityManager.flush();

        // when: 실행
        Optional<Member> foundMember = memberRepository.findByEmail("test@email.com");

        // then: 검증
        assertThat(foundMember).isPresent();
        assertThat(foundMember.get().getName()).isEqualTo("Alice");
    }

    @Test
    void save() {
        // given
        Member newMember = new Member("bob@email.com", "Bob");

        // when
        Member savedMember = memberRepository.save(newMember);

        // then
        assertThat(savedMember.getId()).isNotNull();
    }
}
```
**핵심 포인트:**
1.  **`@DataJpaTest`**: 이 어노테이션이 붙으면, 스프링 부트는 JPA 관련 설정들만 로드하고, 기본적으로 내장 H2 데이터베이스 같은 인메모리 DB를 사용하도록 설정합니다.
2.  **`TestEntityManager`**: 테스트 환경에서 사용할 수 있는 `EntityManager`입니다. `persist()`를 통해 테스트에 필요한 데이터를 안전하게 준비할 수 있습니다.
3.  **자동 롤백**: `@DataJpaTest`는 `@Transactional`을 포함하고 있어, 각 테스트 메서드가 끝날 때마다 모든 DB 변경사항이 **자동으로 롤백**됩니다. 따라서 `findByEmail` 테스트에서 저장한 데이터가 `save` 테스트에 영향을 주지 않아 테스트 독립성이 보장됩니다.

**실전 포인트:**
- 테스트는 피라미드 구조를 따라야 합니다. 가장 아래층에 **빠른 단위 테스트(POJO 테스트, 슬라이스 테스트)**를 많이 쌓고, 중간층에 **통합 테스트(`@SpringBootTest`)**, 최상층에 **E2E 테스트**를 최소한으로 두는 것이 이상적입니다.
- `@SpringBootTest`가 꼭 필요하다면, 전체 클래스에 붙이기보다 정말 통합 환경이 필요한 특정 테스트 메서드에만 `@DirtiesContext`와 함께 사용하여 영향을 최소화하는 전략도 고려해볼 수 있습니다.
