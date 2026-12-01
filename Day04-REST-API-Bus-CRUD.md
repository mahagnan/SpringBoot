# Day 4: REST APIs and Bus CRUD (In-Memory)

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tool for testing:** Postman | **Builds on:** Day 3 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand what a **REST API** is and how to design clean URLs
- Use `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`
- Read input with `@PathVariable`, `@RequestParam` and `@RequestBody`
- Return correct HTTP status codes using `ResponseEntity`
- Build a full **CRUD API for Bus** (Create, Read, Update, Delete) and test every operation in Postman

### Output students will see

| Postman request | Result |
|---|---|
| `GET /api/buses` | List of 6 sample buses |
| `GET /api/buses?operator=srs&ac=false` | Filtered list (query parameters) |
| `GET /api/buses/2` | One bus (path variable) |
| `POST /api/buses` | New bus created, status **201 Created** |
| `PUT /api/buses/2` | Bus updated, status **200 OK** |
| `DELETE /api/buses/2` | Bus deleted, status **204 No Content** |
| `GET /api/buses/99` | **404 Not Found** with a JSON message |
| `http://localhost:8080/buses.html` | A **Bus Manager page**: table, filters, add form, edit price and delete buttons |

---

## 2. Concept Explanation

### 2.1 What is REST?

**REST** (Representational State Transfer) is a style for designing web APIs. The idea is simple:

- Everything is a **resource** (a bus, a city, a booking). Each resource has a **URL**.
- We use standard **HTTP methods** to act on the resource.
- Data travels as **JSON**.
- The server is **stateless**: every request carries everything the server needs. The server does not remember the previous request.

> **Analogy:** A library. Each book has a shelf location (the **URL**). You can look at it, add a new one, replace it or remove it (the **HTTP methods**).

### 2.2 URL design rules

| Rule | Good | Bad |
|---|---|---|
| Use **nouns**, not verbs | `/api/buses` | `/api/getBuses` |
| Use **plural** names | `/api/buses` | `/api/bus` |
| The HTTP method is the action | `DELETE /api/buses/5` | `/api/deleteBus?id=5` |
| One bus = collection + id | `/api/buses/5` | `/api/getBusById/5` |
| Filters go in the query string | `/api/buses?ac=true` | `/api/acBuses` |

### 2.3 CRUD and HTTP methods

| Operation | HTTP method | URL | Body? | Success status |
|---|---|---|---|---|
| **C**reate | `POST` | `/api/buses` | Yes (new bus JSON) | `201 Created` |
| **R**ead all | `GET` | `/api/buses` | No | `200 OK` |
| **R**ead one | `GET` | `/api/buses/{id}` | No | `200 OK` |
| **U**pdate | `PUT` | `/api/buses/{id}` | Yes (full bus JSON) | `200 OK` |
| **D**elete | `DELETE` | `/api/buses/{id}` | No | `204 No Content` |

### 2.4 Important HTTP status codes

| Code | Name | When we use it |
|---|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | A new resource was created (POST) |
| 204 | No Content | Success, nothing to return (DELETE) |
| 400 | Bad Request | Client sent wrong or unreadable data |
| 404 | Not Found | The resource does not exist |
| 405 | Method Not Allowed | Wrong HTTP method for that URL |
| 409 | Conflict | Duplicate data (for example the same bus number) |
| 415 | Unsupported Media Type | Client did not send JSON |
| 500 | Internal Server Error | Bug in our code |

### 2.5 The Spring annotations we use today

| Annotation | Meaning |
|---|---|
| `@RestController` | `@Controller` + `@ResponseBody`: every method returns data (JSON), not a view name |
| `@RequestMapping("/api/buses")` | Base URL for the whole class |
| `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` | Shortcuts for a method mapped to one HTTP method |
| `@PathVariable` | Reads a value from the **URL path**: `/api/buses/{id}` |
| `@RequestParam` | Reads a value from the **query string**: `?ac=true` |
| `@RequestBody` | Converts the **JSON body** of the request to a Java object |
| `ResponseEntity<T>` | Lets us control **status code, headers and body** of the response |

### 2.6 `@PathVariable` vs `@RequestParam` (students always confuse these)

| | `@PathVariable` | `@RequestParam` |
|---|---|---|
| URL | `/api/buses/5` | `/api/buses?ac=true&type=SLEEPER` |
| Purpose | **Which** resource (identity) | **Filter / option** (optional extras) |
| Usually required? | Yes | Often optional |

