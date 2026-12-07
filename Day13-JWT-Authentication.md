# Day 13: JWT Authentication (Token-Based Login)

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, browser DevTools, jwt.io | **Builds on:** Day 12 project

---

## 1. Goal of Today

On Day 12 every request carried the **e-mail and password** (HTTP Basic). Today the user logs in **once**, receives a **token**, and sends **only the token** afterwards. The password travels once.

By the end of the class, every student will:

- Understand what a **JWT** (JSON Web Token) is: header, payload, signature
- Explain why tokens are better than sending the password every time, and what their risks are
- Generate a signed token at login and **validate** it on every request with a **custom Spring Security filter**
- Return clear errors for **expired** and **invalid** tokens
- Use `Authorization: Bearer <token>` in Postman, Swagger UI and the BusGo web pages

### Output students will see

| What | Output |
|---|---|
| `POST /api/auth/login` | **200** with `"accessToken": "eyJhbGciOi..."`, `"tokenType": "Bearer"`, `"expiresInSeconds": 3600` and the user |
| The token pasted into **jwt.io** | A readable payload: `sub`, `role`, `iat`, `exp` (anybody can read it, nobody can change it) |
| `GET /api/buses` with `Authorization: Bearer <customer token>` | **403** (same rules as Day 12) |
| `GET /api/buses` with `Authorization: Bearer <admin token>` | **200** |
| The Day 12 way (HTTP Basic) | Now **401**: the server accepts tokens only |
| A token whose payload was edited (role changed to ADMIN) | **401** `Invalid token. Please log in again.` |
| A token after its expiry time | **401** `Your session has expired. Please log in again.` |
| An expired token on a **public** URL (search) | **200**: public pages keep working |
| Browser DevTools → Application → Session Storage | The token, and the home page shows "session until 19:45" |
| The web pages after expiry | Automatic redirect to `login.html` with "Your session has expired" |

---

## 2. Concept Explanation

### 2.1 The problem with HTTP Basic (Day 12)

| Problem | Why it matters |
|---|---|
| The **password** is sent with **every** request | More chances for it to leak (logs, proxies, a bug) |
| The browser page had to **store the password** | If the page is attacked, the password is stolen, not just a short-lived key |
| The server checks the password with **BCrypt on every request** | BCrypt is slow on purpose, so every API call becomes slow |
| No expiry | A stolen Basic header works until the user changes the password |

**Better idea:** check the password **once**, then give the client a **short-lived proof of identity** (a token). The next requests carry the token, not the password.

### 2.2 Three ways to remember a logged-in user

| | Basic (Day 12) | Server session (cookie) | **Token (JWT)** |
|---|---|---|---|
| What the client sends | E-mail + password every time | A session id (cookie) | A signed token |
| Server memory | None | **Session table** on the server | **None** (stateless) |
| Several servers behind a load balancer | Easy | Needs shared sessions | **Easy** |
| Mobile apps and other clients | Easy | Awkward (cookies) | **Easy** |
| Can be revoked at once | Change password | Delete the session | **Hard** (it is valid until it expires) |

JWT is popular for REST APIs because **any server that knows the secret key can check a token without asking a database**.

### 2.3 What is a JWT?

A JWT is **one text string with three parts separated by dots**:

```
eyJhbGciOiJIUzI1NiJ9 . eyJpc3MiOiJCdXNHbyIsInN1YiI6ImN1c3RvbWVy... . 4Fv1b0xk3YcQ...
|__________________|   |__________________________________________|   |_____________|
      HEADER                            PAYLOAD                          SIGNATURE
```

Each part is **Base64URL**-encoded. Decoded:

**Header**: how the token is signed

```json
{ "alg": "HS256" }
```

**Payload**: the **claims** (facts about the user)

```json
{
  "iss": "BusGo",
  "sub": "customer@busgo.com",
  "role": "CUSTOMER",
  "jti": "0c0e9d0e-6c1a-4a3e-9d1b-5b1b0e0f7a11",
  "iat": 1764920000,
  "exp": 1764923600
}
```

| Claim | Meaning |
|---|---|
| `iss` | **Issuer**: who created the token (BusGo) |
| `sub` | **Subject**: whom the token is about (the e-mail) |
| `role` | Our own claim: the user's role |
| `jti` | **JWT id**: a unique id for this token |
| `iat` | **Issued at** (seconds since 1970) |
| `exp` | **Expires at**. After this time the token is refused |

**Signature**: proof that nobody changed the token

```
signature = HMAC-SHA256( base64url(header) + "." + base64url(payload), SECRET KEY )
```

### 2.4 The two most important facts about JWT

1. **A JWT is signed, not encrypted.** Anybody who has the token can **read** the payload (paste it on jwt.io). So **never put passwords, card numbers or other secrets in a token.**
2. **The signature makes the token tamper-proof.** If somebody changes `"role":"CUSTOMER"` to `"role":"ADMIN"`, the signature no longer matches, and the server **rejects** it. Only the server knows the **secret key**, so only the server can create a valid signature.

> **Analogy:** a **cinema ticket with a hologram stamp**. Everybody can read the seat number on it, but nobody can make a fake with the stamp. The staff at the door only check the stamp, and do not phone the box office.

### 2.5 The login flow

```
 Browser / Postman                                   BusGo server
        |                                                 |
        |  1. POST /api/auth/login  {email, password}     |
        |------------------------------------------------>|  check the password (BCrypt, once)
        |                                                 |  create a JWT: sub, role, exp, sign it
        |  2. 200  { accessToken: "eyJ...", expires... }  |
        |<------------------------------------------------|
        |                                                 |
        |  3. GET /api/bookings/my                        |
        |     Authorization: Bearer eyJ...                |
        |------------------------------------------------>|  JwtAuthenticationFilter:
        |                                                 |   - check the signature and expiry
        |                                                 |   - read the e-mail and role from the claims
        |  4. 200  [ ...my tickets... ]                   |  (no database lookup, no BCrypt)
        |<------------------------------------------------|
```

`Bearer` means "whoever **bears** (holds) this token gets in". That is also the risk: **a stolen token works until it expires.** So we keep tokens **short-lived**.

### 2.6 The new filter inside the Spring Security chain

