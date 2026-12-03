# Day 9: Bean Validation, Custom Exceptions and Global Error Handling

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, MySQL Workbench | **Builds on:** Day 8 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand why an API must **never trust client input**
- Validate request bodies with **Bean Validation** annotations (`@NotBlank`, `@Min`, `@Future`, `@Pattern`, ...)
- Create **custom exceptions** for business problems (not found, conflict, invalid request)
- Build **one global exception handler** (`@RestControllerAdvice`) so that **every error in BusGo has the same JSON format**
- Add real **business rules**: no trips in the past, source ≠ destination, no overlapping trips for one bus, no deleting a bus that has trips

### Output students will see

| Request | Before today | After today |
|---|---|---|
| `POST /api/buses` with `{}` | Manual checks, or a 500 from the database | **400** with a list of every wrong field |
| `POST /api/buses` with `"totalSeats": 5, "pricePerSeat": -100` | Saved! | **400** with friendly messages |
| `POST /api/trips` with a past departure time | Saved! | **400** `Departure time must be in the future` |
| Search with `from=Hyderabad&to=Hyderabad` | Empty result | **400** `Source and destination must be different` |
| `DELETE /api/buses/1` (bus with trips) | **500** foreign key error | **409** `Bus cannot be deleted because it still has scheduled trips` |
| `GET /api/buses/99`, `GET /api/buses/abc`, wrong method, bad JSON | Different formats | **One format** for all |
| Forms in `buses.html` | Raw error | Field messages shown in a red bar |

**The single error format (every error looks like this):**

```json
{
    "timestamp": "2026-12-03T10:15:30.123456",
    "status": 404,
    "error": "Not Found",
    "message": "Bus not found with id 99",
    "path": "/api/buses/99"
}
```

---

## 2. Concept Explanation

### 2.1 The problem: never trust the client

Anyone can call our API with Postman, a script, or a mobile app that has a bug. Today BusGo accepts this:

```json
{ "busNumber": "abc", "operatorName": "", "busType": "SLEEPER", "ac": true, "totalSeats": 5, "pricePerSeat": -100 }
```

A bus with a negative price and 5 seats is saved. A missing `busType` causes a **500 error** from MySQL. Our controller has scattered `if` checks and different error shapes. We need:

1. **Validation**: reject wrong data early, with a clear message.
2. **Consistent errors**: the same JSON structure and the right HTTP status every time.
3. **No internal details** in errors (never show a stack trace or SQL to a customer).

### 2.2 Three layers of defence

```
 Client request
      |
      v
 1) FORMAT validation        DTO annotations (@NotBlank, @Min, @Future ...)    -> 400
      |
      v
 2) BUSINESS-RULE validation Service code (no past dates, no overlaps ...)     -> 400 / 404 / 409
      |
      v
 3) DATABASE constraints     NOT NULL, UNIQUE, FOREIGN KEY (last safety net)   -> 409
```

Each layer catches different problems. The database is the **last** line of defence, never the first.

### 2.3 Bean Validation (Jakarta Validation)

Bean Validation is a standard: we put **annotations on fields**, and a validator (Hibernate Validator) checks them.

We need the starter (it is **not** part of `spring-boot-starter-web`):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

**Common annotations** (package `jakarta.validation.constraints`):

| Annotation | Checks | Works on |
|---|---|---|
| `@NotNull` | Value is not null | Any type |
| `@NotBlank` | Not null and not only spaces | **String only** |
| `@NotEmpty` | Not null and not empty | String, collections |
| `@Size(min, max)` | Length of a text or collection | String, collections |
| `@Min`, `@Max` | Number range | Numbers |
| `@Positive`, `@PositiveOrZero` | `> 0`, `>= 0` | Numbers |
| `@DecimalMin`, `@DecimalMax` | Decimal limits | Numbers |
| `@Pattern(regexp)` | Matches a regular expression | String |
| `@Email` | Looks like an email | String |
| `@Future`, `@FutureOrPresent` | Date/time after now | Dates |
| `@Past`, `@PastOrPresent` | Date/time before now | Dates |

Each annotation has a `message` attribute for our own friendly text.

> **Important:** except for `@NotNull`, `@NotBlank` and `@NotEmpty`, **a `null` value is considered valid.** So `@Min(10)` on a missing field passes. Add `@NotNull` to require the field.

### 2.4 Validation on records

For a Java **record**, put the annotations in front of each component:

```java
public record BusRequest(
        @NotBlank(message = "Operator name is required")
        String operatorName,
        ...
```

Then add **`@Valid`** in front of `@RequestBody` in the controller. That is the switch that triggers the check:

```java
public ResponseEntity<BusResponse> addBus(@Valid @RequestBody BusRequest request)
```

If the data is wrong, Spring throws `MethodArgumentNotValidException` **before our controller method even runs**.

### 2.5 Wrapper types vs primitives

| Type | Missing in JSON becomes | Can `@NotNull` detect it? |
|---|---|---|
| `int totalSeats` | `0` (silently!) | **No** (it is never null) |
| `Integer totalSeats` | `null` | **Yes** |

So in request DTOs we use **wrapper types** (`Integer`, `Double`, `Boolean`) for required numbers and flags. That is why today's `BusRequest` changes from `boolean ac` to `Boolean ac`, and so on. (The mapper still compiles, thanks to Java's auto-unboxing.)

### 2.6 Custom exceptions

When something goes wrong **inside a service**, we throw an exception that names the problem:

| Exception | Meaning | HTTP status |
|---|---|---|
| `ResourceNotFoundException` | The bus/trip/route does not exist | **404 Not Found** |
| `InvalidRequestException` | The request breaks a business rule (past date, same city) | **400 Bad Request** |
| `ConflictException` | The request conflicts with existing data (duplicate, still in use) | **409 Conflict** |

```java
public class ResourceNotFoundException extends RuntimeException { ... }
```

They extend `RuntimeException` (**unchecked**), so we do not need `throws` on every method. Also, Spring's transactions roll back automatically on runtime exceptions.

> **Day 7 used `ResponseStatusException` as a shortcut.** Today we replace it with our own exceptions and one handler, so the status codes and the JSON shape are defined in **one place**.

### 2.7 `@RestControllerAdvice`: one handler for all controllers

```
Controller / Service
      |  throws ResourceNotFoundException
      v
DispatcherServlet looks for a matching @ExceptionHandler
      v
GlobalExceptionHandler.handleNotFound(...)     (class marked @RestControllerAdvice)
      v
ApiError JSON + HTTP 404
```

- `@RestControllerAdvice` = "advice for **all** controllers" + JSON responses.
- Each `@ExceptionHandler(SomeException.class)` method handles one exception type.
- Spring picks the **most specific** handler. A handler for `Exception.class` is the **catch-all** for anything unexpected.
- Controllers become **clean**: no `try/catch`, no `ResponseEntity<?>` juggling, no `if (notFound) return 404`.

### 2.8 Which exceptions does Spring itself throw?

Besides our own, the handler must also translate Spring's exceptions, otherwise the catch-all would wrongly answer **500** for them:

| Exception (thrown by Spring) | When | Our status |
|---|---|---|
| `MethodArgumentNotValidException` | `@Valid` body failed | 400 (with field errors) |
| `HttpMessageNotReadableException` | Bad JSON, wrong type, unknown enum value | 400 |
| `MethodArgumentTypeMismatchException` | `/api/buses/abc` (text instead of a number) | 400 |
| `MissingServletRequestParameterException` | A required `?param` is missing | 400 |
| `HttpRequestMethodNotSupportedException` | `DELETE /api/buses` | 405 |
| `HttpMediaTypeNotSupportedException` | Body is not JSON | 415 |
| `NoResourceFoundException` | Unknown URL | 404 |
| `DataIntegrityViolationException` | Database rule broken (unique, foreign key) | 409 |
| Anything else (`Exception`) | A bug in our code | 500 (generic message, full details only in the log) |