> Simple memory trick: **Path = "who"**, **Param = "how / which kind"**.

### 2.7 `@RequestBody` and JSON

When Postman sends:

```json
{ "busNumber": "TS10MN4321", "operatorName": "Morning Star Travels" }
```

Jackson creates a `Bus` object, using the **no-argument constructor and the setters**. So the model class needs both. Field names in JSON must match the Java field names.

### 2.8 `ResponseEntity`

Returning a plain object always gives `200 OK`. With `ResponseEntity` we choose:

```java
return ResponseEntity.ok(bus);                              // 200 + body
return ResponseEntity.status(HttpStatus.CREATED).body(bus); // 201 + body
return ResponseEntity.noContent().build();                  // 204, no body
return ResponseEntity.status(HttpStatus.NOT_FOUND).body(..);// 404 + body
```

### 2.9 Request flow for `GET /api/buses/2`

```
Postman
   |  GET /api/buses/2
   v
BusController.getBusById(2)        <- @PathVariable gives id = 2
   |
   v
BusService.getBusById(2)           <- business logic
   |
   v
BusRepository.findById(2)          <- looks in the in-memory map
   |
   v
Optional<Bus>  --> Service --> Controller
                                  |  found?  -> 200 OK + bus JSON
                                  |  missing -> 404 Not Found + message
                                  v
                               Postman
```

### 2.10 Important: the data is only in memory

Today the buses live in a Java `Map`. **When the app restarts, all changes are lost.** (With DevTools, every Ctrl + S restarts the app, so students will see the data reset.) This is intentional: tomorrow (Day 5) we move the data to MySQL, and only the repository will change.

---

## 3. Step-by-Step

1. Create `BusType.java` (enum) and `Bus.java` in the `model` package.
2. Create `BusRepository.java` in `repository`.
3. Create `BusService.java` in `service`.
4. Create `BusController.java` in `controller`.
5. Create `buses.html` in `src/main/resources/static`.
6. Make the small changes to `index.html` (shown in section 5.7).
7. Save and run. Test in Postman, then in the browser.

---

## 4. Project Structure (after Day 4)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 3.

```
busgo
├── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java
    │   │           ├── controller
    │   │           │   ├── HelloController.java
    │   │           │   ├── AppInfoController.java
    │   │           │   ├── CityController.java
    │   │           │   └── BusController.java            [NEW]  REST endpoints for Bus
    │   │           ├── service
    │   │           │   ├── CityService.java
    │   │           │   └── BusService.java               [NEW]  business logic for Bus
    │   │           ├── repository
    │   │           │   ├── CityRepository.java
    │   │           │   └── BusRepository.java            [NEW]  in-memory storage
    │   │           └── model
    │   │               ├── City.java
    │   │               ├── Bus.java                      [NEW]  Bus data class
    │   │               └── BusType.java                  [NEW]  SEATER / SLEEPER
    │   └── resources
    │       ├── application.properties
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           ├── index.html                            [CHANGED]  link to Bus Manager
    │           └── buses.html                            [NEW]  Bus Manager page
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 `BusType.java` (NEW)

**Path:** `src/main/java/com/busgo/model/BusType.java`

```java
package com.busgo.model;

public enum BusType {
    SEATER,
    SLEEPER
}
```

**Explanation:**

- An **enum** is a fixed list of allowed values. A bus is either `SEATER` or `SLEEPER`.
- In JSON we write it as a string in **capital letters**: `"busType": "SLEEPER"`.
- If a client sends an invalid value like `"FLYING"`, Spring returns **400 Bad Request** automatically.

---

### 5.2 `Bus.java` (NEW)

**Path:** `src/main/java/com/busgo/model/Bus.java`

```java
package com.busgo.model;

public class Bus {

    private Long id;
    private String busNumber;
    private String operatorName;
    private BusType busType;
    private boolean ac;
    private int totalSeats;
    private double pricePerSeat;

    // No-argument constructor: needed by Jackson to build the object from JSON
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
}
```

**Explanation:**

- Same pattern as `City` on Day 3: private fields, a no-arg constructor, getters and setters.
- `isAc()` becomes the JSON key `ac`.
- The second constructor does **not** take `id`, because the id is generated by the repository.
- This class will become a **JPA Entity** tomorrow.

---

### 5.3 `BusRepository.java` (NEW)

**Path:** `src/main/java/com/busgo/repository/BusRepository.java`

```java
package com.busgo.repository;

import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

import org.springframework.stereotype.Repository;

