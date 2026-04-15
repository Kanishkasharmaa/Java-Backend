# Module 5.3 — API Gateway Pattern

## Overview
An API Gateway is the single entry point for all client requests in a microservices system. Instead of clients calling each service directly, they call the gateway, which routes, authenticates, rate-limits, and transforms requests.

**Estimated time:** 3–4 hours

## Architecture

```
Client (Mobile/Web)
        │
        ▼
┌─────────────────┐
│   API Gateway   │ ← Spring Cloud Gateway
│ (port 8080)     │
│                 │
│ ● Authentication│
│ ● Rate Limiting │
│ ● Routing       │
│ ● Load Balancing│
└────────┬────────┘
         │
    ┌────┴────────────────────────────────┐
    ▼                ▼                    ▼
Account          Transaction          Notification
Service          Service              Service
(port 8081)      (port 8082)          (port 8083)
```

## Core Concepts

### Concept 1 — Spring Cloud Gateway Setup

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: account-service
          uri: lb://account-service      # lb:// = load-balanced via Eureka
          predicates:
            - Path=/api/v1/accounts/**  # route these paths to account-service
          filters:
            - StripPrefix=0             # don't strip the path

        - id: transaction-service
          uri: lb://transaction-service
          predicates:
            - Path=/api/v1/transactions/**

      default-filters:
        - AddRequestHeader=X-Gateway-Source, banking-gateway
        - AddResponseHeader=X-Content-Type-Options, nosniff
```

### Concept 2 — JWT Authentication at Gateway

```java
@Component
public class JwtAuthenticationFilter implements GlobalFilter, Ordered {

    private final JwtUtil jwtUtil;

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getPath().toString();

        // Skip auth for login endpoint
        if (path.contains("/auth/login")) return chain.filter(exchange);

        // Extract and validate JWT
        String token = extractToken(exchange.getRequest());
        if (token == null || !jwtUtil.isValid(token)) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        // Add user info to headers for downstream services
        return chain.filter(exchange.mutate()
            .request(r -> r.header("X-User-Id", jwtUtil.extractUserId(token)))
            .build());
    }

    @Override public int getOrder() { return -1; } // run before other filters
}
```

### Concept 3 — Rate Limiting

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: account-service
          uri: lb://account-service
          predicates:
            - Path=/api/v1/accounts/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100   # refill 100 tokens/sec
                redis-rate-limiter.burstCapacity: 200    # max burst
                key-resolver: "#{@userKeyResolver}"      # rate limit per user
```

## Interview Questions

**Q1:** What does an API Gateway do?
- Single entry point; authentication/authorization, request routing, rate limiting, SSL termination, request/response transformation, logging

**Q2:** What is the difference between API Gateway and Load Balancer?
- Load balancer: distributes traffic to identical instances of same service
- API Gateway: routes to different services, adds cross-cutting concerns (auth, rate limiting)

**Q3:** What is Rate Limiting and why is it important in banking?
- Throttle requests per user/IP to prevent abuse (DDoS, brute force on login)
- Token Bucket algorithm: tokens refilled at fixed rate; each request consumes one token

## Checklist — Before Moving On
- [ ] I can configure Spring Cloud Gateway routing rules
- [ ] I understand what cross-cutting concerns the gateway handles
- [ ] I can implement a simple JWT filter in the gateway
