# Day 3: IoC, Dependency Injection and Layered Architecture

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Builds on:** Day 2 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand **IoC (Inversion of Control)** and **DI (Dependency Injection)** in simple words
- Know the stereotype annotations: `@Component`, `@Service`, `@Repository`, `@RestController`
- Build the three-layer structure of BusGo: **Controller → Service → Repository**
- Use **constructor injection** (the recommended way)
- Serve a list of cities from the service layer

### Output students will see

| What | Output |
|---|---|
| `GET http://localhost:8080/api/cities` | JSON list of all cities (sorted by name) |
| `GET http://localhost:8080/api/cities/popular` | JSON list of popular cities only |
| Landing page | **From** and **To** dropdowns filled with cities, and a "Popular Cities" button |
| Eclipse console at startup | Log lines proving that **Spring created** the repository, service and controller objects for us |

---

## 2. Concept Explanation

### 2.1 The problem: objects that create other objects

Students already know this style from core Java:

```java
public class CityController {
    // The controller creates its own service using new
    CityService cityService = new CityService();
}

public class CityService {
    // The service creates its own repository using new
    CityRepository cityRepository = new CityRepository();
}
```

Problems with this style:

| Problem | Meaning |
|---|---|
| **Tight coupling** | `CityController` is locked to one exact `CityService`. To change it, we must edit the controller. |
| **Hard to test** | We cannot replace the real repository with a fake one during testing. |
| **Hard to manage** | Who decides how many objects exist? Who creates them first? Every class repeats the work. |
| **Configuration scattered** | Creating objects with many parameters (DB connection, etc.) is repeated everywhere. |

### 2.2 IoC: Inversion of Control

**Normal control:** my class creates and controls its own objects.
**Inverted control:** I give the job of creating and managing objects to someone else, the **Spring container**.

> **Analogy:** In a restaurant you do not go into the kitchen to cook your own food. You **order**, and the restaurant **delivers**. Spring is the restaurant. You only say what you need.

The Spring container is also called the **ApplicationContext**. The objects it creates and manages are called **beans**.

### 2.3 DI: Dependency Injection

- A **dependency** is an object that another class needs. `CityController` **depends on** `CityService`.
- **Injection** means Spring **hands** that object to the class from outside. The class does not create it.

**Without DI**

```java
public CityController() {
    this.cityService = new CityService();     // I create it myself
}
```

**With DI**

```java
public CityController(CityService cityService) {   // Spring gives it to me
    this.cityService = cityService;
}
```

> **IoC is the idea. DI is the way Spring implements that idea.**

### 2.4 How Spring does it (step by step)

When the app starts:

1. `@SpringBootApplication` → `@ComponentScan` scans the package `com.busgo` and sub-packages.
2. It finds classes marked `@Repository`, `@Service`, `@RestController` and so on.
3. It **creates an object (bean)** of each, one time, and keeps them in the container.
4. If a bean needs another bean (a constructor parameter), Spring **creates the needed one first** and passes it in.

```
        +-------------------- Spring Container (ApplicationContext) --------------------+
        |                                                                               |
        |   CityRepository  ---injected into--->  CityService  ---injected into--->     |
        |      (bean 1)                             (bean 2)                            |
        |                                                          CityController       |
        |                                                            (bean 3)           |
        +-------------------------------------------------------------------------------+
```

Spring works out the order itself: **Repository → Service → Controller**.

### 2.5 Stereotype annotations

These annotations tell Spring: **"create and manage an object of this class."**

| Annotation | Used on | Meaning |
|---|---|---|
| `@Component` | Any class | Generic bean. The parent of the others. |
| `@RestController` | Web layer | Handles HTTP requests and returns data (JSON/text) |
| `@Service` | Business logic layer | Holds business rules |
| `@Repository` | Data access layer | Talks to the data source (database) |

`@Service`, `@Repository` and `@RestController` are all special forms of `@Component`. They behave the same for bean creation, but the **name tells readers the role** of the class, and some give extra features (for example, `@Repository` translates database exceptions, which we use from Day 5).

### 2.6 Three ways to inject

