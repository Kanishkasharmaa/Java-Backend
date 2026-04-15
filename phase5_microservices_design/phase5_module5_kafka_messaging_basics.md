# Module 5.5 — Kafka Messaging Basics

## Overview
Apache Kafka is a distributed event streaming platform. In banking systems, Kafka is the backbone of asynchronous communication — transaction events, fraud alerts, audit logs, notification triggers. This module covers Kafka fundamentals, Spring Kafka integration, producer/consumer patterns, and when to use Kafka vs REST.

**Why it matters:** Event-driven architecture (Kafka) is the standard for high-throughput, resilient inter-service communication in banking microservices. This comes up in almost every senior SDE interview at fintech companies.

**Estimated time:** 6–8 hours

---

## Prerequisites
- Module 5.1 — Microservices Principles ✅
- Module 3.6 — Spring Data JPA ✅ (understand entities/events)

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                   KAFKA EVENT FLOW (Banking)                         │
│                                                                      │
│  Transaction      ┌─────────────┐      ┌─────────────────────────┐ │
│  Service          │             │      │   Kafka Broker           │ │
│  (Producer) ─────>│  Topic:     │─────>│   topic-transactions     │ │
│                   │  transaction│      │   partitions: 6          │ │
│  Fraud Service    │  -events    │      │   replication-factor: 3  │ │
│  (Producer) ─────>│             │      └────────────┬────────────┘ │
│                   └─────────────┘                   │               │
│                                                     │ Consumers     │
│                                   ┌─────────────────┘               │
│                                   ▼                                  │
│                    ┌──────────────────────────┐                     │
│                    │ Consumer Group A:         │                     │
│                    │   Fraud Detection Service │                     │
│                    ├──────────────────────────┤                     │
│                    │ Consumer Group B:         │                     │
│                    │   Notification Service    │                     │
│                    ├──────────────────────────┤                     │
│                    │ Consumer Group C:         │                     │
│                    │   Audit Log Service       │                     │
│                    └──────────────────────────┘                     │
│                                                                      │
│  Key Kafka guarantees:                                               │
│  - Messages in a partition are ORDERED                               │
│  - Each consumer group reads all messages independently              │
│  - Messages are retained for configurable duration (e.g. 7 days)   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## When to Use vs When NOT to Use

**Use Kafka when:**
- High-throughput event streaming (millions of events/day)
- Multiple consumers need the same events independently (fan-out)
- You need event replay (replay transactions from last 7 days to rebuild a read model)
- Decoupling producer from consumer (producer doesn't know/care who's consuming)
- Eventual consistency is acceptable

**Don't use Kafka when:**
- You need a synchronous request-response (use REST/gRPC)
- Simple task queue with one consumer (RabbitMQ is simpler)
- Low event volume (< 1000/day) — unnecessary complexity
- You need immediate response (fraud check result) — use REST

---

## Core Concepts

### Concept 1 — Kafka Fundamentals

```
Key Kafka Concepts:
- Topic:     A named stream of messages (like a table in a DB, but immutable log)
- Partition: A topic is split into N partitions for parallel consumption
- Offset:    Position of a message within a partition (starts at 0)
- Producer:  Sends messages to a topic
- Consumer:  Reads messages from a topic
- Consumer Group: Multiple consumers sharing the work; each partition consumed by ONE consumer in group
- Broker:    A Kafka server; cluster = multiple brokers
- Key:       Controls which partition a message goes to (messages with same key → same partition → ORDERED)
```

### Concept 2 — Spring Kafka Producer

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```yaml
# application.yml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all                     # wait for all replicas to acknowledge
      retries: 3                    # retry on transient failures
      properties:
        enable.idempotence: true    # prevent duplicate messages on retry
    consumer:
      group-id: banking-service
      auto-offset-reset: earliest   # start from beginning on first run
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.kanishka.banking.event"
```

