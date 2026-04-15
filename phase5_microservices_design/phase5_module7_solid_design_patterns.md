# Module 5.7 — SOLID Principles & Design Patterns

## Overview
SOLID principles are the foundation of clean, maintainable object-oriented code. Design patterns are reusable solutions to recurring design problems. Both are tested heavily in senior SDE interviews. This module covers SOLID with banking examples, and the most important Creational, Structural, and Behavioural patterns.

**Why it matters:** "Walk me through a design pattern you've used" is standard at every SDE interview. Expect SOLID questions in every senior round.

**Estimated time:** 6–8 hours

---

## Prerequisites
- Module 1.1–1.4 — Core Java ✅
- Module 3.1 — Spring IoC/DI (already applies DI pattern) ✅

---

## Learning Objectives
- Explain each SOLID principle with banking examples
- Identify when each design pattern is applicable
- Implement 8+ design patterns in Java
- Recognise anti-patterns in existing code

---

## Core Concepts

### Concept 1 — SOLID: Single Responsibility Principle (SRP)

```java
// ❌ Violates SRP — one class does too much
public class AccountService {
    public Account createAccount(AccountRequest req) { /* ... */ }
    public void sendEmail(String to, String message) { /* DATABASE + EMAIL = 2 responsibilities */ }
    public void generatePdfStatement(String accountId) { /* also PDF generation! */ }
    public void logToDatabase(String event) { /* and logging! */ }
}

// ✅ SRP — each class has ONE reason to change
public class AccountService {
    private final AccountRepository repo;
    private final NotificationService notifications;
    private final StatementService statements;

    public Account createAccount(AccountRequest req) {
        Account acc = repo.save(mapper.toEntity(req));
        notifications.sendWelcomeEmail(acc);
        return acc;
    }
}
public class NotificationService { /* emails/SMS */ }
public class StatementService    { /* PDF generation */ }
```

---

### Concept 2 — Open/Closed Principle (OCP)

```java
// ❌ Violates OCP — must MODIFY this class to add new payment type
public class PaymentProcessor {
    public void process(Payment payment) {
        if (payment.getType() == PaymentType.NEFT)   { /* NEFT logic */ }
        else if (payment.getType() == PaymentType.RTGS)  { /* RTGS logic */ }
        else if (payment.getType() == PaymentType.SWIFT) { /* SWIFT logic */ }
        // Adding SEPA requires modifying this class = OCP violation
    }
}

// ✅ OCP — add new types by EXTENDING, not modifying
public interface PaymentGateway {
    boolean supports(PaymentType type);
    PaymentResult process(Payment payment);
}

@Component public class NeftGateway implements PaymentGateway { /* ... */ }
@Component public class RtgsGateway implements PaymentGateway { /* ... */ }
@Component public class SwiftGateway implements PaymentGateway { /* ... */ }
// Adding SEPA: just add SepaGateway, no existing code changes!

@Service
public class PaymentProcessor {
    private final List<PaymentGateway> gateways;

    public PaymentResult process(Payment payment) {
        return gateways.stream()
            .filter(g -> g.supports(payment.getType()))
            .findFirst()
            .map(g -> g.process(payment))
            .orElseThrow(() -> new UnsupportedPaymentTypeException(payment.getType()));
    }
}
```

---

### Concept 3 — Liskov Substitution (LSP), Interface Segregation (ISP), Dependency Inversion (DIP)

```java
// LSP: subclasses should be substitutable for their parent
// ❌ Violates LSP
public class FixedDepositAccount extends Account {
    @Override
    public void debit(BigDecimal amount) {
        throw new UnsupportedOperationException("Cannot debit from fixed deposit!"); // Breaks LSP!
    }
}
// ✅ Design hierarchy properly — separate account types
public interface DebitableAccount { void debit(BigDecimal amount); }
public interface CreditableAccount { void credit(BigDecimal amount); }
// FixedDepositAccount implements CreditableAccount only (no debit)
// SavingsAccount implements both

// ISP: clients should not be forced to depend on methods they don't use
// ❌ Fat interface
public interface BankAccountOperations {
    void debit(BigDecimal amount);   // not all accounts can debit
    void credit(BigDecimal amount);
    void issueCard();                // not all accounts issue cards
    void applyInterest();            // only savings/FD accounts
    BigDecimal getLoanBalance();     // only loan accounts
}
// ✅ Segregated interfaces
public interface Debitable   { void debit(BigDecimal amount); }
public interface Creditable  { void credit(BigDecimal amount); }
public interface InterestBearing { void applyInterest(); }

// DIP: Depend on abstractions, not concretions (you already know this from Spring DI)
// ❌ Depends on concrete class
public class TransactionService {
    private final MySQLTransactionRepository repo = new MySQLTransactionRepository(); // ❌
}
// ✅ Depends on interface
public class TransactionService {
    private final TransactionRepository repo; // interface — Spring injects implementation
    public TransactionService(TransactionRepository repo) { this.repo = repo; }
}
```

---

