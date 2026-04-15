# Module 3.1 — Spring Core: IoC & Dependency Injection

## Overview
Spring is built on two foundational concepts: **Inversion of Control (IoC)** and **Dependency Injection (DI)**. IoC means the framework controls object creation and lifecycle — not your code. DI means the framework "injects" an object's dependencies rather than the object creating them itself. Everything in Spring Boot builds on this foundation: controllers, services, repositories, security — all wired together through the IoC container.

**Why it matters:** You cannot debug Spring configuration issues, write effective unit tests with mocks (Mockito), or understand Spring Boot's auto-configuration unless you understand IoC and DI deeply.

**Estimated time:** 5–6 hours

---

## Prerequisites
- Module 1.1–1.4 — Core Java ✅
- Basic understanding of Java interfaces and inheritance ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Explain IoC and DI in your own words
- Use constructor injection, setter injection, and field injection — and know which to prefer
- Understand bean scopes (singleton, prototype, request, session)
- Use `@Component`, `@Service`, `@Repository`, `@Controller` and their differences
- Configure beans using `@Configuration` and `@Bean`
- Understand `@Autowired`, `@Qualifier`, `@Primary`, and `@Value`

---

## Core Concepts

### Concept 1 — The Problem IoC Solves

```java
// WITHOUT IoC — tight coupling, hard to test
public class TransactionService {
    // Hard-coded dependency — you can't swap this for a mock in tests!
    private AccountRepository repo = new AccountRepositoryImpl(); // ❌
    private AuditService audit    = new AuditServiceImpl();       // ❌

    public void processTransaction(Transaction txn) {
        Account acc = repo.findById(txn.getAccountId());
        // ...
        audit.log(txn);
    }
}
// To test TransactionService, you MUST have a real database!

// WITH IoC + DI — loose coupling, testable
public class TransactionService {
    private final AccountRepository repo; // interface, not implementation
    private final AuditService audit;

    // Constructor injection — Spring provides these at startup
    public TransactionService(AccountRepository repo, AuditService audit) {
        this.repo  = repo;
        this.audit = audit;
    }
    // Now you can inject a mock in tests!
}
```

---

### Concept 2 — Spring Annotations: Component Stereotypes

```java
import org.springframework.stereotype.*;

// @Component — generic Spring-managed bean
@Component
public class FxRateCalculator { /* ... */ }

// @Service — semantic: marks a service layer bean (no functional difference from @Component)
@Service
public class AccountService { /* ... */ }

// @Repository — semantic: marks a data access layer bean
// BONUS: Spring translates DataAccessException from DB-specific exceptions
@Repository
public class AccountRepository { /* ... */ }

// @Controller — marks a Spring MVC web controller
@Controller
public class AccountController { /* ... */ }

// @RestController — @Controller + @ResponseBody (returns JSON/XML directly)
@RestController
public class AccountApiController { /* ... */ }

// @Configuration — marks a class that defines @Bean methods
@Configuration
public class AppConfig { /* ... */ }
```

---

### Concept 3 — The Three Types of Dependency Injection

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;

@Service
public class PaymentService {

    // ──────────────────────────────────────────────────────────────────
    // 1. CONSTRUCTOR INJECTION ← PREFERRED, always use this
    // ──────────────────────────────────────────────────────────────────
    private final AccountRepository accountRepo;
    private final NotificationService notificationService;

    // Spring 4.3+: @Autowired is optional when there's only one constructor
    public PaymentService(AccountRepository accountRepo,
                          NotificationService notificationService) {
        this.accountRepo          = accountRepo;
        this.notificationService  = notificationService;
    }
    // WHY constructor injection is preferred:
    // - Fields can be final (immutability + thread safety)
    // - Dependencies are explicit and required
    // - Works in tests WITHOUT Spring container (just use `new`)
    // - Prevents circular dependencies at startup time


    // ──────────────────────────────────────────────────────────────────
    // 2. SETTER INJECTION ← for optional dependencies
    // ──────────────────────────────────────────────────────────────────
    private AuditService auditService; // optional

    @Autowired(required = false) // won't fail if no AuditService bean exists
    public void setAuditService(AuditService auditService) {
        this.auditService = auditService;
    }


    // ──────────────────────────────────────────────────────────────────
    // 3. FIELD INJECTION ← AVOID in production code
    // ──────────────────────────────────────────────────────────────────
    @Autowired
    private FxRateService fxRateService; // ❌ Can't be final, hard to test without Spring
}
```

---

### Concept 4 — @Qualifier and @Primary

```java
// When multiple beans exist for the same interface
public interface TransactionProcessor {
    void process(Transaction txn);
}

@Service("debitProcessor")
public class DebitTransactionProcessor implements TransactionProcessor {
    @Override public void process(Transaction txn) { /* debit logic */ }
}