### 2.9 What a good error response contains

| Field | Purpose |
|---|---|
| `timestamp` | When it happened |
| `status` | The HTTP status number (400, 404, ...) |
| `error` | The standard text of the status ("Not Found") |
| `message` | A **human-friendly** explanation |
| `path` | The URL that was called |
| `fieldErrors` | **Only for validation errors**: a list of `{field, message}` |

`@JsonInclude(JsonInclude.Include.NON_NULL)` on the record hides `fieldErrors` when it is `null`.

### 2.10 Security rule for error messages

- **Never** return stack traces, SQL, class names or table names to the client.
- For unexpected errors, return a **generic** message ("Something went wrong on our side") and write the **real details to the log**.
- Because our handler now controls every message, we **remove** the `server.error.include-message=always` line that we added on Day 7.

### 2.11 New business rules (this is where services get smart)

| Rule | Where | Exception |
|---|---|---|
| Departure time must be in the future | `TripRequest` (`@Future`) | validation 400 |
| Source and destination must be different (search and route) | Service | `InvalidRequestException` |
| Travel date cannot be in the past (search) | Service | `InvalidRequestException` |
| A bus cannot have two **overlapping** trips | Service + query | `ConflictException` |
| A bus with trips cannot be deleted | Service | `ConflictException` |
| A bus number cannot be changed to one that another bus uses | Service | `ConflictException` |

**Overlap check:** two trips of the same bus overlap when
`existing.departure < new.arrival` **and** `existing.arrival > new.departure`.

---

## 3. Step-by-Step

1. Add `spring-boot-starter-validation` to `pom.xml` and **Maven → Update Project**.
2. Create the package `com.busgo.exception` with the three exceptions and `GlobalExceptionHandler`.
3. Create the `ApiError` record in `dto`.
4. Add validation annotations to `BusRequest`, `RouteRequest`, `TripRequest`.
5. Update the repositories (new `exists...` methods).
6. Replace `PagingUtils`, `BusService`, `RouteService`, `TripService` (they now throw our exceptions).
7. Replace `BusController`, and add `@Valid` in `RouteController` and `TripController`.
8. Update `application.properties`, and the `showError` function in `buses.html` and `trips.html`.
9. Run and test **every error case** in Postman.

---

## 4. Project Structure (after Day 9)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 8.

```
busgo
├── pom.xml                                               [CHANGED]  + validation starter
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java
    │   │           ├── config
    │   │           │   └── DataInitializer.java
    │   │           ├── controller
    │   │           │   ├── HelloController.java
    │   │           │   ├── AppInfoController.java
    │   │           │   ├── CityController.java
    │   │           │   ├── BusController.java             [CHANGED]  clean, uses @Valid
    │   │           │   ├── RouteController.java           [CHANGED]  @Valid
    │   │           │   └── TripController.java            [CHANGED]  @Valid
    │   │           ├── dto
    │   │           │   ├── BusRequest.java                [CHANGED]  validation + wrapper types
    │   │           │   ├── BusResponse.java
    │   │           │   ├── RouteRequest.java              [CHANGED]  validation
    │   │           │   ├── RouteResponse.java
    │   │           │   ├── TripRequest.java               [CHANGED]  validation
    │   │           │   ├── TripResponse.java
    │   │           │   ├── SeatResponse.java
    │   │           │   ├── PageResponse.java
    │   │           │   └── ApiError.java                  [NEW]  the one error format
    │   │           ├── exception
    │   │           │   ├── ResourceNotFoundException.java [NEW]  -> 404
    │   │           │   ├── InvalidRequestException.java   [NEW]  -> 400
    │   │           │   ├── ConflictException.java         [NEW]  -> 409
    │   │           │   └── GlobalExceptionHandler.java    [NEW]  @RestControllerAdvice
    │   │           ├── mapper
    │   │           │   ├── BusMapper.java
    │   │           │   ├── RouteMapper.java
    │   │           │   └── TripMapper.java
    │   │           ├── service
    │   │           │   ├── CityService.java
    │   │           │   ├── BusService.java                [CHANGED]  throws our exceptions
    │   │           │   ├── SeatLayoutService.java
    │   │           │   ├── RouteService.java              [CHANGED]
    │   │           │   └── TripService.java               [CHANGED]  + overlap rule, date rules
    │   │           ├── repository
    │   │           │   ├── CityRepository.java
    │   │           │   ├── BusRepository.java             [CHANGED]  + existsByBusNumberIgnoreCaseAndIdNot
    │   │           │   ├── SeatRepository.java
    │   │           │   ├── RouteRepository.java
    │   │           │   └── TripRepository.java            [CHANGED]  + existsByBusId, overlap query
    │   │           ├── model
    │   │           │   └── (unchanged)
    │   │           └── util
    │   │               ├── TimeUtils.java
    │   │               └── PagingUtils.java               [CHANGED]  throws InvalidRequestException
    │   └── resources
    │       ├── application.properties                     [CHANGED]
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           ├── index.html
    │           ├── buses.html                             [CHANGED]  shows field errors
    │           ├── trips.html                             [CHANGED]  shows field errors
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
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

Then right-click the project → **Maven → Update Project** (Alt + F5).

---

### 5.2 Custom exceptions (NEW)

**Path:** `src/main/java/com/busgo/exception/ResourceNotFoundException.java`

```java
package com.busgo.exception;

// Thrown when a bus, trip, route or city does not exist  ->  HTTP 404
public class ResourceNotFoundException extends RuntimeException {

    public ResourceNotFoundException(String resource, Long id) {
        super(resource + " not found with id " + id);
    }
}
```

**Path:** `src/main/java/com/busgo/exception/InvalidRequestException.java`

```java
package com.busgo.exception;

// Thrown when a request breaks a business rule  ->  HTTP 400
public class InvalidRequestException extends RuntimeException {

    public InvalidRequestException(String message) {
        super(message);
    }
}
```

**Path:** `src/main/java/com/busgo/exception/ConflictException.java`

```java
package com.busgo.exception;

// Thrown when the request conflicts with existing data  ->  HTTP 409
public class ConflictException extends RuntimeException {

    public ConflictException(String message) {
        super(message);
    }
}
```

**Explanation:**

- Each exception carries **one message**, which the handler turns into the JSON `message`.
- `ResourceNotFoundException` builds its message from a name and an id: `"Bus not found with id 99"`.
- The class name tells **what went wrong**. The handler decides **which HTTP status** it becomes.

---

### 5.3 `ApiError.java` (NEW): the single error format

**Path:** `src/main/java/com/busgo/dto/ApiError.java`

```java
package com.busgo.dto;

import java.time.LocalDateTime;
import java.util.List;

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
        List<FieldValidationError> fieldErrors) {

    // One wrong field: which field and what is wrong with it
    public record FieldValidationError(String field, String message) {
    }

    // Normal errors (no field list)
    public static ApiError of(HttpStatus status, String message, String path) {
        return new ApiError(LocalDateTime.now(), status.value(), status.getReasonPhrase(),
                message, path, null);
    }

    // Validation errors (with the list of wrong fields)
    public static ApiError of(HttpStatus status, String message, String path,
                              List<FieldValidationError> fieldErrors) {
        return new ApiError(LocalDateTime.now(), status.value(), status.getReasonPhrase(),
                message, path, fieldErrors);
    }
}
```

**Explanation:**

- One record describes **every** error our API can return.
- `@JsonInclude(NON_NULL)`: for ordinary errors `fieldErrors` is `null`, so it does not appear in the JSON.
- A record can contain another record (`FieldValidationError`).
- The two static `of(...)` methods keep the handler code short.

---

### 5.4 `GlobalExceptionHandler.java` (NEW)

**Path:** `src/main/java/com/busgo/exception/GlobalExceptionHandler.java`

```java
package com.busgo.exception;

