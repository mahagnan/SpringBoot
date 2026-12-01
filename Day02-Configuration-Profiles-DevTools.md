# Day 2: Configuration, Profiles, `@Value` and DevTools

**Project:** BusGo, a Bus Ticket Booking System
**Class duration:** 2 hours | **IDE:** Eclipse | **Builds on:** Day 1 project

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand why configuration must live **outside** Java code
- Use `application.properties` and know the `application.yml` alternative
- Create **dev** and **prod** profiles with different settings
- Read configuration values in code using `@Value`
- Use **DevTools** so the app restarts automatically after saving a file

### Output students will see

| What | Output |
|---|---|
| `http://localhost:8080/api/info` (dev profile) | JSON showing `"environment": "DEVELOPMENT"`, port 8080, seat hold 30 minutes |
| `http://localhost:9090/api/info` (prod profile) | JSON showing `"environment": "PRODUCTION"`, port 9090, seat hold 5 minutes |
| Landing page header | A **green** badge in dev and a **red** badge in prod |
| Eclipse console | Many DEBUG/INFO log lines in dev, almost none in prod |
| After saving any file | The app **restarts by itself** (DevTools) |

---

## 2. Class Plan (2 hours)

| Time | Activity |
|---|---|
| 0:00 - 0:10 | Check Day 1 homework (`/api/about`), quick recap |
| 0:10 - 0:30 | Why configuration, `.properties` vs `.yml` |
| 0:30 - 1:00 | `@Value` and the `/api/info` endpoint |
| 1:00 - 1:15 | Break |
| 1:15 - 1:40 | Profiles: dev and prod, switching between them |
| 1:40 - 1:55 | DevTools: automatic restart |
| 1:55 - 2:00 | Recap, homework |

---

## 3. Concept Explanation

### 3.1 Why do we need configuration files?

Think about BusGo. Some values will change depending on **where** the app runs:

| Value | On your laptop (dev) | On the real server (prod) |
|---|---|---|
| Server port | 8080 | 9090 |
| Database | local MySQL | cloud MySQL |
| Logging | very detailed | only warnings and errors |
| Seat hold time | 30 min (easy to test) | 5 min (real rule) |

If these were written inside Java code, we would have to **edit and recompile the code** for each place. Instead, we keep them in **configuration files**, and the same code runs everywhere.

> **Analogy:** a TV remote has the same buttons everywhere, but the **settings menu** (language, brightness) changes behaviour. Configuration files are the settings menu of our app.

### 3.2 `application.properties` vs `application.yml`

Spring Boot reads either file from `src/main/resources`. They store the same information in different styles.

**`.properties` style (we use this in the project):**

```properties
server.port=8080
busgo.booking.max-seats-per-booking=6
```

**`.yml` style (same data):**

```yaml
server:
  port: 8080
busgo:
  booking:
    max-seats-per-booking: 6
```

| | `.properties` | `.yml` |
|---|---|---|
| Style | `key=value`, one per line | Indented tree |
| Repeated prefixes | Repeated in every line | Written once |
| Easy for beginners | Yes | Needs care with indentation |
| Rule | None | **Use spaces, never tabs** |

> **Rule:** use **one** of them in a project, not both. We use `.properties` for BusGo because it is easier for students. YAML is very common in companies, so students should be able to read it.

### 3.3 Profiles: one app, many environments

A **profile** is a named set of configuration. Spring Boot loads files in this order:

1. `application.properties` (**always** loaded, the common settings)
2. `application-{profile}.properties` (loaded **only if** that profile is active, and it **overrides** the common file)

```
application.properties         -> common settings for everyone
application-dev.properties     -> used only when profile = dev
application-prod.properties    -> used only when profile = prod
```

The active profile is chosen with the property:

```properties
spring.profiles.active=dev
```

If no profile is chosen, Spring Boot uses the profile named `default`.

### 3.4 Where else can you set the active profile?

The same property can come from several places. If it appears in more than one place, the **higher** one wins:

| Priority | Source | Example |
|---|---|---|
| Highest | Command line argument | `--spring.profiles.active=prod` |
| | JVM system property | `-Dspring.profiles.active=prod` |
| | OS environment variable | `SPRING_PROFILES_ACTIVE=prod` |
| | Profile file (`application-prod.properties`) | |
| Lowest | `application.properties` | `spring.profiles.active=dev` |

This is why in real companies the same JAR is started with a **different command line** on each server, and nobody edits the code.

### 3.5 `@Value`: reading configuration in Java

`@Value` injects a property into a field:

```java
@Value("${busgo.app.name}")
private String appName;
```

- `${...}` means "look up this property in the configuration files"
- Spring converts the text to the field type (`String`, `int`, `boolean`) automatically
- **Default value:** `${busgo.support.email:support@busgo.com}`. The part after `:` is used if the property is missing.
- If the property is missing and there is **no default**, the app **fails at startup**. This is good, because the problem is found immediately.

> `@Value` is perfect for a few simple values. For many related values, Spring has `@ConfigurationProperties`, which groups them into one class. We will meet it later in the course.

### 3.6 Logging levels (a quick preview)

We use logging today only to **see the difference between profiles**. Full logging comes on Day 11.

Levels from most detailed to least: `TRACE → DEBUG → INFO → WARN → ERROR`

Setting `logging.level.com.busgo=DEBUG` means "show everything of DEBUG level and above for our package". Setting it to `WARN` hides DEBUG and INFO messages.

### 3.7 DevTools: no more manual restart

Without DevTools, after every code change a student must stop and run again. `spring-boot-devtools` provides:

- **Automatic restart** when a class or resource file changes on the classpath
- **Faster restart** than a full start, because Spring Boot keeps library classes loaded and reloads only our classes
- Automatically **disabled** when the app runs as a packaged JAR in production

In Eclipse, auto-restart works when **Project → Build Automatically** is ticked (it is by default). Saving a file with **Ctrl + S** triggers the build and then the restart.

---

## 4. Step-by-Step

### Step 1: Add DevTools to `pom.xml`

Add this inside `<dependencies>` (after `spring-boot-starter-web`):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

Save the file. Then right-click the project → **Maven → Update Project** (Alt + F5) → OK.

### Step 2: Update `application.properties`

Replace the content with the version in section 6.1.

### Step 3: Create two new files

Right-click `src/main/resources` → **New → File**:

- `application-dev.properties`
- `application-prod.properties`

### Step 4: Create the `AppInfoController`

Right-click package `com.busgo.controller` → **New → Class** → `AppInfoController`.

### Step 5: Update `index.html` and run

---

## 5. Project Structure (after Day 2)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 1.

```
busgo
├── pom.xml                                              [CHANGED]  added DevTools
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java
    │   │           └── controller
    │   │               ├── HelloController.java
    │   │               └── AppInfoController.java       [NEW]  reads config using @Value
    │   └── resources
    │       ├── application.properties                   [CHANGED]  common config
    │       ├── application-dev.properties               [NEW]  dev profile
    │       ├── application-prod.properties              [NEW]  prod profile
    │       ├── banner.txt
    │       └── static
    │           └── index.html                           [CHANGED]  shows environment badge
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java
```

---

## 6. All Code Files with Explanation

### 6.1 `application.properties` (CHANGED)

**Path:** `src/main/resources/application.properties`

```properties
# ============================================
# BusGo - COMMON configuration (all profiles)
# ============================================
spring.application.name=busgo

# Which profile is active? (dev / prod)
spring.profiles.active=dev

# Default server port (profiles can override it)
server.port=8080

# ---------- Application info ----------
busgo.app.name=BusGo
busgo.app.version=0.0.2
busgo.support.email=support@busgo.com

# ---------- Environment defaults (overridden by profiles) ----------
busgo.env.name=DEFAULT
busgo.env.debug-mode=false

# ---------- Booking rules (we will use them in later days) ----------
busgo.booking.max-seats-per-booking=6
busgo.booking.seat-hold-minutes=5
```

