# Day 8: Derived Queries, `@Query`, Pagination, Sorting and Bus Search

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, MySQL Workbench | **Builds on:** Day 7 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Write **derived query methods** (Spring writes the SQL from the method name)
- Write custom queries with **`@Query` (JPQL)**, including optional filters
- Use **sorting** and **pagination** (`Sort`, `Pageable`, `Page`)
- **Fix the N+1 problem** from Day 7 using `@EntityGraph` and `join fetch`
- Build the heart of BusGo: **Bus Search** (Hyderabad → Bangalore on a date, filter AC/Non-AC and Sleeper/Seater, sort by price or departure, with pages)
- Switch on the **Search button** on the home page and see a RedBus-style results page

### Output students will see

| What | Output |
|---|---|
| `GET /api/trips/search?from=Hyderabad&to=Bangalore&date=...` | Paged JSON of matching trips |
| Add `&ac=true&type=SLEEPER&sortBy=price&order=desc` | Filtered and sorted results |
| Add `&page=1&size=2` | Second page, with `totalElements` and `totalPages` |
| `GET /api/buses/paged?page=0&size=2&sortBy=pricePerSeat&order=desc` | The two most expensive buses, 3 pages in total |
| `GET /api/buses/cheapest`, `/price-range`, `/stats` | Results of derived queries |
| `GET /api/trips` in the console | **1 SQL query instead of about 20** (N+1 fixed) |
| `http://localhost:8080/` → pick cities and date → **Search Buses** | Opens `search.html` with RedBus-style result cards, filters, sorting and paging |

---

## 2. Concept Explanation

### 2.1 Why `findAll()` is not enough

A real customer never wants "all trips". They ask:

> "Hyderabad to Bangalore, on 3rd December, **AC only**, **sleeper**, **cheapest first**, show me **5 at a time**."

That needs **filtering, sorting and paging done by the database**, not by loading everything into Java and filtering with streams (which is what our Day 4 code did).

### 2.2 Derived queries (query from the method name)

Spring Data reads the **method name** and writes the SQL. We have already used a few. The grammar:

```
findBy  +  Property  +  Keyword  +  And/Or  +  OrderBy...
```

| Keyword | Example method | SQL idea |
|---|---|---|
| `findBy` | `findByBusNumber(String n)` | `where bus_number = ?` |
| `And` / `Or` | `findByAcAndBusType(boolean ac, BusType t)` | `where ac = ? and bus_type = ?` |
| `IgnoreCase` | `findByOperatorNameIgnoreCase(String s)` | `where upper(operator_name) = upper(?)` |
| `Containing` | `findByOperatorNameContaining(String s)` | `where operator_name like %?%` |
| `StartingWith` | `findByNameStartingWith(String s)` | `where name like ?%` |
| `Between` | `findByPricePerSeatBetween(double a, double b)` | `where price_per_seat between ? and ?` |
| `GreaterThan` / `LessThanEqual` | `findByTotalSeatsGreaterThan(int n)` | `where total_seats > ?` |
| `In` | `findByBusTypeIn(List<BusType> types)` | `where bus_type in (...)` |
| `True` / `False` | `findByAcTrue()` | `where ac = true` |
| `IsNull` | `findByInternalNotesIsNull()` | `where internal_notes is null` |
| `OrderBy...Asc/Desc` | `findByAcTrueOrderByPricePerSeatDesc()` | `... order by price_per_seat desc` |
| `Top` / `First` | `findTop3ByOrderByPricePerSeatAsc()` | `... order by price_per_seat limit 3` |
| `countBy` | `countByBusType(BusType t)` | `select count(*) ... where bus_type = ?` |
| `existsBy` | `existsByBusNumberIgnoreCase(String n)` | `select ... limit 1` |
| `deleteBy` | `deleteByBusNumber(String n)` | `delete ... where bus_number = ?` |

**Rules:**

- Property names must **exactly match the Java field names** (`pricePerSeat`, not `price`). A typo makes the **application fail at startup**, which is good: we find the mistake immediately.
- It can walk through relationships: `findByBusId`, `findBySourceName`.
- It is perfect for **simple** queries. When the method name becomes a sentence (`findByAcAndBusTypeAndPricePerSeatBetweenAndOperatorNameContainingIgnoreCase...`), switch to `@Query`.

### 2.3 `@Query` and JPQL

JPQL (Java Persistence Query Language) looks like SQL, but it uses **entity class names and field names**, not table and column names.

| SQL (tables and columns) | JPQL (entities and fields) |
|---|---|
| `select * from buses where price_per_seat > 1000` | `select b from Bus b where b.pricePerSeat > 1000` |
| `... from trips t join buses b on t.bus_id = b.id` | `... from Trip t join t.bus b` (the join follows the **field**, no `on` clause needed) |

```java
@Query("select b from Bus b where b.ac = :ac and b.busType = :type")
List<Bus> findAcBuses(@Param("ac") boolean ac, @Param("type") BusType type);
```

- `:ac` is a **named parameter**, filled by the method parameter with `@Param("ac")`. This is safe against **SQL injection** (always use parameters, never string concatenation).
- JPQL works on any database. If you really need raw SQL, use `@Query(value = "...", nativeQuery = true)` (we use it rarely).
- Java **text blocks** (`"""..."""`, Java 15+) make long queries readable.

### 2.3.1 The "optional filter" pattern

Customers may or may not choose AC or bus type. We write each condition as "**the parameter is null, OR it matches**":

```
and (:ac is null or b.ac = :ac)
and (:type is null or b.busType = :type)
```

If the client does not send `ac`, the parameter is `null`, the first half is true, and that filter is ignored. One query handles every combination.

### 2.4 Sorting

```java
Sort sort = Sort.by(Sort.Direction.DESC, "fare");
Sort multi = Sort.by(Sort.Direction.ASC, "departureTime").and(Sort.by("id"));
```

- Sort by **Java field names** (`fare`), not column names.
- A repository method can simply take a `Sort` (or a `Pageable`) as its **last parameter**, and Spring adds the `order by`.
- Always add a **tie-breaker** like `id`. If many trips have the same fare, MySQL may return them in a different order on each page, and customers would see duplicates or missing rows between pages.

### 2.5 Pagination

Never return 10,000 rows in one response. Return **one page at a time**.

```java
Pageable pageable = PageRequest.of(0, 5, Sort.by("fare"));   // page index 0, 5 rows per page
```

- **Page numbers start at 0**, not 1.
- Spring runs SQL with `limit` and `offset` for us:
  `select ... order by fare limit 5 offset 10` is page 2 with 5 per page.

| Return type | What you get | Extra queries |
|---|---|---|
| `List<T>` | Just the rows | None |
| `Slice<T>` | Rows + "is there a next page?" | None (it fetches one extra row) |
| `Page<T>` | Rows + `totalElements` + `totalPages` | **One extra `select count(*)`** |

A `Page` knows: `getContent()`, `getNumber()` (page index), `getSize()`, `getTotalElements()`, `getTotalPages()`, `isFirst()`, `isLast()`.

