# Module 5.4 — Inter-Service Communication

## Overview
How do microservices talk to each other? Two main approaches: synchronous (REST, gRPC) and asynchronous (Kafka, RabbitMQ). This module covers when to use each, implementation patterns, and handling failures gracefully.

**Estimated time:** 4–5 hours

## Synchronous vs Asynchronous Communication

```
Synchronous (REST/gRPC):
  Caller waits for response
  ✅ Simple request-response pattern
  ✅ Immediate result
  ❌ Caller blocked if callee is slow/down
  ❌ Cascading failures
  Use for: "What is account balance?" (needs immediate answer)

Asynchronous (Kafka/RabbitMQ):  
  Caller publishes message, continues
  ✅ Decoupled (caller doesn't care if consumer is down)
  ✅ High throughput
  ✅ Natural for event-driven flows
  ❌ No immediate result (eventual consistency)
  ❌ More complex (retry, DLQ, ordering)
  Use for: "Notify customer of transfer" (don't need to wait)
```

## Core Concepts

### Concept 1 — REST with RestTemplate / WebClient

```java
// RestTemplate (synchronous, classic)
@Service
public class AccountServiceClient {

    private final RestTemplate restTemplate;
    private final String accountServiceUrl;

    public AccountResponse getAccount(String accountId) {
        try {
            return restTemplate.getForObject(
                accountServiceUrl + "/api/v1/accounts/" + accountId,
                AccountResponse.class);
        } catch (HttpClientErrorException.NotFound e) {
            throw new AccountNotFoundException(accountId);
        } catch (HttpServerErrorException e) {
            throw new ServiceUnavailableException("account-service", e);
        }
    }
}

// WebClient (reactive, non-blocking — for high-throughput scenarios)
@Service
public class ReactiveAccountClient {

    private final WebClient webClient;

    public Mono<AccountResponse> getAccount(String accountId) {
        return webClient.get()
            .uri("/api/v1/accounts/{id}", accountId)
            .retrieve()
            .onStatus(HttpStatus::is4xxClientError, r -> 
                Mono.error(new AccountNotFoundException(accountId)))
            .onStatus(HttpStatus::is5xxServerError, r ->
                Mono.error(new ServiceUnavailableException("account-service")))
            .bodyToMono(AccountResponse.class)
            .timeout(Duration.ofSeconds(3))  // timeout!
            .retryWhen(Retry.fixedDelay(2, Duration.ofSeconds(1))); // retry twice
    }
}
```

### Concept 2 — Resilience Patterns

```java
// Circuit Breaker with Resilience4j
@Service
public class AccountServiceClient {

    @CircuitBreaker(name = "accountService", fallbackMethod = "fallbackGetAccount")
    @TimeLimiter(name = "accountService")
    @Retry(name = "accountService")
    public CompletableFuture<AccountResponse> getAccount(String accountId) {
        return CompletableFuture.supplyAsync(() ->
            restTemplate.getForObject(url + "/api/v1/accounts/" + accountId, AccountResponse.class));
    }

    // Fallback — called when circuit is open or call fails
    public CompletableFuture<AccountResponse> fallbackGetAccount(String accountId, Throwable t) {
        log.warn("Circuit breaker open for account-service, returning cached/default: {}", accountId);
        return CompletableFuture.completedFuture(AccountResponse.unavailable(accountId));
    }
}
```

```yaml
# application.yml — Resilience4j config
resilience4j:
  circuitbreaker:
    instances:
      accountService:
        slidingWindowSize: 10         # track last 10 calls
        failureRateThreshold: 50      # open if 50% fail
        waitDurationInOpenState: 10s  # wait 10s before trying again
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      accountService:
        maxAttempts: 3
        waitDuration: 1s
  timelimiter:
    instances:
      accountService:
        timeoutDuration: 3s
```

## Banking Domain Connection

Fund transfer flow using both sync and async:
```
1. Client → Transfer API (sync call — validate, reserve funds)
2. Transfer API → Account Service (sync — check balance, debit)
3. Transfer API → SWIFT/SEPA Gateway (sync — submit payment order, get ref#)
4. Transfer API → Kafka (async — publish TransactionCompleted event)
5. Notification Service ← Kafka (async — send SMS/email to customer)
6. Audit Service ← Kafka (async — record compliance trail)
7. Fraud Service ← Kafka (async — ML analysis of pattern)
```

Rule: anything the customer waits for = sync. Everything background = async.

## Interview Questions

**Q1:** When should you use synchronous vs asynchronous communication?
- Sync: need immediate result, simple request-response, real-time user-facing operations
- Async: background tasks, multiple consumers, high throughput, eventual consistency acceptable

**Q2:** What is the Circuit Breaker pattern?
- Track success/failure rate. If failures exceed threshold → "open circuit" → stop calling the failing service and use fallback. After timeout → "half open" → test with one call. If succeeds → close circuit.

**Q3:** How do you handle timeout in inter-service communication?
- Always set connection and read timeouts. Use circuit breakers. Fail fast, don't cascade.

## Checklist — Before Moving On
- [ ] I can implement service-to-service REST calls with proper error handling
- [ ] I understand circuit breaker: closed → open → half-open states
- [ ] I know when to choose sync vs async communication
