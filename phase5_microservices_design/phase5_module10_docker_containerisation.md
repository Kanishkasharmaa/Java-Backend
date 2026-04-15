# Module 5.10 — Docker & Containerisation

## Overview
Docker packages your Spring Boot service into a portable container that runs identically everywhere — local machine, CI, staging, production. This module covers Docker fundamentals, writing optimised Dockerfiles for Spring Boot, Docker Compose for local development, and container best practices.

**Why it matters:** Every modern Java backend deployment uses containers. You'll be expected to write Dockerfiles, debug container issues, and understand Docker Compose.

**Estimated time:** 4–5 hours

---

## Prerequisites
- Module 4.5 — CI/CD Pipelines ✅ (basic Docker knowledge introduced there)

---

## Learning Objectives
- Write an optimised multi-stage Dockerfile for Spring Boot
- Use Docker Compose for local development with MySQL, Redis, Kafka
- Understand Docker networking, volumes, and environment variables
- Apply container security best practices

---

## Core Concepts

### Concept 1 — Spring Boot Dockerfile Walkthrough

```dockerfile
# ── Stage 1: Build ──────────────────────────────────────────
FROM eclipse-temurin:17-jdk-alpine AS builder

# Set working directory
WORKDIR /app

# Copy pom.xml FIRST — separate layer for dependency download
COPY pom.xml .
# Pre-download dependencies (cached unless pom.xml changes)
RUN mvn dependency:go-offline -B -q

# Now copy source (changes frequently — separate layer)
COPY src ./src
RUN mvn package -DskipTests -B -q

# ── Stage 2: Extract layers (Spring Boot layered JARs) ───────
FROM builder AS extractor
WORKDIR /app
RUN java -Djarmode=layertools -jar target/*.jar extract

# ── Stage 3: Runtime ──────────────────────────────────────────
FROM eclipse-temurin:17-jre-alpine

# Security: create and use non-root user
RUN addgroup -S banking && adduser -S banking -G banking
USER banking

WORKDIR /app

# Copy Spring Boot layers separately for better cache utilisation
COPY --from=extractor --chown=banking:banking /app/dependencies/ ./
COPY --from=extractor --chown=banking:banking /app/snapshot-dependencies/ ./
COPY --from=extractor --chown=banking:banking /app/spring-boot-loader/ ./
COPY --from=extractor --chown=banking:banking /app/application/ ./

EXPOSE 8080

# Health check — used by Docker and Kubernetes
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD wget -qO- http://localhost:8080/api/v1/actuator/health || exit 1

# JVM tuning for containers
ENTRYPOINT ["java", \
    "-XX:+UseContainerSupport", \
    "-XX:MaxRAMPercentage=75.0", \
    "-XX:+UseG1GC", \
    "-XX:MaxGCPauseMillis=200", \
    "-XX:+HeapDumpOnOutOfMemoryError", \
    "-XX:HeapDumpPath=/tmp/heap.hprof", \
    "-Djava.security.egd=file:/dev/./urandom", \
    "org.springframework.boot.loader.launch.JarLauncher"]
```

---

### Concept 2 — Docker Compose for Local Development

```yaml
# docker-compose.yml — local dev stack
version: '3.8'

services:
  # MySQL Database
  mysql:
    image: mysql:8.0
    container_name: banking-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: banking_dev
      MYSQL_USER: banking
      MYSQL_PASSWORD: banking123
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql                    # persist data
      - ./src/main/resources/db/migration:/docker-entrypoint-initdb.d  # auto-init schema
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      retries: 5

  # Redis Cache
  redis:
    image: redis:7-alpine
    container_name: banking-redis
    ports:
      - "6379:6379"
    command: redis-server --requirepass redis123

  # Zookeeper (Kafka dependency)
  zookeeper:
    image: confluentinc/cp-zookeeper:7.4.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181

  # Kafka
  kafka:
    image: confluentinc/cp-kafka:7.4.0
    container_name: banking-kafka
    depends_on: [zookeeper]
    ports:
      - "9092:9092"
    environment:
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true"

  # Banking API (your Spring Boot app)
  banking-api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: banking-api
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_started
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/banking_dev  # use service name, not localhost!
      SPRING_DATASOURCE_USERNAME: banking
      SPRING_DATASOURCE_PASSWORD: banking123
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PASSWORD: redis123
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/api/v1/actuator/health"]
      interval: 30s
      timeout: 5s
      retries: 5

volumes:
  mysql_data:   # named volume — persists between container restarts
```

