# Day 6: DTOs and Mapping

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Postman, MySQL Workbench | **Builds on:** Day 5 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand **why we must not expose entities** directly through the API
- Create **request DTOs** (what the client sends) and **response DTOs** (what the client receives)
- Use Java **records** to write DTOs in a few lines
- Write a **mapper** that converts Entity ↔ DTO
- See the result: **clean JSON with no internal fields leaked**, and a client that can no longer write fields it should not touch

### Output students will see

| What | Before today (entity in JSON) | After today (DTO) |
|---|---|---|
| `GET /api/buses/1` | Shows `internalNotes`, `createdAt`, `updatedAt` (internal data leaked) | Shows only the fields we choose, plus a new `"displayType": "AC Sleeper"` |
| `POST /api/buses` with extra fields like `"internalNotes": "hacked"` | The client **can write** the internal field | Extra fields are **ignored** |
| MySQL Workbench | `internal_notes` is changed by the client | `internal_notes` stays `NULL` |
| `buses.html` | Separate Type and AC columns | One **Category** column ("AC Sleeper") that comes from the API |

---

## 2. Concept Explanation

### 2.1 What is a DTO?

**DTO = Data Transfer Object.** It is a simple class (or record) that carries data **between the client and our API**. It is **not** stored in the database.

| Object | Purpose | Lives in |
|---|---|---|
| **Entity** (`Bus`) | Mirrors a **database table** | Repository and service layers |
| **DTO** (`BusRequest`, `BusResponse`) | Mirrors the **JSON of the API** | Controller layer (and the service boundary) |

> **Analogy:** A restaurant has a **kitchen** (database and entities: raw ingredients, stock levels, supplier prices) and a **menu** (DTOs: what the customer is allowed to see). You never hand a customer the kitchen inventory sheet. You give them a menu.

### 2.2 Why not return entities directly? (the 5 problems)

On Days 4 and 5 our controller returned the `Bus` entity. That works for demos, but in a real project it causes these problems:

| # | Problem | Example in BusGo |
|---|---|---|
| 1 | **Leaking internal or sensitive data** | `internalNotes`, `createdAt`. Later: a `User` entity has a **password hash** that would go out in the JSON! |
| 2 | **Mass assignment (over-posting)** | A client sends `{"id": 100, "internalNotes": "hacked"}` and Spring happily writes it into the entity. Later: a customer could send `"role": "ADMIN"`. |
| 3 | **API tied to the database** | If we rename a column or field, **every client breaks**. |
| 4 | **One shape does not fit all** | Create needs no `id`. The response may need extra computed data like `displayType`. |
| 5 | **Relationships (Day 7)** | Entities that point to each other (Bus ↔ Trip) can cause endless JSON loops and lazy-loading errors. |

### 2.3 The fix: Request DTO and Response DTO

```
 Client (JSON)
     |
     |  { "busNumber": "...", "operatorName": "...", ... }
     v
 BusRequest  (DTO)  ------------- only the fields a client is allowed to send
     |
     |   BusMapper.toEntity(...)
     v
 Bus (Entity)  ----> BusRepository ----> MySQL
     |
     |   BusMapper.toResponse(...)
     v
 BusResponse (DTO)  ------------ only the fields we choose to show (+ computed fields)
     |
     v
 Client (JSON)
```

**The golden rule:** entities stay **inside** the service and repository layers. The controller speaks **only DTOs**.

### 2.4 Java records: the shortest way to write a DTO

Students know core Java, so compare these two:

**Normal class (about 40 lines with constructor, getters, `equals`, `hashCode`, `toString`)**

```java
public class BusRequest {
    private String busNumber;
    private String operatorName;
    // constructor, getters, setters, equals, hashCode, toString ...
}
```

**Record (Java 16+, we use Java 17): 1 declaration**

```java
public record BusRequest(String busNumber, String operatorName) { }
```

The compiler automatically generates:

