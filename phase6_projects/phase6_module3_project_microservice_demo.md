# Project 6.3 — Microservice Demo (Account + Transaction + Notification)

## Overview
A minimal 3-service microservices demo showing service discovery, Feign client calls, and Kafka event-driven communication. This demonstrates you understand microservices architecture in practice.

**GitHub Repo:** `banking-microservices-demo`
**Time to build:** 2–3 weeks

## Architecture

```
Client → API Gateway (Spring Cloud Gateway, port 8080)
            │
    ┌───────┴──────────────────┐
    ▼                          ▼
Account Service           Transaction Service
(port 8081)               (port 8082)
    │                          │
    └──────── MySQL ────────────┘
    (each service has own schema)
                               │
                          Kafka Events
                               │
                               ▼
                      Notification Service
                           (port 8083)
                      (consumes events, logs to console)

Service Registry: Eureka Server (port 8761)
```

## Services

### 1. Account Service
- Register with Eureka
- CRUD for accounts (MySQL: accounts_db)
- Expose: GET /api/v1/accounts/{id}

### 2. Transaction Service  
- Register with Eureka
- Creates transactions (MySQL: transactions_db)
- Calls Account Service via Feign to validate accounts
- Publishes `transaction.completed` event to Kafka
- Expose: POST /api/v1/transactions

### 3. Notification Service
- Consumes `transaction.completed` events from Kafka
- Logs: "Notification sent to customer for transaction: {txnId}"
- Demonstrates fan-out (multiple services consume same event)

### 4. API Gateway
- Routes /accounts/** to account-service (via Eureka)
- Routes /transactions/** to transaction-service
- JWT validation filter

## Service Discovery Demo
```
# Start services in order:
1. docker-compose up -d mysql-accounts mysql-transactions kafka zookeeper
2. java -jar eureka-server.jar           # Port 8761
3. java -jar account-service.jar         # Registers as "account-service"
4. java -jar transaction-service.jar     # Registers as "transaction-service"
5. java -jar notification-service.jar    # Registers as "notification-service"
6. java -jar api-gateway.jar             # Routes via Eureka at port 8080

# Create a transaction:
POST http://localhost:8080/api/v1/transactions
Body: { "fromAccount": "ACC001", "toAccount": "ACC002", "amount": 100.00 }

# You should see in notification-service logs:
# "Notification sent: customer CUS001 - Transfer of 100.00 from ACC001 to ACC002"
```

## Milestones
- [ ] Week 1: Account Service + Transaction Service + Eureka
- [ ] Week 1: Feign client: Transaction → Account for account validation
- [ ] Week 2: Kafka integration: Transaction publishes event
- [ ] Week 2: Notification Service consumes Kafka events
- [ ] Week 2: API Gateway with routing
- [ ] Week 3: Docker Compose for entire stack, README, tests

## Checklist — Project Complete When:
- [ ] All 4 services register with Eureka and are discoverable
- [ ] Transaction creation calls Account Service via Feign (not hardcoded URL)
- [ ] Kafka event published on transaction creation
- [ ] Notification Service logs received events
- [ ] Everything starts with `docker-compose up`
- [ ] README shows architecture diagram and startup instructions
