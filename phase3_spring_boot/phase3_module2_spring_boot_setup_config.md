# Module 3.2 — Spring Boot Setup & Configuration

## Overview
Spring Boot eliminates the boilerplate XML configuration of traditional Spring by providing "convention over configuration" via auto-configuration. This module walks you through creating a Spring Boot project from scratch, understanding `application.properties`/`application.yml`, profiles, and the key auto-configuration mechanisms that make Spring Boot so productive.

**Why it matters:** Every backend role requires setting up and configuring Spring Boot services. You need to understand what `@SpringBootApplication` does, how auto-configuration works, and how to externalise configuration for different environments (dev, staging, prod).

**Estimated time:** 4–5 hours

---

## Prerequisites
- Module 3.1 — Spring Core: IoC & DI ✅
- Maven basics ✅ (you already know Maven from your automation work)

---

## Learning Objectives
By the end of this module, you will be able to:
- Create a Spring Boot project using Spring Initializr
- Understand `@SpringBootApplication` and component scanning
- Configure the application using `application.properties` and `application.yml`
- Use Spring profiles for environment-specific configuration
- Understand and leverage auto-configuration
- Configure embedded Tomcat (port, context path, timeouts)

---

## Core Concepts

### Concept 1 — Creating a Spring Boot Project

```bash
# Method 1: Spring Initializr (https://start.spring.io)
# Settings for a banking API:
# Project: Maven
# Language: Java
# Spring Boot: 3.2.x
# Group: com.kanishka.banking
# Artifact: banking-api
# Packaging: Jar
# Java: 17
# Dependencies: Spring Web, Spring Data JPA, MySQL Driver,
#               Spring Security, Validation, Lombok, Spring Boot Actuator

# Method 2: CLI with curl
curl https://start.spring.io/starter.zip \
  -d dependencies=web,data-jpa,mysql,security,validation,lombok,actuator \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=3.2.4 \
  -d groupId=com.kanishka.banking \
  -d artifactId=banking-api \
  -d javaVersion=17 \
  -o banking-api.zip && unzip banking-api.zip

# Method 3: IntelliJ IDEA / VS Code Spring Initializr plugin
```

---

### Concept 2 — Project Structure

```
banking-api/
├── src/
│   ├── main/
│   │   ├── java/com/kanishka/banking/
│   │   │   ├── BankingApiApplication.java    ← Entry point
│   │   │   ├── config/                       ← @Configuration classes
│   │   │   ├── controller/                   ← @RestController classes
│   │   │   ├── service/                      ← @Service classes
│   │   │   ├── repository/                   ← @Repository interfaces
│   │   │   ├── entity/                       ← @Entity JPA classes
│   │   │   ├── dto/                          ← Request/Response DTOs
│   │   │   ├── exception/                    ← Custom exceptions
│   │   │   └── security/                     ← Security config
│   │   └── resources/
│   │       ├── application.properties        ← Main config
│   │       ├── application-dev.properties    ← Dev profile
│   │       └── application-prod.properties   ← Prod profile
│   └── test/
│       └── java/com/kanishka/banking/        ← Test classes
└── pom.xml
```

---

### Concept 3 — @SpringBootApplication

```java
package com.kanishka.banking;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

// @SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan
// @Configuration: this class can define @Bean methods
// @EnableAutoConfiguration: Spring Boot auto-configures beans based on classpath
// @ComponentScan: scans this package and all sub-packages for @Component etc.
@SpringBootApplication
public class BankingApiApplication {

    public static void main(String[] args) {
        // Creates ApplicationContext, starts embedded Tomcat, configures everything
        SpringApplication.run(BankingApiApplication.class, args);
    }
}
// IMPORTANT: Main class Package determines scan scope
// com.kanishka.banking.BankingApiApplication → scans com.kanishka.banking.*
// If your @Service is in com.kanishka.other, it won't be found!
```

---

### Concept 4 — application.properties

```properties
# ── Server Configuration ──────────────────────────────────────
server.port=8080
server.servlet.context-path=/api          # all URLs prefixed with /api
server.tomcat.max-threads=200             # max concurrent Tomcat threads
server.tomcat.connection-timeout=5000     # 5 second connection timeout
server.tomcat.keep-alive-timeout=15000

# ── DataSource ───────────────────────────────────────────────
spring.datasource.url=jdbc:mysql://localhost:3306/banking_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=secret
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# ── JPA / Hibernate ──────────────────────────────────────────
spring.jpa.hibernate.ddl-auto=validate   # validate schema, don't modify (use for prod)
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.properties.hibernate.format_sql=true

# ── Logging ──────────────────────────────────────────────────
logging.level.root=INFO
logging.level.com.kanishka.banking=DEBUG
logging.level.org.springframework.web=WARN
logging.file.name=logs/banking-api.log

# ── Custom Application Properties ─────────────────────────────
banking.daily.transfer.limit=50000
banking.supported.currencies=USD,EUR,GBP,KWD,AED
banking.jwt.secret=my-very-long-secret-key-at-least-256-bits
banking.jwt.expiration-ms=86400000       # 24 hours

# ── Actuator ─────────────────────────────────────────────────
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=always
```

