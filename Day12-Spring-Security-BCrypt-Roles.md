# Day 12: Spring Security, BCrypt and Roles (Admin vs Customer)

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, MySQL Workbench, browser | **Builds on:** Day 11 project

---

## 1. Goal of Today

Until now **anybody** could delete a bus, create a trip or read any ticket. Today BusGo gets **users, passwords and roles**.

By the end of the class, every student will:

- Understand **authentication** (who are you?) and **authorization** (what may you do?), and the difference between **401** and **403**
- **Store passwords safely** with **BCrypt** (never in plain text)
- Build **register** and **login** APIs, with users stored in MySQL
- Protect the API with **Spring Security** and two roles: **ADMIN** and **CUSTOMER**
- Apply three levels of protection: **URL rules**, **method security** (`@PreAuthorize`) and **data ownership** (a customer sees only his or her own tickets)
- Return **JSON** for 401 and 403 errors, in the same error format as the rest of the API

### Output students will see

| Request | Result |
|---|---|
| `GET /api/cities` (no login) | **200**: searching is public |
| `GET /api/buses` (no login) | **401** `Authentication is required. Please log in.` |
| `GET /api/buses` (logged in as **customer**) | **403** `You do not have permission to access this resource` |
| `GET /api/buses` (logged in as **admin**) | **200** with the buses |
| `POST /api/auth/register` | **201**, a new customer. The response has **no password** |
| `POST /api/auth/login` with a wrong password | **401** `Invalid email or password` |
| Customer books a seat, then `GET /api/bookings/my` | His or her own tickets |
| Another customer opens the same PNR | **403**. The admin can open it |
| MySQL Workbench | Table `users` with passwords like `$2a$10$...` (BCrypt hashes) |
| `http://localhost:8080/login.html` | Login and register page. The home page shows "Hello, Ravi Kumar (CUSTOMER) \| Logout" |
| `http://localhost:8080/swagger-ui.html` | An **Authorize** button to test protected endpoints |

---

## 2. Concept Explanation

### 2.1 Authentication, authorization, 401 and 403

| Word | Question | Example in BusGo |
|---|---|---|
| **Authentication** | **Who are you?** (prove your identity) | Login with e-mail and password |
| **Authorization** | **What are you allowed to do?** | Only an admin may delete a bus |

| Status | Name | Meaning |
|---|---|---|
| **401** | Unauthorized (really "unauthenticated") | "I do not know who you are." Log in first |
| **403** | Forbidden | "I know who you are, but you may not do this." |

> **Analogy:** An office building. The **security guard at the gate** checks your ID card (authentication). Then your card opens only **some doors** (authorization). A wrong card gets "401: who are you?". A correct card on the manager's door gets "403: not for you."

### 2.2 What Spring Security does

Spring Security is a chain of **filters** placed **in front of** all our controllers:

```
 Request
    |
    v
 +-----------------------------------------------------------+
 |  Spring Security filter chain                              |
 |    1. Is there an Authorization header?  -> check the user |
 |    2. Who is the user now? (SecurityContext)               |
 |    3. Is this URL allowed for this user? (rules)           |
 +-----------------------------------------------------------+
    |  allowed                        |  not allowed
    v                                 v
 DispatcherServlet -> Controller      401 / 403 JSON response
```

The moment we add the starter, Spring Boot **locks every URL** and creates a random password for a user named `user` (it prints `Using generated security password: ...` in the console). That is the safe default. Our job is to replace it with **our** users and **our** rules.

### 2.3 How a login check works inside

```
 "ravi@example.com" + "Secret@123"
        |
        v
 AuthenticationManager
        |
        v
 DaoAuthenticationProvider
        |  1. loadUserByUsername("ravi@example.com")  ---> our UserDetailsService ---> MySQL (users table)
        |  2. passwordEncoder.matches("Secret@123", storedHash)
        v
 success: an Authentication object (name + roles) is stored for this request
 failure: BadCredentialsException  -> 401
```

The three parts **we** provide:

| Part | Our class | Job |
|---|---|---|
| `UserDetailsService` | `CustomUserDetailsService` | Finds a user in MySQL by e-mail |
| `PasswordEncoder` | `BCryptPasswordEncoder` | Hashes passwords and compares them |
| Rules | `SecurityConfig` | Which URL needs which role |

### 2.4 Passwords: never store them in plain text

If a hacker gets our database (it happens to big companies), **plain passwords** let him log in everywhere, because people reuse passwords.

| Technique | Is it OK for passwords? |
|---|---|
| Plain text | **Never** |
| Encryption (can be reversed with a key) | No: if the key leaks, everything leaks |
| Fast hash (MD5, SHA-1, SHA-256) | No: a computer can try billions per second |
| **Slow salted hash: BCrypt** (or Argon2, PBKDF2) | **Yes** |

**BCrypt** features:

- **One-way:** you cannot get the password back from the hash. To check a login, we hash the typed password and compare the hashes (`matches(raw, hash)`).
- **Salted:** a random value is added **each time**, so the same password gives a **different hash** for every user (and each time). Hackers cannot use ready-made tables.
- **Slow on purpose:** a **cost factor** (default 10, meaning 2^10 rounds) makes every guess expensive for an attacker, but still fast enough for one login.

A BCrypt hash is always **60 characters**:

```
$2a$10$ + 22 characters of salt + 31 characters of hash
 |    |
 |    cost factor (10)
 version
```

### 2.5 Users and roles

```
users
+----+------------+--------------------+----------------------------------+----------+
| id | name       | email (unique)     | password (BCrypt hash)           | role     |
+----+------------+--------------------+----------------------------------+----------+
|  1 | BusGo Admin| admin@busgo.com    | $2a$10$......                    | ADMIN    |
|  2 | Ravi Kumar | customer@busgo.com | $2a$10$......                    | CUSTOMER |
+----+------------+--------------------+----------------------------------+----------+
```

- The **e-mail is the username**.
- A **role** groups permissions: `ADMIN` manages buses, routes and trips. `CUSTOMER` searches and books.
- Spring writes roles internally as authorities with a prefix: the role `ADMIN` is the authority `ROLE_ADMIN`. In code we write `hasRole("ADMIN")` (Spring adds the prefix). **Never write `hasRole("ROLE_ADMIN")`.**

### 2.6 HTTP Basic authentication (what we use today)

The client sends this header **with every request**:

```
Authorization: Basic cmF2aUBleGFtcGxlLmNvbTpTZWNyZXRAMTIz
                      \_____ base64("ravi@example.com:Secret@123") _____/
```

| Fact | Consequence |
|---|---|
| Base64 is **encoding, not encryption** (anybody can decode it) | Always use **HTTPS** in real life |
| The server keeps **no session** (stateless) | Every request carries the credentials |
| The password travels with every request | Fine for learning and internal tools. Many public APIs use other schemes |
| Postman, Swagger UI and `fetch` support it directly | Easy to test today |

**Two configuration choices that follow from this:**

1. **We disable CSRF protection.** CSRF is an attack on **cookie-based sessions** (the browser sends a cookie automatically). We have no sessions and no cookies, so CSRF does not apply. If you forget to disable it, every `POST`, `PUT` and `DELETE` answers **403**.
2. **Our 401 response has no `WWW-Authenticate: Basic` header.** That header makes browsers open their own ugly login pop-up, and the browser would then remember the password. We want our own login page.

### 2.7 Three levels of authorization

**Level 1: URL rules** in the security configuration (the first matching rule wins!):

```java
.requestMatchers("/api/buses/**").hasRole("ADMIN")
```

**Level 2: Method security** with `@PreAuthorize` (a second lock on the method itself):

```java
@PreAuthorize("hasRole('ADMIN')")
public List<UserResponse> getAllUsers() { ... }
```

It needs `@EnableMethodSecurity`. The expression can be richer: `hasAnyRole('ADMIN','CUSTOMER')`, or `#email == authentication.name`.

**Level 3: Data ownership** in the service. Roles are not enough: a customer may call `GET /api/bookings/{pnr}`, but **only for his own tickets**. Without this check, any logged-in customer could read other people's tickets. This bug has a name: **IDOR** (Insecure Direct Object Reference), and it is one of the most common security bugs in real applications.

### 2.8 BusGo access rules