import com.busgo.model.Bus;
import com.busgo.model.BusType;

@Repository
public class BusRepository {

    // Our "database" for today: id -> Bus
    private final Map<Long, Bus> store = new ConcurrentHashMap<>();

    // Generates ids 1, 2, 3, ...
    private final AtomicLong idGenerator = new AtomicLong(0);

    public BusRepository() {
        // Sample data so that GET works from the first run
        save(new Bus("TS09AB1234", "VRL Travels",   BusType.SLEEPER, true,  36, 1200.0));
        save(new Bus("KA01CD5678", "SRS Travels",   BusType.SEATER,  false, 40,  650.0));
        save(new Bus("AP39EF9012", "Orange Tours",  BusType.SLEEPER, true,  30, 1500.0));
        save(new Bus("TS08GH3456", "Kaveri Travels", BusType.SEATER, true,  45,  900.0));
        save(new Bus("TN07IJ7890", "KPN Travels",   BusType.SLEEPER, false, 32, 1100.0));
        save(new Bus("MH12KL2345", "Neeta Travels", BusType.SEATER,  true,  40, 1000.0));
    }

    public List<Bus> findAll() {
        return store.values()
                .stream()
                .sorted(Comparator.comparing(Bus::getId))
                .toList();
    }

    public Optional<Bus> findById(Long id) {
        return Optional.ofNullable(store.get(id));
    }

    // Insert (id is null) or update (id exists)
    public Bus save(Bus bus) {
        if (bus.getId() == null) {
            bus.setId(idGenerator.incrementAndGet());
        }
        store.put(bus.getId(), bus);
        return bus;
    }

    // true if something was deleted
    public boolean deleteById(Long id) {
        return store.remove(id) != null;
    }
}
```

**Explanation:**

- `ConcurrentHashMap` is a thread-safe map. Many requests can arrive at the same time, and the repository is a **singleton** shared by all of them (Day 3).
- `AtomicLong` gives a **unique id** safely, even for simultaneous requests.
- `findAll()` sorts by id, because a hash map does not keep order.
- `findById()` returns `Optional<Bus>`: either a bus or "empty". This avoids returning `null`.
- `save()` works for both insert and update. **Spring Data JPA will use the same method names tomorrow** (`save`, `findById`, `findAll`, `deleteById`), so the next step feels familiar.

---

### 5.4 `BusService.java` (NEW)

**Path:** `src/main/java/com/busgo/service/BusService.java`

```java
package com.busgo.service;

import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;

import com.busgo.model.Bus;
import com.busgo.model.BusType;
import com.busgo.repository.BusRepository;

@Service
public class BusService {

    private final BusRepository busRepository;

    public BusService(BusRepository busRepository) {
        this.busRepository = busRepository;
    }

    // All buses, with optional filters. A null filter means "do not filter".
    public List<Bus> getAllBuses(String operator, Boolean ac, BusType type) {
        return busRepository.findAll()
                .stream()
                .filter(b -> operator == null || operator.isBlank()
                        || (b.getOperatorName() != null
                            && b.getOperatorName().toLowerCase().contains(operator.trim().toLowerCase())))
                .filter(b -> ac == null || b.isAc() == ac)
                .filter(b -> type == null || b.getBusType() == type)
                .toList();
    }

    public Optional<Bus> getBusById(Long id) {
        return busRepository.findById(id);
    }

    public boolean busNumberExists(String busNumber) {
        if (busNumber == null) {
            return false;
        }
        return busRepository.findAll()
                .stream()
                .anyMatch(b -> busNumber.trim().equalsIgnoreCase(b.getBusNumber()));
    }

    public Bus addBus(Bus bus) {
        bus.setId(null);   // ignore any id sent by the client; the repository generates it
        return busRepository.save(bus);
    }

    // Returns empty if the bus does not exist
    public Optional<Bus> updateBus(Long id, Bus updated) {
        return busRepository.findById(id).map(existing -> {
            existing.setBusNumber(updated.getBusNumber());
            existing.setOperatorName(updated.getOperatorName());
            existing.setBusType(updated.getBusType());
            existing.setAc(updated.isAc());
            existing.setTotalSeats(updated.getTotalSeats());
            existing.setPricePerSeat(updated.getPricePerSeat());
            return busRepository.save(existing);
        });
    }

