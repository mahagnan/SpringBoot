# Day 10: `@Transactional`, Business Logic and Seat Booking

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, MySQL Workbench, browser DevTools | **Builds on:** Day 9 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand what a **transaction** is (ACID) and how Spring manages it with **`@Transactional`**
- Know **when a transaction rolls back** and the common mistakes (self-invocation, swallowed exceptions, checked exceptions)
- Build the core of BusGo: **seat selection and booking** (`POST /api/bookings`) that is **all-or-nothing**
- Understand the **double booking problem** and a **race condition**, and stop it with a **database unique constraint** plus a service check
- Show **available and booked seats** on every trip

### Output students will see

| What | Output |
|---|---|
| `POST /api/bookings` (2 passengers, seats L1 and L2) | **201 Created** with a ticket: a **PNR** like `BGK7M2QX9P`, passengers, seats, total amount |
| `GET /api/bookings/{pnr}` | The same ticket |
| `GET /api/trips/1/seats` | `L1` and `L2` now show `"available": false` |
| `GET /api/trips/1` | `availableSeats` went from 36 to 34 |
| Booking seat `L2` again | **409** `Seat(s) [L2] already booked. Please choose other seats.` |
| Booking `L3` (free) + `L2` (taken) in one request | **409**, and **L3 is not booked either** (all-or-nothing) |
| Two requests for the same seat at the same moment (browser console demo) | One **201**, the other **409** |
| Bad passenger data | **400** with field errors such as `passengers[0].age` |
| MySQL Workbench | New tables `bookings` and `booked_seats` with a **unique key** on (trip, seat) |
| `trips.html` and `search.html` | Booked seats shown greyed out, and "34 of 36 seats left" |

---

## 2. Concept Explanation

### 2.1 Why transactions? A story from BusGo

A customer books **3 seats**. Our code does several database operations:

1. Create the booking
2. Reserve seat 1
3. Reserve seat 2
4. Reserve seat 3

What if the app crashes (or a rule fails) after step 3? Without protection, the customer has **2 seats reserved and no ticket**, and 2 seats are blocked for everyone else. We need: **either all steps happen, or none of them.** That is a **transaction**.

### 2.2 ACID

| Letter | Property | Meaning in BusGo |
|---|---|---|
| **A** | Atomicity | All steps of a booking succeed, or all are undone |
| **C** | Consistency | Rules always hold (no seat booked twice, no booking without passengers) |
| **I** | Isolation | Two customers booking at the same time do not corrupt each other's work |
| **D** | Durability | After "booking confirmed", the data survives a crash |

### 2.3 You already know this from JDBC

```java
Connection con = DriverManager.getConnection(...);
try {
    con.setAutoCommit(false);          // begin transaction
    // ... insert booking, insert seats ...
    con.commit();                      // all good: save permanently
} catch (Exception e) {
    con.rollback();                    // something failed: undo everything
} finally {
    con.close();
}
```

Spring does exactly this for us. We only write:

```java
@Transactional
public BookingResponse createBooking(BookingRequest request) { ... }
```

### 2.4 How `@Transactional` works (the proxy)

```
Controller  --->  [ Spring PROXY of BookingService ]  --->  real BookingService.createBooking()
                        |                                          |
                  1. begin transaction                       does the work
                        |                                          |
                  2. call the method  <----------------------------+
                        |
            no exception?  ---> 3a. COMMIT
            RuntimeException? -> 3b. ROLLBACK
```

Spring wraps our service bean in a **proxy**. The proxy starts the transaction before the method and commits or rolls back after it. We never write `begin` / `commit` / `rollback`.

### 2.5 Rollback rules

| What happens in the method | Result |
|---|---|
| Method ends normally | **Commit** |
| `RuntimeException` (unchecked) is thrown, such as our `ConflictException` | **Rollback** |
| `Error` is thrown | **Rollback** |
| A **checked** exception (`IOException`, `Exception`) is thrown | **Commit** (!) unless `@Transactional(rollbackFor = Exception.class)` |

> This is why all our custom exceptions (Day 9) extend `RuntimeException`: a failed business rule automatically rolls back the work done so far.

### 2.6 Useful attributes

| Attribute | Meaning | Example |
|---|---|---|
| `readOnly = true` | Only reads. Faster, and writes are refused | all our "get" methods |
| `rollbackFor` | Also roll back for these exceptions | `rollbackFor = Exception.class` |
| `propagation` | What if a transaction already exists? Default `REQUIRED` = join it, or start one | `REQUIRES_NEW` = always start a separate one |
| `isolation` | How much other transactions can see (MySQL default: `REPEATABLE_READ`) | rarely changed |
| `timeout` | Roll back if it takes too long | `timeout = 10` |

