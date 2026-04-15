# Module 1.7 — CompletableFuture & Async Programming

## Overview
`CompletableFuture` is how modern Java handles asynchronous operations without blocking threads. This module builds directly on Module 1.5 (threading) and takes you from raw `Future` (which was limited and blocking) to the full async pipeline API introduced in Java 8. You'll learn to compose async tasks, handle errors in async chains, and combine multiple futures — the foundation for building non-blocking service architectures.

**Why it matters:** Banking APIs often need to aggregate data from multiple services (account balance, transaction history, credit score) in parallel. `CompletableFuture` lets you do this without blocking 3 threads — you compose the async calls and handle them when they complete.

**Estimated time:** 6–7 hours

---

## Prerequisites
- Module 1.1 — Streams & Lambdas ✅
- Module 1.2 — Functional Interfaces ✅
- Module 1.5 — Concurrency & Threading ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Explain why `CompletableFuture` was introduced over `Future`
- Build async pipelines using `thenApply`, `thenAccept`, `thenCompose`, `thenCombine`
- Handle errors in async chains with `exceptionally` and `handle`
- Run multiple futures in parallel and collect results
- Configure custom executor pools for async tasks
- Understand the threading model — which thread runs which stage

---

## Core Concepts

### Concept 1 — The Problem with Future

```java
import java.util.concurrent.*;

// Old way — Future is blocking!
ExecutorService executor = Executors.newFixedThreadPool(5);

Future<Double> balanceFuture = executor.submit(() -> fetchBalance("ACC001"));
Future<Double> creditFuture  = executor.submit(() -> fetchCreditScore("C001"));

// get() BLOCKS the calling thread until the result is ready
// You can't compose futures — no "when balance is ready, do this"
Double balance = balanceFuture.get();     // blocks
Double credit  = creditFuture.get();      // blocks (even though it may already be done!)

// Problems with Future:
// 1. No way to chain operations on completion
// 2. No way to combine multiple futures elegantly
// 3. No built-in exception handling
// 4. Cancellation is limited
// 5. get() blocks the calling thread
```

---

### Concept 2 — CompletableFuture Basics

```java
import java.util.concurrent.CompletableFuture;

public class CompletableFutureBasics {
    public static void main(String[] args) throws Exception {

        // 1. Already completed future (for testing, default values)
        CompletableFuture<String> completed = CompletableFuture.completedFuture("ACC001");

        // 2. Run async task with no result (Runnable)
        CompletableFuture<Void> task = CompletableFuture.runAsync(() ->
            System.out.println("Processing in: " + Thread.currentThread().getName()));
        // Uses ForkJoinPool.commonPool() by default

        // 3. Supply async value (Callable equivalent)
        CompletableFuture<Double> balance = CompletableFuture.supplyAsync(() -> {
            System.out.println("Fetching balance in: " + Thread.currentThread().getName());
            return 12345.67; // simulate DB call
        });

        // 4. Get the result (still blocks — use sparingly)
        Double result = balance.get(); // blocks calling thread
        System.out.println(result); // 12345.67

        // 5. Non-blocking result with callback
        balance.thenAccept(b -> System.out.println("Balance received: " + b));

        // IMPORTANT: main thread must not exit before async tasks complete!
        Thread.sleep(1000); // crude way — better: join or get() at the end
    }
}
```

---

### Concept 3 — The Transformation Pipeline

```java
import java.util.concurrent.CompletableFuture;

public class AsyncPipeline {
    public static void main(String[] args) throws Exception {

        // thenApply — transform the result (like Stream.map) — Function<T, U>
        CompletableFuture<String> result = CompletableFuture
            .supplyAsync(() -> 12345.67)        // Future<Double>
            .thenApply(balance -> balance * 1.1) // Future<Double> (+ 10%)
            .thenApply(balance -> "Balance: " + String.format("%.2f", balance)); // Future<String>

        System.out.println(result.get()); // Balance: 13580.24

        // thenAccept — consume the result, no chaining after — Consumer<T>
        CompletableFuture
            .supplyAsync(() -> fetchAccount("ACC001"))
            .thenAccept(account -> sendStatement(account)); // terminal — returns CompletableFuture<Void>

        // thenRun — run after completion, ignores result — Runnable
        CompletableFuture
            .supplyAsync(() -> processPayment())
            .thenRun(() -> auditService.log("Payment processed")); // no result available

        // Full realistic pipeline
        CompletableFuture
            .supplyAsync(() -> fetchAccount("ACC001"))
            .thenApply(account -> enrichWithTransactions(account))  // add transaction history
            .thenApply(account -> toDto(account))                    // convert to DTO
            .thenAccept(dto -> sendEmail(dto))                       // send statement
            .thenRun(() -> System.out.println("Pipeline complete"));
    }
}
```

