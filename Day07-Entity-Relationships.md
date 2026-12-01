# Day 7: Entity Relationships (`@ManyToOne`, `@OneToMany`)

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, MySQL Workbench | **Builds on:** Day 6 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand how **database foreign keys** become **Java object relationships**
- Use `@ManyToOne`, `@OneToMany(mappedBy)`, `@JoinColumn`, `cascade` and `fetch`
- Build the core of BusGo: **Route**, **Seat** and **Trip** entities
- Understand **lazy loading** and fix `LazyInitializationException` with `@Transactional(readOnly = true)`
- Return **trips with route, timing and bus details**, and **seats of a bus**, through clean DTOs

### Output students will see

| What | Output |
|---|---|
| `GET /api/routes` | Routes such as "Hyderabad to Bangalore, 570 km, 10h 00m" |
| `GET /api/trips` | Trips with bus, route, departure, arrival and fare in one JSON |
| `GET /api/buses/1/seats` | The full seat layout of a bus (L1..L18 lower deck, U1..U18 upper deck) |
| `GET /api/buses/1/trips` | All trips of one bus |
| `POST /api/buses` | A new bus gets its **seats created automatically** |
| MySQL Workbench | New tables `routes`, `seats`, `trips` with **foreign keys**, and a join query that returns the same data as the API |
| `http://localhost:8080/trips.html` | A trips table and a clickable **seat map** (lower and upper deck) |

---

## 2. Concept Explanation

### 2.1 Real data is connected

So far each table stood alone (`cities`, `buses`). Real BusGo data is connected:

- A **Route** goes **from** one city **to** another city
- A **Bus** has many **Seats**
- A **Trip** is "this bus runs on this route at this time"

### 2.2 The ER design for BusGo

```
 +----------+       +-----------+       +----------+
 |  cities  | 1   * |  routes   | 1   * |  trips   |
 |----------|-------|-----------|-------|----------|
 | id (PK)  |       | id (PK)   |       | id (PK)  |
 | name     |       | source_id (FK)    | bus_id (FK)
 | state    |       | destination_id(FK)| route_id (FK)
 | popular  |       | distance_km       | departure_time
 +----------+       | duration_minutes  | arrival_time
                    +-----------+       | fare
                                        +----------+
                                              * |
                                                | 1
 +----------+       +-----------+               |
 |  buses   | 1   * |  seats    |        (trips.bus_id points to buses.id)
 |----------|-------|-----------|
 | id (PK)  |       | id (PK)   |
 | bus_no.. |       | seat_number
 +----------+       | deck      |
                    | bus_id (FK)
                    +-----------+
```

Read it like this:

- **One** city can be the source of **many** routes (`cities 1 --- * routes`). The same city also appears as the destination.
- **One** bus has **many** seats. **One** bus runs **many** trips. **One** route is used by **many** trips.

### 2.3 Database vs Java: the same idea in two languages

| In MySQL | In Java (JPA) |
|---|---|
| `seats.bus_id` is a **foreign key** column | `Seat` has a field `private Bus bus;` (an **object**, not a number) |
| `JOIN buses ON seats.bus_id = buses.id` | `seat.getBus().getBusNumber()` |
| No column on the "one" side | `Bus` has a field `List<Seat> seats` (a **list**) |

Students used to write `JOIN` queries by hand. With JPA we **describe the relationship once**, and Hibernate writes the joins.

### 2.4 The relationship annotations

| Annotation | Meaning | BusGo example |
|---|---|---|
| `@ManyToOne` | Many of **this** entity belong to **one** of the other | Many seats belong to one bus |
| `@OneToMany` | **One** of this entity has **many** of the other | One bus has many seats |
| `@OneToOne` | One-to-one (for example User ↔ Profile) | Not used today |
| `@ManyToMany` | Many ↔ many, needs a join table (for example Bus ↔ Amenity) | Homework |
| `@JoinColumn(name = "bus_id")` | The **foreign key column** and its name | `seats.bus_id` |

### 2.5 The owning side and `mappedBy` (the most important rule)

In a database, **only the "many" table holds the foreign key**. So in JPA:

- The **`@ManyToOne` side is the owner**: it has `@JoinColumn`, and **it is the side that writes the foreign key.**
- The **`@OneToMany` side is the inverse side**: it says `mappedBy = "bus"`, meaning "the foreign key is managed by the field named `bus` in the `Seat` class."

```java
// Seat.java (owning side: has the foreign key)
@ManyToOne(fetch = FetchType.LAZY, optional = false)
@JoinColumn(name = "bus_id", nullable = false)
private Bus bus;

// Bus.java (inverse side: no column, just a view of the seats)
@OneToMany(mappedBy = "bus", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Seat> seats = new ArrayList<>();
```

> **Rule to remember:** to save a relationship, you **must set the owning side** (`seat.setBus(bus)`). Adding a seat to `bus.getSeats()` alone does **not** write the foreign key.

### 2.6 Unidirectional vs bidirectional

| Type | Meaning | Our example |
|---|---|---|
| **Unidirectional** | Only one side knows about the other | `Trip → Bus`, `Trip → Route`, `Route → City` (the other side has no list) |
| **Bidirectional** | Both sides know each other | `Bus ↔ Seat` |

Use **unidirectional** when you can: it is simpler. We make `Bus ↔ Seat` bidirectional because we want cascading delete. To find "all trips of a bus", we do not need `Bus.getTrips()`: we ask the `TripRepository` instead (`findByBusId`).

### 2.7 Fetch type: `LAZY` vs `EAGER`

When Hibernate loads a `Seat`, should it also load its `Bus` immediately?

| Fetch | Meaning |
|---|---|
| `EAGER` | Load the related object **immediately** (always, even if you never use it) |
| `LAZY` | Load the related object **only when you first use it** (a placeholder "proxy" is used until then) |

JPA defaults: `@ManyToOne` is `EAGER`, `@OneToMany` is `LAZY`. **Best practice: use `LAZY` for everything**, and load what you need on purpose. We write `fetch = FetchType.LAZY` on every `@ManyToOne`.

### 2.8 `LazyInitializationException` and `@Transactional(readOnly = true)`

With `LAZY`, the related data is loaded **later**, when we call `trip.getBus().getBusNumber()`. That needs an **open database session**.

Since Day 5 we set `spring.jpa.open-in-view=false`, so the session closes **as soon as the repository method returns**. If our mapper then touches a lazy field, we get:

```
org.hibernate.LazyInitializationException: could not initialize proxy [com.busgo.model.Bus#1] - no Session
```

**Fix:** put `@Transactional(readOnly = true)` on the service method. It keeps the session open **until the method ends**, so the mapper can read lazy data safely.

```java
@Transactional(readOnly = true)
public List<TripResponse> getAllTrips() {
    return tripRepository.findAll().stream().map(tripMapper::toResponse).toList();
}
```

> `@Transactional` is explained fully on **Day 10** (all-or-nothing saving). Today we use it for two things: keeping the session open when reading, and saving a bus and its seats together.

### 2.9 Cascade and orphan removal

**Cascade** means: "when I do something to the parent, do it to the children too."

| Cascade type | Meaning |
|---|---|
| `PERSIST` | Saving the parent saves the children |
| `REMOVE` | **Deleting the parent deletes the children** |
| `ALL` | All operations (persist, merge, remove, ...) |

`orphanRemoval = true`: if a seat is removed from `bus.getSeats()`, it is deleted from the database.

> **Use cascade only when the children cannot live without the parent.** A seat has no meaning without its bus, so `Bus → Seat` cascades. A trip must **not** delete its bus, so `Trip → Bus` has **no** cascade.

### 2.10 Why DTOs matter even more now

If we returned `Bus` entities, JSON would try to print `bus → seats → each seat → bus → seats → ...`: an **endless loop** or a lazy-loading error. On Day 6 we already decided the controller speaks **only DTOs**. Today you see the reward:

- **Request DTOs use ids:** `"busId": 1, "routeId": 2` (the client does not send whole bus objects)
- **Response DTOs use readable values:** `"source": "Hyderabad"`, `"busNumber": "TS09AB1234"` (not nested entities)

### 2.11 A first look at the "N + 1" problem

`GET /api/trips` loads N trips with **one** query, then each trip's bus, route and cities are loaded **lazily with extra queries**. With 7 trips the console shows many small `select` lines. This is called the **N + 1 problem**. We will see it live today, and fix it with join queries on **Day 8**.

---

## 3. Step-by-Step

