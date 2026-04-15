# Module 1.1 — Java 8 Streams & Lambdas

## Overview
This module takes you from writing imperative, loop-heavy Java (typical in automation scripts) to declarative, functional-style Java using Streams and Lambdas. You'll learn how to process collections elegantly, write terse pipelines, and understand why modern Java backend code looks nothing like the for-loops you wrote in Selenium helpers. This is table-stakes knowledge for any Java SDE interview.

**Why it matters:** Every Spring Boot service you'll write processes data — filtering transactions, transforming DTOs, aggregating records. Streams are how senior engineers do this cleanly and efficiently.

**Estimated time:** 8–10 hours

---

## Prerequisites
- Basic Java syntax (✅ you have this from automation)
- Familiarity with `List`, `ArrayList`, `Map` (✅ you've used these in test data setup)
- No prior functional programming needed

---

## Learning Objectives
By the end of this module, you will be able to:
- Write lambda expressions and understand how they replace anonymous inner classes
- Build multi-step Stream pipelines using `filter`, `map`, `flatMap`, `reduce`, `collect`
- Use method references effectively
- Choose the right terminal operation for a given problem
- Explain lazy evaluation and when it matters for performance

---

## Core Concepts

### Concept 1 — Lambda Expressions

A lambda is just a shorter way to write an anonymous inner class that implements a **functional interface** (an interface with exactly one abstract method).

You've actually used lambdas before — every time you wrote a Selenium `ExpectedCondition` with an anonymous class, a lambda does the same thing in one line.

```java
// ✅ You've written something like this in Selenium:
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(new ExpectedCondition<Boolean>() {
    @Override
    public Boolean apply(WebDriver d) {
        return d.findElement(By.id("loginButton")).isDisplayed();
    }
});

// With a lambda — same thing:
wait.until(d -> d.findElement(By.id("loginButton")).isDisplayed());
```

**Lambda syntax:**
```
(parameters) -> expression
(parameters) -> { statements; }
```

```java
// No parameters
Runnable r = () -> System.out.println("Running");

// One parameter (parentheses optional)
Consumer<String> print = s -> System.out.println(s);

// Multiple parameters
Comparator<Integer> comp = (a, b) -> a - b;

// With block body
Function<Integer, String> describe = (n) -> {
    if (n > 0) return "positive";
    else if (n < 0) return "negative";
    else return "zero";
};
```

---

### Concept 2 — Method References

When your lambda just calls an existing method, use a method reference — it's cleaner.

```java
// Four kinds of method references
List<String> names = List.of("Alice", "Bob", "Charlie");

// 1. Static method reference: Class::staticMethod
names.stream().map(String::valueOf).forEach(System.out::println);

// 2. Instance method of arbitrary object: Class::instanceMethod
names.stream().map(String::toUpperCase).collect(Collectors.toList());

// 3. Instance method of particular object: instance::method
String prefix = "ACCT-";
names.stream().map(prefix::concat).collect(Collectors.toList());

// 4. Constructor reference: Class::new
names.stream().map(StringBuilder::new).collect(Collectors.toList());
```

---

### Concept 3 — The Stream Pipeline

A Stream pipeline has three parts:
1. **Source** — where data comes from
2. **Intermediate operations** — lazy transformations (return a new Stream)
3. **Terminal operation** — triggers execution, returns a result

```
Source → [filter] → [map] → [sorted] → Terminal
```

```java
import java.util.*;
import java.util.stream.*;

public class StreamBasics {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Pipeline: filter evens → square them → collect to list
        List<Integer> result = numbers.stream()
            .filter(n -> n % 2 == 0)      // intermediate: lazy
            .map(n -> n * n)              // intermediate: lazy
            .collect(Collectors.toList()); // terminal: triggers execution

        System.out.println(result); // [4, 16, 36, 64, 100]
    }
}
```

**Key insight — laziness:** Nothing runs until you call a terminal operation. This means the pipeline is optimised at runtime — operations are fused together and short-circuit where possible.

---

### Concept 4 — Common Intermediate Operations

```java
List<String> transactions = List.of(
    "TXN001-DEBIT-500",
    "TXN002-CREDIT-1200",
    "TXN003-DEBIT-300",
    "TXN004-CREDIT-800",
    "TXN005-DEBIT-2000"
);

// filter — keep elements matching a predicate
List<String> debits = transactions.stream()
    .filter(t -> t.contains("DEBIT"))
    .collect(Collectors.toList());

// map — transform each element (one-to-one)
List<String> txnIds = transactions.stream()
    .map(t -> t.split("-")[0])
    .collect(Collectors.toList()); // [TXN001, TXN002, ...]

// flatMap — flatten nested collections (one-to-many)
List<List<String>> nested = List.of(
    List.of("TXN001", "TXN002"),
    List.of("TXN003", "TXN004")
);
List<String> flat = nested.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList()); // [TXN001, TXN002, TXN003, TXN004]

// distinct — remove duplicates
List<String> types = transactions.stream()
    .map(t -> t.split("-")[1])
    .distinct()
    .collect(Collectors.toList()); // [DEBIT, CREDIT]

// sorted — natural or custom order
List<String> sorted = transactions.stream()
    .sorted(Comparator.reverseOrder())
    .collect(Collectors.toList());

// limit / skip — pagination
List<String> page1 = transactions.stream()
    .skip(0).limit(2)
    .collect(Collectors.toList());

// peek — for debugging (don't use in production logic)
List<String> debugged = transactions.stream()
    .filter(t -> t.contains("CREDIT"))
    .peek(t -> System.out.println("After filter: " + t))
    .map(String::toLowerCase)
    .collect(Collectors.toList());
```

---

### Concept 5 — Terminal Operations

```java
List<Integer> amounts = List.of(500, 1200, 300, 800, 2000);

// collect — most versatile terminal op
List<Integer> list = amounts.stream().collect(Collectors.toList());
Set<Integer> set  = amounts.stream().collect(Collectors.toSet());

// count
long count = amounts.stream().filter(a -> a > 500).count(); // 2

// reduce — fold elements into a single value
int total = amounts.stream().reduce(0, Integer::sum); // 4800

// findFirst / findAny
Optional<Integer> first = amounts.stream().filter(a -> a > 1000).findFirst();

// anyMatch / allMatch / noneMatch
boolean hasLarge = amounts.stream().anyMatch(a -> a > 1500);  // true
boolean allPos   = amounts.stream().allMatch(a -> a > 0);     // true
boolean noneNeg  = amounts.stream().noneMatch(a -> a < 0);   // true

// min / max
Optional<Integer> max = amounts.stream().max(Integer::compareTo); // 2000
Optional<Integer> min = amounts.stream().min(Integer::compareTo); // 300

// forEach — terminal, side-effect
amounts.stream().forEach(System.out::println);

// toArray
Integer[] arr = amounts.stream().toArray(Integer[]::new);
```

---

### Concept 6 — Collectors Deep Dive

```java
import java.util.stream.Collectors;

// toList, toSet (already shown)

// joining — concatenate strings
List<String> names = List.of("Alice", "Bob", "Charlie");
String joined = names.stream().collect(Collectors.joining(", ", "[", "]"));
// Result: [Alice, Bob, Charlie]

// groupingBy — very powerful for reporting
List<String> transactions = List.of(
    "TXN001-DEBIT-500",
    "TXN002-CREDIT-1200",
    "TXN003-DEBIT-300"
);

Map<String, List<String>> byType = transactions.stream()
    .collect(Collectors.groupingBy(t -> t.split("-")[1]));
// {DEBIT=[TXN001-DEBIT-500, TXN003-DEBIT-300], CREDIT=[TXN002-CREDIT-1200]}

// groupingBy with downstream collector
Map<String, Long> countByType = transactions.stream()
    .collect(Collectors.groupingBy(
        t -> t.split("-")[1],
        Collectors.counting()
    ));
// {DEBIT=2, CREDIT=1}

// partitioningBy — splits into true/false groups
Map<Boolean, List<Integer>> partitioned = amounts.stream()
    .collect(Collectors.partitioningBy(a -> a > 1000));
// {false=[500, 300, 800], true=[1200, 2000]}

// toMap
Map<String, Integer> txnAmounts = transactions.stream()
    .collect(Collectors.toMap(
        t -> t.split("-")[0],     // key extractor
        t -> Integer.parseInt(t.split("-")[2]) // value extractor
    ));
// {TXN001=500, TXN002=1200, TXN003=300}

// summarizingInt — stats in one pass
IntSummaryStatistics stats = amounts.stream()
    .collect(Collectors.summarizingInt(Integer::intValue));
System.out.println(stats.getMax());   // 2000
System.out.println(stats.getAverage()); // 960.0
```

---

### Concept 7 — Primitive Streams (IntStream, LongStream, DoubleStream)

Using `Stream<Integer>` boxes every int — use primitive streams to avoid unnecessary autoboxing.

```java
// IntStream.range and rangeClosed
IntStream.range(1, 6).forEach(System.out::println); // 1 2 3 4 5
IntStream.rangeClosed(1, 5).forEach(System.out::println); // 1 2 3 4 5

// sum, average, min, max — built-in for numeric streams
int sum = IntStream.of(1, 2, 3, 4, 5).sum(); // 15
OptionalDouble avg = IntStream.of(1, 2, 3).average(); // 2.0

// mapToInt — convert Stream<T> to IntStream
List<String> words = List.of("hello", "world", "java");
int totalChars = words.stream()
    .mapToInt(String::length)
    .sum(); // 14

// boxed — convert back to Stream<Integer>
List<Integer> boxed = IntStream.range(1, 6)
    .boxed()
    .collect(Collectors.toList());
```

---

### Concept 8 — Parallel Streams

⚠️ **Hard — understand before using**

```java
// Sequential (default)
long seqCount = transactions.stream().filter(t -> t.contains("DEBIT")).count();

// Parallel — splits work across ForkJoinPool threads
long parCount = transactions.parallelStream().filter(t -> t.contains("DEBIT")).count();

// When parallel is actually useful:
// - Large datasets (100k+ elements)
// - CPU-bound operations (not I/O)
// - Stateless operations (avoid shared mutable state)

// WARNING — this is a data race:
List<Integer> unsafeList = new ArrayList<>();
IntStream.range(0, 1000).parallel().forEach(unsafeList::add); // BUG!

// Safe — use thread-safe collector instead:
List<Integer> safeList = IntStream.range(0, 1000)
    .parallel()
    .boxed()
    .collect(Collectors.toList()); // safe
```

---

## Banking Domain Connection

In a core banking system, you regularly need to:
- **Filter** transactions by type, date range, amount threshold
- **Group** transactions by account/branch for reporting
- **Aggregate** balances and statement totals
- **Transform** raw database entities to API response DTOs

Here's a realistic example — generating a transaction summary for a banking statement endpoint:

```java
import java.util.*;
import java.util.stream.*;

public class BankStatementService {

    record Transaction(String id, String type, double amount, String currency, String branchCode) {}

    public static void main(String[] args) {
        List<Transaction> transactions = List.of(
            new Transaction("T001", "DEBIT",   500.0,  "USD", "DB-LON"),
            new Transaction("T002", "CREDIT",  1200.0, "USD", "DB-LON"),
            new Transaction("T003", "DEBIT",   300.0,  "EUR", "DB-FRA"),
            new Transaction("T004", "CREDIT",  800.0,  "USD", "DB-LON"),
            new Transaction("T005", "DEBIT",   2000.0, "EUR", "DB-FRA")
        );

        // 1. Total debits in USD
        double totalUsdDebits = transactions.stream()
            .filter(t -> "DEBIT".equals(t.type()) && "USD".equals(t.currency()))
            .mapToDouble(Transaction::amount)
            .sum();
        System.out.println("Total USD Debits: " + totalUsdDebits); // 500.0

        // 2. Group by branch with total volume
        Map<String, Double> volumeByBranch = transactions.stream()
            .collect(Collectors.groupingBy(
                Transaction::branchCode,
                Collectors.summingDouble(Transaction::amount)
            ));
        System.out.println("Volume by branch: " + volumeByBranch);

        // 3. Top 3 highest transactions
        List<Transaction> top3 = transactions.stream()
            .sorted(Comparator.comparingDouble(Transaction::amount).reversed())
            .limit(3)
            .collect(Collectors.toList());
        top3.forEach(t -> System.out.println(t.id() + " → " + t.amount()));

        // 4. Transaction IDs for all EUR credits (for reconciliation report)
        List<String> eurCreditIds = transactions.stream()
            .filter(t -> "CREDIT".equals(t.type()) && "EUR".equals(t.currency()))
            .map(Transaction::id)
            .collect(Collectors.toList());
        System.out.println("EUR Credits: " + eurCreditIds); // []
    }
}
```

This is exactly what a Deutsche Bank backend service might do when serving a `/accounts/{id}/statement` endpoint.

---

## Hands-On Exercises

### Exercise 1 — Basic Pipeline (Easy)
**Problem:** Given a list of employee salaries as integers, write a Stream pipeline to:
1. Filter those above 50,000
2. Multiply each by 1.10 (10% raise)
3. Collect into a sorted list

```java
// Starter
List<Integer> salaries = List.of(40000, 55000, 72000, 48000, 90000, 31000);
// Your code here
```

**Expected output:** `[60500.0, 79200.0, 99000.0]`  
**Hints:** `filter` → `map` → `sorted` → `collect`

---

### Exercise 2 — GroupingBy (Medium)
**Problem:** You have a list of bank transactions as strings in the format `"TXN_ID:TYPE:AMOUNT"`. Write a Stream pipeline to produce a `Map<String, Double>` where the key is the transaction type (`DEBIT`/`CREDIT`) and the value is the total amount for that type.

```java
// Starter
List<String> rawTransactions = List.of(
    "T001:DEBIT:500", "T002:CREDIT:1200", "T003:DEBIT:300",
    "T004:CREDIT:800", "T005:DEBIT:2000"
);
// Your code here — produce: {DEBIT=2800.0, CREDIT=2000.0}
```

**Hints:** `map` to parse → `collect(Collectors.groupingBy(..., Collectors.summingDouble(...)))`

---

### Exercise 3 — FlatMap (Medium)
**Problem:** Each account has a list of transaction IDs. Flatten all transaction IDs from all accounts into a single list, remove duplicates, and sort alphabetically.

```java
// Starter
Map<String, List<String>> accountTransactions = Map.of(
    "ACC001", List.of("T001", "T002", "T003"),
    "ACC002", List.of("T002", "T004", "T005"),
    "ACC003", List.of("T001", "T006")
);
// Your code here — produce: [T001, T002, T003, T004, T005, T006]
```

**Hints:** `values().stream()` → `flatMap(Collection::stream)` → `distinct()` → `sorted()`

---

### Exercise 4 — Reduce & Statistics (Hard)
**Problem:** Given a list of `Transaction` objects (you define the class), write pipelines to find:
1. The net balance (sum of CREDIT amounts minus sum of DEBIT amounts)
2. The transaction with the highest amount
3. Average transaction amount grouped by currency

```java
// Define Transaction class yourself
// Fields: id (String), type (String), amount (double), currency (String)
// Create a list of 8–10 test transactions with mixed types and currencies
```

**Hints:** Use `mapToDouble` + `reduce`, `max(Comparator)`, `groupingBy` + `averagingDouble`

---

### Exercise 5 — Real-World Pipeline (Hard)
**Problem:** Build a `StatementGenerator` class with a method `generateSummary(List<Transaction> transactions, String currency)` that returns a `String` formatted as:
```
Currency: USD
Total Credits: 2000.00
Total Debits: 800.00
Net Position: +1200.00
Transaction Count: 5
Largest Transaction: T002 (CREDIT 1200.00)
```
Use only Stream operations — no loops.

---

## Common Mistakes to Avoid

1. **Consuming a Stream twice** — A Stream can only be used once. After a terminal operation, it's closed. Create a new stream from the source if you need to process it again.
   ```java
   Stream<String> stream = list.stream();
   stream.filter(...).count(); // OK
   stream.map(...).collect(); // ❌ IllegalStateException: stream has already been operated upon
   ```

2. **Side effects in intermediate operations** — Don't modify external state inside `filter`, `map`. Use `forEach` or `collect` for side effects.
   ```java
   List<String> results = new ArrayList<>();
   list.stream().filter(s -> { results.add(s); return true; }); // ❌ No terminal op = nothing runs!
   ```

3. **Forgetting the terminal operation** — Without a terminal operation, the pipeline never executes. `stream.filter(...)` alone does nothing.

4. **Overusing parallel streams** — Parallel is slower on small datasets due to thread overhead. Only use for large, CPU-bound, stateless operations.

5. **Using `collect(Collectors.toList())` vs `Stream.toList()`** — Java 16+ has `Stream.toList()` which returns an **unmodifiable** list. If you need to add/remove later, use `Collectors.toList()`.

---

## Interview Questions

**Q1: What is the difference between `map` and `flatMap`?**
- `map` is one-to-one: transforms each element to exactly one output element
- `flatMap` is one-to-many: for each input element, produces a stream that gets flattened
- Example: `map(list -> list.stream())` gives `Stream<Stream<T>>`; `flatMap(List::stream)` gives `Stream<T>`
- Key use case: unwrapping `Optional`, flattening nested collections

**Q2: Explain lazy evaluation in Streams.**
- Intermediate operations are lazy — they're not executed until a terminal operation is called
- This allows the JVM to optimise: short-circuit, fuse operations, avoid unnecessary computation
- Example: `stream.filter(...).map(...).findFirst()` stops after finding the first match — it won't process the entire list

**Q3: What is the difference between `findFirst` and `findAny`?**
- `findFirst` — returns the first element in encounter order (deterministic for sequential streams)
- `findAny` — returns any element (better for parallel streams, no ordering guarantee)
- Both return `Optional<T>` to handle empty streams

**Q4: How does `Collectors.groupingBy` work under the hood?**
- It's a downstream collector that creates a `Map<K, List<T>>` by default
- You can combine with secondary collectors: `counting()`, `summingInt()`, `averagingDouble()`, `toSet()`, etc.
- Internally uses a `HashMap` (not ordered); use `LinkedHashMap` supplier if order matters

**Q5: When would you NOT use parallel streams?**
- When the dataset is small (< 10k elements) — overhead of thread coordination outweighs gains
- When operations have side effects or access shared mutable state
- When operations are I/O bound (use `CompletableFuture` instead)
- When the source doesn't split efficiently (e.g., `LinkedList`)

**Q6: What is the difference between intermediate and terminal operations?**
- Intermediate: lazy, return `Stream<T>` — `filter`, `map`, `sorted`, `distinct`, `limit`, `skip`, `peek`
- Terminal: eager, trigger execution, return a non-stream value — `collect`, `count`, `reduce`, `forEach`, `findFirst`, `anyMatch`

**Q7: How would you convert a `List<String>` to a `Map<String, Integer>` where the value is the string length?**
```java
// Guide points:
// - Use stream() → collect(Collectors.toMap(...))
// - Key extractor: Function.identity() or s -> s
// - Value extractor: String::length
// - Handle duplicate keys with merge function if needed
```

---

## Further Reading
1. **Official Java Docs** — [java.util.stream package](https://docs.oracle.com/en/java/docs/api/java.base/java/util/stream/package-summary.html)
2. **Amigoscode** — [Java Streams API — YouTube](https://www.youtube.com/watch?v=Q93lQ8tegen) — very practical, banking-style examples
3. **Baeldung** — [The Java 8 Stream API Tutorial](https://www.baeldung.com/java-8-streams) — comprehensive reference you'll reuse
4. **Java Brains** — [Java 8 Lambdas & Streams series](https://www.youtube.com/c/JavaBrains) — conceptually clear
5. **Book** — *Modern Java in Action* (Urma, Fusco, Mycroft) — Chapters 4–7 are the definitive reference

---

## Checklist — Before Moving On
- [ ] I can explain the difference between intermediate and terminal operations
- [ ] I can write a multi-step Stream pipeline without looking at references
- [ ] I can use `groupingBy` with a downstream collector
- [ ] I've completed all 5 exercises and pushed code to GitHub
- [ ] I can explain lazy evaluation and why it matters
- [ ] I can answer all 7 interview questions out loud confidently
- [ ] I can explain when NOT to use parallel streams