```
 Request
    |
    v
 RequestLoggingFilter  (request id, Day 11/12)
    |
    v
 +--------------- Spring Security filter chain ---------------+
 |  JwtAuthenticationFilter   <-- NEW (replaces HTTP Basic)   |
 |     reads "Authorization: Bearer <token>"                  |
 |     valid?  -> puts the user and role in the SecurityContext
 |     invalid -> leaves the request anonymous (+ remembers why)
 |  ...                                                       |
 |  AuthorizationFilter: do the URL rules allow this user?    |
 +------------------------------------------------------------+
    |                                      |
    v                                      v
 Controller                  401 (not logged in / bad token)  or  403 (wrong role)
```

Everything we built on Day 12 stays: the URL rules, `@PreAuthorize`, the ownership check, the 401/403 JSON handlers. Only **how the user is identified** changes: from the Basic header to the token.

### 2.7 Design decisions

| Decision | Our choice | Reason |
|---|---|---|
| Library | **jjwt** (`io.jsonwebtoken`, version 0.12.x) | Simple, widely used |
| Algorithm | **HS256** (HMAC with SHA-256, one shared secret) | Simple. (Big systems with many services often use RS256: private key signs, public key verifies) |
| Secret | A random text of **at least 32 characters** in configuration. In production from an **environment variable** | A short or guessable secret lets attackers forge tokens |
| Lifetime | 60 minutes in dev, 30 in prod | Short = a stolen token is useful for a short time |
| What the filter trusts | The **claims in the token** (`sub`, `role`), no database lookup | Stateless and fast. Trade-off: a changed role applies only after the token expires |
| Invalid token on a **public** URL | Ignore the token, continue as anonymous | An old token must not break the search page |
| Invalid token on a **protected** URL | **401** with a clear message | The client knows it must log in again |
| Filter registration | `new JwtAuthenticationFilter(...)` inside `SecurityConfig`, **not** a `@Component` | A filter that is a bean is also registered a second time by Spring Boot |

### 2.8 Where should the browser keep the token?

| Place | Risk |
|---|---|
| `localStorage` | Survives restarts, but **any script on the page can read it** (XSS) |
| `sessionStorage` (**we use this**) | Cleared when the tab closes. Still readable by scripts on the page |
| `HttpOnly` cookie | Scripts cannot read it, but then CSRF protection is needed again |

All options have trade-offs. The real defence is: **never put untrusted text in the page** (we use `esc()` since Day 4), use **HTTPS**, and keep tokens **short-lived**.

### 2.9 Logout and revocation (honest answer)

A stateless token **cannot be cancelled by the server** before its `exp`. "Logout" means the **client deletes the token**. If you really need to revoke tokens (a stolen device, a banned user), you must keep a **list of revoked token ids (`jti`)** on the server, which brings back some state. Real systems also use a **refresh token** (long-lived, used only to get a new short access token). We discuss both in the homework.

---

## 3. Step-by-Step

1. Add the three **jjwt** dependencies to `pom.xml`.
2. Add the JWT properties (`secret`, `expiration-minutes`) to the properties files.
3. Create `JwtService` (create and read tokens) and `JwtAuthenticationFilter`.
4. Update `SecurityConfig` (replace Basic with the filter) and `RestAuthenticationEntryPoint` (clear messages).
5. Create `LoginResponse`; update `AuthService`, `AuthController` and `OpenApiConfig` (Bearer in Swagger).
6. Update the front end: `js/auth.js` and `login.html`.
7. Run, and test every case in section 6.

---

## 4. Project Structure (after Day 13)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 12.

```
busgo
├── pom.xml                                                [CHANGED]  + jjwt
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java
    │   │           ├── config
    │   │           │   ├── DataInitializer.java
    │   │           │   ├── RequestLoggingFilter.java
    │   │           │   ├── BusgoHealthIndicator.java
    │   │           │   └── OpenApiConfig.java              [CHANGED]  Bearer token in Swagger
    │   │           ├── security
    │   │           │   ├── SecurityConfig.java             [CHANGED]  JWT filter instead of Basic
    │   │           │   ├── JwtService.java                 [NEW]  create, read and check tokens
    │   │           │   ├── JwtAuthenticationFilter.java    [NEW]  reads "Authorization: Bearer ..."
    │   │           │   ├── CustomUserDetailsService.java
    │   │           │   ├── RestAuthenticationEntryPoint.java [CHANGED]  expired / invalid messages
    │   │           │   └── RestAccessDeniedHandler.java
    │   │           ├── controller
    │   │           │   ├── AuthController.java             [CHANGED]  login returns a token
    │   │           │   └── (others unchanged)
    │   │           ├── dto
    │   │           │   ├── LoginResponse.java              [NEW]
    │   │           │   └── (others unchanged)
    │   │           ├── service
    │   │           │   ├── AuthService.java                [CHANGED]  creates the token
    │   │           │   └── (others unchanged)
    │   │           └── (everything else unchanged)
    │   └── resources
    │       ├── application.properties                      [CHANGED]
    │       ├── application-dev.properties                  [CHANGED]
    │       ├── application-prod.properties                 [CHANGED]
    │       └── static
    │           ├── js
    │           │   └── auth.js                             [CHANGED]  token instead of password
    │           ├── login.html                              [CHANGED]
    │           └── (other pages unchanged)
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 `pom.xml` (CHANGED)

Add inside `<dependencies>`:

```xml
<!-- JWT: create and verify tokens (version is NOT managed by Spring Boot) -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

Then **Maven → Update Project** (Alt + F5).

**Explanation:** jjwt is split in three: the **API** (the classes we write code against), the **implementation** and the **Jackson** part (JSON reading). The last two are only needed at runtime. All three must have the **same version**.

---

### 5.2 Properties (CHANGED)

**`application.properties`**: change the version and add the lifetime:

```properties
busgo.app.version=0.0.13
```

```properties
# ---------- JWT (Day 13) ----------
# How long a token is valid (the secret itself is set per profile)
busgo.jwt.expiration-minutes=60
```

**`application-dev.properties`**: add (a development-only secret, at least 32 characters):

```properties
# ---------- JWT (Day 13) ----------
busgo.jwt.secret=busgo-dev-secret-key-must-be-at-least-32-characters-long
```

**`application-prod.properties`**: add:

```properties
# ---------- JWT (Day 13) ----------
# The secret comes from an environment variable: NEVER write a production secret in a file
busgo.jwt.secret=${JWT_SECRET}
busgo.jwt.expiration-minutes=30
```

**Make a strong production secret** (at least 32 random characters). For example:

