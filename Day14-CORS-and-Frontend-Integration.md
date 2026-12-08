# Day 14: CORS and Frontend Integration (the BusGo Customer Web App)

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse (for the Spring Boot project and for editing the HTML files) | **Tools:** browser DevTools, Postman | **Builds on:** Day 13 project

---

## 1. Goal of Today

Until now every page was served **by Spring Boot itself**, so the page and the API always shared one address. In real companies the **front end** (HTML/CSS/JS, or React/Angular) is a **separate project**, often on a different server. Then the browser applies a security rule called **CORS**, and it blocks our API calls. Today we meet that problem on purpose, and fix it.

By the end of the class, every student will:

- Understand the **Same-Origin Policy** and **CORS**, including the **preflight** request
- Build a **separate front-end project** (`busgo-ui`) that talks to the API over a different port
- Configure **CORS correctly with Spring Security** (and know why it is easy to get wrong)
- Build the complete **customer journey** in plain HTML, CSS and JavaScript: search → results → **seat map** → passengers → **booking** → **ticket** → **my bookings**
- Handle login, expired sessions and server errors in the UI

### Output students will see

| What | Output |
|---|---|
| The new UI on `http://localhost:3000` **before** the CORS fix | Browser console: `Access to fetch ... has been blocked by CORS policy` |
| The BusGo server log during that error | `GET /api/cities -> 200`: the server **did** answer, and the **browser** refused to hand over the answer |
| The same request in Postman | Works. CORS is enforced by **browsers**, not by servers |
| After the CORS configuration | The UI works. DevTools → Network shows an `OPTIONS` **preflight** and the `Access-Control-Allow-*` headers |
| Opening the UI from `http://127.0.0.1:3000` | Blocked again (a different **origin**) |
| `index.html` | Search box with cities, popular destinations and a date |
| `search.html` | Result cards with seats left, filters, sorting and paging |
| `booking.html` | **Selectable seat map** (lower and upper deck), passenger forms, live total price |
| `ticket.html` | The **ticket** with the PNR. Printable |
| `my-bookings.html` | All tickets of the logged-in customer |
| Two customers choosing the same seat | The slower one gets "seat already booked" and the seat map refreshes |
| Error messages | Show a reference like `(ref a3f9c2d1)`, the request id from Day 11 |

---

## 2. Concept Explanation

### 2.1 The Same-Origin Policy

A browser lets a page read data **only from its own origin**. An **origin** is the combination of three things:

```
   http  ://  localhost  :  3000
 scheme      host         port
```

| Page is at | API is at | Same origin? |
|---|---|---|
| `http://localhost:8080/index.html` | `http://localhost:8080/api/cities` | **Yes** (our pages from Day 3 to 13) |
| `http://localhost:3000/index.html` | `http://localhost:8080/api/cities` | **No** (different port) |
| `http://localhost:8080` | `http://127.0.0.1:8080` | **No** (different host text) |
| `http://localhost:8080` | `https://localhost:8080` | **No** (different scheme) |

> **Why does this rule exist?** You are logged in to your bank in one tab. Without the rule, any other website you open in another tab could use JavaScript to call your bank's API **with your login** and read your account. The browser protects you by refusing to hand the response to a script from another origin.

### 2.2 What is CORS?

**CORS** (Cross-Origin Resource Sharing) is the way a **server** says to the browser: *"it is fine, scripts from that other origin may read my answers."* The server does this with **response headers**:

```
Access-Control-Allow-Origin: http://localhost:3000
```

The browser compares this header with the origin of the page. If it matches, the script gets the response. If the header is missing or different, the browser **hides the response** and prints a CORS error.

**Four facts that every student must remember:**

1. **The browser enforces CORS, not the server.** Postman, curl and mobile apps ignore it. That is why "it works in Postman but not in my page" is the classic CORS symptom.
2. **The server already processed the request.** Our log says `200`. Only the **answer** is hidden from the script.
3. CORS is **not a security feature of the API.** It protects **users** from malicious web pages. A real attacker uses curl. Authentication and authorization (Days 12 and 13) protect the API.
4. The **server** decides who is allowed (a list of origins). The front-end developer cannot fix a CORS error in JavaScript.

### 2.3 Simple requests and preflight requests

For some requests the browser first sends a **question**: an `OPTIONS` request called the **preflight**.

```
 Browser                                                       BusGo server
    |  1. OPTIONS /api/bookings                                      |
    |     Origin: http://localhost:3000                              |
    |     Access-Control-Request-Method: POST                        |
    |     Access-Control-Request-Headers: authorization,content-type |
    |--------------------------------------------------------------->|
    |  2. 200 (no body)                                              |
    |     Access-Control-Allow-Origin: http://localhost:3000         |
    |     Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE,OPTIONS
    |     Access-Control-Allow-Headers: Authorization,Content-Type   |
    |     Access-Control-Max-Age: 3600                               |
    |<---------------------------------------------------------------|
    |  3. (the answer was "yes") the REAL request:                   |
    |     POST /api/bookings   Authorization: Bearer ...             |
    |--------------------------------------------------------------->|
    |  4. 201 + Access-Control-Allow-Origin: http://localhost:3000   |
    |<---------------------------------------------------------------|
```

| Request | Preflight? |
|---|---|
| `GET` with no special headers | No (a "simple" request), but the response still needs `Access-Control-Allow-Origin` |
| Any request with an `Authorization` header (our JWT!) | **Yes** |
| `POST` / `PUT` with `Content-Type: application/json` | **Yes** |
| `PUT`, `PATCH`, `DELETE` | **Yes** |

So **almost every call of BusGo triggers a preflight.** `Access-Control-Max-Age: 3600` lets the browser remember the answer for an hour.

### 2.4 CORS configuration in Spring

There are three ways. Only the last one is right for us.

| Way | Notes |
|---|---|
| `@CrossOrigin` on a controller or method | Quick and local. Easy to forget on one controller |
| `WebMvcConfigurer.addCorsMappings(...)` | Global, but works at the **MVC** level |
| **A `CorsConfigurationSource` bean + `http.cors(...)` in Spring Security** | **Global and works at the filter level. This is the one we use** |

**Why the security way?** The preflight has **no `Authorization` header** (the browser never sends credentials in it). Spring Security checks every request **before** Spring MVC sees it. If CORS is configured only at the MVC level, the security filters answer the preflight with **401** first, and the browser reports a CORS failure. Even worse, a normal **401 or 403 error response** would have **no CORS headers**, and the browser would show a **CORS error instead of the real 401**, which is very confusing.

With `http.cors(...)`, Spring Security's `CorsFilter` runs **first** in the chain: it answers the preflight itself and adds the CORS headers to **every** response, including our 401 and 403 JSON.

### 2.5 The settings we choose

| Setting | Our value | Why |
|---|---|---|
| Allowed origins | A **list** from configuration: `http://localhost:3000`, `http://localhost:5500`, ... | Exact match (scheme + host + port). In production: our real front-end address |
| Allowed methods | `GET, POST, PUT, PATCH, DELETE, OPTIONS` | What the API uses |
| Allowed headers | `Authorization`, `Content-Type` | What the front end sends |
| **Exposed headers** | `X-Request-Id`, `Location` | By default JavaScript can read **only a few** response headers. To read others, the server must **expose** them |
| Allow credentials | **false** | We use a Bearer token in a header, not cookies |
| Max age | 3600 seconds | Cache the preflight answer |

> **Never use `*` (allow every origin) on a server with real users.** And `*` cannot be combined with credentials: Spring refuses it. List the real origins.

### 2.6 The front-end project

```
busgo (Spring Boot, port 8080)           busgo-ui (plain HTML/CSS/JS, port 3000)
  /api/...  REST API                       index.html, search.html, booking.html, ...
  /buses.html, /trips.html  (admin tools)  js/config.js  <-- the ONLY place that knows the API address
```

- The UI is a **normal folder of static files**. Any web server can serve it (Python, Node, VS Code Live Server, Nginx).
- `js/config.js` holds `API_BASE_URL`. Every call is `API_BASE_URL + "/api/..."`. To move to production we change **one line**.
- The admin pages from Days 4 to 13 stay inside Spring Boot as **internal admin tools**.

### 2.7 The customer journey and the API calls behind it

| Page | What the user does | API calls |
|---|---|---|
| `index.html` | Chooses From, To, date | `GET /api/cities`, `GET /api/cities/popular` |
| `search.html` | Sees buses, filters, sorts, pages | `GET /api/trips/search?...` |
| `booking.html` | Picks seats, enters passengers, books | `GET /api/trips/{id}`, `GET /api/trips/{id}/seats`, `POST /api/bookings` |
| `ticket.html` | Sees the ticket | `GET /api/bookings/{pnr}` |
| `my-bookings.html` | Sees past tickets | `GET /api/bookings/my` |
| `login.html` | Logs in or registers | `POST /api/auth/login`, `POST /api/auth/register` |

