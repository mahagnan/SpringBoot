# Day 17: Real Payments with Razorpay, Cancellation with Refund Rules and Booking History

**Project:** BusGo, a Bus Ticket Booking System
**IDE:** Eclipse | **Tools:** Razorpay Dashboard (Test Mode), Postman, MySQL Workbench, browser DevTools | **Builds on:** Day 16 project

---

## 1. Goal of Today

On Day 16 a customer holds seats and then presses a plain "Confirm" button. That button is a **hole in the shop**: anybody could keep seats without paying. Today we close it with a **real payment gateway, Razorpay**, and finish the whole journey:

**search → choose seats → hold → PAY with Razorpay → ticket → CANCEL with a refund → history**

> **Test Mode:** Razorpay gives every account a **Test Mode** with test keys (`rzp_test_...`). It behaves like the real thing (the real Checkout pop-up, real API calls, a real dashboard), but **no real money moves**. The account is free, and **KYC is needed only for Live Mode**.

By the end of the class, every student will:

- Explain how a real gateway works: **order → checkout → signature verification → webhook → refund**
- Create a Razorpay **Test Mode** account and use the Razorpay **Checkout** button in the web app
- Call an **external HTTP API** from Spring (`RestClient`) with timeouts and good error handling
- **Verify an HMAC-SHA256 signature** and understand why the server must never trust the browser
- Handle a **webhook** (a call from Razorpay to our server), using the **raw body** and a signature
- Handle the hard case: a customer **pays after the seats were released** (automatic refund)
- Keep **secrets** (API keys) out of the code and out of Git
- Use **`BigDecimal`** for money and **paise** for the gateway
- Apply a **cancellation policy** (100% / 50% / 0%) with a **refund preview**, and show a **booking history** with a **receipt**

### Output students will see

| What | Output |
|---|---|
| Console at startup | `Razorpay gateway ready (key rzp_test_..., TEST mode)` |
| Ticket page (PENDING) | A countdown and a **Pay with Razorpay** button |
| Click Pay | The real **Razorpay Checkout** pop-up (card, UPI, net banking) in test mode |
| After a successful test payment | The page says "Payment verified", the ticket turns **CONFIRMED** and shows a **receipt** (`pay_...`) |
| Razorpay Dashboard → Test Mode → Transactions | The same payment, and later the **refund** |
| `POST /api/bookings/{pnr}/payment-verify` with one changed letter in the signature | **400** `Payment verification failed` |
| The same verify request sent again | **200**, the same answer, nothing happens twice |
| A webhook with a wrong signature | **400**. With a right signature the booking is confirmed even if the browser tab was closed |
| Paying **after** the hold ended | **409**, and the money is **refunded automatically** |
| `GET /api/bookings/{pnr}/cancellation-preview` | "If you cancel now, you get 50% back: Rs. 1200.00." |
| `POST /api/bookings/{pnr}/cancel` | `CANCELLED`, seats free again, a **real Razorpay refund** is created |
| Cancel more than 24 h / 6 to 24 h / less than 6 h before departure / after departure | **100%** / **50%** / **0%** / **409** |
| `GET /api/bookings/my?scope=upcoming`, `past`, `cancelled` | The booking history, filtered |
| MySQL Workbench | The table `payments`: `DECIMAL(10,2)` amounts, `gateway_order_id`, `gateway_payment_id` (both unique), **no card data at all** |

---

## 2. Concept Explanation

### 2.1 The payment journey

```
 PENDING --(customer pays, signature OK)--> CONFIRMED --(cancel + refund)--> CANCELLED
    |
    |--(hold time over, the job runs)--> EXPIRED
    '--(cancel)--> CANCELLED   (nothing was paid, nothing to refund)
```

Every payment attempt is saved in the table `payments` with its own status:

| Payment status | Meaning |
|---|---|
| `CREATED` | We created an **order** at Razorpay and are waiting for the customer to pay |
| `SUCCESS` | The money was captured |
| `REFUNDED` | Money was given back (all or part of it) |

(Failed card attempts stay at Razorpay: you can see them in the dashboard. The customer simply tries again inside the same Checkout window.)

### 2.2 Why a real gateway, and why the card never reaches our server

A shop must **never** handle card numbers itself: strict laws and security standards (PCI DSS) apply. So a gateway works like this:

```
 Customer's browser                BusGo server                      Razorpay
        |                                |                               |
        | 1. "I want to pay"             |                               |
        |------------------------------->|  2. create ORDER (amount)     |
        |                                |------------------------------>|
        |                                |  3. order_id = order_Nx...    |
        |  4. order_id + public key id   |<------------------------------|
        |<-------------------------------|                               |
        |                                                                |
        | 5. Razorpay CHECKOUT pop-up: the customer types the card,      |
        |    UPI id or bank. THIS GOES DIRECTLY TO RAZORPAY.             |
        |--------------------------------------------------------------->|
        | 6. payment_id + signature (proof of payment)                   |
        |<---------------------------------------------------------------|
        | 7. send payment_id + order_id + signature                      |
        |------------------------------->|  8. VERIFY the signature      |
        |                                |     (and ask Razorpay)        |
        |                                |------------------------------>|
        | 9. booking CONFIRMED           |                               |
        |<-------------------------------|                               |
        |                                |  10. WEBHOOK "payment.captured" (a second, independent message)
        |                                |<------------------------------|
```

The important facts:

- **The amount is decided by the server** (from the booking). The browser never sends a price.
- The card data goes **from the customer's browser to Razorpay**. We only see `order_id`, `payment_id` and the signature.
- Steps 7 and 8 exist because **the browser cannot be trusted**: anybody can send a fake "I paid" request.

### 2.3 The five calls we use

| Step | Who calls whom | What |
|---|---|---|
| **Create order** | our server → Razorpay `POST /v1/orders` | `{amount (in paise), currency: "INR", receipt: "<PNR>"}` → `order_...` |
| **Checkout** | browser → Razorpay (JavaScript `checkout.js`) | The customer pays. We get `razorpay_payment_id`, `razorpay_order_id`, `razorpay_signature` |
| **Verify** | our server | Check the signature. Then ask Razorpay `GET /v1/payments/{id}` (is it really paid, for this order, for this amount?). If it is only *authorized*, **capture** it (`POST /v1/payments/{id}/capture`) |
| **Webhook** | Razorpay → our server `POST /api/payments/razorpay/webhook` | "payment.captured": a second confirmation that does not depend on the browser |
| **Refund** | our server → Razorpay `POST /v1/payments/{id}/refund` | `{amount (in paise)}` |

Authentication to the Razorpay API is **HTTP Basic**: user = **Key Id**, password = **Key Secret**. (You know Basic authentication from Day 12.)

> The details of the Razorpay API and the test values can change. The Razorpay documentation (razorpay.com/docs: *Payments → Standard Checkout*, *Orders API*, *Refunds API*, *Webhooks*, *Test card details*) is the source of truth. The ideas in these notes stay the same.

### 2.4 Never trust the browser: the signature

After the customer pays, Razorpay hands **the browser** three values. The browser passes them to us. A hacker can type any three values. How do we know that Razorpay really created them?

**Razorpay signs them with the Key Secret**, which only Razorpay and we know:

```
 signature = HMAC_SHA256( order_id + "|" + payment_id , KEY_SECRET )      (shown as lowercase hex)
```

Our server computes the same value and **compares**. A forged request fails, because the hacker does not know the secret.

> **Analogy:** a cinema ticket with a **hologram stamp**. Everybody can copy the seat number, but nobody can copy the stamp. The door staff only check the stamp. (This is the same idea as the JWT signature of Day 13.)

Rules:

- **HMAC** = a hash that also mixes in a **secret key**. Nobody can produce the right value without the key, and you cannot go back from the value to the key.
- Compare signatures with a **constant-time** comparison (`MessageDigest.isEqual`). A normal `equals` stops at the first different character, and the **time** it takes can leak information to an attacker.
- The **Key Secret never goes to the browser or the log**. The **Key Id** is public (the browser needs it to open Checkout).

### 2.5 Webhooks: when the browser never comes back

What if the customer pays, and then closes the tab, or the phone loses its network **before step 7**? Razorpay has the money, but our booking is still `PENDING` and will **expire**. A **webhook** solves it: Razorpay itself calls our server.

```
 POST /api/payments/razorpay/webhook
 X-Razorpay-Signature: 9f2c...            (HMAC-SHA256 of the RAW body with the WEBHOOK SECRET)
 {"event":"payment.captured","payload":{"payment":{"entity":{"id":"pay_...","order_id":"order_...","amount":240000,"method":"upi"}}}}
```

Rules for a webhook endpoint:

| Rule | Why |
|---|---|
| **Verify the signature of the RAW body first**, then parse | Anybody on the internet can call this public URL. If you parse and re-write the JSON, the bytes change and the signature no longer matches |
| It is **public** (no login), the signature is the "login" | Razorpay has no JWT for us |
| Be **idempotent** | Razorpay retries when we do not answer 200, and may send the same event twice |
| Answer **200** quickly for events that we do not need | Otherwise Razorpay keeps retrying |
| Look at **our own data** (order id, amount), not only at the message | Defence in depth |

The **webhook secret** is a separate secret that **you** choose in the Razorpay dashboard when you add the webhook URL.

### 2.6 The hard case: paying after the hold ended

The customer opens Checkout at minute 1:50 of a 2-minute hold, and finishes paying at 2:10. Meanwhile the job released the seats, and somebody else may have booked them. Money was taken for seats that are **no longer ours**.

Rule: **if a captured payment arrives and the booking is no longer `PENDING`, refund the full amount at once**, and tell the customer. This logic lives in one method (`settleCaptured`) that both the verify endpoint and the webhook use.

### 2.7 Calling an external API from Spring

Our code calls `api.razorpay.com`. A call over the internet can be **slow**, **fail**, or **hang**. Rules:

| Rule | In BusGo |
|---|---|
| Use `RestClient` (Spring 6.1+, Spring Boot 3.2+) | `client.post().uri("/orders").body(...).retrieve().body(JsonNode.class)` |
| Set **timeouts** (connect and read) | 5 s and 15 s. A call without a timeout can hang a request thread for a very long time |
| Convert library errors to **our own exception** | `PaymentGatewayException` |
| An external failure is not our client's mistake: answer **502 Bad Gateway** | "The payment service is not available right now" |
| **Never log secrets** (and never the full response if it has personal data) | We log the Key Id only |

### 2.8 Secrets and the Test/Live switch

| Rule | How |
|---|---|
| Secrets are **not in Git** | `secrets.properties` (listed in `.gitignore`) or environment variables |
| The code reads them from **configuration** | `busgo.razorpay.key-id`, `key-secret`, `webhook-secret` |
| Test keys start with `rzp_test_`, live keys with `rzp_live_` | At startup we log which mode is active, and **warn loudly** in live mode |
| **Fail fast** | If the keys are missing the application refuses to start, with a clear message |
| A **fake gateway** for automated tests | `busgo.payment.provider=fake`: no network, but the **same signature code** runs |

### 2.9 Money: `BigDecimal` and paise

```
 jshell> 0.1 + 0.2
 $1 ==> 0.30000000000000004        <- a binary fraction cannot hold 0.1 exactly
```

`double` is wrong for money. Razorpay counts in **paise** (1 rupee = 100 paise, a whole number). We convert at the border:

```java
long paise = rupees.movePointRight(2).setScale(0, RoundingMode.HALF_UP).longValueExact();   // 2400.00 -> 240000
```

| `BigDecimal` rule | |
|---|---|
| Create it from a **string** or `BigDecimal.valueOf(...)` | never `new BigDecimal(0.1)` |
| Division needs a **scale and a rounding mode** | `divide(x, 2, RoundingMode.HALF_UP)` |
| Compare with `compareTo` | `equals` also compares the scale (`2.0` is not `2.00`) |
| Database | `DECIMAL(10,2)` |

Our older fields (`fare`, `totalAmount`) are still `double`. We convert at the border with `BigDecimal.valueOf(total).setScale(2, HALF_UP)`. All **new** money columns are `BigDecimal`.

### 2.10 Two writers, one booking: row locks and lock order

A payment, a webhook, a cancellation and the expiry job can all want to change **the same booking** at the same moment. We lock rows:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select b from Booking b where b.pnr = :pnr")
Optional<Booking> findByPnrForUpdate(@Param("pnr") String pnr);        // select ... for update
```

The second transaction **waits** until the first one finishes, and then sees the **new** state.

Two more rules:

- **Lock first, read afterwards.** A plain `select` takes a snapshot, and a later "current read" may be newer. So the first statement of a payment method is the **locking** query.
- **Always lock in the same order**, otherwise two transactions can wait for each other forever (a **deadlock**). BusGo's order is: **payment row first, then booking row**. (Cancellation and the job lock only the booking.)

> A lock must be short. We call Razorpay while holding it, which is acceptable here. A bigger system would use a different design (homework).

### 2.11 Exceptions and results (transactions again)

- An exception **rolls back** the transaction. Use it when you want **everything undone**. Example: the refund call fails during a cancellation → we throw → the booking stays `CONFIRMED` and nothing is lost.
- When you want to **keep a record and still tell the client "no"**, **return** a result. Example: a payment that arrived too late is **refunded and recorded** (`REFUNDED`). The controller answers **409**, but the record stays.

### 2.12 Cancellation policy and refunds

| Time before departure | Refund |
|---|---|
| **24 hours or more** | **100%** |
| **6 hours or more, less than 24** | **50%** |
| **Less than 6 hours** | **0%** (cancelled, seats released, no money back) |
| After departure | **Cannot be cancelled** (409) |

- The numbers (24 and 6) come from **configuration** (`busgo.cancellation.*`).
- The rule lives in **one class**, `CancellationPolicy`, with no database inside, so it is easy to test at every **boundary** (exactly 24 h, 23 h 59 min, exactly 6 h...).
- Refund amount = `paid × percent / 100`, rounded to 2 decimals (`HALF_UP`).

What cancel does: lock the booking → check the owner (customer or admin) → `PENDING`: release the seats (no money was taken) → `CONFIRMED`: compute the percent, **ask Razorpay to refund** (if more than 0), mark the payment `REFUNDED`, set the booking `CANCELLED`, delete the passenger rows (the seats and the Day 10 unique key are free again). If the refund call fails → exception → everything rolled back.

The customer sees the refund **before** cancelling: `GET /api/bookings/{pnr}/cancellation-preview`.

### 2.13 Booking history and the ticket summary

`GET /api/bookings/my?scope=...`

| `scope` | Shows |
|---|---|
| `all` (default) | Everything |
| `upcoming` | PENDING or CONFIRMED, and the bus has not departed |
| `past` | CONFIRMED, and the bus has already departed |
| `cancelled` | CANCELLED or EXPIRED |

`GET /api/bookings/{pnr}` now contains a `payment` block (the receipt): method, amount, status, Razorpay payment id, time, and the refund details.

### 2.14 Small design points

| Point | Why |
|---|---|
| The temporary `confirm` endpoint of Day 16 is **removed** | It let customers skip the payment |
| `Booking.payments` is a **`Set`**, not a `List` | A `List` fetched together with `bookedSeats` (another `List`) gives `MultipleBagFetchException` |
| `columnDefinition = "varchar(20)"` for the new enum column | A plain text column avoids the Day 16 enum problem |
| No `₹` in Java strings | A wrong file encoding in Eclipse would print garbage. We write `Rs.` in messages and `&#8377;` in HTML |
| Verifying twice or receiving the same webhook twice is harmless | This is **idempotency**: the second time we find the payment already `SUCCESS` and change nothing |

---

## 3. Before You Code: Create the Razorpay Test Keys

1. Go to **razorpay.com**, **Sign Up** (free), and verify your e-mail and phone.
2. In the dashboard, switch to **Test Mode** (a toggle at the top). Everything you do in Test Mode is separate from Live Mode.
3. Open **Account & Settings → API Keys** (the exact menu names can change) and click **Generate Test Key**.
4. Copy the **Key Id** (`rzp_test_xxxxxxxxxxxx`) and the **Key Secret**. **The secret is shown only once.** Save it.
5. In the project root (the folder that contains `pom.xml`) create a file **`secrets.properties`**:

```properties
busgo.razorpay.key-id=rzp_test_xxxxxxxxxxxx
busgo.razorpay.key-secret=your-test-key-secret
busgo.razorpay.webhook-secret=any-long-random-text-you-choose-for-the-webhook
```

6. Add the line `secrets.properties` to `.gitignore`. **Never commit it.**

(Alternative: set the environment variables `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET` in the Eclipse Run Configuration → Environment tab. The application reads both.)

**Razorpay test values** (from the Razorpay documentation: check *Test card details* if they have changed):

| Method | Test value |
|---|---|
| Card | Mastercard `5267 3181 8797 5449` (also Visa `4111 1111 1111 1111` in many accounts), any future expiry, any CVV, then on the test bank page click **Success** (or **Failure**) |
| UPI | `success@razorpay` succeeds, `failure@razorpay` fails |
| Net banking | choose any bank, then **Success** or **Failure** on the test page |

---

## 4. Step-by-Step

1. Create the Razorpay test keys and `secrets.properties` (section 3).
2. Properties (5.1), enums and entities (5.2, 5.3), repositories (5.4).
3. DTOs and mappers (5.5).
4. Helpers `Money` and `PaymentSignatures`, the gateway interface, `RazorpayGateway`, `FakePaymentGateway` (5.6).
5. `CancellationPolicy`, `PaymentService`, `CancellationService`, `BookingService` changes (5.7).
6. `BookingController`, webhook controller, security rule, error handlers (5.8).
7. Update the Day 15/16 tests and add the new ones (5.9).
8. Front end: `ticket.html` with Razorpay Checkout, `my-bookings.html`, CSS (5.10).
9. Run and test (section 6). Do the demos.

---

## 5. Project Structure (after Day 17)

Files marked **[NEW]** are created today. **[CHANGED]** means modified from Day 16.

```
busgo
├── .gitignore                                              [CHANGED]  + secrets.properties
├── secrets.properties                                      [NEW]  your Razorpay TEST keys (never in Git)
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── busgo
    │   │           ├── controller
    │   │           │   ├── BookingController.java           [CHANGED]  payment-order, payment-verify, cancel, preview
    │   │           │   └── PaymentWebhookController.java    [NEW]  receives Razorpay webhooks
    │   │           ├── dto
    │   │           │   ├── PaymentOrderResponse.java        [NEW]
    │   │           │   ├── VerifyPaymentRequest.java        [NEW]
    │   │           │   ├── PaymentResponse.java             [NEW]
    │   │           │   ├── PaymentSummary.java              [NEW]  the receipt on the ticket
    │   │           │   ├── CancellationPreview.java         [NEW]
    │   │           │   └── BookingResponse.java             [CHANGED]  + cancelledAt, payment
    │   │           ├── exception
    │   │           │   └── GlobalExceptionHandler.java      [CHANGED]  + 502 for gateway problems
    │   │           ├── mapper
    │   │           │   ├── PaymentMapper.java               [NEW]
    │   │           │   └── BookingMapper.java               [CHANGED]
    │   │           ├── model
    │   │           │   ├── PaymentStatus.java               [NEW]
    │   │           │   ├── Payment.java                     [NEW]
    │   │           │   └── Booking.java                     [CHANGED]  + cancelledAt, payments, isOwnedBy
    │   │           ├── payment                              [NEW package]
    │   │           │   ├── PaymentGateway.java              [NEW]  the interface
    │   │           │   ├── RazorpayGateway.java             [NEW]  the real gateway (RestClient)
    │   │           │   ├── FakePaymentGateway.java          [NEW]  for automated tests only
    │   │           │   ├── GatewayOrder.java                [NEW]
    │   │           │   ├── GatewayPayment.java              [NEW]
    │   │           │   ├── GatewayResult.java               [NEW]
    │   │           │   └── PaymentGatewayException.java     [NEW]
    │   │           ├── repository
    │   │           │   ├── PaymentRepository.java           [NEW]
    │   │           │   └── BookingRepository.java           [CHANGED]  locks, graph with payments
    │   │           ├── security
    │   │           │   └── SecurityConfig.java              [CHANGED]  public webhook URL
    │   │           ├── service
    │   │           │   ├── CancellationPolicy.java          [NEW]  the refund rules
    │   │           │   ├── PaymentService.java              [NEW]  order, verify, webhook
    │   │           │   ├── CancellationService.java         [NEW]
    │   │           │   └── BookingService.java              [CHANGED]  no confirm, history scope
    │   │           └── util
    │   │               ├── Money.java                       [NEW]  rupees <-> paise
    │   │               └── PaymentSignatures.java           [NEW]  HMAC-SHA256
    │   └── resources
    │       └── application.properties                       [CHANGED]
    └── test
        ├── java
        │   └── com
        │       └── busgo
        │           ├── util
        │           │   ├── MoneyTest.java                   [NEW]
        │           │   └── PaymentSignaturesTest.java       [NEW]
        │           ├── service
        │           │   ├── CancellationPolicyTest.java      [NEW]  every boundary
        │           │   ├── PaymentServiceTest.java          [NEW]  Mockito
        │           │   ├── CancellationServiceTest.java     [NEW]  Mockito
        │           │   └── BookingServiceTest.java          [CHANGED]  confirm tests removed
        │           └── integration
        │               └── BookingFlowIntegrationTest.java  [CHANGED]  payment, webhook, cancel flows
        └── resources
            └── application-test.properties                  [CHANGED]  provider = fake
```