| Endpoint | Anonymous | CUSTOMER | ADMIN |
|---|:---:|:---:|:---:|
| Static pages, Swagger UI, `/actuator/health`, `/actuator/info` | Yes | Yes | Yes |
| `POST /api/auth/register`, `POST /api/auth/login` | Yes | Yes | Yes |
| `GET /api/auth/me` | 401 | Yes | Yes |
| `GET` cities, routes, trips, search, seats, trips of a bus, `/api/hello`, `/api/status`, `/api/info` | Yes | Yes | Yes |
| `POST /api/bookings`, `GET /api/bookings/my` | 401 | Yes | Yes |
| `GET /api/bookings/{pnr}` | 401 | **own tickets only** (else 403) | Yes (any) |
| `/api/buses/**` (all methods) | 401 | 403 | Yes |
| `POST /api/routes`, `POST /api/trips` | 401 | 403 | Yes |
| `/api/admin/**` | 401 | 403 | Yes |
| `/actuator/metrics`, `/actuator/loggers`, `/actuator/mappings` | 401 | 403 | Yes |

### 2.9 Where do security errors come from? (important)

There are **two places** where an access error can happen, and they need **two different handlers**:

```
 Request
   |
   v
 [ Security filters ]  --- no/wrong login --->  AuthenticationEntryPoint        -> 401 JSON
   |                   --- wrong role   ---->  AccessDeniedHandler              -> 403 JSON
   v
 [ Controller / Service ]
      |  AccessDeniedException thrown by @PreAuthorize or by OUR ownership check
      |  BadCredentialsException thrown by the login endpoint
      v
 [ GlobalExceptionHandler ]   (@RestControllerAdvice)                           -> 401 / 403 JSON
```

- Errors **inside the filters** never reach our `@RestControllerAdvice` (the controllers have not been called yet). So we write two small classes (`RestAuthenticationEntryPoint`, `RestAccessDeniedHandler`) that write the JSON by hand.
- Errors **thrown from our own code** do reach the `@RestControllerAdvice`. If it has no handler for them, our **catch-all `Exception` handler turns them into a wrong 500**. So we add handlers for `AuthenticationException` and `AccessDeniedException`.
- The `RequestLoggingFilter` must run **before** the security filters, otherwise 401 and 403 would have no request id. We give it `@Order(Ordered.HIGHEST_PRECEDENCE)`.

### 2.10 Safe registration and login design

| Rule | Why |
|---|---|
| The register API **always creates a CUSTOMER**. The client cannot send a role | Otherwise anybody could register as ADMIN (**mass assignment**, Day 6) |
| The response is `UserResponse` (id, name, e-mail, role): **no password, no hash** | DTOs (Day 6) keep secrets inside |
| A duplicate e-mail gives **409** | Unique accounts |
| A strong-password rule (8 to 64 characters, a letter and a digit) | Basic quality |
| Wrong e-mail **and** wrong password give the **same** message: "Invalid email or password" | Attackers must not learn which e-mails exist |
| Never log passwords. Mask them in `toString()` | A record prints all its fields. A logged request object would print the password |
| E-mail is saved in lower case | `Ravi@Example.com` and `ravi@example.com` are the same person |

---

## 3. Step-by-Step

1. Add the security dependency, run the app **with no configuration** and see the default lock (Demo 1).
2. Create `Role`, `AppUser`, `AppUserRepository`.
3. Create the DTOs (`RegisterRequest`, `LoginRequest`, `UserResponse`) and `UserMapper`.
4. Create the `security` package: `CustomUserDetailsService`, the two JSON handlers, `SecurityConfig`.
5. Create `AuthService`, `AuthController` and `AdminController`.
6. Update `GlobalExceptionHandler`, `RequestLoggingFilter`, `OpenApiConfig`.
7. Link bookings to users: `Booking`, `BookingRepository`, `BookingService`, `BookingController`.
8. Seed two users in `DataInitializer`.
9. Update the front end: `js/auth.js`, `login.html`, and the changes in `index.html`, `buses.html`, `trips.html`.
10. Run, and test every role (section 6).

---

## 4. Project Structure (after Day 12)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 11.

```
busgo
├── pom.xml                                               [CHANGED]  + spring-boot-starter-security
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java
    │   │           ├── config
    │   │           │   ├── DataInitializer.java            [CHANGED]  + two sample users
    │   │           │   ├── RequestLoggingFilter.java       [CHANGED]  @Order
    │   │           │   ├── BusgoHealthIndicator.java
    │   │           │   └── OpenApiConfig.java              [CHANGED]  Authorize button
    │   │           ├── security                            [NEW package]
    │   │           │   ├── SecurityConfig.java             [NEW]  rules, BCrypt, Basic auth
    │   │           │   ├── CustomUserDetailsService.java   [NEW]  loads users from MySQL
    │   │           │   ├── RestAuthenticationEntryPoint.java [NEW]  401 as JSON
    │   │           │   └── RestAccessDeniedHandler.java    [NEW]  403 as JSON
    │   │           ├── controller
    │   │           │   ├── AuthController.java             [NEW]  register, login, me
    │   │           │   ├── AdminController.java            [NEW]  @PreAuthorize example
    │   │           │   ├── BookingController.java          [CHANGED]  knows the current user
    │   │           │   └── (other controllers unchanged)
    │   │           ├── dto
    │   │           │   ├── RegisterRequest.java            [NEW]
    │   │           │   ├── LoginRequest.java               [NEW]
    │   │           │   ├── UserResponse.java               [NEW]
    │   │           │   └── (others unchanged)
    │   │           ├── exception
    │   │           │   └── GlobalExceptionHandler.java     [CHANGED]  + 401 and 403
    │   │           ├── mapper
    │   │           │   └── UserMapper.java                 [NEW]
    │   │           ├── service
    │   │           │   ├── AuthService.java                [NEW]
    │   │           │   ├── BookingService.java             [CHANGED]  ownership
    │   │           │   └── (others unchanged)
    │   │           ├── repository
    │   │           │   ├── AppUserRepository.java          [NEW]
    │   │           │   ├── BookingRepository.java          [CHANGED]  + my bookings
    │   │           │   └── (others unchanged)
    │   │           └── model
    │   │               ├── Role.java                       [NEW]
    │   │               ├── AppUser.java                    [NEW]
    │   │               ├── Booking.java                    [CHANGED]  + user
    │   │               └── (others unchanged)
    │   └── resources
    │       ├── application.properties                      [CHANGED]  version
    │       └── static
    │           ├── js
    │           │   └── auth.js                             [NEW]  shared login helpers
    │           ├── login.html                              [NEW]  login and register page
    │           ├── index.html                              [CHANGED]
    │           ├── buses.html                              [CHANGED]
    │           ├── trips.html                              [CHANGED]
    │           └── search.html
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
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

Then **Maven → Update Project** (Alt + F5). **Do not write any configuration yet.** Run the app and see Demo 1 first.

---

### 5.2 `Role.java` and `AppUser.java` (NEW)

**Path:** `src/main/java/com/busgo/model/Role.java`

```java
package com.busgo.model;

public enum Role {
    CUSTOMER,
    ADMIN
}
```

**Path:** `src/main/java/com/busgo/model/AppUser.java`

```java
package com.busgo.model;

import java.time.LocalDateTime;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.PrePersist;
import jakarta.persistence.Table;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

// Named AppUser (not User) to avoid a clash with Spring Security's own User class
@Entity
@Table(name = "users")
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)     // the password is NOT included
public class AppUser {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    // The e-mail is the username
    @Column(nullable = false, unique = true, length = 150)
    @ToString.Include
    private String email;

    // The BCrypt HASH (60 characters), never the real password
    @Column(nullable = false, length = 100)
    private String password;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private Role role;

    @Column(nullable = false, updatable = false)
    @Setter(AccessLevel.NONE)
    private LocalDateTime createdAt;

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }
}
```

**Explanation:**

- `unique = true` on `email`: two accounts cannot share an e-mail (the database enforces it, as with the booked seats on Day 10).
- The `password` column holds only the **hash**.
- `@ToString(onlyExplicitlyIncluded = true)` leaves out the password hash. A hash in a log file is still a leak.
- The class is called `AppUser` because Spring Security has its own class named `User`.

---

### 5.3 `AppUserRepository.java` (NEW)

**Path:** `src/main/java/com/busgo/repository/AppUserRepository.java`

```java
package com.busgo.repository;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;

import com.busgo.model.AppUser;

public interface AppUserRepository extends JpaRepository<AppUser, Long> {

    Optional<AppUser> findByEmailIgnoreCase(String email);

    boolean existsByEmailIgnoreCase(String email);
}
```

---

### 5.4 DTOs and mapper (NEW)

**Path:** `src/main/java/com/busgo/dto/RegisterRequest.java`

```java
package com.busgo.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