### 2.8 UI design rules we follow

| Rule | Example |
|---|---|
| **Never trust the page.** The server validates everything again | Client checks "name not empty", server still answers 400 |
| **Escape text** before putting it in HTML | `esc(name)`: prevents XSS (Day 4) |
| **Show server errors in friendly words**, with the reference id | `Seat(s) [L2] already booked. (ref a3f9c2d1)` |
| **Disable the button** while a request is running | Prevents a double click from sending two bookings |
| **Refresh the data after a conflict** | The seat map reloads, so the user sees what was just taken |
| **Validate the `next` address** after login | Prevents an **open redirect** (`login.html?next=https://evil.example`) |
| Handle a **dead server** | `fetch` fails with a `TypeError` ("Failed to fetch") |

---

## 3. Step-by-Step

**We do it in the "see the problem first" order:**

1. Create the **`busgo-ui`** project (section 5) and start a small web server for it on port **3000**.
2. Open `http://localhost:3000`. See the **CORS error** (Demo 1).
3. Add the CORS configuration to the Spring project (section 5.1 to 5.3) and restart.
4. Reload the UI. Now it works. Walk through the whole customer journey.

---

## 4. Project Structure (after Day 14)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 13.

**The Spring Boot project (`busgo`)**: only five files change.

```
busgo
└── src
    └── main
        ├── java
        │   └── com
        │       └── busgo
        │           └── security
        │               ├── SecurityConfig.java        [CHANGED]  + .cors(...)
        │               └── CorsConfig.java            [NEW]  who may call us from a browser
        └── resources
            ├── application.properties                 [CHANGED]  version, default origin
            ├── application-dev.properties             [CHANGED]  allowed origins for development
            └── application-prod.properties            [CHANGED]  allowed origins from an environment variable
```

**The new front-end project (`busgo-ui`)**: a separate folder, **not** inside `busgo`.

```
busgo-ui
├── index.html                  [NEW]  home: search box
├── search.html                 [NEW]  results, filters, sorting, paging
├── booking.html                [NEW]  seat map, passengers, booking
├── ticket.html                 [NEW]  the ticket (printable)
├── my-bookings.html            [NEW]  my tickets
├── login.html                  [NEW]  login and register
├── css
│   └── style.css               [NEW]  one style sheet for all pages
└── js
    ├── config.js               [NEW]  API_BASE_URL
    ├── auth.js                 [NEW]  token, current user, user bar
    └── api.js                  [NEW]  apiFetch, error reading, small helpers
```

---

## 5. All Code Files with Explanation

### Part A: The front-end project

**Create the project:** in Eclipse use **File → New → Project... → General → Project**, name it `busgo-ui`, and create the files below. (Any folder and any editor is fine. Eclipse is only an editor here.)

**Start a web server for it** (open a command prompt **inside the `busgo-ui` folder**; use any one of these):

| Tool | Command | Address |
|---|---|---|
| Python 3 | `python -m http.server 3000` (on Windows also `py -m http.server 3000`) | `http://localhost:3000` |
| Node.js | `npx http-server -p 3000 -c-1` (`-c-1` switches caching off) | `http://localhost:3000` |
| VS Code **Live Server** extension | Right-click `index.html` → Open with Live Server | `http://127.0.0.1:5500` or `http://localhost:5500` |

> Do **not** double-click the HTML files: a `file://` page has the origin `null`, and CORS (and our `next` redirects) will not work properly. Always use a small web server. In the rest of the notes we assume **`http://localhost:3000`**.

---

#### A.1 `js/config.js`

```javascript
// The ONLY place that knows where the API lives.
// For another server (testing, production) change this one line.
const API_BASE_URL = "http://localhost:8080";
```

---

#### A.2 `js/auth.js`

```javascript
// Login helpers shared by all pages (JWT version, same idea as Day 13)
const TOKEN_KEY = "busgoToken";   // the JWT
const USER_KEY = "busgoUser";     // { id, name, email, role }

// A JWT payload is only Base64URL text: the page can READ it (not verify it)
function decodeJwtPayload(token) {
    const base64 = token.split(".")[1].replace(/-/g, "+").replace(/_/g, "/");
    const json = decodeURIComponent(
        atob(base64).split("").map(c => "%" + c.charCodeAt(0).toString(16).padStart(2, "0")).join(""));
    return JSON.parse(json);
}

// Remember the login for this browser tab only
function saveLogin(loginResponse) {
    sessionStorage.setItem(TOKEN_KEY, loginResponse.accessToken);
    sessionStorage.setItem(USER_KEY, JSON.stringify(loginResponse.user));
}

function clearLogin() {
    sessionStorage.removeItem(TOKEN_KEY);
    sessionStorage.removeItem(USER_KEY);
}

// The token, or null if there is none or it has already expired
function getToken() {
    const token = sessionStorage.getItem(TOKEN_KEY);
    if (!token) return null;
    try {
        const payload = decodeJwtPayload(token);
        if (payload.exp * 1000 <= Date.now()) {   // exp is in SECONDS
            clearLogin();
            return null;
        }
    } catch (e) {
        clearLogin();
        return null;
    }
    return token;
}

function currentUser() {
    if (!getToken()) return null;
    try {
        return JSON.parse(sessionStorage.getItem(USER_KEY));
    } catch (e) {
        return null;
    }
}

function logout() {
    clearLogin();
    window.location.href = "index.html";
}

// The page we are on, with its parameters, for example "booking.html?tripId=5"
function currentPage() {
    return (window.location.pathname.split("/").pop() || "index.html") + window.location.search;
}

// For pages that need a login: go to the login page and come back afterwards
function requireLogin() {
    if (currentUser()) return true;
    window.location.href = "login.html?next=" + encodeURIComponent(currentPage());
    return false;
}

// "Hello, Ravi | My bookings | Logout"  or  "Login / Register"
function renderUserBar(elementId) {
    const box = document.getElementById(elementId);
    if (!box) return;
    const user = currentUser();
    if (user) {
        box.innerHTML = "Hello, " + esc(user.name) +
            " <a href='my-bookings.html'>My bookings</a>" +
            " <a href='#' onclick='logout(); return false;'>Logout</a>";
    } else {
        box.innerHTML = "<a href='login.html'>Login / Register</a>";
    }
}
```

**Explanation:** the same token ideas as Day 13. The page keeps only the **token** and the user's name and role. `requireLogin()` remembers where the user wanted to go (`next`), so the login page can send him back.

---

#### A.3 `js/api.js`

```javascript
const NETWORK_ERROR =
    "Cannot reach the BusGo server. Is it running? (If the browser console says CORS, " +
    "check busgo.cors.allowed-origins.)";

// Escapes text before it is put into HTML (protects against XSS). Also safe inside attribute values.
function esc(text) {
    return String(text == null ? "" : text)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
}

// Calls the BusGo API. 'path' starts with /api/...
// Adds "Authorization: Bearer <token>" when somebody is logged in.
function apiFetch(path, options = {}) {
    const headers = Object.assign({}, options.headers);
    const token = getToken();
    if (token) {
        headers["Authorization"] = "Bearer " + token;
    }
    return fetch(API_BASE_URL + path, Object.assign({}, options, { headers: headers })).then(response => {
        // 401 for a logged-in user: the token is no longer accepted
        if (response.status === 401 && token) {
            clearLogin();
            window.location.href = "login.html?expired=1&next=" + encodeURIComponent(currentPage());
        }
        return response;
    });
}

// Turns an error response into a friendly text. Returns a Promise of a string.
function readError(response, fallback) {
    return response.json()
        .then(e => {
            let text = e.message || fallback;
            if (e.fieldErrors && e.fieldErrors.length) {
                text += ": " + e.fieldErrors.map(f => f.message).join("; ");
            }
            // The request id helps support to find the line in the server log.
            // The header can be read only because the server EXPOSES it (CORS).
            const ref = response.headers.get("X-Request-Id") || e.requestId;
            if (ref) {
                text += " (ref " + ref + ")";
            }
            return text;
        })
        .catch(() => fallback + " (status " + response.status + ")");
}

// fetch() fails with a TypeError when the server is down or CORS blocks the call
function errorText(err) {
    return (err instanceof TypeError) ? NETWORK_ERROR : String(err);
}

// Shows a message in the element with id="msg"
function showMessage(text, ok) {
    const msg = document.getElementById("msg");
    if (!msg) return;
    msg.textContent = text;
    msg.className = ok ? "msg ok" : "msg err";
}

function clearMessage() {
    const msg = document.getElementById("msg");
    if (msg) msg.className = "";
}

// 2026-12-04T21:00:00  ->  21:00
function timeOnly(dateTime) {
    return new Date(dateTime).toLocaleTimeString("en-IN", { hour: "2-digit", minute: "2-digit" });
}

// 2026-12-04T21:00:00  ->  04 Dec
function dayOnly(dateTime) {
    return new Date(dateTime).toLocaleDateString("en-IN", { day: "2-digit", month: "short" });
}

// A Date -> "2026-12-04"
function isoDate(date) {
    const month = String(date.getMonth() + 1).padStart(2, "0");
    const day = String(date.getDate()).padStart(2, "0");
    return date.getFullYear() + "-" + month + "-" + day;
}

// Sorts seat numbers naturally: L2 before L10
function seatCompare(a, b) {
    return a.localeCompare(b, undefined, { numeric: true });
}
```

