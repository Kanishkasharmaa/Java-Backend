# Module 5.8 — Low Level Design (LLD)

## Overview
LLD (Low Level Design) interviews ask you to design a class/system at code level — class relationships, interfaces, design patterns. This module covers the LLD interview approach and 5 banking-domain design problems with complete solutions.

**Estimated time:** 8–10 hours

---

## Prerequisites
- Module 5.7 — SOLID & Design Patterns ✅
- Module 1.3 — Collections & Generics ✅

---

## LLD Interview Approach (Framework)

```
Step 1: Clarify requirements (2 minutes)
  - What are the core features?
  - What are the constraints?
  - What scale?

Step 2: Identify entities and responsibilities (3 minutes)
  - What are the nouns? (Account, Transaction, Customer)
  - What are the verbs? (open, close, transfer, calculate)

Step 3: Design interfaces and class hierarchy (10 minutes)
  - What interfaces do you need?
  - Inheritance vs composition?
  - Apply SOLID

Step 4: Code the core classes (20 minutes)
  - Write real Java code
  - Focus on the most interesting parts

Step 5: Discuss extensions and trade-offs (5 minutes)
  - How would you add X?
  - What are the limitations?
```

---

## LLD Problem 1 — Design a Banking System

**Requirements:**
- Customers can have multiple accounts (Savings, Current, Fixed Deposit)
- Each account type has different interest calculations
- Customers can transfer money between accounts
- All transactions are logged in an audit trail

```java
// ── Interfaces ────────────────────────────────────────────
public interface Account {
    String getAccountNumber();
    BigDecimal getBalance();
    void credit(BigDecimal amount);
    void debit(BigDecimal amount) throws InsufficientFundsException;
    BigDecimal calculateInterest();
    String getAccountType();
}

// ── Abstract Base (Template Method pattern) ───────────────
public abstract class AbstractAccount implements Account {
    protected final String accountNumber;
    protected BigDecimal balance;
    protected final String currency;
    protected final String holderId;
    protected AccountStatus status;

    protected AbstractAccount(String accountNumber, String holderId, String currency) {
        this.accountNumber = accountNumber;
        this.holderId      = holderId;
        this.currency      = currency;
        this.balance       = BigDecimal.ZERO;
        this.status        = AccountStatus.ACTIVE;
    }

    @Override
    public void credit(BigDecimal amount) {
        validateAmount(amount);
        this.balance = this.balance.add(amount);
    }

    @Override
    public void debit(BigDecimal amount) throws InsufficientFundsException {
        validateAmount(amount);
        if (balance.compareTo(amount) < 0)
            throw new InsufficientFundsException(accountNumber, balance, amount);
        this.balance = this.balance.subtract(amount);
    }

    private void validateAmount(BigDecimal amount) {
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0)
            throw new IllegalArgumentException("Amount must be positive: " + amount);
    }

    // Template method: each subclass implements interest calculation
    @Override public abstract BigDecimal calculateInterest();
    @Override public String getAccountNumber() { return accountNumber; }
    @Override public BigDecimal getBalance()   { return balance; }
}

// ── Concrete Accounts ─────────────────────────────────────
public class SavingsAccount extends AbstractAccount {
    private static final BigDecimal INTEREST_RATE = BigDecimal.valueOf(0.035); // 3.5%

    public SavingsAccount(String num, String holderId, String currency) {
        super(num, holderId, currency);
    }

    @Override public String getAccountType() { return "SAVINGS"; }

    @Override
    public BigDecimal calculateInterest() {
        return balance.multiply(INTEREST_RATE).divide(BigDecimal.valueOf(12),
            2, RoundingMode.HALF_UP); // monthly
    }
}

public class FixedDepositAccount extends AbstractAccount {
    private final BigDecimal interestRate;
    private final LocalDate maturityDate;

    public FixedDepositAccount(String num, String holderId, String currency,
                                BigDecimal rate, LocalDate maturityDate) {
        super(num, holderId, currency);
        this.interestRate = rate;
        this.maturityDate = maturityDate;
    }

    @Override public String getAccountType() { return "FIXED_DEPOSIT"; }

    @Override
    public void debit(BigDecimal amount) throws InsufficientFundsException {
        if (LocalDate.now().isBefore(maturityDate))
            throw new PrematureWithdrawalException(accountNumber, maturityDate);
        super.debit(amount);
    }

    @Override
    public BigDecimal calculateInterest() {
        return balance.multiply(interestRate);
    }
}

// ── Transfer Service ──────────────────────────────────────
public class TransferService {
    private final AccountRepository accountRepository;
    private final AuditLog auditLog;

    public TransferResult transfer(String fromNumber, String toNumber, BigDecimal amount) {
        Account from = accountRepository.findByNumber(fromNumber)
            .orElseThrow(() -> new AccountNotFoundException(fromNumber));
        Account to   = accountRepository.findByNumber(toNumber)
            .orElseThrow(() -> new AccountNotFoundException(toNumber));

        synchronized (getLock(fromNumber, toNumber)) { // prevent race conditions
            from.debit(amount);
            to.credit(amount);
            accountRepository.save(from);
            accountRepository.save(to);

            String txnId = UUID.randomUUID().toString();
            auditLog.record(txnId, fromNumber, toNumber, amount);
            return new TransferResult(txnId, TransferStatus.COMPLETED);
        }
    }

    // Consistent lock ordering prevents deadlock
    private Object getLock(String a, String b) {
        return a.compareTo(b) < 0
            ? new Object[] {a.intern(), b.intern()}
            : new Object[] {b.intern(), a.intern()};
    }
}
```

