# Day 1: Spring Boot Introduction and Creating the BusGo Project

**Project:** BusGo, a Bus Ticket Booking System (like RedBus / AbhiBus)
**Class duration:** 2 hours | **IDE:** Eclipse | **Java:** 17 | **Build tool:** Maven

---

## 1. Goal of Today

By the end of today's class, every student will:

- Understand what Spring Boot is and why it exists
- Create the **BusGo** project using Spring Initializr and import it into Eclipse
- Understand every file in the generated project
- Run the application and see **output in the browser and Postman**

### Output students will see

| URL | Output |
|---|---|
| `http://localhost:8080/api/hello` | `Welcome to BusGo - Book your bus tickets easily!` |
| `http://localhost:8080/api/status` | JSON with app name, status and server time |
| `http://localhost:8080/` | A BusGo landing page that calls both APIs using JavaScript `fetch` |
| Eclipse console | A custom BusGo banner on startup |

---

## 2. Class Plan (2 hours)

| Time | Activity |
|---|---|
| 0:00 - 0:20 | Introduction: what is Spring Boot, why it exists |
| 0:20 - 0:40 | Spring Initializr and project creation |
| 0:40 - 1:00 | Import into Eclipse, understand the structure and `pom.xml` |
| 1:00 - 1:15 | Break |
| 1:15 - 1:25 | Understand `@SpringBootApplication` and the `main` method |
| 1:25 - 1:50 | Build the controller, landing page and banner, then run |
| 1:50 - 2:00 | Recap, common errors, homework |

---

## 3. Concept Explanation

### 3.1 What problem did Spring Boot solve?

Students already know Spring and JSP/JDBC/Hibernate. Remember how much **setup** a classic project needed:

| Classic Spring / JSP project | Spring Boot |
|---|---|
| Add many jars manually, with version conflicts | **Starters** bring a matching set of dependencies |
| Write `web.xml`, `applicationContext.xml`, `dispatcher-servlet.xml` | **No XML**, auto-configuration |
| Install Tomcat separately, build a WAR, deploy it | **Embedded Tomcat**, just run the app |
| Configure DataSource, SessionFactory, ViewResolver by hand | Configured **automatically** from the classpath |
| Hours of setup before the first "Hello" | A running app in minutes |

> **Analogy:** Classic Spring is like **building a house from raw bricks**: you choose every brick and wire. Spring Boot is like a **ready-made furnished flat**: you move in and change only what you want.

**Important:** Spring Boot is **not** a replacement for Spring. It is Spring with the setup done for you. Everything they learned about Spring (IoC, DI, MVC) still applies.

### 3.2 The four big ideas of Spring Boot

1. **Starters:** one dependency brings everything for a feature.
   `spring-boot-starter-web` = Spring MVC + Jackson (JSON) + embedded Tomcat + validation basics.
2. **Auto-configuration:** Spring Boot looks at your classpath and configures beans for you.
   Example: it sees Spring MVC on the classpath, so it configures `DispatcherServlet` automatically.
3. **Embedded server:** Tomcat is inside your app. The output is a runnable **JAR**, not a WAR.
4. **Opinionated defaults:** sensible defaults (port 8080, UTF-8, JSON conversion) that you can override.

### 3.3 How a request flows in today's app

```
Browser / Postman
      |
      |  GET http://localhost:8080/api/hello
      v
+-------------------------------+
|  Embedded Tomcat (port 8080)  |
+-------------------------------+
      |
      v
+-------------------------------+
|  DispatcherServlet            |   <- auto-configured by Spring Boot
+-------------------------------+
      |  finds the matching method by URL
      v
+-------------------------------+
|  HelloController.hello()      |   <- our code
+-------------------------------+
      |
      v
   Response text/JSON goes back to the browser
```

### 3.4 `@SpringBootApplication` explained

This single annotation is a combination of three:

| Annotation | What it does |
|---|---|
| `@Configuration` | This class can define beans |
| `@EnableAutoConfiguration` | Turn on Spring Boot's auto-configuration |
| `@ComponentScan` | Scan **this package and all sub-packages** for `@Component`, `@Controller`, `@Service` and so on |

**Very important rule:** the main class must be in the **root package** (`com.busgo`). All our classes go in sub-packages (`com.busgo.controller`, `com.busgo.service`, ...). If a class is outside this tree, Spring will not find it and you get a 404.

### 3.5 `@RestController`, `@RequestMapping`, `@GetMapping` (quick intro)

