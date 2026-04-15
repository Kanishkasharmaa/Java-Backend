# Module 1.5 — Concurrency & Threading

## Overview
This is one of the most critical and difficult topics for Java backend engineers. You've touched concurrency before — you've used `ThreadLocal` in Selenium Grid to keep WebDriver instances isolated per thread. This module takes that foundation deep: thread lifecycle, synchronisation, `java.util.concurrent` APIs, and the patterns that prevent deadlocks and race conditions in high-throughput banking systems.

**Why it matters:** Banking systems process thousands of concurrent transactions. A race condition in a balance update can mean money appears or disappears. Understanding concurrency is a mandatory hiring bar at companies like Deutsche Bank's tech teams.

**Estimated time:** 10–12 hours (this is a large module — take your time)

---

## Prerequisites
- Module 1.1–1.4 ✅
- Basic understanding of threads from test automation ✅ (Selenium Grid, parallel test execution)

---

## Learning Objectives
By the end of this module, you will be able to:
- Create and manage threads using `Thread`, `Runnable`, and `Callable`
- Explain and fix race conditions using `synchronized`, `volatile`, and locks
- Use `ExecutorService` and thread pools correctly
- Apply `BlockingQueue`, `CountDownLatch`, `Semaphore`, `CyclicBarrier`
- Understand thread-safe collections and why `ConcurrentHashMap` exists
- Identify deadlock conditions and prevent them

---

## Core Concepts

### Concept 1 — Thread Creation

```java
// ✅ You used ThreadLocal for Selenium Grid — here's the broader picture

// Method 1: Extend Thread (not recommended — wastes the class hierarchy)
class TransactionProcessor extends Thread {
    @Override
    public void run() {
        System.out.println("Processing on thread: " + Thread.currentThread().getName());
    }
}
new TransactionProcessor().start();

// Method 2: Implement Runnable (preferred over extending Thread)
Runnable task = () -> System.out.println("Processing on: " + Thread.currentThread().getName());
Thread t = new Thread(task, "txn-processor-1");
t.start();
t.join(); // wait for this thread to finish before proceeding

// Method 3: Callable + Future (when you need a result)
import java.util.concurrent.*;
Callable<Double> fetchBalance = () -> {
    Thread.sleep(100); // simulate DB call
    return 12345.67;
};

ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Double> future = executor.submit(fetchBalance);
Double balance = future.get(); // blocks until result is ready
System.out.println(balance); // 12345.67
executor.shutdown();
```

---

### Concept 2 — Race Conditions and the Need for Synchronisation

```java
// Classic race condition — two threads updating the same balance
public class BankAccount {
    private double balance = 1000.0;

    // ❌ NOT THREAD-SAFE — read-modify-write is not atomic
    public void deposit(double amount) {
        balance = balance + amount; // NOT atomic: read → add → write (3 ops!)
    }

    public double getBalance() {
        return balance;
    }
}

// Demonstration of the bug:
BankAccount account = new BankAccount();
Runnable deposit100 = () -> {
    for (int i = 0; i < 1000; i++) account.deposit(100);
};

Thread t1 = new Thread(deposit100);
Thread t2 = new Thread(deposit100);
t1.start(); t2.start();
t1.join();  t2.join();

// Expected: 1000 + (1000 * 100) + (1000 * 100) = 201,000
// Actual: some lower number! (race condition)
System.out.println(account.getBalance()); // e.g. 198,200 — data corruption!
```

---

### Concept 3 — synchronized Keyword

```java
public class BankAccount {
    private double balance;

    // synchronized instance method — locks on 'this'
    public synchronized void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        balance += amount;
    }

    public synchronized void withdraw(double amount) {
        if (amount > balance) throw new InsufficientFundsException(balance, amount);
        balance -= amount;
    }

    public synchronized double getBalance() {
        return balance;
    }

    // synchronized block — finer granularity (prefer over synchronized method)
    private final Object lock = new Object();
    public void auditAndDeposit(double amount, AuditService audit) {
        // Only synchronise the critical section, not the audit (which is slow)
        audit.log("Attempting deposit: " + amount); // outside lock — no need to hold lock here

        synchronized (lock) {
            balance += amount; // only this needs the lock
        }

        audit.log("Deposit complete"); // outside lock
    }

    // synchronized static — locks on the Class object
    private static int totalAccounts = 0;
    public static synchronized void incrementCount() {
        totalAccounts++;
    }
}
```