> `totalPages = ceil(totalElements / size)`. For 6 buses and size 2: 3 pages.

### 2.5.1 Do not return Spring's `Page` to the client

Spring's `Page` object has internal structure that can change between versions. So we use our own **DTO** (Day 6 idea again):

```json
{
  "content": [ ... ],
  "page": 0,
  "size": 5,
  "totalElements": 12,
  "totalPages": 3,
  "first": true,
  "last": false
}
```

We write it once as a **generic record**: `PageResponse<T>`. It works for buses, trips, and everything we build later.

### 2.6 Protect the API: whitelist the sort field and cap the page size

The client sends `sortBy=...`. If we passed it directly to `Sort.by(...)`:

- an unknown name crashes with a **500 error**
- on a User table, a client could sort by `password` and learn information from the order

So we **map allowed names to real fields** and reject everything else with **400**. We also limit `size` to a maximum (50) so nobody asks for a million rows.

### 2.7 Fixing the N+1 problem (promised on Day 7)

On Day 7 we saw `GET /api/trips` run about 20 queries. Two solutions:

**1. `join fetch` in JPQL**: "load the related objects in the same query."

```java
@Query("select t from Trip t join fetch t.bus join fetch t.route r join fetch r.source join fetch r.destination")
```

**2. `@EntityGraph`**: the same idea, but we keep the method (even derived or built-in ones) and just list what to load:

```java
@EntityGraph(attributePaths = {"bus", "route", "route.source", "route.destination"})
List<Trip> findAll();
```

Both produce **one SQL query with joins**.

> **Rule:** fetching **to-one** relationships (`bus`, `route`, `source`) together with paging is safe. Fetching a **collection** (like `bus.seats`) with paging makes Hibernate page **in memory** (it warns `firstResult/maxResults specified with collection fetch`). We never do that.

> **With `join fetch` and `Page`, we must write the `countQuery` ourselves.** A count query cannot contain `fetch`.

### 2.8 Dates: searching "on a day"

The client sends `date=2026-12-03` (a `LocalDate`). Trips store a date **and time**. So we search the **range** from midnight to the next midnight:

```
departureTime >= 2026-12-03 00:00:00   and   departureTime < 2026-12-04 00:00:00
```

Using `< next day` (instead of `<= 23:59:59`) never misses a trip at 23:59:30.

Spring needs a hint to read a `LocalDate` from the URL:

```java
@RequestParam("date") @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date
```

### 2.9 The search API design

`GET /api/trips/search`

| Parameter | Required? | Example | Meaning |
|---|---|---|---|
| `from` | Yes | `Hyderabad` | Source city name (ignore case) |
| `to` | Yes | `Bangalore` | Destination city name |
| `date` | Yes | `2026-12-03` | Travel date (`yyyy-MM-dd`) |
| `ac` | No | `true` | AC / Non-AC filter |
| `type` | No | `SLEEPER` | `SEATER` or `SLEEPER` |
| `sortBy` | No (`departure`) | `price` | `price`, `departure` or `arrival` |
| `order` | No (`asc`) | `desc` | `asc` or `desc` |
| `page` | No (`0`) | `1` | Page index (starts at 0) |
| `size` | No (`10`) | `5` | Rows per page (1 to 50) |

`/api/trips/search` and `/api/trips/{id}` do not clash: **Spring prefers the fixed word `search` over the variable `{id}`.**

---

## 3. Step-by-Step

1. **Make sure sample trips exist for the coming days.** The sample data creates trips for **3 days**, starting the day it was first created. Check in Workbench: `SELECT DISTINCT DATE(departure_time) FROM trips;`. If the dates are over, refresh them: `DELETE FROM trips;` and restart the app (it recreates trips for the next 3 days).
2. Create the generic `PageResponse` DTO and the `PagingUtils` helper.
3. Update the three repositories (`BusRepository`, `TripRepository`; `CityRepository` is unchanged).
4. Update `BusService`, add `searchTrips` to `TripService`.
5. Add the new endpoints to `BusController` and `TripController`.
6. Update `application.properties` (version).
7. Create `search.html` and make the small edits to `index.html`.
8. Run, test in Postman, watch the SQL in the console.

---

## 4. Project Structure (after Day 8)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 7.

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
    │   │           │   ├── BusController.java              [CHANGED]  + paged, cheapest, price-range, stats
    │   │           │   ├── RouteController.java
    │   │           │   └── TripController.java             [CHANGED]  + /trips/search
    │   │           ├── dto
    │   │           │   ├── BusRequest.java
    │   │           │   ├── BusResponse.java
    │   │           │   ├── RouteRequest.java
    │   │           │   ├── RouteResponse.java
    │   │           │   ├── TripRequest.java
    │   │           │   ├── TripResponse.java
    │   │           │   ├── SeatResponse.java
    │   │           │   └── PageResponse.java               [NEW]  generic page wrapper
    │   │           ├── mapper
    │   │           │   ├── BusMapper.java
    │   │           │   ├── RouteMapper.java
    │   │           │   └── TripMapper.java
    │   │           ├── service
    │   │           │   ├── CityService.java
    │   │           │   ├── BusService.java                 [CHANGED]  DB-side filtering, paging, stats
    │   │           │   ├── SeatLayoutService.java
    │   │           │   ├── RouteService.java
    │   │           │   └── TripService.java                [CHANGED]  + searchTrips
    │   │           ├── repository
    │   │           │   ├── CityRepository.java
    │   │           │   ├── BusRepository.java              [CHANGED]  derived queries + @Query
    │   │           │   ├── SeatRepository.java
    │   │           │   ├── RouteRepository.java
    │   │           │   └── TripRepository.java             [CHANGED]  @EntityGraph + search query
    │   │           ├── model
    │   │           │   ├── City.java
    │   │           │   ├── Bus.java
    │   │           │   ├── BusType.java
    │   │           │   ├── Deck.java
    │   │           │   ├── Seat.java
    │   │           │   ├── Route.java
    │   │           │   └── Trip.java
    │   │           └── util
    │   │               ├── TimeUtils.java
    │   │               └── PagingUtils.java                [NEW]  page/size/order validation
    │   └── resources
    │       ├── application.properties                      [CHANGED]  version only
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           ├── index.html                              [CHANGED]  search box works
    │           ├── buses.html
    │           ├── trips.html
    │           └── search.html                             [NEW]  RedBus-style search results
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 `PageResponse.java` (NEW)

**Path:** `src/main/java/com/busgo/dto/PageResponse.java`

```java
package com.busgo.dto;

import java.util.List;

import org.springframework.data.domain.Page;

public record PageResponse<T>(
        List<T> content,
        int page,
        int size,
        long totalElements,
        int totalPages,
        boolean first,
        boolean last) {

    // Converts Spring's Page<T> into our own stable JSON shape
    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
                page.getContent(),
                page.getNumber(),
                page.getSize(),
                page.getTotalElements(),
                page.getTotalPages(),
                page.isFirst(),
                page.isLast());
    }
}
```