- Git Bash, Linux, macOS: `openssl rand -hex 32`
- Windows PowerShell: `$b = New-Object byte[] 48; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)`

Set the result as the environment variable `JWT_SECRET` (Eclipse: Run Configurations → Environment tab, as on Day 5).

**Explanation:**

- The **secret is the most important value of the whole security system.** Anyone who knows it can create tokens for any user, including an admin.
- The dev secret is public (it is in these notes), so it must **never** be used in production. In prod there is **no default**: if `JWT_SECRET` is missing, the app **refuses to start** (a good, safe failure).

---

### 5.3 `JwtService.java` (NEW)

**Path:** `src/main/java/com/busgo/security/JwtService.java`

```java
package com.busgo.security;

import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.time.temporal.ChronoUnit;
import java.util.Date;
import java.util.UUID;

import javax.crypto.SecretKey;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import com.busgo.model.Role;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;

// Creates and reads JWT tokens. It knows the secret key; nobody else should.
@Service
public class JwtService {

    private static final String ISSUER = "BusGo";

    private final SecretKey key;
    private final long expirationMinutes;

    public JwtService(@Value("${busgo.jwt.secret}") String secret,
                      @Value("${busgo.jwt.expiration-minutes}") long expirationMinutes) {

        byte[] keyBytes = secret.getBytes(StandardCharsets.UTF_8);
        if (keyBytes.length < 32) {
            // Fail fast: a short secret is easy to guess
            throw new IllegalStateException("busgo.jwt.secret must be at least 32 characters long (256 bits)");
        }
        this.key = Keys.hmacShaKeyFor(keyBytes);
        this.expirationMinutes = expirationMinutes;
    }

    // ---------- CREATE a token (at login) ----------
    public String generateToken(String email, Role role) {
        Instant now = Instant.now();

        return Jwts.builder()
                .issuer(ISSUER)
                .subject(email)                                   // "sub": who the token is about
                .claim("role", role.name())                       // our own claim
                .id(UUID.randomUUID().toString())                 // "jti": unique id of this token
                .issuedAt(Date.from(now))                         // "iat"
                .expiration(Date.from(now.plus(expirationMinutes, ChronoUnit.MINUTES)))   // "exp"
                .signWith(key)                                    // HS256 signature with our secret
                .compact();                                       // build the final "xxx.yyy.zzz" string
    }

    // ---------- READ a token (on every request) ----------
    // Checks the signature, the issuer and the expiry.
    // Throws ExpiredJwtException (expired) or another JwtException (fake, changed, broken).
    public Claims parseToken(String token) throws JwtException {
        return Jwts.parser()
                .requireIssuer(ISSUER)
                .verifyWith(key)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    public long getExpirationSeconds() {
        return expirationMinutes * 60;
    }
}
```

**Explanation:**

- The constructor builds the **secret key** from the text and refuses to start if it is shorter than 32 bytes (jjwt also refuses weak keys).
- `generateToken`: the builder sets each claim, then `signWith(key)` signs it (HS256 is chosen automatically for a 256-bit key) and `compact()` produces the string.
- `parseToken`: one call **verifies everything**: the signature, the issuer, the expiry date. If anything is wrong, it throws an exception (`ExpiredJwtException` is a special `JwtException`). We never trust a token that was not parsed through this method.
- The service is a normal Spring bean (`@Service`), and its values come from the properties files (Day 2).

---

### 5.4 `JwtAuthenticationFilter.java` (NEW)

**Path:** `src/main/java/com/busgo/security/JwtAuthenticationFilter.java`

```java
package com.busgo.security;

import java.io.IOException;
import java.util.List;

import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.web.filter.OncePerRequestFilter;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.ExpiredJwtException;
import io.jsonwebtoken.JwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

// Runs on EVERY request, inside the Spring Security filter chain.
// NOT a @Component on purpose: SecurityConfig creates it. (A filter that is a bean
// would be registered a second time by Spring Boot.)
@RequiredArgsConstructor
@Slf4j
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    // The reason is stored here, so that the 401 response can say why
    public static final String AUTH_ERROR_ATTRIBUTE = "busgo.auth.error";

    private final JwtService jwtService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        String header = request.getHeader("Authorization");

        // Expected format:  Authorization: Bearer eyJhbGciOi...
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7).trim();

            try {
                Claims claims = jwtService.parseToken(token);   // signature + issuer + expiry are checked here

                String email = claims.getSubject();
                String role = claims.get("role", String.class);

                if (email != null && role != null
                        && SecurityContextHolder.getContext().getAuthentication() == null) {

                    // "Spring, this request is from <email>, with the authority ROLE_<role>"
                    UsernamePasswordAuthenticationToken authentication = new UsernamePasswordAuthenticationToken(
                            email, null, List.of(new SimpleGrantedAuthority("ROLE_" + role)));
                    authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

                    SecurityContextHolder.getContext().setAuthentication(authentication);
                }

            } catch (ExpiredJwtException ex) {
                request.setAttribute(AUTH_ERROR_ATTRIBUTE, "Your session has expired. Please log in again.");

            } catch (JwtException | IllegalArgumentException ex) {
                log.debug("Rejected a token: {}", ex.getMessage());
                request.setAttribute(AUTH_ERROR_ATTRIBUTE, "Invalid token. Please log in again.");
            }
        }

        // Always continue. A request without a valid token simply stays "anonymous":
        // public URLs work, protected URLs get a 401 from the entry point.
        filterChain.doFilter(request, response);
    }
}
```

**Explanation:**

- `OncePerRequestFilter`: Spring guarantees one run per request.
- The filter **never rejects the request itself.** It only **identifies** the user, if it can. Whether the request is allowed is decided later by the URL rules (`AuthorizationFilter`) and by `@PreAuthorize`.
- On a valid token it creates an `Authentication` object with the e-mail (the "principal") and the authority `ROLE_CUSTOMER` or `ROLE_ADMIN`, and puts it into the `SecurityContextHolder`. From that moment everything from Day 12 works unchanged: `hasRole(...)`, `authentication.getName()` in controllers, and the ownership checks.
- On an **expired** or **invalid** token, the request stays anonymous, and we store the **reason** in a request attribute. The entry point (5.5) uses it when the URL is protected.
- Why not reject at once? Because an old token in the browser must **not** break **public** pages such as the bus search.

---

### 5.5 `RestAuthenticationEntryPoint.java` (CHANGED)

**Path:** `src/main/java/com/busgo/security/RestAuthenticationEntryPoint.java`

