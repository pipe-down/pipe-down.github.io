---
title: 필터 vs 인터셉터 vs AOP, 언제 써야 할까?
date: 2025-12-18 10:00:00 +0900
categories: [Spring Boot, Web]
tags: [spring, filter, interceptor, aop]
---

## 한 줄 요약
> **필터(Filter)**는 스프링 외부(서블릿)에서 요청/응답을 조작할 때, **인터셉터(Interceptor)**는 스프링 MVC 내부에서 컨트롤러 전후의 인증/인가 처리에, **AOP**는 비즈니스 로직 전반에 걸친 로깅/트랜잭션 등 **부가 기능**을 모듈화할 때 사용합니다.

---

## 배경
- **문제**: 로깅, 인증, 권한 체크, 요청 데이터 검증... 이런 부가적인 공통 기능들을 어디에 구현해야 할지 늘 헷갈립니다.
- **고민**: 어떤 건 필터로 만들고, 어떤 건 인터셉터로, 또 어떤 건 AOP로 구현되어 있는데 명확한 기준을 모르겠습니다. 잘못 선택하면 중복 코드가 생기거나, 필요 없는 처리가 계속 실행될 것 같습니다.
- **목표**: 스프링 웹 애플리케이션의 요청 처리 흐름 속에서 필터, 인터셉터, AOP가 각각 어느 지점에서 동작하는지 이해하고, 각 기술의 책임과 역할을 구분하여 적재적소에 사용하는 기준을 세웁니다.

---

## 결론 먼저

| 구분 | **서블릿 필터 (Filter)** | **스프링 인터셉터 (Interceptor)** | **스프링 AOP** |
| --- | --- | --- | --- |
| **소속** | 서블릿 컨테이너 (톰캣 등) | 스프링 MVC | 스프링 컨테이너 |
| **실행 시점** | DispatcherServlet **앞/뒤** | 컨트롤러(핸들러) **앞/뒤** | 서비스/컴포넌트 메서드 **앞/뒤** |
| **접근 가능 정보** | `HttpServletRequest`, `Response` (순수 웹 요청) | `HttpServletRequest`, `Model`, `ModelAndView` 등 | 파라미터, 어노테이션 등 메서드 정보 |
| **핵심 용도** | 인코딩 변환, CORS, XSS 방어 등 **웹 요청 전처리** | 사용자 **인증/인가**, 세션 체크, 특정 경로 권한 검사 | **로깅**, **트랜잭션**, 성능 측정, 예외 변환 등 |
| **한마디로** | "스프링에 요청이 닿기 전" | "컨트롤러를 실행하기 전후" | "비즈니스 로직 실행 전후" |

---

## 본문

### 1) 요청 처리 흐름으로 이해하기

스프링 부트 애플리케이션에 HTTP 요청이 들어오면 다음과 같은 흐름으로 처리됩니다.

`HTTP Request` → `WAS(톰캣)` → **[필터]** → `DispatcherServlet` → **[인터셉터]** → `Controller` → `Service` → **[AOP]** → `Repository`

- **필터 (Filter)**: 가장 바깥 단에 위치합니다. 스프링과 무관하게 서블릿 컨테이너가 관리하므로, 스프링의 예외 처리 등 컨텍스트를 활용할 수 없습니다. 요청의 헤더를 바꾸거나, 응답을 압축하는 등 저수준의 처리에 적합합니다.
- **인터셉터 (Interceptor)**: `DispatcherServlet`과 컨트롤러 사이에 위치합니다. 스프링 MVC의 일부이므로, 컨트롤러로 넘어가는 `Model`이나, 컨트롤러가 반환하는 `ModelAndView` 등을 조작할 수 있습니다. 특정 URL 패턴에만 적용하는 등 세밀한 제어가 가능해 인증/인가 처리에 가장 많이 사용됩니다.
- **AOP (Aspect Oriented Programming)**: 컨트롤러가 호출하는 서비스 계층 등 비즈니스 로직을 담은 스프링 빈(Bean)의 메서드 실행 전후에 개입합니다. 메서드 실행 시간 측정, 트랜잭션 관리처럼 비즈니스 로직과 직접 관련 없는 '횡단 관심사(Cross-cutting concerns)'를 분리하여 모듈화하는 데 최적화되어 있습니다.

### 2) 언제 무엇을 써야 할까? (Use Cases)

#### Case 1: 모든 요청에 대한 로깅 및 요청/응답 데이터 조작
- **정답**: **필터 (Filter)**
- **이유**: 스프링과 무관하게 들어오고 나가는 모든 요청/응답을 확인해야 합니다. 특히 `HttpServletRequest`를 래핑(wrapping)하여 요청 본문(body)을 여러 번 읽을 수 있도록 하거나, 응답 데이터를 암호화하는 등의 처리는 필터에서만 가능합니다.
- **예시**: `Request-ID`를 생성하여 로그 추적(MDC)에 심기, CORS 헤더 설정, 모든 요청에 대한 보안 헤더 추가.

#### Case 2: 특정 API는 관리자만 접근 가능하도록 제한
- **정답**: **인터셉터 (Interceptor)**
- **이유**: `/admin/**`과 같은 특정 URL 패턴에만 적용하고 싶고, 세션이나 `SecurityContext`에서 사용자 정보를 꺼내 권한을 확인해야 합니다. 이는 스프링 컨텍스트에 접근이 용이한 인터셉터의 역할입니다. 컨트롤러 실행 전에 권한이 없으면 요청을 차단하는 `preHandle` 메서드가 이 역할에 안성맞춤입니다.
- **예시**: JWT 토큰 검증, 로그인하지 않은 사용자를 로그인 페이지로 리다이렉트.

#### Case 3: 모든 Service 계층 메서드의 실행 시간을 측정
- **정답**: **AOP**
- **이유**: '메서드 실행 시간 측정'이라는 부가 기능은 비즈니스 로직과 완전히 분리되어야 합니다. `@Pointcut`으로 `com.myapp.service..*.*(..)`와 같이 서비스 패키지의 모든 메서드를 지정하고, `@Around` 어드바이스를 이용해 메서드 실행 전후의 시간을 측정하면 됩니다. 이는 웹과 관련 없는 기능이므로 필터나 인터셉터는 적합하지 않습니다.
- **예시**: `@Transactional` 어노테이션을 이용한 선언적 트랜잭션 관리, 메서드 진입/종료 시 파라미터와 반환 값 로깅.

### 3) 구현 예시 코드 조각

**Filter 구현:**
```java
@Component
public class LoggingFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        // 컨트롤러 실행 전
        long startTime = System.currentTimeMillis();
        chain.doFilter(request, response);
        // 컨트롤러 실행 후
        long endTime = System.currentTimeMillis();
        // ... 시간 로깅
    }
}
```

**Interceptor 구현:**
```java
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
            throws Exception {
        // 컨트롤러 실행 전
        String token = request.getHeader("Authorization");
        if (isValid(token)) {
            return true; // 통과
        }
        response.sendError(401);
        return false; // 차단
    }
}

// WebMvcConfigurer에 등록 필요
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Autowired
    private AuthInterceptor authInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**"); // 특정 경로에만 적용
    }
}
```

**AOP 구현:**
```java
@Aspect
@Component
public class LoggingAspect {
    @Around("execution(* com.myapp.service..*(..))") // 서비스 패키지의 모든 메서드
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object proceed = joinPoint.proceed(); // 실제 메서드 실행
        long executionTime = System.currentTimeMillis() - start;
        // ... 시간 로깅
        return proceed;
    }
}
```