**Explanation:**

- **All** API calls go through `apiFetch`: one place adds the token and handles an expired login.
- `readError` builds the message that the user sees, from our standard `ApiError` JSON (Day 9). It adds the **request id** (Day 11). `response.headers.get("X-Request-Id")` works **only because the server exposes that header** in its CORS configuration. Remove it from `exposedHeaders` and it returns `null`.
- `esc` now also escapes quotes, so it is safe inside `value="..."` attributes.
- `fetch` rejects with a `TypeError` when the server is down **or** when CORS blocks the response. `errorText` turns that into a helpful text.

---

#### A.4 `css/style.css`

```css
* { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, Helvetica, sans-serif; }
body { background: #f4f6f9; color: #333; }
a { color: #d84e55; }
.muted { color: #888; font-size: 13px; }

/* ---------- header ---------- */
.top { background: #d84e55; color: white; padding: 14px 40px; display: flex;
       justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }
.top a { color: white; text-decoration: none; }
.brand { font-size: 24px; font-weight: bold; }
.user-bar { font-size: 14px; }
.user-bar a { margin-left: 16px; }

/* ---------- layout ---------- */
main { max-width: 1000px; margin: 25px auto; padding: 0 20px; }
.card { background: white; border-radius: 10px; padding: 20px; margin-bottom: 18px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.card h2 { font-size: 18px; margin-bottom: 12px; }
.row { display: flex; gap: 12px; flex-wrap: wrap; align-items: end; }
.field { display: flex; flex-direction: column; flex: 1; min-width: 140px; }
.field label { font-size: 12px; color: #666; margin-bottom: 4px; }

/* ---------- forms and buttons ---------- */
input, select { width: 100%; padding: 9px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; }
button { background: #d84e55; color: white; border: none; padding: 10px 18px; border-radius: 6px;
         cursor: pointer; font-size: 14px; }
button:hover { background: #b83c43; }
button.grey { background: #777; }
button:disabled { background: #ccc; cursor: not-allowed; }
a.btn { display: inline-block; background: #d84e55; color: white; text-decoration: none;
        padding: 10px 18px; border-radius: 6px; font-size: 14px; }
a.btn.disabled { background: #ccc; pointer-events: none; }

/* ---------- messages ---------- */
.msg { margin-bottom: 15px; padding: 10px 14px; border-radius: 6px; font-size: 14px; display: none; }
.msg.ok { display: block; background: #e6f6ea; color: #1b6b32; }
.msg.err { display: block; background: #fdecee; color: #b0262e; }

/* ---------- home page ---------- */
.hero { background: linear-gradient(135deg, #d84e55, #f08a5d); color: white; padding: 45px 20px 55px;
        text-align: center; }
.hero h1 { font-size: 32px; margin-bottom: 8px; }
.hero p { margin-bottom: 25px; opacity: 0.95; }
.search-box { background: white; color: #333; max-width: 900px; margin: 0 auto; padding: 22px;
              border-radius: 12px; text-align: left; box-shadow: 0 6px 20px rgba(0,0,0,0.2); }
.chips { margin-top: 14px; }
.chip { display: inline-block; background: #fdecee; color: #d84e55; padding: 6px 14px; border-radius: 20px;
        margin: 0 8px 8px 0; font-size: 14px; cursor: pointer; }
.chip:hover { background: #f9d3d6; }

/* ---------- search results ---------- */
.summary-line { margin: 8px 0 12px; color: #555; font-size: 14px; }
.bus { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px; }
.bus .name { font-size: 17px; font-weight: bold; }
.bus small { color: #777; }
.tag { display: inline-block; margin-top: 6px; padding: 2px 10px; border-radius: 10px; font-size: 12px;
       color: white; background: #2e9e4f; }
.times { text-align: center; }
.times .t { font-size: 20px; font-weight: bold; }
.times .d { font-size: 12px; color: #888; }
.price { text-align: right; }
.price .fare { font-size: 22px; font-weight: bold; color: #d84e55; }
.pager { display: flex; justify-content: center; align-items: center; gap: 15px; margin: 20px 0; }

/* ---------- seat map ---------- */
.deck { display: inline-block; vertical-align: top; margin: 0 25px 15px 0; padding: 12px 14px;
        border: 2px solid #ddd; border-radius: 12px; background: #fafafa; }
.deck h3 { font-size: 13px; color: #777; margin-bottom: 10px; }
.seat-row { display: flex; margin-bottom: 8px; }
.seat { width: 48px; height: 40px; line-height: 36px; text-align: center; margin-right: 8px;
        border: 2px solid #2e9e4f; color: #2e9e4f; background: white; border-radius: 6px;
        font-size: 12px; font-weight: bold; cursor: pointer; user-select: none; }
.seat.sleeper { width: 42px; height: 66px; line-height: 62px; }
.seat.booked { border-color: #bbb; color: #aaa; background: #eee; cursor: not-allowed;
               text-decoration: line-through; }
.seat.selected { background: #d84e55; border-color: #d84e55; color: white; }
.seat.mini { display: inline-block; width: 30px; height: 22px; line-height: 18px; margin: 0 4px 0 12px;
             font-size: 10px; cursor: default; vertical-align: middle; }
.aisle { width: 26px; }
.legend { margin-bottom: 14px; font-size: 13px; color: #555; }

/* ---------- booking form ---------- */
.passenger { padding: 10px 0; border-bottom: 1px solid #eee; }
.seat-badge { background: #d84e55; color: white; border-radius: 6px; padding: 9px 12px; font-weight: bold;
              font-size: 14px; align-self: end; }
.summary { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 15px;
           font-size: 16px; }

/* ---------- ticket ---------- */
.ticket { border: 2px dashed #d84e55; }
.ticket .head { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; }
.ticket .pnr { font-size: 26px; font-weight: bold; letter-spacing: 2px; color: #d84e55; }
.ticket .route { font-size: 22px; font-weight: bold; margin: 14px 0 4px; }
.ticket table { width: 100%; border-collapse: collapse; margin-top: 14px; font-size: 14px; }
.ticket th, .ticket td { text-align: left; padding: 8px; border-bottom: 1px solid #eee; }
.status { display: inline-block; padding: 2px 12px; border-radius: 10px; color: white; font-size: 12px;
          background: #2e9e4f; }
.status.CANCELLED { background: #888; }

/* ---------- login ---------- */
.login-card { max-width: 420px; margin: 40px auto; }
.tabs { display: flex; margin-bottom: 18px; border-bottom: 2px solid #eee; }
.tab { flex: 1; text-align: center; padding: 10px; cursor: pointer; color: #777; }
.tab.active { color: #d84e55; border-bottom: 3px solid #d84e55; font-weight: bold; }
.login-card label { display: block; font-size: 13px; color: #666; margin: 12px 0 4px; }
.login-card button.full { width: 100%; margin-top: 18px; padding: 11px; font-size: 16px; }

/* ---------- print: only the ticket ---------- */
@media print {
    .top, .no-print, #msg { display: none !important; }
    body { background: white; }
    .card { box-shadow: none; }
}

/* ---------- small screens ---------- */
@media (max-width: 600px) {
    .top { padding: 12px 16px; }
    .deck { margin-right: 0; }
}
```

---