```java
package com.busgo.security;

import java.io.IOException;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import com.busgo.dto.ApiError;
import com.fasterxml.jackson.databind.ObjectMapper;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

// Called by Spring Security when somebody who is NOT authenticated asks for a protected URL  ->  401
@Component
@RequiredArgsConstructor
public class RestAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final ObjectMapper objectMapper;

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                         AuthenticationException authException) throws IOException {

        // Did the JWT filter leave a reason (expired / invalid token)?
        String message = "Authentication is required. Please log in.";
        Object reason = request.getAttribute(JwtAuthenticationFilter.AUTH_ERROR_ATTRIBUTE);
        if (reason != null) {
            message = reason.toString();
        }

        ApiError body = ApiError.of(HttpStatus.UNAUTHORIZED, message, request.getRequestURI());

        response.setStatus(HttpStatus.UNAUTHORIZED.value());
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        objectMapper.writeValue(response.getOutputStream(), body);
    }
}
```

**Explanation:** only the message changed. If the JWT filter noticed an expired or invalid token, the 401 says so. If there was no token at all, the message stays "Authentication is required. Please log in."

---

### 5.6 `SecurityConfig.java` (CHANGED)

**Path:** `src/main/java/com/busgo/security/SecurityConfig.java`

```java
package com.busgo.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

import lombok.RequiredArgsConstructor;

@Configuration
@EnableMethodSecurity          // switches on @PreAuthorize
@RequiredArgsConstructor
public class SecurityConfig {

    private final RestAuthenticationEntryPoint authenticationEntryPoint;
    private final RestAccessDeniedHandler accessDeniedHandler;
    private final JwtService jwtService;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        http
            // No sessions, no cookies: every request carries its own token
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .exceptionHandling(ex -> ex
                    .authenticationEntryPoint(authenticationEntryPoint)     // not logged in  -> 401 JSON
                    .accessDeniedHandler(accessDeniedHandler))              // wrong role     -> 403 JSON

            // THE NEW PART: read "Authorization: Bearer <token>" before Spring's own login filter
            .addFilterBefore(new JwtAuthenticationFilter(jwtService), UsernamePasswordAuthenticationFilter.class)

            // THE RULES (unchanged from Day 12): the FIRST matching rule wins
            .authorizeHttpRequests(auth -> auth

                // --- pages, documentation, health: public ---
                .requestMatchers("/", "/*.html", "/js/**", "/css/**", "/favicon.ico", "/error").permitAll()
                .requestMatchers("/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers("/actuator/health/**", "/actuator/info").permitAll()
                .requestMatchers("/actuator/**").hasRole("ADMIN")

                // --- register and login: public ---
                .requestMatchers("/api/auth/register", "/api/auth/login").permitAll()

                // --- read-only customer search API: public ---
                .requestMatchers(HttpMethod.GET,
                        "/api/hello", "/api/status", "/api/info",
                        "/api/cities/**", "/api/routes", "/api/trips/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/buses/*/trips").permitAll()

                // --- admin only ---
                .requestMatchers("/api/buses/**").hasRole("ADMIN")
                .requestMatchers(HttpMethod.POST, "/api/routes", "/api/trips").hasRole("ADMIN")
                .requestMatchers("/api/admin/**").hasRole("ADMIN")

                // --- bookings: any logged-in user (the service checks who owns a ticket) ---
                .requestMatchers("/api/bookings/**").authenticated()

                // --- everything else needs a login ---
                .anyRequest().authenticated());

        return http.build();
    }

    // BCrypt: still used to HASH passwords (register) and to CHECK them (login)
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // Needed by the login endpoint to check e-mail and password
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration configuration) throws Exception {
        return configuration.getAuthenticationManager();
    }
}
```

**Explanation (what changed from Day 12):**

- The line `.httpBasic(...)` is **gone**. The server no longer understands the Basic header. (A Basic request is now just an anonymous request.)
- `.addFilterBefore(new JwtAuthenticationFilter(jwtService), UsernamePasswordAuthenticationFilter.class)` puts our filter **early** in the chain, before Spring's own login filter, so the user is known before the URL rules are checked.
- We create the filter with `new` **inside** this method (not as a bean), so Spring Boot does not also register it a second time as a normal servlet filter.
- **The URL rules did not change at all.** That is the benefit of separating "who are you" (filter) from "what may you do" (rules). BCrypt and the `AuthenticationManager` are still used, but **only at login**.

---

### 5.7 `LoginResponse.java` (NEW)

**Path:** `src/main/java/com/busgo/dto/LoginResponse.java`

```java
package com.busgo.dto;

import io.swagger.v3.oas.annotations.media.Schema;

@Schema(description = "Result of a successful login: the token and the user")
public record LoginResponse(

        @Schema(description = "The JWT. Send it as: Authorization: Bearer <accessToken>")
        String accessToken,

        @Schema(description = "Always Bearer", example = "Bearer")
        String tokenType,

        @Schema(description = "Seconds until the token expires", example = "3600")
        long expiresInSeconds,

        UserResponse user) {
}
```

---

### 5.8 `AuthService.java` (CHANGED)

**Path:** `src/main/java/com/busgo/service/AuthService.java`