```java
// Event class — what gets serialised to JSON in Kafka
public record TransactionEvent(
    String transactionId,
    String accountId,
    String type,            // DEBIT or CREDIT
    BigDecimal amount,
    String currency,
    LocalDateTime timestamp,
    String status           // COMPLETED, FAILED
) {}

// Producer Service
@Service
@Slf4j
public class TransactionEventPublisher {

    private final KafkaTemplate<String, TransactionEvent> kafkaTemplate;

    private static final String TOPIC = "transaction-events";

    public TransactionEventPublisher(KafkaTemplate<String, TransactionEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishTransactionCompleted(Transaction txn) {
        TransactionEvent event = new TransactionEvent(
            txn.getId(),
            txn.getAccountId(),
            txn.getType().name(),
            txn.getAmount(),
            txn.getCurrency(),
            txn.getCreatedAt(),
            "COMPLETED"
        );

        // Key = accountId → all events for same account go to same partition → ORDERED
        kafkaTemplate.send(TOPIC, event.accountId(), event)
            .whenComplete((result, ex) -> {
                if (ex == null) {
                    log.info("Published transaction event: {} to partition {}",
                        event.transactionId(),
                        result.getRecordMetadata().partition());
                } else {
                    log.error("Failed to publish transaction event: {}",
                        event.transactionId(), ex);
                    // TODO: persist to outbox table or dead letter queue
                }
            });
    }
}
```

### Concept 3 — Kafka Consumer

```java
@Service
@Slf4j
public class FraudDetectionConsumer {

    @KafkaListener(
        topics = "transaction-events",
        groupId = "fraud-detection-group",
        concurrency = "3"   // 3 consumer threads (up to partition count)
    )
    public void handleTransactionEvent(
            TransactionEvent event,
            @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
            @Header(KafkaHeaders.OFFSET) long offset) {

        log.info("Processing event from partition {} offset {}: txn={}",
            partition, offset, event.transactionId());

        try {
            fraudAnalyser.analyse(event);
        } catch (FraudDetectedException e) {
            log.warn("Fraud detected for account: {}", event.accountId());
            alertService.raiseAlert(event.accountId(), e.getMessage());
            // Don't re-throw — message is consumed (we handled it, just with fraud detection)
        } catch (Exception e) {
            log.error("Error processing event: {}", event.transactionId(), e);
            throw e; // Re-throw → Kafka will retry (depends on error handler config)
        }
    }
}

@Service
@Slf4j
public class NotificationConsumer {

    @KafkaListener(topics = "transaction-events", groupId = "notification-group")
    public void handleTransactionEvent(TransactionEvent event) {
        if ("COMPLETED".equals(event.status())) {
            notificationService.sendTransactionAlert(event.accountId(), event);
        }
    }
}
```

### Concept 4 — Error Handling and Dead Letter Topic

```java
// Configure error handler — send failed messages to DLT
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<?, ?> template) {
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(template,
        (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition()));

    // Retry 3 times, then send to DLT
    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
    backOff.setInitialInterval(1000L);  // 1 second
    backOff.setMultiplier(2.0);         // 1s, 2s, 4s
    backOff.setMaxInterval(10000L);     // cap at 10 seconds

    return new DefaultErrorHandler(recoverer, backOff);
}

// DLT Consumer — process failed messages
@KafkaListener(topics = "transaction-events.DLT", groupId = "dlq-processor")
public void handleDeadLetter(TransactionEvent event,
        @Header(KafkaHeaders.EXCEPTION_MESSAGE) String exceptionMessage) {
    log.error("Dead letter received: txn={}, error={}", event.transactionId(), exceptionMessage);
    // Alert team, store in error database for manual review
    errorRepository.save(new DeadLetterEntry(event, exceptionMessage));
}
```

### Concept 5 — The Transactional Outbox Pattern

⚠️ Critical for banking — prevents "publish event but DB rollback" (partial failure):

```java
// Problem: transaction saved to DB and event published — if event fails, DB has no record of event
// OR: DB save fails but event was published — consumers think transaction happened

// Solution: Outbox Pattern
@Service
@Transactional
public class TransactionService {

    @Transactional  // DB save + outbox insert in ONE transaction
    public Transaction processPayment(PaymentRequest req) {
        Transaction txn = createTransaction(req);
        transactionRepo.save(txn);

        // Insert to outbox table IN SAME TRANSACTION (not Kafka yet!)
        outboxRepo.save(new OutboxEvent(
            "transaction-events",
            txn.getAccountId(),
            toJson(new TransactionEvent(txn))
        ));

        return txn;
    }
}

// Separate background job reads outbox and publishes to Kafka
@Scheduled(fixedDelay = 1000)
@Transactional
public void publishOutboxEvents() {
    List<OutboxEvent> pending = outboxRepo.findByPublishedFalseOrderByCreatedAtAsc();
    for (OutboxEvent event : pending) {
        kafkaTemplate.send(event.getTopic(), event.getKey(), event.getPayload());
        event.setPublished(true);
        outboxRepo.save(event);
    }
}
```