    // Returns false if the bus does not exist
    public boolean deleteBus(Long id) {
        return busRepository.deleteById(id);
    }
}
```

**Explanation:**

- The **filter logic** (operator contains text, AC yes/no, bus type) is a business rule, so it lives in the service.
- Each `filter(...)` is skipped when its parameter is `null`. That is how **optional** query parameters work.
- `addBus` sets `id` to `null`, so a client can never choose its own id.
- `updateBus` uses `Optional.map(...)`: if the bus exists, update it and return it, otherwise return an empty `Optional`. The controller then decides between 200 and 404.

---

### 5.5 `BusController.java` (NEW)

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

import com.busgo.model.Bus;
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
    public List<Bus> getAllBuses(
            @RequestParam(name = "operator", required = false) String operator,
            @RequestParam(name = "ac", required = false) Boolean ac,
            @RequestParam(name = "type", required = false) BusType type) {
        return busService.getAllBuses(operator, ac, type);
    }

    // ---------- READ ONE ----------
    // GET /api/buses/2
    @GetMapping("/{id}")
    public ResponseEntity<?> getBusById(@PathVariable("id") Long id) {
        Optional<Bus> bus = busService.getBusById(id);
        if (bus.isPresent()) {
            return ResponseEntity.ok(bus.get());
        }
        return busNotFound(id);
    }

    // ---------- CREATE ----------
    // POST /api/buses   (JSON body)
    @PostMapping
    public ResponseEntity<?> addBus(@RequestBody Bus bus) {

        if (bus.getBusNumber() == null || bus.getBusNumber().isBlank()) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                    .body(Map.of("message", "busNumber is required"));
        }

        if (busService.busNumberExists(bus.getBusNumber())) {
            return ResponseEntity.status(HttpStatus.CONFLICT)
                    .body(Map.of("message", "Bus with number " + bus.getBusNumber() + " already exists"));
        }

        Bus saved = busService.addBus(bus);

        // Location header: URL of the newly created bus, e.g. /api/buses/7
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(saved.getId())
                .toUri();

        return ResponseEntity.created(location).body(saved);   // 201 Created
    }

    // ---------- UPDATE ----------
    // PUT /api/buses/2   (JSON body)
    @PutMapping("/{id}")
    public ResponseEntity<?> updateBus(@PathVariable("id") Long id, @RequestBody Bus bus) {
        Optional<Bus> updated = busService.updateBus(id, bus);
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

**Explanation (go through it method by method):**

- `@RequestMapping("/api/buses")` gives the base URL. Every method adds to it.
- **`getAllBuses`**: three `@RequestParam` values, all `required = false`. If the client does not send a parameter, the value is `null`, and the service skips that filter. `Boolean` (capital B) is used because a primitive `boolean` can never be `null`. Spring converts `type=SLEEPER` to the `BusType` enum automatically.
- **`getBusById`**: `@PathVariable("id")` takes the `2` from `/api/buses/2`. We return `200 OK` with the bus, or `404` with a JSON message.
- **`addBus`**: `@RequestBody` converts the JSON to a `Bus`.
  - missing bus number gives **400**
  - duplicate bus number gives **409 Conflict**
  - success gives **201 Created**, a **Location header** (the URL of the new bus) and the saved bus in the body
- **`updateBus`**: needs both the path id and the body. `200 OK` or `404`.
- **`deleteBus`**: `204 No Content` (success with no body), or `404`.
- We name the parameters explicitly (`name = "operator"`, `@PathVariable("id")`) so the code works regardless of compiler settings.
- `ResponseEntity<?>` lets one method return either a `Bus` or an error message. **On Day 9 we replace these manual checks with validation annotations and a global exception handler**, which makes the controller much cleaner.

---

### 5.6 `buses.html` (NEW): Bus Manager page

**Path:** `src/main/resources/static/buses.html`

This page uses all five API operations through JavaScript `fetch`, so students see GET, POST, PUT and DELETE working from a real page.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Bus Manager</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
        body { background: #f4f6f9; }
        header { background: #d84e55; color: white; padding: 18px 40px;
                 display: flex; justify-content: space-between; align-items: center; }
        header a { color: white; text-decoration: none; font-size: 14px; border: 1px solid white;
                   padding: 6px 14px; border-radius: 6px; }
        main { max-width: 1000px; margin: 30px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 22px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 25px; }
        .card h2 { margin-bottom: 14px; color: #333; font-size: 18px; }
        .row { display: flex; gap: 12px; flex-wrap: wrap; align-items: end; }
        .field { display: flex; flex-direction: column; min-width: 150px; flex: 1; }
        .field label { font-size: 12px; color: #666; margin-bottom: 4px; }
        input, select { padding: 9px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; }
        input[type=checkbox] { width: 20px; height: 20px; margin-top: 8px; }
        button { background: #d84e55; color: white; border: none; padding: 9px 16px;
                 border-radius: 6px; cursor: pointer; font-size: 14px; }
        button:hover { background: #b83c43; }
        button.small { padding: 5px 10px; font-size: 12px; margin-right: 4px; }
        button.grey { background: #777; }
        table { width: 100%; border-collapse: collapse; font-size: 14px; }
        th, td { padding: 10px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #fafafa; color: #555; }
        .tag { padding: 2px 8px; border-radius: 10px; font-size: 12px; color: white; }
        .ac { background: #2e9e4f; } .nonac { background: #888; }
        #msg { margin-bottom: 15px; padding: 10px 14px; border-radius: 6px; display: none; font-size: 14px; }
        #msg.ok { display: block; background: #e6f6ea; color: #1b6b32; }
        #msg.err { display: block; background: #fdecee; color: #b0262e; }
    </style>
</head>
<body>
    <header>
        <h2>&#128652; BusGo | Bus Manager</h2>
        <a href="/">&larr; Home</a>
    </header>

    <main>
        <div id="msg"></div>

        <!-- ADD BUS (POST) -->
        <div class="card">
            <h2>Add a new bus</h2>
            <form id="addForm" class="row">
                <div class="field"><label>Bus number</label><input id="busNumber" required placeholder="TS10MN4321"></div>
                <div class="field"><label>Operator</label><input id="operatorName" required placeholder="Morning Star Travels"></div>
                <div class="field"><label>Type</label>
                    <select id="busType"><option>SLEEPER</option><option>SEATER</option></select></div>
                <div class="field" style="min-width:60px; flex:0"><label>AC</label><input type="checkbox" id="ac" checked></div>
                <div class="field"><label>Total seats</label><input type="number" id="totalSeats" value="36" min="1"></div>
                <div class="field"><label>Price / seat</label><input type="number" id="pricePerSeat" value="1000" min="0"></div>
                <button type="submit">Add Bus</button>
            </form>
        </div>

        <!-- FILTERS + LIST (GET with query parameters) -->
        <div class="card">
            <h2>Buses</h2>
            <div class="row" style="margin-bottom:15px;">
                <div class="field"><label>Operator contains</label><input id="fOperator" placeholder="e.g. srs"></div>
                <div class="field"><label>AC</label>
                    <select id="fAc"><option value="">Any</option><option value="true">AC</option><option value="false">Non-AC</option></select></div>
                <div class="field"><label>Type</label>
                    <select id="fType"><option value="">Any</option><option>SLEEPER</option><option>SEATER</option></select></div>
                <button onclick="loadBuses()">Apply filters</button>
                <button class="grey" onclick="clearFilters()">Clear</button>
            </div>

            <table>
                <thead>
                    <tr><th>ID</th><th>Bus No</th><th>Operator</th><th>Type</th><th>AC</th><th>Seats</th><th>Price</th><th>Actions</th></tr>
                </thead>
                <tbody id="busTable"></tbody>
            </table>
        </div>
    </main>

    <script>
        const API = "/api/buses";
        let currentBuses = [];

        // Protects the page from HTML in user-entered text
        function esc(text) {
            const d = document.createElement("div");
            d.textContent = text == null ? "" : text;
            return d.innerHTML;
        }

        function showMessage(text, ok) {
            const msg = document.getElementById("msg");
            msg.textContent = text;
            msg.className = ok ? "ok" : "err";
            setTimeout(() => msg.className = "", 4000);
        }

        // Reads the error message our API sends, or a default one
        function showError(response, fallback) {
            response.json()
                .then(e => showMessage(e.message || fallback, false))
                .catch(() => showMessage(fallback + " (status " + response.status + ")", false));
        }

        // ---------- GET /api/buses?operator=..&ac=..&type=.. ----------
        function loadBuses() {
            const params = new URLSearchParams();
            const operator = document.getElementById("fOperator").value.trim();
            const ac = document.getElementById("fAc").value;
            const type = document.getElementById("fType").value;
            if (operator) params.append("operator", operator);
            if (ac) params.append("ac", ac);
            if (type) params.append("type", type);

            fetch(API + "?" + params.toString())
                .then(r => r.json())
                .then(buses => {
                    currentBuses = buses;
                    const body = document.getElementById("busTable");
                    body.innerHTML = "";
                    if (buses.length === 0) {
                        body.innerHTML = "<tr><td colspan='8'>No buses found</td></tr>";
                        return;
                    }
                    buses.forEach(b => {
                        body.innerHTML += `
                            <tr>
                                <td>${b.id}</td>
                                <td>${esc(b.busNumber)}</td>
                                <td>${esc(b.operatorName)}</td>
                                <td>${esc(b.busType)}</td>
                                <td><span class="tag ${b.ac ? 'ac' : 'nonac'}">${b.ac ? 'AC' : 'Non-AC'}</span></td>
                                <td>${b.totalSeats}</td>
                                <td>&#8377;${b.pricePerSeat}</td>
                                <td>
                                    <button class="small" onclick="editPrice(${b.id})">Edit price</button>
                                    <button class="small grey" onclick="deleteBus(${b.id})">Delete</button>
                                </td>
                            </tr>`;
                    });
                })
                .catch(() => showMessage("Could not load buses. Is the server running?", false));
        }

        function clearFilters() {
            document.getElementById("fOperator").value = "";
            document.getElementById("fAc").value = "";
            document.getElementById("fType").value = "";
            loadBuses();
        }

        // ---------- POST /api/buses ----------
        document.getElementById("addForm").addEventListener("submit", function (e) {
            e.preventDefault();
            const bus = {
                busNumber: document.getElementById("busNumber").value.trim(),
                operatorName: document.getElementById("operatorName").value.trim(),
                busType: document.getElementById("busType").value,
                ac: document.getElementById("ac").checked,
                totalSeats: Number(document.getElementById("totalSeats").value),
                pricePerSeat: Number(document.getElementById("pricePerSeat").value)
            };

            fetch(API, {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(bus)
            }).then(r => {
                if (r.status === 201) {
                    showMessage("Bus added successfully (201 Created)", true);
                    document.getElementById("addForm").reset();
                    loadBuses();
                } else {
                    showError(r, "Could not add bus");
                }
            });
        });

        // ---------- PUT /api/buses/{id} ----------
        function editPrice(id) {
            const bus = currentBuses.find(b => b.id === id);
            const input = prompt("New price per seat for " + bus.busNumber + ":", bus.pricePerSeat);
            if (input === null || input.trim() === "" || isNaN(input)) return;

            bus.pricePerSeat = Number(input);
            fetch(API + "/" + id, {
                method: "PUT",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(bus)
            }).then(r => {
                if (r.ok) {
                    showMessage("Price updated (200 OK)", true);
                    loadBuses();
                } else {
                    showError(r, "Could not update bus");
                }
            });
        }

        // ---------- DELETE /api/buses/{id} ----------
        function deleteBus(id) {
            if (!confirm("Delete bus " + id + "?")) return;
            fetch(API + "/" + id, { method: "DELETE" })
                .then(r => {
                    if (r.status === 204) {
                        showMessage("Bus deleted (204 No Content)", true);
                        loadBuses();
                    } else {
                        showError(r, "Could not delete bus");
                    }
                });
        }

        loadBuses();
    </script>
</body>
</html>
```