```java
package com.busgo.service;

import java.util.List;

import org.springframework.data.domain.Sort;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.LoginRequest;
import com.busgo.dto.LoginResponse;
import com.busgo.dto.RegisterRequest;
import com.busgo.dto.UserResponse;
import com.busgo.exception.ConflictException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.UserMapper;
import com.busgo.model.AppUser;
import com.busgo.model.Role;
import com.busgo.repository.AppUserRepository;
import com.busgo.security.JwtService;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional(readOnly = true)
public class AuthService {

    private final AppUserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final AuthenticationManager authenticationManager;
    private final UserMapper userMapper;
    private final JwtService jwtService;

    // ---------- REGISTER: always creates a CUSTOMER (unchanged) ----------
    @Transactional
    public UserResponse register(RegisterRequest request) {
        String email = request.email().trim().toLowerCase();

        if (userRepository.existsByEmailIgnoreCase(email)) {
            throw new ConflictException("An account with this email already exists");
        }

        AppUser user = new AppUser();
        user.setName(request.name().trim());
        user.setEmail(email);
        user.setPassword(passwordEncoder.encode(request.password()));   // HASH it, never store the real password
        user.setRole(Role.CUSTOMER);                                    // the client cannot choose the role

        AppUser saved = userRepository.save(user);
        log.info("New customer registered with id {}", saved.getId());
        return userMapper.toResponse(saved);
    }

    // ---------- LOGIN: check the password ONCE, then give a token ----------
    public LoginResponse login(LoginRequest request) {
        // Throws BadCredentialsException when the e-mail or the password is wrong  ->  401
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.email().trim(), request.password()));

        AppUser user = userRepository.findByEmailIgnoreCase(request.email().trim())
                .orElseThrow(() -> new ResourceNotFoundException("User not found"));

        String token = jwtService.generateToken(user.getEmail(), user.getRole());
        log.info("User {} logged in", user.getId());

        return new LoginResponse(token, "Bearer", jwtService.getExpirationSeconds(), userMapper.toResponse(user));
    }

    // ---------- WHO AM I ----------
    public UserResponse getUserByEmail(String email) {
        AppUser user = userRepository.findByEmailIgnoreCase(email.trim())
                .orElseThrow(() -> new ResourceNotFoundException("User not found"));
        return userMapper.toResponse(user);
    }

    // ---------- ADMIN: list every user ----------
    public List<UserResponse> getAllUsers() {
        return userRepository.findAll(Sort.by("id"))
                .stream()
                .map(userMapper::toResponse)
                .toList();
    }
}
```

**Explanation:**

- `login` has two steps: **(1)** `authenticationManager.authenticate(...)` checks the password with BCrypt (exactly as on Day 12). **(2)** `jwtService.generateToken(...)` creates the token.
- The password is checked **only here**. All other requests use the token.
- We log the user **id**, never the token, the e-mail or the password. (A logged token is as good as a password until it expires.)

---

### 5.9 `AuthController.java` (CHANGED, the login method)

**Path:** `src/main/java/com/busgo/controller/AuthController.java`

Add the import `com.busgo.dto.LoginResponse` and replace the `login` method:

```java
    @Operation(summary = "Log in and get a token",
               description = "Checks the e-mail and password. Returns a JWT. "
                       + "Send it on the next requests as the header: Authorization: Bearer <accessToken>")
    @PostMapping("/login")
    public LoginResponse login(@Valid @RequestBody LoginRequest request) {
        return authService.login(request);
    }
```

The `register` and `me` methods do not change. (`me` still uses `Authentication authentication`: it is now filled by our JWT filter instead of the Basic filter, and the controller code does not notice.)

---

### 5.10 `OpenApiConfig.java` (CHANGED): Bearer in Swagger

**Path:** `src/main/java/com/busgo/config/OpenApiConfig.java`

Change the security scheme part:

```java
    private static final String BEARER_AUTH = "bearerAuth";

    @Bean
    public OpenAPI busgoOpenApi(@Value("${busgo.app.version}") String version,
                                @Value("${busgo.support.email}") String supportEmail) {
        return new OpenAPI()
                .info(new Info()
                        .title("BusGo API")
                        .description("REST API of BusGo, a bus ticket booking system: "
                                + "search buses, view seats and book tickets. "
                                + "Log in with POST /api/auth/login, copy the accessToken, "
                                + "click Authorize and paste the token.")
                        .version(version)
                        .contact(new Contact().name("BusGo Team").email(supportEmail)))
                // Describes "Authorization: Bearer <JWT>": Swagger UI shows an "Authorize" button
                .components(new Components().addSecuritySchemes(BEARER_AUTH,
                        new SecurityScheme()
                                .type(SecurityScheme.Type.HTTP)
                                .scheme("bearer")
                                .bearerFormat("JWT")))
                .addSecurityItem(new SecurityRequirement().addList(BEARER_AUTH));
    }
```

(The imports stay the same as on Day 12. Remove the old `BASIC_AUTH` constant.)

---

### 5.11 Front end: `js/auth.js` (CHANGED)

**Path:** `src/main/resources/static/js/auth.js`

Replace the whole file:

```javascript
// Shared login helpers for all BusGo pages (JWT version)
const TOKEN_KEY = "busgoToken";   // the JWT
const USER_KEY = "busgoUser";     // { id, name, email, role }

// A JWT payload is only Base64URL text: anybody (including this page) can READ it.
// Reading it does NOT prove it is genuine: only the server can check the signature.
function decodeJwtPayload(token) {
    const base64 = token.split(".")[1].replace(/-/g, "+").replace(/_/g, "/");
    const json = decodeURIComponent(
        atob(base64).split("").map(c => "%" + c.charCodeAt(0).toString(16).padStart(2, "0")).join(""));
    return JSON.parse(json);
}

// Remember the login for this browser tab only (sessionStorage is cleared when the tab closes)
function saveLogin(loginResponse) {
    sessionStorage.setItem(TOKEN_KEY, loginResponse.accessToken);
    sessionStorage.setItem(USER_KEY, JSON.stringify(loginResponse.user));
}

function clearLogin() {
    sessionStorage.removeItem(TOKEN_KEY);
    sessionStorage.removeItem(USER_KEY);
}

// The token, or null if there is none or it has already expired
function getToken() {
    const token = sessionStorage.getItem(TOKEN_KEY);
    if (!token) return null;
    try {
        const payload = decodeJwtPayload(token);
        if (payload.exp * 1000 <= Date.now()) {   // exp is in SECONDS
            clearLogin();
            return null;
        }
    } catch (e) {
        clearLogin();
        return null;
    }
    return token;
}

function currentUser() {
    if (!getToken()) return null;
    try {
        return JSON.parse(sessionStorage.getItem(USER_KEY));
    } catch (e) {
        return null;
    }
}

function isAdmin() {
    const user = currentUser();
    return user !== null && user.role === "ADMIN";
}

function logout() {
    // Stateless token: "logging out" = forgetting it
    clearLogin();
    window.location.href = "/";
}

// Works like fetch(), but adds "Authorization: Bearer <token>" when somebody is logged in.
// If the server answers 401 for a logged-in user, the token is no longer valid: go to the login page.
function authFetch(url, options = {}) {
    const headers = Object.assign({}, options.headers);
    const token = getToken();
    if (token) {
        headers["Authorization"] = "Bearer " + token;
    }
    return fetch(url, Object.assign({}, options, { headers: headers })).then(response => {
        if (response.status === 401 && token) {
            clearLogin();
            window.location.href = "/login.html?expired=1&next=" + encodeURIComponent(window.location.pathname);
        }
        return response;
    });
}

// For protected pages: send visitors to the login page, or show "403" for the wrong role
function requireRole(role) {
    const user = currentUser();
    if (!user) {
        window.location.href = "/login.html?next=" + encodeURIComponent(window.location.pathname);
        return false;
    }
    if (role && user.role !== role) {
        document.body.innerHTML =
            "<h2 style='padding:40px;font-family:Arial'>403: this page needs the " + role + " role. " +
            "<a href='/'>Go home</a> or <a href='#' onclick='logout()'>log out</a></h2>";
        return false;
    }
    return true;
}

// Shows "Hello, Ravi Kumar (CUSTOMER) | session until 19:45 | Logout" or a Login link
function renderUserBar(elementId) {
    const box = document.getElementById(elementId);
    if (!box) return;
    const user = currentUser();
    if (user) {
        const exp = decodeJwtPayload(getToken()).exp * 1000;
        const until = new Date(exp).toLocaleTimeString("en-IN", { hour: "2-digit", minute: "2-digit" });
        box.innerHTML = "Hello, " + user.name.replace(/</g, "&lt;") + " (" + user.role + ") &nbsp;|&nbsp; " +
                        "session until " + until + " &nbsp;|&nbsp; " +
                        "<a href='#' onclick='logout(); return false;'>Logout</a>";
    } else {
        box.innerHTML = "<a href='/login.html'>Login / Register</a>";
    }
}
```

