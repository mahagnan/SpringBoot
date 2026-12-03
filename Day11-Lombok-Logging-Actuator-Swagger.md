# Day 11: Lombok, Logging (SLF4J), Actuator and Swagger / OpenAPI

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, browser, MySQL Workbench | **Builds on:** Day 10 project

---

## 1. Goal of Today

Today BusGo becomes **professional**. We do not add a new business feature. We make the code **shorter**, the application **observable** and the API **documented**.

By the end of the class, every student will:

- Remove boilerplate (getters, setters, constructors, loggers) with **Lombok**
- Use **SLF4J logging** properly: levels, `{}` placeholders, a log pattern, a **request id** for every API call, and log files
- Use **Spring Boot Actuator**: `/actuator/health`, `/info`, `/metrics`, `/loggers`, a **custom health check** and a **custom business metric**
- Document and test the whole API in the browser with **Swagger UI** (springdoc-openapi), and import it into Postman

### Output students will see

| What | Output |
|---|---|
| `Bus.java` | From about 190 lines to about 70 (Lombok) |
| Eclipse console | Clean log lines with a **request id**, for example `INFO [a3f9c2d1] RequestLoggingFilter - GET /api/buses -> 200 (14 ms)` |
| Response header | `X-Request-Id: a3f9c2d1`. The same id appears in the error JSON and in the log |
| `http://localhost:8080/actuator/health` | `UP` with the database, disk space and a **custom BusGo check** (upcoming trips, total bookings) |
| `http://localhost:8080/actuator/metrics/busgo.bookings.created` | A **business metric**: how many bookings were made |
| `POST /actuator/loggers/com.busgo` | Change the log level **while the app is running** |
| `http://localhost:8080/swagger-ui.html` | Interactive API documentation. Try every endpoint from the browser |
| `http://localhost:8080/v3/api-docs` | The OpenAPI JSON. Import it into Postman and get **all requests at once** |

---

## 2. Concept Explanation

### 2.1 Lombok: write less code

Look at our entity `Bus` from Day 7. Most of the file is getters and setters that a machine can write. **Lombok** is a library that generates them **at compile time**, when you add annotations.

**Before (about 190 lines)**

```java
public class Bus {
    private Long id;
    private String busNumber;
    // ... 10 more fields ...

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getBusNumber() { return busNumber; }
    public void setBusNumber(String busNumber) { this.busNumber = busNumber; }
    // ... 20 more methods ...
}
```

**After (about 70 lines)**

```java
@Getter
@Setter
@NoArgsConstructor
public class Bus {
    private Long id;
    private String busNumber;
    // ... fields only ...
}
```

The `.class` file is **exactly the same** as before. Lombok only saves typing.

| Annotation | Generates |
|---|---|
| `@Getter` / `@Setter` | Getters / setters (on a class: for all fields; on a field: for one) |
| `@NoArgsConstructor` | A constructor without parameters (JPA needs it) |
| `@AllArgsConstructor` | A constructor with every field |
| `@RequiredArgsConstructor` | A constructor with all **`final`** fields. **Perfect for Spring constructor injection** |
| `@ToString` | A `toString()` method |
| `@EqualsAndHashCode` | `equals()` and `hashCode()` |
| `@Data` | `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode` + `@RequiredArgsConstructor` |
| `@Builder` | The builder pattern: `Bus.builder().busNumber("...").build()` |
| `@Slf4j` | A ready logger: `private static final Logger log = ...` |

### 2.2 The two big uses in Spring

**1. Constructor injection without writing the constructor** (Day 3 idea):

```java
@Service
@RequiredArgsConstructor            // generates the constructor for all final fields
public class BusService {
    private final BusRepository busRepository;     // final -> injected by Spring
    private final BusMapper busMapper;
}
```

**2. The logger**: `@Slf4j` replaces the line `private static final Logger log = LoggerFactory.getLogger(...)` and gives us a variable named `log`.

### 2.3 Lombok rules for JPA entities (important!)

- **Do not use `@Data` on entities.** Its `toString()` and `hashCode()` read **all fields, including lazy relationships**. A `Bus` that prints its `seats`, where each `Seat` prints its `bus`, creates an **endless loop** (`StackOverflowError`) or a `LazyInitializationException` (Day 7).
- Use `@Getter`, `@Setter` and `@NoArgsConstructor` on entities.
- If you want `toString()`, include only simple fields: `@ToString(onlyExplicitlyIncluded = true)` and `@ToString.Include` on the fields you want.
- `@Setter(AccessLevel.NONE)` on a field means "no setter for this one" (for example the `seats` list).
- **Records** (our DTOs) do not need Lombok at all.
- Lombok needs a **plugin in Eclipse** (see Step 1). Without it Eclipse shows red errors, even though Maven compiles fine.

### 2.4 Logging: why `System.out.println` is not enough

| `System.out.println` | A logging framework (SLF4J + Logback) |
|---|---|
| No levels | `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` |
| Cannot be switched off in production | Level set per package in configuration |
| No time, thread or class name | Pattern adds time, level, class, thread, request id |
| Console only | Console **and files**, with automatic rotation |
| Slow, mixed with other output | Fast and structured |

**SLF4J** is the **interface** (what we write in our code). **Logback** is the **engine** that Spring Boot uses behind it (we never touch it directly).

### 2.5 Log levels: which one to use?

| Level | Use it for | In BusGo |
|---|---|---|
| `ERROR` | Something failed and needs attention | Unexpected exception in the catch-all |
| `WARN` | Something odd, but the app continues | Lost the seat race, a booking conflict |
| `INFO` | Important business events | `Booking BGK7M2QX9P created`, a bus was deleted |
| `DEBUG` | Details for developers | The search parameters, SQL |
| `TRACE` | Very fine details | SQL parameter values |

If the level is `INFO`, then `INFO`, `WARN` and `ERROR` are shown, and `DEBUG` and `TRACE` are hidden.

### 2.6 Good logging habits

```java
// GOOD: placeholders {} (the text is built only if the level is enabled)
log.info("Booking {} created for trip {} with seats {}", pnr, tripId, seats);

// BAD: string concatenation (always builds the text, even if it is never printed)
log.info("Booking " + pnr + " created for trip " + tripId);

// Log the exception as the LAST argument to get the stack trace
log.error("Could not save booking {}", pnr, ex);
```

**Never log:** passwords, tokens, full card numbers, or personal data that is not needed (phone numbers and e-mails are personal data!). **Do not log inside big loops.** Do not log the same event in three layers.

### 2.7 MDC: a request id for every API call

When 50 customers use the API at the same time, the log is a mixture of everybody's lines. **MDC** (Mapped Diagnostic Context) attaches a value (our `requestId`) to **the current thread**, and the log pattern prints it in every line:

```
14:06:01.100 DEBUG [a3f9c2d1] org.hibernate.SQL - select ...
14:06:01.105 INFO  [a3f9c2d1] c.b.service.BookingService - Booking BGK7M2QX9P created ...
14:06:01.112 INFO  [a3f9c2d1] c.b.config.RequestLoggingFilter - POST /api/bookings -> 201 (14 ms)
14:06:01.300 INFO  [7be10f44] c.b.config.RequestLoggingFilter - GET /api/buses -> 200 (6 ms)
```

All lines with `a3f9c2d1` belong to one request. We also return the id in the **response header** (`X-Request-Id`) and inside **error JSON**, so a customer can say "my request a3f9c2d1 failed" and we find it in the log in seconds.

We create the id in a **servlet filter** (`OncePerRequestFilter`), which wraps every request:

```
Request -> [ RequestLoggingFilter: create id, start timer ] -> Controller -> Service -> ...
Response <- [ RequestLoggingFilter: log "METHOD URL -> status (ms)", clear id ] <-
```

### 2.8 Log configuration

| Property | Meaning |
|---|---|
| `logging.level.com.busgo=DEBUG` | Level for our package (Day 2) |
| `logging.level.org.hibernate.SQL=DEBUG` | Show the SQL |
| `logging.level.org.hibernate.orm.jdbc.bind=TRACE` | Also show the **parameter values** of the SQL |
| `logging.pattern.console=...` | How a console line looks |
| `logging.file.name=logs/busgo.log` | Also write to a file |
| `logging.logback.rollingpolicy.max-file-size=10MB` | Start a new file at this size |
| `logging.logback.rollingpolicy.max-history=14` | Keep the last 14 days |

On Day 5 we used `spring.jpa.show-sql=true`. That prints with `System.out`, **outside** the logging system (no time, no request id, no file). Today we switch to the logger version.

### 2.9 Spring Boot Actuator: a health check and a dashboard for the running app

**Actuator** adds ready-made HTTP endpoints that show **what the application is doing right now**. Operations teams, load balancers and monitoring tools use them.

| Endpoint | Shows |
|---|---|
| `/actuator/health` | Is the app healthy? (and its database, disk, ...) |
| `/actuator/info` | Name, version, Java version |
| `/actuator/metrics` | Numbers: memory, CPU, request counts and times, **our own metrics** |
| `/actuator/loggers` | Log levels, and **change them at runtime** |
| `/actuator/mappings` | Every URL our controllers handle |
| `/actuator/env`, `/beans`, ... | More internals (dangerous to expose) |

**Security rule:** by default only `health` is available over HTTP. We **choose** what to expose:

