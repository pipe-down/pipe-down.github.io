---
title: 예외 처리(@ControllerAdvice) 운영형 템플릿
date: 2025-12-21 10:00:00 +0900
categories: [Spring Boot, Web]
tags: [spring, exception, controlleradvice, restapi]
---

## 한 줄 요약
> `@RestControllerAdvice`를 사용하면 여러 컨트롤러에 흩어져 있는 예외 처리 로직을 **한 곳으로 모아** 체계적으로 관리할 수 있으며, 클라이언트에게 일관된 형식의 에러 응답을 내려줄 수 있습니다.

---

## 배경
- **문제**: 컨트롤러 메서드마다 `try-catch` 블록이 반복됩니다. 어떤 에러는 `500 Internal Server Error`를, 어떤 에러는 알아보기 힘든 HTML 에러 페이지를 반환하는 등 API 에러 응답 형식이 제각각입니다.
- **상황**: 클라이언트(웹, 앱) 개발자는 에러가 발생할 때마다 다른 형식의 응답을 파싱해야 해서 불편을 겪고, 서버 개발자는 새로운 비즈니스 예외가 추가될 때마다 모든 컨트롤러를 수정해야 할까 봐 걱정입니다.
- **목표**: `@RestControllerAdvice`를 활용하여 **전역 예외 처리(Global Exception Handling)**를 구현하고, 커스텀 예외를 정의하여 비즈니스 상황에 맞는 명확한 에러 코드를 포함한 표준 응답 템플릿을 만듭니다.

---

## 결론 먼저
- ✅ **`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`**: RESTful API 환경에서 예외 발생 시, 객체를 JSON 형태의 HTTP 응답 본문으로 변환하여 반환하는 전역 예외 처리기입니다.
- ✅ **`@ExceptionHandler(Exception.class)`**: 특정 예외 타입을 지정하여, 해당 예외가 발생했을 때 호출될 메서드를 정의합니다.
- ✅ **에러 응답 포맷 표준화**: 모든 에러 응답을 `{ "errorCode": "...", "message": "..." }`와 같은 일관된 구조로 반환하도록 `ErrorResponse` DTO를 정의합니다.
- ✅ **비즈니스 예외 처리**: `ErrorCode` 열거형(enum)과 `BusinessException` 커스텀 예외 클래스를 만들어, "회원을 찾을 수 없음(MEMBER_NOT_FOUND)", "재고 부족(INVENTORY_NOT_ENOUGH)" 등 구체적인 비즈니스 상황을 코드로 관리합니다.

---

## 본문

### 1) 로드맵: 운영형 예외 처리 시스템 구축하기
1.  **`ErrorCode` Enum 정의**: 애플리케이션의 모든 예외 상황을 HTTP 상태 코드, 에러 코드, 메시지를 포함하는 열거형으로 관리합니다.
2.  **`BusinessException` 클래스 정의**: `ErrorCode`를 상태로 가지는 커스텀 최상위 비즈니스 예외 클래스를 만듭니다.
3.  **`ErrorResponse` DTO 정의**: 클라이언트에게 반환할 표준 에러 응답 포맷을 정의합니다.
4.  **`GlobalExceptionHandler` 구현 (`@RestControllerAdvice`)**: 각종 예외를 처리하여 `ErrorResponse`로 변환해주는 핸들러를 작성합니다.

### 2) 1단계: ErrorCode Enum 정의하기

애플리케이션에서 발생할 수 있는 모든 예외 케이스를 한 곳에서 관리하면 유지보수가 매우 편리해집니다.

```java
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // Common
    INVALID_INPUT_VALUE(HttpStatus.BAD_REQUEST, "C001", "Invalid Input Value"),
    METHOD_NOT_ALLOWED(HttpStatus.METHOD_NOT_ALLOWED, "C002", "Method Not Allowed"),
    INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "C003", "Internal Server Error"),

    // Member
    MEMBER_NOT_FOUND(HttpStatus.NOT_FOUND, "M001", "Member not found"),
    EMAIL_DUPLICATION(HttpStatus.CONFLICT, "M002", "Email is already in use"),

    // Item
    ITEM_NOT_FOUND(HttpStatus.NOT_FOUND, "I001", "Item not found"),
    INVENTORY_NOT_ENOUGH(HttpStatus.BAD_REQUEST, "I002", "Inventory is not enough");

    private final HttpStatus status;
    private final String code; // 애플리케이션 고유 에러 코드
    private final String message;
}
```

