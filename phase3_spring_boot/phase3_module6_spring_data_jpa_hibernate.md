# Module 3.6 — Spring Data JPA & Hibernate

## Overview
Spring Data JPA is the data access layer of your Spring Boot service. It wraps Hibernate (the JPA implementation) and provides repositories — interfaces you define, Spring implements. This module covers entity mapping, relationships, JPQL, custom queries, pagination, and the N+1 problem (the most common JPA performance trap).

**Estimated time:** 8–10 hours

## Prerequisites
- Module 3.2 — Spring Boot Setup ✅
- Module 1.3 — Collections ✅
- MySQL basics ✅ (you have this)

## Learning Objectives
- Map Java classes to DB tables with @Entity annotations
- Use Spring Data JPA repositories
- Write JPQL and native queries
- Configure lazy vs eager fetching
- Solve the N+1 problem
- Implement pagination and sorting

## Core Concepts

### Concept 1 — Entity Mapping

```java
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "accounts",
       indexes = {
           @Index(name = "idx_holder_id", columnList = "holder_id"),
           @Index(name = "idx_status", columnList = "status")
       })
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    @Column(name = "id", length = 36)
    private String id;

    @Column(name = "holder_id", nullable = false, length = 36)
    private String holderId;

    @Enumerated(EnumType.STRING)
    @Column(name = "type", nullable = false, length = 20)
    private AccountType type;

    @Column(name = "currency", nullable = false, length = 3)
    private String currency;

    @Column(name = "balance", nullable = false, precision = 19, scale = 4)
    private BigDecimal balance = BigDecimal.ZERO;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 20)
    private AccountStatus status = AccountStatus.ACTIVE;

    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @OneToMany(mappedBy = "account", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<Transaction> transactions = new ArrayList<>();

    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = createdAt;
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }
}
```

### Concept 2 — Entity Relationships

```java
// @ManyToOne (most common — many transactions to one account)
@Entity
@Table(name = "transactions")
public class Transaction {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private String id;

    @ManyToOne(fetch = FetchType.LAZY)   // LAZY = don't load Account until accessed
    @JoinColumn(name = "account_id", nullable = false)
    private Account account;

    @Column(name = "type", nullable = false)
    @Enumerated(EnumType.STRING)
    private TransactionType type; // DEBIT, CREDIT

    @Column(name = "amount", nullable = false, precision = 19, scale = 4)
    private BigDecimal amount;

    @Column(name = "reference", length = 255)
    private String reference;
}

// @ManyToMany (e.g., accounts and labels/tags)
@Entity
public class AccountTag {
    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(name = "account_tags",
        joinColumns = @JoinColumn(name = "account_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id"))
    private List<Tag> tags;
}
```

### Concept 3 — Spring Data Repositories

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface AccountRepository extends JpaRepository<Account, String> {

    // Method name derivation — Spring generates the query from method name!
    List<Account> findByHolderId(String holderId);
    Optional<Account> findByIdAndStatus(String id, AccountStatus status);
    List<Account> findByTypeAndCurrencyOrderByBalanceDesc(AccountType type, String currency);
    boolean existsByHolderIdAndType(String holderId, AccountType type);
    long countByStatus(AccountStatus status);

    // JPQL query
    @Query("SELECT a FROM Account a WHERE a.balance >= :minBalance AND a.currency = :currency")
    List<Account> findHighValueAccounts(
        @Param("minBalance") BigDecimal minBalance,
        @Param("currency") String currency);

    // Native SQL query
    @Query(value = "SELECT * FROM accounts WHERE holder_id = :holderId AND status = 'ACTIVE' LIMIT :limit",
           nativeQuery = true)
    List<Account> findActiveAccountsByHolder(
        @Param("holderId") String holderId,
        @Param("limit") int limit);

    // Paginated
    Page<Account> findByType(AccountType type, Pageable pageable);

    // Custom update (modifying query)
    @Modifying
    @Transactional
    @Query("UPDATE Account a SET a.status = :status WHERE a.id = :id")
    int updateStatus(@Param("id") String id, @Param("status") AccountStatus status);
}

// TransactionRepository
public interface TransactionRepository extends JpaRepository<Transaction, String> {

    Page<Transaction> findByAccount_IdOrderByCreatedAtDesc(String accountId, Pageable pageable);

    // Fetch join to solve N+1 — loads account WITH transactions in single query
    @Query("SELECT t FROM Transaction t JOIN FETCH t.account WHERE t.account.id = :accountId")
    List<Transaction> findWithAccountByAccountId(@Param("accountId") String accountId);

    @Query("SELECT SUM(t.amount) FROM Transaction t WHERE t.account.id = :accountId AND t.type = :type")
    Optional<BigDecimal> sumByAccountIdAndType(
        @Param("accountId") String accountId,
        @Param("type") TransactionType type);
}
```

### Concept 4 — The N+1 Problem ⚠️ Hard

```java
// N+1: loading N transactions, then firing 1 more query for EACH account
// BAD:
List<Transaction> transactions = transactionRepo.findAll();
for (Transaction t : transactions) {
    // LAZY load — fires a NEW query for each account!
    System.out.println(t.getAccount().getHolderId()); // N extra queries!
}

// FIX 1: JOIN FETCH in JPQL
@Query("SELECT t FROM Transaction t JOIN FETCH t.account")
List<Transaction> findAllWithAccounts();

