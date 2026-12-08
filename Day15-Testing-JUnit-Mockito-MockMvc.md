# Day 15: Testing (JUnit 5, Mockito, MockMvc and `@DataJpaTest`)

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** JUnit view in Eclipse, Maven, EclEmma (coverage) | **Builds on:** Day 14 project

---

## 1. Goal of Today

Until now we tested BusGo **by hand**: Postman, the browser, Workbench. That is slow, and nobody repeats 40 manual checks after every change. Today we write **automatic tests** for the most important part of BusGo: the **booking and seat availability logic**.

By the end of the class, every student will:

- Explain **why** we write automated tests, and the **test pyramid** (unit, slice, integration)
- Write **unit tests** with **JUnit 5** and **AssertJ**, including **parameterized tests**
- Use **Mockito** to test a service **without a database** (mocks, `when/thenReturn`, `verify`, `ArgumentCaptor`)
- Test the database layer with **`@DataJpaTest`** and an in-memory **H2** database. This includes the **unique key that prevents double booking**
- Test the web layer with **MockMvc** and `@WebMvcTest`, including 401 / 403 / 400 / 404 answers
- Run a **full-stack test** (`@SpringBootTest`): register → login → JWT → book → conflict → ownership
- Read the **JUnit view** (the green bar), the Maven test report and the **code coverage**

### Output students will see

| What | Output |
|---|---|
| Eclipse **JUnit view** | A **green bar**: `Runs: 76/76   Errors: 0   Failures: 0` (the exact number depends on the parameterized cases) |
| `mvn test` in the console | `Tests run: 76, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS` |
| `target/surefire-reports` | One report file per test class |
| Tests run **without MySQL** | The tests use H2 in memory. MySQL can be switched off |
| Break a rule on purpose (Demo 1) | The **bar turns red**, and the failure message says which rule broke and which value was wrong |
| EclEmma coverage | Green, yellow and red lines in `BookingService.java` |
| The unique-key test | Proves in code that MySQL (here H2) refuses a double booking |

---

## 2. Concept Explanation

### 2.1 Why automatic tests?

| Reason | Example in BusGo |
|---|---|
| **Find bugs early**, when they are cheap | A wrong seat layout is caught in 1 second, not by a customer |
| **Change code safely** | On Day 11 we rewrote many classes with Lombok. A test suite tells you at once if something broke |
| **Executable documentation** | `seatAlreadyBooked_isRefusedWithConflict` documents the rule better than a comment |
| **Regression protection** | A bug that was fixed once stays fixed |
| **Speed** | 60 checks in a few seconds, instead of 30 minutes of clicking |
| Needed for **continuous integration** | Companies build and test on every push. A failing test stops a bad release |

### 2.2 The test pyramid

```
                  /\
                 /  \         FEW      Full-stack tests (@SpringBootTest): the real app, H2, real JWT
                /----\                 slow (seconds), most realistic
               /      \
              /--------\      SOME     Slice tests: @DataJpaTest (database layer), @WebMvcTest (web layer)
             /          \              medium speed
            /------------\
           /              \   MANY     Unit tests: JUnit + Mockito, no Spring at all
          /________________\           very fast (milliseconds)
```

| Level | What is started | Speed | We use it for |
|---|---|---|---|
| **Unit test** | Only the class under test. Dependencies are **mocks** | milliseconds | `BookingService` rules, `SeatLayoutService`, `TimeUtils` |
| **`@DataJpaTest`** | Only JPA + an in-memory database | about 1 second | Repository queries, the **unique key** |
| **`@WebMvcTest`** | Only the web layer (controllers, handlers, security) | about 1 second | Status codes, JSON, 401/403, validation |
| **`@SpringBootTest`** | The **whole** application | several seconds | One complete customer journey |

> **Rule:** write **many** fast unit tests for every business rule, **fewer** slice tests, and **a few** full-stack tests for the main journeys. A pyramid, not an ice-cream cone.

### 2.3 JUnit 5 in one page

```java
class SeatLayoutServiceTest {

    private SeatLayoutService service;

    @BeforeEach                                    // runs before EVERY test: a fresh start
    void setUp() {
        service = new SeatLayoutService();
    }

    @Test                                          // one test = one rule
    @DisplayName("A 36-seat sleeper has 18 lower and 18 upper seats")
    void sleeperBusGetsTwoDecks() {
        // ARRANGE (given)
        Bus bus = new Bus("TS09AB1234", "VRL", BusType.SLEEPER, true, 36, 1200.0);
        // ACT (when)
        List<Seat> seats = service.buildSeats(bus);
        // ASSERT (then)
        assertThat(seats).hasSize(36);
    }
}
```

| Annotation | Meaning |
|---|---|
| `@Test` | A test method |
| `@BeforeEach` / `@AfterEach` | Run before / after each test |
| `@DisplayName` | A readable name in the report |
| `@ParameterizedTest` + `@CsvSource` | The same test with many sets of data |
| `@Disabled` | Skip a test (with a reason!) |

**Arrange, Act, Assert** (also "Given, When, Then"): every test has these three parts.

**Test names** say **what is expected**: `seatAlreadyBooked_isRefusedWithConflict`, not `test1`.

### 2.4 AssertJ: readable assertions

JUnit has `assertEquals(expected, actual)` (and the order is easy to mix up). **AssertJ** reads like English and gives much better failure messages:

```java
assertThat(seats).hasSize(36);
assertThat(response.pnr()).startsWith("BG");
assertThat(seats).extracting(Seat::getSeatNumber).containsExactly("L1", "L2");

assertThatThrownBy(() -> service.createBooking(request, email))
        .isInstanceOf(ConflictException.class)
        .hasMessageContaining("[L2]");
```

`spring-boot-starter-test` already contains JUnit 5, AssertJ, Mockito, JSONPath and MockMvc.

### 2.5 Mockito: replace the dependencies

`BookingService` needs five repositories. Starting MySQL for every business-rule test would be slow and fragile. A **mock** is a fake object that **we control**:

```java
@Mock private TripRepository tripRepository;

when(tripRepository.findById(1L)).thenReturn(Optional.of(trip));       // "when asked, answer this"
when(bookingRepository.saveAndFlush(any())).thenThrow(new DataIntegrityViolationException("duplicate"));

verify(bookingRepository, never()).saveAndFlush(any());                // "this must NOT have happened"
verify(bookingRepository).saveAndFlush(captor.capture());              // "it happened; show me the argument"
```

| Mockito tool | Use |
|---|---|
| `@Mock` + `@ExtendWith(MockitoExtension.class)` | Create mocks |
| `when(...).thenReturn(...)` | Define an answer |
| `when(...).thenThrow(...)` | Make a dependency fail |
| `thenAnswer(...)` | Compute the answer from the arguments (for example "return what was saved") |
| `verify(mock).method()` / `never()` | Check that a call happened (or did not) |
| `ArgumentCaptor` | Grab the object that was passed to a mock |

Good habits:

- **Mock the things that are slow, external or outside the test's focus** (repositories, e-mail, clocks). **Do not mock simple things you own**: we use the real `BookingMapper` and a real `SimpleMeterRegistry`.
- Mockito is **strict**: a stub that the test never uses throws `UnnecessaryStubbingException`. This keeps tests honest.
- Unstubbed methods return defaults: `null`, `false`, `0`, and an **empty list** for `List`.

### 2.6 What to test (and what not to)

| Test this | Do not waste time on |
|---|---|
| **Business rules** and every branch (success, each refusal) | Getters and setters (Lombok), Spring itself |
| **Boundaries**: exactly at the limit (6 seats OK, 7 refused) | The same rule in five places |
| **Error paths**: exceptions, status codes, messages | Private methods (test them through the public ones) |
| **Security rules**: who gets 401, 403 | Third-party libraries |
| **Database rules**: unique key, queries with conditions | |

> **Coverage** (the percentage of code lines that tests run) is a **flashlight to find untested code**, not a goal. 100% coverage with weak assertions is worth nothing.

### 2.7 Slice tests

**`@DataJpaTest`** starts only JPA: entities, repositories, an **embedded H2 database**, and the `TestEntityManager`. Every test runs inside a **transaction that is rolled back** at the end, so tests do not affect each other.

**`@WebMvcTest(BusController.class)`** starts only the web layer: the controller, our `@RestControllerAdvice`, filters, Jackson. Services are replaced by **mocks** (`@MockitoBean`). **MockMvc** sends fake HTTP requests without a real server:

```java
mockMvc.perform(get("/api/buses"))
       .andExpect(status().isForbidden())
       .andExpect(jsonPath("$.message").value("You do not have permission to access this resource"));
```

Spring Security does **not** come with the slice automatically (our `SecurityConfig` is a `@Configuration` and is not scanned), so we `@Import` it with the two JSON handlers. `@WithMockUser(roles = "ADMIN")` (from `spring-security-test`) pretends that a user is logged in.

### 2.8 Test configuration: the `test` profile and H2

Our `application.properties` activates the `dev` profile (MySQL). Tests must **not** need MySQL. We add:

- `@ActiveProfiles("test")` on the tests, which switches to a `test` profile and replaces `dev`
- `src/test/resources/application-test.properties`: an in-memory **H2** database, a JWT secret for tests, quiet logging

```
 dev profile  : MySQL, sample data (DataInitializer), Swagger ...
 test profile : H2 in memory, NO sample data (@Profile("dev") bean is not created), a test secret
```

> **Be honest about H2.** H2 is **not** MySQL. For normal JPA code the difference does not matter. For special SQL it can. (Example: our search query with the `(:ac is null or ...)` pattern behaves differently on some databases.) That is why we do **not** test the search query on H2. The professional solution is **Testcontainers** (a real MySQL in a throw-away Docker container). It is in the homework as research.

### 2.9 Running the tests

| How | Where you see the result |
|---|---|
| **Eclipse:** right-click the project (or `src/test/java`) → **Run As → JUnit Test** | **JUnit view**: green or red bar, a tree of tests, the failure trace |
| **Maven:** `mvn test` (Eclipse: Run As → Maven test) | The console, and `target/surefire-reports` |
| **Maven build:** `mvn package` | Tests run **before** the JAR is built. **A failing test stops the build** |
| **Coverage:** right-click → **Coverage As → JUnit Test** (EclEmma) | Green, yellow and red lines in the editor |

Maven's Surefire plugin runs classes named `*Test`, `*Tests`, `Test*` or `*TestCase`. Use the JUnit 5 imports (`org.junit.jupiter.api.*`), **not** the old `org.junit.*`.

---

## 3. Step-by-Step