---

### Concept 5 — YAML Configuration (application.yml)

```yaml
# application.yml — same as application.properties but hierarchical
# Preferred for complex configs

server:
  port: 8080
  servlet:
    context-path: /api
  tomcat:
    max-threads: 200

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/banking_db
    username: root
    password: secret
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

banking:
  daily-transfer-limit: 50000
  supported-currencies:
    - USD
    - EUR
    - GBP
  jwt:
    secret: my-very-long-secret-key
    expiration-ms: 86400000

logging:
  level:
    com.kanishka.banking: DEBUG
```

---

### Concept 6 — Binding Configuration to a Class

```java
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

// Bind all properties under "banking" prefix to this class
@Component
@ConfigurationProperties(prefix = "banking")
public class BankingProperties {

    private double dailyTransferLimit;
    private List<String> supportedCurrencies;
    private JwtProperties jwt;

    // Getters and setters required (or use @Data with Lombok)
    public double getDailyTransferLimit() { return dailyTransferLimit; }
    public void setDailyTransferLimit(double limit) { this.dailyTransferLimit = limit; }

    // Inner class for nested config
    public static class JwtProperties {
        private String secret;
        private long expirationMs;
        // getters + setters
    }
}

// Need this annotation in your main class or config class:
// @EnableConfigurationProperties(BankingProperties.class)
// (Or just use @Component on BankingProperties — works for simple cases)

// Usage:
@Service
public class TransferService {
    private final BankingProperties config;

    public TransferService(BankingProperties config) {
        this.config = config;
    }

    public void validateAmount(double amount) {
        if (amount > config.getDailyTransferLimit()) {
            throw new TransactionLimitExceededException(config.getDailyTransferLimit());
        }
    }
}
```

---

### Concept 7 — Profiles

```properties
# application.properties (common/default)
spring.application.name=banking-api
server.port=8080

# application-dev.properties (activated by spring.profiles.active=dev)
spring.datasource.url=jdbc:h2:mem:bankingdb    # in-memory DB for dev
spring.jpa.hibernate.ddl-auto=create-drop
logging.level.com.kanishka.banking=DEBUG

# application-prod.properties (activated by spring.profiles.active=prod)
spring.datasource.url=jdbc:mysql://prod-db.bank.internal:3306/banking
spring.jpa.hibernate.ddl-auto=validate
logging.level.root=WARN
```

```bash
# Activate profile at runtime
java -jar banking-api.jar --spring.profiles.active=prod

# Or via environment variable
export SPRING_PROFILES_ACTIVE=prod
java -jar banking-api.jar
```

```java
// Profile-specific beans
@Service
@Profile("dev")
public class DevNotificationService implements NotificationService {
    @Override
    public void notify(String message) {
        System.out.println("[DEV NOTIFICATION] " + message); // just print in dev
    }
}

@Service
@Profile("prod")
public class SmsNotificationService implements NotificationService {
    @Override
    public void notify(String message) {
        smsGateway.send(message); // real SMS in prod
    }
}
```

---

### Concept 8 — Auto-Configuration

```java
// Spring Boot auto-configures beans when:
// 1. The required class is on the classpath (added as a dependency)
// 2. The bean hasn't been defined by you

// Examples:
// - Added 'spring-boot-starter-web'? Tomcat + Jackson + DispatcherServlet auto-configured
// - Added 'spring-boot-starter-data-jpa'? EntityManagerFactory + JPA repositories auto-configured
// - Added 'spring-boot-starter-security'? Default security configured (you'll override this)

// To see what's auto-configured:
// Run with debug=true in application.properties
// Or: java -jar app.jar --debug

// To EXCLUDE auto-configuration:
@SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
public class BankingApiApplication { /* ... */ }
```

---

## Banking Domain Connection

In a real bank deployment, the same Spring Boot JAR runs in multiple environments with environment-specific properties injected externally (not baked into the JAR):

```bash
# Development: H2 in-memory, verbose logging, mock payment gateway
java -jar banking-api.jar --spring.profiles.active=dev

# UAT/Testing: staging MySQL, real payment gateway sandbox
java -jar banking-api.jar \
  --spring.profiles.active=uat \
  --spring.datasource.password=${UAT_DB_PASSWORD} \
  --banking.jwt.secret=${UAT_JWT_SECRET}

# Production: prod MySQL, real payment gateway, minimal logging
java -jar banking-api.jar \
  --spring.profiles.active=prod \
  --spring.datasource.url=jdbc:mysql://prod-db01:3306/banking \
  --spring.datasource.password=${PROD_DB_PASSWORD}
```

