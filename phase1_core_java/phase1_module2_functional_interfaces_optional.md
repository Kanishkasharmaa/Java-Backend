# Module 1.2 — Functional Interfaces & Optional

## Overview
This module covers two closely related Java 8 pillars: the built-in **functional interfaces** (`Function`, `Predicate`, `Consumer`, `Supplier`, `BiFunction`, etc.) and the `Optional<T>` type for null-safe programming. Together they are the vocabulary of modern Java — you'll see them everywhere in Spring Boot internals, JPA callbacks, and Stream APIs. Understanding them deeply lets you compose behaviour instead of hardcoding it.

**Why it matters:** Spring Boot's dependency injection, validation, event handling, and repository patterns all use functional interfaces. `Optional` eliminates `NullPointerException` — the most common production bug in Java systems.

**Estimated time:** 5–6 hours

---

## Prerequisites
- Module 1.1 — Java 8 Streams & Lambdas ✅
- Understanding of generics at a basic level (covered more deeply in Module 1.3)

---

## Learning Objectives
By the end of this module, you will be able to:
- Use all built-in `java.util.function` interfaces correctly
- Compose functions and predicates using `andThen`, `compose`, `and`, `or`, `negate`
- Write your own functional interfaces with `@FunctionalInterface`
- Use `Optional` to eliminate null checks across your codebase
- Distinguish between `map`, `flatMap`, `filter`, and `orElse`/`orElseGet` on `Optional`

---

## Core Concepts

### Concept 1 — The Four Core Functional Interfaces

Java's `java.util.function` package provides ready-made functional interfaces for every common pattern. You don't need to define your own for the common cases.

```java
import java.util.function.*;

public class FunctionalInterfaceDemo {
    public static void main(String[] args) {

        // 1. Function<T, R> — takes T, returns R
        Function<String, Integer> strLength = String::length;
        System.out.println(strLength.apply("hello")); // 5

        // 2. Predicate<T> — takes T, returns boolean
        Predicate<Integer> isPositive = n -> n > 0;
        System.out.println(isPositive.test(-3)); // false

        // 3. Consumer<T> — takes T, returns void (side effect)
        Consumer<String> logger = msg -> System.out.println("[LOG] " + msg);
        logger.accept("Transaction processed"); // [LOG] Transaction processed

        // 4. Supplier<T> — takes nothing, returns T (lazy factory)
        Supplier<String> defaultCurrency = () -> "USD";
        System.out.println(defaultCurrency.get()); // USD
    }
}
```

**Memory trick:**
| Interface | Input | Output | Think of it as... |
|-----------|-------|--------|-------------------|
| `Function<T,R>` | T | R | A transformer |
| `Predicate<T>` | T | boolean | A test / filter |
| `Consumer<T>` | T | void | An action |
| `Supplier<T>` | none | T | A factory |

---

### Concept 2 — Bi-variants and Primitive Specialisations

```java
// BiFunction<T, U, R> — two inputs, one output
BiFunction<String, Double, String> formatAmount =
    (currency, amount) -> currency + " " + String.format("%.2f", amount);
System.out.println(formatAmount.apply("USD", 1234.5)); // USD 1234.50

// BiPredicate<T, U> — two inputs, boolean output
BiPredicate<String, Integer> exceedsLimit =
    (accountType, amount) -> "SAVINGS".equals(accountType) && amount > 50000;

// BiConsumer<T, U> — two inputs, void
BiConsumer<String, Double> auditLog =
    (txnId, amount) -> System.out.println("Audit: " + txnId + " for " + amount);

// UnaryOperator<T> — Function<T, T> (same type in and out)
UnaryOperator<String> toUpperCase = String::toUpperCase;

// BinaryOperator<T> — BiFunction<T, T, T>
BinaryOperator<Integer> max = (a, b) -> a > b ? a : b;

// Primitive specialisations (avoid boxing)
IntFunction<String>  intToString = i -> "TXN-" + i;
ToIntFunction<String> stringLen  = String::length;
IntUnaryOperator     doubleIt    = i -> i * 2;
```