- a constructor with all components
- accessor methods named **like the field**: `request.busNumber()` (not `getBusNumber()`)
- `equals()`, `hashCode()` and `toString()`

A record is **immutable** (the values cannot change after creation), which is exactly what we want for a DTO. Spring Boot 3 and Jackson read and write records as JSON with no extra setup.

### 2.5 The mapper

A **mapper** is a small class that converts one object type into another:

| Method | Converts |
|---|---|
| `toEntity(BusRequest)` | Request DTO → Entity (to save) |
| `updateEntity(Bus, BusRequest)` | Copies request values into an existing entity (to update) |
| `toResponse(Bus)` | Entity → Response DTO (to send) |

Ways to write mappers:

| Way | Notes |
|---|---|
| **Manual** (today) | A plain class. Clear, no magic, best for learning. |
| ModelMapper | Library that maps by field name using reflection |
| **MapStruct** | Very popular in companies: generates the mapping code at compile time |

We write it **manually** so students see exactly what a mapping is. They can move to MapStruct later.

### 2.5.1 The mapper is a Spring bean

We annotate it with `@Component` and inject it into the service through the constructor. It is the same DI pattern as Day 3.

### 2.6 Where do we map: controller or service?

We map in the **service**:

- The service **receives** a `BusRequest` and **returns** a `BusResponse`.
- The controller never sees an entity.
- The repository never sees a DTO.

```
Controller  <--- BusResponse ---  Service  <--- Bus (entity) ---  Repository
Controller  --- BusRequest --->   Service  --- Bus (entity) --->  Repository
```

### 2.7 Computed fields: a DTO can add information

The `Bus` entity has `ac = true` and `busType = SLEEPER`. A mobile app wants one friendly label. So the response DTO has an extra field:

```
"displayType": "AC Sleeper"
```

This field is **not** in the database. The mapper builds it. Entities mirror tables, but DTOs mirror what the **client needs**.

### 2.8 Audit fields with `@PrePersist` and `@PreUpdate`

To have an internal record of **when** a bus was created or changed, we add fields `createdAt` and `updatedAt` to the entity. JPA calls our methods automatically:

| Annotation | When it runs |
|---|---|
| `@PrePersist` | Just **before** a new row is inserted |
| `@PreUpdate` | Just **before** an existing row is updated |

These are **internal** fields, which is a perfect example of data the client should not see or set.

### 2.9 Naming convention

| Direction | Name | Example |
|---|---|---|
| Client → Server | `XxxRequest` | `BusRequest` |
| Server → Client | `XxxResponse` | `BusResponse` |

(Some teams use `XxxDto`. Choose one style and stay consistent.)

---

## 3. Step-by-Step

### Step 1: Add internal fields to the entity (to create the problem)

Update `Bus.java` (section 5.1). Save. DevTools restarts the app and Hibernate (`ddl-auto=update`) **adds the 3 new columns** automatically.

### Step 2: Fill the new columns for the old rows

Existing rows have `NULL` in the new columns. In MySQL Workbench run:

```sql
USE busgo_db;

UPDATE buses
SET internal_notes = 'Contract renewal due March 2027',
    created_at = NOW(),
    updated_at = NOW()
WHERE created_at IS NULL;

SELECT id, bus_number, internal_notes, created_at, updated_at FROM buses;
```

### Step 3: See the problem (before DTOs)

Call `GET /api/buses/1` and do the "hack" `POST` (section 6.1). Show students the leak.

### Step 4: Create the DTOs, the mapper, and update the service and controller

Follow sections 5.2 to 5.6.

### Step 5: Repeat the same Postman requests and compare (section 6.2)

### Step 6: Update `buses.html` (section 5.7)

---

