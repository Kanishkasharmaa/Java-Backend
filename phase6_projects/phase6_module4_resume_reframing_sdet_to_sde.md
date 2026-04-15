# Module 6.4 — Resume Reframing: SDET to SDE

## Overview
This module is not about code. It's about positioning yourself correctly for SDE roles using your 2.5 years of SDET experience at TCS. Your background is more valuable than you think — but only if you frame it in SDE terms. This module shows you exactly how.

**This is one of the highest-value modules in the entire course.**

**Estimated time:** 3–4 hours (writing + reflection)

---

## Why Your SDET Background is an Unexpected Advantage

Most SDE candidates have never:
- Analysed API contracts for correctness
- Thought deeply about failure modes and edge cases
- Worked with CI/CD pipelines
- Written production-quality test scenarios
- Understood the full request lifecycle from consumer to backend

You have done all of these. The reframing challenge is: **stop describing what you did as testing, and start describing what you built and what you know**.

---

## The Reframing Framework

### Before (SDET framing) → After (SDE framing)

| What you did (SDET) | How to say it (SDE) |
|--------------------|---------------------|
| "Wrote automation test scripts for REST APIs" | "Built a REST API validation framework using REST Assured and Java, covering functional and contract testing of banking payment APIs" |
| "Worked on a BDD framework with Cucumber/Gherkin" | "Designed and implemented a BDD test framework using Java, TestNG, and Cucumber that served as the executable specification for 3 banking API projects" |
| "Used Selenium for UI automation" | "Built a scalable browser automation framework with Java and Selenium WebDriver using the Page Object Model design pattern" |
| "Ran pipelines in Jenkins" | "Configured and maintained CI/CD pipelines in Jenkins for automated regression and integration test execution, integrated with GitHub and JIRA" |
| "Wrote test cases for Deutsche Bank APIs" | "Gained deep understanding of banking domain: account management, fund transfers, SWIFT/SEPA payment flows, regulatory compliance requirements" |
| "Used Maven for build management" | "Experienced with Maven dependency management, build lifecycle, plugin configuration, and multi-module project structure" |
| "Reported bugs in JIRA" | "Worked in Agile sprints using JIRA for ticket tracking, sprint planning, and defect management" |

---

## Resume Bullet Point Rewrites

### Your Current SDET Bullets (approximate) → Better SDE Bullets

**Original:**
> Automated regression test suites for core banking APIs using REST Assured

**Rewritten:**
> Developed and maintained automated API validation framework in Java using REST Assured, verifying business logic correctness and schema compliance for Deutsche Bank's account management and payment processing APIs

---

**Original:**
> Implemented BDD framework using Cucumber and TestNG

**Rewritten:**
> Designed executable specification framework using Java + Cucumber + TestNG, enabling non-technical stakeholders to define acceptance criteria that ran as integration test suites in CI pipelines

---

**Original:**
> Worked on automation for Khan Bank payment APIs

**Rewritten:**
> Engineered API test automation for Khan Bank's international payment system covering SWIFT transaction flows, currency conversion, and high-value transfer workflows, contributing to a 40% reduction in manual regression time

---

**Original:**
> JMeter performance testing

**Rewritten:**
> Conducted load and performance testing using JMeter for banking APIs, identifying throughput bottlenecks and establishing SLA baselines for transaction throughput and response time

---

## Resume Sections to Add

### Technical Skills Section (SDE-focused)

```
Languages:   Java 17, SQL
Frameworks:  Spring Boot, Spring MVC, Spring Data JPA, Spring Security
Databases:   MySQL, H2
Messaging:   Apache Kafka (basics), RabbitMQ
Testing:     JUnit 5, Mockito, REST Assured, Cucumber, MockMvc
DevOps:      Git, GitHub Actions, Jenkins, Docker, Maven
Tools:       Postman, JIRA, IntelliJ IDEA
Domain:      Banking (Payment Processing, Account Management, KYC, SWIFT/SEPA)
```

### Projects Section (NEW — from this course)

```
1. Banking REST API  (github.com/kanishka/banking-api)
   Spring Boot 3, JWT Auth, Spring Data JPA, MySQL, JaCoCo, Docker
   - Built complete RESTful API for account and transaction management
   - Implemented JWT-based authentication with role-based access control
   - Achieved 85% code coverage with JUnit 5 + Mockito + @WebMvcTest
   - Containerised with Docker and deployed with GitHub Actions CI/CD

2. [Add more projects as you complete Phase 6]
```