---

### Concept 3 — Composing Functions

This is where functional interfaces become genuinely powerful — you can build complex behaviours by composing simple ones.

```java
import java.util.function.*;

public class FunctionComposition {
    public static void main(String[] args) {

        Function<Integer, Integer> times2  = x -> x * 2;
        Function<Integer, Integer> plus10  = x -> x + 10;

        // andThen — apply this function FIRST, then the next
        Function<Integer, Integer> times2ThenPlus10 = times2.andThen(plus10);
        System.out.println(times2ThenPlus10.apply(5)); // (5*2)+10 = 20

        // compose — apply the ARGUMENT function first, then this function
        Function<Integer, Integer> plus10ThenTimes2 = times2.compose(plus10);
        System.out.println(plus10ThenTimes2.apply(5)); // (5+10)*2 = 30

        // Chaining Predicates
        Predicate<Integer> greaterThan0   = n -> n > 0;
        Predicate<Integer> lessThan10000  = n -> n < 10000;
        Predicate<Integer> isEven         = n -> n % 2 == 0;

        // and — both must be true
        Predicate<Integer> validAmount = greaterThan0.and(lessThan10000);

        // or — at least one must be true
        Predicate<Integer> zeroOrNeg = greaterThan0.negate().or(n -> n == 0);

        // negate — inverts the predicate
        Predicate<Integer> isOdd = isEven.negate();

        System.out.println(validAmount.test(500));   // true
        System.out.println(validAmount.test(-1));    // false
        System.out.println(validAmount.test(20000)); // false
    }
}
```

**Practical banking example — composing a validation pipeline:**

```java
import java.util.function.*;
import java.util.*;

public class TransactionValidator {

    record Transaction(String id, double amount, String currency, boolean isVerified) {}

    public static void main(String[] args) {
        Predicate<Transaction> hasPositiveAmount = t -> t.amount() > 0;
        Predicate<Transaction> isSupportedCurrency = t ->
            List.of("USD", "EUR", "GBP", "KWD").contains(t.currency());
        Predicate<Transaction> isVerified = Transaction::isVerified;

        // Compose all validations
        Predicate<Transaction> isValid = hasPositiveAmount
            .and(isSupportedCurrency)
            .and(isVerified);

        Transaction t1 = new Transaction("T001", 500, "USD", true);
        Transaction t2 = new Transaction("T002", -100, "USD", true);
        Transaction t3 = new Transaction("T003", 200, "XYZ", true);

        System.out.println(isValid.test(t1)); // true
        System.out.println(isValid.test(t2)); // false (negative amount)
        System.out.println(isValid.test(t3)); // false (unsupported currency)
    }
}
```

---

### Concept 4 — Writing Your Own Functional Interface

Use `@FunctionalInterface` to define domain-specific function types:

```java
@FunctionalInterface
public interface TransactionProcessor<T, R> {
    R process(T transaction) throws Exception; // custom checked exception handling

    // Default methods are allowed
    default TransactionProcessor<T, R> andLog(String message) {
        return (t) -> {
            System.out.println("[Processing] " + message);
            return this.process(t);
        };
    }
}

// Usage:
TransactionProcessor<String, Double> fxConverter =
    txn -> Double.parseDouble(txn.split(":")[1]) * 1.13; // USD to EUR

TransactionProcessor<String, Double> withLogging =
    fxConverter.andLog("FX Conversion");

System.out.println(withLogging.process("T001:1000")); // 1130.0
```

---

### Concept 5 — The Problem with null

Before `Optional`, Java code was littered with null checks:

```java
// ❌ Old approach — every call needs a null check
public String getAccountCurrency(String accountId) {
    Account account = accountRepository.findById(accountId);
    if (account == null) return "USD"; // default
    AccountDetails details = account.getDetails();
    if (details == null) return "USD";
    return details.getCurrency();
}
```

This is error-prone — miss one null check and you get `NullPointerException` in production.

---