import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.HttpMediaTypeNotSupportedException;
import org.springframework.web.HttpRequestMethodNotSupportedException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.servlet.resource.NoResourceFoundException;

import com.busgo.dto.ApiError;
import com.busgo.dto.ApiError.FieldValidationError;

import jakarta.servlet.http.HttpServletRequest;

@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // ---------- Our own exceptions ----------

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(ResourceNotFoundException ex, HttpServletRequest request) {
        return build(HttpStatus.NOT_FOUND, ex.getMessage(), request);
    }

    @ExceptionHandler(InvalidRequestException.class)
    public ResponseEntity<ApiError> handleInvalidRequest(InvalidRequestException ex, HttpServletRequest request) {
        return build(HttpStatus.BAD_REQUEST, ex.getMessage(), request);
    }

    @ExceptionHandler(ConflictException.class)
    public ResponseEntity<ApiError> handleConflict(ConflictException ex, HttpServletRequest request) {
        return build(HttpStatus.CONFLICT, ex.getMessage(), request);
    }

    // ---------- Bean Validation (@Valid on a request body failed) ----------

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex, HttpServletRequest request) {
        List<FieldValidationError> fieldErrors = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(fe -> new FieldValidationError(fe.getField(), fe.getDefaultMessage()))
                .sorted(Comparator.comparing(FieldValidationError::field))
                .toList();

        ApiError body = ApiError.of(HttpStatus.BAD_REQUEST,
                "Validation failed for " + fieldErrors.size() + " error(s)",
                request.getRequestURI(), fieldErrors);
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(body);
    }

    // ---------- Problems with the request itself (thrown by Spring) ----------

    // Broken JSON, a text where a number is expected, an unknown enum value ...
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ApiError> handleUnreadableBody(HttpMessageNotReadableException ex, HttpServletRequest request) {
        log.debug("Unreadable request body: {}", ex.getMessage());
        return build(HttpStatus.BAD_REQUEST,
                "Request body is missing, malformed or contains an invalid value "
                        + "(for example an unknown busType). Please check the JSON.", request);
    }

    // /api/buses/abc  or  ?type=FLYING
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ApiError> handleTypeMismatch(MethodArgumentTypeMismatchException ex, HttpServletRequest request) {
        Class<?> required = ex.getRequiredType();
        String message;
        if (required != null && required.isEnum()) {
            message = "Parameter '" + ex.getName() + "' must be one of " + Arrays.toString(required.getEnumConstants());
        } else {
            String typeName = (required != null) ? required.getSimpleName() : "a valid value";
            message = "Parameter '" + ex.getName() + "' must be of type " + typeName;
        }
        return build(HttpStatus.BAD_REQUEST, message, request);
    }

    @ExceptionHandler(MissingServletRequestParameterException.class)
    public ResponseEntity<ApiError> handleMissingParameter(MissingServletRequestParameterException ex, HttpServletRequest request) {
        return build(HttpStatus.BAD_REQUEST,
                "Required parameter '" + ex.getParameterName() + "' is missing", request);
    }

    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public ResponseEntity<ApiError> handleMethodNotSupported(HttpRequestMethodNotSupportedException ex, HttpServletRequest request) {
        return build(HttpStatus.METHOD_NOT_ALLOWED,
                "Request method '" + ex.getMethod() + "' is not supported for this URL", request);
    }

    @ExceptionHandler(HttpMediaTypeNotSupportedException.class)
    public ResponseEntity<ApiError> handleMediaTypeNotSupported(HttpMediaTypeNotSupportedException ex, HttpServletRequest request) {
        return build(HttpStatus.UNSUPPORTED_MEDIA_TYPE,
                "Unsupported content type. Please send JSON with the header Content-Type: application/json", request);
    }

    @ExceptionHandler(NoResourceFoundException.class)
    public ResponseEntity<ApiError> handleNoResource(NoResourceFoundException ex, HttpServletRequest request) {
        return build(HttpStatus.NOT_FOUND, "No endpoint or file found for this URL", request);
    }

    // ---------- Database safety net ----------

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiError> handleDataIntegrity(DataIntegrityViolationException ex, HttpServletRequest request) {
        log.warn("Data integrity violation on {} {}: {}", request.getMethod(), request.getRequestURI(),
                ex.getMostSpecificCause().getMessage());
        return build(HttpStatus.CONFLICT,
                "The request conflicts with existing data "
                        + "(for example a duplicate value, or a record that is still in use)", request);
    }

    // ---------- Catch-all: anything unexpected (a bug) ----------

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleUnexpected(Exception ex, HttpServletRequest request) {
        // The full details go to the LOG only, never to the client
        log.error("Unexpected error on {} {}", request.getMethod(), request.getRequestURI(), ex);
        return build(HttpStatus.INTERNAL_SERVER_ERROR,
                "Something went wrong on our side. Please try again later.", request);
    }

    // ---------- helper ----------

    private ResponseEntity<ApiError> build(HttpStatus status, String message, HttpServletRequest request) {
        return ResponseEntity.status(status).body(ApiError.of(status, message, request.getRequestURI()));
    }
}
```

**Explanation (go through it in groups):**

- `@RestControllerAdvice`: Spring applies this class to **all controllers**.
- **Our exceptions:** each handler turns the exception message into an `ApiError` with the right status.
- **`handleValidation`:** `ex.getBindingResult().getFieldErrors()` gives every wrong field with its message. We sort them by field name so the output is always in the same order.
- **Spring's exceptions:** without these handlers, the catch-all below would answer **500** for a simple wrong URL or wrong HTTP method. A client mistake must never look like a server bug.
- **`handleTypeMismatch`:** for an enum parameter it lists the allowed values (`[SEATER, SLEEPER]`), which is very helpful to an API user.
- **`DataIntegrityViolationException`:** the **safety net** for rules that only the database knows (unique, foreign key). The technical cause goes to the log, and the client gets a generic message.
- **`Exception.class`:** the **catch-all**. We log the whole stack trace (`log.error(..., ex)`) and return a generic message. **Customers must never see our internals.**
- Spring chooses the **most specific** handler for each exception, so `Exception.class` is only used when nothing else matches.
- `HttpServletRequest` gives us the URL (`getRequestURI()`) for the `path` field.

---

### 5.5 Request DTOs with validation (CHANGED)

**Path:** `src/main/java/com/busgo/dto/BusRequest.java`

```java
package com.busgo.dto;

import com.busgo.model.BusType;

import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;

public record BusRequest(

        @NotBlank(message = "Bus number is required")
        @Size(max = 20, message = "Bus number can have at most 20 characters")
        @Pattern(regexp = "^[A-Z]{2}\\d{2}[A-Z]{1,2}\\d{4}$",
                 message = "Bus number must look like TS09AB1234 (capital letters)")
        String busNumber,

        @NotBlank(message = "Operator name is required")
        @Size(max = 100, message = "Operator name can have at most 100 characters")
        String operatorName,

        @NotNull(message = "Bus type is required (SEATER or SLEEPER)")
        BusType busType,

        @NotNull(message = "ac is required (true or false)")
        Boolean ac,

        @NotNull(message = "Total seats is required")
        @Min(value = 10, message = "A bus needs at least 10 seats")
        @Max(value = 60, message = "A bus can have at most 60 seats")
        Integer totalSeats,

        @NotNull(message = "Price per seat is required")
        @Positive(message = "Price per seat must be greater than 0")
        Double pricePerSeat) {
}
```

**Path:** `src/main/java/com/busgo/dto/RouteRequest.java`

```java
package com.busgo.dto;