Full REST is on Day 4. Today we only use three annotations:

- `@RestController`: this class handles web requests and returns data (text or JSON), not JSP pages
- `@RequestMapping("/api")`: every URL in this class starts with `/api`
- `@GetMapping("/hello")`: this method handles `GET /api/hello`

When a method returns a `Map` or an object, Spring Boot converts it to **JSON automatically** (using Jackson). Students used to write this conversion by hand with servlets.

---

## 4. Step-by-Step: Create the Project

### Step 1: Open Spring Initializr

Go to **https://start.spring.io** and fill in:

| Field | Value |
|---|---|
| Project | **Maven** |
| Language | **Java** |
| Spring Boot | Latest **stable 3.x** version (not SNAPSHOT, not M1/RC) |
| Group | `com.busgo` |
| Artifact | `busgo` |
| Name | `busgo` |
| Description | `BusGo - Bus Ticket Booking System` |
| Package name | `com.busgo` |
| Packaging | **Jar** |
| Java | **17** |

**Dependencies:** click **ADD DEPENDENCIES** and add only:

- **Spring Web**

Click **GENERATE**. A `busgo.zip` file is downloaded. Extract it (for example to `D:\workspace\busgo`).

> **Teaching point:** show them the **EXPLORE** button on Initializr. It shows the `pom.xml` before download.

### Step 2: Import into Eclipse

1. Open Eclipse. Use **Eclipse IDE for Enterprise Java and Web Developers**.
2. **File → Import → Maven → Existing Maven Projects → Next**
3. **Browse** to the extracted `busgo` folder. Make sure `pom.xml` is ticked. Click **Finish**.
4. Wait for the bottom-right progress bar (Maven is downloading dependencies). **First time takes a few minutes and needs internet.**

> Optional: if the students have the **Spring Tools 4** plugin (Help → Eclipse Marketplace → "Spring Tools"), Eclipse will show a **Spring Boot Dashboard**. It is not required.

### Step 3: Check the Java version

1. Right-click the project → **Properties → Java Compiler** → compliance level must be **17**.
2. Right-click the project → **Properties → Java Build Path → Libraries** → JRE System Library must be **JavaSE-17**.

---

## 5. Project Structure (after Day 1)

Files marked **[NEW]** are created today. Files marked **[GENERATED]** come from Initializr.

```
busgo
├── .mvn/                                   [GENERATED]  Maven wrapper files
├── mvnw, mvnw.cmd                          [GENERATED]  Run Maven without installing it
├── pom.xml                                 [GENERATED]  Dependencies and build config
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── BusgoApplication.java          [GENERATED]  main class
    │   │           └── controller
    │   │               └── HelloController.java       [NEW]  our first REST controller
    │   └── resources
    │       ├── application.properties                 [GENERATED]  app configuration
    │       ├── banner.txt                             [NEW]  custom startup banner
    │       ├── static
    │       │   └── index.html                         [NEW]  landing page
    │       └── templates                              [GENERATED]  empty (unused in our project)
    └── test
        └── java
            └── com
                └── busgo
                    └── BusgoApplicationTests.java     [GENERATED]  default test
```

### Folder meanings

| Folder / File | Purpose |
|---|---|
| `src/main/java` | All Java source code |
| `src/main/resources` | Config files, static files, banner |
| `src/main/resources/static` | HTML, CSS, JS, images served **directly** by the app at `/` |
| `src/main/resources/templates` | For Thymeleaf pages. We use plain HTML, so we ignore it |
| `src/test/java` | Test classes (we use them on Day 15) |
| `pom.xml` | Maven file: dependencies, Java version, plugins |
| `mvnw` | Maven Wrapper: lets the project build even if Maven is not installed |

---

## 6. All Code Files with Explanation

### 6.1 `pom.xml` (generated, understand it)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 1. PARENT: gives default versions for all Spring libraries -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version> <!-- your version may differ: that is fine -->
        <relativePath/>
    </parent>

    <!-- 2. OUR PROJECT DETAILS -->
    <groupId>com.busgo</groupId>
    <artifactId>busgo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>busgo</name>
    <description>BusGo - Bus Ticket Booking System</description>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- 3. STARTER WEB: Spring MVC + Jackson + embedded Tomcat -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- 4. STARTER TEST: JUnit + Mockito + Spring Test (scope = test only) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 5. Packages the app as a runnable JAR -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

**Explanation:**

