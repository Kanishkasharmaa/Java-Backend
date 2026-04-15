# Module 6.6 — Behavioural Interview: Banking Domain

## Overview
Behavioural interviews test how you've handled real situations in the past using the STAR framework (Situation, Task, Action, Result). Your 2.5 years at TCS in banking projects gives you rich material. This module prepares your key stories and shows you how to frame them for SDE roles.

**Estimated time:** 2–3 hours (writing your stories)

---

## The STAR Framework

```
S — Situation: What was the context? (2–3 sentences)
T — Task: What was YOUR specific responsibility? (1–2 sentences)
A — Action: What specific steps did YOU take? (3–5 sentences — this is the core)
R — Result: What was the measurable outcome? (1–2 sentences)
```

---

## Your Top 8 STAR Stories (Adapted for SDE Interviews)

### Story 1: Technical Challenge / Problem Solving

**Question:** "Tell me about a time you solved a technically challenging problem."

**Prompt:** Think about your automation work — was there a flaky test you fixed, a race condition you found, a complex API behaviour you debugged?

**Draft STAR:**
> **S:** While automating regression tests for Burgan Bank's fund transfer API, we kept getting intermittent failures in our transfer test suite — the balance assertions were occasionally wrong by small amounts.
>
> **T:** I was responsible for investigating and fixing the reliability of our test suite. The team thought it was a test data issue, but I suspected the root cause was in the application itself.
>
> **A:** I added detailed logging to capture the exact sequence of API calls and responses. I noticed that when two concurrent transfer requests targeted the same account simultaneously, the balance was occasionally not updated correctly — a classic race condition. I reproduced the issue consistently by writing a multi-threaded test. I then traced it to a missing `@Transactional` annotation and lack of optimistic locking. I documented the root cause with a minimal reproduction case, presented it to the dev team, and proposed using `@Version` on the Account entity for optimistic concurrency control.
>
> **R:** The fix eliminated the intermittent failures. I also added a concurrent transfer test to the regression suite to prevent regressions. This gave me a deep understanding of transaction management that I now apply when designing my own services.

---

### Story 2: Handling a Conflict or Disagreement

**Question:** "Tell me about a time you disagreed with a team member or manager."

**Draft STAR:**
> **S:** During a Deutsche Bank project sprint, the development team proposed a testing approach that I believed would miss a significant class of edge cases in the payment validation logic.
>
> **T:** As the SDET responsible for quality, I needed to raise my concern without damaging the working relationship.
>
> **A:** Instead of pushing back in a meeting, I prepared a document listing specific edge cases that weren't covered by the proposed approach, along with a one-page alternative test strategy. I requested a 15-minute sync with the dev lead and architect to walk through it. I focused on the risk to the client (Burgan Bank's transaction processing accuracy) rather than making it personal.
>
> **R:** The team agreed to incorporate the additional edge cases. We found 3 bugs during that additional testing that would have reached production. The incident led to us formalising our test approach review process.

---

### Story 3: Taking Initiative

**Question:** "Tell me about a time you went above and beyond your role."

**Draft STAR:**
> **S:** During my work on Khan Bank's API automation, I noticed that our test suite had no performance validation — we only tested functional correctness.
>
> **T:** This wasn't in my official responsibilities as an SDET, but I was concerned about the payment API's performance under load.
>
> **A:** I self-initiated a JMeter performance test setup during spare time in a sprint. I defined realistic load scenarios based on the bank's stated transaction volumes, ran performance tests against the staging environment, and found that the API response time degraded significantly above 200 concurrent users (>5 seconds for fund transfers).
>
> **R:** This led to the team identifying a missing database index on the transactions table. After adding the index, response times under load dropped from 5s to 400ms. Performance testing was subsequently added as a mandatory step in the release checklist.

---

### Story 4: Learning and Adaptability

**Question:** "Tell me about a time you had to quickly learn something new."

**Draft STAR:**
> **S:** Mid-project at Deutsche Bank, the team decided to add Kafka-based event streaming to replace some of the polling mechanisms in our system. I had no prior Kafka experience.
>
> **T:** I needed to understand Kafka well enough to write integration tests for the event-driven components within two weeks.
>
> **A:** I spent the first week reading the Kafka documentation, completing the Confluent Kafka Fundamentals course, and setting up a local Kafka instance with Docker. I wrote small proof-of-concept producer and consumer programs in Java. In week two, I implemented the integration test harness, using EmbeddedKafka (Spring Kafka test support) to test event publishing and consumption without an external broker.
>
> **R:** The integration tests caught a critical bug — the consumer wasn't handling rebalance events correctly, which would have caused duplicate transaction processing. I also created documentation and a reusable test template for the team, which saved future sprint time.

---

### Story 5: Delivering Under Pressure

**Question:** "Tell me about a time you delivered under a tight deadline."