### Concept 6 — Optional<T> Basics

`Optional<T>` is a container that either holds a value or is empty. It forces you to handle the "no value" case explicitly.

```java
import java.util.Optional;

public class OptionalBasics {
    public static void main(String[] args) {

        // Creating Optional
        Optional<String> present = Optional.of("USD");          // value must be non-null
        Optional<String> empty   = Optional.empty();            // explicitly empty
        Optional<String> maybe   = Optional.ofNullable(null);   // null → empty

        // Checking and getting
        System.out.println(present.isPresent()); // true
        System.out.println(empty.isEmpty());     // true (Java 11+)
        System.out.println(present.get());       // USD (throws if empty — avoid this!)

        // Safe access
        String currency = present.orElse("EUR");            // value or default
        String fromSupplier = empty.orElseGet(() -> "GBP"); // lazy default
        String thrown = empty.orElseThrow(
            () -> new IllegalStateException("No currency found")); // throw if empty
    }
}
```

---

### Concept 7 — Optional as a Pipeline

The real power of `Optional` is chaining operations without null checks:

```java
import java.util.Optional;

public class OptionalPipeline {

    record Account(String id, String currency, Double creditLimit) {}

    public static void main(String[] args) {
        Optional<Account> account = Optional.of(
            new Account("ACC001", "USD", 50000.0)
        );

        // map — transform if present
        Optional<String> currency = account.map(Account::currency);
        System.out.println(currency.orElse("USD")); // USD

        // map chain — each returns Optional
        String upper = account
            .map(Account::currency)
            .map(String::toUpperCase)
            .orElse("UNKNOWN");
        System.out.println(upper); // USD

        // filter — keep only if predicate passes
        Optional<Account> highValueAccount = account
            .filter(acc -> acc.creditLimit() != null && acc.creditLimit() > 10000);
        System.out.println(highValueAccount.isPresent()); // true

        // flatMap — when the mapper itself returns Optional
        Optional<Double> limit = account.flatMap(acc -> Optional.ofNullable(acc.creditLimit()));
        System.out.println(limit.orElse(0.0)); // 50000.0

        // ifPresent — execute if value exists
        account.ifPresent(acc -> System.out.println("Processing: " + acc.id()));

        // ifPresentOrElse (Java 9+) — handle both cases
        account.ifPresentOrElse(
            acc -> System.out.println("Found: " + acc.id()),
            ()  -> System.out.println("Account not found")
        );
    }
}
```

**Key distinction — `map` vs `flatMap` on Optional:**
```java
// map wraps the result in Optional automatically:
Optional<Optional<String>> nested = Optional.of("hello").map(s -> Optional.of(s.toUpperCase()));

// flatMap unwraps the inner Optional:
Optional<String> flat = Optional.of("hello").flatMap(s -> Optional.of(s.toUpperCase()));
```

---

### Concept 8 — Optional Best Practices

```java
// ✅ DO: Use Optional as method return type when value may be absent
public Optional<Account> findAccount(String id) {
    // ...
}

// ✅ DO: Chain operations
findAccount("ACC001")
    .map(Account::currency)
    .orElse("USD");

// ❌ DON'T: Use Optional as a field type — wastes memory
public class Account {
    private Optional<String> currency; // wrong! just use String with @Nullable
}

// ❌ DON'T: Use Optional in collections
List<Optional<Account>> accounts; // wrong! use List<Account> and filter nulls

// ❌ DON'T: Call get() without isPresent()
Optional<Account> account = findAccount("INVALID");
account.get(); // throws NoSuchElementException — defeats the purpose!

// ✅ DO: Use orElseThrow for expected-present cases
Account account = findAccount("ACC001")
    .orElseThrow(() -> new AccountNotFoundException("ACC001"));
```

---

## Banking Domain Connection

