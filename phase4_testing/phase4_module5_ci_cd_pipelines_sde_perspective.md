# Module 4.5 — CI/CD Pipelines: SDE Perspective

## Overview
You know CI/CD from your SDET perspective — running test suites in Jenkins or GitHub Actions, reading reports, flagging failures. As an SDE, you OWN the pipeline: compilation, unit tests, integration tests, code quality gates, Docker build, artifact publication, and deployment. This module bridges your existing knowledge to the SDE's full ownership perspective.

**✅ You already know:** Jenkins, GitHub Actions basics, pipeline setup, test reporting, Maven build lifecycle.
**New for you:** build artifact creation, Docker packaging, environment promotion gates, deployment strategies.

**Estimated time:** 3–4 hours

---

## Prerequisites
- Module 4.1–4.4 — Testing modules ✅
- Module 3.2 — Spring Boot setup ✅
- Git/GitHub ✅

---

## Learning Objectives
- Design a complete CI/CD pipeline for a Spring Boot banking service
- Write a production-quality GitHub Actions workflow
- Build a multi-stage Dockerfile for Spring Boot
- Understand deployment strategies (blue-green, canary, rolling)

---

## Core Concepts

### Concept 1 — Complete GitHub Actions Pipeline

```yaml
# .github/workflows/ci-cd.yml
name: Banking API CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: kanishka/banking-api

jobs:
  # ─────────────── STAGE 1: Build & Test ───────────────
  build-test:
    name: Build & Test
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: banking_test
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping"
          --health-interval=10s
          --health-retries=5

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: 'maven'

      - name: Run unit and integration tests
        run: mvn verify --batch-mode
        env:
          SPRING_PROFILES_ACTIVE: test
          SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/banking_test
          SPRING_DATASOURCE_USERNAME: root
          SPRING_DATASOURCE_PASSWORD: root

      - name: Check code coverage threshold
        run: mvn jacoco:check --batch-mode

      - name: Publish test results
        uses: dorny/test-reporter@v1
        if: always()
        with:
          name: JUnit Test Results
          path: target/surefire-reports/*.xml
          reporter: java-junit

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: target/site/jacoco/jacoco.xml

      - name: Upload JAR artifact
        uses: actions/upload-artifact@v4
        with:
          name: banking-api-jar
          path: target/*.jar

  # ─────────────── STAGE 2: Security Scan ───────────────
  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: build-test  # only run if tests pass

    steps:
      - uses: actions/checkout@v4
      - name: OWASP Dependency Check
        run: mvn dependency-check:check
        continue-on-error: true  # don't block for now; review findings

  # ─────────────── STAGE 3: Docker Build & Push ───────────────
  docker:
    name: Build & Push Docker Image
    runs-on: ubuntu-latest
    needs: [build-test, security-scan]
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@v4

      - name: Download JAR
        uses: actions/download-artifact@v4
        with:
          name: banking-api-jar
          path: target/

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

  # ─────────────── STAGE 4: Deploy to Staging ───────────────
  deploy-staging:
    name: Deploy to Staging
    runs-on: ubuntu-latest
    needs: docker
    environment: staging  # requires approval in GitHub Environments for prod

    steps:
      - name: Deploy to staging server
        run: |
          echo "Deploying ${{ github.sha }} to staging"
          # In real project: SSH to server, pull new Docker image, restart service
          # Or: kubectl set image deployment/banking-api banking-api=$IMAGE:$SHA

      - name: Smoke test
        run: |
          sleep 30  # wait for startup
          curl -f https://staging.banking.kanishka.com/api/v1/actuator/health
```

---

### Concept 2 — Multi-Stage Dockerfile

```dockerfile
# Dockerfile
# Stage 1: Build (only JDK needed)
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
# Download dependencies separately (cached layer — won't re-run unless pom.xml changes)
RUN mvn dependency:go-offline -q
RUN mvn package -DskipTests -q

# Stage 2: Runtime (only JRE — smaller image)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Create non-root user for security
RUN addgroup -S banking && adduser -S banking -G banking
USER banking

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD wget -qO- http://localhost:8080/api/v1/actuator/health || exit 1

ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-XX:+UseG1GC", \
    "-XX:MaxGCPauseMillis=200", \
    "-XX:+HeapDumpOnOutOfMemoryError", \
    "-XX:HeapDumpPath=/tmp/", \
    "-jar", "app.jar"]
```

```bash
# Build and run locally
docker build -t banking-api .
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=dev \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/banking \
  banking-api

# Multi-architecture build (for M1 Macs + Linux servers)
docker buildx build --platform linux/amd64,linux/arm64 -t banking-api .
```

---

### Concept 3 — SDET → SDE: Mindset Shift for CI/CD

```
SDET mindset in CI:
- CI is a place where my tests run automatically
- I care about: test results, pass/fail reports
- I configure: test runner, browser/driver setup, parallel execution

SDE mindset in CI:
- CI is the quality gate for my service going to production
- I care about: build status, test coverage, vulnerability scan, Docker image size
- I configure: EVERYTHING — build, test, security scan, Docker, deploy, smoke test
- I own: pipeline failures are MY failures to fix
```

