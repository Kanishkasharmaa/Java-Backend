# Module 5.9 — High Level Design (HLD)

## Overview
HLD (High Level Design / System Design) interviews ask you to design a large-scale distributed system. You need to discuss architecture, components, databases, APIs, caching, queues, scalability, and trade-offs. This module gives you the framework and two complete banking system design walkthroughs.

**Why this matters:** System design is tested at every mid-senior level SDE interview. It's a 45-minute discussion on trade-offs, not a coding exercise.

**Estimated time:** 8–10 hours

---

## Prerequisites
- Module 5.1 — Microservices Principles ✅
- Module 5.5 — Kafka ✅
- Module 5.6 — Redis ✅

---

## HLD Interview Framework (RESHADED)

```
R — Requirements (functional + non-functional)
E — Estimate scale (DAU, QPS, storage)
S — System interface (APIs)
H — High-level design (components)
A — Algorithm / DB design
D — Data flow
E — Evolution (scale-out, optimisations)
D — Deep dive (1-2 components in detail)
```

---

## System Design 1 — Design a Fund Transfer System (Banking)

### Step 1: Requirements

```
Functional:
- Transfer money between accounts (same bank / inter-bank)
- Check account balance
- View transaction history
- Support NEFT, RTGS, IMPS transfer types

Non-Functional:
- High availability: 99.99% uptime (banking SLA)
- Consistency: Strong consistency for balances (no lost money!)
- Throughput: 10,000 TPS (peak during end-of-month salary runs)
- Latency: IMPS < 30 seconds, NEFT batched/30-min cycles
- Compliance: All transactions must be immutably logged
```

### Step 2: Scale Estimation

```
- 10M active accounts
- Peak: 10,000 transfers/second
- Average transfer size: 5KB (with metadata)
- Storage: 10,000 TPS × 5KB × 86,400 seconds/day = ~4.3 TB/day
- Read:Write ratio = 10:1 (statements, balance checks > transfers)
- Cache hit ratio target: 80% for read queries
```