**The front-end project `busgo-ui`:**

```
busgo-ui
├── css/style.css          [CHANGED]  receipt, refund box, tabs
├── ticket.html            [CHANGED]  Razorpay Checkout, cancel with refund preview, receipt
└── my-bookings.html       [CHANGED]  history tabs
```

---

## 6. All Code Files with Explanation

### 6.1 `application.properties` (CHANGED)

```properties
busgo.app.version=0.0.17
```

```properties
# ---------- Payments (Day 17) ----------
# razorpay = the real gateway (TEST keys in development). fake = no network, used by automated tests.
busgo.payment.provider=razorpay
busgo.razorpay.base-url=https://api.razorpay.com/v1
# The keys come from the environment, or (better for class) from the file secrets.properties.
# NEVER write a real key in this file.
busgo.razorpay.key-id=${RAZORPAY_KEY_ID:}
busgo.razorpay.key-secret=${RAZORPAY_KEY_SECRET:}
busgo.razorpay.webhook-secret=${RAZORPAY_WEBHOOK_SECRET:}
# Optional file with your secrets (ignored when it does not exist). Its values win over this file.
spring.config.import=optional:file:./secrets.properties

# ---------- Cancellation and refund rules (Day 17) ----------
# 24 hours or more before departure: 100%. 6 hours or more: 50%. Less than 6 hours: 0%.
busgo.cancellation.full-refund-hours=24
busgo.cancellation.half-refund-hours=6
```

**`application-test.properties`** (CHANGED): add

```properties
# Day 17: tests never call the internet. The fake gateway runs the same signature code.
busgo.payment.provider=fake
```

**`.gitignore`**: add the line `secrets.properties`.

**Explanation:**

- `busgo.payment.provider` chooses the gateway class (`razorpay` or `fake`).
- `${RAZORPAY_KEY_ID:}` reads the environment variable, with an **empty** default. `spring.config.import=optional:file:./secrets.properties` loads the file when it exists, and **imported values have priority**.
- The run folder of an Eclipse launch is the project folder, so `./secrets.properties` is found.

---

### 6.2 Enum and entities

**`PaymentStatus.java`** (NEW)

**Path:** `src/main/java/com/busgo/model/PaymentStatus.java`

```java
package com.busgo.model;

public enum PaymentStatus {
    CREATED,      // an order exists at the gateway, the customer has not paid yet
    SUCCESS,      // the money was captured
    REFUNDED      // money was given back (all or part of it)
}
```

**`Payment.java`** (NEW)

**Path:** `src/main/java/com/busgo/model/Payment.java`

```java
package com.busgo.model;

import java.math.BigDecimal;
import java.time.LocalDateTime;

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
import jakarta.persistence.PrePersist;
import jakarta.persistence.Table;
import jakarta.persistence.UniqueConstraint;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import lombok.ToString;

// One payment (an order at the gateway and what became of it). No card data is stored anywhere.
@Entity
@Table(name = "payments", uniqueConstraints = {
        @UniqueConstraint(name = "uk_payment_order", columnNames = "gateway_order_id"),
        @UniqueConstraint(name = "uk_payment_gateway_payment", columnNames = "gateway_payment_id")
})
@Getter
@Setter
@NoArgsConstructor
@ToString(onlyExplicitlyIncluded = true)
public class Payment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @ToString.Include
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "booking_id", nullable = false)
    private Booking booking;

    // Razorpay order id, for example order_Nx9d... UNIQUE: one order, one row.
    @Column(name = "gateway_order_id", nullable = false, length = 40)
    @ToString.Include
    private String gatewayOrderId;

    // Razorpay payment id, for example pay_Nx9e... Known only after the customer paid. UNIQUE (NULLs are allowed).
    @Column(name = "gateway_payment_id", length = 40)
    private String gatewayPaymentId;

    // "card", "upi", "netbanking", ... as told by the gateway
    @Column(length = 30)
    private String method;

    // Money: BigDecimal and DECIMAL(10,2). Never double.
    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal amount;

    // columnDefinition: a plain VARCHAR, not a MySQL ENUM (the Day 16 lesson)
    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20, columnDefinition = "varchar(20)")
    @ToString.Include
    private PaymentStatus status;

    private LocalDateTime paidAt;

    // ---------- refund (filled when the booking is cancelled, or when a payment arrives too late) ----------
    @Column(nullable = false)
    private int refundPercent;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal refundAmount = BigDecimal.ZERO;

    @Column(length = 40)
    private String refundReference;

    private LocalDateTime refundedAt;

    @Column(nullable = false, updatable = false)
    @Setter(AccessLevel.NONE)
    private LocalDateTime createdAt;

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }
}
```

**`Booking.java`** (CHANGED): add the imports `java.util.LinkedHashSet` and `java.util.Set`, and these members:

```java
    // When the booking was cancelled (null otherwise)
    private LocalDateTime cancelledAt;

    // The payments of this booking. A Set (not a List): a List fetched together with bookedSeats
    // would cause MultipleBagFetchException. No cascade: payments are saved through PaymentRepository.
    @OneToMany(mappedBy = "booking")
    @Setter(AccessLevel.NONE)
    private Set<Payment> payments = new LinkedHashSet<>();

    // Keeps both sides of the relationship in sync
    public void addPayment(Payment payment) {
        payments.add(payment);
        payment.setBooking(this);
    }

    // Does this booking belong to the user with this e-mail?
    public boolean isOwnedBy(String email) {
        return user != null && user.getEmail().equalsIgnoreCase(email);
    }
```

---

### 6.3 Repositories

**`PaymentRepository.java`** (NEW)

**Path:** `src/main/java/com/busgo/repository/PaymentRepository.java`

```java
package com.busgo.repository;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.busgo.model.Payment;
import com.busgo.model.PaymentStatus;

import jakarta.persistence.LockModeType;

public interface PaymentRepository extends JpaRepository<Payment, Long> {

    // The payment row is LOCKED (select ... for update). Verify and webhook lock it FIRST,
    // so they always read its newest status, and two of them never settle the same payment twice.
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select p from Payment p where p.gatewayOrderId = :orderId")
    Optional<Payment> findByGatewayOrderIdForUpdate(@Param("orderId") String orderId);

    // The newest payment of a booking with this status (for example the open CREATED order)
    Optional<Payment> findFirstByBookingIdAndStatusOrderByIdDesc(Long bookingId, PaymentStatus status);
}
```

**`BookingRepository.java`** (CHANGED): replace the whole file:

```java
package com.busgo.repository;

import java.time.LocalDateTime;
import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;

import jakarta.persistence.LockModeType;

public interface BookingRepository extends JpaRepository<Booking, Long> {

    boolean existsByPnr(String pnr);

    // Loads the whole ticket (user, trip, bus, route, cities, seats, payments) in one query
    @EntityGraph(attributePaths = {
            "user", "trip", "trip.bus", "trip.route", "trip.route.source", "trip.route.destination",
            "bookedSeats", "bookedSeats.seat", "payments"})
    Optional<Booking> findByPnr(String pnr);

    // The SAME booking, but the row is LOCKED until the end of the transaction:  select ... for update
    // Anyone else who wants to change this booking waits. Use it only inside a @Transactional method.
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select b from Booking b where b.pnr = :pnr")
    Optional<Booking> findByPnrForUpdate(@Param("pnr") String pnr);

    // "My bookings": newest first
    @EntityGraph(attributePaths = {
            "user", "trip", "trip.bus", "trip.route", "trip.route.source", "trip.route.destination",
            "bookedSeats", "bookedSeats.seat", "payments"})
    List<Booking> findByUserEmailIgnoreCaseOrderByCreatedAtDesc(String email);

    // The expiry job locks the rows too: it must not release seats while somebody is paying for them
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    List<Booking> findByStatusAndHoldExpiresAtBefore(BookingStatus status, LocalDateTime time);

    // Derived DELETE: removes the old expired bookings and returns how many
    long deleteByStatusAndHoldExpiresAtBefore(BookingStatus status, LocalDateTime time);
}
```

**Explanation:** `@Lock(PESSIMISTIC_WRITE)` turns a query into `select ... for update`. The entity graph now also loads `payments`: `bookedSeats` is a `List` (one "bag") and `payments` is a `Set`, which is allowed. Two `List`s would fail.

---

### 6.4 DTOs and mappers

**`PaymentOrderResponse.java`** (NEW): what the browser needs to open Checkout

**Path:** `src/main/java/com/busgo/dto/PaymentOrderResponse.java`

```java
package com.busgo.dto;

// Everything the browser needs to open Razorpay Checkout. The amount is decided by the SERVER.
public record PaymentOrderResponse(
        String orderId,          // order_... (created at Razorpay)
        String keyId,            // the PUBLIC key id (never the secret)
        long amountInPaise,      // 240000 = Rs. 2400.00
        String currency,         // INR
        String pnr,
        String description,
        String customerName,
        String customerEmail,
        String customerPhone) {
}
```

**`VerifyPaymentRequest.java`** (NEW)

**Path:** `src/main/java/com/busgo/dto/VerifyPaymentRequest.java`

```java
package com.busgo.dto;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

// The three values that Razorpay Checkout gives to the browser after a payment
@Schema(description = "The result of the Razorpay Checkout, sent by the browser")
public record VerifyPaymentRequest(

        @Schema(description = "razorpay_order_id", example = "order_Nx9d3mQ2r7aB1c")
        @NotBlank(message = "razorpayOrderId is required")
        @Size(max = 40, message = "razorpayOrderId is too long")
        String razorpayOrderId,

        @Schema(description = "razorpay_payment_id", example = "pay_Nx9e1KfT0sLp2Z")
        @NotBlank(message = "razorpayPaymentId is required")
        @Size(max = 40, message = "razorpayPaymentId is too long")
        String razorpayPaymentId,

        @Schema(description = "razorpay_signature (64 hexadecimal characters)")
        @NotBlank(message = "razorpaySignature is required")
        @Size(max = 128, message = "razorpaySignature is too long")
        String razorpaySignature) {
}
```

**`PaymentResponse.java`** (NEW)

**Path:** `src/main/java/com/busgo/dto/PaymentResponse.java`

```java
package com.busgo.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

import com.busgo.model.PaymentStatus;

public record PaymentResponse(
        Long id,
        String pnr,
        PaymentStatus status,
        String method,
        BigDecimal amount,
        String paymentId,
        boolean bookingConfirmed,     // false when the payment arrived too late
        String message,
        LocalDateTime paidAt) {
}
```

**`PaymentSummary.java`** (NEW)

**Path:** `src/main/java/com/busgo/dto/PaymentSummary.java`

```java
package com.busgo.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

import com.busgo.model.PaymentStatus;

// The "receipt" block that is part of the ticket
public record PaymentSummary(
        String method,
        BigDecimal amount,
        PaymentStatus status,
        String paymentId,
        LocalDateTime paidAt,
        int refundPercent,
        BigDecimal refundAmount,
        LocalDateTime refundedAt) {
}
```

**`CancellationPreview.java`** (NEW)

**Path:** `src/main/java/com/busgo/dto/CancellationPreview.java`

```java
package com.busgo.dto;

import java.math.BigDecimal;

// "What happens if I cancel now?"
public record CancellationPreview(
        boolean cancellable,
        int refundPercent,
        BigDecimal paidAmount,
        BigDecimal refundAmount,
        String message) {
}
```

**`BookingResponse.java`** (CHANGED): add `cancelledAt` after `holdExpiresAt`, and `payment` at the end:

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
        LocalDateTime cancelledAt,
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
        double totalAmount,
        PaymentSummary payment) {
}
```

**`PaymentMapper.java`** (NEW)

**Path:** `src/main/java/com/busgo/mapper/PaymentMapper.java`

```java
package com.busgo.mapper;

import org.springframework.stereotype.Component;

import com.busgo.dto.PaymentResponse;
import com.busgo.model.BookingStatus;
import com.busgo.model.Payment;

@Component
public class PaymentMapper {

    // Touches the lazy booking: call it inside a transaction
    public PaymentResponse toResponse(Payment payment, String message) {
        return new PaymentResponse(
                payment.getId(),
                payment.getBooking().getPnr(),
                payment.getStatus(),
                payment.getMethod(),
                payment.getAmount(),
                payment.getGatewayPaymentId(),
                payment.getBooking().getStatus() == BookingStatus.CONFIRMED,
                message,
                payment.getPaidAt());
    }
}
```

**`BookingMapper.java`** (CHANGED): add the imports `com.busgo.dto.PaymentSummary`, `com.busgo.model.Payment` and `com.busgo.model.PaymentStatus` (and `java.util.Comparator`, already there). In `toResponse`, pass the two new values, and add the helper:

```java
        return new BookingResponse(
                booking.getPnr(),
                booking.getStatus(),
                booking.getCreatedAt(),
                booking.getHoldExpiresAt(),
                booking.getCancelledAt(),                // <-- NEW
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
                booking.getTotalAmount(),
                paymentSummaryOf(booking));              // <-- NEW
```

```java
    // The receipt: the latest payment that was really paid (SUCCESS or REFUNDED). Null if nothing was paid.
    // An order that was only CREATED (the customer never paid) is not a receipt.
    private PaymentSummary paymentSummaryOf(Booking booking) {
        return booking.getPayments().stream()
                .filter(payment -> payment.getStatus() != PaymentStatus.CREATED)
                .max(Comparator.comparing(Payment::getId))
                .map(payment -> new PaymentSummary(
                        payment.getMethod(),
                        payment.getAmount(),
                        payment.getStatus(),
                        payment.getGatewayPaymentId(),
                        payment.getPaidAt(),
                        payment.getRefundPercent(),
                        payment.getRefundAmount(),
                        payment.getRefundedAt()))
                .orElse(null);
    }
```

---

### 6.5 The payment layer

**`Money.java`** (NEW)

**Path:** `src/main/java/com/busgo/util/Money.java`

```java
package com.busgo.util;

import java.math.BigDecimal;
import java.math.RoundingMode;

public final class Money {

    private Money() {
    }

    // 2400.00 rupees -> 240000 paise (Razorpay counts in whole paise)
    public static long toPaise(BigDecimal rupees) {
        return rupees.movePointRight(2).setScale(0, RoundingMode.HALF_UP).longValueExact();
    }

    // The old double fields (fare, totalAmount) -> an exact amount with 2 decimals
    public static BigDecimal ofDouble(double rupees) {
        return BigDecimal.valueOf(rupees).setScale(2, RoundingMode.HALF_UP);
    }
}
```

**`PaymentSignatures.java`** (NEW)

**Path:** `src/main/java/com/busgo/util/PaymentSignatures.java`

```java
package com.busgo.util;

import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.MessageDigest;
import java.util.HexFormat;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

// HMAC-SHA256: a hash that also mixes in a SECRET key. Only somebody who knows the secret can make a valid one.
public final class PaymentSignatures {

    private static final String ALGORITHM = "HmacSHA256";

    private PaymentSignatures() {
    }

    // The HMAC of 'data' with 'secret', written as lowercase hexadecimal (this is how Razorpay writes it)
    public static String hmacSha256Hex(String data, String secret) {
        try {
            Mac mac = Mac.getInstance(ALGORITHM);
            mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), ALGORITHM));
            return HexFormat.of().formatHex(mac.doFinal(data.getBytes(StandardCharsets.UTF_8)));
        } catch (GeneralSecurityException ex) {
            throw new IllegalStateException("HMAC-SHA256 is not available", ex);
        }
    }

    // Compares two signatures in CONSTANT time: a normal equals() stops at the first different character,
    // and how long it takes can leak information to an attacker.
    public static boolean matches(String expectedHex, String actualHex) {
        if (expectedHex == null || actualHex == null) {
            return false;
        }
        return MessageDigest.isEqual(
                expectedHex.getBytes(StandardCharsets.UTF_8),
                actualHex.getBytes(StandardCharsets.UTF_8));
    }

    // The signature that Razorpay Checkout returns:  HMAC_SHA256( order_id + "|" + payment_id , KEY_SECRET )
    public static boolean verifyCheckout(String orderId, String paymentId, String signature, String keySecret) {
        return matches(hmacSha256Hex(orderId + "|" + paymentId, keySecret), signature);
    }
}
```

**Gateway data classes (NEW)**, all in `src/main/java/com/busgo/payment/`:

**`GatewayOrder.java`**

```java
package com.busgo.payment;

// An order created at the gateway
public record GatewayOrder(String id, long amountInPaise, String currency) {
}
```

**`GatewayPayment.java`**

```java
package com.busgo.payment;

// What the gateway says about a payment that the customer made
public record GatewayPayment(boolean captured, String method, String reason) {

    public static GatewayPayment captured(String method) {
        return new GatewayPayment(true, method, null);
    }

    public static GatewayPayment rejected(String reason) {
        return new GatewayPayment(false, null, reason);
    }
}
```

**`GatewayResult.java`**

```java
package com.busgo.payment;

// The answer to a refund
public record GatewayResult(boolean success, String reference, String failureReason) {

    public static GatewayResult success(String reference) {
        return new GatewayResult(true, reference, null);
    }

    public static GatewayResult failed(String reason) {
        return new GatewayResult(false, null, reason);
    }
}
```

**`PaymentGatewayException.java`**

```java
package com.busgo.payment;

// The gateway could not be reached, or it refused the request. NOT the customer's mistake: HTTP 502.
public class PaymentGatewayException extends RuntimeException {

    public PaymentGatewayException(String message) {
        super(message);
    }

