# Module 5.6 — Redis Caching

## Overview
Redis is an in-memory data store used for caching, sessions, rate limiting, and distributed locks. Caching frequently accessed data dramatically reduces database load and API response times. This module covers Spring Cache abstraction, Redis configuration, cache strategies, and when NOT to cache.

**Estimated time:** 4–5 hours

## When to Cache vs When NOT To

```
✅ Cache these:
- Reference data (currency codes, country codes) — changes rarely
- User profile data — read far more than written
- Account balance for display (with short TTL, acceptable to show slightly stale)
- Rate lookup tables (FX rates, fee schedules)
- Authentication tokens (JWT blacklist, refresh tokens)

❌ Don't cache these:
- Real-time transaction data — must be fresh for compliance
- Balance for debit/credit decisions — MUST read from source of truth (DB)
- Security-sensitive data without encryption
- High-write, low-read data — cache overhead outweighs benefit
```

## Core Concepts

### Concept 1 — Spring Cache with Redis

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      password: ${REDIS_PASSWORD:}
      timeout: 2000ms
  cache:
    type: redis
    redis:
      time-to-live: 300000  # 5 minutes default TTL
```

```java
@SpringBootApplication
@EnableCaching
public class BankingApiApplication { /* ... */ }
```

### Concept 2 — Cache Annotations

```java
@Service
public class AccountService {

    // @Cacheable: Check cache first; if miss, call method and cache result
    // Key = accountId value; TTL = 5 minutes (from config)
    @Cacheable(value = "accounts", key = "#accountId",
               unless = "#result == null") // don't cache null
    public AccountResponse getAccount(String accountId) {
        log.debug("Cache MISS for account: {}", accountId);
        return accountRepository.findById(accountId)
            .map(mapper::toResponse)
            .orElseThrow(() -> new AccountNotFoundException(accountId));
    }

    // @CachePut: ALWAYS call method AND update cache
    // Use this for update operations
    @CachePut(value = "accounts", key = "#accountId")
    public AccountResponse updateAccount(String accountId, AccountUpdateRequest req) {
        // ... update logic ...
        return updatedResponse;
    }

    // @CacheEvict: Remove from cache when data changes
    @CacheEvict(value = "accounts", key = "#accountId")
    public void deleteAccount(String accountId) {
        accountRepository.deleteById(accountId);
    }

    // @CacheEvict allEntries — clear entire cache
    @CacheEvict(value = "fxRates", allEntries = true)
    @Scheduled(cron = "0 0 * * * *") // hourly — clear stale FX rates
    public void clearFxRateCache() {
        log.info("Clearing FX rate cache");
    }
}
```

### Concept 3 — Manual Redis Operations

```java
@Service
public class TokenBlacklistService {

    private final StringRedisTemplate redisTemplate;

    // Add invalidated JWT to blacklist (needed for logout before expiry)
    public void blacklistToken(String token, Duration ttl) {
        redisTemplate.opsForValue().set("blacklist:" + token, "1", ttl);
    }

    public boolean isBlacklisted(String token) {
        return redisTemplate.hasKey("blacklist:" + token);
    }

    // Rate limiting counter
    public boolean isRateLimited(String userId) {
        String key = "rate:transfer:" + userId;
        Long count = redisTemplate.opsForValue().increment(key);
        if (count == 1) redisTemplate.expire(key, Duration.ofMinutes(1)); // first call sets TTL
        return count > 10; // max 10 transfers per minute
    }
}
```

### Concept 4 — Cache Invalidation Strategy

```
"There are only two hard things in Computer Science: cache invalidation and naming things."

Cache invalidation approaches:

1. TTL-based (Time-To-Live) — simplest
   - Cache expires automatically after N seconds
   - Simple but data may be stale up to TTL
   - Good for: reference data, non-critical account display

2. Event-driven invalidation — more complex but fresher
   - On update: @CacheEvict the stale key
   - Real-time but requires careful coordination
   - Good for: account status, KYC status

3. Write-through — update cache on every write
   - @CachePut on every update
   - Always fresh but doubles write cost
   - Good for: user profiles, account metadata

Banking rule: for DECISIONS (approve/deny transfer), NEVER use cache. Always read from DB.
```

## Interview Questions

**Q1:** What is a cache hit vs cache miss?
- Hit: data found in cache; served from memory (fast, no DB call)
- Miss: data not in cache; DB query executed; result stored in cache

**Q2:** What is cache eviction vs TTL?
- TTL: automatic expiry after time period
- Eviction: explicit removal on data change (@CacheEvict)
- LRU (eviction policy): Least Recently Used — removes least recently accessed entries when cache is full

**Q3:** What are the risks of caching in a banking system?
- Stale data for critical decisions (balance check before transfer — must read from DB)
- Cache stampede (many requests simultaneously miss and hit DB — use distributed locks)
- Security (sensitive data in cache must be encrypted, access-controlled)

**Q4:** What is the difference between Redis and Memcached?
- Redis: persistent (optional), data structures (list, set, sorted set, hash), pub/sub, Lua scripting, atomic operations
- Memcached: simpler, keys → values only, no persistence, faster for simple get/set

## Checklist — Before Moving On
- [ ] I can configure Spring Cache with Redis
- [ ] I understand @Cacheable, @CachePut, @CacheEvict and when to use each
- [ ] I know which banking data should NEVER be cached
- [ ] I've implemented a rate limiter using Redis counters
