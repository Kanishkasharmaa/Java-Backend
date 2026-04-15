# Module 4.2 — Integration Testing with Spring

## Overview
Unit tests verify individual classes. Integration tests verify that your Spring components work together correctly — controllers, services, repositories, and the DB. This module covers `@SpringBootTest`, `MockMvc` for controller testing, and `@DataJpaTest` for repository testing.

**✅ Your SDET advantage:** You've already tested APIs end-to-end. Integration tests from the SDE perspective are similar but focus on the Spring layer, not the full deployed stack.

**Estimated time:** 4–5 hours

---

## Prerequisites
- Module 4.1 — JUnit 5 & Mockito ✅
- Module 3.3 — REST Controllers ✅
- Module 3.6 — Spring Data JPA ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Choose the right test slice annotation for each layer
- Write MockMvc tests for REST controllers
- Write repository tests with `@DataJpaTest`
- Test security with `@WithMockUser`
- Understand database rollback per test

---

## Core Concepts

### Concept 1 — Spring Boot Test Slices

```
@SpringBootTest      → Full context (all beans, DB, security)
@WebMvcTest         → Web layer only (controllers, filters, security) — service/repo mocked
@DataJpaTest        → JPA context only (entities, repos, H2 test DB)
@JsonTest           → Jackson serialisation/deserialisation
@RestClientTest     → Rest client tests
```

**Rule of thumb:** Use the smallest slice that tests what you need. Smaller = faster.

---

### Concept 2 — MockMvc Controller Tests

```java
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(AccountController.class)
@WithMockUser(roles = "USER")  // bypass security for all tests in class
class AccountControllerTest {

    @Autowired private MockMvc mockMvc;
    @MockBean  private AccountService accountService;  // Mock the service dependency
    @Autowired private ObjectMapper objectMapper;

    @Test
    void getAccount_existingId_returns200() throws Exception {
        // Arrange
        AccountResponse mockAccount = new AccountResponse("ACC001", "CUS001", "SAVINGS", "USD",
            new BigDecimal("5000.00"), "ACTIVE", LocalDateTime.now());
        when(accountService.findById("ACC001")).thenReturn(mockAccount);

        // Act + Assert
        mockMvc.perform(get("/api/v1/accounts/ACC001")
                .accept(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$.id").value("ACC001"))
            .andExpect(jsonPath("$.type").value("SAVINGS"))
            .andExpect(jsonPath("$.balance").value(5000.00))
            .andDo(print()); // print request/response for debugging
    }

    @Test
    void createAccount_validRequest_returns201() throws Exception {
        AccountCreateRequest req = new AccountCreateRequest("CUS001", "SAVINGS", "USD", new BigDecimal("1000.00"));
        AccountResponse created = new AccountResponse("ACC-NEW", "CUS001", "SAVINGS", "USD",
            new BigDecimal("1000.00"), "ACTIVE", LocalDateTime.now());
        when(accountService.create(any())).thenReturn(created);

        mockMvc.perform(post("/api/v1/accounts")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(req)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").value("ACC-NEW"))
            .andExpect(header().exists("Location"));
    }

    @Test
    void createAccount_invalidRequest_returns400WithValidationErrors() throws Exception {
        String badRequest = "{\"holderId\":\"\", \"accountType\":\"INVALID\", \"currency\":\"XX\"}";

        mockMvc.perform(post("/api/v1/accounts")
                .contentType(MediaType.APPLICATION_JSON)
                .content(badRequest))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.errorCode").value("VALIDATION_FAILED"))
            .andExpect(jsonPath("$.violations").isArray())
            .andExpect(jsonPath("$.violations.length()").value(greaterThanOrEqualTo(2)));
    }

    @Test
    void getAccount_notFound_returns404() throws Exception {
        when(accountService.findById("INVALID")).thenThrow(new AccountNotFoundException("INVALID"));

        mockMvc.perform(get("/api/v1/accounts/INVALID"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.errorCode").value("ACCOUNT_NOT_FOUND"));
    }

    @Test
    @WithMockUser(roles = "ADMIN")   // override class-level annotation
    void adminEndpoint_withAdminRole_returns200() throws Exception {
        mockMvc.perform(get("/api/v1/admin/stats"))
            .andExpect(status().isOk());
    }

    @Test
    @WithAnonymousUser  // test unauthenticated
    void createAccount_unauthenticated_returns401() throws Exception {
        mockMvc.perform(post("/api/v1/accounts")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{}"))
            .andExpect(status().isUnauthorized());
    }
}
```

