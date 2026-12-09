# Day 16: Seat Holds with `@Scheduled`, Caching and File Upload

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, Swagger UI, MySQL Workbench, Actuator | **Builds on:** Day 15 project

---

## 1. Goal of Today

Three features that every real booking application needs:

1. **Seat holds that expire.** A customer chooses seats and does not finish. The seats must **not stay blocked forever**. After a few minutes the application must **release them by itself**. This needs a background job: **`@Scheduled`**.
2. **Caching.** The list of cities and routes is requested thousands of times a day and almost never changes. Asking MySQL every time is a waste. We keep the answer in memory: **Spring Cache with Caffeine**.
3. **File upload.** The admin uploads a **photo of each bus**, and customers see it in the search results. We learn `multipart/form-data` and, even more important, how to accept files **safely**.

By the end of the class, every student will:

- Model a booking that goes through states: **PENDING → CONFIRMED** or **PENDING → EXPIRED**
- Write scheduled jobs with `fixedDelay` and `cron`, and know their traps (one thread, many servers)
- Use `@Cacheable` and `@CacheEvict`, read cache hit/miss metrics, and understand stale data
- Upload and serve images with `MultipartFile`, with size limits, **content checks (magic bytes)**, generated file names and protection against path traversal
- Meet a real database problem: **`ddl-auto=update` cannot change an enum column**

### Output students will see

| What | Output |
|---|---|
| `POST /api/bookings` | **201** with `"status": "PENDING"` and `"holdExpiresAt"` (2 minutes from now in dev) |
| The seat map | The held seats are grey (taken) |
| `POST /api/bookings/{pnr}/confirm` before the time is over | `"status": "CONFIRMED"`, the seats stay booked |
| **Doing nothing for 2 minutes** | Console: `Released the seats of 1 expired booking(s)`. The seat map shows the seats **green again**. The ticket says **EXPIRED** |
| `http://localhost:8080/actuator/scheduledtasks` | The list of our scheduled jobs |
| `GET /api/cities` twice | The **first** call runs SQL, the **second** runs **no SQL** and is faster |
| `/actuator/metrics/cache.gets?tag=cache:cities&tag=result:hit` | The number of cache hits |
| A city inserted in Workbench | **Not visible** in the API (cached) until the cache is cleared: `DELETE /actuator/caches/cities` |
| `POST /api/buses/{id}/photo` (an image) | The bus now has a `photoUrl`. The photo shows in the browser and on the search result cards |
| Upload a `.txt` file renamed to `.jpg` | **400** `Only JPEG, PNG or WebP images are allowed` |
| Upload a 5 MB image | **413** `The file is too big. The maximum size is 2 MB.` |
| Day 15 tests after the change | **Red**, then green again after we update them |

---

## 2. Concept Explanation

### 2.1 The problem: blocked seats

Since Day 10, a booking is saved at once as `CONFIRMED`, and its seats are taken. In a real shop the customer first **chooses** seats, then **pays**. In between, the seats must be **held** for a short time:

```
 Customer A chooses L1, L2          ----->  seats HELD for 5 minutes (nobody else can choose them)
   |
   |-- confirms in time              ----->  booking CONFIRMED: seats are his
   |
   '-- closes the browser, does nothing --->  after 5 minutes the seats must be FREE again
```

Without a **timeout**, one careless user could block a whole bus. The release must happen **without any request**: nobody calls the server when a customer disappears. That is the job of a **scheduled task**.

### 2.2 Booking states

```
                 confirm (in time)
   +---------+ ------------------------> +-----------+
   | PENDING |                           | CONFIRMED |
   +---------+ ------------------------> +-----------+
        |         hold time is over              
        v         (job releases the seats)
   +---------+
   | EXPIRED |
   +---------+
```

| Status | Meaning | Seats |
|---|---|---|
| **PENDING** | Created, waiting for the customer to confirm. Has `holdExpiresAt` | **Held** (rows in `booked_seats`) |
| **CONFIRMED** | The customer confirmed in time | Booked |
| **EXPIRED** | Not confirmed in time | **Released** (rows deleted) |
| CANCELLED | Cancelled by the customer (the cancel homework of Day 12) | Released |

How are seats "held"? A held seat is simply a row in `booked_seats`. The **unique key (trip, seat)** from Day 10 blocks everybody else, **exactly as before**. To release a seat we **delete its row**, and the unique key is free again.

**Confirm button:** for now, `POST /api/bookings/{pnr}/confirm` is a plain "confirm". A real payment is not part of today's lesson. The important rule is: **confirm only if the hold is still valid.**

### 2.3 `@Scheduled`: jobs that run by themselves

```java
@Scheduled(fixedDelayString = "${busgo.booking.hold-cleanup-seconds}", timeUnit = TimeUnit.SECONDS)
public void releaseExpiredHolds() { ... }
```

| Kind | Meaning | Use for |
|---|---|---|
| `fixedRate = 60000` | Start **every 60 s**, counted from the previous **start** | Heartbeats, measurements |
| **`fixedDelay = 30000`** | Wait 30 s **after the previous run finished**, then start | **Cleanup jobs** (never two runs at the same time) |
| `initialDelay` | Wait before the very first run | Let the application finish starting |
| **`cron = "0 0 3 * * *"`** | A calendar time | "Every night at 03:00" |

**Spring cron** has **6 fields**: `second minute hour day-of-month month day-of-week`.

| Cron | Meaning |
|---|---|
| `0 0 3 * * *` | every day at 03:00:00 |
| `0 * * * * *` | every minute (second 0) |
| `0 0/15 * * * *` | every 15 minutes |
| `0 30 8 * * MON-FRI` | 08:30 on weekdays |

Switch scheduling on with **`@EnableScheduling`** on a configuration class.

### 2.4 Rules for scheduled jobs

| Rule | Why |
|---|---|
| **Keep jobs short and idempotent** (running twice does no harm) | A job can be late, can run twice after a crash |
| **Spring uses one thread for all scheduled jobs** by default | A slow job delays every other job. Set `spring.task.scheduling.pool.size` |
| An exception in a repeating job is **logged, and the job continues** | Good, but log it clearly |
| **No web request, no logged-in user** | The job runs outside a request. Security rules do not apply. Call a **service** that has `@Transactional` |
| Call the **service bean**, not another method of the same class | The proxy rule from Day 10 (self-invocation) |
| **Do not depend only on the job.** Check the clock when it matters | The job runs every 30 s, so a hold can be "over" but not yet released. `confirm` checks `holdExpiresAt` itself |
| **With 2 servers, both run the job** | Our job is idempotent, so it is safe. For jobs that must run once, use a lock (ShedLock, research) |
| Take times and intervals from **configuration** | Easy to change (we use 30 seconds, and a faster cron in demos) |
| **Disable scheduling in tests** | A background job must not change data in the middle of a test |
| Use a **time zone** for cron | `zone = "Asia/Kolkata"`: "03:00" means 03:00 in India, not on the server's clock |

### 2.5 Why cache?

```
 1000 customers open the home page   ->   1000 x  select * from cities  (the answer is always the same)
```

A **cache** keeps the answer of an expensive call in **memory**, so the next call does not repeat the work.

| Good to cache | Bad to cache |
|---|---|
| Rarely changing, often read: **cities, routes** | **Seat availability** (changes with every booking) |
| The same answer for everybody | **Data of one user** (unless the key includes the user) |
| Expensive to compute | Anything that must be exact at every moment |

> "There are only two hard things in computer science: cache invalidation and naming things." A cache can show **old data** (stale). We choose how long (**TTL**) and when to **evict**.

### 2.6 Spring Cache

Spring Cache is an **abstraction**: we add annotations, and the provider stores the data (we use **Caffeine**, a fast in-memory cache).

| Annotation | Meaning |
|---|---|
| `@Cacheable("cities")` | If the answer for this call is in the cache **return it** (the method body does **not run**). Otherwise run, store the answer, return it |
| `@CacheEvict(cacheNames = "routes", allEntries = true)` | **Remove** the cached data (used when the data changes) |
| `@CachePut` | Always run, and **update** the cache |
| `@EnableCaching` | Switch it on |

How it works: exactly like `@Transactional`, with a **proxy**. The proxy asks the cache first. So the **self-invocation trap** applies again: a method that calls a cached method of the same class gets no caching.

**What to put into a cache:**

- **DTOs and simple immutable data**. Never entities with lazy relationships (they would be used after the session is closed).
- Cached objects are **shared by all requests**. Do not modify them.

**Configuration** (no code):

```properties
spring.cache.cache-names=cities,popularCities,routes
spring.cache.caffeine.spec=maximumSize=200,expireAfterWrite=10m,recordStats
```

- `maximumSize`: at most 200 entries. `expireAfterWrite=10m`: every entry lives 10 minutes (**TTL**). `recordStats`: count hits and misses (for the metrics).

**Two different caches, do not confuse them:**

| | Spring cache (today) | HTTP cache |
|---|---|---|
| Where | In the **server** memory | In the **browser** |
| Controlled by | `@Cacheable` | Response header `Cache-Control` (we use it for photos) |

### 2.7 File upload: `multipart/form-data`

A normal JSON request cannot carry a file well. A browser (or Postman) sends a file as **multipart/form-data**: the body has several **parts**, each with a name:

```
POST /api/buses/7/photo
Content-Type: multipart/form-data; boundary=----abc123
Authorization: Bearer ...

------abc123
Content-Disposition: form-data; name="file"; filename="volvo.jpg"
Content-Type: image/jpeg

<the bytes of the image>
------abc123--
```

In Spring we receive it as a `MultipartFile`:

```java
@PostMapping(path = "/{id}/photo", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public BusResponse uploadPhoto(@PathVariable Long id, @RequestParam("file") MultipartFile file)
```

**Front-end rule:** with `fetch` and `FormData`, **never set the `Content-Type` header yourself.** The browser must add it, because only the browser knows the `boundary` text.

### 2.8 Accepting files safely (a client can send anything)

| Danger | Our protection |
|---|---|
| A huge file fills the disk or memory | **Size limit**: `spring.servlet.multipart.max-file-size=2MB` and `max-request-size=2MB` (answer **413**) |
| A fake file: a script renamed `photo.jpg` | **Check the content**, not the name or the `Content-Type` header (both are written by the client). We check the first bytes, the **magic bytes** of an image: JPEG `FF D8 FF`, PNG `89 50 4E 47 0D 0A 1A 0A`, WebP `RIFF....WEBP` |
| HTML or SVG with a script (stored XSS) | Allow **only** JPEG, PNG and WebP. **Never SVG or HTML** |
| A file name like `../../application.properties` (**path traversal**) | **Never use the client's file name.** We generate our own: `UUID + extension`. We also check that the final path stays inside the upload folder |
| Two files with the same name overwrite each other | The UUID makes names unique |
| Files inside the web application folder can be executed or overwritten | Store them **outside** the application, in a configured folder, and serve them only through our controller |
| Anonymous people filling the disk | **Only an admin may upload** (URL rule from Day 12) |

**Where is the file, where is the information?** The **file** goes to disk (or to object storage like S3 in a real company). The **database** keeps only the generated **file name** (`photo_file_name`). Never store big files as database text.

**Two storages, no shared transaction.** If the database save fails after the file was written, we would leave a **useless file**. So we write the file first, try the database, and **delete the new file if the database fails**. After a successful replace we delete the **old** file.

**Serving a photo.** A web page shows it with `<img src="...">`. An `<img>` tag **cannot send an `Authorization` header**, so the `GET` of a bus photo is **public** (the photos are not secret). We add a `Cache-Control` header (the browser keeps the image for an hour) and a **version in the URL** (`?v=<file name>`), so that a new photo gets a new URL and the old cached image is not shown.

### 2.9 A real database lesson: enum columns and `ddl-auto=update`

On Day 5 we said `update` "creates missing tables and **adds** missing columns". That is **all** it does. It does **not change an existing column**.

With Hibernate 6.2+ on MySQL, a field marked `@Enumerated(EnumType.STRING)` is created as a MySQL **`enum('CANCELLED','CONFIRMED')`** column. Today we add `PENDING` and `EXPIRED` to the Java enum, but the **existing column does not learn the new values**. Saving a `PENDING` booking would fail with `Data truncated for column 'status'`.

So we change the column by hand, once:

```sql
ALTER TABLE bookings MODIFY COLUMN status VARCHAR(20) NOT NULL;
```

