# Module 1.3 — Collections & Generics Deep Dive

## Overview
You've used `List`, `Map`, and `Set` in your test automation all the time — but likely in a shallow way (ArrayList for test data, HashMap for config). This module goes deeper: choosing the right collection for the right use case, understanding Big-O implications, and mastering generics so you can write reusable API-level code (repositories, services, response wrappers) that Spring Boot relies on.

**Why it matters:** Every API layer in a backend system moves data through collections. Performance bottlenecks often trace back to using `LinkedList` when `ArrayList` was needed, or `HashMap` when `TreeMap` was required. Generics let you write safe, reusable service logic without casting.

**Estimated time:** 6–8 hours

---

## Prerequisites
- Module 1.1 — Streams & Lambdas ✅
- Module 1.2 — Functional Interfaces ✅
- Basic `List`, `Map`, `Set` usage ✅ (from automation)

---

## Learning Objectives
By the end of this module, you will be able to:
- Choose the right `List`, `Map`, `Set`, and `Queue` implementation for a given use case
- Understand the time complexity of common operations on each collection
- Write generic classes, methods, and bounded type parameters
- Use wildcards (`? extends T`, `? super T`) correctly — the PECS rule
- Understand `Comparable` vs `Comparator` for custom sorting

---

## Core Concepts

### Concept 1 — The Collections Hierarchy

```
Iterable
  └── Collection
        ├── List        → ordered, allows duplicates
        │     ├── ArrayList       — fast random access, O(1) get
        │     ├── LinkedList      — fast insert/delete at ends, O(n) get
        │     └── CopyOnWriteArrayList — thread-safe, expensive writes
        │
        ├── Set         → no duplicates
        │     ├── HashSet         — O(1) add/contains, no order
        │     ├── LinkedHashSet   — insertion order preserved
        │     └── TreeSet         — sorted order, O(log n)
        │
        └── Queue       → FIFO
              ├── ArrayDeque      — best general-purpose Deque/Queue
              ├── PriorityQueue   — heap-based, natural or custom order
              └── LinkedList      — also implements Queue

Map (separate hierarchy — not Collection)
  ├── HashMap           — O(1) get/put, no order
  ├── LinkedHashMap     — insertion order preserved
  ├── TreeMap           — sorted by key, O(log n)
  ├── Hashtable         — legacy, thread-safe but slow (avoid)
  └── ConcurrentHashMap — thread-safe, high-performance
```

---

### Concept 2 — List: ArrayList vs LinkedList

```java
import java.util.*;

public class ListComparison {
    public static void main(String[] args) {

        // ArrayList — backed by an array, grows dynamically
        List<String> arrayList = new ArrayList<>();
        arrayList.add("Alice");       // O(1) amortised
        arrayList.get(0);             // O(1) — great for random access
        arrayList.add(0, "Zara");     // O(n) — shifts all elements right
        arrayList.remove(0);          // O(n) — shifts all elements left

        // Pre-allocate when size is known — avoids resizing
        List<String> preAllocated = new ArrayList<>(1000);

        // LinkedList — doubly-linked nodes
        LinkedList<String> linkedList = new LinkedList<>();
        linkedList.addFirst("Alice"); // O(1) — just pointer updates
        linkedList.addLast("Bob");    // O(1)
        linkedList.get(500);          // O(n) — must traverse from head!
        linkedList.removeFirst();     // O(1)

        // Rule: use ArrayList unless you need frequent insert/remove at head
        // LinkedList is rarely the right choice in modern Java
    }
}

// Immutable lists (Java 9+)
List<String> immutable = List.of("USD", "EUR", "GBP"); // UnsupportedOperationException on modify
List<String> mutable    = new ArrayList<>(List.of("USD", "EUR")); // mutable copy
```

---

### Concept 3 — Map: Choosing the Right Implementation

```java
import java.util.*;

public class MapComparison {
    public static void main(String[] args) {

        // HashMap — most common, O(1) average
        Map<String, Double> fxRates = new HashMap<>();
        fxRates.put("USD", 1.0);
        fxRates.put("EUR", 1.08);
        fxRates.put("GBP", 1.27);
        System.out.println(fxRates.get("EUR")); // 1.08

        // LinkedHashMap — preserves INSERTION order
        Map<String, String> orderedConfig = new LinkedHashMap<>();
        orderedConfig.put("host", "db.bank.com");
        orderedConfig.put("port", "5432");
        orderedConfig.put("db",   "transactions");
        // Iterates in insertion order: host, port, db

        // TreeMap — sorted by KEY (natural or comparator)
        Map<String, Double> sortedRates = new TreeMap<>(fxRates);
        sortedRates.forEach((k, v) -> System.out.println(k + "=" + v));
        // EUR=1.08, GBP=1.27, USD=1.0 (alphabetical)

        // Useful TreeMap operations
        TreeMap<Integer, String> txnById = new TreeMap<>();
        txnById.put(1001, "CREDIT");
        txnById.put(1005, "DEBIT");
        txnById.put(1010, "CREDIT");
        System.out.println(txnById.firstKey());                // 1001
        System.out.println(txnById.lastKey());                 // 1010
        System.out.println(txnById.headMap(1005));             // {1001=CREDIT}
        System.out.println(txnById.subMap(1001, true, 1005, true)); // range
    }
}
```