- **dev profile:** `health, info, metrics, loggers, mappings`
- **prod profile:** only `health` and `info`, and **no details** (details can reveal the database type and paths)

Never expose all endpoints on a public server.

### 2.10 Health indicators and metrics (Micrometer)

- A **health indicator** is a small bean that answers "am I OK?" for one part of the system. Spring Boot already checks the database (`db`) and the disk (`diskSpace`). We add our own: `BusgoHealthIndicator`.
- **Micrometer** is the metrics library inside Actuator. A `Counter` only goes up (number of bookings). A `Gauge` goes up and down (number of upcoming trips). Monitoring tools (Prometheus, Grafana) read these numbers and draw graphs and alerts.
- We add two **business metrics**: `busgo.bookings.created` and `busgo.bookings.conflicts`.

### 2.11 Swagger / OpenAPI: documentation that never goes out of date

| Name | Meaning |
|---|---|
| **OpenAPI** | The **standard** format (JSON) that describes a REST API: URLs, parameters, request and response bodies |
| **Swagger UI** | A web page that **reads** the OpenAPI JSON and shows an interactive documentation page |
| **springdoc-openapi** | The library that **generates** the OpenAPI JSON from our controllers and DTOs automatically |

Without it, we write a document by hand and forget to update it. With springdoc, the documentation is **generated from the code**, so it is always correct. The front-end team (and testers) can **try every endpoint from the browser**.

We improve the generated page with annotations:

| Annotation | Purpose |
|---|---|
| `@Tag` | Groups the endpoints of a controller |
| `@Operation` | Summary and description of one endpoint |
| `@Parameter` | Describes a query/path parameter, with an example |
| `@Schema` | Describes a field of a DTO, with an **example value** (the "Try it out" box is pre-filled with it) |
| `@ApiResponse` | Documents a response status, with its body type |

Swagger UI on a **production** server shows attackers a map of our API, so we **switch it off in the prod profile**.

---

## 3. Step-by-Step

### Step 1: Install Lombok in Eclipse (once per computer)

1. First add the dependencies (Step 2) and let Maven download them.
2. Find the file `lombok-<version>.jar` in your local Maven folder:
   `C:\Users\<your-name>\.m2\repository\org\projectlombok\lombok\<version>\lombok-<version>.jar`
3. Open a command prompt in that folder and run: `java -jar lombok-<version>.jar`
4. In the installer window: **Specify location...** → choose your `eclipse.exe` (the Eclipse folder) → click **Install / Update** → **Quit Installer**.
5. **Restart Eclipse** (close it fully and open it again).
6. Check: **Help → About Eclipse IDE**. The text should say `Lombok v1.18.x ... is installed`.
7. In Eclipse: right-click the project → **Maven → Update Project**, then **Project → Clean**.

### Step 2: Add the dependencies

Edit `pom.xml` (section 5.1), then **Maven → Update Project** (Alt + F5).

### Step 3: Update the properties files (5.2 to 5.4)

### Step 4: Refactor with Lombok (5.5, 5.6). Then run the app and repeat a few Day 10 requests. **Nothing should change.** A refactoring must never change behaviour.

### Step 5: Logging: request filter, `ApiError`, log lines (5.7 to 5.9)

### Step 6: Actuator: health indicator and business metrics (5.10, 5.11)

### Step 7: Swagger: configuration and annotations (5.12 to 5.15)

### Step 8: Add the links to `index.html` (5.16). Run, test everything (section 6).

---

## 4. Project Structure (after Day 11)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 10.

```
busgo
├── pom.xml                                                [CHANGED]  + lombok, actuator, springdoc
├── logs                                                   (created in the prod profile)
│   └── busgo.log
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java
    │   │           ├── config
    │   │           │   ├── DataInitializer.java             [CHANGED]  Lombok
    │   │           │   ├── RequestLoggingFilter.java        [NEW]  request id + timing
    │   │           │   ├── BusgoHealthIndicator.java        [NEW]  custom health check
    │   │           │   └── OpenApiConfig.java               [NEW]  Swagger title and contact
    │   │           ├── controller                           [CHANGED]  all: Lombok + Swagger tags
    │   │           │   ├── HelloController.java
    │   │           │   ├── AppInfoController.java
    │   │           │   ├── CityController.java
    │   │           │   ├── BusController.java
    │   │           │   ├── RouteController.java
    │   │           │   ├── TripController.java
    │   │           │   └── BookingController.java
    │   │           ├── dto                                  [CHANGED]  @Schema examples, ApiError
    │   │           │   ├── BusRequest.java
    │   │           │   ├── RouteRequest.java
    │   │           │   ├── TripRequest.java
    │   │           │   ├── BookingRequest.java
    │   │           │   ├── PassengerRequest.java
    │   │           │   ├── ApiError.java                    [CHANGED]  + requestId
    │   │           │   └── (other DTOs unchanged)
    │   │           ├── exception
    │   │           │   └── GlobalExceptionHandler.java      [CHANGED]  @Slf4j
    │   │           ├── mapper                               [CHANGED]  Lombok constructors
    │   │           ├── service                              [CHANGED]  Lombok + log lines
    │   │           │   └── BookingService.java              [CHANGED]  + business metrics
    │   │           ├── repository
    │   │           │   └── TripRepository.java              [CHANGED]  + countByDepartureTimeAfter
    │   │           └── model                                [CHANGED]  all entities use Lombok
    │   │               ├── City.java
    │   │               ├── Bus.java
    │   │               ├── Seat.java
    │   │               ├── Route.java
    │   │               ├── Trip.java
    │   │               ├── Booking.java
    │   │               └── BookedSeat.java
    │   └── resources
    │       ├── application.properties                       [CHANGED]
    │       ├── application-dev.properties                   [CHANGED]
    │       ├── application-prod.properties                  [CHANGED]
    │       └── static
    │           └── index.html                               [CHANGED]  developer tools links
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
<!-- Lombok: generates getters, setters, constructors, loggers -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <optional>true</optional>
</dependency>

<!-- Actuator: health, info, metrics, loggers ... -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<!-- Swagger UI + OpenAPI generation (version is NOT managed by Spring Boot) -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.8.9</version>
</dependency>
```

Make sure the build plugin does **not** pack Lombok into the final JAR. In `<build><plugins>` the Spring Boot plugin should look like this:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <excludes>
            <exclude>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
            </exclude>
        </excludes>
    </configuration>
</plugin>
```

Then **Maven → Update Project** (Alt + F5).

**Explanation:**

- Spring Boot manages the versions of Lombok and Actuator (**no `<version>` tag**), but **not** springdoc. We write its version. Use the **latest `2.8.x`** that works with your Spring Boot 3.x (the springdoc website has a compatibility table).
- `<optional>true</optional>` for Lombok: it is needed only to **compile**, so it is not passed on and not packed into the JAR.

---

### 5.2 `application.properties` (CHANGED)

**Path:** `src/main/resources/application.properties`

Change the version and **add the new blocks** at the end:

```properties
busgo.app.version=0.0.11
```

```properties
# ---------- Logging (Day 11) ----------
# time  level  [request id]  class  -  message
logging.pattern.console=%d{HH:mm:ss.SSS} %-5level [%X{requestId:-no-req}] %logger{30} - %msg%n

# ---------- Actuator (Day 11) ----------
# Only these endpoints are available over HTTP (profiles can override)
management.endpoints.web.exposure.include=health,info
management.endpoint.health.show-details=never

# /actuator/info content
management.info.env.enabled=true
management.info.java.enabled=true
info.app.name=BusGo
info.app.description=Bus Ticket Booking System
info.app.version=${busgo.app.version}

# ---------- Swagger UI (Day 11) ----------
springdoc.swagger-ui.path=/swagger-ui.html
springdoc.swagger-ui.operations-sorter=method
springdoc.swagger-ui.tags-sorter=alpha
springdoc.swagger-ui.display-request-duration=true
```

**Explanation:**

- `%X{requestId:-no-req}` prints the MDC value `requestId`, or `no-req` when there is none (startup lines, background work).
- `info.app.version=${busgo.app.version}` reuses our own property (Day 2).
- The Swagger properties sort endpoints in the order of the HTTP method and the groups alphabetically, and show the request duration.

---

### 5.3 `application-dev.properties` (CHANGED)

**Path:** `src/main/resources/application-dev.properties`

Replace `spring.jpa.show-sql=true` and add the lines below. The final JPA and logging part of the file:

```properties
# ---------- JPA / Hibernate ----------
spring.jpa.hibernate.ddl-auto=update
# The SQL goes through the logger now (with time and request id), not System.out
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.format_sql=true

# ---------- Logging ----------
logging.level.com.busgo=DEBUG
logging.level.org.hibernate.SQL=DEBUG
# The VALUES of the SQL parameters (very useful when debugging)
logging.level.org.hibernate.orm.jdbc.bind=TRACE

# ---------- Actuator: open for development ----------
management.endpoints.web.exposure.include=health,info,metrics,loggers,mappings
management.endpoint.health.show-details=always
```

(Keep the port, the `busgo.*` values and the datasource lines from Day 5 as they are.)

**Explanation:** in development we expose more endpoints and show health details. `org.hibernate.SQL=DEBUG` prints each statement, and `org.hibernate.orm.jdbc.bind=TRACE` prints the values bound to the `?` markers.

---

### 5.4 `application-prod.properties` (CHANGED)

**Path:** `src/main/resources/application-prod.properties`

Add at the end:

```properties
# ---------- Logging to a file (Day 11) ----------
logging.file.name=logs/busgo.log
logging.logback.rollingpolicy.max-file-size=10MB
logging.logback.rollingpolicy.max-history=14