## 4. Project Structure (after Day 6)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 5.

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
    │   │           │   └── BusController.java             [CHANGED]  uses DTOs only
    │   │           ├── dto
    │   │           │   ├── BusRequest.java                 [NEW]  what the client sends
    │   │           │   └── BusResponse.java                [NEW]  what the client receives
    │   │           ├── mapper
    │   │           │   └── BusMapper.java                  [NEW]  Entity <-> DTO
    │   │           ├── service
    │   │           │   ├── CityService.java
    │   │           │   └── BusService.java                 [CHANGED]  takes and returns DTOs
    │   │           ├── repository
    │   │           │   ├── CityRepository.java
    │   │           │   └── BusRepository.java
    │   │           └── model
    │   │               ├── City.java
    │   │               ├── Bus.java                        [CHANGED]  + internal audit fields
    │   │               └── BusType.java
    │   └── resources
    │       ├── application.properties                      [CHANGED]  version number only
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           ├── index.html
    │           └── buses.html                              [CHANGED]  shows displayType
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 `Bus.java` (CHANGED): add internal fields

**Path:** `src/main/java/com/busgo/model/Bus.java`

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
import jakarta.persistence.PreUpdate;
import jakarta.persistence.Table;

@Entity
@Table(name = "buses")
public class Bus {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 20)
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

    // JPA needs a no-argument constructor
    public Bus() {
    }

    public Bus(String busNumber, String operatorName, BusType busType,
               boolean ac, int totalSeats, double pricePerSeat) {
        this.busNumber = busNumber;
        this.operatorName = operatorName;
        this.busType = busType;
        this.ac = ac;
        this.totalSeats = totalSeats;
        this.pricePerSeat = pricePerSeat;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getBusNumber() {
        return busNumber;
    }

    public void setBusNumber(String busNumber) {
        this.busNumber = busNumber;
    }

    public String getOperatorName() {
        return operatorName;
    }

    public void setOperatorName(String operatorName) {
        this.operatorName = operatorName;
    }

    public BusType getBusType() {
        return busType;
    }

    public void setBusType(BusType busType) {
        this.busType = busType;
    }

    public boolean isAc() {
        return ac;
    }

    public void setAc(boolean ac) {
        this.ac = ac;
    }

    public int getTotalSeats() {
        return totalSeats;
    }

    public void setTotalSeats(int totalSeats) {
        this.totalSeats = totalSeats;
    }

    public double getPricePerSeat() {
        return pricePerSeat;
    }

    public void setPricePerSeat(double pricePerSeat) {
        this.pricePerSeat = pricePerSeat;
    }

    public String getInternalNotes() {
        return internalNotes;
    }

    public void setInternalNotes(String internalNotes) {
        this.internalNotes = internalNotes;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }
}
```

**Explanation (what is new):**

- `internalNotes`: a private remark for our staff, for example about the operator contract. **No customer should see it.**
- `createdAt` and `updatedAt`: audit timestamps. `@Column(updatable = false)` means `createdAt` is never changed after the first insert.
- `@PrePersist` and `@PreUpdate` methods fill the timestamps **automatically**. Nobody sets them by hand.
- The three new columns are **nullable on purpose**, so Hibernate can add them to a table that already has rows.
- Right now, because the entity is still returned by the controller, **all three leak into the JSON**. That is the problem we solve next.

---

### 5.2 `BusRequest.java` (NEW): what the client sends

**Path:** `src/main/java/com/busgo/dto/BusRequest.java`

> Create the package `com.busgo.dto` first (right-click `src/main/java` → New → Package).

```java
package com.busgo.dto;

import com.busgo.model.BusType;

public record BusRequest(
        String busNumber,
        String operatorName,
        BusType busType,
        boolean ac,
        int totalSeats,
        double pricePerSeat) {
}
```

**Explanation:**

- A **record**: one declaration gives the constructor, accessors and `toString`.
- Notice what is **missing** on purpose: no `id`, no `internalNotes`, no `createdAt`, no `updatedAt`. **A client simply has no way to send those.**
- If the client sends extra JSON fields, Spring Boot's Jackson **ignores** them by default.
- We use the same record for **create (POST)** and **update (PUT)**.
- Validation (missing fields, negative price) comes on **Day 9**.

---

### 5.3 `BusResponse.java` (NEW): what the client receives

**Path:** `src/main/java/com/busgo/dto/BusResponse.java`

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
        String displayType) {
}
```