import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

public record RouteRequest(

        @NotNull(message = "sourceCityId is required")
        Long sourceCityId,

        @NotNull(message = "destinationCityId is required")
        Long destinationCityId,

        @NotNull(message = "distanceKm is required")
        @Positive(message = "distanceKm must be greater than 0")
        Integer distanceKm,

        @NotNull(message = "durationMinutes is required")
        @Positive(message = "durationMinutes must be greater than 0")
        Integer durationMinutes) {
}
```

**Path:** `src/main/java/com/busgo/dto/TripRequest.java`

```java
package com.busgo.dto;

import java.time.LocalDateTime;

import jakarta.validation.constraints.Future;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.PositiveOrZero;

public record TripRequest(

        @NotNull(message = "busId is required")
        Long busId,

        @NotNull(message = "routeId is required")
        Long routeId,

        @NotNull(message = "Departure time is required")
        @Future(message = "Departure time must be in the future")
        LocalDateTime departureTime,

        // Optional: leave it out (or send 0) to use the bus's base price
        @PositiveOrZero(message = "Fare cannot be negative")
        Double fare) {
}
```

**Explanation:**

- Every message is written **for a human** (a customer or a front-end developer), not for a programmer.
- **Wrapper types** (`Boolean`, `Integer`, `Double`) let `@NotNull` detect a missing value (section 2.5).
- `@Pattern(regexp = "^[A-Z]{2}\\d{2}[A-Z]{1,2}\\d{4}$")`: 2 capital letters, 2 digits, 1 or 2 capital letters, 4 digits (like `TS09AB1234`). The `\\d` has two backslashes because it is inside a Java string.
- `@Min(10)` and `@Max(60)`: a realistic number of seats.
- `@Future` on `departureTime`: a trip in the past is refused before our code runs.
- `fare` has **no** `@NotNull`: it is optional, and `@PositiveOrZero` accepts `null`.
- `BusMapper` and `RouteService` still compile unchanged because Java **auto-unboxes** (`Boolean` → `boolean`).
- Cross-field rules, such as "source ≠ destination", cannot be written with a simple annotation, so they go in the **service**.

---

### 5.6 Repositories (CHANGED)

**Path:** `src/main/java/com/busgo/repository/BusRepository.java`: add one method (keep everything else):

```java
    // true if ANOTHER bus (a different id) already uses this number
    boolean existsByBusNumberIgnoreCaseAndIdNot(String busNumber, Long id);
```

**Path:** `src/main/java/com/busgo/repository/TripRepository.java`: add these two methods (keep everything else):

```java
    // Does this bus have any trip at all?
    boolean existsByBusId(Long busId);

    // Does this bus already have a trip that overlaps [departure, arrival]?
    // Two time ranges overlap when: existing.departure < new.arrival AND existing.arrival > new.departure
    @Query("""
            select count(t) > 0 from Trip t
            where t.bus.id = :busId
              and t.departureTime < :arrival
              and t.arrivalTime > :departure
            """)
    boolean existsOverlappingTrip(@Param("busId") Long busId,
                                  @Param("departure") LocalDateTime departure,
                                  @Param("arrival") LocalDateTime arrival);
```

**Explanation:**

- `existsByBusNumberIgnoreCaseAndIdNot`: a **derived query**. `IdNot` means `id <> ?`, so a bus can keep its own number but cannot take another bus's number.
- `existsByBusId`: derived, walks through the relationship (`trip.bus.id`).
- `existsOverlappingTrip`: a JPQL query that returns `true` or `false`. A bus cannot be in two places at once!

---

### 5.7 `PagingUtils.java` (CHANGED)

**Path:** `src/main/java/com/busgo/util/PagingUtils.java`

```java
package com.busgo.util;

import org.springframework.data.domain.Sort;

import com.busgo.exception.InvalidRequestException;

public final class PagingUtils {

    public static final int MAX_PAGE_SIZE = 50;

    private PagingUtils() {
    }

    // page starts at 0; size must be 1..50
    public static void validate(int page, int size) {
        if (page < 0) {
            throw new InvalidRequestException("page cannot be negative");
        }
        if (size < 1 || size > MAX_PAGE_SIZE) {
            throw new InvalidRequestException("size must be between 1 and " + MAX_PAGE_SIZE);
        }
    }

    // "asc" or "desc" (any case) -> Sort.Direction
    public static Sort.Direction direction(String order) {
        if ("asc".equalsIgnoreCase(order)) {
            return Sort.Direction.ASC;
        }
        if ("desc".equalsIgnoreCase(order)) {
            return Sort.Direction.DESC;
        }
        throw new InvalidRequestException("order must be asc or desc");
    }
}
```

**Explanation:** only the exception type changed: from `ResponseStatusException` to our `InvalidRequestException`. The utility no longer knows anything about HTTP.

---

### 5.8 `BusService.java` (CHANGED)

**Path:** `src/main/java/com/busgo/service/BusService.java`

Replace the whole file:

```java
package com.busgo.service;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.dto.PageResponse;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.BusMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.repository.BusRepository;
import com.busgo.repository.TripRepository;
import com.busgo.util.PagingUtils;

@Service
public class BusService {

    // The only fields a client may sort buses by
    private static final Set<String> SORTABLE_FIELDS =
            Set.of("id", "busNumber", "operatorName", "pricePerSeat", "totalSeats");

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

    // ---------- READ ----------

    public List<BusResponse> getAllBuses(String operator, Boolean ac, BusType type) {
        String operatorFilter = (operator == null) ? "" : operator.trim();   // "" matches everything
        return busRepository.filterBuses(operatorFilter, ac, type, Sort.by("id"))
                .stream()
                .map(busMapper::toResponse)
                .toList();
    }

    public PageResponse<BusResponse> getBusesPaged(int page, int size, String sortBy, String order) {
        PagingUtils.validate(page, size);
        if (!SORTABLE_FIELDS.contains(sortBy)) {
            throw new InvalidRequestException("sortBy must be one of: " + SORTABLE_FIELDS);
        }
        Sort sort = Sort.by(PagingUtils.direction(order), sortBy).and(Sort.by("id"));

        Page<Bus> result = busRepository.findAll(PageRequest.of(page, size, sort));
        return PageResponse.from(result.map(busMapper::toResponse));
    }

    public List<BusResponse> getCheapestBuses() {
        return busRepository.findTop3ByOrderByPricePerSeatAsc()
                .stream()
                .map(busMapper::toResponse)
                .toList();
    }

    public List<BusResponse> getBusesInPriceRange(double min, double max) {
        if (min > max) {
            throw new InvalidRequestException("min cannot be greater than max");
        }
        return busRepository.findByPricePerSeatBetweenOrderByPricePerSeatAsc(min, max)
                .stream()
                .map(busMapper::toResponse)
                .toList();
    }

    public Map<String, Long> getStats() {
        Map<String, Long> stats = new LinkedHashMap<>();
        stats.put("totalBuses", busRepository.count());
        stats.put("sleeper", busRepository.countByBusType(BusType.SLEEPER));
        stats.put("seater", busRepository.countByBusType(BusType.SEATER));
        stats.put("ac", busRepository.countByAc(true));
        stats.put("nonAc", busRepository.countByAc(false));
        return stats;
    }