**Explanation:**

- `spring.profiles.active=dev` makes **dev** the profile used when we simply click Run.
- Everything starting with `busgo.` is **our own custom property**. Spring does not care about the names, so we choose a clean naming style: `busgo.<area>.<setting>`.
- Property names use lowercase with hyphens (`max-seats-per-booking`). This is the Spring Boot convention.
- The booking rules are placed here now, so on Day 10 and Day 16 (seat booking and seat hold) we reuse them instead of hard-coding numbers.

---

### 6.2 `application-dev.properties` (NEW)

**Path:** `src/main/resources/application-dev.properties`

```properties
# ============================================
# BusGo - DEVELOPMENT profile
# ============================================
server.port=8080

busgo.env.name=DEVELOPMENT
busgo.env.debug-mode=true

# Longer hold time so we can test slowly
busgo.booking.seat-hold-minutes=30

# Show detailed logs for our own package
logging.level.com.busgo=DEBUG
```

**Explanation:**

- Loaded **only** when the `dev` profile is active.
- Overrides `busgo.env.name`, `busgo.env.debug-mode` and `busgo.booking.seat-hold-minutes` from the common file.
- `logging.level.com.busgo=DEBUG` prints detailed logs for everything under `com.busgo`.

---

### 6.3 `application-prod.properties` (NEW)

**Path:** `src/main/resources/application-prod.properties`

```properties
# ============================================
# BusGo - PRODUCTION profile
# ============================================
server.port=9090

busgo.env.name=PRODUCTION
busgo.env.debug-mode=false

# Real business rule: unpaid seats are released after 5 minutes
busgo.booking.seat-hold-minutes=5

# Only warnings and errors for our package
logging.level.com.busgo=WARN
```

**Explanation:**

- Uses a **different port (9090)**, so the difference is clearly visible.
- `logging.level.com.busgo=WARN` hides DEBUG and INFO messages. Production logs should be short and useful.

---

### 6.4 `AppInfoController.java` (NEW)

**Path:** `src/main/java/com/busgo/controller/AppInfoController.java`

```java
package com.busgo.controller;

import java.util.Arrays;
import java.util.LinkedHashMap;
import java.util.Map;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.env.Environment;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class AppInfoController {

    private static final Logger log = LoggerFactory.getLogger(AppInfoController.class);

    @Value("${busgo.app.name}")
    private String appName;

    @Value("${busgo.app.version}")
    private String appVersion;

    @Value("${busgo.env.name}")
    private String environmentName;

    @Value("${busgo.env.debug-mode}")
    private boolean debugMode;

    @Value("${server.port}")
    private int serverPort;

    // Default value is used if the property is missing
    @Value("${busgo.support.email:support@busgo.com}")
    private String supportEmail;

    @Value("${busgo.booking.max-seats-per-booking}")
    private int maxSeatsPerBooking;

    @Value("${busgo.booking.seat-hold-minutes}")
    private int seatHoldMinutes;

    // Gives access to the active profile(s)
    private final Environment environment;

    public AppInfoController(Environment environment) {
        this.environment = environment;
    }

    // GET http://localhost:8080/api/info
    @GetMapping("/info")
    public Map<String, Object> info() {

        log.debug("DEBUG: /api/info was called");
        log.info("INFO: serving app info for environment {}", environmentName);

        Map<String, Object> booking = new LinkedHashMap<>();
        booking.put("maxSeatsPerBooking", maxSeatsPerBooking);
        booking.put("seatHoldMinutes", seatHoldMinutes);

        Map<String, Object> response = new LinkedHashMap<>();
        response.put("appName", appName);
        response.put("appVersion", appVersion);
        response.put("environment", environmentName);
        response.put("activeProfiles", Arrays.asList(environment.getActiveProfiles()));
        response.put("debugMode", debugMode);
        response.put("serverPort", serverPort);
        response.put("supportEmail", supportEmail);
        response.put("booking", booking);
        return response;
    }
}
```