**Where do we put it?** On **service** methods (our business operations). Not on controllers and not on repositories (Spring Data's own methods already are transactional).

We use the pattern from Day 7: `@Transactional(readOnly = true)` on the **class**, and a plain `@Transactional` on the **methods that write**.

### 2.7 Classic mistakes (read these aloud)

1. **Self-invocation.** Calling a `@Transactional` method from another method **of the same class** skips the proxy, so there is no transaction:

```java
public void bookAll() {
    createBooking(...);        // called on "this", NOT through the proxy -> no transaction
}
```

2. **Swallowing the exception.** If you `catch` the exception inside the method and do not throw it again, Spring thinks everything is fine and **commits**.
3. **Checked exceptions do not roll back** by default.
4. **`private` or `final` methods** cannot be proxied. Use `public` methods in a Spring bean.
5. **Writing in a `readOnly = true` transaction** fails with `Connection is read-only`.
6. **A class that is not a Spring bean** (created with `new`) gets no transaction at all.

### 2.8 Persistence context, dirty checking and flush

Inside a transaction, entities we load are **managed** by Hibernate:

- **Dirty checking:** if you change a managed entity (`bus.setPricePerSeat(...)`), Hibernate **saves the change automatically at commit**, even without calling `save()`.
- **Flush:** Hibernate does not run `insert`/`update` SQL immediately. It collects changes and **flushes** them at commit (or before a query). `saveAndFlush()` / `flush()` forces the SQL to run **now**.

Why does flush matter today? A constraint violation (like a duplicate seat) is only discovered **when the SQL runs**. If we want to catch it inside our `try/catch`, we must flush **inside** the `try`.

### 2.9 The double-booking problem

A check-then-save sequence is **not safe** when two customers act at the same time:

| Time | Customer A | Customer B |
|---|---|---|
| t1 | Checks seat L5: free | |
| t2 | | Checks seat L5: free |
| t3 | Inserts booking for L5 | |
| t4 | | Inserts booking for L5 (**double booking!**) |

This is a **race condition**. Both customers passed the check. Solutions:

| Solution | How | Our choice |
|---|---|---|
| **Unique constraint** | The database refuses the second row for the same (trip, seat) | **Yes** (simple and bulletproof) |
| Pessimistic lock | `select ... for update` on the trip row; the second request waits | Homework challenge |
| Optimistic lock | A `@Version` column; the second update fails | Homework research |

**Our design uses two layers:**

1. **Service check** (friendly): "Seat(s) [L2] already booked." This handles 99.9% of cases with a nice message.
2. **Unique constraint** `(trip_id, seat_id)` (the real guard): if two requests race, the database accepts one and refuses the other. We catch the `DataIntegrityViolationException` and answer **409**.

### 2.10 The booking data model

```
 trips 1 ----< bookings 1 ----< booked_seats >---- 1 seats
   |                                  |
   +----------------------------------+      (booked_seats also keeps trip_id, for the unique key)
```

| Table | Meaning | Important columns |
|---|---|---|
| `bookings` | One ticket (one customer's order) | `pnr` (unique), `trip_id`, contact details, `status`, `total_amount`, `created_at` |
| `booked_seats` | One passenger on one seat | `booking_id`, `trip_id`, `seat_id`, passenger name, age, gender |

- A **PNR** (Passenger Name Record) is the booking code that customers use ("Your PNR is BGK7M2QX9P"). We generate it randomly, and we never use the database id in public.
- `booked_seats` repeats `trip_id` on purpose: a unique constraint can only combine columns **of the same table**, and **(trip_id, seat_id)** is exactly the rule "a seat can be sold once per trip".
- The same seat on **another trip** (another day) is a different row, so it is free.

### 2.11 The booking algorithm (this is "business logic")

```
createBooking(request):                                     @Transactional
  1. Load the trip                              -> 404 if missing
  2. Trip must not have departed                -> 400
  3. Number of passengers <= max per booking    -> 400   (busgo.booking.max-seats-per-booking = 6, from Day 2!)
  4. Same seat twice in the request?            -> 400
  5. Every seat must exist on this bus          -> 400
  6. None of the seats may be booked already    -> 409
  7. Build the booking: PNR, status CONFIRMED, total = fare x passengers
  8. Save and flush. If the database says "duplicate" -> 409 (we lost a race)
  9. Return the ticket
```

If **any** step throws, the transaction **rolls back** and nothing is saved.

### 2.12 Seat availability on trips

- `GET /api/trips/{id}/seats` adds `"available": true/false` to each seat (one query for the seats, one for the booked seat ids).
- Trip responses get `availableSeats`. For **lists** (all trips, search) we do **not** count per trip (that would be the N+1 problem again). We run **one grouped query** for all trips on the page: `select trip_id, count(*) ... group by trip_id`.

---

## 3. Step-by-Step

1. Add the enums `Gender` and `BookingStatus`, and the entities `Booking` and `BookedSeat`.
2. Add `BookingRepository`, `BookedSeatRepository`; extend `SeatRepository`.
3. Add the DTOs (`BookingRequest`, `PassengerRequest`, `BookingResponse`, `PassengerResponse`, `TripSeatCount`) and update `TripResponse` and `SeatResponse`.
4. Add `PnrGenerator` and `BookingMapper`; update `TripMapper` and `ResourceNotFoundException`.
5. Create `BookingService` and `BookingController`.
6. Replace `TripService` (availability and counts).
7. Update `application.properties` (version) and the two HTML pages.
8. Run, test the booking flow in Postman, check Workbench, then do the demos.

---

## 4. Project Structure (after Day 10)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 9.

```
busgo
├── pom.xml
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
    │   │           │   ├── BusController.java
    │   │           │   ├── RouteController.java
    │   │           │   ├── TripController.java
    │   │           │   └── BookingController.java          [NEW]
    │   │           ├── dto
    │   │           │   ├── BusRequest.java
    │   │           │   ├── BusResponse.java
    │   │           │   ├── RouteRequest.java
    │   │           │   ├── RouteResponse.java
    │   │           │   ├── TripRequest.java
    │   │           │   ├── TripResponse.java               [CHANGED]  + availableSeats
    │   │           │   ├── SeatResponse.java               [CHANGED]  + available
    │   │           │   ├── PageResponse.java
    │   │           │   ├── ApiError.java
    │   │           │   ├── TripSeatCount.java              [NEW]
    │   │           │   ├── BookingRequest.java             [NEW]
    │   │           │   ├── PassengerRequest.java           [NEW]
    │   │           │   ├── BookingResponse.java            [NEW]  the ticket
    │   │           │   └── PassengerResponse.java          [NEW]
    │   │           ├── exception
    │   │           │   ├── ResourceNotFoundException.java  [CHANGED]  + message constructor
    │   │           │   ├── InvalidRequestException.java
    │   │           │   ├── ConflictException.java
    │   │           │   └── GlobalExceptionHandler.java
    │   │           ├── mapper
    │   │           │   ├── BusMapper.java
    │   │           │   ├── RouteMapper.java
    │   │           │   ├── TripMapper.java                 [CHANGED]
    │   │           │   └── BookingMapper.java              [NEW]
    │   │           ├── service
    │   │           │   ├── CityService.java
    │   │           │   ├── BusService.java
    │   │           │   ├── SeatLayoutService.java
    │   │           │   ├── RouteService.java
    │   │           │   ├── TripService.java                [CHANGED]  availability
    │   │           │   └── BookingService.java             [NEW]  the booking transaction
    │   │           ├── repository
    │   │           │   ├── CityRepository.java
    │   │           │   ├── BusRepository.java
    │   │           │   ├── SeatRepository.java             [CHANGED]
    │   │           │   ├── RouteRepository.java
    │   │           │   ├── TripRepository.java
    │   │           │   ├── BookingRepository.java          [NEW]
    │   │           │   └── BookedSeatRepository.java       [NEW]
    │   │           ├── model
    │   │           │   ├── City.java
    │   │           │   ├── Bus.java
    │   │           │   ├── BusType.java
    │   │           │   ├── Deck.java
    │   │           │   ├── Seat.java
    │   │           │   ├── Route.java
    │   │           │   ├── Trip.java
    │   │           │   ├── Gender.java                     [NEW]
    │   │           │   ├── BookingStatus.java              [NEW]
    │   │           │   ├── Booking.java                    [NEW]
    │   │           │   └── BookedSeat.java                 [NEW]
    │   │           └── util
    │   │               ├── TimeUtils.java
    │   │               ├── PagingUtils.java
    │   │               └── PnrGenerator.java               [NEW]
    │   └── resources
    │       ├── application.properties                      [CHANGED]  version only
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           ├── index.html
    │           ├── buses.html
    │           ├── trips.html                              [CHANGED]  booked seats greyed out
    │           └── search.html                             [CHANGED]  "seats left"
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 Enums (NEW)

**Path:** `src/main/java/com/busgo/model/Gender.java`

```java
package com.busgo.model;

public enum Gender {
    MALE,
    FEMALE,
    OTHER
}
```

**Path:** `src/main/java/com/busgo/model/BookingStatus.java`

```java
package com.busgo.model;

public enum BookingStatus {
    CONFIRMED,
    CANCELLED
}
```

---

### 5.2 `Booking.java` (NEW)

**Path:** `src/main/java/com/busgo/model/Booking.java`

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

@Entity
@Table(name = "bookings")
public class Booking {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // The public booking code, for example BGK7M2QX9P
    @Column(nullable = false, unique = true, length = 12)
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

    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;

    // A booking owns its booked seats: saved and deleted together
    @OneToMany(mappedBy = "booking", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<BookedSeat> bookedSeats = new ArrayList<>();

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }

    public Booking() {
    }

    // Keeps both sides of the relationship in sync
    public void addBookedSeat(BookedSeat bookedSeat) {
        bookedSeats.add(bookedSeat);
        bookedSeat.setBooking(this);
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getPnr() {
        return pnr;
    }

    public void setPnr(String pnr) {
        this.pnr = pnr;
    }

    public Trip getTrip() {
        return trip;
    }

    public void setTrip(Trip trip) {
        this.trip = trip;
    }

    public String getContactName() {
        return contactName;
    }

    public void setContactName(String contactName) {
        this.contactName = contactName;
    }

    public String getContactPhone() {
        return contactPhone;
    }

    public void setContactPhone(String contactPhone) {
        this.contactPhone = contactPhone;
    }

    public String getContactEmail() {
        return contactEmail;
    }

    public void setContactEmail(String contactEmail) {
        this.contactEmail = contactEmail;
    }

    public BookingStatus getStatus() {
        return status;
    }

    public void setStatus(BookingStatus status) {
        this.status = status;
    }

    public double getTotalAmount() {
        return totalAmount;
    }

    public void setTotalAmount(double totalAmount) {
        this.totalAmount = totalAmount;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public List<BookedSeat> getBookedSeats() {
        return bookedSeats;
    }
}
```

**Explanation:**

- `pnr` is `unique`: no two bookings can share a code.
- `@ManyToOne Trip`: many bookings belong to one trip (LAZY, as always).
- `@OneToMany(mappedBy = "booking", cascade = ALL, orphanRemoval = true)`: the same ownership pattern as `Bus` and `Seat` on Day 7. **Saving a booking saves all its booked seats.**
- `@PrePersist` fills `createdAt` (Day 6 idea).
- `addBookedSeat` keeps both sides in sync (Day 7 idea).

---

### 5.3 `BookedSeat.java` (NEW)

**Path:** `src/main/java/com/busgo/model/BookedSeat.java`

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

// One passenger on one seat of one trip.
// The UNIQUE constraint (trip_id, seat_id) is what makes double booking IMPOSSIBLE.
@Entity
@Table(name = "booked_seats",
       uniqueConstraints = @UniqueConstraint(name = "uk_trip_seat", columnNames = {"trip_id", "seat_id"}))
public class BookedSeat {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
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

    public BookedSeat() {
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public Booking getBooking() {
        return booking;
    }

    public void setBooking(Booking booking) {
        this.booking = booking;
    }

    public Trip getTrip() {
        return trip;
    }

    public void setTrip(Trip trip) {
        this.trip = trip;
    }

    public Seat getSeat() {
        return seat;
    }

    public void setSeat(Seat seat) {
        this.seat = seat;
    }

    public String getPassengerName() {
        return passengerName;
    }

    public void setPassengerName(String passengerName) {
        this.passengerName = passengerName;
    }

    public int getPassengerAge() {
        return passengerAge;
    }

    public void setPassengerAge(int passengerAge) {
        this.passengerAge = passengerAge;
    }

    public Gender getGender() {
        return gender;
    }

    public void setGender(Gender gender) {
        this.gender = gender;
    }
}
```

**Explanation:**

- Three `@ManyToOne` fields: the booking it belongs to, the trip, and the seat.
- `@UniqueConstraint(name = "uk_trip_seat", columnNames = {"trip_id", "seat_id"})`: **the same seat cannot be inserted twice for the same trip.** MySQL enforces this even if two requests arrive at the same millisecond.
- The constraint gets a **name** (`uk_trip_seat`) so it is easy to find in error messages and in Workbench.

---

### 5.4 Repositories (NEW and CHANGED)

**Path:** `src/main/java/com/busgo/repository/BookingRepository.java` (NEW)

```java
package com.busgo.repository;

import java.util.Optional;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;

import com.busgo.model.Booking;

public interface BookingRepository extends JpaRepository<Booking, Long> {

    boolean existsByPnr(String pnr);

    // Loads the whole ticket (trip, bus, route, cities, seats) in one query
    @EntityGraph(attributePaths = {
            "trip", "trip.bus", "trip.route", "trip.route.source", "trip.route.destination",
            "bookedSeats", "bookedSeats.seat"})
    Optional<Booking> findByPnr(String pnr);
}
```

**Path:** `src/main/java/com/busgo/repository/BookedSeatRepository.java` (NEW)

```java
package com.busgo.repository;

import java.util.Collection;
import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.busgo.dto.TripSeatCount;
import com.busgo.model.BookedSeat;

public interface BookedSeatRepository extends JpaRepository<BookedSeat, Long> {

    // The ids of all seats already booked on this trip
    @Query("select bs.seat.id from BookedSeat bs where bs.trip.id = :tripId")
    List<Long> findBookedSeatIdsByTripId(@Param("tripId") Long tripId);

    // Which of these seats are already booked on this trip?
    @Query("select bs.seat.id from BookedSeat bs where bs.trip.id = :tripId and bs.seat.id in :seatIds")
    List<Long> findBookedSeatIds(@Param("tripId") Long tripId, @Param("seatIds") Collection<Long> seatIds);

    // ONE grouped query for many trips: (tripId, number of booked seats)
    @Query("""
            select new com.busgo.dto.TripSeatCount(bs.trip.id, count(bs))
            from BookedSeat bs
            where bs.trip.id in :tripIds
            group by bs.trip.id
            """)
    List<TripSeatCount> countBookedSeatsByTripIds(@Param("tripIds") Collection<Long> tripIds);
}
```

**Path:** `src/main/java/com/busgo/repository/SeatRepository.java` (CHANGED): add this method and the import `java.util.Collection`:

```java
    // All seats of a bus whose numbers are in the list, for example ("L1", "L2")
    List<Seat> findByBusIdAndSeatNumberIn(Long busId, Collection<String> seatNumbers);
```

**Explanation:**

- `select bs.seat.id ...` returns only ids (a `List<Long>`), not whole entities. It is light and fast.
- `select new com.busgo.dto.TripSeatCount(...)` is a **constructor expression**: JPQL creates our record directly from the query result. The class name must be **fully qualified**.
- `group by bs.trip.id` with `count(bs)` gives the number of booked seats per trip, **for many trips in one query** (this avoids the N+1 problem).
- The `@EntityGraph` on `findByPnr` loads the whole ticket (trip, bus, route, cities, seats) in one query (Day 8 idea).
- `findByBusIdAndSeatNumberIn`: a derived query with `In`.

---

### 5.5 DTOs (NEW and CHANGED)

All in `src/main/java/com/busgo/dto/`.

**`PassengerRequest.java` (NEW)**

```java
package com.busgo.dto;

import com.busgo.model.Gender;

import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

public record PassengerRequest(

        @NotBlank(message = "Seat number is required")
        @Size(max = 10, message = "Seat number can have at most 10 characters")
        String seatNumber,

        @NotBlank(message = "Passenger name is required")
        @Size(max = 100, message = "Passenger name can have at most 100 characters")
        String name,

        @NotNull(message = "Age is required")
        @Min(value = 1, message = "Age must be between 1 and 120")
        @Max(value = 120, message = "Age must be between 1 and 120")
        Integer age,

        @NotNull(message = "Gender is required (MALE, FEMALE or OTHER)")
        Gender gender) {
}
```

**`BookingRequest.java` (NEW)**

```java
package com.busgo.dto;

import java.util.List;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

public record BookingRequest(

        @NotNull(message = "tripId is required")
        Long tripId,

        @NotBlank(message = "Contact name is required")
        @Size(max = 100, message = "Contact name can have at most 100 characters")
        String contactName,

        @NotBlank(message = "Contact phone is required")
        @Pattern(regexp = "^[6-9]\\d{9}$", message = "Phone must be a 10-digit Indian mobile number")
        String contactPhone,

        @NotBlank(message = "Contact email is required")
        @Email(message = "Contact email is not valid")
        @Size(max = 150, message = "Contact email can have at most 150 characters")
        String contactEmail,

        // @Valid makes every passenger in the list be validated too
        @NotEmpty(message = "At least one passenger is required")
        @Valid
        List<PassengerRequest> passengers) {
}
```

**`PassengerResponse.java` (NEW)**

```java
package com.busgo.dto;

import com.busgo.model.Gender;

public record PassengerResponse(
        String seatNumber,
        String name,
        int age,
        Gender gender) {
}
```

**`BookingResponse.java` (NEW): the ticket**

```java
package com.busgo.dto;

import java.time.LocalDateTime;
import java.util.List;

import com.busgo.model.BookingStatus;

public record BookingResponse(
        String pnr,
        BookingStatus status,
        LocalDateTime bookedAt,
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

**`TripSeatCount.java` (NEW)**

```java
package com.busgo.dto;

// Result of the grouped query: how many seats are booked on one trip
public record TripSeatCount(Long tripId, Long bookedSeats) {
}
```

**`SeatResponse.java` (CHANGED)**

```java
package com.busgo.dto;

import com.busgo.model.Deck;

public record SeatResponse(
        Long id,
        String seatNumber,
        Deck deck,
        boolean available) {
}
```

**`TripResponse.java` (CHANGED)**: add `availableSeats` after `totalSeats`:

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
        int availableSeats) {
}
```

**Explanation:**

- On the `BookingRequest` record, the **`@Valid` on the passengers list** is what makes each passenger's annotations run. Error paths look like `passengers[0].age`.
- The phone pattern `^[6-9]\d{9}$`: 10 digits starting with 6, 7, 8 or 9 (Indian mobile numbers).
- `BookingResponse` is the **ticket**: everything a customer needs, flat and friendly. It has **no entity ids** except the trip id.
- The customer chooses seats by **seat number** (`L1`), not by a database id.

---

### 5.6 `ResourceNotFoundException.java` (CHANGED)

**Path:** `src/main/java/com/busgo/exception/ResourceNotFoundException.java`

```java
package com.busgo.exception;

// Thrown when a bus, trip, route, city or booking does not exist  ->  HTTP 404
public class ResourceNotFoundException extends RuntimeException {

    public ResourceNotFoundException(String resource, Long id) {
        super(resource + " not found with id " + id);
    }

    // For things found by a code instead of an id, for example a PNR
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

---

### 5.7 `PnrGenerator.java` (NEW)

**Path:** `src/main/java/com/busgo/util/PnrGenerator.java`

```java
package com.busgo.util;

import java.security.SecureRandom;

public final class PnrGenerator {

    // No 0, O, 1, I (they look alike when read over the phone)
    private static final String CHARACTERS = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
    private static final SecureRandom RANDOM = new SecureRandom();

    private PnrGenerator() {
    }

    // Example: BGK7M2QX9P  ("BG" + 8 random characters)
    public static String generate() {
        StringBuilder pnr = new StringBuilder("BG");
        for (int i = 0; i < 8; i++) {
            pnr.append(CHARACTERS.charAt(RANDOM.nextInt(CHARACTERS.length())));
        }
        return pnr.toString();
    }
}
```

**Explanation:** `SecureRandom` gives codes that cannot be guessed easily. We leave out confusing characters. There are 32 characters in 8 positions, over a trillion combinations. The service still checks for a clash, and the database `unique` constraint is the final guard.

---

### 5.8 Mappers (NEW and CHANGED)

**Path:** `src/main/java/com/busgo/mapper/BookingMapper.java` (NEW)

```java
package com.busgo.mapper;

import java.util.Comparator;
import java.util.List;

import org.springframework.stereotype.Component;

import com.busgo.dto.BookingResponse;
import com.busgo.dto.PassengerResponse;
import com.busgo.model.Booking;
import com.busgo.model.Bus;
import com.busgo.model.Route;
import com.busgo.model.Trip;

@Component
public class BookingMapper {

    private final BusMapper busMapper;

    public BookingMapper(BusMapper busMapper) {
        this.busMapper = busMapper;
    }

    // Touches lazy relationships: call it inside a transaction
    public BookingResponse toResponse(Booking booking) {
        Trip trip = booking.getTrip();
        Bus bus = trip.getBus();
        Route route = trip.getRoute();

        List<PassengerResponse> passengers = booking.getBookedSeats()
                .stream()
                .map(bs -> new PassengerResponse(
                        bs.getSeat().getSeatNumber(),
                        bs.getPassengerName(),
                        bs.getPassengerAge(),
                        bs.getGender()))
                .sorted(Comparator.comparing(PassengerResponse::seatNumber))
                .toList();

        return new BookingResponse(
                booking.getPnr(),
                booking.getStatus(),
                booking.getCreatedAt(),
                booking.getContactName(),
                booking.getContactPhone(),
                booking.getContactEmail(),
                trip.getId(),
                bus.getOperatorName(),
                bus.getBusNumber(),
                busMapper.buildDisplayType(bus),
                route.getSource().getName(),
                route.getDestination().getName(),
                trip.getDepartureTime(),
                trip.getArrivalTime(),
                trip.getFare(),
                passengers,
                booking.getTotalAmount());
    }
}
```

**Path:** `src/main/java/com/busgo/mapper/TripMapper.java` (CHANGED): replace the whole file:

```java
package com.busgo.mapper;

import java.time.Duration;

import org.springframework.stereotype.Component;

import com.busgo.dto.SeatResponse;
import com.busgo.dto.TripResponse;
import com.busgo.model.Bus;
import com.busgo.model.Route;
import com.busgo.model.Seat;
import com.busgo.model.Trip;
import com.busgo.util.TimeUtils;

@Component
public class TripMapper {

    private final BusMapper busMapper;

    public TripMapper(BusMapper busMapper) {
        this.busMapper = busMapper;
    }

    // NOTE: touches LAZY relationships, so call it inside a transaction.
    // bookedSeats = how many seats of this trip are already booked (calculated by the service)
    public TripResponse toResponse(Trip trip, int bookedSeats) {
        Bus bus = trip.getBus();
        Route route = trip.getRoute();

        long minutes = Duration.between(trip.getDepartureTime(), trip.getArrivalTime()).toMinutes();
        int availableSeats = Math.max(0, bus.getTotalSeats() - bookedSeats);

        return new TripResponse(
                trip.getId(),
                bus.getId(),
                bus.getBusNumber(),
                bus.getOperatorName(),
                busMapper.buildDisplayType(bus),
                route.getId(),
                route.getSource().getName(),
                route.getDestination().getName(),
                trip.getDepartureTime(),
                trip.getArrivalTime(),
                TimeUtils.formatDuration(minutes),
                trip.getFare(),
                bus.getTotalSeats(),
                availableSeats);
    }

    public SeatResponse toSeatResponse(Seat seat, boolean available) {
        return new SeatResponse(seat.getId(), seat.getSeatNumber(), seat.getDeck(), available);
    }
}
```

**Explanation:** the mapper cannot know how many seats are booked (it does not talk to the database), so the **service passes the number in**. This keeps the mapper a pure converter.

---

### 5.9 `BookingService.java` (NEW): the heart of today

**Path:** `src/main/java/com/busgo/service/BookingService.java`

```java
package com.busgo.service;

import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.function.Function;
import java.util.stream.Collectors;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.BookingRequest;
import com.busgo.dto.BookingResponse;
import com.busgo.dto.PassengerRequest;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.BookingMapper;
import com.busgo.model.BookedSeat;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Seat;
import com.busgo.model.Trip;
import com.busgo.repository.BookedSeatRepository;
import com.busgo.repository.BookingRepository;
import com.busgo.repository.SeatRepository;
import com.busgo.repository.TripRepository;
import com.busgo.util.PnrGenerator;

@Service
@Transactional(readOnly = true)
public class BookingService {

    private static final Logger log = LoggerFactory.getLogger(BookingService.class);

    private final BookingRepository bookingRepository;
    private final TripRepository tripRepository;
    private final SeatRepository seatRepository;
    private final BookedSeatRepository bookedSeatRepository;
    private final BookingMapper bookingMapper;
    private final int maxSeatsPerBooking;

    public BookingService(BookingRepository bookingRepository, TripRepository tripRepository,
                          SeatRepository seatRepository, BookedSeatRepository bookedSeatRepository,
                          BookingMapper bookingMapper,
                          // From application.properties (Day 2): busgo.booking.max-seats-per-booking=6
                          @Value("${busgo.booking.max-seats-per-booking}") int maxSeatsPerBooking) {
        this.bookingRepository = bookingRepository;
        this.tripRepository = tripRepository;
        this.seatRepository = seatRepository;
        this.bookedSeatRepository = bookedSeatRepository;
        this.bookingMapper = bookingMapper;
        this.maxSeatsPerBooking = maxSeatsPerBooking;
    }

    // ------------------------------------------------------------------
    // CREATE A BOOKING: all-or-nothing
    // ------------------------------------------------------------------
    @Transactional   // read-write transaction: commit on success, rollback on any RuntimeException
    public BookingResponse createBooking(BookingRequest request) {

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

        // 6. None of the seats may be booked already (friendly check)
        List<Long> seatIds = seats.stream().map(Seat::getId).toList();
        List<Long> alreadyBookedIds = bookedSeatRepository.findBookedSeatIds(trip.getId(), seatIds);
        if (!alreadyBookedIds.isEmpty()) {
            List<String> taken = seats.stream()
                    .filter(seat -> alreadyBookedIds.contains(seat.getId()))
                    .map(Seat::getSeatNumber)
                    .sorted()
                    .toList();
            throw new ConflictException("Seat(s) " + taken + " already booked. Please choose other seats.");
        }

        // 7. Build the booking and its passengers
        Booking booking = new Booking();
        booking.setPnr(generateUniquePnr());
        booking.setTrip(trip);
        booking.setContactName(request.contactName().trim());
        booking.setContactPhone(request.contactPhone().trim());
        booking.setContactEmail(request.contactEmail().trim());
        booking.setStatus(BookingStatus.CONFIRMED);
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

        // 8. Save. saveAndFlush runs the SQL NOW, so if another customer took one of
        //    these seats a moment ago, the unique key (trip_id, seat_id) fails HERE,
        //    inside our try/catch, and not later at commit time.
        try {
            Booking saved = bookingRepository.saveAndFlush(booking);
            log.info("Booking {} created for trip {} with seats {}", saved.getPnr(), trip.getId(), requestedNumbers);
            return bookingMapper.toResponse(saved);

        } catch (DataIntegrityViolationException ex) {
            log.warn("Seat race lost on trip {} for seats {}: {}", trip.getId(), requestedNumbers,
                    ex.getMostSpecificCause().getMessage());
            throw new ConflictException(
                    "Some of the selected seats were just booked by someone else. Please choose other seats.");
        }
    }

    // ------------------------------------------------------------------
    // READ A BOOKING BY PNR
    // ------------------------------------------------------------------
    public BookingResponse getBookingByPnr(String pnr) {
        Booking booking = bookingRepository.findByPnr(normalize(pnr))
                .orElseThrow(() -> new ResourceNotFoundException("Booking not found with PNR " + pnr));
        return bookingMapper.toResponse(booking);
    }

    // ------------------------------------------------------------------
    // helpers
    // ------------------------------------------------------------------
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

**Explanation (walk through it in order):**

- `@Transactional(readOnly = true)` on the class and `@Transactional` on `createBooking` (the Day 7 pattern). `createBooking` is **one transaction**: the checks, the inserts and the response building.
- **Constructor with `@Value`:** the limit of 6 seats comes from `application.properties` (**Day 2**). Change the file, not the code.
- **Steps 1 to 6** are validations that throw our Day 9 exceptions. Each `throw` is a `RuntimeException`, so the transaction **rolls back**, but nothing has been written yet anyway.
- **Step 5:** one query loads all requested seats of this bus, and a `Map` gives quick lookup by seat number.
- **Step 6:** one query asks "which of these seat ids are already booked on this trip?"
- **Step 7:** builds the `Booking` and one `BookedSeat` for each passenger. `booking.addBookedSeat(...)` keeps both sides in sync (Day 7). The total is `fare × number of passengers`.
- **Step 8:** `saveAndFlush`. Because of `cascade = ALL`, **one call saves the booking and all its passengers**. If the unique key fails, Hibernate throws `DataIntegrityViolationException`, we catch it right here, and throw a friendly `ConflictException`. The exception leaves the method, so the transaction **rolls back**.
- `getBookingByPnr`: read-only. The `@EntityGraph` on the repository loads everything in one query.
- `normalize` makes `l1`, ` L1 ` and `L1` all mean the same seat.

---

### 5.10 `BookingController.java` (NEW)

**Path:** `src/main/java/com/busgo/controller/BookingController.java`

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

import com.busgo.dto.BookingRequest;
import com.busgo.dto.BookingResponse;
import com.busgo.service.BookingService;

import jakarta.validation.Valid;

@RestController
@RequestMapping("/api/bookings")
public class BookingController {

    private final BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    // POST /api/bookings
    @PostMapping
    public ResponseEntity<BookingResponse> createBooking(@Valid @RequestBody BookingRequest request) {
        BookingResponse ticket = bookingService.createBooking(request);

        // Location: /api/bookings/BGK7M2QX9P
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{pnr}")
                .buildAndExpand(ticket.pnr())
                .toUri();

        return ResponseEntity.created(location).body(ticket);   // 201 Created
    }

    // GET /api/bookings/BGK7M2QX9P
    @GetMapping("/{pnr}")
    public BookingResponse getBooking(@PathVariable("pnr") String pnr) {
        return bookingService.getBookingByPnr(pnr);
    }
}
```

**Explanation:** a thin controller again. `@Valid` checks the body (including every passenger), the service does the work, and the Day 9 handler turns any exception into JSON.

---

### 5.11 `TripService.java` (CHANGED): seat availability

**Path:** `src/main/java/com/busgo/service/TripService.java`

Replace the whole file:

```java
package com.busgo.service;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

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
import com.busgo.dto.TripSeatCount;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.TripMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.Route;
import com.busgo.model.Trip;
import com.busgo.repository.BookedSeatRepository;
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
    private final BookedSeatRepository bookedSeatRepository;
    private final TripMapper tripMapper;

    public TripService(TripRepository tripRepository, BusRepository busRepository,
                       RouteRepository routeRepository, SeatRepository seatRepository,
                       BookedSeatRepository bookedSeatRepository, TripMapper tripMapper) {
        this.tripRepository = tripRepository;
        this.busRepository = busRepository;
        this.routeRepository = routeRepository;
        this.seatRepository = seatRepository;
        this.bookedSeatRepository = bookedSeatRepository;
        this.tripMapper = tripMapper;
    }

    // ---------- READ ----------

    public List<TripResponse> getAllTrips() {
        return toResponses(tripRepository.findAll());
    }

    public TripResponse getTripById(Long id) {
        return toResponses(List.of(findTrip(id))).get(0);
    }

    // All trips of one bus, earliest first
    public List<TripResponse> getTripsByBus(Long busId) {
        if (!busRepository.existsById(busId)) {
            throw new ResourceNotFoundException("Bus", busId);
        }
        return toResponses(tripRepository.findByBusIdOrderByDepartureTimeAsc(busId));
    }

    // The seats of the bus that runs this trip, each marked available or booked
    public List<SeatResponse> getSeatsOfTrip(Long tripId) {
        Trip trip = findTrip(tripId);
        Set<Long> bookedIds = new HashSet<>(bookedSeatRepository.findBookedSeatIdsByTripId(tripId));

        return seatRepository.findByBusIdOrderByIdAsc(trip.getBus().getId())
                .stream()
                .map(seat -> tripMapper.toSeatResponse(seat, !bookedIds.contains(seat.getId())))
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

        // One grouped query for all the trips on this page
        Map<Long, Long> bookedCounts = countBookedSeats(result.getContent());
        return PageResponse.from(result.map(trip -> toResponse(trip, bookedCounts)));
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

        return tripMapper.toResponse(tripRepository.save(trip), 0);   // a new trip has no bookings
    }

    // ---------- helpers ----------

    private Trip findTrip(Long id) {
        return tripRepository.findById(id).orElseThrow(() -> new ResourceNotFoundException("Trip", id));
    }

    private List<TripResponse> toResponses(List<Trip> trips) {
        Map<Long, Long> bookedCounts = countBookedSeats(trips);
        return trips.stream().map(trip -> toResponse(trip, bookedCounts)).toList();
    }

    private TripResponse toResponse(Trip trip, Map<Long, Long> bookedCounts) {
        int booked = bookedCounts.getOrDefault(trip.getId(), 0L).intValue();
        return tripMapper.toResponse(trip, booked);
    }

    // ONE query for all the trips: tripId -> number of booked seats
    private Map<Long, Long> countBookedSeats(List<Trip> trips) {
        if (trips.isEmpty()) {
            return Map.of();
        }
        List<Long> tripIds = trips.stream().map(Trip::getId).toList();

        Map<Long, Long> counts = new HashMap<>();
        for (TripSeatCount row : bookedSeatRepository.countBookedSeatsByTripIds(tripIds)) {
            counts.put(row.tripId(), row.bookedSeats());
        }
        return counts;
    }
}
```

**Explanation:**

- `getSeatsOfTrip`: loads the seats of the bus and the ids of the booked seats of this trip (two queries). `!bookedIds.contains(...)` gives `available`.
- `countBookedSeats`: asks **one** grouped query for the whole list of trips, and turns the result into a `Map`. A trip with no bookings is simply missing from the map, so `getOrDefault(id, 0L)` gives `0`.
- `searchTrips` uses the **same grouped query for the trips of the current page** only.
- The rest is as on Day 9.

---

### 5.12 `application.properties` (CHANGED, one line)

```properties
busgo.app.version=0.0.10
```

The booking limit is already there from Day 2:

```properties
busgo.booking.max-seats-per-booking=6
```

---

### 5.13 `trips.html` and `search.html` (CHANGED)

**`trips.html`, change 1:** add this CSS next to the `.seat` rule:

```css
.seat.booked { border-color: #bbb; color: #aaa; background: #eee; text-decoration: line-through; }
```

**`trips.html`, change 2:** in `loadTrips()`, change the button text in the table row:

```javascript
<td><button class="small" onclick="viewSeats(${t.id})">View seats (${t.availableSeats}/${t.totalSeats} free)</button></td>
```

**`trips.html`, change 3:** in `viewSeats()`, replace the two `forEach` lines that draw the seats. Add this helper function above them and use it:

```javascript
const seatHtml = s => `<span class="seat ${s.available ? '' : 'booked'}"
        title="${s.available ? 'Available' : 'Booked'}">${esc(s.seatNumber)}</span>`;

let html = "";
if (lower.length) {
    html += "<h3>Lower deck (" + lower.length + ")</h3>";
    lower.forEach(s => html += seatHtml(s));
}
if (upper.length) {
    html += "<h3>Upper deck (" + upper.length + ")</h3>";
    upper.forEach(s => html += seatHtml(s));
}
html += "<p style='margin-top:12px;color:#777;font-size:13px;'>Green = available, grey with a line = booked</p>";
```

**`search.html`:** in the result card, replace

```html
<small>${t.totalSeats} seats</small>
```

with

```html
<small>${t.availableSeats} of ${t.totalSeats} seats left</small>
```

---

## 6. How to Run and Test

Run the app. Hibernate creates the two new tables (`bookings`, `booked_seats`) with their foreign keys and the unique key.

### 6.1 Check the tables in Workbench

```sql
USE busgo_db;
SHOW TABLES;                          -- bookings and booked_seats are new
SHOW CREATE TABLE booked_seats;       -- look for: UNIQUE KEY `uk_trip_seat` (`trip_id`,`seat_id`)
```

### 6.2 Test the booking flow in Postman

Use the trip ids from `GET /api/buses/1/trips` (trip 1 is VRL Travels, AC Sleeper, 36 seats, fare ₹1200 in the sample data).

**Step 1: all seats are free.** `GET /api/trips/1/seats`

```json
[
    { "id": 1, "seatNumber": "L1", "deck": "LOWER", "available": true },
    { "id": 2, "seatNumber": "L2", "deck": "LOWER", "available": true }
]
```

(The list continues for all 36 seats.) `GET /api/trips/1` shows `"availableSeats": 36`.

**Step 2: book two seats.** `POST /api/bookings`

```json
{
    "tripId": 1,
    "contactName": "Ravi Kumar",
    "contactPhone": "9876543210",
    "contactEmail": "ravi@example.com",
    "passengers": [
        { "seatNumber": "L1", "name": "Ravi Kumar", "age": 28, "gender": "MALE" },
        { "seatNumber": "L2", "name": "Sita Kumar", "age": 26, "gender": "FEMALE" }
    ]
}
```

Response **201 Created**, with the header `Location: http://localhost:8080/api/bookings/BGK7M2QX9P` (your PNR will differ):

```json
{
    "pnr": "BGK7M2QX9P",
    "status": "CONFIRMED",
    "bookedAt": "2026-12-03T14:05:12.345678",
    "contactName": "Ravi Kumar",
    "contactPhone": "9876543210",
    "contactEmail": "ravi@example.com",
    "tripId": 1,
    "operatorName": "VRL Travels",
    "busNumber": "TS09AB1234",
    "busCategory": "AC Sleeper",
    "source": "Hyderabad",
    "destination": "Bangalore",
    "departureTime": "2026-12-04T21:00:00",
    "arrivalTime": "2026-12-05T06:30:00",
    "farePerSeat": 1200.0,
    "passengers": [
        { "seatNumber": "L1", "name": "Ravi Kumar", "age": 28, "gender": "MALE" },
        { "seatNumber": "L2", "name": "Sita Kumar", "age": 26, "gender": "FEMALE" }
    ],
    "totalAmount": 2400.0
}
```

**Step 3: read the ticket.** `GET /api/bookings/BGK7M2QX9P` returns the same JSON. (A lower-case PNR works too.)

**Step 4: the seats changed.**

- `GET /api/trips/1/seats`: `L1` and `L2` have `"available": false`
- `GET /api/trips/1`: `"availableSeats": 34`
- `GET /api/trips/search?...`: the VRL trip shows `availableSeats: 34`
- The **same seat on another day** is still free: `GET /api/buses/1/trips` gives the next trips (for example id 7); `GET /api/trips/7/seats` shows `L1` available.

### 6.3 Test the rules

| Request | Response |
|---|---|
| Book `L2` again on trip 1 | **409** `Seat(s) [L2] already booked. Please choose other seats.` |
| Book `L3` (free) **and** `L2` (taken) in one request | **409** `Seat(s) [L2] already booked...`. Then `GET /api/trips/1/seats`: **`L3` is still available.** (all-or-nothing) |
| Book `L1` on trip **7** (another day) | **201 Created** |
| Same seat twice in one request (`L5`, `L5`) | **400** `Seat L5 is selected more than once` |
| Seat `X9` | **400** `Seat(s) [X9] do not exist on this bus` |
| A seat of another bus type, for example `S1` on the sleeper trip | **400** `Seat(s) [S1] do not exist on this bus` |
| 7 passengers | **400** `You can book at most 6 seats at a time` |
| `"tripId": 999` | **404** `Trip not found with id 999` |
| `GET /api/bookings/NOSUCHPNR` | **404** `Booking not found with PNR NOSUCHPNR` |
| Seat written as `" l5 "` | **201** (normalised to `L5`) |

**Validation errors.** `POST /api/bookings`:

```json
{
    "tripId": 1,
    "contactName": "Ravi",
    "contactPhone": "12345",
    "contactEmail": "not-an-email",
    "passengers": [
        { "seatNumber": "L5", "name": "", "age": 0, "gender": null }
    ]
}
```

→ **400**, `"message": "Validation failed for 5 error(s)"`, with these `fieldErrors`:

| field | message |
|---|---|
| `contactEmail` | Contact email is not valid |
| `contactPhone` | Phone must be a 10-digit Indian mobile number |
| `passengers[0].age` | Age must be between 1 and 120 |
| `passengers[0].gender` | Gender is required (MALE, FEMALE or OTHER) |
| `passengers[0].name` | Passenger name is required |

(5 violations in total, listed in alphabetical order of the field name.) An **empty** `passengers` list gives `At least one passenger is required`. An unknown `"gender": "ROBOT"` gives the Day 9 **400** "malformed request" message.

### 6.4 Look at the data in Workbench

```sql
SELECT id, pnr, trip_id, status, total_amount, contact_name, created_at FROM bookings;

SELECT bs.id, b.pnr, s.seat_number, bs.passenger_name, bs.passenger_age, bs.gender, bs.trip_id
FROM booked_seats bs
JOIN bookings b ON bs.booking_id = b.id
JOIN seats s ON bs.seat_id = s.id
ORDER BY bs.id;
```

You should see one booking and two rows in `booked_seats`. Try this in Workbench, to see the **database itself refuse a double booking**:

```sql
INSERT INTO booked_seats (booking_id, trip_id, seat_id, passenger_name, passenger_age, gender)
VALUES (1, 1, 1, 'Hacker', 30, 'MALE');
-- Error: Duplicate entry '1-1' for key 'booked_seats.uk_trip_seat'
```

### 6.5 In the browser

- `http://localhost:8080/trips.html` → **View seats** for trip 1: `L1` and `L2` are greyed out with a line through them.
- `http://localhost:8080/` → search Hyderabad → Bangalore: the VRL card says "34 of 36 seats left".

---

## 7. Live Demos for the Class

### Demo 1: Proof that the transaction rolls back

1. In `BookingService.createBooking`, add this line **right after** the `saveAndFlush` line (inside the `try`):

```java
if (true) throw new RuntimeException("simulated failure after saving");
```

2. Book seat `L10`. The API answers **500**, because our catch-all handler hides the cause (look at the console for the real message).
3. In Workbench: `SELECT COUNT(*) FROM bookings;` and `booked_seats`. **Nothing was saved.** The transaction rolled back. `GET /api/trips/1/seats` shows `L10` still available.
4. Now change the annotation on `createBooking` to **`@Transactional(noRollbackFor = RuntimeException.class)`** (this tells Spring "commit even if a runtime exception is thrown") and repeat with seat `L10`. The API still answers 500, **but the booking and the passenger rows are now in the database**, because the transaction was **committed** despite the exception. A customer would have a seat blocked **without ever seeing a ticket**. Rollback is a **rule** that Spring applies, and here we switched it off to see what it protects us from.
5. Explain: `saveAndFlush` on its own is also a small transaction. Without a surrounding transaction, each repository call commits by itself, so a failure after the first call leaves half-done work behind. (Without any transaction, the lazy loading of `trip.getBus()` would not work either: a transaction also keeps the Hibernate session open.)
6. **Restore everything** (the original `@Transactional`, and remove the `throw` line), and delete the extra rows in Workbench (`DELETE FROM booked_seats WHERE ...; DELETE FROM bookings WHERE ...;`).

### Demo 2: A real race condition (two customers at the same moment)

1. In `BookingService`, temporarily add a delay **after the availability check (step 6)** and before step 7:

```java
try { Thread.sleep(5000); } catch (InterruptedException ignored) { }
```

2. Open `http://localhost:8080/` in the browser, press **F12 → Console**, and paste:

```javascript
const body = JSON.stringify({
    tripId: 1, contactName: "Race Test", contactPhone: "9876543210", contactEmail: "race@example.com",
    passengers: [ { seatNumber: "L10", name: "Passenger", age: 30, gender: "MALE" } ]
});
const send = () => fetch("/api/bookings", {
        method: "POST", headers: { "Content-Type": "application/json" }, body })
    .then(r => r.json().then(j => ({ status: r.status, result: j.pnr || j.message })));

Promise.all([send(), send()]).then(r => console.table(r));
```

3. After about 5 seconds the console table shows: **one request with status 201 and a PNR, and the other with status 409** `Some of the selected seats were just booked by someone else...`.
4. Explain what happened: **both requests passed the friendly check** (the seat was free for both), both slept, and then both tried to insert. MySQL's unique key `uk_trip_seat` let the first one in and refused the second. In the console you can also see the `Duplicate entry '1-10' for key 'booked_seats.uk_trip_seat'` message in our `log.warn` line.
5. Remove the `Thread.sleep` line. Delete the test booking in Workbench.

### Demo 3: What if we did not catch the exception?

Temporarily remove the `try/catch` (keep only `saveAndFlush`). Repeat the race. The loser now gets the **Day 9 safety-net message** ("The request conflicts with existing data...") from `GlobalExceptionHandler`. Still a 409, still safe, but less friendly. Restore the `try/catch`.

### Demo 4: The self-invocation trap (talk with the code on the board)

```java
@Service
public class BookingService {

    public void bookTwice(BookingRequest a, BookingRequest b) {
        createBooking(a);      // calls this.createBooking(), NOT the proxy -> @Transactional is ignored!
        createBooking(b);
    }

    @Transactional
    public BookingResponse createBooking(BookingRequest request) { ... }
}
```

Ask: *"Is `createBooking` transactional when called from `bookTwice`?"* No. The call stays inside the object and never passes the proxy. Fix: put `@Transactional` on `bookTwice` too, or move the method to another bean.

### Demo 5: Checked exceptions do not roll back (talk)

Show the table in section 2.5 and ask which of `ConflictException`, `IOException` and `Exception` would roll back a transaction. (Only the first one.)

### Demo 6: Read-only protection

1. In `getBookingByPnr` (which is read-only), temporarily add `booking.setContactName("changed");`.
2. Call the endpoint twice and check the `bookings` table in Workbench. The name in the database does **not** change, because a read-only transaction does not flush changes.
3. Explain (talk only): in a normal read-write `@Transactional` method, the same line would be written to the database **at commit time without calling `save()`**. That is **dirty checking**. Remove the experiment.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| Two bookings for the same seat exist | The unique constraint is missing (table created before it existed), or only the service check is used | Check `SHOW CREATE TABLE booked_seats;` for `uk_trip_seat`. Drop the table and restart with `ddl-auto=update` |
| `Duplicate entry '1-10' for key 'booked_seats.uk_trip_seat'` (in the log) | Lost a race. This is the safety net working | Expected. The client gets 409 |
| `Connection is read-only. Queries leading to data modification are not allowed` | A write inside a `readOnly = true` transaction | Put a plain `@Transactional` on the writing method |
| `@Transactional` does nothing | Self-invocation, a `private` method, or the object was created with `new` | Call through the injected bean, use public methods |
| `UnexpectedRollbackException: Transaction silently rolled back because it has been marked as rollback-only` | An exception was caught inside the transaction, but the transaction was already marked for rollback | Rethrow the exception, or restructure the code |
| Data saved even though an exception was thrown | The exception is **checked**, or `@Transactional` is missing | Use runtime exceptions or `rollbackFor` |
| `LazyInitializationException` in the mapper | Mapping done outside a transaction | Map inside the `@Transactional` service method |
| `object references an unsaved transient instance` | A `BookedSeat` points to a `Seat` or `Trip` that is not a saved entity | Use the entities loaded from the database |
| `Column 'booking_id' cannot be null` | Used `booking.getBookedSeats().add(...)` instead of `addBookedSeat(...)` | Use the helper (it sets both sides) |
| `Column 'trip_id' cannot be null` on `booked_seats` | `bookedSeat.setTrip(trip)` was forgotten | Set the trip on every booked seat |
| Passenger errors are not reported | `@Valid` is missing on the `passengers` list | Add `@Valid` on the field in `BookingRequest` |
| `Unable to locate class 'com.busgo.dto.TripSeatCount'` | Wrong package in the constructor expression | Use the fully qualified name exactly |
| `No qualifying bean ... BookingMapper` | `@Component` missing | Add it |
| `Could not resolve placeholder 'busgo.booking.max-seats-per-booking'` | Property removed from `application.properties` | Put it back (Day 2) |
| Booking succeeded but the response has no passengers | Mapping read the passengers before they were attached | Use the saved booking's `getBookedSeats()`, as the code does |
| `GET /api/bookings/bg...` returns 404 for a valid PNR | PNR compare issue | The service upper-cases the PNR. Check for spaces |
| Seat map shows no grey seats | `trips.html` edits missing, or the API has no `available` field | Re-check change 3 and `SeatResponse` |

---

## 9. Recap

- A **transaction** makes a group of database steps **all-or-nothing** (ACID).
- `@Transactional` puts a **proxy** around a Spring bean method: begin → run → commit, or **rollback on a `RuntimeException`**. Checked exceptions do **not** roll back by default.
- Use `@Transactional(readOnly = true)` on the class for reads, and a plain `@Transactional` on methods that write. Put them on **service** methods.
- Mistakes to avoid: **self-invocation**, swallowing exceptions, `private` methods, objects created with `new`, writing in a read-only transaction.
- Inside a transaction, entities are **managed**: **dirty checking** saves changes at commit, and the SQL is sent at **flush** (use `saveAndFlush` when you need the error now).
- A "check, then insert" is **not enough** when two requests run at the same time (**race condition**). The **unique constraint `(trip_id, seat_id)`** is the real protection. The service check only gives a friendly message.
- We turn the database's duplicate error into a clear **409** message.
- A booking is saved with one call: `cascade = ALL` saves the booking and every passenger together.
- **PNR** = the public booking code. Never expose database ids to customers.
- Seat availability is calculated per trip, and for lists with **one grouped query** instead of one per trip.
- Configuration (`busgo.booking.max-seats-per-booking`) is read with `@Value` (Day 2), and exceptions (Day 9) give clean errors. BusGo now has a real, safe **booking engine**.

---

## 10. Interview Questions

1. What is a transaction? Explain ACID with an example.
2. How does `@Transactional` work internally?
3. When does Spring roll back a transaction? Does a checked exception roll back by default? How can you change that?
4. What is the difference between `@Transactional` and `@Transactional(readOnly = true)`?
5. What does `propagation = REQUIRED` mean? When would you use `REQUIRES_NEW`?
6. What is the self-invocation problem with `@Transactional`?
7. Why should `@Transactional` be on the service layer and not on the controller?
8. What are dirty checking and flush in Hibernate? What does `saveAndFlush` do?
9. What is a race condition? Explain the double-booking problem.
10. How can we prevent double booking? Compare a unique constraint, a pessimistic lock and an optimistic lock.
11. Why is a "check then insert" not enough to prevent double booking?
12. Why did we repeat `trip_id` in the `booked_seats` table?
13. What is a PNR? Why do we expose it instead of the database id?
14. What happens to the data if an exception is thrown after `save()` in a method that has no transaction?
15. What is the default transaction isolation level of MySQL InnoDB?
16. Why did we run one grouped query for the availability counts instead of one query per trip?

---

## 11. Homework

1. **Cancel a booking:** add `PATCH /api/bookings/{pnr}/cancel`. In one `@Transactional` method: set the status to `CANCELLED`, delete the booking's `booked_seats` rows (so the seats become free again), and refuse with **409** if it is already cancelled. Test that the seats are available again.
2. **Departed trips:** in Workbench set a trip's `departure_time` to a past date, then try to book it. Write down the response, and say which line of `createBooking` produced it.
3. **Change the limit:** set `busgo.booking.max-seats-per-booking=4` in `application.properties`, restart, and try to book 5 seats. Then try the `prod` profile value.
4. **Minimum age rule:** reject a booking where **no passenger** is 12 or older (children cannot travel alone). Throw `InvalidRequestException` with a clear message.
5. **Money:** change `totalAmount` (and `fare`) to `BigDecimal` in `Booking`, `BookingResponse` and the service. Explain in two lines why `double` is risky for money.
6. **Ticket page:** create `ticket.html` that reads `?pnr=...` from the URL, calls `GET /api/bookings/{pnr}`, and shows a nice ticket (route, time, passengers, total).
7. **Count per deck:** change `GET /api/trips/{id}/seats` to also return the number of available seats on each deck, or show it in the `trips.html` seat card title.
8. **Challenge (pessimistic lock):** add `@Lock(LockModeType.PESSIMISTIC_WRITE)` to a new `TripRepository.findByIdForUpdate(Long id)` and use it in `createBooking`. Repeat the race demo (Demo 2). What changes? Does the second customer now get an answer **after waiting**? Compare with the unique-constraint behaviour.
9. **Challenge (research):** read about `@Version` (optimistic locking). Write 5 lines: when would you use it in BusGo (for example, editing a bus's price from two admin screens)?