---

## Talking About Your Background in Interviews

### When Asked: "You're an SDET, why should we hire you as an SDE?"

**Draft answer:**
> "My SDET background gives me a perspective most SDE candidates don't have. I've spent 2.5 years understanding exactly how poorly written APIs behave under failure conditions, which edge cases cause bugs, and how code should be structured to be testable — which is the same as well-structured. I've worked in Java throughout my career, used Maven, Git, and CI/CD pipelines daily, and have deep banking domain knowledge from working on three bank payment systems. I've spent the last [X months] intensively building Spring Boot services, REST APIs, JPA, security, and microservices — so I now have the backend implementation skills to complement the quality mindset I already have."

---

### When Asked: "Tell me about a challenging technical problem you solved"

**Strong answer using SDET experience:**
> "While testing Burgan Bank's fund transfer API, I noticed that concurrent transfer requests to the same account occasionally resulted in incorrect balances. The API would return 200 but the balance subtraction wasn't atomic. I traced it to a missing `@Transactional` annotation and a race condition in the balance update logic. I documented the root cause, proposed the fix (optimistic locking with versioning), and worked with the dev team to implement and verify the fix. This experience taught me why transaction isolation and concurrency control matter in banking systems — which is something I now apply when designing my own services."

---

## Job Application Strategy

### Roles to Target (in order of fit)

1. **Junior/Mid Java Backend SDE** — fintech, banking (Deutsche Bank, Infosys FinTech, Mphasis, Capgemini, TCS SDE track)
2. **Java Full-Stack SDE** (if you're open to some frontend)
3. **Java Backend SDE at product companies** — PhonePe, Razorpay, Navi, Paytm, CRED
4. **Banking tech roles** — RBC, Barclays India, Standard Chartered GIC, Goldman Sachs (aggressive target)

### Companies That Value Domain + Tech Combination
- Product companies with banking products: Razorpay, PayU, Cashfree, BillDesk
- Banking GICs (Global In-house Centres): HSBC, RBC, Barclays, Deutsche Bank, JP Morgan India
- Indian banks with tech divisions: HDFC Bank, ICICI Bank (iLabs)
- Big IT in banking COEs: Infosys BPM, Wipro Banking Practice, Cognizant FSI

---

## LinkedIn Profile Reframing

### Headline Options (pick one):

1. `Java Backend Developer | Spring Boot | Banking Domain | SDET → SDE Transition`
2. `Backend Software Engineer (Java) | Fintech | Spring Boot | 2.5 Years Banking Domain Experience`
3. `Java SDE | Spring Boot, REST APIs, Microservices | Ex-SDET | Banking Domain Expert`

### About Section (draft):

> Software Engineer with 2.5 years of professional experience in the banking and financial services domain, working with Deutsche Bank, Khan Bank, and Burgan Bank on API automation and quality engineering. Currently deepening expertise in Java backend development — Spring Boot, REST API design, JPA/Hibernate, Spring Security (JWT), Docker, and Kafka.
>
> My background in SDET gives me a unique advantage as a backend developer: I build with testability in mind, think deeply about failure modes and edge cases, and have hands-on experience with CI/CD pipelines and API contract design.
>
> Open to: Java Backend SDE / Software Engineer roles in fintech, banking technology, or product companies.

---

## Action Plan

### Week 1–2
- [ ] Rewrite resume with SDE framing (use this module's examples)
- [ ] Update LinkedIn headline and About section
- [ ] Create `banking-api` project on GitHub (Phase 6 Project 1)

### Week 3–4
- [ ] Apply to 5–10 companies (target fintech/banking tech)
- [ ] Start leetcode Easy × 5 per week
- [ ] Research companies before each application (check their tech stack)

### Week 5+
- [ ] Apply to product companies (PhonePe, Razorpay, etc.)
- [ ] Prepare behavioral STAR stories (Module 6.6)
- [ ] Do 2 mock interviews (peer or platform like Pramp/Interviewing.io)

---

## Checklist
- [ ] Resume rewritten with SDE framing for every bullet
- [ ] All SDET experience presented as domain + engineering skill, not just "testing"
- [ ] Projects section added with GitHub links
- [ ] LinkedIn updated
- [ ] Practiced "why SDET → SDE" answer out loud (not just in your head)
- [ ] Practiced "challenging technical problem" story using banking examples