### 3) 2단계 & 3단계: BusinessException과 ErrorResponse 정의

```java
// BusinessException.java
import lombok.Getter;

@Getter
public class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}

// ErrorResponse.java
import lombok.Getter;

@Getter
public class ErrorResponse {
    private final String errorCode;
    private final String message;

    private ErrorResponse(ErrorCode errorCode) {
        this.errorCode = errorCode.getCode();
        this.message = errorCode.getMessage();
    }

    public static ErrorResponse of(ErrorCode errorCode) {
        return new ErrorResponse(errorCode);
    }
}
```

### 4) 4단계: GlobalExceptionHandler 구현하기

이제 모든 예외를 붙잡아 표준 응답으로 변환하는 핸들러를 만듭니다.

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.ResponseEntity;
import org.springframework.web.HttpRequestMethodNotSupportedException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * @Valid, @RequestBody 에서 유효성 검사 실패 시 발생하는 예외
     */
    @ExceptionHandler(MethodArgumentNotValidException.class)
    protected ResponseEntity<ErrorResponse> handleMethodArgumentNotValidException(MethodArgumentNotValidException e) {
        log.error("handleMethodArgumentNotValidException", e);
        final ErrorResponse response = ErrorResponse.of(ErrorCode.INVALID_INPUT_VALUE); // 필드별 에러를 담고 싶다면 e.getBindingResult() 활용
        return new ResponseEntity<>(response, HttpStatus.BAD_REQUEST);
    }

    /**
     * 지원하지 않는 HTTP method 호출 시 발생하는 예외
     */
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    protected ResponseEntity<ErrorResponse> handleHttpRequestMethodNotSupportedException(HttpRequestMethodNotSupportedException e) {
        log.error("handleHttpRequestMethodNotSupportedException", e);
        final ErrorResponse response = ErrorResponse.of(ErrorCode.METHOD_NOT_ALLOWED);
        return new ResponseEntity<>(response, HttpStatus.METHOD_NOT_ALLOWED);
    }

    /**
     * 직접 정의한 비즈니스 로직 상의 예외
     */
    @ExceptionHandler(BusinessException.class)
    protected ResponseEntity<ErrorResponse> handleBusinessException(final BusinessException e) {
        log.error("handleBusinessException", e);
        final ErrorCode errorCode = e.getErrorCode();
        final ErrorResponse response = ErrorResponse.of(errorCode);
        return new ResponseEntity<>(response, errorCode.getStatus());
    }

    /**
     * 위에 지정되지 않은 모든 예외 처리
     */
    @ExceptionHandler(Exception.class)
    protected ResponseEntity<ErrorResponse> handleException(Exception e) {
        log.error("handleException", e);
        final ErrorResponse response = ErrorResponse.of(ErrorCode.INTERNAL_SERVER_ERROR);
        return new ResponseEntity<>(response, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

### 5) 사용법

이제 서비스 계층에서 특정 비즈니스 상황에 맞는 예외를 던지기만 하면 됩니다.

```java
@Service
@Transactional(readOnly = true)
public class MemberService {
    private final MemberRepository memberRepository;
    
    // ... 생성자 ...
    
    public Member findById(Long id) {
        return memberRepository.findById(id)
                .orElseThrow(() -> new BusinessException(ErrorCode.MEMBER_NOT_FOUND));
    }
}
```
`findById` 호출 시 회원이 없으면 `BusinessException`이 던져지고, 이는 `GlobalExceptionHandler`의 `handleBusinessException` 메서드에 의해 처리됩니다. 클라이언트는 다음과 같은 일관된 에러 응답을 받게 됩니다.

**HTTP Status Code**: `404 Not Found`
**Response Body**:
```json
{
  "errorCode": "M001",
  "message": "Member not found"
}
```

**실전 포인트:**
- `@ExceptionHandler` 메서드는 위에서부터 구체적인 예외, 아래로 갈수록 일반적인 예외 순서로 배치하는 것이 좋습니다.
- 에러 로깅은 매우 중요합니다. `log.error()`를 사용해 예외 스택 트레이스를 기록해두면, 장애 발생 시 원인 추적에 큰 도움이 됩니다. 특히, 예측하지 못한 예외를 처리하는 마지막 `handleException`에서는 반드시 로그를 남겨야 합니다.