**Explanation:**

- **Filters** build a query string with `URLSearchParams` and call `GET /api/buses?...`. This is exactly the `@RequestParam` flow.
- **Add** sends a `POST` with `Content-Type: application/json` and a JSON body, which is exactly what `@RequestBody` expects. The page checks the status code: `201` means success, otherwise it shows our API's error message (for example the duplicate-number message).
- **Edit price** sends `PUT /api/buses/{id}` with the full bus (PUT replaces the whole resource, so we send all fields).
- **Delete** sends `DELETE` and checks for `204`.
- `esc()` stops a user from injecting HTML into the table. It is a small habit worth teaching early.

---

### 5.7 `index.html` (CHANGED, two small edits)

**Path:** `src/main/resources/static/index.html`

**Edit 1:** In the **API Tester** card, add one more button after the `/api/cities/popular` button:

```html
<button onclick="callApi('/api/buses', 'json')">/api/buses</button>
```

**Edit 2:** Add a new card in `<main>`, just before the API Tester card:

```html
<!-- Day 4: link to Bus Manager -->
<div class="card">
    <h2>Bus Manager</h2>
    <p>Add, view, filter, update and delete buses using our REST API.</p>
    <br>
    <a href="/buses.html"><button>Open Bus Manager</button></a>
</div>
```

