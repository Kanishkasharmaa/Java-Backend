# Module 3.3 — Spring MVC & REST Controllers

## Overview
Spring MVC is the web layer of Spring Boot. `@RestController` handles HTTP requests and maps them to Java methods. This module covers request mapping, path variables, request params, request body, HTTP status codes, response entities, and how to build clean RESTful endpoints for a banking API.

**Why it matters:** Every backend role involves writing REST endpoints. This is the first thing you'll demo in a technical interview's live coding round.

**Estimated time:** 5–6 hours

---

## Prerequisites
- Module 3.2 — Spring Boot Setup ✅
- REST HTTP concepts — status codes, methods ✅ (from your REST Assured work)

---

## Learning Objectives
By the end of this module, you will be able to:
- Write `@RestController` with all HTTP methods
- Use `@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader`
- Return proper HTTP status codes with `ResponseEntity<T>`
- Build a complete CRUD REST API for an Account resource
- Handle content negotiation and response formatting

---

## Core Concepts

### Concept 1 — Basic REST Controller Structure

```java
package com.kanishka.banking.controller;

import com.kanishka.banking.dto.*;
import com.kanishka.banking.service.AccountService;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/accounts")  // base path for all methods in this controller
public class AccountController {

    private final AccountService accountService;

    // Constructor injection ← always use this
    public AccountController(AccountService accountService) {
        this.accountService = accountService;
    }

    // GET /api/v1/accounts — list all accounts
    @GetMapping
    public ResponseEntity<List<AccountResponse>> getAllAccounts(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(required = false) String type) {  // optional filter
        List<AccountResponse> accounts = accountService.findAll(page, size, type);
        return ResponseEntity.ok(accounts); // HTTP 200
    }

    // GET /api/v1/accounts/{id} — get single account
    @GetMapping("/{id}")
    public ResponseEntity<AccountResponse> getAccount(@PathVariable String id) {
        AccountResponse account = accountService.findById(id);
        return ResponseEntity.ok(account); // 200 if found; service throws 404 if not
    }

    // POST /api/v1/accounts — create account
    @PostMapping
    public ResponseEntity<AccountResponse> createAccount(@RequestBody AccountCreateRequest request) {
        AccountResponse created = accountService.create(request);
        // Return 201 Created with Location header pointing to new resource
        return ResponseEntity
            .status(HttpStatus.CREATED)      // 201
            .header("Location", "/api/v1/accounts/" + created.getId())
            .body(created);
    }

    // PUT /api/v1/accounts/{id} — full update
    @PutMapping("/{id}")
    public ResponseEntity<AccountResponse> updateAccount(
            @PathVariable String id,
            @RequestBody AccountUpdateRequest request) {
        AccountResponse updated = accountService.update(id, request);
        return ResponseEntity.ok(updated);
    }

    // PATCH /api/v1/accounts/{id}/status — partial update
    @PatchMapping("/{id}/status")
    public ResponseEntity<AccountResponse> updateStatus(
            @PathVariable String id,
            @RequestParam String status) {
        AccountResponse updated = accountService.updateStatus(id, status);
        return ResponseEntity.ok(updated);
    }

    // DELETE /api/v1/accounts/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteAccount(@PathVariable String id) {
        accountService.delete(id);
        return ResponseEntity.noContent().build(); // 204 No Content
    }
}
```

---

### Concept 2 — Request Mapping Annotations

```java
// Mapping specific HTTP methods
@GetMapping("/accounts")         // GET
@PostMapping("/accounts")        // POST
@PutMapping("/accounts/{id}")    // PUT
@PatchMapping("/accounts/{id}")  // PATCH
@DeleteMapping("/accounts/{id}") // DELETE

// The verbose equivalent (use the shortcuts above)
@RequestMapping(value = "/accounts", method = RequestMethod.GET)

// Produces/consumes — content negotiation
@PostMapping(value = "/accounts",
             consumes = "application/json",
             produces = "application/json")
```

---

### Concept 3 — Reading Request Data