**Explanation:**

- Only the fields **we choose to expose**. `internalNotes`, `createdAt` and `updatedAt` are not here, so they can **never** leak.
- `displayType` is a **computed** field (for example `"AC Sleeper"`). It does not exist in the database. The mapper builds it.
- Later, if we rename a database column, only the mapper changes, and the JSON contract stays the same.

---

### 5.4 `BusMapper.java` (NEW): Entity ↔ DTO

**Path:** `src/main/java/com/busgo/mapper/BusMapper.java`

> Create the package `com.busgo.mapper` first.

```java
package com.busgo.mapper;

import org.springframework.stereotype.Component;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.model.Bus;

@Component
public class BusMapper {

    // Request DTO -> new Entity (used when creating a bus)
    public Bus toEntity(BusRequest request) {
        Bus bus = new Bus();
        updateEntity(bus, request);
        return bus;
    }

    // Copies the request values into an existing entity (used when updating)
    // Internal fields (id, internalNotes, createdAt, updatedAt) are never touched here
    public void updateEntity(Bus bus, BusRequest request) {
        bus.setBusNumber(request.busNumber());
        bus.setOperatorName(request.operatorName());
        bus.setBusType(request.busType());
        bus.setAc(request.ac());
        bus.setTotalSeats(request.totalSeats());
        bus.setPricePerSeat(request.pricePerSeat());
    }

    // Entity -> Response DTO (used for everything we send out)
    public BusResponse toResponse(Bus bus) {
        return new BusResponse(
                bus.getId(),
                bus.getBusNumber(),
                bus.getOperatorName(),
                bus.getBusType(),
                bus.isAc(),
                bus.getTotalSeats(),
                bus.getPricePerSeat(),
                buildDisplayType(bus));
    }

    // Example: AC + SLEEPER -> "AC Sleeper"
    private String buildDisplayType(Bus bus) {
        String acText = bus.isAc() ? "AC" : "Non-AC";
        if (bus.getBusType() == null) {
            return acText;
        }
        String typeText = switch (bus.getBusType()) {
            case SEATER -> "Seater";
            case SLEEPER -> "Sleeper";
        };
        return acText + " " + typeText;
    }
}
```

**Explanation:**

- `@Component` makes it a Spring bean, so it can be injected into the service.
- `toEntity` and `updateEntity` copy **only the six allowed fields**. That is the **protection against mass assignment**: even if the client tries, `internalNotes` and `id` are never copied.
- `toResponse` reads from the entity and builds the response, including the computed `displayType`.
- Reading a record: `request.busNumber()` (not `getBusNumber()`).
- The `switch` expression with `->` is modern Java (Java 14+).

---

### 5.5 `BusService.java` (CHANGED): takes and returns DTOs

**Path:** `src/main/java/com/busgo/service/BusService.java`