---

### Concept 4 — thenCompose (Flatmap for Futures)

When your transformation itself returns a `CompletableFuture`, use `thenCompose` to avoid nesting:

```java
// ❌ thenApply returns CompletableFuture<CompletableFuture<Account>> — nested!
CompletableFuture<CompletableFuture<Account>> nested = CompletableFuture
    .supplyAsync(() -> "ACC001")
    .thenApply(id -> fetchAccountAsync(id)); // fetchAccountAsync returns CompletableFuture<Account>

// ✅ thenCompose flattens it — like flatMap on Stream
CompletableFuture<Account> flat = CompletableFuture
    .supplyAsync(() -> "ACC001")
    .thenCompose(id -> fetchAccountAsync(id)); // cleanly chained

// Real-world: account lookup → then credit check → then approve
CompletableFuture<LoanDecision> loanDecision = CompletableFuture
    .supplyAsync(() -> customerRepo.findById("C001"))
    .thenCompose(customer -> creditService.getScoreAsync(customer.getId()))
    .thenCompose(creditScore -> loanEngine.evaluate(creditScore));
```

---

### Concept 5 — Combining Futures

```java
import java.util.concurrent.CompletableFuture;

public class CombiningFutures {
    public static void main(String[] args) throws Exception {

        // thenCombine — combine two independent futures — BiFunction<T,U,V>
        CompletableFuture<Double>  balance     = CompletableFuture.supplyAsync(() -> fetchBalance("ACC001"));
        CompletableFuture<Integer> creditScore = CompletableFuture.supplyAsync(() -> fetchCreditScore("C001"));

        CompletableFuture<String> combined = balance.thenCombine(
            creditScore,
            (bal, score) -> String.format("Balance: %.2f, Credit: %d", bal, score)
        );
        System.out.println(combined.get()); // both fetched in parallel!

        // allOf — wait for ALL CompletableFutures to complete
        CompletableFuture<Void> all = CompletableFuture.allOf(balance, creditScore);
        all.get(); // blocks until all are done
        // But results aren't directly available from allOf — must get individually:
        System.out.println(balance.get());

        // anyOf — get the first one to complete
        CompletableFuture<Object> fastest = CompletableFuture.anyOf(
            CompletableFuture.supplyAsync(() -> queryPrimary()),
            CompletableFuture.supplyAsync(() -> queryReplica())
        );
        System.out.println(fastest.get()); // whichever responds first

        // Parallel aggregation — realistic pattern
        List<String> accountIds = List.of("ACC001", "ACC002", "ACC003");

        List<CompletableFuture<Double>> futures = accountIds.stream()
            .map(id -> CompletableFuture.supplyAsync(() -> fetchBalance(id)))
            .collect(Collectors.toList());

        // Wait for all and collect results
        CompletableFuture<List<Double>> allBalances = CompletableFuture
            .allOf(futures.toArray(new CompletableFuture[0]))
            .thenApply(v -> futures.stream()
                .map(f -> f.join()) // join() is like get() but unchecked
                .collect(Collectors.toList()));

        System.out.println(allBalances.get()); // [1200.0, 3400.0, 800.0]
    }
}
```

---

### Concept 6 — Error Handling ⚠️ Hard

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;