> **Lesson:** `ddl-auto=update` is a convenience for development. Real projects change the database with **migration scripts** (tools: **Flyway** or **Liquibase**), reviewed and run in order on every server. That is why production uses `validate`.

### 2.10 What changes in the existing code

| Where | Change |
|---|---|
| `Booking`, `BookingStatus` | New states and the `holdExpiresAt` column |
| `BookingService.createBooking` | Creates **PENDING** with a hold time (the 5/2 minutes from `busgo.booking.seat-hold-minutes`, Day 2) |
| `BookingService` | `confirmBooking`, `releaseExpiredHolds`, `purgeOldExpiredBookings` |
| `BookingController` | `POST /api/bookings/{pnr}/confirm` |
| Day 15 tests | Some become red. That is the **proof that the tests do their job**. We update them |

---

## 3. Step-by-Step

1. **Change the database column** (the `ALTER TABLE` in section 2.9) in MySQL Workbench.
2. Add the dependencies (5.1) and the properties (5.2).
3. **Booking holds:** `BookingStatus`, `Booking`, `BookingRepository`, `BookingResponse`, `BookingMapper`, `BookingService`, `BookingController`, `SchedulingConfig`, `BookingScheduler`.
4. **Run the Day 15 tests.** See what turns red. Update them (5.11).
5. **Caching:** `CacheConfig`, annotate `CityService` and `RouteService`.
6. **Upload:** `Bus`, `BusMapper`, `BusResponse`, `TripResponse`, `TripMapper`, `PhotoFile`, `FileStorageService`, `BusService`, `BusController`, the security rule and the two new exception handlers.
7. **Front end:** `ticket.html` (countdown and confirm), thumbnails in `search.html` and `booking.html`, the upload button in the admin page `buses.html`.
8. Run and test everything (section 6). Do the demos.

---

## 4. Project Structure (after Day 16)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 15.

```
busgo
├── .gitignore                                              [CHANGED]  + uploads/
├── pom.xml                                                 [CHANGED]  + cache, caffeine
├── uploads                                                 (created at run time: the photos)
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── config
    │   │           │   ├── SchedulingConfig.java           [NEW]  @EnableScheduling (can be switched off)
    │   │           │   ├── BookingScheduler.java           [NEW]  the two scheduled jobs
    │   │           │   └── CacheConfig.java                [NEW]  @EnableCaching
    │   │           ├── controller
    │   │           │   ├── BookingController.java          [CHANGED]  + confirm
    │   │           │   └── BusController.java              [CHANGED]  + upload and serve photo
    │   │           ├── dto
    │   │           │   ├── BookingResponse.java            [CHANGED]  + holdExpiresAt
    │   │           │   ├── BusResponse.java                [CHANGED]  + photoUrl
    │   │           │   ├── TripResponse.java               [CHANGED]  + busPhotoUrl
    │   │           │   └── PhotoFile.java                  [NEW]
    │   │           ├── exception
    │   │           │   └── GlobalExceptionHandler.java     [CHANGED]  + 413 and missing file part
    │   │           ├── mapper
    │   │           │   ├── BookingMapper.java              [CHANGED]
    │   │           │   ├── BusMapper.java                  [CHANGED]  + photo URL
    │   │           │   └── TripMapper.java                 [CHANGED]
    │   │           ├── model
    │   │           │   ├── BookingStatus.java              [CHANGED]  PENDING, EXPIRED
    │   │           │   ├── Booking.java                    [CHANGED]  + holdExpiresAt
    │   │           │   └── Bus.java                        [CHANGED]  + photoFileName
    │   │           ├── repository
    │   │           │   └── BookingRepository.java          [CHANGED]
    │   │           ├── security
    │   │           │   └── SecurityConfig.java             [CHANGED]  public photo URL
    │   │           └── service
    │   │               ├── BookingService.java             [CHANGED]  holds, confirm, release
    │   │               ├── BusService.java                 [CHANGED]  photo methods
    │   │               ├── CityService.java                [CHANGED]  @Cacheable
    │   │               ├── RouteService.java               [CHANGED]  @Cacheable, @CacheEvict
    │   │               └── FileStorageService.java         [NEW]  safe file storage
    │   └── resources
    │       ├── application.properties                      [CHANGED]
    │       ├── application-dev.properties                  [CHANGED]
    │       ├── application-prod.properties                 [CHANGED]
    │       └── static
    │           └── buses.html                              [CHANGED]  photo column and upload button
    └── test
        ├── java
        │   └── com
        │       └── busgo
        │           ├── service
        │           │   ├── BookingServiceTest.java         [CHANGED]  holds, confirm, release
        │           │   └── FileStorageServiceTest.java     [NEW]  @TempDir
        │           ├── mapper
        │           │   └── BusMapperTest.java              [CHANGED]  + photo URL test
        │           ├── controller
        │           │   └── BusControllerWebMvcTest.java    [CHANGED]  new BusResponse field
        │           └── integration
        │               └── BookingFlowIntegrationTest.java [CHANGED]  PENDING, confirm, expiry
        └── resources
            └── application-test.properties                 [CHANGED]  no scheduling, no cache
```

**The front-end project `busgo-ui`:**

```
busgo-ui
├── css/style.css          [CHANGED]  statuses, countdown banner, thumbnails
├── ticket.html            [CHANGED]  countdown, Confirm button, EXPIRED
├── search.html            [CHANGED]  bus photo
├── booking.html           [CHANGED]  bus photo
└── my-bookings.html       [CHANGED]  expired bookings
```

---

## 5. All Code Files with Explanation

### 5.0 Database change (do this first)

In MySQL Workbench:

```sql
USE busgo_db;
ALTER TABLE bookings MODIFY COLUMN status VARCHAR(20) NOT NULL;
```

(On a **brand new** database Hibernate creates the column with all four values, and nothing needs to be done.)

---

### 5.1 `pom.xml` (CHANGED)

Add inside `<dependencies>`:

```xml
<!-- Spring Cache + Caffeine (an in-memory cache). Both versions are managed by Spring Boot. -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

Then **Maven → Update Project** (Alt + F5).

---

### 5.2 Properties (CHANGED)

**`application.properties`**: change the version and add the new blocks:

```properties
busgo.app.version=0.0.16
```

```properties
# ---------- Seat holds and scheduled jobs (Day 16) ----------
# Switch for ALL scheduled jobs (tests turn it off)
busgo.scheduling.enabled=true
# How often (in seconds) the job releases the seats of expired holds
busgo.booking.hold-cleanup-seconds=30
# Every night at 03:00 (India time): delete bookings that expired long ago
busgo.booking.purge-cron=0 0 3 * * *
busgo.booking.purge-after-days=30
# Two threads for scheduled jobs, so that one slow job does not block the other
spring.task.scheduling.pool.size=2

# ---------- Cache (Day 16) ----------
spring.cache.cache-names=cities,popularCities,routes
# at most 200 entries, each lives 10 minutes, count hits and misses
spring.cache.caffeine.spec=maximumSize=200,expireAfterWrite=10m,recordStats

# ---------- File upload (Day 16) ----------
# The folder for the uploaded photos (relative to where the application is started)
busgo.upload.dir=uploads
spring.servlet.multipart.max-file-size=2MB
spring.servlet.multipart.max-request-size=2MB
```

**`application-dev.properties`**: the hold time becomes **2 minutes** (so that demos are quick), and we expose two more Actuator endpoints. Change/add these lines:

```properties
# A short hold, to see the release in class (production keeps 5 minutes)
busgo.booking.seat-hold-minutes=2

# ---------- Actuator: open for development ----------
management.endpoints.web.exposure.include=health,info,metrics,loggers,mappings,caches,scheduledtasks
```

**`application-prod.properties`**: add:

```properties
# ---------- File upload (Day 16) ----------
# A folder outside the application, from an environment variable
busgo.upload.dir=${UPLOAD_DIR:/var/busgo/uploads}
```

(The hold time stays at 5 minutes in `application-prod.properties` from Day 2.)

**`.gitignore`**: add a line `uploads/` so that uploaded photos never go to GitHub.

**Explanation:**

- All the intervals, the cron text and the folder are **configuration**, not code.
- `spring.task.scheduling.pool.size=2`: two scheduler threads. With the default of **one**, a slow job would delay all the others.
- `spring.cache.cache-names` and the Caffeine `spec` configure the caches without code.
- The two multipart limits are the first protection against huge uploads.

---

### 5.3 Model: `BookingStatus`, `Booking`, `Bus`

**`BookingStatus.java`**

```java
package com.busgo.model;

public enum BookingStatus {
    PENDING,       // created, the seats are held until holdExpiresAt
    CONFIRMED,     // confirmed in time
    CANCELLED,     // cancelled by the customer
    EXPIRED        // not confirmed in time: the seats were released
}
```

**`Booking.java`**: add one field (anywhere among the other fields, for example after `totalAmount`):

```java
    // Until when the seats are held (only for PENDING bookings)
    private LocalDateTime holdExpiresAt;
```

(Lombok's `@Getter` and `@Setter` create `getHoldExpiresAt()` and `setHoldExpiresAt(...)`. The column is nullable, so old bookings keep working.)

**`Bus.java`**: add one field (for example after `pricePerSeat`):

```java
    // The generated name of the photo file (null = no photo). Internal: never set by the client.
    @Column(length = 100)
    private String photoFileName;
```

---

### 5.4 `BookingRepository.java` (CHANGED)

**Path:** `src/main/java/com/busgo/repository/BookingRepository.java`

Add the imports `java.time.LocalDateTime` and `com.busgo.model.BookingStatus`, and these two methods:

```java
    // Bookings that are still PENDING although their hold time has passed
    List<Booking> findByStatusAndHoldExpiresAtBefore(BookingStatus status, LocalDateTime time);

    // Derived DELETE: removes the old expired bookings and returns how many
    long deleteByStatusAndHoldExpiresAtBefore(BookingStatus status, LocalDateTime time);
```

**Explanation:** both are derived queries (Day 8). `deleteBy...` is a derived **delete**: it must run inside a transaction (our service method is `@Transactional`).

---

### 5.5 DTOs and mappers

**`BookingResponse.java`** (CHANGED): add `holdExpiresAt` after `bookedAt`:

```java
package com.busgo.dto;

import java.time.LocalDateTime;
import java.util.List;

import com.busgo.model.BookingStatus;

public record BookingResponse(
        String pnr,
        BookingStatus status,
        LocalDateTime bookedAt,
        LocalDateTime holdExpiresAt,
        String contactName,
        String contactPhone,
        String contactEmail,
        Long tripId,
        String operatorName,
        String busNumber,
        String busCategory,
        String source,
        String destination,
        LocalDateTime departureTime,
        LocalDateTime arrivalTime,
        double farePerSeat,
        List<PassengerResponse> passengers,
        double totalAmount) {
}
```

**`BookingMapper.java`** (CHANGED): in `toResponse`, pass the new value (the second line after `booking.getCreatedAt()`):

```java
        return new BookingResponse(
                booking.getPnr(),
                booking.getStatus(),
                booking.getCreatedAt(),
                booking.getHoldExpiresAt(),            // <-- NEW
                booking.getContactName(),
                // ... all the other arguments stay exactly as before ...
```

**`BusResponse.java`** (CHANGED): add `photoUrl` as the last component:

```java
package com.busgo.dto;

import com.busgo.model.BusType;

public record BusResponse(
        Long id,
        String busNumber,
        String operatorName,
        BusType busType,
        boolean ac,
        int totalSeats,
        double pricePerSeat,
        String displayType,
        String photoUrl) {
}
```

**`BusMapper.java`** (CHANGED): add a public method and use it in `toResponse`:

```java
    // "/api/buses/7/photo?v=3f2c...e1.jpg", or null when the bus has no photo.
    // The file name in the URL changes with every new photo, so browsers never show an old cached image.
    public String buildPhotoUrl(Bus bus) {
        if (bus.getPhotoFileName() == null || bus.getId() == null) {
            return null;
        }
        return "/api/buses/" + bus.getId() + "/photo?v=" + bus.getPhotoFileName();
    }
```

```java
    public BusResponse toResponse(Bus bus) {
        return new BusResponse(
                bus.getId(),
                bus.getBusNumber(),
                bus.getOperatorName(),
                bus.getBusType(),
                bus.isAc(),
                bus.getTotalSeats(),
                bus.getPricePerSeat(),
                buildDisplayType(bus),
                buildPhotoUrl(bus));                    // <-- NEW
    }
```

**`TripResponse.java`** (CHANGED): add `busPhotoUrl` as the last component:

```java
package com.busgo.dto;

import java.time.LocalDateTime;

public record TripResponse(
        Long id,
        Long busId,
        String busNumber,
        String operatorName,
        String busCategory,
        Long routeId,
        String source,
        String destination,
        LocalDateTime departureTime,
        LocalDateTime arrivalTime,
        String duration,
        double fare,
        int totalSeats,
        int availableSeats,
        String busPhotoUrl) {
}
```

**`TripMapper.java`** (CHANGED): at the end of the `new TripResponse(...)` call in `toResponse`, add one argument:

```java
                bus.getTotalSeats(),
                availableSeats,
                busMapper.buildPhotoUrl(bus));          // <-- NEW