```java
package com.busgo.service;

import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;

import com.busgo.dto.BusRequest;
import com.busgo.dto.BusResponse;
import com.busgo.mapper.BusMapper;
import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.repository.BusRepository;

@Service
public class BusService {

    private final BusRepository busRepository;
    private final BusMapper busMapper;

    // Both dependencies are injected by Spring (constructor injection)
    public BusService(BusRepository busRepository, BusMapper busMapper) {
        this.busRepository = busRepository;
        this.busMapper = busMapper;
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

    public BusResponse addBus(BusRequest request) {
        Bus bus = busMapper.toEntity(request);   // DTO -> Entity
        Bus saved = busRepository.save(bus);
        return busMapper.toResponse(saved);      // Entity -> DTO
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

- The service now **receives** `BusRequest` and **returns** `BusResponse`. The entity `Bus` exists only **inside** this class and below.
- `.map(busMapper::toResponse)` converts every entity in the stream to a DTO (a **method reference**, short for `b -> busMapper.toResponse(b)`).
- `addBus`: no more `bus.setId(null)`. The mapper never copies an id, so a new entity always has `id = null` and MySQL generates it.
- `updateBus`: finds the existing entity, **copies only the allowed fields into it**, saves it. The old `internalNotes` and `createdAt` stay untouched, and `@PreUpdate` refreshes `updatedAt`.

---

### 5.6 `BusController.java` (CHANGED): DTOs only

**Path:** `src/main/java/com/busgo/controller/BusController.java`

```java
package com.busgo.controller;

import java.net.URI;
import java.util.List;
import java.util.Map;
import java.util.Optional;

import org.springframework.http.HttpStatus;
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
import com.busgo.model.BusType;
import com.busgo.service.BusService;

@RestController
@RequestMapping("/api/buses")
public class BusController {

    private final BusService busService;

    public BusController(BusService busService) {
        this.busService = busService;
    }

    // ---------- READ ALL (with optional filters) ----------
    // GET /api/buses
    // GET /api/buses?operator=srs&ac=false&type=SEATER
    @GetMapping
    public List<BusResponse> getAllBuses(
            @RequestParam(name = "operator", required = false) String operator,
            @RequestParam(name = "ac", required = false) Boolean ac,
            @RequestParam(name = "type", required = false) BusType type) {
        return busService.getAllBuses(operator, ac, type);
    }

    // ---------- READ ONE ----------
    // GET /api/buses/2
    @GetMapping("/{id}")
    public ResponseEntity<?> getBusById(@PathVariable("id") Long id) {
        Optional<BusResponse> bus = busService.getBusById(id);
        if (bus.isPresent()) {
            return ResponseEntity.ok(bus.get());
        }
        return busNotFound(id);
    }

    // ---------- CREATE ----------
    // POST /api/buses   (JSON body)
    @PostMapping
    public ResponseEntity<?> addBus(@RequestBody BusRequest request) {

        if (request.busNumber() == null || request.busNumber().isBlank()) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                    .body(Map.of("message", "busNumber is required"));
        }

        if (busService.busNumberExists(request.busNumber())) {
            return ResponseEntity.status(HttpStatus.CONFLICT)
                    .body(Map.of("message", "Bus with number " + request.busNumber() + " already exists"));
        }

        BusResponse saved = busService.addBus(request);

        // Location header: URL of the newly created bus
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(saved.id())
                .toUri();