public class AsyncErrorHandling {
    public static void main(String[] args) throws Exception {

        // exceptionally — recover from failure with a default value
        CompletableFuture<Double> safeBalance = CompletableFuture
            .supplyAsync(() -> {
                if (Math.random() > 0.5) throw new RuntimeException("DB timeout");
                return 12345.67;
            })
            .exceptionally(ex -> {
                System.out.println("Error: " + ex.getMessage());
                return 0.0; // fallback value
            });
        System.out.println(safeBalance.get()); // 12345.67 or 0.0 (never throws)

        // handle — always called (success or failure) — like finally for CompletableFuture
        CompletableFuture<String> handled = CompletableFuture
            .supplyAsync(() -> fetchAccount("INVALID"))
            .handle((account, ex) -> {
                if (ex != null) {
                    return "Default Account"; // error case
                }
                return account.getId(); // success case
            });
        System.out.println(handled.get()); // "Default Account" if exception occurred

        // whenComplete — side-effect on completion, does NOT transform result
        CompletableFuture<Double> withAudit = CompletableFuture
            .supplyAsync(() -> processPayment())
            .whenComplete((result, ex) -> {
                if (ex != null) auditLog.recordFailure(ex);
                else auditLog.recordSuccess(result);
                // Note: exceptions are propagated THROUGH whenComplete, unlike handle
            });

        // Propagating exceptions through the chain
        CompletableFuture<Account> pipeline = CompletableFuture
            .supplyAsync(() -> "ACC001")
            .thenApply(id -> {
                // If this throws, the exception propagates through all remaining stages
                return accountRepo.findById(id)
                    .orElseThrow(() -> new AccountNotFoundException(id));
            })
            .thenApply(account -> enrichAccount(account))
            .exceptionally(ex -> {
                // Catches the AccountNotFoundException from anywhere in the chain
                log.error("Pipeline failed", ex.getCause()); // getCause() unwraps CompletionException
                return Account.empty();
            });
    }
}
```

---

### Concept 7 — Threading: Which Thread Runs Which Stage?

⚠️ This trips up many developers:

```java
// With supplyAsync(supplier) — runs in ForkJoinPool.commonPool()
// With supplyAsync(supplier, executor) — runs in the provided executor

// thenApply / thenAccept / thenCompose:
// - If the previous stage is already complete when the callback is registered: runs on CALLING thread
// - Otherwise: runs on the thread that completed the previous stage

// thenApplyAsync / thenAcceptAsync / thenComposeAsync:
// - ALWAYS runs in a thread pool (ForkJoinPool or provided executor)
// - Adds overhead but guarantees non-blocking on calling thread

ExecutorService ioPool = Executors.newFixedThreadPool(20);
ExecutorService cpuPool = Executors.newFixedThreadPool(4);

CompletableFuture.supplyAsync(() -> fetchFromDB(),  ioPool)   // I/O: use IO pool
    .thenApplyAsync(data -> process(data),          cpuPool)  // CPU: use CPU pool
    .thenAcceptAsync(result -> sendResponse(result), ioPool)  // I/O: use IO pool
    .thenRunAsync(() -> cleanup(),                  ioPool);  // I/O: use IO pool
```

---

### Concept 8 — Timeouts (Java 9+)

```java
// orTimeout — complete exceptionally if not done in time (Java 9+)
CompletableFuture<Double> balance = CompletableFuture
    .supplyAsync(() -> slowDbQuery())
    .orTimeout(500, TimeUnit.MILLISECONDS); // throws TimeoutException if > 500ms

// completeOnTimeout — complete with default value if timeout (Java 9+)
CompletableFuture<Double> safeBalance = CompletableFuture
    .supplyAsync(() -> slowDbQuery())
    .completeOnTimeout(0.0, 500, TimeUnit.MILLISECONDS); // returns 0.0 after 500ms
```

---

## Banking Domain Connection

A bank's account summary API needs to aggregate: balance, transactions, credit score, fraud flags — all from different services. Doing them sequentially is too slow.

```java
import java.util.concurrent.*;
import java.util.stream.*;

public class AccountSummaryService {

    private final ExecutorService ioPool = Executors.newFixedThreadPool(20);