---

## 6. How to Run and Test in Postman

Run the app (dev profile). Base URL: `http://localhost:8080`

### 6.1 `GET /api/buses` (read all)

Status: **200 OK**. The response contains 6 buses. The first one:

```json
[
    {
        "id": 1,
        "busNumber": "TS09AB1234",
        "operatorName": "VRL Travels",
        "busType": "SLEEPER",
        "ac": true,
        "totalSeats": 36,
        "pricePerSeat": 1200.0
    }
]
```

### 6.2 `GET /api/buses/2` (read one, `@PathVariable`)

Status: **200 OK**

```json
{
    "id": 2,
    "busNumber": "KA01CD5678",
    "operatorName": "SRS Travels",
    "busType": "SEATER",
    "ac": false,
    "totalSeats": 40,
    "pricePerSeat": 650.0
}
```

### 6.3 Filters (`@RequestParam`)

| URL | Expected result |
|---|---|
| `/api/buses?ac=true&type=SLEEPER` | Buses **1** and **3** |
| `/api/buses?operator=srs` | Bus **2** only |
| `/api/buses?operator=travels` | Buses 1, 2, 4, 5, 6 (everything with "travels" in the operator name) |
| `/api/buses?type=SEATER&ac=false` | Bus **2** only |

In Postman, use the **Params** tab to add `key / value` pairs and watch the URL change.