---

### Concept 4 — volatile Keyword

`volatile` guarantees visibility — changes made by one thread are immediately visible to all others. It does NOT guarantee atomicity.

```java
public class ApplicationRunner {
    // Without volatile: JIT may cache this in a register — other threads see stale value
    private volatile boolean isRunning = true; // visible across threads

    public void stop() {
        isRunning = false; // write visible to all threads immediately
    }

    public void run() {
        while (isRunning) { // read always sees latest value
            processNextTransaction();
        }
    }
}

// volatile is NOT enough for compound operations:
private volatile int counter = 0;
counter++; // still a race condition! (read + increment + write are 3 ops)
// Use AtomicInteger for compound atomics
```

---

### Concept 5 — java.util.concurrent.atomic Package

```java
import java.util.concurrent.atomic.*;

// AtomicInteger — lock-free atomic operations
AtomicInteger transactionCount = new AtomicInteger(0);
transactionCount.incrementAndGet();            // atomic ++
transactionCount.addAndGet(5);                 // atomic +=
int old = transactionCount.getAndSet(0);       // atomic read-then-write (reset)
boolean swapped = transactionCount.compareAndSet(0, 100); // CAS — only sets if current == 0

// AtomicReference — for object references
AtomicReference<Account> cachedAccount = new AtomicReference<>(null);
Account newAccount = new Account("ACC001", 5000);
cachedAccount.compareAndSet(null, newAccount); // set only if currently null

// AtomicLong — for large counters (transaction volume)
AtomicLong totalVolume = new AtomicLong(0L);
totalVolume.addAndGet(500L);

// LongAdder (Java 8+) — even faster than AtomicLong for high-contention counting
LongAdder requestCounter = new LongAdder();
requestCounter.increment();
System.out.println(requestCounter.sum());
```

---

### Concept 6 — ReentrantLock and ReadWriteLock ⚠️ Hard

`ReentrantLock` gives you everything `synchronized` does but with more control:

```java
import java.util.concurrent.locks.*;

public class TransactionLedger {
    private final ReentrantLock writeLock = new ReentrantLock();
    private double balance;

    // tryLock — don't block forever
    public boolean tryDeposit(double amount, long timeoutMs) {
        try {
            if (writeLock.tryLock(timeoutMs, TimeUnit.MILLISECONDS)) {
                try {
                    balance += amount;
                    return true;
                } finally {
                    writeLock.unlock(); // ALWAYS unlock in finally
                }
            }
            return false; // couldn't acquire lock in time
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return false;
        }
    }
}

// ReadWriteLock — multiple readers OR one writer (higher throughput for read-heavy workloads)
public class AccountCache {
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock  = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();
    private final Map<String, Account> cache = new HashMap<>();

    // Multiple threads can read simultaneously
    public Account get(String id) {
        readLock.lock();
        try {
            return cache.get(id);
        } finally {
            readLock.unlock();
        }
    }

    // Only one thread can write at a time (and no readers during write)
    public void put(String id, Account account) {
        writeLock.lock();
        try {
            cache.put(id, account);
        } finally {
            writeLock.unlock();
        }
    }
}
```

---

### Concept 7 — ThreadLocal

✅ You know this from Selenium Grid! Here's the deeper understanding:

```java
// ThreadLocal gives each thread its own copy of a variable
// ✅ In Selenium: each parallel test thread has its own WebDriver
private static final ThreadLocal<WebDriver> driverHolder = new ThreadLocal<>();

// In backend services: store per-request context without passing it everywhere
public class RequestContext {
    private static final ThreadLocal<String> currentUserId = new ThreadLocal<>();
    private static final ThreadLocal<String> requestId     = new ThreadLocal<>();

    public static void set(String userId, String requestId) {
        currentUserId.set(userId);
        RequestContext.requestId.set(requestId);
    }

    public static String getUserId()   { return currentUserId.get(); }
    public static String getRequestId(){ return requestId.get(); }

    // CRITICAL: clean up after request to avoid memory leaks in thread pools
    public static void clear() {
        currentUserId.remove();
        requestId.remove();
    }
}

// Spring security uses ThreadLocal similarly for SecurityContextHolder
// Spring's @RequestScope beans are effectively ThreadLocal per request
```