This pattern — same artifact, different config — is how Deutsche Bank/Burgan Bank deployment pipelines work. You know CI/CD (Jenkins/GHA) from your SDET role; the SDE additionally manages what gets injected per environment.

---

## Hands-On Mini Project

**Build:** A working Spring Boot "Banking Config Demo" application that:
1. Has `/api/health` endpoint returning app status
2. Has `/api/config` endpoint returning: app name, daily limit, supported currencies
3. Uses `@ConfigurationProperties` to bind custom properties
4. Has `dev` profile (H2, debug logging) and `prod` profile (MySQL, warn logging)
5. Runs successfully with `mvn spring-boot:run -Dspring.profiles.active=dev`

```yaml
# application-dev.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    driver-class-name: org.h2.Driver
  h2:
    console:
      enabled: true
      path: /h2-console
  jpa:
    hibernate:
      ddl-auto: create-drop

banking:
  daily-transfer-limit: 10000
  supported-currencies: [USD, EUR]
```

Push the project to GitHub as `banking-config-demo`.

---

## Hands-On Exercises

### Exercise 1 — pom.xml Exploration
**Problem:** Create a new Spring Boot project with Web, JPA, MySQL, Validation, Actuator, Lombok dependencies. Read the generated `pom.xml` and understand every dependency's purpose. List which Spring Boot starters include which transitive dependencies.

### Exercise 2 — Property Binding
**Problem:** Add 3 custom properties (your choice). Bind them to a `@ConfigurationProperties` class. Inject and use them in a service. Add validation (`@NotNull`, `@Min`) to the properties class.

### Exercise 3 — Profile Switching
**Problem:** Create 3 beans implementing `DatabaseConfig` interface:
- `H2DatabaseConfig` for `dev`
- `MySQLDatabaseConfig` for `staging`
- `AuroraDatabaseConfig` for `prod`
Switch profiles and verify the right bean is used.

### Exercise 4 — Actuator Setup
**Problem:** Enable Actuator, expose all endpoints, add a custom health indicator that checks if your `banking.supported.currencies` list is non-empty.

---

## Common Mistakes to Avoid

1. **Package scanning scope** — your main class must be in the root package of your project; services in sub-packages will be found; services in sibling packages won't.

2. **Overriding auto-configuration by accident** — if you define a `DataSource` bean, Spring Boot won't auto-create one. This is usually what you want — but understand it.

3. **Storing secrets in properties files** — never commit `spring.datasource.password` to Git. Use environment variables or secrets managers (AWS Secrets Manager, Vault).

4. **Using `spring.jpa.hibernate.ddl-auto=create-drop` in prod** — this deletes and recreates your schema on every restart. Only `validate` or `none` in production.

5. **Not separating profile-specific properties** — putting everything in one `application.properties` with if-logic workarounds. Use Spring profiles properly.

---

## Interview Questions

**Q1:** What does `@SpringBootApplication` consist of?
- `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- Component scan starts from the annotated class's package

**Q2:** How does Spring Boot auto-configuration work?
- Reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` in each starter JAR
- Each auto-configuration class is conditional: `@ConditionalOnClass`, `@ConditionalOnMissingBean`, etc.
- Only activates if the relevant class is on classpath and the bean isn't already defined

**Q3:** How do you externalise configuration in Spring Boot?
- `application.properties` / `application.yml` in classpath
- `application-{profile}.properties` for profile-specific values
- Environment variables (override properties)
- Command-line arguments (`--property=value`)
- External config files (from config server, Vault, etc.)

**Q4:** What is the purpose of Spring profiles?
- Environment-specific configuration without code changes
- Different beans, different property values per profile
- Activate via `spring.profiles.active` property or env variable

**Q5:** What is the difference between @Value and @ConfigurationProperties?
- `@Value("${prop.name}")`: inject single property value; not type-safe; no validation; less refactor-friendly
- `@ConfigurationProperties(prefix="...")`: binds a group of related properties to a POJO; supports nesting; supports JSR-303 validation; much better for groups of config

---

## Checklist — Before Moving On
- [ ] I can create a Spring Boot project from scratch using Spring Initializr
- [ ] I understand what @SpringBootApplication does internally
- [ ] I can set up profiles and switch between them
- [ ] I've built the Banking Config Demo mini project
- [ ] I use @ConfigurationProperties for groups of related config
- [ ] I know why NOT to commit secrets to properties files