**Explanation:**

- `<T>` makes the record **generic**: `PageResponse<BusResponse>`, `PageResponse<TripResponse>`, and so on. Same idea as `List<T>`.
- `from(Page<T>)` is a **static factory method**: one place that knows how to copy a Spring `Page` into our DTO.
- The client never sees Spring's own `Page` structure.

---

### 5.2 `PagingUtils.java` (NEW)

**Path:** `src/main/java/com/busgo/util/PagingUtils.java`

```java
package com.busgo.util;

import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.web.server.ResponseStatusException;

public final class PagingUtils {

    public static final int MAX_PAGE_SIZE = 50;

    private PagingUtils() {
    }

    // page starts at 0; size must be 1..50
    public static void validate(int page, int size) {
        if (page < 0) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "page cannot be negative");
        }
        if (size < 1 || size > MAX_PAGE_SIZE) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST,
                    "size must be between 1 and " + MAX_PAGE_SIZE);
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
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "order must be asc or desc");
    }
}
```

**Explanation:** the checks that **every** paged endpoint needs, written once. It caps `size` at 50 and refuses unknown `order` values. (Day 9 replaces these exceptions with our own error handling.)

---

### 5.3 `BusRepository.java` (CHANGED)

**Path:** `src/main/java/com/busgo/repository/BusRepository.java`

```java
package com.busgo.repository;

import java.util.List;

import org.springframework.data.domain.Sort;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.busgo.model.Bus;
import com.busgo.model.BusType;

public interface BusRepository extends JpaRepository<Bus, Long> {

    // ---------- Derived queries: Spring writes the SQL from the method name ----------

    boolean existsByBusNumberIgnoreCase(String busNumber);

    // where price_per_seat between ? and ? order by price_per_seat asc
    List<Bus> findByPricePerSeatBetweenOrderByPricePerSeatAsc(double min, double max);

    // order by price_per_seat asc limit 3
    List<Bus> findTop3ByOrderByPricePerSeatAsc();

    // select count(*) where bus_type = ?
    long countByBusType(BusType type);

    // select count(*) where ac = ?
    long countByAc(boolean ac);

    // ---------- @Query (JPQL) with optional filters ----------
    // 'operator' is never null here (the service sends "" for "no filter")
    // 'ac' and 'type' are null when the client did not choose them
    @Query("""
            select b from Bus b
            where lower(b.operatorName) like lower(concat('%', :operator, '%'))
              and (:ac is null or b.ac = :ac)
              and (:type is null or b.busType = :type)
            """)
    List<Bus> filterBuses(@Param("operator") String operator,
                          @Param("ac") Boolean ac,
                          @Param("type") BusType type,
                          Sort sort);
}
```

**Explanation:**

- The five **derived methods** have no body and no SQL. Read each name aloud: *"find by price per seat between, order by price per seat ascending."*
- `findTop3By...` means "only the first 3 rows".
- `filterBuses` uses **JPQL** (`Bus b`, `b.operatorName`: class and field names).
- `:operator`, `:ac`, `:type` are **named parameters**, linked with `@Param`. No string concatenation, so **no SQL injection**.
- `(:ac is null or b.ac = :ac)` is the **optional filter pattern**.
- `Sort sort` as the last parameter: Spring adds the `order by` for us.
- `Boolean` (not `boolean`) so that it can be `null`.

---

### 5.4 `TripRepository.java` (CHANGED)

**Path:** `src/main/java/com/busgo/repository/TripRepository.java`

```java
package com.busgo.repository;

import java.time.LocalDateTime;
import java.util.List;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.busgo.model.BusType;
import com.busgo.model.Trip;

public interface TripRepository extends JpaRepository<Trip, Long> {

    // N+1 FIX 1: @EntityGraph on the built-in findAll()
    // Loads trip + bus + route + both cities in ONE query (joins)
    @Override
    @EntityGraph(attributePaths = {"bus", "route", "route.source", "route.destination"})
    List<Trip> findAll();

    // N+1 FIX 2: the same graph on a derived query
    @EntityGraph(attributePaths = {"bus", "route", "route.source", "route.destination"})
    List<Trip> findByBusIdOrderByDepartureTimeAsc(Long busId);

    // THE SEARCH QUERY: filters + join fetch (N+1 fix 3) + paging and sorting
    @Query(value = """
            select t from Trip t
              join fetch t.bus b
              join fetch t.route r
              join fetch r.source s
              join fetch r.destination d
            where lower(s.name) = lower(:from)
              and lower(d.name) = lower(:to)
              and t.departureTime >= :start
              and t.departureTime < :end
              and (:ac is null or b.ac = :ac)
              and (:type is null or b.busType = :type)
            """,
            countQuery = """
            select count(t) from Trip t
              join t.bus b
              join t.route r
              join r.source s
              join r.destination d
            where lower(s.name) = lower(:from)
              and lower(d.name) = lower(:to)
              and t.departureTime >= :start
              and t.departureTime < :end
              and (:ac is null or b.ac = :ac)
              and (:type is null or b.busType = :type)
            """)
    Page<Trip> searchTrips(@Param("from") String from,
                           @Param("to") String to,
                           @Param("start") LocalDateTime start,
                           @Param("end") LocalDateTime end,
                           @Param("ac") Boolean ac,
                           @Param("type") BusType type,
                           Pageable pageable);
}
```

**Explanation:**