// There is NO role field: the client can never choose a role
@Schema(description = "Data needed to create a customer account")
public record RegisterRequest(

        @Schema(description = "Full name", example = "Sita Devi")
        @NotBlank(message = "Name is required")
        @Size(max = 100, message = "Name can have at most 100 characters")
        String name,

        @Schema(description = "E-mail address. It is also the login name", example = "sita@example.com")
        @NotBlank(message = "Email is required")
        @Email(message = "Email is not valid")
        @Size(max = 150, message = "Email can have at most 150 characters")
        String email,

        @Schema(description = "8 to 64 characters, with at least one letter and one digit", example = "Sita@1234")
        @NotBlank(message = "Password is required")
        @Pattern(regexp = "^(?=.*[A-Za-z])(?=.*\\d).{8,64}$",
                 message = "Password must be 8 to 64 characters and contain a letter and a digit")
        String password) {

    // A record prints ALL its fields. Hide the password if this object is ever logged.
    @Override
    public String toString() {
        return "RegisterRequest[name=" + name + ", email=" + email + ", password=***]";
    }
}
```

**Path:** `src/main/java/com/busgo/dto/LoginRequest.java`

```java
package com.busgo.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;

@Schema(description = "E-mail and password of an existing account")
public record LoginRequest(

        @Schema(description = "E-mail address", example = "customer@busgo.com")
        @NotBlank(message = "Email is required")
        String email,

        @Schema(description = "Password", example = "Customer@123")
        @NotBlank(message = "Password is required")
        String password) {

    @Override
    public String toString() {
        return "LoginRequest[email=" + email + ", password=***]";
    }
}
```

**Path:** `src/main/java/com/busgo/dto/UserResponse.java`

```java
package com.busgo.dto;

import com.busgo.model.Role;

import io.swagger.v3.oas.annotations.media.Schema;

@Schema(description = "A user account (the password is never returned)")
public record UserResponse(
        Long id,
        String name,
        String email,
        Role role) {
}
```

**Path:** `src/main/java/com/busgo/mapper/UserMapper.java`

```java
package com.busgo.mapper;

import org.springframework.stereotype.Component;

import com.busgo.dto.UserResponse;
import com.busgo.model.AppUser;

@Component
public class UserMapper {

    // Only id, name, email and role leave the application. NEVER the password hash.
    public UserResponse toResponse(AppUser user) {
        return new UserResponse(user.getId(), user.getName(), user.getEmail(), user.getRole());
    }
}
```

**Explanation:** the password rule uses a **regular expression with look-ahead**: `(?=.*[A-Za-z])` means "somewhere there is a letter", `(?=.*\d)` means "somewhere there is a digit", `.{8,64}` means "8 to 64 characters". `RegisterRequest` has **no `role`** field, and `toString()` hides the password.

---

### 5.5 `CustomUserDetailsService.java` (NEW)

**Path:** `src/main/java/com/busgo/security/CustomUserDetailsService.java`

```java
package com.busgo.security;

import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import com.busgo.model.AppUser;
import com.busgo.repository.AppUserRepository;

import lombok.RequiredArgsConstructor;

// Spring Security calls this class to find a user by the typed e-mail
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {

    private final AppUserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        AppUser user = userRepository.findByEmailIgnoreCase(email.trim())
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        // Spring Security's own User object: username, hashed password and roles
        return User.withUsername(user.getEmail())
                .password(user.getPassword())            // the BCrypt hash from the database
                .roles(user.getRole().name())            // "ADMIN" becomes the authority "ROLE_ADMIN"
                .build();
    }
}
```

**Explanation:**

- `UserDetailsService` has one method: "give me the user with this name". We read it from MySQL.
- We return the **hash** from the database. Spring Security compares it with the typed password using our `PasswordEncoder`. **We never compare passwords ourselves.**
- `.roles("ADMIN")` stores the authority `ROLE_ADMIN`.
- Because we define this bean, Spring Boot **no longer creates the random default user**.

---

### 5.6 JSON handlers for 401 and 403 (NEW)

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

// Called by Spring Security when somebody who is NOT logged in asks for a protected URL  ->  401
@Component
@RequiredArgsConstructor
public class RestAuthenticationEntryPoint implements AuthenticationEntryPoint {

    private final ObjectMapper objectMapper;

    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                         AuthenticationException authException) throws IOException {

        ApiError body = ApiError.of(HttpStatus.UNAUTHORIZED,
                "Authentication is required. Please log in.", request.getRequestURI());

        response.setStatus(HttpStatus.UNAUTHORIZED.value());
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        // Deliberately NO "WWW-Authenticate: Basic" header: it would make browsers open their own pop-up
        objectMapper.writeValue(response.getOutputStream(), body);
    }
}
```

**Path:** `src/main/java/com/busgo/security/RestAccessDeniedHandler.java`

```java
package com.busgo.security;

import java.io.IOException;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import com.busgo.dto.ApiError;
import com.fasterxml.jackson.databind.ObjectMapper;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;

// Called by Spring Security when a LOGGED-IN user asks for something his role does not allow  ->  403
@Component
@RequiredArgsConstructor
public class RestAccessDeniedHandler implements AccessDeniedHandler {

    private final ObjectMapper objectMapper;

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response,
                       AccessDeniedException accessDeniedException) throws IOException {

        ApiError body = ApiError.of(HttpStatus.FORBIDDEN,
                "You do not have permission to access this resource", request.getRequestURI());

        response.setStatus(HttpStatus.FORBIDDEN.value());
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");
        objectMapper.writeValue(response.getOutputStream(), body);
    }
}
```

**Explanation:**

- These two classes write our standard `ApiError` JSON **by hand**, because the security filters run **before** the controllers, so `@RestControllerAdvice` cannot help here.
- `ObjectMapper` is Spring Boot's own JSON converter. It is already set up for `LocalDateTime`.
- Entry point = "not logged in" (**401**). Access denied handler = "logged in, but not allowed" (**403**).

---

### 5.7 `SecurityConfig.java` (NEW): the rules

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

import lombok.RequiredArgsConstructor;

@Configuration
@EnableMethodSecurity          // switches on @PreAuthorize
@RequiredArgsConstructor
public class SecurityConfig {

    private final RestAuthenticationEntryPoint authenticationEntryPoint;
    private final RestAccessDeniedHandler accessDeniedHandler;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        http
            // No sessions, no cookies: every request carries its own credentials (HTTP Basic)
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .httpBasic(basic -> basic.authenticationEntryPoint(authenticationEntryPoint))
            .exceptionHandling(ex -> ex
                    .authenticationEntryPoint(authenticationEntryPoint)     // not logged in  -> 401 JSON
                    .accessDeniedHandler(accessDeniedHandler))              // wrong role     -> 403 JSON

            // THE RULES: the FIRST matching rule wins, so specific rules come before general ones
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

    // BCrypt: used to HASH passwords (register) and to CHECK them (login)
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

**Explanation (go through it line by line):**

- `@Configuration` + `@Bean` methods (Day 11): we create the objects Spring Security needs.
- **`SecurityFilterChain`** is the modern way to configure security. (The old `WebSecurityConfigurerAdapter` was removed. Old blog posts that use it no longer work.)
- `csrf.disable()` and `STATELESS`: explained in section 2.6.
- `httpBasic(...)`: read the `Authorization: Basic ...` header.
- `exceptionHandling(...)`: plug in our two JSON handlers.
- **The rules.** Read them as a list from top to bottom. The first match decides:
  - `permitAll()`: nobody needs to log in
  - `hasRole("ADMIN")`: only admins
  - `authenticated()`: any logged-in user
  - `GET /api/buses/*/trips` is **public** and comes **before** `/api/buses/**` (admin). If the order were reversed, the public trips of a bus would be hidden from customers. **Order matters.**
- `/api/auth/**` other than register and login (that means `/api/auth/me`) falls through to `anyRequest().authenticated()`.
- `@EnableMethodSecurity` activates `@PreAuthorize`.
- The `PasswordEncoder` and `AuthenticationManager` beans are used by the services.

---

### 5.8 `AuthService.java` (NEW)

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
import com.busgo.dto.RegisterRequest;
import com.busgo.dto.UserResponse;
import com.busgo.exception.ConflictException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.UserMapper;
import com.busgo.model.AppUser;
import com.busgo.model.Role;
import com.busgo.repository.AppUserRepository;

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

    // ---------- REGISTER: always creates a CUSTOMER ----------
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
        log.info("New customer registered with id {}", saved.getId());  // the id, not the e-mail or password
        return userMapper.toResponse(saved);
    }

    // ---------- LOGIN: check the e-mail and password ----------
    public UserResponse login(LoginRequest request) {
        // Throws BadCredentialsException when the e-mail or the password is wrong
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.email().trim(), request.password()));

        return getUserByEmail(request.email());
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