#### A.5 `index.html`: the home page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Book Bus Tickets</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="top">
        <a class="brand" href="index.html">&#128652; BusGo</a>
        <div class="user-bar" id="userBar"></div>
    </header>

    <section class="hero">
        <h1>Book bus tickets in minutes</h1>
        <p>Choose your cities and your date. We show you every bus.</p>

        <div class="search-box">
            <div id="msg" class="msg"></div>
            <div class="row">
                <div class="field"><label for="fromCity">FROM</label><select id="fromCity"></select></div>
                <div class="field" style="flex:0; min-width:50px;"><label>&nbsp;</label>
                    <button class="grey" onclick="swapCities()" title="Swap">&#8646;</button></div>
                <div class="field"><label for="toCity">TO</label><select id="toCity"></select></div>
                <div class="field"><label for="travelDate">DATE</label><input type="date" id="travelDate"></div>
                <button onclick="searchBuses()">Search Buses</button>
            </div>
            <div class="chips" id="popular"></div>
        </div>
    </section>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        renderUserBar("userBar");

        const fromSel = document.getElementById("fromCity");
        const toSel = document.getElementById("toCity");

        // Default date: tomorrow
        const tomorrow = new Date();
        tomorrow.setDate(tomorrow.getDate() + 1);
        document.getElementById("travelDate").value = isoDate(tomorrow);

        // ---------- GET /api/cities  and  GET /api/cities/popular ----------
        apiFetch("/api/cities")
            .then(r => r.json())
            .then(cities => {
                cities.forEach(c => {
                    fromSel.add(new Option(c.name, c.name));
                    toSel.add(new Option(c.name, c.name));
                });
                fromSel.value = "Hyderabad";
                toSel.value = "Bangalore";
            })
            .catch(err => showMessage(errorText(err), false));

        apiFetch("/api/cities/popular")
            .then(r => r.json())
            .then(cities => {
                const box = document.getElementById("popular");
                box.innerHTML = "<small class='muted'>Popular destinations: </small>";
                cities.forEach(c => {
                    const chip = document.createElement("span");
                    chip.className = "chip";
                    chip.textContent = c.name;
                    chip.onclick = () => { toSel.value = c.name; };    // a click sets the destination
                    box.appendChild(chip);
                });
            })
            .catch(() => { /* the message above is enough */ });

        function swapCities() {
            const temp = fromSel.value;
            fromSel.value = toSel.value;
            toSel.value = temp;
        }

        function searchBuses() {
            const from = fromSel.value;
            const to = toSel.value;
            const date = document.getElementById("travelDate").value;

            if (!from || !to || !date) {
                showMessage("Please choose From, To and the travel date", false);
                return;
            }
            if (from === to) {
                showMessage("From and To must be different cities", false);
                return;
            }
            window.location.href = "search.html?" + new URLSearchParams({ from: from, to: to, date: date });
        }
    </script>
</body>
</html>
```

---

#### A.6 `search.html`: results with filters, sorting and paging

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Search Buses</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="top">
        <a class="brand" href="index.html">&#128652; BusGo</a>
        <div class="user-bar" id="userBar"></div>
    </header>

    <main>
        <div id="msg" class="msg"></div>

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
                        <option>2</option><option selected>5</option><option>10</option>
                    </select></div>
            </div>
        </div>

        <div class="summary-line" id="summary"></div>
        <div id="results"></div>

        <div class="pager" id="pager" style="display:none;">
            <button id="prevBtn" onclick="search(currentPageIndex - 1)">&larr; Previous</button>
            <span id="pageInfo"></span>
            <button id="nextBtn" onclick="search(currentPageIndex + 1)">Next &rarr;</button>
        </div>
    </main>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        renderUserBar("userBar");

        let currentPageIndex = 0;
        const fromSel = document.getElementById("fromCity");
        const toSel = document.getElementById("toCity");

        function swapCities() {
            const temp = fromSel.value;
            fromSel.value = toSel.value;
            toSel.value = temp;
        }

        // ---------- GET /api/trips/search ----------
        function search(page) {
            const from = fromSel.value;
            const to = toSel.value;
            const date = document.getElementById("travelDate").value;
            if (!from || !to || !date) {
                showMessage("Please choose From, To and the travel date", false);
                return;
            }
            clearMessage();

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

            apiFetch("/api/trips/search?" + params.toString())
                .then(r => r.ok ? r.json() : readError(r, "Search failed").then(text => Promise.reject(text)))
                .then(result => render(result, from, to))
                .catch(err => showMessage(errorText(err), false));
        }

        function render(result, from, to) {
            currentPageIndex = result.page;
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
                const soldOut = t.availableSeats === 0;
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
                            <small>${t.availableSeats} of ${t.totalSeats} seats left</small><br><br>
                            <a class="btn ${soldOut ? 'disabled' : ''}" href="booking.html?tripId=${t.id}">
                                ${soldOut ? 'Sold out' : 'Select seats'}</a>
                        </div>
                    </div>`;
            });

            const pager = document.getElementById("pager");
            pager.style.display = result.totalPages > 1 ? "flex" : "none";
            document.getElementById("pageInfo").textContent = "Page " + (result.page + 1) + " of " + result.totalPages;
            document.getElementById("prevBtn").disabled = result.first;
            document.getElementById("nextBtn").disabled = result.last;
        }

        // ---------- start-up: fill the cities, read the address, search ----------
        const query = new URLSearchParams(window.location.search);

        apiFetch("/api/cities")
            .then(r => r.json())
            .then(cities => {
                cities.forEach(c => {
                    fromSel.add(new Option(c.name, c.name));
                    toSel.add(new Option(c.name, c.name));
                });
                const tomorrow = new Date();
                tomorrow.setDate(tomorrow.getDate() + 1);
                document.getElementById("travelDate").value = query.get("date") || isoDate(tomorrow);
                fromSel.value = query.get("from") || "Hyderabad";
                toSel.value = query.get("to") || "Bangalore";
                search(0);
            })
            .catch(err => showMessage(errorText(err), false));
    </script>