In a Deutsche Bank backend system, accounts, transactions, and customer records may or may not exist. `Optional` and functional interfaces let you express this cleanly:

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class AccountService {

    record Account(String id, String holderId, String type, Double balance) {}

    // Repository returns Optional — account may not exist
    private static Optional<Account> findAccount(String id, List<Account> accounts) {
        return accounts.stream().filter(a -> a.id().equals(id)).findFirst();
    }

    // Function composition for account transformation
    private static final Function<Account, String> formatBalance =
        acc -> String.format("%s: %.2f USD", acc.id(), acc.balance());

    // Predicate for business rule
    private static final Predicate<Account> isEligibleForOverdraft =
        acc -> "CURRENT".equals(acc.type()) && acc.balance() > -5000;

    public static void main(String[] args) {
        List<Account> accounts = List.of(
            new Account("ACC001", "C001", "SAVINGS", 12500.0),
            new Account("ACC002", "C001", "CURRENT", -1200.0),
            new Account("ACC003", "C002", "SAVINGS", 500.0)
        );

        // Safe lookup with fallback
        String balance = findAccount("ACC001", accounts)
            .map(formatBalance)
            .orElse("Account not found");
        System.out.println(balance); // ACC001: 12500.00 USD

        // Check overdraft eligibility — chain predicates
        findAccount("ACC002", accounts)
            .filter(isEligibleForOverdraft)
            .ifPresentOrElse(
                acc -> System.out.println(acc.id() + " eligible for overdraft"),
                ()  -> System.out.println("Not eligible or account not found")
            );

        // Aggregate with functional interface
        BiFunction<List<Account>, Predicate<Account>, Double> totalBalance =
            (list, pred) -> list.stream()
                .filter(pred)
                .mapToDouble(Account::balance)
                .sum();

        double savingsTotal = totalBalance.apply(accounts, acc -> "SAVINGS".equals(acc.type()));
        System.out.println("Total savings: " + savingsTotal); // 13000.0
    }
}
```

---

## Hands-On Exercises

### Exercise 1 — Function Composition (Easy)
**Problem:** Create three `Function<Double, Double>` objects: one that deducts 2% transfer fee, one that applies 18% GST on the fee, one that rounds to 2 decimal places. Chain them into a single function and apply it to a list of amounts.

```java
List<Double> amounts = List.of(1000.0, 2500.0, 750.0, 10000.0);
// Your code — produce final amounts after fee + GST + rounding
```

**Hints:** `andThen` chaining, `Math.round`, remember order matters

---

### Exercise 2 — Predicate Builder (Medium)
**Problem:** Write a `TransactionFilter` class that builds a composite `Predicate<Transaction>` from individual rules using `and` / `or`:
- Amount between min and max
- Currency is allowed (whitelist)
- Transaction is not marked as fraudulent

```java
// Starter
record Transaction(String id, double amount, String currency, boolean isFraudulent) {}

// Build: Predicate<Transaction> isValidForProcessing = ???
// Test it with a list of mixed transactions
```

---

### Exercise 3 — Optional Chain (Medium)
**Problem:** Given a chain of methods — `findCustomer(id)` → `getAccount(customer)` → `getCreditCard(account)` — each returning `Optional`, chain them without any null checks to get the credit card number, defaulting to `"NO_CARD"` if any step returns empty.

```java
// Each method signature:
Optional<Customer> findCustomer(String id) { ... }
Optional<Account>  getAccount(Customer c)  { ... }
Optional<String>   getCreditCard(Account a){ ... }