1. Create the entities `SeatDeck`, `Seat`, `Route`, `Trip` and update `Bus` (5.1 to 5.5).
2. Create the three repositories (5.6).
3. Create the DTOs (5.7) and mappers (5.8).
4. Create the services and update `BusService` (5.9).
5. Create the controllers and update `BusController` (5.10).
6. Replace `DataInitializer` (5.11).
7. Create `trips.html` and update `index.html` (5.12).
8. Save and run. Hibernate creates the new tables, and `DataInitializer` fills seats, routes and trips for the buses you already have.

---

## 4. Project Structure (after Day 7)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 6.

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
    │   │           │   └── DataInitializer.java            [CHANGED]  seeds seats, routes, trips
    │   │           ├── controller
    │   │           │   ├── HelloController.java
    │   │           │   ├── AppInfoController.java
    │   │           │   ├── CityController.java
    │   │           │   ├── BusController.java              [CHANGED]  + seats, trips endpoints
    │   │           │   ├── RouteController.java            [NEW]
    │   │           │   └── TripController.java             [NEW]
    │   │           ├── dto
    │   │           │   ├── BusRequest.java
    │   │           │   ├── BusResponse.java
    │   │           │   ├── RouteRequest.java               [NEW]
    │   │           │   ├── RouteResponse.java              [NEW]
    │   │           │   ├── SeatResponse.java               [NEW]
    │   │           │   ├── TripRequest.java                [NEW]
    │   │           │   └── TripResponse.java               [NEW]
    │   │           ├── mapper
    │   │           │   ├── BusMapper.java                  [CHANGED]  one word (private -> public)
    │   │           │   ├── RouteMapper.java                [NEW]
    │   │           │   ├── SeatMapper.java                 [NEW]
    │   │           │   └── TripMapper.java                 [NEW]
    │   │           ├── service
    │   │           │   ├── CityService.java
    │   │           │   ├── BusService.java                 [CHANGED]  creates seats, checks trips
    │   │           │   ├── SeatService.java                [NEW]
    │   │           │   ├── RouteService.java               [NEW]
    │   │           │   └── TripService.java                [NEW]
    │   │           ├── repository
    │   │           │   ├── CityRepository.java
    │   │           │   ├── BusRepository.java
    │   │           │   ├── SeatRepository.java             [NEW]
    │   │           │   ├── RouteRepository.java            [NEW]
    │   │           │   └── TripRepository.java             [NEW]
    │   │           └── model
    │   │               ├── City.java
    │   │               ├── Bus.java                        [CHANGED]  + seats list
    │   │               ├── BusType.java
    │   │               ├── SeatDeck.java                   [NEW]
    │   │               ├── Seat.java                       [NEW]
    │   │               ├── Route.java                      [NEW]
    │   │               └── Trip.java                       [NEW]
    │   └── resources
    │       ├── application.properties                      [CHANGED]  version only
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           ├── index.html                              [CHANGED]  link to trips page
    │           ├── buses.html
    │           └── trips.html                              [NEW]  trips table + seat map
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 `SeatDeck.java` (NEW)

**Path:** `src/main/java/com/busgo/model/SeatDeck.java`

```java
package com.busgo.model;

public enum SeatDeck {
    LOWER,
    UPPER
}
```

**Explanation:** a sleeper bus has two decks. A seater bus uses only `LOWER`.

---

### 5.2 `Seat.java` (NEW): the "many" side

**Path:** `src/main/java/com/busgo/model/Seat.java`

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

@Entity
@Table(name = "seats",
       uniqueConstraints = @UniqueConstraint(columnNames = {"bus_id", "seat_number"}))
public class Seat {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "seat_number", nullable = false, length = 10)
    private String seatNumber;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 10)
    private SeatDeck deck;

    // OWNING side: this field creates the foreign key column seats.bus_id
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "bus_id", nullable = false)
    private Bus bus;

    public Seat() {
    }

    public Seat(String seatNumber, SeatDeck deck, Bus bus) {
        this.seatNumber = seatNumber;
        this.deck = deck;
        this.bus = bus;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getSeatNumber() {
        return seatNumber;
    }

    public void setSeatNumber(String seatNumber) {
        this.seatNumber = seatNumber;
    }

    public SeatDeck getDeck() {
        return deck;
    }

    public void setDeck(SeatDeck deck) {
        this.deck = deck;
    }

    public Bus getBus() {
        return bus;
    }

    public void setBus(Bus bus) {
        this.bus = bus;
    }
}
```

**Explanation:**

- `@ManyToOne`: many seats belong to **one** bus.
- `@JoinColumn(name = "bus_id", nullable = false)`: creates the column `seats.bus_id` (the **foreign key**) and says a seat **must** have a bus.
- `fetch = FetchType.LAZY`: the bus is loaded only when we use it.
- `@UniqueConstraint(bus_id, seat_number)`: the same seat number **cannot appear twice in the same bus**, but `L1` can exist in different buses. The column names in the constraint match the `name = ...` values we gave explicitly.

---

### 5.3 `Route.java` (NEW): two relationships to the same table

**Path:** `src/main/java/com/busgo/model/Route.java`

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

@Entity
@Table(name = "routes",
       uniqueConstraints = @UniqueConstraint(columnNames = {"source_id", "destination_id"}))
public class Route {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "source_id", nullable = false)
    private City source;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "destination_id", nullable = false)
    private City destination;

    private int distanceKm;

    private int durationMinutes;

    public Route() {
    }

    public Route(City source, City destination, int distanceKm, int durationMinutes) {
        this.source = source;
        this.destination = destination;
        this.distanceKm = distanceKm;
        this.durationMinutes = durationMinutes;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public City getSource() {
        return source;
    }

    public void setSource(City source) {
        this.source = source;
    }

    public City getDestination() {
        return destination;
    }

    public void setDestination(City destination) {
        this.destination = destination;
    }

    public int getDistanceKm() {
        return distanceKm;
    }

    public void setDistanceKm(int distanceKm) {
        this.distanceKm = distanceKm;
    }

    public int getDurationMinutes() {
        return durationMinutes;
    }

    public void setDurationMinutes(int durationMinutes) {
        this.durationMinutes = durationMinutes;
    }
}
```

**Explanation:**

- A route has **two** relationships to the **same** table `cities`: the `source` and the `destination`. Each has its own `@JoinColumn` name (`source_id`, `destination_id`), so MySQL gets two different foreign key columns.
- `Hyderabad → Bangalore` and `Bangalore → Hyderabad` are **different routes**. The unique constraint on `(source_id, destination_id)` prevents duplicates of the **same direction**.
- `Route` is **unidirectional**: `City` does not have a list of routes.
- Column names for the plain fields come out as `distance_km` and `duration_minutes`.

---

### 5.4 `Trip.java` (NEW): connects bus, route and time

**Path:** `src/main/java/com/busgo/model/Trip.java`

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

@Entity
@Table(name = "trips")
public class Trip {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "bus_id", nullable = false)
    private Bus bus;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "route_id", nullable = false)
    private Route route;

    @Column(nullable = false)
    private LocalDateTime departureTime;

    @Column(nullable = false)
    private LocalDateTime arrivalTime;

    // The fare for THIS trip (can differ from the bus's default price)
    private double fare;

    public Trip() {
    }

    public Trip(Bus bus, Route route, LocalDateTime departureTime,
                LocalDateTime arrivalTime, double fare) {
        this.bus = bus;
        this.route = route;
        this.departureTime = departureTime;
        this.arrivalTime = arrivalTime;
        this.fare = fare;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public Bus getBus() {
        return bus;
    }

    public void setBus(Bus bus) {
        this.bus = bus;
    }

    public Route getRoute() {
        return route;
    }

    public void setRoute(Route route) {
        this.route = route;
    }

    public LocalDateTime getDepartureTime() {
        return departureTime;
    }

    public void setDepartureTime(LocalDateTime departureTime) {
        this.departureTime = departureTime;
    }

    public LocalDateTime getArrivalTime() {
        return arrivalTime;
    }

    public void setArrivalTime(LocalDateTime arrivalTime) {
        this.arrivalTime = arrivalTime;
    }

    public double getFare() {
        return fare;
    }

    public void setFare(double fare) {
        this.fare = fare;
    }
}
```

**Explanation:**

- A **trip** = "bus X runs route Y, leaving at time T". It has **two** `@ManyToOne` relationships (`bus_id`, `route_id`), both **lazy**, both required.
- **No cascade.** Deleting a trip must never delete a bus or a route.
- `fare` is stored **per trip**, so a Friday night trip can cost more than a Tuesday trip with the same bus.
- Seat **availability** (which seats are free on **this** trip) is the next big feature, which we build on Day 10.
- The unidirectional `Trip → Bus` link means `Bus` needs no list of trips.

---

### 5.5 `Bus.java` (CHANGED): the "one" side

**Path:** `src/main/java/com/busgo/model/Bus.java`

Everything from Day 6 stays. **Add** these imports at the top:

```java
import java.util.ArrayList;
import java.util.List;