</body>
</html>
```

**Explanation:** this is the Day 8 search page, now calling `API_BASE_URL + ...` and with a **Select seats** button that opens `booking.html?tripId=...`. A sold-out bus gets a disabled button. All text from the API is passed through `esc(...)`.

---

#### A.7 `booking.html`: the seat map and the booking form

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Select Seats</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="top">
        <a class="brand" href="index.html">&#128652; BusGo</a>
        <div class="user-bar" id="userBar"></div>
    </header>

    <main>
        <div id="msg" class="msg"></div>

        <div class="card" id="tripCard">Loading the trip...</div>

        <div class="card">
            <h2>1. Choose your seats</h2>
            <div class="legend">
                <span class="seat mini">A1</span> Available
                <span class="seat mini booked">B1</span> Booked
                <span class="seat mini selected">S1</span> Selected
            </div>
            <div id="seatMap"></div>
        </div>

        <div class="card">
            <h2>2. Passenger details</h2>
            <div id="passengerList"><p class="muted">Select seats on the map above.</p></div>
        </div>

        <div class="card">
            <h2>3. Contact details</h2>
            <div class="row">
                <div class="field"><label>Name</label><input id="contactName" maxlength="100"></div>
                <div class="field"><label>Mobile (10 digits)</label><input id="contactPhone" maxlength="10"></div>
                <div class="field"><label>E-mail</label><input id="contactEmail" type="email" maxlength="150"></div>
            </div>
        </div>

        <div class="card summary">
            <div id="summary">No seat selected</div>
            <button id="bookBtn" disabled onclick="bookNow()">Book now</button>
        </div>
    </main>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        const MAX_SEATS = 6;   // the server checks the real limit (busgo.booking.max-seats-per-booking)

        const tripId = new URLSearchParams(window.location.search).get("tripId");

        let trip = null;                  // the trip (from the API)
        let seats = [];                   // the seats of the bus (from the API)
        const selected = new Set();       // the selected seat numbers
        const passengerData = {};         // seatNumber -> { name, age, gender }

        // Booking needs a login: go to the login page and come back here afterwards
        if (requireLogin()) {
            init();
        }

        function init() {
            renderUserBar("userBar");

            const user = currentUser();
            document.getElementById("contactName").value = user.name;
            document.getElementById("contactEmail").value = user.email;

            if (!tripId) {
                showMessage("No trip selected. Please search for a bus first.", false);
                return;
            }

            // ---------- GET /api/trips/{id} ----------
            apiFetch("/api/trips/" + encodeURIComponent(tripId))
                .then(r => r.ok ? r.json() : readError(r, "Could not load the trip").then(text => Promise.reject(text)))
                .then(t => {
                    trip = t;
                    renderTrip();
                    return loadSeats();
                })
                .catch(err => showMessage(errorText(err), false));
        }

        function renderTrip() {
            document.getElementById("tripCard").innerHTML = `
                <div class="bus">
                    <div>
                        <div class="name">${esc(trip.operatorName)}</div>
                        <small>${esc(trip.busNumber)}</small><br>
                        <span class="tag">${esc(trip.busCategory)}</span>
                    </div>
                    <div class="times">
                        <div class="t">${esc(trip.source)} &rarr; ${esc(trip.destination)}</div>
                        <div class="d">${dayOnly(trip.departureTime)}, ${timeOnly(trip.departureTime)}
                            &rarr; ${dayOnly(trip.arrivalTime)}, ${timeOnly(trip.arrivalTime)} (${esc(trip.duration)})</div>
                    </div>
                    <div class="price">
                        <div class="fare">&#8377;${trip.fare}</div>
                        <small>per seat</small>
                    </div>
                </div>`;
        }

        // ---------- GET /api/trips/{id}/seats ----------
        function loadSeats() {
            return apiFetch("/api/trips/" + encodeURIComponent(tripId) + "/seats")
                .then(r => r.ok ? r.json() : readError(r, "Could not load the seats").then(text => Promise.reject(text)))
                .then(list => {
                    seats = list;
                    // forget selected seats that somebody else has booked in the meantime
                    seats.forEach(s => { if (!s.available) selected.delete(s.seatNumber); });
                    renderSeats();
                    renderPassengers();
                    updateSummary();
                });
        }

        // ---------- the seat map ----------
        function renderSeats() {
            const isSleeper = trip.busCategory.toLowerCase().includes("sleeper");
            const perRow = isSleeper ? 3 : 4;      // sleeper: 1 + aisle + 2    seater: 2 + aisle + 2
            const leftCount = isSleeper ? 1 : 2;

            const box = document.getElementById("seatMap");
            box.innerHTML = "";

            ["LOWER", "UPPER"].forEach(deckName => {
                const deckSeats = seats.filter(s => s.deck === deckName);
                if (deckSeats.length === 0) return;

                const deck = document.createElement("div");
                deck.className = "deck";
                deck.innerHTML = "<h3>" + (deckName === "LOWER" ? "Lower deck" : "Upper deck") + "</h3>";

                for (let i = 0; i < deckSeats.length; i += perRow) {
                    const row = document.createElement("div");
                    row.className = "seat-row";
                    deckSeats.slice(i, i + perRow).forEach((seat, index) => {
                        if (index === leftCount) {
                            const aisle = document.createElement("div");
                            aisle.className = "aisle";
                            row.appendChild(aisle);
                        }
                        row.appendChild(createSeatElement(seat, isSleeper));
                    });
                    deck.appendChild(row);
                }
                box.appendChild(deck);
            });
        }

        function createSeatElement(seat, isSleeper) {
            const element = document.createElement("div");
            element.className = "seat" + (isSleeper ? " sleeper" : "");
            element.textContent = seat.seatNumber;

            if (!seat.available) {
                element.classList.add("booked");
                element.title = "Already booked";
            } else {
                element.title = "Available";
                if (selected.has(seat.seatNumber)) {
                    element.classList.add("selected");
                }
                element.onclick = () => toggleSeat(seat.seatNumber, element);
            }
            return element;
        }

        function toggleSeat(seatNumber, element) {
            clearMessage();
            if (selected.has(seatNumber)) {
                selected.delete(seatNumber);
                element.classList.remove("selected");
            } else {
                if (selected.size >= MAX_SEATS) {
                    showMessage("You can select at most " + MAX_SEATS + " seats", false);
                    return;
                }
                selected.add(seatNumber);
                element.classList.add("selected");
            }
            renderPassengers();
            updateSummary();
        }

        // ---------- passenger forms (one per selected seat) ----------
        function renderPassengers() {
            const box = document.getElementById("passengerList");
            box.innerHTML = "";

            if (selected.size === 0) {
                box.innerHTML = "<p class='muted'>Select seats on the map above.</p>";
                return;
            }

            [...selected].sort(seatCompare).forEach(seatNumber => {
                // keep what the user typed, even when other seats are selected or unselected
                const data = passengerData[seatNumber] || { name: "", age: "", gender: "MALE" };
                passengerData[seatNumber] = data;

                const options = ["MALE", "FEMALE", "OTHER"]
                    .map(g => `<option value="${g}" ${data.gender === g ? "selected" : ""}>${g}</option>`)
                    .join("");

                const row = document.createElement("div");
                row.className = "passenger row";
                row.innerHTML = `
                    <div class="seat-badge">${esc(seatNumber)}</div>
                    <div class="field"><label>Passenger name</label>
                        <input data-seat="${esc(seatNumber)}" data-key="name" maxlength="100" value="${esc(data.name)}"></div>
                    <div class="field" style="max-width:90px"><label>Age</label>
                        <input type="number" min="1" max="120" data-seat="${esc(seatNumber)}" data-key="age" value="${esc(data.age)}"></div>
                    <div class="field" style="max-width:140px"><label>Gender</label>
                        <select data-seat="${esc(seatNumber)}" data-key="gender">${options}</select></div>`;

                row.querySelectorAll("input, select").forEach(el => el.addEventListener("input", onPassengerInput));
                box.appendChild(row);
            });
        }

        function onPassengerInput(event) {
            const el = event.target;
            passengerData[el.dataset.seat][el.dataset.key] = el.value;
        }

        function updateSummary() {
            const summary = document.getElementById("summary");
            const button = document.getElementById("bookBtn");

            if (selected.size === 0 || !trip) {
                summary.textContent = "No seat selected";
                button.disabled = true;
                return;
            }
            const list = [...selected].sort(seatCompare).join(", ");
            summary.innerHTML = "<b>" + selected.size + " seat(s):</b> " + esc(list) +
                " &nbsp;|&nbsp; <b>Total: &#8377;" + (trip.fare * selected.size).toFixed(2) + "</b>";
            button.disabled = false;
        }

        // ---------- POST /api/bookings ----------
        function bookNow() {
            clearMessage();

            const passengers = [...selected].sort(seatCompare).map(seatNumber => {
                const p = passengerData[seatNumber];
                return { seatNumber: seatNumber, name: (p.name || "").trim(), age: Number(p.age), gender: p.gender };
            });

            // Quick checks for a better experience. The SERVER checks everything again.
            for (const p of passengers) {
                if (!p.name) {
                    showMessage("Please enter the passenger name for seat " + p.seatNumber, false);
                    return;
                }
                if (!p.age || p.age < 1 || p.age > 120) {
                    showMessage("Please enter a valid age (1 to 120) for seat " + p.seatNumber, false);
                    return;
                }
            }

            const request = {
                tripId: Number(tripId),
                contactName: document.getElementById("contactName").value.trim(),
                contactPhone: document.getElementById("contactPhone").value.trim(),
                contactEmail: document.getElementById("contactEmail").value.trim(),
                passengers: passengers
            };

            const button = document.getElementById("bookBtn");
            button.disabled = true;                 // no double click
            button.textContent = "Booking...";

            apiFetch("/api/bookings", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(request)
            })
            .then(r => {
                if (r.status === 201) {
                    return r.json().then(ticket => {
                        window.location.href = "ticket.html?pnr=" + encodeURIComponent(ticket.pnr);
                    });
                }
                return readError(r, "Booking failed").then(text => {
                    showMessage(text, false);
                    // somebody else may have taken a seat: show the real situation
                    if (r.status === 409) {
                        return loadSeats();
                    }
                });
            })
            .catch(err => showMessage(errorText(err), false))
            .finally(() => {
                button.textContent = "Book now";
                updateSummary();
            });
        }
    </script>
</body>
</html>
```

**Explanation (the interesting parts):**

- `requireLogin()` first: a visitor who is not logged in is sent to `login.html?next=booking.html%3FtripId%3D5` and returns here after logging in.
- The **seat map** is built from the API data: seats of the `LOWER` and `UPPER` deck are cut into rows (3 per row for a sleeper, 4 per row for a seater) with an aisle gap. Booked seats are grey and cannot be clicked.
- `selected` (a `Set`) holds the chosen seat numbers. For every selected seat a **passenger form** appears. `passengerData` keeps what the user typed, even when other seats are added or removed.
- The total price is `fare × number of seats`, shown live.
- `bookNow()` checks the obvious things, **disables the button** (no double submit), and posts the booking. The success answer `201` carries the ticket, and we move to `ticket.html?pnr=...`.
- On **409** (a seat was taken a moment ago, Day 10), the page shows the server's message **and reloads the seat map**, and unselects seats that are no longer free.
- Every API text goes through `esc(...)`.

---