    public PaymentGatewayException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

**`PaymentGateway.java`**: the interface

**Path:** `src/main/java/com/busgo/payment/PaymentGateway.java`

```java
package com.busgo.payment;

import java.math.BigDecimal;

// The outside world. Our services depend on THIS interface, not on Razorpay.
public interface PaymentGateway {

    // Creates an order for 'amount' rupees. 'receipt' is our own reference (the PNR).
    GatewayOrder createOrder(BigDecimal amount, String receipt);

    // Is the signature that Checkout returned genuine?  (HMAC of order_id|payment_id with the key secret)
    boolean verifyCheckoutSignature(String orderId, String paymentId, String signature);

    // Is this webhook genuine?  (HMAC of the RAW body with the webhook secret)
    boolean verifyWebhookSignature(String rawBody, String signature);

    // Asks the gateway: is this payment really paid, for this order and this amount? Captures it if needed.
    GatewayPayment confirmPayment(String paymentId, String orderId, BigDecimal expectedAmount);

    // Gives money back
    GatewayResult refund(String paymentId, BigDecimal amount);

    // The PUBLIC key id for the browser (never the secret)
    String publicKey();
}
```

**`RazorpayGateway.java`**: the real one

**Path:** `src/main/java/com/busgo/payment/RazorpayGateway.java`

```java
package com.busgo.payment;

import java.math.BigDecimal;
import java.util.Map;
import java.util.function.Supplier;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.http.MediaType;
import org.springframework.http.client.SimpleClientHttpRequestFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.RestClientException;
import org.springframework.web.client.RestClientResponseException;

import com.busgo.util.Money;
import com.busgo.util.PaymentSignatures;
import com.fasterxml.jackson.databind.JsonNode;

import lombok.extern.slf4j.Slf4j;

// The REAL gateway: calls the Razorpay REST API (Test Mode with rzp_test_ keys).
@Component
@ConditionalOnProperty(name = "busgo.payment.provider", havingValue = "razorpay")
@Slf4j
public class RazorpayGateway implements PaymentGateway {

    private final RestClient client;
    private final String keyId;
    private final String keySecret;
    private final String webhookSecret;

    public RazorpayGateway(RestClient.Builder builder,
                           @Value("${busgo.razorpay.base-url}") String baseUrl,
                           @Value("${busgo.razorpay.key-id}") String keyId,
                           @Value("${busgo.razorpay.key-secret}") String keySecret,
                           @Value("${busgo.razorpay.webhook-secret}") String webhookSecret) {

        // Fail fast with a clear message
        if (keyId.isBlank() || keySecret.isBlank()) {
            throw new IllegalStateException("The Razorpay keys are missing. Put busgo.razorpay.key-id and "
                    + "busgo.razorpay.key-secret in the file secrets.properties (or set the environment variables "
                    + "RAZORPAY_KEY_ID and RAZORPAY_KEY_SECRET). Use the TEST keys (rzp_test_...) from the Razorpay dashboard.");
        }
        this.keyId = keyId;
        this.keySecret = keySecret;
        this.webhookSecret = webhookSecret;

        // Timeouts: a call without a timeout can hang a request thread for a very long time
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(5_000);
        factory.setReadTimeout(15_000);

        // HTTP Basic: user = Key Id, password = Key Secret
        this.client = builder
                .baseUrl(baseUrl)
                .requestFactory(factory)
                .defaultHeaders(headers -> headers.setBasicAuth(keyId, keySecret))
                .build();

        if (keyId.startsWith("rzp_test_")) {
            log.info("Razorpay gateway ready (key {}, TEST mode: no real money moves)", keyId);
        } else {
            log.warn("Razorpay gateway ready with key {}: this is NOT a test key. REAL money will move!", keyId);
        }
    }

    // ---------- create an order ----------
    @Override
    public GatewayOrder createOrder(BigDecimal amount, String receipt) {
        Map<String, Object> body = Map.of(
                "amount", Money.toPaise(amount),
                "currency", "INR",
                "receipt", receipt);

        JsonNode order = call("create the payment order", () ->
                client.post().uri("/orders")
                        .contentType(MediaType.APPLICATION_JSON)
                        .body(body)
                        .retrieve()
                        .body(JsonNode.class));

        return new GatewayOrder(order.path("id").asText(), order.path("amount").asLong(), order.path("currency").asText());
    }

    // ---------- signatures ----------
    @Override
    public boolean verifyCheckoutSignature(String orderId, String paymentId, String signature) {
        return PaymentSignatures.verifyCheckout(orderId, paymentId, signature, keySecret);
    }

    @Override
    public boolean verifyWebhookSignature(String rawBody, String signature) {
        if (webhookSecret.isBlank()) {
            log.warn("A webhook arrived, but busgo.razorpay.webhook-secret is not configured");
            return false;
        }
        return PaymentSignatures.matches(PaymentSignatures.hmacSha256Hex(rawBody, webhookSecret), signature);
    }

    // ---------- check the payment at Razorpay (never trust the browser alone) ----------
    @Override
    public GatewayPayment confirmPayment(String paymentId, String orderId, BigDecimal expectedAmount) {
        long expectedPaise = Money.toPaise(expectedAmount);

        JsonNode payment = call("read the payment", () ->
                client.get().uri("/payments/{id}", paymentId).retrieve().body(JsonNode.class));

        // Is it really the payment of OUR order, for the right amount?
        if (!orderId.equals(payment.path("order_id").asText()) || payment.path("amount").asLong() != expectedPaise) {
            log.error("Payment {} does not match order {} and amount {} paise", paymentId, orderId, expectedPaise);
            return GatewayPayment.rejected("The payment does not match the order");
        }

        String status = payment.path("status").asText();

        // "authorized" means: the customer paid, but the money is not captured yet. Capture it now.
        if ("authorized".equals(status)) {
            payment = call("capture the payment", () ->
                    client.post().uri("/payments/{id}/capture", paymentId)
                            .contentType(MediaType.APPLICATION_JSON)
                            .body(Map.of("amount", expectedPaise, "currency", "INR"))
                            .retrieve()
                            .body(JsonNode.class));
            status = payment.path("status").asText();
        }

        if (!"captured".equals(status)) {
            return GatewayPayment.rejected("The payment is " + status);
        }
        return GatewayPayment.captured(payment.path("method").asText());
    }

    // ---------- refund ----------
    @Override
    public GatewayResult refund(String paymentId, BigDecimal amount) {
        try {
            JsonNode refund = call("refund the payment", () ->
                    client.post().uri("/payments/{id}/refund", paymentId)
                            .contentType(MediaType.APPLICATION_JSON)
                            .body(Map.of("amount", Money.toPaise(amount)))
                            .retrieve()
                            .body(JsonNode.class));
            return GatewayResult.success(refund.path("id").asText());
        } catch (PaymentGatewayException ex) {
            // The caller decides what to do (a cancellation rolls back, a late payment logs it)
            return GatewayResult.failed(ex.getMessage());
        }
    }

    @Override
    public String publicKey() {
        return keyId;
    }

    // ---------- one place for error handling ----------
    private JsonNode call(String what, Supplier<JsonNode> request) {
        try {
            return request.get();
        } catch (RestClientResponseException ex) {
            // Razorpay answered with 4xx / 5xx. The body says why (do NOT show it to the customer).
            log.error("Razorpay refused to {}: HTTP {} {}", what, ex.getStatusCode().value(), ex.getResponseBodyAsString());
            throw new PaymentGatewayException("The payment service refused to " + what, ex);
        } catch (RestClientException ex) {
            // Timeout, no network, DNS problem ...
            log.error("Razorpay is not reachable while trying to {}: {}", what, ex.getMessage());
            throw new PaymentGatewayException("The payment service is not reachable", ex);
        }
    }
}
```

**`FakePaymentGateway.java`**: for automated tests only

**Path:** `src/main/java/com/busgo/payment/FakePaymentGateway.java`

```java
package com.busgo.payment;

import java.math.BigDecimal;
import java.util.UUID;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

import com.busgo.util.Money;
import com.busgo.util.PaymentSignatures;

// NO network, NO real gateway. Used by the automated tests (busgo.payment.provider=fake).
// The signature code is the SAME as for Razorpay: only the secrets are fixed, so tests can sign messages.
@Component
@ConditionalOnProperty(name = "busgo.payment.provider", havingValue = "fake")
public class FakePaymentGateway implements PaymentGateway {

    public static final String CHECKOUT_SECRET = "fake-checkout-secret";
    public static final String WEBHOOK_SECRET = "fake-webhook-secret";

    @Override
    public GatewayOrder createOrder(BigDecimal amount, String receipt) {
        return new GatewayOrder("order_FAKE" + random(), Money.toPaise(amount), "INR");
    }

    @Override
    public boolean verifyCheckoutSignature(String orderId, String paymentId, String signature) {
        return PaymentSignatures.verifyCheckout(orderId, paymentId, signature, CHECKOUT_SECRET);
    }

    @Override
    public boolean verifyWebhookSignature(String rawBody, String signature) {
        return PaymentSignatures.matches(PaymentSignatures.hmacSha256Hex(rawBody, WEBHOOK_SECRET), signature);
    }

    // A payment id that starts with "pay_NOTCAPTURED" is refused; every other one is captured
    @Override
    public GatewayPayment confirmPayment(String paymentId, String orderId, BigDecimal expectedAmount) {
        if (paymentId.startsWith("pay_NOTCAPTURED")) {
            return GatewayPayment.rejected("The payment is failed");
        }
        return GatewayPayment.captured("card");
    }

    // A payment id that contains "REFUNDFAIL" makes the refund fail
    @Override
    public GatewayResult refund(String paymentId, BigDecimal amount) {
        if (paymentId.contains("REFUNDFAIL")) {
            return GatewayResult.failed("The refund was refused");
        }
        return GatewayResult.success("rfnd_FAKE" + random());
    }

    @Override
    public String publicKey() {
        return "rzp_test_fake";
    }

    private String random() {
        return UUID.randomUUID().toString().replace("-", "").substring(0, 12);
    }
}
```

**Explanation:**

- `PaymentGateway` is an **interface**: our services do not know Razorpay exists. `@ConditionalOnProperty` creates **exactly one** of the two implementations, by `busgo.payment.provider`.
- `RazorpayGateway` uses Spring's `RestClient`. `retrieve().body(JsonNode.class)` reads the JSON answer. The `call(...)` helper turns **every** library error into our `PaymentGatewayException` (one place for logging and timeouts).
- **`confirmPayment`** does not trust the browser: it asks Razorpay for the payment and checks the **order id**, the **amount** and the **status**. An `authorized` payment is **captured** so that the integration works whatever capture setting the account has.
- `refund` **returns** a failed result instead of throwing: the **caller** decides what a failure means.
- `FakePaymentGateway` has fixed secrets, so a test can compute a valid signature with the **same** `PaymentSignatures` code. It never touches the network.

---

### 6.6 Services

**`CancellationPolicy.java`** (NEW)

**Path:** `src/main/java/com/busgo/service/CancellationPolicy.java`

```java
package com.busgo.service;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.Duration;
import java.time.LocalDateTime;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

// The refund rules in ONE place. No database, no Spring inside the logic: easy to test.
@Component
public class CancellationPolicy {

    private final long fullRefundMinutes;
    private final long halfRefundMinutes;
    private final long fullRefundHours;
    private final long halfRefundHours;

    public CancellationPolicy(@Value("${busgo.cancellation.full-refund-hours}") long fullRefundHours,
                              @Value("${busgo.cancellation.half-refund-hours}") long halfRefundHours) {
        if (halfRefundHours <= 0 || fullRefundHours <= halfRefundHours) {
            throw new IllegalStateException(
                    "full-refund-hours must be greater than half-refund-hours, and both must be positive");
        }
        this.fullRefundHours = fullRefundHours;
        this.halfRefundHours = halfRefundHours;
        this.fullRefundMinutes = fullRefundHours * 60;
        this.halfRefundMinutes = halfRefundHours * 60;
    }

    // How much of the money comes back, if the customer cancels at 'now'?
    // Counted in whole minutes: 23 hours 59 minutes 59 seconds is 1439 minutes, so it is NOT "24 hours".
    public int refundPercent(LocalDateTime departure, LocalDateTime now) {
        long minutesLeft = Duration.between(now, departure).toMinutes();

        if (minutesLeft >= fullRefundMinutes) {
            return 100;
        }
        if (minutesLeft >= halfRefundMinutes) {
            return 50;
        }
        return 0;
    }

    // paid x percent / 100, rounded to 2 decimals (HALF_UP)
    public BigDecimal refundAmount(BigDecimal paid, int percent) {
        return paid.multiply(BigDecimal.valueOf(percent))
                .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP);
    }

    public String describe() {
        return "Cancellation policy: " + fullRefundHours + " hours or more before departure: 100% refund. "
                + halfRefundHours + " to " + fullRefundHours + " hours: 50% refund. "
                + "Less than " + halfRefundHours + " hours: no refund.";
    }
}
```

**`PaymentService.java`** (NEW): order, verify, webhook

**Path:** `src/main/java/com/busgo/service/PaymentService.java`

```java
package com.busgo.service;

import java.math.BigDecimal;
import java.time.LocalDateTime;

import org.springframework.security.access.AccessDeniedException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.PaymentOrderResponse;
import com.busgo.dto.PaymentResponse;
import com.busgo.dto.VerifyPaymentRequest;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.PaymentMapper;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Payment;
import com.busgo.model.PaymentStatus;
import com.busgo.payment.GatewayOrder;
import com.busgo.payment.GatewayPayment;
import com.busgo.payment.GatewayResult;
import com.busgo.payment.PaymentGateway;
import com.busgo.repository.BookingRepository;
import com.busgo.repository.PaymentRepository;
import com.busgo.util.Money;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import io.micrometer.core.instrument.MeterRegistry;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class PaymentService {

    private final BookingRepository bookingRepository;
    private final PaymentRepository paymentRepository;
    private final PaymentGateway paymentGateway;
    private final PaymentMapper paymentMapper;
    private final ObjectMapper objectMapper;
    private final MeterRegistry meterRegistry;

    // ------------------------------------------------------------------
    // STEP 1: create the order. The AMOUNT is decided here, on the server, from the booking.
    // ------------------------------------------------------------------
    public PaymentOrderResponse createOrder(String pnr, String userEmail, boolean admin) {

        // Lock the booking: two "pay" clicks must not create two orders
        Booking booking = lockBooking(pnr);
        checkOwner(booking, userEmail, admin);

        if (booking.getStatus() == BookingStatus.CONFIRMED) {
            throw new ConflictException("This booking is already paid");
        }
        if (booking.getStatus() != BookingStatus.PENDING) {
            throw new ConflictException("This booking is " + booking.getStatus()
                    + " and cannot be paid. Please book again.");
        }
        if (booking.getHoldExpiresAt() != null && booking.getHoldExpiresAt().isBefore(LocalDateTime.now())) {
            throw new ConflictException("The seat hold has expired. Please book again.");
        }

        BigDecimal amount = Money.ofDouble(booking.getTotalAmount());

        // The customer may open Checkout again (closed the window, wanted another card): reuse the open order
        Payment payment = paymentRepository
                .findFirstByBookingIdAndStatusOrderByIdDesc(booking.getId(), PaymentStatus.CREATED)
                .filter(open -> open.getAmount().compareTo(amount) == 0)
                .orElse(null);

        if (payment == null) {
            // Ask the gateway. If this fails, an exception rolls everything back: nothing is saved.
            GatewayOrder order = paymentGateway.createOrder(amount, booking.getPnr());

            payment = new Payment();
            payment.setGatewayOrderId(order.id());
            payment.setAmount(amount);
            payment.setStatus(PaymentStatus.CREATED);
            booking.addPayment(payment);
            paymentRepository.save(payment);
            log.info("Order {} created for booking {}", order.id(), booking.getPnr());
        }

        return new PaymentOrderResponse(
                payment.getGatewayOrderId(),
                paymentGateway.publicKey(),
                Money.toPaise(amount),
                "INR",
                booking.getPnr(),
                "BusGo ticket " + booking.getPnr(),
                booking.getContactName(),
                booking.getContactEmail(),
                booking.getContactPhone());
    }

    // ------------------------------------------------------------------
    // STEP 2: the browser says "I paid". We do NOT believe it: we check the signature and ask the gateway.
    // ------------------------------------------------------------------
    public PaymentResponse verify(String pnr, VerifyPaymentRequest request, String userEmail, boolean admin) {

        // LOCK ORDER: payment row first, then the booking row (the webhook does the same: no deadlock)
        Payment payment = paymentRepository.findByGatewayOrderIdForUpdate(request.razorpayOrderId())
                .orElseThrow(() -> new InvalidRequestException("Unknown payment order"));

        if (!payment.getBooking().getPnr().equalsIgnoreCase(pnr.trim())) {
            throw new InvalidRequestException("Unknown payment order");        // same message: reveal nothing
        }

        Booking booking = lockBooking(pnr);
        checkOwner(booking, userEmail, admin);

        // 1. Is the signature genuine? Only Razorpay (who knows the secret) can have made it.
        if (!paymentGateway.verifyCheckoutSignature(
                request.razorpayOrderId(), request.razorpayPaymentId(), request.razorpaySignature())) {
            log.warn("Invalid payment signature for booking {}", booking.getPnr());
            throw new InvalidRequestException("Payment verification failed: the signature is not valid");
        }

        // 2. Already processed (a second click, a retry, or the webhook was faster)? Same answer, nothing changes.
        if (payment.getStatus() != PaymentStatus.CREATED) {
            return paymentMapper.toResponse(payment, "This payment was already processed");
        }

        // 3. Ask the gateway: is it really paid, for this order, for this amount?
        GatewayPayment confirmed = paymentGateway.confirmPayment(
                request.razorpayPaymentId(), request.razorpayOrderId(), payment.getAmount());
        if (!confirmed.captured()) {
            throw new ConflictException("The payment was not completed: " + confirmed.reason());
        }

        return settleCaptured(booking, payment, request.razorpayPaymentId(), confirmed.method());
    }

    // ------------------------------------------------------------------
    // STEP 3: the webhook. Razorpay tells us itself, even if the customer closed the browser.
    // 'rawBody' is the EXACT text that Razorpay sent: the signature is computed over it.
    // ------------------------------------------------------------------
    public void handleWebhook(String rawBody, String signature) {

        // 1. Genuine? Check the signature of the RAW body BEFORE anything else.
        if (signature == null || !paymentGateway.verifyWebhookSignature(rawBody, signature)) {
            throw new InvalidRequestException("Invalid webhook signature");
        }

        // 2. Read it
        JsonNode root;
        try {
            root = objectMapper.readTree(rawBody);
        } catch (JsonProcessingException ex) {
            throw new InvalidRequestException("The webhook body is not valid JSON");
        }

        String event = root.path("event").asText();
        if (!"payment.captured".equals(event)) {
            log.debug("Webhook event {} ignored", event);
            return;                                    // answer 200: we do not need other events
        }

        JsonNode entity = root.path("payload").path("payment").path("entity");
        String orderId = entity.path("order_id").asText();
        String gatewayPaymentId = entity.path("id").asText();
        String method = entity.path("method").asText();
        long amountInPaise = entity.path("amount").asLong();

        // 3. Our own data decides (same lock order as verify: payment first, then booking)
        Payment payment = paymentRepository.findByGatewayOrderIdForUpdate(orderId).orElse(null);
        if (payment == null) {
            log.warn("Webhook for an unknown order {}", orderId);
            return;
        }
        Booking booking = lockBooking(payment.getBooking().getPnr());

        if (payment.getStatus() != PaymentStatus.CREATED) {
            log.debug("Webhook for order {} ignored: already processed", orderId);
            return;                                    // idempotent: the same event can arrive twice
        }
        if (Money.toPaise(payment.getAmount()) != amountInPaise) {
            log.error("Webhook amount {} paise does not match the order of {} paise (order {})",
                    amountInPaise, Money.toPaise(payment.getAmount()), orderId);
            return;
        }

        settleCaptured(booking, payment, gatewayPaymentId, method);
        log.info("Booking {} settled by a webhook", booking.getPnr());
    }

    // ------------------------------------------------------------------
    // The money was captured. Settle the booking (used by verify AND by the webhook).
    // ------------------------------------------------------------------
    private PaymentResponse settleCaptured(Booking booking, Payment payment, String gatewayPaymentId, String method) {
        LocalDateTime now = LocalDateTime.now();
        payment.setGatewayPaymentId(gatewayPaymentId);
        payment.setMethod(method);
        payment.setPaidAt(now);
        payment.setStatus(PaymentStatus.SUCCESS);

        if (booking.getStatus() == BookingStatus.PENDING) {
            booking.setStatus(BookingStatus.CONFIRMED);              // the seats are now really his
            booking.setHoldExpiresAt(null);
            meterRegistry.counter("busgo.bookings.confirmed").increment();
            meterRegistry.counter("busgo.payments", "status", "SUCCESS").increment();
            log.info("Booking {} paid and confirmed (payment {})", booking.getPnr(), gatewayPaymentId);
            return paymentMapper.toResponse(payment, "Payment successful");
        }

        // PAID TOO LATE: the hold ended (or the booking was cancelled), the seats are not ours any more.
        // Give ALL the money back now. This is a RESULT, not an exception: an exception would roll back and
        // lose the record of a refund that really happened at the gateway.
        GatewayResult refund = paymentGateway.refund(gatewayPaymentId, payment.getAmount());
        if (refund.success()) {
            payment.setStatus(PaymentStatus.REFUNDED);
            payment.setRefundPercent(100);
            payment.setRefundAmount(payment.getAmount());
            payment.setRefundReference(refund.reference());
            payment.setRefundedAt(now);
            meterRegistry.counter("busgo.payments", "status", "REFUNDED").increment();
            log.warn("Payment {} arrived after booking {} was {}: refunded in full",
                    gatewayPaymentId, booking.getPnr(), booking.getStatus());
            return paymentMapper.toResponse(payment,
                    "The booking was no longer active, so your payment has been refunded in full.");
        }

        log.error("ACTION NEEDED: payment {} arrived after booking {} was {} and the automatic refund failed: {}",
                gatewayPaymentId, booking.getPnr(), booking.getStatus(), refund.failureReason());
        return paymentMapper.toResponse(payment,
                "The booking was no longer active. The automatic refund failed: our support team will refund you.");
    }

    // ------------------------------------------------------------------
    // helpers
    // ------------------------------------------------------------------
    private Booking lockBooking(String pnr) {
        return bookingRepository.findByPnrForUpdate(pnr.trim().toUpperCase())
                .orElseThrow(() -> new ResourceNotFoundException("Booking not found with PNR " + pnr));
    }

    private void checkOwner(Booking booking, String userEmail, boolean admin) {
        if (!admin && !booking.isOwnedBy(userEmail)) {
            throw new AccessDeniedException("This booking belongs to another customer");
        }
    }
}
```

**`CancellationService.java`** (NEW)

**Path:** `src/main/java/com/busgo/service/CancellationService.java`

```java
package com.busgo.service;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.Optional;

import org.springframework.security.access.AccessDeniedException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.busgo.dto.BookingResponse;
import com.busgo.dto.CancellationPreview;
import com.busgo.exception.ConflictException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.BookingMapper;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Payment;
import com.busgo.model.PaymentStatus;
import com.busgo.payment.GatewayResult;
import com.busgo.payment.PaymentGateway;
import com.busgo.repository.BookingRepository;

import io.micrometer.core.instrument.MeterRegistry;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class CancellationService {

    private final BookingRepository bookingRepository;
    private final PaymentGateway paymentGateway;
    private final CancellationPolicy policy;
    private final BookingMapper bookingMapper;
    private final MeterRegistry meterRegistry;

    // ------------------------------------------------------------------
    // PREVIEW: "What happens if I cancel now?" Changes nothing.
    // ------------------------------------------------------------------
    @Transactional(readOnly = true)
    public CancellationPreview preview(String pnr, String userEmail, boolean admin) {
        Booking booking = bookingRepository.findByPnr(normalize(pnr))
                .orElseThrow(() -> new ResourceNotFoundException("Booking not found with PNR " + pnr));
        checkOwner(booking, userEmail, admin);

        LocalDateTime now = LocalDateTime.now();

        switch (booking.getStatus()) {
            case PENDING:
                return new CancellationPreview(true, 0, BigDecimal.ZERO, BigDecimal.ZERO,
                        "Your seats will be released. You have not paid, so nothing is charged.");

            case CONFIRMED:
                if (!booking.getTrip().getDepartureTime().isAfter(now)) {
                    return notCancellable("The bus has already departed. This booking cannot be cancelled.");
                }
                int percent = policy.refundPercent(booking.getTrip().getDepartureTime(), now);
                BigDecimal paid = findPaidPayment(booking).map(Payment::getAmount).orElse(BigDecimal.ZERO);
                BigDecimal refund = policy.refundAmount(paid, percent);
                String message = (percent == 0)
                        ? "If you cancel now you get no refund. " + policy.describe()
                        : "If you cancel now you get " + percent + "% back: Rs. " + refund + ". " + policy.describe();
                return new CancellationPreview(true, percent, paid, refund, message);

            default:
                return notCancellable("This booking is " + booking.getStatus() + " and cannot be cancelled.");
        }
    }

    // ------------------------------------------------------------------
    // CANCEL
    // ------------------------------------------------------------------
    public BookingResponse cancel(String pnr, String userEmail, boolean admin) {

        // LOCK the booking: a payment, a cancellation and the expiry job must not change it together
        Booking booking = bookingRepository.findByPnrForUpdate(normalize(pnr))
                .orElseThrow(() -> new ResourceNotFoundException("Booking not found with PNR " + pnr));
        checkOwner(booking, userEmail, admin);

        LocalDateTime now = LocalDateTime.now();

        switch (booking.getStatus()) {
            case CANCELLED:
                throw new ConflictException("This booking is already cancelled");
            case EXPIRED:
                throw new ConflictException("This booking has expired. There is nothing to cancel.");
            case PENDING:
                release(booking, now);                       // nothing was paid: just free the seats
                log.info("Pending booking {} cancelled", booking.getPnr());
                break;
            case CONFIRMED:
                cancelPaidBooking(booking, now);
                break;
            default:
                throw new ConflictException("This booking cannot be cancelled");
        }
        return bookingMapper.toResponse(booking);
    }

    // ------------------------------------------------------------------
    // helpers
    // ------------------------------------------------------------------
    private void cancelPaidBooking(Booking booking, LocalDateTime now) {
        LocalDateTime departure = booking.getTrip().getDepartureTime();
        if (!departure.isAfter(now)) {
            throw new ConflictException("The bus has already departed. This booking cannot be cancelled.");
        }

        int percent = policy.refundPercent(departure, now);

        // An old booking that was "confirmed" before payments existed has no payment: nothing to refund
        Optional<Payment> paid = findPaidPayment(booking);
        if (paid.isPresent()) {
            Payment payment = paid.get();
            BigDecimal refund = policy.refundAmount(payment.getAmount(), percent);
            payment.setRefundPercent(percent);

            if (refund.signum() > 0) {
                // A REAL refund at the gateway (in Test Mode you can see it in the Razorpay dashboard)
                GatewayResult result = paymentGateway.refund(payment.getGatewayPaymentId(), refund);
                if (!result.success()) {
                    // An exception: EVERYTHING is rolled back. Nothing is cancelled, and the customer can try again.
                    throw new ConflictException(
                            "The refund could not be processed right now. Nothing was cancelled. Please try again later.");
                }
                payment.setRefundAmount(refund);
                payment.setRefundReference(result.reference());
                payment.setRefundedAt(now);
                payment.setStatus(PaymentStatus.REFUNDED);
            }
        }

        release(booking, now);
        meterRegistry.counter("busgo.cancellations", "refundPercent", String.valueOf(percent)).increment();
        log.info("Booking {} cancelled with a refund of {}%", booking.getPnr(), percent);
    }

    // CANCELLED + free the seats (deleting the passenger rows frees the unique key of Day 10)
    private void release(Booking booking, LocalDateTime now) {
        booking.setStatus(BookingStatus.CANCELLED);
        booking.setCancelledAt(now);
        booking.setHoldExpiresAt(null);
        booking.getBookedSeats().clear();
    }

    // The payment that was really paid and not refunded yet
    private Optional<Payment> findPaidPayment(Booking booking) {
        return booking.getPayments().stream()
                .filter(payment -> payment.getStatus() == PaymentStatus.SUCCESS)
                .findFirst();
    }

    private void checkOwner(Booking booking, String userEmail, boolean admin) {
        if (!admin && !booking.isOwnedBy(userEmail)) {
            throw new AccessDeniedException("This booking belongs to another customer");
        }
    }

    private CancellationPreview notCancellable(String message) {
        return new CancellationPreview(false, 0, BigDecimal.ZERO, BigDecimal.ZERO, message);
    }

    private String normalize(String pnr) {
        return pnr.trim().toUpperCase();
    }
}
```

**`BookingService.java`** (CHANGED): make these changes:

1. **Delete** the whole `confirmBooking` method. (The free "confirm" is gone: only a captured payment confirms a booking.)
2. **Delete** the field `private final Counter bookingsConfirmed;` and its 2 lines in the constructor (`this.bookingsConfirmed = Counter.builder(...)...register(meterRegistry);`). The constructor **parameters** do not change.
3. Replace `getMyBookings` by these methods (import `com.busgo.exception.InvalidRequestException` if needed):

```java
    // ------------------------------------------------------------------
    // MY BOOKINGS (the history)
    // ------------------------------------------------------------------
    public List<BookingResponse> getMyBookings(String userEmail) {
        return getMyBookings(userEmail, "all");
    }

    // scope: all | upcoming | past | cancelled
    public List<BookingResponse> getMyBookings(String userEmail, String scope) {
        LocalDateTime now = LocalDateTime.now();
        return bookingRepository.findByUserEmailIgnoreCaseOrderByCreatedAtDesc(userEmail)
                .stream()
                .filter(booking -> matchesScope(booking, scope, now))
                .map(bookingMapper::toResponse)
                .toList();
    }

    private boolean matchesScope(Booking booking, String scope, LocalDateTime now) {
        boolean busNotYetDeparted = booking.getTrip().getDepartureTime().isAfter(now);
        BookingStatus status = booking.getStatus();

        return switch (scope.toLowerCase()) {
            case "all" -> true;
            case "upcoming" -> busNotYetDeparted && (status == BookingStatus.PENDING || status == BookingStatus.CONFIRMED);
            case "past" -> !busNotYetDeparted && status == BookingStatus.CONFIRMED;
            case "cancelled" -> status == BookingStatus.CANCELLED || status == BookingStatus.EXPIRED;
            default -> throw new InvalidRequestException("scope must be one of: all, upcoming, past, cancelled");
        };
    }
```

**Explanation (the interesting parts):**

- **`createOrder`:** locks the booking, checks owner and state, and takes the **amount from the booking** (never from the client). It **reuses** an open `CREATED` order for the same amount, so a customer who closes and re-opens Checkout does not create a pile of orders. If Razorpay is down, `createOrder` throws, nothing is saved, and the customer gets a 502.
- **`verify`:** (1) lock the payment row (and check that it belongs to this booking), (2) lock the booking, (3) **check the signature**, (4) if the payment is already processed return the **same answer** (idempotent), (5) **ask Razorpay** whether it is captured, for this order and amount, (6) `settleCaptured`.
- **`settleCaptured`** is the heart: it marks the payment `SUCCESS` and the booking `CONFIRMED`. If the booking is **not `PENDING` any more**, it **refunds everything** and returns `REFUNDED` as a **result** (not an exception, so the record survives).
- **`handleWebhook`:** signature of the **raw** body first, then parse, then the same lock order and the same `settleCaptured`. It is **idempotent** and answers normally for events and orders it does not need.
- The booking becomes `CONFIRMED` through **dirty checking** (Day 10): we only set fields on the managed entity.
- **`CancellationService`** keeps the rules from section 2.12. The refund goes to Razorpay **before** the seats are released. If Razorpay refuses, the exception rolls everything back.
- `BookingService` loses its free `confirm` and gets the history scopes.

---

### 6.7 Controllers, security and error handling

**`BookingController.java`** (CHANGED): replace the whole file:

```java
package com.busgo.controller;

import java.net.URI;
import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import com.busgo.dto.ApiError;
import com.busgo.dto.BookingRequest;
import com.busgo.dto.BookingResponse;
import com.busgo.dto.CancellationPreview;
import com.busgo.dto.PaymentOrderResponse;
import com.busgo.dto.PaymentResponse;
import com.busgo.dto.VerifyPaymentRequest;
import com.busgo.service.BookingService;
import com.busgo.service.CancellationService;
import com.busgo.service.PaymentService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/bookings")
@RequiredArgsConstructor
@Tag(name = "Bookings", description = "Book seats, pay with Razorpay, read tickets, cancel (login required)")
@ApiResponse(responseCode = "400", description = "Invalid request (validation or business rule)",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "401", description = "Not logged in",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "403", description = "The booking belongs to another customer",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "404", description = "Trip or booking not found",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "409", description = "A seat is taken, or the booking is not in the right state",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
@ApiResponse(responseCode = "502", description = "The payment service (Razorpay) is not available",
             content = @Content(schema = @Schema(implementation = ApiError.class)))
public class BookingController {

    private final BookingService bookingService;
    private final PaymentService paymentService;
    private final CancellationService cancellationService;

    @Operation(summary = "Hold seats",
               description = "Holds one or more seats on a trip for the logged-in user, all-or-nothing. "
                       + "The booking is PENDING until it is paid, or until the hold time is over.")
    @ApiResponse(responseCode = "201", description = "Seats held")
    @PostMapping
    public ResponseEntity<BookingResponse> createBooking(@Valid @RequestBody BookingRequest request,
                                                         Authentication authentication) {
        BookingResponse ticket = bookingService.createBooking(request, authentication.getName());

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{pnr}")
                .buildAndExpand(ticket.pnr())
                .toUri();

        return ResponseEntity.created(location).body(ticket);   // 201 Created
    }

    @Operation(summary = "My bookings (history)",
               description = "scope = all (default), upcoming, past or cancelled. Newest first.")
    @GetMapping("/my")
    public List<BookingResponse> getMyBookings(
            @Parameter(description = "all, upcoming, past or cancelled")
            @RequestParam(name = "scope", defaultValue = "all") String scope,
            Authentication authentication) {
        return bookingService.getMyBookings(authentication.getName(), scope);
    }

    @Operation(summary = "Get a ticket by PNR",
               description = "The ticket with the payment receipt. Allowed for the customer who booked it, and for administrators.")
    @GetMapping("/{pnr}")
    public BookingResponse getBooking(
            @Parameter(description = "Booking code", example = "BGK7M2QX9P")
            @PathVariable("pnr") String pnr,
            Authentication authentication) {
        return bookingService.getBookingByPnr(pnr, authentication.getName(), isAdmin(authentication));
    }

    @Operation(summary = "Payment step 1: create the Razorpay order",
               description = "The server decides the amount. The answer contains what the browser needs to open Razorpay Checkout "
                       + "(order id and the PUBLIC key id). Calling it again returns the same open order.")
    @PostMapping("/{pnr}/payment-order")
    public PaymentOrderResponse createPaymentOrder(@PathVariable("pnr") String pnr, Authentication authentication) {
        return paymentService.createOrder(pnr, authentication.getName(), isAdmin(authentication));
    }

    @Operation(summary = "Payment step 2: verify the payment",
               description = "The browser sends the three values from Razorpay Checkout. The server checks the signature "
                       + "and asks Razorpay. 200 = paid and CONFIRMED. 409 = the payment arrived too late and was REFUNDED. "
                       + "Sending the same values again is harmless.")
    @ApiResponse(responseCode = "200", description = "Paid, the booking is CONFIRMED")
    @PostMapping("/{pnr}/payment-verify")
    public ResponseEntity<PaymentResponse> verifyPayment(@PathVariable("pnr") String pnr,
                                                         @Valid @RequestBody VerifyPaymentRequest request,
                                                         Authentication authentication) {
        PaymentResponse response = paymentService.verify(pnr, request, authentication.getName(), isAdmin(authentication));

        // The booking was not confirmed (a late payment): the client must see that, but the record is kept
        HttpStatus status = response.bookingConfirmed() ? HttpStatus.OK : HttpStatus.CONFLICT;
        return ResponseEntity.status(status).body(response);
    }

    @Operation(summary = "What happens if I cancel now?",
               description = "Shows the refund percent and amount. Changes nothing.")
    @GetMapping("/{pnr}/cancellation-preview")
    public CancellationPreview cancellationPreview(@PathVariable("pnr") String pnr, Authentication authentication) {
        return cancellationService.preview(pnr, authentication.getName(), isAdmin(authentication));
    }

    @Operation(summary = "Cancel a booking",
               description = "A PENDING booking is simply released. A paid booking is refunded by the cancellation policy: "
                       + "24 hours or more before departure 100%, 6 hours or more 50%, less than that 0%. "
                       + "After departure it cannot be cancelled.")
    @PostMapping("/{pnr}/cancel")
    public BookingResponse cancel(@PathVariable("pnr") String pnr, Authentication authentication) {
        return cancellationService.cancel(pnr, authentication.getName(), isAdmin(authentication));
    }

    private boolean isAdmin(Authentication authentication) {
        return authentication.getAuthorities().stream()
                .anyMatch(authority -> authority.getAuthority().equals("ROLE_ADMIN"));
    }
}
```

**`PaymentWebhookController.java`** (NEW)

**Path:** `src/main/java/com/busgo/controller/PaymentWebhookController.java`

```java
package com.busgo.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.busgo.service.PaymentService;

import io.swagger.v3.oas.annotations.Hidden;
import lombok.RequiredArgsConstructor;

// Called by RAZORPAY, not by our customers. No login: the SIGNATURE is the proof.
@RestController
@RequestMapping("/api/payments")
@RequiredArgsConstructor
@Hidden                        // not part of the public API documentation
public class PaymentWebhookController {

    private final PaymentService paymentService;

    // The body is received as a plain String ON PURPOSE: the signature is computed over the exact bytes
    // that Razorpay sent. If Spring parsed the JSON first and we wrote it again, the signature would not match.
    @PostMapping("/razorpay/webhook")
    public ResponseEntity<String> razorpayWebhook(
            @RequestBody String rawBody,
            @RequestHeader(value = "X-Razorpay-Signature", required = false) String signature) {

        paymentService.handleWebhook(rawBody, signature);
        return ResponseEntity.ok("ok");          // 200 quickly, otherwise Razorpay keeps retrying
    }
}
```

**`SecurityConfig.java`** (CHANGED): the webhook must be **public** (Razorpay has no login). Add this rule near the other public rules, **before** `.anyRequest()`:

```java
                // --- the Razorpay webhook: public, but protected by the signature of the body ---
                .requestMatchers(HttpMethod.POST, "/api/payments/razorpay/webhook").permitAll()
```

**`GlobalExceptionHandler.java`** (CHANGED): add the import `com.busgo.payment.PaymentGatewayException` and this handler:

```java
    // The payment service (Razorpay) failed or is unreachable: not the customer's mistake
    @ExceptionHandler(PaymentGatewayException.class)
    public ResponseEntity<ApiError> handleGateway(PaymentGatewayException ex, HttpServletRequest request) {
        log.error("Payment gateway problem on {} {}: {}", request.getMethod(), request.getRequestURI(), ex.getMessage());
        return build(HttpStatus.BAD_GATEWAY,
                "The payment service is not available right now. Please try again in a moment.", request);
    }
```

**Explanation:**

- The old `/{pnr}/confirm` endpoint is gone. `/api/bookings/**` is already `authenticated()` (Day 12), so `payment-order`, `payment-verify`, `cancel` and `cancellation-preview` are protected, and the services check the **owner**.
- `payment-verify` answers **200** (paid) or **409** (a late payment that was refunded).
- The webhook controller receives the body as a **`String`**. **Raw body in, signature checked, then parse.**
- A gateway problem is **502 Bad Gateway** (not 500, not 400): "the fault is not yours and not ours, it is the service behind us". The details go to the log, never to the customer.

---

### 6.8 Tests

**First run the existing tests.** Some will not compile or turn red: they are showing every place that touched the removed `confirm`. Fix them like this.

**`BookingServiceTest.java`** (CHANGED): **delete** these five tests (the confirm endpoint no longer exists): `ownerConfirmsAPendingBooking`, `confirmingTwiceIsHarmless`, `expiredHoldCannotBeConfirmed`, `expiredBookingCannotBeConfirmed`, `anotherCustomerCannotConfirmMyBooking`. Keep `pendingBookingOf` and the two `release...` tests.

**`BookingFlowIntegrationTest.java`** (CHANGED):

1. **Delete** `customerConfirmsTheBooking` and `otherCustomerCannotConfirm`.
2. Add the fields `@Autowired private PaymentRepository paymentRepository;` and `@Autowired private BookingRepository bookingRepository;` (if it is not there yet) with their imports.
3. In `expiredHoldReleasesTheSeats` replace the last block (the call to `/confirm`) by:

```java
        // ... and an expired booking can not be paid any more
        mockMvc.perform(post("/api/bookings/{pnr}/payment-order", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isConflict());
```

4. **Add** the helpers and the new tests at the end of the class (the test profile uses the **fake** gateway, with known secrets):

```java
    // ------------------------------------------------------------------
    // payment and cancellation (Day 17). The test profile uses the FAKE gateway: no internet.
    // The signature code is the real one: the test signs messages with the fake secrets.
    // ------------------------------------------------------------------
    private String createOrder(String token, String pnr) throws Exception {
        String body = mockMvc.perform(post("/api/bookings/{pnr}/payment-order", pnr)
                        .header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andReturn().getResponse().getContentAsString();
        return JsonPath.read(body, "$.orderId");
    }

    private String checkoutSignature(String orderId, String paymentId) {
        return PaymentSignatures.hmacSha256Hex(orderId + "|" + paymentId, FakePaymentGateway.CHECKOUT_SECRET);
    }

    private ResultActions verify(String token, String pnr, String orderId, String paymentId, String signature) throws Exception {
        return mockMvc.perform(post("/api/bookings/{pnr}/payment-verify", pnr)
                .header("Authorization", "Bearer " + token)
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"razorpayOrderId\":\"" + orderId + "\",\"razorpayPaymentId\":\"" + paymentId
                        + "\",\"razorpaySignature\":\"" + signature + "\"}"));
    }

    // Book, create the order, "pay" (sign like Razorpay would) and verify. Returns the pnr.
    private String bookAndPay(String token, String... seats) throws Exception {
        String pnr = bookAndGetPnr(token, seats);
        String orderId = createOrder(token, pnr);
        verify(token, pnr, orderId, "pay_TEST" + pnr, checkoutSignature(orderId, "pay_TEST" + pnr))
                .andExpect(status().isOk());
        return pnr;
    }

    @Test
    @DisplayName("The whole payment: order, signature, CONFIRMED, receipt on the ticket")
    void payingConfirmsTheBookingAndShowsTheReceipt() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1", "L2");

        mockMvc.perform(post("/api/bookings/{pnr}/payment-order", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.orderId").isNotEmpty())
                .andExpect(jsonPath("$.keyId").value("rzp_test_fake"))          // the PUBLIC key only
                .andExpect(jsonPath("$.amountInPaise").value(240000))           // the SERVER decided: 2 x 1200
                .andExpect(jsonPath("$.currency").value("INR"));

        String orderId = createOrder(token, pnr);                               // a second call returns the SAME open order
        verify(token, pnr, orderId, "pay_TEST0001", checkoutSignature(orderId, "pay_TEST0001"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("SUCCESS"))
                .andExpect(jsonPath("$.bookingConfirmed").value(true))
                .andExpect(jsonPath("$.amount").value(2400.0));

        mockMvc.perform(get("/api/bookings/{pnr}", pnr).header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.status").value("CONFIRMED"))
                .andExpect(jsonPath("$.holdExpiresAt").doesNotExist())
                .andExpect(jsonPath("$.payment.status").value("SUCCESS"))
                .andExpect(jsonPath("$.payment.paymentId").value("pay_TEST0001"));

        assertThat(paymentRepository.count()).isEqualTo(1);                     // one order, one row
    }

    @Test
    @DisplayName("A wrong signature is refused and the booking stays PENDING")
    void wrongSignatureIsRefused() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1");
        String orderId = createOrder(token, pnr);

        String good = checkoutSignature(orderId, "pay_TEST0001");
        String forged = good.substring(0, good.length() - 1) + (good.endsWith("0") ? "1" : "0");   // one character changed

        verify(token, pnr, orderId, "pay_TEST0001", forged)
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("Payment verification failed: the signature is not valid"));

        mockMvc.perform(get("/api/bookings/{pnr}", pnr).header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    @DisplayName("Verifying twice is harmless (idempotent)")
    void verifyingTwiceChangesNothing() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1");
        String orderId = createOrder(token, pnr);
        String signature = checkoutSignature(orderId, "pay_TEST0001");

        verify(token, pnr, orderId, "pay_TEST0001", signature).andExpect(status().isOk());
        verify(token, pnr, orderId, "pay_TEST0001", signature)
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.message").value("This payment was already processed"));

        assertThat(paymentRepository.count()).isEqualTo(1);
    }

    @Test
    void anotherCustomerCannotPayMyBooking() throws Exception {
        String pnr = bookAndGetPnr(loginAndGetToken("ravi@example.com", "Customer@123"), "L1");
        String sita = loginAndGetToken("sita@example.com", "Customer@123");

        mockMvc.perform(post("/api/bookings/{pnr}/payment-order", pnr).header("Authorization", "Bearer " + sita))
                .andExpect(status().isForbidden());
    }

    @Test
    void paidBookingCannotGetAnotherOrder() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndPay(token, "L1");

        mockMvc.perform(post("/api/bookings/{pnr}/payment-order", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.message").value("This booking is already paid"));
    }

    // ---------- the webhook ----------
    private String webhookBody(String orderId, String paymentId, long amountInPaise) {
        return "{\"event\":\"payment.captured\",\"payload\":{\"payment\":{\"entity\":{\"id\":\"" + paymentId
                + "\",\"order_id\":\"" + orderId + "\",\"amount\":" + amountInPaise
                + ",\"method\":\"upi\",\"status\":\"captured\"}}}}";
    }

    private ResultActions webhook(String body, String signature) throws Exception {
        return mockMvc.perform(post("/api/payments/razorpay/webhook")
                .header("X-Razorpay-Signature", signature)
                .contentType(MediaType.APPLICATION_JSON)
                .content(body));
    }

    @Test
    @DisplayName("The browser never came back, but the webhook confirms the booking")
    void webhookConfirmsABookingWhenTheBrowserNeverReturned() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1");
        String orderId = createOrder(token, pnr);

        String body = webhookBody(orderId, "pay_WEBHOOK01", 120000);
        webhook(body, PaymentSignatures.hmacSha256Hex(body, FakePaymentGateway.WEBHOOK_SECRET))
                .andExpect(status().isOk());

        mockMvc.perform(get("/api/bookings/{pnr}", pnr).header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.status").value("CONFIRMED"))
                .andExpect(jsonPath("$.payment.paymentId").value("pay_WEBHOOK01"));

        // The same webhook again: nothing changes, and Razorpay gets its 200
        webhook(body, PaymentSignatures.hmacSha256Hex(body, FakePaymentGateway.WEBHOOK_SECRET))
                .andExpect(status().isOk());
        assertThat(paymentRepository.count()).isEqualTo(1);
    }

    @Test
    @DisplayName("A forged webhook (wrong signature) is refused and changes nothing")
    void forgedWebhookIsRefused() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1");
        String orderId = createOrder(token, pnr);

        String body = webhookBody(orderId, "pay_EVIL0001", 120000);
        webhook(body, PaymentSignatures.hmacSha256Hex(body, "the-wrong-secret"))
                .andExpect(status().isBadRequest());

        mockMvc.perform(get("/api/bookings/{pnr}", pnr).header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.status").value("PENDING"));
    }

    @Test
    @DisplayName("A payment that arrives after the hold ended is refunded automatically")
    void latePaymentIsRefundedAutomatically() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L1");
        String orderId = createOrder(token, pnr);

        // The customer is slow: the hold ends and the job releases the seats
        Booking booking = bookingRepository.findByPnr(pnr).orElseThrow();
        booking.setHoldExpiresAt(LocalDateTime.now().minusMinutes(1));
        bookingRepository.saveAndFlush(booking);
        assertThat(bookingService.releaseExpiredHolds()).isEqualTo(1);

        // ... and then the payment arrives
        verify(token, pnr, orderId, "pay_LATE0001", checkoutSignature(orderId, "pay_LATE0001"))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.status").value("REFUNDED"))
                .andExpect(jsonPath("$.bookingConfirmed").value(false))
                .andExpect(jsonPath("$.message").value(
                        "The booking was no longer active, so your payment has been refunded in full."));

        mockMvc.perform(get("/api/trips/{id}/seats", trip.getId()))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L1')].available").value(true));
    }

    // ---------- cancellation ----------
    @Test
    @DisplayName("Cancelling 48 hours before departure refunds 100% and frees the seats")
    void earlyCancellationRefundsEverything() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndPay(token, "L1", "L2");

        mockMvc.perform(get("/api/bookings/{pnr}/cancellation-preview", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.cancellable").value(true))
                .andExpect(jsonPath("$.refundPercent").value(100))
                .andExpect(jsonPath("$.refundAmount").value(2400.0));

        mockMvc.perform(post("/api/bookings/{pnr}/cancel", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("CANCELLED"))
                .andExpect(jsonPath("$.cancelledAt").isNotEmpty())
                .andExpect(jsonPath("$.payment.status").value("REFUNDED"))
                .andExpect(jsonPath("$.payment.refundPercent").value(100))
                .andExpect(jsonPath("$.payment.refundAmount").value(2400.0));

        mockMvc.perform(get("/api/trips/{id}/seats", trip.getId()))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L1')].available").value(true))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L2')].available").value(true));

        mockMvc.perform(post("/api/bookings/{pnr}/cancel", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.message").value("This booking is already cancelled"));
    }

    @Test
    @DisplayName("Cancelling 3 hours before departure: cancelled, but NO refund")
    void lateCancellationGetsNoRefund() throws Exception {
        trip.setDepartureTime(LocalDateTime.now().plusHours(3));
        trip.setArrivalTime(trip.getDepartureTime().plusMinutes(570));
        tripRepository.saveAndFlush(trip);

        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndPay(token, "L1");

        mockMvc.perform(post("/api/bookings/{pnr}/cancel", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("CANCELLED"))
                .andExpect(jsonPath("$.payment.status").value("SUCCESS"))        // nothing was refunded
                .andExpect(jsonPath("$.payment.refundPercent").value(0));
    }

    @Test
    void pendingBookingCanBeCancelledWithoutRefund() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String pnr = bookAndGetPnr(token, "L5");

        mockMvc.perform(post("/api/bookings/{pnr}/cancel", pnr).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.status").value("CANCELLED"))
                .andExpect(jsonPath("$.payment").doesNotExist());

        mockMvc.perform(get("/api/trips/{id}/seats", trip.getId()))
                .andExpect(jsonPath("$[?(@.seatNumber == 'L5')].available").value(true));
    }

    @Test
    void anotherCustomerCannotCancelMyBooking() throws Exception {
        String pnr = bookAndPay(loginAndGetToken("ravi@example.com", "Customer@123"), "L1");

        mockMvc.perform(post("/api/bookings/{pnr}/cancel", pnr)
                        .header("Authorization", "Bearer " + loginAndGetToken("sita@example.com", "Customer@123")))
                .andExpect(status().isForbidden());
    }

    @Test
    @DisplayName("History: the scope filter separates upcoming and cancelled bookings")
    void historyScopes() throws Exception {
        String token = loginAndGetToken("ravi@example.com", "Customer@123");
        String kept = bookAndPay(token, "L1");
        String dropped = bookAndGetPnr(token, "L2");
        mockMvc.perform(post("/api/bookings/{pnr}/cancel", dropped).header("Authorization", "Bearer " + token))
                .andExpect(status().isOk());

        mockMvc.perform(get("/api/bookings/my").param("scope", "upcoming").header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.length()").value(1))
                .andExpect(jsonPath("$[0].pnr").value(kept));

        mockMvc.perform(get("/api/bookings/my").param("scope", "cancelled").header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.length()").value(1))
                .andExpect(jsonPath("$[0].pnr").value(dropped));

        mockMvc.perform(get("/api/bookings/my").param("scope", "all").header("Authorization", "Bearer " + token))
                .andExpect(jsonPath("$.length()").value(2));

        mockMvc.perform(get("/api/bookings/my").param("scope", "nonsense").header("Authorization", "Bearer " + token))
                .andExpect(status().isBadRequest());
    }
```

(Add the imports `com.busgo.payment.FakePaymentGateway`, `com.busgo.util.PaymentSignatures`, `com.busgo.model.Booking`, `com.busgo.service.BookingService`, `com.busgo.repository.PaymentRepository` and `org.springframework.test.web.servlet.ResultActions`. Add `@Autowired private BookingService bookingService;` if it is not there yet from Day 16.)

**`MoneyTest.java`** (NEW)

**Path:** `src/test/java/com/busgo/util/MoneyTest.java`

```java
package com.busgo.util;

import static org.assertj.core.api.Assertions.assertThat;

import java.math.BigDecimal;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class MoneyTest {

    @ParameterizedTest(name = "Rs. {0} = {1} paise")
    @CsvSource({
            "2400.00, 240000",
            "1349.99, 134999",
            "0.01,    1",
            "12.5,    1250",
            "12.345,  1235"      // 1234.5 paise rounds HALF_UP to 1235
    })
    void convertsRupeesToPaise(String rupees, long expectedPaise) {
        assertThat(Money.toPaise(new BigDecimal(rupees))).isEqualTo(expectedPaise);
    }

    @Test
    void doubleBecomesAnExactAmountWithTwoDecimals() {
        assertThat(Money.ofDouble(2400.0)).isEqualByComparingTo("2400.00");
        assertThat(Money.ofDouble(2400.0).scale()).isEqualTo(2);
        // 649.99 x 3 is 1949.9699999999998 as a double: we need exactly 1949.97
        assertThat(Money.ofDouble(649.99 * 3)).isEqualByComparingTo("1949.97");
    }

    @Test
    void doubleCannotAddMoneyExactlyButBigDecimalCan() {
        assertThat(0.1 + 0.2).isNotEqualTo(0.3);
        assertThat(new BigDecimal("0.1").add(new BigDecimal("0.2"))).isEqualByComparingTo("0.3");
    }
}
```

**`PaymentSignaturesTest.java`** (NEW)

**Path:** `src/test/java/com/busgo/util/PaymentSignaturesTest.java`

```java
package com.busgo.util;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class PaymentSignaturesTest {

    @Test
    @DisplayName("HMAC-SHA256 gives the known answer for a well-known test message")
    void knownHmacTestVector() {
        // The famous example from the HMAC literature: key "key", message "The quick brown fox ..."
        String hmac = PaymentSignatures.hmacSha256Hex("The quick brown fox jumps over the lazy dog", "key");

        assertThat(hmac).isEqualTo("f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8");
    }

    @Test
    void checkoutSignatureIsHmacOfOrderPipePayment() {
        String secret = "my-secret";
        String signature = PaymentSignatures.hmacSha256Hex("order_1|pay_1", secret);

        assertThat(PaymentSignatures.verifyCheckout("order_1", "pay_1", signature, secret)).isTrue();
    }

    @Test
    @DisplayName("Changing the order, the payment, the secret, or ONE character of the signature breaks it")
    void anyChangeBreaksTheSignature() {
        String secret = "my-secret";
        String signature = PaymentSignatures.hmacSha256Hex("order_1|pay_1", secret);
        String oneCharacterChanged = signature.substring(0, 63) + (signature.endsWith("a") ? "b" : "a");

        assertThat(PaymentSignatures.verifyCheckout("order_2", "pay_1", signature, secret)).isFalse();
        assertThat(PaymentSignatures.verifyCheckout("order_1", "pay_2", signature, secret)).isFalse();
        assertThat(PaymentSignatures.verifyCheckout("order_1", "pay_1", signature, "another-secret")).isFalse();
        assertThat(PaymentSignatures.verifyCheckout("order_1", "pay_1", oneCharacterChanged, secret)).isFalse();
        assertThat(PaymentSignatures.verifyCheckout("pay_1", "order_1", signature, secret)).isFalse();   // swapped
    }

    @Test
    void nullSignatureIsNeverValid() {
        assertThat(PaymentSignatures.verifyCheckout("order_1", "pay_1", null, "my-secret")).isFalse();
        assertThat(PaymentSignatures.matches(null, "abc")).isFalse();
    }
}
```

**`CancellationPolicyTest.java`** (NEW): every boundary

**Path:** `src/test/java/com/busgo/service/CancellationPolicyTest.java`

```java
package com.busgo.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.math.BigDecimal;
import java.time.LocalDateTime;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class CancellationPolicyTest {

    private final CancellationPolicy policy = new CancellationPolicy(24, 6);      // 24 h = 100%, 6 h = 50%

    private final LocalDateTime now = LocalDateTime.of(2030, 1, 10, 12, 0, 0);

    // Each line: how long before the departure the customer cancels, and the expected refund percent.
    // The interesting lines are the BOUNDARIES: exactly 24 hours, one minute less, exactly 6 hours, one minute less.
    @ParameterizedTest(name = "{0} minutes before departure -> {1}%")
    @CsvSource({
            "4320, 100",     // 3 days
            "1441, 100",
            "1440, 100",     // exactly 24 hours: still 100%
            "1439,  50",     // 23 h 59 min
            "720,   50",     // 12 hours
            "361,   50",
            "360,   50",     // exactly 6 hours: still 50%
            "359,    0",     // 5 h 59 min
            "60,     0",
            "1,      0"
    })
    void refundPercentFollowsThePolicy(long minutesBeforeDeparture, int expectedPercent) {
        LocalDateTime departure = now.plusMinutes(minutesBeforeDeparture);

        assertThat(policy.refundPercent(departure, now)).isEqualTo(expectedPercent);
    }

    @Test
    void secondsDoNotRoundUp() {
        // 23 hours 59 minutes 59 seconds is NOT 24 hours
        LocalDateTime departure = now.plusHours(24).minusSeconds(1);

        assertThat(policy.refundPercent(departure, now)).isEqualTo(50);
    }

    @ParameterizedTest(name = "paid {0}, {1}% -> refund {2}")
    @CsvSource({
            "2400.00, 100, 2400.00",
            "2400.00,  50, 1200.00",
            "2400.00,   0,    0.00",
            "1349.99,  50,  675.00",      // 674.995 rounds HALF_UP to 675.00
            "999.99,   50,  500.00"       // 499.995 rounds HALF_UP to 500.00
    })
    void refundAmountIsRoundedToTwoDecimals(String paid, int percent, String expected) {
        BigDecimal refund = policy.refundAmount(new BigDecimal(paid), percent);

        assertThat(refund).isEqualByComparingTo(new BigDecimal(expected));
        assertThat(refund.scale()).isEqualTo(2);
    }

    @Test
    void wrongConfigurationIsRefusedAtStartup() {
        assertThatThrownBy(() -> new CancellationPolicy(6, 24)).isInstanceOf(IllegalStateException.class);
        assertThatThrownBy(() -> new CancellationPolicy(24, 0)).isInstanceOf(IllegalStateException.class);
    }
}
```

**`PaymentServiceTest.java`** (NEW): Mockito

**Path:** `src/test/java/com/busgo/service/PaymentServiceTest.java`

```java
package com.busgo.service;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.security.access.AccessDeniedException;

import com.busgo.TestData;
import com.busgo.dto.PaymentOrderResponse;
import com.busgo.dto.PaymentResponse;
import com.busgo.dto.VerifyPaymentRequest;
import com.busgo.exception.ConflictException;
import com.busgo.exception.InvalidRequestException;
import com.busgo.exception.ResourceNotFoundException;
import com.busgo.mapper.PaymentMapper;
import com.busgo.model.AppUser;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Payment;
import com.busgo.model.PaymentStatus;
import com.busgo.model.Role;
import com.busgo.payment.GatewayOrder;
import com.busgo.payment.GatewayPayment;
import com.busgo.payment.GatewayResult;
import com.busgo.payment.PaymentGateway;
import com.busgo.payment.PaymentGatewayException;
import com.busgo.repository.BookingRepository;
import com.busgo.repository.PaymentRepository;
import com.fasterxml.jackson.databind.ObjectMapper;

import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.simple.SimpleMeterRegistry;

// A UNIT test: no Spring, no database, no internet. The gateway and the repositories are mocks.
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    private static final String EMAIL = "ravi@example.com";
    private static final String ORDER_ID = "order_TEST0001";
    private static final String PAYMENT_ID = "pay_TEST0001";
    private static final String SIGNATURE = "a-signature-that-the-mock-accepts";

    @Mock private BookingRepository bookingRepository;
    @Mock private PaymentRepository paymentRepository;
    @Mock private PaymentGateway paymentGateway;

    private final MeterRegistry meterRegistry = new SimpleMeterRegistry();
    private PaymentService paymentService;
    private Booking booking;

    @BeforeEach
    void setUp() {
        paymentService = new PaymentService(bookingRepository, paymentRepository, paymentGateway,
                new PaymentMapper(), new ObjectMapper(), meterRegistry);

        AppUser customer = TestData.user(2L, EMAIL, Role.CUSTOMER);
        booking = new Booking();
        booking.setId(5L);
        booking.setPnr("BGTEST0001");
        booking.setUser(customer);
        booking.setStatus(BookingStatus.PENDING);
        booking.setHoldExpiresAt(LocalDateTime.now().plusMinutes(3));
        booking.setTotalAmount(2400.0);
        booking.setContactName("Ravi Kumar");
        booking.setContactEmail(EMAIL);
        booking.setContactPhone("9876543210");
    }

    // ---------- helpers ----------
    private void givenTheBookingIsFound() {
        when(bookingRepository.findByPnrForUpdate("BGTEST0001")).thenReturn(Optional.of(booking));
    }

    // An order that was created and not paid yet (already attached to the booking)
    private Payment openOrder() {
        Payment payment = new Payment();
        payment.setId(100L);
        payment.setGatewayOrderId(ORDER_ID);
        payment.setAmount(new BigDecimal("2400.00"));
        payment.setStatus(PaymentStatus.CREATED);
        booking.addPayment(payment);
        return payment;
    }

    private VerifyPaymentRequest verifyRequest() {
        return new VerifyPaymentRequest(ORDER_ID, PAYMENT_ID, SIGNATURE);
    }

    private void givenTheOrderIsLocked(Payment payment) {
        when(paymentRepository.findByGatewayOrderIdForUpdate(ORDER_ID)).thenReturn(Optional.of(payment));
    }

    private double counter(String status) {
        return meterRegistry.get("busgo.payments").tag("status", status).counter().count();
    }

    // ------------------------------------------------------------------
    // create the order
    // ------------------------------------------------------------------
    @Test
    @DisplayName("The order is created for the amount of the BOOKING and saved as CREATED")
    void createsAnOrderForTheBookingAmount() {
        givenTheBookingIsFound();
        when(paymentGateway.createOrder(eq(new BigDecimal("2400.00")), eq("BGTEST0001")))
                .thenReturn(new GatewayOrder(ORDER_ID, 240000, "INR"));
        when(paymentGateway.publicKey()).thenReturn("rzp_test_abc");
        when(paymentRepository.save(any(Payment.class))).thenAnswer(invocation -> invocation.getArgument(0));

        PaymentOrderResponse response = paymentService.createOrder("bgtest0001", EMAIL, false);

        assertThat(response.orderId()).isEqualTo(ORDER_ID);
        assertThat(response.keyId()).isEqualTo("rzp_test_abc");           // the PUBLIC key
        assertThat(response.amountInPaise()).isEqualTo(240000);
        assertThat(response.currency()).isEqualTo("INR");
        assertThat(response.customerPhone()).isEqualTo("9876543210");

        ArgumentCaptor<Payment> captor = ArgumentCaptor.forClass(Payment.class);
        verify(paymentRepository).save(captor.capture());
        assertThat(captor.getValue().getStatus()).isEqualTo(PaymentStatus.CREATED);
        assertThat(captor.getValue().getGatewayOrderId()).isEqualTo(ORDER_ID);
        assertThat(captor.getValue().getAmount()).isEqualByComparingTo("2400.00");
    }

    @Test
    @DisplayName("An open order is reused: the gateway is NOT asked for a second one")
    void reusesTheOpenOrder() {
        givenTheBookingIsFound();
        Payment open = openOrder();
        when(paymentRepository.findFirstByBookingIdAndStatusOrderByIdDesc(5L, PaymentStatus.CREATED))
                .thenReturn(Optional.of(open));
        when(paymentGateway.publicKey()).thenReturn("rzp_test_abc");

        PaymentOrderResponse response = paymentService.createOrder("BGTEST0001", EMAIL, false);

        assertThat(response.orderId()).isEqualTo(ORDER_ID);
        verify(paymentGateway, never()).createOrder(any(), any());
        verify(paymentRepository, never()).save(any());
    }

    @Test
    void alreadyPaidBookingGetsNoOrder() {
        booking.setStatus(BookingStatus.CONFIRMED);
        givenTheBookingIsFound();

        assertThatThrownBy(() -> paymentService.createOrder("BGTEST0001", EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessage("This booking is already paid");
        verify(paymentGateway, never()).createOrder(any(), any());
    }

    @Test
    void expiredHoldGetsNoOrder() {
        booking.setHoldExpiresAt(LocalDateTime.now().minusSeconds(1));
        givenTheBookingIsFound();

        assertThatThrownBy(() -> paymentService.createOrder("BGTEST0001", EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessage("The seat hold has expired. Please book again.");
    }

    @Test
    void anotherCustomerCannotCreateAnOrder() {
        givenTheBookingIsFound();

        assertThatThrownBy(() -> paymentService.createOrder("BGTEST0001", "sita@example.com", false))
                .isInstanceOf(AccessDeniedException.class);
        verify(paymentGateway, never()).createOrder(any(), any());
    }

    @Test
    @DisplayName("If the gateway is down nothing is saved and the error reaches the caller (502)")
    void gatewayFailureSavesNothing() {
        givenTheBookingIsFound();
        when(paymentGateway.createOrder(any(), any())).thenThrow(new PaymentGatewayException("not reachable"));

        assertThatThrownBy(() -> paymentService.createOrder("BGTEST0001", EMAIL, false))
                .isInstanceOf(PaymentGatewayException.class);
        verify(paymentRepository, never()).save(any());
    }

    // ------------------------------------------------------------------
    // verify
    // ------------------------------------------------------------------
    @Test
    @DisplayName("A genuine, captured payment confirms the booking")
    void verifyConfirmsTheBooking() {
        Payment open = openOrder();
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();
        when(paymentGateway.verifyCheckoutSignature(ORDER_ID, PAYMENT_ID, SIGNATURE)).thenReturn(true);
        when(paymentGateway.confirmPayment(eq(PAYMENT_ID), eq(ORDER_ID), eq(new BigDecimal("2400.00"))))
                .thenReturn(GatewayPayment.captured("upi"));

        PaymentResponse response = paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false);

        assertThat(response.status()).isEqualTo(PaymentStatus.SUCCESS);
        assertThat(response.bookingConfirmed()).isTrue();
        assertThat(response.paymentId()).isEqualTo(PAYMENT_ID);
        assertThat(response.method()).isEqualTo("upi");
        assertThat(booking.getStatus()).isEqualTo(BookingStatus.CONFIRMED);
        assertThat(booking.getHoldExpiresAt()).isNull();
        assertThat(counter("SUCCESS")).isEqualTo(1.0);
    }

    @Test
    @DisplayName("A wrong signature is refused BEFORE the gateway is asked anything")
    void verifyRefusesAWrongSignature() {
        Payment open = openOrder();
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();
        when(paymentGateway.verifyCheckoutSignature(ORDER_ID, PAYMENT_ID, SIGNATURE)).thenReturn(false);

        assertThatThrownBy(() -> paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Payment verification failed: the signature is not valid");

        verify(paymentGateway, never()).confirmPayment(any(), any(), any());
        assertThat(booking.getStatus()).isEqualTo(BookingStatus.PENDING);
        assertThat(open.getStatus()).isEqualTo(PaymentStatus.CREATED);
    }

    @Test
    @DisplayName("Verifying an already processed payment returns the same answer and does nothing")
    void verifyIsIdempotent() {
        Payment paid = openOrder();
        paid.setStatus(PaymentStatus.SUCCESS);
        paid.setGatewayPaymentId(PAYMENT_ID);
        booking.setStatus(BookingStatus.CONFIRMED);
        givenTheOrderIsLocked(paid);
        givenTheBookingIsFound();
        when(paymentGateway.verifyCheckoutSignature(ORDER_ID, PAYMENT_ID, SIGNATURE)).thenReturn(true);

        PaymentResponse response = paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false);

        assertThat(response.status()).isEqualTo(PaymentStatus.SUCCESS);
        assertThat(response.message()).isEqualTo("This payment was already processed");
        verify(paymentGateway, never()).confirmPayment(any(), any(), any());
    }

    @Test
    void verifyRefusesAnUnknownOrder() {
        when(paymentRepository.findByGatewayOrderIdForUpdate(ORDER_ID)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Unknown payment order");
    }

    @Test
    @DisplayName("An order of ANOTHER booking cannot be used for this booking")
    void verifyRefusesTheOrderOfAnotherBooking() {
        Booking other = new Booking();
        other.setId(99L);
        other.setPnr("BGOTHER001");
        Payment foreign = new Payment();
        foreign.setGatewayOrderId(ORDER_ID);
        other.addPayment(foreign);
        givenTheOrderIsLocked(foreign);

        assertThatThrownBy(() -> paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Unknown payment order");
        verify(paymentGateway, never()).verifyCheckoutSignature(any(), any(), any());
    }

    @Test
    @DisplayName("A payment that arrives after the booking expired is refunded in full, and the record is kept")
    void latePaymentIsRefunded() {
        booking.setStatus(BookingStatus.EXPIRED);
        Payment open = openOrder();
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();
        when(paymentGateway.verifyCheckoutSignature(ORDER_ID, PAYMENT_ID, SIGNATURE)).thenReturn(true);
        when(paymentGateway.confirmPayment(any(), any(), any())).thenReturn(GatewayPayment.captured("card"));
        when(paymentGateway.refund(eq(PAYMENT_ID), eq(new BigDecimal("2400.00"))))
                .thenReturn(GatewayResult.success("rfnd_1"));

        PaymentResponse response = paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false);

        assertThat(response.status()).isEqualTo(PaymentStatus.REFUNDED);
        assertThat(response.bookingConfirmed()).isFalse();
        assertThat(booking.getStatus()).isEqualTo(BookingStatus.EXPIRED);          // the seats are NOT given back
        assertThat(open.getRefundPercent()).isEqualTo(100);
        assertThat(open.getRefundAmount()).isEqualByComparingTo("2400.00");
        assertThat(open.getRefundReference()).isEqualTo("rfnd_1");
        assertThat(counter("REFUNDED")).isEqualTo(1.0);
    }

    @Test
    void notCapturedPaymentLeavesEverythingAsItWas() {
        Payment open = openOrder();
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();
        when(paymentGateway.verifyCheckoutSignature(ORDER_ID, PAYMENT_ID, SIGNATURE)).thenReturn(true);
        when(paymentGateway.confirmPayment(any(), any(), any())).thenReturn(GatewayPayment.rejected("The payment is failed"));

        assertThatThrownBy(() -> paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessage("The payment was not completed: The payment is failed");

        assertThat(booking.getStatus()).isEqualTo(BookingStatus.PENDING);
        assertThat(open.getStatus()).isEqualTo(PaymentStatus.CREATED);
    }

    @Test
    void anotherCustomerCannotVerify() {
        Payment open = openOrder();
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();

        assertThatThrownBy(() -> paymentService.verify("BGTEST0001", verifyRequest(), "sita@example.com", false))
                .isInstanceOf(AccessDeniedException.class);
        verify(paymentGateway, never()).confirmPayment(any(), any(), any());
    }

    @Test
    void unknownBookingGives404() {
        Payment open = openOrder();
        givenTheOrderIsLocked(open);
        when(bookingRepository.findByPnrForUpdate("BGTEST0001")).thenReturn(Optional.empty());

        assertThatThrownBy(() -> paymentService.verify("BGTEST0001", verifyRequest(), EMAIL, false))
                .isInstanceOf(ResourceNotFoundException.class);
    }

    // ------------------------------------------------------------------
    // webhook
    // ------------------------------------------------------------------
    private String webhookBody(String event, long amountInPaise) {
        return "{\"event\":\"" + event + "\",\"payload\":{\"payment\":{\"entity\":{\"id\":\"" + PAYMENT_ID
                + "\",\"order_id\":\"" + ORDER_ID + "\",\"amount\":" + amountInPaise + ",\"method\":\"upi\"}}}}";
    }

    @Test
    void webhookWithAWrongSignatureIsRefused() {
        String body = webhookBody("payment.captured", 240000);
        when(paymentGateway.verifyWebhookSignature(body, "bad")).thenReturn(false);

        assertThatThrownBy(() -> paymentService.handleWebhook(body, "bad"))
                .isInstanceOf(InvalidRequestException.class)
                .hasMessage("Invalid webhook signature");
        verify(paymentRepository, never()).findByGatewayOrderIdForUpdate(any());
    }

    @Test
    void webhookWithoutASignatureIsRefused() {
        assertThatThrownBy(() -> paymentService.handleWebhook(webhookBody("payment.captured", 240000), null))
                .isInstanceOf(InvalidRequestException.class);
    }

    @Test
    @DisplayName("The webhook confirms the booking even though the customer's browser never came back")
    void webhookConfirmsAPendingBooking() {
        String body = webhookBody("payment.captured", 240000);
        Payment open = openOrder();
        when(paymentGateway.verifyWebhookSignature(body, "good")).thenReturn(true);
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();

        paymentService.handleWebhook(body, "good");

        assertThat(booking.getStatus()).isEqualTo(BookingStatus.CONFIRMED);
        assertThat(open.getStatus()).isEqualTo(PaymentStatus.SUCCESS);
        assertThat(open.getGatewayPaymentId()).isEqualTo(PAYMENT_ID);
        assertThat(open.getMethod()).isEqualTo("upi");
    }

    @Test
    @DisplayName("The same webhook twice changes nothing the second time")
    void webhookIsIdempotent() {
        String body = webhookBody("payment.captured", 240000);
        Payment paid = openOrder();
        paid.setStatus(PaymentStatus.SUCCESS);
        booking.setStatus(BookingStatus.CONFIRMED);
        when(paymentGateway.verifyWebhookSignature(body, "good")).thenReturn(true);
        givenTheOrderIsLocked(paid);
        givenTheBookingIsFound();

        paymentService.handleWebhook(body, "good");

        verify(paymentGateway, never()).refund(any(), any());
        assertThat(paid.getStatus()).isEqualTo(PaymentStatus.SUCCESS);
    }

    @Test
    @DisplayName("A webhook with the wrong amount is ignored: our own data decides")
    void webhookWithAWrongAmountIsIgnored() {
        String body = webhookBody("payment.captured", 100);                  // 1 rupee instead of 2400
        Payment open = openOrder();
        when(paymentGateway.verifyWebhookSignature(body, "good")).thenReturn(true);
        givenTheOrderIsLocked(open);
        givenTheBookingIsFound();

        paymentService.handleWebhook(body, "good");

        assertThat(booking.getStatus()).isEqualTo(BookingStatus.PENDING);
        assertThat(open.getStatus()).isEqualTo(PaymentStatus.CREATED);
    }

    @Test
    void otherWebhookEventsAreIgnored() {
        String body = webhookBody("payment.failed", 240000);
        when(paymentGateway.verifyWebhookSignature(body, "good")).thenReturn(true);

        paymentService.handleWebhook(body, "good");

        verify(paymentRepository, never()).findByGatewayOrderIdForUpdate(any());
    }

    @Test
    void webhookForAnUnknownOrderIsAcceptedQuietly() {
        String body = webhookBody("payment.captured", 240000);
        when(paymentGateway.verifyWebhookSignature(body, "good")).thenReturn(true);
        when(paymentRepository.findByGatewayOrderIdForUpdate(ORDER_ID)).thenReturn(Optional.empty());

        paymentService.handleWebhook(body, "good");        // no exception: Razorpay gets its 200
    }
}
```

**`CancellationServiceTest.java`** (NEW): Mockito

**Path:** `src/test/java/com/busgo/service/CancellationServiceTest.java`

```java
package com.busgo.service;

import static com.busgo.TestData.city;
import static com.busgo.TestData.route;
import static com.busgo.TestData.seat;
import static com.busgo.TestData.sleeperBus;
import static com.busgo.TestData.trip;
import static com.busgo.TestData.user;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.security.access.AccessDeniedException;

import com.busgo.dto.BookingResponse;
import com.busgo.dto.CancellationPreview;
import com.busgo.exception.ConflictException;
import com.busgo.mapper.BookingMapper;
import com.busgo.mapper.BusMapper;
import com.busgo.model.AppUser;
import com.busgo.model.BookedSeat;
import com.busgo.model.Booking;
import com.busgo.model.BookingStatus;
import com.busgo.model.Bus;
import com.busgo.model.Deck;
import com.busgo.model.Gender;
import com.busgo.model.Payment;
import com.busgo.model.PaymentStatus;
import com.busgo.model.Role;
import com.busgo.model.Route;
import com.busgo.model.Seat;
import com.busgo.model.Trip;
import com.busgo.payment.GatewayResult;
import com.busgo.payment.PaymentGateway;
import com.busgo.repository.BookingRepository;

import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.simple.SimpleMeterRegistry;

@ExtendWith(MockitoExtension.class)
class CancellationServiceTest {

    private static final String EMAIL = "ravi@example.com";

    @Mock private BookingRepository bookingRepository;
    @Mock private PaymentGateway paymentGateway;

    private final MeterRegistry meterRegistry = new SimpleMeterRegistry();
    private CancellationService service;

    private Bus bus;
    private Route route;
    private AppUser customer;

    @BeforeEach
    void setUp() {
        // The REAL policy (24 h = 100%, 6 h = 50%) and the REAL mapper: only the repository and the gateway are mocks
        service = new CancellationService(bookingRepository, paymentGateway, new CancellationPolicy(24, 6),
                new BookingMapper(new BusMapper()), meterRegistry);

        bus = sleeperBus(10L);
        route = route(1L, city(1L, "Hyderabad"), city(2L, "Bangalore"), 570, 570);
        customer = user(2L, EMAIL, Role.CUSTOMER);
    }

    // A paid, CONFIRMED booking for a bus that leaves in 'minutesBeforeDeparture' minutes (2 seats, Rs. 2400.00)
    private Booking paidBooking(long minutesBeforeDeparture) {
        Trip trip = trip(1L, bus, route, LocalDateTime.now().plusMinutes(minutesBeforeDeparture), 1200.0);

        Booking booking = new Booking();
        booking.setId(5L);
        booking.setPnr("BGTEST0001");
        booking.setUser(customer);
        booking.setTrip(trip);
        booking.setStatus(BookingStatus.CONFIRMED);
        booking.setTotalAmount(2400.0);
        booking.setContactName("Ravi Kumar");

        addPassenger(booking, trip, seat(1L, "L1", Deck.LOWER, bus));
        addPassenger(booking, trip, seat(2L, "L2", Deck.LOWER, bus));

        Payment payment = new Payment();
        payment.setId(100L);
        payment.setGatewayOrderId("order_TEST1");
        payment.setGatewayPaymentId("pay_TEST1");
        payment.setStatus(PaymentStatus.SUCCESS);
        payment.setMethod("card");
        payment.setAmount(new BigDecimal("2400.00"));
        booking.addPayment(payment);
        return booking;
    }

    private void addPassenger(Booking booking, Trip trip, Seat seat) {
        BookedSeat bookedSeat = new BookedSeat();
        bookedSeat.setTrip(trip);
        bookedSeat.setSeat(seat);
        bookedSeat.setPassengerName("Passenger " + seat.getSeatNumber());
        bookedSeat.setPassengerAge(30);
        bookedSeat.setGender(Gender.MALE);
        booking.addBookedSeat(bookedSeat);
    }

    private void givenLocked(Booking booking) {
        when(bookingRepository.findByPnrForUpdate("BGTEST0001")).thenReturn(Optional.of(booking));
    }

    @Test
    @DisplayName("72 hours before departure: 100% refund, seats freed, payment REFUNDED")
    void fullRefund() {
        Booking booking = paidBooking(72 * 60);
        givenLocked(booking);
        when(paymentGateway.refund(eq("pay_TEST1"), eq(new BigDecimal("2400.00")))).thenReturn(GatewayResult.success("rfnd_1"));

        BookingResponse response = service.cancel("BGTEST0001", EMAIL, false);

        assertThat(response.status()).isEqualTo(BookingStatus.CANCELLED);
        assertThat(response.cancelledAt()).isNotNull();
        assertThat(response.payment().status()).isEqualTo(PaymentStatus.REFUNDED);
        assertThat(response.payment().refundPercent()).isEqualTo(100);
        assertThat(response.payment().refundAmount()).isEqualByComparingTo("2400.00");
        assertThat(booking.getBookedSeats()).isEmpty();                    // the seats are free again
        assertThat(meterRegistry.get("busgo.cancellations").tag("refundPercent", "100").counter().count()).isEqualTo(1.0);
    }

    @Test
    @DisplayName("12 hours before departure: 50% refund")
    void halfRefund() {
        Booking booking = paidBooking(12 * 60);
        givenLocked(booking);
        when(paymentGateway.refund(eq("pay_TEST1"), eq(new BigDecimal("1200.00")))).thenReturn(GatewayResult.success("rfnd_1"));

        BookingResponse response = service.cancel("BGTEST0001", EMAIL, false);

        assertThat(response.payment().refundPercent()).isEqualTo(50);
        assertThat(response.payment().refundAmount()).isEqualByComparingTo("1200.00");
        assertThat(response.payment().status()).isEqualTo(PaymentStatus.REFUNDED);
    }

    @Test
    @DisplayName("3 hours before departure: cancelled, but NO refund and no call to the gateway")
    void noRefund() {
        Booking booking = paidBooking(3 * 60);
        givenLocked(booking);

        BookingResponse response = service.cancel("BGTEST0001", EMAIL, false);

        assertThat(response.status()).isEqualTo(BookingStatus.CANCELLED);
        assertThat(response.payment().status()).isEqualTo(PaymentStatus.SUCCESS);       // nothing was refunded
        assertThat(response.payment().refundAmount()).isEqualByComparingTo("0");
        assertThat(booking.getBookedSeats()).isEmpty();                                  // but the seats are free
        verify(paymentGateway, never()).refund(any(), any());
    }

    @Test
    void busThatHasLeftCannotBeCancelled() {
        Booking booking = paidBooking(-30);                          // departed 30 minutes ago
        givenLocked(booking);

        assertThatThrownBy(() -> service.cancel("BGTEST0001", EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessage("The bus has already departed. This booking cannot be cancelled.");

        assertThat(booking.getStatus()).isEqualTo(BookingStatus.CONFIRMED);
        verify(paymentGateway, never()).refund(any(), any());
    }

    @Test
    @DisplayName("If the refund fails nothing is cancelled: the exception rolls everything back")
    void failedRefundCancelsNothing() {
        Booking booking = paidBooking(72 * 60);
        givenLocked(booking);
        when(paymentGateway.refund(any(), any())).thenReturn(GatewayResult.failed("gateway down"));

        assertThatThrownBy(() -> service.cancel("BGTEST0001", EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessageContaining("Nothing was cancelled");

        assertThat(booking.getStatus()).isEqualTo(BookingStatus.CONFIRMED);
        assertThat(booking.getBookedSeats()).hasSize(2);
    }

    @Test
    void pendingBookingIsReleasedWithoutAnyRefund() {
        Booking booking = paidBooking(72 * 60);
        booking.setStatus(BookingStatus.PENDING);
        booking.getPayments().clear();
        givenLocked(booking);

        BookingResponse response = service.cancel("BGTEST0001", EMAIL, false);

        assertThat(response.status()).isEqualTo(BookingStatus.CANCELLED);
        assertThat(response.payment()).isNull();
        assertThat(booking.getBookedSeats()).isEmpty();
        verify(paymentGateway, never()).refund(any(), any());
    }

    @Test
    void cancellingTwiceIsRefused() {
        Booking booking = paidBooking(72 * 60);
        booking.setStatus(BookingStatus.CANCELLED);
        givenLocked(booking);

        assertThatThrownBy(() -> service.cancel("BGTEST0001", EMAIL, false))
                .isInstanceOf(ConflictException.class)
                .hasMessage("This booking is already cancelled");
    }

    @Test
    void expiredBookingCannotBeCancelled() {
        Booking booking = paidBooking(72 * 60);
        booking.setStatus(BookingStatus.EXPIRED);
        givenLocked(booking);

        assertThatThrownBy(() -> service.cancel("BGTEST0001", EMAIL, false))
                .isInstanceOf(ConflictException.class);
    }

    @Test
    void anotherCustomerCannotCancel() {
        givenLocked(paidBooking(72 * 60));

        assertThatThrownBy(() -> service.cancel("BGTEST0001", "sita@example.com", false))
                .isInstanceOf(AccessDeniedException.class);
        verify(paymentGateway, never()).refund(any(), any());
    }

    @Test
    void adminCanCancelAnyBooking() {
        Booking booking = paidBooking(72 * 60);
        givenLocked(booking);
        when(paymentGateway.refund(any(), any())).thenReturn(GatewayResult.success("rfnd_1"));

        assertThat(service.cancel("BGTEST0001", "admin@example.com", true).status()).isEqualTo(BookingStatus.CANCELLED);
    }

    @Test
    @DisplayName("The preview tells the refund BEFORE the customer cancels, and changes nothing")
    void previewShowsTheRefund() {
        Booking booking = paidBooking(12 * 60);
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(booking));

        CancellationPreview preview = service.preview("BGTEST0001", EMAIL, false);

        assertThat(preview.cancellable()).isTrue();
        assertThat(preview.refundPercent()).isEqualTo(50);
        assertThat(preview.paidAmount()).isEqualByComparingTo("2400.00");
        assertThat(preview.refundAmount()).isEqualByComparingTo("1200.00");
        assertThat(preview.message()).contains("50%").contains("Rs. 1200.00");
        assertThat(booking.getStatus()).isEqualTo(BookingStatus.CONFIRMED);                // unchanged
        verify(paymentGateway, never()).refund(any(), any());
    }

    @Test
    void previewOfADepartedBusSaysNotCancellable() {
        when(bookingRepository.findByPnr("BGTEST0001")).thenReturn(Optional.of(paidBooking(-30)));

        CancellationPreview preview = service.preview("BGTEST0001", EMAIL, false);

        assertThat(preview.cancellable()).isFalse();
        assertThat(preview.message()).contains("already departed");
    }
}
```

**Explanation:**

- **`PaymentSignaturesTest`** uses a **known HMAC answer** from the literature, so we know that our code really computes HMAC-SHA256. It also shows that **any** change (order, payment, secret, one character, swapped order) breaks the signature.
- **`PaymentServiceTest`** tests every rule of the payment: the amount comes from the booking, an open order is reused, a **wrong signature never reaches the gateway**, verify and webhook are **idempotent**, the **late payment is refunded** and the record is kept, a webhook with the wrong amount is ignored.
- **`CancellationPolicyTest`** tests **every boundary** of the refund rule. These are the places where a `>` instead of `>=` would silently give a customer the wrong money.
- **`CancellationServiceTest`** uses the **real** policy and mapper, and mocks only the repository and the gateway.
- The **integration tests** use the **fake gateway** with fixed secrets, so they run the **real signature code** (`PaymentSignatures`) without the internet. The test **signs** its own messages like Razorpay would, and a forged one is refused.
- `lateCancellationGetsNoRefund` moves the trip to "3 hours from now" with a normal repository save (the "travel in time" trick of Day 16).

---

### 6.9 Front end

**`busgo-ui/css/style.css`** (CHANGED): add:

```css
/* ----- payment and refund ----- */
.pay-card { border: 2px solid #e8a20c; }
.pay-card .hint { background: #f4f6f9; border-radius: 6px; padding: 10px 12px; font-size: 12px; color: #666;
                  line-height: 1.7; margin-top: 12px; }
.test-mode { display: inline-block; background: #fff3cd; color: #8a6d00; border-radius: 10px; padding: 2px 10px;
             font-size: 12px; margin-left: 8px; }
.receipt { background: #f7fbf8; border: 1px solid #cfe8d6; border-radius: 8px; padding: 12px 14px; margin-top: 14px;
           font-size: 14px; line-height: 1.8; }
.refund-box { background: #eef6ff; border: 1px solid #b7d4f5; border-radius: 8px; padding: 12px 14px; margin-top: 10px; }
.cancelled-banner { background: #f0f0f0; border: 1px solid #ccc; border-radius: 8px; padding: 14px 16px;
                    margin-bottom: 16px; color: #555; }
.tabs-row { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
.tab-btn { background: white; color: #d84e55; border: 1px solid #d84e55; padding: 8px 16px; border-radius: 20px; }
.tab-btn.active { background: #d84e55; color: white; }
button.danger { background: #777; }
```

**`busgo-ui/ticket.html`** (CHANGED): replace the whole file. It loads **Razorpay Checkout** and runs the three steps (order, checkout, verify):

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
        <div id="banner"></div>
        <div id="payBox"></div>
        <div id="ticket"></div>
        <div class="no-print" id="actions" style="display:none;">
            <button onclick="window.print()">Print ticket</button>
            <button class="danger" id="cancelBtn" onclick="cancelBooking()" style="display:none;">Cancel booking</button>
            <a class="btn" href="my-bookings.html">My bookings</a>
        </div>
    </main>

