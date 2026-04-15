# Module 5.1 — Microservices Principles

## Overview
Microservices architecture decomposes a system into small, independently deployable services that communicate over a network. Before you build one, you need to understand the trade-offs clearly — microservices solve specific scaling/team problems but introduce distributed systems complexity. This module covers the principles, trade-offs, and when (and when NOT) to use them.

**Why it matters:** Every mid-to-senior SDE interview for a banking/fintech company will ask about microservices architecture. You need to be able to discuss both the benefits and the drawbacks clearly and confidently.

**Estimated time:** 4–5 hours

---

## Prerequisites
- Phase 3 — Spring Boot & REST APIs ✅
- Phase 4 — Testing ✅

---

## Learning Objectives
- Explain microservices vs monolith trade-offs
- Apply DDD (Domain-Driven Design) to identify service boundaries
- Understand the 12-factor app principles
- Recognise microservices anti-patterns

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                     MONOLITH (Before)                                │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Account Service │ Transaction Service │ Notification Service│   │
│  │  Customer Service│ Fraud Service       │ Reporting Service   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                   Single Deployable Unit                             │
│                   Single Database                                    │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                   MICROSERVICES (After)                              │
│                                                                      │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐                  │
│  │  Account   │   │Transaction │   │Notification│                  │
│  │  Service   │   │  Service   │   │  Service   │                  │
│  └─────┬──────┘   └─────┬──────┘   └────────────┘                  │
│        │                │                ↑                           │
│        │    REST/gRPC   │           Kafka Events                     │
│        └───────────────→│                                           │
│                                                                      │
│  ┌────────────┐   ┌────────────┐   ┌────────────┐                  │
│  │  Customer  │   │   Fraud    │   │  Reporting │                  │
│  │  Service   │   │  Service   │   │  Service   │                  │
│  └────────────┘   └────────────┘   └────────────┘                  │
│                                                                      │
│  Each service:                                                       │
│  - Has its OWN database                                              │
│  - Is independently deployable                                       │
│  - Is owned by one team                                              │
│  - Can be scaled independently                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Core Concepts

### Concept 1 — Microservices vs Monolith

| Aspect | Monolith | Microservices |
|--------|----------|---------------|
| Deployment | One JAR/WAR | Many Docker containers |
| Scaling | Scale everything together | Scale only what's needed |
| Team structure | Everyone works in one codebase | One team owns one service |
| Data | Single shared DB | Each service owns its data |
| Communication | Method calls (in-process) | HTTP/gRPC/Kafka (over network) |
| Latency | Very low (method call) | Higher (network hop) |
| Testing | Test one artifact | Test many services + interactions |
| Debugging | Single stack trace | Distributed tracing required |
| Initial dev speed | Fast | Slower (more infrastructure) |

---

### Concept 2 — When to Use Microservices vs When NOT to

**When to use microservices:**
- Different services have very different scaling requirements (auth service: 100k req/s vs reporting: 10 req/s)
- Teams are large (20+ engineers) and coupling is slowing delivery
- Services have genuinely separate deployment cycles and SLAs
- Technology diversity is needed (Python ML service + Java transaction service)

**When NOT to use microservices:**
- Small team (< 10 engineers) — the overhead kills productivity
- Early-stage product — boundaries aren't clear yet, you'll get them wrong
- Simple CRUD application — adding distributed systems complexity for no benefit
- When the monolith is working fine — "if it ain't broke..."
- When your team has no experience with distributed systems — start with modular monolith first

### Concept 3 — Monolith to Microservices: The Strangler Fig Pattern

```
Phase 1: Monolith — everything together
Phase 2: Modular Monolith — separate packages/modules, clear boundaries, one deploy
Phase 3: Extract one service at a time (start with the most well-defined, independently scalable)
Phase 4: Eventually: full microservices (or hybrid — most real systems)

Never jump straight from Phase 1 to 4.
Start with Phase 2 — it's 80% of the benefit with 20% of the cost.
```

---

### Concept 4 — Service Design Principles

```java
// Single Responsibility: each service owns ONE bounded context
// Account Service    → account lifecycle (open, close, freeze, update)
// Transaction Service → transaction processing and history
// Notification Service → emails, SMS, push notifications

// Each service has its OWN database (no shared DB!)
// Account Service    → accounts_db (MySQL)
// Transaction Service → transactions_db (MySQL or MongoDB)
// Notification Service → notifications_db (PostgreSQL)

// Services communicate via:
// Synchronous:  HTTP REST or gRPC (for real-time queries that need immediate response)
// Asynchronous: Kafka/RabbitMQ events (for operations that don't need immediate response)
```