1. **Parent** (`spring-boot-starter-parent`): it manages the versions of hundreds of libraries. That is why the dependencies below have **no `<version>` tag**. No more jar version conflicts.
2. **Project details:** the Maven coordinates (`groupId`, `artifactId`, `version`) of our project.
3. **`spring-boot-starter-web`:** one line brings Spring MVC, Jackson (JSON), validation support and **embedded Tomcat**.
4. **`spring-boot-starter-test`:** testing libraries. `scope = test` means they are not packaged in the final JAR.
5. **`spring-boot-maven-plugin`:** creates the executable "fat JAR" (our code plus all libraries plus Tomcat).

> **Show the students:** in Eclipse, open `pom.xml` → **Dependency Hierarchy** tab. Expand `spring-boot-starter-web` to see Tomcat, Jackson and Spring MVC inside it. This makes "starter" very clear.

---

### 6.2 `BusgoApplication.java` (generated)

**Path:** `src/main/java/com/busgo/BusgoApplication.java`

```java
package com.busgo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BusgoApplication {

    public static void main(String[] args) {
        SpringApplication.run(BusgoApplication.class, args);
    }

}
```

**Explanation:**

- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan` (see section 3.4).
- `main()` is the entry point, like any Java program.
- `SpringApplication.run(...)` does everything in one line:
  1. Creates the Spring container (ApplicationContext)
  2. Applies auto-configuration
  3. Scans and creates beans
  4. Starts the embedded Tomcat on port 8080

---

### 6.3 `application.properties` (generated, we add one line)

**Path:** `src/main/resources/application.properties`

```properties
spring.application.name=busgo

# Server port (default is 8080). Change it if 8080 is already in use.
server.port=8080
```

**Explanation:**

- `spring.application.name`: the name of our application.
- `server.port`: the port Tomcat listens on. We write it explicitly so students see how to change it. Full configuration and profiles come on **Day 2**.

---

### 6.4 `HelloController.java` (NEW)

**Path:** `src/main/java/com/busgo/controller/HelloController.java`

> Create it in Eclipse: right-click `src/main/java` → **New → Package** → `com.busgo.controller`. Then right-click the package → **New → Class** → `HelloController`.

```java
package com.busgo.controller;

import java.time.LocalDateTime;
import java.util.LinkedHashMap;
import java.util.Map;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class HelloController {

    // GET http://localhost:8080/api/hello  -> returns plain text
    @GetMapping("/hello")
    public String hello() {
        return "Welcome to BusGo - Book your bus tickets easily!";
    }

    // GET http://localhost:8080/api/status  -> returns JSON automatically
    @GetMapping("/status")
    public Map<String, Object> status() {
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("app", "BusGo");
        response.put("version", "0.0.1");
        response.put("status", "UP");
        response.put("serverTime", LocalDateTime.now().toString());
        response.put("message", "BusGo server is running successfully");
        return response;
    }
}
```

**Explanation:**

- `@RestController`: Spring creates an object of this class and treats it as a web controller whose return values are written directly to the response.
- `@RequestMapping("/api")`: common prefix, so URLs become `/api/hello` and `/api/status`.
- `hello()` returns a `String`, so the response is plain text.
- `status()` returns a `Map`, so Spring Boot converts it to **JSON** using Jackson. **We wrote no JSON code.**
- `LinkedHashMap` keeps the keys in insertion order so the JSON looks neat.

---

### 6.5 `index.html` (NEW): BusGo landing page

**Path:** `src/main/resources/static/index.html`

Anything inside `static/` is served automatically. `index.html` is the default page at `http://localhost:8080/`.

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
        header { background: #d84e55; color: white; padding: 20px 40px; }
        header h1 { font-size: 28px; }
        header p { margin-top: 5px; opacity: 0.9; }
        main { max-width: 700px; margin: 40px auto; padding: 0 20px; }
        .card { background: white; border-radius: 10px; padding: 25px;
                box-shadow: 0 2px 8px rgba(0,0,0,0.1); margin-bottom: 25px; }
        .card h2 { margin-bottom: 12px; color: #333; }
        button { background: #d84e55; color: white; border: none; padding: 10px 20px;
                 border-radius: 6px; cursor: pointer; font-size: 15px; margin-right: 10px; }
        button:hover { background: #b83c43; }
        pre { background: #272822; color: #a6e22e; padding: 15px; border-radius: 6px;
              margin-top: 15px; min-height: 60px; overflow-x: auto; }
    </style>
</head>
<body>
    <header>
        <h1>&#128652; BusGo</h1>
        <p>Your journey starts here</p>
    </header>

    <main>
        <div class="card">
            <h2>Day 1: Is our server running?</h2>
            <p>Click a button. The page calls our Spring Boot API using JavaScript <code>fetch</code>.</p>
            <br>
            <button onclick="callHello()">Call /api/hello</button>
            <button onclick="callStatus()">Call /api/status</button>
            <pre id="output">Output will appear here...</pre>
        </div>
    </main>

    <script>
        const output = document.getElementById("output");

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
    </script>
</body>
</html>
```

**Explanation:**

- The page is served by the **same** Spring Boot app, so `fetch("/api/hello")` needs no full URL and has no CORS problem. (CORS comes on Day 14, when the UI is separate.)
- `response.text()` is used for the plain text API and `response.json()` for the JSON API. This connects what students know about JS to the backend.

---

### 6.6 `banner.txt` (NEW): custom startup banner

**Path:** `src/main/resources/banner.txt`

```
 ____  _   _ ____   ____  ___
| __ )| | | / ___| / ___|/ _ \
|  _ \| | | \___ \| |  _| | | |
| |_) | |_| |___) | |_| | |_| |
|____/ \___/|____/ \____|\___/

 :: BusGo - Bus Ticket Booking ::  Spring Boot ${spring-boot.version}