        return ResponseEntity.created(location).body(saved);   // 201 Created
    }

    // ---------- UPDATE ----------
    // PUT /api/buses/2   (JSON body)
    @PutMapping("/{id}")
    public ResponseEntity<?> updateBus(@PathVariable("id") Long id, @RequestBody BusRequest request) {
        Optional<BusResponse> updated = busService.updateBus(id, request);
        if (updated.isPresent()) {
            return ResponseEntity.ok(updated.get());
        }
        return busNotFound(id);
    }

    // ---------- DELETE ----------
    // DELETE /api/buses/2
    @DeleteMapping("/{id}")
    public ResponseEntity<?> deleteBus(@PathVariable("id") Long id) {
        if (busService.deleteBus(id)) {
            return ResponseEntity.noContent().build();         // 204 No Content
        }
        return busNotFound(id);
    }

    // Small helper: builds the 404 response
    private ResponseEntity<Map<String, String>> busNotFound(Long id) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("message", "Bus not found with id " + id));
    }
}
```

**Explanation (what changed from Day 5):**

- `import com.busgo.model.Bus` is **gone**. The controller no longer knows the entity exists.
- `@RequestBody BusRequest request` replaces `@RequestBody Bus bus`.
- The return types are `BusResponse` (or `Optional<BusResponse>`).
- Record accessors: `request.busNumber()` and `saved.id()`.
- The URLs, HTTP methods and status codes are **exactly the same** as before, so existing Postman requests and the frontend keep working.

---

### 5.7 `buses.html` (CHANGED): show the new `displayType`

**Path:** `src/main/resources/static/buses.html`

Make three small edits inside the **Buses** card:

**Edit 1:** In `<thead>`, replace the Type and AC headers with one Category header:

```html
<tr><th>ID</th><th>Bus No</th><th>Operator</th><th>Category</th><th>Seats</th><th>Price</th><th>Actions</th></tr>
```

**Edit 2:** In the JavaScript `loadBuses()` function, replace the row template (the part inside `body.innerHTML += ...`) with:

```javascript
body.innerHTML += `
    <tr>
        <td>${b.id}</td>
        <td>${esc(b.busNumber)}</td>
        <td>${esc(b.operatorName)}</td>
        <td><span class="tag ${b.ac ? 'ac' : 'nonac'}">${esc(b.displayType)}</span></td>
        <td>${b.totalSeats}</td>
        <td>&#8377;${b.pricePerSeat}</td>
        <td>
            <button class="small" onclick="editPrice(${b.id})">Edit price</button>
            <button class="small grey" onclick="deleteBus(${b.id})">Delete</button>
        </td>
    </tr>`;
```

**Edit 3:** In the same function, change the "No buses found" row from `colspan='8'` to `colspan='7'`.

**Explanation:**

- The page now displays `displayType` **straight from the API** (`"AC Sleeper"`). The frontend no longer has to build that text itself.
- The **Edit price** button still works: it sends the whole response object back as the PUT body, and `BusRequest` simply **ignores** the extra `id` and `displayType` fields.

---

### 5.8 `application.properties` (CHANGED, one line)

```properties
busgo.app.version=0.0.6
```

Only the version number changes. Check `/api/info` to see it.

---

## 6. How to Run and Test

### 6.1 BEFORE the DTOs: see the problem (do this first, after Step 2)

At this point the entity has the new fields, but `BusController` still returns the entity (Day 5 code).

**Test A: the leak.** `GET /api/buses/1`

```json
{
    "id": 1,
    "busNumber": "TS09AB1234",
    "operatorName": "VRL Travels",
    "busType": "SLEEPER",
    "ac": true,
    "totalSeats": 36,
    "pricePerSeat": 1200.0,
    "internalNotes": "Contract renewal due March 2027",
    "createdAt": "2026-12-02T10:15:30.123456",
    "updatedAt": "2026-12-02T10:15:30.123456"
}
```

`internalNotes`, `createdAt` and `updatedAt` are **visible to every customer**. (Your timestamps will differ.)

**Test B: the hack.** `POST /api/buses`

```json
{
    "id": 500,
    "busNumber": "TS99ZZ9999",
    "operatorName": "Hack Travels",
    "busType": "SEATER",
    "ac": false,
    "totalSeats": 20,
    "pricePerSeat": 100.0,
    "internalNotes": "set by the client!"
}
```

In Workbench: `SELECT id, bus_number, internal_notes FROM buses;` The new row has `internal_notes = 'set by the client!'`. **The client wrote an internal field.** (The id is not 500, because the Day 5 service cleared it.)

> Clean up before continuing: `DELETE FROM buses WHERE bus_number = 'TS99ZZ9999';`

### 6.2 AFTER the DTOs: repeat the same requests

**Test A again:** `GET /api/buses/1`

```json
{
    "id": 1,
    "busNumber": "TS09AB1234",
    "operatorName": "VRL Travels",
    "busType": "SLEEPER",
    "ac": true,
    "totalSeats": 36,
    "pricePerSeat": 1200.0,
    "displayType": "AC Sleeper"
}
```

No internal fields. And the new computed `displayType` has appeared.

**Test B again:** send the same "hack" POST. Response **201 Created**:

```json
{
    "id": 8,
    "busNumber": "TS99ZZ9999",
    "operatorName": "Hack Travels",
    "busType": "SEATER",
    "ac": false,
    "totalSeats": 20,
    "pricePerSeat": 100.0,
    "displayType": "Non-AC Seater"
}
```

(The id depends on your table, for example 7 or 8.) In Workbench: `internal_notes` is **NULL**, and `created_at` has a value set by `@PrePersist`. **The extra fields were ignored.**

### 6.3 All other Postman requests: same as before

| Request | Expected |
|---|---|
| `GET /api/buses` | List of `BusResponse` (each with `displayType`) |
| `GET /api/buses?ac=true&type=SLEEPER` | Buses 1 and 3 |
| `GET /api/buses/99` | **404** `{"message": "Bus not found with id 99"}` |
| `POST /api/buses` with an existing bus number | **409 Conflict** |
| `PUT /api/buses/2` (change the price) | **200 OK** with the updated `BusResponse` |
| `DELETE /api/buses/2` | **204 No Content** |

After a `PUT`, run this in Workbench to see the audit fields working:

```sql
SELECT id, bus_number, price_per_seat, internal_notes, created_at, updated_at FROM buses WHERE id = 2;
```

`updated_at` has changed (set by `@PreUpdate`), `created_at` has **not**, and `internal_notes` is unchanged.

### 6.4 Browser

Open `http://localhost:8080/buses.html`. The table shows a **Category** column with "AC Sleeper", "Non-AC Seater" and so on. Add, edit price and delete still work.