### 6.4 `POST /api/buses` (create)

- Method: `POST`, URL: `http://localhost:8080/api/buses`
- **Body → raw → JSON**:

```json
{
    "busNumber": "TS10MN4321",
    "operatorName": "Morning Star Travels",
    "busType": "SLEEPER",
    "ac": true,
    "totalSeats": 36,
    "pricePerSeat": 1350.0
}
```

Response: **201 Created**

- Body: the saved bus with `"id": 7`
- **Headers tab** shows: `Location: http://localhost:8080/api/buses/7`

Then run `GET /api/buses/7` to confirm.

### 6.5 `PUT /api/buses/2` (update)

- Method: `PUT`, URL: `http://localhost:8080/api/buses/2`
- Body:

```json
{
    "busNumber": "KA01CD5678",
    "operatorName": "SRS Travels",
    "busType": "SEATER",
    "ac": true,
    "totalSeats": 40,
    "pricePerSeat": 799.0
}
```

Response: **200 OK** with the updated bus (now AC, price 799).

### 6.6 `DELETE /api/buses/2`

Response: **204 No Content** (empty body). Then `GET /api/buses/2` gives 404.

### 6.7 Error cases (very important to test)

| Request | Response |
|---|---|
| `GET /api/buses/99` | **404** `{"message": "Bus not found with id 99"}` |
| `PUT /api/buses/99` (any body) | **404** `{"message": "Bus not found with id 99"}` |
| `DELETE /api/buses/99` | **404** `{"message": "Bus not found with id 99"}` |
| `POST /api/buses` with an **existing** bus number `TS09AB1234` | **409** `{"message": "Bus with number TS09AB1234 already exists"}` |
| `POST /api/buses` with `{}` (empty body) | **400** `{"message": "busNumber is required"}` |
| `POST /api/buses` with `"busType": "FLYING"` | **400 Bad Request** (JSON parse error, from Spring) |
| `GET /api/buses/abc` | **400 Bad Request** (`abc` cannot be converted to a number) |

### 6.8 Test in the browser

1. Open `http://localhost:8080/buses.html`
2. See the table with 6 buses
3. Try the filters (operator `srs`, AC = Non-AC, Type = SLEEPER)
4. Add a bus. Then try adding the **same bus number again** and read the red error message
5. Click **Edit price** and change a price
6. Click **Delete** and confirm
7. In the console, notice that there is **nothing to see**: the controller is quiet, because there is no logging yet (Day 11)

---

## 7. Live Demos for the Class

### Demo 1: Same URL, different method

Call `/api/buses` with `GET` (returns a list), then with `POST` (creates a bus). Then call `PATCH /api/buses` and observe **405 Method Not Allowed**. The URL identifies the resource, and the method identifies the action.

### Demo 2: The data resets on restart

1. Delete two buses and add one.
2. Press **Ctrl + S** on any file. DevTools restarts the app.
3. `GET /api/buses` shows the **original 6 buses again**.
4. Ask: *"Where is the data stored? What do we need?"* This leads naturally to **MySQL tomorrow**.

### Demo 3: 415 Unsupported Media Type

In Postman, set **Body → raw → Text** (not JSON) and send a `POST`. Response: **415**. Explain that `@RequestBody` needs `Content-Type: application/json`.