```

**Explanation:** Spring Boot prints a banner at startup. If it finds `banner.txt` in `resources`, it uses yours. `${spring-boot.version}` is replaced by the real Spring Boot version. It is a fun way to show students that the project is **their own**.

---

### 6.7 `BusgoApplicationTests.java` (generated, leave as it is)

**Path:** `src/test/java/com/busgo/BusgoApplicationTests.java`

```java
package com.busgo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class BusgoApplicationTests {

    @Test
    void contextLoads() {
    }

}
```

**Explanation:** this test starts the whole Spring context. If it passes, the app is configured correctly. We study testing properly on Day 15.

---

## 7. How to Run the Application

### Option 1: Run as Java Application (works in every Eclipse)

1. Open `BusgoApplication.java`
2. Right-click in the editor → **Run As → Java Application**

### Option 2: Run using Maven (also good to show)

1. Right-click the project → **Run As → Maven build...**
2. In **Goals** type: `spring-boot:run`
3. Click **Run**

### Option 3: Spring Tools plugin

Right-click the project → **Run As → Spring Boot App**

### What you should see in the Eclipse console

```
 ____  _   _ ____   ____  ___
| __ )| | | / ___| / ___|/ _ \
|  _ \| | | \___ \| |  _| | | |
| |_) | |_| |___) | |_| | |_| |
|____/ \___/|____/ \____|\___/

 :: BusGo - Bus Ticket Booking ::  Spring Boot 3.x.x

... Starting BusgoApplication using Java 17 ...
... Tomcat initialized with port 8080 (http)
... Starting Servlet engine: [Apache Tomcat/10.x.x]
... Tomcat started on port 8080 (http) with context path '/'
... Started BusgoApplication in 1.9 seconds
```

The line **"Tomcat started on port 8080"** means the server is up.

### To stop the application

Click the **red square** in the Eclipse **Console** tab. Always stop it before running again, otherwise you get "Port 8080 already in use".

---

## 8. Testing the Output

### 8.1 In the browser

| URL | Expected output |
|---|---|
| `http://localhost:8080/api/hello` | `Welcome to BusGo - Book your bus tickets easily!` |
| `http://localhost:8080/api/status` | JSON (see below) |
| `http://localhost:8080/` | BusGo landing page with two buttons |

### 8.2 In Postman

**Request 1**

- Method: `GET`
- URL: `http://localhost:8080/api/hello`
- Response (200 OK, Body → Text):

```
Welcome to BusGo - Book your bus tickets easily!
```

**Request 2**

- Method: `GET`
- URL: `http://localhost:8080/api/status`
- Response (200 OK, Body → JSON):

```json
{
    "app": "BusGo",
    "version": "0.0.1",
    "status": "UP",
    "serverTime": "2026-12-02T10:30:45.123456",
    "message": "BusGo server is running successfully"
}
```

> Ask students to check the **Headers** tab in Postman: `/api/status` returns `Content-Type: application/json`, and `/api/hello` returns `text/plain`. Spring Boot set this automatically.

### 8.3 Landing page

Open `http://localhost:8080/` and click both buttons. The output box should show the text and the formatted JSON.

---

## 9. Live Demos for the Class (very useful for understanding)

