# Module 3.5 — Exception Handling & @ControllerAdvice

## Overview
`@ControllerAdvice` is Spring's global exception handler. Instead of try-catching in every controller or returning raw error objects, you define one class that catches specific exceptions and returns structured, consistent error responses. This module covers the complete pattern used in production banking APIs.

**Estimated time:** 3–4 hours

## Prerequisites
- Module 1.4 — Exception Handling Patterns ✅
- Module 3.3 — REST Controllers ✅
- Module 3.4 — Validation ✅

## Learning Objectives
- Implement a global `@ControllerAdvice` exception handler
- Define a standard API error response format
- Map domain exceptions to HTTP status codes
- Handle validation, security, and unexpected errors uniformly

## Core Concepts

### Concept 1 — @ControllerAdvice

```java
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.http.ResponseEntity;

@RestControllerAdvice // = @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {

    // Standard error response
    public record ApiError(
        String errorCode,
        String message,
        int status,
        String timestamp,
        String path
    ) {}

    // Handle domain-specific not found
    @ExceptionHandler(AccountNotFoundException.class)
    public ResponseEntity<ApiError> handleAccountNotFound(
            AccountNotFoundException ex,
            HttpServletRequest request) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ApiError(
                ex.getErrorCode(),
                ex.getMessage(),
                404,
                LocalDateTime.now().toString(),
                request.getRequestURI()
            ));
    }

    // Handle insufficient funds → 422 Unprocessable Entity
    @ExceptionHandler(InsufficientFundsException.class)
    public ResponseEntity<ApiError> handleInsufficientFunds(InsufficientFundsException ex) {
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY)
            .body(new ApiError(ex.getErrorCode(), ex.getMessage(), 422,
                LocalDateTime.now().toString(), null));
    }

    // Handle all validation errors
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ValidationErrorResponse> handleValidation(
            MethodArgumentNotValidException ex) {
        List<FieldViolation> violations = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> new FieldViolation(e.getField(), e.getDefaultMessage()))
            .collect(Collectors.toList());
        return ResponseEntity.badRequest()
            .body(new ValidationErrorResponse("VALIDATION_FAILED", violations));
    }

    // Handle Spring security exceptions → 401/403
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiError> handleAccessDenied(AccessDeniedException ex) {
        return ResponseEntity.status(403)
            .body(new ApiError("ACCESS_DENIED", "You don't have permission", 403,
                LocalDateTime.now().toString(), null));
    }

    // Catch-all — never expose stack traces!
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleAll(Exception ex, HttpServletRequest req) {
        log.error("Unhandled exception at {}", req.getRequestURI(), ex);
        return ResponseEntity.internalServerError()
            .body(new ApiError("INTERNAL_ERROR", "An unexpected error occurred", 500,
                LocalDateTime.now().toString(), req.getRequestURI()));
    }
}
```

### Concept 2 — HTTP Status Code Mapping

```java
// Domain exception → HTTP status mapping (standardise across your team)
// AccountNotFoundException        → 404 Not Found
// InsufficientFundsException      → 422 Unprocessable Entity
// DuplicateTransactionException   → 409 Conflict
// TransactionLimitExceededException → 422 Unprocessable Entity
// ValidationException             → 400 Bad Request
// AuthenticationException         → 401 Unauthorized
// AccessDeniedException           → 403 Forbidden
// ServiceUnavailableException     → 503 Service Unavailable
// Unexpected (Exception.class)    → 500 Internal Server Error
```

## Banking Domain Connection

In production banking APIs, a consistent error format is required by API consumers (mobile apps, partner banks, internal services). Inconsistent error responses break clients:

```json
// Standard error response all clients expect:
{
  "errorCode": "INSUFFICIENT_FUNDS",
  "message": "Insufficient funds: available 500.00, requested 1000.00",
  "status": 422,
  "timestamp": "2024-01-15T10:30:00",
  "path": "/api/v1/transfers"
}
```

## Hands-On Exercises

### Exercise 1 — Complete ControllerAdvice (Medium)
Build a GlobalExceptionHandler that handles at minimum 6 different exception types with correct HTTP status codes and structured responses.

### Exercise 2 — Error Format Standardisation (Medium)
Create an `ApiError` record and ensure every error response (validation, domain, unexpected) uses the same format with `errorCode`, `message`, `status`, `timestamp`, `path`.

### Exercise 3 — Request ID Correlation (Hard)
Add `X-Request-Id` header to every error response. Extract request ID from the incoming header (or generate one if absent). Log it with every error.

## Common Mistakes to Avoid
1. **Catching Exception.class only** — too broad. Handle specific exceptions first.
2. **Returning the stack trace** — massive security risk. Log it server-side only.
3. **Mixing exception handling in controllers** — centralise in @ControllerAdvice.
4. **Returning wrong HTTP status** — 500 for validation errors confuses clients.
5. **Not logging errors** — at minimum, log unexpected exceptions with request context.

## Interview Questions

**Q1:** What is @ControllerAdvice?
- A specialisation of @Component that catches exceptions across ALL @RequestMapping methods
- Use @ExceptionHandler methods within it to map exception types to responses

**Q2:** What is the order of @ExceptionHandler precedence?
- Most specific exception type first. If AccountNotFoundException and BankingException both have handlers, and AccountNotFoundException extends BankingException, AccountNotFoundException handler is used when an AccountNotFoundException is thrown.

**Q3:** How do you return 404 vs 422 — what's the semantic difference?
- 404: resource does not exist (account not found)
- 422: request is structurally valid but semantically wrong (sufficient funds not available)

**Q4:** How do you prevent stack trace leakage in error responses?
- Never include `ex.getStackTrace()` or `ex.toString()` in API responses
- Log internally with full stack trace; return only a human-readable message to clients

## Checklist — Before Moving On
- [ ] I have a working GlobalExceptionHandler with at least 5 exception types
- [ ] Every error response is in the same format
- [ ] I understand which HTTP status codes to use for which exceptions
- [ ] Stack traces are logged, never returned to clients