### Step 3: High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                 FUND TRANSFER SYSTEM ARCHITECTURE                    │
│                                                                       │
│  ┌──────────┐     ┌─────────────────────────────────────────────┐   │
│  │Mobile/Web│────▶│            API Gateway                      │   │
│  │  Clients │     │  (Auth, Rate Limit, Routing, SSL Terminate) │   │
│  └──────────┘     └─────────────────────────────────────────────┘   │
│                                     │                                 │
│                    ┌────────────────┼────────────────┐               │
│                    ▼                ▼                ▼               │
│             ┌────────────┐  ┌────────────┐  ┌──────────────┐        │
│             │  Account   │  │ Transfer   │  │ Transaction  │        │
│             │  Service   │  │  Service   │  │  Service     │        │
│             └─────┬──────┘  └─────┬──────┘  └──────┬───────┘        │
│                   │               │                  │                │
│             Primary DB       ┌────┴────┐        Read DB             │
│             (MySQL Master)   │ Kafka   │        (MySQL Replica)     │
│             Account DB       │ Events  │        Transactions DB     │
│                   │          └────┬────┘              │              │
│             ┌─────┴────┐         │         ┌──────────┴──────┐      │
│             │  Redis   │    ┌────▼────────┐│   Notification  │      │
│             │  Cache   │    │  Fraud      ││   Service       │      │
│             │  (Balances│   │  Detection  ││ (SMS/Email)     │      │
│             └──────────┘    └─────────────┘└─────────────────┘      │
└──────────────────────────────────────────────────────────────────────┘
```

### Step 4: Component Design

```
Transfer Service (the core):
1. Validate request (amount > 0, accounts exist, daily limit check)
2. Idempotency check (Idempotency-Key header → Redis lookup)
3. Fraud check (synchronous for RTGS, async for NEFT)
4. Debit from account (optimistic locking with @Version on Account entity)
5. Credit to account (or submit to NEFT/RTGS clearing house)
6. Record transaction (write to outbox + DB atomically)
7. Publish event to Kafka (outbox processor)
```

### Step 5: Database Design

```sql
-- Accounts table (master data — MySQL, strong consistency)
CREATE TABLE accounts (
    id              CHAR(36)      PRIMARY KEY,
    account_number  VARCHAR(20)   UNIQUE NOT NULL,
    holder_id       CHAR(36)      NOT NULL,
    balance         DECIMAL(19,4) NOT NULL DEFAULT 0,
    version         BIGINT        NOT NULL DEFAULT 0, -- optimistic locking
    status          ENUM('ACTIVE','FROZEN','CLOSED') NOT NULL,
    -- Indexes: holder_id, status
);

-- Transactions table (immutable log — append-only)
CREATE TABLE transactions (
    id              CHAR(36)      PRIMARY KEY,
    from_account    VARCHAR(20)   NOT NULL,
    to_account      VARCHAR(20)   NOT NULL,
    amount          DECIMAL(19,4) NOT NULL,
    transfer_type   ENUM('NEFT','RTGS','IMPS','INTERNAL') NOT NULL,
    status          ENUM('PENDING','COMPLETED','FAILED','REVERSED') NOT NULL,
    idempotency_key VARCHAR(64)   UNIQUE,            -- prevent duplicates
    created_at      DATETIME(3)   NOT NULL,
    settled_at      DATETIME(3),
    -- NEVER DELETE OR UPDATE a transaction row (compliance)
    -- Reversals are NEW rows with type REVERSAL
);
```

### Step 6: Handling Consistency (Critical for Banking)

```
Strategy: Optimistic Locking + Outbox Pattern

Debit+Credit Flow:
1. BEGIN TRANSACTION
2. SELECT balance FROM accounts WHERE id = :from FOR UPDATE  (pessimistic lock on account row)
3. Validate balance >= amount
4. UPDATE accounts SET balance = balance - :amount, version = version + 1 WHERE id = :from AND version = :expected_version
5. UPDATE accounts SET balance = balance + :amount WHERE id = :to
6. INSERT INTO transactions (id, from, to, amount, status='COMPLETED')
7. INSERT INTO outbox (topic='transaction-events', payload=...)
8. COMMIT TRANSACTION

If step 4 fails (concurrent update changed version) → ROLLBACK → retry with new version
If Kafka publish fails → outbox processor retries independently (eventually consistent delivery)
```

### Step 7: Scaling Strategy

```
Read scaling:
- MySQL Read Replicas for transaction history, balance display
- Redis Cache for account balances (display only, NOT for transaction approval)
- CDN for static content

Write scaling:
- Horizontal scaling of Transfer Service (stateless, behind load balancer)
- DB sharding by account_number prefix (ACC001xxx → Shard1, ACC002xxx → Shard2)
- Connection pooling (HikariCP)

High availability:
- Multi-AZ MySQL (RDS Multi-AZ or ProxySQL + Galera Cluster)
- Kafka: 3 brokers, replication factor 3
- Transfer Service: min 3 instances, auto-scaling on CPU
```

---

## System Design 2 — Design an Account Statement Service

### Requirements
- User can download transaction statement (PDF/CSV) for any date range
- Statement shows: account details, opening balance, list of transactions, closing balance
- Background generation for large date ranges (> 3 months)
- Statement caching (same request within 1 hour returns cached version)

### Architecture

```
Client Request → API Gateway → Statement Service
                                      │
                 ┌────────────────────┼──────────────────────┐
                 ▼                    ▼                       ▼
          Small range          Large range           Cached response
          (< 3 months)        (> 3 months)           (Redis key exists)
                │                    │
                ▼                    ▼
         Generate sync         Job Queue (Kafka)
         Return PDF            Worker generates async
                               Send download link to user via email
```

---

## Common System Design Topics in Banking Interviews

| Topic | Key Points |
|-------|-----------|
| **Idempotency** | Idempotency-Key header; Redis for dedup check; all mutations idempotent |
| **Distributed Transactions** | 2PC too slow; use Saga pattern (choreography or orchestration) |
| **Consistency** | Strong for balances (pessimistic/optimistic locking); eventual for notifications |
| **Rate Limiting** | Token bucket in Redis; per-user, per-IP, per-API-key |
| **CQRS** | Separate read model (Elasticsearch, Redis) from write model (MySQL) |
| **Event Sourcing** | Store events, not state; reconstruct balance by replaying events |

---

## Interview Questions

**Q1:** How do you ensure a transfer doesn't execute twice (idempotency)?
- Require `Idempotency-Key` header from client
- Check Redis for this key before processing: if found, return cached response
- Store key + response in Redis with TTL = 24 hours

**Q2:** What database would you choose for a banking system and why?
- MySQL/PostgreSQL: ACID transactions, strong consistency, mature tooling
- Not NoSQL (MongoDB, Cassandra) for core banking: eventual consistency not acceptable for account balances
- Cassandra could be used for transaction history reads (high read throughput, time-series pattern)

**Q3:** How would you scale a banking system to handle 100x traffic?
- Read replicas + caching for reads
- Stateless horizontal scaling of service instances
- DB sharding by account number prefix
- Separate OLTP (transactions) from OLAP (reporting) with event sourcing

**Q4:** What is the Saga pattern and why use it in banking?
- Manage distributed transactions across microservices without 2PC
- Choreography: each service publishes events that trigger next step; on failure publishes compensating events
- Orchestration: a central "saga orchestrator" coordinates steps and compensations
- Banking use: multi-leg FX transfer (debit USD → convert → credit EUR) as a saga

**Q5:** What is CQRS?
- Command Query Responsibility Segregation: separate write model (commands/mutations) from read model (queries)
- Write: normalised MySQL, strong consistency
- Read: denormalised views in Redis/Elasticsearch, optimised for query patterns
- Banking use: real-time balance in Redis for queries; MySQL as authoritative source for writes

---

## Checklist — Before Moving On
- [ ] I can design a fund transfer system from scratch in 45 minutes
- [ ] I know the RESHADED framework by heart
- [ ] I understand idempotency, distributed transactions, CQRS
- [ ] I can explain the consistency trade-offs for banking (why NOT eventually consistent for balances)
- [ ] I've done at least 2 mock system design sessions (peer or on paper)