# ---------- Actuator: minimal in production ----------
management.endpoints.web.exposure.include=health,info
management.endpoint.health.show-details=never

# ---------- No API documentation on a public server ----------
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

**Explanation:** production writes logs to `logs/busgo.log` (rotated every 10 MB, kept for 14 days), exposes only `health` and `info` **without details**, and has **no Swagger**.

---

### 5.5 Lombok on the entities (CHANGED)

All files are in `src/main/java/com/busgo/model/`. The mapping, the columns and the behaviour are **identical** to before.

**`City.java`**

```java
package com.busgo.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Entity
@Table(name = "cities")
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class City {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @Column(nullable = false, unique = true, length = 100)
    @ToString.Include
    private String name;

    @Column(nullable = false, length = 100)
    private String state;

    private boolean popular;

    // No id here: MySQL generates it
    public City(String name, String state, boolean popular) {
        this.name = name;
        this.state = state;
        this.popular = popular;
    }
}
```

**`Seat.java`**

```java
package com.busgo.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Entity
@Table(name = "seats",
       uniqueConstraints = @UniqueConstraint(columnNames = {"bus_id", "seat_number"}))
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class Seat {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @Column(nullable = false, length = 10)
    @ToString.Include
    private String seatNumber;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 10)
    private Deck deck;

    // Owning side: the seats table holds the foreign key bus_id
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "bus_id", nullable = false)
    private Bus bus;

    public Seat(String seatNumber, Deck deck) {
        this.seatNumber = seatNumber;
        this.deck = deck;
    }
}
```

**`Route.java`**

```java
package com.busgo.model;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Entity
@Table(name = "routes",
       uniqueConstraints = @UniqueConstraint(columnNames = {"source_id", "destination_id"}))
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class Route {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    // Two foreign keys to the SAME table (cities)
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "source_id", nullable = false)
    private City source;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "destination_id", nullable = false)
    private City destination;

    private int distanceKm;

    private int durationMinutes;

    public Route(City source, City destination, int distanceKm, int durationMinutes) {
        this.source = source;
        this.destination = destination;
        this.distanceKm = distanceKm;
        this.durationMinutes = durationMinutes;
    }
}
```

**`Trip.java`**

```java
package com.busgo.model;

import java.time.LocalDateTime;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Entity
@Table(name = "trips")
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class Trip {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "bus_id", nullable = false)
    private Bus bus;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "route_id", nullable = false)
    private Route route;

    @Column(nullable = false)
    @ToString.Include
    private LocalDateTime departureTime;

    @Column(nullable = false)
    private LocalDateTime arrivalTime;

    // Price per seat for THIS trip
    private double fare;
}
```

**`Bus.java`**

```java
package com.busgo.model;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import jakarta.persistence.PrePersist;
import jakarta.persistence.PreUpdate;
import jakarta.persistence.Table;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Entity
@Table(name = "buses")
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class Bus {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @Column(nullable = false, unique = true, length = 20)
    @ToString.Include
    private String busNumber;

    @Column(nullable = false, length = 100)
    private String operatorName;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private BusType busType;

    private boolean ac;

    private int totalSeats;

    private double pricePerSeat;

    // ---------- INTERNAL fields (the client must never see or set these) ----------

    @Column(length = 255)
    private String internalNotes;

    @Column(updatable = false)
    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;

    // Inverse side: the foreign key lives in Seat.bus. No setter for the list.
    @OneToMany(mappedBy = "bus", cascade = CascadeType.ALL, orphanRemoval = true)
    @Setter(AccessLevel.NONE)
    private List<Seat> seats = new ArrayList<>();

    public Bus(String busNumber, String operatorName, BusType busType,
               boolean ac, int totalSeats, double pricePerSeat) {
        this.busNumber = busNumber;
        this.operatorName = operatorName;
        this.busType = busType;
        this.ac = ac;
        this.totalSeats = totalSeats;
        this.pricePerSeat = pricePerSeat;
    }

    // Runs automatically just before the first INSERT
    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
        this.updatedAt = this.createdAt;
    }

    // Runs automatically just before every UPDATE
    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }

    // Keeps both sides of the relationship in sync
    public void addSeat(Seat seat) {
        seats.add(seat);
        seat.setBus(this);
    }
}
```

**`Booking.java`**

```java
package com.busgo.model;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import jakarta.persistence.PrePersist;
import jakarta.persistence.Table;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

@Entity
@Table(name = "bookings")
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class Booking {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    // The public booking code, for example BGK7M2QX9P
    @Column(nullable = false, unique = true, length = 12)
    @ToString.Include
    private String pnr;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "trip_id", nullable = false)
    private Trip trip;

    @Column(nullable = false, length = 100)
    private String contactName;

    @Column(nullable = false, length = 15)
    private String contactPhone;

    @Column(nullable = false, length = 150)
    private String contactEmail;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private BookingStatus status;

    @Column(nullable = false)
    private double totalAmount;

    // Set automatically in onCreate(): no setter
    @Column(nullable = false, updatable = false)
    @Setter(AccessLevel.NONE)
    private LocalDateTime createdAt;

    // A booking owns its booked seats: saved and deleted together. No setter for the list.
    @OneToMany(mappedBy = "booking", cascade = CascadeType.ALL, orphanRemoval = true)
    @Setter(AccessLevel.NONE)
    private List<BookedSeat> bookedSeats = new ArrayList<>();

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }

    // Keeps both sides of the relationship in sync
    public void addBookedSeat(BookedSeat bookedSeat) {
        bookedSeats.add(bookedSeat);
        bookedSeat.setBooking(this);
    }
}
```

**`BookedSeat.java`**

```java
package com.busgo.model;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

// One passenger on one seat of one trip.
// The UNIQUE constraint (trip_id, seat_id) is what makes double booking IMPOSSIBLE.
@Entity
@Table(name = "booked_seats",
       uniqueConstraints = @UniqueConstraint(name = "uk_trip_seat", columnNames = {"trip_id", "seat_id"}))
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class BookedSeat {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "booking_id", nullable = false)
    private Booking booking;

    // Repeated here (the booking also knows its trip) so that the unique key can use it
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "trip_id", nullable = false)
    private Trip trip;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "seat_id", nullable = false)
    private Seat seat;

    @Column(nullable = false, length = 100)
    private String passengerName;

    @Column(nullable = false)
    private int passengerAge;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 10)
    private Gender gender;
}
```

**Explanation:**

- `@Getter @Setter @NoArgsConstructor` replace all the getters, setters and the empty constructor. Custom constructors (like `City(name, state, popular)`) stay, because they are our own design. They sit **next to** `@NoArgsConstructor`.
- `@ToString(onlyExplicitlyIncluded = true)` + `@ToString.Include` on `id` and one useful field: `toString()` is now safe, and never touches a relationship.
- **No `@Data`, no `@EqualsAndHashCode`**, on purpose (section 2.3).
- `@Setter(AccessLevel.NONE)` keeps `seats`, `bookedSeats` and `createdAt` without setters, exactly as before.
- Getter names do not change: `isAc()`, `isPopular()`, `getBusNumber()`. All the mappers and services compile **unchanged**.

---

### 5.6 Lombok on the other classes (CHANGED): constructors and loggers

For every class below: **delete** the hand-written constructor (and the `private static final Logger log = ...` line, and the logger imports), and **add** the annotations shown. The method bodies do not change.

| Class | Add these annotations | Delete |
|---|---|---|
| `CityController` | `@RequiredArgsConstructor` | constructor, logger, the "object created" log line |
| `BusController` | `@RequiredArgsConstructor` | constructor |
| `RouteController` | `@RequiredArgsConstructor` | constructor |
| `TripController` | `@RequiredArgsConstructor` | constructor |
| `BookingController` | `@RequiredArgsConstructor` | constructor |
| `AppInfoController` | `@RequiredArgsConstructor` `@Slf4j` | constructor, logger |
| `CityService` | `@RequiredArgsConstructor` `@Slf4j` | constructor, logger, the "object created" log line |
| `BusService` | `@RequiredArgsConstructor` `@Slf4j` | constructor |
| `RouteService` | `@RequiredArgsConstructor` | constructor |
| `TripService` | `@RequiredArgsConstructor` `@Slf4j` | constructor |
| `TripMapper`, `BookingMapper` | `@RequiredArgsConstructor` | constructor |
| `GlobalExceptionHandler` | `@Slf4j` | logger line |
| `DataInitializer` | `@RequiredArgsConstructor` `@Slf4j` | constructor, logger |
| `BookingService` | `@Slf4j` only (see 5.11) | logger line |

**Example 1: `BusService` header**

*Before*

```java
@Service
public class BusService {

    private final BusRepository busRepository;
    private final TripRepository tripRepository;
    private final BusMapper busMapper;
    private final SeatLayoutService seatLayoutService;

    public BusService(BusRepository busRepository, TripRepository tripRepository,
                      BusMapper busMapper, SeatLayoutService seatLayoutService) {
        this.busRepository = busRepository;
        this.tripRepository = tripRepository;
        this.busMapper = busMapper;
        this.seatLayoutService = seatLayoutService;
    }
```