import jakarta.persistence.CascadeType;
import jakarta.persistence.OneToMany;
```

**Add** this field (for example after `updatedAt`):

```java
    // INVERSE side: no column in the buses table. "bus" is the field name in Seat.
    @OneToMany(mappedBy = "bus", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Seat> seats = new ArrayList<>();
```

**Add** this getter and setter (with the other getters and setters):

```java
    public List<Seat> getSeats() {
        return seats;
    }

    public void setSeats(List<Seat> seats) {
        this.seats = seats;
    }
```

**Explanation:**

- `mappedBy = "bus"` means: "The foreign key is managed by the field named `bus` inside `Seat`." No new column is added to the `buses` table.
- `cascade = ALL` + `orphanRemoval = true`: **deleting a bus deletes all its seats automatically.**
- The list is **lazy by default** (`@OneToMany`), so loading a bus does not load its seats.
- Our `BusMapper` never reads `seats`, so the existing bus APIs stay fast and unchanged.

---

### 5.6 The three repositories (NEW)

**`SeatRepository.java`**, path: `src/main/java/com/busgo/repository/SeatRepository.java`

```java
package com.busgo.repository;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;

import com.busgo.model.Seat;

public interface SeatRepository extends JpaRepository<Seat, Long> {

    // WHERE bus_id = ?  ORDER BY id ASC
    List<Seat> findByBusIdOrderByIdAsc(Long busId);

    boolean existsByBusId(Long busId);
}
```

**`RouteRepository.java`**, path: `src/main/java/com/busgo/repository/RouteRepository.java`

```java
package com.busgo.repository;

import org.springframework.data.jpa.repository.JpaRepository;

import com.busgo.model.Route;

public interface RouteRepository extends JpaRepository<Route, Long> {

    // WHERE source_id = ? AND destination_id = ?
    boolean existsBySourceIdAndDestinationId(Long sourceId, Long destinationId);
}
```

**`TripRepository.java`**, path: `src/main/java/com/busgo/repository/TripRepository.java`

```java
package com.busgo.repository;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;

import com.busgo.model.Trip;

public interface TripRepository extends JpaRepository<Trip, Long> {

    // All trips, earliest first
    List<Trip> findAllByOrderByDepartureTimeAsc();

    // Trips of one bus, earliest first
    List<Trip> findByBusIdOrderByDepartureTimeAsc(Long busId);

    boolean existsByBusId(Long busId);
}
```

**Explanation:**

- These are **derived query methods** (a preview; the full topic is Day 8). Spring reads the method name and writes the SQL.
- `findByBusId...`: `Bus` is a field of `Seat`/`Trip`, and `Id` is a field of `Bus`, so Spring understands **"bus.id"** and builds the `WHERE bus_id = ?` condition. This is how we **navigate relationships inside a method name**.
- `OrderByDepartureTimeAsc` adds `ORDER BY departure_time ASC`.

---

### 5.7 The five DTOs (NEW)

All are records in `src/main/java/com/busgo/dto/`.

**`RouteRequest.java`**

```java
package com.busgo.dto;

public record RouteRequest(
        Long sourceCityId,
        Long destinationCityId,
        int distanceKm,
        int durationMinutes) {
}
```

**`RouteResponse.java`**

```java
package com.busgo.dto;

public record RouteResponse(
        Long id,
        String source,
        String destination,
        String routeName,
        int distanceKm,
        int durationMinutes,
        String durationText) {
}
```

**`SeatResponse.java`**

```java
package com.busgo.dto;

import com.busgo.model.SeatDeck;

public record SeatResponse(
        Long id,
        String seatNumber,
        SeatDeck deck) {
}
```

**`TripRequest.java`**

```java
package com.busgo.dto;

import java.time.LocalDateTime;

public record TripRequest(
        Long busId,
        Long routeId,
        LocalDateTime departureTime,
        double fare) {
}
```

**`TripResponse.java`**

```java
package com.busgo.dto;

import java.time.LocalDateTime;

public record TripResponse(
        Long id,
        Long busId,
        String busNumber,
        String operatorName,
        String busCategory,
        String source,
        String destination,
        LocalDateTime departureTime,
        LocalDateTime arrivalTime,
        String duration,
        double fare,
        int totalSeats) {
}
```

**Explanation:**

- **Requests carry ids** (`sourceCityId`, `busId`, `routeId`). The client does not send entire objects.
- **Responses carry readable values** (`source`, `destination`, `busNumber`). The relationship is already "flattened" for the client.
- `arrivalTime` is **not** in `TripRequest`: the server calculates it (departure + route duration).
- Date and time travel as ISO text: `"2026-12-05T18:00:00"`.

---

### 5.8 The mappers

**`RouteMapper.java` (NEW)**, path: `src/main/java/com/busgo/mapper/RouteMapper.java`

```java
package com.busgo.mapper;

import org.springframework.stereotype.Component;

import com.busgo.dto.RouteResponse;
import com.busgo.model.Route;

@Component
public class RouteMapper {

    public RouteResponse toResponse(Route route) {
        // route.getSource() is LAZY: reading getName() loads the city (needs an open session)
        String source = route.getSource().getName();
        String destination = route.getDestination().getName();

        return new RouteResponse(
                route.getId(),
                source,
                destination,
                source + " to " + destination,
                route.getDistanceKm(),
                route.getDurationMinutes(),
                formatDuration(route.getDurationMinutes()));
    }

    // 600 -> "10h 00m", 275 -> "4h 35m"
    public String formatDuration(int totalMinutes) {
        return String.format("%dh %02dm", totalMinutes / 60, totalMinutes % 60);
    }
}
```

**`SeatMapper.java` (NEW)**, path: `src/main/java/com/busgo/mapper/SeatMapper.java`

```java
package com.busgo.mapper;

import org.springframework.stereotype.Component;

import com.busgo.dto.SeatResponse;
import com.busgo.model.Seat;

@Component
public class SeatMapper {

    public SeatResponse toResponse(Seat seat) {
        return new SeatResponse(seat.getId(), seat.getSeatNumber(), seat.getDeck());
    }
}
```

**`TripMapper.java` (NEW)**, path: `src/main/java/com/busgo/mapper/TripMapper.java`

```java
package com.busgo.mapper;

import org.springframework.stereotype.Component;

import com.busgo.dto.TripResponse;
import com.busgo.model.Bus;
import com.busgo.model.Route;
import com.busgo.model.Trip;

@Component
public class TripMapper {

    private final BusMapper busMapper;
    private final RouteMapper routeMapper;

    public TripMapper(BusMapper busMapper, RouteMapper routeMapper) {
        this.busMapper = busMapper;
        this.routeMapper = routeMapper;
    }

    public TripResponse toResponse(Trip trip) {
        // These two getters return LAZY proxies. Reading their fields below loads them.
        Bus bus = trip.getBus();
        Route route = trip.getRoute();

        return new TripResponse(
                trip.getId(),
                bus.getId(),
                bus.getBusNumber(),
                bus.getOperatorName(),
                busMapper.buildDisplayType(bus),
                route.getSource().getName(),
                route.getDestination().getName(),
                trip.getDepartureTime(),
                trip.getArrivalTime(),
                routeMapper.formatDuration(route.getDurationMinutes()),
                trip.getFare(),
                bus.getTotalSeats());
    }
}
```

**`BusMapper.java` (CHANGED, one word)**

In `BusMapper`, change the method `buildDisplayType` from `private` to **`public`**, so that `TripMapper` can reuse it:

```java
    public String buildDisplayType(Bus bus) {
```

**Explanation:**

- The mappers read relationships like `route.getSource().getName()`. These are **lazy**, so they must run **inside a transaction** (the services below use `@Transactional`).
- `TripMapper` reuses `BusMapper` and `RouteMapper` through constructor injection (DI from Day 3). No code is copied.
- `SeatMapper` reads only scalar fields of `Seat`, so it never touches the lazy `bus`.
- We write `"to"` instead of an arrow symbol in Java code to avoid text-encoding problems in some Eclipse setups.

---

### 5.9 The services

**`SeatService.java` (NEW)**, path: `src/main/java/com/busgo/service/SeatService.java`

```java
package com.busgo.service;

import java.util.ArrayList;
import java.util.List;

import org.springframework.stereotype.Service;

import com.busgo.dto.SeatResponse;
import com.busgo.mapper.SeatMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.Seat;
import com.busgo.model.SeatDeck;
import com.busgo.repository.SeatRepository;

@Service
public class SeatService {

    private final SeatRepository seatRepository;
    private final SeatMapper seatMapper;

    public SeatService(SeatRepository seatRepository, SeatMapper seatMapper) {
        this.seatRepository = seatRepository;
        this.seatMapper = seatMapper;
    }

    // Creates and saves the seat layout of a bus (the bus must already be saved)
    public void createSeatsFor(Bus bus) {
        seatRepository.saveAll(generateSeats(bus));
    }

    public boolean hasSeats(Long busId) {
        return seatRepository.existsByBusId(busId);
    }

    public List<SeatResponse> getSeatsOfBus(Long busId) {
        return seatRepository.findByBusIdOrderByIdAsc(busId)
                .stream()
                .map(seatMapper::toResponse)
                .toList();
    }

    // Business rule for the seat layout:
    //   SLEEPER -> half lower deck (L1, L2, ...), half upper deck (U1, U2, ...)
    //   SEATER  -> one deck (S1, S2, ...)
    private List<Seat> generateSeats(Bus bus) {
        List<Seat> seats = new ArrayList<>();
        int total = bus.getTotalSeats();

        if (bus.getBusType() == BusType.SLEEPER) {
            int lowerCount = (total + 1) / 2;
            int upperCount = total - lowerCount;
            for (int i = 1; i <= lowerCount; i++) {
                seats.add(new Seat("L" + i, SeatDeck.LOWER, bus));
            }
            for (int i = 1; i <= upperCount; i++) {
                seats.add(new Seat("U" + i, SeatDeck.UPPER, bus));
            }
        } else {
            for (int i = 1; i <= total; i++) {
                seats.add(new Seat("S" + i, SeatDeck.LOWER, bus));
            }
        }
        return seats;
    }
}
```

**`RouteService.java` (NEW)**, path: `src/main/java/com/busgo/service/RouteService.java`

```java
package com.busgo.service;

import java.util.List;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.RouteRequest;
import com.busgo.dto.RouteResponse;
import com.busgo.mapper.RouteMapper;
import com.busgo.model.City;
import com.busgo.model.Route;
import com.busgo.repository.CityRepository;
import com.busgo.repository.RouteRepository;

@Service
public class RouteService {

    private final RouteRepository routeRepository;
    private final CityRepository cityRepository;
    private final RouteMapper routeMapper;

    public RouteService(RouteRepository routeRepository,
                        CityRepository cityRepository,
                        RouteMapper routeMapper) {
        this.routeRepository = routeRepository;
        this.cityRepository = cityRepository;
        this.routeMapper = routeMapper;
    }

    // Keeps the session open while the mapper reads the lazy cities
    @Transactional(readOnly = true)
    public List<RouteResponse> getAllRoutes() {
        return routeRepository.findAll()
                .stream()
                .map(routeMapper::toResponse)
                .toList();
    }

    @Transactional
    public RouteResponse createRoute(RouteRequest request) {

        if (request.sourceCityId() == null || request.destinationCityId() == null) {
            throw new IllegalArgumentException("sourceCityId and destinationCityId are required");
        }
        if (request.sourceCityId().equals(request.destinationCityId())) {
            throw new IllegalArgumentException("Source and destination cannot be the same city");
        }
        if (request.distanceKm() <= 0 || request.durationMinutes() <= 0) {
            throw new IllegalArgumentException("distanceKm and durationMinutes must be greater than 0");
        }

        City source = cityRepository.findById(request.sourceCityId())
                .orElseThrow(() -> new IllegalArgumentException(
                        "Source city not found with id " + request.sourceCityId()));

        City destination = cityRepository.findById(request.destinationCityId())
                .orElseThrow(() -> new IllegalArgumentException(
                        "Destination city not found with id " + request.destinationCityId()));

        if (routeRepository.existsBySourceIdAndDestinationId(source.getId(), destination.getId())) {
            throw new IllegalArgumentException(
                    "Route already exists: " + source.getName() + " to " + destination.getName());
        }

        Route route = new Route(source, destination, request.distanceKm(), request.durationMinutes());
        return routeMapper.toResponse(routeRepository.save(route));
    }
}
```

**`TripService.java` (NEW)**, path: `src/main/java/com/busgo/service/TripService.java`

```java
package com.busgo.service;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.TripRequest;
import com.busgo.dto.TripResponse;
import com.busgo.mapper.TripMapper;
import com.busgo.model.Bus;
import com.busgo.model.Route;
import com.busgo.model.Trip;
import com.busgo.repository.BusRepository;
import com.busgo.repository.RouteRepository;
import com.busgo.repository.TripRepository;

@Service
public class TripService {

    private final TripRepository tripRepository;
    private final BusRepository busRepository;
    private final RouteRepository routeRepository;
    private final TripMapper tripMapper;

    public TripService(TripRepository tripRepository,
                       BusRepository busRepository,
                       RouteRepository routeRepository,
                       TripMapper tripMapper) {
        this.tripRepository = tripRepository;
        this.busRepository = busRepository;
        this.routeRepository = routeRepository;
        this.tripMapper = tripMapper;
    }

    @Transactional(readOnly = true)
    public List<TripResponse> getAllTrips() {
        return tripRepository.findAllByOrderByDepartureTimeAsc()
                .stream()
                .map(tripMapper::toResponse)
                .toList();
    }

    @Transactional(readOnly = true)
    public Optional<TripResponse> getTripById(Long id) {
        return tripRepository.findById(id).map(tripMapper::toResponse);
    }

    @Transactional(readOnly = true)
    public List<TripResponse> getTripsOfBus(Long busId) {
        return tripRepository.findByBusIdOrderByDepartureTimeAsc(busId)
                .stream()
                .map(tripMapper::toResponse)
                .toList();
    }

    public boolean busHasTrips(Long busId) {
        return tripRepository.existsByBusId(busId);
    }

    @Transactional
    public TripResponse createTrip(TripRequest request) {

        if (request.busId() == null || request.routeId() == null || request.departureTime() == null) {
            throw new IllegalArgumentException("busId, routeId and departureTime are required");
        }
        if (request.fare() <= 0) {
            throw new IllegalArgumentException("fare must be greater than 0");
        }

        Bus bus = busRepository.findById(request.busId())
                .orElseThrow(() -> new IllegalArgumentException("Bus not found with id " + request.busId()));

        Route route = routeRepository.findById(request.routeId())
                .orElseThrow(() -> new IllegalArgumentException("Route not found with id " + request.routeId()));

        // Business rule: arrival = departure + the route's duration
        LocalDateTime arrival = request.departureTime().plusMinutes(route.getDurationMinutes());

        Trip trip = new Trip(bus, route, request.departureTime(), arrival, request.fare());
        return tripMapper.toResponse(tripRepository.save(trip));
    }
}
```

**`BusService.java` (CHANGED)**, path: `src/main/java/com/busgo/service/BusService.java`

```java
package com.busgo.service;

import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.mapper.BusMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.repository.BusRepository;
import com.busgo.repository.TripRepository;

@Service
public class BusService {

    private final BusRepository busRepository;
    private final TripRepository tripRepository;
    private final BusMapper busMapper;
    private final SeatService seatService;

    public BusService(BusRepository busRepository,
                      TripRepository tripRepository,
                      BusMapper busMapper,
                      SeatService seatService) {
        this.busRepository = busRepository;
        this.tripRepository = tripRepository;
        this.busMapper = busMapper;
        this.seatService = seatService;
    }

    // All buses, with optional filters. A null filter means "do not filter".
    public List<BusResponse> getAllBuses(String operator, Boolean ac, BusType type) {
        return busRepository.findAll()
                .stream()
                .filter(b -> operator == null || operator.isBlank()
                        || (b.getOperatorName() != null
                            && b.getOperatorName().toLowerCase().contains(operator.trim().toLowerCase())))
                .filter(b -> ac == null || b.isAc() == ac)
                .filter(b -> type == null || b.getBusType() == type)
                .map(busMapper::toResponse)
                .toList();
    }

    public Optional<BusResponse> getBusById(Long id) {
        return busRepository.findById(id).map(busMapper::toResponse);
    }

    public boolean busNumberExists(String busNumber) {
        return busNumber != null
                && busRepository.existsByBusNumberIgnoreCase(busNumber.trim());
    }

    // NEW: true if at least one trip uses this bus
    public boolean hasTrips(Long busId) {
        return tripRepository.existsByBusId(busId);
    }

    // CHANGED: saves the bus AND creates its seats. @Transactional = all or nothing:
    // if creating the seats fails, the bus is not saved either.
    @Transactional
    public BusResponse addBus(BusRequest request) {
        Bus saved = busRepository.save(busMapper.toEntity(request));
        seatService.createSeatsFor(saved);
        return busMapper.toResponse(saved);
    }

    // Returns empty if the bus does not exist
    public Optional<BusResponse> updateBus(Long id, BusRequest request) {
        return busRepository.findById(id).map(existing -> {
            busMapper.updateEntity(existing, request);
            Bus saved = busRepository.save(existing);
            return busMapper.toResponse(saved);
        });
    }

    // Deleting a bus also deletes its seats (cascade = ALL on Bus.seats)
    // Returns false if the bus does not exist
    public boolean deleteBus(Long id) {
        if (!busRepository.existsById(id)) {
            return false;
        }
        busRepository.deleteById(id);
        return true;
    }
}
```

**Explanation:**

- **`SeatService.generateSeats`** is a business rule: sleeper buses get `L1..` on the lower deck and `U1..` on the upper deck, and seater buses get `S1..`. For 36 sleeper seats we get 18 + 18.
- **`createRoute` and `createTrip`** check the input and throw `IllegalArgumentException` with a clear message. The controller turns it into a `400`. (**Day 9** replaces this with proper custom exceptions and one global handler.)
- `createTrip` calculates `arrival = departure + route duration`: the client never sends it.
- **`@Transactional(readOnly = true)`** on the read methods keeps the session open so that mappers can read lazy `bus`, `route` and `city` data. **Remove it and see the `LazyInitializationException` in Demo 3.**
- **`BusService.addBus`** is `@Transactional`: the bus and its seats are saved together, or not at all.
- **`deleteBus`** is unchanged. Because of `cascade = ALL`, the seats disappear with the bus. A bus that still has trips cannot be deleted (checked in the controller).

---

### 5.10 The controllers

**`RouteController.java` (NEW)**, path: `src/main/java/com/busgo/controller/RouteController.java`

```java
package com.busgo.controller;

import java.util.List;
import java.util.Map;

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

@RestController
@RequestMapping("/api/routes")
public class RouteController {

    private final RouteService routeService;

    public RouteController(RouteService routeService) {
        this.routeService = routeService;
    }

    // GET /api/routes
    @GetMapping
    public List<RouteResponse> getAllRoutes() {
        return routeService.getAllRoutes();
    }

    // POST /api/routes
    @PostMapping
    public ResponseEntity<?> createRoute(@RequestBody RouteRequest request) {
        try {
            RouteResponse created = routeService.createRoute(request);
            return ResponseEntity.status(HttpStatus.CREATED).body(created);
        } catch (IllegalArgumentException ex) {
            return ResponseEntity.badRequest().body(Map.of("message", ex.getMessage()));
        }
    }
}
```

**`TripController.java` (NEW)**, path: `src/main/java/com/busgo/controller/TripController.java`

```java
package com.busgo.controller;

import java.util.List;
import java.util.Map;
import java.util.Optional;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.busgo.dto.TripRequest;
import com.busgo.dto.TripResponse;
import com.busgo.service.TripService;

@RestController
@RequestMapping("/api/trips")
public class TripController {

    private final TripService tripService;

    public TripController(TripService tripService) {
        this.tripService = tripService;
    }

    // GET /api/trips
    @GetMapping
    public List<TripResponse> getAllTrips() {
        return tripService.getAllTrips();
    }

    // GET /api/trips/1
    @GetMapping("/{id}")
    public ResponseEntity<?> getTripById(@PathVariable("id") Long id) {
        Optional<TripResponse> trip = tripService.getTripById(id);
        if (trip.isPresent()) {
            return ResponseEntity.ok(trip.get());
        }
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("message", "Trip not found with id " + id));
    }

    // POST /api/trips
    @PostMapping
    public ResponseEntity<?> createTrip(@RequestBody TripRequest request) {
        try {
            TripResponse created = tripService.createTrip(request);
            return ResponseEntity.status(HttpStatus.CREATED).body(created);
        } catch (IllegalArgumentException ex) {
            return ResponseEntity.badRequest().body(Map.of("message", ex.getMessage()));
        }
    }
}
```

**`BusController.java` (CHANGED)**, path: `src/main/java/com/busgo/controller/BusController.java`

Make these four edits. Everything else stays as on Day 6.

**Edit 1:** add these imports:

```java
import com.busgo.service.SeatService;
import com.busgo.service.TripService;
```

**Edit 2:** replace the field and the constructor:

```java
    private final BusService busService;
    private final SeatService seatService;
    private final TripService tripService;

    public BusController(BusService busService, SeatService seatService, TripService tripService) {
        this.busService = busService;
        this.seatService = seatService;
        this.tripService = tripService;
    }
```

**Edit 3:** add these two new endpoints (for example below `getBusById`):

```java
    // ---------- SEATS OF A BUS ----------
    // GET /api/buses/1/seats
    @GetMapping("/{id}/seats")
    public ResponseEntity<?> getSeatsOfBus(@PathVariable("id") Long id) {
        if (busService.getBusById(id).isEmpty()) {
            return busNotFound(id);
        }
        return ResponseEntity.ok(seatService.getSeatsOfBus(id));
    }

    // ---------- TRIPS OF A BUS ----------
    // GET /api/buses/1/trips
    @GetMapping("/{id}/trips")
    public ResponseEntity<?> getTripsOfBus(@PathVariable("id") Long id) {
        if (busService.getBusById(id).isEmpty()) {
            return busNotFound(id);
        }
        return ResponseEntity.ok(tripService.getTripsOfBus(id));
    }
```

**Edit 4:** replace the `deleteBus` method:

```java
    // ---------- DELETE ----------
    // DELETE /api/buses/2
    @DeleteMapping("/{id}")
    public ResponseEntity<?> deleteBus(@PathVariable("id") Long id) {

        // A bus with scheduled trips must not be deleted
        if (busService.hasTrips(id)) {
            return ResponseEntity.status(HttpStatus.CONFLICT)
                    .body(Map.of("message", "Bus " + id + " has trips scheduled and cannot be deleted"));
        }

        if (busService.deleteBus(id)) {
            return ResponseEntity.noContent().build();         // 204 No Content
        }
        return busNotFound(id);
    }
```

**Explanation:**

- `/api/buses/{id}/seats` and `/api/buses/{id}/trips` are **nested URLs**: "the seats **of** bus 1". This is the REST way to express a relationship in a URL.
- Both first check that the bus exists (`404` if not).
- The delete rule protects data: the database has a foreign key from `trips` to `buses`, so deleting a bus with trips would fail with a database error. We return a clean `409` instead.

---

### 5.11 `DataInitializer.java` (CHANGED)

**Path:** `src/main/java/com/busgo/config/DataInitializer.java`

```java
package com.busgo.config;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.model.City;
import com.busgo.model.Route;
import com.busgo.model.Trip;
import com.busgo.repository.BusRepository;
import com.busgo.repository.CityRepository;
import com.busgo.repository.RouteRepository;
import com.busgo.repository.TripRepository;
import com.busgo.service.SeatService;

@Component
@Profile("dev")
public class DataInitializer implements CommandLineRunner {

    private static final Logger log = LoggerFactory.getLogger(DataInitializer.class);

    private final CityRepository cityRepository;
    private final BusRepository busRepository;
    private final RouteRepository routeRepository;
    private final TripRepository tripRepository;
    private final SeatService seatService;

    public DataInitializer(CityRepository cityRepository,
                           BusRepository busRepository,
                           RouteRepository routeRepository,
                           TripRepository tripRepository,
                           SeatService seatService) {
        this.cityRepository = cityRepository;
        this.busRepository = busRepository;
        this.routeRepository = routeRepository;
        this.tripRepository = tripRepository;
        this.seatService = seatService;
    }

    // One transaction for all the seed work, so lazy data (route -> city) can be read
    @Override
    @Transactional
    public void run(String... args) {
        seedCities();
        seedBuses();
        seedSeats();
        seedRoutes();
        seedTrips();
    }

    // ---------- Cities (Day 5) ----------
    private void seedCities() {
        if (cityRepository.count() > 0) {
            return;
        }
        cityRepository.saveAll(List.of(
                new City("Hyderabad", "Telangana", true),
                new City("Bangalore", "Karnataka", true),
                new City("Chennai", "Tamil Nadu", true),
                new City("Mumbai", "Maharashtra", true),
                new City("Pune", "Maharashtra", true),
                new City("Delhi", "Delhi", true),
                new City("Kolkata", "West Bengal", false),
                new City("Vijayawada", "Andhra Pradesh", false),
                new City("Visakhapatnam", "Andhra Pradesh", false),
                new City("Goa", "Goa", false)
        ));
        log.info("Sample cities inserted");
    }

    // ---------- Buses (Day 5) ----------
    private void seedBuses() {
        if (busRepository.count() > 0) {
            return;
        }
        busRepository.saveAll(List.of(
                new Bus("TS09AB1234", "VRL Travels",    BusType.SLEEPER, true,  36, 1200.0),
                new Bus("KA01CD5678", "SRS Travels",    BusType.SEATER,  false, 40,  650.0),
                new Bus("AP39EF9012", "Orange Tours",   BusType.SLEEPER, true,  30, 1500.0),
                new Bus("TS08GH3456", "Kaveri Travels", BusType.SEATER,  true,  45,  900.0),
                new Bus("TN07IJ7890", "KPN Travels",    BusType.SLEEPER, false, 32, 1100.0),
                new Bus("MH12KL2345", "Neeta Travels",  BusType.SEATER,  true,  40, 1000.0)
        ));
        log.info("Sample buses inserted");
    }

    // ---------- Seats (Day 7): also fills buses that already existed ----------
    private void seedSeats() {
        for (Bus bus : busRepository.findAll()) {
            if (!seatService.hasSeats(bus.getId())) {
                seatService.createSeatsFor(bus);
                log.info("Seats created for bus {}", bus.getBusNumber());
            }
        }
    }

    // ---------- Routes (Day 7) ----------
    private void seedRoutes() {
        if (routeRepository.count() > 0) {
            return;
        }
        Map<String, City> cities = cityRepository.findAll()
                .stream()
                .collect(Collectors.toMap(City::getName, city -> city));

        addRoute(cities, "Hyderabad", "Bangalore", 570, 600);
        addRoute(cities, "Bangalore", "Hyderabad", 570, 600);
        addRoute(cities, "Hyderabad", "Chennai", 630, 660);
        addRoute(cities, "Hyderabad", "Vijayawada", 275, 300);
        addRoute(cities, "Chennai", "Bangalore", 350, 360);
        addRoute(cities, "Mumbai", "Pune", 150, 180);
        log.info("Sample routes inserted: {}", routeRepository.count());
    }

    private void addRoute(Map<String, City> cities, String from, String to, int km, int minutes) {
        City source = cities.get(from);
        City destination = cities.get(to);
        if (source != null && destination != null) {
            routeRepository.save(new Route(source, destination, km, minutes));
        }
    }

    // ---------- Trips (Day 7): dates are relative to today ----------
    private void seedTrips() {
        if (tripRepository.count() > 0) {
            return;
        }
        Map<String, Bus> buses = busRepository.findAll()
                .stream()
                .collect(Collectors.toMap(Bus::getBusNumber, bus -> bus));

        Map<String, Route> routes = routeRepository.findAll()
                .stream()
                .collect(Collectors.toMap(
                        r -> r.getSource().getName() + "-" + r.getDestination().getName(),
                        r -> r));

        LocalDate tomorrow = LocalDate.now().plusDays(1);
        LocalDate dayAfter = LocalDate.now().plusDays(2);

        addTrip(buses, routes, "TS09AB1234", "Hyderabad-Bangalore", tomorrow.atTime(21, 0), 1200.0);
        addTrip(buses, routes, "KA01CD5678", "Hyderabad-Bangalore", tomorrow.atTime(22, 30), 650.0);
        addTrip(buses, routes, "AP39EF9012", "Hyderabad-Bangalore", tomorrow.atTime(20, 0), 1500.0);
        addTrip(buses, routes, "TS08GH3456", "Bangalore-Hyderabad", tomorrow.atTime(21, 30), 900.0);
        addTrip(buses, routes, "TN07IJ7890", "Hyderabad-Chennai", tomorrow.atTime(19, 0), 1100.0);
        addTrip(buses, routes, "MH12KL2345", "Mumbai-Pune", dayAfter.atTime(7, 0), 400.0);
        addTrip(buses, routes, "TS09AB1234", "Bangalore-Hyderabad", dayAfter.atTime(21, 0), 1250.0);
        log.info("Sample trips inserted: {}", tripRepository.count());
    }

    private void addTrip(Map<String, Bus> buses, Map<String, Route> routes,
                         String busNumber, String routeKey, LocalDateTime departure, double fare) {
        Bus bus = buses.get(busNumber);
        Route route = routes.get(routeKey);
        if (bus == null || route == null) {
            return;   // skip if you deleted that bus or city during earlier tests
        }
        LocalDateTime arrival = departure.plusMinutes(route.getDurationMinutes());
        tripRepository.save(new Trip(bus, route, departure, arrival, fare));
    }
}
```

**Explanation:**

- The work is split into small private methods (`seedCities`, `seedBuses`, ...). Each one runs only when its table is empty, so restarts never create duplicates.
- **`seedSeats`** loops over **all** buses and creates seats for any bus that has none. It therefore fixes the buses you created on Days 4 to 6.
- `run` is `@Transactional`, because `seedTrips` reads `route.getSource().getName()` (lazy data).
- Trip dates use `LocalDate.now()`, so the data is always "tomorrow" and "the day after", whatever day the class runs.
- A trip is skipped if its bus (or city) was deleted during earlier tests. The code uses bus numbers, not ids.
- Still `@Profile("dev")`: production never gets sample data.

---

### 5.12 `trips.html` (NEW) and `index.html` (CHANGED)

**Path:** `src/main/resources/static/trips.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Trips</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
        body { background: #f4f6f9; }
        header { background: #d84e55; color: white; padding: 18px 40px;
                 display: flex; justify-content: space-between; align-items: center; }
        header a { color: white; text-decoration: none; font-size: 14px; border: 1px solid white;
                   padding: 6px 14px; border-radius: 6px; }
        main { max-width: 1050px; margin: 30px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 22px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 25px; }
        .card h2 { margin-bottom: 14px; color: #333; font-size: 18px; }
        table { width: 100%; border-collapse: collapse; font-size: 14px; }
        th, td { padding: 10px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #fafafa; color: #555; }
        .route { font-weight: bold; color: #333; }
        .small { color: #777; font-size: 12px; }
        button { background: #d84e55; color: white; border: none; padding: 6px 12px;
                 border-radius: 6px; cursor: pointer; font-size: 13px; }
        button:hover { background: #b83c43; }
        .deck-title { margin: 15px 0 8px; font-weight: bold; color: #555; font-size: 14px; }
        .deck { display: grid; grid-template-columns: repeat(6, 1fr); gap: 8px; max-width: 520px; }
        .seat { border: 1px solid #2e9e4f; color: #2e9e4f; background: #f3fbf5;
                border-radius: 6px; padding: 8px 0; text-align: center; font-size: 12px; }
        #seatCard { display: none; }
    </style>
</head>
<body>
    <header>
        <h2>&#128652; BusGo | Trips</h2>
        <a href="/">&larr; Home</a>
    </header>

    <main>
        <div class="card">
            <h2>Upcoming trips</h2>
            <table>
                <thead>
                    <tr><th>Route</th><th>Bus</th><th>Departure</th><th>Arrival</th>
                        <th>Duration</th><th>Fare</th><th>Seats</th></tr>
                </thead>
                <tbody id="tripTable"></tbody>
            </table>
        </div>

        <div class="card" id="seatCard">
            <h2 id="seatTitle">Seat map</h2>
            <div id="seatMap"></div>
        </div>
    </main>

    <script>
        let trips = [];

        function esc(text) {
            const d = document.createElement("div");
            d.textContent = text == null ? "" : text;
            return d.innerHTML;
        }

        // "2026-12-02T21:00:00" -> "02 Dec, 09:00 pm"
        function formatTime(iso) {
            return new Date(iso).toLocaleString("en-IN",
                { day: "2-digit", month: "short", hour: "2-digit", minute: "2-digit" });
        }

        function loadTrips() {
            fetch("/api/trips")
                .then(r => r.json())
                .then(data => {
                    trips = data;
                    const body = document.getElementById("tripTable");
                    body.innerHTML = "";
                    if (trips.length === 0) {
                        body.innerHTML = "<tr><td colspan='7'>No trips found</td></tr>";
                        return;
                    }
                    trips.forEach(t => {
                        body.innerHTML += `
                            <tr>
                                <td class="route">${esc(t.source)} &rarr; ${esc(t.destination)}</td>
                                <td>${esc(t.operatorName)}<br><span class="small">${esc(t.busCategory)} | ${esc(t.busNumber)}</span></td>
                                <td>${formatTime(t.departureTime)}</td>
                                <td>${formatTime(t.arrivalTime)}</td>
                                <td>${esc(t.duration)}</td>
                                <td>&#8377;${t.fare}</td>
                                <td><button onclick="showSeats(${t.id})">View ${t.totalSeats} seats</button></td>
                            </tr>`;
                    });
                })
                .catch(() => alert("Could not load trips. Is the server running?"));
        }

        // GET /api/buses/{busId}/seats  and draw the lower and upper deck
        function showSeats(tripId) {
            const trip = trips.find(t => t.id === tripId);
            fetch("/api/buses/" + trip.busId + "/seats")
                .then(r => r.json())
                .then(seats => {
                    const lower = seats.filter(s => s.deck === "LOWER");
                    const upper = seats.filter(s => s.deck === "UPPER");

                    let html = `<div class="deck-title">Lower deck (${lower.length} seats)</div>
                                <div class="deck">${lower.map(s => `<div class="seat">${esc(s.seatNumber)}</div>`).join("")}</div>`;
                    if (upper.length > 0) {
                        html += `<div class="deck-title">Upper deck (${upper.length} seats)</div>
                                 <div class="deck">${upper.map(s => `<div class="seat">${esc(s.seatNumber)}</div>`).join("")}</div>`;
                    }

                    document.getElementById("seatTitle").textContent =
                        trip.operatorName + " (" + trip.busCategory + ") - " + trip.source + " to " + trip.destination;
                    document.getElementById("seatMap").innerHTML = html;
                    document.getElementById("seatCard").style.display = "block";
                    document.getElementById("seatCard").scrollIntoView({ behavior: "smooth" });
                });
        }

        loadTrips();
    </script>
</body>
</html>
```

**Explanation:**

- The page makes **two API calls**: `/api/trips` for the table, and `/api/buses/{busId}/seats` when you click **View seats**.
- Seats are grouped by `deck` into **lower** and **upper** blocks. This is the first version of the RedBus-style seat map. We make seats clickable and mark booked ones on Days 10 and 14.

**Path:** `src/main/resources/static/index.html` (CHANGED)

Add this card in `<main>`, just before the API Tester card:

```html
<!-- Day 7: link to Trips -->
<div class="card">
    <h2>Trips and Seat Map</h2>
    <p>See all upcoming trips with route, timing, fare and the seat layout of each bus.</p>
    <br>
    <a href="/trips.html"><button>Open Trips</button></a>
</div>
```

Add these two buttons to the API Tester card:

```html
<button onclick="callApi('/api/routes', 'json')">/api/routes</button>
<button onclick="callApi('/api/trips', 'json')">/api/trips</button>
```

---

### 5.13 `application.properties` (CHANGED, one line)

```properties
busgo.app.version=0.0.7
```

---

## 6. How to Run and Test

### 6.1 Run the app

Make sure MySQL is running, then run (or let DevTools restart) the app. Console:

```
Hibernate: create table routes (...)
Hibernate: create table seats (...)
Hibernate: create table trips (...)
Hibernate: alter table routes add constraint ... foreign key (source_id) references cities (id)
Hibernate: alter table seats add constraint ... foreign key (bus_id) references buses (id)
Hibernate: alter table trips add constraint ... foreign key (bus_id) references buses (id)
Seats created for bus TS09AB1234
...
Sample routes inserted: 6
Sample trips inserted: 7
```

(The exact SQL text may differ slightly.) `alter table ... add constraint ... foreign key` is Hibernate creating the **foreign keys** from our `@ManyToOne` annotations.

### 6.2 Check MySQL Workbench

```sql
USE busgo_db;
SHOW TABLES;                      -- now includes routes, seats, trips
SHOW CREATE TABLE trips;          -- see the FOREIGN KEY lines for bus_id and route_id
SELECT COUNT(*) FROM seats;       -- 36 + 40 + 30 + 45 + 32 + 40 = 223 (fewer if you deleted a bus)
SELECT * FROM routes;             -- 6 rows with source_id and destination_id
SELECT * FROM trips;              -- 7 rows with bus_id and route_id
```

Now run the **join query**. It is the SQL equivalent of what our `TripMapper` and API do:

```sql
SELECT t.id, b.bus_number, b.operator_name,
       c1.name AS source, c2.name AS destination,
       t.departure_time, t.arrival_time, t.fare
FROM trips t
JOIN buses b   ON t.bus_id = b.id
JOIN routes r  ON t.route_id = r.id
JOIN cities c1 ON r.source_id = c1.id
JOIN cities c2 ON r.destination_id = c2.id
ORDER BY t.departure_time;
```

> Show students: **the API returns the same data as this 4-table join, and we wrote no join.** That is what `@ManyToOne` gives us.

### 6.3 Test in Postman

> Ids in your database may differ, because earlier tests added or deleted rows. Use `GET /api/buses` and `GET /api/routes` to find the real ids.

**1. `GET /api/routes`**: status **200**, six routes:

```json
[
    {
        "id": 1,
        "source": "Hyderabad",
        "destination": "Bangalore",
        "routeName": "Hyderabad to Bangalore",
        "distanceKm": 570,
        "durationMinutes": 600,
        "durationText": "10h 00m"
    }
]
```

**2. `GET /api/trips`**: seven trips, **earliest first**.

**3. `GET /api/trips/1`**:

```json
{
    "id": 1,
    "busId": 1,
    "busNumber": "TS09AB1234",
    "operatorName": "VRL Travels",
    "busCategory": "AC Sleeper",
    "source": "Hyderabad",
    "destination": "Bangalore",
    "departureTime": "2026-12-02T21:00:00",
    "arrivalTime": "2026-12-03T07:00:00",
    "duration": "10h 00m",
    "fare": 1200.0,
    "totalSeats": 36
}
```

(Your dates will be the day after you first ran it.) This one JSON combines **three tables** (trip, bus, route + cities).

**4. `GET /api/buses/1/seats`**: **36 seats**, 18 lower and 18 upper:

```json
[
    { "id": 1, "seatNumber": "L1", "deck": "LOWER" },
    { "id": 2, "seatNumber": "L2", "deck": "LOWER" },
    ...
    { "id": 19, "seatNumber": "U1", "deck": "UPPER" }
]
```

**5. `GET /api/buses/1/trips`**: the **two** trips of this bus.

**6. `POST /api/routes`**: create a route (city ids from `GET /api/cities`, for example Hyderabad = 1, Pune = 5):

```json
{
    "sourceCityId": 1,
    "destinationCityId": 5,
    "distanceKm": 560,
    "durationMinutes": 600
}
```

Response: **201 Created** with the new route.

**7. `POST /api/trips`**: create a trip:

```json
{
    "busId": 1,
    "routeId": 1,
    "departureTime": "2026-12-10T18:00:00",
    "fare": 1100.0
}
```

Response **201 Created**, and `"arrivalTime": "2026-12-11T04:00:00"` was **calculated by the server** (departure + 10 hours).

**8. A new bus gets its seats automatically.** `POST /api/buses`:

```json
{
    "busNumber": "TS10MN4321",
    "operatorName": "Morning Star Travels",
    "busType": "SLEEPER",
    "ac": true,
    "totalSeats": 24,
    "pricePerSeat": 1350.0
}
```

Note the new `id`, then `GET /api/buses/{id}/seats` returns **24 seats** (12 + 12).

**9. Error cases**

| Request | Response |
|---|---|
| `POST /api/routes` with the same source and destination | **400** `Source and destination cannot be the same city` |
| `POST /api/routes` with an existing route | **400** `Route already exists: Hyderabad to Bangalore` |
| `POST /api/routes` with `"sourceCityId": 999` | **400** `Source city not found with id 999` |
| `POST /api/trips` with `"busId": 999` | **400** `Bus not found with id 999` |
| `POST /api/trips` with `"departureTime": "tomorrow"` | **400** (JSON parse error: use `2026-12-10T18:00:00`) |
| `GET /api/buses/999/seats` | **404** `Bus not found with id 999` |
| `GET /api/trips/999` | **404** `Trip not found with id 999` |
| `DELETE /api/buses/1` (has trips) | **409** `Bus 1 has trips scheduled and cannot be deleted` |
| `DELETE /api/buses/{new bus id}` (no trips) | **204 No Content**, and its seats are deleted too |

### 6.4 Test in the browser

Open `http://localhost:8080/trips.html`:

- The table shows the 7 trips with route, bus category, departure, arrival, duration and fare
- Click **View 36 seats** for the VRL bus: a lower-deck block (L1 to L18) and an upper-deck block (U1 to U18) appear
- Click **View 40 seats** for a seater bus: one block with S1 to S40

---

## 7. Live Demos for the Class

### Demo 1: Foreign keys in Workbench

1. Run `SHOW CREATE TABLE seats;` and point at the line `CONSTRAINT ... FOREIGN KEY (bus_id) REFERENCES buses (id)`.
2. Try to break it: `INSERT INTO seats (seat_number, deck, bus_id) VALUES ('X1', 'LOWER', 9999);` fails because bus 9999 does not exist.
3. Say: *"JPA did not invent anything. `@ManyToOne` + `@JoinColumn` simply generate this foreign key for us."*

### Demo 2: The N + 1 problem

1. Make sure `spring.jpa.show-sql=true` (it is in dev).
2. Call `GET /api/trips` and scroll the console. Count the `select` lines:
   - 1 query for the trips
   - then more small queries for each bus, route and city (**one per distinct item**)
3. Ask: *"With 7 trips we saw about 15 queries. What about 1000 trips?"*
4. Say: this is the **N + 1 problem**, and **Day 8** fixes it with `JOIN FETCH` (one query).

### Demo 3: `LazyInitializationException`

1. In `TripService`, comment out `@Transactional(readOnly = true)` above `getAllTrips`. Save.
2. Call `GET /api/trips`. The response is **500**, and the console shows:

```
org.hibernate.LazyInitializationException: could not initialize proxy [com.busgo.model.Bus#1] - no Session
```

3. Explain: the repository call finished and closed the session, and then the mapper asked for the lazy bus.
4. Put the annotation back.

### Demo 4: Cascade delete

1. `POST /api/buses` to create a bus with 24 seats, and note its id (say 8).
2. Workbench: `SELECT COUNT(*) FROM seats WHERE bus_id = 8;` returns 24.
3. `DELETE /api/buses/8` returns 204.
4. Again: `SELECT COUNT(*) FROM seats WHERE bus_id = 8;` returns **0**. We never wrote a delete for seats: `cascade = ALL` did it.
5. Then try `DELETE /api/buses/1` (which has trips): **409**. Explain the difference: seats belong to the bus (cascade), but trips are **separate records** that point at the bus.

### Demo 5: Remove `seat.setBus` (the owning side)

1. In `SeatService.generateSeats`, imagine passing `null` instead of `bus` (just talk through it, or try it).
2. Result: `Column 'bus_id' cannot be null`. The **owning side** writes the foreign key.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `LazyInitializationException: could not initialize proxy ... no Session` | Lazy field read after the session closed | Put `@Transactional(readOnly = true)` on the service method (or use a fetch join, Day 8) |
| `mappedBy reference an unknown target entity property: Seat.bus` | `mappedBy` value does not match the field name in the other class | `mappedBy = "bus"` must equal the **field name** `bus` in `Seat` |
| `Column 'bus_id' cannot be null` / `not-null property references a null` | The owning side (`seat.setBus(bus)`) was not set | Always set the `@ManyToOne` field |
| `object references an unsaved transient instance` | You referenced an entity that was never saved (it has no id) | Save the parent first, or load it from the repository |
| `Cannot delete or update a parent row: a foreign key constraint fails` | Deleting a row that other rows still point to | Delete or move the children first. Our controller returns `409` for buses with trips. |
| `Duplicate entry '...' for key ...` | A unique constraint (route direction, seat number in a bus) was violated | Use different values |
| `Unable to create unique key constraint ... column not found` | The names in `@UniqueConstraint(columnNames)` do not match real column names | Give the columns explicit names (`@Column(name = "seat_number")`, `@JoinColumn(name = "bus_id")`) |
| `No property 'busId' found for type 'Trip'` | Wrong field name in a derived query method | Use `findByBusId` only when `Trip` has a field `bus` with an `id`. Names must match. |
| `JSON parse error: Cannot deserialize value of type LocalDateTime` | Date text in the wrong format | Use `2026-12-10T18:00:00` (ISO format with `T`) |
| No trips or routes appear after the restart | The tables already had rows, or the bus and city names changed | Check `SELECT COUNT(*) FROM trips;`. The seed runs only on empty tables. |
| `PUT /api/buses/1` with `totalSeats` changed, but the seats stay the same | We create seats only when a bus is created | Expected today. Seat-layout changes are a homework question. |
| `StackOverflowError` / endless JSON | An entity with a two-way link was returned from a controller | Never return entities. Use DTOs (Day 6). |
| `Table '...seats' doesn't exist` (prod) | `ddl-auto=validate` and the tables were never created | Run in dev with `update` first |

---

## 9. Recap

- A **foreign key** in the database becomes a **field in the entity**: `@ManyToOne` for the "many" side and `@OneToMany(mappedBy = ...)` for the "one" side.
- The **`@ManyToOne` side is the owner**. It has `@JoinColumn`, and **you must set it** to save the relationship.
- **Unidirectional** relationships are simpler. Use bidirectional only when you need it (`Bus ↔ Seat`).
- Use **`FetchType.LAZY`** and load data only when needed.
- Lazy data needs an **open session**. With `open-in-view=false`, use `@Transactional(readOnly = true)` in the service when mapping.
- **Cascade** (`ALL`, `REMOVE`) only for children that cannot exist without the parent (`Bus → Seat`), never for `Trip → Bus`.
- **Requests carry ids, responses carry readable values.** DTOs stop endless JSON loops.
- `findByBusId...` derived methods navigate relationships by **name**.
- **N + 1** is the cost of lazy loading many items. It is fixed with join queries on Day 8.
- BusGo now has its core model: **City → Route → Trip ← Bus → Seat**, and trips with route, timing, fare and seats are visible in the API and the browser.

---

## 10. Interview Questions

1. Explain `@OneToMany`, `@ManyToOne`, `@OneToOne` and `@ManyToMany` with one example each.
2. What is the owning side of a relationship? What does `mappedBy` do?
3. What is the difference between a unidirectional and a bidirectional relationship?
4. What is the default fetch type for `@ManyToOne` and for `@OneToMany`? Which do you recommend?
5. What is `LazyInitializationException`? How do you fix it?
6. What is the N + 1 problem? How can it be solved?
7. What is `cascade`? What is the difference between `CascadeType.PERSIST` and `CascadeType.REMOVE`? When should you NOT use cascade?
8. What does `orphanRemoval = true` do?
9. What does `@JoinColumn` do? What happens if you do not write it?
10. Why do we not return entities with relationships from a controller?
11. How does Spring Data JPA understand `findByBusIdOrderByDepartureTimeAsc`?
12. What does `@Transactional(readOnly = true)` do? Why did we need it today?
13. Why does `Route` have two `@ManyToOne` fields pointing to `City`?
14. Why is `fare` stored in `Trip` and not only in `Bus`?

---

## 11. Homework

1. **Overlap rule:** in `TripService.createTrip`, refuse a trip if the **same bus** already has a trip whose time overlaps (return a `400` message). Hint: add a repository method that finds a bus's trips and compare times.
2. **More endpoints:** add `GET /api/routes/{id}` and `GET /api/routes/{id}/trips` (trips of one route). Return `404` for an unknown route.
3. **SQL practice:** in Workbench, write queries for: (a) all trips from Hyderabad, (b) the number of trips per bus, (c) buses that have no trips. Save them as a `.sql` file. (They prepare you for Day 8 and Day 18.)
4. **Eager vs lazy:** change `Trip.bus` to `FetchType.EAGER`, restart, call `GET /api/trips`, and compare the console SQL with the lazy version. Write down what you notice. Then change it back.
5. **`@ManyToMany`:** if you built the `Amenity` entity as Day 5 homework, connect it to `Bus` with `@ManyToMany` and a join table `bus_amenities`. Add `amenities` (a list of names) to `BusResponse`. Check the join table in Workbench.
6. **Seat layout rule:** make `PUT /api/buses/{id}` refuse a change of `totalSeats` or `busType` once the bus has seats, with a clear `400` message.
7. Draw the full **ER diagram** (tables, PK, FK, and the 1-to-many lines) in your notebook, and mark the owning side of every relationship.
8. **Challenge:** replace `operatorName` in `Bus` with an **`Operator`** entity (`id`, `name`, `phone`) and a `@ManyToOne` from `Bus` to `Operator`. Keep `operatorName` in the API response so the frontend does not break.