    <!-- Razorpay Checkout: the pop-up where the customer pays. Card details go straight to Razorpay. -->
    <script src="https://checkout.razorpay.com/v1/checkout.js"></script>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        let pnr = null;
        let timer = null;          // the hold countdown
        let pollCount = 0;         // asks "has the server released the seats yet?" after the hold is over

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

        function money(value) {
            return "&#8377;" + Number(value).toFixed(2);
        }

        function renderTicket(t) {
            if (timer) {
                clearInterval(timer);
                timer = null;
            }

            // ----- the banner and the payment box depend on the status -----
            const banner = document.getElementById("banner");
            const payBox = document.getElementById("payBox");
            banner.innerHTML = "";
            payBox.innerHTML = "";

            if (t.status === "PENDING") {
                banner.innerHTML = `
                    <div class="hold-banner no-print">
                        Your seats are held for <span class="countdown" id="countdown">--:--</span>
                        Pay before the time is over, or the seats are released.
                    </div>`;
                payBox.innerHTML = `
                    <div class="card pay-card no-print">
                        <h2>Pay ${money(t.totalAmount)}</h2>
                        <p>You pay on the secure Razorpay page. Your card details never reach BusGo.</p>
                        <br>
                        <button id="payBtn" onclick="payNow()">Pay ${money(t.totalAmount)} with Razorpay</button>
                        <div class="hint" id="payHint"></div>
                    </div>`;
            } else if (t.status === "EXPIRED") {
                banner.innerHTML = `
                    <div class="expired-banner no-print">
                        This booking was not paid in time, so the seats were released.
                        <a href="index.html">Search again</a>
                    </div>`;
            } else if (t.status === "CANCELLED") {
                banner.innerHTML = `
                    <div class="cancelled-banner no-print">
                        This booking was cancelled on ${dayOnly(t.cancelledAt)}, ${timeOnly(t.cancelledAt)}.
                        ${refundSentence(t.payment)}
                    </div>`;
            }

            // ----- the ticket -----
            const rows = t.passengers.map(p => `
                <tr><td>${esc(p.seatNumber)}</td><td>${esc(p.name)}</td><td>${p.age}</td><td>${esc(p.gender)}</td></tr>`).join("");

            const passengersHtml = t.passengers.length === 0 ? "" : `
                <table>
                    <thead><tr><th>Seat</th><th>Passenger</th><th>Age</th><th>Gender</th></tr></thead>
                    <tbody>${rows}</tbody>
                </table>
                <p style="margin-top:14px;"><b>Total: ${money(t.totalAmount)}</b>
                    <span class="muted">(&#8377;${t.farePerSeat} x ${t.passengers.length})</span></p>`;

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

                    ${passengersHtml}
                    ${receiptHtml(t.payment)}

                    <p class="muted" style="margin-top:10px;">
                        Contact: ${esc(t.contactName)}, ${esc(t.contactPhone)}, ${esc(t.contactEmail)}
                        &nbsp;|&nbsp; Booked on ${dayOnly(t.bookedAt)}, ${timeOnly(t.bookedAt)}</p>
                </div>`;

            // ----- the buttons -----
            document.getElementById("actions").style.display = "block";
            const canCancel = t.status === "PENDING" ||
                              (t.status === "CONFIRMED" && new Date(t.departureTime).getTime() > Date.now());
            document.getElementById("cancelBtn").style.display = canCancel ? "inline-block" : "none";

            if (t.status === "PENDING") {
                startCountdown(t);
            }
        }

        // ---------- the receipt (payment block) ----------
        function receiptHtml(p) {
            if (!p) return "";
            const refund = (p.status === "REFUNDED") ? `
                <div class="refund-box">Refunded: <b>${money(p.refundAmount)}</b> (${p.refundPercent}%)
                    on ${dayOnly(p.refundedAt)}, ${timeOnly(p.refundedAt)}</div>` : "";
            return `
                <div class="receipt">
                    <b>Payment receipt</b><br>
                    Paid <b>${money(p.amount)}</b> by ${esc(p.method)} via Razorpay<br>
                    Payment id: ${esc(p.paymentId)} &nbsp;|&nbsp; ${dayOnly(p.paidAt)}, ${timeOnly(p.paidAt)}
                    ${refund}
                </div>`;
        }

        function refundSentence(p) {
            if (!p) return "Nothing had been paid.";
            if (p.status === "REFUNDED") return "You got " + p.refundPercent + "% back: Rs. " + Number(p.refundAmount).toFixed(2) + ".";
            return "The cancellation was too late for a refund.";
        }

        // ---------- the hold countdown ----------
        function startCountdown(t) {
            const end = new Date(t.holdExpiresAt).getTime();
            let finished = false;

            const tick = () => {
                const box = document.getElementById("countdown");
                if (!box) return;

                const left = Math.floor((end - Date.now()) / 1000);
                if (left <= 0) {
                    finished = true;
                    clearInterval(timer);
                    timer = null;
                    box.textContent = "00:00";
                    showMessage("The hold time is over. The seats are being released...", false);
                    if (++pollCount <= 12) {
                        setTimeout(loadTicket, 5000);
                    }
                    return;
                }
                box.textContent = String(Math.floor(left / 60)).padStart(2, "0") + ":" + String(left % 60).padStart(2, "0");
            };

            tick();
            if (!finished) {
                timer = setInterval(tick, 1000);
            }
        }

        // ---------- PAYMENT step 1: ask OUR server for an order ----------
        function payNow() {
            clearMessage();
            const button = document.getElementById("payBtn");
            button.disabled = true;
            button.textContent = "Please wait...";

            apiFetch("/api/bookings/" + encodeURIComponent(pnr) + "/payment-order", { method: "POST" })
                .then(r => r.ok ? r.json() : readError(r, "Could not start the payment").then(text => Promise.reject(text)))
                .then(order => openCheckout(order, button))
                .catch(err => {
                    showMessage(errorText(err), false);
                    button.disabled = false;
                    button.textContent = "Pay with Razorpay";
                });
        }

        // ---------- PAYMENT step 2: open the Razorpay Checkout pop-up ----------
        function openCheckout(order, button) {
            if (typeof Razorpay === "undefined") {
                showMessage("The Razorpay payment window could not be loaded. Check your internet connection.", false);
                button.disabled = false;
                return;
            }

            const options = {
                key: order.keyId,                       // the PUBLIC key id
                amount: order.amountInPaise,            // decided by OUR server
                currency: order.currency,
                name: "BusGo",
                description: order.description,
                order_id: order.orderId,
                prefill: { name: order.customerName, email: order.customerEmail, contact: order.customerPhone },
                theme: { color: "#d84e55" },

                // The customer paid: Razorpay gives us three values. We do NOT trust them: the server verifies them.
                handler: function (response) {
                    verifyPayment(response, button);
                },

                modal: {
                    ondismiss: function () {
                        showMessage("The payment window was closed. Your seats are still held: you can pay again.", false);
                        button.disabled = false;
                        button.textContent = "Pay with Razorpay";
                    }
                }
            };

            const checkout = new Razorpay(options);

            // A failed attempt (declined card, failed UPI): Razorpay lets the customer try again inside the window
            checkout.on("payment.failed", function (response) {
                showMessage("Payment failed: " + response.error.description + " You can try again.", false);
            });

            if (order.keyId.startsWith("rzp_test_")) {
                document.getElementById("payHint").innerHTML =
                    "<span class='test-mode'>TEST MODE</span> No real money is charged. " +
                    "Test card: 5267 3181 8797 5449 (any future date, any CVV), then press <b>Success</b> on the bank page. " +
                    "Test UPI: <b>success@razorpay</b> works, <b>failure@razorpay</b> fails.";
            }
            checkout.open();
        }

        // ---------- PAYMENT step 3: send the result to OUR server, which checks the signature ----------
        function verifyPayment(response, button) {
            button.textContent = "Checking your payment...";

            apiFetch("/api/bookings/" + encodeURIComponent(pnr) + "/payment-verify", {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify({
                    razorpayOrderId: response.razorpay_order_id,
                    razorpayPaymentId: response.razorpay_payment_id,
                    razorpaySignature: response.razorpay_signature
                })
            })
            .then(r => {
                if (r.status === 200) {
                    return r.json().then(p => {
                        showMessage("Payment verified. Your booking is confirmed. Payment id: " + p.paymentId, true);
                        loadTicket();
                    });
                }
                if (r.status === 409) {
                    // The payment arrived after the hold ended: the server refunded it
                    return r.json().then(p => {
                        showMessage(p.message, false);
                        loadTicket();
                    });
                }
                return readError(r, "Payment verification failed").then(text => {
                    showMessage(text + " If money was taken, it is safe: refresh this page in a minute.", false);
                    button.disabled = false;
                    button.textContent = "Pay with Razorpay";
                });
            })
            .catch(err => {
                // Network problem after paying: the webhook will still confirm the booking. Refresh to check.
                showMessage(errorText(err) + " If you have paid, refresh this page in a minute.", false);
                button.disabled = false;
                button.textContent = "Pay with Razorpay";
            });
        }

        // ---------- cancel: first the PREVIEW, then the decision ----------
        function cancelBooking() {
            apiFetch("/api/bookings/" + encodeURIComponent(pnr) + "/cancellation-preview")
                .then(r => r.ok ? r.json() : readError(r, "Could not check the cancellation").then(text => Promise.reject(text)))
                .then(preview => {
                    if (!preview.cancellable) {
                        showMessage(preview.message, false);
                        return;
                    }
                    if (!confirm(preview.message + "\n\nDo you want to cancel this booking?")) {
                        return;
                    }
                    return apiFetch("/api/bookings/" + encodeURIComponent(pnr) + "/cancel", { method: "POST" })
                        .then(r => {
                            if (r.ok) {
                                return r.json().then(ticket => {
                                    showMessage("Booking cancelled. " + refundSentence(ticket.payment), true);
                                    renderTicket(ticket);
                                });
                            }
                            return readError(r, "Could not cancel the booking").then(text => showMessage(text, false));
                        });
                })
                .catch(err => showMessage(errorText(err), false));
        }
    </script>
</body>
</html>
```

**`busgo-ui/my-bookings.html`** (CHANGED): replace the whole file:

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

        <div class="tabs-row">
            <button class="tab-btn active" data-scope="all" onclick="load('all')">All</button>
            <button class="tab-btn" data-scope="upcoming" onclick="load('upcoming')">Upcoming</button>
            <button class="tab-btn" data-scope="past" onclick="load('past')">Past trips</button>
            <button class="tab-btn" data-scope="cancelled" onclick="load('cancelled')">Cancelled / expired</button>
        </div>

        <div id="msg" class="msg"></div>
        <div id="list"></div>
    </main>

    <script src="js/config.js"></script>
    <script src="js/auth.js"></script>
    <script src="js/api.js"></script>
    <script>
        if (requireLogin()) {
            renderUserBar("userBar");
            load("all");
        }

        // ---------- GET /api/bookings/my?scope=... ----------
        function load(scope) {
            document.querySelectorAll(".tab-btn").forEach(b =>
                b.classList.toggle("active", b.dataset.scope === scope));
            clearMessage();

            apiFetch("/api/bookings/my?scope=" + encodeURIComponent(scope))
                .then(r => r.ok ? r.json() : readError(r, "Could not load your bookings").then(text => Promise.reject(text)))
                .then(render)
                .catch(err => showMessage(errorText(err), false));
        }

        function render(bookings) {
            const box = document.getElementById("list");
            box.innerHTML = "";

            if (bookings.length === 0) {
                box.innerHTML = "<div class='card'>No bookings here. <a href='index.html'>Book a bus</a></div>";
                return;
            }

            bookings.forEach(b => {
                const seats = b.passengers.length > 0 ? b.passengers.map(p => p.seatNumber).join(", ") : "released";
                const refund = (b.payment && b.payment.status === "REFUNDED")
                    ? "<br><small class='muted'>Refunded &#8377;" + Number(b.payment.refundAmount).toFixed(2) + "</small>" : "";
                const action = b.status === "PENDING" ? "Pay now" : "View ticket";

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
                            <div class="fare">&#8377;${b.totalAmount.toFixed(2)}</div>${refund}<br>
                            <a class="btn" href="ticket.html?pnr=${encodeURIComponent(b.pnr)}">${action}</a>
                        </div>
                    </div>`;
            });
        }
    </script>
</body>
</html>
```

**Explanation:**

- `ticket.html` loads **`checkout.js`** from Razorpay. `new Razorpay(options).open()` shows the **pop-up**. The customer types the card, UPI id or bank **there**.
- `options.amount` and `options.order_id` come from **our server's** answer. The `handler` runs **after** a successful payment, and gives the three values, which we send to `payment-verify`.
- `payment.failed` fires when an attempt fails (a declined card). Razorpay lets the customer retry in the same window. `modal.ondismiss` fires when the window is closed.
- If the page cannot confirm (a network problem **after** paying), the message says to refresh. The **webhook** will still confirm the booking.
- `my-bookings.html` has the four history tabs, **Pay now** for pending bookings, and the refund amount for cancelled ones.

---

## 7. How to Run and Test

### 7.1 Start

1. Make sure `secrets.properties` exists with your **test** keys (section 3).
2. Restart the Spring Boot app. The console must show:

```
Razorpay gateway ready (key rzp_test_xxxxxxxxxxxx, TEST mode: no real money moves)
```

If you see `The Razorpay keys are missing...`, the file is in the wrong folder, or the property names have a typo.

3. In MySQL Workbench: `SHOW CREATE TABLE payments;` You see `amount decimal(10,2)`, `status varchar(20)`, and the two unique keys `uk_payment_order` and `uk_payment_gateway_payment`. The table `bookings` has the new column `cancelled_at`.

### 7.2 The full journey in the web app (Razorpay Checkout)

1. Run `busgo-ui` (port 3000). Log in as the customer, search a bus, choose seats, **Book now**.
2. The ticket opens as **PENDING**: a yellow **countdown** and a **Pay with Razorpay** button.
3. Click **Pay with Razorpay**. The real **Razorpay Checkout** pop-up opens, with the amount and your prefilled name, e-mail and phone. A **TEST MODE** note appears under the button.
4. Choose **Card** and enter the test card **5267 3181 8797 5449**, any future expiry and any CVV. A test bank page opens: click **Success**.
5. The pop-up closes, and the page says **"Payment verified. Your booking is confirmed."** The ticket turns **CONFIRMED** and shows a **Payment receipt** (amount, method, `pay_...` id).
6. Open the **Razorpay Dashboard** (Test Mode) → **Transactions → Payments**: your payment is there, `Captured`, with the order.
7. In **My bookings → Upcoming** the booking is shown. Open the ticket and click **Cancel booking**: a question shows the refund text (for example *100% back: Rs. 2400.00*). Click OK: the ticket becomes **CANCELLED** with a refund banner. In the Razorpay dashboard the **refund** appears under **Refunds**.
8. The seat map of that trip shows the seats **green again**.

**A failing payment:** book again, open Checkout and use UPI **`failure@razorpay`** (or click **Failure** on the bank page). The pop-up shows the failure, and our page says *"Payment failed: ... You can try again."* The booking stays **PENDING**, and `payments` still has one row with status `CREATED`. Then pay with `success@razorpay`: it works inside the same order.

### 7.3 The payment API in Postman

Create the order (as the booking owner): `POST /api/bookings/{pnr}/payment-order` (Bearer token) → **200**

```json
{
    "orderId": "order_Nx9d3mQ2r7aB1c",
    "keyId": "rzp_test_xxxxxxxxxxxx",
    "amountInPaise": 240000,
    "currency": "INR",
    "pnr": "BGK7M2QX9P",
    "description": "BusGo ticket BGK7M2QX9P",
    "customerName": "Ravi Kumar",
    "customerEmail": "ravi@example.com",
    "customerPhone": "9876543210"
}
```

| Request | Result |
|---|---|
| The same `payment-order` call again | **200**, the **same** `orderId` (the open order is reused). `payments` still has **one** row |
| `payment-order` as another customer | **403** |
| `payment-order` for a `CONFIRMED` booking | **409** `This booking is already paid` |
| `payment-order` after the hold time | **409** `The seat hold has expired. Please book again.` |
| `payment-order` with a **wrong key secret** in `secrets.properties` | **502** `The payment service is not available right now...`. The console shows `Razorpay refused to create the payment order: HTTP 401 ...` |
| `payment-order` with the internet switched off | **502** and `Razorpay is not reachable...` in the console |

**Verify (replay a real payment).** Pay once in the web app with DevTools open (**Network** tab). Find the request `payment-verify` and copy its JSON body. In Postman:

| Request | Result |
|---|---|
| `POST /api/bookings/{pnr}/payment-verify` with that body again | **200**, `"message": "This payment was already processed"`. Nothing happens twice |
| Change **one letter** of `razorpaySignature` | **400** `Payment verification failed: the signature is not valid` |
| Change the `razorpayPaymentId` | **400** (the signature does not match) |
| Use the order id of another booking | **400** `Unknown payment order` |
| A body with the signature missing | **400** field error `razorpaySignature is required` |

### 7.4 The webhook (no internet tunnel needed)

Razorpay can only call a **public** address. To test the webhook **without** a tunnel, we play Razorpay ourselves in Postman.

1. In `secrets.properties` set `busgo.razorpay.webhook-secret=my-local-webhook-secret` and restart.
2. Book seats (do **not** pay). Create the order (`payment-order`) and note the `orderId`. The booking is still `PENDING`.
3. In Postman create a request `POST http://localhost:8080/api/payments/razorpay/webhook`, **Body → raw → JSON**:

```json
{"event":"payment.captured","payload":{"payment":{"entity":{"id":"pay_LOCALTEST01","order_id":"order_Nx9d3mQ2r7aB1c","amount":240000,"method":"upi","status":"captured"}}}}
```

(use your real `orderId`, and the amount in paise of your booking)

4. In the **Pre-request Script** tab add (this is what Razorpay does):

```javascript
const secret = "my-local-webhook-secret";
const body = pm.variables.replaceIn(pm.request.body.raw);
const signature = CryptoJS.HmacSHA256(body, secret).toString(CryptoJS.enc.Hex);
pm.request.headers.upsert({ key: "X-Razorpay-Signature", value: signature });
```

5. Send it. **200 `ok`**. The booking is now **CONFIRMED** (check the ticket), and `payments` shows `SUCCESS` with `pay_LOCALTEST01`. This is the "customer paid and closed the tab" case.
6. Send the **same** request again: **200**, and nothing changes (idempotent).
7. Change the secret in the script to something else and send again: **400 `Invalid webhook signature`**. Remove the header: **400**.

> **Real webhooks (optional).** To receive a real one from Razorpay, start a tunnel (for example `ngrok http 8080`), and in the Razorpay dashboard (Test Mode) go to **Settings → Webhooks → Add**: URL `https://<your-tunnel>/api/payments/razorpay/webhook`, your webhook secret, and the event **payment.captured**. Then pay in the browser and watch the console: `Booking ... settled by a webhook` (or `ignored: already processed` when the browser was faster).

### 7.5 A payment after the hold ended (automatic refund)

1. Book seats. The hold is **2 minutes** (dev setting). Click **Pay with Razorpay** so that the pop-up is open, and **wait** about 2.5 minutes without paying. The job releases the seats (the console says `Released the seats of 1 expired booking(s)`).
2. Now complete the payment in the open pop-up.
3. Our page shows *"The booking was no longer active, so your payment has been refunded in full."* The server answered **409** with `"status": "REFUNDED"` and `"bookingConfirmed": false`.
4. Check: the ticket says **EXPIRED**, the seats are free, `payments` has `status = REFUNDED`, `refund_percent = 100`, and the **Razorpay dashboard** shows the payment **and** a full refund.

### 7.6 The cancellation tiers

Take the `trip_id` of a **paid** booking and move the trip in Workbench:

```sql
-- 30 hours from now  -> preview says 100%
UPDATE trips SET departure_time = NOW() + INTERVAL 30 HOUR WHERE id = 1;
-- 12 hours from now  -> 50%
UPDATE trips SET departure_time = NOW() + INTERVAL 12 HOUR WHERE id = 1;
-- 3 hours from now   -> 0%
UPDATE trips SET departure_time = NOW() + INTERVAL 3 HOUR WHERE id = 1;
-- 1 hour ago         -> not cancellable
UPDATE trips SET departure_time = NOW() - INTERVAL 1 HOUR WHERE id = 1;
```

| Trip leaves in | `GET .../cancellation-preview` | `POST .../cancel` |
|---|---|---|
| 30 hours | 100%, Rs. 2400.00 | **200** `CANCELLED`, payment `REFUNDED`, a Razorpay refund for 2400.00 |
| 12 hours | 50%, Rs. 1200.00 | **200**, refund 1200.00 |
| 3 hours | 0%, "no refund" | **200** `CANCELLED`, payment stays `SUCCESS`, **no** Razorpay refund |
| Already left | `cancellable: false` | **409** `The bus has already departed. This booking cannot be cancelled.` |

Preview JSON (50%):

```json
{
    "cancellable": true,
    "refundPercent": 50,
    "paidAmount": 2400.00,
    "refundAmount": 1200.00,
    "message": "If you cancel now you get 50% back: Rs. 1200.00. Cancellation policy: 24 hours or more before departure: 100% refund. 6 to 24 hours: 50% refund. Less than 6 hours: no refund."
}
```

After each cancel check `SELECT status, cancelled_at FROM bookings;`, `SELECT * FROM booked_seats WHERE booking_id = ...;` (**no rows**: the seats are free), and the payment row (`refund_percent`, `refund_amount`, `refund_reference` = the Razorpay refund id `rfnd_...`, `refunded_at`).

| Other cancel cases | Result |
|---|---|
| Cancel a `PENDING` booking | **200**, `CANCELLED`, no payment, seats free |
| Cancel twice | **409** `This booking is already cancelled` |
| Cancel an `EXPIRED` booking | **409** |
| Cancel as another customer | **403** |
| Cancel as the admin | **200** |
| Cancel when Razorpay is unreachable (internet off) | **502**, and the booking is **still `CONFIRMED`** (rolled back) |

### 7.7 The history and the receipt

`GET /api/bookings/my?scope=upcoming`, `?scope=past`, `?scope=cancelled`, `?scope=all`. A wrong value gives **400** `scope must be one of: all, upcoming, past, cancelled`. (To see a "past trip", set the `departure_time` of a **confirmed** booking's trip to yesterday.)

`GET /api/bookings/{pnr}` (paid):

```json
{
    "pnr": "BGK7M2QX9P",
    "status": "CONFIRMED",
    "holdExpiresAt": null,
    "cancelledAt": null,
    "totalAmount": 2400.0,
    "payment": {
        "method": "card",
        "amount": 2400.00,
        "status": "SUCCESS",
        "paymentId": "pay_Nx9e1KfT0sLp2Z",
        "paidAt": "2026-12-12T11:05:12.345678",
        "refundPercent": 0,
        "refundAmount": 0,
        "refundedAt": null
    },
    "passengers": [ ... ]
}
```

### 7.8 The automated tests

Run all tests (**Run As → JUnit Test**). They need **no internet and no Razorpay keys**: the test profile uses the **fake** gateway, but the signature code and all the payment rules are the **real** ones. After the changes of 6.8 the bar is **green**.

---

## 8. Live Demos for the Class

### Demo 1: The whole journey

Follow 7.2 in front of the class. Keep the **Razorpay dashboard** open in a second window and refresh it after the payment and after the cancellation. Show the `payments` table in Workbench as well: **no card data anywhere**.

### Demo 2: Why the signature matters

1. Pay once. Copy the `payment-verify` request from the Network tab to Postman.
2. Change one letter of the signature: **400**. Say: *"This is what a hacker would send. Without the key secret he cannot produce the right letters."*
3. Run `PaymentSignaturesTest` and show `anyChangeBreaksTheSignature`.
4. Ask: *"Where is the key secret? Who can read it?"* (Only in `secrets.properties` on the server. Never in the browser, never in Git.)

### Demo 3: The browser lies, the server decides

Open Checkout and, in the browser console, show `options.amount`. Explain: even if a hacker changes it, the **order at Razorpay** (created by our server) has the amount, and `confirmPayment` compares the paid amount with our booking. Then temporarily make `PaymentService.verify` skip the `verifyCheckoutSignature` check and send a **made-up** `razorpayPaymentId` from Postman: without the signature check a stranger could confirm a booking for free. (With the real gateway the extra `confirmPayment` call still fails for a made-up id, which is why we use **both** checks.) Restore the check.

### Demo 4: The customer closes the tab

1. Create an order (`payment-order`) for a pending booking.
2. Send the **webhook** from Postman (7.4). The booking becomes `CONFIRMED` without any browser.
3. Ask: *"What would have happened to this customer without the webhook?"* (He paid, but the booking expired, and he lost his seat.)

### Demo 5: A forged webhook

Send the webhook with a wrong signature and with no signature: **400** both times. Then change one character in the JSON **body** after computing the signature: still **400**. Explain why we verify the **raw** body.

### Demo 6: Paying too late

Follow 7.5 with the whole class watching the console: `Released the seats...` and then `Payment pay_... arrived after booking ... was EXPIRED: refunded in full`. Show the refund in the Razorpay dashboard.

### Demo 7: Razorpay is down

1. Put a wrong `key-secret` in `secrets.properties` (or switch off the internet) and restart.
2. Click **Pay**: **502**, and our page says *"The payment service is not available right now."* The console shows the real reason (`HTTP 401 ...`).
3. Ask: *"Why does the customer not see the real reason?"* (Internal details are for the log, not for customers.) Restore the keys.

### Demo 8: Two clicks, two tabs

Open the same ticket in two browser tabs, click **Pay** in both, and pay in one. Then verify in the other: the second answer is **"This payment was already processed"** (or the order is reused). Check that `payments` has **one** row for the booking.

### Demo 9: Why `double` is wrong (jshell)

```
jshell> 0.1 + 0.2
$1 ==> 0.30000000000000004

jshell> new java.math.BigDecimal("0.1").add(new java.math.BigDecimal("0.2"))
$2 ==> 0.3

jshell> new java.math.BigDecimal("2.0").equals(new java.math.BigDecimal("2.00"))
$3 ==> false

jshell> new java.math.BigDecimal("2.0").compareTo(new java.math.BigDecimal("2.00"))
$4 ==> 0
```

Then run `MoneyTest` and show `649.99 x 3` turning into exactly `1949.97`.

### Demo 10: The refund tiers

Do the Workbench `UPDATE trips` experiments of 7.6 and watch the preview text change from 100% to 50% to 0% to "cannot be cancelled". Then open `CancellationPolicyTest` and point at the lines `1440, 100` and `1439, 50`.

### Demo 11: A secret in Git (talk)

Show `git status` or the `.gitignore` file and ask: *"What happens if `secrets.properties` is pushed to GitHub?"* (Bots scan GitHub for `rzp_` keys within minutes.) Discuss: rotate (regenerate) the key at once, and use a different key for each environment.

### Demo 12: The fake gateway

Run the integration tests with the internet switched off: they still pass. Show `FakePaymentGateway` and the line `busgo.payment.provider=fake`. Explain why tests must never depend on the internet or on somebody else's server.

---

## 9. Common Errors and Fixes

| Error | Reason | Fix |
|---|---|---|
| `The Razorpay keys are missing...` at startup | `secrets.properties` is missing, in the wrong folder, or the names are wrong | Put it next to `pom.xml`, check `busgo.razorpay.key-id` / `key-secret` |
| **502** on `payment-order`, console `HTTP 401` | Wrong Key Id / Key Secret, or a test key used with a live account (or the reverse) | Generate the **Test** keys in **Test Mode** and copy both again |
| **502**, console `HTTP 400 ... amount` | The amount is below the Razorpay minimum, or not a whole number of paise | Use `Money.toPaise` (we do). Check the booking amount |
| **502**, console `HTTP 400 ... receipt` | The receipt text is longer than 40 characters | We use the PNR (10 characters) |
| **502**, console `not reachable` | No internet, a firewall, or a timeout | Check the connection. The timeouts are 5 s and 15 s |
| `Razorpay is not defined` in the browser | `checkout.js` was not loaded (offline, or blocked by an ad blocker) | Load it from `https://checkout.razorpay.com/v1/checkout.js` and check the Network tab |
| Checkout says the payment failed in test mode | A "Failure" test value was used (`failure@razorpay`) or **Failure** was clicked | Use `success@razorpay` or the **Success** button |
| `400 Payment verification failed` after a real payment | The Key Secret on the server is not the secret of the Key Id used by Checkout, or the three values were changed | Check `secrets.properties`. Never edit the three values |
| Signature never matches in your own code | Wrong format: it must be `order_id + "|" + payment_id`, in this order, HMAC-SHA256, **hex** | Use `PaymentSignatures` |
| `400 Invalid webhook signature` | Wrong webhook secret, the JSON was changed or re-formatted, or a different line ending | Sign the **exact raw text**. Check `busgo.razorpay.webhook-secret` |
| The webhook does nothing | The event is not `payment.captured`, the order id is unknown, or the amount is different | Look at the console (`ignored` / `unknown order` / `amount does not match`) |
| `MultipleBagFetchException` | `payments` is a `List` next to `bookedSeats` | Keep `payments` a `Set` |
| `LazyInitializationException` on `booking.getPayments()` | Read outside a transaction | Map inside the `@Transactional` service |
| `Lock wait timeout exceeded` | A transaction holds the row lock too long | Keep transactions short. Do not wait for users inside a transaction |
| `Deadlock found when trying to get lock` | Two methods lock rows in a different order | Always lock **payment, then booking** |
| `ArithmeticException: Non-terminating decimal expansion` | `BigDecimal.divide` without a scale | `divide(x, 2, RoundingMode.HALF_UP)` |
| `assertThat(a).isEqualTo(b)` fails for `2.0` and `2.00` | `BigDecimal.equals` compares the scale | `isEqualByComparingTo` |
| Seats stay blocked after a cancel | The passenger list was not cleared, or `orphanRemoval` is missing | `booking.getBookedSeats().clear()` and `orphanRemoval = true` |
| Webhook controller gets 401 or 403 | The webhook URL is not public in `SecurityConfig` | Add the `permitAll()` rule for `POST /api/payments/razorpay/webhook` |
| `Required request body is missing` on the webhook | The request had no body | The webhook always has a JSON body |
| `No qualifying bean of type PaymentGateway` | `busgo.payment.provider` has another value than `razorpay` or `fake` | Check the property (in tests: `fake`) |
| `UnnecessaryStubbingException` in the new tests | A stub that the code does not use (for example the lock order changed) | Remove it, or check the order of the service's steps |
| Tests do not compile: `confirmBooking` | The method was removed | Delete the five confirm tests (6.8) |
| `?` instead of `₹` | Source encoding | We write `Rs.` in Java. Set **Window → Preferences → General → Workspace → Text file encoding: UTF-8** |

---

## 10. Recap

- The journey is complete: **search → hold → pay with Razorpay → ticket → cancel (refund) → history**. The temporary **confirm** is gone: **only a captured payment confirms a booking.**
- A **real gateway** works with an **order**: the **server** creates it (and decides the amount), the **browser** pays in Razorpay's own window (card data never reaches us), and the server **verifies**.
- **Verify = signature + ask the gateway.** The signature is **HMAC-SHA256(order_id|payment_id, key secret)**, compared in **constant time**. Never trust what the browser sends.
- A **webhook** is a call from the gateway to our server. It covers closed tabs and lost networks. **Verify the signature of the raw body first**, then parse. Make it **idempotent**, and always check **our own data** (order, amount).
- **Idempotency:** repeating a verify or a webhook must change nothing. We check the payment status after taking the lock, and the database has **unique keys** on the order id and the payment id.
- **A payment that arrives too late is refunded automatically** and recorded. Return a result (not an exception) when you must keep the record.
- **External calls** need `RestClient` timeouts, one place for error handling, and a clear HTTP answer for our own client: **502 Bad Gateway**. Secrets stay in `secrets.properties` or environment variables, **never** in Git. Log the mode (`rzp_test_` or `rzp_live_`).
- **Money is `BigDecimal`**; the gateway counts in **paise**. Use `compareTo`, a scale and a rounding mode.
- **Row locks** (`select ... for update`) serialize the writers of one booking. Lock **first**, read **afterwards**, and always in the **same order**.
- **Cancellation policy** is one small class with configuration (24 h = 100%, 6 h = 50%, else 0%), measured in whole minutes with `>=`, tested at **every boundary**, with a **preview** before the customer decides. The refund is a **real gateway refund**, and a failed refund **rolls everything back**.
- **History** has scopes (`upcoming`, `past`, `cancelled`) and the ticket has a **receipt**.
- A **fake gateway** with the **same signature code** lets all tests run without the internet.

---

## 11. Interview Questions

1. Why must a card number never reach our own server? Where does it go instead?
2. Explain the Razorpay flow: order, checkout, verify, webhook, refund. Who calls whom?
3. Why does the **server** create the order and decide the amount?
4. What is an HMAC? What is signed in a Razorpay checkout, and with which key?
5. Why do we compare signatures in constant time?
6. Why is verifying the signature **not enough**? What else do we check with the gateway?
7. What is a webhook? Why do we need it if the browser already tells us about the payment?
8. Why must a webhook signature be checked over the **raw** body?
9. What does "idempotent" mean? Where is BusGo's payment flow idempotent, and what makes it so?
10. What happens if the customer pays after the seat hold ended? Why do we return a result instead of throwing an exception?
11. Why is `double` wrong for money? What is `BigDecimal`, and why `compareTo` and not `equals`?
12. Why does Razorpay want the amount in paise?
13. What is a pessimistic lock? What is lock order, and how can a wrong order cause a deadlock?
14. Why do we use a `RestClient` timeout? Why is a gateway failure answered with 502?
15. How do we keep the API keys out of the code and out of Git? What is the difference between test keys and live keys?
16. How is the refund percent calculated? Why do we count whole minutes and use `>=`?
17. What happens when the refund fails during a cancellation, and why?
18. Why can the automated tests run without Razorpay and without the internet?

---

## 12. Homework

1. **A cancellation fee.** Keep Rs. 50 (or 5%, whichever is more) of the refund when the customer cancels with a 50% or 100% refund. Put the numbers in `application.properties`, change `CancellationPolicy`, and update `CancellationPolicyTest` and the integration tests.
2. **More webhook events.** Handle `payment.failed` (write a line in a new table `payment_events`) and `refund.processed` (store the final refund status). Add **replay protection**: Razorpay sends an event id in the header `X-Razorpay-Event-Id`; ignore an id that you have already seen.
3. **Payment history of a booking.** Add `GET /api/bookings/{pnr}/payments` (owner or admin) that lists all orders and their statuses.
4. **Reconciliation job.** Write a `@Scheduled` job (Day 16) that finds `CREATED` payments older than 30 minutes and asks Razorpay (`GET /v1/orders/{id}/payments`) whether they were paid after all. This is what companies do when a webhook is lost.
5. **The gateway call outside the lock.** Today we call Razorpay while holding a database lock. Describe (or build) a design where the lock is released during the call (a status `PROCESSING`), and say what new problems appear (a crash between the steps).
6. **A refund that is retried.** If Razorpay is down during a cancellation, cancel the booking anyway, mark the payment `REFUND_PENDING`, and let a `@Scheduled` job retry the refund every few minutes. Compare this with today's "roll everything back" design.
7. **Keep the passenger history.** Cancelling deletes the passenger rows (to free the seats). Copy them into a table `cancelled_passengers` first and show them on the cancelled ticket.
8. **Paging for the history.** Return a `PageResponse` for `GET /api/bookings/my` (Day 8) and add "Load more" to `my-bookings.html`.
9. **Go-live checklist (research).** Write down what must change to take real money: Live Mode and KYC, `rzp_live_` keys from environment variables of the server, HTTPS everywhere, a public webhook URL with its own secret, a new `busgo.cors.allowed-origins`, rotating the keys, and monitoring of `busgo.payments`. Which of these can you already see in BusGo's code?
10. **Challenge (two threads).** Write an integration test **without** `@Transactional` that sends two `payment-verify` requests for the same order at the same moment (an `ExecutorService` and a `CountDownLatch`). Check that exactly one payment row becomes `SUCCESS`, and that the booking is confirmed once. (Clean the tables in `@AfterEach`.)
11. **Challenge (HMAC by hand).** Compute a Razorpay-style signature in the browser console with the Web Crypto API (`crypto.subtle`) for a test secret, and compare it with the Java result. Then explain why you must **never** do this in the browser with the real Key Secret.