---

### Concept 8 — ExecutorService and Thread Pools

Never create threads with `new Thread()` in production — use thread pools. Thread creation is expensive; pools reuse threads.

```java
import java.util.concurrent.*;

public class ThreadPoolDemo {
    public static void main(String[] args) throws Exception {

        // Fixed thread pool — N threads, queue blocks if all busy
        ExecutorService fixed = Executors.newFixedThreadPool(10);

        // Cached pool — creates threads as needed, reuses idle ones, can grow unboundedly
        ExecutorService cached = Executors.newCachedThreadPool(); // risky in production!

        // Single thread executor — all tasks run sequentially in one thread
        ExecutorService single = Executors.newSingleThreadExecutor();

        // Scheduled pool — for periodic tasks
        ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(5);

        // ✅ BEST: Use ThreadPoolExecutor directly — full control
        ExecutorService custom = new ThreadPoolExecutor(
            5,    // corePoolSize: threads always alive
            20,   // maximumPoolSize: max threads under load
            60L, TimeUnit.SECONDS, // keepAliveTime: idle threads above core are killed after this
            new ArrayBlockingQueue<>(100), // task queue (bounded is safer!)
            new ThreadFactory() {
                private int count = 0;
                @Override
                public Thread newThread(Runnable r) {
                    return new Thread(r, "txn-processor-" + count++);
                }
            },
            new ThreadPoolExecutor.CallerRunsPolicy() // rejection policy: caller thread runs task
        );

        // Submit tasks
        List<Future<Double>> futures = new ArrayList<>();
        for (String accountId : List.of("ACC001", "ACC002", "ACC003")) {
            Future<Double> future = custom.submit(() -> fetchBalance(accountId));
            futures.add(future);
        }

        // Collect results
        for (Future<Double> future : futures) {
            System.out.println("Balance: " + future.get());
        }

        // ALWAYS shutdown when done
        custom.shutdown();
        if (!custom.awaitTermination(30, TimeUnit.SECONDS)) {
            custom.shutdownNow();
        }
    }

    static Double fetchBalance(String accountId) throws Exception {
        Thread.sleep(100); // simulate DB call
        return 12345.67;
    }
}
```

---

### Concept 9 — Synchronisation Primitives ⚠️ Hard

```java
import java.util.concurrent.*;

// CountDownLatch — wait for N tasks to complete
CountDownLatch latch = new CountDownLatch(3);
ExecutorService exec = Executors.newFixedThreadPool(3);

String[] accounts = {"ACC001", "ACC002", "ACC003"};
for (String acc : accounts) {
    exec.submit(() -> {
        try {
            verifyAccount(acc);
        } finally {
            latch.countDown(); // decrement counter
        }
    });
}
latch.await(); // blocks until all 3 accounts are verified
System.out.println("All accounts verified — proceeding with batch");

// CyclicBarrier — wait for N threads to reach a checkpoint, then release together
CyclicBarrier barrier = new CyclicBarrier(3, () ->
    System.out.println("All processors at checkpoint — starting next batch"));

for (int i = 0; i < 3; i++) {
    new Thread(() -> {
        processBatch();
        try {
            barrier.await(); // wait for other threads to reach here
        } catch (Exception e) { Thread.currentThread().interrupt(); }
    }).start();
}

// Semaphore — limit concurrent access to a resource
Semaphore dbConnections = new Semaphore(5); // max 5 concurrent DB calls

void queryWithLimit(String query) throws InterruptedException {
    dbConnections.acquire(); // blocks if 5 already acquired
    try {
        db.execute(query);
    } finally {
        dbConnections.release(); // always release in finally
    }
}
```

---

### Concept 10 — Deadlock Detection and Prevention