**Explanation:**

- The page now stores the **token**, never the password. `authFetch` adds `Authorization: Bearer <token>`.
- The other pages (`index.html`, `buses.html`, `trips.html`) need **no change**, because they already use `authFetch`, `requireRole`, `isAdmin`, `renderUserBar` from Day 12.
- `decodeJwtPayload` shows that **the browser can read the payload** (the expiry time, for example). That is fine and normal. It is **not** a security check: only the server can verify the signature.
- `getToken()` also checks the expiry in the browser, so an expired session is dropped before a useless request is sent.
- In `authFetch`, a **401 for a logged-in user** means the server refused the token. We clear the login and go to `login.html`.

---

### 5.12 `login.html` (CHANGED)

**Path:** `src/main/resources/static/login.html`

Make **two** changes in the `<script>`.

**1. In the login form handler**, replace the success part (the call to `saveLogin`):

```javascript
            fetch("/api/auth/login", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({ email: email, password: password })
            }).then(r => {
                if (r.ok) {
                    r.json().then(data => {
                        saveLogin(data);     // the token and the user. The password is NOT stored.
                        const next = new URLSearchParams(window.location.search).get("next");
                        window.location.href = next || "/";
                    });
                } else {
                    showError(r, "Login failed");
                }
            });
```

**2. At the end of the script**, show a message when the session has expired:

```javascript
        // Redirected here because the token expired?
        if (new URLSearchParams(window.location.search).get("expired")) {
            showMessage("Your session has expired. Please log in again.", false);
        }
```

**Explanation:** the response of `/api/auth/login` is now an object with the `accessToken` and the `user`, so `saveLogin(data)` stores both. The register form is unchanged.

---

## 6. How to Run and Test

### 6.1 Get a token

`POST /api/auth/login` with body `{ "email": "customer@busgo.com", "password": "Customer@123" }` → **200**

```json
{
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJCdXNHbyIsInN1YiI6ImN1c3RvbWVyQGJ1c2dvLmNvbSIsInJvbGUiOiJDVVNUT01FUiIs...",
    "tokenType": "Bearer",
    "expiresInSeconds": 3600,
    "user": {
        "id": 2,
        "name": "Ravi Kumar",
        "email": "customer@busgo.com",
        "role": "CUSTOMER"
    }
}
```

(The real token is longer, with 2 dots. Yours will differ.) A wrong password gives **401** `Invalid email or password`, as before.

### 6.2 Read the token on jwt.io

1. Copy the `accessToken`. Open **https://jwt.io** and paste it into the "Encoded" box.
2. The **Header** shows `{"alg": "HS256"}`.
3. The **Payload** shows `iss`, `sub` (the e-mail), `role`, `jti`, `iat`, `exp`.
4. Tell the students: *"A stranger on the internet can read this. So there are no secrets inside."*
5. **Warning:** paste only **development** tokens into websites. Never paste a production token anywhere.

### 6.3 Use the token in Postman

For each request: **Authorization tab → Type: Bearer Token → paste the token.** Postman sends `Authorization: Bearer eyJ...`.

**Time-saving trick:** make Postman store the token automatically.

1. In the login request open the **Scripts** (or **Tests**) tab and add:

```javascript
pm.collectionVariables.set("token", pm.response.json().accessToken);
```

2. On the collection, set **Authorization → Bearer Token → `{{token}}`**.
3. Now every request in the collection uses the token of the last login.

### 6.4 The same rules as Day 12, with tokens

Log in as the **customer** and as the **admin** (`admin@busgo.com` / `Admin@123`), and test:

| Request | No token | Customer token | Admin token |
|---|:---:|:---:|:---:|
| `GET /api/cities` | 200 | 200 | 200 |
| `GET /api/auth/me` | 401 | 200 | 200 |
| `GET /api/buses` | 401 | **403** | 200 |
| `POST /api/trips` | 401 | **403** | 201 |
| `GET /api/admin/users` | 401 | **403** | 200 |
| `GET /actuator/metrics` | 401 | **403** | 200 |
| `POST /api/bookings` | 401 | 201 | 201 |
| `GET /api/bookings/my` | 401 | 200 | 200 |
| `GET /api/bookings/{pnr}` of another customer | 401 | **403** | 200 |

Nothing in the **rules** changed. Only the way the user is recognised did.

### 6.5 Basic authentication no longer works

Send `GET /api/auth/me` with **Authorization → Basic Auth** (customer e-mail and password, the Day 12 way) → **401** `Authentication is required. Please log in.` The server now accepts tokens only.

### 6.6 Bad tokens

| Request header | Result |
|---|---|
| No `Authorization` header, protected URL | **401** `Authentication is required. Please log in.` |
| `Authorization: Bearer abc` (garbage) | **401** `Invalid token. Please log in again.` |
| `Authorization: Bearer <a real token with one letter changed>` | **401** `Invalid token. Please log in again.` |
| `Authorization: <the token>` (no `Bearer `) | **401** `Authentication is required. Please log in.` |
| `Authorization: Bearer <garbage>` on a **public** URL (`GET /api/cities`) | **200** (the bad token is ignored) |