    // Throws ResourceNotFoundException (404) if the bus does not exist
    public BusResponse getBusById(Long id) {
        return busMapper.toResponse(findBus(id));
    }

    // ---------- CREATE ----------

    // Throws ConflictException (409) if the bus number is already used
    public BusResponse addBus(BusRequest request) {
        String busNumber = request.busNumber().trim();
        if (busRepository.existsByBusNumberIgnoreCase(busNumber)) {
            throw new ConflictException("Bus with number " + busNumber + " already exists");
        }

        Bus bus = busMapper.toEntity(request);                        // DTO -> Entity
        bus.getSeats().addAll(seatLayoutService.buildSeats(bus));     // build the seat layout
        Bus saved = busRepository.save(bus);                          // cascade saves the seats too
        return busMapper.toResponse(saved);                           // Entity -> DTO
    }

    // ---------- UPDATE ----------

    public BusResponse updateBus(Long id, BusRequest request) {
        Bus existing = findBus(id);

        // The bus may keep its own number, but cannot take the number of ANOTHER bus
        String busNumber = request.busNumber().trim();
        if (busRepository.existsByBusNumberIgnoreCaseAndIdNot(busNumber, id)) {
            throw new ConflictException("Bus with number " + busNumber + " already exists");
        }

        busMapper.updateEntity(existing, request);
        return busMapper.toResponse(busRepository.save(existing));
    }

    // ---------- DELETE ----------

    public void deleteBus(Long id) {
        if (!busRepository.existsById(id)) {
            throw new ResourceNotFoundException("Bus", id);
        }
        if (tripRepository.existsByBusId(id)) {
            throw new ConflictException("Bus cannot be deleted because it still has scheduled trips");
        }
        busRepository.deleteById(id);
    }

    // ---------- helper ----------

    private Bus findBus(Long id) {
        return busRepository.findById(id).orElseThrow(() -> new ResourceNotFoundException("Bus", id));
    }
}
```

**Explanation:**

- The service **no longer returns `Optional` or `boolean`** to say "not found". It simply **throws** the right exception, and the handler converts it to JSON. The service code reads like the business rules themselves.
- `addBus`: the duplicate check (which used to be in the controller) moved here. **Rules belong in the service.**
- `updateBus`: refuses to take another bus's number (`...AndIdNot`).
- `deleteBus`: a bus with trips cannot be deleted (409). This replaces yesterday's **500 foreign key error** with a clean message.
- `findBus` is a small private helper used by `getBusById` and `updateBus`.
- The unused `busNumberExists` method is gone.

---

### 5.9 `RouteService.java` (CHANGED)

**Path:** `src/main/java/com/busgo/service/RouteService.java`

Replace the whole file:

```java
package com.busgo.service;

import java.util.List;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.RouteRequest;
import com.busgo.dto.RouteResponse;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.RouteMapper;
import com.busgo.model.City;
import com.busgo.model.Route;
import com.busgo.repository.CityRepository;
import com.busgo.repository.RouteRepository;

@Service
@Transactional(readOnly = true)
public class RouteService {

    private final RouteRepository routeRepository;
    private final CityRepository cityRepository;
    private final RouteMapper routeMapper;

    public RouteService(RouteRepository routeRepository, CityRepository cityRepository,
                        RouteMapper routeMapper) {
        this.routeRepository = routeRepository;
        this.cityRepository = cityRepository;
        this.routeMapper = routeMapper;
    }

    public List<RouteResponse> getAllRoutes() {
        return routeRepository.findAll()
                .stream()
                .map(routeMapper::toResponse)
                .toList();
    }

    @Transactional   // read-write: this method inserts a row
    public RouteResponse createRoute(RouteRequest request) {

        // Cross-field rule (an annotation cannot express this)
        if (request.sourceCityId().equals(request.destinationCityId())) {
            throw new InvalidRequestException("Source and destination must be different cities");
        }

        City source = cityRepository.findById(request.sourceCityId())
                .orElseThrow(() -> new ResourceNotFoundException("City", request.sourceCityId()));
        City destination = cityRepository.findById(request.destinationCityId())
                .orElseThrow(() -> new ResourceNotFoundException("City", request.destinationCityId()));

        if (routeRepository.existsBySourceIdAndDestinationId(source.getId(), destination.getId())) {
            throw new ConflictException(
                    "Route " + source.getName() + " to " + destination.getName() + " already exists");
        }

        Route route = new Route(source, destination, request.distanceKm(), request.durationMinutes());
        return routeMapper.toResponse(routeRepository.save(route));
    }
}
```

**Explanation:** all the "is this value null or negative?" checks from Day 7 are **gone**, because `@Valid` and the annotations on `RouteRequest` do them. Only the **business rules** remain.

---

### 5.10 `TripService.java` (CHANGED)

**Path:** `src/main/java/com/busgo/service/TripService.java`

Replace the whole file:

```java
package com.busgo.service;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.PageResponse;
import com.busgo.dto.SeatResponse;
import com.busgo.dto.TripRequest;
import com.busgo.dto.TripResponse;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.TripMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.Route;
import com.busgo.model.Trip;
import com.busgo.repository.BusRepository;
import com.busgo.repository.RouteRepository;
import com.busgo.repository.SeatRepository;
import com.busgo.repository.TripRepository;
import com.busgo.util.PagingUtils;

@Service
@Transactional(readOnly = true)
public class TripService {

    private final TripRepository tripRepository;
    private final BusRepository busRepository;
    private final RouteRepository routeRepository;
    private final SeatRepository seatRepository;
    private final TripMapper tripMapper;

    public TripService(TripRepository tripRepository, BusRepository busRepository,
                       RouteRepository routeRepository, SeatRepository seatRepository,
                       TripMapper tripMapper) {
        this.tripRepository = tripRepository;
        this.busRepository = busRepository;
        this.routeRepository = routeRepository;
        this.seatRepository = seatRepository;
        this.tripMapper = tripMapper;
    }

    // ---------- READ ----------

    public List<TripResponse> getAllTrips() {
        return tripRepository.findAll()
                .stream()
                .map(tripMapper::toResponse)
                .toList();
    }

    public TripResponse getTripById(Long id) {
        return tripMapper.toResponse(findTrip(id));
    }

    // All trips of one bus, earliest first
    public List<TripResponse> getTripsByBus(Long busId) {
        if (!busRepository.existsById(busId)) {
            throw new ResourceNotFoundException("Bus", busId);
        }
        return tripRepository.findByBusIdOrderByDepartureTimeAsc(busId)
                .stream()
                .map(tripMapper::toResponse)
                .toList();
    }

    // The seats of the bus that runs this trip
    public List<SeatResponse> getSeatsOfTrip(Long tripId) {
        Trip trip = findTrip(tripId);
        return seatRepository.findByBusIdOrderByIdAsc(trip.getBus().getId())
                .stream()
                .map(tripMapper::toSeatResponse)
                .toList();
    }

    // ---------- THE BUS SEARCH ----------