1. Add the **H2** and **spring-security-test** dependencies (5.1). Create `application-test.properties` (5.2).
2. Update the default `BusgoApplicationTests` with `@ActiveProfiles("test")` (5.12) and run it. The application context must start **without MySQL**.
3. Create `TestData` (5.3) and write the **pure unit tests** (5.4).
4. Write `BookingServiceTest` with Mockito (5.5).
5. Write the repository tests with `@DataJpaTest` (5.6).
6. Write the web layer test (5.7) and the full-stack test (5.8).
7. Run everything. Read the reports. Do the demos (break something on purpose).

---

## 4. Project Structure (after Day 15)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 14. The **main code does not change at all** today.

```
busgo
├── pom.xml                                                  [CHANGED]  + H2, spring-security-test (+ JaCoCo, optional)
└── src
    └── test
        ├── java
        │   └── com
        │       └── busgo
        │           ├── BusgoApplicationTests.java           [CHANGED]  @ActiveProfiles("test")
        │           ├── TestData.java                        [NEW]  helper methods that build test objects
        │           ├── util
        │           │   ├── TimeUtilsTest.java               [NEW]  parameterized test
        │           │   ├── PnrGeneratorTest.java            [NEW]
        │           │   └── PagingUtilsTest.java             [NEW]
        │           ├── mapper
        │           │   └── BusMapperTest.java               [NEW]
        │           ├── service
        │           │   ├── SeatLayoutServiceTest.java       [NEW]  unit test
        │           │   └── BookingServiceTest.java          [NEW]  Mockito: all the booking rules
        │           ├── repository
        │           │   ├── BookedSeatRepositoryTest.java    [NEW]  @DataJpaTest + the unique key
        │           │   └── TripRepositoryTest.java          [NEW]  @DataJpaTest + overlap query
        │           ├── controller
        │           │   └── BusControllerWebMvcTest.java     [NEW]  @WebMvcTest + security
        │           └── integration
        │               └── BookingFlowIntegrationTest.java  [NEW]  @SpringBootTest: the whole journey
        └── resources
            └── application-test.properties                  [NEW]  H2, test JWT secret
```

---

## 5. All Code Files with Explanation

### 5.1 `pom.xml` (CHANGED)

Add inside `<dependencies>`:

```xml
<!-- In-memory database for tests: no MySQL needed -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>

<!-- @WithMockUser and other helpers for testing Spring Security -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

(`spring-boot-starter-test` is already there from Day 1.) Then **Maven → Update Project** (Alt + F5).

**Optional: a coverage report from Maven.** Add this plugin inside `<build><plugins>`:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals><goal>report</goal></goals>
        </execution>
    </executions>
</plugin>
```

After `mvn test`, open `target/site/jacoco/index.html` in a browser. (In Eclipse, EclEmma gives the same without any pom change.)

**Explanation:** `scope` **test** means these libraries exist only when running tests and never go into the real application. Versions are managed by Spring Boot.

---

### 5.2 `application-test.properties` (NEW)

**Path:** `src/test/resources/application-test.properties`

```properties
# ============================================
# BusGo - TEST profile (used by @ActiveProfiles("test"))
# ============================================

# ---------- H2 in memory instead of MySQL ----------
spring.datasource.url=jdbc:h2:mem:busgo_test;MODE=MySQL;DB_CLOSE_DELAY=-1
spring.datasource.username=sa
spring.datasource.password=

# Create the tables from our entities at the start, drop them at the end
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=false

# ---------- JWT: a secret for tests only (at least 32 characters) ----------
busgo.jwt.secret=test-secret-key-that-is-at-least-32-characters-long
busgo.jwt.expiration-minutes=5

# ---------- Quiet and fast ----------
spring.main.banner-mode=off
logging.level.com.busgo=WARN
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

**Explanation:**

- The file is in **`src/test/resources`**, so it exists only for tests. Spring Boot reads it when the `test` profile is active.
- `jdbc:h2:mem:...` is a database that lives **in memory** and disappears when the tests end. `MODE=MySQL` makes H2 behave a little more like MySQL.
- `ddl-auto=create-drop`: the tables come from our **entities** (including the `@UniqueConstraint` on `booked_seats`).
- The JWT secret is a **test-only** value, because `busgo.jwt.secret` exists only in the `dev` and `prod` profiles.
- The other properties (`busgo.booking.max-seats-per-booking=6` and so on) still come from `application.properties`.
- Because the `test` profile replaces `dev`, the `DataInitializer` (`@Profile("dev")`) is **not** created: tests start with an **empty** database and build exactly the data they need.

---

### 5.3 `TestData.java` (NEW): helpers that build test objects

**Path:** `src/test/java/com/busgo/TestData.java`

```java
package com.busgo;

import java.time.LocalDateTime;

import com.busgo.model.AppUser;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.City;
import com.busgo.model.Deck;
import com.busgo.model.Role;
import com.busgo.model.Route;
import com.busgo.model.Seat;
import com.busgo.model.Trip;

// Small factory methods, so that every test can build its objects in ONE readable line.
public final class TestData {

    private TestData() {
    }

    public static City city(Long id, String name) {
        City city = new City(name, "Some State", true);
        city.setId(id);
        return city;
    }

    public static Bus sleeperBus(Long id) {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);
        bus.setId(id);
        return bus;
    }

    public static Seat seat(Long id, String seatNumber, Deck deck, Bus bus) {
        Seat seat = new Seat(seatNumber, deck);
        seat.setId(id);
        seat.setBus(bus);
        return seat;
    }

    public static Route route(Long id, City source, City destination, int distanceKm, int durationMinutes) {
        Route route = new Route(source, destination, distanceKm, durationMinutes);
        route.setId(id);
        return route;
    }

    public static Trip trip(Long id, Bus bus, Route route, LocalDateTime departure, double fare) {
        Trip trip = new Trip();
        trip.setId(id);
        trip.setBus(bus);
        trip.setRoute(route);
        trip.setDepartureTime(departure);
        trip.setArrivalTime(departure.plusMinutes(route.getDurationMinutes()));
        trip.setFare(fare);
        return trip;
    }

    public static AppUser user(Long id, String email, Role role) {
        AppUser user = new AppUser();
        user.setId(id);
        user.setName("Test " + role);
        user.setEmail(email);
        user.setPassword("not-a-real-hash");
        user.setRole(role);
        return user;
    }
}
```

**Explanation:** the entities have setters (Lombok, Day 11), so these helpers can set even the `id`, which in real life MySQL generates. A test then reads like a story instead of 15 lines of setup.

---

### 5.4 Pure unit tests (no Spring, no mocks)

These run in **milliseconds**.

**`TimeUtilsTest.java`**

**Path:** `src/test/java/com/busgo/util/TimeUtilsTest.java`

```java
package com.busgo.util;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class TimeUtilsTest {

    // ONE test method, SIX sets of data: every line of @CsvSource runs as its own test
    @ParameterizedTest(name = "{0} minutes -> \"{1}\"")
    @CsvSource({
            "0,   0m",
            "45,  45m",
            "60,  1h",
            "90,  1h 30m",
            "570, 9h 30m",
            "600, 10h"
    })
    void formatsMinutesAsHoursAndMinutes(long minutes, String expected) {
        assertThat(TimeUtils.formatDuration(minutes)).isEqualTo(expected);
    }
}
```

**`PnrGeneratorTest.java`**

**Path:** `src/test/java/com/busgo/util/PnrGeneratorTest.java`

```java
package com.busgo.util;

import static org.assertj.core.api.Assertions.assertThat;

import java.util.HashSet;
import java.util.Set;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class PnrGeneratorTest {

    // "BG" + 8 characters from: A-Z without I and O, and the digits 2-9 (no 0 and 1)
    private static final String PNR_FORMAT = "^BG[A-HJ-NP-Z2-9]{8}$";

    @Test
    @DisplayName("Every PNR has the right format and never contains confusing characters")
    void pnrHasTheExpectedFormat() {
        for (int i = 0; i < 500; i++) {
            assertThat(PnrGenerator.generate()).matches(PNR_FORMAT);
        }
    }

    @Test
    @DisplayName("1000 PNRs are all different")
    void pnrsAreUnique() {
        Set<String> pnrs = new HashSet<>();
        for (int i = 0; i < 1000; i++) {
            pnrs.add(PnrGenerator.generate());
        }
        assertThat(pnrs).hasSize(1000);
    }
}
```

**`PagingUtilsTest.java`**

**Path:** `src/test/java/com/busgo/util/PagingUtilsTest.java`

```java
package com.busgo.util;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatCode;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.springframework.data.domain.Sort;

import com.busgo.exception.InvalidRequestException;

class PagingUtilsTest {

    @Test
    void validPageAndSizeAreAccepted() {
        assertThatCode(() -> PagingUtils.validate(0, 10)).doesNotThrowAnyException();
        assertThatCode(() -> PagingUtils.validate(3, PagingUtils.MAX_PAGE_SIZE)).doesNotThrowAnyException();
    }

    @Test
    void negativePageIsRejected() {
        assertThatThrownBy(() -> PagingUtils.validate(-1, 10))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("page cannot be negative");
    }

    // The boundaries: 0 is too small, 50 is the maximum (valid), 51 and 500 are too big
    @ParameterizedTest
    @ValueSource(ints = {0, -5, 51, 500})
    void sizeOutsideOneToFiftyIsRejected(int size) {
        assertThatThrownBy(() -> PagingUtils.validate(0, size))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessageContaining("size must be between 1 and 50");
    }

    @Test
    void directionIgnoresCapitalLetters() {
        assertThat(PagingUtils.direction("asc")).isEqualTo(Sort.Direction.ASC);
        assertThat(PagingUtils.direction("DESC")).isEqualTo(Sort.Direction.DESC);
    }

    @Test
    void unknownDirectionIsRejected() {
        assertThatThrownBy(() -> PagingUtils.direction("up"))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("order must be asc or desc");
    }
}
```

**`BusMapperTest.java`**

**Path:** `src/test/java/com/busgo/mapper/BusMapperTest.java`

```java
package com.busgo.mapper;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.model.Bus;
import com.busgo.model.BusType;

class BusMapperTest {

    private final BusMapper mapper = new BusMapper();

    // JUnit converts the text "SLEEPER" into the enum BusType.SLEEPER by itself
    @ParameterizedTest(name = "{0}, ac={1} -> {2}")
    @CsvSource({
            "SLEEPER, true,  AC Sleeper",
            "SLEEPER, false, Non-AC Sleeper",
            "SEATER,  true,  AC Seater",
            "SEATER,  false, Non-AC Seater"
    })
    void buildsTheFriendlyBusCategory(BusType type, boolean ac, String expected) {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", type, ac, 36, 1200.0);

        assertThat(mapper.buildDisplayType(bus)).isEqualTo(expected);
    }