**Explanation:**

- `@Value("${...}")` on each field reads the value from the properties files. `int` and `boolean` fields are converted automatically.
- `${busgo.support.email:support@busgo.com}`: the text after `:` is the **default**. We did define the email, so the real value is used. Try removing it to see the default work.
- `Environment` is a Spring object that knows the active profiles. We receive it through the **constructor**. How Spring gives it to us is **Dependency Injection**, which is tomorrow's topic (Day 3).
- `Logger` (from SLF4J) prints log lines. `log.debug` and `log.info` are shown or hidden depending on `logging.level.com.busgo`, so students can see the **profile effect in the console**. Full logging is on Day 11.
- A `Map` inside a `Map` becomes a **nested JSON object**.

---

### 6.5 `index.html` (CHANGED)

**Path:** `src/main/resources/static/index.html`

The page now loads `/api/info` automatically and shows a **coloured environment badge** in the header: green for development, red for production.

> If you added the "/api/about" button as Day 1 homework, keep it in your file.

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
        main { max-width: 700px; margin: 40px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 25px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 25px; }
        .card h2 { margin-bottom: 12px; color: #333; }
        button { background: #d84e55; color: white; border: none; padding: 10px 20px;
                 border-radius: 6px; cursor: pointer; font-size: 15px;
                 margin: 0 10px 10px 0; }
        button:hover { background: #b83c43; }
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
        <div class="card">
            <h2>Day 2: Configuration and Profiles</h2>
            <p>Click a button. The page calls our Spring Boot API using JavaScript <code>fetch</code>.</p>
            <br>
            <button onclick="callHello()">Call /api/hello</button>
            <button onclick="callStatus()">Call /api/status</button>
            <button onclick="callInfo()">Call /api/info</button>
            <pre id="output">Output will appear here...</pre>
        </div>
    </main>

    <script>
        const output = document.getElementById("output");
        const badge = document.getElementById("envBadge");

        function callHello() {
            fetch("/api/hello")
                .then(response => response.text())
                .then(data => output.textContent = data)
                .catch(err => output.textContent = "Error: " + err);
        }

        function callStatus() {
            fetch("/api/status")
                .then(response => response.json())
                .then(data => output.textContent = JSON.stringify(data, null, 2))
                .catch(err => output.textContent = "Error: " + err);
        }

        function callInfo() {
            fetch("/api/info")
                .then(response => response.json())
                .then(data => output.textContent = JSON.stringify(data, null, 2))
                .catch(err => output.textContent = "Error: " + err);
        }

        // Runs when the page loads: show the environment badge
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

        loadEnvironment();
    </script>
</body>
</html>
```

**Explanation:**

- On page load, `loadEnvironment()` calls `/api/info` and writes the environment name and port into the badge.
- The badge colour comes from a CSS class chosen with JavaScript. The **backend decides what the frontend shows**, driven only by the profile.

---

## 7. How to Run and Test

### 7.1 Run with the **dev** profile (default)

Run `BusgoApplication` as before. Check the console:

```
The following 1 profile is active: "dev"
Tomcat started on port 8080 (http) with context path '/'
```

Open in the browser or Postman: `GET http://localhost:8080/api/info`

**Expected response:**

```json
{
    "appName": "BusGo",
    "appVersion": "0.0.2",
    "environment": "DEVELOPMENT",
    "activeProfiles": [
        "dev"
    ],
    "debugMode": true,
    "serverPort": 8080,
    "supportEmail": "support@busgo.com",
    "booking": {
        "maxSeatsPerBooking": 6,
        "seatHoldMinutes": 30
    }
}
```

**Console after calling the API (dev):**

```
DEBUG ... c.b.controller.AppInfoController : DEBUG: /api/info was called
INFO  ... c.b.controller.AppInfoController : INFO: serving app info for environment DEVELOPMENT
```

Open `http://localhost:8080/`. The header badge is **green**: `DEVELOPMENT | port 8080`.

### 7.2 Run with the **prod** profile (no code change)

Stop the app, then in Eclipse:

1. **Run → Run Configurations...**
2. Select **Java Application → BusgoApplication** (it is created after the first run)
3. Open the **Arguments** tab
4. In **VM arguments** type: `-Dspring.profiles.active=prod`
5. Click **Apply → Run**

Console:

```
The following 1 profile is active: "prod"
Tomcat started on port 9090 (http) with context path '/'
```

`GET http://localhost:9090/api/info`

```json
{
    "appName": "BusGo",
    "appVersion": "0.0.2",
    "environment": "PRODUCTION",
    "activeProfiles": [
        "prod"
    ],
    "debugMode": false,
    "serverPort": 9090,
    "supportEmail": "support@busgo.com",
    "booking": {
        "maxSeatsPerBooking": 6,
        "seatHoldMinutes": 5
    }
}
```

**Console after calling the API (prod):** **no** DEBUG or INFO lines from our controller, because the level is `WARN`.

Open `http://localhost:9090/`. The header badge is **black**: `PRODUCTION | port 9090`.

> **Key message for students:** we changed the behaviour of the whole application and **did not touch a single line of Java code**.

### 7.3 Other ways to select a profile (show quickly)

| Way | How |
|---|---|
| Program argument in Eclipse | Arguments tab → **Program arguments**: `--spring.profiles.active=prod` |
| Environment variable in Eclipse | Run Configurations → **Environment** tab → Name `SPRING_PROFILES_ACTIVE`, Value `prod` |
| Command line | `mvnw spring-boot:run -Dspring-boot.run.profiles=prod` |
| Command line (JAR, Day 20) | `java -jar busgo.jar --spring.profiles.active=prod` |

**Remove the VM argument** from the run configuration after the demo, so everyone goes back to dev.

### 7.4 Test DevTools (auto restart)

1. Run the app with the dev profile.
2. Open `AppInfoController` and change the log message text, or change `busgo.app.version=0.0.3` in `application.properties`.
3. Press **Ctrl + S**.
4. Watch the Console: the app **restarts by itself** in about 1 second (look for `restartedMain` in the log lines).
5. Refresh `/api/info`. The new value is shown. **We did not click Run.**

Notes:
- Changes to files in `static/` (like `index.html`) do not restart the app. Just **refresh the browser**.
- If nothing restarts, check **Project → Build Automatically** is ticked.

---

## 8. Reference: the same configuration in YAML (for reading only)

Do **not** add this to the project (we already use `.properties`). It shows how the dev and prod settings would look in a single `application.yml`:

```yaml
spring:
  application:
    name: busgo
  profiles:
    active: dev

busgo:
  app:
    name: BusGo
    version: 0.0.2
  booking:
    max-seats-per-booking: 6
    seat-hold-minutes: 5

---
# DEV profile
spring:
  config:
    activate:
      on-profile: dev
server:
  port: 8080
busgo:
  env:
    name: DEVELOPMENT
  booking:
    seat-hold-minutes: 30
logging:
  level:
    com.busgo: DEBUG

---
# PROD profile
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 9090
busgo:
  env:
    name: PRODUCTION
logging:
  level:
    com.busgo: WARN
```

- `---` separates sections (called "documents") inside one YAML file.
- `spring.config.activate.on-profile` says "use this section only for this profile".
- Remember: **spaces only, never tabs**.

---

## 9. Live Demos for the Class

### Demo 1: Missing property causes a startup failure

1. Delete the line `busgo.app.name=BusGo` in `application.properties`.
2. Save (the app restarts and **fails**).
3. Console shows:

```
Caused by: java.lang.IllegalArgumentException: Could not resolve placeholder 'busgo.app.name' in value "${busgo.app.name}"
```

4. Put the line back. Explain: Spring Boot protects us by failing early.

### Demo 2: Default value

1. Delete `busgo.support.email=...` from `application.properties`.
2. Save and open `/api/info`. `supportEmail` shows `support@busgo.com` from the **default** in `@Value`.
3. Put the line back.

### Demo 3: Override order

1. Keep `busgo.booking.seat-hold-minutes=5` in the common file and `30` in the dev file.
2. Run with dev: result is **30**. Run with prod: result is **5**.
3. Ask: "Which file won, and why?" (the profile file overrides the common file).

---

## 10. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `Could not resolve placeholder '...'` | Property name in `@Value` is not in any properties file (or has a typo) | Check the spelling, or add a default with `:` |
| Profile file ignored | File name wrong, for example `application_dev.properties` | Name must be exactly `application-dev.properties` |
| Prod profile still shows port 8080 | The VM argument was not applied, or another instance is still running | Stop all runs, check the Arguments tab, look at the console line `The following 1 profile is active` |
| App does not restart on save | **Build Automatically** is off, or DevTools was not added | Project → Build Automatically, then Maven → Update Project |
| DevTools classes not found after adding to the pom | Maven has not refreshed | Right-click project → Maven → Update Project (Alt + F5) |
| `Port 9090 already in use` | Previous prod run still running | Click the red square in Console, or use the **Debug/Console** dropdown to find the old run |
| `NumberFormatException` on an `int` property | Value has spaces or text (for example `6 seats`) | Use a plain number |
| YAML error `mapping values are not allowed here` | Tab used, or wrong indentation | Use spaces only, with a consistent indent |
| Values with special characters break | `#` in a `.properties` value starts a comment | Avoid `#` in values, or use YAML with quotes |

---

## 11. Recap

- Configuration lives in `application.properties` (or `.yml`), **outside the Java code**
- A **profile** is a named set of settings: `application-{profile}.properties`
- `spring.profiles.active` chooses the profile. The command line can override it with no code change
- Profile files **override** the common file
- `@Value("${key}")` reads a property into a field. `${key:default}` gives a default value
- A missing property without a default makes the app fail at startup (good, fail fast)
- `logging.level.<package>` controls how much is logged
- **DevTools** restarts the app automatically after you save, and is disabled in production JARs
- We created the booking rules (`max-seats-per-booking`, `seat-hold-minutes`) that we will use on Day 10 and Day 16

---

## 12. Interview Questions

1. What is the difference between `application.properties` and `application.yml`?
2. What is a Spring profile? Why do we use profiles?
3. How do you activate a profile? Name at least three ways.
4. If a property is present in both `application.properties` and `application-dev.properties`, which one is used?
5. What does `@Value("${my.key:default}")` do?
6. What happens if `@Value` refers to a property that does not exist?
7. What is the default profile?
8. What is Spring Boot DevTools? Does it run in production?
9. What are logging levels? In which order are they?
10. Why should passwords and URLs not be hard-coded in Java classes?

---

## 13. Homework

1. Add `busgo.support.phone=1800-123-4567` to `application.properties` and show it in `/api/info`.
2. Create a **third profile** `test` with port `7070` and `busgo.env.name=TESTING`. Run the app with it and check the output.
3. Add the property `busgo.booking.payment-modes=UPI,CARD,NETBANKING` and show it in `/api/info` as a JSON array (hint: inject it as a `String[]` using `@Value`).
4. Make the landing page badge **orange** for the `TESTING` environment.
5. Rewrite the common settings in **YAML** on paper (or in a scratch project) and note the difference.
6. **Challenge:** run the project from the command line with the prod profile using `mvnw spring-boot:run -Dspring-boot.run.profiles=prod` and confirm port 9090.

---

## 14. Preview of Day 3

**Day 3: IoC, Dependency Injection and Layered Architecture**

- What IoC and DI mean, and why Spring creates objects for us
- `@Component`, `@Service`, `@Repository`, `@Controller`
- Constructor injection (today's `Environment` in the constructor is a preview!)
- Build the **Controller → Service → Repository** layers
- New API: `GET /api/cities` returns a list of cities (Hyderabad, Bangalore, Chennai, ...) coming from the service layer