#### A.8 `ticket.html`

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
        if (requireLogin()) {
            init();
        }

        function init() {
            renderUserBar("userBar");

            const pnr = new URLSearchParams(window.location.search).get("pnr");
            if (!pnr) {
                showMessage("No booking code was given.", false);
                return;
            }

            // ---------- GET /api/bookings/{pnr} ----------
            apiFetch("/api/bookings/" + encodeURIComponent(pnr))
                .then(r => r.ok ? r.json() : readError(r, "Could not load the ticket").then(text => Promise.reject(text)))
                .then(renderTicket)
                .catch(err => showMessage(errorText(err), false));
        }

        function renderTicket(t) {
            const rows = t.passengers.map(p => `
                <tr>
                    <td>${esc(p.seatNumber)}</td>
                    <td>${esc(p.name)}</td>
                    <td>${p.age}</td>
                    <td>${esc(p.gender)}</td>
                </tr>`).join("");

            document.getElementById("ticket").innerHTML = `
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

                    <table>
                        <thead><tr><th>Seat</th><th>Passenger</th><th>Age</th><th>Gender</th></tr></thead>
                        <tbody>${rows}</tbody>
                    </table>

                    <p style="margin-top:14px;"><b>Total paid: &#8377;${t.totalAmount.toFixed(2)}</b>
                        <span class="muted">(&#8377;${t.farePerSeat} x ${t.passengers.length})</span></p>
                    <p class="muted" style="margin-top:8px;">
                        Contact: ${esc(t.contactName)}, ${esc(t.contactPhone)}, ${esc(t.contactEmail)}
                        &nbsp;|&nbsp; Booked on ${dayOnly(t.bookedAt)}, ${timeOnly(t.bookedAt)}</p>
                </div>`;

            document.getElementById("actions").style.display = "block";
        }
    </script>
</body>
</html>
```

**Explanation:** only the owner (or an admin) can open a ticket (Day 12). Another customer sees the **403** message in the red bar. The `@media print` rules in `style.css` hide everything except the ticket when the user prints.

---

#### A.9 `my-bookings.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - My Bookings</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="top">
        <a class="brand" href="index.html">&#128652; BusGo</a>
        <div class="user-bar" id="userBar"></div>
    </header>

    <main>
        <h2 style="margin-bottom:14px;">My bookings</h2>
        <div id="msg" class="msg"></div>
        <div id="list"></div>
    </main>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        if (requireLogin()) {
            init();
        }

        function init() {
            renderUserBar("userBar");

            // ---------- GET /api/bookings/my ----------
            apiFetch("/api/bookings/my")
                .then(r => r.ok ? r.json() : readError(r, "Could not load your bookings").then(text => Promise.reject(text)))
                .then(render)
                .catch(err => showMessage(errorText(err), false));
        }

        function render(bookings) {
            const box = document.getElementById("list");
            if (bookings.length === 0) {
                box.innerHTML = "<div class='card'>You have no bookings yet. <a href='index.html'>Book a bus</a></div>";
                return;
            }
            bookings.forEach(b => {
                const seats = b.passengers.map(p => p.seatNumber).join(", ");
                box.innerHTML += `
                    <div class="card bus">
                        <div>
                            <div class="name">${esc(b.source)} &rarr; ${esc(b.destination)}</div>
                            <small>${esc(b.operatorName)} | ${dayOnly(b.departureTime)}, ${timeOnly(b.departureTime)}</small><br>
                            <span class="status ${esc(b.status)}">${esc(b.status)}</span>
                        </div>
                        <div class="times">
                            <div class="t">${esc(b.pnr)}</div>
                            <div class="d">Seats: ${esc(seats)}</div>
                        </div>
                        <div class="price">
                            <div class="fare">&#8377;${b.totalAmount.toFixed(2)}</div><br>
                            <a class="btn" href="ticket.html?pnr=${encodeURIComponent(b.pnr)}">View ticket</a>
                        </div>
                    </div>`;
            });
        }
    </script>
</body>
</html>
```

---

#### A.10 `login.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BusGo - Login</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="top">
        <a class="brand" href="index.html">&#128652; BusGo</a>
        <div class="user-bar" id="userBar"></div>
    </header>

    <main>
        <div class="card login-card">
            <div class="tabs">
                <div class="tab active" id="tabLogin" onclick="showTab('login')">Login</div>
                <div class="tab" id="tabRegister" onclick="showTab('register')">Register</div>
            </div>

            <div id="msg" class="msg"></div>

            <form id="loginForm">
                <label>E-mail</label>
                <input type="email" id="loginEmail" required>
                <label>Password</label>
                <input type="password" id="loginPassword" required>
                <button class="full" type="submit">Login</button>
            </form>

            <form id="registerForm" style="display:none;">
                <label>Full name</label>
                <input type="text" id="regName" required>
                <label>E-mail</label>
                <input type="email" id="regEmail" required>
                <label>Password (8+ characters, a letter and a digit)</label>
                <input type="password" id="regPassword" required>
                <button class="full" type="submit">Create account</button>
            </form>

            <p class="muted" style="margin-top:18px; line-height:1.7;">
                Development logins:<br>
                Customer: customer@busgo.com / Customer@123
            </p>
        </div>
    </main>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        renderUserBar("userBar");

        // Only plain pages of THIS site are accepted, for example "booking.html?tripId=5".
        // Without this check, login.html?next=https://evil.example would send the user to another
        // site right after login (an "open redirect").
        function safeNext(next) {
            if (next && /^[A-Za-z0-9_\-]+\.html(\?[A-Za-z0-9_\-=&%.]*)?$/.test(next)) {
                return next;
            }
            return "index.html";
        }

        function showTab(name) {
            const login = name === "login";
            document.getElementById("loginForm").style.display = login ? "block" : "none";
            document.getElementById("registerForm").style.display = login ? "none" : "block";
            document.getElementById("tabLogin").className = login ? "tab active" : "tab";
            document.getElementById("tabRegister").className = login ? "tab" : "tab active";
            clearMessage();
        }

        // ---------- POST /api/auth/login ----------
        document.getElementById("loginForm").addEventListener("submit", function (e) {
            e.preventDefault();
            const email = document.getElementById("loginEmail").value.trim();
            const password = document.getElementById("loginPassword").value;

            fetch(API_BASE_URL + "/api/auth/login", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({ email: email, password: password })
            })
            .then(r => {
                if (r.ok) {
                    return r.json().then(data => {
                        saveLogin(data);
                        const next = new URLSearchParams(window.location.search).get("next");
                        window.location.href = safeNext(next);
                    });
                }
                return readError(r, "Login failed").then(text => showMessage(text, false));
            })
            .catch(err => showMessage(errorText(err), false));
        });

        // ---------- POST /api/auth/register ----------
        document.getElementById("registerForm").addEventListener("submit", function (e) {
            e.preventDefault();
            const account = {
                name: document.getElementById("regName").value.trim(),
                email: document.getElementById("regEmail").value.trim(),
                password: document.getElementById("regPassword").value
            };

            fetch(API_BASE_URL + "/api/auth/register", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(account)
            })
            .then(r => {
                if (r.status === 201) {
                    showTab("login");
                    document.getElementById("loginEmail").value = account.email;
                    showMessage("Account created. Please log in.", true);
                    return;
                }
                return readError(r, "Could not create the account").then(text => showMessage(text, false));
            })
            .catch(err => showMessage(errorText(err), false));
        });

        // Redirected here because the session expired?
        if (new URLSearchParams(window.location.search).get("expired")) {
            showMessage("Your session has expired. Please log in again.", false);
        }
    </script>
</body>
</html>
```

**Explanation:** after a successful login, the user is sent to `next` (the page he wanted) **only if** it passes `safeNext(...)`. The login and register calls use plain `fetch` (not `apiFetch`) on purpose: `apiFetch` sends the old token and redirects on a 401, but a **wrong password** is also a 401 and must simply show a message. The password is sent only to `/api/auth/...` and never stored.

---

### Part B: The Spring Boot project: the CORS configuration

#### B.1 `CorsConfig.java` (NEW)

**Path:** `src/main/java/com/busgo/security/CorsConfig.java`

```java
package com.busgo.security;

import java.util.Arrays;
import java.util.List;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

// Tells browsers which web sites (origins) may call our API from JavaScript.
// Spring Security's CorsFilter uses this bean (see SecurityConfig: http.cors(...)).
@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource(
            // A comma-separated list in the properties file becomes a String array
            @Value("${busgo.cors.allowed-origins}") String[] allowedOrigins) {

        CorsConfiguration config = new CorsConfiguration();

        // Exact match of scheme + host + port. Never "*" on a real server.
        config.setAllowedOrigins(Arrays.stream(allowedOrigins).map(String::trim).toList());

        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));

        // The headers our front end sends
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));

        // The response headers JavaScript may read (the request id from Day 11, the Location of a new item)
        config.setExposedHeaders(List.of("X-Request-Id", "Location"));

        // We use a token in a header, not cookies
        config.setAllowCredentials(false);

        // The browser may remember the preflight answer for one hour
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);   // only the API needs CORS
        return source;
    }
}
```

**Explanation:**

- The bean name `corsConfigurationSource` is what Spring Security looks for.
- The origins come from **configuration**, so development and production have different lists without changing code (Day 2 idea).
- `registerCorsConfiguration("/api/**", ...)` limits CORS to the API URLs.
- `setExposedHeaders(...)`: without it, `response.headers.get("X-Request-Id")` in our JavaScript would return `null`.

---

#### B.2 `SecurityConfig.java` (CHANGED, two lines)

**Path:** `src/main/java/com/busgo/security/SecurityConfig.java`

Add the import:

```java
import org.springframework.security.config.Customizer;
```

Add `.cors(Customizer.withDefaults())` as the **first** call on `http`:

```java
        http
            // CORS: let Spring Security's CorsFilter use our CorsConfigurationSource bean.
            // It answers the browser's preflight (OPTIONS) request BEFORE any login check
            // and adds the CORS headers to every response, including 401 and 403.
            .cors(Customizer.withDefaults())

            // No sessions, no cookies: every request carries its own token
            .csrf(csrf -> csrf.disable())
            // ... everything else stays exactly as on Day 13 ...