@Service("creditProcessor")
@Primary // this is the DEFAULT when no @Qualifier is specified
public class CreditTransactionProcessor implements TransactionProcessor {
    @Override public void process(Transaction txn) { /* credit logic */ }
}

// Injecting specific implementations
@Service
public class PaymentOrchestrator {

    private final TransactionProcessor defaultProcessor; // gets CreditProcessor (@Primary)
    private final TransactionProcessor debitProcessor;

    public PaymentOrchestrator(
        TransactionProcessor defaultProcessor,              // @Primary kicked in
        @Qualifier("debitProcessor") TransactionProcessor debitProcessor) {
        this.defaultProcessor = defaultProcessor;
        this.debitProcessor   = debitProcessor;
    }
}
```

---

### Concept 5 — @Configuration and @Bean

```java
import org.springframework.context.annotation.*;
import org.springframework.beans.factory.annotation.Value;

@Configuration
public class BankingConfig {

    // @Value — inject from application.properties
    @Value("${banking.daily.limit:5000}")
    private double dailyTransferLimit;

    @Value("${banking.supported.currencies:USD,EUR,GBP}")
    private List<String> supportedCurrencies;

    // Define a bean manually (useful for third-party classes)
    @Bean
    public FxRateClient fxRateClient() {
        return new FxRateClient("https://api.exchangerate.io", "my-api-key");
    }

    // Bean with dependency — Spring injects other beans as parameters
    @Bean
    public TransactionEnricher transactionEnricher(FxRateClient fxRateClient) {
        return new TransactionEnricher(fxRateClient, dailyTransferLimit);
    }

    // Bean with profile — only created in 'production' profile
    @Bean
    @Profile("production")
    public AlertService alertService() {
        return new PagerDutyAlertService("pagerduty-api-key");
    }

    // Bean with profile — only in 'development'
    @Bean
    @Profile("development")
    public AlertService alertServiceDev() {
        return new LoggingAlertService(); // just logs instead of paging
    }
}
```

---

### Concept 6 — Bean Scopes

```java
import org.springframework.context.annotation.Scope;

// SINGLETON (default) — ONE instance per Spring container
// All @Autowired references point to the SAME object
@Service
@Scope("singleton") // this is the default, no need to write it
public class AccountService { /* ... */ }

// PROTOTYPE — NEW instance every time it's requested/injected
@Component
@Scope("prototype")
public class TransactionCommandBuilder { /* stateful — fresh per use */ }

// REQUEST — one instance per HTTP request (web apps only)
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext { /* ... */ }

