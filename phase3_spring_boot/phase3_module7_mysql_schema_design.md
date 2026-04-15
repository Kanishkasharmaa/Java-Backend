# Module 3.7 — MySQL Schema Design

## Overview
Good schema design is foundational to a performant banking system. This module covers normalisation, MySQL data types for banking, indexing strategies, foreign keys, and the schema evolution practices (using Flyway/Liquibase) that production banking teams use.

**Estimated time:** 4–5 hours

## Learning Objectives
- Design normalised schemas for banking entities
- Choose correct MySQL data types (BigDecimal → DECIMAL, UUID → CHAR(36))
- Create effective indexes for query patterns
- Use Flyway for version-controlled schema migration
- Write efficient SQL queries

## Core Concepts

### Concept 1 — Banking Schema Design

```sql
-- Core banking schema
CREATE TABLE customers (
    id              CHAR(36)     PRIMARY KEY,
    full_name       VARCHAR(255) NOT NULL,
    email           VARCHAR(255) UNIQUE NOT NULL,
    phone           VARCHAR(20),
    kyc_status      ENUM('PENDING','VERIFIED','REJECTED') DEFAULT 'PENDING',
    created_at      DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at      DATETIME(3)  ON UPDATE CURRENT_TIMESTAMP(3)
);

CREATE TABLE accounts (
    id              CHAR(36)     PRIMARY KEY,
    customer_id     CHAR(36)     NOT NULL,
    account_number  VARCHAR(20)  UNIQUE NOT NULL,
    type            ENUM('SAVINGS','CURRENT','FIXED_DEPOSIT') NOT NULL,
    currency        CHAR(3)      NOT NULL DEFAULT 'USD',
    balance         DECIMAL(19,4) NOT NULL DEFAULT 0.0000,
    status          ENUM('ACTIVE','FROZEN','CLOSED') NOT NULL DEFAULT 'ACTIVE',
    daily_limit     DECIMAL(19,4) NOT NULL DEFAULT 50000.0000,
    created_at      DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at      DATETIME(3)  ON UPDATE CURRENT_TIMESTAMP(3),
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    INDEX idx_customer (customer_id),
    INDEX idx_status_type (status, type)
);

CREATE TABLE transactions (
    id              CHAR(36)     PRIMARY KEY,
    account_id      CHAR(36)     NOT NULL,
    type            ENUM('DEBIT','CREDIT') NOT NULL,
    amount          DECIMAL(19,4) NOT NULL,
    balance_after   DECIMAL(19,4) NOT NULL,  -- snapshot for statement
    currency        CHAR(3)       NOT NULL,
    reference       VARCHAR(255),
    description     TEXT,
    status          ENUM('PENDING','COMPLETED','FAILED','REVERSED') DEFAULT 'PENDING',
    created_at      DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    value_date      DATE,
    FOREIGN KEY (account_id) REFERENCES accounts(id),
    INDEX idx_account_date (account_id, created_at DESC),
    INDEX idx_status (status),
    INDEX idx_reference (reference)
);
```

### Concept 2 — Flyway Schema Migrations

```sql
-- src/main/resources/db/migration/V1__Create_initial_schema.sql
-- Flyway runs this on startup if not already applied

CREATE TABLE schema_history (
    installed_rank INT PRIMARY KEY,
    version        VARCHAR(50),
    description    VARCHAR(200),
    type           VARCHAR(20),
    script         VARCHAR(1000),
    checksum       INT,
    installed_by   VARCHAR(100),
    installed_on   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    execution_time INT,
    success        TINYINT NOT NULL
);
-- (Flyway manages this table automatically)

-- V2__Add_audit_log.sql (next migration)
CREATE TABLE audit_log (
    id          CHAR(36)     PRIMARY KEY DEFAULT (UUID()),
    entity_type VARCHAR(50)  NOT NULL,
    entity_id   CHAR(36)     NOT NULL,
    action      VARCHAR(20)  NOT NULL,
    old_value   JSON,
    new_value   JSON,
    performed_by VARCHAR(255),
    performed_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    INDEX idx_entity (entity_type, entity_id)
);
```

```yaml
# application.yml — Flyway config
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
```

### Concept 3 — Indexing Strategy

```sql
-- Rule 1: Index all foreign keys
-- (MySQL doesn't auto-index FK, unlike some other DBs)
CREATE INDEX idx_transactions_account ON transactions(account_id);

-- Rule 2: Index columns used in WHERE clauses
-- Query: SELECT * FROM transactions WHERE account_id = ? AND created_at BETWEEN ? AND ?
-- Composite index (order matters — most selective first):
CREATE INDEX idx_account_date ON transactions(account_id, created_at DESC);

-- Rule 3: Covering indexes — include all columns needed by query
-- Query: SELECT amount, type FROM transactions WHERE account_id = ?
CREATE INDEX idx_covering ON transactions(account_id, amount, type);
-- MySQL can answer this query from index alone (no table lookup)

-- Rule 4: Don't over-index — slows INSERT/UPDATE
-- Limit to columns used in WHERE, ORDER BY, GROUP BY

-- Explain plan — always check before adding indexes
EXPLAIN SELECT * FROM transactions WHERE account_id = 'ACC001' AND status = 'COMPLETED';
-- Look for: type=ref (index range) vs type=ALL (full table scan)
```

## Flyway Hands-On Exercise
Set up Flyway with 3 migration files:
- V1: Create customers and accounts tables
- V2: Add transactions table
- V3: Add audit_log table
Verify migrations run in order on startup.

## Interview Questions

**Q1:** Why DECIMAL over DOUBLE for money?
- DECIMAL stores exact decimal values; DOUBLE uses binary floating-point (inexact for 0.1, 0.01 etc.)
- Banking regulations require exact arithmetic

**Q2:** What is a composite index and when is it useful?
- Index on multiple columns: `(account_id, created_at)`. Useful for queries filtering on both columns.
- Order matters: queries must filter on leftmost columns first

**Q3:** What is Flyway and why use it over spring.jpa.ddl-auto?
- Flyway: version-controlled SQL migrations tracked in DB history table; deterministic; rollback-capable
- ddl-auto=update: non-deterministic, dangerous in production, can miss complex schema changes

**Q4:** What is the difference between CHAR and VARCHAR?
- CHAR(n): fixed-length; pads with spaces; faster for fixed-size values like CHAR(36) for UUIDs
- VARCHAR(n): variable-length; space-efficient for variable-size strings

## Checklist — Before Moving On
- [ ] I can design a complete normalised banking schema
- [ ] I use DECIMAL for all monetary columns
- [ ] I understand when to create composite indexes
- [ ] I've set up Flyway and written 3+ migration scripts