    public PageResponse<TripResponse> searchTrips(String from, String to, LocalDate date,
                                                  Boolean ac, BusType type,
                                                  String sortBy, String order,
                                                  int page, int size) {

        if (from.isBlank() || to.isBlank()) {
            throw new InvalidRequestException("from and to cannot be blank");
        }
        if (from.trim().equalsIgnoreCase(to.trim())) {
            throw new InvalidRequestException("Source and destination must be different");
        }
        if (date.isBefore(LocalDate.now())) {
            throw new InvalidRequestException("Travel date cannot be in the past");
        }
        PagingUtils.validate(page, size);

        // Whitelist: map the public sort names to real Trip fields
        String property = switch (sortBy.toLowerCase()) {
            case "price" -> "fare";
            case "departure" -> "departureTime";
            case "arrival" -> "arrivalTime";
            default -> throw new InvalidRequestException("sortBy must be one of: price, departure, arrival");
        };

        Sort sort = Sort.by(PagingUtils.direction(order), property).and(Sort.by("id"));
        Pageable pageable = PageRequest.of(page, size, sort);

        // The whole day: from 00:00 of the date to 00:00 of the next day
        LocalDateTime start = date.atStartOfDay();
        LocalDateTime end = date.plusDays(1).atStartOfDay();

        Page<Trip> result = tripRepository.searchTrips(from.trim(), to.trim(), start, end, ac, type, pageable);

        return PageResponse.from(result.map(tripMapper::toResponse));
    }

    // ---------- CREATE ----------

    @Transactional   // read-write: this method inserts a row
    public TripResponse createTrip(TripRequest request) {

        Bus bus = busRepository.findById(request.busId())
                .orElseThrow(() -> new ResourceNotFoundException("Bus", request.busId()));
        Route route = routeRepository.findById(request.routeId())
                .orElseThrow(() -> new ResourceNotFoundException("Route", request.routeId()));

        // Business rule: arrival = departure + the route's duration
        LocalDateTime departure = request.departureTime();
        LocalDateTime arrival = departure.plusMinutes(route.getDurationMinutes());

        // Business rule: one bus cannot run two overlapping trips
        if (tripRepository.existsOverlappingTrip(bus.getId(), departure, arrival)) {
            throw new ConflictException("Bus " + bus.getBusNumber()
                    + " already has a trip between " + departure + " and " + arrival);
        }

        Trip trip = new Trip();
        trip.setBus(bus);
        trip.setRoute(route);
        trip.setDepartureTime(departure);
        trip.setArrivalTime(arrival);
        // Business rule: no fare given -> use the bus's base price
        boolean fareGiven = request.fare() != null && request.fare() > 0;
        trip.setFare(fareGiven ? request.fare() : bus.getPricePerSeat());

        return tripMapper.toResponse(tripRepository.save(trip));
    }

    // ---------- helper ----------

    private Trip findTrip(Long id) {
        return tripRepository.findById(id).orElseThrow(() -> new ResourceNotFoundException("Trip", id));
    }
}
```

**Explanation:**

- All `ResponseStatusException` code is gone. The service throws `ResourceNotFoundException`, `InvalidRequestException` and `ConflictException`.
- **Search rules:** `from` ≠ `to` (ignoring case) and the travel date cannot be in the past.
- **Create rules:** the validation annotations already guaranteed that `busId`, `routeId` and `departureTime` exist and that the time is in the future. The service adds the rules that need the **database**: the bus and route must exist, and the bus must be **free** during the trip (overlap check).
- `fareGiven`: `fare` is a `Double` that may be `null`, so we check for `null` first.

---

### 5.11 Controllers (CHANGED)

**Path:** `src/main/java/com/busgo/controller/BusController.java`

Replace the whole file:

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

import jakarta.validation.Valid;

@RestController
@RequestMapping("/api/buses")
public class BusController {

    private final BusService busService;

    public BusController(BusService busService) {
        this.busService = busService;
    }

    // GET /api/buses?operator=srs&ac=false&type=SEATER
    @GetMapping
    public List<BusResponse> getAllBuses(
            @RequestParam(name = "operator", required = false) String operator,
            @RequestParam(name = "ac", required = false) Boolean ac,
            @RequestParam(name = "type", required = false) BusType type) {
        return busService.getAllBuses(operator, ac, type);
    }

    // GET /api/buses/paged?page=0&size=2&sortBy=pricePerSeat&order=desc
    @GetMapping("/paged")
    public PageResponse<BusResponse> getBusesPaged(
            @RequestParam(name = "page", defaultValue = "0") int page,
            @RequestParam(name = "size", defaultValue = "5") int size,
            @RequestParam(name = "sortBy", defaultValue = "id") String sortBy,
            @RequestParam(name = "order", defaultValue = "asc") String order) {
        return busService.getBusesPaged(page, size, sortBy, order);
    }

    // GET /api/buses/cheapest
    @GetMapping("/cheapest")
    public List<BusResponse> getCheapestBuses() {
        return busService.getCheapestBuses();
    }

    // GET /api/buses/price-range?min=900&max=1100
    @GetMapping("/price-range")
    public List<BusResponse> getBusesInPriceRange(@RequestParam("min") double min,
                                                  @RequestParam("max") double max) {
        return busService.getBusesInPriceRange(min, max);
    }

    // GET /api/buses/stats
    @GetMapping("/stats")
    public Map<String, Long> getStats() {
        return busService.getStats();
    }

    // GET /api/buses/2     (404 if missing: thrown by the service)
    @GetMapping("/{id}")
    public BusResponse getBusById(@PathVariable("id") Long id) {
        return busService.getBusById(id);
    }

    // POST /api/buses      (@Valid checks the JSON body before this method runs)
    @PostMapping
    public ResponseEntity<BusResponse> addBus(@Valid @RequestBody BusRequest request) {
        BusResponse saved = busService.addBus(request);

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(saved.id())
                .toUri();

        return ResponseEntity.created(location).body(saved);   // 201 Created
    }

    // PUT /api/buses/2
    @PutMapping("/{id}")
    public BusResponse updateBus(@PathVariable("id") Long id, @Valid @RequestBody BusRequest request) {
        return busService.updateBus(id, request);
    }

    // DELETE /api/buses/2
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteBus(@PathVariable("id") Long id) {
        busService.deleteBus(id);
        return ResponseEntity.noContent().build();             // 204 No Content
    }
}
```

**Explanation (compare with Day 8):**

- **No more `ResponseEntity<?>`, `if`, `busNotFound()` helper or `Map.of("message", ...)`.** The controller is now **thin**: it only passes data to the service.
- `@Valid @RequestBody BusRequest request` is the switch that activates all the annotations of the record.
- Return types are simple (`BusResponse`). An error never reaches the `return` line, because an exception is thrown first, and the **GlobalExceptionHandler** answers instead.
- The `201` with the `Location` header and the `204` for delete are kept, because they are **successful** results that need a special status.

**Path:** `src/main/java/com/busgo/controller/RouteController.java`: two small changes:

```java
import jakarta.validation.Valid;
```

```java
    // POST /api/routes
    @PostMapping
    public ResponseEntity<RouteResponse> createRoute(@Valid @RequestBody RouteRequest request) {
        RouteResponse saved = routeService.createRoute(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
```

**Path:** `src/main/java/com/busgo/controller/TripController.java`: two small changes:

```java
import jakarta.validation.Valid;
```

```java
    // POST /api/trips
    @PostMapping("/trips")
    public ResponseEntity<TripResponse> createTrip(@Valid @RequestBody TripRequest request) {
        TripResponse saved = tripService.createTrip(request);

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(saved.id())
                .toUri();

        return ResponseEntity.created(location).body(saved);   // 201 Created
    }
```

---

### 5.12 `application.properties` (CHANGED)

**Path:** `src/main/resources/application.properties`

1. Change the version:

```properties
busgo.app.version=0.0.9
```

2. **Delete** this block (added on Day 7). Our handler now controls all messages:

```properties
# ---------- Errors (Day 7) ----------
server.error.include-message=always
```

---

### 5.13 `buses.html` and `trips.html` (CHANGED): show field errors

In **both** files, replace the `showError` function with this version. It shows the main message **and** every field message:

```javascript
// Reads our standard error format: { message, fieldErrors: [ {field, message} ] }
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
```

**Explanation:** now when a student types `abc` as the bus number in the Bus Manager, the red bar says
`Validation failed for 1 error(s): Bus number must look like TS09AB1234 (capital letters)`.
`search.html` already shows `e.message`, so it needs no change.

---

## 6. How to Run and Test

Run the app (dev profile). After adding the validation starter, Hibernate Validator is on the classpath. Our **entities** have no validation annotations, so persistence is unchanged.

### 6.1 Bean Validation errors in Postman

**Test 1: an empty body.** `POST /api/buses` with `{}` → **400**

```json
{
    "timestamp": "2026-12-03T10:15:30.123456",
    "status": 400,
    "error": "Bad Request",
    "message": "Validation failed for 6 error(s)",
    "path": "/api/buses",
    "fieldErrors": [
        { "field": "ac",           "message": "ac is required (true or false)" },
        { "field": "busNumber",    "message": "Bus number is required" },
        { "field": "busType",      "message": "Bus type is required (SEATER or SLEEPER)" },
        { "field": "operatorName", "message": "Operator name is required" },
        { "field": "pricePerSeat", "message": "Price per seat is required" },
        { "field": "totalSeats",   "message": "Total seats is required" }
    ]
}
```

**Test 2: wrong values.** `POST /api/buses`:

```json
{
    "busNumber": "abc",
    "operatorName": "",
    "busType": "SLEEPER",
    "ac": true,
    "totalSeats": 5,
    "pricePerSeat": -100
}
```

→ **400** with `"message": "Validation failed for 4 error(s)"` and these `fieldErrors`:

| field | message |
|---|---|
| `busNumber` | Bus number must look like TS09AB1234 (capital letters) |
| `operatorName` | Operator name is required |
| `pricePerSeat` | Price per seat must be greater than 0 |
| `totalSeats` | A bus needs at least 10 seats |

**Test 3: a valid bus.** `POST /api/buses` with a new number such as `TS11XY0002` → **201 Created** (same as before).

### 6.2 Problems with the JSON itself

| Request | Response |
|---|---|
| `POST /api/buses` with `"busType": "FLYING"` | **400** `Request body is missing, malformed or contains an invalid value (for example an unknown busType). Please check the JSON.` |
| `POST /api/buses` with a trailing comma (broken JSON) | **400** (same message) |
| `POST /api/buses` with `"totalSeats": "many"` | **400** (same message) |
| `POST /api/buses` with an **empty body** | **400** (same message) |
| `POST /api/buses` with **Body → raw → Text** | **415** `Unsupported content type. Please send JSON ...` |

### 6.3 Not found, wrong type, wrong method

| Request | Response |
|---|---|
| `GET /api/buses/99` | **404** `Bus not found with id 99` |
| `GET /api/trips/99` | **404** `Trip not found with id 99` |
| `GET /api/buses/abc` | **400** `Parameter 'id' must be of type Long` |
| `GET /api/buses?type=FLYING` | **400** `Parameter 'type' must be one of [SEATER, SLEEPER]` |
| `DELETE /api/buses` (no id) | **405** `Request method 'DELETE' is not supported for this URL` |
| `GET /api/unknown` | **404** `No endpoint or file found for this URL` |
| `GET /api/trips/search?from=Hyderabad&to=Bangalore` (no date) | **400** `Required parameter 'date' is missing` |

Every one of these has **exactly the same JSON structure**: `timestamp`, `status`, `error`, `message`, `path`.

### 6.4 Business rules

| Request | Response |
|---|---|
| `POST /api/buses` with an existing number (`TS09AB1234`) | **409** `Bus with number TS09AB1234 already exists` |
| `PUT /api/buses/2` with the number of bus 1 | **409** `Bus with number TS09AB1234 already exists` |
| `PUT /api/buses/2` with its **own** number | **200 OK** |
| `DELETE /api/buses/1` (VRL, has trips) | **409** `Bus cannot be deleted because it still has scheduled trips` |
| `DELETE /api/buses/99` | **404** `Bus not found with id 99` |
| `POST /api/routes` with the same source and destination | **400** `Source and destination must be different cities` |
| `POST /api/routes` Hyderabad → Bangalore again | **409** `Route Hyderabad to Bangalore already exists` |
| `POST /api/routes` with `"distanceKm": 0` | **400** field error `distanceKm must be greater than 0` |
| `POST /api/routes` with `"sourceCityId": 99, "destinationCityId": 1, ...` | **404** `City not found with id 99` |

### 6.5 Trip rules

**Past departure.** `POST /api/trips`:

```json
{ "busId": 1, "routeId": 1, "departureTime": "2020-01-01T21:00:00", "fare": 1200 }
```

→ **400**, field error: `departureTime` → `Departure time must be in the future`.

**Missing fields.** `POST /api/trips` with `{}` → **400** with field errors for `busId`, `departureTime` and `routeId`.

**Overlap.** First call `GET /api/buses/1/trips` and note one trip's `departureTime` (for example `2026-12-03T21:00:00`, route 1). Then:

```json
{ "busId": 1, "routeId": 1, "departureTime": "2026-12-03T23:00:00" }
```

→ **409** `Bus TS09AB1234 already has a trip between 2026-12-03T23:00 and 2026-12-04T08:30`.
(The first trip runs 21:00 to 06:30, so a trip starting at 23:00 overlaps.)

**A free slot.** Same bus, but starting at `2026-12-10T21:00:00` → **201 Created**, no fare given, so the fare is the bus price.

### 6.6 Search rules

| Request | Response |
|---|---|
| `from=Hyderabad&to=Hyderabad&date=...` | **400** `Source and destination must be different` |
| `from=hyderabad&to=HYDERABAD&date=...` | **400** (same, ignoring case) |
| `date=2020-01-01` | **400** `Travel date cannot be in the past` |
| `sortBy=color` | **400** `sortBy must be one of: price, departure, arrival` |
| `size=500` | **400** `size must be between 1 and 50` |
| `type=sleeper` (small letters) | **400** `Parameter 'type' must be one of [SEATER, SLEEPER]` |

### 6.7 The catch-all (500)

1. Temporarily add this to `HelloController`:

```java
    @GetMapping("/boom")
    public String boom() {
        throw new RuntimeException("Secret internal detail: db password is xyz");
    }
```

2. Call `GET /api/boom`. The client sees:

```json
{
    "timestamp": "2026-12-03T10:20:11.456789",
    "status": 500,
    "error": "Internal Server Error",
    "message": "Something went wrong on our side. Please try again later.",
    "path": "/api/boom"
}
```

3. Look at the **Eclipse console**: the full stack trace and the "Secret internal detail" are **in the log only**. Remove the `boom` method afterwards.

### 6.8 In the browser

1. Open `http://localhost:8080/buses.html`. Add a bus with number `abc`, and read the red bar with the field message.
2. Add the same bus number as an existing bus, and read the **409** message.
3. Try to delete bus 1: `Bus cannot be deleted because it still has scheduled trips`.
4. Open `http://localhost:8080/trips.html` and add a trip that **overlaps** an existing one.

---

## 7. Live Demos for the Class

### Demo 1: What if we forget `@Valid`?

