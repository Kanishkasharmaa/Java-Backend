# Project 6.1 — Banking REST API

## Overview
This is the capstone project for Phases 1–3. You'll build a production-quality banking REST API from scratch that incorporates everything you've learned: Spring Boot, Spring Security (JWT), Spring Data JPA, MySQL, validation, exception handling, and proper project structure.

**Time to build:** 3–4 weeks alongside study
**GitHub Repo Name:** `banking-rest-api`
**Demo at:** `http://localhost:8080/swagger-ui.html`

---

## What You're Building

A core banking REST API for managing accounts and transactions, with:
- Customer and account management (CRUD)
- Fund transfers between accounts (with balance validation)
- Transaction history and statement generation
- JWT authentication with role-based access (CUSTOMER, TELLER, ADMIN)
- Request validation with custom validators
- Global exception handling
- API documentation (Swagger/OpenAPI)
- 80%+ test coverage
- Docker Compose for local development
- GitHub Actions CI/CD

---

## Feature Specification

### Authentication APIs
```
POST /api/v1/auth/register         Register new customer
POST /api/v1/auth/login            Login, get JWT token
POST /api/v1/auth/refresh          Refresh JWT token
POST /api/v1/auth/logout           Invalidate token (Redis blacklist)
```

### Account APIs
```
GET    /api/v1/accounts            List accounts (ADMIN, TELLER)
GET    /api/v1/accounts/{id}       Get account details (owner or ADMIN)
POST   /api/v1/accounts            Open new account (CUSTOMER, TELLER)
PATCH  /api/v1/accounts/{id}/freeze   Freeze account (ADMIN)
PATCH  /api/v1/accounts/{id}/unfreeze Unfreeze account (ADMIN)
DELETE /api/v1/accounts/{id}       Close account (ADMIN)
GET    /api/v1/accounts/{id}/balance   Get balance (owner or TELLER)
```

### Transaction APIs
```
POST /api/v1/transfers             Initiate fund transfer
GET  /api/v1/transfers/{id}        Get transfer status
GET  /api/v1/accounts/{id}/transactions  Transaction history (paginated)
GET  /api/v1/accounts/{id}/statement   Download statement (date range)
```

---

## Project Structure

```
banking-rest-api/
├── src/main/java/com/kanishka/banking/
│   ├── BankingApiApplication.java
│   ├── config/
│   │   ├── SecurityConfig.java
│   │   ├── OpenApiConfig.java
│   │   └── BankingProperties.java
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── AccountController.java
│   │   └── TransferController.java
│   ├── service/
│   │   ├── AuthService.java
│   │   ├── AccountService.java
│   │   └── TransferService.java
│   ├── repository/
│   │   ├── CustomerRepository.java
│   │   ├── AccountRepository.java
│   │   └── TransactionRepository.java
│   ├── entity/
│   │   ├── Customer.java
│   │   ├── Account.java
│   │   └── Transaction.java
│   ├── dto/
│   │   ├── request/    (AccountCreateRequest, TransferRequest, etc.)
│   │   └── response/   (AccountResponse, TransferResponse, etc.)
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   ├── AccountNotFoundException.java
│   │   └── InsufficientFundsException.java
│   ├── security/
│   │   ├── JwtUtil.java
│   │   ├── JwtAuthFilter.java
│   │   └── CustomUserDetailsService.java
│   └── mapper/
│       ├── AccountMapper.java
│       └── TransactionMapper.java
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-test.yml
│   └── db/migration/
│       ├── V1__Create_initial_schema.sql
│       └── V2__Add_audit_log.sql
├── src/test/
│   ├── unit/    (JUnit 5 + Mockito tests)
│   └── integration/   (MockMvc + @DataJpaTest)
├── Dockerfile
├── docker-compose.yml
├── .github/workflows/ci.yml
└── pom.xml
```

---

## Key Implementation Milestones

### Week 1 — Foundation
- [ ] Create Spring Boot project (Spring Initializr)
- [ ] Set up database schema (Flyway migrations)
- [ ] Implement Customer and Account entities
- [ ] Build AccountRepository (custom queries, pagination)
- [ ] Build basic AccountService (CRUD operations)

### Week 2 — Security and Validation
- [ ] Set up Spring Security with JWT
- [ ] Implement login/register flow
- [ ] Add Bean Validation to all request DTOs
- [ ] Implement GlobalExceptionHandler

### Week 3 — Transfer and Transactions
- [ ] Implement TransferService with `@Transactional`
- [ ] Add idempotency key support using in-memory cache (or Redis)
- [ ] Implement balance check and concurrent transfer safety
- [ ] Add transaction history with pagination

### Week 4 — Testing and Delivery
- [ ] Write unit tests for all service classes (>85% coverage)
- [ ] Write MockMvc integration tests for all controllers
- [ ] Set up Docker and docker-compose
- [ ] Add OpenAPI/Swagger documentation
- [ ] Set up GitHub Actions CI/CD
- [ ] Write README.md with setup instructions