```java
@RestController
@RequestMapping("/api/v1/transactions")
public class TransactionController {

    // @PathVariable — required by default
    @GetMapping("/{txnId}")
    public TransactionResponse getById(@PathVariable("txnId") String transactionId) { /* ... */ }

    // @RequestParam — query string parameters
    @GetMapping
    public List<TransactionResponse> search(
            @RequestParam String accountId,                          // required
            @RequestParam(required = false) String type,             // optional
            @RequestParam(defaultValue = "0") int page,             // with default
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(name = "from") String fromDate,           // map to custom field name
            @RequestParam(name = "to") String toDate) { /* ... */ }

    // @RequestBody — deserialise JSON body to Java object
    @PostMapping
    public TransactionResponse create(@RequestBody TransactionCreateRequest request) { /* ... */ }

    // @RequestHeader — extract HTTP headers
    @PostMapping("/verify")
    public VerificationResponse verify(
            @RequestBody VerificationRequest req,
            @RequestHeader("X-Correlation-Id") String correlationId,
            @RequestHeader(value = "X-Idempotency-Key", required = false) String idempotencyKey) {
        /* ... */
    }

    // Multiple path variables
    @GetMapping("/accounts/{accountId}/transactions/{txnId}")
    public TransactionResponse getForAccount(
            @PathVariable String accountId,
            @PathVariable String txnId) { /* ... */ }
}
```

---

### Concept 4 — ResponseEntity

```java
// ResponseEntity<T> gives you full control over HTTP response
import org.springframework.http.ResponseEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;

@GetMapping("/{id}")
public ResponseEntity<AccountResponse> getAccount(@PathVariable String id) {
    // Option 1: Simple 200 OK
    return ResponseEntity.ok(account);

    // Option 2: Custom status
    return ResponseEntity.status(HttpStatus.ACCEPTED).body(account);

    // Option 3: With headers
    HttpHeaders headers = new HttpHeaders();
    headers.add("X-Request-Id", UUID.randomUUID().toString());
    headers.add("Cache-Control", "max-age=60");
    return ResponseEntity.ok().headers(headers).body(account);

    // Option 4: No body
    return ResponseEntity.noContent().build(); // 204

    // Option 5: Not found (prefer throwing exception + ControllerAdvice)
    return ResponseEntity.notFound().build(); // 404 — less preferred
}
```

---

### Concept 5 — DTOs (Data Transfer Objects)

Never expose your `@Entity` classes directly from controllers — use DTOs:

```java
// Request DTO — what the client sends
public record AccountCreateRequest(
    String holderId,
    String accountType,     // SAVINGS, CURRENT, FIXED_DEPOSIT
    String currency,
    Double initialDeposit
) {}

// Response DTO — what you return to the client
// Note: no sensitive fields (no password, no internal IDs)
public record AccountResponse(
    String id,
    String holderId,
    String accountType,
    String currency,
    Double balance,
    String status,
    LocalDateTime createdAt
) {}

// Mapper — convert between Entity and DTO
@Component
public class AccountMapper {
    public AccountResponse toResponse(Account entity) {
        return new AccountResponse(
            entity.getId(),
            entity.getHolderId(),
            entity.getAccountType().name(),
            entity.getCurrency(),
            entity.getBalance(),
            entity.getStatus().name(),
            entity.getCreatedAt()
        );
    }

    public Account toEntity(AccountCreateRequest request) {
        Account acc = new Account();
        acc.setHolderId(request.holderId());
        acc.setAccountType(AccountType.valueOf(request.accountType()));
        acc.setCurrency(request.currency());
        acc.setBalance(request.initialDeposit() != null ? request.initialDeposit() : 0.0);
        return acc;
    }
}
```

---

### Concept 6 — Complete Banking API Controller