| Type | Example | Verdict |
|---|---|---|
| **Constructor injection** | `public CityService(CityRepository repo)` | **Recommended.** Fields can be `final`, easy to test, never null. |
| Setter injection | `@Autowired public void setRepo(...)` | For optional dependencies only |
| Field injection | `@Autowired private CityRepository repo;` | Short, but hard to test. Avoid in real projects. |

Notes:

- If a class has **only one constructor**, `@Autowired` is **not needed**. Spring uses it automatically. (This is how `Environment` came into `AppInfoController` on Day 2.)
- We use **constructor injection** everywhere in BusGo.

### 2.7 Bean scope: singleton by default

Spring creates **one object** of each bean and shares it everywhere. This is called **singleton scope**.

> Because a bean is shared by many requests at the same time, **do not store request-specific data in fields** of a controller or service.

### 2.8 Layered architecture

Real projects divide code into layers. Each layer has **one job**:

```
   Browser / Postman / Frontend
              |
              v
   +--------------------------+
   |   CONTROLLER layer       |   Receives the request, calls the service, returns the response
   +--------------------------+
              |
              v
   +--------------------------+
   |   SERVICE layer          |   Business logic and rules (sorting, filtering, validations)
   +--------------------------+
              |
              v
   +--------------------------+
   |   REPOSITORY layer       |   Reads and writes data (today: in-memory list, from Day 5: MySQL)
   +--------------------------+
              |
              v
          Data source
```

**Rules for the layers:**

| Layer | Should do | Should NOT do |
|---|---|---|
| Controller | Accept request, call service, return response | Business logic, or touching the repository directly |
| Service | Business rules and decisions | Handle HTTP details |
| Repository | Fetch and store data | Business rules |

Controller never skips the service. The flow is always **Controller → Service → Repository**.

> **Why do this today with a simple list?** On Day 5 we replace the in-memory list with MySQL. Only the **repository** changes. The controller and the service stay exactly the same. That is the benefit of layers.

---

## 3. Step-by-Step

1. Create three new packages under `com.busgo`: `model`, `repository`, `service` (the `controller` package exists already).
   Right-click `src/main/java` → **New → Package**.
2. Create the class `City` in `model`.
3. Create `CityRepository` in `repository`.
4. Create `CityService` in `service`.
5. Create `CityController` in `controller`.
6. Replace `index.html` with the new version.
7. Save and run (DevTools restarts the app if it is already running).

---

## 4. Project Structure (after Day 3)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 2.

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
    │   │           │   └── CityController.java           [NEW]  web layer
    │   │           ├── service
    │   │           │   └── CityService.java              [NEW]  business layer
    │   │           ├── repository
    │   │           │   └── CityRepository.java           [NEW]  data layer (in-memory)
    │   │           └── model
    │   │               └── City.java                     [NEW]  the City data class
    │   └── resources
    │       ├── application.properties
    │       ├── application-dev.properties
    │       ├── application-prod.properties
    │       ├── banner.txt
    │       └── static
    │           └── index.html                            [CHANGED]  city dropdowns
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 5. All Code Files with Explanation

### 5.1 `City.java` (NEW): model

**Path:** `src/main/java/com/busgo/model/City.java`

```java
package com.busgo.model;

public class City {

    private Long id;
    private String name;
    private String state;
    private boolean popular;

    public City() {
    }

    public City(Long id, String name, String state, boolean popular) {
        this.id = id;
        this.name = name;
        this.state = state;
        this.popular = popular;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getState() {
        return state;
    }

    public void setState(String state) {
        this.state = state;
    }

    public boolean isPopular() {
        return popular;
    }

    public void setPopular(boolean popular) {
        this.popular = popular;
    }
}
```

**Explanation:**

- A plain Java class (POJO) that represents one city. It is **not** a bean, so it has no annotation. We create `City` objects ourselves with `new`, because they are **data**, not services.
- **Getters are required.** Jackson (the JSON library) uses the getters to convert the object into JSON. Without them, you get an empty `{}` or an error.
- `isPopular()` becomes the JSON key `popular`.
- On Day 11 we remove all this boilerplate using Lombok. Today we write it by hand so students see what Lombok will later generate.

---

### 5.2 `CityRepository.java` (NEW): data layer