**Key Map methods to master:**
```java
Map<String, List<String>> groupedTxns = new HashMap<>();

// getOrDefault — safe get
List<String> txns = groupedTxns.getOrDefault("ACC001", new ArrayList<>());

// putIfAbsent — only puts if key not present
groupedTxns.putIfAbsent("ACC001", new ArrayList<>());

// computeIfAbsent — atomically compute if absent (very common pattern!)
groupedTxns.computeIfAbsent("ACC002", k -> new ArrayList<>()).add("T001");
groupedTxns.computeIfAbsent("ACC002", k -> new ArrayList<>()).add("T002");
// {ACC002=[T001, T002]}

// merge — combine values
Map<String, Integer> txnCount = new HashMap<>();
txnCount.merge("DEBIT", 1, Integer::sum);
txnCount.merge("DEBIT", 1, Integer::sum);
System.out.println(txnCount.get("DEBIT")); // 2

// forEach
groupedTxns.forEach((account, transactions) ->
    System.out.println(account + " has " + transactions.size() + " transactions"));
```

---

### Concept 4 — Set: When Order Matters

```java
import java.util.*;

public class SetComparison {
    public static void main(String[] args) {

        // HashSet — fastest, no order guaranteed
        Set<String> currencyCodes = new HashSet<>();
        currencyCodes.add("USD");
        currencyCodes.add("EUR");
        currencyCodes.add("USD"); // duplicate ignored silently
        System.out.println(currencyCodes.size()); // 2

        // contains is O(1) — great for membership testing
        System.out.println(currencyCodes.contains("GBP")); // false

        // LinkedHashSet — insertion order preserved
        Set<String> recentCurrencies = new LinkedHashSet<>();
        recentCurrencies.add("USD");
        recentCurrencies.add("EUR");
        recentCurrencies.add("GBP");
        // iterates: USD, EUR, GBP

        // TreeSet — sorted, O(log n) operations
        Set<Integer> sortedAmounts = new TreeSet<>(List.of(500, 100, 750, 200));
        System.out.println(sortedAmounts); // [100, 200, 500, 750]
        System.out.println(((TreeSet<Integer>)sortedAmounts).floor(300)); // 200
        System.out.println(((TreeSet<Integer>)sortedAmounts).ceiling(300)); // 500

        // Set operations (intersection, union, difference)
        Set<String> set1 = new HashSet<>(Set.of("T001", "T002", "T003"));
        Set<String> set2 = new HashSet<>(Set.of("T002", "T003", "T004"));

        Set<String> union = new HashSet<>(set1); union.addAll(set2);
        Set<String> intersection = new HashSet<>(set1); intersection.retainAll(set2);
        Set<String> difference = new HashSet<>(set1); difference.removeAll(set2);

        System.out.println("Union: " + union);        // [T001, T002, T003, T004]
        System.out.println("Intersection: " + intersection); // [T002, T003]
        System.out.println("Difference: " + difference);    // [T001]
    }
}
```

---

### Concept 5 — Queue, Deque, and PriorityQueue

```java
import java.util.*;

public class QueueDemo {
    public static void main(String[] args) {

        // ArrayDeque — best Queue and Stack implementation
        // As Queue (FIFO)
        Deque<String> transactionQueue = new ArrayDeque<>();
        transactionQueue.offer("T001"); // add to tail — returns false if full
        transactionQueue.offer("T002");
        transactionQueue.offer("T003");
        System.out.println(transactionQueue.poll()); // T001 — remove from head
        System.out.println(transactionQueue.peek()); // T002 — look at head, don't remove

        // As Stack (LIFO)
        Deque<String> undoStack = new ArrayDeque<>();
        undoStack.push("action1"); // add to head
        undoStack.push("action2");
        System.out.println(undoStack.pop()); // action2

        // PriorityQueue — processes elements in priority order (min-heap by default)
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        pq.offer(500);
        pq.offer(100);
        pq.offer(750);
        System.out.println(pq.poll()); // 100 (smallest)
        System.out.println(pq.poll()); // 500

        // Custom priority — max-heap
        PriorityQueue<Integer> maxPQ = new PriorityQueue<>(Comparator.reverseOrder());
        maxPQ.offer(500); maxPQ.offer(100); maxPQ.offer(750);
        System.out.println(maxPQ.poll()); // 750

        // Priority queue of objects
        record Transaction(String id, int priority) {}
        PriorityQueue<Transaction> txnQueue = new PriorityQueue<>(
            Comparator.comparingInt(Transaction::priority).reversed()
        );
        txnQueue.offer(new Transaction("T001", 1));
        txnQueue.offer(new Transaction("T002", 5)); // high priority
        txnQueue.offer(new Transaction("T003", 3));
        System.out.println(txnQueue.poll().id()); // T002
    }
}
```