---

## Banking Domain Connection

In a core banking system, Kafka connects everything:
- Transaction → Kafka → Fraud Detection (real-time ML scoring)
- Transaction → Kafka → Notification Service (SMS/email to customer)
- Transaction → Kafka → Audit Log Service (compliance trail)
- Account Status Change → Kafka → Regulatory Reporting Service
- Daily End-of-Day batch events → Kafka → Statement Generation Service

The Kafka topic `transaction-events` in Deutsche Bank processes millions of events per hour. Partitioning by account ID ensures all events for an account are ordered (crucial for balance calculation).

---

## Hands-On Exercises

### Exercise 1 — Basic Producer/Consumer (Medium)
**Problem:** Set up a local Kafka (with Docker Compose), create a `balance-updates` topic, write a producer that publishes `BalanceUpdateEvent` on every debit/credit, and a consumer that prints received events.

```yaml
# docker-compose.yml for local Kafka
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.4.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
  kafka:
    image: confluentinc/cp-kafka:7.4.0
    ports:
      - "9092:9092"
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
```

### Exercise 2 — Fan-out Pattern (Medium)
**Problem:** One `TransactionEvent` on Kafka must be consumed by three different consumer groups:
1. Fraud detection (log high-value transactions)
2. Notification (log "sent SMS" for all events)
3. Audit (log ALL events to a file)

Verify all three consumer groups process each event independently.

### Exercise 3 — Error Handling (Hard)
**Problem:** Simulate a consumer that fails for 40% of messages. Configure:
- 3 retries with exponential backoff
- Dead letter topic for messages that fail all retries
- DLT consumer that logs failed messages

Verify the DLT receives the expected number of failed messages.

### Exercise 4 — Outbox Pattern (Hard)
**Problem:** Implement the Transactional Outbox Pattern:
1. `Transaction` saved + `OutboxEvent` saved in same DB transaction
2. Background scheduler reads outbox, publishes to Kafka, marks as published
3. Demonstrate: if DB save fails → no event published; if Kafka fails → event retried from outbox

---

## Common Mistakes to Avoid
1. **Not setting a message key** — without a key, messages are round-robined to partitions → no ordering guarantee for same account.
2. **One consumer for all partitions** — you need as many consumer instances as partitions for maximum parallelism.
3. **Double-writing without outbox** — saving to DB AND publishing to Kafka is not atomic; always use outbox pattern for financial events.
4. **Not handling consumer errors** — uncaught exceptions in consumers may cause infinite retry; always configure error handler.
5. **Sensitive data in events** — don't publish account passwords, SSNs, or raw PAN numbers in Kafka events (compliance/PCI DSS).

---

## Interview Questions

**Q1:** What is Apache Kafka and how does it differ from RabbitMQ?
- Kafka: distributed log, high-throughput, messages retained (configurable), multiple consumer groups read independently, replay supported
- RabbitMQ: message broker, messages deleted on consumption, routing-focused, lower throughput
- Use Kafka for event streaming and fan-out; RabbitMQ for task queues

**Q2:** How does Kafka guarantee ordering?
- Within a partition, messages are ordered by offset.
- Same key always goes to same partition (via consistent hashing).
- For account events, use accountId as key → all events for account are ordered within partition.

**Q3:** What is a consumer group?
- A logical group of consumer instances that together consume a topic.
- Each partition is consumed by exactly ONE consumer in the group (load-balanced).
- Multiple groups can consume the same topic independently (fan-out).

**Q4:** What is the "at-least-once" delivery guarantee?
- Kafka guarantees a message is delivered at least once (may be delivered twice on failure/retry).
- Make consumers idempotent: processing the same message twice produces the same result.
- Use idempotency keys (transactionId) to detect and ignore duplicates.

**Q5:** What is the Transactional Outbox Pattern?
- Solve the dual-write problem: DB save and Kafka publish are not atomic.
- Write events to an "outbox" table in the same DB transaction as the business data.
- A separate process reads the outbox and publishes to Kafka, marking entries as published.
- Guarantees: either both DB write and Kafka publish happen, or neither does.

---

## Checklist — Before Moving On
- [ ] I can set up Kafka with Spring Boot (producer + consumer)
- [ ] I understand partitioning and why message keys matter
- [ ] I've implemented at least one consumer group fan-out scenario
- [ ] I understand the Transactional Outbox Pattern and why it's needed for banking
- [ ] I can configure error handling with dead letter topics
