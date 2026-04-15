# Module 3.4 — Request Validation & DTOs

## Overview
Never trust incoming data. This module covers Spring's built-in validation using Bean Validation (Jakarta Validation API), `@Valid` in controllers, custom validators, and the complete DTO pattern with validation at the boundary. Clean input validation prevents security issues, data corruption, and cryptic downstream errors.

**Why it matters:** APIs that don't validate inputs are security vulnerabilities. Your test automation background makes you naturally think about invalid inputs — now you'll handle them at the server side.

**Estimated time:** 4–5 hours

---

## Prerequisites
- Module 3.3 — Spring MVC & REST Controllers ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Apply Bean Validation annotations to DTOs
- Use `@Valid` in controllers to trigger validation
- Return structured validation error responses
- Write custom constraint annotations with validators
- Validate nested objects and collections

---

## Core Concepts

### Concept 1 — Bean Validation Annotations

```xml
<!-- pom.xml — included in spring-boot-starter-web -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

```java
import jakarta.validation.constraints.*;
import java.math.BigDecimal;

public class TransferRequest {

    @NotBlank(message = "From account ID is required")
    @Pattern(regexp = "^ACC[0-9]{8}$", message = "Invalid account ID format")
    private String fromAccountId;

    @NotBlank(message = "To account ID is required")
    private String toAccountId;

    @NotNull(message = "Amount is required")
    @DecimalMin(value = "0.01", message = "Amount must be at least 0.01")
    @DecimalMax(value = "1000000.00", message = "Amount must not exceed 1,000,000")
    @Digits(integer = 10, fraction = 2, message = "Invalid amount format")
    private BigDecimal amount;

    @NotBlank(message = "Currency is required")
    @Size(min = 3, max = 3, message = "Currency must be 3-letter ISO code")
    private String currency;

    @Future(message = "Value date must be in the future")
    private LocalDate valueDate;

    @Size(max = 255, message = "Reference must not exceed 255 characters")
    private String reference;

    // Getters and setters (or use Lombok @Data / @Builder)
}
```

**Common validation annotations:**

| Annotation | Usage |
|-----------|-------|
| `@NotNull` | Field must not be null |
| `@NotBlank` | String must not be null or blank |
| `@NotEmpty` | Collection/string must not be empty |
| `@Min(n)` | Integer >= n |
| `@Max(n)` | Integer <= n |
| `@DecimalMin` / `@DecimalMax` | For BigDecimal |
| `@Size(min, max)` | String/collection size |
| `@Pattern(regexp)` | Regex match |
| `@Email` | Valid email format |
| `@Future` / `@Past` | Date must be future/past |
| `@Positive` / `@PositiveOrZero` | Number > 0 / >= 0 |
| `@Valid` | Cascades validation to nested objects |

---

### Concept 2 — @Valid in Controller

```java
@RestController
@RequestMapping("/api/v1/transfers")
public class TransferController {

    @PostMapping
    public ResponseEntity<TransferResponse> transfer(
            @Valid @RequestBody TransferRequest request) {  // @Valid triggers validation
        // If validation fails, MethodArgumentNotValidException is thrown automatically
        // (before this method body even executes!)
        TransferResponse result = transferService.execute(request);
        return ResponseEntity.status(201).body(result);
    }

    // Validate path variable with @Validated at class level
    @GetMapping("/{id}")
    public ResponseEntity<TransferResponse> getById(
            @PathVariable @Pattern(regexp = "^TXN[0-9]+$") String id) {
        return ResponseEntity.ok(transferService.findById(id));
    }
}
```

---

### Concept 3 — Handling Validation Errors Globally

```java
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.validation.FieldError;

// In your @ControllerAdvice (covered more in Module 3.5)
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ValidationErrorResponse> handleValidationErrors(
        MethodArgumentNotValidException ex) {

    List<FieldViolation> violations = ex.getBindingResult()
        .getFieldErrors()
        .stream()
        .map(error -> new FieldViolation(
            error.getField(),
            error.getRejectedValue(),
            error.getDefaultMessage()
        ))
        .collect(Collectors.toList());

    ValidationErrorResponse response = new ValidationErrorResponse(
        "VALIDATION_FAILED",
        "Request validation failed",
        violations
    );

    return ResponseEntity.badRequest().body(response); // 400
}

// Response DTOs
public record FieldViolation(String field, Object rejectedValue, String message) {}

public record ValidationErrorResponse(
    String errorCode,
    String message,
    List<FieldViolation> violations
) {}
```

**Client receives:**
```json
{
  "errorCode": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "violations": [
    {
      "field": "fromAccountId",
      "rejectedValue": "BADID",
      "message": "Invalid account ID format"
    },
    {
      "field": "amount",
      "rejectedValue": -100,
      "message": "Amount must be at least 0.01"
    }
  ]
}
```

---

### Concept 4 — Custom Constraint Validator

```java
import jakarta.validation.*;
import java.lang.annotation.*;
import java.util.List;

// 1. Define the annotation
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = SupportedCurrencyValidator.class)
@Documented
public @interface SupportedCurrency {
    String message() default "Currency is not supported";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

// 2. Implement the validator
public class SupportedCurrencyValidator implements ConstraintValidator<SupportedCurrency, String> {

    private static final List<String> SUPPORTED = List.of("USD", "EUR", "GBP", "KWD", "AED", "SAR");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) return true; // null handled by @NotNull
        return SUPPORTED.contains(value.toUpperCase());
    }
}

