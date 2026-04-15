# Module 1.6 — JVM Memory & Garbage Collection

## Overview
You don't configure the JVM to pass tests. You configure it so a banking service handles 10,000 requests/second without random pauses or OOM crashes. This module covers heap structure, object lifecycle, GC algorithms, memory leaks, and how to profile and tune JVM settings. This knowledge is what separates senior engineers from junior ones in production incidents.

**Why it matters:** JVM tuning questions appear in senior Java interviews. More importantly, when your service has an OOM or GC pause spike at 3am, you need to diagnose it fast.

**Estimated time:** 6–8 hours

---

## Prerequisites
- Module 1.5 — Concurrency ✅ (GC and concurrency interact)
- Basic command line usage ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Describe the JVM memory model (heap regions, metaspace, stack, native memory)
- Explain how GC algorithms work (Serial, Parallel, G1, ZGC)
- Identify and fix common memory leak patterns
- Read and interpret GC logs
- Use basic profiling tools (VisualVM, jmap, jstat)
- Choose appropriate JVM flags for a production service

---

## Core Concepts

### Concept 1 — JVM Memory Layout

```
JVM Memory
├── Heap (controlled by -Xms, -Xmx)
│     ├── Young Generation
│     │     ├── Eden Space      ← new objects born here
│     │     ├── Survivor S0     ← objects that survived 1 GC
│     │     └── Survivor S1     ← objects that survived 2 GCs
│     └── Old Generation (Tenured) ← long-lived objects promoted here
│
├── Metaspace (Java 8+, replaces PermGen)
│     └── Class metadata, static variables, interned strings
│
├── Stack (per thread)    ← method frames, local variables, references (NOT objects)
│
└── Native Memory (off-heap)
      └── NIO buffers, JIT compiled code (Code Cache), GC internal data
```

**Key mental model:** Objects live on the heap. References to them live on the stack. When no reference on the stack (or anywhere reachable from a root) points to a heap object, it becomes eligible for GC.

---

### Concept 2 — Object Lifecycle and GC Triggers

```java
public class ObjectLifecycle {
    public static void main(String[] args) {

        // 1. Object created — allocated in Eden
        Account acc = new Account("ACC001", 5000.0);

        // 2. acc goes out of scope (or set to null) → eligible for GC
        acc = null; // no longer reachable

        // 3. Minor GC (Young GC) — triggered when Eden is full
        //    Live objects in Eden → Survivor S0
        //    Live objects in S0 → S1 (or promoted if old enough)
        //    Eden is wiped clean

        // 4. Major GC (Old Gen GC) — triggered when Old Gen is full
        //    All reachable objects kept, unreachable ones collected
        //    This is the "stop-the-world" pause you hear about

        // JVM determines reachability by GC roots:
        // - Local variables in all active threads
        // - Static variables
        // - JNI references
        // Any object reachable from a root is ALIVE; everything else is garbage

        // You can suggest (but not force) GC:
        System.gc(); // hint only — JVM may ignore
    }
}
```

---

### Concept 3 — GC Algorithms

| Algorithm | Flag | Pause Type | Best For |
|-----------|------|------------|---------|
| Serial GC | `-XX:+UseSerialGC` | Stop-the-world | Single-core, small apps |
| Parallel GC | `-XX:+UseParallelGC` | Stop-the-world (parallel threads) | Throughput-focused batch |
| G1 GC | `-XX:+UseG1GC` (default Java 9+) | Short, incremental pauses | General-purpose, < 4GB heap |
| ZGC | `-XX:+UseZGC` | Sub-millisecond pauses | Low-latency, large heaps (Java 15+) |
| Shenandoah | `-XX:+UseShenandoahGC` | Sub-millisecond pauses | Low-latency (Red Hat JVM) |