---

### Concept 5 — 12-Factor App Principles (Interview Must-Know)

```
1.  Codebase    — one codebase per service, tracked in version control
2.  Dependencies — explicitly declare all dependencies (pom.xml)
3.  Config      — config in environment, not in code (application-prod.yml)
4.  Backing services — DB, cache, queues treated as attached resources (swappable)
5.  Build/Release/Run — strictly separate build (mvn package), release (docker push), run (k8s deploy)
6.  Processes   — stateless (no data stored in process memory between requests)
7.  Port binding — services self-contained, export via port (no container/app server required)
8.  Concurrency — scale via processes, not threads
9.  Disposability — fast startup, graceful shutdown
10. Dev/Prod parity — keep dev, staging, prod as similar as possible
11. Logs        — treat logs as event streams (stdout/stderr, not files)
12. Admin processes — run admin tasks as one-off processes (not endpoints)
```

---

## Banking Domain Connection

A real banking system like Deutsche Bank's transaction platform has 100s of microservices. Some key boundaries in the banking domain:

```
┌──────────────────────────────────────────────────────────┐
│ Core Banking Microservices (simplified)                   │
│                                                           │
│ ● Account Management Service   (open/close/freeze)       │
│ ● Transaction Processing Service (debit/credit)          │
│ ● Fund Transfer Service          (SEPA, SWIFT, NEFT)    │
│ ● Customer KYC Service           (know your customer)    │
│ ● Fraud Detection Service        (ML-based)              │
│ ● Notification Service           (email/SMS/push)        │
│ ● Reporting Service              (statements, tax docs)  │
│ ● FX Rate Service                (currency conversion)   │
│ ● Audit Service                  (compliance logging)    │
└──────────────────────────────────────────────────────────┘
Each service:
- Owned by a different team
- Has separate CI/CD pipeline
- Can be deployed independently (zero-downtime)
- Has own database (data isolation)
```

---

## Common Mistakes to Avoid
1. **Starting with microservices** — most successful microservices started as well-structured monoliths.
2. **Sharing a database** — breaks service independence; schema change in one service breaks another.
3. **Too-fine-grained services** — "nanoservices" where each service is a single function. Group related functionality.
4. **Synchronous chains** — A → B → C → D HTTP calls create cascading failures and high latency. Use async where possible.
5. **Not planning for failure** — in a distributed system, any service can fail. Every caller must handle failures gracefully.

---

## Interview Questions

**Q1:** What is the difference between microservices and a monolith?
- Monolith: single deployable unit, shared database, in-process calls
- Microservices: multiple independently deployable services, each with own DB, communicate over network
- Key trade-offs: microservices give scaling flexibility and team autonomy at the cost of distributed systems complexity

**Q2:** How do you decide the boundaries of a microservice?
- Domain-Driven Design: align service boundaries with business domains ("bounded contexts")
- Single team ownership: one team can fully understand, develop, and deploy it
- Independent deployability: changes to service A don't require changing service B

**Q3:** What is the strangler fig pattern?
- Incrementally replace parts of a monolith with microservices
- New features added to microservices; old features migrated over time
- The monolith is "strangled" gradually rather than replaced in a big-bang rewrite

**Q4:** What are the biggest challenges with microservices?
- Distributed transactions (no ACID across services)
- Service discovery and communication
- Distributed tracing and debugging
- Data consistency (eventual consistency instead of strong consistency)
- Operational overhead (many services to monitor, deploy, secure)

**Q5:** What is a distributed transaction problem in microservices?
- In a monolith, a DB transaction is atomic. In microservices, updating two services' databases atomically is not possible.
- Solutions: Saga pattern (choreography or orchestration), eventual consistency

---

## Further Reading
1. **Book** — *Building Microservices* by Sam Newman (2nd edition) — the definitive guide
2. **Martin Fowler** — [Microservices article](https://martinfowler.com/articles/microservices.html)
3. **12factor.net** — Read the 12-factor app manifesto
4. **ByteByteGo** — System Design interview YouTube channel — microservices episodes

---

## Checklist — Before Moving On
- [ ] I can explain microservices vs monolith trade-offs in under 2 minutes
- [ ] I know the 12-factor app principles
- [ ] I understand why sharing a database between microservices is an anti-pattern
- [ ] I can describe the strangler fig pattern for gradual migration
- [ ] I can explain the distributed transaction problem and two solutions