```

**Explanation:** `Customizer.withDefaults()` means "use the defaults": the default for CORS is "find a bean of type `CorsConfigurationSource`", which is our `CorsConfig`. Nothing else in the file changes.

---

#### B.3 Properties (CHANGED)

**`application.properties`**: change the version and add a safe default:

```properties
busgo.app.version=0.0.14
```

```properties
# ---------- CORS (Day 14) ----------
# Which web sites may call the API from a browser (comma-separated). Profiles override it.
busgo.cors.allowed-origins=http://localhost:3000
```

**`application-dev.properties`**: add:

```properties
# ---------- CORS (Day 14) ----------
# The common local web servers: Python / Node (3000), VS Code Live Server (5500), Vite (5173).
# "localhost" and "127.0.0.1" are DIFFERENT origins, so both are listed for 5500.
busgo.cors.allowed-origins=http://localhost:3000,http://localhost:5500,http://127.0.0.1:5500,http://localhost:5173
```

**`application-prod.properties`**: add:

```properties
# ---------- CORS (Day 14) ----------
# The real address of the front end, from an environment variable. Example: https://www.busgo.example
busgo.cors.allowed-origins=${CORS_ALLOWED_ORIGINS}
```

**Explanation:** in production the list contains **only the real front-end address** (with `https`), set in an environment variable. If the variable is missing, the application refuses to start, which is the safe failure we used for the database password and the JWT secret.

---

## 6. How to Run and Test

### 6.1 Start both applications

1. Start the Spring Boot app (port **8080**). It does **not** yet have the CORS code (do Part B **after** Demo 1).
2. In the `busgo-ui` folder start the web server, for example `python -m http.server 3000`.
3. Open **`http://localhost:3000`** in Chrome, then press **F12** to open DevTools.

### 6.2 Before the fix: the CORS error (Demo 1)

The page opens, but the From and To lists are empty, and the red bar says `Cannot reach the BusGo server...`. In the DevTools **Console**:

```
Access to fetch at 'http://localhost:8080/api/cities' from origin 'http://localhost:3000'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present
on the requested resource.
```

Now look at the **Eclipse console** of the Spring app:

```
14:30:11.201 INFO  [4be8a0c3] c.b.config.RequestLoggingFilter - GET /api/cities -> 200 (9 ms)
```

**The server answered 200.** The browser received the data and then **refused to give it to the script.** Open the same URL in the browser's address bar or in Postman: the JSON appears, because that is not a cross-origin script request.

### 6.3 After the fix

Add Part B (`CorsConfig`, the two lines in `SecurityConfig`, the properties) and **restart the Spring Boot app**. Reload `http://localhost:3000`.

Open DevTools → **Network**, click a request to `cities`, and look at the **Headers**:

```
Request:   Origin: http://localhost:3000
Response:  Access-Control-Allow-Origin: http://localhost:3000
           Access-Control-Expose-Headers: X-Request-Id,Location
```

Now log in (see below) and book something. For the `POST /api/bookings` request you will see **two** entries in the Network tab:

1. **`OPTIONS` (the preflight)**, status **200**, with

```
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization,content-type
```

and the response

```
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET,POST,PUT,PATCH,DELETE,OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 3600
```

2. The real **`POST`**, status **201**.

### 6.4 The complete customer journey

1. Open `http://localhost:3000`. The cities and the popular destinations appear. **Hyderabad → Bangalore**, tomorrow's date (use a date that has sample trips; see Day 8 if you need to refresh them). Click **Search Buses**.
2. `search.html` shows result cards with **"34 of 36 seats left"**. Try the filters, sorting and paging.
3. Click **Select seats** on a bus. You are **not logged in**, so you land on `login.html?next=booking.html%3FtripId%3D...`.
4. Log in as `customer@busgo.com` / `Customer@123`. You come **back to the booking page of the same trip** (the `next` address worked).
5. The **seat map** appears with the lower and upper deck. Booked seats are grey. Click `L1` and `L2`: they turn red, two passenger forms appear, and the bottom line shows `2 seat(s): L1, L2 | Total: ₹2400.00`.
6. Fill in the passengers (name, age, gender) and the contact mobile number (10 digits). Click **Book now**.
7. You arrive at `ticket.html?pnr=BG...` with the **ticket**: PNR, route, times, passengers, total. Click **Print ticket** and see the print preview (only the ticket).
8. Click **My bookings** and see the ticket in the list. Click **View ticket**.
9. Go back to the search for the same bus: it now says **"32 of 36 seats left"**, and the seat map shows `L1` and `L2` as booked.
10. Log out. Open `my-bookings.html` directly: you are sent to the login page.

### 6.5 Error situations in the UI

| What you do | What you see |
|---|---|
| Book with the phone number `12345` | Red bar: `Validation failed for 1 error(s): Phone must be a 10-digit Indian mobile number (ref 7be10f44)` |
| Select a 7th seat | `You can select at most 6 seats` |
| Two customers pick the **same seat** (use two browsers or a private window with a second account). The first one books, the second clicks **Book now** | The second gets `Seat(s) [L5] already booked. Please choose other seats. (ref ...)`, **and the seat map reloads** with `L5` grey |
| Open the ticket of another customer (change the `pnr` in the address) | `You do not have permission to access this resource (ref ...)` |
| Stop the Spring Boot app and click **Search Buses** | `Cannot reach the BusGo server. Is it running? ...` |
| Wait until the token expires (or set the lifetime to 1 minute as on Day 13) and click anything protected | You are sent to `login.html` with `Your session has expired. Please log in again.` |

### 6.6 The origin must match exactly

1. Open **`http://127.0.0.1:3000`** (the same server, but a different host text). Reload. The CORS error comes back, because `http://127.0.0.1:3000` is **not** in the allowed list.
2. Add `http://127.0.0.1:3000` to `busgo.cors.allowed-origins` in `application-dev.properties`, restart, and it works. Remove it again.

### 6.7 Check from Postman: CORS does not apply

Send these two requests:

1. `GET http://localhost:8080/api/cities` with **no** `Origin` header (the Postman default) → **200 and the data**. Postman does not enforce CORS, and a request without an `Origin` header is not a cross-origin browser request.
2. The same request with the header `Origin: http://evil.example` → **403** with the text `Invalid CORS request`. Spring's CORS filter itself refuses a browser-style request from an origin that is not on our list.

Now the important point: a real attacker simply **leaves out the `Origin` header** (as in request 1) or uses curl, so CORS cannot protect the API. CORS protects **browser users** from malicious web pages. **Authentication and authorization** (Days 12 and 13) protect the API.

---

## 7. Live Demos for the Class

### Demo 1: See the CORS error first

Follow 6.2. Ask: *"The server log says 200. Who blocked the answer?"* (The browser.) *"Can the front-end developer fix this in JavaScript?"* (No. Only the server can allow an origin.)

### Demo 2: "It works in Postman"

Follow 6.7. Explain why this sentence appears in every company on the first day of every front-end project.

### Demo 3: Read the preflight

Follow 6.3. Use the Network tab filter `Fetch/XHR`. Click the `OPTIONS` request and then the `POST` request. Ask: *"Why does the preflight not contain the `Authorization` header?"* (Browsers never send credentials in a preflight. That is why `/api/**` must answer an `OPTIONS` request **before** the login check.)

### Demo 4: MVC-only CORS: the confusing 401