---

## LLD Problem 2 — Design an ATM

```java
public interface ATMState {
    void insertCard(ATM atm);
    void enterPin(ATM atm, int pin);
    void selectAmount(ATM atm, BigDecimal amount);
    void dispense(ATM atm);
    void ejectCard(ATM atm);
}

// State Machine: IdleState → CardInsertedState → PinVerifiedState → DispensingState → IdleState
public class IdleState implements ATMState {
    @Override public void insertCard(ATM atm) {
        System.out.println("Card inserted. Please enter PIN.");
        atm.setState(atm.getCardInsertedState());
    }
    @Override public void enterPin(ATM atm, int pin) {
        System.out.println("Please insert card first.");
    }
    // ... other methods throw appropriate errors
}

public class ATM {
    private ATMState currentState;
    private ATMState idleState;
    private ATMState cardInsertedState;
    // ... other states

    private Card currentCard;
    private BigDecimal withdrawalAmount;
    private CashDispenser cashDispenser;
    private CardReader cardReader;

    public ATM(int initialCash) {
        idleState        = new IdleState();
        cardInsertedState = new CardInsertedState();
        // ... initialise all states
        currentState     = idleState; // start in idle
        cashDispenser    = new CashDispenser(initialCash);
    }

    public void insertCard(Card card) {
        this.currentCard = card;
        currentState.insertCard(this);
    }
    // ... delegate all operations to currentState
}
```

---

## LLD Problem 3 — Design a Rate Limiter

```java
public interface RateLimiter {
    boolean isAllowed(String userId);
}

// Token Bucket Algorithm
public class TokenBucketRateLimiter implements RateLimiter {

    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();
    private final int maxTokens;
    private final int refillRate; // tokens per second

    public TokenBucketRateLimiter(int maxTokens, int refillRate) {
        this.maxTokens  = maxTokens;
        this.refillRate = refillRate;
    }

    @Override
    public synchronized boolean isAllowed(String userId) {
        Bucket bucket = buckets.computeIfAbsent(userId,
            k -> new Bucket(maxTokens, Instant.now()));

        bucket.refill(refillRate, maxTokens);

        if (bucket.getTokens() > 0) {
            bucket.consume();
            return true;
        }
        return false; // rate limited
    }

    private static class Bucket {
        private int tokens;
        private Instant lastRefilled;

        Bucket(int tokens, Instant now) { this.tokens = tokens; this.lastRefilled = now; }

        void refill(int rate, int max) {
            long seconds = Duration.between(lastRefilled, Instant.now()).toSeconds();
            tokens = Math.min(max, tokens + (int)(seconds * rate));
            if (seconds > 0) lastRefilled = Instant.now();
        }

        int getTokens() { return tokens; }
        void consume()  { tokens--; }
    }
}
```

---

## LLD Problem 4 — Design an Audit Logger

```java
public interface AuditLogger {
    void log(AuditEvent event);
}

public record AuditEvent(
    String eventId,
    String entityType,
    String entityId,
    String action,
    String performedBy,
    Object oldValue,
    Object newValue,
    LocalDateTime timestamp
) {
    public static AuditEvent of(String entityType, String entityId, String action,
                                 Object old, Object newVal, String performer) {
        return new AuditEvent(UUID.randomUUID().toString(), entityType, entityId,
            action, performer, old, newVal, LocalDateTime.now());
    }
}

// Async logger — don't block the business operation
@Service
public class AsyncDatabaseAuditLogger implements AuditLogger {

    private final BlockingQueue<AuditEvent> queue = new LinkedBlockingQueue<>(10000);
    private final AuditRepository repository;

    @PostConstruct
    public void startWorker() {
        Thread worker = new Thread(() -> {
            while (!Thread.currentThread().isInterrupted()) {
                try {
                    AuditEvent event = queue.poll(1, TimeUnit.SECONDS);
                    if (event != null) repository.save(toEntity(event));
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        });
        worker.setDaemon(true);
        worker.start();
    }

    @Override
    public void log(AuditEvent event) {
        if (!queue.offer(event)) {
            // Queue full — fallback: log to emergency log file
            emergencyLogger.warn("Audit queue full! Event lost: {}", event.eventId());
        }
    }
}
```

---

## Interview Questions

**Q1:** How do you handle concurrent transfers to/from the same account?
- Use synchronized blocks with consistent lock ordering (sort account IDs alphabetically before locking)
- Or use database-level locking (SELECT FOR UPDATE, optimistic locking with @Version)

**Q2:** What design pattern did you use for ATM state management?
- State Pattern — each state encapsulates the behaviour for that state. ATM delegates all operations to the current state object.

**Q3:** How would you extend the banking system to support multi-currency accounts?
- Add `currency` field to Account and Transaction
- Add FxRateService dependency to TransferService for cross-currency conversions
- Validate that transfer amounts are in a supported currency

**Q4:** How does your Token Bucket rate limiter handle distributed systems (multiple servers)?
- The in-memory implementation only works on a single node
- For distributed: use Redis atomic operations (INCR + EXPIRE) or a distributed library like Bucket4j with Redis backend

---

## Checklist — Before Moving On
- [ ] I've implemented all 4 LLD problems (banking, ATM, rate limiter, audit logger)
- [ ] I can explain the design choices I made
- [ ] I know the LLD interview framework (5 steps)
- [ ] I can identify which design pattern I used in each solution