// SESSION — one instance per HTTP session
@Component
@Scope(value = "session", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class UserSessionData { /* ... */ }

// Injecting prototype into singleton — needs ObjectProvider or @Lookup
@Service
public class ReportService {
    @Autowired
    private ObjectProvider<ReportBuilder> reportBuilderProvider;

    public Report generate() {
        ReportBuilder builder = reportBuilderProvider.getObject(); // new instance each time
        return builder.build();
    }
}
```

---

### Concept 7 — @PostConstruct and @PreDestroy

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

@Service
public class CacheWarmupService {

    private final AccountRepository repo;
    private Map<String, Account> cache;

    public CacheWarmupService(AccountRepository repo) {
        this.repo = repo;
    }

    @PostConstruct  // runs AFTER constructor + DI is complete
    public void init() {
        System.out.println("Warming up cache...");
        cache = repo.findTopAccounts().stream()
            .collect(Collectors.toMap(Account::getId, acc -> acc));
    }

    @PreDestroy // runs BEFORE bean is destroyed (app shutdown)
    public void cleanup() {
        System.out.println("Clearing cache...");
        cache.clear();
    }
}
```

---

## Banking Domain Connection

In a Deutsche Bank payment system, IoC and DI let the same service interface (`PaymentGateway`) have different implementations routed based on environment — SWIFT for international, SEPA for European:

```java
public interface PaymentGateway {
    PaymentResult submit(PaymentOrder order);
}

@Service("swiftGateway")
@Profile("international")
public class SwiftPaymentGateway implements PaymentGateway { /* ... */ }

@Service("sepaGateway")
@Primary
@Profile("europe")
public class SepaPaymentGateway implements PaymentGateway { /* ... */ }

@Service("mockGateway")
@Profile("test")
public class MockPaymentGateway implements PaymentGateway {
    @Override
    public PaymentResult submit(PaymentOrder order) {
        return PaymentResult.success("MOCK-TXN-" + UUID.randomUUID());
    }
}

// The service never knows which gateway is used — Spring decides at startup
@Service
public class PaymentService {
    private final PaymentGateway gateway; // injected based on active profile

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

This is exactly how TCS consultants implement environment-specific adapters for bank clients.

---

## Hands-On Exercises

### Exercise 1 — Manual DI Container (Easy)
**Problem:** Without Spring, write a simple `DIContainer` class that:
1. Registers classes with `register(Class<T> type, T instance)`
2. Resolves dependencies via `get(Class<T> type)`
3. Test it with `AccountService` that depends on `AccountRepository`

This builds intuition for what Spring does internally.

---

### Exercise 2 — Constructor vs Field Injection Test (Medium)
**Problem:** Write `AccountService` with:
- Constructor injection of `AccountRepository` and `AuditService`
- A unit test (just plain JUnit, no Spring) that verifies it works with mock implementations

Demonstrate that field-injected version CANNOT be tested without Spring.

---

### Exercise 3 — @Configuration with @Bean (Medium)
**Problem:** Create a `BankingConfiguration` class that:
1. Reads `bank.name`, `bank.swift.code`, and `bank.max.transfer.limit` from properties
2. Exposes a `BankProfile` bean containing these values
3. Exposes a `TransactionValidator` bean that receives `BankProfile` via DI

---

### Exercise 4 — @Primary and @Qualifier (Medium)
**Problem:** Define a `NotificationService` interface with `EmailNotificationService` and `SmsNotificationService` implementations. Wire both and a `PaymentConfirmationService` that uses email by default but can inject SMS via `@Qualifier`.

---

### Exercise 5 — Bean Lifecycle (Hard)
**Problem:** Create a `ConnectionPoolService` that:
1. Has a pool of 10 `MockConnection` objects (created in `@PostConstruct`)
2. Exposes `acquire()` and `release()` methods (thread-safe)
3. Logs cleanup of all connections in `@PreDestroy`
Verify lifecycle with a Spring Boot main method.

---

## Common Mistakes to Avoid

1. **Using field injection** — no `final`, hard to test without Spring, hidden dependencies.

2. **Creating `new` instances of Spring beans** — `new ServiceImpl()` bypasses Spring; you'll get an unmanaged instance with missing dependencies (e.g., `@Autowired` fields will be null).

3. **Circular dependency with constructor injection** — if A depends on B and B depends on A (constructor injection), Spring will fail at startup. Use setter injection for one of them, or better: redesign to break the cycle.

4. **Singleton bean holding mutable state** — all requests share the same singleton instance. Never store request-specific data in a singleton's fields.

5. **@Configuration class not scanned** — make sure your configuration class is in a sub-package of your main application class (Spring Boot scans from the main class's package down).

---

## Interview Questions

**Q1: What is Inversion of Control?**
- The framework controls object creation and lifecycle, not your application code
- "Don't call us, we'll call you" — the container calls your code (constructors, lifecycle methods)

**Q2: What is the difference between @Component, @Service, @Repository, @Controller?**
- All four are specialisations of @Component — functionally identical for most purposes
- @Repository adds automatic DataAccessException translation from DB-specific exceptions
- @Service and @Controller are semantic — they communicate intent to developers and tools

**Q3: Why should you prefer constructor injection?**
- Allows `final` fields (truly immutable)
- Dependencies are explicit — you know exactly what a class needs
- Testable without Spring (just `new MyService(mockRepo, mockAudit)`)
- Fails fast at startup if dependency is missing (not at runtime when first used)

**Q4: What is the difference between @Primary and @Qualifier?**
- @Primary — one bean is the default when multiple implementations exist
- @Qualifier("beanName") — explicitly specify which bean to inject at the injection point

**Q5: What is a Spring bean's scope and what is the difference between singleton and prototype?**
- Singleton (default): one instance per container — all injections get same object
- Prototype: new instance created for each injection or `getBean()` call

**Q6: What is @PostConstruct and when would you use it?**
- Runs after all dependencies are injected but before the bean is used
- Use for: cache warming, connection pool initialisation, starting background threads

**Q7: How does Spring handle circular dependencies?**
- With setter/field injection: Spring uses a proxy to break the cycle
- With constructor injection: fails at startup (NoSuchBeanDefinitionException)
- Best solution: redesign to eliminate the circular dependency

---

## Further Reading
1. **Spring Official Docs** — [IoC Container](https://docs.spring.io/spring-framework/docs/current/reference/html/core.html#beans)
2. **Baeldung** — [Spring Dependency Injection Guide](https://www.baeldung.com/spring-dependency-injection)
3. **Java Brains** — Spring Framework Basics playlist (YouTube) — very clear
4. **Telusko** — Spring Boot tutorials (YouTube)
5. **Book** — *Spring in Action* 6th edition by Craig Walls — Chapters 1–2

---

## Checklist — Before Moving On
- [ ] I can explain IoC and DI in a 2-minute verbal explanation
- [ ] I use constructor injection by default and can explain why
- [ ] I understand bean scopes and can explain singleton vs prototype
- [ ] I've implemented Exercise 1 (manual DI container)
- [ ] I can explain the difference between @Primary and @Qualifier
- [ ] I can answer all 7 interview questions without notes