// 3. Use it
public class TransferRequest {
    @SupportedCurrency
    private String currency;
}
```

---

### Concept 5 — Cross-Field Validation

```java
import jakarta.validation.Constraint;
import jakarta.validation.ConstraintValidator;
import java.lang.annotation.*;

// Custom annotation for cross-field validation (from != to)
@Target(ElementType.TYPE) // applies to the CLASS, not a field
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = DifferentAccountsValidator.class)
public @interface DifferentAccounts {
    String message() default "Source and destination accounts must be different";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class DifferentAccountsValidator
    implements ConstraintValidator<DifferentAccounts, TransferRequest> {

    @Override
    public boolean isValid(TransferRequest req, ConstraintValidatorContext ctx) {
        if (req.getFromAccountId() == null || req.getToAccountId() == null) return true;
        return !req.getFromAccountId().equals(req.getToAccountId());
    }
}

// Apply to the class
@DifferentAccounts
public class TransferRequest { /* ... */ }
```

---

### Concept 6 — Validation Groups

```java
// Different validation rules for create vs update
public interface OnCreate {}
public interface OnUpdate {}

public class AccountRequest {
    @NotBlank(groups = OnCreate.class)  // only required on create
    private String type;

    @NotBlank(groups = {OnCreate.class, OnUpdate.class}) // required on both
    private String currency;

    @Null(groups = OnCreate.class)   // must be null on create
    @NotNull(groups = OnUpdate.class) // must be present on update
    private String id;
}

// Controller uses @Validated (not @Valid) to target a group
@PostMapping
public ResponseEntity<?> create(@Validated(OnCreate.class) @RequestBody AccountRequest req) {}

@PutMapping("/{id}")
public ResponseEntity<?> update(@Validated(OnUpdate.class) @RequestBody AccountRequest req) {}
```

---

## Banking Domain Connection

In a core banking API, request validation is the first line of defence:
- Invalid account IDs blocked before any DB query
- Amounts validated for precision (banking uses BigDecimal, never double)
- Currency codes validated against supported list
- Transfer limits checked at validation layer before business logic

This reduces DB load and prevents corrupted data from entering the system.

---

## Hands-On Exercises

### Exercise 1 — Account Opening Request (Easy)
**Problem:** Write `AccountOpenRequest` DTO with validation:
- `holderId`: not blank, pattern `CUS[0-9]{6}`
- `accountType`: not blank, one of [SAVINGS, CURRENT, FIXED_DEPOSIT]
- `currency`: supported currency using custom @SupportedCurrency
- `initialDeposit`: >= 0, <= 50000

### Exercise 2 — Loan Application Request (Medium)
**Problem:** Write `LoanApplicationRequest` with:
- Cross-field: `loanAmount` cannot exceed `monthlyIncome * 60`
- `employmentType` determines which other fields are required (use groups)

### Exercise 3 — Complete Validation Error Handler (Medium)
**Problem:** Write a `@ControllerAdvice` that handles both `MethodArgumentNotValidException` and `ConstraintViolationException` (from `@Validated` on path variables), returning consistent error response format.

### Exercise 4 — Validating Nested Objects (Hard)
**Problem:** Write `BulkTransferRequest` that contains `List<TransferRequest> transfers`. Validate the entire list — each item must be valid, list size 1–100, no duplicate idempotency keys across items.

---

## Common Mistakes to Avoid
1. **Using `double` for monetary amounts** — always use `BigDecimal` for money. Floating-point arithmetic causes rounding errors (0.1 + 0.2 = 0.30000000000000004).
2. **Not handling `ConstraintViolationException`** vs `MethodArgumentNotValidException` — the first is for `@PathVariable`/`@RequestParam` (with `@Validated`), the second for `@RequestBody` (with `@Valid`).
3. **Putting business logic in validators** — validators should only check format/structure. Business rules (e.g., "does this account exist?") belong in the service layer.
4. **Forgetting `@Validated` on controller class** for method parameter validation.
5. **Returning stack traces in validation error response** — never expose internal exceptions to clients. Return only meaningful error messages.

---

## Interview Questions

**Q1:** What is the difference between @Valid and @Validated?
- `@Valid` (from Jakarta Validation): only triggers validation, no group support
- `@Validated` (from Spring): extends @Valid with validation group support; also enables method-level validation on @PathVariable and @RequestParam

**Q2:** How does Spring invoke validation?
- `@Valid` on `@RequestBody` triggers `MethodArgumentNotValidException` if any constraint fails
- Spring's `HandlerMethodArgumentResolver` triggers validation before the controller method runs

**Q3:** How do you write a custom constraint?
- Create an annotation with `@Constraint(validatedBy = MyValidator.class)`
- Implement `ConstraintValidator<MyAnnotation, TypeBeingValidated>`
- Override `isValid()` returning true/false

**Q4:** Why should you use BigDecimal for monetary values?
- `double` is a floating-point binary representation — cannot represent 0.1 exactly
- Banking requires exact decimal arithmetic
- `BigDecimal("0.10")` is exact; `new BigDecimal(0.10)` is NOT (avoid double constructor)

**Q5:** How do you validate cross-field constraints?
- Apply custom constraint annotation at class level (@Target(ElementType.TYPE))
- Validator receives the whole object, can compare multiple fields

---

## Checklist — Before Moving On
- [ ] I use BigDecimal for money, never double
- [ ] I can write a custom constraint annotation from scratch
- [ ] I handle both MethodArgumentNotValidException and ConstraintViolationException
- [ ] I understand the difference between @Valid and @Validated
- [ ] I've completed all exercises and pushed to GitHub