---

### Concept 6 — Comparable vs Comparator

```java
import java.util.*;

// Comparable — natural ordering, implemented BY the class
public class Transaction implements Comparable<Transaction> {
    private String id;
    private double amount;
    private String date;

    @Override
    public int compareTo(Transaction other) {
        // Natural order: by amount ascending
        return Double.compare(this.amount, other.amount);
    }
}

// Comparator — external ordering, can define multiple
public class TransactionComparators {
    // By amount descending
    public static final Comparator<Transaction> BY_AMOUNT_DESC =
        Comparator.comparingDouble(Transaction::getAmount).reversed();

    // By date, then amount
    public static final Comparator<Transaction> BY_DATE_THEN_AMOUNT =
        Comparator.comparing(Transaction::getDate)
                  .thenComparingDouble(Transaction::getAmount);

    // Null-safe comparator
    public static final Comparator<Transaction> NULL_SAFE_BY_AMOUNT =
        Comparator.nullsLast(Comparator.comparingDouble(Transaction::getAmount));
}

// Usage
List<Transaction> transactions = new ArrayList<>(/* ... */);
Collections.sort(transactions);                            // uses compareTo
transactions.sort(TransactionComparators.BY_AMOUNT_DESC); // uses Comparator
transactions.sort(Comparator.comparing(Transaction::getId).thenComparing(Transaction::getDate));
```

---

### Concept 7 — Generics Fundamentals

Generics give you compile-time type safety. Without them, collections return `Object` and you cast everywhere.

```java
// Without generics — dangerous
List rawList = new ArrayList();
rawList.add("hello");
rawList.add(42); // compiles! runtime ClassCastException waiting to happen
String s = (String) rawList.get(1); // BOOM at runtime

// With generics — safe
List<String> typedList = new ArrayList<>();
typedList.add("hello");
// typedList.add(42); // compile error — caught early!
String s = typedList.get(0); // no cast needed
```

**Generic classes:**
```java
// Generic API response wrapper — you'll write this in Spring Boot
public class ApiResponse<T> {
    private T data;
    private String message;
    private int statusCode;
    private long timestamp;

    public ApiResponse(T data, String message, int statusCode) {
        this.data = data;
        this.message = message;
        this.statusCode = statusCode;
        this.timestamp = System.currentTimeMillis();
    }

    // Static factory methods for common cases
    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(data, "Success", 200);
    }

    public static <T> ApiResponse<T> error(String message, int statusCode) {
        return new ApiResponse<>(null, message, statusCode);
    }

    public T getData() { return data; }
    public String getMessage() { return message; }
    public int getStatusCode() { return statusCode; }
}

// Usage:
ApiResponse<Account> resp = ApiResponse.success(account);
ApiResponse<List<Transaction>> listResp = ApiResponse.success(transactions);
ApiResponse<Void> err = ApiResponse.error("Account not found", 404);
```

---

### Concept 8 — Generic Methods and Bounded Type Parameters ⚠️ Hard

```java
// Generic method
public static <T> List<T> repeat(T element, int times) {
    List<T> result = new ArrayList<>();
    for (int i = 0; i < times; i++) result.add(element);
    return result;
}

// Upper bounded — T must be Number or subclass
public static <T extends Number> double sum(List<T> list) {
    return list.stream().mapToDouble(Number::doubleValue).sum();
}
sum(List.of(1, 2, 3));         // Integer extends Number ✅
sum(List.of(1.5, 2.5, 3.0));   // Double extends Number ✅
// sum(List.of("a", "b"));     // String doesn't extend Number ❌

// Multiple bounds
public static <T extends Comparable<T> & Cloneable> T findMax(List<T> list) {
    return list.stream().max(Comparator.naturalOrder()).orElseThrow();
}
```

---