// Your chain — one expression, no if-statements
```

---

### Exercise 4 — Custom Functional Interface (Hard)
**Problem:** Define a `@FunctionalInterface` called `RiskEvaluator<T>` that takes a transaction and returns a `RiskLevel` enum (LOW, MEDIUM, HIGH). Write three implementations as lambdas (by amount, by currency, by account age) and compose them with an `and` combinator you write yourself.

---

### Exercise 5 — Supplier for Lazy Initialisation (Hard)
**Problem:** You have an expensive `FxRateService` that fetches exchange rates. Use `Supplier<Map<String, Double>>` and `Supplier` memoization (compute once, cache) to avoid calling it multiple times.

```java
// Hint: Write a static method: static <T> Supplier<T> memoize(Supplier<T> supplier)
```

---

## Common Mistakes to Avoid

1. **Calling `Optional.get()` without checking** — defeats the purpose. Always use `orElse`, `orElseGet`, or `orElseThrow`.

2. **Using Optional fields in entities/DTOs** — Optional is not `Serializable` in all contexts and adds memory overhead. Use `@Nullable` annotations instead for fields.

3. **Forgetting `flatMap` when your mapper returns Optional** — leads to `Optional<Optional<T>>` which you then `.get()` the wrong way.

4. **Not using `orElseGet` over `orElse` for expensive defaults:**
   ```java
   // orElse ALWAYS evaluates the default, even if value is present
   account.orElse(expensiveOperation()); // BAD if present
   // orElseGet is lazy — only called if Optional is empty
   account.orElseGet(() -> expensiveOperation()); // GOOD
   ```

5. **Writing functional interfaces that don't handle checked exceptions** — standard interfaces don't declare throws. You need wrapper utilities or custom `@FunctionalInterface` that declares the exception.

---

## Interview Questions

**Q1: What makes an interface a "functional interface"?**
- Exactly one abstract method (SAM — Single Abstract Method)
- Can have default and static methods
- `@FunctionalInterface` annotation is optional but recommended — it causes a compile error if violated

**Q2: What is the difference between `Function.andThen` and `Function.compose`?**
- `f.andThen(g)` → `g(f(x))` — f first, then g
- `f.compose(g)` → `f(g(x))` — g first, then f
- Think of `andThen` as pipe operator: input → f → g → output

**Q3: Why was Optional introduced? What problem does it solve?**
- Eliminates the root cause of NullPointerException — the billion-dollar mistake
- Forces the caller to explicitly handle the absence of a value
- Makes API contracts clearer — if you return Optional, the caller knows the value may not be present

**Q4: What is the difference between `Optional.map` and `Optional.flatMap`?**
- `map` wraps the result in Optional (gives `Optional<Optional<T>>` if mapper returns Optional)
- `flatMap` expects the mapper to return Optional and unwraps the nesting
- Rule of thumb: if the mapper returns `Optional<R>`, use `flatMap`; otherwise use `map`

**Q5: What is the difference between `orElse` and `orElseGet`?**
- `orElse(T defaultValue)` — the default is always evaluated
- `orElseGet(Supplier<T> supplier)` — the supplier is only called if Optional is empty
- Performance implication: for expensive defaults, always use `orElseGet`

**Q6: Can you put Optional in a collection? Should you?**
- You can, but you shouldn't
- Instead: filter nulls before putting in collection, use `Stream.ofNullable` in Java 9+

**Q7: How do Predicate.and(), Predicate.or(), and Predicate.negate() work?**
- These are default methods on `Predicate<T>` for composing predicates logically
- `p1.and(p2)` → both must return true (short-circuits on first false)
- `p1.or(p2)` → at least one returns true (short-circuits on first true)
- `p.negate()` → inverts the result

---

## Further Reading
1. **Baeldung** — [Java Optional Guide](https://www.baeldung.com/java-optional) — thorough, with gotchas
2. **Baeldung** — [Functional Interfaces in Java 8](https://www.baeldung.com/java-8-functional-interfaces)
3. **Java Brains** — YouTube series on Java 8 features
4. **Book** — *Modern Java in Action* — Chapter 10 (Optional) and Chapter 3 (Lambdas)
5. **Oracle Docs** — [Package java.util.function](https://docs.oracle.com/en/java/docs/api/java.base/java/util/function/package-summary.html)

---

## Checklist — Before Moving On
- [ ] I can explain all four core functional interfaces without notes
- [ ] I understand the difference between `map` and `flatMap` on Optional
- [ ] I can write function composition with `andThen` and `compose`
- [ ] I know when to use `orElseGet` vs `orElse`
- [ ] I've completed all exercises and pushed to GitHub
- [ ] I can answer all 7 interview questions confidently