---

## Core Code: Transfer Service

```java
@Service
@Transactional
public class TransferService {

    private final AccountRepository accountRepository;
    private final TransactionRepository transactionRepository;
    private final AuditService auditService;

    @Transactional(rollbackFor = BankingException.class)
    public TransferResponse execute(TransferRequest req, String idempotencyKey) {
        // 1. Idempotency check
        Optional<Transaction> existing = transactionRepository.findByIdempotencyKey(idempotencyKey);
        if (existing.isPresent()) {
            return mapper.toResponse(existing.get()); // return cached result
        }

        // 2. Fetch accounts with pessimistic lock (prevents race condition)
        Account from = accountRepository.findByAccountNumberWithLock(req.getFromAccount())
            .orElseThrow(() -> new AccountNotFoundException(req.getFromAccount()));
        Account to   = accountRepository.findByAccountNumberWithLock(req.getToAccount())
            .orElseThrow(() -> new AccountNotFoundException(req.getToAccount()));

        // 3. Validate
        validateAccounts(from, to, req.getAmount());

        // 4. Execute transfer
        from.setBalance(from.getBalance().subtract(req.getAmount()));
        to.setBalance(to.getBalance().add(req.getAmount()));
        accountRepository.save(from);
        accountRepository.save(to);

        // 5. Record transaction (immutable)
        Transaction txn = Transaction.builder()
            .fromAccount(from.getAccountNumber())
            .toAccount(to.getAccountNumber())
            .amount(req.getAmount())
            .currency(from.getCurrency())
            .idempotencyKey(idempotencyKey)
            .status(TransactionStatus.COMPLETED)
            .build();
        transactionRepository.save(txn);

        // 6. Audit log
        auditService.log("TRANSFER", txn.getId(), from.getAccountNumber(), to.getAccountNumber(), req.getAmount());

        return mapper.toResponse(txn);
    }

    private void validateAccounts(Account from, Account to, BigDecimal amount) {
        if (from.getStatus() != AccountStatus.ACTIVE)
            throw new AccountFrozenException(from.getAccountNumber());
        if (to.getStatus() != AccountStatus.ACTIVE)
            throw new AccountFrozenException(to.getAccountNumber());
        if (from.getBalance().compareTo(amount) < 0)
            throw new InsufficientFundsException(from.getAccountNumber(), from.getBalance(), amount);
    }
}
```

---

## Testing Checklist

```
Unit Tests (JUnit 5 + Mockito):
□ AccountServiceTest — all methods (happy path + exceptions)
□ TransferServiceTest — success, insufficient funds, frozen account, concurrent calls
□ AuthServiceTest — login success, invalid credentials, token refresh
□ JwtUtilTest — token generation, validation, expiry

Integration Tests (MockMvc):
□ AccountControllerTest — all endpoints, auth required, 404 for missing
□ TransferControllerTest — success, validation errors, idempotency
□ AuthControllerTest — login, register, invalid requests

Coverage target: 85%+ on service and controller layers
```

---

## README Template (for GitHub)

```markdown
# Banking REST API

A production-quality REST API for core banking operations built with Spring Boot 3, 
Spring Security (JWT), and MySQL.

## Technology Stack
- **Language:** Java 17
- **Framework:** Spring Boot 3.2
- **Security:** Spring Security + JWT
- **Database:** MySQL 8.0 (Flyway migrations)
- **Cache:** Redis (idempotency keys)
- **Testing:** JUnit 5, Mockito, MockMvc (85%+ coverage)
- **Documentation:** SpringDoc OpenAPI (Swagger UI)
- **CI/CD:** GitHub Actions → Docker → Container Registry

## Quick Start
1. Start dependencies: `docker-compose up -d mysql redis`
2. Run application: `mvn spring-boot:run -Dspring.profiles.active=dev`
3. Open Swagger: `http://localhost:8080/swagger-ui.html`
4. Or with Docker: `docker-compose up -d`

## API Authentication
1. Register: `POST /api/v1/auth/register`
2. Login: `POST /api/v1/auth/login` → get JWT token
3. Add header to all requests: `Authorization: Bearer <token>`

## Key Design Decisions
- Pessimistic locking on accounts during transfers (prevent race conditions)
- Idempotency keys for duplicate transfer prevention
- Flyway for version-controlled schema migrations
- @ControllerAdvice for consistent error response format
- Constructor injection throughout (testability)
```

---

## Checklist — Project Complete When:
- [ ] All endpoints work end-to-end (test with Postman or your REST Assured background!)
- [ ] JWT auth protects all non-public endpoints
- [ ] Validation errors return structured 400 responses
- [ ] Transfer is transactional (both debit + credit or neither)
- [ ] 85%+ test coverage (verified with JaCoCo)
- [ ] Docker Compose starts the complete stack
- [ ] GitHub Actions CI runs on every push to main
- [ ] Swagger UI shows all endpoints with descriptions
- [ ] README explains how to set up and use the API
- [ ] Pushed to public GitHub repo