### Demo 1: See the embedded Tomcat

Run the app and open the **Console**. Find the line `Tomcat started on port 8080`. Ask: *"Did we install Tomcat? Did we deploy a WAR?"* The answer is **no**.

### Demo 2: Change the port

1. In `application.properties` change `server.port=8081`
2. Stop and re-run the app
3. Now `http://localhost:8080/api/hello` fails and `http://localhost:8081/api/hello` works
4. Change it back to `8080`

### Demo 3: See auto-configuration at work

Add this line to `application.properties`:

```properties
debug=true
```

Re-run. The console now prints the **Condition Evaluation Report**:

```
Positive matches:
-----------------
   DispatcherServletAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet'
   ...
Negative matches:
-----------------
   DataSourceAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'javax.sql.DataSource'...
```

Explain: Spring Boot **checks the classpath**. Web is present, so web is configured. No database dependency yet, so the database is not configured. **Remove `debug=true` after the demo.**

### Demo 4: Wrong package, 404 error

1. Temporarily move `HelloController` into a package outside `com.busgo` (for example `com.test`)
2. Run and open `/api/hello`. You get the **Whitelabel Error Page (404)**
3. Move it back. This shows why the **component scan rule** matters.

---

## 10. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `Port 8080 was already in use` | Another app (or your previous run) is using the port | Stop the old run (red square), or change `server.port` |
| `Whitelabel Error Page - 404` | URL is wrong, or the controller is outside the `com.busgo` package | Check the URL spelling and the package |
| `Unsupported class file major version` / Java version error | Eclipse is using a different JDK | Set JRE to Java 17 in **Window → Preferences → Java → Installed JREs** and in the project's Build Path |
| Red errors everywhere after import | Maven has not finished downloading | Wait for the progress bar, then right-click project → **Maven → Update Project** (Alt+F5) |
| `Cannot resolve ... spring-boot-starter-parent` | No internet or a proxy | Check the internet, then Maven → Update Project with **Force Update** ticked |
| Browser downloads a file or shows a blank page | Method returns `void`, or the controller is missing `@RestController` | Check the annotations and the return type |
| Changes not showing | App was not restarted | Stop and run again (DevTools auto-restart comes on Day 2) |
| `The import org.springframework cannot be resolved` | Project not recognised as Maven | Right-click project → **Configure → Convert to Maven Project**, or re-import |

---

## 11. Recap

- Spring Boot = Spring with **auto-configuration, starters, embedded server and no XML**
- **Spring Initializr** (start.spring.io) creates the project skeleton
- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- The main class lives in the **root package**; everything else goes in **sub-packages**
- `spring-boot-starter-web` brings Spring MVC, Jackson and embedded Tomcat
- `@RestController` + `@GetMapping` is enough to expose an API
- Returning a `Map` or an object gives **JSON automatically**
- Files in `resources/static` are served directly as web pages

---

## 12. Interview Questions

1. What is Spring Boot? How is it different from the Spring Framework?
2. What is a starter? Name a few starters.
3. What is auto-configuration? How does Spring Boot decide what to configure?
4. What does `@SpringBootApplication` do?
5. What is an embedded server? What are its advantages?
6. What is the difference between `@Controller` and `@RestController`? (Preview for Day 4)
7. How do you change the default port in Spring Boot?
8. What is the use of `spring-boot-starter-parent`?
9. What is the difference between a JAR and a WAR deployment?
10. Where do you keep HTML, CSS and JS files in a Spring Boot project?

---

## 13. Homework

1. **Add a new endpoint** `GET /api/about` in `HelloController` that returns JSON with: `appName`, `developer` (student's name), `batch`, `techStack` (a list: Java 17, Spring Boot, MySQL).
2. **Add a third button** "Call /api/about" to `index.html` that displays the result.
3. Change the banner text to include **your name**.
4. Run the project from the command line:
   `mvnw spring-boot:run` (Windows) and confirm it works without Eclipse.
5. **Read and note down:** what are the contents of the `.mvn` folder and the `mvnw` file?
6. **Challenge:** change `server.port` to `9090`, run the app, and update the `fetch` URLs only if needed. Do they need changing? Why not?

---

## 14. Preview of Day 2

**Day 2: Configuration, Profiles, `@Value` and DevTools**

- `application.properties` vs `application.yml`
- Dev and Prod profiles, with different output per profile
- Injecting config values with `@Value`
- Auto-restart using DevTools
- New API: `/api/info`, which shows different output for the dev and prod profiles