---

### Concept 3 — @DataJpaTest (Repository Layer)

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY) // use H2
class AccountRepositoryTest {

    @Autowired private AccountRepository accountRepository;
    @Autowired private TestEntityManager entityManager; // manage test data

    @Test
    void findByHolderId_existingHolder_returnsAll() {
        // Arrange — using TestEntityManager to create test entities
        Account acc1 = buildAccount("CUS001", AccountType.SAVINGS);
        Account acc2 = buildAccount("CUS001", AccountType.CURRENT);
        Account acc3 = buildAccount("CUS002", AccountType.SAVINGS);
        entityManager.persist(acc1);
        entityManager.persist(acc2);
        entityManager.persist(acc3);
        entityManager.flush();

        // Act
        List<Account> found = accountRepository.findByHolderId("CUS001");

        // Assert
        assertEquals(2, found.size());
        assertTrue(found.stream().allMatch(a -> "CUS001".equals(a.getHolderId())));
    }

    @Test
    void save_newAccount_assignsIdAndTimestamps() {
        Account acc = buildAccount("CUS001", AccountType.SAVINGS);

        Account saved = accountRepository.save(acc);

        assertNotNull(saved.getId());
        assertNotNull(saved.getCreatedAt());
        assertEquals(BigDecimal.ZERO, saved.getBalance());
    }

    @Test
    void findByType_withPagination_returnsCorrectPage() {
        // Create 15 SAVINGS accounts
        for (int i = 0; i < 15; i++) {
            entityManager.persist(buildAccount("CUS00" + i, AccountType.SAVINGS));
        }
        entityManager.flush();

        Page<Account> page = accountRepository.findByType(
            AccountType.SAVINGS, PageRequest.of(0, 10));

        assertEquals(10, page.getContent().size());
        assertEquals(15, page.getTotalElements());
        assertEquals(2, page.getTotalPages());
        assertTrue(page.hasNext());
    }

    private Account buildAccount(String holderId, AccountType type) {
        Account acc = new Account();
        acc.setHolderId(holderId);
        acc.setType(type);
        acc.setCurrency("USD");
        acc.setBalance(BigDecimal.ZERO);
        acc.setStatus(AccountStatus.ACTIVE);
        return acc;
    }
}
```

---

### Concept 4 — Full Integration Test with @SpringBootTest

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
@Transactional // each test is rolled back — no DB dirty state
class AccountIntegrationTest {

    @Autowired private TestRestTemplate restTemplate;
    @Autowired private AccountRepository accountRepository;

    @Test
    void createAndFetchAccount_completeFlow() {
        // Create via API
        AccountCreateRequest createReq = new AccountCreateRequest("CUS001", "SAVINGS", "USD",
            new BigDecimal("5000"));
        ResponseEntity<AccountResponse> createRes = restTemplate.postForEntity(
            "/api/v1/accounts", createReq, AccountResponse.class);

        assertEquals(HttpStatus.CREATED, createRes.getStatusCode());
        String id = createRes.getBody().getId();
        assertNotNull(id);

        // Fetch via API
        ResponseEntity<AccountResponse> getRes = restTemplate.getForEntity(
            "/api/v1/accounts/" + id, AccountResponse.class);

        assertEquals(HttpStatus.OK, getRes.getStatusCode());
        assertEquals("SAVINGS", getRes.getBody().getType());
        assertEquals(new BigDecimal("5000.00"), getRes.getBody().getBalance());

        // Verify in DB directly
        Account inDb = accountRepository.findById(id).orElseThrow();
        assertEquals("CUS001", inDb.getHolderId());
    }
}
```