---

## 7. Live Demos for the Class

### Demo 1: Make the API strict about unknown fields

1. Add this line to `application.properties`:

```properties
spring.jackson.deserialization.fail-on-unknown-properties=true
```

2. Send the "hack" POST again. Now the response is **400 Bad Request** (`Unrecognized field "internalNotes"`).
3. Explain the two styles: **ignore** unknown fields (default, friendly to clients) or **reject** them (strict). Remove the line afterwards.

### Demo 2: Change the database, not the API

1. Temporarily rename the Java field `operatorName` to `operator` inside the entity **and fix the mapper** (`bus.setOperator(...)`).
2. The JSON that clients see is **unchanged**, because the DTO still says `operatorName`. Show how only the mapper had to change.
3. Undo the change. (This is a talking demo. Do not leave it in the project.)

### Demo 3: Two DTOs, two purposes

On the board, show that one bus can have **different views**:

| DTO | Fields | Who uses it |
|---|---|---|
| `BusResponse` | All public fields | Detail page |
| `BusSummaryResponse` (homework) | id, operator, displayType, price | Search result list |
| `AdminBusResponse` (idea) | Everything including `internalNotes` | Admin only (Day 12) |

### Demo 4: See what the mapper protects

Comment out `.map(busMapper::toResponse)` is not possible (type error), so instead **debug**: put a breakpoint in `BusMapper.toResponse` and call `GET /api/buses/1`. Students see the entity with its internal fields go in and the DTO come out.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `The method getBusNumber() is undefined for the type BusRequest` | Records use `busNumber()`, not `getBusNumber()` | Use the record accessor style |
| JSON fields arrive as `null` / `0` in the service | JSON key names do not exactly match the record component names (case-sensitive: `busnumber` ≠ `busNumber`) | Match the names exactly |
| `No qualifying bean of type 'BusMapper'` | `@Component` missing, or the mapper is outside `com.busgo` | Add `@Component` and keep the package under `com.busgo` |
| Compile error: `Syntax error ... record` | Java compliance below 16 | Project → Properties → Java Compiler → **17** |
| Response misses the new field | Component not added to the record, or not passed in `toResponse` | Check the record and the mapper |
| `NullPointerException` in the mapper | A null `busType` where we call `switch` | We guard against null. Check any code you changed. |
| `400` `JSON parse error: Cannot deserialize value of type BusType` | Invalid enum text (`"busType": "flying"`) | Use `SEATER` or `SLEEPER` in capitals |
| `500` when `busType` is missing in POST | `bus_type` column is `NOT NULL` | Expected today. **Validation on Day 9 turns this into a clean 400.** |
| App fails with `Unknown column 'internal_notes'` (prod) | `ddl-auto=validate` and the columns were never added | Run once in dev with `update` |
| Old rows show `null` timestamps | They were created before the fields existed | Run the `UPDATE` from Step 2 |
| `buses.html` shows `undefined` in the Category column | `displayType` missing from the API, or the old page code | Recheck Edit 2 and the mapper |