    @Test
    void responseDoesNotContainInternalFields() {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);
        bus.setId(7L);
        bus.setInternalNotes("Contract renewal due March 2027");

        BusResponse response = mapper.toResponse(bus);

        assertThat(response.id()).isEqualTo(7L);
        assertThat(response.busNumber()).isEqualTo("TS09AB1234");
        assertThat(response.displayType()).isEqualTo("AC Sleeper");
        // The record BusResponse has no component for the notes: nothing can leak
        assertThat(response.toString()).doesNotContain("Contract renewal");
    }

    @Test
    void requestNeverChangesTheIdOfAnExistingBus() {
        Bus existing = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);
        existing.setId(7L);
        existing.setInternalNotes("keep me");
        BusRequest request = new BusRequest("TS10MN4321", "Morning Star", BusType.SEATER, false, 40, 650.0);

        mapper.updateEntity(existing, request);

        assertThat(existing.getId()).isEqualTo(7L);                       // untouched
        assertThat(existing.getInternalNotes()).isEqualTo("keep me");     // untouched
        assertThat(existing.getBusNumber()).isEqualTo("TS10MN4321");      // updated
        assertThat(existing.getTotalSeats()).isEqualTo(40);               // updated
    }
}
```

**`SeatLayoutServiceTest.java`**

**Path:** `src/test/java/com/busgo/service/SeatLayoutServiceTest.java`

```java
package com.busgo.service;

import static org.assertj.core.api.Assertions.assertThat;

import java.util.List;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.Deck;
import com.busgo.model.Seat;

class SeatLayoutServiceTest {

    private final SeatLayoutService service = new SeatLayoutService();

    @Test
    @DisplayName("A 36-seat sleeper gets 18 lower seats (L1..L18) and 18 upper seats (U1..U18)")
    void sleeperBusGetsTwoDecks() {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);

        List<Seat> seats = service.buildSeats(bus);

        assertThat(seats).hasSize(36);
        assertThat(seats).filteredOn(s -> s.getDeck() == Deck.LOWER).hasSize(18);
        assertThat(seats).filteredOn(s -> s.getDeck() == Deck.UPPER).hasSize(18);
        assertThat(seats).extracting(Seat::getSeatNumber)
                .startsWith("L1", "L2")
                .contains("L18", "U1", "U18")
                .doesNotHaveDuplicates();
    }

    @Test
    @DisplayName("With an odd number of seats the lower deck gets the extra seat")
    void oddSleeperGivesTheExtraSeatToTheLowerDeck() {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 31, 1200.0);

        List<Seat> seats = service.buildSeats(bus);

        assertThat(seats).hasSize(31);
        assertThat(seats).filteredOn(s -> s.getDeck() == Deck.LOWER).hasSize(16);
        assertThat(seats).filteredOn(s -> s.getDeck() == Deck.UPPER).hasSize(15);
    }

    @Test
    @DisplayName("A 40-seat seater gets S1..S40, all on the lower deck")
    void seaterBusHasOneDeck() {
        Bus bus = new Bus("KA01CD5678", "SRS Travels", BusType.SEATER, false, 40, 650.0);

        List<Seat> seats = service.buildSeats(bus);

        assertThat(seats).hasSize(40);
        assertThat(seats).allMatch(s -> s.getDeck() == Deck.LOWER);
        assertThat(seats).extracting(Seat::getSeatNumber).startsWith("S1", "S2").endsWith("S40");
    }

    @Test
    @DisplayName("Every seat points to the bus it belongs to (the foreign key is ready)")
    void everySeatKnowsItsBus() {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);

        List<Seat> seats = service.buildSeats(bus);

        assertThat(seats).allSatisfy(seat -> assertThat(seat.getBus()).isSameAs(bus));
    }
}
```

**Explanation (for the class):**

- **No Spring is started.** `new SeatLayoutService()` is enough. These tests run in milliseconds.
- `@ParameterizedTest` + `@CsvSource`: one method, many data rows. The name pattern `{0}`, `{1}` shows the data in the report.
- **Boundaries** are tested on purpose (size 0, 50, 51; an odd number of seats).
- `assertThatThrownBy(...)` checks the **type and the message** of an exception.
- `filteredOn`, `extracting`, `allMatch`, `doesNotHaveDuplicates` are AssertJ tools for collections.

---

### 5.5 `BookingServiceTest.java` (NEW): Mockito, all the booking rules

**Path:** `src/test/java/com/busgo/service/BookingServiceTest.java`

```java
package com.busgo.service;

import static com.busgo.TestData.city;
import static com.busgo.TestData.route;
import static com.busgo.TestData.seat;
import static com.busgo.TestData.sleeperBus;
import static com.busgo.TestData.trip;
import static com.busgo.TestData.user;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyCollection;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;
import java.util.stream.IntStream;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.security.access.AccessDeniedException;

import com.busgo.dto.BookingRequest;
import com.busgo.dto.BookingResponse;
import com.busgo.dto.PassengerRequest;
import com.busgo.dto.PassengerResponse;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.BookingMapper;
import com.busgo.mapper.BusMapper;
import com.busgo.model.AppUser;
import com.busgo.model.BookedSeat;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Bus;
import com.busgo.model.Deck;
import com.busgo.model.Gender;
import com.busgo.model.Role;
import com.busgo.model.Route;
import com.busgo.model.Seat;
import com.busgo.model.Trip;
import com.busgo.repository.AppUserRepository;
import com.busgo.repository.BookedSeatRepository;
import com.busgo.repository.BookingRepository;
import com.busgo.repository.SeatRepository;
import com.busgo.repository.TripRepository;

import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.simple.SimpleMeterRegistry;

// A UNIT test: no Spring, no database. The five repositories are mocks.
@ExtendWith(MockitoExtension.class)
class BookingServiceTest {

    private static final String CUSTOMER_EMAIL = "ravi@example.com";

    @Mock private BookingRepository bookingRepository;
    @Mock private TripRepository tripRepository;
    @Mock private SeatRepository seatRepository;
    @Mock private BookedSeatRepository bookedSeatRepository;
    @Mock private AppUserRepository appUserRepository;

    // Real objects: simple, fast, and no reason to fake them
    private final MeterRegistry meterRegistry = new SimpleMeterRegistry();

    private BookingService bookingService;

    private Bus bus;
    private Trip trip;
    private AppUser customer;
    private Seat seatL1;
    private Seat seatL2;

    @BeforeEach
    void setUp() {
        bookingService = new BookingService(bookingRepository, tripRepository, seatRepository,
                bookedSeatRepository, appUserRepository,
                new BookingMapper(new BusMapper()), meterRegistry, 6);        // 6 = max seats per booking

        bus = sleeperBus(10L);
        Route route = route(1L, city(1L, "Hyderabad"), city(2L, "Bangalore"), 570, 570);
        trip = trip(1L, bus, route, LocalDateTime.now().plusDays(2), 1200.0);
        customer = user(2L, CUSTOMER_EMAIL, Role.CUSTOMER);
        seatL1 = seat(1L, "L1", Deck.LOWER, bus);
        seatL2 = seat(2L, "L2", Deck.LOWER, bus);
    }

    // ------------------------------------------------------------------
    // helpers
    // ------------------------------------------------------------------
    private void givenTheCustomerAndTheTripExist() {
        when(appUserRepository.findByEmailIgnoreCase(CUSTOMER_EMAIL)).thenReturn(Optional.of(customer));
        when(tripRepository.findById(1L)).thenReturn(Optional.of(trip));
    }

    private PassengerRequest passenger(String seatNumber) {
        return new PassengerRequest(seatNumber, "Passenger " + seatNumber, 30, Gender.MALE);
    }

    private BookingRequest requestFor(PassengerRequest... passengers) {
        return new BookingRequest(1L, "Ravi Kumar", "9876543210", CUSTOMER_EMAIL, List.of(passengers));
    }

    private double counter(String name) {
        return meterRegistry.get(name).counter().count();
    }

    private Booking existingBookingOf(AppUser owner) {
        Booking booking = new Booking();
        booking.setPnr("BGTEST0001");
        booking.setUser(owner);
        booking.setTrip(trip);
        booking.setContactName("Ravi Kumar");
        booking.setContactPhone("9876543210");
        booking.setContactEmail(CUSTOMER_EMAIL);
        booking.setStatus(BookingStatus.CONFIRMED);
        booking.setTotalAmount(1200.0);

        BookedSeat bookedSeat = new BookedSeat();
        bookedSeat.setTrip(trip);
        bookedSeat.setSeat(seatL1);
        bookedSeat.setPassengerName("Ravi Kumar");
        bookedSeat.setPassengerAge(28);
        bookedSeat.setGender(Gender.MALE);
        booking.addBookedSeat(bookedSeat);
        return booking;
    }

    // ------------------------------------------------------------------
    // createBooking: the happy path
    // ------------------------------------------------------------------
    @Test
    @DisplayName("Booking two free seats creates a CONFIRMED booking with a PNR and the right total")
    void bookingFreeSeatsSucceeds() {
        givenTheCustomerAndTheTripExist();
        when(seatRepository.findByBusIdAndSeatNumberIn(eq(10L), anyCollection())).thenReturn(List.of(seatL1, seatL2));
        // "save" returns the same object that it receives
        when(bookingRepository.saveAndFlush(any(Booking.class))).thenAnswer(invocation -> invocation.getArgument(0));

        BookingResponse response = bookingService.createBooking(requestFor(passenger("L1"), passenger("L2")), CUSTOMER_EMAIL);

        // What the customer gets back
        assertThat(response.pnr()).matches("^BG[A-Z2-9]{8}$");
        assertThat(response.status()).isEqualTo(BookingStatus.CONFIRMED);
        assertThat(response.totalAmount()).isEqualTo(2400.0);                       // 2 x 1200
        assertThat(response.passengers()).extracting(PassengerResponse::seatNumber).containsExactly("L1", "L2");

        // What was handed to the database
        ArgumentCaptor<Booking> captor = ArgumentCaptor.forClass(Booking.class);
        verify(bookingRepository).saveAndFlush(captor.capture());
        Booking saved = captor.getValue();
        assertThat(saved.getUser()).isSameAs(customer);                              // the ticket belongs to the logged-in user
        assertThat(saved.getTrip()).isSameAs(trip);
        assertThat(saved.getBookedSeats()).hasSize(2)
                .allSatisfy(bookedSeat -> assertThat(bookedSeat.getBooking()).isSameAs(saved));

        // The business metrics
        assertThat(counter("busgo.bookings.created")).isEqualTo(1.0);
        assertThat(counter("busgo.bookings.conflicts")).isEqualTo(0.0);
    }