- **`register`:** lower-cases the e-mail, refuses a duplicate (**409**), **hashes** the password with `passwordEncoder.encode(...)`, and sets the role to `CUSTOMER` in **our** code.
- **`login`:** hands the typed e-mail and password to the `AuthenticationManager`. Inside, it calls our `CustomUserDetailsService`, then `matches(raw, hash)`. If it fails, a `BadCredentialsException` is thrown. Our handler turns it into **401**. If it succeeds, we return the user's profile (no token yet; with Basic authentication the client simply repeats the credentials).
- We log the **id**, never the e-mail or the password (Day 11 rule).

---

### 5.9 `AuthController.java` and `AdminController.java` (NEW)

**Path:** `src/main/java/com/busgo/controller/AuthController.java`

```java
package com.busgo.controller;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.busgo.dto.LoginRequest;
import com.busgo.dto.RegisterRequest;
import com.busgo.dto.UserResponse;
import com.busgo.service.AuthService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
@Tag(name = "Authentication", description = "Register, login and who am I")
public class AuthController {

    private final AuthService authService;

    @Operation(summary = "Create a customer account",
               description = "Always creates a CUSTOMER. The password is stored as a BCrypt hash.")
    @PostMapping("/register")
    public ResponseEntity<UserResponse> register(@Valid @RequestBody RegisterRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(authService.register(request));
    }

    @Operation(summary = "Check an e-mail and password",
               description = "Returns the user's profile. Use the same e-mail and password "
                       + "(HTTP Basic) on the other requests.")
    @PostMapping("/login")
    public UserResponse login(@Valid @RequestBody LoginRequest request) {
        return authService.login(request);
    }

    @Operation(summary = "The logged-in user", description = "Needs a login (HTTP Basic).")
    @GetMapping("/me")
    public UserResponse me(Authentication authentication) {
        // 'authentication' is filled by Spring Security. getName() is the e-mail.
        return authService.getUserByEmail(authentication.getName());
    }
}
```

**Path:** `src/main/java/com/busgo/controller/AdminController.java`

```java
package com.busgo.controller;

import java.util.List;

import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.busgo.dto.UserResponse;
import com.busgo.service.AuthService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/admin")
@RequiredArgsConstructor
@Tag(name = "Admin", description = "Administrator-only operations")
public class AdminController {

    private final AuthService authService;

    // Second lock: even if somebody changes the URL rules by mistake, this method is still protected
    @PreAuthorize("hasRole('ADMIN')")
    @Operation(summary = "List all users", description = "Administrators only. Passwords are never returned.")
    @GetMapping("/users")
    public List<UserResponse> getAllUsers() {
        return authService.getAllUsers();
    }
}
```

**Explanation:**

- `Authentication authentication` as a controller parameter: Spring Security fills it with the **current user**. `getName()` is the e-mail, and `getAuthorities()` has the roles.
- `register` returns **201** with `UserResponse` (no password).
- `@PreAuthorize("hasRole('ADMIN')")` is the method-level lock (level 2 in section 2.7). The URL rule `/api/admin/**` is the first lock. Together they give **defence in depth**.

---

### 5.10 `GlobalExceptionHandler.java` (CHANGED)

**Path:** `src/main/java/com/busgo/exception/GlobalExceptionHandler.java`

Add these imports:

```java
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
```

Add these two handlers (for example after the `ConflictException` handler):

```java
    // ---------- Security (thrown from our controllers and services) ----------

    // Wrong e-mail or password at POST /api/auth/login
    // (the message is the same for "unknown e-mail" and "wrong password": we reveal nothing)
    @ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<ApiError> handleAuthentication(AuthenticationException ex, HttpServletRequest request) {
        return build(HttpStatus.UNAUTHORIZED, "Invalid email or password", request);
    }

    // @PreAuthorize failed, or our own ownership check refused (for example somebody else's ticket)
    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiError> handleAccessDenied(AccessDeniedException ex, HttpServletRequest request) {
        return build(HttpStatus.FORBIDDEN, "You do not have permission to access this resource", request);
    }
```

**Explanation:** without these two methods, the **catch-all `Exception` handler would answer 500** for a wrong password and for a refused `@PreAuthorize`. The handler matches the **most specific** exception type, so these two win over the catch-all.

---

### 5.11 `RequestLoggingFilter.java` (CHANGED, one annotation)

**Path:** `src/main/java/com/busgo/config/RequestLoggingFilter.java`

Add the imports and the annotation:

```java
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
```

```java
@Component
@Slf4j
@Order(Ordered.HIGHEST_PRECEDENCE)      // run BEFORE the Spring Security filters
public class RequestLoggingFilter extends OncePerRequestFilter {
```

**Explanation:** a filter with the highest precedence runs **first**, so it wraps the security filters. Now **401 and 403 responses also get a request id** and a log line (`GET /api/buses -> 401 (2 ms)`).

---

### 5.12 `OpenApiConfig.java` (CHANGED): the Authorize button

**Path:** `src/main/java/com/busgo/config/OpenApiConfig.java`

```java
package com.busgo.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import io.swagger.v3.oas.models.Components;
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.security.SecurityRequirement;
import io.swagger.v3.oas.models.security.SecurityScheme;

@Configuration
public class OpenApiConfig {

    private static final String BASIC_AUTH = "basicAuth";

    @Bean
    public OpenAPI busgoOpenApi(@Value("${busgo.app.version}") String version,
                                @Value("${busgo.support.email}") String supportEmail) {
        return new OpenAPI()
                .info(new Info()
                        .title("BusGo API")
                        .description("REST API of BusGo, a bus ticket booking system: "
                                + "search buses, view seats and book tickets. "
                                + "Use the Authorize button to log in with your e-mail and password.")
                        .version(version)
                        .contact(new Contact().name("BusGo Team").email(supportEmail)))
                // Describes HTTP Basic authentication: Swagger UI shows an "Authorize" button
                .components(new Components().addSecuritySchemes(BASIC_AUTH,
                        new SecurityScheme().type(SecurityScheme.Type.HTTP).scheme("basic")))
                .addSecurityItem(new SecurityRequirement().addList(BASIC_AUTH));
    }
}
```

---

### 5.13 Bookings now belong to users

**`Booking.java` (CHANGED)**: add this field (and the import `AppUser` is in the same package, so no import is needed):

```java
    // The customer who made the booking (null for old bookings made before login existed)
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id")
    private AppUser user;
```