### Concept 4 — Strategy Pattern

```java
// Define algorithm family → select at runtime
// Banking use: different fee calculation strategies

public interface FeeCalculationStrategy {
    BigDecimal calculate(Transaction txn);
}

@Component("flatFeeStrategy")
public class FlatFeeStrategy implements FeeCalculationStrategy {
    @Override
    public BigDecimal calculate(Transaction txn) {
        return BigDecimal.valueOf(5.00); // flat $5 per transaction
    }
}

@Component("percentageFeeStrategy")
public class PercentageFeeStrategy implements FeeCalculationStrategy {
    @Override
    public BigDecimal calculate(Transaction txn) {
        return txn.getAmount().multiply(BigDecimal.valueOf(0.001)); // 0.1%
    }
}

@Component("tieredFeeStrategy")
public class TieredFeeStrategy implements FeeCalculationStrategy {
    @Override
    public BigDecimal calculate(Transaction txn) {
        BigDecimal amount = txn.getAmount();
        if (amount.compareTo(BigDecimal.valueOf(1000)) <= 0) return BigDecimal.valueOf(2.00);
        if (amount.compareTo(BigDecimal.valueOf(10000)) <= 0) return BigDecimal.valueOf(5.00);
        return BigDecimal.valueOf(10.00);
    }
}

@Service
public class TransactionFeeService {
    private final Map<String, FeeCalculationStrategy> strategyMap;

    public TransactionFeeService(Map<String, FeeCalculationStrategy> strategyMap) {
        this.strategyMap = strategyMap; // Spring injects all strategies by bean name
    }

    public BigDecimal calculateFee(Transaction txn, String strategyName) {
        return strategyMap.getOrDefault(strategyName, strategyMap.get("flatFeeStrategy"))
            .calculate(txn);
    }
}
```

---

### Concept 5 — Builder Pattern

```java
// Use when object construction requires many optional fields
// Banking: building a complex transaction object
public class Transaction {
    private final String id;
    private final String fromAccount;
    private final String toAccount;
    private final BigDecimal amount;
    private final String currency;
    private final String reference;
    private final LocalDateTime valueDate;
    private final String notes;

    private Transaction(Builder builder) {
        this.id          = builder.id;
        this.fromAccount = builder.fromAccount;
        this.toAccount   = builder.toAccount;
        this.amount      = builder.amount;
        this.currency    = builder.currency;
        this.reference   = builder.reference;
        this.valueDate   = builder.valueDate;
        this.notes       = builder.notes;
    }

    public static Builder builder() { return new Builder(); }

    public static class Builder {
        private String id = UUID.randomUUID().toString();
        private String fromAccount, toAccount;
        private BigDecimal amount;
        private String currency = "USD";
        private String reference, notes;
        private LocalDateTime valueDate = LocalDateTime.now();

        public Builder fromAccount(String acc) { this.fromAccount = acc; return this; }
        public Builder toAccount(String acc)   { this.toAccount = acc; return this; }
        public Builder amount(BigDecimal amt)  { this.amount = amt; return this; }
        public Builder currency(String curr)   { this.currency = curr; return this; }
        public Builder reference(String ref)   { this.reference = ref; return this; }
        public Builder notes(String notes)     { this.notes = notes; return this; }

        public Transaction build() {
            Objects.requireNonNull(fromAccount, "fromAccount required");
            Objects.requireNonNull(toAccount, "toAccount required");
            Objects.requireNonNull(amount, "amount required");
            if (amount.compareTo(BigDecimal.ZERO) <= 0)
                throw new IllegalArgumentException("Amount must be positive");
            return new Transaction(this);
        }
    }
}

// Usage
Transaction txn = Transaction.builder()
    .fromAccount("ACC001")
    .toAccount("ACC002")
    .amount(BigDecimal.valueOf(1000))
    .currency("EUR")
    .reference("Invoice-12345")
    .build();

// With Lombok @Builder (the usual production approach):
@Builder
@Getter
public class Transaction { /* ... */ }
// Lombok generates the Builder automatically
```

---

### Concept 6 — Factory Pattern

```java
// Create objects without specifying the exact class
// Banking: account factory based on account type

public interface Account {
    String getType();
    BigDecimal getMinimumBalance();
    BigDecimal calculateInterest();
}

public class SavingsAccount implements Account { /* ... */ }
public class CurrentAccount implements Account { /* ... */ }
public class FixedDepositAccount implements Account { /* ... */ }

// Simple Factory (static)
public class AccountFactory {
    public static Account create(AccountType type, String currency) {
        return switch (type) {
            case SAVINGS       -> new SavingsAccount(currency, BigDecimal.valueOf(0.035)); // 3.5% interest
            case CURRENT       -> new CurrentAccount(currency);
            case FIXED_DEPOSIT -> new FixedDepositAccount(currency, BigDecimal.valueOf(0.065)); // 6.5%
        };
    }
}

// Usage
Account acc = AccountFactory.create(AccountType.SAVINGS, "USD");
```