    @Test
    @DisplayName("Seat numbers are normalised: ' l1 ' means L1")
    void seatNumbersAreNormalised() {
        givenTheCustomerAndTheTripExist();
        when(seatRepository.findByBusIdAndSeatNumberIn(eq(10L), anyCollection())).thenReturn(List.of(seatL1));
        when(bookingRepository.saveAndFlush(any(Booking.class))).thenAnswer(invocation -> invocation.getArgument(0));

        BookingResponse response = bookingService.createBooking(requestFor(passenger(" l1 ")), CUSTOMER_EMAIL);

        assertThat(response.passengers()).extracting(PassengerResponse::seatNumber).containsExactly("L1");
    }

    // ------------------------------------------------------------------
    // createBooking: every refusal
    // ------------------------------------------------------------------
    @Test
    void unknownTripGives404() {
        when(appUserRepository.findByEmailIgnoreCase(CUSTOMER_EMAIL)).thenReturn(Optional.of(customer));
        when(tripRepository.findById(1L)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(passenger("L1")), CUSTOMER_EMAIL))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessage("Trip not found with id 1");

        verify(bookingRepository, never()).saveAndFlush(any());
    }

    @Test
    void tripThatAlreadyDepartedCannotBeBooked() {
        trip.setDepartureTime(LocalDateTime.now().minusHours(1));
        givenTheCustomerAndTheTripExist();

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(passenger("L1")), CUSTOMER_EMAIL))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("This trip has already departed");

        verify(bookingRepository, never()).saveAndFlush(any());
    }

    @Test
    @DisplayName("Boundary: more than 6 seats in one booking is refused")
    void tooManySeatsAreRefused() {
        givenTheCustomerAndTheTripExist();
        PassengerRequest[] sevenPassengers = IntStream.rangeClosed(1, 7)
                .mapToObj(i -> passenger("L" + i))
                .toArray(PassengerRequest[]::new);

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(sevenPassengers), CUSTOMER_EMAIL))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("You can book at most 6 seats at a time");
    }

    @Test
    void sameSeatTwiceInOneRequestIsRefused() {
        givenTheCustomerAndTheTripExist();

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(passenger("L1"), passenger(" l1 ")), CUSTOMER_EMAIL))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Seat L1 is selected more than once");
    }

    @Test
    void seatThatDoesNotExistOnThisBusIsRefused() {
        givenTheCustomerAndTheTripExist();
        // The bus has L1, but not X9
        when(seatRepository.findByBusIdAndSeatNumberIn(eq(10L), anyCollection())).thenReturn(List.of(seatL1));

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(passenger("L1"), passenger("X9")), CUSTOMER_EMAIL))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Seat(s) [X9] do not exist on this bus");

        verify(bookingRepository, never()).saveAndFlush(any());
    }

    @Test
    @DisplayName("A seat that is already booked gives a 409, saves nothing, and is counted")
    void seatAlreadyBookedIsRefusedWithConflict() {
        givenTheCustomerAndTheTripExist();
        when(seatRepository.findByBusIdAndSeatNumberIn(eq(10L), anyCollection())).thenReturn(List.of(seatL1, seatL2));
        // The database says: seat id 2 (L2) is already booked on this trip
        when(bookedSeatRepository.findBookedSeatIds(eq(1L), anyCollection())).thenReturn(List.of(2L));

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(passenger("L1"), passenger("L2")), CUSTOMER_EMAIL))
                .isInstanceOf(ConflictException.class)
                .hasMessage("Seat(s) [L2] already booked. Please choose other seats.");

        // ALL-OR-NOTHING: not even the free seat L1 was saved
        verify(bookingRepository, never()).saveAndFlush(any());
        assertThat(counter("busgo.bookings.conflicts")).isEqualTo(1.0);
        assertThat(counter("busgo.bookings.created")).isEqualTo(0.0);
    }

    @Test
    @DisplayName("Race condition: the unique key fails at save time and becomes a friendly 409")
    void losingTheRaceForASeatIsAConflict() {
        givenTheCustomerAndTheTripExist();
        when(seatRepository.findByBusIdAndSeatNumberIn(eq(10L), anyCollection())).thenReturn(List.of(seatL1));
        // The check passed (nobody had booked it yet), but at save time somebody else was faster
        when(bookingRepository.saveAndFlush(any(Booking.class)))
                .thenThrow(new DataIntegrityViolationException("Duplicate entry '1-1' for key 'uk_trip_seat'"));

        assertThatThrownBy(() -> bookingService.createBooking(requestFor(passenger("L1")), CUSTOMER_EMAIL))
                .isInstanceOf(ConflictException.class)
                .hasMessageContaining("just booked by someone else");

        assertThat(counter("busgo.bookings.conflicts")).isEqualTo(1.0);
        assertThat(counter("busgo.bookings.created")).isEqualTo(0.0);
    }

    // ------------------------------------------------------------------
    // reading tickets: who may see what
    // ------------------------------------------------------------------
    @Test
    void ownerCanReadHisTicketEvenIfTheEmailHasCapitalLetters() {
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(existingBookingOf(customer)));

        BookingResponse response = bookingService.getBookingByPnr("bgtest0001", "RAVI@Example.com", false);

        assertThat(response.pnr()).isEqualTo("BGTEST0001");
    }

    @Test
    @DisplayName("Another customer cannot read the ticket (IDOR protection)")
    void otherCustomerIsRefused() {
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(existingBookingOf(customer)));

        assertThatThrownBy(() -> bookingService.getBookingByPnr("BGTEST0001", "sita@example.com", false))
                .isInstanceOf(AccessDeniedException.class);
    }

    @Test
    void adminCanReadAnyTicket() {
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(existingBookingOf(customer)));

        BookingResponse response = bookingService.getBookingByPnr("BGTEST0001", "admin@example.com", true);

        assertThat(response.pnr()).isEqualTo("BGTEST0001");
    }

    @Test
    @DisplayName("An old booking without an owner can only be read by an admin")
    void ticketWithoutOwnerIsAdminOnly() {
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(existingBookingOf(null)));

        assertThatThrownBy(() -> bookingService.getBookingByPnr("BGTEST0001", CUSTOMER_EMAIL, false))
                .isInstanceOf(AccessDeniedException.class);
        assertThat(bookingService.getBookingByPnr("BGTEST0001", "admin@example.com", true).pnr()).isEqualTo("BGTEST0001");
    }

    @Test
    void unknownPnrGives404() {
        when(bookingRepository.findByPnr("NOSUCHPNR")).thenReturn(Optional.empty());

        assertThatThrownBy(() -> bookingService.getBookingByPnr("nosuchpnr", CUSTOMER_EMAIL, false))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessage("Booking not found with PNR nosuchpnr");
    }

    @Test
    void myBookingsReturnsTheTicketsOfTheUser() {
        when(bookingRepository.findByUserEmailIgnoreCaseOrderByCreatedAtDesc(CUSTOMER_EMAIL))
                .thenReturn(List.of(existingBookingOf(customer)));

        List<BookingResponse> mine = bookingService.getMyBookings(CUSTOMER_EMAIL);

        assertThat(mine).hasSize(1);
        assertThat(mine.get(0).pnr()).isEqualTo("BGTEST0001");
    }
}
```

**Explanation (walk through it):**

- `@ExtendWith(MockitoExtension.class)` creates the `@Mock` fields before every test.
- In `setUp()` we build the service **by hand** with the mocks, the **real** `BookingMapper` and a **real** `SimpleMeterRegistry`. The last argument `6` is the maximum number of seats (the `@Value` from Day 2, passed directly).
- Every business rule of Day 10 and Day 12 has its own test: success, normalising, unknown trip, departed trip, the **boundary** of 6 seats, duplicate seat, unknown seat, **seat already booked**, **race lost**, owner, other customer, admin, no owner, unknown PNR.
- **`verify(bookingRepository, never()).saveAndFlush(any())`** proves that nothing was saved when a rule refused the request (**all-or-nothing**).
- `thenAnswer(invocation -> invocation.getArgument(0))` makes the fake `saveAndFlush` return what it received, like the real one.
- `ArgumentCaptor` lets us inspect the `Booking` that was passed to the database: the user, the trip, and the passengers are right.
- The race test makes the mock **throw** the same exception MySQL throws for the unique key, and checks that our code converts it.
- A test only stubs what it really needs. Mockito's strict mode would complain about unused stubs.

---

### 5.6 Repository tests with `@DataJpaTest`

**`BookedSeatRepositoryTest.java`**

**Path:** `src/test/java/com/busgo/repository/BookedSeatRepositoryTest.java`

```java
package com.busgo.repository;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatCode;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.time.LocalDateTime;
import java.util.List;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.test.context.ActiveProfiles;

import com.busgo.dto.TripSeatCount;
import com.busgo.model.BookedSeat;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.City;
import com.busgo.model.Deck;
import com.busgo.model.Gender;
import com.busgo.model.Route;
import com.busgo.model.Seat;
import com.busgo.model.Trip;

// Starts ONLY the database layer (entities + repositories + H2). Every test is rolled back at the end.
@DataJpaTest
@ActiveProfiles("test")
class BookedSeatRepositoryTest {

    @Autowired private TestEntityManager em;                  // saves test data directly
    @Autowired private BookedSeatRepository bookedSeatRepository;
    @Autowired private BookingRepository bookingRepository;

    private Trip tripToday;        // the bus, on its first day
    private Trip tripTomorrow;     // the SAME bus, the next day
    private Seat seatL1;
    private Seat seatL2;
    private Seat seatL3;

    @BeforeEach
    void setUp() {
        City hyderabad = em.persist(new City("Hyderabad", "Telangana", true));
        City bangalore = em.persist(new City("Bangalore", "Karnataka", true));
        Route route = em.persist(new Route(hyderabad, bangalore, 570, 570));

        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);
        bus.addSeat(new Seat("L1", Deck.LOWER));
        bus.addSeat(new Seat("L2", Deck.LOWER));
        bus.addSeat(new Seat("L3", Deck.LOWER));
        em.persist(bus);                                      // the seats are saved too (cascade)
        seatL1 = bus.getSeats().get(0);
        seatL2 = bus.getSeats().get(1);
        seatL3 = bus.getSeats().get(2);