---

### Concept 4 — Deployment Strategies

```
Blue-Green Deployment:
  Blue (v1 live) → all traffic
  Deploy Green (v2) → no traffic yet
  Run smoke tests on Green
  Switch ALL traffic from Blue to Green (instant)
  Keep Blue as rollback target

  ✅ Zero downtime  ✅ Instant rollback
  ❌ 2x infrastructure cost during deployment

Rolling Deployment:
  Replace instances one by one:
  [v1][v1][v1][v1] → [v2][v1][v1][v1] → [v2][v2][v1][v1] → [v2][v2][v2][v2]

  ✅ No extra infrastructure  ✅ Gradual rollout
  ❌ Brief period: old and new versions live simultaneously (need backward-compatible API!)

Canary Deployment:
  Route 5% of traffic to v2, 95% to v1
  Monitor error rates, latency
  Gradually increase to 100% if metrics look good

  ✅ Test with real traffic  ✅ Minimal blast radius on failure
  ❌ Complex to set up  ❌ Need feature flags / traffic routing infra (Istio, ALB)
```

---

## Banking Domain Connection

At Deutsche Bank or TCS banking project deployments:
- Financial services use **blue-green** for zero downtime (transactions can't be dropped)
- **Canary** is used for major algorithm changes (routing 1% of trades to new pricing engine)
- Every deployment has: smoke tests, automated rollback triggers (error rate > 1% → rollback)
- Change management: deployment to production requires change ticket approved by CAB (Change Advisory Board)

Your SDET experience dealing with CI/CD gives you a head start — now you understand not just the test stage but the entire pipeline.

---

## Hands-On Exercises

### Exercise 1 — CI Pipeline Setup (Medium)
**Problem:** Set up a complete GitHub Actions workflow for your Banking API project that:
1. Runs unit tests
2. Runs integration tests (with MySQL service)
3. Checks JaCoCo coverage (>= 80%)
4. Builds a Docker image
5. Pushes to GitHub Container Registry on main branch merge

### Exercise 2 — Dockerfile Optimisation (Medium)
**Problem:** Build two Dockerfiles for your Banking API:
1. Single-stage: `FROM eclipse-temurin:17-jdk` — add JAR, run
2. Multi-stage: builder + JRE runtime

Compare image sizes. Document the difference and why it matters.

### Exercise 3 — Rollback Strategy (Hard)
**Problem:** Document a rollback plan for a banking API deployment that went wrong after 5 minutes. What steps do you take? What metrics do you monitor? How do you decide to rollback vs fix-forward?

---

## Common Mistakes to Avoid
1. **Secrets in GitHub Actions** — never hardcode passwords. Use GitHub Secrets (`${{ secrets.PROD_DB_PASSWORD }}`).
2. **Running Docker as root** — add `USER` instruction to Dockerfile. Running containers as root is a security risk.
3. **Not caching Maven dependencies** — re-downloading on every CI run wastes 3–5 minutes. Use `actions/cache` with `~/.m2/repository`.
4. **Deploying without smoke tests** — always run a health check after deployment before declaring success.
5. **Not tagging Docker images with commit SHA** — `latest` tag alone makes rollback harder. Always tag with `${{ github.sha }}`.

---

## Interview Questions

**Q1:** What is the difference between CI and CD?
- CI (Continuous Integration): auto-build and test on every push. Goal: detect integration bugs early.
- CD (Continuous Delivery): every green CI build is in a release-ready state, deployable on demand.
- CD (Continuous Deployment): every green CI build is automatically deployed to production.

**Q2:** What stages should a production CI/CD pipeline include?
- Build → Unit Tests → Integration Tests → Code Quality Gate → Security Scan → Docker Build → Push to Registry → Deploy to Staging → Smoke Test → Deploy to Prod

**Q3:** What is a multi-stage Docker build and why is it better?
- Build stage uses JDK (large, ~500MB); runtime stage uses JRE (smaller, ~250MB)
- Final image contains only the JAR and JRE — no build tools, source code, test dependencies
- Smaller image = faster pull, less attack surface

**Q4:** How do you handle database migrations in a CI/CD pipeline?
- Flyway/Liquibase runs migrations on application startup (before traffic is served)
- Migrations must be backward-compatible during rolling deployments
- Never auto-migrate on production startup — use a separate Flyway CLI step with approval gate

**Q5:** What is a blue-green deployment?
- Two identical production environments. Switch traffic from old (blue) to new (green) instantaneously.
- Provides zero-downtime deployment and instant rollback capability.

---

## Checklist — Before Moving On
- [ ] My banking project has a complete GitHub Actions CI workflow
- [ ] CI runs tests, checks coverage, builds Docker image
- [ ] I have a working Dockerfile (multi-stage preferred)
- [ ] I understand blue-green vs rolling vs canary deployment
- [ ] I use GitHub Secrets for all credentials (never hardcoded)