```

**`PhotoFile.java`** (NEW)

**Path:** `src/main/java/com/busgo/dto/PhotoFile.java`

```java
package com.busgo.dto;

import org.springframework.core.io.Resource;
import org.springframework.http.MediaType;

// A stored photo, ready to be sent: the bytes and the content type
public record PhotoFile(Resource resource, MediaType mediaType) {
}
```

**Explanation:** the new fields only **add** information: the old JSON fields stay. The photo URL is **relative** (`/api/buses/...`), so the front end puts `API_BASE_URL` in front of it. `PhotoFile` is a small carrier between the service and the controller.

---

### 5.6 `BookingService.java` (CHANGED): holds, confirm and release

**Path:** `src/main/java/com/busgo/service/BookingService.java`

Replace the whole file:

```java
package com.busgo.service;

import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.function.Function;
import java.util.stream.Collectors;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.BookingRequest;
import com.busgo.dto.BookingResponse;
import com.busgo.dto.PassengerRequest;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.BookingMapper;
import com.busgo.model.AppUser;
import com.busgo.model.BookedSeat;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Seat;
import com.busgo.model.Trip;
import com.busgo.repository.AppUserRepository;
import com.busgo.repository.BookedSeatRepository;
import com.busgo.repository.BookingRepository;
import com.busgo.repository.SeatRepository;
import com.busgo.repository.TripRepository;
import com.busgo.util.PnrGenerator;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import lombok.extern.slf4j.Slf4j;

@Service
@Transactional(readOnly = true)
@Slf4j
public class BookingService {

    private final BookingRepository bookingRepository;
    private final TripRepository tripRepository;
    private final SeatRepository seatRepository;
    private final BookedSeatRepository bookedSeatRepository;
    private final AppUserRepository appUserRepository;
    private final BookingMapper bookingMapper;
    private final int maxSeatsPerBooking;
    private final long seatHoldMinutes;

    // Business metrics (visible in /actuator/metrics)
    private final Counter bookingsCreated;
    private final Counter bookingsConfirmed;
    private final Counter bookingsExpired;
    private final Counter bookingConflicts;

    public BookingService(BookingRepository bookingRepository, TripRepository tripRepository,
                          SeatRepository seatRepository, BookedSeatRepository bookedSeatRepository,
                          AppUserRepository appUserRepository,
                          BookingMapper bookingMapper, MeterRegistry meterRegistry,
                          @Value("${busgo.booking.max-seats-per-booking}") int maxSeatsPerBooking,
                          @Value("${busgo.booking.seat-hold-minutes}") long seatHoldMinutes) {
        this.bookingRepository = bookingRepository;
        this.tripRepository = tripRepository;
        this.seatRepository = seatRepository;
        this.bookedSeatRepository = bookedSeatRepository;
        this.appUserRepository = appUserRepository;
        this.bookingMapper = bookingMapper;
        this.maxSeatsPerBooking = maxSeatsPerBooking;
        this.seatHoldMinutes = seatHoldMinutes;

        this.bookingsCreated = Counter.builder("busgo.bookings.created")
                .description("Number of bookings created (seats held)").register(meterRegistry);
        this.bookingsConfirmed = Counter.builder("busgo.bookings.confirmed")
                .description("Number of bookings confirmed in time").register(meterRegistry);
        this.bookingsExpired = Counter.builder("busgo.bookings.expired")
                .description("Number of bookings that expired and released their seats").register(meterRegistry);
        this.bookingConflicts = Counter.builder("busgo.bookings.conflicts")
                .description("Booking attempts refused because a seat was already taken").register(meterRegistry);
    }

    // ------------------------------------------------------------------
    // CREATE A BOOKING: all-or-nothing. The seats are HELD (status PENDING).
    // ------------------------------------------------------------------
    @Transactional
    public BookingResponse createBooking(BookingRequest request, String userEmail) {

        // 0. Who is booking?
        AppUser user = appUserRepository.findByEmailIgnoreCase(userEmail)
                .orElseThrow(() -> new ResourceNotFoundException("User not found"));

        // 1. The trip must exist
        Trip trip = tripRepository.findById(request.tripId())
                .orElseThrow(() -> new ResourceNotFoundException("Trip", request.tripId()));

        // 2. The bus must not have left already
        if (!trip.getDepartureTime().isAfter(LocalDateTime.now())) {
            throw new InvalidRequestException("This trip has already departed");
        }

        // 3. Not too many seats in one booking (limit comes from the configuration file)
        List<PassengerRequest> passengers = request.passengers();
        if (passengers.size() > maxSeatsPerBooking) {
            throw new InvalidRequestException(
                    "You can book at most " + maxSeatsPerBooking + " seats at a time");
        }

        // 4. The same seat cannot appear twice in one request
        Set<String> requestedNumbers = new HashSet<>();
        for (PassengerRequest p : passengers) {
            String seatNumber = normalize(p.seatNumber());
            if (!requestedNumbers.add(seatNumber)) {
                throw new InvalidRequestException("Seat " + seatNumber + " is selected more than once");
            }
        }

        // 5. Every requested seat must exist on this bus
        List<Seat> seats = seatRepository.findByBusIdAndSeatNumberIn(trip.getBus().getId(), requestedNumbers);
        Map<String, Seat> seatByNumber = seats.stream()
                .collect(Collectors.toMap(Seat::getSeatNumber, Function.identity()));

        List<String> unknown = requestedNumbers.stream()
                .filter(number -> !seatByNumber.containsKey(number))
                .sorted()
                .toList();
        if (!unknown.isEmpty()) {
            throw new InvalidRequestException("Seat(s) " + unknown + " do not exist on this bus");
        }

        // 6. None of the seats may be booked (or held) already: friendly check
        List<Long> seatIds = seats.stream().map(Seat::getId).toList();
        List<Long> alreadyBookedIds = bookedSeatRepository.findBookedSeatIds(trip.getId(), seatIds);
        if (!alreadyBookedIds.isEmpty()) {
            bookingConflicts.increment();
            List<String> taken = seats.stream()
                    .filter(seat -> alreadyBookedIds.contains(seat.getId()))
                    .map(Seat::getSeatNumber)
                    .sorted()
                    .toList();
            throw new ConflictException("Seat(s) " + taken + " already booked. Please choose other seats.");
        }

        // 7. Build the booking: PENDING, with a hold time
        Booking booking = new Booking();
        booking.setPnr(generateUniquePnr());
        booking.setUser(user);
        booking.setTrip(trip);
        booking.setContactName(request.contactName().trim());
        booking.setContactPhone(request.contactPhone().trim());
        booking.setContactEmail(request.contactEmail().trim());
        booking.setStatus(BookingStatus.PENDING);                                         // <-- NEW (was CONFIRMED)
        booking.setHoldExpiresAt(LocalDateTime.now().plusMinutes(seatHoldMinutes));       // <-- NEW
        booking.setTotalAmount(trip.getFare() * passengers.size());

        for (PassengerRequest p : passengers) {
            BookedSeat bookedSeat = new BookedSeat();
            bookedSeat.setTrip(trip);
            bookedSeat.setSeat(seatByNumber.get(normalize(p.seatNumber())));
            bookedSeat.setPassengerName(p.name().trim());
            bookedSeat.setPassengerAge(p.age());
            bookedSeat.setGender(p.gender());
            booking.addBookedSeat(bookedSeat);
        }

        // 8. Save. The unique key (trip_id, seat_id) is still the real guard against a double booking.
        try {
            Booking saved = bookingRepository.saveAndFlush(booking);
            bookingsCreated.increment();
            log.info("Booking {} created for trip {} with seats {}, held until {}",
                    saved.getPnr(), trip.getId(), requestedNumbers, saved.getHoldExpiresAt());
            return bookingMapper.toResponse(saved);

        } catch (DataIntegrityViolationException ex) {
            bookingConflicts.increment();
            log.warn("Seat race lost on trip {} for seats {}: {}", trip.getId(), requestedNumbers,
                    ex.getMostSpecificCause().getMessage());
            throw new ConflictException(
                    "Some of the selected seats were just booked by someone else. Please choose other seats.");
        }
    }

    // ------------------------------------------------------------------
    // CONFIRM a PENDING booking (only while the hold is valid)
    // ------------------------------------------------------------------
    @Transactional
    public BookingResponse confirmBooking(String pnr, String userEmail, boolean admin) {
        Booking booking = loadBookingFor(pnr, userEmail, admin);

        // Confirming twice is harmless: just show the ticket
        if (booking.getStatus() == BookingStatus.CONFIRMED) {
            return bookingMapper.toResponse(booking);
        }
        if (booking.getStatus() != BookingStatus.PENDING) {
            throw new ConflictException("This booking is " + booking.getStatus()
                    + " and cannot be confirmed. Please book again.");
        }
        // Do not depend on the job: the hold may be over although the job has not run yet
        if (booking.getHoldExpiresAt() != null && booking.getHoldExpiresAt().isBefore(LocalDateTime.now())) {
            throw new ConflictException("The seat hold has expired. Please book again.");
        }

        booking.setStatus(BookingStatus.CONFIRMED);
        booking.setHoldExpiresAt(null);
        bookingsConfirmed.increment();
        log.info("Booking {} confirmed", booking.getPnr());
        return bookingMapper.toResponse(bookingRepository.save(booking));
    }