```java
// Classic deadlock — two threads waiting for each other's locks
Object lockA = new Object();
Object lockB = new Object();

Thread t1 = new Thread(() -> {
    synchronized (lockA) {
        System.out.println("T1: holding A, waiting for B");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        synchronized (lockB) { // ← waiting for T2 to release B
            System.out.println("T1: acquired both");
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lockB) {
        System.out.println("T2: holding B, waiting for A");
        synchronized (lockA) { // ← waiting for T1 to release A — DEADLOCK!
            System.out.println("T2: acquired both");
        }
    }
});

// ✅ Prevention — always acquire locks in the SAME ORDER
Thread t1Fixed = new Thread(() -> {
    synchronized (lockA) { // always A first
        synchronized (lockB) { System.out.println("T1: done"); }
    }
});
Thread t2Fixed = new Thread(() -> {
    synchronized (lockA) { // always A first
        synchronized (lockB) { System.out.println("T2: done"); }
    }
});
```

---

## Banking Domain Connection

In a core banking fund transfer, two accounts must be debited and credited atomically — this is a classic concurrency + deadlock scenario:

```java
public class FundTransferService {
    // Sort accounts by ID to always acquire locks in consistent order — prevents deadlock
    public void transfer(Account from, Account to, double amount) {
        // Ordered locking — prevents deadlock by consistent lock acquisition order
        Account first  = from.getId().compareTo(to.getId()) < 0 ? from : to;
        Account second = from.getId().compareTo(to.getId()) < 0 ? to   : from;

        synchronized (first) {
            synchronized (second) {
                if (from.getBalance() < amount) {
                    throw new InsufficientFundsException(from.getBalance(), amount);
                }
                from.debit(amount);
                to.credit(amount);
            }
        }
    }
}

// High-throughput batch processing with ExecutorService
public class BatchProcessor {
    private final ExecutorService executor = new ThreadPoolExecutor(
        10, 20, 60L, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(500),
        r -> new Thread(r, "batch-worker"),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );

    public Map<String, Double> fetchBalancesInParallel(List<String> accountIds) {
        Map<String, Future<Double>> futures = new HashMap<>();

        for (String id : accountIds) {
            futures.put(id, executor.submit(() -> accountRepo.getBalance(id)));
        }

        Map<String, Double> results = new LinkedHashMap<>();
        for (Map.Entry<String, Future<Double>> entry : futures.entrySet()) {
            try {
                results.put(entry.getKey(), entry.getValue().get(500, TimeUnit.MILLISECONDS));
            } catch (TimeoutException e) {
                results.put(entry.getKey(), -1.0); // timeout fallback
            } catch (Exception e) {
                results.put(entry.getKey(), -1.0);
            }
        }
        return results;
    }
}
```

---

## Hands-On Exercises

### Exercise 1 — Thread-Safe Counter (Easy)
**Problem:** Implement a `TransactionCounter` that safely counts transactions across 10 concurrent threads, each doing 1000 increments. Verify the final count is exactly 10,000. Implement using: (a) `synchronized`, (b) `AtomicInteger`, (c) `LongAdder`. Compare performance with `System.nanoTime()`.

---