---

## 9. Recap

- A **DTO** carries data between the client and the API. An **entity** mirrors a database table. Keep them **separate**.
- Returning entities causes **leaks** (internal and sensitive fields), **mass assignment** (clients writing protected fields), **tight coupling** to the database, and **trouble with relationships** (next day).
- **Request DTO** = what the client may send. **Response DTO** = what we choose to show.
- A Java **record** gives a DTO in a few lines (constructor, accessors like `busNumber()`, `equals`, `toString`, immutable).
- A **mapper** converts Entity ↔ DTO. It is a `@Component` injected into the service.
- Mapping happens in the **service**. Entities never leave the service and repository layers, and the controller speaks only DTOs.
- A DTO can add **computed fields** such as `displayType`.
- `@PrePersist` and `@PreUpdate` fill audit fields like `createdAt` and `updatedAt` automatically.
- Our URLs, methods and status codes did not change, so **clients and Postman requests keep working**.

---

## 10. Interview Questions

1. What is a DTO? Why do we use DTOs?
2. What is the difference between an Entity and a DTO?
3. What is mass assignment (over-posting)? How do DTOs prevent it?
4. Why is it a bad idea to return JPA entities from a controller?
5. What is a Java record? What does the compiler generate for it?
6. Can we use a record as a request body in Spring Boot? How does Jackson handle it?
7. What is a mapper? Name some libraries that do the mapping automatically (ModelMapper, MapStruct).
8. Where should the mapping happen (controller or service), and why?
9. What are `@PrePersist` and `@PreUpdate`?
10. What happens if the client sends JSON fields that our DTO does not have? How can you change that behaviour?
11. Why should the mapper not copy the `id` from the request?
12. Give an example of a computed field in a response DTO.

---

## 11. Homework

1. **City DTO:** create `CityResponse` (record with `id`, `name`, `state`, `popular`), a `CityMapper`, and change `CityService` and `CityController` so that **no entity is returned** any more. Check that `/api/cities` gives the same JSON and the home page dropdowns still work.
2. **Summary DTO:** create `BusSummaryResponse` (`id`, `operatorName`, `displayType`, `pricePerSeat`) and make `GET /api/buses` return the summary list. Keep `GET /api/buses/{id}` returning the full `BusResponse`. (Update `buses.html` if needed so it still shows what it needs, or keep the list full and add a new endpoint `GET /api/buses/summary`.)
3. **Another computed field:** add `priceLabel` to `BusResponse`, for example `"₹1200 per seat"`.
4. **Separate update DTO:** create `BusUpdateRequest` (without `busNumber`, because a bus number must not change after creation). Use it in `PUT /api/buses/{id}`.
5. Set `spring.jackson.deserialization.fail-on-unknown-properties=true`, test, and write one sentence about when you would prefer each setting.
6. Write `BusRequest` as a **normal class** (fields, constructor, getters, setters) in a scratch file and count the lines. Compare it with the record.
7. **Challenge:** research **MapStruct** and write 5 lines in your notebook on how `BusMapper` would look as a MapStruct `@Mapper` interface.