**Path:** `src/main/java/com/busgo/repository/CityRepository.java`

```java
package com.busgo.repository;

import java.util.ArrayList;
import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Repository;

import com.busgo.model.City;

@Repository
public class CityRepository {

    private static final Logger log = LoggerFactory.getLogger(CityRepository.class);

    private final List<City> cities = new ArrayList<>();

    public CityRepository() {
        log.info("CityRepository object created by Spring");

        cities.add(new City(1L, "Hyderabad", "Telangana", true));
        cities.add(new City(2L, "Bangalore", "Karnataka", true));
        cities.add(new City(3L, "Chennai", "Tamil Nadu", true));
        cities.add(new City(4L, "Mumbai", "Maharashtra", true));
        cities.add(new City(5L, "Pune", "Maharashtra", true));
        cities.add(new City(6L, "Delhi", "Delhi", true));
        cities.add(new City(7L, "Kolkata", "West Bengal", false));
        cities.add(new City(8L, "Vijayawada", "Andhra Pradesh", false));
        cities.add(new City(9L, "Visakhapatnam", "Andhra Pradesh", false));
        cities.add(new City(10L, "Goa", "Goa", false));
    }

    public List<City> findAll() {
        // Return a copy, so outside code cannot change our internal list
        return new ArrayList<>(cities);
    }
}
```

**Explanation:**

- `@Repository` tells Spring: **create one object of this class and manage it**.
- The "database" today is just an `ArrayList` filled in the constructor. On Day 5 this class is replaced with a real MySQL repository.
- `findAll()` is the **only** way the outside world reads the data. It returns a **copy** to protect our list.
- The `log.info(...)` line in the constructor is for the class demo: we never write `new CityRepository()`, yet the log line appears at startup. **That is Spring creating the object.**

---

### 5.3 `CityService.java` (NEW): business layer

**Path:** `src/main/java/com/busgo/service/CityService.java`

```java
package com.busgo.service;

import java.util.Comparator;
import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import com.busgo.model.City;
import com.busgo.repository.CityRepository;

@Service
public class CityService {

    private static final Logger log = LoggerFactory.getLogger(CityService.class);

    private final CityRepository cityRepository;

    // Constructor injection: Spring passes the CityRepository bean here
    public CityService(CityRepository cityRepository) {
        this.cityRepository = cityRepository;
        log.info("CityService object created by Spring (CityRepository injected)");
    }

    // Business rule: cities are always shown in alphabetical order
    public List<City> getAllCities() {
        return cityRepository.findAll()
                .stream()
                .sorted(Comparator.comparing(City::getName))
                .toList();
    }

    // Business rule: only popular cities, in alphabetical order
    public List<City> getPopularCities() {
        return getAllCities()
                .stream()
                .filter(City::isPopular)
                .toList();
    }
}
```

**Explanation:**

- `@Service` marks the business layer bean.
- The **constructor** asks for a `CityRepository`. Spring sees this, finds the repository bean, and passes it in. **This is dependency injection.**
- The field is `private final`. With constructor injection it can never be null.
- The sorting and the "popular" filter are **business rules**. They belong in the service, not in the controller and not in the repository.
- The service calls only the repository. It knows nothing about HTTP.

---

### 5.4 `CityController.java` (NEW): web layer

**Path:** `src/main/java/com/busgo/controller/CityController.java`

```java
package com.busgo.controller;

import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.busgo.model.City;
import com.busgo.service.CityService;

@RestController
@RequestMapping("/api/cities")
public class CityController {

    private static final Logger log = LoggerFactory.getLogger(CityController.class);

    private final CityService cityService;

    // Constructor injection: Spring passes the CityService bean here
    public CityController(CityService cityService) {
        this.cityService = cityService;
        log.info("CityController object created by Spring (CityService injected)");
    }

    // GET http://localhost:8080/api/cities
    @GetMapping
    public List<City> getAllCities() {
        return cityService.getAllCities();
    }

    // GET http://localhost:8080/api/cities/popular
    @GetMapping("/popular")
    public List<City> getPopularCities() {
        return cityService.getPopularCities();
    }
}
```

**Explanation:**