The 401 body has the usual `ApiError` format, including the `requestId`.

### 6.7 Try to forge a token (the signature in action)

1. Log in as the **customer** and paste the token on jwt.io.
2. In the **Payload** box, change `"role": "CUSTOMER"` to `"role": "ADMIN"`. jwt.io creates a **new token** (signed with its own sample secret).
3. Copy the new token and call `GET /api/buses` with it.
4. Result: **401** `Invalid token. Please log in again.` The signature does not match **our** secret, so the changed payload is useless.
5. Say it aloud: *"The role is in the token, and the server believes it. It can, because nobody except the server can create a valid signature."*

### 6.8 Expiry

1. In `application-dev.properties` temporarily set `busgo.jwt.expiration-minutes=1` (it overrides the value in `application.properties`; add the line if it is not there). Restart.
2. Log in and call `GET /api/auth/me`: **200**.
3. Wait **more than one minute** and call it again: **401** `Your session has expired. Please log in again.`
4. Call `GET /api/cities` with the **same expired token**: **200** (public URL).
5. Remove the temporary line (back to 60 minutes) and restart.

### 6.9 Swagger UI

1. Open `http://localhost:8080/swagger-ui.html`.
2. Open **Authentication → POST /api/auth/login → Try it out → Execute**. Copy the `accessToken` value (without quotes).
3. Click **Authorize**, paste **only the token** (Swagger adds the word `Bearer` itself), click **Authorize**.
4. Try `GET /api/auth/me`, `GET /api/buses` (as admin), and so on.

### 6.10 The web pages

1. Open `http://localhost:8080/login.html` and log in as the customer.
2. Open DevTools (F12) → **Application** → **Session Storage** → `localhost:8080`. You see `busgoToken` (the token) and `busgoUser`. There is **no password** anywhere.
3. The home page header shows `Hello, Ravi Kumar (CUSTOMER) | session until 19:45 | Logout`.
4. In the DevTools **Network** tab, click a protected request and see the header `Authorization: Bearer eyJ...`.
5. In the Console run `sessionStorage.setItem("busgoToken", "abc")`, then reload `buses.html`: the page cannot decode the token, drops the login and sends you to `login.html`.
6. With a 1-minute lifetime (6.8): log in, wait, and click **Bus Manager** or reload a page. You are sent to `login.html` and the red message says **"Your session has expired. Please log in again."**
7. Click **Logout**: the token disappears from Session Storage.

### 6.11 Look at the logs

Call a protected URL with a broken token and read the console:

```
14:20:01.100 DEBUG [e83a1f20] c.b.security.JwtAuthenticationFilter - Rejected a token: JWT strings must contain exactly 2 period characters. Found: 0
14:20:01.104 INFO  [e83a1f20] c.b.config.RequestLoggingFilter - GET /api/buses -> 401 (4 ms)
```

(The exact `DEBUG` text depends on the jjwt version.) The token itself is **never** logged.

---

## 7. Live Demos for the Class

### Demo 1: Anatomy of a token (5 minutes)

Log in, copy the token, and split it at the dots. Decode each part of the first two with any Base64URL decoder (or with the browser console: `JSON.parse(atob("<header part>"))`). Show that the third part is just bytes. Then use jwt.io for the nice view.

### Demo 2: The secret is everything

1. Change `busgo.jwt.secret` in `application-dev.properties` to another 32+ character text. Restart.
2. Use the token from before: **401** `Invalid token`. Every token that was issued with the old secret is dead.
3. Explain: this is how a company reacts to a **leaked secret** (it changes the secret and everybody must log in again). It also shows why the secret must be in an environment variable, not in a Git repository.

### Demo 3: Basic is gone

Show the Day 12 request (Basic Auth) failing with 401, and the same user succeeding with a Bearer token. Ask: *"What exactly did we remove from `SecurityConfig`, and what did we add?"*

### Demo 4: Filter order

1. In `SecurityConfig`, temporarily replace `addFilterBefore(...)` with `addFilterAfter(new JwtAuthenticationFilter(jwtService), AuthorizationFilter.class)` (import `org.springframework.security.web.access.intercept.AuthorizationFilter`).
2. Call `GET /api/auth/me` with a valid token: **401**. The URL rules were checked **before** the token was read, so the user looked anonymous.
3. Restore `addFilterBefore`. The lesson: authentication must happen **before** authorization.

### Demo 5: The double registration trap

This one is a **talk with the code on the board** (nothing to run):