    // ------------------------------------------------------------------
    // READ A BOOKING BY PNR (the owner or an admin only)
    // ------------------------------------------------------------------
    public BookingResponse getBookingByPnr(String pnr, String userEmail, boolean admin) {
        return bookingMapper.toResponse(loadBookingFor(pnr, userEmail, admin));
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

    // ------------------------------------------------------------------
    // CALLED BY THE SCHEDULER: release the seats of expired holds
    // ------------------------------------------------------------------
    @Transactional
    public int releaseExpiredHolds() {
        List<Booking> expired = bookingRepository
                .findByStatusAndHoldExpiresAtBefore(BookingStatus.PENDING, LocalDateTime.now());

        for (Booking booking : expired) {
            booking.setStatus(BookingStatus.EXPIRED);
            // Removing the passengers deletes their rows (orphanRemoval = true):
            // the unique key (trip_id, seat_id) is free again and other customers can book the seats
            booking.getBookedSeats().clear();
            bookingsExpired.increment();
        }
        if (!expired.isEmpty()) {
            log.info("Released the seats of {} expired booking(s)", expired.size());
        }
        return expired.size();
    }

    // ------------------------------------------------------------------
    // CALLED BY THE SCHEDULER: delete bookings that expired long ago
    // ------------------------------------------------------------------
    @Transactional
    public long purgeOldExpiredBookings(int olderThanDays) {
        LocalDateTime limit = LocalDateTime.now().minusDays(olderThanDays);
        long deleted = bookingRepository.deleteByStatusAndHoldExpiresAtBefore(BookingStatus.EXPIRED, limit);
        if (deleted > 0) {
            log.info("Deleted {} expired booking(s) older than {} days", deleted, olderThanDays);
        }
        return deleted;
    }

    // ------------------------------------------------------------------
    // helpers
    // ------------------------------------------------------------------

    // Finds the booking and checks the ownership (404 / 403)
    private Booking loadBookingFor(String pnr, String userEmail, boolean admin) {
        Booking booking = bookingRepository.findByPnr(normalize(pnr))
                .orElseThrow(() -> new ResourceNotFoundException("Booking not found with PNR " + pnr));

        if (!admin && !isOwner(booking, userEmail)) {
            log.warn("Access to booking {} refused: it belongs to another customer", booking.getPnr());
            throw new AccessDeniedException("This booking belongs to another customer");
        }
        return booking;
    }

    private boolean isOwner(Booking booking, String userEmail) {
        return booking.getUser() != null
                && booking.getUser().getEmail().equalsIgnoreCase(userEmail);
    }

    private String generateUniquePnr() {
        String pnr;
        do {
            pnr = PnrGenerator.generate();
        } while (bookingRepository.existsByPnr(pnr));
        return pnr;
    }

    // " l1 " -> "L1"
    private String normalize(String text) {
        return text.trim().toUpperCase();
    }
}
```

**Explanation (what is new):**

- **`createBooking`** now saves the booking as **PENDING** with `holdExpiresAt = now + seatHoldMinutes`. The new constructor parameter `seatHoldMinutes` comes from `busgo.booking.seat-hold-minutes` (Day 2). Everything else (the checks, the unique key, the race protection) is **unchanged**. The held seats block other customers because their rows are in `booked_seats`.
- **`confirmBooking`** applies the state rules: `CONFIRMED` already → show it (idempotent). Not `PENDING` → 409. **Hold over → 409** (we check the clock ourselves and do **not** wait for the job). Otherwise set `CONFIRMED` and clear `holdExpiresAt`. Ownership is checked by the shared helper `loadBookingFor` (the Day 12 rule).
- **`releaseExpiredHolds`**: finds the `PENDING` bookings whose hold time has passed, sets them to `EXPIRED`, and calls `getBookedSeats().clear()`. Because of `orphanRemoval = true` (Day 7), the rows leave `booked_seats`, and the **unique key is free again**. It is one transaction, and running it twice does no harm (idempotent).
- **`purgeOldExpiredBookings`** uses the derived delete. It is called by the nightly cron job.
- Two more counters (`confirmed`, `expired`) join the Day 11 metrics.

---

### 5.7 `BookingController.java` (CHANGED): the confirm endpoint

**Path:** `src/main/java/com/busgo/controller/BookingController.java`

Add this method (after `getMyBookings`; keep everything else):

```java
    @Operation(summary = "Confirm a booking",
               description = "Confirms a PENDING booking before its hold time is over. "
                       + "After that time the seats are released and the booking is EXPIRED (409).")
    @PostMapping("/{pnr}/confirm")
    public BookingResponse confirmBooking(
            @Parameter(description = "Booking code", example = "BGK7M2QX9P")
            @PathVariable("pnr") String pnr,
            Authentication authentication) {

        boolean admin = authentication.getAuthorities().stream()
                .anyMatch(authority -> authority.getAuthority().equals("ROLE_ADMIN"));
        return bookingService.confirmBooking(pnr, authentication.getName(), admin);
    }
```

**Explanation:** `POST /api/bookings/{pnr}/confirm` is covered by the existing rule `/api/bookings/**` → `authenticated()`. The service checks the owner. Because `/my` and `/{pnr}/confirm` are different shapes, they do not clash with `/{pnr}`.

---

### 5.8 Scheduling: `SchedulingConfig` and `BookingScheduler`

**`SchedulingConfig.java`**

**Path:** `src/main/java/com/busgo/config/SchedulingConfig.java`

```java
package com.busgo.config;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableScheduling;

// Switches @Scheduled on. busgo.scheduling.enabled=false turns ALL jobs off (the tests do that).
@Configuration
@EnableScheduling
@ConditionalOnProperty(name = "busgo.scheduling.enabled", havingValue = "true", matchIfMissing = true)
public class SchedulingConfig {
}
```

**`BookingScheduler.java`**

**Path:** `src/main/java/com/busgo/config/BookingScheduler.java`

```java
package com.busgo.config;

import java.util.concurrent.TimeUnit;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import com.busgo.service.BookingService;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

// The background jobs of BusGo. They run without any request and without a logged-in user,
// so they only call a SERVICE (which has its own @Transactional).
@Component
@RequiredArgsConstructor
@Slf4j
@ConditionalOnProperty(name = "busgo.scheduling.enabled", havingValue = "true", matchIfMissing = true)
public class BookingScheduler {

    private final BookingService bookingService;

    @Value("${busgo.booking.purge-after-days}")
    private int purgeAfterDays;

    // JOB 1: release the seats of holds that were not confirmed in time.
    // fixedDelay: wait 30 seconds AFTER the previous run has finished, so two runs never overlap.
    @Scheduled(fixedDelayString = "${busgo.booking.hold-cleanup-seconds}",
               initialDelayString = "${busgo.booking.hold-cleanup-seconds}",
               timeUnit = TimeUnit.SECONDS)
    public void releaseExpiredHolds() {
        int released = bookingService.releaseExpiredHolds();
        log.debug("Hold cleanup finished: {} booking(s) released", released);
    }

    // JOB 2: every night at 03:00 India time (the cron text comes from the configuration):
    // delete the bookings that expired more than 30 days ago.
    // Cron fields: second minute hour day-of-month month day-of-week
    @Scheduled(cron = "${busgo.booking.purge-cron}", zone = "Asia/Kolkata")
    public void purgeOldExpiredBookings() {
        long deleted = bookingService.purgeOldExpiredBookings(purgeAfterDays);
        log.debug("Purge finished: {} booking(s) deleted", deleted);
    }
}
```

**Explanation:**

- `@EnableScheduling` starts Spring's scheduler. Without it, `@Scheduled` is **silently ignored**.
- `fixedDelayString` / `initialDelayString` read the interval from the **properties file** (the `String` versions accept `${...}` placeholders), and `timeUnit = SECONDS` says the number means seconds.
- `cron` + `zone`: 03:00 **in India**, whatever the server's own time zone is.
- The scheduler class calls **`bookingService`** (a bean), so the **`@Transactional`** of the service applies (no self-invocation).
- If a job throws an exception, Spring **logs it and runs the job again** at the next time.
- `@ConditionalOnProperty` lets us switch the jobs off, which is what the test profile does.

---

### 5.9 Caching: `CacheConfig` and the two services

**`CacheConfig.java`**

**Path:** `src/main/java/com/busgo/config/CacheConfig.java`

```java
package com.busgo.config;

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Configuration;

// Switches @Cacheable / @CacheEvict on. The caches themselves are configured in application.properties.
@Configuration
@EnableCaching
public class CacheConfig {
}
```

**`CityService.java`** (CHANGED): add the import `org.springframework.cache.annotation.Cacheable` and annotate the two read methods (the code inside does not change):

```java
    // Business rule: cities are always shown in alphabetical order
    @Cacheable("cities")
    public List<City> getAllCities() {
        // ... same code as before ...
    }

    // Business rule: only popular cities, in alphabetical order
    @Cacheable("popularCities")
    public List<City> getPopularCities() {
        // ... same code as before ...
    }
```

**`RouteService.java`** (CHANGED): add the imports `org.springframework.cache.annotation.CacheEvict` and `org.springframework.cache.annotation.Cacheable`, and change two methods:

```java
    @Cacheable("routes")
    public List<RouteResponse> getAllRoutes() {
        // ... same code as before ...
    }

    @Transactional   // read-write: this method inserts a row
    @CacheEvict(cacheNames = "routes", allEntries = true)    // the data changed: forget the cached list
    public RouteResponse createRoute(RouteRequest request) {
        // ... same code as before ...
    }
```

**Explanation:**

- `@Cacheable("cities")`: the **first** call runs the method (and the SQL) and stores the result under the cache name `cities`. The next calls **return the stored list without running the method**. After 10 minutes the entry expires (the Caffeine `spec`).
- The methods have **no parameters**, so there is only one entry per cache (the key is "empty"). For a method with parameters, the key is built from the parameters.
- `getPopularCities()` calls `getAllCities()` through `this` (**self-invocation**), so that **inner call is not cached**. That is fine here, because `getPopularCities()` is itself cached. It shows the proxy rule again.
- `RouteService` caches **`RouteResponse` records**, which are immutable DTOs. We never cache entities with lazy relationships.
- `@CacheEvict(allEntries = true)` on `createRoute`: a new route changes the list, so the cached list must go. **Every method that changes the data must evict the cache.** If you forget, customers see old data until the TTL ends.
- Seat availability and trip lists are **not** cached: they change with every booking.

---

### 5.10 File upload

**`FileStorageService.java`** (NEW)

**Path:** `src/main/java/com/busgo/service/FileStorageService.java`

```java
package com.busgo.service;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.UUID;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.io.FileSystemResource;
import org.springframework.core.io.Resource;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.multipart.MultipartFile;

import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;

import lombok.extern.slf4j.Slf4j;

// Stores uploaded images on disk, safely. The database keeps only the generated file NAME.
@Service
@Slf4j
public class FileStorageService {

    private final Path root;

    public FileStorageService(@Value("${busgo.upload.dir}") String uploadDir) throws IOException {
        this.root = Paths.get(uploadDir).toAbsolutePath().normalize();
        Files.createDirectories(root);
        log.info("Uploaded files are stored in {}", root);
    }

    // Saves the image and returns the NEW file name (for example 3f2c...e1.jpg)
    public String storeImage(MultipartFile file) {
        if (file == null || file.isEmpty()) {
            throw new InvalidRequestException("Please choose an image file");
        }

        byte[] bytes;
        try {
            bytes = file.getBytes();                     // at most 2 MB (multipart limit)
        } catch (IOException ex) {
            throw new IllegalStateException("Could not read the uploaded file", ex);
        }

        // Look at the CONTENT. The file name and the Content-Type header are written by the client,
        // so they prove nothing.
        String extension = detectExtension(bytes);
        if (extension == null) {
            throw new InvalidRequestException("Only JPEG, PNG or WebP images are allowed");
        }

        // OUR name: never the client's file name (path traversal, name clashes)
        String fileName = UUID.randomUUID() + "." + extension;
        Path target = root.resolve(fileName).normalize();
        if (!target.startsWith(root)) {                   // cannot happen with a generated name: a safety net
            throw new InvalidRequestException("Invalid file name");
        }

        try {
            Files.write(target, bytes);
        } catch (IOException ex) {
            throw new IllegalStateException("Could not store the file", ex);
        }
        return fileName;
    }

    // Returns the stored file, or 404
    public Resource load(String fileName) {
        Path file = root.resolve(fileName).normalize();
        if (!file.startsWith(root) || !Files.isReadable(file)) {
            throw new ResourceNotFoundException("File not found");
        }
        return new FileSystemResource(file);
    }

    // Best effort: a missing file is not an error
    public void delete(String fileName) {
        try {
            Path file = root.resolve(fileName).normalize();
            if (file.startsWith(root)) {
                Files.deleteIfExists(file);
            }
        } catch (IOException ex) {
            log.warn("Could not delete the file {}: {}", fileName, ex.getMessage());
        }
    }

    public MediaType mediaTypeOf(String fileName) {
        String name = fileName.toLowerCase();
        if (name.endsWith(".png")) {
            return MediaType.IMAGE_PNG;
        }
        if (name.endsWith(".webp")) {
            return MediaType.parseMediaType("image/webp");
        }
        return MediaType.IMAGE_JPEG;
    }

    // The first bytes ("magic bytes") tell what a file really is
    private static String detectExtension(byte[] b) {
        // JPEG: FF D8 FF
        if (b.length >= 3 && (b[0] & 0xFF) == 0xFF && (b[1] & 0xFF) == 0xD8 && (b[2] & 0xFF) == 0xFF) {
            return "jpg";
        }
        // PNG: 89 'P' 'N' 'G' 0D 0A 1A 0A
        if (b.length >= 8 && (b[0] & 0xFF) == 0x89 && b[1] == 'P' && b[2] == 'N' && b[3] == 'G'
                && b[4] == 0x0D && b[5] == 0x0A && b[6] == 0x1A && b[7] == 0x0A) {
            return "png";
        }
        // WebP: "RIFF" + 4 size bytes + "WEBP"
        if (b.length >= 12 && b[0] == 'R' && b[1] == 'I' && b[2] == 'F' && b[3] == 'F'
                && b[8] == 'W' && b[9] == 'E' && b[10] == 'B' && b[11] == 'P') {
            return "webp";
        }
        return null;
    }
}
```

**Explanation:**

- The upload **folder** comes from the configuration (`busgo.upload.dir`) and is created at startup.
- **Content check:** `detectExtension` reads the first bytes. A text file renamed to `.jpg` fails here. We also decide the **extension ourselves**.
- **Our own file name** `UUID.extension`: the client's name is never used, so `../../x` tricks and name clashes are impossible. `startsWith(root)` is a second protection (`normalize()` removes `..` parts).
- `load` refuses anything that resolves **outside** the upload folder.
- SVG and HTML are **not** in the list on purpose (they can carry scripts).
- The service knows nothing about the database or about buses: it only handles files.

**`BusService.java`** (CHANGED): add the imports `org.springframework.web.multipart.MultipartFile` and `com.busgo.dto.PhotoFile`, the new dependency, two new methods, and a small change in `deleteBus`.

*New dependency* (next to the others, with `@RequiredArgsConstructor` it joins the constructor automatically):

```java
    private final FileStorageService fileStorageService;
```

*New methods:*

```java
    // ---------- PHOTO ----------

    public BusResponse uploadPhoto(Long id, MultipartFile file) {
        Bus bus = findBus(id);

        String newFile = fileStorageService.storeImage(file);      // 1. write the file
        String oldFile = bus.getPhotoFileName();

        try {
            bus.setPhotoFileName(newFile);                         // 2. write the database
            busRepository.save(bus);
        } catch (RuntimeException ex) {
            fileStorageService.delete(newFile);                    // the database failed: do not leave a useless file
            throw ex;
        }

        if (oldFile != null) {
            fileStorageService.delete(oldFile);                    // 3. the old photo is not needed any more
        }
        log.info("Photo of bus {} replaced", id);
        return busMapper.toResponse(bus);
    }

    public PhotoFile getPhoto(Long id) {
        Bus bus = findBus(id);
        if (bus.getPhotoFileName() == null) {
            throw new ResourceNotFoundException("This bus has no photo");
        }
        return new PhotoFile(fileStorageService.load(bus.getPhotoFileName()),
                fileStorageService.mediaTypeOf(bus.getPhotoFileName()));
    }
```

*`deleteBus` now also removes the photo file:*

```java
    public void deleteBus(Long id) {
        Bus bus = findBus(id);                                   // 404 if the bus does not exist
        if (tripRepository.existsByBusId(id)) {
            throw new ConflictException("Bus cannot be deleted because it still has scheduled trips");
        }
        String photoFile = bus.getPhotoFileName();
        busRepository.deleteById(id);
        if (photoFile != null) {
            fileStorageService.delete(photoFile);
        }
    }
```

**Explanation:** a file and a database row cannot be saved in **one transaction**, so we order the steps to avoid leftovers: write the file, then the database (delete the new file if the database fails), then delete the old file.

**`BusController.java`** (CHANGED): add the imports `java.time.Duration`, `org.springframework.core.io.Resource`, `org.springframework.http.CacheControl`, `org.springframework.http.MediaType`, `org.springframework.web.multipart.MultipartFile` and `com.busgo.dto.PhotoFile`, and add two methods:

```java
    @Operation(summary = "Upload the photo of a bus",
               description = "JPEG, PNG or WebP, at most 2 MB. Replaces the old photo. Administrators only.")
    @PostMapping(path = "/{id}/photo", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public BusResponse uploadPhoto(@PathVariable("id") Long id,
                                   @RequestParam("file") MultipartFile file) {
        return busService.uploadPhoto(id, file);
    }

    @Operation(summary = "The photo of a bus",
               description = "Public, so that a web page can show it with an img tag.")
    @GetMapping("/{id}/photo")
    public ResponseEntity<Resource> getPhoto(@PathVariable("id") Long id) {
        PhotoFile photo = busService.getPhoto(id);

        return ResponseEntity.ok()
                .contentType(photo.mediaType())
                .cacheControl(CacheControl.maxAge(Duration.ofHours(1)).cachePublic())   // the BROWSER may keep it for an hour
                .body(photo.resource());
    }
```

**Explanation:**

- `consumes = MULTIPART_FORM_DATA_VALUE` and `@RequestParam("file") MultipartFile file`: the request must be a multipart request with a part named `file`.
- The download returns a `Resource` (the file) with the right `Content-Type` and a `Cache-Control` header.
- Swagger UI shows a file chooser for the upload automatically.

**`SecurityConfig.java`** (CHANGED): the photo must be **public** (an `<img>` tag cannot send a token). Add this rule **before** the admin rule `/api/buses/**` (the first match wins!):

```java
                // --- read-only customer search API: public ---
                .requestMatchers(HttpMethod.GET,
                        "/api/hello", "/api/status", "/api/info",
                        "/api/cities/**", "/api/routes", "/api/trips/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/buses/*/trips").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/buses/*/photo").permitAll()      // <-- NEW

                // --- admin only ---
                .requestMatchers("/api/buses/**").hasRole("ADMIN")