**Draft STAR:**
> **S:** One week before a major regulatory compliance deadline for Burgan Bank, we discovered that 40% of our automation test suite was failing due to a last-minute schema change in the API.
>
> **T:** As the lead automation engineer, I was responsible for getting the suite back to passing before the release.
>
> **A:** I triaged the failures and categorised them into three groups: test data issues (fix quickly), test script issues (update assertions), and genuine bugs in the new schema (report to dev). I prioritised the critical payment and account management flows, automated the fix for data issues using a bulk script, updated the test scripts for schema changes, and clearly documented the genuine bugs with reproduction steps for the dev team. I communicated daily status to the project manager.
>
> **R:** The critical regression suite was passing within 4 days. The 2 genuine bugs were fixed by the dev team before release. The release went live without incident and met the regulatory deadline.

---

### Story 6: Mentoring Others

**Question:** "Tell me about a time you helped or mentored a colleague."

**Draft STAR:**
> **S:** A new junior SDET joined our team at TCS and was struggling with REST API automation concepts — REST Assured, JSON parsing, and test design.
>
> **T:** I volunteered to mentor them alongside my regular work responsibilities.
>
> **A:** I set up weekly 1-hour pairing sessions for 6 weeks. Each session had a specific topic: week 1 — REST basics and Postman, week 2 — REST Assured fundamentals, etc. I created a "Banking API Testing Guide" document specific to our project. I also shared my working test scripts as reference examples and reviewed their code weekly.
>
> **R:** Within 6 weeks, they were independently writing and maintaining test scripts. They later identified a critical regression in the account freeze API that my automated suite had missed (because it was a newly added feature). The documentation I created became a team onboarding resource.

---

## Questions to Prepare Answers For

### Core Behavioural Questions

| Question | Story to Use |
|---------|-------------|
| "Tell me about yourself" | Career arc: SDET → learning SDE → transition |
| "Why do you want to move to SDE?" | Genuine interest, complement test mindset with build mindset |
| "Why are you leaving TCS?" | Growth, backend development opportunity |
| "Tell me about a challenging technical problem" | Story 1 |
| "Tell me about a conflict at work" | Story 2 |
| "Tell me about a time you went beyond role" | Story 3 |
| "Tell me about learning something new" | Story 4 |
| "Tell me about delivering under pressure" | Story 5 |
| "Why should we hire you?" | Unique combination: test mindset + backend skills + banking domain |

---

## "Tell Me About Yourself" Script

```
"I'm Kanishka, currently working as an SDET at TCS for the past 2.5 years,
primarily in the banking domain — I've worked on projects for Deutsche Bank,
Khan Bank, and Burgan Bank, building automation frameworks for payment APIs,
fund transfers, and account management systems.

My work has been deeply technical — I write Java test code, work with REST APIs
daily, configure CI/CD pipelines, and debug complex backend behaviour. What I've
realized is that I want to move from validating software to building it.

Over the past [X months], I've invested heavily in backend development — Spring Boot,
REST API design, Spring Security, database design with JPA and MySQL, messaging
with Kafka, and microservices architecture. I've built a [project] that demonstrates
these skills.

I believe my combination of banking domain expertise, Java skills, and quality mindset
makes me uniquely positioned for a backend role in fintech or banking tech."
```

---

## "Why SDE?" Script

```
"As an SDET, I spend a lot of time understanding how systems should behave and
finding where the implementation falls short of that expectation. Over time, I've
found myself increasingly interested in being on the side that designs and builds
those systems.

My testing background means I naturally think about edge cases, failure modes, and
testability from the start — not as an afterthought. That's exactly the quality
mindset good backend engineers need.

I've been making this transition seriously for [X months], building real Spring Boot
projects, learning design patterns, microservices, and system design. I'm ready to
apply everything I've learned."
```

---

## What NOT to Say in Interviews

```
❌ "I'm tired of testing" (sounds negative)
✅ "I want to build — testing gave me the perfect foundation"

❌ "My current employer doesn't give me opportunities"
✅ "I'm looking for a role where I can grow into backend architecture"

❌ "I don't have [X years] of Spring Boot experience"
✅ "I've been building Spring Boot projects independently for [X months], and I'm 
   bringing strong Java fundamentals and banking domain context from my SDET work"

❌ Long answers without structure
✅ STAR format always — Situation (brief), Task (brief), Action (detailed), Result (specific)

❌ "We" in your stories ("We fixed the bug...")
✅ "I" — your individual contribution: "I identified, I proposed, I implemented..."
```

---

## Checklist — Before Your First Interview
- [ ] I've written out all 6 STAR stories in full (not just notes)
- [ ] I've practiced "tell me about yourself" out loud 5+ times
- [ ] I've practiced "why SDET → SDE" out loud until it sounds natural
- [ ] My answers use specific numbers and outcomes (e.g., "reduced test time by 40%")
- [ ] I say "I" not "we" in every story
- [ ] I have 3–5 questions to ask the interviewer at the end
