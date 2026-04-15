# Project 6.2 — JWT Auth Service

## Overview
A standalone authentication microservice that other services can call to verify tokens and manage users. This project demonstrates JWT, Spring Security, Redis for token management, and service-to-service communication.

**GitHub Repo:** `banking-auth-service`
**Time to build:** 1–2 weeks

## Features
- User registration with email/phone verification
- Login with JWT + refresh token
- Token validation endpoint (for other services)
- Role management (CUSTOMER, TELLER, ADMIN)
- Redis-backed refresh token storage (TTL = 7 days)
- JWT blacklist for logout before expiry
- Rate limiting on login attempts

## API Endpoints
```
POST /api/v1/auth/register           Register user
POST /api/v1/auth/login              Login → {accessToken, refreshToken}
POST /api/v1/auth/refresh            Refresh access token
POST /api/v1/auth/logout             Blacklist current token
POST /api/v1/auth/validate           Validate token (for other services)
PUT  /api/v1/users/{id}/roles        Assign roles (ADMIN only)
GET  /api/v1/users/{id}              Get user profile
```

## Key Technical Challenges

### 1. Refresh Token Rotation
```java
@PostMapping("/refresh")
public ResponseEntity<TokenPair> refresh(@RequestBody RefreshRequest req) {
    String refreshToken = req.getRefreshToken();
    
    // Validate refresh token from Redis
    String userId = refreshTokenStore.validate(refreshToken);
    if (userId == null) throw new InvalidTokenException("Refresh token invalid or expired");
    
    // Invalidate old refresh token (rotation — prevents reuse)
    refreshTokenStore.invalidate(refreshToken);
    
    // Generate new pair
    UserDetails user = userDetailsService.loadUserById(userId);
    String newAccess  = jwtUtil.generateAccessToken(user);  // 15 min
    String newRefresh = jwtUtil.generateRefreshToken();      // 7 days
    
    refreshTokenStore.store(newRefresh, userId, Duration.ofDays(7));
    
    return ResponseEntity.ok(new TokenPair(newAccess, newRefresh));
}
```

### 2. Token Validation Endpoint (for other services)
```java
@PostMapping("/validate")
public ResponseEntity<TokenClaims> validate(@RequestBody ValidateRequest req) {
    String token = req.getToken();
    
    if (!jwtUtil.isValid(token)) return ResponseEntity.status(401).build();
    if (tokenBlacklist.isBlacklisted(token)) return ResponseEntity.status(401).build();
    
    return ResponseEntity.ok(new TokenClaims(
        jwtUtil.extractUserId(token),
        jwtUtil.extractRoles(token),
        jwtUtil.extractExpiry(token)
    ));
}
```

## Project Milestones
- [ ] Week 1: User entity, registration, login, JWT generation
- [ ] Week 1: Redis integration for refresh tokens and blacklist
- [ ] Week 2: Token refresh rotation, logout, validate endpoint
- [ ] Week 2: Rate limiting (5 failed logins → 15 min lockout)
- [ ] Week 2: Tests, Docker, GitHub Actions CI

## Checklist — Project Complete When:
- [ ] Login flow works end-to-end (register → login → use token → refresh → logout)
- [ ] Refresh tokens rotate on each use
- [ ] Tokens expired by logout cannot be validated
- [ ] Other services can validate tokens via /auth/validate
- [ ] Rate limiting prevents brute force login
- [ ] 80%+ test coverage