---

### Concept 7 — Observer Pattern

```java
// One-to-many notification — publisher doesn't know who's listening
// Banking: transaction events notifying multiple listeners

public interface TransactionListener {
    void onTransactionCompleted(Transaction txn);
}

@Component
public class TransactionEventSystem {
    private final List<TransactionListener> listeners = new ArrayList<>();

    public void register(TransactionListener listener) { listeners.add(listener); }

    public void notifyListeners(Transaction txn) {
        listeners.forEach(l -> l.onTransactionCompleted(txn));
    }
}

// Listeners (Spring beans auto-registered)
@Component
public class AuditListener implements TransactionListener {
    @Override public void onTransactionCompleted(Transaction txn) { auditService.log(txn); }
}

@Component
public class NotificationListener implements TransactionListener {
    @Override public void onTransactionCompleted(Transaction txn) { smsService.sendAlert(txn); }
}

// In Spring: Use ApplicationEvents instead (built-in Observer)
@Service
public class TransactionService {
    @Autowired ApplicationEventPublisher eventPublisher;

    public Transaction process(TransactionRequest req) {
        // ... process ...
        eventPublisher.publishEvent(new TransactionCompletedEvent(this, txn));
        return txn;
    }
}

@EventListener
public void handleTransactionCompleted(TransactionCompletedEvent event) {
    // Handle in any @Component
}
```

---

### Concept 8 — Decorator Pattern

```java
// Add behaviour to objects dynamically without changing their class
// Banking: adding audit logging to any repository

public interface AccountRepository {
    Account save(Account account);
    Optional<Account> findById(String id);
}

// Core implementation
public class DatabaseAccountRepository implements AccountRepository { /* ... */ }

// Decorator adds audit logging
public class AuditingAccountRepository implements AccountRepository {
    private final AccountRepository delegate;  // wraps the real repository
    private final AuditService auditService;

    @Override
    public Account save(Account account) {
        Account saved = delegate.save(account);  // call the real implementation
        auditService.log("ACCOUNT_SAVED", saved.getId()); // add behaviour
        return saved;
    }

    @Override
    public Optional<Account> findById(String id) {
        Optional<Account> found = delegate.findById(id);
        auditService.log("ACCOUNT_READ", id);
        return found;
    }
}
// In Spring: use @Aspect (AOP) for the same result without decorators
```

---

## Design Pattern Quick Reference

| Pattern | Category | When to Use |
|---------|----------|-------------|
| Builder | Creational | Object with many optional fields |
| Factory | Creational | Create different subtypes without `new` |
| Singleton | Creational | One instance needed (most beans in Spring) |
| Strategy | Behavioural | Swap algorithm at runtime |
| Observer | Behavioural | One event → multiple receivers |
| Template Method | Behavioural | Algorithm skeleton with customisable steps |
| Decorator | Structural | Add behaviour without subclassing |
| Proxy | Structural | Control access (security, caching) |
| Facade | Structural | Simplify complex subsystem interface |

---

## Common Mistakes to Avoid
1. **Over-engineering** — not every problem needs a design pattern. Prefer simple code.
2. **Singleton shared mutable state** — singleton beans in Spring are safe only if stateless or properly synchronised.
3. **Abusing Builder for simple DTOs** — use Builder when you have 5+ fields OR complex validation logic. Use records for simple DTOs.
4. **Pattern mismatch** — don't use Observer when you need synchronous, ordered processing. Don't use Strategy when there's only one algorithm.

---

## Interview Questions

**Q1:** Explain SOLID with an example from a banking system.
- See examples above. Focus on SRP and OCP — most common in interviews.

**Q2:** What is the Strategy pattern? Give a real-world example.
- Define a family of algorithms, encapsulate each, make them interchangeable.
- Example: fee calculation in banking — FlatFee, PercentageFee, TieredFee strategies.

**Q3:** What is the Builder pattern and when do you use it?
- Separates object construction from representation. Use when object has many optional fields or complex validation.
- Enforces immutability (private constructor + final fields).

**Q4:** What's the difference between Factory Method and Abstract Factory?
- Factory Method: creates one product type via subclass specialisation.
- Abstract Factory: creates families of related products (e.g., SQLFactory creates SQLConnection + SQLCommand + SQLDataReader).

**Q5:** How is Spring IoC/DI an implementation of the Dependency Inversion Principle?
- Spring injects dependencies (interfaces, not implementations) at runtime.
- `@Service` classes depend on `Repository` interfaces, not concrete `JpaRepository` implementations.
- This is DIP in action — high-level modules (services) don't depend on low-level modules (specific DB implementations).

---

## Checklist — Before Moving On
- [ ] I can explain all 5 SOLID principles with banking examples
- [ ] I've implemented Strategy, Builder, Observer, and Factory patterns
- [ ] I use the Design Pattern Quick Reference table to pick the right pattern
- [ ] I can explain the difference between Decorator and Proxy
- [ ] I've used `@EventListener` for Observer pattern in Spring