    public AccountSummary buildSummary(String customerId) {

        // Launch all API calls in PARALLEL
        CompletableFuture<Customer>         customerFuture    = CompletableFuture
            .supplyAsync(() -> customerService.findById(customerId), ioPool)
            .orTimeout(2, TimeUnit.SECONDS);

        CompletableFuture<List<Account>>    accountsFuture    = CompletableFuture
            .supplyAsync(() -> accountService.findByCustomer(customerId), ioPool)
            .orTimeout(2, TimeUnit.SECONDS);

        CompletableFuture<Integer>          creditScoreFuture = CompletableFuture
            .supplyAsync(() -> creditService.getScore(customerId), ioPool)
            .completeOnTimeout(0, 1, TimeUnit.SECONDS); // fallback: score unknown

        CompletableFuture<Boolean>          fraudFuture       = CompletableFuture
            .supplyAsync(() -> fraudService.isFlagged(customerId), ioPool)
            .completeOnTimeout(false, 1, TimeUnit.SECONDS);

        // Combine all four futures when all are done
        return CompletableFuture
            .allOf(customerFuture, accountsFuture, creditScoreFuture, fraudFuture)
            .thenApply(v -> {
                Customer       customer    = customerFuture.join();
                List<Account>  accounts    = accountsFuture.join();
                int            creditScore = creditScoreFuture.join();
                boolean        isFlagged   = fraudFuture.join();

                double totalBalance = accounts.stream()
                    .mapToDouble(Account::getBalance).sum();

                return new AccountSummary(customer, accounts, totalBalance, creditScore, isFlagged);
            })
            .exceptionally(ex -> {
                log.error("Failed to build summary for customer: " + customerId, ex);
                return AccountSummary.error(customerId, ex.getMessage());
            })
            .join(); // only blocks here — not during the fetches
    }
}
```

Without `CompletableFuture`, this would take sum(all service latencies) = ~4 seconds. With parallel execution, it takes max(all service latencies) ≈ ~500ms.

---

## Hands-On Exercises

### Exercise 1 — Basic Async Chain (Easy)
**Problem:** Create a `CompletableFuture` that:
1. Asynchronously fetches a customer ID (simulate with `Thread.sleep(100)`)
2. Then transforms it to an account number
3. Then converts to uppercase
4. Prints the result without using `get()` anywhere except at the very end of main

---

### Exercise 2 — Parallel Aggregation (Medium)
**Problem:** Given 5 account IDs, fetch all their balances in parallel using `CompletableFuture.supplyAsync`, then: compute total, find max balance, and filter accounts with balance > 5000. Return a `PortfolioSummary` record.

```java
record PortfolioSummary(double total, double maxBalance, List<String> highValueAccounts) {}
```

---

### Exercise 3 — Error Recovery Chain (Medium)
**Problem:** Write a pipeline that:
1. Tries to fetch an account from primary DB (may fail randomly)
2. On failure, retries from a replica DB
3. On replica failure also, returns a cached `Account` object
4. Logs each fallback step with the exception message

---

### Exercise 4 — Timeout and Fallback (Hard)
**Problem:** Build a `ResilientFxRateService` that:
- Calls a primary FX rate API (simulate 200ms latency)
- Calls a backup API in parallel
- Returns whichever responds first within 150ms
- Falls back to cached rate if both timeout

Implement with `anyOf`, `orTimeout`, and `completeOnTimeout`.

---

### Exercise 5 — Full Async Service (Hard)
**Problem:** Build a `TransactionEnrichmentService` that:
1. Receives a list of transaction IDs
2. Fetches each transaction's details in parallel (max 10 concurrent)
3. For each transaction, asynchronously fetches the associated account name
4. Builds an enriched `TransactionReport` combining both
5. If any single enrichment fails, include a partial result with an error flag instead of failing everything

---

## Mini Project

**Project: Async Banking Dashboard API**

Build a single `DashboardService.java` that aggregates data from 5 simulated services (add 100–300ms random delays):
1. `CustomerService.getProfile(id)` — 200ms
2. `AccountService.getAccounts(customerId)` — 300ms
3. `TransactionService.getRecent(accountId)` — 150ms (for each account)
4. `CreditService.getScore(customerId)` — 100ms
5. `AlertService.getAlerts(customerId)` — 80ms

Implement `buildDashboard(String customerId)` using `CompletableFuture` to run all these in parallel and return a combined `DashboardResponse` in under 400ms total (the maximum of all stage latencies, not their sum).

Output: print actual time taken and confirm it's well under the serial sum.

Push to GitHub with a README describing the concurrency approach.

---

## Common Mistakes to Avoid

1. **Using `get()` inside async callbacks** — completely defeats the purpose. Use `join()` only at the final aggregation point outside the async chain.

2. **Not handling exceptions** — unhandled exceptions in CompletableFuture stages are silently swallowed until you call `get()`. Always add `.exceptionally()` or `.handle()`.

3. **Using ForkJoinPool.commonPool() for blocking I/O** — the common pool has limited threads (CPU cores -1). Use a separate I/O-bounded thread pool for database/HTTP calls.

4. **Forgetting `thenComposeAsync` vs `thenCompose`** — `thenCompose` may run on the calling thread if the previous stage is already complete; `thenComposeAsync` guarantees a thread pool.

5. **Not adding timeouts on external calls** — an external service hanging forever will hold a thread forever. Always use `orTimeout` or `completeOnTimeout`.

---

## Interview Questions

**Q1: What is the difference between `Future` and `CompletableFuture`?**
- `Future`: basic async wrapper, only `get()` (blocking), no composition, no error handling callbacks
- `CompletableFuture`: composable (`thenApply`, `thenCompose`, `thenCombine`), non-blocking callbacks, `exceptionally`/`handle`, can be explicitly completed, supports timeouts

**Q2: What's the difference between `thenApply` and `thenApplyAsync`?**
- `thenApply`: runs in the thread that completed the previous stage (may be calling thread if already done)
- `thenApplyAsync`: always submits to a thread pool (ForkJoinPool by default, or provided executor)
- Use `Async` variants for operations that could block or are CPU-intensive

**Q3: When would you use `thenCombine` vs `thenCompose`?**
- `thenCombine`: combine two INDEPENDENT futures when both complete — good for parallel calls
- `thenCompose`: chain where next stage DEPENDS on result of previous — avoids nested futures

**Q4: How does error propagation work in CompletableFuture?**
- If a stage throws, the exception propagates as a `CompletionException` wrapping the original
- `exceptionally` catches and replaces with a fallback value
- `handle` always runs (success or failure), can inspect or transform either
- `whenComplete` runs for side effects (logging) but propagates exceptions unchanged

**Q5: What happens if you don't call `get()` or `join()` on a CompletableFuture?**
- The async work still runs in the background pool
- Exceptions will be silently lost
- Your main thread may exit before async work finishes (in standalone apps)
- In Spring controllers, usually safe since the container manages lifecycle

**Q6: How do you handle timeouts in CompletableFuture?**
- `orTimeout(duration, unit)` — completes exceptionally with TimeoutException (Java 9+)
- `completeOnTimeout(value, duration, unit)` — completes with default value (Java 9+)
- For Java 8: wrap in `ExecutorService.submit()` and call `future.get(timeout, unit)`

---

## Further Reading
1. **Baeldung** — [Java CompletableFuture Tutorial](https://www.baeldung.com/java-completablefuture) — comprehensive with examples
2. **DZone** — [20 Examples of CompletableFuture](https://dzone.com/articles/20-examples-of-using-javas-completablefuture) — pattern cookbook
3. **Amigoscode** — CompletableFuture on YouTube
4. **Book** — *Modern Java in Action* — Chapter 15 (CompletableFuture)
5. **Oracle Docs** — [CompletableFuture Javadoc](https://docs.oracle.com/en/java/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

---

## Checklist — Before Moving On
- [ ] I can explain the difference between Future and CompletableFuture
- [ ] I can build a multi-stage async pipeline with error handling
- [ ] I understand which thread runs each stage and why it matters
- [ ] I've implemented the async banking dashboard mini project
- [ ] I can explain thenCombine vs thenCompose without hesitation
- [ ] I've pushed all exercise code to GitHub
- [ ] I can answer all interview questions confidently