- **`@EntityGraph(attributePaths = {...})`**: "when you load a trip, also load these relationships in the same query." `"route.source"` goes one level deeper (the route's source city). This removes the N+1 problem for `findAll()` and for the trips of a bus.
- **`searchTrips`** is the core query:
  - `join fetch` loads bus, route and both cities **in the same SQL**
  - `lower(s.name) = lower(:from)` makes the city search **case-insensitive**
  - `t.departureTime >= :start and t.departureTime < :end` is the **whole-day range**
  - the two optional filters use the `is null or` pattern
- **`Pageable pageable`** as the last parameter: Spring adds `order by`, `limit` and `offset`.
- **`countQuery`**: with `join fetch` we must provide our own count query (same joins and conditions, but **no `fetch`**). Spring runs it only when it needs `totalElements`.

---

### 5.5 `BusService.java` (CHANGED)

**Path:** `src/main/java/com/busgo/service/BusService.java`

Replace the whole file:

```java
package com.busgo.service;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.web.server.ResponseStatusException;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.dto.PageResponse;
import com.busgo.mapper.BusMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.repository.BusRepository;
import com.busgo.util.PagingUtils;

@Service
public class BusService {

    // The only fields a client may sort buses by
    private static final Set<String> SORTABLE_FIELDS =
            Set.of("id", "busNumber", "operatorName", "pricePerSeat", "totalSeats");

    private final BusRepository busRepository;
    private final BusMapper busMapper;
    private final SeatLayoutService seatLayoutService;

    public BusService(BusRepository busRepository, BusMapper busMapper,
                      SeatLayoutService seatLayoutService) {
        this.busRepository = busRepository;
        this.busMapper = busMapper;
        this.seatLayoutService = seatLayoutService;
    }

    // All buses with optional filters. NOW the filtering happens in MySQL, not in Java streams.
    public List<BusResponse> getAllBuses(String operator, Boolean ac, BusType type) {
        String operatorFilter = (operator == null) ? "" : operator.trim();   // "" matches everything
        return busRepository.filterBuses(operatorFilter, ac, type, Sort.by("id"))
                .stream()
                .map(busMapper::toResponse)
                .toList();
    }

    // Built-in paging: no @Query needed
    public PageResponse<BusResponse> getBusesPaged(int page, int size, String sortBy, String order) {
        PagingUtils.validate(page, size);
        if (!SORTABLE_FIELDS.contains(sortBy)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST,
                    "sortBy must be one of: " + SORTABLE_FIELDS);
        }
        Sort sort = Sort.by(PagingUtils.direction(order), sortBy).and(Sort.by("id"));

        Page<Bus> result = busRepository.findAll(PageRequest.of(page, size, sort));
        return PageResponse.from(result.map(busMapper::toResponse));
    }

    // Derived query: findTop3ByOrderByPricePerSeatAsc
    public List<BusResponse> getCheapestBuses() {
        return busRepository.findTop3ByOrderByPricePerSeatAsc()
                .stream()
                .map(busMapper::toResponse)
                .toList();
    }

    // Derived query: findByPricePerSeatBetweenOrderByPricePerSeatAsc
    public List<BusResponse> getBusesInPriceRange(double min, double max) {
        if (min > max) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "min cannot be greater than max");
        }
        return busRepository.findByPricePerSeatBetweenOrderByPricePerSeatAsc(min, max)
                .stream()
                .map(busMapper::toResponse)
                .toList();
    }

    // Derived count queries
    public Map<String, Long> getStats() {
        Map<String, Long> stats = new LinkedHashMap<>();
        stats.put("totalBuses", busRepository.count());
        stats.put("sleeper", busRepository.countByBusType(BusType.SLEEPER));
        stats.put("seater", busRepository.countByBusType(BusType.SEATER));
        stats.put("ac", busRepository.countByAc(true));
        stats.put("nonAc", busRepository.countByAc(false));
        return stats;
    }

    public Optional<BusResponse> getBusById(Long id) {
        return busRepository.findById(id).map(busMapper::toResponse);
    }

    public boolean busNumberExists(String busNumber) {
        return busNumber != null
                && busRepository.existsByBusNumberIgnoreCase(busNumber.trim());
    }

    public BusResponse addBus(BusRequest request) {
        Bus bus = busMapper.toEntity(request);                        // DTO -> Entity
        bus.getSeats().addAll(seatLayoutService.buildSeats(bus));     // build the seat layout
        Bus saved = busRepository.save(bus);                          // cascade saves the seats too
        return busMapper.toResponse(saved);                           // Entity -> DTO
    }

    // Returns empty if the bus does not exist
    public Optional<BusResponse> updateBus(Long id, BusRequest request) {
        return busRepository.findById(id).map(existing -> {
            busMapper.updateEntity(existing, request);
            Bus saved = busRepository.save(existing);
            return busMapper.toResponse(saved);
        });
    }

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

- `getAllBuses` no longer loads every bus and filters in Java. It calls `filterBuses` and **MySQL does the filtering**. The blank operator is sent as `""`, which matches everything.
- `getBusesPaged` uses `busRepository.findAll(Pageable)`, a **built-in** method from `JpaRepository`. No query to write.
- `SORTABLE_FIELDS` is the **whitelist**. Unknown values get a clean 400.
- `.and(Sort.by("id"))` adds the **tie-breaker**.
- `result.map(busMapper::toResponse)` converts a `Page<Bus>` into a `Page<BusResponse>` (the entities stay inside the service), and `PageResponse.from(...)` wraps it.
- `getStats` calls `count()` and the derived `countBy...` methods: **5 tiny SQL queries**, no data loaded.
- The rest of the class is unchanged.

---

### 5.6 `TripService.java` (CHANGED): add the search

**Path:** `src/main/java/com/busgo/service/TripService.java`

Keep everything from Day 7. Make these additions.

**Add to the imports:**

```java
import java.time.LocalDate;
import java.time.LocalDateTime;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;

import com.busgo.dto.PageResponse;
import com.busgo.model.BusType;
import com.busgo.util.PagingUtils;
```

**Add this method** (anywhere inside the class, for example after `getSeatsOfTrip`):

```java
    // THE BUS SEARCH
    public PageResponse<TripResponse> searchTrips(String from, String to, LocalDate date,
                                                  Boolean ac, BusType type,
                                                  String sortBy, String order,
                                                  int page, int size) {

        if (from == null || from.isBlank() || to == null || to.isBlank()) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "from and to are required");
        }
        PagingUtils.validate(page, size);

        // Whitelist: map the public sort names to real Trip fields
        String property = switch (sortBy.toLowerCase()) {
            case "price" -> "fare";
            case "departure" -> "departureTime";
            case "arrival" -> "arrivalTime";
            default -> throw new ResponseStatusException(HttpStatus.BAD_REQUEST,
                    "sortBy must be one of: price, departure, arrival");
        };

        Sort sort = Sort.by(PagingUtils.direction(order), property).and(Sort.by("id"));
        Pageable pageable = PageRequest.of(page, size, sort);

        // The whole day: from 00:00 of the date to 00:00 of the next day
        LocalDateTime start = date.atStartOfDay();
        LocalDateTime end = date.plusDays(1).atStartOfDay();

        Page<Trip> result = tripRepository.searchTrips(from.trim(), to.trim(), start, end, ac, type, pageable);

        return PageResponse.from(result.map(tripMapper::toResponse));
    }
```

**Explanation:**

- The method turns the **raw request values** into a safe query: validated page and size, a whitelisted sort field, and a start/end time range.
- `switch` with `->` maps `price → fare`, `departure → departureTime`, `arrival → arrivalTime`. Anything else throws 400.
- `result.map(tripMapper::toResponse)` runs inside the class-level `@Transactional(readOnly = true)` (Day 7), so the mapper can read the relationships. Because of `join fetch`, they are **already loaded**, so no extra queries happen.

---

### 5.7 `TripController.java` (CHANGED): the search endpoint

**Path:** `src/main/java/com/busgo/controller/TripController.java`

**Add to the imports:**

```java
import java.time.LocalDate;

import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.RequestParam;