```bash
# G1 GC — recommended for banking services (Java 11+)
java -XX:+UseG1GC \
     -Xms512m -Xmx2g \
     -XX:MaxGCPauseMillis=200 \    # target max pause time (hint)
     -XX:G1HeapRegionSize=8m \
     -XX:+PrintGCDetails \
     -XX:+PrintGCDateStamps \
     -Xloggc:/var/log/app/gc.log \
     -jar banking-service.jar
```

---

### Concept 4 — Common Memory Leak Patterns

```java
// 1. Static collections accumulating references
public class CacheService {
    // ❌ This cache NEVER evicts — grows forever
    private static final Map<String, byte[]> cache = new HashMap<>();

    public void cache(String key, byte[] data) {
        cache.put(key, data); // added but never removed → OOM
    }

    // ✅ Use LRU or bounded cache with eviction
    private static final Map<String, byte[]> safeCache =
        Collections.synchronizedMap(new LinkedHashMap<>(100, 0.75f, true) {
            @Override protected boolean removeEldestEntry(Map.Entry eldest) {
                return size() > 100; // evict when over 100 entries
            }
        });
}

// 2. ThreadLocal not cleaned up (in thread pools)
public class RequestFilter {
    private static final ThreadLocal<String> requestId = new ThreadLocal<>();

    public void handle(HttpRequest request) {
        requestId.set(request.getId()); // set for this thread

        try {
            processRequest(request);
        } finally {
            requestId.remove(); // ✅ MUST remove — thread is reused, value persists!
        }
    }
}

// 3. Listeners/callbacks not deregistered
class EventBus {
    private static final List<EventListener> listeners = new ArrayList<>();

    // ❌ Listeners added but never removed — their objects can't be GC'd
    public static void subscribe(EventListener listener) {
        listeners.add(listener);
    }

    // ✅ Use WeakReference so listener can be GC'd if no other refs exist
    private static final List<WeakReference<EventListener>> weakListeners = new ArrayList<>();
    public static void subscribeWeak(EventListener listener) {
        weakListeners.add(new WeakReference<>(listener));
    }
}

// 4. Resource leaks (streams, connections not closed)
// ❌
InputStream is = new FileInputStream("txns.csv");
process(is); // if process() throws, is is never closed!

// ✅ try-with-resources
try (InputStream is = new FileInputStream("txns.csv")) {
    process(is);
}
```

---

### Concept 5 — Understanding OOM Errors

```
java.lang.OutOfMemoryError: Java heap space
  → Heap is full of live objects, or memory leak in old gen
  → Fix: increase -Xmx, fix leak, use profiler to find what's holding objects

java.lang.OutOfMemoryError: GC overhead limit exceeded
  → JVM spending > 98% of time in GC, recovering < 2% heap
  → Fix: increase heap, reduce object creation rate, fix leak

java.lang.OutOfMemoryError: Metaspace
  → Too many classes loaded (class loaders not released, dynamic class generation)
  → Fix: -XX:MaxMetaspaceSize=512m, investigate class loading

java.lang.OutOfMemoryError: Direct buffer memory
  → Off-heap NIO buffers (Netty) exceeded limit
  → Fix: -XX:MaxDirectMemorySize=1g

java.lang.StackOverflowError
  → Stack too deep (infinite recursion usually)
  → Fix: find the recursive cycle, increase -Xss if legitimately deep recursion
```

---

### Concept 6 — Profiling Tools

```bash
# jstat — monitor GC stats for a running JVM
# Find the PID:
jps -l

# Monitor GC every 1 second for 20 samples:
jstat -gcutil <PID> 1000 20

# Output columns: S0 S1 E O M YGC YGCT FGC FGCT GCT
# S0/S1 = Survivor 0/1 utilisation %
# E     = Eden utilisation %
# O     = Old Gen utilisation %
# YGC   = Young GC count
# FGCT  = Full GC time (cumulative seconds)

# Produce heap dump (for leak analysis):
jmap -dump:format=b,file=heap.hprof <PID>

# Trigger GC (use in debugging only):
jcmd <PID> GC.run

# Print JVM flags:
jcmd <PID> VM.flags

# Analyse heap dump:
# Open heap.hprof in Eclipse MAT (Memory Analyzer Tool) — free tool
# Look for: largest object retainers, dominator tree, leak suspects
```