// FIX 2: EntityGraph
@EntityGraph(attributePaths = {"account"})
List<Transaction> findAll(); // Spring will use join fetch

// FIX 3: For collections, use @BatchSize (Hibernate hint)
@OneToMany(mappedBy = "account", fetch = FetchType.LAZY)
@BatchSize(size = 20) // load 20 transactions at a time, not 1 per account
private List<Transaction> transactions;
```

### Concept 5 — Transactions and @Transactional

```java
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true) // default for all methods: read-only (faster)
public class AccountService {

    @Transactional // override: this method needs write transaction
    public Account createAccount(AccountCreateRequest req) {
        Account account = mapper.toEntity(req);
        return accountRepository.save(account);
    }

    @Transactional(rollbackFor = BankingException.class) // roll back on custom exceptions
    public TransferResult transfer(String fromId, String toId, BigDecimal amount) {
        Account from = accountRepository.findById(fromId)
            .orElseThrow(() -> new AccountNotFoundException(fromId));
        Account to = accountRepository.findById(toId)
            .orElseThrow(() -> new AccountNotFoundException(toId));

        from.debit(amount); // throws InsufficientFundsException if not enough
        to.credit(amount);

        accountRepository.save(from);
        accountRepository.save(to);
        // If ANYTHING throws here, both saves are rolled back atomically

        return TransferResult.success(UUID.randomUUID().toString());
    }

    // readOnly = true — no write lock, Hibernate flushes nothing, faster
    public Page<AccountResponse> findAll(Pageable pageable) {
        return accountRepository.findAll(pageable).map(mapper::toResponse);
    }
}
```

### Concept 6 — Pagination and Sorting

```java
// Controller — accept page/size/sort from client
@GetMapping
public ResponseEntity<Page<AccountResponse>> getAccounts(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "createdAt") String sortBy,
        @RequestParam(defaultValue = "desc") String direction) {

    Sort sort = direction.equalsIgnoreCase("desc")
        ? Sort.by(sortBy).descending()
        : Sort.by(sortBy).ascending();

    Pageable pageable = PageRequest.of(page, size, sort);
    Page<AccountResponse> accounts = accountService.findAll(pageable);
    return ResponseEntity.ok(accounts);
}
```

## Banking Domain Connection

Schema design for a core banking system:
```sql
-- accounts table
CREATE TABLE accounts (
    id          CHAR(36)     PRIMARY KEY,
    holder_id   CHAR(36)     NOT NULL,
    type        VARCHAR(20)  NOT NULL,
    currency    CHAR(3)      NOT NULL,
    balance     DECIMAL(19,4) NOT NULL DEFAULT 0,
    status      VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
    created_at  DATETIME(3)  NOT NULL,
    updated_at  DATETIME(3),
    INDEX idx_holder (holder_id),
    INDEX idx_status (status)
);

-- transactions table
CREATE TABLE transactions (
    id          CHAR(36)     PRIMARY KEY,
    account_id  CHAR(36)     NOT NULL REFERENCES accounts(id),
    type        VARCHAR(10)  NOT NULL,
    amount      DECIMAL(19,4) NOT NULL,
    reference   VARCHAR(255),
    created_at  DATETIME(3)  NOT NULL,
    INDEX idx_account (account_id),
    INDEX idx_created (created_at)
);
```

## Common Mistakes to Avoid
1. **Not using @Transactional on write operations** — saves without transaction may not be committed.
2. **Leaving fetch strategy as EAGER** — loads everything, always. Use LAZY + JOIN FETCH where needed.
3. **Using `double` in @Entity** — use `BigDecimal` for money columns with `precision=19, scale=4`.
4. **N+1 queries in loops** — the most common JPA performance problem. Always use JOIN FETCH or EntityGraph.
5. **Not indexing foreign keys** — every `account_id` column in `transactions` table must be indexed.

## Interview Questions

**Q1:** What is the N+1 problem in JPA? How do you solve it?
- Fetching N records then executing N additional queries to load a related entity for each
- Solutions: JOIN FETCH, @EntityGraph, @BatchSize, or DTOs with constructor queries

**Q2:** What is the difference between FetchType.LAZY and EAGER?
- LAZY: related entity loaded only when accessed (getter called). Preferred, avoids loading unnecessary data.
- EAGER: related entity loaded immediately with parent. Can cause performance issues.

**Q3:** When should you use @Transactional(readOnly = true)?
- For any query-only operations
- Hibernate skips dirty checking on read-only; DB can use read replicas; faster overall

**Q4:** What happens if @Transactional is on a private method?
- Nothing — Spring creates a proxy around your bean; private methods bypass the proxy. @Transactional only works on public methods called from OUTSIDE the bean.

**Q5:** Explain Spring Data derived query method naming.
- Spring parses the method name: `findBy[Property][Condition]`
- `findByHolderIdAndStatus` → `WHERE holder_id = ? AND status = ?`
- Supports: And, Or, Is, Not, In, LessThan, GreaterThan, Between, Like, OrderBy

## Checklist — Before Moving On
- [ ] I can map a complete entity with relationships
- [ ] I can write JPQL and understand when to use native SQL
- [ ] I understand lazy vs eager fetch and the N+1 problem
- [ ] I use @Transactional correctly on service methods
- [ ] I've implemented pagination in the Account repository