        LocalDateTime departure = LocalDateTime.of(2030, 1, 10, 21, 0);
        tripToday = em.persist(newTrip(bus, route, departure));
        tripTomorrow = em.persist(newTrip(bus, route, departure.plusDays(1)));
        em.flush();
    }

    private Trip newTrip(Bus bus, Route route, LocalDateTime departure) {
        Trip trip = new Trip();
        trip.setBus(bus);
        trip.setRoute(route);
        trip.setDepartureTime(departure);
        trip.setArrivalTime(departure.plusMinutes(570));
        trip.setFare(1200.0);
        return trip;
    }

    private Booking newBooking(String pnr, Trip trip, Seat... seats) {
        Booking booking = new Booking();
        booking.setPnr(pnr);
        booking.setTrip(trip);
        booking.setContactName("Ravi Kumar");
        booking.setContactPhone("9876543210");
        booking.setContactEmail("ravi@example.com");
        booking.setStatus(BookingStatus.CONFIRMED);
        booking.setTotalAmount(1200.0 * seats.length);

        for (Seat seat : seats) {
            BookedSeat bookedSeat = new BookedSeat();
            bookedSeat.setTrip(trip);
            bookedSeat.setSeat(seat);
            bookedSeat.setPassengerName("Passenger " + seat.getSeatNumber());
            bookedSeat.setPassengerAge(30);
            bookedSeat.setGender(Gender.MALE);
            booking.addBookedSeat(bookedSeat);
        }
        return booking;
    }

    // ------------------------------------------------------------------
    // The most important test of Day 10: the DATABASE refuses a double booking
    // ------------------------------------------------------------------
    @Test
    @DisplayName("The unique key (trip_id, seat_id) refuses the same seat twice on one trip")
    void sameSeatCannotBeBookedTwiceOnOneTrip() {
        bookingRepository.saveAndFlush(newBooking("BGTEST0001", tripToday, seatL1));

        Booking second = newBooking("BGTEST0002", tripToday, seatL1);       // the same seat, the same trip

        // This is exactly the exception that BookingService turns into a friendly 409
        assertThatThrownBy(() -> bookingRepository.saveAndFlush(second))
                .isInstanceOf(DataIntegrityViolationException.class);
    }

    @Test
    @DisplayName("The same seat on ANOTHER trip (another day) is allowed")
    void sameSeatOnAnotherTripIsAllowed() {
        bookingRepository.saveAndFlush(newBooking("BGTEST0001", tripToday, seatL1));

        assertThatCode(() -> bookingRepository.saveAndFlush(newBooking("BGTEST0002", tripTomorrow, seatL1)))
                .doesNotThrowAnyException();
    }

    // ------------------------------------------------------------------
    // The queries that the availability logic uses
    // ------------------------------------------------------------------
    @Test
    void findsTheBookedSeatIdsOfOneTripOnly() {
        bookingRepository.saveAndFlush(newBooking("BGTEST0001", tripToday, seatL1, seatL2));
        bookingRepository.saveAndFlush(newBooking("BGTEST0002", tripTomorrow, seatL3));

        assertThat(bookedSeatRepository.findBookedSeatIdsByTripId(tripToday.getId()))
                .containsExactlyInAnyOrder(seatL1.getId(), seatL2.getId());
        assertThat(bookedSeatRepository.findBookedSeatIdsByTripId(tripTomorrow.getId()))
                .containsExactly(seatL3.getId());
    }

    @Test
    void tellsWhichOfTheRequestedSeatsAreTaken() {
        bookingRepository.saveAndFlush(newBooking("BGTEST0001", tripToday, seatL2));

        List<Long> taken = bookedSeatRepository.findBookedSeatIds(
                tripToday.getId(), List.of(seatL1.getId(), seatL2.getId(), seatL3.getId()));

        assertThat(taken).containsExactly(seatL2.getId());
    }

    @Test
    @DisplayName("ONE grouped query counts the booked seats of many trips")
    void countsBookedSeatsPerTrip() {
        bookingRepository.saveAndFlush(newBooking("BGTEST0001", tripToday, seatL1, seatL2));
        bookingRepository.saveAndFlush(newBooking("BGTEST0002", tripTomorrow, seatL1));

        List<TripSeatCount> counts = bookedSeatRepository.countBookedSeatsByTripIds(
                List.of(tripToday.getId(), tripTomorrow.getId()));

        assertThat(counts).containsExactlyInAnyOrder(
                new TripSeatCount(tripToday.getId(), 2L),
                new TripSeatCount(tripTomorrow.getId(), 1L));
    }

    @Test
    void tripWithoutBookingsIsNotInTheCountResult() {
        List<TripSeatCount> counts = bookedSeatRepository.countBookedSeatsByTripIds(List.of(tripToday.getId()));

        assertThat(counts).isEmpty();       // the service treats "missing" as 0
    }
}
```

**`TripRepositoryTest.java`**

**Path:** `src/test/java/com/busgo/repository/TripRepositoryTest.java`

```java
package com.busgo.repository;

import static org.assertj.core.api.Assertions.assertThat;

import java.time.LocalDateTime;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;
import org.springframework.test.context.ActiveProfiles;

import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.City;
import com.busgo.model.Route;
import com.busgo.model.Trip;

@DataJpaTest
@ActiveProfiles("test")
class TripRepositoryTest {

    // The existing trip of bus 1 runs from this moment for 570 minutes
    private static final LocalDateTime EXISTING_DEPARTURE = LocalDateTime.of(2030, 1, 10, 21, 0);

    @Autowired private TestEntityManager em;
    @Autowired private TripRepository tripRepository;

    private Bus busWithTrip;
    private Bus busWithoutTrip;

    @BeforeEach
    void setUp() {
        City hyderabad = em.persist(new City("Hyderabad", "Telangana", true));
        City bangalore = em.persist(new City("Bangalore", "Karnataka", true));
        Route route = em.persist(new Route(hyderabad, bangalore, 570, 570));

        busWithTrip = em.persist(new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0));
        busWithoutTrip = em.persist(new Bus("KA01CD5678", "SRS Travels", BusType.SEATER, false, 40, 650.0));

        Trip trip = new Trip();
        trip.setBus(busWithTrip);
        trip.setRoute(route);
        trip.setDepartureTime(EXISTING_DEPARTURE);
        trip.setArrivalTime(EXISTING_DEPARTURE.plusMinutes(570));
        trip.setFare(1200.0);
        em.persist(trip);
        em.flush();
    }

    // The existing trip covers minute 0 to minute 570 (counted from its departure).
    // Each line is ONE new trip: where it starts, where it ends, and whether it overlaps.
    @ParameterizedTest(name = "new trip from minute {0} to {1} -> overlap = {2}")
    @CsvSource({
            "120,  690,  true",     // starts while the bus is still running
            "-60,  60,   true",     // ends while the bus is already running
            "100,  200,  true",     // completely inside the existing trip
            "-60,  700,  true",     // completely around the existing trip
            "-300, 0,    false",    // ends EXACTLY when the existing trip starts: touching is OK
            "570,  1140, false",    // starts EXACTLY when the existing trip ends: touching is OK
            "600,  1200, false"     // clearly after
    })
    void detectsOverlappingTripsOfTheSameBus(int startMinute, int endMinute, boolean expected) {
        LocalDateTime departure = EXISTING_DEPARTURE.plusMinutes(startMinute);
        LocalDateTime arrival = EXISTING_DEPARTURE.plusMinutes(endMinute);

        boolean overlaps = tripRepository.existsOverlappingTrip(busWithTrip.getId(), departure, arrival);

        assertThat(overlaps).isEqualTo(expected);
    }

    @Test
    void anotherBusIsNeverInConflict() {
        // The exact same time, but a different bus
        boolean overlaps = tripRepository.existsOverlappingTrip(
                busWithoutTrip.getId(), EXISTING_DEPARTURE, EXISTING_DEPARTURE.plusMinutes(570));

        assertThat(overlaps).isFalse();
    }

    @Test
    void knowsWhichBusesHaveTrips() {
        assertThat(tripRepository.existsByBusId(busWithTrip.getId())).isTrue();
        assertThat(tripRepository.existsByBusId(busWithoutTrip.getId())).isFalse();
    }
}
```

**Explanation:**

- **`@DataJpaTest`** starts only the JPA part. It replaces the database by **H2**. The `TestEntityManager` (`em`) saves test data directly.
- Each test is **rolled back**, so the next test starts with a clean database.
- `bus.addSeat(...)` + `em.persist(bus)` saves the seats through the **cascade** (Day 7).
- `sameSeatCannotBeBookedTwiceOnOneTrip` is the **proof of Day 10**: with the `@UniqueConstraint` on `BookedSeat`, saving the same seat twice for one trip throws `DataIntegrityViolationException`. The service's friendly 409 depends on exactly this behaviour.
- `saveAndFlush` makes Hibernate run the SQL **now** (otherwise the violation would only show up when the test ends).
- The overlap test uses **boundaries**: two trips that only **touch** (one ends exactly when the other starts) are **allowed**. This is the kind of bug (`<` vs `<=`) that unit tests catch.
- `existsOverlappingTrip` returns a `boolean` from a `select count(t) > 0` query. We test it against a real database engine, which a Mockito test cannot do.

---

### 5.7 `BusControllerWebMvcTest.java` (NEW): the web layer and security

**Path:** `src/test/java/com/busgo/controller/BusControllerWebMvcTest.java`

```java
package com.busgo.controller;

import static org.hamcrest.Matchers.endsWith;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.util.List;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.model.BusType;
import com.busgo.security.CorsConfig;
import com.busgo.security.JwtService;
import com.busgo.security.RestAccessDeniedHandler;
import com.busgo.security.RestAuthenticationEntryPoint;
import com.busgo.security.SecurityConfig;
import com.busgo.service.BusService;

// Starts ONLY the web layer: BusController, GlobalExceptionHandler, filters, Jackson.
// Our SecurityConfig is a @Configuration, so it is NOT included automatically: we @Import it.
@WebMvcTest(BusController.class)
@Import({SecurityConfig.class, RestAuthenticationEntryPoint.class, RestAccessDeniedHandler.class, CorsConfig.class})
@ActiveProfiles("test")
class BusControllerWebMvcTest {

    private static final String VALID_BUS = """
            {
              "busNumber": "TS10MN4321",
              "operatorName": "Morning Star Travels",
              "busType": "SLEEPER",
              "ac": true,
              "totalSeats": 36,
              "pricePerSeat": 1350.0
            }
            """;

    @Autowired private MockMvc mockMvc;

    // The service and the JWT service are replaced by mocks: only the WEB layer is tested here
    @MockitoBean private BusService busService;
    @MockitoBean private JwtService jwtService;