(Lombok's `@Getter @Setter` create `getUser()` and `setUser(...)`. The column `user_id` is **nullable**, so the existing bookings keep working.)

**`BookingRepository.java` (CHANGED)**

```java
package com.busgo.repository;

import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;

import com.busgo.model.Booking;

public interface BookingRepository extends JpaRepository<Booking, Long> {

    boolean existsByPnr(String pnr);

    // Loads the whole ticket (user, trip, bus, route, cities, seats) in one query
    @EntityGraph(attributePaths = {
            "user", "trip", "trip.bus", "trip.route", "trip.route.source", "trip.route.destination",
            "bookedSeats", "bookedSeats.seat"})
    Optional<Booking> findByPnr(String pnr);

    // "My bookings": newest first
    @EntityGraph(attributePaths = {
            "user", "trip", "trip.bus", "trip.route", "trip.route.source", "trip.route.destination",
            "bookedSeats", "bookedSeats.seat"})
    List<Booking> findByUserEmailIgnoreCaseOrderByCreatedAtDesc(String email);
}
```

**`BookingService.java` (CHANGED)**: make these changes (everything else stays as on Day 11).

*Imports to add:*

```java
import org.springframework.security.access.AccessDeniedException;

import com.busgo.model.AppUser;
import com.busgo.repository.AppUserRepository;
```

*New field and constructor parameter* (add `AppUserRepository` next to the other repositories):

```java
    private final AppUserRepository appUserRepository;

    public BookingService(BookingRepository bookingRepository, TripRepository tripRepository,
                          SeatRepository seatRepository, BookedSeatRepository bookedSeatRepository,
                          AppUserRepository appUserRepository,
                          BookingMapper bookingMapper, MeterRegistry meterRegistry,
                          @Value("${busgo.booking.max-seats-per-booking}") int maxSeatsPerBooking) {
        this.bookingRepository = bookingRepository;
        this.tripRepository = tripRepository;
        this.seatRepository = seatRepository;
        this.bookedSeatRepository = bookedSeatRepository;
        this.appUserRepository = appUserRepository;
        // ... the rest of the constructor stays exactly as before ...
```

*`createBooking` now needs the e-mail of the logged-in user:*

```java
    @Transactional
    public BookingResponse createBooking(BookingRequest request, String userEmail) {

        // 0. Who is booking?
        AppUser user = appUserRepository.findByEmailIgnoreCase(userEmail)
                .orElseThrow(() -> new ResourceNotFoundException("User not found"));

        // 1. The trip must exist
        // ... steps 1 to 6 stay exactly as before ...

        // 7. Build the booking and its passengers
        Booking booking = new Booking();
        booking.setPnr(generateUniquePnr());
        booking.setUser(user);                       // <-- NEW: the ticket belongs to this customer
        booking.setTrip(trip);
        // ... the rest stays exactly as before ...
```

*Reading a ticket now checks the owner, and there is a new "my bookings" method:*

```java
    // ------------------------------------------------------------------
    // READ A BOOKING BY PNR (the owner or an admin only)
    // ------------------------------------------------------------------
    public BookingResponse getBookingByPnr(String pnr, String userEmail, boolean admin) {
        Booking booking = bookingRepository.findByPnr(normalize(pnr))
                .orElseThrow(() -> new ResourceNotFoundException("Booking not found with PNR " + pnr));

        if (!admin && !isOwner(booking, userEmail)) {
            log.warn("Access to booking {} refused: it belongs to another customer", booking.getPnr());
            throw new AccessDeniedException("This booking belongs to another customer");
        }
        return bookingMapper.toResponse(booking);
    }

    // ------------------------------------------------------------------
    // MY BOOKINGS
    // ------------------------------------------------------------------
    public List<BookingResponse> getMyBookings(String userEmail) {
        return bookingRepository.findByUserEmailIgnoreCaseOrderByCreatedAtDesc(userEmail)
                .stream()
                .map(bookingMapper::toResponse)
                .toList();
    }

    private boolean isOwner(Booking booking, String userEmail) {
        return booking.getUser() != null
                && booking.getUser().getEmail().equalsIgnoreCase(userEmail);
    }
```

**Explanation:**

- `createBooking` receives the **e-mail of the logged-in user** from the controller (never from the request body, because the client could lie!). The booking is linked to that user.
- `getBookingByPnr` is the **ownership check** (level 3). A customer who asks for somebody else's PNR gets `AccessDeniedException`, which our handler turns into **403**. An admin may read any ticket.
- Old bookings (made before login existed) have `user = null`. Only an admin can read them.
- `getMyBookings` uses a derived query that walks through the relationship: `findByUser` + `Email`.
- `AccessDeniedException` is an unchecked exception, so the transaction behaviour is the same as for our other exceptions.

**`BookingController.java` (CHANGED)**

```java
package com.busgo.controller;

import java.net.URI;
import java.util.List;

import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import com.busgo.dto.ApiError;
import com.busgo.dto.BookingRequest;
import com.busgo.dto.BookingResponse;
import com.busgo.service.BookingService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/bookings")
@RequiredArgsConstructor
@Tag(name = "Bookings", description = "Book seats on a trip and read tickets (login required)")
@ApiResponse(responseCode = "400", description = "Invalid request (validation or business rule)",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "401", description = "Not logged in",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "403", description = "The ticket belongs to another customer",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "404", description = "Trip or booking not found",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "409", description = "A seat is already booked",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
public class BookingController {

    private final BookingService bookingService;

    @Operation(summary = "Book seats",
               description = "Books one or more seats on a trip for the logged-in user, all-or-nothing. "
                       + "Returns the ticket with the PNR.")
    @ApiResponse(responseCode = "201", description = "Booking confirmed")
    @PostMapping
    public ResponseEntity<BookingResponse> createBooking(@Valid @RequestBody BookingRequest request,
                                                         Authentication authentication) {
        // The user comes from the LOGIN, not from the request body
        BookingResponse ticket = bookingService.createBooking(request, authentication.getName());

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{pnr}")
                .buildAndExpand(ticket.pnr())
                .toUri();

        return ResponseEntity.created(location).body(ticket);   // 201 Created
    }

    @Operation(summary = "My bookings", description = "The tickets of the logged-in user, newest first.")
    @GetMapping("/my")
    public List<BookingResponse> getMyBookings(Authentication authentication) {
        return bookingService.getMyBookings(authentication.getName());
    }

    @Operation(summary = "Get a ticket by PNR",
               description = "Allowed for the customer who booked it, and for administrators.")
    @GetMapping("/{pnr}")
    public BookingResponse getBooking(
            @Parameter(description = "Booking code returned when the ticket was booked", example = "BGK7M2QX9P")
            @PathVariable("pnr") String pnr,
            Authentication authentication) {

        boolean admin = authentication.getAuthorities().stream()
                .anyMatch(authority -> authority.getAuthority().equals("ROLE_ADMIN"));
        return bookingService.getBookingByPnr(pnr, authentication.getName(), admin);
    }
}
```

**Explanation:**

- `/my` is a **fixed word**, so Spring prefers it over `/{pnr}` (Day 8 idea).
- The admin check reads the authorities of the current user (`ROLE_ADMIN`).
- The user is always taken from `authentication`, never from the JSON.

---

### 5.14 `DataInitializer.java` (CHANGED): two sample users

**Path:** `src/main/java/com/busgo/config/DataInitializer.java`

*Imports to add:*

```java
import org.springframework.security.crypto.password.PasswordEncoder;

import com.busgo.model.AppUser;
import com.busgo.model.Role;
import com.busgo.repository.AppUserRepository;
```

*New fields* (with `@RequiredArgsConstructor` they are added to the constructor automatically):

```java
    private final AppUserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
```

*Call it from `run()`* (add `seedUsers();` as the first line):

```java
    @Override
    public void run(String... args) {
        seedUsers();
        seedCities();
        seedBuses();
        seedSeats();
        seedRoutes();
        seedTrips();
    }
```

*The new methods:*

```java
    // ---------- Users (development only) ----------
    private void seedUsers() {
        if (userRepository.count() > 0) {
            return;
        }
        userRepository.save(newUser("BusGo Admin", "admin@busgo.com", "Admin@123", Role.ADMIN));
        userRepository.save(newUser("Ravi Kumar", "customer@busgo.com", "Customer@123", Role.CUSTOMER));
        log.info("Sample users created: admin@busgo.com and customer@busgo.com");
    }

    private AppUser newUser(String name, String email, String rawPassword, Role role) {
        AppUser user = new AppUser();
        user.setName(name);
        user.setEmail(email);
        user.setPassword(passwordEncoder.encode(rawPassword));   // even sample passwords are hashed
        user.setRole(role);
        return user;
    }
```

**The sample logins (development profile only):**

| Role | E-mail | Password |
|---|---|---|
| ADMIN | `admin@busgo.com` | `Admin@123` |
| CUSTOMER | `customer@busgo.com` | `Customer@123` |

**Explanation:** the initializer runs only in the **dev** profile, so these well-known passwords never exist in production. They are hashed like every other password.

---

### 5.15 Front end: `auth.js`, `login.html` and the page changes

**`js/auth.js` (NEW)**

**Path:** `src/main/resources/static/js/auth.js`

```javascript
// Shared login helpers for all BusGo pages
const AUTH_KEY = "busgoAuth";   // base64("email:password"): for the HTTP Basic header
const USER_KEY = "busgoUser";   // { id, name, email, role }

// Remember the login for this browser tab only (sessionStorage is cleared when the tab closes)
function saveLogin(email, password, user) {
    sessionStorage.setItem(AUTH_KEY, btoa(email + ":" + password));
    sessionStorage.setItem(USER_KEY, JSON.stringify(user));
}

function currentUser() {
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
    sessionStorage.removeItem(AUTH_KEY);
    sessionStorage.removeItem(USER_KEY);
    window.location.href = "/";
}

// Works like fetch(), but adds "Authorization: Basic ..." when somebody is logged in
function authFetch(url, options = {}) {
    const headers = Object.assign({}, options.headers);
    const auth = sessionStorage.getItem(AUTH_KEY);
    if (auth) {
        headers["Authorization"] = "Basic " + auth;
    }
    return fetch(url, Object.assign({}, options, { headers: headers }));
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

// Shows "Hello, Ravi Kumar (CUSTOMER) | Logout" or a Login link
function renderUserBar(elementId) {
    const box = document.getElementById(elementId);
    if (!box) return;
    const user = currentUser();
    if (user) {
        box.innerHTML = "Hello, " + user.name.replace(/</g, "&lt;") + " (" + user.role + ") &nbsp;|&nbsp; " +
                        "<a href='#' onclick='logout(); return false;'>Logout</a>";
    } else {
        box.innerHTML = "<a href='/login.html'>Login / Register</a>";
    }
}
```

**`login.html` (NEW)**

**Path:** `src/main/resources/static/login.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Login</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
        body { background: #f4f6f9; }
        header { background: #d84e55; color: white; padding: 18px 40px; }
        main { max-width: 420px; margin: 40px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 25px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        .tabs { display: flex; margin-bottom: 20px; border-bottom: 2px solid #eee; }
        .tab { flex: 1; text-align: center; padding: 10px; cursor: pointer; color: #777; }
        .tab.active { color: #d84e55; border-bottom: 3px solid #d84e55; font-weight: bold; }
        label { display: block; font-size: 13px; color: #666; margin: 12px 0 4px; }
        input { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 15px; }
        button { width: 100%; margin-top: 20px; background: #d84e55; color: white; border: none;
                 padding: 11px; border-radius: 6px; cursor: pointer; font-size: 16px; }
        button:hover { background: #b83c43; }
        #msg { margin-bottom: 15px; padding: 10px 14px; border-radius: 6px; display: none; font-size: 14px; }
        #msg.ok { display: block; background: #e6f6ea; color: #1b6b32; }
        #msg.err { display: block; background: #fdecee; color: #b0262e; }
        .hint { margin-top: 18px; font-size: 12px; color: #888; line-height: 1.6; }
        a { color: #d84e55; }
    </style>
</head>
<body>
    <header><h2>&#128652; BusGo | Welcome</h2></header>

    <main>
        <div class="card">
            <div class="tabs">
                <div class="tab active" id="tabLogin" onclick="showTab('login')">Login</div>
                <div class="tab" id="tabRegister" onclick="showTab('register')">Register</div>
            </div>

            <div id="msg"></div>

            <!-- LOGIN -->
            <form id="loginForm">
                <label>E-mail</label>
                <input type="email" id="loginEmail" required>
                <label>Password</label>
                <input type="password" id="loginPassword" required>
                <button type="submit">Login</button>
            </form>

            <!-- REGISTER -->
            <form id="registerForm" style="display:none;">
                <label>Full name</label>
                <input type="text" id="regName" required>
                <label>E-mail</label>
                <input type="email" id="regEmail" required>
                <label>Password (8+ characters, a letter and a digit)</label>
                <input type="password" id="regPassword" required>
                <button type="submit">Create account</button>
            </form>

            <div class="hint">
                Development logins:<br>
                Admin: admin@busgo.com / Admin@123<br>
                Customer: customer@busgo.com / Customer@123<br>
                <a href="/">&larr; Back to home</a>
            </div>
        </div>
    </main>

    <script src="/js/auth.js"></script>
    <script>
        function showMessage(text, ok) {
            const msg = document.getElementById("msg");
            msg.textContent = text;
            msg.className = ok ? "ok" : "err";
        }

        function showTab(name) {
            const login = name === "login";
            document.getElementById("loginForm").style.display = login ? "block" : "none";
            document.getElementById("registerForm").style.display = login ? "none" : "block";
            document.getElementById("tabLogin").className = login ? "tab active" : "tab";
            document.getElementById("tabRegister").className = login ? "tab" : "tab active";
            document.getElementById("msg").className = "";
        }

        // Same error reading as the other pages: message + field messages
        function showError(response, fallback) {
            response.json()
                .then(e => {
                    let text = e.message || fallback;
                    if (e.fieldErrors && e.fieldErrors.length) {
                        text += ": " + e.fieldErrors.map(f => f.message).join("; ");
                    }
                    showMessage(text, false);
                })
                .catch(() => showMessage(fallback + " (status " + response.status + ")", false));
        }

        // ---------- POST /api/auth/login ----------
        document.getElementById("loginForm").addEventListener("submit", function (e) {
            e.preventDefault();
            const email = document.getElementById("loginEmail").value.trim();
            const password = document.getElementById("loginPassword").value;

            fetch("/api/auth/login", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({ email: email, password: password })
            }).then(r => {
                if (r.ok) {
                    r.json().then(user => {
                        saveLogin(email, password, user);
                        const next = new URLSearchParams(window.location.search).get("next");
                        window.location.href = next || "/";
                    });
                } else {
                    showError(r, "Login failed");
                }
            });
        });

        // ---------- POST /api/auth/register ----------
        document.getElementById("registerForm").addEventListener("submit", function (e) {
            e.preventDefault();
            const account = {
                name: document.getElementById("regName").value.trim(),
                email: document.getElementById("regEmail").value.trim(),
                password: document.getElementById("regPassword").value
            };

            fetch("/api/auth/register", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(account)
            }).then(r => {
                if (r.status === 201) {
                    showTab("login");
                    document.getElementById("loginEmail").value = account.email;
                    showMessage("Account created. Please log in.", true);
                } else {
                    showError(r, "Could not create the account");
                }
            });
        });
    </script>
</body>
</html>
```

**`index.html` (CHANGED)**: four small edits.

1. Load the helper (add before the existing `<script>`):

```html
<script src="/js/auth.js"></script>
```

2. Inside `<header>`, next to the environment badge, add a place for the user bar (inside the right-hand `<div>`; for example):

```html
<div style="text-align:right;">
    <div id="userBar" style="font-size:14px; margin-bottom:6px;"></div>
    <div id="envBadge">Loading...</div>
</div>
```

(and add `header a { color: white; }` to the `<style>` so that the Login and Logout links are visible).

3. Mark the **Bus Manager** card and the **API Tester** card as admin-only by adding a class (the cards are hidden for everybody else):

```html
<div class="card admin-only">
    <h2>Bus Manager</h2>
    ...
```

4. At the bottom of the `<script>`, add:

```javascript
// Day 12: show the user bar and hide the admin tools from other users
renderUserBar("userBar");
document.querySelectorAll(".admin-only").forEach(el => {
    el.style.display = isAdmin() ? "" : "none";
});
```

And change the `callApi` function to use `authFetch` instead of `fetch`, so that the API Tester sends the login:

```javascript
function callApi(url, type) {
    authFetch(url)
        .then(response => type === 'text' ? response.text() : response.json())
        .then(data => output.textContent = type === 'text' ? data : JSON.stringify(data, null, 2))
        .catch(err => output.textContent = "Error: " + err);
}
```

**`buses.html` (CHANGED)**: this page is for **administrators**.

1. Add before the existing `<script>`: `<script src="/js/auth.js"></script>`
2. In the script, replace **every** `fetch(` that calls the API with `authFetch(` (four places: `loadBuses`, the add-bus form, `editPrice`, `deleteBus`).
3. Replace the last line `loadBuses();` with:

```javascript
// Only administrators may use this page
if (requireRole("ADMIN")) {
    loadBuses();
}
```

**`trips.html` (CHANGED)**: everybody can **look** at trips, but only an admin can **add** them.

1. Add before the existing `<script>`: `<script src="/js/auth.js"></script>`
2. Give two elements an id: the filter row `<div class="row">` that holds the "Show trips of" select gets `id="busFilterRow"`, and the "Add a trip" card gets `id="addTripCard"`.
3. In the "Add trip" form handler, use `authFetch("/api/trips", {...})` instead of `fetch`.
4. Replace the three start-up calls at the bottom (`loadBusDropdowns(); loadRouteDropdown(); loadTrips();`) with:

```javascript
if (isAdmin()) {
    loadBusDropdowns();      // these two APIs need the admin login
    loadRouteDropdown();
} else {
    document.getElementById("busFilterRow").style.display = "none";
    document.getElementById("addTripCard").style.display = "none";
}
loadTrips();                 // trips are public
```

5. In `loadBusDropdowns()` and `loadRouteDropdown()`, use `authFetch` instead of `fetch`.

**Explanation:**

- The browser keeps the login in `sessionStorage` (cleared when the tab is closed). `authFetch` adds the `Authorization: Basic ...` header to every call.
- **Hiding a button is not security.** Anybody can type the URL. The real protection is the server (401/403). The page rules are only for a nice experience.
- Storing the password in the browser is acceptable only for this learning stage. A real application would not keep the password. (Think about why.)
- `search.html` and the public parts of `index.html` need no login.

---

## 6. How to Run and Test

### 6.1 Start and check the console

Run the app (dev profile). You should see the normal startup, **no** "generated security password" line (we defined our own `UserDetailsService`), and:

```
Sample users created: admin@busgo.com and customer@busgo.com
```

### 6.2 Look at the users in Workbench

```sql
USE busgo_db;
SELECT id, name, email, role, password FROM users;
```

The password column shows values like `$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy`: **60 characters, starting with `$2a$10$`**. The two users have different hashes. Nobody can read the original passwords from this table.

### 6.3 Anonymous requests (no login)

| Request | Response |
|---|---|
| `GET /api/cities` | **200** |
| `GET /api/trips/search?from=Hyderabad&to=Bangalore&date=...` | **200** |
| `GET /api/trips/1/seats` | **200** |
| `GET /api/hello`, `GET /actuator/health` | **200** |
| `GET /api/buses` | **401** (see below) |
| `POST /api/bookings` | **401** |
| `GET /actuator/metrics` | **401** |

The 401 body:

```json
{
    "timestamp": "2026-12-05T10:20:11.123456",
    "status": 401,
    "error": "Unauthorized",
    "message": "Authentication is required. Please log in.",
    "path": "/api/buses",
    "requestId": "5d2f7c10"
}
```

(The `requestId` is there because of the `@Order` change in the logging filter.)

### 6.4 Register and login

**`POST /api/auth/register`**

```json
{
    "name": "Sita Devi",
    "email": "sita@example.com",
    "password": "Sita@1234"
}
```

→ **201 Created**

```json
{
    "id": 3,
    "name": "Sita Devi",
    "email": "sita@example.com",
    "role": "CUSTOMER"
}
```

**No password in the response.** Check the `users` table: Sita's hash is different from the others.

| Request | Response |
|---|---|
| Register the same e-mail again | **409** `An account with this email already exists` |
| Register with `"password": "abc"` | **400** field error `Password must be 8 to 64 characters and contain a letter and a digit` |
| Register with `"email": "nope"` | **400** field error `Email is not valid` |
| Register with `"role": "ADMIN"` added to the JSON | **201**, but the role in the response is **`CUSTOMER`**: the extra field was ignored |
| Register two users with the **same password** | Two **different** hashes in the table (salt) |

**`POST /api/auth/login`** with `{"email": "customer@busgo.com", "password": "Customer@123"}` → **200**

```json
{ "id": 2, "name": "Ravi Kumar", "email": "customer@busgo.com", "role": "CUSTOMER" }
```

| Request | Response |
|---|---|
| Wrong password | **401** `Invalid email or password` |
| Unknown e-mail | **401** `Invalid email or password` (**the same message**) |
| Missing e-mail | **400** field error `Email is required` |

### 6.5 Using the login in Postman (HTTP Basic)

In Postman, open the **Authorization** tab of a request → **Type: Basic Auth** → enter the e-mail as **Username** and the password as **Password**. Postman sends the `Authorization: Basic ...` header. (Look at the **Headers** tab → hidden headers to see it, and decode the Base64 text to see that it is not secret.)

**`GET /api/auth/me`** as the customer → `{ "id": 2, ..., "role": "CUSTOMER" }`. Without a login → **401**. With a wrong password → **401**.

### 6.6 Roles: the heart of today

Test these **three** users on the **same URLs**:

| Request | Anonymous | Customer (`customer@busgo.com`) | Admin (`admin@busgo.com`) |
|---|:---:|:---:|:---:|
| `GET /api/buses` | 401 | **403** | 200 |
| `POST /api/buses` | 401 | **403** | 201 |
| `DELETE /api/buses/{id}` | 401 | **403** | 204 / 409 |
| `POST /api/trips` | 401 | **403** | 201 |
| `POST /api/routes` | 401 | **403** | 201 |
| `GET /api/admin/users` | 401 | **403** | 200 |
| `GET /actuator/metrics` | 401 | **403** | 200 |
| `GET /api/cities` | 200 | 200 | 200 |
| `GET /api/trips/search?...` | 200 | 200 | 200 |
| `POST /api/bookings` | 401 | 201 | 201 |

The 403 body for the customer calling `GET /api/buses`:

```json
{
    "timestamp": "2026-12-05T10:31:44.456789",
    "status": 403,
    "error": "Forbidden",
    "message": "You do not have permission to access this resource",
    "path": "/api/buses",
    "requestId": "a91b30ce"
}
```

`GET /api/admin/users` as the admin returns the list of users: **id, name, e-mail and role only**.

### 6.7 Booking and ticket ownership

1. As the **customer** (Basic Auth), `POST /api/bookings` (same body as Day 10: `tripId`, contact details, passengers). → **201**. Note the PNR.
2. `GET /api/bookings/my` (customer) → the list with that ticket.
3. `GET /api/bookings/{pnr}` as the **same customer** → **200**.
4. Register another customer, **Sita**. `GET /api/bookings/{pnr}` as Sita → **403** `You do not have permission to access this resource`. In the console: `Access to booking BGK... refused: it belongs to another customer`.
5. `GET /api/bookings/{pnr}` as the **admin** → **200**.
6. `GET /api/bookings/{pnr}` with **no login** → **401**.
7. `GET /api/bookings/my` as Sita → `[]` (she has no tickets).
8. An **old booking** (made on Day 10, `user_id` is `NULL`): the customer gets **403**, and the admin gets **200**.

In Workbench: `SELECT id, pnr, user_id FROM bookings;` shows the new `user_id` column.

### 6.8 Swagger UI

Open `http://localhost:8080/swagger-ui.html`. Click the green **Authorize** button, enter `admin@busgo.com` / `Admin@123`, and click **Authorize**. Now **Try it out** works on `/api/buses` and `/api/admin/users`. **Log out** (Authorize → Logout), and the same calls return 401. Authorize as the customer and see the **403**.

### 6.9 In the browser

1. Open `http://localhost:8080/`. The header shows **Login / Register**. The Bus Manager and API Tester cards are **hidden**. Search still works.
2. Go to `login.html`. Register a new account (try a weak password and read the red message). Log in as `customer@busgo.com`. The home page shows **"Hello, Ravi Kumar (CUSTOMER) | Logout"**.
3. Type `http://localhost:8080/buses.html` in the address bar. The page says **"403: this page needs the ADMIN role"**.
4. Log out and log in as the admin. The Bus Manager card appears, and `buses.html` works as before.
5. Open `trips.html` as an anonymous visitor: the list is visible, but the **Add a trip** card and the bus filter are hidden. As the admin, they are visible.

---

## 7. Live Demos for the Class

### Demo 1: The default lock (do this first, before writing any configuration)

1. Add only the dependency (5.1), restart.
2. The console prints: `Using generated security password: 7f3a2c1e-...`
3. Open `http://localhost:8080/api/cities` in the browser. A **generated login page** appears. Log in with the user `user` and the console password, and it works.
4. Call it in Postman: **401**. Explain: *"Simply adding the starter locked **everything**. This is the safe default. Now we choose who may enter where."*

### Demo 2: BCrypt in front of the students

1. In `DataInitializer.seedUsers()` temporarily add:

```java
System.out.println(passwordEncoder.encode("Admin@123"));
System.out.println(passwordEncoder.encode("Admin@123"));
System.out.println(passwordEncoder.matches("Admin@123", passwordEncoder.encode("Admin@123")));
```

2. Drop the `users` table (or run on an empty database) and restart. The console shows **two different hashes** for the same password, and then **`true`**. Explain the salt. Remove the lines.
3. Measure the cost: run `encode` 10 times and time it. Change `new BCryptPasswordEncoder()` to `new BCryptPasswordEncoder(14)` and compare. (Homework 7 does this.)

### Demo 3: Two locks on the same door

1. In `SecurityConfig`, temporarily **comment out** the line `.requestMatchers("/api/admin/**").hasRole("ADMIN")`. Save.
2. Call `GET /api/admin/users` as the **customer**. Still **403**. The `@PreAuthorize` caught it. (Without the URL rule the request only needs a login, so the method lock decided.)
3. Now remove `@PreAuthorize` as well: the customer gets **200 and sees every user**. Restore both locks. Lesson: defence in depth.

### Demo 4: Order of the rules

1. Move `.requestMatchers("/api/buses/**").hasRole("ADMIN")` **above** the public `GET /api/buses/*/trips` rule.
2. As an anonymous user, `GET /api/buses/1/trips` now returns **401** instead of 200. The broader rule matched first. Restore the order.

### Demo 5: The wrong 500

1. Comment out the `AccessDeniedException` handler in `GlobalExceptionHandler`.
2. As Sita, open the customer's ticket (the ownership check throws `AccessDeniedException`). The response is **500 Internal Server Error**, because the catch-all `Exception` handler caught it. Restore the handler and the answer is the correct **403**.

### Demo 6: IDOR, in practice

1. Temporarily remove the `if (!admin && !isOwner(...)) { throw ... }` block in `getBookingByPnr`.
2. As Sita, read the customer's ticket: **200**, with the name, phone and e-mail of another person. That is a real data leak. Restore the check. Ask: *"The URL rules and the roles were all correct. Why did this bug happen?"* (Because the roles say **what kind** of user, but not **whose data**.)

### Demo 7: CSRF and the 403 on every POST

1. Remove `.csrf(csrf -> csrf.disable())` for a moment and restart.
2. Log in as admin in Postman and send a `POST /api/buses`: **403** (missing CSRF token), even for a correct admin. Restore `csrf.disable()`. Explain that CSRF protects cookie sessions, which we do not use.

### Demo 8: Look at the security filters (optional)

Set `logging.level.org.springframework.security=DEBUG` in `application-dev.properties` and call an API. The console prints the filter chain and lines such as `Securing GET /api/buses` and `Set SecurityContextHolder to UsernamePasswordAuthenticationToken ... Granted Authorities=[ROLE_ADMIN]`. Set it back to `INFO` afterwards.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| Every URL gives 401 after adding the starter | No security configuration yet (default lock) | Add `SecurityConfig` |
| `SecurityConfig` has no effect | Not under `com.busgo`, or `@Configuration` is missing, or the old `WebSecurityConfigurerAdapter` is used | Use a `SecurityFilterChain` bean (Spring Security 6) |
| **Every** `POST`, `PUT`, `DELETE` returns 403 | CSRF protection is still on | `.csrf(csrf -> csrf.disable())` for a stateless API |
| A correct admin gets 403 | `hasRole("ROLE_ADMIN")` (double prefix), or the role was saved differently | Use `hasRole("ADMIN")`. Spring adds `ROLE_` |
| `IllegalArgumentException: role should not start with 'ROLE_'` | Same | Use `ADMIN`, not `ROLE_ADMIN` |
| A public URL still needs a login | A broader rule comes first, or a typo in the path | Put specific rules first and check the patterns |
| Login always fails with correct password | Password in the table is plain text, not a BCrypt hash | Always store `passwordEncoder.encode(...)`. Log shows `Encoded password does not look like BCrypt` |
| `There is no PasswordEncoder mapped for the id "null"` | No `PasswordEncoder` bean, or the stored value has no encoder prefix | Define the `BCryptPasswordEncoder` bean |
| `UnsatisfiedDependencyException ... AuthenticationManager` | Bean not defined | Add the `authenticationManager` bean in `SecurityConfig` |
| Wrong password gives **500** | No handler for `AuthenticationException` | Add it to `GlobalExceptionHandler` |
| `@PreAuthorize` refused gives **500** | No handler for `AccessDeniedException` | Add it |
| `@PreAuthorize` does nothing | `@EnableMethodSecurity` missing, or a self-invoked/private method (proxy rule, Day 10) | Add the annotation, call through the bean |
| 401 body is not JSON, or the browser shows a pop-up | The entry point is not configured, or a `WWW-Authenticate` header is sent | Use `RestAuthenticationEntryPoint` in both `httpBasic` and `exceptionHandling` |
| 401/403 have no `requestId` and no log line | `RequestLoggingFilter` runs after the security filters | Add `@Order(Ordered.HIGHEST_PRECEDENCE)` |
| Login page works, but later calls return 401 | The `Authorization` header is not sent | Use `authFetch` for the protected calls |
| Swagger UI returns 401 | The Swagger paths are not permitted | Check the `permitAll()` rules for `/swagger-ui/**` and `/v3/api-docs/**` |
| `LazyInitializationException` on `booking.getUser()` | `user` is missing from the `@EntityGraph`, or the call is outside the transaction | Add `"user"` to the graph, keep the access in the service |
| `Duplicate entry '...' for key 'users.UK...'` | E-mail already exists | The service checks first and answers 409 |
| `Data truncated` / `Data too long for column 'password'` | Hash is 60 characters, column too short | `length = 100` as in `AppUser` |
| The sample users do not exist | Table was not empty, or the profile is not `dev` | Check `SELECT * FROM users;` and the profile |
| Password appears in the log | A request object was logged | Mask it in `toString()`, never log request bodies |

---

## 9. Recap

- **Authentication** = who are you (login). **Authorization** = what may you do (roles). **401** = not logged in. **403** = logged in but not allowed.
- Adding **Spring Security** puts a **filter chain** in front of the controllers and locks everything by default.
- **Never store plain passwords.** Use **BCrypt**: one-way, salted (the same password gives different hashes), and deliberately slow. A BCrypt hash is 60 characters.
- Spring Security needs three things from us: a **`UserDetailsService`** (load the user from MySQL), a **`PasswordEncoder`** (BCrypt), and a **`SecurityFilterChain`** (the rules).
- **HTTP Basic** sends `Authorization: Basic base64(email:password)` on every request. Base64 is not encryption, so use HTTPS. It is stateless, so CSRF protection is switched off and no sessions are used.
- **Roles:** `hasRole("ADMIN")` (Spring adds `ROLE_`). In the URL rules the **first match wins**.
- **Three levels of authorization:** URL rules, method security (`@PreAuthorize` + `@EnableMethodSecurity`), and **data ownership** checks in the service (prevents IDOR).
- Errors from the security **filters** (401, 403) need `AuthenticationEntryPoint` and `AccessDeniedHandler`. Errors thrown from **our code** (`AuthenticationException`, `AccessDeniedException`) need handlers in `@RestControllerAdvice`, otherwise the catch-all turns them into a wrong 500.
- **Safe registration:** the role is set by the server, the response is a DTO without the password, the login error message is the same for a wrong e-mail and a wrong password, and passwords are never logged.
- The current user comes from the **`Authentication`** object, never from the request body.
- Hiding buttons in the page is **not** security. The server must enforce every rule.

---

## 10. Interview Questions

1. What is the difference between authentication and authorization? Between 401 and 403?
2. What happens when you add `spring-boot-starter-security` and do nothing else?
3. What is `SecurityFilterChain`? What replaced `WebSecurityConfigurerAdapter`?
4. What are `UserDetailsService`, `PasswordEncoder` and `AuthenticationManager`?
5. Why must passwords be hashed? What is the difference between hashing and encryption?
6. What is BCrypt? What are a salt and a cost factor? Why does the same password give a different hash each time?
7. How is a password checked at login if the hash cannot be reversed?
8. What is the difference between `hasRole("ADMIN")` and `hasAuthority("ROLE_ADMIN")`?
9. In `authorizeHttpRequests`, does the order of the rules matter? Give an example.
10. What is HTTP Basic authentication? Is Base64 secure?
11. What is CSRF? Why can we disable it for a stateless API with no cookies?
12. What does `@EnableMethodSecurity` do? Write a `@PreAuthorize` expression that allows ADMIN, or a user whose e-mail equals the method parameter.
13. What is IDOR? How did we prevent it for tickets?
14. Why do 401 and 403 from the security filters need their own handlers, and why do `AccessDeniedException` and `AuthenticationException` need handlers in `@RestControllerAdvice`?
15. Why does the register API not accept a `role` field?
16. Why do we return the same message for "unknown e-mail" and "wrong password"?
17. Why must the `RequestLoggingFilter` have a higher precedence than the Spring Security filter chain?

---

## 11. Homework

1. **Protect `/api/info`.** Make it ADMIN-only (it shows environment details). Fix the environment badge on the home page so that it shows nothing for non-admins instead of "Server not reachable".
2. **Change password:** add `PUT /api/auth/password` (logged-in users only) with `currentPassword` and `newPassword`. Check the current password with `passwordEncoder.matches(...)`, validate the new one with the same pattern, and save the new **hash**. Test: wrong current password gives 400 (or 401), then log in with the new password.
3. **Method security with SpEL:** add `GET /api/users/{email}` returning a `UserResponse`, protected with `@PreAuthorize("hasRole('ADMIN') or #email == authentication.name")`. Test as customer for his own e-mail (200) and for another one (403).
4. **Promote a user:** add `PATCH /api/admin/users/{id}/role?role=ADMIN`. Refuse (400) when an admin tries to change his **own** role. Test with Postman.
5. **Admin in production:** the sample users exist only in the dev profile. Write code (in a `@Component` with `@Profile("prod")`) that creates an admin at startup **only if** the environment variables `BUSGO_ADMIN_EMAIL` and `BUSGO_ADMIN_PASSWORD` are set and no admin exists yet. Why must the password come from an environment variable and not from the code?
6. **Cancel your own booking (basic):** add `PATCH /api/bookings/{pnr}/cancel`. A customer may cancel only **his own** booking, an admin any booking. Set the status to `CANCELLED` and delete its `booked_seats` rows in one transaction, so that the seats become free again.
7. **Measure BCrypt:** write a small test class or a `CommandLineRunner` that times 10 calls to `encode` with strength 10, 12 and 14. Write down the results and say why a slow hash is good for passwords.
8. **Postman collection by role:** in the BusGo collection create three folders (Anonymous, Customer, Admin) and set the Authorization type on the folder. Add tests that check the expected status codes (200, 401, 403).
9. **Challenge (research):** HTTP Basic sends the password on every request. Find out what other schemes APIs use to avoid that, and write 5 lines explaining the idea of one of them.
10. **Challenge (lockout):** after 5 wrong passwords for the same e-mail within 10 minutes, answer **429 Too Many Requests** for a while. Where would you store the counter? (Hint: a `ConcurrentHashMap` is enough for one server.)