```bash
# Start full stack
docker-compose up -d

# Rebuild banking-api image after code changes
docker-compose up -d --build banking-api

# View logs
docker-compose logs -f banking-api

# Stop and remove containers (keep volumes)
docker-compose down

# Stop and remove everything including volumes
docker-compose down -v
```

---

### Concept 3 — Essential Docker Commands

```bash
# Build image
docker build -t banking-api:1.0 .
docker build -t banking-api:1.0 --target builder .  # only build up to 'builder' stage

# Run container
docker run -d \
  --name banking-api \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/banking \
  banking-api:1.0

# Inspect container
docker logs -f banking-api          # follow logs
docker exec -it banking-api sh      # open shell inside container
docker inspect banking-api          # view full container config

# Container management
docker ps                           # running containers
docker ps -a                        # all containers (including stopped)
docker stop banking-api             # graceful shutdown
docker rm banking-api               # remove stopped container

# Image management
docker images                       # list images
docker rmi banking-api:1.0         # remove image
docker system prune                 # remove all stopped containers + unused images

# Pull from registry
docker pull ghcr.io/kanishka/banking-api:latest

# Push to registry
docker tag banking-api:1.0 ghcr.io/kanishka/banking-api:1.0
docker push ghcr.io/kanishka/banking-api:1.0
```

---

### Concept 4 — Container Security Best Practices

```dockerfile
# 1. Run as non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# 2. Read-only filesystem where possible
# docker run --read-only banking-api

# 3. Drop unnecessary capabilities
# docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE banking-api

# 4. No sensitive data in Dockerfile or image layers
# ❌ NEVER do this:
ENV DB_PASSWORD=my_secret_password   # visible in image history!

# ✅ Pass secrets at runtime:
# docker run -e DB_PASSWORD=$SECRET banking-api
# Or: use Docker secrets, Kubernetes secrets, AWS Secrets Manager

# 5. Scan image for vulnerabilities
# docker scout cves banking-api:1.0
# trivy image banking-api:1.0
```

---

## .dockerignore File

```
# .dockerignore — prevents these from being sent to Docker build context
target/
.git/
.github/
*.md
*.log
.idea/
*.iml
docker-compose*.yml
Dockerfile*
.gitignore
```

---

## Interview Questions

**Q1:** What is the difference between a Docker image and a Docker container?
- Image: read-only template (like a class)
- Container: running instance of an image (like an object instance)

**Q2:** What is a multi-stage Docker build and why use it?
- Multiple FROM instructions in one Dockerfile; each stage can use different base image
- Build stage uses JDK; runtime stage uses JRE (smaller, fewer packages = smaller attack surface)
- Builder files (source code, Maven cache) not included in final image

**Q3:** How do containers communicate in Docker Compose?
- Containers in same Compose file share a network by default
- Use service name as hostname (not localhost): `jdbc:mysql://mysql:3306/banking`

**Q4:** What is a Docker volume and why use one?
- Persistent storage that survives container restarts/deletion
- Named volumes (`mysql_data`) managed by Docker; bind mounts (`./data:/app/data`) map host folder

**Q5:** How would you set MAX heap for a Spring Boot container?
- `-XX:+UseContainerSupport` — JVM respects cgroup memory limits (not host memory)
- `-XX:MaxRAMPercentage=75.0` — use 75% of container memory limit as max heap
- Set container memory limit: `docker run --memory=2g banking-api`

---

## Checklist — Before Moving On
- [ ] I have a working multi-stage Dockerfile for my banking-api project
- [ ] I have a docker-compose.yml with MySQL, Redis, and my app
- [ ] My app starts successfully with `docker-compose up`
- [ ] I run containers as non-root user
- [ ] I use `-XX:+UseContainerSupport` in my ENTRYPOINT