### Exercise 2 — ThreadLocal Request Context (Medium)
**Problem:** Implement a `RequestContext` that uses `ThreadLocal` to store: `requestId`, `userId`, `startTime`. Write a `HttpRequestFilter` (just a class, not Spring's Filter) that sets context on entry and clears it on exit. Demonstrate that two concurrent "requests" don't leak each other's context.

---

### Exercise 3 — Producer-Consumer with BlockingQueue (Medium)
**Problem:** Implement a`TransactionProcessor` system where:
- Producer threads (3) generate transactions and put them in a `LinkedBlockingQueue`
- Consumer threads (5) take transactions and process them
- Use poison pill pattern to signal shutdown

---

### Exercise 4 — Thread Pool Configuration (Hard)
**Problem:** Write a `BankingTaskExecutor` class that creates a properly configured `ThreadPoolExecutor` for a banking system with:
- Core: 5 threads, max: 20, queue: 200 tasks
- Named threads with a counter
- `CallerRunsPolicy` rejection handler
- Graceful shutdown that waits up to 30 seconds
- A benchmark method that processes 1000 tasks and measures throughput

---

### Exercise 5 — Deadlock-Free Transfer (Hard)
**Problem:** Implement a `SafeTransferService` that transfers money between accounts without deadlocking, even when multiple threads transfer in opposite directions simultaneously. Prove it's deadlock-free by running 1000 concurrent transfers between 10 accounts.

---

## Common Mistakes to Avoid

1. **Not calling `executor.shutdown()`** — thread pools keep the JVM alive forever if not shut down.

2. **Using unbounded `CachedThreadPool` in production** — can spawn thousands of threads under load, crashing the JVM. Always use bounded queues.

3. **Synchronising on `this` from different objects** — two instances of the same class don't share a lock on `this`. Use a static lock or a shared lock object.

4. **Reading without synchronisation while another thread writes** — a write to a non-volatile long/double may not be atomic. Always synchronise reads AND writes.

5. **Not clearing `ThreadLocal` in thread pools** — threads are reused; old values from previous tasks contaminate new tasks. Always `remove()` in finally.

---

## Interview Questions

**Q1: What is a race condition? How do you prevent it?**
- When two threads access shared mutable state concurrently and the result depends on timing
- Prevention: `synchronized`, `ReentrantLock`, `Atomic*` classes, or making state immutable

**Q2: Explain the difference between `synchronized` and `ReentrantLock`**
- Both provide mutual exclusion, but `ReentrantLock` adds: `tryLock`, timeout, interruptible locking, separate lock object (not `this`), and `Condition` variables
- `synchronized` is simpler, automatically releases on exception; `ReentrantLock` must be manually unlocked in finally

**Q3: What is the Java Memory Model? What does `volatile` guarantee?**
- JMM defines how threads interact through memory
- `volatile` guarantees: visibility (writes are immediately visible to all threads) and happens-before relationship
- `volatile` does NOT guarantee atomicity for compound operations (i++)

**Q4: What is a deadlock? How do you prevent it?**
- Two threads each hold a lock and wait for the other's lock — infinite wait
- Prevention: always acquire locks in the same order; use `tryLock` with timeout; use higher-level constructs like `java.util.concurrent`

**Q5: What thread pool sizes should you use?**
- CPU-bound tasks: `Runtime.getRuntime().availableProcessors()` (or N+1)
- I/O-bound tasks: much larger (10x–100x CPUs) since threads block waiting for I/O
- Always use bounded queues and appropriate rejection policies

**Q6: What is the difference between `CountDownLatch` and `CyclicBarrier`?**
- `CountDownLatch`: one-time countdown, threads wait until count reaches 0; cannot be reset
- `CyclicBarrier`: reusable, a set of threads wait for each other at a rendezvous point, then all proceed together

**Q7: What is `ConcurrentHashMap` and how is it different from `Collections.synchronizedMap()`?**
- `ConcurrentHashMap`: uses segment-level locking (Java 7) or CAS (Java 8+), allows concurrent reads with no locking
- `synchronizedMap`: wraps entire map in synchronized blocks — entire map locked for any op, very low throughput
- Never use `Hashtable` — equivalent to synchronizedMap but legacy

---

## Further Reading
1. **Book** — *Java Concurrency in Practice* by Brian Goetz — the definitive reference, read Chapters 1–6
2. **Baeldung** — [Guide to java.util.concurrent](https://www.baeldung.com/java-util-concurrent)
3. **Baeldung** — [Java ReentrantLock](https://www.baeldung.com/java-reentrant-locks)
4. **Telusko** — Multithreading in Java — YouTube series
5. **Oracle Docs** — [Concurrency Trail](https://docs.oracle.com/javase/tutorial/essential/concurrency/)

---

## Checklist — Before Moving On
- [ ] I can explain what a race condition is and demonstrate one
- [ ] I can fix a race condition three different ways (synchronized, atomic, immutability)
- [ ] I understand ThreadLocal and why cleanup matters in thread pools
- [ ] I can configure a ThreadPoolExecutor with the correct parameters for a banking service
- [ ] I have implemented the deadlock-free transfer exercise
- [ ] I can explain the difference between CountDownLatch and CyclicBarrier
- [ ] I've read Chapters 1–3 of Java Concurrency in Practice