1. In `SecurityConfig`, temporarily **remove** `.cors(Customizer.withDefaults())`. Restart.
2. In `CorsConfig`'s place, add a class `WebConfig implements WebMvcConfigurer` with `addCorsMappings` allowing `http://localhost:3000` for `/api/**` (this is MVC-level CORS).
3. Reload the UI and log in. The login works (the `/api/auth/login` URL is open to every HTTP method, so its preflight reaches MVC, which answers it). Now click **My bookings**: this call has an `Authorization` header, so the browser sends a preflight first, and the console shows *"Response to preflight request doesn't pass access control check: It does not have HTTP ok status"*.
4. In Postman send `OPTIONS http://localhost:8080/api/bookings/my` with the headers `Origin: http://localhost:3000` and `Access-Control-Request-Method: GET`. The answer is **401**.
5. Explain: the security rules for protected URLs do not match an `OPTIONS` request that has no token, so Spring Security answered the preflight with 401 **before** MVC could add the CORS headers. Restore `.cors(Customizer.withDefaults())` and delete `WebConfig`.

### Demo 5: Error responses need CORS headers too

With the correct configuration, log in with a **wrong password** in the UI. The red bar shows `Invalid email or password (ref ...)`. Explain: the **401** body was readable only because Spring Security's `CorsFilter` also adds the CORS headers to error responses. (In Demo 4, the browser would show "CORS error" instead of the 401.)

### Demo 6: Expose the header

1. In `CorsConfig` remove `"X-Request-Id"` from `setExposedHeaders`. Restart and cause an error in the UI.
2. The red bar still shows the reference, because the same id is also in the JSON body (`e.requestId`). In the browser console run `fetch("http://localhost:8080/api/cities").then(r => console.log(r.headers.get("X-Request-Id")))` from the UI page: `null`. Put it back and it prints the id.
3. Lesson: **by default JavaScript sees only a handful of response headers.**

### Demo 7: Two customers, one seat

Use two browsers (or one normal and one private window) with two accounts on the same trip. Both select `L5`. In the second browser, **do not click yet**. In the first, click **Book now** (success). In the second, click **Book now**: the conflict message appears and the seat turns grey. This is the Day 10 race made visible: the unique key in MySQL decides who wins.

### Demo 8: The open redirect

Open `http://localhost:3000/login.html?next=https://evil.example` and log in. You land on `index.html` (not on the other site) thanks to `safeNext`. Temporarily replace `safeNext(next)` by `next || "index.html"` and repeat: you are sent to the other site. Explain why attackers love such links in e-mails (the address starts with the **real** BusGo site). Restore the check.

---

## 8. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `blocked by CORS policy: No 'Access-Control-Allow-Origin' header` | The origin of the page is not in the allowed list, or the configuration is not active | Compare the origin in the message with `busgo.cors.allowed-origins` **exactly**. Restart the Spring app |
| It works on `localhost:3000` but not on `127.0.0.1:3000` | They are different origins | List each origin that you use |
| Origin with a trailing slash in the properties (`http://localhost:3000/`) | The browser origin has no slash, so it never matches | Write `http://localhost:3000` |
| `Response to preflight request doesn't pass access control check: It does not have HTTP ok status` | The preflight got 401/403, because CORS is not in the security filter chain | Add `.cors(Customizer.withDefaults())` and the `CorsConfigurationSource` bean |
| A 401 or 403 shows up as a CORS error in the browser | The CORS headers are missing on error responses (MVC-level CORS only) | Use the Spring Security CORS filter (section 2.4) |
| `When allowCredentials is true, allowedOrigins cannot contain the special value "*"` | `*` together with credentials | List the real origins (we use `allowCredentials = false`) |
| `response.headers.get("X-Request-Id")` is `null` | Header not exposed | Add it to `setExposedHeaders` |
| Works in Postman, not in the browser | CORS is enforced by browsers only | Fix the server configuration, not the page |
| Page opened as `file:///...` shows CORS errors, and `next` redirects fail | The origin of a file page is `null` | Always serve the UI from a web server |
| `Failed to fetch` / `TypeError` with no response | The server is down, wrong port in `config.js`, or CORS | Check `API_BASE_URL`, the server log, and the console |
| `Unexpected token '<' in JSON` | The URL returned an HTML page (404): wrong path or wrong `API_BASE_URL` | Check the address in the Network tab |
| Changes to the HTML or JS do not show up | Browser cache | Hard reload (Ctrl + F5), or `npx http-server -c-1` |
| `Mixed Content` error | An `https` page calls an `http` API | Use `https` for both in production |
| After login you always land on the home page | `next` did not pass `safeNext` (for example it has a `/` or a space) | Keep `next` as `page.html?name=value` |
| Seat map is empty | The trip has no seats (bus created before Day 7), or the API call failed | Check the Network tab and restart the app (seats are seeded) |
| `.toFixed is not a function` | `totalAmount` is a string or undefined | Check the API response in the Network tab |
| Booking buttons stay disabled | No seat selected, or an error left `disabled = true` | Check `updateSummary()` and the `finally` block |
| The ticket page shows 403 for your own ticket | You are logged in as another user, or the booking is an old one without an owner | Log in as the owner (or as the admin) |

---

## 9. Recap

- An **origin** = scheme + host + port. The browser's **Same-Origin Policy** stops a page from reading answers from another origin. It protects **users**.
- **CORS** is the server's way to allow other origins, with headers such as `Access-Control-Allow-Origin`. The **browser** enforces it. Postman and curl do not care. The server has already processed the request.
- Requests with an `Authorization` header or a JSON body first send a **preflight** `OPTIONS` request. `Access-Control-Max-Age` lets the browser cache the answer.
- With Spring Security, configure CORS in the **security chain**: a `CorsConfigurationSource` bean + `http.cors(Customizer.withDefaults())`. Otherwise the preflight gets a 401, and error responses lack CORS headers.
- Allowed origins are an **exact list** from configuration (dev vs prod). **Never `*`** on a server with real users. List the response headers that JavaScript needs under **exposed headers**.
- A separate **front-end project** talks to the API through one `API_BASE_URL`. The UI is only static files.
- The UI shares code in small files: `config.js`, `auth.js`, `api.js`. All calls go through `apiFetch`.
- Good UI habits: **escape** text, show the server's messages with the **request id**, **disable** buttons during a request, **refresh** after a conflict, validate the **`next`** redirect, and handle a dead server.
- The **seat map** is just the seats from the API drawn as a grid. The server still decides who gets the seat (Day 10).

---

## 10. Interview Questions

1. What is the Same-Origin Policy? What makes up an origin?
2. What is CORS? Who enforces it, the browser or the server?
3. Why does a request work in Postman but fail in the browser?
4. What is a preflight request? Which requests trigger one?
5. Which response headers does the server send for CORS? What does `Access-Control-Max-Age` do?
6. What are "exposed headers"? Why do we expose `X-Request-Id`?
7. What are the ways to configure CORS in Spring? Why is the Spring Security way the right one when security is on?
8. Why is `Access-Control-Allow-Origin: *` dangerous on a production API? Why can it not be combined with credentials?
9. Is CORS a way to protect the API from attackers? What protects the API instead?
10. What is an open redirect? How did we prevent it on the login page?
11. Why do we disable the **Book now** button while the request is running?
12. Why does the page reload the seat map after a 409 response?
13. Why should the server validate everything again, even if the page already checked it?
14. What are the advantages and the costs of a separate front-end project compared with serving the pages from Spring Boot?

---

## 11. Homework

1. **Return trip.** On a ticket (and on the result cards) add a **"Return trip"** button that opens `search.html` with From and To swapped and the date one day later.
2. **Seat counts.** Show "Lower deck: 17 free" and "Upper deck: 18 free" above the seat map, calculated from the `available` flags.
3. **Cancel button.** If you built the cancel API as homework on Day 12, add a **Cancel booking** button to `ticket.html` (with a `confirm(...)` question). Handle the 409 and 403 answers.
4. **Mobile layout.** Make the seat map and the cards comfortable on a phone-size window (use Chrome DevTools → Toggle device toolbar). Add CSS media queries.
5. **Keep the selection across login.** Before `requireLogin()` redirects from `booking.html`, save the selected seats in `sessionStorage`, and restore them after the login.
6. **Loading state.** Show a small "Loading..." text or spinner while the search, the seats and the ticket are loading.
7. **Same origin.** Copy the `busgo-ui` files into `src/main/resources/static/ui/` of the Spring Boot project and open `http://localhost:8080/ui/index.html`. Set `API_BASE_URL = ""`. Does it work without CORS? List two advantages and two disadvantages of this approach.
8. **Production list.** Write down (on paper) the value of `CORS_ALLOWED_ORIGINS` for a site `https://www.busgo.example`. Why must it be `https` and have no trailing slash?
9. **Challenge (accessibility).** Make the seats reachable with the keyboard (`tabindex`, `Enter`/`Space` to select, `aria-label="Seat L1, available"`).
10. **Challenge (CSP).** Research the HTTP header `Content-Security-Policy`. Write a policy for `busgo-ui` that allows scripts only from your own origin. What would it block?