- `@RequestMapping("/api/cities")` on the class gives the base URL.
- `@GetMapping` with **no path** handles `GET /api/cities`.
- `@GetMapping("/popular")` handles `GET /api/cities/popular`.
- The controller has **no logic**. It only calls the service and returns the result. Spring Boot converts the `List<City>` to a JSON array automatically.
- The controller never touches `CityRepository`. The flow is **Controller → Service → Repository**.

---

### 5.5 `index.html` (CHANGED)

**Path:** `src/main/resources/static/index.html`

The page now has a **RedBus-style search box** with From and To dropdowns filled from `/api/cities`. The search button is not active yet (it is added on Day 8). All earlier features remain.

> If you added the "About" button (Day 1 homework) or the orange TESTING badge (Day 2 homework), keep them in your file.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Book Bus Tickets</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
        body { background: #f4f6f9; }
        header { background: #d84e55; color: white; padding: 20px 40px;
                 display: flex; justify-content: space-between; align-items: center; }
        header h1 { font-size: 28px; }
        header p { margin-top: 5px; opacity: 0.9; }
        #envBadge { padding: 8px 16px; border-radius: 20px; font-weight: bold;
                    font-size: 14px; background: #888; color: white; }
        .env-dev  { background: #2e9e4f !important; }
        .env-prod { background: #111 !important; }
        main { max-width: 800px; margin: 40px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 25px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 25px; }
        .card h2 { margin-bottom: 12px; color: #333; }
        .search-row { display: flex; gap: 15px; flex-wrap: wrap; align-items: end; }
        .field { flex: 1; min-width: 180px; }
        .field label { display: block; font-size: 13px; color: #666; margin-bottom: 5px; }
        select { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 15px; }
        button { background: #d84e55; color: white; border: none; padding: 10px 20px;
                 border-radius: 6px; cursor: pointer; font-size: 15px; margin: 0 10px 10px 0; }
        button:hover { background: #b83c43; }
        button.disabled { background: #bbb; cursor: not-allowed; }
        .chips { margin-top: 15px; }
        .chip { display: inline-block; background: #fdecee; color: #d84e55; padding: 6px 14px;
                border-radius: 20px; margin: 0 8px 8px 0; font-size: 14px; }
        pre { background: #272822; color: #a6e22e; padding: 15px; border-radius: 6px;
              margin-top: 10px; min-height: 60px; overflow-x: auto; }
    </style>
</head>
<body>
    <header>
        <div>
            <h1>&#128652; BusGo</h1>
            <p>Your journey starts here</p>
        </div>
        <div id="envBadge">Loading...</div>
    </header>

    <main>
        <!-- Day 3: search box (cities come from the API) -->
        <div class="card">
            <h2>Where are you travelling?</h2>
            <div class="search-row">
                <div class="field">
                    <label for="fromCity">FROM</label>
                    <select id="fromCity"><option>Loading...</option></select>
                </div>
                <div class="field">
                    <label for="toCity">TO</label>
                    <select id="toCity"><option>Loading...</option></select>
                </div>
                <button class="disabled" title="Coming on Day 8">Search Buses</button>
            </div>
            <div class="chips" id="popularChips"></div>
        </div>

        <!-- API tester -->
        <div class="card">
            <h2>API Tester</h2>
            <button onclick="callApi('/api/hello', 'text')">/api/hello</button>
            <button onclick="callApi('/api/status', 'json')">/api/status</button>
            <button onclick="callApi('/api/info', 'json')">/api/info</button>
            <button onclick="callApi('/api/cities', 'json')">/api/cities</button>
            <button onclick="callApi('/api/cities/popular', 'json')">/api/cities/popular</button>
            <pre id="output">Output will appear here...</pre>
        </div>
    </main>

    <script>
        const output = document.getElementById("output");
        const badge = document.getElementById("envBadge");

        // One function to call any API
        function callApi(url, type) {
            fetch(url)
                .then(response => type === 'text' ? response.text() : response.json())
                .then(data => output.textContent = type === 'text' ? data : JSON.stringify(data, null, 2))
                .catch(err => output.textContent = "Error: " + err);
        }

        // Environment badge (Day 2)
        function loadEnvironment() {
            fetch("/api/info")
                .then(response => response.json())
                .then(data => {
                    badge.textContent = data.environment + "  |  port " + data.serverPort;
                    if (data.environment === "DEVELOPMENT") badge.classList.add("env-dev");
                    if (data.environment === "PRODUCTION")  badge.classList.add("env-prod");
                })
                .catch(() => badge.textContent = "Server not reachable");
        }

        // Fill the From and To dropdowns with cities (Day 3)
        function loadCities() {
            fetch("/api/cities")
                .then(response => response.json())
                .then(cities => {
                    const from = document.getElementById("fromCity");
                    const to = document.getElementById("toCity");
                    from.innerHTML = "";
                    to.innerHTML = "";
                    cities.forEach((city, index) => {
                        from.add(new Option(city.name, city.id));
                        to.add(new Option(city.name, city.id));
                    });
                    // Default: different cities in From and To
                    if (cities.length > 1) to.selectedIndex = 1;
                });
        }

        // Show popular cities as chips (Day 3)
        function loadPopularCities() {
            fetch("/api/cities/popular")
                .then(response => response.json())
                .then(cities => {
                    const box = document.getElementById("popularChips");
                    box.innerHTML = "<small>Popular cities:</small><br>";
                    cities.forEach(city => {
                        box.innerHTML += `<span class="chip">${city.name}</span>`;
                    });
                });
        }

        loadEnvironment();
        loadCities();
        loadPopularCities();
    </script>
</body>
</html>
```

**Explanation:**

- The dropdowns and the popular chips are filled by calling **our own API**. The page has no hard-coded cities. Change the data in the repository, and the page changes.
- The five buttons now use one function, `callApi(url, type)`, which keeps the JavaScript short.
- The Search button is greyed out on purpose. It becomes active on Day 8 when we build the bus search.

---

## 6. How to Run and Test

### 6.1 Check the startup console

Run the app (or save a file and let DevTools restart). Find these lines:

```
INFO ... c.b.repository.CityRepository   : CityRepository object created by Spring
INFO ... c.b.service.CityService         : CityService object created by Spring (CityRepository injected)
INFO ... c.b.controller.CityController   : CityController object created by Spring (CityService injected)
```

**Point out to students:**

1. We never wrote `new CityRepository()`, `new CityService(...)` or `new CityController(...)`. Spring created them.
2. The order is **Repository → Service → Controller**. Spring worked out the order itself, because each class needs the previous one.

### 6.2 Test in Postman

**Request 1:** `GET http://localhost:8080/api/cities`

```json
[
    {
        "id": 2,
        "name": "Bangalore",
        "state": "Karnataka",
        "popular": true
    },
    {
        "id": 3,
        "name": "Chennai",
        "state": "Tamil Nadu",
        "popular": true
    },
    {
        "id": 6,
        "name": "Delhi",
        "state": "Delhi",
        "popular": true
    },
    {
        "id": 10,
        "name": "Goa",
        "state": "Goa",
        "popular": false
    },
    {
        "id": 1,
        "name": "Hyderabad",
        "state": "Telangana",
        "popular": true
    }
]
```

(The real response has all **10** cities, sorted A to Z. Only the first 5 are shown here.)

**Request 2:** `GET http://localhost:8080/api/cities/popular`

Returns **6** cities: Bangalore, Chennai, Delhi, Hyderabad, Mumbai, Pune.

### 6.3 Test in the browser

Open `http://localhost:8080/`:

- The **From** and **To** dropdowns contain all 10 cities in alphabetical order
- Below the search box, 6 **popular city chips** appear
- Click each API Tester button and compare the output with Postman

---

## 7. Live Demos for the Class

### Demo 1: What happens without DI (the classic `new` mistake)

1. In `CityController`, **replace** the constructor with:

```java
private final CityService cityService = new CityService(null);
```

2. Call `/api/cities`. You get a **500 error**, and the console shows a `NullPointerException` (because the service's repository is `null`).
3. Explain: if we create objects with `new`, Spring does **not** know about them, so it cannot inject anything. **Always let Spring create beans.**
4. Restore the original constructor.

### Demo 2: Remove `@Service` and see the failure

1. Remove `@Service` from `CityService`. Save.
2. The app **fails to start** with a message like:

```
Parameter 0 of constructor in com.busgo.controller.CityController required a bean of type
'com.busgo.service.CityService' that could not be found.
```

3. Explain: without the annotation, no bean was created, so Spring has nothing to inject. Put `@Service` back.

### Demo 3: Singleton proof

Temporarily add this method to `CityController`:

```java
@GetMapping("/hash")
public String hash() {
    return "CityService object id: " + System.identityHashCode(cityService);
}
```

Call `/api/cities/hash` three times. The number is **always the same**, because there is only **one** `CityService` object shared by all requests. Remove the method afterwards.

### Demo 4: Why DI makes change easy (interface idea, preview for later)

Show on the board only (do not add to the project): if `CityService` depended on an **interface** `CityRepository`, then on Day 5 we could swap `InMemoryCityRepository` for `MySqlCityRepository` and the service would not need any change. This is exactly the idea behind Spring Data JPA, which we use from Day 5.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `required a bean of type '...' that could not be found` | Missing `@Service` / `@Repository` / `@Component`, or the class is outside `com.busgo` | Add the annotation, and keep the class under `com.busgo` |
| `NullPointerException` on `cityService` | Object created with `new`, so no injection happened | Let Spring inject it through the constructor |
| 404 on `/api/cities` | Controller not scanned, or the URL is wrong | Check `@RestController`, the package, and the URL spelling |
| Empty JSON `{}` or `HttpMessageNotWritableException` | The `City` class has no getters | Add getters for all fields |
| `Ambiguous mapping. Cannot map ... method` | Two methods have the same URL and HTTP method | Give each method a unique URL |
| `The dependencies of some of the beans form a cycle` | Class A needs B and B needs A (circular dependency) | Redesign: move the shared code into a third class |
| Dropdowns show "Loading..." forever | JS error or the API failed | Open browser **F12 → Console / Network** and read the error |
| Port or old data after changes | An old run is still active | Stop the old run in the Console, then run again |

---

## 9. Recap

- **IoC:** we give the job of creating and managing objects to Spring
- **DI:** Spring passes the objects a class needs from outside. **Constructor injection is the best way.**
- **Bean:** an object created and managed by the Spring container (one shared **singleton** by default)
- `@Component`, `@Service`, `@Repository`, `@RestController` tell Spring to create a bean
- `@ComponentScan` (inside `@SpringBootApplication`) finds them in `com.busgo` and sub-packages
- **Layers:** Controller (web) → Service (business logic) → Repository (data). One job per layer, and no skipping.
- BusGo now has its first layered feature: **City list**, which is the base of the bus search (From / To)

---

## 10. Interview Questions

1. What is IoC? What is DI? How are they related?
2. What is a Spring bean?
3. What is the Spring container (ApplicationContext)?
4. What are the types of dependency injection? Which one is recommended and why?
5. What is the difference between `@Component`, `@Service` and `@Repository`?
6. What is the default scope of a Spring bean?
7. Is `@Autowired` required on a constructor? When is it not required?
8. What is a circular dependency? How can you avoid it?
9. Why do we divide an application into controller, service and repository layers?
10. What happens if you create an object of a service class with `new` instead of letting Spring inject it?

---

## 11. Homework

1. Add a `GET /api/cities/count` endpoint that returns the **total number of cities** (the logic goes in the service, the controller only calls it).
2. Add three more cities of your choice (for example Nagpur, Coimbatore, Mysore) in `CityRepository`. Check that the dropdowns update without any HTML change.
3. Add a service method `getCitiesByState(String state)` and test it by calling it for `"Maharashtra"` from the controller with a fixed value (we will accept the state as a URL parameter on Day 4).
4. In the console, find the order in which the three beans are created. Write down **why** that order is correct.
5. Draw the Controller → Service → Repository diagram for `/api/cities/popular` in your notebook, showing which method calls which.
6. **Challenge:** create a class `BusRouteService` (annotated `@Service`) that has a **constructor taking `CityService`**, and a method `String describeRoute(Long fromId, Long toId)` that returns text like `"Hyderabad to Bangalore"`. Inject it into a new controller and call it with fixed ids. This shows one service depending on another.