import com.busgo.dto.PageResponse;
import com.busgo.model.BusType;
```

**Add this method** (put it **before** the `getTrip` method, for readability):

```java
    // GET /api/trips/search?from=Hyderabad&to=Bangalore&date=2026-12-03&ac=true&type=SLEEPER
    //                      &sortBy=price&order=asc&page=0&size=5
    @GetMapping("/trips/search")
    public PageResponse<TripResponse> searchTrips(
            @RequestParam("from") String from,
            @RequestParam("to") String to,
            @RequestParam("date") @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate date,
            @RequestParam(name = "ac", required = false) Boolean ac,
            @RequestParam(name = "type", required = false) BusType type,
            @RequestParam(name = "sortBy", defaultValue = "departure") String sortBy,
            @RequestParam(name = "order", defaultValue = "asc") String order,
            @RequestParam(name = "page", defaultValue = "0") int page,
            @RequestParam(name = "size", defaultValue = "10") int size) {

        return tripService.searchTrips(from, to, date, ac, type, sortBy, order, page, size);
    }
```

**Explanation:**

- `from`, `to` and `date` are **required**. If one is missing, Spring answers **400** by itself.
- `@DateTimeFormat(iso = ISO.DATE)` tells Spring that `date=2026-12-03` is a `LocalDate`.
- `ac` and `type` are optional (`required = false`), so they arrive as `null` when missing.
- `defaultValue` makes `sortBy`, `order`, `page` and `size` optional with sensible defaults.
- The controller does nothing but pass the values on.

---

### 5.8 `BusController.java` (CHANGED): four new endpoints

**Path:** `src/main/java/com/busgo/controller/BusController.java`

**Add to the imports:**

```java
import org.springframework.web.bind.annotation.RequestParam;   // already there from Day 4
import com.busgo.dto.PageResponse;
```

**Add these methods** (put them **before** `getBusById`):

```java
    // GET /api/buses/paged?page=0&size=2&sortBy=pricePerSeat&order=desc
    @GetMapping("/paged")
    public PageResponse<BusResponse> getBusesPaged(
            @RequestParam(name = "page", defaultValue = "0") int page,
            @RequestParam(name = "size", defaultValue = "5") int size,
            @RequestParam(name = "sortBy", defaultValue = "id") String sortBy,
            @RequestParam(name = "order", defaultValue = "asc") String order) {
        return busService.getBusesPaged(page, size, sortBy, order);
    }

    // GET /api/buses/cheapest    (top 3 by price)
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
```

**Explanation:**

- `/paged`, `/cheapest`, `/price-range` and `/stats` are **fixed words**. Spring chooses them over `/{id}`, so `GET /api/buses/stats` is **not** treated as "a bus with id `stats`".
- `Map` and `List` are already imported from Day 4.
- Existing endpoints (`GET /api/buses`, `POST`, `PUT`, `DELETE`) are unchanged, so `buses.html` still works. They are **faster** now because the filtering happens in MySQL.

---

### 5.9 `application.properties` (CHANGED, one line)

```properties
busgo.app.version=0.0.8
```

---

### 5.10 `search.html` (NEW): RedBus-style search page

**Path:** `src/main/resources/static/search.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Search Buses</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
        body { background: #f4f6f9; }
        header { background: #d84e55; color: white; padding: 18px 40px;
                 display: flex; justify-content: space-between; align-items: center; }
        header a { color: white; text-decoration: none; font-size: 14px; border: 1px solid white;
                   padding: 6px 14px; border-radius: 6px; margin-left: 8px; }
        main { max-width: 950px; margin: 25px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 20px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 18px; }
        .row { display: flex; gap: 12px; flex-wrap: wrap; align-items: end; }
        .field { display: flex; flex-direction: column; min-width: 140px; flex: 1; }
        .field label { font-size: 12px; color: #666; margin-bottom: 4px; }
        input, select { padding: 9px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; }
        button { background: #d84e55; color: white; border: none; padding: 10px 18px;
                 border-radius: 6px; cursor: pointer; font-size: 14px; }
        button:hover { background: #b83c43; }
        button.grey { background: #777; }
        button:disabled { background: #ccc; cursor: not-allowed; }
        .summary { margin: 10px 0; color: #555; font-size: 14px; }
        .bus { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;
               gap: 15px; padding: 18px 22px; }
        .bus .name { font-size: 17px; font-weight: bold; color: #333; }
        .bus small { color: #777; }
        .tag { display: inline-block; margin-top: 6px; padding: 2px 10px; border-radius: 10px;
               font-size: 12px; color: white; background: #2e9e4f; }
        .times { text-align: center; }
        .times .t { font-size: 20px; font-weight: bold; color: #222; }
        .times .d { font-size: 12px; color: #888; }
        .price { text-align: right; }
        .price .fare { font-size: 22px; font-weight: bold; color: #d84e55; }
        .pager { display: flex; justify-content: center; align-items: center; gap: 15px; margin: 20px 0; }
        #msg { margin-bottom: 15px; padding: 10px 14px; border-radius: 6px; display: none; font-size: 14px; }
        #msg.err { display: block; background: #fdecee; color: #b0262e; }
    </style>
</head>
<body>
    <header>
        <h2>&#128652; BusGo | Search Buses</h2>
        <div><a href="/">Home</a><a href="/trips.html">All Trips</a></div>
    </header>

    <main>
        <div id="msg"></div>

        <!-- SEARCH BAR -->
        <div class="card">
            <div class="row">
                <div class="field"><label>FROM</label><select id="fromCity"></select></div>
                <div class="field" style="flex:0; min-width:50px;"><label>&nbsp;</label>
                    <button class="grey" onclick="swapCities()" title="Swap">&#8646;</button></div>
                <div class="field"><label>TO</label><select id="toCity"></select></div>
                <div class="field"><label>DATE</label><input type="date" id="travelDate"></div>
                <button onclick="search(0)">Search Buses</button>
            </div>
        </div>

        <!-- FILTERS AND SORTING -->
        <div class="card">
            <div class="row">
                <div class="field"><label>AC</label>
                    <select id="acFilter" onchange="search(0)">
                        <option value="">Any</option><option value="true">AC</option><option value="false">Non-AC</option>
                    </select></div>
                <div class="field"><label>BUS TYPE</label>
                    <select id="typeFilter" onchange="search(0)">
                        <option value="">Any</option><option value="SLEEPER">Sleeper</option><option value="SEATER">Seater</option>
                    </select></div>
                <div class="field"><label>SORT BY</label>
                    <select id="sortBy" onchange="search(0)">
                        <option value="departure">Departure time</option>
                        <option value="price">Price</option>
                        <option value="arrival">Arrival time</option>
                    </select></div>
                <div class="field"><label>ORDER</label>
                    <select id="order" onchange="search(0)">
                        <option value="asc">Low to high / earliest first</option>
                        <option value="desc">High to low / latest first</option>
                    </select></div>
                <div class="field"><label>PER PAGE</label>
                    <select id="pageSize" onchange="search(0)">
                        <option>2</option><option>5</option><option>10</option>
                    </select></div>
            </div>
        </div>

        <div class="summary" id="summary"></div>
        <div id="results"></div>

        <div class="pager" id="pager" style="display:none;">
            <button id="prevBtn" onclick="search(currentPage - 1)">&larr; Previous</button>
            <span id="pageInfo"></span>
            <button id="nextBtn" onclick="search(currentPage + 1)">Next &rarr;</button>
        </div>
    </main>

    <script>
        let currentPage = 0;

        function esc(text) {
            const d = document.createElement("div");
            d.textContent = text == null ? "" : text;
            return d.innerHTML;
        }

        function timeOnly(dt) {
            return new Date(dt).toLocaleTimeString("en-IN", { hour: "2-digit", minute: "2-digit" });
        }

        function dayOnly(dt) {
            return new Date(dt).toLocaleDateString("en-IN", { day: "2-digit", month: "short" });
        }

        function isoDate(d) {
            const m = String(d.getMonth() + 1).padStart(2, "0");
            const day = String(d.getDate()).padStart(2, "0");
            return d.getFullYear() + "-" + m + "-" + day;
        }

        function showError(text) {
            const msg = document.getElementById("msg");
            msg.textContent = text;
            msg.className = "err";
            setTimeout(() => msg.className = "", 5000);
        }

        function swapCities() {
            const from = document.getElementById("fromCity");
            const to = document.getElementById("toCity");
            const temp = from.value;
            from.value = to.value;
            to.value = temp;
        }

        // ---------- GET /api/trips/search ----------
        function search(page) {
            const from = document.getElementById("fromCity").value;
            const to = document.getElementById("toCity").value;
            const date = document.getElementById("travelDate").value;
            if (!from || !to || !date) {
                showError("Please choose From, To and Date");
                return;
            }

            const params = new URLSearchParams({
                from: from,
                to: to,
                date: date,
                sortBy: document.getElementById("sortBy").value,
                order: document.getElementById("order").value,
                page: page,
                size: document.getElementById("pageSize").value
            });
            const ac = document.getElementById("acFilter").value;
            const type = document.getElementById("typeFilter").value;
            if (ac) params.append("ac", ac);
            if (type) params.append("type", type);

            fetch("/api/trips/search?" + params.toString())
                .then(r => r.ok ? r.json()
                                : r.json().then(e => Promise.reject(e.message || "Search failed")))
                .then(result => render(result, from, to))
                .catch(err => showError(String(err)));
        }

        function render(result, from, to) {
            currentPage = result.page;
            const box = document.getElementById("results");
            box.innerHTML = "";

            document.getElementById("summary").textContent =
                result.totalElements + " bus(es) found for " + from + " \u2192 " + to;

            if (result.content.length === 0) {
                box.innerHTML = "<div class='card'>No buses found. Try other filters or another date.</div>";
                document.getElementById("pager").style.display = "none";
                return;
            }

            result.content.forEach(t => {
                box.innerHTML += `
                    <div class="card bus">
                        <div>
                            <div class="name">${esc(t.operatorName)}</div>
                            <small>${esc(t.busNumber)}</small><br>
                            <span class="tag">${esc(t.busCategory)}</span>
                        </div>
                        <div class="times">
                            <div class="t">${timeOnly(t.departureTime)} &rarr; ${timeOnly(t.arrivalTime)}</div>
                            <div class="d">${esc(t.duration)} | ${dayOnly(t.departureTime)} to ${dayOnly(t.arrivalTime)}</div>
                        </div>
                        <div class="price">
                            <div class="fare">&#8377;${t.fare}</div>
                            <small>${t.totalSeats} seats</small>
                        </div>
                    </div>`;
            });

            // pager
            const pager = document.getElementById("pager");
            pager.style.display = result.totalPages > 1 ? "flex" : "none";
            document.getElementById("pageInfo").textContent =
                "Page " + (result.page + 1) + " of " + result.totalPages;
            document.getElementById("prevBtn").disabled = result.first;
            document.getElementById("nextBtn").disabled = result.last;
        }

        // ---------- start-up: fill cities, read the URL, search ----------
        const query = new URLSearchParams(window.location.search);

        fetch("/api/cities")
            .then(r => r.json())
            .then(cities => {
                const from = document.getElementById("fromCity");
                const to = document.getElementById("toCity");
                cities.forEach(c => {
                    from.add(new Option(c.name, c.name));
                    to.add(new Option(c.name, c.name));
                });

                // default values
                const tomorrow = new Date();
                tomorrow.setDate(tomorrow.getDate() + 1);
                document.getElementById("travelDate").value = query.get("date") || isoDate(tomorrow);
                from.value = query.get("from") || "Hyderabad";
                to.value = query.get("to") || "Bangalore";

                search(0);
            });
    </script>
</body>
</html>
```

**Explanation:**

- The page reads `from`, `to` and `date` from the **URL** (so the home page can send the customer here) and searches automatically.
- Every filter or sort change calls `search(0)`: the results always restart at page 0.
- The **pager** uses `first`, `last`, `page` and `totalPages` from our `PageResponse` to enable or disable Previous/Next.
- Error messages from the API (for example "sortBy must be one of...") are shown in a red bar.
- `PER PAGE` starts at 2 on purpose, so that students can see paging with only 3 buses per route.

---

### 5.11 `index.html` (CHANGED): make the home page Search button work

**Path:** `src/main/resources/static/index.html`

**Edit 1:** In the search card, **replace** the old disabled button
`<button class="disabled" title="Coming on Day 8">Search Buses</button>` with a date field and a working button:

```html
<div class="field">
    <label for="travelDate">DATE</label>
    <input type="date" id="travelDate"
           style="width:100%; padding:10px; border:1px solid #ccc; border-radius:6px; font-size:15px;">
</div>
<button onclick="searchBuses()">Search Buses</button>
```

**Edit 2:** In the `loadCities()` function, the dropdowns must now use the **city name** as the value (the search API takes names). Replace the two `add` lines:

```javascript
cities.forEach((city, index) => {
    from.add(new Option(city.name, city.name));
    to.add(new Option(city.name, city.name));
});
```

**Edit 3:** Add this to the `<script>` (anywhere, for example before the `loadEnvironment();` call at the bottom):

```javascript
// Day 8: go to the search page with the chosen values
function searchBuses() {
    const from = document.getElementById("fromCity").value;
    const to = document.getElementById("toCity").value;
    const date = document.getElementById("travelDate").value;
    if (!date) {
        alert("Please choose a travel date");
        return;
    }
    window.location.href = "/search.html?from=" + encodeURIComponent(from)
            + "&to=" + encodeURIComponent(to) + "&date=" + date;
}

// Default travel date = tomorrow
(function () {
    const d = new Date();
    d.setDate(d.getDate() + 1);
    const m = String(d.getMonth() + 1).padStart(2, "0");
    const day = String(d.getDate()).padStart(2, "0");
    document.getElementById("travelDate").value = d.getFullYear() + "-" + m + "-" + day;
})();
```

**Edit 4 (optional):** add test buttons to the API Tester card:

```html
<button onclick="callApi('/api/buses/paged?page=0&size=2&sortBy=pricePerSeat&order=desc', 'json')">/api/buses/paged</button>
<button onclick="callApi('/api/buses/cheapest', 'json')">/api/buses/cheapest</button>
<button onclick="callApi('/api/buses/stats', 'json')">/api/buses/stats</button>
```

---

## 6. How to Run and Test

### 6.1 Before testing: which dates have trips?

In Workbench:

```sql
SELECT DATE(departure_time) AS day, COUNT(*) AS trips FROM trips GROUP BY DATE(departure_time);
```

Use one of these dates in the URLs below (replace `2026-12-03` with your date). If none is in the future, run `DELETE FROM trips;` and restart the app.

### 6.2 The search in Postman

**Basic search:** `GET /api/trips/search?from=Hyderabad&to=Bangalore&date=2026-12-03`

```json
{
    "content": [
        {
            "id": 7,
            "busId": 3,
            "busNumber": "AP39EF9012",
            "operatorName": "Orange Tours",
            "busCategory": "AC Sleeper",
            "routeId": 1,
            "source": "Hyderabad",
            "destination": "Bangalore",
            "departureTime": "2026-12-03T20:30:00",
            "arrivalTime": "2026-12-04T06:00:00",
            "duration": "9h 30m",
            "fare": 1500.0,
            "totalSeats": 30
        }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 3,
    "totalPages": 1,
    "first": true,
    "last": true
}
```

(`content` really has **3** trips: Orange Tours 20:30, VRL Travels 21:00 and SRS Travels 22:30, sorted by departure. Only the first is shown. Ids depend on your data.)

**Try these (same `from`, `to`, `date`):**

| Add to the URL | Expected result |
|---|---|
| `&ac=true` | 2 trips (VRL, Orange) |
| `&type=SEATER` | 1 trip (SRS) |
| `&ac=false&type=SEATER` | 1 trip (SRS) |
| `&ac=true&type=SEATER` | **0 trips**: `"content": [], "totalElements": 0` |
| `&sortBy=price` | SRS ₹650, VRL ₹1200, Orange ₹1500 |
| `&sortBy=price&order=desc` | Orange, VRL, SRS |
| `&sortBy=departure` | Orange 20:30, VRL 21:00, SRS 22:30 |
| `&size=2&page=0` | 2 trips, `totalPages: 2`, `first: true`, `last: false` |
| `&size=2&page=1` | 1 trip, `first: false`, `last: true` |
| `from=hyderabad&to=BANGALORE` (different case) | Same 3 trips (case-insensitive) |
| `from=Bangalore&to=Hyderabad` | 1 trip (Kaveri Travels) |
| `from=Goa&to=Delhi` | 0 trips |

**Error cases:**

| Request | Response |
|---|---|
| Missing `date` | **400** (`Required request parameter 'date'...`) |
| `date=03-12-2026` | **400** (cannot convert to `LocalDate`; use `yyyy-MM-dd`) |
| `sortBy=color` | **400** `sortBy must be one of: price, departure, arrival` |
| `order=up` | **400** `order must be asc or desc` |
| `size=500` | **400** `size must be between 1 and 50` |
| `page=-1` | **400** `page cannot be negative` |
| `type=FLYING` | **400** (invalid enum) |

### 6.3 Look at the SQL in the console

Run the first search. In the console you should see **one** main query (formatted, shortened here):

```
Hibernate:
    select t1_0.id, t1_0.arrival_time, b1_0.id, b1_0.ac, ..., s1_0.name, ..., d1_0.name, ...
    from trips t1_0
    join buses b1_0 on b1_0.id = t1_0.bus_id
    join routes r1_0 on r1_0.id = t1_0.route_id
    join cities s1_0 on s1_0.id = r1_0.source_id
    join cities d1_0 on d1_0.id = r1_0.destination_id
    where lower(s1_0.name) = lower(?) and lower(d1_0.name) = lower(?)
      and t1_0.departure_time >= ? and t1_0.departure_time < ?
      and (? is null or b1_0.ac = ?) and (? is null or b1_0.bus_type = ?)
    order by t1_0.departure_time, t1_0.id
    limit ?, ?
```

Point out:

- **One query, four joins** (bus, route, two cities). No N+1.
- `order by` and `limit` come from our `Sort` and `PageRequest`.
- When a page is **full** (for example `size=2` and 3 results), you also see a second query: `select count(t1_0.id) ...`. That is the **count query** used for `totalElements`. If the page is not full (fewer rows than `size`), Spring skips the count query because it already knows the total.

### 6.4 Bus endpoints

| Request | Expected |
|---|---|
| `GET /api/buses/paged?page=0&size=2&sortBy=pricePerSeat&order=desc` | Orange Tours (1500), VRL (1200). `totalElements: 6`, `totalPages: 3` |
| `GET /api/buses/paged?page=2&size=2&sortBy=pricePerSeat&order=desc` | Kaveri (900), SRS (650). `last: true` |
| `GET /api/buses/paged?sortBy=password` | **400** `sortBy must be one of: [...]` |
| `GET /api/buses/cheapest` | SRS 650, Kaveri 900, Neeta 1000 |
| `GET /api/buses/price-range?min=900&max=1100` | Kaveri 900, Neeta 1000, KPN 1100 (in this order, both ends included) |
| `GET /api/buses/price-range?min=2000&max=1000` | **400** `min cannot be greater than max` |
| `GET /api/buses/stats` | see below |
| `GET /api/buses?operator=travels&ac=true` | Same result as Day 4, now filtered **by MySQL** |

(The counts above assume the 6 sample buses. If you added more buses on earlier days, your numbers will be higher.)

`GET /api/buses/stats`:

```json
{
    "totalBuses": 6,
    "sleeper": 3,
    "seater": 3,
    "ac": 4,
    "nonAc": 2
}
```

### 6.5 In the browser

1. Open `http://localhost:8080/`. The **Search Buses** button works now. Choose **Hyderabad → Bangalore**, a date with trips, and click **Search Buses**.
2. `search.html` opens with the result cards (operator, category, departure → arrival, duration, price).
3. Change **AC**, **Bus type**, **Sort by** and **Order**. The results refresh each time.
4. Keep **Per page = 2** to see **Previous / Next** and "Page 1 of 2".
5. Use the **⇄** button to swap the cities, and search again.

---

## 7. Live Demos for the Class

### Demo 1: A typo in a derived query

1. Rename the method `findTop3ByOrderByPricePerSeatAsc` to `findTop3ByOrderByPriceAsc` in the repository (and the service call).
2. The application **fails to start** with: `No property 'price' found for type 'Bus'`.
3. Explain: Spring checked every method name at startup. Revert the change.

### Demo 2: The N+1 problem, before and after

1. Clear the console and call `GET /api/trips`: **1 query** with joins now.
2. Comment out the `@EntityGraph` line on `findAll()`, restart, and call `GET /api/trips` again: about **15 to 20 queries** (the Day 7 problem).
3. Put `@EntityGraph` back and count again. Say the numbers out loud: *"20 queries became 1."*

### Demo 3: See paging in the SQL

Call `GET /api/buses/paged?page=1&size=2` and look at the console:

```
select ... from buses b1_0 order by b1_0.id limit ?, ?
select count(b1_0.id) from buses b1_0
```

Ask: *"Why two queries?"* One fetches the rows for the page and one counts all rows for `totalElements` and `totalPages`.

### Demo 4: The optional filter pattern

Call the search with no filters, then with `ac=true`, then with `ac=true&type=SLEEPER`. In the console, show that the **same SQL text** is used each time. Only the parameter values change (some are `null`). One query handles all combinations.

### Demo 5: Why a whitelist (talk and Postman)

1. Call `GET /api/buses/paged?sortBy=color`. Result: clean **400**.
2. Explain what would happen without the whitelist: `Sort.by("color")` fails with a 500 and a long exception. On a table with sensitive columns, a client could even learn data from the sort order.

### Demo 6: Dates expire

1. Search for a date in the **past**. The result is empty (`totalElements: 0`).
2. Show `SELECT DISTINCT DATE(departure_time) FROM trips;` and explain why the sample data is generated from "tomorrow".
### Demo 7: Native SQL vs JPQL

On the board, write the same query both ways:

```
JPQL: select b from Bus b where b.pricePerSeat > 1000
SQL : select * from buses where price_per_seat > 1000
```

Point out: JPQL uses **class and field names**, SQL uses **table and column names**.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `No property 'xyz' found for type 'Bus'` at startup | Typo in a derived method name | Use the exact field names (`pricePerSeat`) |
| `Could not resolve root entity 'trips'` / `Could not resolve attribute 'departure_time'` | SQL names used in JPQL | Use entity and field names: `Trip`, `t.departureTime` |
| `Using named parameters for method ... but parameter 'Optional[from]' not found in annotated query` | `@Param("x")` does not match `:x` in the query | Make the names identical |
| `query specified join fetching, but the owner of the fetched association was not present in the select list` | Page query with `join fetch` and no `countQuery` | Add a `countQuery` without `fetch` |
| `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` | Paging together with a **collection** fetch (like `seats`) | Do not fetch collections with paging |
| `400` `Failed to convert ... to LocalDate` | Wrong date format, or `@DateTimeFormat` missing | Send `yyyy-MM-dd`, keep `@DateTimeFormat(iso = ISO.DATE)` |
| `400` for `type=sleeper` | Enum values are case-sensitive here | Use `SLEEPER` / `SEATER` |
| Search returns `[]` for a correct city pair | No trips on that date (sample data expired) | `DELETE FROM trips;` and restart |
| Page 1 shows what you expected on page 0 | Page index starts at **0** | Use `page=0` for the first page |
| Same trip appears on two pages | Sort has ties, no tie-breaker | Add `.and(Sort.by("id"))` |
| Still ~20 queries | `@EntityGraph` / `join fetch` missing, or the mapper touches something not in the graph | Add the missing path to `attributePaths` |
| `PropertyReferenceException` on sort | A raw client value passed to `Sort.by` | Use the whitelist |
| `GET /api/buses/stats` returns a 400 about "stats" | `/stats` mapping missing, so `/{id}` caught it | Check the `@GetMapping("/stats")` method |
| `buses.html` filters stopped working | `filterBuses` returned nothing because `operator` was `null` | The service must send `""`, not `null`, for the operator |

---

## 9. Recap

- **Derived queries**: `findBy...`, `countBy...`, `existsBy...`, `Top3`, `Between`, `OrderBy...`. Spring writes the SQL from the name, and checks it at startup.
- **`@Query` (JPQL)** for anything bigger: uses **entity and field names**, **named parameters** (`:x` + `@Param`), and is safe from SQL injection.
- The **optional filter pattern**: `(:ac is null or b.ac = :ac)`.
- **Sorting** with `Sort`, **paging** with `Pageable` / `PageRequest` (page index starts at **0**). `Page` adds a count query. `Slice` and `List` do not.
- Wrap `Page` in **our own DTO** (`PageResponse<T>`).
- **Protect the API**: whitelist the sort fields, cap the page size, add a tie-breaker.
- **N+1 solved** with `@EntityGraph` and `join fetch`. With `join fetch` + `Page`, write the `countQuery`. Never fetch a collection with paging.
- Searching a day = a **range** (`>= start of day` and `< start of next day`).
- BusGo can now **search buses**: from, to, date, AC, type, sort and pages, with a working UI.

---

## 10. Interview Questions

1. What is a derived query method? How does Spring Data know what SQL to generate?
2. What is the difference between JPQL and SQL?
3. What is a native query? When would you use one?
4. What does `@Param` do? Why use named parameters?
5. How do you write an optional filter in JPQL?
6. What is the difference between `List`, `Slice` and `Page`? Which one runs a count query?
7. What are `Pageable`, `PageRequest` and `Sort`? Does page numbering start at 0 or 1?
8. Why should we not return Spring's `Page` object directly from a REST API?
9. Why should we whitelist the fields a client can sort by? Why limit the page size?
10. What is the N+1 select problem? Name three ways to solve it.
11. What is the difference between `join` and `join fetch`?
12. What does `@EntityGraph` do?
13. Why does a `Page` query with `join fetch` need a `countQuery`?
14. What happens if you use `join fetch` on a collection together with paging?
15. Why do we need a tie-breaker in the sort order?
16. Why search a day with `>= start` and `< nextDayStart` instead of `<= 23:59:59`?

---

## 11. Homework

1. **City search (completes the Day 4 homework):** add derived queries to `CityRepository`: `findByStateIgnoreCaseOrderByNameAsc(String state)` and `findByNameContainingIgnoreCase(String text)`. Expose `GET /api/cities?state=Maharashtra` and `GET /api/cities?q=hyd` (autocomplete style).
2. **More filters on the search:** add an optional `maxFare` parameter (`t.fare <= :maxFare` with the `is null or` pattern). Remember to add it to the **countQuery** too.
3. **Aggregate preview:** write a JPQL query in `BusRepository`: `select b.busType, count(b) from Bus b group by b.busType` (return `List<Object[]>`). Print the result in an endpoint. (We use aggregates for the admin dashboard on Day 18.)
4. **Slice:** add `GET /api/buses/slice` that returns a `Slice<Bus>` (no count query). Compare the console SQL with `Page`. Write down when `Slice` is better (hint: infinite scroll, huge tables).
5. **Index:** add `@Table(name = "trips", indexes = @Index(name = "idx_trips_departure", columnList = "departure_time"))` to `Trip`. Restart, then run `SHOW INDEX FROM trips;` and `EXPLAIN SELECT * FROM trips WHERE departure_time >= '2026-12-03' AND departure_time < '2026-12-04';` in Workbench. Write down what you notice.
6. **UI:** in `search.html`, show the total count in the page title (for example "3 buses found") and add a **"Clear filters"** button that resets AC, type, sort and order.
7. **Both directions:** add a button "Return trip" in `search.html` that swaps From and To and sets the date to the next day, then searches.
8. **Challenge:** research `JpaSpecificationExecutor` / **Specifications**. In 5 lines, explain how it can replace the `(:x is null or ...)` pattern when you have 10 or more optional filters.