### Concept 9 — Wildcards and PECS ⚠️ Hard

PECS: **Producer Extends, Consumer Super**

```java
// ? extends T — PRODUCER (you read FROM it)
// Use when: reading elements from a collection
public double sumAmounts(List<? extends Number> amounts) {
    return amounts.stream().mapToDouble(Number::doubleValue).sum();
}
// Accepts: List<Integer>, List<Double>, List<Number>
// Cannot add to it! (compiler doesn't know exact type)

// ? super T — CONSUMER (you write TO it)
// Use when: putting elements into a collection
public void addTransaction(List<? super Integer> list, Integer amount) {
    list.add(amount); // OK — we know it can hold at least Integer
}
// Accepts: List<Integer>, List<Number>, List<Object>

// Unbounded wildcard — when type doesn't matter
public void printAll(List<?> list) {
    list.forEach(System.out::println);
}

// Real-world example combining these:
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    dest.addAll(src);
}
```

---

## Banking Domain Connection

In a core banking system, collections power everything:

```java
import java.util.*;
import java.util.stream.*;

public class LedgerService {

    record Entry(String accountId, String type, double amount, String date) {}

    // Generic page result — used in every banking API
    public record Page<T>(List<T> content, int totalPages, long totalElements, int currentPage) {
        public static <T> Page<T> of(List<T> content, long total, int page, int size) {
            return new Page<>(content, (int) Math.ceil((double) total / size), total, page);
        }
    }

    // Grouped ledger entries by account — used for statement generation
    public static Map<String, List<Entry>> groupByAccount(List<Entry> entries) {
        return entries.stream().collect(Collectors.groupingBy(Entry::accountId));
    }

    // Running balance using LinkedHashMap to preserve order
    public static Map<String, Double> runningBalance(List<Entry> entries) {
        Map<String, Double> balance = new LinkedHashMap<>();
        entries.forEach(e -> balance.merge(
            e.date(),
            "CREDIT".equals(e.type()) ? e.amount() : -e.amount(),
            Double::sum
        ));
        return balance;
    }

    public static void main(String[] args) {
        List<Entry> entries = List.of(
            new Entry("ACC001", "CREDIT", 1000.0, "2024-01-01"),
            new Entry("ACC001", "DEBIT",  200.0,  "2024-01-02"),
            new Entry("ACC002", "CREDIT", 500.0,  "2024-01-01"),
            new Entry("ACC001", "CREDIT", 300.0,  "2024-01-03")
        );

        // Group and summarise
        Map<String, DoubleSummaryStatistics> accountStats = entries.stream()
            .collect(Collectors.groupingBy(
                Entry::accountId,
                Collectors.summarizingDouble(Entry::amount)
            ));

        accountStats.forEach((acc, stats) ->
            System.out.printf("%s: count=%d, sum=%.2f, avg=%.2f%n",
                acc, stats.getCount(), stats.getSum(), stats.getAverage()));

        // PriorityQueue for priority processing (high-value transactions first)
        PriorityQueue<Entry> processingQueue = new PriorityQueue<>(
            Comparator.comparingDouble(Entry::amount).reversed()
        );
        processingQueue.addAll(entries);
        while (!processingQueue.isEmpty()) {
            Entry next = processingQueue.poll();
            System.out.println("Processing: " + next.accountId() + " -> " + next.amount());
        }
    }
}
```

---

## Hands-On Exercises

### Exercise 1 — Right Tool for the Job (Easy)
**Problem:** For each scenario, pick the right collection and justify:
1. Store unique SWIFT codes that need O(1) lookup — ___
2. Process transactions in arrival order, dequeue from front — ___
3. Maintain a leaderboard of top accounts by balance — ___
4. Cache account details with LRU eviction — ___
5. Store transaction audit trail in insertion order — ___

Then implement #2 and #3 with actual data.

---

### Exercise 2 — computeIfAbsent Pattern (Medium)
**Problem:** Given a flat list of `Transaction` objects (with `accountId`, `type`, `amount`), build a nested `Map<String, Map<String, List<Double>>>` where the outer key is `accountId`, inner key is transaction `type`, and value is list of amounts. Do it in a single pass without streams.

```java
// Expected structure:
// {
//   "ACC001": {"DEBIT": [500, 300], "CREDIT": [1200]},
//   "ACC002": {"CREDIT": [800]}
// }
```

---