*After*

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class BusService {

    private final BusRepository busRepository;
    private final TripRepository tripRepository;
    private final BusMapper busMapper;
    private final SeatLayoutService seatLayoutService;
```

**Example 2: `AppInfoController` header**

```java
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
@Slf4j
public class AppInfoController {

    @Value("${busgo.app.name}")
    private String appName;
    // ... the other @Value fields stay as they are ...

    // Gives access to the active profile(s). 'final' -> included in the generated constructor
    private final Environment environment;

    // (the hand-written constructor is deleted)
```

Only **`final`** fields go into the generated constructor. The `@Value` fields are not final, so Spring injects them separately, as before.

**Example 3: `GlobalExceptionHandler` header**

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // (the line 'private static final Logger log = LoggerFactory...' is deleted; @Slf4j gives us 'log')
```

**Imports to add:** `lombok.RequiredArgsConstructor` and/or `lombok.extern.slf4j.Slf4j`. Remove the unused `org.slf4j.Logger` and `org.slf4j.LoggerFactory` imports.

**Explanation:**

- `@RequiredArgsConstructor` creates a constructor for the `final` fields. Because it is the **only** constructor, Spring uses it for injection, exactly like Day 3, with no `@Autowired`.
- `BookingService` keeps its hand-written constructor, because one parameter has `@Value("...")`. Lombok is a tool, not a rule. Use it where it helps.
- **Run the app now and call a few Day 10 requests. Everything must behave exactly as before.**

---

### 5.7 `RequestLoggingFilter.java` (NEW)

**Path:** `src/main/java/com/busgo/config/RequestLoggingFilter.java`

```java
package com.busgo.config;

import java.io.IOException;
import java.util.UUID;

import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;

// Runs around EVERY /api request:
//   1. creates a short request id and puts it in the MDC (so every log line shows it)
//   2. sends the id back in the X-Request-Id response header
//   3. logs "METHOD url -> status (time)" when the request is finished
@Component
@Slf4j
public class RequestLoggingFilter extends OncePerRequestFilter {

    public static final String REQUEST_ID = "requestId";

    // Skip static files (html, css, js) and Actuator/Swagger pages: only log our API
    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return !request.getRequestURI().startsWith("/api/");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        String requestId = UUID.randomUUID().toString().substring(0, 8);
        MDC.put(REQUEST_ID, requestId);
        response.setHeader("X-Request-Id", requestId);

        long start = System.currentTimeMillis();
        try {
            filterChain.doFilter(request, response);   // continue to the controller
        } finally {
            long took = System.currentTimeMillis() - start;
            String query = (request.getQueryString() == null) ? "" : "?" + request.getQueryString();
            log.info("{} {}{} -> {} ({} ms)",
                    request.getMethod(), request.getRequestURI(), query, response.getStatus(), took);
            MDC.clear();   // never leave the id on a thread that will be reused
        }
    }
}
```

**Explanation:**

- A **filter** sits in front of the controllers and wraps every request. `OncePerRequestFilter` guarantees it runs once.
- `@Component` is enough: Spring Boot registers every `Filter` bean automatically.
- `MDC.put("requestId", ...)` attaches the id to the current thread. Our log pattern prints `%X{requestId}`.
- `try / finally`: the "done" log line and `MDC.clear()` run even if the request fails. Threads are **reused**, so a leftover id would appear on someone else's request.
- We do **not** log request bodies (they contain phone numbers and e-mails).

---

### 5.8 `ApiError.java` (CHANGED): add the request id

**Path:** `src/main/java/com/busgo/dto/ApiError.java`

```java
package com.busgo.dto;

import java.time.LocalDateTime;
import java.util.List;

import org.slf4j.MDC;
import org.springframework.http.HttpStatus;

import com.fasterxml.jackson.annotation.JsonInclude;

// Fields that are null (like fieldErrors) are left out of the JSON
@JsonInclude(JsonInclude.Include.NON_NULL)
public record ApiError(
        LocalDateTime timestamp,
        int status,
        String error,
        String message,
        String path,
        String requestId,
        List<FieldValidationError> fieldErrors) {

    // One wrong field: which field and what is wrong with it
    public record FieldValidationError(String field, String message) {
    }

    // Normal errors (no field list)
    public static ApiError of(HttpStatus status, String message, String path) {
        return new ApiError(LocalDateTime.now(), status.value(), status.getReasonPhrase(),
                message, path, MDC.get("requestId"), null);
    }

    // Validation errors (with the list of wrong fields)
    public static ApiError of(HttpStatus status, String message, String path,
                              List<FieldValidationError> fieldErrors) {
        return new ApiError(LocalDateTime.now(), status.value(), status.getReasonPhrase(),
                message, path, MDC.get("requestId"), fieldErrors);
    }
}
```

**Explanation:** every error JSON now contains the `requestId` of the failed call. A customer reports it, and we search the log for that id. `GlobalExceptionHandler` needs no change (it only calls `ApiError.of(...)`), apart from `@Slf4j`.

---

### 5.9 Useful log lines in the services (CHANGED)

**`BusService`**: in `addBus`, after the save, and in `deleteBus`:

```java
    public BusResponse addBus(BusRequest request) {
        // ... same code as before ...
        Bus saved = busRepository.save(bus);
        log.info("Bus {} added with id {} and {} seats", saved.getBusNumber(), saved.getId(), saved.getSeats().size());
        return busMapper.toResponse(saved);
    }

    public void deleteBus(Long id) {
        // ... the checks stay as before ...
        busRepository.deleteById(id);
        log.info("Bus {} deleted", id);
    }
```

**`TripService`**: at the start of `searchTrips` and at the end of `createTrip`:

```java
        log.debug("Trip search: {} -> {} on {} (ac={}, type={}, sortBy={}, order={}, page={}, size={})",
                from, to, date, ac, type, sortBy, order, page, size);
```

```java
        Trip saved = tripRepository.save(trip);
        log.info("Trip {} created: bus {} on route {} departing {}",
                saved.getId(), bus.getBusNumber(), route.getId(), departure);
        return tripMapper.toResponse(saved, 0);   // a new trip has no bookings
```

**Explanation:**

- **INFO** for business events that someone may need to audit later (created, deleted). **DEBUG** for details that only developers need.
- We always use `{}` placeholders.
- `BookingService` already logs the creation and the lost race (Day 10).

---

### 5.10 `BusgoHealthIndicator.java` and `TripRepository` (NEW / CHANGED)

**Path:** `src/main/java/com/busgo/repository/TripRepository.java`: add one derived method (and the import `java.time.LocalDateTime` is already there):

```java
    // Number of trips that have not departed yet
    long countByDepartureTimeAfter(LocalDateTime time);
```

**Path:** `src/main/java/com/busgo/config/BusgoHealthIndicator.java`

```java
package com.busgo.config;

import java.time.LocalDateTime;

import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

import com.busgo.repository.BookingRepository;
import com.busgo.repository.TripRepository;

import lombok.RequiredArgsConstructor;

// Shows up in /actuator/health under the name "busgo"
// (the bean name 'busgoHealthIndicator' minus the word 'HealthIndicator')
@Component
@RequiredArgsConstructor
public class BusgoHealthIndicator implements HealthIndicator {

    private final TripRepository tripRepository;
    private final BookingRepository bookingRepository;

    @Override
    public Health health() {
        try {
            long upcomingTrips = tripRepository.countByDepartureTimeAfter(LocalDateTime.now());
            long totalBookings = bookingRepository.count();

            Health.Builder health = Health.up()
                    .withDetail("upcomingTrips", upcomingTrips)
                    .withDetail("totalBookings", totalBookings);

            if (upcomingTrips == 0) {
                health.withDetail("warning", "No upcoming trips: customers cannot book anything");
            }
            return health.build();

        } catch (Exception ex) {
            return Health.down(ex).build();
        }
    }
}
```

**Explanation:**

- Implementing `HealthIndicator` and being a Spring bean is all Actuator needs: it finds the bean and adds it to `/actuator/health`.
- `Health.up().withDetail(...)` returns the status and extra information. `Health.down(ex)` reports a failure with the exception.
- The key in the JSON (`busgo`) comes from the class name without `HealthIndicator`.
- Details are shown only if `management.endpoint.health.show-details=always` (dev).

---

### 5.11 `BookingService.java` (CHANGED): business metrics

**Path:** `src/main/java/com/busgo/service/BookingService.java`

Make these changes (everything else stays as on Day 10):

**Imports:**

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import lombok.extern.slf4j.Slf4j;
```

Remove the imports `org.slf4j.Logger` and `org.slf4j.LoggerFactory`.

**Class header and fields:**

```java
@Service
@Transactional(readOnly = true)
@Slf4j
public class BookingService {

    private final BookingRepository bookingRepository;
    private final TripRepository tripRepository;
    private final SeatRepository seatRepository;
    private final BookedSeatRepository bookedSeatRepository;
    private final BookingMapper bookingMapper;
    private final int maxSeatsPerBooking;

    // Business metrics (visible in /actuator/metrics)
    private final Counter bookingsCreated;
    private final Counter bookingConflicts;
```

(The line `private static final Logger log = ...` is deleted. `@Slf4j` provides `log`.)

**Constructor** (we keep it hand-written because of `@Value`):

```java
    public BookingService(BookingRepository bookingRepository, TripRepository tripRepository,
                          SeatRepository seatRepository, BookedSeatRepository bookedSeatRepository,
                          BookingMapper bookingMapper, MeterRegistry meterRegistry,
                          @Value("${busgo.booking.max-seats-per-booking}") int maxSeatsPerBooking) {
        this.bookingRepository = bookingRepository;
        this.tripRepository = tripRepository;
        this.seatRepository = seatRepository;
        this.bookedSeatRepository = bookedSeatRepository;
        this.bookingMapper = bookingMapper;
        this.maxSeatsPerBooking = maxSeatsPerBooking;

        this.bookingsCreated = Counter.builder("busgo.bookings.created")
                .description("Number of bookings created successfully")
                .register(meterRegistry);
        this.bookingConflicts = Counter.builder("busgo.bookings.conflicts")
                .description("Booking attempts refused because a seat was already taken")
                .register(meterRegistry);
    }
```

**Count the events** in `createBooking`:

```java
        if (!alreadyBookedIds.isEmpty()) {
            bookingConflicts.increment();                       // <-- NEW
            List<String> taken = seats.stream()
                    // ... same code as before ...
            throw new ConflictException("Seat(s) " + taken + " already booked. Please choose other seats.");
        }
```

```java
        try {
            Booking saved = bookingRepository.saveAndFlush(booking);
            bookingsCreated.increment();                        // <-- NEW
            log.info("Booking {} created for trip {} with seats {}", saved.getPnr(), trip.getId(), requestedNumbers);
            return bookingMapper.toResponse(saved);

        } catch (DataIntegrityViolationException ex) {
            bookingConflicts.increment();                       // <-- NEW
            log.warn("Seat race lost on trip {} for seats {}: {}", trip.getId(), requestedNumbers,
                    ex.getMostSpecificCause().getMessage());
            throw new ConflictException(
                    "Some of the selected seats were just booked by someone else. Please choose other seats.");
        }
```

**Explanation:**

- `MeterRegistry` is the Micrometer object where all metrics live. Spring Boot creates it because Actuator is on the classpath, and we ask for it in the constructor.
- A `Counter` only goes up. We register two: successful bookings and refused attempts.
- A monitoring system can draw "bookings per minute" and raise an **alert** if conflicts suddenly explode.
- Counters live **in memory**. They restart from 0 when the app restarts, and monitoring tools handle that.

---

### 5.12 `OpenApiConfig.java` (NEW)

**Path:** `src/main/java/com/busgo/config/OpenApiConfig.java`

```java
package com.busgo.config;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;

@Configuration
public class OpenApiConfig {

    // A @Bean method creates an object that Spring manages. springdoc finds this bean
    // and uses it as the title page of the documentation.
    @Bean
    public OpenAPI busgoOpenApi(@Value("${busgo.app.version}") String version,
                                @Value("${busgo.support.email}") String supportEmail) {
        return new OpenAPI().info(new Info()
                .title("BusGo API")
                .description("REST API of BusGo, a bus ticket booking system: "
                        + "search buses, view seats and book tickets.")
                .version(version)
                .contact(new Contact().name("BusGo Team").email(supportEmail)));
    }
}
```

**Explanation:**

- `@Configuration` + `@Bean`: another way to create beans (besides `@Component`). It is useful for objects from libraries, where we cannot add annotations to the class.
- The title, the description, the version and the contact appear at the top of the Swagger page. The values come from our own properties (Day 2).

---

### 5.13 Swagger on the DTOs (CHANGED)

The `@Schema(...)` annotations give each field a description and an **example**. Swagger's "Try it out" box is **pre-filled** with these examples.

**`BusRequest.java`**

```java
package com.busgo.dto;

import com.busgo.model.BusType;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;

@Schema(description = "Data needed to create or update a bus")
public record BusRequest(

        @Schema(description = "Registration number: 2 letters, 2 digits, 1-2 letters, 4 digits", example = "TS09AB1234")
        @NotBlank(message = "Bus number is required")
        @Size(max = 20, message = "Bus number can have at most 20 characters")
        @Pattern(regexp = "^[A-Z]{2}\\d{2}[A-Z]{1,2}\\d{4}$",
                 message = "Bus number must look like TS09AB1234 (capital letters)")
        String busNumber,

        @Schema(description = "Name of the travel company", example = "Morning Star Travels")
        @NotBlank(message = "Operator name is required")
        @Size(max = 100, message = "Operator name can have at most 100 characters")
        String operatorName,

        @Schema(description = "SEATER or SLEEPER", example = "SLEEPER")
        @NotNull(message = "Bus type is required (SEATER or SLEEPER)")
        BusType busType,

        @Schema(description = "true for an air-conditioned bus", example = "true")
        @NotNull(message = "ac is required (true or false)")
        Boolean ac,

        @Schema(description = "Number of seats (10 to 60). The seat layout is created from it", example = "36")
        @NotNull(message = "Total seats is required")
        @Min(value = 10, message = "A bus needs at least 10 seats")
        @Max(value = 60, message = "A bus can have at most 60 seats")
        Integer totalSeats,

        @Schema(description = "Base price of one seat in rupees", example = "1350.0")
        @NotNull(message = "Price per seat is required")
        @Positive(message = "Price per seat must be greater than 0")
        Double pricePerSeat) {
}
```

**`PassengerRequest.java`**

```java
package com.busgo.dto;

import com.busgo.model.Gender;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

@Schema(description = "One passenger and the seat he or she wants")
public record PassengerRequest(

        @Schema(description = "Seat number as shown on the seat map (L1.. lower deck, U1.. upper deck, S1.. seater)",
                example = "L1")
        @NotBlank(message = "Seat number is required")
        @Size(max = 10, message = "Seat number can have at most 10 characters")
        String seatNumber,

        @Schema(description = "Passenger name", example = "Ravi Kumar")
        @NotBlank(message = "Passenger name is required")
        @Size(max = 100, message = "Passenger name can have at most 100 characters")
        String name,

        @Schema(description = "Age in years (1 to 120)", example = "28")
        @NotNull(message = "Age is required")
        @Min(value = 1, message = "Age must be between 1 and 120")
        @Max(value = 120, message = "Age must be between 1 and 120")
        Integer age,

        @Schema(description = "MALE, FEMALE or OTHER", example = "MALE")
        @NotNull(message = "Gender is required (MALE, FEMALE or OTHER)")
        Gender gender) {
}
```

**`BookingRequest.java`**

```java
package com.busgo.dto;

import java.util.List;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

@Schema(description = "A booking: the trip, the contact person and the passengers with their seats")
public record BookingRequest(

        @Schema(description = "Id of the trip (see GET /api/trips or the search)", example = "1")
        @NotNull(message = "tripId is required")
        Long tripId,

        @Schema(description = "Name of the person who books", example = "Ravi Kumar")
        @NotBlank(message = "Contact name is required")
        @Size(max = 100, message = "Contact name can have at most 100 characters")
        String contactName,

        @Schema(description = "10-digit Indian mobile number", example = "9876543210")
        @NotBlank(message = "Contact phone is required")
        @Pattern(regexp = "^[6-9]\\d{9}$", message = "Phone must be a 10-digit Indian mobile number")
        String contactPhone,

        @Schema(description = "E-mail for the ticket", example = "ravi@example.com")
        @NotBlank(message = "Contact email is required")
        @Email(message = "Contact email is not valid")
        @Size(max = 150, message = "Contact email can have at most 150 characters")
        String contactEmail,

        @Schema(description = "One entry per passenger (maximum 6)")
        @NotEmpty(message = "At least one passenger is required")
        @Valid
        List<PassengerRequest> passengers) {
}
```

**`TripRequest.java`**

```java
package com.busgo.dto;

import java.time.LocalDateTime;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.Future;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.PositiveOrZero;

@Schema(description = "Data needed to schedule a trip")
public record TripRequest(

        @Schema(description = "Id of the bus that will run the trip", example = "1")
        @NotNull(message = "busId is required")
        Long busId,

        @Schema(description = "Id of the route (see GET /api/routes)", example = "1")
        @NotNull(message = "routeId is required")
        Long routeId,

        @Schema(description = "Departure date and time (must be in the future). The arrival time is calculated.",
                example = "2026-12-20T21:00:00")
        @NotNull(message = "Departure time is required")
        @Future(message = "Departure time must be in the future")
        LocalDateTime departureTime,

        @Schema(description = "Price per seat. Leave it out (or send 0) to use the bus's base price", example = "1250")
        @PositiveOrZero(message = "Fare cannot be negative")
        Double fare) {
}
```

**`RouteRequest.java`**

```java
package com.busgo.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

@Schema(description = "Data needed to create a route between two cities")
public record RouteRequest(

        @Schema(description = "Id of the source city (see GET /api/cities)", example = "5")
        @NotNull(message = "sourceCityId is required")
        Long sourceCityId,

        @Schema(description = "Id of the destination city", example = "4")
        @NotNull(message = "destinationCityId is required")
        Long destinationCityId,

        @Schema(description = "Distance in kilometres", example = "150")
        @NotNull(message = "distanceKm is required")
        @Positive(message = "distanceKm must be greater than 0")
        Integer distanceKm,

        @Schema(description = "Travel time in minutes", example = "180")
        @NotNull(message = "durationMinutes is required")
        @Positive(message = "durationMinutes must be greater than 0")
        Integer durationMinutes) {
}
```

**Explanation:** only the `@Schema` lines are new. Validation annotations and behaviour are unchanged. The `example` values are used for the documentation and for the pre-filled request body. Add similar `@Schema` lines to the response records as homework.

---

### 5.14 Swagger on the controllers (CHANGED)

**`BookingController.java`**

```java
package com.busgo.controller;

import java.net.URI;

import org.springframework.http.ResponseEntity;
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
@Tag(name = "Bookings", description = "Book seats on a trip and read tickets")
@ApiResponse(responseCode = "400", description = "Invalid request (validation or business rule)",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "404", description = "Trip or booking not found",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "409", description = "A seat is already booked",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
public class BookingController {

    private final BookingService bookingService;

    @Operation(summary = "Book seats",
               description = "Books one or more seats on a trip, all-or-nothing. "
                       + "Returns the ticket with the PNR. A seat can be sold only once per trip.")
    @ApiResponse(responseCode = "201", description = "Booking confirmed")
    @PostMapping
    public ResponseEntity<BookingResponse> createBooking(@Valid @RequestBody BookingRequest request) {
        BookingResponse ticket = bookingService.createBooking(request);

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{pnr}")
                .buildAndExpand(ticket.pnr())
                .toUri();

        return ResponseEntity.created(location).body(ticket);   // 201 Created
    }

    @Operation(summary = "Get a ticket by PNR", description = "The PNR is not case sensitive.")
    @GetMapping("/{pnr}")
    public BookingResponse getBooking(
            @Parameter(description = "Booking code returned when the ticket was booked", example = "BGK7M2QX9P")
            @PathVariable("pnr") String pnr) {
        return bookingService.getBookingByPnr(pnr);
    }
}
```

**`TripController.java`**

```java
package com.busgo.controller;

import java.net.URI;
import java.time.LocalDate;
import java.util.List;

import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import com.busgo.dto.PageResponse;
import com.busgo.dto.SeatResponse;
import com.busgo.dto.TripRequest;
import com.busgo.dto.TripResponse;
import com.busgo.model.BusType;
import com.busgo.service.TripService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
@Tag(name = "Trips", description = "Search buses, list trips and see the seats of a trip")
public class TripController {

    private final TripService tripService;

    @Operation(summary = "Search buses",
               description = "Finds the trips from a city to another city on a date, with optional filters, "
                       + "sorting and paging. This is the main customer search.")
    @GetMapping("/trips/search")
    public PageResponse<TripResponse> searchTrips(
            @Parameter(description = "Source city name (not case sensitive)", example = "Hyderabad")
            @RequestParam("from") String from,
            @Parameter(description = "Destination city name", example = "Bangalore")
            @RequestParam("to") String to,
            @Parameter(description = "Travel date (yyyy-MM-dd)", example = "2026-12-20")
            @RequestParam("date") @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date,
            @Parameter(description = "true = AC only, false = non-AC only")
            @RequestParam(name = "ac", required = false) Boolean ac,
            @Parameter(description = "SEATER or SLEEPER")
            @RequestParam(name = "type", required = false) BusType type,
            @Parameter(description = "price, departure or arrival")
            @RequestParam(name = "sortBy", defaultValue = "departure") String sortBy,
            @Parameter(description = "asc or desc")
            @RequestParam(name = "order", defaultValue = "asc") String order,
            @Parameter(description = "Page number, starting at 0")
            @RequestParam(name = "page", defaultValue = "0") int page,
            @Parameter(description = "Rows per page (1 to 50)")
            @RequestParam(name = "size", defaultValue = "10") int size) {

        return tripService.searchTrips(from, to, date, ac, type, sortBy, order, page, size);
    }

    @Operation(summary = "List all trips")
    @GetMapping("/trips")
    public List<TripResponse> getAllTrips() {
        return tripService.getAllTrips();
    }

    @Operation(summary = "Get one trip")
    @GetMapping("/trips/{id}")
    public TripResponse getTrip(@PathVariable("id") Long id) {
        return tripService.getTripById(id);
    }

    @Operation(summary = "Seats of a trip",
               description = "Every seat of the bus, marked available or already booked for this trip.")
    @GetMapping("/trips/{id}/seats")
    public List<SeatResponse> getSeatsOfTrip(@PathVariable("id") Long id) {
        return tripService.getSeatsOfTrip(id);
    }

    @Operation(summary = "Trips of one bus", description = "Earliest trip first.")
    @GetMapping("/buses/{busId}/trips")
    public List<TripResponse> getTripsOfBus(@PathVariable("busId") Long busId) {
        return tripService.getTripsByBus(busId);
    }

    @Operation(summary = "Schedule a trip",
               description = "The arrival time is calculated from the route duration. "
                       + "A bus cannot have two overlapping trips.")
    @PostMapping("/trips")
    public ResponseEntity<TripResponse> createTrip(@Valid @RequestBody TripRequest request) {
        TripResponse saved = tripService.createTrip(request);

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(saved.id())
                .toUri();

        return ResponseEntity.created(location).body(saved);   // 201 Created
    }
}
```

**`BusController.java`**

```java
package com.busgo.controller;

import java.net.URI;
import java.util.List;
import java.util.Map;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.dto.PageResponse;
import com.busgo.model.BusType;
import com.busgo.service.BusService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/buses")
@RequiredArgsConstructor
@Tag(name = "Buses", description = "Manage the buses of BusGo")
public class BusController {

    private final BusService busService;

    @Operation(summary = "List buses", description = "Optional filters: operator name (contains), AC, bus type.")
    @GetMapping
    public List<BusResponse> getAllBuses(
            @Parameter(description = "Part of the operator name", example = "srs")
            @RequestParam(name = "operator", required = false) String operator,
            @Parameter(description = "true = AC only, false = non-AC only")
            @RequestParam(name = "ac", required = false) Boolean ac,
            @Parameter(description = "SEATER or SLEEPER")
            @RequestParam(name = "type", required = false) BusType type) {
        return busService.getAllBuses(operator, ac, type);
    }

    @Operation(summary = "List buses page by page")
    @GetMapping("/paged")
    public PageResponse<BusResponse> getBusesPaged(
            @RequestParam(name = "page", defaultValue = "0") int page,
            @RequestParam(name = "size", defaultValue = "5") int size,
            @Parameter(description = "id, busNumber, operatorName, pricePerSeat or totalSeats")
            @RequestParam(name = "sortBy", defaultValue = "id") String sortBy,
            @Parameter(description = "asc or desc")
            @RequestParam(name = "order", defaultValue = "asc") String order) {
        return busService.getBusesPaged(page, size, sortBy, order);
    }

    @Operation(summary = "The 3 cheapest buses")
    @GetMapping("/cheapest")
    public List<BusResponse> getCheapestBuses() {
        return busService.getCheapestBuses();
    }

    @Operation(summary = "Buses in a price range", description = "Both ends are included. Cheapest first.")
    @GetMapping("/price-range")
    public List<BusResponse> getBusesInPriceRange(@RequestParam("min") double min,
                                                  @RequestParam("max") double max) {
        return busService.getBusesInPriceRange(min, max);
    }

    @Operation(summary = "Bus statistics", description = "Number of buses by type and by AC / non-AC.")
    @GetMapping("/stats")
    public Map<String, Long> getStats() {
        return busService.getStats();
    }

    @Operation(summary = "Get one bus")
    @GetMapping("/{id}")
    public BusResponse getBusById(@PathVariable("id") Long id) {
        return busService.getBusById(id);
    }

    @Operation(summary = "Add a bus", description = "The seat layout is created automatically.")
    @PostMapping
    public ResponseEntity<BusResponse> addBus(@Valid @RequestBody BusRequest request) {
        BusResponse saved = busService.addBus(request);

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(saved.id())
                .toUri();

        return ResponseEntity.created(location).body(saved);   // 201 Created
    }

    @Operation(summary = "Update a bus")
    @PutMapping("/{id}")
    public BusResponse updateBus(@PathVariable("id") Long id, @Valid @RequestBody BusRequest request) {
        return busService.updateBus(id, request);
    }

    @Operation(summary = "Delete a bus", description = "Refused (409) when the bus still has trips.")
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteBus(@PathVariable("id") Long id) {
        busService.deleteBus(id);
        return ResponseEntity.noContent().build();             // 204 No Content
    }
}
```

**`RouteController.java`**

```java
package com.busgo.controller;

import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.busgo.dto.RouteRequest;
import com.busgo.dto.RouteResponse;
import com.busgo.service.RouteService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/routes")
@RequiredArgsConstructor
@Tag(name = "Routes", description = "Routes between two cities")
public class RouteController {

    private final RouteService routeService;

    @Operation(summary = "List all routes")
    @GetMapping
    public List<RouteResponse> getAllRoutes() {
        return routeService.getAllRoutes();
    }

    @Operation(summary = "Create a route", description = "Source and destination must be different cities.")
    @PostMapping
    public ResponseEntity<RouteResponse> createRoute(@Valid @RequestBody RouteRequest request) {
        RouteResponse saved = routeService.createRoute(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
}
```

**Small header changes for the remaining controllers** (add the annotations, keep the methods):

```java
@RestController
@RequestMapping("/api/cities")
@RequiredArgsConstructor
@Tag(name = "Cities", description = "Cities where buses start and stop")
public class CityController { ... }
```

```java
@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
@Slf4j
@Tag(name = "System", description = "Welcome message, status and environment information")
public class AppInfoController { ... }
```

```java
@RestController
@RequestMapping("/api")
@Tag(name = "System", description = "Welcome message, status and environment information")
public class HelloController { ... }
```

**Explanation:**

- `@Tag` groups the endpoints in the UI (Bookings, Buses, Routes, Trips, Cities, System).
- `@Operation(summary, description)` is the headline and the explanation of an endpoint.
- `@Parameter(description, example)` documents a single parameter.
- **Class-level `@ApiResponse`** on `BookingController` documents the error responses of **all** its methods, and says their body is our `ApiError` record.
- These annotations do **not change the behaviour** of the API. They only change the documentation.

---

### 5.15 `GlobalExceptionHandler` and `DataInitializer`

Only the annotations changed (see the table in 5.6). The handler methods and the initializer logic stay exactly the same. With `@Slf4j` the code `log.error(...)`, `log.warn(...)` and `log.info(...)` works unchanged.

---

### 5.16 `index.html` (CHANGED): developer tools links

**Path:** `src/main/resources/static/index.html`

Add this card in `<main>` (for example before the API Tester card):

```html
<!-- Day 11: developer tools -->
<div class="card">
    <h2>Developer Tools</h2>
    <p>Documentation and monitoring of the running application.</p>
    <br>
    <a href="/swagger-ui.html" target="_blank"><button>API Docs (Swagger)</button></a>
    <a href="/actuator/health" target="_blank"><button>Health</button></a>
    <a href="/actuator/info" target="_blank"><button>Info</button></a>
    <a href="/actuator/metrics" target="_blank"><button>Metrics</button></a>
</div>
```

---

## 6. How to Run and Test

### 6.1 Check the Lombok refactoring first

Run the app and repeat a few Day 10 requests (`GET /api/buses`, search, a booking). **Everything must behave exactly as before.** If Eclipse shows red errors like `The method getBusNumber() is undefined`, Lombok is not installed in Eclipse (Step 1).

### 6.2 Logging

Call `GET /api/buses` and read the Eclipse console:

```
14:06:01.098 DEBUG [a3f9c2d1] org.hibernate.SQL - select b1_0.id, ... from buses b1_0 where ...
14:06:01.099 TRACE [a3f9c2d1] org.hibernate.orm.jdbc.bind - binding parameter (1:VARCHAR) <- []
14:06:01.112 INFO  [a3f9c2d1] c.b.config.RequestLoggingFilter - GET /api/buses -> 200 (14 ms)
```

Check in Postman → **Headers** tab of the response: `X-Request-Id: a3f9c2d1`. This is the same id as in the console lines.

Now make an error: `GET /api/buses/99`. The JSON contains the id, and the log has the same id:

```json
{
    "timestamp": "2026-12-04T14:08:11.123456",
    "status": 404,
    "error": "Not Found",
    "message": "Bus not found with id 99",
    "path": "/api/buses/99",
    "requestId": "7be10f44"
}
```

```
14:08:11.130 INFO  [7be10f44] c.b.config.RequestLoggingFilter - GET /api/buses/99 -> 404 (6 ms)
```

Make a booking and look for the INFO line from the service:

```
14:10:03.401 INFO  [c41d9a07] c.b.service.BookingService - Booking BGK7M2QX9P created for trip 1 with seats [L1, L2]
14:10:03.405 INFO  [c41d9a07] c.b.config.RequestLoggingFilter - POST /api/bookings -> 201 (38 ms)
```

Open `http://localhost:8080/` in the browser. The static files are **not** logged (we only filter `/api/`), but the API calls the page makes are.

### 6.3 Actuator: health

`GET http://localhost:8080/actuator/health` (dev profile):

```json
{
    "status": "UP",
    "components": {
        "busgo": {
            "status": "UP",
            "details": { "upcomingTrips": 18, "totalBookings": 2 }
        },
        "db": {
            "status": "UP",
            "details": { "database": "MySQL", "validationQuery": "isValid()" }
        },
        "diskSpace": { "status": "UP", "details": { "total": 499963170816, "free": 285433761792, "threshold": 10485760, "path": "D:\\workspace\\busgo\\.", "exists": true } },
        "ping": { "status": "UP" }
    }
}
```

(A few extra components, for example `ssl`, may appear depending on your Spring Boot version.)

**Try this:** stop the MySQL service and call the URL again. `db` becomes `DOWN`, the **overall status becomes `DOWN`** and the HTTP status code is **503**. Load balancers use exactly this to stop sending customers to a broken server. Start MySQL again.

### 6.4 Actuator: info, metrics, loggers, mappings

**`GET /actuator/info`**

```json
{
    "app": {
        "name": "BusGo",
        "description": "Bus Ticket Booking System",
        "version": "0.0.11"
    },
    "java": {
        "version": "17.0.x",
        "vendor": { "name": "..." }
    }
}
```

**`GET /actuator/metrics`** gives the list of metric names (`jvm.memory.used`, `http.server.requests`, `process.cpu.usage`, ... and **our own `busgo.bookings.created`**).

**Our business metric.** Make 2 successful bookings and 1 conflict (book a taken seat), then:

`GET /actuator/metrics/busgo.bookings.created`

```json
{
    "name": "busgo.bookings.created",
    "description": "Number of bookings created successfully",
    "measurements": [ { "statistic": "COUNT", "value": 2.0 } ],
    "availableTags": []
}
```

`GET /actuator/metrics/busgo.bookings.conflicts` shows `COUNT: 1.0`.

**HTTP metrics:** `GET /actuator/metrics/http.server.requests` shows `COUNT`, `TOTAL_TIME` and `MAX` for all requests. Narrow it down with a tag: `/actuator/metrics/http.server.requests?tag=uri:/api/buses&tag=status:200`.

**Change the log level while the app runs:**

1. `GET /actuator/loggers/com.busgo` → `{"configuredLevel":"DEBUG","effectiveLevel":"DEBUG"}`
2. `POST /actuator/loggers/com.busgo` with the JSON body `{"configuredLevel": "WARN"}` → **204 No Content**
3. Call `GET /api/buses` again. The `INFO` lines from our package **disappear** from the console. **No restart was needed.**
4. Set it back with `{"configuredLevel": "DEBUG"}`. (This is how teams turn on detailed logging on a live server to investigate a problem, and then turn it off again.)

**`GET /actuator/mappings`**: a big JSON with every URL of the application and the Java method behind it (look for `/api/trips/search`).

### 6.5 Swagger UI

Open **`http://localhost:8080/swagger-ui.html`** (it redirects to `/swagger-ui/index.html`).

You should see:

- The title **BusGo API 0.0.11** with the description and contact
- Groups: **Bookings, Buses, Cities, Routes, System, Trips**
- Every endpoint with its summary

**Try it:**

1. Open **Trips → GET /api/trips/search**. Click **Try it out**. The fields show the examples. Enter a date that has trips and click **Execute**. See the **curl command**, the **request URL**, the **response body** and the **response time**.
2. Open **Bookings → POST /api/bookings**. Click **Try it out**. The request body is **pre-filled** with the example values from `@Schema`. Change the `tripId` and the seat numbers, and **Execute**. Execute a second time and read the **409** response.
3. Scroll to **Schemas** at the bottom: every DTO is documented with the examples and the constraints (`maxLength`, `minimum`, `required`, ...). These come from our **validation annotations**.
4. Open **`http://localhost:8080/v3/api-docs`**: this is the raw OpenAPI JSON that Swagger UI reads.

### 6.6 Import the whole API into Postman

1. In Postman click **Import**.
2. Choose **Link** and enter `http://localhost:8080/v3/api-docs`.
3. Choose to import it as a **Postman collection**.
4. Postman creates a collection named **BusGo API** with **all the requests**, grouped by tag, with example bodies. (This completes the "Postman collection" task that we started on Day 4.)

### 6.7 Production profile

Run with `-Dspring.profiles.active=prod` (plus the `DB_USERNAME` and `DB_PASSWORD` environment variables, see Day 5). Check:

- The file **`logs/busgo.log`** is created in the project folder and receives the log lines
- `http://localhost:9090/swagger-ui.html` → **404** (Swagger is off)
- `http://localhost:9090/actuator/health` → only `{"status":"UP"}` (no details)
- `http://localhost:9090/actuator/metrics` → **404** (not exposed)

---

## 7. Live Demos for the Class

### Demo 1: Count the lines

Open `Bus.java` before (from Day 10) and after Lombok. Show the line count and the **Outline** view in Eclipse: the methods `getBusNumber()`, `setBusNumber()` and so on **still appear**, because Lombok generated them. Then open the compiled `target/classes/com/busgo/model/Bus.class` in Eclipse (or use `javap -p Bus.class`) to prove the methods exist in the bytecode.

### Demo 2: `@Data` on an entity (the trap)

1. Temporarily replace `@Getter @Setter` on `Bus` with `@Data`. Save and restart.
2. Call `GET /api/buses/1` and `POST /api/bookings`. You may see `LazyInitializationException` or a `StackOverflowError` in the log. The generated `hashCode()`/`toString()` walk into the lazy `seats`.
3. Put `@Getter @Setter` back. Lesson: **never `@Data` on entities.**

### Demo 3: Follow one request through the log

1. Make a booking in Swagger UI.
2. Copy the `X-Request-Id` from the response header.
3. In the console use **Ctrl + F** to search for that id. Show every line of that single request: the SQL, the service log and the final `POST ... -> 201 (xx ms)`.
4. Send two requests at the same moment (use the race snippet from Day 10) and show how the ids **separate the two conversations**.

### Demo 4: Parameter values in the SQL

Call the search endpoint. In the console find the `TRACE ... binding parameter (1:VARCHAR) <- [Hyderabad]` lines. Ask: *"When a query returns the wrong rows, how does this help?"*

### Demo 5: Change the log level live (Actuator)

Follow the steps in 6.4. Students see the log output change **without a restart**.

### Demo 6: A health check can save a company

Stop MySQL, call `/actuator/health` (503, `DOWN`), start MySQL, call again (`UP`). Explain how Kubernetes, load balancers and monitoring systems call this URL every few seconds.

### Demo 7: Documentation that updates itself

1. In `BookingController`, change the `summary` text of `createBooking`. Save (DevTools restarts the app).
2. Refresh Swagger UI. The text has changed. **No document was edited by hand.**
3. Remove `@Valid` temporarily: the generated schema still shows the constraints (they come from the annotations on the DTO), but the API stops enforcing them. Put it back and discuss why documentation and behaviour should always come from the same source.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `The method getName() is undefined for the type City` (red in Eclipse, but Maven works) | Lombok is not installed in Eclipse | Step 1: run `java -jar lombok.jar`, select Eclipse, install, **restart Eclipse**, then Maven → Update Project and Project → Clean |
| `log cannot be resolved` | Same cause, or `@Slf4j` import missing (`lombok.extern.slf4j.Slf4j`) | Install Lombok, check the import |
| Lombok works in Eclipse but `mvn package` fails (or the other way round) | Annotation processing off, or the Lombok dependency missing | Check the pom, **Project → Properties → Java Compiler → Annotation Processing** is enabled |
| `StackOverflowError` or `LazyInitializationException` from `toString()`/`hashCode()` | `@Data` (or `@ToString`) on an entity with relationships | Use `@Getter @Setter @NoArgsConstructor` and `@ToString(onlyExplicitlyIncluded = true)` |
| `NullPointerException` on an injected field | A non-`final` field with `@RequiredArgsConstructor` was not injected | Make the dependency `final` |
| `Could not resolve placeholder` after `@RequiredArgsConstructor` on `BookingService` | The `@Value` constructor parameter was lost | Keep the hand-written constructor in `BookingService` |
| `/swagger-ui.html` returns 404 | springdoc missing, or an incompatible version, or the prod profile (disabled) | Check the dependency and the active profile. Try `/swagger-ui/index.html` |
| `NoSuchMethodError` / `NoClassDefFoundError` at startup, mentioning `springdoc` or `swagger` | springdoc version does not match your Spring Boot version | Pick the springdoc 2.8.x version that matches your Boot version (see the compatibility table on the springdoc website) |
| Swagger shows no endpoints | Controllers not found, or `springdoc.paths-to-match` set to something else | Check the packages and the properties |
| `/actuator/metrics` returns 404 | The endpoint is not exposed | Check `management.endpoints.web.exposure.include` in the **active profile** and restart |
| `/actuator/health` shows only `{"status":"UP"}` | `show-details` is `never` (prod, or the dev property is missing) | Set `management.endpoint.health.show-details=always` in dev |
| `/actuator/info` returns `{}` | `management.info.env.enabled=true` is missing | Add it (and the `info.app.*` properties) |
| Our `busgo` component is missing from health | The class is not a bean, or it is outside `com.busgo` | Add `@Component`, check the package |
| No `requestId` in the log (`no-req`) | The call is not under `/api/`, or it runs at startup / in another thread | Expected. Check the URL starts with `/api/` |
| SQL logged twice | `spring.jpa.show-sql=true` and `org.hibernate.SQL=DEBUG` are both on | Keep only the logger version (`show-sql=false`) |
| No parameter values in the log | `org.hibernate.orm.jdbc.bind` is not at `TRACE` (or an older Hibernate) | Set the level in `application-dev.properties` |
| `logs/busgo.log` is missing | The file is only configured in the **prod** profile | Run with the prod profile. The path is relative to the working directory |
| Compile error in `ApiError.of(...)` after the change | A call still uses the old 6-argument record constructor | Use the static `of(...)` methods |
| `MeterRegistry` bean not found | Actuator dependency missing | Add `spring-boot-starter-actuator` and update the Maven project |

---

## 9. Recap

- **Lombok** generates boilerplate at compile time: `@Getter`, `@Setter`, `@NoArgsConstructor`, `@RequiredArgsConstructor`, `@Slf4j`. On **entities**: no `@Data`; keep `toString()` to simple fields. It needs an **Eclipse plugin**.
- `@RequiredArgsConstructor` + `final` fields is the shortest constructor injection. Records need no Lombok.
- **Logging**: SLF4J is the interface, Logback is the engine. Use levels properly (`ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`), use `{}` placeholders, and never log secrets or personal data.
- **MDC** + a **filter** give each request an id that appears in the log lines, the response header and the error JSON.
- Configure logging with properties: levels per package, a pattern, a log file with rotation, the SQL and its parameters.
- **Actuator** exposes health, info, metrics, loggers and mappings. **Expose only what you need**, and nothing sensitive in production.
- A **custom `HealthIndicator`** reports the health of our own business (upcoming trips, bookings). **Micrometer counters** measure business events.
- **springdoc-openapi** generates **OpenAPI JSON** and **Swagger UI** from the code. `@Tag`, `@Operation`, `@Parameter`, `@Schema` and `@ApiResponse` make it clear. The documentation is always in line with the code, and can be imported into Postman.
- Switch **Swagger off in production**.
- The behaviour of BusGo did **not change** today. It is now shorter, observable and documented.

---

## 10. Interview Questions

1. What is Lombok? How does it work (at compile time or at runtime)?
2. What is the difference between `@RequiredArgsConstructor`, `@AllArgsConstructor` and `@NoArgsConstructor`?
3. Why should you not use `@Data` on a JPA entity?
4. What is SLF4J? What is the relationship between SLF4J and Logback?
5. Name the log levels in order. When do you use `WARN`, and when `ERROR`?
6. Why do we write `log.info("Booking {} created", pnr)` instead of string concatenation?
7. What is MDC? How did we use it for a request id?
8. What is a servlet filter? What is `OncePerRequestFilter`?
9. What is Spring Boot Actuator? Which endpoints do you know?
10. Which Actuator endpoints would you expose in production and why?
11. How do you create a custom health indicator? How do you create a custom metric?
12. What is Micrometer? What is the difference between a counter and a gauge?
13. What are OpenAPI, Swagger UI and springdoc-openapi? How are they different?
14. Why should Swagger UI be disabled in production?
15. What do `@Tag`, `@Operation`, `@Parameter` and `@Schema` do?
16. Why is generated documentation better than a document written by hand?

---

## 11. Homework

1. **Finish the Lombok refactoring.** Apply `@RequiredArgsConstructor` / `@Slf4j` to every class in the table in 5.6, and check that the app runs and all Day 10 requests still work.
2. **Document the responses.** Add `@Schema(description, example)` to `BusResponse`, `TripResponse` and `BookingResponse`. Check the **Schemas** section in Swagger UI.
3. **More annotations.** Add `@ApiResponse` for the 404 and 409 cases to `BusController` and `TripController` (like we did on `BookingController`).
4. **Gauge metric.** Register a `Gauge` named `busgo.trips.upcoming` that reports the number of upcoming trips (`Gauge.builder("busgo.trips.upcoming", () -> tripRepository.countByDepartureTimeAfter(LocalDateTime.now())).register(meterRegistry)`). View it in `/actuator/metrics`. What is the difference between a gauge and our counters?
5. **Info contributor.** Create a bean that implements `InfoContributor` and adds `stats` (number of buses and cities) to `/actuator/info`.
6. **Log to a file in dev.** Add `logging.file.name=logs/busgo-dev.log` to the dev profile, make 20 requests, and open the file. Add `logs/` to a `.gitignore` file and explain why log files must not go to GitHub.
7. **Slow request warning.** In `RequestLoggingFilter`, log at `WARN` (instead of `INFO`) when a request takes longer than 500 ms.
8. **Mask personal data.** In `BookingService`, log the phone number with the middle digits hidden (for example `98****3210`). Write a small helper method.
9. **Export the collection.** Import `/v3/api-docs` into Postman, add tests for the status codes, and export the collection as `BusGo.postman_collection.json`.
10. **Challenge: `@Builder`.** Put Lombok's `@Builder` on the `BookingResponse` record and use `BookingResponse.builder()...build()` in `BookingMapper` instead of the 17-argument constructor. Why is the builder easier to read?
11. **Challenge: group the API docs.** Research `GroupedOpenApi` and create two groups in Swagger UI: **Customer API** (`/api/trips/**`, `/api/bookings/**`, `/api/cities/**`) and **Admin API** (`/api/buses/**`, `/api/routes/**`).
