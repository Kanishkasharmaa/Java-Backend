# Module 3.8 — Spring Security & JWT

## Overview
Banking APIs must be secured. This module covers Spring Security 6 configuration, JWT (JSON Web Token) authentication, stateless session management, role-based access control, and the security filter chain. JWT is the industry standard for REST API authentication.

**Estimated time:** 8–10 hours

## Learning Objectives
- Configure Spring Security filter chain
- Implement JWT generation and validation
- Protect endpoints with roles and permissions
- Implement login and token refresh flows
- Understand CSRF, CORS in the context of REST APIs

## Core Concepts

### Concept 1 — Spring Security 6 Configuration

```java
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity // enables @PreAuthorize, @Secured
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtFilter;
    private final CustomUserDetailsService userDetailsService;

    public SecurityConfig(JwtAuthenticationFilter jwtFilter,
                          CustomUserDetailsService userDetailsService) {
        this.jwtFilter        = jwtFilter;
        this.userDetailsService = userDetailsService;
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable()) // REST APIs are stateless — CSRF not needed
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)) // no server-side session
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()          // public
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")    // admin only
                .requestMatchers(HttpMethod.GET, "/api/v1/accounts/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers(HttpMethod.POST, "/api/v1/transfers/**").hasRole("USER")
                .requestMatchers("/actuator/**").hasRole("ADMIN")
                .anyRequest().authenticated()                            // everything else: authenticated
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12); // strength 12
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("https://banking.kanishka.com"));
        config.setAllowedMethods(List.of("GET","POST","PUT","PATCH","DELETE"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

### Concept 2 — JWT Utility

```java
import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import java.security.Key;

@Component
public class JwtUtil {

    @Value("${banking.jwt.secret}")
    private String secret;

    @Value("${banking.jwt.expiration-ms:86400000}")
    private long expirationMs;

    private Key key() {
        return Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    }

    public String generateToken(UserDetails user) {
        return Jwts.builder()
            .setSubject(user.getUsername())
            .claim("roles", user.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority).collect(Collectors.toList()))
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + expirationMs))
            .signWith(key(), SignatureAlgorithm.HS256)
            .compact();
    }

    public String extractUsername(String token) {
        return Jwts.parserBuilder().setSigningKey(key()).build()
            .parseClaimsJws(token).getBody().getSubject();
    }

    public boolean isValid(String token) {
        try {
            Jwts.parserBuilder().setSigningKey(key()).build().parseClaimsJws(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }
}
```

### Concept 3 — JWT Filter

```java
import org.springframework.web.filter.OncePerRequestFilter;
import jakarta.servlet.*;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtUtil jwtUtil;
    private final CustomUserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtUtil jwtUtil, CustomUserDetailsService userDetailsService) {
        this.jwtUtil             = jwtUtil;
        this.userDetailsService  = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {

        String header = request.getHeader("Authorization");

        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return; // no token — let Spring Security handle unauthenticated
        }

        String token = header.substring(7); // strip "Bearer "

        if (jwtUtil.isValid(token)) {
            String username = jwtUtil.extractUsername(token);
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);

            // Set authentication in SecurityContext
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(
                    userDetails, null, userDetails.getAuthorities());
            auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        chain.doFilter(request, response);
    }
}
```

### Concept 4 — Auth Controller (Login + Refresh)

```java
@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    @PostMapping("/login")
    public ResponseEntity<TokenResponse> login(@Valid @RequestBody LoginRequest request) {
        Authentication auth = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(request.getUsername(), request.getPassword())
        );
        UserDetails user = (UserDetails) auth.getPrincipal();
        String token = jwtUtil.generateToken(user);
        return ResponseEntity.ok(new TokenResponse(token, "Bearer", expirationMs));
    }

    @PostMapping("/refresh")
    @PreAuthorize("isAuthenticated()")
    public ResponseEntity<TokenResponse> refresh() {
        UserDetails user = (UserDetails) SecurityContextHolder.getContext()
            .getAuthentication().getPrincipal();
        String newToken = jwtUtil.generateToken(user);
        return ResponseEntity.ok(new TokenResponse(newToken, "Bearer", expirationMs));
    }
}
```

### Concept 5 — Method-Level Security

```java
@Service
public class AccountService {

    @PreAuthorize("hasRole('ADMIN') or #customerId == authentication.name")
    public List<Account> getAccountsByCustomer(String customerId) { /* ... */ }

    @PreAuthorize("hasRole('ADMIN')")
    public void closeAccount(String accountId) { /* ... */ }

    @Secured("ROLE_USER") // simpler alternative to @PreAuthorize
    public TransferResult transfer(TransferRequest request) { /* ... */ }
}
```

## Banking Domain Connection
In Deutsche Bank or Burgan Bank APIs, every request carries a JWT. The token contains:
- Subject: customer/user ID
- Roles: CUSTOMER, TELLER, MANAGER, ADMIN
- Branch code (custom claim)
- Token expiry: 15 minutes for staff, 24 hours for customers

## Common Mistakes to Avoid
1. **Short JWT secret** — must be at least 256 bits (32 characters) for HS256.
2. **Storing JWT in localStorage** — XSS-vulnerable. Use HttpOnly cookies for web apps.
3. **Not setting expiry** — JWTs without expiry are permanent access tokens.
4. **Putting sensitive data in JWT payload** — JWT is base64 encoded (not encrypted by default). Anyone can decode the payload.
5. **Not implementing token revocation** — JWTs can't be invalidated once issued (until expiry). Use refresh token rotation + token blacklist for logout.

## Interview Questions

**Q1:** What is JWT and how does it work?
- Three parts: Header.Payload.Signature (base64url encoded)
- Server signs with secret; client sends in Authorization header; server validates signature on each request
- Stateless — no session storage needed

**Q2:** What is the difference between Authentication and Authorization?
- Authentication: who are you? (login, verify identity)
- Authorization: what can you do? (roles, permissions)

**Q3:** Where should you store JWT on the client?
- HttpOnly cookie: XSS-safe (JS can't read it), CSRF-vulnerable (need CSRF token)
- localStorage/sessionStorage: convenient but XSS-vulnerable
- Memory (state/closure): most secure, lost on refresh

**Q4:** How do you invalidate a JWT before it expires?
- Maintain a token blacklist (Redis) checked on every request
- Short-lived tokens (15 min) + refresh token rotation

**Q5:** What is CSRF and why disable it for REST APIs?
- Cross-Site Request Forgery: attacker tricks browser into sending authenticated request to your site
- Stateless REST APIs (JWT, no session cookies) are not vulnerable — CSRF exploits session cookies
- Disable CSRF when: using token auth instead of session cookies

## Checklist — Before Moving On
- [ ] I can configure Spring Security filter chain from scratch
- [ ] I understand JWT structure and can explain each part
- [ ] I've implemented login + JWT generation + filter
- [ ] I can apply method-level security with @PreAuthorize
- [ ] I understand why CSRF is disabled for REST APIs