### Exercise 3 — Generic Result Wrapper (Medium)
**Problem:** Build a generic `Result<T, E extends Exception>` class (like Rust's Result type) that represents either a success value or a failure error. Include methods: `of(T value)`, `error(E exception)`, `isSuccess()`, `getValue()`, `getError()`, `map(Function<T,U>)`.

---

### Exercise 4 — Wildcard Sorting (Hard)
**Problem:** Write a generic method `mergeAndSort(List<? extends T> list1, List<? extends T> list2, Comparator<? super T> comparator)` that returns a new sorted `List<T>` containing all elements from both input lists.

---

### Exercise 5 — LRU Cache with LinkedHashMap (Hard)
**Problem:** Implement a generic `LruCache<K, V>` with a configurable maximum size. When full, evict the least-recently-used entry. Use `LinkedHashMap` with access order.

```java
// Starter:
public class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxSize;
    // Implement removeEldestEntry and necessary constructors
}
```

---

## Common Mistakes to Avoid

1. **Using `LinkedList` as a general List** — Almost always, `ArrayList` is faster because of CPU cache locality. `LinkedList` only wins if you're doing O(1) insert/delete at both ends frequently (use `ArrayDeque` instead).

2. **Iterating and modifying a collection simultaneously** — Causes `ConcurrentModificationException`. Use `Iterator.remove()` or collect into a new list then replace.

3. **Ignoring HashMap's load factor** — Default is 0.75. If you know the size upfront, pre-size it: `new HashMap<>(expectedSize / 0.75 + 1)` to avoid rehashing.

4. **Using raw types** — `List list = new ArrayList();` loses type safety. Always parameterise.

5. **Mutating a collection while streaming it** — Don't `add`/`remove` from a list inside a `forEach` or stream pipeline on that same list.

---

## Interview Questions

**Q1: What's the difference between `ArrayList` and `LinkedList`?**
- ArrayList: backed by array, O(1) random access, O(n) insert/delete in middle, better cache performance
- LinkedList: doubly linked nodes, O(1) insert/delete at ends, O(n) random access
- In practice, prefer ArrayList; use ArrayDeque for queue/stack operations

**Q2: How does `HashMap` work internally?**
- Array of buckets, each bucket is a linked list (or tree in Java 8+ when bucket size > 8)
- Key's `hashCode()` determines bucket index; `equals()` handles collisions
- Load factor (default 0.75) triggers resize/rehash when exceeded
- Average O(1) get/put, worst case O(n) on hash collision (degraded to O(log n) with tree)

**Q3: What is the difference between `HashMap`, `LinkedHashMap`, and `TreeMap`?**
- HashMap: no order guarantee, O(1) ops
- LinkedHashMap: maintains insertion order, slightly slower than HashMap
- TreeMap: maintains key sort order, O(log n) ops

**Q4: What is `ConcurrentHashMap` and when do you use it?**
- Thread-safe HashMap alternative — uses segment-level locking (Java 7) / CAS operations (Java 8+)
- Use when multiple threads read/write the same map
- Never use `Hashtable` — it's legacy and synchronises the entire map

**Q5: Explain PECS**
- Producer Extends, Consumer Super — mnemonic for wildcard use
- Read from `List<? extends T>` (you're consuming what the list produces)
- Write to `List<? super T>` (you're producing what the list consumes)

**Q6: What's the difference between `Comparable` and `Comparator`?**
- `Comparable.compareTo` — defined in the class, single natural ordering
- `Comparator.compare` — defined externally, multiple orderings possible, functional interface
- Use `Comparable` for "default" sort; `Comparator` for flexible/ad-hoc sorting

**Q7: Why does `HashSet` not allow duplicates?**
- Internally backed by `HashMap` — elements are keys, value is a constant `PRESENT`
- `add(e)` calls `map.put(e, PRESENT)` — if key already exists, it's overwritten with same value
- Uniqueness is determined by `hashCode()` + `equals()` — so you must override both

---

## Further Reading
1. **Baeldung** — [Java Collections Interview Questions](https://www.baeldung.com/java-collections-interview-questions)
2. **Oracle Docs** — [Collections Framework Overview](https://docs.oracle.com/en/java/docs/api/java.base/java/util/doc-files/coll-overview.html)
3. **Amigoscode** — Java Collections on YouTube
4. **Book** — *Effective Java* by Joshua Bloch (3rd ed.) — Items 28–33 on generics
5. **Baeldung** — [Guide to HashMap in Java](https://www.baeldung.com/java-hashmap)

---

## Checklist — Before Moving On
- [ ] I can explain when to use each List, Map, Set implementation
- [ ] I understand `HashMap` internal working (hashCode, equals, buckets)
- [ ] I can write a generic class and method with bounded type parameters
- [ ] I can explain PECS and use wildcards correctly
- [ ] I've implemented the LRU cache exercise
- [ ] I can answer all 7 interview questions
