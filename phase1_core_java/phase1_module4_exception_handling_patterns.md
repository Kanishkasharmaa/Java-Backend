# Module 1.4 — Exception Handling Patterns

## Overview
You've handled exceptions in test automation — wrapping driver calls in try-catch, asserting that exceptions are thrown. But production backend code treats exceptions as a fundamental architectural concern. This module teaches you the difference between checked and unchecked exceptions, how to design exception hierarchies, how to use multi-catch and try-with-resources properly, and the patterns that senior engineers use to propagate and handle errors cleanly in service layers.

**Why it matters:** In a Spring Boot application, exception handling determines whether your API returns a clean `{"error": "Account not found", "code": 404}` or a stack trace leak. You'll use `@ControllerAdvice` in Phase 3 — but first you need to own the core concept.

**Estimated time:** 4–5 hours

---

## Prerequisites
- Java basics — try/catch/finally ✅
- Module 1.1–1.3 concepts helpful but not required

---

## Learning Objectives
By the end of this module, you will be able to:
- Distinguish checked vs unchecked exceptions and choose the right type for each scenario
- Design a domain exception hierarchy for a banking system
- Use try-with-resources for clean resource management
- Apply multi-catch, exception chaining, and re-throwing patterns
- Understand when NOT to catch exceptions

---

## Core Concepts

### Concept 1 — Checked vs Unchecked Exceptions

```
Throwable
├── Error           — JVM-level, do NOT catch (OutOfMemoryError, StackOverflowError)
└── Exception
    ├── RuntimeException  — UNCHECKED: compiler doesn't force you to handle
    │     ├── NullPointerException
    │     ├── IllegalArgumentException
    │     ├── IllegalStateException
    │     ├── ArithmeticException
    │     └── IndexOutOfBoundsException
    └── (everything else) — CHECKED: compiler forces you to handle or declare
          ├── IOException
          ├── SQLException
          └── FileNotFoundException
```

**The key debate — checked vs unchecked:**

```java
// CHECKED — callers MUST handle or declare
public class FileParser {
    public String readFile(String path) throws IOException { // caller must handle
        return Files.readString(Path.of(path)); // IOException is checked
    }
}

// UNCHECKED — callers can handle but don't have to
public class AccountService {
    public Account findAccount(String id) { // no throws declaration needed
        if (id == null) throw new IllegalArgumentException("Account ID cannot be null");
        // ...
    }
}
```

