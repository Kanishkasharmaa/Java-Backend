# Module 5.2 — Spring Cloud & Service Discovery

## Overview
In a microservices architecture, services need to find each other dynamically — IP addresses change with every deployment. Service Discovery solves this. This module covers Eureka, Spring Cloud LoadBalancer, and Spring Cloud Config.

**Estimated time:** 4–5 hours

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│              SERVICE DISCOVERY FLOW                       │
│                                                           │
│  Account Service      ┌──────────────────┐               │
│  (starts up) ─────────▶  Eureka Server   │               │
│  "I'm at 10.0.1.5:8081"│  (service registry)│            │
│                        └────────┬─────────┘               │
│  Transaction Service            │                          │
│  (wants to call Account) ───────┘                         │
│  "Where is account-service?"                              │
│  Eureka: "10.0.1.5:8081" or "10.0.1.6:8081"             │
│                                                           │
│  Load balancer picks one instance → call made            │
└──────────────────────────────────────────────────────────┘
```

## Core Concepts

### Concept 1 — Eureka Server Setup

```xml
<!-- Eureka Server pom.xml -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableEurekaServer
public class ServiceRegistryApplication {
    public static void main(String[] args) {
        SpringApplication.run(ServiceRegistryApplication.class, args);
    }
}
```

```yaml
# application.yml (Eureka Server)
server:
  port: 8761
spring:
  application:
    name: eureka-server
eureka:
  client:
    register-with-eureka: false  # server doesn't register with itself
    fetch-registry: false
  server:
    wait-time-in-ms-when-sync-empty: 0
```

### Concept 2 — Eureka Client (each microservice)

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
# application.yml (any microservice)
spring:
  application:
    name: account-service  # this is how other services will find you
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true
```

### Concept 3 — Service-to-Service Calls with Feign

```java
// Declare Feign client in Transaction Service to call Account Service
@FeignClient(name = "account-service") // "account-service" = name in Eureka
public interface AccountServiceClient {

    @GetMapping("/api/v1/accounts/{id}")
    AccountResponse getAccount(@PathVariable String id);

    @PatchMapping("/api/v1/accounts/{id}/balance")
    AccountResponse updateBalance(@PathVariable String id,
                                  @RequestBody BalanceUpdateRequest req);
}

// Use in TransactionService
@Service
public class TransactionService {
    private final AccountServiceClient accountClient; // injected by Spring

    public TransferResult transfer(TransferRequest req) {
        AccountResponse from = accountClient.getAccount(req.getFromAccountId());
        // ... business logic ...
    }
}

// Main class needs:
@SpringBootApplication
@EnableFeignClients
public class TransactionServiceApplication { /* ... */ }
```

### Concept 4 — Resilience with Circuit Breaker

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

```java
@FeignClient(name = "account-service", fallback = AccountServiceFallback.class)
public interface AccountServiceClient {
    @GetMapping("/api/v1/accounts/{id}")
    AccountResponse getAccount(@PathVariable String id);
}

@Component
public class AccountServiceFallback implements AccountServiceClient {
    @Override
    public AccountResponse getAccount(String id) {
        // Return cached/default response when account service is down
        return AccountResponse.UNAVAILABLE;
    }
}
```

## Interview Questions

**Q1:** What problem does service discovery solve?
- In dynamic environments (cloud, containers), IPs change. Service discovery provides a registry where services announce their location; clients query the registry instead of hardcoding IPs.

**Q2:** What is the difference between client-side and server-side load balancing?
- Server-side (traditional): load balancer (nginx/AWS ALB) sits in front, routes traffic
- Client-side (Eureka + Spring Cloud LoadBalancer): client gets list of instances from registry, picks one itself

**Q3:** What is a Circuit Breaker pattern?
- Prevents cascading failure: if a service is failing repeatedly, "open" the circuit (stop calling it) and use fallback
- After a timeout, "half-open": try a probe request; if success, close circuit again

## Checklist — Before Moving On
- [ ] I can set up a Eureka server and register services
- [ ] I can write a Feign client for service-to-service calls
- [ ] I understand client-side load balancing
- [ ] I can implement a fallback for circuit breaker scenarios