```

(The upload is a `POST` to `/api/buses/{id}/photo`, which stays covered by the admin rule.)

**`GlobalExceptionHandler.java`** (CHANGED): add the imports `org.springframework.web.multipart.MaxUploadSizeExceededException` and `org.springframework.web.multipart.support.MissingServletRequestPartException`, and two handlers:

```java
    // ---------- File upload ----------

    // The file is bigger than spring.servlet.multipart.max-file-size
    @ExceptionHandler(MaxUploadSizeExceededException.class)
    public ResponseEntity<ApiError> handleUploadTooBig(MaxUploadSizeExceededException ex, HttpServletRequest request) {
        return build(HttpStatus.PAYLOAD_TOO_LARGE, "The file is too big. The maximum size is 2 MB.", request);
    }

    // A multipart request without the part called "file"
    @ExceptionHandler(MissingServletRequestPartException.class)
    public ResponseEntity<ApiError> handleMissingPart(MissingServletRequestPartException ex, HttpServletRequest request) {
        return build(HttpStatus.BAD_REQUEST, "The part '" + ex.getRequestPartName()
                + "' is missing. Send a multipart request with a file in a part named 'file'.", request);
    }
```

**Explanation:** without these handlers, our catch-all would turn these client mistakes into a wrong **500**. The correct answers are **413** (too big) and **400** (no file).

---

### 5.11 Update the Day 15 tests

**First run the tests as they are.** After today's changes, `BookingServiceTest` does not even compile (the constructor has a new parameter), and the integration test expects `CONFIRMED`. This is the tests doing their job: **they show every place where behaviour changed.** Fix them as follows.

**`application-test.properties`** (CHANGED): add:

```properties
# ---------- Day 16 ----------
# No background jobs and no cache during tests: data must not change by itself or be remembered
busgo.scheduling.enabled=false
spring.cache.type=none
busgo.upload.dir=target/test-uploads
```

**`BookingServiceTest.java`** (CHANGED)

1. In `setUp()`, the constructor gets the hold time as its last argument (5 minutes):

```java
        bookingService = new BookingService(bookingRepository, tripRepository, seatRepository,
                bookedSeatRepository, appUserRepository,
                new BookingMapper(new BusMapper()), meterRegistry, 6, 5);     // 6 = max seats, 5 = hold minutes
```

2. In `bookingFreeSeatsSucceeds`, a new booking is **PENDING** and has a hold time. Replace the status assertion (and update the `@DisplayName` to "Booking two free seats creates a PENDING booking with a PNR, a hold time and the right total"):

```java
        assertThat(response.status()).isEqualTo(BookingStatus.PENDING);
        assertThat(response.holdExpiresAt())
                .isAfter(LocalDateTime.now().plusMinutes(4))
                .isBefore(LocalDateTime.now().plusMinutes(6));