**Modern best practice (and Spring's approach):** Prefer unchecked exceptions for application-level errors. Wrap checked exceptions (like `SQLException`) in unchecked equivalents so service layers stay clean.

---

### Concept 2 — Building a Domain Exception Hierarchy

Don't just throw `RuntimeException` — create a meaningful hierarchy for your domain:

```java
// Base exception for all banking domain errors
public class BankingException extends RuntimeException {
    private final String errorCode;

    public BankingException(String message, String errorCode) {
        super(message);
        this.errorCode = errorCode;
    }

    public BankingException(String message, String errorCode, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() { return errorCode; }
}

// Specific exceptions — each maps to an HTTP status code in the API layer
public class AccountNotFoundException extends BankingException {
    public AccountNotFoundException(String accountId) {
        super("Account not found: " + accountId, "ACCOUNT_NOT_FOUND");
    }
}

public class InsufficientFundsException extends BankingException {
    private final double available;
    private final double requested;

    public InsufficientFundsException(double available, double requested) {
        super(String.format("Insufficient funds: available %.2f, requested %.2f",
            available, requested), "INSUFFICIENT_FUNDS");
        this.available = available;
        this.requested = requested;
    }

    public double getAvailable() { return available; }
    public double getRequested() { return requested; }
}

public class TransactionLimitExceededException extends BankingException {
    public TransactionLimitExceededException(double limit) {
        super("Transaction exceeds limit of " + limit, "TRANSACTION_LIMIT_EXCEEDED");
    }
}

public class DuplicateTransactionException extends BankingException {
    public DuplicateTransactionException(String transactionId) {
        super("Duplicate transaction: " + transactionId, "DUPLICATE_TRANSACTION");
    }
}
```

---

### Concept 3 — Try-With-Resources

Any class implementing `AutoCloseable` (DB connections, file streams, HTTP clients) should be opened in try-with-resources — the resource is always closed, even if an exception is thrown.

```java
// ❌ Old way — easy to forget close, resource leak if exception thrown
Connection conn = null;
try {
    conn = dataSource.getConnection();
    // use conn...
} catch (SQLException e) {
    throw new BankingException("DB error", "DB_ERROR", e);
} finally {
    if (conn != null) {
        try { conn.close(); } catch (SQLException e) { /* swallowed! */ }
    }
}

// ✅ Try-with-resources — always closed, cleaner
try (Connection conn = dataSource.getConnection();
     PreparedStatement stmt = conn.prepareStatement("SELECT * FROM accounts WHERE id = ?")) {

    stmt.setString(1, accountId);
    ResultSet rs = stmt.executeQuery();
    // process rs...

} catch (SQLException e) {
    throw new BankingException("Failed to fetch account: " + accountId, "DB_ERROR", e);
}

// Multiple resources — closed in REVERSE order (stmt first, then conn)
// If both constructor and close throw, the close exception is SUPPRESSED
// Access suppressed exceptions:
try {
    // ...
} catch (Exception e) {
    Throwable[] suppressed = e.getSuppressed();
}
```

**Custom AutoCloseable:**
```java
public class LedgerConnection implements AutoCloseable {
    private final String connectionId;

    public LedgerConnection(String connectionId) {
        this.connectionId = connectionId;
        System.out.println("Opening ledger connection: " + connectionId);
    }

    public void postEntry(String entry) {
        System.out.println("Posting: " + entry);
    }

    @Override
    public void close() {
        System.out.println("Closing ledger connection: " + connectionId);
    }
}

// Usage:
try (LedgerConnection ledger = new LedgerConnection("LC-001")) {
    ledger.postEntry("DEBIT 500 ACC001");
} // automatically closed here
```

---

### Concept 4 — Multi-Catch and Exception Chaining

```java
// Multi-catch — handle multiple exception types with one block
public void processTransaction(String txnData) {
    try {
        Transaction txn = parse(txnData);          // throws ParseException
        validate(txn);                              // throws ValidationException
        ledger.post(txn);                           // throws IOException
    } catch (ParseException | ValidationException e) {
        // Handle input errors the same way
        throw new BankingException("Invalid transaction data", "VALIDATION_ERROR", e);
    } catch (IOException e) {
        // Handle infrastructure errors differently
        throw new BankingException("Ledger unavailable", "LEDGER_ERROR", e);
    }
}

// Exception chaining — ALWAYS preserve the original cause
// BAD — loses the root cause (important for debugging!)
try {
    // some DB operation
} catch (SQLException e) {
    throw new BankingException("DB error", "DB_ERROR"); // cause is lost!
}

// GOOD — chain the cause
try {
    // some DB operation
} catch (SQLException e) {
    throw new BankingException("DB error", "DB_ERROR", e); // cause preserved ✅
}
```

---

### Concept 5 — When NOT to Catch Exceptions

This is the number one mistake junior developers make:

```java
// ❌ Swallowing exceptions — the worst thing you can do
try {
    processPayment(txn);
} catch (Exception e) {
    // Nothing! Transaction silently failed, customer doesn't know
}

// ❌ Catching and logging only — still problematic
try {
    processPayment(txn);
} catch (Exception e) {
    logger.error("Error", e); // Log but swallow — calling code thinks it succeeded!
}

// ✅ If you catch, you must do something meaningful:
// 1. Re-throw as domain exception
// 2. Return fallback value (must be documented)
// 3. Log AND re-throw
// 4. Compensate (rollback, alert, DLQ)

// ✅ Correct approach
try {
    processPayment(txn);
} catch (BankingException e) {
    throw e; // let it propagate — you have a global handler
} catch (Exception e) {
    logger.error("Unexpected error processing transaction: {}", txn.getId(), e);
    throw new BankingException("Payment processing failed", "PAYMENT_ERROR", e);
}
```

---

### Concept 6 — The Exception Handling Pattern for Service Layer

```java
import java.util.Optional;

public class AccountService {

    private final AccountRepository repo;
    private final AuditLogger audit;

    // Pattern 1: Return Optional for "not found" (not an exception)
    public Optional<Account> findAccount(String id) {
        return repo.findById(id); // repo returns Optional<Account>
    }

    // Pattern 2: Throw specific exception when account MUST exist
    public Account getAccount(String id) {
        return repo.findById(id)
            .orElseThrow(() -> new AccountNotFoundException(id));
    }

    // Pattern 3: Validate before operating, throw business exception
    public void debit(String accountId, double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive: " + amount);
        }

        Account account = getAccount(accountId); // throws AccountNotFoundException if absent

        if (account.getBalance() < amount) {
            throw new InsufficientFundsException(account.getBalance(), amount);
        }

        try {
            account.debit(amount);
            repo.save(account);
            audit.log(accountId, "DEBIT", amount);
        } catch (Exception e) {
            // Infrastructure errors — wrap and rethrow
            throw new BankingException("Debit operation failed", "DEBIT_FAILED", e);
        }
    }

    // Pattern 4: Collect multiple validation errors
    public void validateTransfer(String fromId, String toId, double amount) {
        List<String> errors = new ArrayList<>();

        if (fromId == null || fromId.isBlank()) errors.add("From account ID is required");
        if (toId == null || toId.isBlank())     errors.add("To account ID is required");
        if (amount <= 0)                         errors.add("Amount must be positive");
        if (fromId != null && fromId.equals(toId)) errors.add("Cannot transfer to same account");

        if (!errors.isEmpty()) {
            throw new ValidationException("Transfer validation failed", errors);
        }
    }
}
```

---

### Concept 7 — finally Block Nuances ⚠️ Hard

```java
// finally always runs — even after return!
public int getBalance() {
    try {
        return 100;         // value 100 is prepared to return
    } finally {
        System.out.println("finally runs!"); // this runs BEFORE the return
        // return 200;      // ⚠️ would OVERRIDE the 100 — avoid returning in finally
    }
}

// What if both try and finally throw?
public void dangerous() throws Exception {
    try {
        throw new RuntimeException("from try");
    } finally {
        throw new RuntimeException("from finally"); // SUPPRESSES the try exception!
    }
}
// The "from try" exception is completely lost. Avoid throwing in finally.

// ✅ Correct: only cleanup in finally, no throwing
public void safe(Connection conn) throws Exception {
    try {
        // work
    } finally {
        if (conn != null) conn.close(); // cleanup only
    }
}
```

---

## Banking Domain Connection

In Burgan Bank or Deutsche Bank backend systems, exceptions map directly to business outcomes:

```java
// Realistic fund transfer service
public class FundTransferService {

    public TransferResult transfer(TransferRequest request) {
        try {
            // Step 1: Validate
            validateRequest(request);

            // Step 2: Lock accounts (avoid race conditions)
            Account source = accountService.lockAndGet(request.getFromAccount());
            Account target = accountService.lockAndGet(request.getToAccount());

            try {
                // Step 3: Check business rules
                if (source.getBalance() < request.getAmount()) {
                    throw new InsufficientFundsException(
                        source.getBalance(), request.getAmount());
                }

                if (request.getAmount() > source.getDailyTransferLimit()) {
                    throw new TransactionLimitExceededException(source.getDailyTransferLimit());
                }

                // Step 4: Execute
                source.debit(request.getAmount());
                target.credit(request.getAmount());

                accountService.save(source);
                accountService.save(target);

                String txnRef = transactionLog.record(request);
                return TransferResult.success(txnRef);

            } finally {
                // Always release locks
                accountService.unlock(request.getFromAccount());
                accountService.unlock(request.getToAccount());
            }

        } catch (AccountNotFoundException e) {
            auditService.logFailure(request, "ACCOUNT_NOT_FOUND");
            throw e; // propagate — API layer will return 404
        } catch (InsufficientFundsException e) {
            auditService.logFailure(request, "INSUFFICIENT_FUNDS");
            throw e; // propagate — API layer will return 422
        } catch (BankingException e) {
            auditService.logFailure(request, e.getErrorCode());
            throw e;
        } catch (Exception e) {
            // Unexpected error — alert on-call team
            alertService.page("Unexpected transfer failure: " + request.getTransactionId(), e);
            throw new BankingException("Transfer failed unexpectedly", "SYSTEM_ERROR", e);
        }
    }
}
```

---

## Hands-On Exercises

### Exercise 1 — Exception Hierarchy (Easy)
**Problem:** Design and implement an exception hierarchy for an e-banking system with at least 6 concrete exception types (including `UserNotFoundException`, `SessionExpiredException`, `CardBlockedException`). Each should carry relevant context fields.

```java
// Starter: define BankingException as base, then create at least 6 subclasses
```

---

### Exercise 2 — Try-With-Resources (Easy/Medium)
**Problem:** Write a `CsvTransactionImporter` class that:
1. Opens a CSV file using `BufferedReader`
2. Reads each line, parses it into a `Transaction` record
3. Adds valid transactions to a list, logs invalid ones
4. Returns the list
Use try-with-resources. Don't let a bad line crash the import.

```java
// CSV format: TXN_ID,TYPE,AMOUNT,CURRENCY
// File: transactions.csv
```

---

### Exercise 3 — Service Layer Pattern (Medium)
**Problem:** Implement a `LoanService` with:
- `applyForLoan(String customerId, double amount)` — throws if customer doesn't exist, amount is negative, or customer credit score < 600
- `approveLoan(String loanId)` — throws if loan not found or already processed
- All exceptions must be chained and carry error codes

---

### Exercise 4 — Collect Multiple Errors (Medium/Hard)
**Problem:** Instead of throwing on the first validation failure, write a `ValidationResult` class that accumulates all validation errors. Implement a `BulkTransactionValidator` that validates a list of transactions and returns all errors across all transactions.

```java
// Expected output:
// ValidationResult { hasErrors=true, errors=[
//   "T002: Amount must be positive",
//   "T004: Unsupported currency: XYZ",
//   "T007: Duplicate transaction ID"
// ]}
```

---

### Exercise 5 — Retry with Exception Handling (Hard)
**Problem:** Implement a generic `RetryHandler<T>` that takes a `Supplier<T>`, maximum retries, and a list of retryable exception types. Retries on transient failures (`NetworkException`, `TimeoutException`) but immediately re-throws non-retryable ones.

```java
// RetryHandler<Account> handler = new RetryHandler<>(3, List.of(NetworkException.class));
// Account acc = handler.execute(() -> externalService.fetchAccount("ACC001"));
```

---

## Common Mistakes to Avoid

1. **Swallowing exceptions** — empty catch blocks or catch-and-log-only are production bugs waiting to happen.

2. **Catching `Exception` or `Throwable` at service level** — catches too broadly; `Error` should almost never be caught.

3. **Losing the cause** — always pass `(message, errorCode, cause)` when rethrowing. Without the cause, debugging production issues is nearly impossible.

4. **Returning `null` instead of throwing** — if an account is not found, throw `AccountNotFoundException`, don't return null. Null-returning methods force callers into null-check hell.

5. **Throwing in finally blocks** — suppresses the original exception. Finals should only do cleanup.

---

## Interview Questions

**Q1: What is the difference between checked and unchecked exceptions?**
- Checked: must be declared (`throws`) or caught at compile time (IOException, SQLException)
- Unchecked (RuntimeException): compiler doesn't enforce handling; used for programming errors
- Modern preference: unchecked for application errors; wrap checked in unchecked at boundaries

**Q2: What is exception chaining and why is it important?**
- Passing the original exception as the `cause` when rethrowing
- Preserves the root cause in the stack trace
- `new CustomException("message", originalCause)` → call `getCause()` to unwrap

**Q3: How does try-with-resources work? What is AutoCloseable?**
- `AutoCloseable` has one method: `close() throws Exception`
- Resources declared in try() are guaranteed to be closed in reverse declaration order
- Close exceptions are suppressed (accessible via `getSuppressed()`) if a body exception occurs

**Q4: When should you use checked vs unchecked exceptions?**
- Checked: when the caller can reasonably recover (file not found, network timeout)
- Unchecked: for programming errors (null args, illegal state) or when recovery is impossible
- In Spring Boot, use unchecked — Spring's exception handler (@ControllerAdvice) catches them

**Q5: What happens if both try and finally throw?**
- The finally exception overwrites the try exception
- The original exception is lost — this is a subtle bug
- Solution: don't throw from finally; or use try-with-resources which suppresses close() exceptions

**Q6: What is the best way to handle exceptions in a service layer?**
- Validate inputs early, throw specific domain exceptions
- Wrap infrastructure exceptions (SQL, IO) in domain exceptions, preserving cause
- Don't catch exceptions you can't handle meaningfully
- Let a global handler (@ControllerAdvice) translate domain exceptions to HTTP responses

**Q7: What is the difference between `throw` and `throws`?**
- `throw` — statement that throws an exception instance (execution stops at that point)
- `throws` — method declaration keyword listing checked exceptions a method may throw
- `throw new IllegalArgumentException("msg")` vs `public void foo() throws IOException`

---

## Further Reading
1. **Baeldung** — [Java Exception Handling](https://www.baeldung.com/java-exceptions)
2. **Book** — *Effective Java* Items 70–77 (Exceptions chapter) — read these carefully
3. **Baeldung** — [Try with Resources](https://www.baeldung.com/java-try-with-resources)
4. **Java Brains** — Exception handling series on YouTube
5. **Oracle Docs** — [Exceptions Tutorial](https://docs.oracle.com/javase/tutorial/essential/exceptions/)

---

## Checklist — Before Moving On
- [ ] I can explain checked vs unchecked and when to use each
- [ ] I've designed a domain exception hierarchy for a banking system
- [ ] I understand try-with-resources and can implement AutoCloseable
- [ ] I know what exception chaining is and always preserve causes
- [ ] I can explain what happens when both try and finally throw
- [ ] I can answer all interview questions without notes
