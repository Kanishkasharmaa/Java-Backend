# Module 4.3 — Testcontainers

## Overview
Testcontainers lets you run real MySQL, Redis, Kafka instances in Docker containers during your integration tests. No more H2 workarounds that behave differently from production. This is the gold standard for integration testing in modern Java backends.

**Estimated time:** 3–4 hours

---

## Prerequisites
- Module 4.2 — Integration Testing ✅
- Docker installed ✅

---

## Core Concepts

### Concept 1 — Setup

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>mysql</artifactId>
    <scope>test</scope>
</dependency>
```

### Concept 2 — MySQL Container

```java
@SpringBootTest
@Testcontainers
class AccountRepositoryIntegrationTest {

    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
        .withDatabaseName("banking_test")
        .withUsername("test")
        .withPassword("test")
        .withInitScript("schema-test.sql");

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
    }

    @Autowired private AccountRepository accountRepository;

    @Test
    @Transactional
    void createAccount_savedToRealMySQL() {
        Account acc = new Account("CUS001", AccountType.SAVINGS, "USD");
        Account saved = accountRepository.save(acc);

        assertNotNull(saved.getId());
        Optional<Account> found = accountRepository.findById(saved.getId());
        assertTrue(found.isPresent());
        assertEquals("CUS001", found.get().getHolderId());
    }
}
```

### Concept 3 — Shared Container (Performance)

```java
// Abstract base — start MySQL once for all test classes that extend it
public abstract class BaseIntegrationTest {

    static final MySQLContainer<?> MYSQL;

    static {
        MYSQL = new MySQLContainer<>("mysql:8.0")
            .withReuse(true); // reuse across test runs (faster)
        MYSQL.start();
    }

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", MYSQL::getJdbcUrl);
        registry.add("spring.datasource.username", MYSQL::getUsername);
        registry.add("spring.datasource.password", MYSQL::getPassword);
    }
}

// All test classes share one container:
@SpringBootTest class AccountTest extends BaseIntegrationTest { }
@SpringBootTest class TransferTest extends BaseIntegrationTest { }
```

### Concept 4 — Multiple Containers

```java
@Testcontainers
class FullStackIntegrationTest {

    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
        .withDatabaseName("banking");

    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);

    @Container
    static KafkaContainer kafka = new KafkaContainer(
        DockerImageName.parse("confluentinc/cp-kafka:7.4.0"));

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.redis.host", redis::getHost);
        registry.add("spring.redis.port", () -> redis.getMappedPort(6379));
        registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
    }
}
```

---

## Interview Questions

**Q1:** Why use Testcontainers over H2 for integration tests?
- H2 SQL dialect differences from MySQL cause false positives — tests pass on H2, fail in production
- Testcontainers uses the actual DB engine — no surprises

**Q2:** What is @DynamicPropertySource?
- Allows overriding Spring properties dynamically before context loads, based on the container's actual random port/URL
- Essential because container port is random — cannot be hardcoded

**Q3:** How do you speed up tests with Testcontainers?
- `withReuse(true)` — reuse container across test runs (requires Testcontainers reuse config)
- Shared static container in abstract base class — start once per JVM

**Q4:** What Docker requirements does Testcontainers have?
- Docker daemon must be running on the machine running tests
- In CI: use `services` in GitHub Actions or a Docker-in-Docker setup

---

## Checklist — Before Moving On
- [ ] I can configure a MySQL container for @SpringBootTest
- [ ] I understand @DynamicPropertySource
- [ ] I've written at least one test against a real MySQL container
- [ ] I understand the shared container pattern for performance