```

3. **Add** these helper and tests at the end of the class:

```java
    // ------------------------------------------------------------------
    // holds: confirm and release (Day 16)
    // ------------------------------------------------------------------
    private Booking pendingBookingOf(AppUser owner, LocalDateTime holdExpiresAt) {
        Booking booking = existingBookingOf(owner);
        booking.setStatus(BookingStatus.PENDING);
        booking.setHoldExpiresAt(holdExpiresAt);
        return booking;
    }

    @Test
    @DisplayName("The owner confirms a PENDING booking in time: it becomes CONFIRMED and the hold time is cleared")
    void ownerConfirmsAPendingBooking() {
        Booking pending = pendingBookingOf(customer, LocalDateTime.now().plusMinutes(3));
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(pending));
        when(bookingRepository.save(any(Booking.class))).thenAnswer(invocation -> invocation.getArgument(0));

        BookingResponse response = bookingService.confirmBooking("BGTEST0001", CUSTOMER_EMAIL, false);

        assertThat(response.status()).isEqualTo(BookingStatus.CONFIRMED);
        assertThat(response.holdExpiresAt()).isNull();
        assertThat(counter("busgo.bookings.confirmed")).isEqualTo(1.0);
    }

    @Test
    void confirmingTwiceIsHarmless() {
        Booking confirmed = existingBookingOf(customer);          // CONFIRMED
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(confirmed));

        BookingResponse response = bookingService.confirmBooking("BGTEST0001", CUSTOMER_EMAIL, false);

        assertThat(response.status()).isEqualTo(BookingStatus.CONFIRMED);
        verify(bookingRepository, never()).save(any());
    }

    @Test
    @DisplayName("A hold that is over cannot be confirmed, even if the job has not run yet")
    void expiredHoldCannotBeConfirmed() {
        Booking late = pendingBookingOf(customer, LocalDateTime.now().minusSeconds(1));
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(late));

        assertThatThrownBy(() -> bookingService.confirmBooking("BGTEST0001", CUSTOMER_EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessage("The seat hold has expired. Please book again.");

        assertThat(late.getStatus()).isEqualTo(BookingStatus.PENDING);
        verify(bookingRepository, never()).save(any());
    }

    @Test
    void expiredBookingCannotBeConfirmed() {
        Booking expired = existingBookingOf(customer);
        expired.setStatus(BookingStatus.EXPIRED);
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(expired));

        assertThatThrownBy(() -> bookingService.confirmBooking("BGTEST0001", CUSTOMER_EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessageContaining("EXPIRED");
    }

    @Test
    void anotherCustomerCannotConfirmMyBooking() {
        Booking pending = pendingBookingOf(customer, LocalDateTime.now().plusMinutes(3));
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(pending));

        assertThatThrownBy(() -> bookingService.confirmBooking("BGTEST0001", "sita@example.com", false))
                .isInstanceOf(AccessDeniedException.class);
    }

    @Test
    @DisplayName("The job releases the seats: status EXPIRED, passengers removed, counter increased")
    void releaseExpiredHoldsFreesTheSeats() {
        Booking overdue = pendingBookingOf(customer, LocalDateTime.now().minusMinutes(1));
        when(bookingRepository.findByStatusAndHoldExpiresAtBefore(eq(BookingStatus.PENDING), any(LocalDateTime.class)))
                .thenReturn(List.of(overdue));

        int released = bookingService.releaseExpiredHolds();

        assertThat(released).isEqualTo(1);
        assertThat(overdue.getStatus()).isEqualTo(BookingStatus.EXPIRED);
        assertThat(overdue.getBookedSeats()).isEmpty();           // the rows will be deleted: the seats are free
        assertThat(counter("busgo.bookings.expired")).isEqualTo(1.0);
    }

    @Test
    void releaseDoesNothingWhenNoHoldHasExpired() {
        when(bookingRepository.findByStatusAndHoldExpiresAtBefore(eq(BookingStatus.PENDING), any(LocalDateTime.class)))
                .thenReturn(List.of());

        assertThat(bookingService.releaseExpiredHolds()).isZero();
        assertThat(counter("busgo.bookings.expired")).isEqualTo(0.0);
    }
```

**`BusControllerWebMvcTest.java`** (CHANGED): `BusResponse` has a new last component. In `sampleBus`:

```java
    private BusResponse sampleBus(Long id) {
        return new BusResponse(id, "TS10MN4321", "Morning Star Travels", BusType.SLEEPER, true, 36, 1350.0,
                "AC Sleeper", null);                 // null = no photo
    }
```

**`BusMapperTest.java`** (CHANGED): add this test:

```java
    @Test
    void photoUrlContainsTheFileNameSoACachedOldPhotoIsNeverShown() {
        Bus bus = new Bus("TS09AB1234", "VRL Travels", BusType.SLEEPER, true, 36, 1200.0);
        bus.setId(7L);
        assertThat(mapper.toResponse(bus).photoUrl()).isNull();                      // no photo yet

        bus.setPhotoFileName("abc123.jpg");
        assertThat(mapper.toResponse(bus).photoUrl()).isEqualTo("/api/buses/7/photo?v=abc123.jpg");
    }
```

**`BookingFlowIntegrationTest.java`** (CHANGED)

1. Add two autowired fields: `@Autowired private BookingService bookingService;` and `@Autowired private BookingRepository bookingRepository;` (with their imports).
2. In `customerBooksSeatsAndTheyBecomeUnavailable`, a new booking is `PENDING`: change `.andExpect(jsonPath("$.status").value("CONFIRMED"))` to `"PENDING"` and add `.andExpect(jsonPath("$.holdExpiresAt").isNotEmpty())`.
3. **Add** these tests:

```java
    @Test
    @DisplayName("The customer confirms a held booking: CONFIRMED, and the seats stay taken")
    void customerConfirmsTheBooking() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1");

        mockMvc.perform(post("/api/bookings/{pnr}/confirm", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("CONFIRMED"))
                .andExpect(jsonPath("$.holdExpiresAt").doesNotExist());

        mockMvc.perform(get("/api/trips/{id}/seats", trip.getId()))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L1')].available").value(false));
    }

    @Test
    @DisplayName("Another customer cannot confirm my booking")
    void otherCustomerCannotConfirm() throws Exception {
        String pnr = bookAndGetPnr(loginAndGetToken("ravi@example.com", "Customer@123"), "L1");

        mockMvc.perform(post("/api/bookings/{pnr}/confirm", pnr)
                        .header("Authorization", "Bearer " + loginAndGetToken("sita@example.com", "Customer@123")))
                .andExpect(status().isForbidden());
    }

    @Test
    @DisplayName("When the hold is over the job releases the seats and the booking is EXPIRED")
    void expiredHoldReleasesTheSeats() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1", "L2");

        // Travel in time: make the hold end one minute ago
        Booking booking = bookingRepository.findByPnr(pnr).orElseThrow();
        booking.setHoldExpiresAt(LocalDateTime.now().minusMinutes(1));
        bookingRepository.saveAndFlush(booking);

        int released = bookingService.releaseExpiredHolds();          // what the scheduler calls

        assertThat(released).isEqualTo(1);

        mockMvc.perform(get("/api/trips/{id}/seats", trip.getId()))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L1')].available").value(true))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L2')].available").value(true));

        mockMvc.perform(get("/api/bookings/{pnr}", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("EXPIRED"))
                .andExpect(jsonPath("$.passengers.length()").value(0));

        // ... and the expired booking can not be confirmed any more
        mockMvc.perform(post("/api/bookings/{pnr}/confirm", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isConflict());
    }
```

(Add the imports for `Booking`, `BookingService`, `BookingRepository` and `LocalDateTime` is already there.)

**`FileStorageServiceTest.java`** (NEW)

**Path:** `src/test/java/com/busgo/service/FileStorageServiceTest.java`

```java
package com.busgo.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;
import org.springframework.mock.web.MockMultipartFile;

import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;

class FileStorageServiceTest {

    // The first bytes of a JPEG and of a PNG file (what makes them "images")
    private static final byte[] JPEG = {(byte) 0xFF, (byte) 0xD8, (byte) 0xFF, (byte) 0xE0, 0, 0x10};
    private static final byte[] PNG = {(byte) 0x89, 'P', 'N', 'G', 0x0D, 0x0A, 0x1A, 0x0A, 0, 0};

    @TempDir                         // JUnit creates a fresh folder for each test and deletes it afterwards
    Path folder;

    private FileStorageService service;

    @BeforeEach
    void setUp() throws IOException {
        service = new FileStorageService(folder.toString());
    }

    @Test
    @DisplayName("A real JPEG is stored under OUR generated name, not the client's name")
    void storesAJpegUnderAGeneratedName() throws IOException {
        MockMultipartFile upload = new MockMultipartFile("file", "../../evil name.jpg", "image/jpeg", JPEG);

        String fileName = service.storeImage(upload);

        assertThat(fileName).matches("[0-9a-f\\-]{36}\\.jpg");           // UUID + extension
        assertThat(fileName).doesNotContain("evil").doesNotContain("..");
        assertThat(Files.exists(folder.resolve(fileName))).isTrue();
        assertThat(Files.readAllBytes(folder.resolve(fileName))).isEqualTo(JPEG);
    }

    @Test
    void extensionComesFromTheContentNotFromTheName() {
        // A PNG that the client calls "photo.jpg"
        MockMultipartFile upload = new MockMultipartFile("file", "photo.jpg", "image/jpeg", PNG);

        assertThat(service.storeImage(upload)).endsWith(".png");
    }

    @Test
    @DisplayName("A text file with the name photo.jpg is refused: only the content counts")
    void fakeImageIsRefused() {
        MockMultipartFile fake = new MockMultipartFile("file", "photo.jpg", "image/jpeg",
                "this is not an image".getBytes(StandardCharsets.UTF_8));

        assertThatThrownBy(() -> service.storeImage(fake))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Only JPEG, PNG or WebP images are allowed");
    }

    @Test
    void emptyFileIsRefused() {
        MockMultipartFile empty = new MockMultipartFile("file", "photo.jpg", "image/jpeg", new byte[0]);

        assertThatThrownBy(() -> service.storeImage(empty))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Please choose an image file");
    }

    @Test
    @DisplayName("Path traversal: a name that points outside the folder is not found")
    void cannotReadFilesOutsideTheUploadFolder() throws IOException {
        Path outside = Files.createTempFile("secret", ".txt");           // a file OUTSIDE the upload folder

        assertThatThrownBy(() -> service.load("../" + outside.getFileName()))
                .isInstanceOf(ResourceNotFoundException.class);
    }

    @Test
    void storedFileCanBeLoadedAndDeleted() {
        String fileName = service.storeImage(new MockMultipartFile("file", "a.png", "image/png", PNG));

        assertThat(service.load(fileName).exists()).isTrue();

        service.delete(fileName);

        assertThatThrownBy(() -> service.load(fileName)).isInstanceOf(ResourceNotFoundException.class);
        service.delete(fileName);                                       // deleting twice is harmless
    }
}
```

**Explanation:**

- **`@TempDir`**: JUnit gives every test its own empty folder, and removes it afterwards. File tests never touch real folders.
- `MockMultipartFile` (from `spring-test`, part of `spring-boot-starter-test`) fakes an uploaded file.
- The tests prove the **security rules**: a generated name, content over name, a fake image refused, no escape from the folder.
- The `BookingServiceTest` additions prove the **state rules** of the holds. The integration test `expiredHoldReleasesTheSeats` makes the hold "end one minute ago" and runs the same method that the scheduler calls: **no waiting for real minutes**.
- After these changes the whole suite is **green again**.

---

### 5.12 Front end

**`busgo-ui/css/style.css`** (CHANGED): add:

```css
/* ----- booking statuses ----- */
.status.PENDING { background: #e8a20c; }
.status.EXPIRED { background: #888; }

/* ----- bus photo ----- */
.thumb { width: 96px; height: 64px; object-fit: cover; border-radius: 6px; background: #eee; }
.bus-main { display: flex; gap: 14px; align-items: center; }

/* ----- the hold countdown on the ticket ----- */
.hold-banner { background: #fff6e0; border: 1px solid #f0c36d; border-radius: 8px; padding: 14px 16px;
               margin-bottom: 16px; font-size: 15px; }
.hold-banner .countdown { font-size: 22px; font-weight: bold; color: #c77700; margin: 0 6px; }
.expired-banner { background: #fdecee; border: 1px solid #f3b4ba; border-radius: 8px; padding: 14px 16px;
                  margin-bottom: 16px; color: #b0262e; }
```

**`busgo-ui/ticket.html`** (CHANGED): replace the whole file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Your Ticket</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="top">
        <a class="brand" href="index.html">&#128652; BusGo</a>
        <div class="user-bar" id="userBar"></div>
    </header>

    <main>
        <div id="msg" class="msg"></div>
        <div id="ticket"></div>
        <div class="no-print" id="actions" style="display:none;">
            <button onclick="window.print()">Print ticket</button>
            <a class="btn" href="my-bookings.html">My bookings</a>
        </div>
    </main>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        let pnr = null;
        let timer = null;       // the countdown
        let pollCount = 0;      // how often we asked "has the server released the seats yet?"

        if (requireLogin()) {
            init();
        }

        function init() {
            renderUserBar("userBar");
            pnr = new URLSearchParams(window.location.search).get("pnr");
            if (!pnr) {
                showMessage("No booking code was given.", false);
                return;
            }
            loadTicket();
        }

        // ---------- GET /api/bookings/{pnr} ----------
        function loadTicket() {
            apiFetch("/api/bookings/" + encodeURIComponent(pnr))
                .then(r => r.ok ? r.json() : readError(r, "Could not load the ticket").then(text => Promise.reject(text)))
                .then(renderTicket)
                .catch(err => showMessage(errorText(err), false));
        }

        function renderTicket(t) {
            if (timer) {
                clearInterval(timer);
                timer = null;
            }

            const rows = t.passengers.map(p => `
                <tr>
                    <td>${esc(p.seatNumber)}</td>
                    <td>${esc(p.name)}</td>
                    <td>${p.age}</td>
                    <td>${esc(p.gender)}</td>
                </tr>`).join("");

            let banner = "";
            if (t.status === "PENDING") {
                banner = `
                    <div class="hold-banner no-print">
                        Your seats are held for <span class="countdown" id="countdown">--:--</span>
                        Confirm the booking before the time is over, or the seats are released.
                        <button id="confirmBtn" onclick="confirmBooking()" style="margin-left:10px;">Confirm booking</button>
                    </div>`;
            } else if (t.status === "EXPIRED") {
                banner = `
                    <div class="expired-banner no-print">
                        This booking was not confirmed in time, so the seats were released.
                        <a href="index.html">Search again</a>
                    </div>`;
            }

            const details = t.passengers.length === 0 ? "" : `
                <table>
                    <thead><tr><th>Seat</th><th>Passenger</th><th>Age</th><th>Gender</th></tr></thead>
                    <tbody>${rows}</tbody>
                </table>
                <p style="margin-top:14px;"><b>Total: &#8377;${t.totalAmount.toFixed(2)}</b>
                    <span class="muted">(&#8377;${t.farePerSeat} x ${t.passengers.length})</span></p>`;

            document.getElementById("ticket").innerHTML = `
                ${banner}
                <div class="card ticket">
                    <div class="head">
                        <div>
                            <small class="muted">BOOKING CODE (PNR)</small>
                            <div class="pnr">${esc(t.pnr)}</div>
                        </div>
                        <div><span class="status ${esc(t.status)}">${esc(t.status)}</span></div>
                    </div>

                    <div class="route">${esc(t.source)} &rarr; ${esc(t.destination)}</div>
                    <div>Departs <b>${dayOnly(t.departureTime)}, ${timeOnly(t.departureTime)}</b>
                         &nbsp;|&nbsp; Arrives <b>${dayOnly(t.arrivalTime)}, ${timeOnly(t.arrivalTime)}</b></div>
                    <div style="margin-top:6px;">${esc(t.operatorName)} (${esc(t.busNumber)})
                         <span class="tag">${esc(t.busCategory)}</span></div>

                    ${details}

                    <p class="muted" style="margin-top:8px;">
                        Contact: ${esc(t.contactName)}, ${esc(t.contactPhone)}, ${esc(t.contactEmail)}
                        &nbsp;|&nbsp; Booked on ${dayOnly(t.bookedAt)}, ${timeOnly(t.bookedAt)}</p>
                </div>`;

            document.getElementById("actions").style.display = "block";

            if (t.status === "PENDING") {
                startCountdown(t);
            }
        }

        // ---------- the countdown ----------
        function startCountdown(t) {
            const end = new Date(t.holdExpiresAt).getTime();
            let finished = false;       // true when the hold time is already over

            const tick = () => {
                const box = document.getElementById("countdown");
                if (!box) return;

                const left = Math.floor((end - Date.now()) / 1000);
                if (left <= 0) {
                    finished = true;
                    clearInterval(timer);
                    timer = null;
                    box.textContent = "00:00";
                    document.getElementById("confirmBtn").disabled = true;
                    showMessage("The hold time is over. The seats are being released...", false);
                    // The server job runs every 30 seconds: ask again in 5 seconds (at most 12 times)
                    if (++pollCount <= 12) {
                        setTimeout(loadTicket, 5000);
                    }
                    return;
                }
                const minutes = String(Math.floor(left / 60)).padStart(2, "0");
                const seconds = String(left % 60).padStart(2, "0");
                box.textContent = minutes + ":" + seconds;
            };

            tick();
            if (!finished) {            // only keep ticking while there is time left
                timer = setInterval(tick, 1000);
            }
        }

        // ---------- POST /api/bookings/{pnr}/confirm ----------
        function confirmBooking() {
            const button = document.getElementById("confirmBtn");
            button.disabled = true;

            apiFetch("/api/bookings/" + encodeURIComponent(pnr) + "/confirm", { method: "POST" })
                .then(r => {
                    if (r.ok) {
                        return r.json().then(ticket => {
                            showMessage("Booking confirmed. Have a nice trip!", true);
                            renderTicket(ticket);
                        });
                    }
                    return readError(r, "Could not confirm the booking").then(text => {
                        showMessage(text, false);
                        button.disabled = false;
                    });
                })
                .catch(err => {
                    showMessage(errorText(err), false);
                    button.disabled = false;
                });
        }
    </script>
</body>
</html>
```

**`busgo-ui/search.html`** (CHANGED): show the bus photo. In `render(...)`, change the **first** `<div>` of the card (the one with the operator name):

```javascript
                        <div class="bus-main">
                            ${t.busPhotoUrl ? `<img class="thumb" alt="" src="${esc(API_BASE_URL + t.busPhotoUrl)}">` : ""}
                            <div>
                                <div class="name">${esc(t.operatorName)}</div>
                                <small>${esc(t.busNumber)}</small><br>
                                <span class="tag">${esc(t.busCategory)}</span>
                            </div>
                        </div>
```

**`busgo-ui/booking.html`** (CHANGED): the same idea in `renderTrip()`: replace the first `<div>` inside `<div class="bus">`:

```javascript
                    <div class="bus-main">
                        ${trip.busPhotoUrl ? `<img class="thumb" alt="" src="${esc(API_BASE_URL + trip.busPhotoUrl)}">` : ""}
                        <div>
                            <div class="name">${esc(trip.operatorName)}</div>
                            <small>${esc(trip.busNumber)}</small><br>
                            <span class="tag">${esc(trip.busCategory)}</span>
                        </div>
                    </div>
```

**`busgo-ui/my-bookings.html`** (CHANGED): an expired booking has no passengers. In `render(...)` replace the line that builds `seats`:

```javascript
                const seats = b.passengers.length > 0
                    ? b.passengers.map(p => p.seatNumber).join(", ")
                    : "released";
```

**`busgo/src/main/resources/static/buses.html`** (CHANGED): the admin page gets a **Photo** column and an **upload button**. (This page is inside Spring Boot, so it is on the same origin as the API.)

1. In `<thead>` add a header cell `<th>Photo</th>` (for example before `<th>Actions</th>`), and in the "No buses found" row change `colspan='7'` to `colspan='8'`.
2. In the row template of `loadBuses()` add a cell before the actions cell, and a button in the actions:

```javascript
                                <td>${b.photoUrl
                                    ? `<img src="${esc(b.photoUrl)}" alt=""
                                            style="width:70px;height:46px;object-fit:cover;border-radius:6px;">`
                                    : "<small>no photo</small>"}</td>
                                <td>
                                    <button class="small" onclick="editPrice(${b.id})">Edit price</button>
                                    <button class="small" onclick="choosePhoto(${b.id})">Photo</button>
                                    <button class="small grey" onclick="deleteBus(${b.id})">Delete</button>
                                </td>
```

3. Add this function to the script:

```javascript
        // ---------- POST /api/buses/{id}/photo (multipart upload) ----------
        function choosePhoto(id) {
            const input = document.createElement("input");
            input.type = "file";
            input.accept = "image/jpeg,image/png,image/webp";
            input.onchange = () => {
                if (!input.files.length) return;

                const formData = new FormData();
                formData.append("file", input.files[0]);        // the part must be called "file"

                // NO Content-Type header here: the browser adds "multipart/form-data; boundary=..." by itself
                authFetch(API + "/" + id + "/photo", { method: "POST", body: formData })
                    .then(r => {
                        if (r.ok) {
                            showMessage("Photo uploaded (200 OK)", true);
                            loadBuses();
                        } else {
                            showError(r, "Could not upload the photo");
                        }
                    });
            };
            input.click();
        }
```

**Explanation:**

- **`ticket.html`:** a `PENDING` ticket shows a **countdown** from `holdExpiresAt` and a **Confirm booking** button. When the time reaches zero, the page asks the server again every 5 seconds (the job runs every 30 seconds) until the status changes to `EXPIRED`. An `EXPIRED` ticket shows a clear message and no passenger list. (The countdown compares the server's time with the browser's clock. They are the same computer in class. In production, use timestamps with a time zone, such as `Instant`.)
- **Thumbnails:** `API_BASE_URL + t.busPhotoUrl` builds the full address of the image. `<img>` loads it without CORS, and without a token, because the photo URL is public.
- **Upload:** `FormData` with the part name `file`, and **no manual `Content-Type`**.

---

## 6. How to Run and Test

Restart the Spring Boot app. (Make sure that you ran the `ALTER TABLE` of 5.0.) Watch for the startup lines:

```
Uploaded files are stored in D:\workspace\busgo\uploads
```

### 6.1 Seat holds: the whole story

**Part A: hold and confirm**

1. Log in as the customer (Swagger UI, or the BusGo web app).
2. `POST /api/bookings` for trip 1, seats `L1` and `L2` (same body as Day 10). **201**:

```json
{
    "pnr": "BGK7M2QX9P",
    "status": "PENDING",
    "bookedAt": "2026-12-09T14:05:12.345678",
    "holdExpiresAt": "2026-12-09T14:07:12.345678",
    "totalAmount": 2400.0,
    "passengers": [ ... ]
}
```

The `holdExpiresAt` is **2 minutes** after the booking (the dev setting).

3. `GET /api/trips/1/seats`: `L1` and `L2` are **not available** (held).
4. `POST /api/bookings/BGK7M2QX9P/confirm` (same user) **within 2 minutes** → **200**, `"status": "CONFIRMED"`, no `holdExpiresAt`. The seats stay booked.
5. Confirm again → **200** (harmless). Confirm as another customer → **403**.

**Part B: do nothing**

1. Book two **other** seats (`L5`, `L6`) and **do not confirm**.
2. Watch the Eclipse console. After `holdExpiresAt` (and within 30 seconds more) you see:

```
14:07:40.012 INFO  [no-req] c.b.service.BookingService - Released the seats of 1 expired booking(s)
```

(`[no-req]`: there was no web request: the **scheduler** did it.)

3. `GET /api/trips/1/seats`: `L5` and `L6` are **available again**.
4. `GET /api/bookings/{pnr}`: `"status": "EXPIRED"`, `"passengers": []`.
5. `POST /api/bookings/{pnr}/confirm` → **409** `This booking is EXPIRED and cannot be confirmed. Please book again.`
6. In Workbench: `SELECT pnr, status, hold_expires_at FROM bookings;` and `SELECT * FROM booked_seats;` The rows of the expired booking are **gone** from `booked_seats`.
7. Metrics: `GET /actuator/metrics/busgo.bookings.expired` (as admin) → `COUNT 1.0`. Also `busgo.bookings.created`, `busgo.bookings.confirmed`.

**Part C: the web app**

1. Run `busgo-ui`. Log in, search, choose seats, and click **Book now**. You arrive at the ticket page: a yellow banner with a **countdown** (02:00, 01:59, ...) and a **Confirm booking** button.
2. Click **Confirm booking**: the status turns green, `CONFIRMED`.
3. Book other seats and **wait**: when the countdown reaches 00:00, the page says "The hold time is over..." and, within about 30 seconds, the ticket changes to **EXPIRED** with the red message. Open the seat map of the trip in another tab: the seats are free.
4. `my-bookings.html` shows PENDING (orange), CONFIRMED (green) and EXPIRED (grey) tags.

**Part D: the scheduled tasks**

`GET http://localhost:8080/actuator/scheduledtasks` (admin token) shows our two jobs:

```json
{
    "cron": [ { "runnable": { "target": "com.busgo.config.BookingScheduler.purgeOldExpiredBookings" },
                "expression": "0 0 3 * * *" } ],
    "fixedDelay": [ { "runnable": { "target": "com.busgo.config.BookingScheduler.releaseExpiredHolds" },
                      "initialDelay": 30000, "interval": 30000 } ],
    "fixedRate": [], "custom": []
}
```

### 6.2 Caching

Open `GET /api/cities` in Postman (no login needed) and watch the **Eclipse console** (the SQL is logged in dev):

**First call:**

```
DEBUG org.hibernate.SQL - select c1_0.id, c1_0.name, ... from cities c1_0
INFO  RequestLoggingFilter - GET /api/cities -> 200 (18 ms)
```

**Second call and the following ones:** **no SQL line at all**, and:

```
INFO  RequestLoggingFilter - GET /api/cities -> 200 (2 ms)
```

**The numbers (admin token):**

- `GET /actuator/caches` lists the caches: `cities`, `popularCities`, `routes`.
- `GET /actuator/metrics/cache.gets?tag=cache:cities&tag=result:hit` → `COUNT` is the number of hits.
- `GET /actuator/metrics/cache.gets?tag=cache:cities&tag=result:miss` → `COUNT 1.0` (the first call).

**Stale data (the price of caching):**

1. In Workbench: `INSERT INTO cities (name, state, popular) VALUES ('Nagpur', 'Maharashtra', 0);`
2. `GET /api/cities`: **Nagpur is missing** (the cache answers).
3. Clear the cache: `DELETE /actuator/caches/cities` (admin token) → **204**.
4. `GET /api/cities`: Nagpur appears (and the SQL runs again). Without clearing it, the entry would also disappear by itself after 10 minutes (the TTL).

**Eviction on a write:** `GET /api/routes` (cached). Then `POST /api/routes` with a new route as admin (`@CacheEvict`), then `GET /api/routes` again: the new route is there at once, and the SQL ran again.

### 6.3 Photo upload

**In Swagger UI** (Authorize as the admin): open **Buses → POST /api/buses/{id}/photo → Try it out**, choose the bus id and a **JPEG or PNG under 2 MB**, **Execute**. **200**:

```json
{
    "id": 1,
    "busNumber": "TS09AB1234",
    "operatorName": "VRL Travels",
    "displayType": "AC Sleeper",
    "photoUrl": "/api/buses/1/photo?v=3f2c8a1e-7b0d-4a55-9c2e-1d4f6a8b9c10.jpg"
}
```

**In Postman:** `POST http://localhost:8080/api/buses/1/photo`, **Authorization → Bearer (admin token)**, **Body → form-data**, key **`file`** with the type **File** (use the dropdown on the key), choose the image. (Do **not** set the Content-Type header: Postman adds it.)

**Check the result:**

1. Open `http://localhost:8080/api/buses/1/photo` in the **browser**: the image appears (the endpoint is public).
2. Look at the folder `uploads` in the project: one file with a **UUID name**. In Workbench: `SELECT id, bus_number, photo_file_name FROM buses;`.
3. In the browser DevTools → Network: the photo response has `Content-Type: image/jpeg` and `Cache-Control: max-age=3600, public`.
4. Open the search page of `busgo-ui` (and the booking page): the **bus photo** appears on the card. The admin page `http://localhost:8080/buses.html` shows a thumbnail in the **Photo** column, and the **Photo** button lets you choose another file.
5. Upload a **second** photo for the same bus: the **old file disappears** from the `uploads` folder, and the `?v=` part of `photoUrl` changed.

**The protections:**

| What you do | Result |
|---|---|
| A `.txt` file renamed `photo.jpg` | **400** `Only JPEG, PNG or WebP images are allowed` |
| A real PNG that you renamed to `photo.jpg` | **200**, and the stored file ends with `.png` (the content decides) |
| An image larger than 2 MB | **413** `The file is too big. The maximum size is 2 MB.` |
| A multipart request without the `file` part (key named `image`) | **400** `The part 'file' is missing...` |
| Upload as a **customer** | **403** |
| Upload with **no token** | **401** |
| `GET /api/buses/2/photo` for a bus without photo | **404** `This bus has no photo` |
| Delete a bus that has a photo (and no trips) | **204**, and its file leaves the `uploads` folder |

### 6.4 The tests

1. Run all tests **before** fixing them: you get compile errors in `BookingServiceTest` and `BusControllerWebMvcTest`. After the fixes, `BookingFlowIntegrationTest` may still be red until the `PENDING` change is made (5.11).
2. After all the changes in 5.11: **Run As → JUnit Test**. The bar is **green** again, with about 17 more tests than on Day 15. MySQL can stay switched off.

---

## 7. Live Demos for the Class

### Demo 1: Release the seats (the main output)

Follow 6.1 Part B in front of the class, with the console visible. Use the two-browser setup: **Browser A** books and does not confirm. **Browser B** looks at the seat map: the seats are grey. After the job runs, B reloads and they are **green**. Ask: *"Who clicked something to free them?"* (Nobody. A scheduled task did.)

### Demo 2: `fixedDelay` versus `cron`

1. In `application.properties` set `busgo.booking.purge-cron=0 * * * * *` (every minute) and `logging.level.com.busgo=DEBUG` is on in dev. Restart.
2. Within a minute the console shows `Purge finished: 0 booking(s) deleted`, then again a minute later. Open `/actuator/scheduledtasks` and find the cron expression.
3. Ask the class to write cron expressions for: *"every 15 minutes"*, *"08:30 on weekdays"*, *"1st of every month at midnight"*. Restore the property.

### Demo 3: Do not depend on the job

1. Set `busgo.booking.hold-cleanup-seconds=300` (a very slow job) and restart.
2. Book seats, wait until the countdown is over (2 minutes), but **before** the job runs, click **Confirm** (or call the confirm endpoint). Answer: **409** `The seat hold has expired. Please book again.`
3. Explain: the job had not run yet, but `confirmBooking` checks `holdExpiresAt` itself. **A scheduled job is a cleanup, not the only guard.** Restore the value.

### Demo 4: One thread is not enough (talk, then try)

1. Add `Thread.sleep(60000);` at the start of `purgeOldExpiredBookings` in the scheduler and set the cron to every 30 seconds. Set `spring.task.scheduling.pool.size=1` and restart.
2. The hold cleanup (the fixedDelay job) is **delayed** while the purge sleeps: seats are released late. Set the pool size back to 2: both run independently. **Remove the sleep.**

### Demo 5: The cache in numbers

Call `/api/cities` 10 times. Show `cache.gets` with `result:hit` (9) and `result:miss` (1). Compare the times in the console (18 ms vs 2 ms). Then do the **stale data** demo (6.2). Ask: *"For which data would you never accept stale answers?"* (Seat availability, prices at the moment of paying, account balances.)

### Demo 6: Forgetting to evict

1. Remove `@CacheEvict` from `createRoute`. Restart.
2. `GET /api/routes`, then create a route, then `GET /api/routes`: the new route is **missing** for 10 minutes. Put the annotation back.

### Demo 7: The self-invocation trap again

Add a new method `getCityNames()` in `CityService` that calls `getAllCities()` (which has `@Cacheable`) through `this`, and call it from an endpoint. The SQL runs **every time**, because the call does not pass through the proxy. Same rule as `@Transactional` on Day 10. Remove the experiment.

### Demo 8: Attack your own upload

1. Rename `notes.txt` to `photo.jpg` and upload it: **400**.
2. Open the PNG in Notepad, change the first byte, save it as `photo.png`, and upload it: **400** (the magic bytes are broken).
3. Try an `.svg` file: **400**.
4. In Postman send `filename="../../application.properties"` (edit the part name in the raw request, or use a real JPEG with that file name): the stored name is still a UUID. Look at the `uploads` folder: nothing outside it was created.
5. Ask: *"Which of these would a check of the file **name** only have missed?"*

### Demo 9: The enum column (a real-life problem)

On a copy of the database (or before you run the `ALTER TABLE`), start the application and create a booking: `Data truncated for column 'status'` (HTTP 409 from our safety net, and the real reason in the log). Run `SHOW CREATE TABLE bookings;` and look at the `status` column: it is `enum('CANCELLED','CONFIRMED')`. Then run the `ALTER TABLE` and try again. Explain why companies use **Flyway or Liquibase**.

### Demo 10: Red tests are a gift

Run the Day 15 tests right after the code change (before touching the tests). Read the first failures: *"expected CONFIRMED but was PENDING"*. Ask: *"Without these tests, who would have told us that every other place relying on 'a new booking is CONFIRMED' needs a change?"*

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `Data truncated for column 'status'` | The old `enum('CANCELLED','CONFIRMED')` column does not accept `PENDING` or `EXPIRED` (`ddl-auto=update` cannot change columns) | `ALTER TABLE bookings MODIFY COLUMN status VARCHAR(20) NOT NULL;` |
| The job never runs | `@EnableScheduling` missing, the class is not a bean, or `busgo.scheduling.enabled=false` | Check `SchedulingConfig`, the `@Component`, and the property |
| Seats are never released | The job runs but `holdExpiresAt` is in the future, or the seats rows were not deleted | Check the log, the booking `status`, and that `orphanRemoval = true` is on `Booking.bookedSeats` |
| `Could not resolve placeholder 'busgo.booking.hold-cleanup-seconds'` | The property is missing | Add it to `application.properties` |
| A slow job delays the others | One scheduler thread | `spring.task.scheduling.pool.size=2` |
| The job runs twice on two servers | Every instance schedules its own jobs | Keep jobs idempotent, or use a lock (ShedLock) |
| `@Cacheable` has no effect | `@EnableCaching` missing, **self-invocation**, a `private` method, or `spring.cache.type=none` | Add `CacheConfig`, call through the bean, use a public method, check the profile |
| Stale data after a change | The write method does not evict the cache | Add `@CacheEvict` to every method that changes the data |
| `No cache with name 'cities' found` | The name is missing from `spring.cache.cache-names` | Add it |
| `LazyInitializationException` on a cached entity | A cached entity with a lazy relation was used outside the session | Cache **DTOs**, not such entities |
| `MaxUploadSizeExceededException` shows as a 500 | No handler | Add the 413 handler (5.10) |
| `MissingServletRequestPartException` gives a 500 | No handler | Add the 400 handler |
| `Required part 'file' is not present` (400) | The form key has another name | The key must be exactly `file` |
| `Content-Type 'application/json' is not supported` / `'multipart/form-data;boundary=...' missing` | The client sent JSON, or set the `Content-Type` by hand | Use `form-data` and **do not** set `Content-Type` yourself |
| Upload works in Postman but gives 403 from the browser page | Not logged in as admin, or the token expired | Log in as admin |
| The photo does not show in an `<img>` (401) | The `GET /api/buses/*/photo` rule is missing or comes **after** `/api/buses/**` | Put the public rule before the admin rule |
| The old photo still shows after an upload | The browser cached it, and the URL did not change | Use the `?v=<file name>` URL from `photoUrl` |
| The photo is gone after a restart or deploy | The upload folder is inside a folder that is replaced | Use a folder outside the application (`UPLOAD_DIR`) and back it up |
| `FileNotFoundException` / `AccessDenied` for the folder | The path is wrong or not writable | Check `busgo.upload.dir` and the permissions |
| `FileStorageService` bean fails at startup | The folder cannot be created | Fix the path or the permissions |
| `BookingService` does not compile in the tests | The constructor has a new parameter | Add `5` as the last argument (5.11) |
| Integration tests now fail on `CONFIRMED` | A new booking is `PENDING` | Update the expected status (5.11) |
| Tests change data "by themselves" | The scheduler runs during the tests | `busgo.scheduling.enabled=false` in `application-test.properties` |
| Cache shows old data in tests | The cache is active in tests | `spring.cache.type=none` in the test profile |

---

## 9. Recap

- A **hold** is a booking that is `PENDING` until `holdExpiresAt`. The held seats block others **through the same unique key** as always. To release a seat, **delete its row** (`orphanRemoval`).
- **States:** PENDING → CONFIRMED, or PENDING → EXPIRED. **Confirm** must check the clock itself: a job is a cleanup, not the only guard.
- **`@Scheduled`** with `@EnableScheduling`: `fixedDelay` (cleanup jobs), `fixedRate`, and `cron` (6 fields, with a time zone). Take the timing from configuration.
- **Job rules:** short, idempotent, call a **service** (so `@Transactional` works), one thread by default (set the pool size), no request and no user, runs on **every** server, switched **off in tests**.
- **Caching:** keep answers of cheap-to-store, rarely changing, shared data in memory: `@Cacheable`, `@CacheEvict(allEntries = true)` on every write, **TTL** with Caffeine, and check hits and misses with metrics. **Cache DTOs**, never availability or per-user data. The proxy rule (self-invocation) applies again.
- **Two caches:** the server cache (Spring) and the browser cache (`Cache-Control`). A versioned URL (`?v=`) beats a stale browser cache.
- **File upload:** `multipart/form-data` and `MultipartFile`. Limit the **size**, check the **content (magic bytes)**, allow **only** safe image types (never SVG/HTML), use a **generated file name**, protect against **path traversal**, store files **outside** the application, and keep only the **name** in the database.
- A file and a database row have **no common transaction**: order the steps so that a failure leaves nothing useless behind.
- `<img>` cannot send a token, so a photo URL is **public**.
- With `FormData`, **never set `Content-Type` by hand**.
- **`ddl-auto=update` cannot change a column** (for example an enum). Real projects use migration scripts (**Flyway** or **Liquibase**).
- **Good tests turn red when behaviour changes**, and then guide the update.

---

## 10. Interview Questions

1. What is the difference between `fixedRate`, `fixedDelay` and `cron` in `@Scheduled`? When do you use each?
2. How many threads run scheduled tasks by default? Why can that be a problem?
3. What happens if a scheduled method throws an exception?
4. Why should a scheduled job call a service instead of doing the work itself?
5. What problem appears when the same application runs on two servers and both run the job? How do you solve it?
6. Why does `confirmBooking` check `holdExpiresAt` even though a scheduled job releases the holds?
7. Why do we disable scheduling in tests?
8. What does `@Cacheable` do? What does `@CacheEvict` do? When must you evict?
9. Why does `@Cacheable` not work for a call from another method of the same class?
10. What should be cached, and what should not? Give examples from BusGo.
11. What is a TTL? What is stale data?
12. Why do we cache DTOs and not entities?
13. What is `multipart/form-data`? How does Spring receive a file?
14. Why must you not trust the file name or the `Content-Type` of an uploaded file? What do we check instead?
15. What is path traversal? How did we prevent it?
16. Why is the photo GET public? Why is there a `?v=` in the URL?
17. Why should a front-end developer not set the `Content-Type` header when sending `FormData`?
18. Why did `ddl-auto=update` not work for the new enum values? What do companies use instead?

---

## 11. Homework

1. **Confirm from the list.** In `my-bookings.html` show the hold countdown and a **Confirm** button for PENDING bookings.
2. **Bulk release with one query.** Replace the loop in `releaseExpiredHolds` by two JPQL queries marked `@Modifying`: one `delete from BookedSeat ...` and one `update Booking set status = ...` for the bookings that are `PENDING` with an overdue hold. Compare the SQL in the console with the loop version. (Think about the order of the two statements and the `clearAutomatically` option.)
3. **A cached bus.** Cache `BusService.getBusById` with `@Cacheable(cacheNames = "buses", key = "#id")` and evict it with `@CacheEvict(cacheNames = "buses", key = "#id")` in `updateBus`, `uploadPhoto` and `deleteBus`. Test that an update is visible at once.
4. **Cache metrics in the health check.** Add the hit ratio of the `cities` cache to `BusgoHealthIndicator` (hint: `CacheManager`, or the `MeterRegistry`).
5. **Several photos.** Create an entity `BusPhoto` (`id`, `fileName`, `@ManyToOne Bus`) so that a bus can have a **gallery**. Add `POST /api/buses/{id}/photos` and `DELETE /api/buses/{id}/photos/{photoId}` and show the first photo as the thumbnail.
6. **A thumbnail.** Use `javax.imageio.ImageIO` to also create a small 200 px wide copy when a photo is uploaded, and use it in the search results.
7. **Test the purge.** Write a `@DataJpaTest` that saves one EXPIRED booking from 40 days ago and one from yesterday, runs `deleteByStatusAndHoldExpiresAtBefore`, and checks that only the old one is deleted.
8. **Cron quiz.** Write the cron for: every weekday at 08:30; every 15 minutes; the first day of the month at midnight; every Sunday at 23:00.
9. **Time zones.** Change `holdExpiresAt` (and `createdAt`) to `Instant`, so the countdown works for a browser in another time zone. What has to change in the entity, the DTO and the JavaScript?
10. **Challenge (ShedLock).** Read about **ShedLock**. Write 5 lines: how does it make sure that the nightly purge job runs on only one of three servers? What does it need (a lock table in the database)?
11. **Challenge (object storage).** Read about **Amazon S3** (or MinIO). Which methods of `FileStorageService` would you change to store photos there, and what would `photoUrl` become?