1. Remove `@Valid` from `addBus` in `BusController`. Save.
2. `POST /api/buses` with every field correct **except** `busType` missing.
3. The request passes validation (it is switched off), and the database refuses (`bus_type` is NOT NULL). The console shows a `DataIntegrityViolationException`, and the client gets the **409 safety-net message**.
4. Explain: that is why we have **three layers** of defence. Put `@Valid` back.

### Demo 2: Primitive vs wrapper

1. In `BusRequest`, change `Integer totalSeats` to `int totalSeats` and remove nothing else. Save.
2. `POST /api/buses` **without** `totalSeats`. Instead of "Total seats is required" you get the `@Min` message (`A bus needs at least 10 seats`), because the missing value silently became `0`.
3. Try the same with `Boolean ac` → `boolean ac`: a missing `ac` is **silently accepted as `false`**. Show why wrappers are needed. Undo.

### Demo 3: What does the handler buy us?

1. Comment out the `ResourceNotFoundException` handler method. Save.
2. `GET /api/buses/99`. The answer becomes a **500** from the catch-all, and the console prints a stack trace for a normal "not found".
3. Restore it. Explain that every exception type needs a mapping, and the catch-all is only for real bugs.

### Demo 4: One format for every error

Open Postman and call 5 different error requests (404, 400 validation, 405, 409, 415). Put the responses side by side and show that **a front-end developer writes one error-handling function** for all of them.

### Demo 5: Cross-field rule

Show that `@Min` and `@NotNull` look at **one field**. "Source ≠ destination" compares **two fields**, so we wrote it in the service. (Mention that a custom validation annotation is the other way, in the homework challenge.)

### Demo 6: Check the log levels

Cause a 400 and a 500. In the console: the 400 produces **no** stack trace (it is the client's fault), while the 500 prints the full exception (it is **our** fault and we must investigate).

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| Validation does nothing | `spring-boot-starter-validation` missing, or `@Valid` missing in the controller | Add the starter (Maven → Update Project) and `@Valid` |
| `HV000030: No validator could be found for constraint 'NotBlank' validating type 'java.lang.Integer'` | `@NotBlank` only works on `String` | Use `@NotNull` for numbers and objects |
| `@NotNull` never fails for a number | The field is a primitive (`int`), never null | Use `Integer`, `Double`, `Boolean` |
| `@Min` passes on a missing field | Only `@NotNull`, `@NotBlank`, `@NotEmpty` reject null | Add `@NotNull` too |
| Handler is never called | Class not under `com.busgo`, or `@RestControllerAdvice` missing | Check the package and the annotation |
| `Ambiguous @ExceptionHandler method mapped for [...]` | Two methods handle the same exception | Keep one per exception type |
| `NoResourceFoundException cannot be resolved` | Spring Boot older than 3.2 | Upgrade to 3.2+, or remove that handler |
| Wrong URL gives **500** instead of 404 | Handler for `NoResourceFoundException` missing, so the catch-all answered | Add the handler |
| `"fieldErrors": null` appears in the JSON | `@JsonInclude(NON_NULL)` missing | Add it to `ApiError` |
| Regex never matches | `\d` written with a single backslash in a Java string | Write `\\d` |
| Error JSON still shows the old Spring format | The exception is not covered by a handler and falls to Spring's default | Add a handler, or check the exception class name |
| `LazyInitializationException` appears as a 500 | Mapper called outside the transaction | Keep mapping inside the `@Transactional` service |
| `buses.html` shows `[object Object]` | The page reads the error the old way | Use the new `showError` |
| 404 page returns HTML | Handler missing or the request never reached Spring MVC | Check the URL and the handler |
| Bean validation passes but the number is `null` in the service | The JSON key name does not match the record component name | Match the names exactly (`busNumber`) |

---

## 9. Recap

- **Never trust the client.** Check input at three layers: **format** (annotations), **business rules** (service), **database constraints** (last safety net).
- **Bean Validation:** add `spring-boot-starter-validation`, put annotations on the DTO fields, and activate them with **`@Valid`** on `@RequestBody`.
- `@NotBlank` is for `String`. `@NotNull` is for everything else. Other annotations accept `null`, so combine them with `@NotNull`.
- Use **wrapper types** (`Integer`, `Boolean`) when a value is required, because a primitive can never be `null`.
- **Custom exceptions** (`ResourceNotFoundException`, `InvalidRequestException`, `ConflictException`) name the problem. They are unchecked.
- **`@RestControllerAdvice` + `@ExceptionHandler`** map every exception to **one JSON format** (`ApiError`) and the right **HTTP status** (400, 404, 405, 409, 415, 500).
- Always handle Spring's own exceptions too, so that client mistakes are not reported as **500**.
- The **catch-all** logs the details and returns a **generic message**. Never leak internals.
- **Controllers become thin**, and **services throw exceptions** instead of returning `Optional` / `null` / `false`.
- New business rules: no past trips, source ≠ destination, **no overlapping trips for a bus**, no deleting a bus that has trips, no stealing another bus's number.

---

## 10. Interview Questions

1. What is Bean Validation? Which starter do we need in Spring Boot?
2. What is the difference between `@NotNull`, `@NotEmpty` and `@NotBlank`?
3. What does `@Valid` do? Where do we place it?
4. Why do we use `Integer` instead of `int` in a request DTO?
5. Which exception is thrown when `@Valid` fails? What is the HTTP status we return?
6. What is `@RestControllerAdvice`? How is it different from `@ControllerAdvice`?
7. What does `@ExceptionHandler` do? What happens when two handlers match?
8. What is the difference between a checked and an unchecked exception? Why are our custom exceptions unchecked?
9. When do you return 400, 404, 409 and 500?
10. What is the difference between format validation and business-rule validation? Give examples from BusGo.
11. Why should we never return a stack trace to the client?
12. Why do we need a handler for `Exception.class`? What is the risk if it is missing?
13. How do you validate a rule that involves two fields?
14. What is `@JsonInclude(NON_NULL)` used for?
15. Why do we still need database constraints when we already validate in Java?

---

## 11. Homework

1. **`POST /api/cities`:** create `CityRequest` (record) with validation (`name`: `@NotBlank`, max 100; `state`: `@NotBlank`; `popular`: `@NotNull`). Add `createCity` in `CityService` that throws `ConflictException` if the name already exists (hint: `existsByNameIgnoreCase`). Test 201, 400 and 409.
2. **`DELETE /api/cities/{id}`:** throw `ConflictException` if the city is used in any route (hint: add `existsBySourceIdOrDestinationId` to `RouteRepository`).
3. **Error code:** add a `code` field to `ApiError` (for example `BUS_NOT_FOUND`, `DUPLICATE_BUS_NUMBER`). Pass it from the exceptions. Explain why mobile apps like a stable code.
4. **Trip horizon rule:** refuse trips more than 90 days ahead with `InvalidRequestException("Trips can be created at most 90 days ahead")`.
5. **`GET /api/routes/{id}`:** add it, with a 404 for a missing route. Then change `RouteController.createRoute` to return a `Location` header like trips.
6. **Logging levels:** in the handler, log `ConflictException` and `InvalidRequestException` at `debug` or `info` (no stack trace) and keep `error` only for the catch-all.
7. **UI:** in `trips.html`, show the field errors in the same red bar when the "Add trip" form fails (departure in the past, overlapping trip). Take a screenshot for your notes.
8. **Challenge:** write a **custom validation annotation** `@ValidBusNumber` (with a `ConstraintValidator`) that replaces the `@Pattern` on `busNumber`. Reuse it on any other DTO.
9. **Challenge:** move the validation messages into a `ValidationMessages.properties` file (`message = "{bus.number.required}"`) and explain how this helps with translations.