    private BusResponse sampleBus(Long id) {
        return new BusResponse(id, "TS10MN4321", "Morning Star Travels", BusType.SLEEPER, true, 36, 1350.0, "AC Sleeper");
    }

    // ------------------------------------------------------------------
    // security
    // ------------------------------------------------------------------
    @Test
    @DisplayName("Not logged in: 401 with our standard JSON")
    void anonymousUserGets401() throws Exception {
        mockMvc.perform(get("/api/buses"))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.status").value(401))
                .andExpect(jsonPath("$.message").value("Authentication is required. Please log in."));
    }

    @Test
    @WithMockUser(roles = "CUSTOMER")
    @DisplayName("Logged in as a customer: 403 (the bus API is for admins)")
    void customerGets403() throws Exception {
        mockMvc.perform(get("/api/buses"))
                .andExpect(status().isForbidden())
                .andExpect(jsonPath("$.message").value("You do not have permission to access this resource"));

        verifyNoInteractions(busService);          // the controller was never even reached
    }

    // ------------------------------------------------------------------
    // the happy paths
    // ------------------------------------------------------------------
    @Test
    @WithMockUser(roles = "ADMIN")
    void adminSeesTheBuses() throws Exception {
        when(busService.getAllBuses(any(), any(), any())).thenReturn(List.of(sampleBus(7L)));

        mockMvc.perform(get("/api/buses"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(1))
                .andExpect(jsonPath("$[0].busNumber").value("TS10MN4321"))
                .andExpect(jsonPath("$[0].displayType").value("AC Sleeper"));
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    @DisplayName("Creating a bus: 201 and a Location header with the new id")
    void adminCanCreateABus() throws Exception {
        when(busService.addBus(any(BusRequest.class))).thenReturn(sampleBus(7L));

        mockMvc.perform(post("/api/buses").contentType(MediaType.APPLICATION_JSON).content(VALID_BUS))
                .andExpect(status().isCreated())
                .andExpect(header().string("Location", endsWith("/api/buses/7")))
                .andExpect(jsonPath("$.id").value(7));
    }

    // ------------------------------------------------------------------
    // validation and error handling (Day 9)
    // ------------------------------------------------------------------
    @Test
    @WithMockUser(roles = "ADMIN")
    @DisplayName("An empty body: 400 with one error for each of the 6 required fields; the service is not called")
    void emptyBodyGivesValidationErrors() throws Exception {
        mockMvc.perform(post("/api/buses").contentType(MediaType.APPLICATION_JSON).content("{}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status").value(400))
                .andExpect(jsonPath("$.fieldErrors.length()").value(6))
                .andExpect(jsonPath("$.fieldErrors[?(@.field == 'busNumber')].message").value("Bus number is required"));

        verifyNoInteractions(busService);
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void badBusNumberIsExplainedToTheClient() throws Exception {
        String badNumber = VALID_BUS.replace("TS10MN4321", "abc");

        mockMvc.perform(post("/api/buses").contentType(MediaType.APPLICATION_JSON).content(badNumber))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.fieldErrors[0].field").value("busNumber"))
                .andExpect(jsonPath("$.fieldErrors[0].message")
                        .value("Bus number must look like TS09AB1234 (capital letters)"));
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    @DisplayName("An exception from the service becomes a 404 in our standard format")
    void missingBusGives404() throws Exception {
        when(busService.getBusById(99L)).thenThrow(new ResourceNotFoundException("Bus", 99L));

        mockMvc.perform(get("/api/buses/99"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.status").value(404))
                .andExpect(jsonPath("$.error").value("Not Found"))
                .andExpect(jsonPath("$.message").value("Bus not found with id 99"))
                .andExpect(jsonPath("$.path").value("/api/buses/99"));
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void textInsteadOfANumberGives400() throws Exception {
        mockMvc.perform(get("/api/buses/abc"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("Parameter 'id' must be of type Long"));
    }
}
```

**Explanation:**

- `@WebMvcTest(BusController.class)` starts **only** the web layer for this controller. It is fast.
- `@MockitoBean` (Spring Boot 3.4+) puts a Mockito **mock** into the Spring context. The controller thinks it talks to a real `BusService`. (On Spring Boot 3.3 or older use `@MockBean` from `org.springframework.boot.test.mock.mockito`.)
- `@Import(SecurityConfig.class, ...)` brings our real security rules into the slice, with the two JSON handlers and the CORS bean. `SecurityConfig` needs a `JwtService`, so we provide a mock.
- `@WithMockUser(roles = "ADMIN")` pretends that an admin is logged in (no token needed). Without an annotation the request is anonymous.
- `jsonPath("$.fieldErrors.length()")`, `[?(@.field == 'busNumber')]` read the JSON answer.
- `verifyNoInteractions(busService)` proves that **security and validation stopped the request before the service was called**.
- These tests check the **contract** of our API: status codes, JSON shape and messages, all of which a front-end developer depends on.

---

### 5.8 `BookingFlowIntegrationTest.java` (NEW): the whole journey

**Path:** `src/test/java/com/busgo/integration/BookingFlowIntegrationTest.java`

```java
package com.busgo.integration;

import static org.assertj.core.api.Assertions.assertThat;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.time.LocalDateTime;
import java.util.Arrays;
import java.util.stream.Collectors;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.model.AppUser;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.City;
import com.busgo.model.Role;
import com.busgo.model.Route;
import com.busgo.model.Trip;
import com.busgo.repository.AppUserRepository;
import com.busgo.repository.BusRepository;
import com.busgo.repository.CityRepository;
import com.busgo.repository.RouteRepository;
import com.busgo.repository.TripRepository;
import com.busgo.service.SeatLayoutService;
import com.jayway.jsonpath.JsonPath;

// The WHOLE application (security, JWT, controllers, services, JPA) on an H2 database.
// @Transactional: every test is rolled back at the end, so the tests do not disturb each other.
@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class BookingFlowIntegrationTest {

    @Autowired private MockMvc mockMvc;
    @Autowired private CityRepository cityRepository;
    @Autowired private RouteRepository routeRepository;
    @Autowired private BusRepository busRepository;
    @Autowired private TripRepository tripRepository;
    @Autowired private AppUserRepository userRepository;
    @Autowired private SeatLayoutService seatLayoutService;
    @Autowired private PasswordEncoder passwordEncoder;

    private Trip trip;

    @BeforeEach
    void setUp() {
        // The test builds exactly the data it needs (the dev sample data does not exist in the test profile)
        City hyderabad = cityRepository.save(new City("Hyderabad", "Telangana", true));
        City bangalore = cityRepository.save(new City("Bangalore", "Karnataka", true));
        Route route = routeRepository.save(new Route(hyderabad, bangalore, 570, 570));

        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);
        bus.getSeats().addAll(seatLayoutService.buildSeats(bus));
        bus = busRepository.save(bus);

        LocalDateTime departure = LocalDateTime.now().plusDays(2);
        trip = new Trip();
        trip.setBus(bus);
        trip.setRoute(route);
        trip.setDepartureTime(departure);
        trip.setArrivalTime(departure.plusMinutes(570));
        trip.setFare(1200.0);
        trip = tripRepository.save(trip);

        createUser("Ravi Kumar", "ravi@example.com", "Customer@123", Role.CUSTOMER);
        createUser("Sita Devi", "sita@example.com", "Customer@123", Role.CUSTOMER);
        createUser("Admin", "admin@example.com", "Admin@123", Role.ADMIN);
    }

    // ------------------------------------------------------------------
    // helpers
    // ------------------------------------------------------------------
    private void createUser(String name, String email, String password, Role role) {
        AppUser user = new AppUser();
        user.setName(name);
        user.setEmail(email);
        user.setPassword(passwordEncoder.encode(password));
        user.setRole(role);
        userRepository.save(user);
    }

    // Logs in through the REAL endpoint and returns the JWT
    private String loginAndGetToken(String email, String password) throws Exception {
        String body = mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"email\":\"" + email + "\",\"password\":\"" + password + "\"}"))
                .andExpect(status().isOk())
                .andReturn().getResponse().getContentAsString();
        return JsonPath.read(body, "$.accessToken");
    }

    private String bookingJson(String... seatNumbers) {
        String passengers = Arrays.stream(seatNumbers)
                .map(seat -> "{\"seatNumber\":\"" + seat + "\",\"name\":\"Passenger " + seat
                        + "\",\"age\":30,\"gender\":\"MALE\"}")
                .collect(Collectors.joining(","));
        return "{\"tripId\":" + trip.getId() + ",\"contactName\":\"Ravi Kumar\","
                + "\"contactPhone\":\"9876543210\",\"contactEmail\":\"ravi@example.com\","
                + "\"passengers\":[" + passengers + "]}";
    }

    private String bookAndGetPnr(String token, String... seatNumbers) throws Exception {
        String response = mockMvc.perform(post("/api/bookings")
                        .header("Authorization", "Bearer " + token)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(bookingJson(seatNumbers)))
                .andExpect(status().isCreated())
                .andReturn().getResponse().getContentAsString();
        return JsonPath.read(response, "$.pnr");
    }

    // ------------------------------------------------------------------
    // register and login
    // ------------------------------------------------------------------
    @Test
    @DisplayName("Register creates a CUSTOMER, never returns the password, and stores a BCrypt hash")
    void registerCreatesACustomerAndHidesThePassword() throws Exception {
        mockMvc.perform(post("/api/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"name\":\"New User\",\"email\":\"new@example.com\",\"password\":\"Secret@123\"}"))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.email").value("new@example.com"))
                .andExpect(jsonPath("$.role").value("CUSTOMER"))
                .andExpect(jsonPath("$.password").doesNotExist());

        AppUser saved = userRepository.findByEmailIgnoreCase("new@example.com").orElseThrow();
        assertThat(saved.getPassword()).isNotEqualTo("Secret@123").startsWith("$2a$");
    }

    @Test
    void registeringTheSameEmailTwiceGives409() throws Exception {
        mockMvc.perform(post("/api/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"name\":\"Copy\",\"email\":\"ravi@example.com\",\"password\":\"Secret@123\"}"))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.message").value("An account with this email already exists"));
    }

    @Test
    void loginGivesATokenAndWrongPasswordGives401() throws Exception {
        mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"email\":\"ravi@example.com\",\"password\":\"Customer@123\"}"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.accessToken").isNotEmpty())
                .andExpect(jsonPath("$.tokenType").value("Bearer"));

        mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"email\":\"ravi@example.com\",\"password\":\"wrong-password\"}"))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.message").value("Invalid email or password"));
    }

    // ------------------------------------------------------------------
    // security rules with real tokens
    // ------------------------------------------------------------------
    @Test
    @DisplayName("The admin API: no token = 401, customer token = 403, admin token = 200")
    void adminApiNeedsTheAdminRole() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isUnauthorized());

        mockMvc.perform(get("/api/admin/users")
                        .header("Authorization", "Bearer " + loginAndGetToken("ravi@example.com", "Customer@123")))
                .andExpect(status().isForbidden());

        mockMvc.perform(get("/api/admin/users")
                        .header("Authorization", "Bearer " + loginAndGetToken("admin@example.com", "Admin@123")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(3))
                .andExpect(jsonPath("$[0].password").doesNotExist());
    }

    @Test
    @DisplayName("A broken or tampered token is refused with 401")
    void brokenTokenGives401() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String tampered = token.substring(0, token.length() - 3) + "abc";       // the signature no longer matches

        mockMvc.perform(get("/api/bookings/my").header("Authorization", "Bearer " + tampered))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.message").value("Invalid token. Please log in again."));

        mockMvc.perform(get("/api/bookings/my").header("Authorization", "Bearer garbage"))
                .andExpect(status().isUnauthorized());
    }

    // ------------------------------------------------------------------
    // booking
    // ------------------------------------------------------------------
    @Test
    void anonymousUserCannotBook() throws Exception {
        mockMvc.perform(post("/api/bookings")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(bookingJson("L1")))
                .andExpect(status().isUnauthorized());
    }

    @Test
    @DisplayName("A customer books two seats: ticket, total, and the seats become unavailable")
    void customerBooksSeatsAndTheyBecomeUnavailable() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");

        mockMvc.perform(post("/api/bookings")
                        .header("Authorization", "Bearer " + token)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(bookingJson("L1", "L2")))
                .andExpect(status().isCreated())
                .andExpect(header().exists("Location"))
                .andExpect(jsonPath("$.status").value("CONFIRMED"))
                .andExpect(jsonPath("$.totalAmount").value(2400.0))
                .andExpect(jsonPath("$.passengers.length()").value(2));

        // The seat map (public) now shows L1 and L2 as booked, and L3 as free
        mockMvc.perform(get("/api/trips/{id}/seats", trip.getId()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(36))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L1')].available").value(false))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L2')].available").value(false))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L3')].available").value(true));

        // The trip says 34 of 36 seats are left
        mockMvc.perform(get("/api/trips/{id}", trip.getId()))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.availableSeats").value(34));
    }

    @Test
    @DisplayName("A second customer cannot book a seat that is already taken")
    void sameSeatCannotBeBookedTwice() throws Exception {
        bookAndGetPnr(loginAndGetToken("ravi@example.com", "Customer@123"), "L1");

        mockMvc.perform(post("/api/bookings")
                        .header("Authorization", "Bearer " + loginAndGetToken("sita@example.com", "Customer@123"))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(bookingJson("L1")))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.status").value(409))
                .andExpect(jsonPath("$.message").isNotEmpty());
    }

    @Test
    void invalidBookingDataGivesOurStandardErrorBody() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");

        mockMvc.perform(post("/api/bookings")
                        .header("Authorization", "Bearer " + token)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"tripId\":" + trip.getId() + ",\"passengers\":[]}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status").value(400))
                .andExpect(jsonPath("$.fieldErrors").isNotEmpty());
    }

    // ------------------------------------------------------------------
    // who may see which ticket
    // ------------------------------------------------------------------
    @Test
    @DisplayName("Tickets: the owner and the admin can read them, another customer gets 403, anonymous gets 401")
    void customersCannotReadEachOthersTickets() throws Exception {
        String pnr = bookAndGetPnr(loginAndGetToken("ravi@example.com", "Customer@123"), "L5");

        mockMvc.perform(get("/api/bookings/{pnr}", pnr)
                        .header("Authorization", "Bearer " + loginAndGetToken("ravi@example.com", "Customer@123")))
                .andExpect(status().isOk());

        mockMvc.perform(get("/api/bookings/{pnr}", pnr)
                        .header("Authorization", "Bearer " + loginAndGetToken("admin@example.com", "Admin@123")))
                .andExpect(status().isOk());

        mockMvc.perform(get("/api/bookings/{pnr}", pnr)
                        .header("Authorization", "Bearer " + loginAndGetToken("sita@example.com", "Customer@123")))
                .andExpect(status().isForbidden());

        mockMvc.perform(get("/api/bookings/{pnr}", pnr))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void myBookingsContainsOnlyTheOwnTickets() throws Exception {
        bookAndGetPnr(loginAndGetToken("ravi@example.com", "Customer@123"), "L7");

        mockMvc.perform(get("/api/bookings/my")
                        .header("Authorization", "Bearer " + loginAndGetToken("ravi@example.com", "Customer@123")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(1));

        mockMvc.perform(get("/api/bookings/my")
                        .header("Authorization", "Bearer " + loginAndGetToken("sita@example.com", "Customer@123")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(0));
    }
}
```

**Explanation:**

- `@SpringBootTest` starts the **real application** (all beans, real security, real JWT). `@AutoConfigureMockMvc` gives us a `MockMvc` that sends requests **in-process**, without opening a port.
- `@ActiveProfiles("test")`: H2 and the test secret. The sample-data `DataInitializer` is not created, so `setUp()` builds its own data.
- `@Transactional` on the **test class**: Spring starts a transaction for each test and **rolls it back** afterwards (MockMvc runs in the same thread, so the application joins that transaction). That is why the tests do not leave data behind.
- `loginAndGetToken` uses the **real login endpoint**, takes the `accessToken` out of the JSON with JsonPath, and the tests send it as `Authorization: Bearer ...`. So **security, BCrypt and the JWT filter** are all really exercised.
- The tests follow the story of Days 9 to 14: register, login, the 401 / 403 rules, tamper-proof tokens, booking, availability (36 → 34), conflict, validation format, ticket ownership, "my bookings".
- The conflict test checks the **status code and the standard shape** only, not the exact words: the **service rule** (unit test) and the **database rule** (repository test) each have their own tests. Together they give layered protection.
- We deliberately do **not** call the search endpoint here: its `(:ac is null or ...)` query is not reliable on H2 (see section 2.8).

---

### 5.9 `BusgoApplicationTests.java` (CHANGED)

**Path:** `src/test/java/com/busgo/BusgoApplicationTests.java`

```java
package com.busgo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;

// "Does the whole application start?"  Uses H2 (test profile): MySQL does not need to run.
@SpringBootTest
@ActiveProfiles("test")
class BusgoApplicationTests {

    @Test
    void contextLoads() {
    }

}
```

**Explanation:** this is the test that Spring Initializr created on Day 1. Since Day 5 it needed MySQL. With `@ActiveProfiles("test")` it starts the whole application on H2. If any bean is wrongly configured, this tiny test fails first.

---

## 6. How to Run and Test

### 6.1 Run all tests in Eclipse

1. Right-click the project `busgo` (or the folder `src/test/java`) → **Run As → JUnit Test**.
2. The **JUnit view** opens: a tree of packages, classes and tests, and a bar on top.

```
Runs: 76/76     Errors: 0     Failures: 0          [ ===== green bar ===== ]

 com.busgo
   BusgoApplicationTests
   util.TimeUtilsTest              (6)
   util.PnrGeneratorTest           (2)
   util.PagingUtilsTest            (8)
   mapper.BusMapperTest            (6)
   service.SeatLayoutServiceTest   (4)
   service.BookingServiceTest      (15)
   repository.BookedSeatRepositoryTest  (6)
   repository.TripRepositoryTest        (9)
   controller.BusControllerWebMvcTest   (8)
   integration.BookingFlowIntegrationTest (11)
```

3. **Stop MySQL** (Services → MySQL → Stop) and run again. **Everything still passes.** The tests do not need MySQL. Start it again afterwards.
4. Look at the times next to each class: the unit tests need milliseconds, the integration test needs a few seconds (this is the pyramid in numbers).
5. Run **one** test: right-click a method name in the editor → **Run As → JUnit Test**. Run one class: right-click the class.

### 6.2 Run with Maven

In Eclipse: right-click the project → **Run As → Maven test**. Or on the command line, in the project folder:

```
mvn test
```

You see lines such as:

```
[INFO] Running com.busgo.service.BookingServiceTest
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.5 s
...
[INFO] Results:
[INFO] Tests run: 76, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

- **`mvn package`** also runs the tests first. **A failing test fails the build**, so a broken application can never be packaged by accident.
- The reports are in **`target/surefire-reports`**: a `.txt` and an `.xml` file per test class.
- For an HTML page: `mvn surefire-report:report`, then open the generated file `target/reports/surefire.html` (in some Maven versions: `target/site/surefire-report.html`).

### 6.3 Code coverage

**In Eclipse (EclEmma, built in):** right-click the project → **Coverage As → JUnit Test**. The **Coverage** view lists the percentage per class, and in the editor the lines of `BookingService.java` are coloured: **green** = executed by a test, **red** = never executed, **yellow** = a branch only half tested.

**With Maven (if you added JaCoCo):** `mvn test`, then open `target/site/jacoco/index.html`.

Look for red lines in the classes we worked on (for example the `getMyBookings` branches or a rarely used `ConflictException`) and ask: *"Which test is missing?"* The homework uses this.

### 6.4 Reading a failure

When a test fails, the JUnit view shows the **Failure Trace**. AssertJ messages are very clear:

```
org.opentest4j.AssertionFailedError:
Expecting actual:
  ["L1", "L2", "L3"]
to contain exactly:
  ["L1", "L2"]
but the following elements were unexpected:
  ["L3"]
```

Double-click the line with your class name in the trace to jump to the exact line of the test.

---

## 7. Live Demos for the Class

### Demo 1: Red, then green (the most important demo)

1. Open `SeatLayoutService` and change `int lower = (total + 1) / 2;` to `int lower = total / 2;`.
2. Run **all** tests. The bar turns **red**. **Only** `oddSleeperGivesTheExtraSeatToTheLowerDeck` fails (36 is even, so the other tests still pass). Read the message: expected 16 lower seats, got 15.
3. Fix the line. Run again: **green**.
4. Ask: *"A customer would have found this by booking on an odd bus. Who found it now, and how fast?"*

### Demo 2: Does the test really protect the rule?

1. In `BookingService.createBooking` comment out the whole block "6. None of the seats may be booked already" (the `if (!alreadyBookedIds.isEmpty()) { ... }`).
2. Run all tests:
   - `BookingServiceTest.seatAlreadyBookedIsRefusedWithConflict` goes **red** (the rule is gone).
   - `BookingFlowIntegrationTest.sameSeatCannotBeBookedTwice` stays **green**: without the friendly check, the **unique key** still stops the second booking.
3. Explain: this is **layers of protection** (Day 10). The unit test guards the **rule and its message**. The database guards the **data**, even if the code is wrong. Restore the block.

### Demo 3: Prove the database protection

1. In `BookedSeat`, remove `uniqueConstraints = @UniqueConstraint(...)` from `@Table`.
2. Run `BookedSeatRepositoryTest`: `sameSeatCannotBeBookedTwiceOnOneTrip` goes **red** with *"Expecting code to raise a throwable"*. The database would now allow a double booking. Restore the annotation.

### Demo 4: `verify(never())`

Show the line `verify(bookingRepository, never()).saveAndFlush(any())` in the "already booked" test. Change it to `verify(bookingRepository).saveAndFlush(any())` and run: it fails with *"Wanted but not invoked"*. A test can prove that something did **not** happen, which is hard to check by hand.

### Demo 5: Strict stubs

In `BookingServiceTest.tripThatAlreadyDepartedCannotBeBooked` add a useless line `when(seatRepository.findByBusIdAndSeatNumberIn(any(), anyCollection())).thenReturn(List.of());`. Run: `UnnecessaryStubbingException`. Mockito tells you that the test prepares something the code never uses. Remove it.

### Demo 6: The 401 / 403 contract

Run `BusControllerWebMvcTest`. Change the message in `RestAccessDeniedHandler` (for example "Forbidden!") and run again: `customerGets403` goes red. The test protects the **API contract** that the front end relies on. Restore the message.

### Demo 7: Boundary values

Change `PagingUtils.MAX_PAGE_SIZE` from 50 to 49. Which test fails and why (`validPageAndSizeAreAccepted` uses the constant, but `sizeOutsideOneToFiftyIsRejected` expects the text "between 1 and 50")? Discuss why testing **at the boundary** (0, 1, 50, 51) finds off-by-one mistakes. Restore it.

### Demo 8: Coverage as a flashlight

Run **Coverage As → JUnit Test**. Open `BookingService.java`. Find a red or yellow line and say which test would turn it green. Make the point that 100% coverage is not the goal: **assert the behaviour, not only run the lines.**

### Demo 9 (talk): Time and flaky tests

`tripThatAlreadyDepartedCannotBeBooked` uses `LocalDateTime.now()`. Ask: *"What would happen if the test ran at exactly midnight?"* and *"How could we control the clock in a test?"* (Inject a `java.time.Clock` bean: homework.)

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `UnnecessaryStubbingException` | The test stubs a call that the code never makes | Remove the stub, or fix the test |
| `NullPointerException` on a `@Mock` field | `@ExtendWith(MockitoExtension.class)` is missing | Add it to the test class |
| `Failed to load ApplicationContext` | The test profile is missing, so the app tries to use MySQL (or a property is missing) | Add `@ActiveProfiles("test")`, check `application-test.properties` is in `src/test/resources` |
| `Could not resolve placeholder 'busgo.jwt.secret'` | The secret only exists in `dev` and `prod` | Keep it in `application-test.properties` |
| `Failed to determine a suitable driver class` / `Connection refused` | H2 dependency missing, or the dev profile is active | Add H2 (test scope), use `@ActiveProfiles("test")` |
| `Table "BOOKINGS" not found` | `ddl-auto` is not `create-drop` in the test profile | Check `application-test.properties` |
| `Syntax error in SQL statement ... expected "identifier"` | A column or table name is a reserved word in H2 | Rename it (we avoided `user`; we use `users`) |
| `LazyInitializationException` in a test | A lazy relation is read outside a transaction | `@DataJpaTest` is transactional already; add `@Transactional` to `@SpringBootTest` tests |
| `@WebMvcTest` returns 401 for everything, or `JwtService` is missing | Our `SecurityConfig` is not imported, or its mock is missing | `@Import({SecurityConfig.class, ...})` and `@MockitoBean JwtService` |
| `MockitoBean cannot be resolved` | Spring Boot older than 3.4 | Use `@MockBean` (`org.springframework.boot.test.mock.mockito`) |
| `@WithMockUser` cannot be resolved / has no effect | `spring-security-test` is missing | Add the dependency (test scope), then Maven → Update Project |
| `PathNotFoundException` in `jsonPath` | The JSON has another shape than you expect | Add `.andDo(print())` to see the real response |
| Tests are not found or not run by Maven | The class name does not end with `Test`, or you used the old JUnit 4 imports (`org.junit.Test`) | Name it `*Test` and use `org.junit.jupiter.api.Test` |
| Tests pass in Eclipse but fail in Maven (or the other way round) | Lombok, the Java version, or test resources differ | Run `mvn clean test`; check Maven → Update Project |
| Data from one test appears in another | The integration test is not `@Transactional` | Add it (or clean the tables in `@AfterEach`) |
| `DataIntegrityViolationException` is not thrown in the repository test | The unique constraint is missing in the entity (the H2 tables come from the entities) | Check `@UniqueConstraint` in `BookedSeat` |
| A test fails only sometimes | It depends on the clock, on random data or on test order | Use fixed or relative dates, and never rely on test order |
| `ArgumentMatchers`: *"Invalid use of argument matchers"* | Mixing raw values and matchers in one call | Use matchers for **all** arguments of that call (`eq(10L), anyCollection()`) |

---

## 9. Recap

- Automated tests find bugs early, make changes safe, document the rules and run in seconds. A failing test fails the Maven build.
- **Test pyramid:** many fast **unit tests**, some **slice tests** (`@DataJpaTest`, `@WebMvcTest`), a few **full-stack tests** (`@SpringBootTest`).
- **JUnit 5:** `@Test`, `@BeforeEach`, `@DisplayName`, `@ParameterizedTest` + `@CsvSource`. Structure each test as **Arrange, Act, Assert**. Name it after the **expected behaviour**.
- **AssertJ** gives readable assertions and clear failure messages: `assertThat(...)`, `assertThatThrownBy(...)`.
- **Mockito** replaces dependencies: `when/thenReturn/thenThrow/thenAnswer`, `verify` and `never()`, `ArgumentCaptor`. Mock the slow and external things, not the simple things you own. Strict stubs keep tests honest.
- **Test every rule, every branch and every boundary**, including the refusals. Do not test getters or the framework.
- **`@DataJpaTest`** with **H2** tests queries and database rules, such as the **unique key that stops double booking**. Each test is rolled back.
- **`@WebMvcTest`** + **MockMvc** tests status codes, JSON, validation and security (`@WithMockUser`, `@MockitoBean`, `@Import`).
- **`@SpringBootTest`** + MockMvc tests the **whole journey**: register, login, JWT, booking, conflict, ownership.
- The **`test` profile** (`@ActiveProfiles("test")` + `application-test.properties`) means tests need **no MySQL**. H2 is not MySQL, so use **Testcontainers** when you need to be sure.
- **Coverage** shows untested code. It is a flashlight, not a goal.

---

## 10. Interview Questions

1. Why do we write automated tests? What is the test pyramid?
2. What is the difference between a unit test, an integration test and a slice test?
3. What does `@BeforeEach` do? What is a parameterized test and when is it useful?
4. What is the AAA (Arrange, Act, Assert) pattern?
5. What is a mock? What is the difference between a mock and a real object? When should you not mock?
6. What do `when(...).thenReturn(...)`, `verify(...)`, `never()` and `ArgumentCaptor` do?
7. What is `UnnecessaryStubbingException`? Why does Mockito have strict stubs?
8. What does `@DataJpaTest` start? Which database does it use? Why are the tests rolled back?
9. What does `@WebMvcTest` start? Why do we need `@MockitoBean`?
10. What is MockMvc? How is it different from running the application and calling it with Postman?
11. How do you test a secured endpoint in Spring? What is `@WithMockUser`?
12. What is the difference between `@Mock` (Mockito) and `@MockitoBean` (Spring)?
13. How did we test that a seat cannot be booked twice? On which levels (unit, repository, integration), and what does each level prove?
14. Why is H2 not always a good replacement for MySQL? What is Testcontainers?
15. What is code coverage? Does 100% coverage mean there are no bugs?
16. What is a flaky test? How does depending on the current time cause one, and how do you fix it?

---

## 11. Homework

1. **`TripService.createTrip` with Mockito.** Write `TripServiceTest`. Cases: the bus does not exist (404), the route does not exist (404), an overlapping trip (409, and `never()` saves), a free slot (the arrival time is `departure + route duration`), no fare given (the bus base price is used), a fare given (that fare is used).
2. **`AuthService.register` with Mockito.** Use a mocked `PasswordEncoder`. Check that the saved user has role `CUSTOMER`, the e-mail in lower case, and the **encoded** password (never the raw one). Check that a duplicate e-mail gives a `ConflictException` and nothing is saved.
3. **`JwtServiceTest` (no Spring).** Check: a token can be read back (subject and role), an **expired** token (create the service with a negative `expirationMinutes`) throws `ExpiredJwtException`, a **changed** token throws `JwtException`, and a secret shorter than 32 characters throws `IllegalStateException`.
4. **Exception handler tests.** Extend `BusControllerWebMvcTest` (or write a new slice test) for: malformed JSON (400), an unknown `busType` (400), wrong HTTP method (405), wrong content type (415).
5. **`BusService.deleteBus` rules.** With Mockito: a missing bus gives 404; a bus that has trips gives 409 and `deleteById` is never called; a bus without trips is deleted.
6. **Find the gap.** Run **Coverage As → JUnit Test**. Find three red lines in `BookingService` or `TripService` and write the missing tests.
7. **Control the clock.** Change `BookingService` to use an injected `java.time.Clock` instead of `LocalDateTime.now()`. In the test use `Clock.fixed(...)` so that "the trip has departed" is tested at an exact moment. (Add a `Clock` bean to the application.)
8. **Challenge (race for real).** Write a test with **no** `@Transactional` that starts two threads (`ExecutorService` and a `CountDownLatch`) booking the **same seat** at the same moment. Check that exactly **one** gets 201 and the other 409. Clean the tables in `@AfterEach`. Why can this test not use `@Transactional`?
9. **Challenge (research).** Read about **Testcontainers** for MySQL. Write 5 lines on how it would let us test the search query (with `(:ac is null or ...)`) on a real MySQL, and what it needs (Docker).
10. **Challenge (research).** Compare these tests with your **Postman collection**: what can each do better? Which would you run on every commit?
