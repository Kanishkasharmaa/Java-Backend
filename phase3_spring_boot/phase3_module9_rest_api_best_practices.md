# Module 3.9 — REST API Best Practices

## Overview
Building a REST API is easy. Building a good REST API that your team, mobile apps, and partner banks will love working with is a craft. This module covers API versioning, idempotency, pagination conventions, OpenAPI documentation, rate limiting, and the naming conventions that make APIs intuitive.

**Estimated time:** 3–4 hours

## Learning Objectives
- Apply REST naming conventions consistently
- Version APIs correctly
- Implement idempotency for financial transactions
- Document APIs with SpringDoc OpenAPI (Swagger)
- Design pagination, filtering, and sorting contracts

## Core Concepts

### Concept 1 — REST Naming Conventions

```
# ✅ Good REST naming
GET    /api/v1/accounts              # list accounts
GET    /api/v1/accounts/{id}         # get one account
POST   /api/v1/accounts              # create account
PUT    /api/v1/accounts/{id}         # full update
PATCH  /api/v1/accounts/{id}         # partial update
DELETE /api/v1/accounts/{id}         # delete account

# Nested resources
GET    /api/v1/accounts/{id}/transactions  # transactions for account

# Actions (when REST doesn't map to CRUD)
POST   /api/v1/accounts/{id}/freeze       # freeze account (not CRUD)
POST   /api/v1/accounts/{id}/unfreeze
POST   /api/v1/transfers                  # create a transfer
POST   /api/v1/transfers/{id}/cancel

# ❌ Bad naming
GET    /api/v1/getAccount           # verb in URL
GET    /api/v1/account/list         # wrong pluralisation
POST   /api/v1/account/create       # redundant verb
```

### Concept 2 — API Versioning

```java
// Option 1: URI versioning (most common, most visible)
@RequestMapping("/api/v1/accounts")  // v1
@RequestMapping("/api/v2/accounts")  // v2 (breaking change)

// Option 2: Header versioning
@GetMapping(headers = "X-API-Version=2")

// Option 3: Media type versioning (content negotiation)
@GetMapping(produces = "application/vnd.banking.v2+json")

// Recommendation: URI versioning for simplicity and cacheability
// Add new version only on BREAKING changes
// Maintain old version for 6+ months after deprecating
```

### Concept 3 — Idempotency

```java
// Critical for financial APIs — prevents duplicate transfers
@PostMapping("/transfers")
public ResponseEntity<TransferResponse> transfer(
        @Valid @RequestBody TransferRequest request,
        @RequestHeader("Idempotency-Key") String idempotencyKey) {

    // Check if this key was already processed
    Optional<TransferResponse> existing = idempotencyCache.get(idempotencyKey);
    if (existing.isPresent()) {
        return ResponseEntity.ok(existing.get()); // return same response
    }

    TransferResponse result = transferService.execute(request);

    // Cache result for duplicate detection (TTL: 24 hours)
    idempotencyCache.put(idempotencyKey, result, Duration.ofHours(24));

    return ResponseEntity.status(201).body(result);
}
```

### Concept 4 — Pagination Response Contract

```java
// Standardised paginated response
public record PagedResponse<T>(
    List<T> content,
    int page,
    int size,
    long totalElements,
    int totalPages,
    boolean first,
    boolean last,
    String nextUrl,
    String prevUrl
) {
    public static <T> PagedResponse<T> of(Page<T> page, String baseUrl) {
        return new PagedResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isFirst(),
            page.isLast(),
            page.hasNext() ? baseUrl + "?page=" + (page.getNumber() + 1) + "&size=" + page.getSize() : null,
            page.hasPrevious() ? baseUrl + "?page=" + (page.getNumber() - 1) + "&size=" + page.getSize() : null
        );
    }
}
```

### Concept 5 — OpenAPI/Swagger Documentation

```java
// pom.xml dependency
// <dependency>
//   <groupId>org.springdoc</groupId>
//   <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
//   <version>2.3.0</version>
// </dependency>

// Access Swagger UI: http://localhost:8080/swagger-ui.html

@RestController
@RequestMapping("/api/v1/accounts")
@Tag(name = "Account Management", description = "Endpoints for managing bank accounts")
public class AccountController {

    @GetMapping("/{id}")
    @Operation(
        summary = "Get account by ID",
        description = "Retrieves account details for the specified account ID"
    )
    @ApiResponses({
        @ApiResponse(responseCode = "200", description = "Account found",
            content = @Content(schema = @Schema(implementation = AccountResponse.class))),
        @ApiResponse(responseCode = "404", description = "Account not found",
            content = @Content(schema = @Schema(implementation = ApiError.class)))
    })
    public ResponseEntity<AccountResponse> getAccount(
            @Parameter(description = "Account ID", required = true)
            @PathVariable String id) {
        return ResponseEntity.ok(accountService.findById(id));
    }
}
```

## Banking Domain Practices

In Deutsche Bank API standards:
- All financial APIs require `Idempotency-Key` header on POST/PUT
- Pagination uses `page` and `size` with `X-Total-Count` response header
- Error responses follow a standards body (ISO 20022-inspired)
- Deprecation notices sent via `Deprecation` and `Sunset` HTTP headers

## Common Mistakes to Avoid
1. **Not versioning from day 1** — retrofitting versioning later breaks clients.
2. **Returning 200 for all errors** — breaks client error handling; use correct 4xx/5xx.
3. **Unlimited page sizes** — always cap page size (e.g., max 100) to prevent DB overload.
4. **Not documenting with Swagger** — API consumers waste hours figuring out your contract.
5. **Ignoring idempotency for writes** — in distributed systems, networks are unreliable; clients retry; you must handle duplicate POSTs.

## Interview Questions

**Q1:** What makes a REST API "RESTful"?
- Uses HTTP methods semantically (GET/POST/PUT/PATCH/DELETE)
- Stateless (no server-side session)
- Uniform interface (consistent naming, status codes, response format)
- Resource-based URLs (nouns not verbs)

**Q2:** What is idempotency and why is it important in banking?
- Multiple identical requests produce the same result as a single request
- Critical for financial APIs: client retries (network failure) must not double-charge

**Q3:** What are the pros and cons of URI versioning vs header versioning?
- URI (/v1/): visible, cacheable, bookmark-able, breaks REST purity
- Header (X-API-Version): cleaner URLs, harder to test in browser, less discoverable

**Q4:** What should the response to a DELETE request include?
- 204 No Content (preferred — resource successfully deleted, nothing to return)
- 200 OK with deleted resource (if client needs confirmation of what was deleted)

## Checklist — Before Moving On
- [ ] I name all REST endpoints correctly (plural nouns, HTTP verbs)
- [ ] I've set up OpenAPI/Swagger documentation on a project
- [ ] I understand idempotency and can implement it
- [ ] I use standardised pagination response format
- [ ] I can explain REST constraints in an interview