---

## Banking Domain Connection

Your SDET experience testing Deutsche Bank or Burgan Bank APIs gives you a huge advantage writing integration tests. You already know:
- The expected response format for each endpoint
- Edge cases (empty accounts, large amounts, invalid currencies)
- How authentication headers should work

Apply that knowledge to write integration tests from the SDE side — you're literally testing your own code now.

---

## Hands-On Exercises

### Exercise 1 — Controller Test Suite (Medium)
**Problem:** Write a complete `MockMvc` test class for `TransactionController` with tests for:
- List transactions (paginated)
- Get specific transaction
- Create transaction with valid data
- Create transaction with invalid data (missing fields, negative amount)
- Unauthorised access (403)

### Exercise 2 — Repository Test (Medium)
**Problem:** Write `TransactionRepositoryTest` covering:
- `findByAccount_IdOrderByCreatedAtDesc` (paginated)
- `sumByAccountIdAndType` — verify total debit and credit sums
- `findWithAccountByAccountId` — verify no N+1 (check Hibernate statistics)

### Exercise 3 — Full Transfer Integration Test (Hard)
**Problem:** Write a `TransferIntegrationTest` that:
1. Creates two accounts via API
2. Executes a transfer via API
3. Verifies both balances changed correctly
4. Verifies audit log entry was created (if you have one)
5. Verifies transfer fails when insufficient funds (second transfer for more than balance)

---

## Common Mistakes to Avoid

1. **Using `@SpringBootTest` when `@WebMvcTest` suffices** — full context startup takes 5-20 seconds. Slice tests start in under 1 second.

2. **Not using `@Transactional` in integration tests** — test data leaks into subsequent tests, causing random failures.

3. **Assertions only on status code** — also assert the response body structure and key values.

4. **Not testing error cases** — every endpoint should have at least: happy path, not found, invalid input, unauthorised.

5. **Forgetting `@WithMockUser` / `@WithAnonymousUser`** — `@WebMvcTest` loads security by default; tests fail with 401 without user context.

---

## Interview Questions

**Q1:** What is the difference between `@WebMvcTest` and `@SpringBootTest`?
- `@WebMvcTest`: loads only web layer (controllers, filters, serialisation) — all service/repo beans must be `@MockBean`
- `@SpringBootTest`: loads full application context including all beans and auto-configuration

**Q2:** How do you test a secured endpoint in `@WebMvcTest`?
- Add `@WithMockUser(roles = "USER")` on the test or class
- For JWT-based security: create a test JWT utility that generates valid tokens
- Use `@WithAnonymousUser` to explicitly test unauthenticated access

**Q3:** What is `@DataJpaTest` and what does it load?
- Loads only JPA-related beans: `EntityManager`, repositories, entity auto-configuration
- Configures an in-memory H2 database by default
- Each test is `@Transactional`, rolled back after each test method

**Q4:** How do you test an API that calls an external service?
- `@MockBean` the external service client in your test
- Use WireMock for contract-level testing of external HTTP calls

**Q5:** What is `TestEntityManager` and when do you use it?
- A Spring Test utility wrapping `EntityManager`
- Use in `@DataJpaTest` to persist test data entities (instead of calling `repository.save()`, which is what you're testing)

---

## Checklist — Before Moving On
- [ ] I can write a complete MockMvc test class for any controller
- [ ] I understand the difference between each test slice annotation
- [ ] I use @WithMockUser for secure endpoint tests
- [ ] I've written @DataJpaTest tests for at least one repository
- [ ] I test both happy paths AND error paths