1. Spring Boot automatically registers **every `Filter` bean** as a normal servlet filter. If `JwtAuthenticationFilter` were a `@Component`, it would be registered **twice**: once by Spring Boot, and once by us in the security chain.
2. `OncePerRequestFilter` stops the second copy from doing the work again, but the filter would still be registered in **two places**, which is confusing and can cause strange ordering problems.
3. That is why we write `new JwtAuthenticationFilter(jwtService)` inside `SecurityConfig` and do **not** annotate the class. Ask: *"Which of our other filters is a `@Component`, and why is that fine for it?"* (`RequestLoggingFilter` is meant to wrap the whole request, so Spring Boot's own registration, with `@Order`, is exactly what we want.)

### Demo 6: Expired token on a public page

Use the expired token from 6.8 on the search endpoint (works) and on `/api/bookings/my` (401 with the "expired" message). Explain the design decision: public pages must not break because of an old token.

### Demo 7: What the token does NOT protect

Ask the students: *"If somebody steals a token (from a shared computer, or from a log), what can he do? For how long? How can we limit the damage?"* Answers: act as that user until `exp`; use **short** lifetimes, **HTTPS**, never log tokens, clear `sessionStorage` on logout, and (homework) refresh tokens and a revocation list.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `WeakKeyException: The signing key's size is ... bits which is not secure enough` | The secret is shorter than 32 characters | Use at least 32 characters |
| `IllegalStateException: busgo.jwt.secret must be at least 32 characters long` | Same, from our own check | Same |
| `Could not resolve placeholder 'busgo.jwt.secret'` (prod) | `JWT_SECRET` environment variable not set | Set it in the run configuration (Environment tab) |
| `NoSuchMethodError` / compile errors with `Jwts.parserBuilder()`, `setSubject(...)`, `signWith(key, SignatureAlgorithm.HS256)` | Code from old tutorials (jjwt 0.11) | We use **0.12**: `Jwts.parser()`, `subject(...)`, `signWith(key)` |
| `ClassNotFoundException: io.jsonwebtoken.impl.DefaultJwtBuilder` (or similar) at runtime | `jjwt-impl` / `jjwt-jackson` missing, or versions differ | Add all three with the **same version** |
| A valid token returns 401 | Wrong header format: `Bearer` + one space + token, no quotes, no line break | Copy only the token. Check Postman's Authorization tab |
| 401 `Invalid token` right after a restart | The secret changed (for example it was random on each start) | Keep the secret stable in the properties |
| A valid admin token gets 403 | The authority is not `ROLE_ADMIN` (prefix missing), or the `role` claim is missing | The filter must add `"ROLE_" + role` |
| Missing token gives **403** instead of 401 | The entry point is not set in `exceptionHandling` | Keep `.authenticationEntryPoint(authenticationEntryPoint)` |
| The filter never runs | It was not added to the chain | Check `.addFilterBefore(...)` |
| The filter runs but the user is still anonymous | The filter was added **after** the authorization step | Use `addFilterBefore(..., UsernamePasswordAuthenticationFilter.class)` |
| Swagger "Try it out" still returns 401 | The token was pasted with the word `Bearer` as well, or it has expired | Paste only the token, log in again |
| Browser page jumps to login all the time | The token is expired, or `busgoToken` is broken | Log in again, check Session Storage |
| `atob` / `InvalidCharacterError` in the console | Base64URL (`-` and `_`) was not converted | Use the `replace` calls in `decodeJwtPayload` |
| Old Basic-auth Postman requests fail | The server accepts only Bearer tokens now | Change the Authorization type |
| Role changed in the database, but the user is still an admin | The token carries the role until it expires | Expected for stateless tokens. See homework 4 |
| The token appears in the server log | A header or object was logged | Never log tokens or `Authorization` headers |

---

## 9. Recap

- **HTTP Basic** sends the password on every request. A **token** lets the user send the password **once**, at login.
- A **JWT** has three Base64URL parts: **header**, **payload (claims)** and **signature**. Common claims: `iss`, `sub`, `iat`, `exp`, `jti`, plus our own `role`.
- A JWT is **signed, not encrypted**: anybody can read it, nobody can change it without the secret. **No secrets in the payload.**
- **HS256** signs with a shared secret: at least **32 random characters**, from an **environment variable** in production.
- Login: check the password with **BCrypt once**, then create the token (`JwtService.generateToken`). The client sends `Authorization: Bearer <token>` afterwards.
- A custom **`OncePerRequestFilter`** (`JwtAuthenticationFilter`) validates the token and puts the user and role in the **SecurityContext**. It is added **before** the authorization step with `addFilterBefore`.
- The URL rules, `@PreAuthorize`, the ownership checks and the JSON 401/403 handlers from Day 12 did not change.
- An **expired** or **invalid** token gives a clear **401**. Public URLs ignore a bad token.
- Tokens are **short-lived**, and logout means the client **deletes the token**. Real revocation needs extra state (a revocation list, refresh tokens).
- Create the filter with `new` in the security configuration, **not** as a `@Component`, to avoid double registration.

---

## 10. Interview Questions

1. What is a JWT? Name its three parts.
2. Is a JWT encrypted? Can a user read the payload? What should never be put in it?
3. How does the signature protect the token? What happens if somebody changes the payload?
4. What is the difference between HS256 and RS256?
5. What are the claims `sub`, `iat`, `exp`, `iss` and `jti`?
6. What does "stateless authentication" mean? What are its advantages compared with server sessions?
7. What does `Bearer` mean in `Authorization: Bearer <token>`?
8. Why do tokens have a short expiry time? What is a refresh token?
9. How can you log out a user when tokens are stateless? How can you revoke a token?
10. Where can a browser store a token? What are the risks of each place?
11. Why is `JwtAuthenticationFilter` added **before** `UsernamePasswordAuthenticationFilter`?
12. Why do we create the filter with `new` instead of making it a `@Component`?
13. Why does our filter not reject an invalid token by itself?
14. What happens if the JWT secret leaks? What do you do?
15. What is the downside of trusting the role inside the token instead of reading it from the database on each request?
16. What changed in `SecurityConfig` today, and what did **not** need to change?

---

## 11. Homework

1. **Name in the token.** Add a `name` claim to the token and show the name in the user bar by reading the **payload**, without calling the API. Why must you never add the password or the phone number as a claim?
2. **Refresh token.** Add a second, longer-lived token (7 days) with a claim `"type": "refresh"`. Return it at login. Add `POST /api/auth/refresh` which accepts a refresh token and returns a new **access** token. Refuse a refresh token that is used as an access token (check the `type` claim in the filter), and refuse an access token at the refresh endpoint.
3. **Logout with a revocation list.** Add `POST /api/auth/logout`. Store the token's `jti` in a `ConcurrentHashMap` (or a `Set`) together with its `exp`, and make the filter refuse tokens whose `jti` is in the list. Remove entries after they expire. What happens to this list when the server restarts, and when you run two servers?
4. **Roles that change at once.** Make the filter load the user from the database on every request (`findByEmailIgnoreCase`) and take the **role from the database**. Check what happens when an admin is demoted, or a user is deleted. What is the price of this approach?
5. **`tokenVersion`.** Add an integer column `token_version` to `users` and a claim with the same name. Increase the column when a user changes the password. Refuse tokens with an older version. What problem does this solve without a revocation list?
6. **Countdown.** Show the **remaining time** of the session in the user bar and update it every 30 seconds. Redirect to the login page when it reaches zero.
7. **Postman collection.** In your BusGo collection add the "login saves the token" script, create two login requests (`Login as Customer`, `Login as Admin`) that save different variables (`customerToken`, `adminToken`), and use the right variable in each folder. Export the collection.
8. **Challenge (RS256).** Research the difference between HS256 and RS256. Write 5 lines: why would a company with 10 microservices prefer RS256?
9. **Challenge (rate limit).** Limit `POST /api/auth/login` to 5 attempts per minute per IP address. After that answer **429 Too Many Requests** with an `ApiError`. (A `ConcurrentHashMap` and a timestamp are enough for one server.)
10. **Challenge (HttpOnly cookie).** Research how to send the JWT in an `HttpOnly` cookie instead of `sessionStorage`. What attack becomes harder, and which protection from Day 12 do you have to switch on again?