### Demo 4: Forget `@RequestBody`

1. Remove `@RequestBody` from `addBus(...)` and send a valid JSON.
2. The bus is created with **all fields null/0**. Spring did not read the body.
3. Put `@RequestBody` back.

### Demo 5: PathVariable vs RequestParam

Open `/api/buses/1` and `/api/buses?operator=vrl` side by side. Ask students: *"Which one identifies a bus, and which one filters buses?"*

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| **415** Unsupported Media Type | Body not sent as JSON | Postman: Body → raw → **JSON**, and header `Content-Type: application/json` |
| **400** `JSON parse error` | Invalid JSON (trailing comma, missing quotes), or an invalid enum value | Check the JSON. Use `SEATER` or `SLEEPER` in capitals. |
| **405** Method Not Allowed | URL exists but not for that HTTP method | Check the method (for example `POST /api/buses/2` is not defined) |
| **404** with an HTML or empty body | Wrong URL (typo, missing `/api`) | Check the base URL and path |
| Fields are `null` / `0` after POST | `@RequestBody` missing, or the Bus class has no setters or no-arg constructor | Add the annotation, and keep both in the model |
| `MethodArgumentTypeMismatchException` | `/api/buses/abc` (text where a number was expected) | Send a number for the id |
| `Ambiguous mapping` on startup | Two methods with the same method and URL | Make the URLs different |
| Changes lost after restart | The data is in memory | Expected today. Fixed on Day 5 with MySQL. |
| `Name for argument of type [...] not specified` | `@PathVariable` / `@RequestParam` without a name and the compiler `-parameters` flag is off | Write the name explicitly, as in our code |
| Filter by `ac=yes` fails with 400 | Boolean must be `true` or `false` | Use `true` / `false` |

---

## 9. Recap

- **REST**: resources identified by URLs, actions given by HTTP methods, data as JSON
- Use **plural nouns** in URLs: `/api/buses`, `/api/buses/{id}`
- **CRUD** = `POST` (create), `GET` (read), `PUT` (update), `DELETE` (delete)
- `@PathVariable` = identity in the path. `@RequestParam` = filters in the query string. `@RequestBody` = JSON body to Java object.
- `ResponseEntity` controls the **status code**, headers and body: `200`, `201 + Location`, `204`, `400`, `404`, `409`
- `Optional` lets the service say "found / not found" without returning `null`
- The **Controller → Service → Repository** layers from Day 3 are used again, with the same structure for every feature
- Method names `save`, `findById`, `findAll`, `deleteById` in our repository match Spring Data JPA, so Day 5 will be an easy upgrade

---

## 10. Interview Questions

1. What is REST? What are the REST constraints you remember (stateless, client-server, uniform interface)?
2. What is the difference between `@Controller` and `@RestController`?
3. What is the difference between `@PathVariable` and `@RequestParam`?
4. What does `@RequestBody` do? What does Spring use to convert JSON to an object?
5. What is the difference between `PUT` and `POST`? Between `PUT` and `PATCH`?
6. Which HTTP status code do you return after creating a resource? Which header goes with it?
7. What is `ResponseEntity`? Why do we use it instead of returning the object directly?
8. What is the difference between `200 OK` and `204 No Content`?
9. When do we return `400`, `404` and `409`?
10. Is `GET` safe and idempotent? What about `DELETE`?
11. Why did we use `ConcurrentHashMap` and `AtomicLong` in the repository?
12. Why does the service return `Optional<Bus>` instead of `null`?

---

## 11. Homework

1. Add `GET /api/buses/count` that returns `{"count": N}` (logic in the service, controller only calls it).
2. Add two more `@RequestParam` filters: `minPrice` and `maxPrice` (type `Double`, both optional). Test `?minPrice=800&maxPrice=1200`.
3. Add `PATCH /api/buses/{id}/price?newPrice=900` that changes **only the price** and returns the updated bus (or 404).
4. In `PUT`, return **409** if the new bus number already belongs to a **different** bus.
5. Day 3 follow-up: add `@RequestParam(name = "state", required = false)` to `GET /api/cities` so that `/api/cities?state=Maharashtra` returns only Maharashtra cities. Put the logic in `CityService`.
6. Test every endpoint in Postman, then **create a Postman Collection** named `BusGo` and save all the requests in it (we will keep adding to it each day).
7. **Challenge:** add a `sort` parameter: `GET /api/buses?sort=price` sorts by price ascending, and `?sort=seats` sorts by total seats.