---

### Concept 7 — Key JVM Flags for Production

```bash
# Heap sizing
-Xms512m              # Initial heap size (set equal to Xmx to avoid resizing pauses)
-Xmx2g                # Maximum heap size

# GC selection
-XX:+UseG1GC          # Use G1 (default in Java 9+)
-XX:MaxGCPauseMillis=200 # Target max pause (G1 will try to meet this)

# GC logging (Java 11+)
-Xlog:gc*:file=/var/log/gc.log:time,uptime:filecount=5,filesize=20m

# Crash diagnosis
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/dumps/

# Performance
-server               # Server JIT compilation (usually default for 64-bit JVMs)
-XX:+TieredCompilation # Default — let JVM decide between C1 and C2 JIT
```

---

## Banking Domain Connection

A Deutsche Bank trading system or payment gateway processes millions of transactions per day. JVM tuning is critical:

```
Scenario: Payment gateway API (10k req/sec peak)
- Service: Spring Boot JAR
- Heap: 4GB (2x2GB for safety headroom)
- GC: G1GC with MaxGCPauseMillis=100ms (SLA: 99th percentile < 200ms)
- Young Gen: ~25% of heap (frequent minor GC is better than rare major GC)
- Threads: 200 (each Tomcat worker thread). Stack per thread: default 512k
  → 200 threads * 512k = 100MB of stack — not from heap!

Monitoring metrics to watch:
- GC pause duration (alert if > 200ms)
- GC frequency (alert if > 5 full GCs per hour)
- Old gen growth rate (should be stable — if growing, you have a leak)
- Metaspace (should plateau after warmup — if growing, class loader leak)

JVM flags for this service:
-Xms2g -Xmx4g
-XX:+UseG1GC
-XX:MaxGCPauseMillis=100
-XX:G1HeapRegionSize=16m
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/dumps/
-Xlog:gc*:file=/var/log/gc.log:time,uptime:filecount=10,filesize=10m
```

---

## Hands-On Exercises

### Exercise 1 — Simulate GC Behaviour (Easy)
**Problem:** Write a program that creates 10,000 objects in a loop, measures the time, then sets them all to null and calls `System.gc()`. Run it with `-verbose:gc` and observe GC events. Try with different `-Xmx` values (64m, 128m, 256m) and see how GC frequency changes.

---

### Exercise 2 — Find the Memory Leak (Medium)
**Problem:** The following class has a memory leak. Identify it and fix it.
```java
public class SessionManager {
    private static final Map<String, UserSession> activeSessions = new HashMap<>();

    public void createSession(String sessionId, User user) {
        activeSessions.put(sessionId, new UserSession(sessionId, user, LocalDateTime.now()));
    }
    // Sessions are never removed, even after expiry...
    // Fix: add expiry check and eviction mechanism
}
```

---