```java
@RestController
@RequestMapping("/api/v1")
public class FundTransferController {

    private final TransferService transferService;

    public FundTransferController(TransferService transferService) {
        this.transferService = transferService;
    }

    // POST /api/v1/transfers
    @PostMapping("/transfers")
    public ResponseEntity<TransferResponse> transfer(
            @RequestBody TransferRequest request,
            @RequestHeader("X-Idempotency-Key") String idempotencyKey) {

        TransferResponse result = transferService.execute(request, idempotencyKey);

        return ResponseEntity
            .status(HttpStatus.ACCEPTED)  // 202 — transfer is processing
            .body(result);
    }

    // GET /api/v1/transfers/{id}/status
    @GetMapping("/transfers/{id}/status")
    public ResponseEntity<TransferStatusResponse> getStatus(@PathVariable String id) {
        return ResponseEntity.ok(transferService.getStatus(id));
    }

    // GET /api/v1/accounts/{accountId}/statement
    @GetMapping("/accounts/{accountId}/statement")
    public ResponseEntity<StatementResponse> getStatement(
            @PathVariable String accountId,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate to) {
        return ResponseEntity.ok(transferService.generateStatement(accountId, from, to));
    }
}
```

---

## Banking Domain Connection

Your REST Assured experience means you've tested these kinds of endpoints. Now you're writing them. The pattern is the same — JSON in, JSON out, HTTP status codes communicating outcome. Your SDET background means you'll naturally think about the edge cases, null inputs, invalid data — which makes your code more robust.

---

## Hands-On Exercises

### Exercise 1 — Build Account CRUD (Medium)
**Problem:** Implement a complete CRUD REST controller for `Account` resource with:
- GET /accounts (paginated)
- GET /accounts/{id}
- POST /accounts
- PUT /accounts/{id}
- DELETE /accounts/{id}

Use in-memory `List<Account>` as the "repository" (no DB yet).

### Exercise 2 — Transaction Search (Medium)
**Problem:** Add GET /accounts/{id}/transactions endpoint with:
- `type` filter (DEBIT/CREDIT)
- `from` and `to` date filters
- `minAmount` and `maxAmount` filters
- pagination (page, size)
Return filtered, paginated list.

### Exercise 3 — Statement Generation (Hard)
**Problem:** Build GET /accounts/{id}/statement that:
1. Accepts date range
2. Returns: account info, opening balance, list of transactions, closing balance
3. Returns 404 if account not found, 400 if date range invalid

---

## Common Mistakes to Avoid
1. **Exposing @Entity directly from controller** — leaks DB structure, includes unwanted fields.
2. **Business logic in controller** — delegate to @Service.
3. **Returning null instead of ResponseEntity** — null body causes 200 with empty body; use explicit status codes.
4. **Ignoring HTTP semantics** — POST creates (201), PUT replaces (200), PATCH partial-updates (200), DELETE (204).
5. **Not versioning your API** — use `/api/v1/` prefix from day one.

---

## Interview Questions

**Q1:** What is the difference between @Controller and @RestController?
- @Controller: returns view names (HTML, Thymeleaf). Response body needs @ResponseBody.
- @RestController: @Controller + @ResponseBody on every method. Returns JSON/XML directly.

**Q2:** What HTTP status codes should CRUD operations return?
- POST (create): 201 Created + Location header
- GET: 200 OK (or 404 if not found)
- PUT (full update): 200 OK
- PATCH (partial update): 200 OK
- DELETE: 204 No Content

**Q3:** What is the difference between @RequestParam and @PathVariable?
- @PathVariable: extract from URL path `/accounts/{id}`
- @RequestParam: extract from query string `/accounts?type=SAVINGS`

**Q4:** Why should you use DTOs instead of exposing entities?
- Decouple API contract from DB schema
- Hide sensitive fields (balance limits, internal IDs, passwords)
- Control exactly what gets serialised

**Q5:** What is content negotiation in Spring MVC?
- Client specifies `Accept: application/json` header; server returns matching format
- Spring's `ContentNegotiationStrategy` selects the right `HttpMessageConverter`

---

## Checklist — Before Moving On
- [ ] I can build a complete CRUD REST controller from memory
- [ ] I understand all request mapping annotations
- [ ] I use DTOs, never expose entities
- [ ] I return correct HTTP status codes consistently
- [ ] I've built the Account CRUD exercise and pushed to GitHub