### Exercise 3 — jstat Analysis (Medium)
**Problem:** Run any Spring Boot application (even the one you'll build in Phase 3) locally. Use `jps` to get its PID, then run `jstat -gcutil <PID> 1000 30` for 30 seconds while sending it requests. Record and interpret the output — is old gen growing? How long are GC pauses?

---

### Exercise 4 — WeakReference Cache (Hard)
**Problem:** Implement an `AccountCache` using `WeakHashMap` where cache entries can be GC'd when memory is needed. Test that:
1. Entries are accessible while strong references exist
2. After strong references are released and `System.gc()` is called, entries may be GC'd

---

### Exercise 5 — JVM Tuning for Banking Service (Hard)
**Problem:** Given this specification:
- Banking API: 500 MB average heap usage, peak 1.2 GB
- SLA: max 150ms GC pauses
- Java 17, 4 CPU cores, 8 GB RAM, Linux
- 100 concurrent request threads

Write the complete JVM startup command with all necessary flags and justify each flag's value. Document what metrics you'd monitor and what alerts you'd set.

---

## Common Mistakes to Avoid

1. **Setting `-Xms` much lower than `-Xmx`** — causes heap resizing during warm-up which triggers full GC. Set them equal in production.

2. **Using `System.gc()` in production code** — suggests to GC, may trigger a stop-the-world pause at the wrong time. Never use in application code.

3. **Generating too many short-lived objects in hot paths** — triggers excessive minor GCs. Use object pools, primitives, or preallocated buffers in hot code.

4. **Not enabling heap dumps on OOM** — when OOM happens, you have no heap dump to analyse. Always set `-XX:+HeapDumpOnOutOfMemoryError`.

5. **Ignoring Metaspace growth** — forgetting to set `-XX:MaxMetaspaceSize` can allow Metaspace to grow until the OS is exhausted.

---

## Interview Questions

**Q1: Explain the JVM heap structure.**
- Young generation (Eden + 2 Survivors) for short-lived objects
- Old generation for long-lived objects
- Objects promoted from young to old when they survive enough minor GCs (threshold configurable)

**Q2: What is the difference between minor GC and full GC?**
- Minor GC: collects young generation only, very fast (< 10ms typically), stop-the-world but short
- Full GC: collects entire heap (young + old), much slower (100ms–seconds), can cause latency spikes

**Q3: What is G1GC and why is it preferred?**
- Garbage-First GC: divides heap into equal-sized regions, prioritises collecting regions with most garbage first
- Designed for large heaps with predictable pause times (configurable target)
- Default since Java 9; better than Parallel GC for most server workloads

**Q4: How do you diagnose a memory leak in Java?**
- Monitor old gen growth over time (jstat, Prometheus JVM metrics)
- Take heap dump (jmap or `-XX:+HeapDumpOnOutOfMemoryError`)
- Analyse with Eclipse MAT — look at dominator tree and "leak suspects" report
- Common causes: static collections, ThreadLocal, unclosed streams, listener callbacks

**Q5: What's the difference between stack and heap?**
- Stack: per-thread, stores method frames and local variable references, LIFO, fast, limited size (~512k)
- Heap: shared across all threads, stores all objects, managed by GC, larger and slower

**Q6: What causes `OutOfMemoryError: Metaspace`?**
- Excessive class loading without class loader cleanup
- Often seen with frameworks that generate classes at runtime (Hibernate proxies, CGLIB in Spring)
- Fix: set `-XX:MaxMetaspaceSize`, investigate class loader leaks with profiler

**Q7: How does `WeakReference` differ from a regular reference?**
- Strong reference: object not GC'd as long as reference exists
- `WeakReference`: object can be GC'd when only weak references remain (next GC cycle)
- Use in caches where you want entries to be automatically evicted when memory is scarce

---

## Further Reading
1. **Book** — *Java Performance: The Definitive Guide* by Scott Oaks — Chapters 3–7
2. **Oracle Docs** — [Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/17/gctuning/)
3. **Baeldung** — [JVM Garbage Collectors](https://www.baeldung.com/jvm-garbage-collectors)
4. **Eclipse MAT** — [Memory Analyzer Tool](https://www.eclipse.org/mat/) — download and practice
5. **Telusko / Java Brains** — JVM Memory management on YouTube

---

## Checklist — Before Moving On
- [ ] I can draw the JVM heap structure from memory
- [ ] I know what triggers minor vs full GC
- [ ] I can identify 4 common memory leak patterns
- [ ] I understand what each OOM error type means
- [ ] I've run jstat against a running JVM and interpreted the output
- [ ] I can write JVM startup flags for a production banking service
- [ ] I can answer all interview questions without notes
