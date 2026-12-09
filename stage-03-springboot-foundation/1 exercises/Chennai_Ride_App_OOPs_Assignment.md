---
title: Chennai Ride App
subtitle: OOPs Assignment — design and build a bike, auto and cab ride-hailing system in core Java
author: Dineshkumar
role: Subject Matter Expert, T.I.M.E.
eyebrow: OOPs Assignment
footer: T.I.M.E. — OOPs Assignment
---

# Unit 1: Problem Statement

## 1.1 Background

A start-up wants to launch a ride-hailing app for **Chennai**. Customers book a **Bike**, an **Auto** or a **Cab** from one place in the city to another (Egmore → Tambaram, T. Nagar → Chennai Airport …). The nearest free **Captain** (driver) with the right vehicle accepts the ride, drives to the pickup, verifies an **OTP**, completes the trip and collects the fare by **UPI, Cash or Wallet**.

Before the real mobile app is built, the company needs the **core business engine** written in plain Java. Your job is to design and build that engine using **Object-Oriented Programming**.

> **Note:** There is no database, no web server and no framework in this assignment. Everything lives in memory and is driven from a `main()` method (and optionally a console menu).

## 1.2 What You Will Build

A console application, `ChennaiRideApp`, that simulates **one working day** in the city:

1. Register customers and captains (with their vehicles).
2. Show fare estimates for every vehicle type for a trip.
3. Book a ride, find the nearest eligible captain and assign them.
4. Move the ride through its life: captain arrives → OTP check → trip → drop.
5. Generate an itemised **fare receipt** (distance, time, surge, night charge, GST, coupon).
6. Collect payment, handle failures, cancellations and no-shows.
7. Rate both sides and print an end-of-day **earnings report** that balances to the paisa.

## 1.3 Learning Outcomes

Every OOPs concept below **must** appear in your solution at the place shown.

| OOPs Concept | Where it must appear |
|---|---|
| Encapsulation | `private` fields everywhere; **no `setStatus()`** on `Ride` — status changes only through methods like `start()`, `cancel()` |
| Abstraction (abstract class) | `User`, `Vehicle`, `Cab` are `abstract` |
| Abstraction (interface) | `Payable`, `Notifier` |
| Hierarchical inheritance | `User → Customer / Captain`, `Vehicle → Bike / Auto / Cab` |
| Multilevel inheritance | `Vehicle → Cab → CabEconomy / CabPremium` |
| Runtime polymorphism | One `calculateBaseFare()` in `Vehicle` that calls overridden rate methods |
| Dynamic dispatch | `PaymentService` calls `payable.pay(amount)` without knowing the class |
| Method overloading | Overloaded constructors (`this(...)` chaining) and overloaded `bookRide(...)` |
| Composition | `Captain` **has-a** `Vehicle` (final, set once) |
| Aggregation | `Ride` **refers to** a `Customer` and a `Captain` |
| Immutability / value object | `Money`, `Location`, `FareReceipt` |
| Enums with fields & methods | `VehicleType`, `RideStatus`, `CaptainStatus`, `PaymentMethod`, `CancellationReason` |
| `static` members | ID counters, platform constants (`GST_PERCENT`, `COMMISSION_PERCENT`) |
| `final` keyword | `final` classes (`Bike`, `Money`), `final` methods, `final` fields |
| `equals()` / `hashCode()` / `toString()` | Entity equality by id (`User`, `Ride`), value equality (`Money`, `Location`) |
| Custom exceptions | A checked `RideHailingException` hierarchy for business failures |

## 1.4 Ground Rules

- **Java 17**, JDK only. No external libraries, no Spring, no database.
- Use `BigDecimal` (inside your `Money` class) for every rupee amount — **never `double` for money**.
- Use `java.time.LocalDateTime` for time, driven by a **simulated clock** (not the system clock), so every run prints the same output.
- Any randomness (OTP, UPI reference) must come from a **seeded** `java.util.Random`.
- Follow the package structure in section 4.1.

> ⚠️ This is an individual assignment. Copying code from a classmate or from the reference solution scores zero for both parties.

# Unit 2: Domain Model

## 2.1 Value Objects: `Money` and `Location`

### `Money`

An amount of Indian Rupees. **Immutable**, always 2 decimals, rounded `HALF_UP`, never negative.

| Member | Purpose |
|---|---|
| `Money.of(long)`, `Money.of(String)`, `Money.of(BigDecimal)` | Overloaded static factories (constructor is `private`) |
| `Money.ZERO` | Shared constant |
| `plus`, `minus`, `times(double)`, `percent(int)` | Return a **new** `Money` |
| `isGreaterThan`, `isLessThan`, `max`, `min`, `isZero` | Comparisons |
| `equals` / `hashCode` | By value: `₹20.00` equals `₹20.00` |
| `toString()` | `₹1,234.50` |

> ⚠️ A negative result (e.g. `Money.of(10).minus(Money.of(20))`) must throw `IllegalArgumentException` — money never “disappears”.

### `Location`

A named point (`name`, `latitude`, `longitude`). Immutable. Two locations are equal when their **coordinates** match (the name is only a label).

- `distanceTo(Location other)` — straight-line km using the **haversine formula** (Earth radius 6371 km).
- `isWithinKm(...)`, `isWithinMeters(...)`
- `pointTowards(Location dest, double fraction, String name)` — a point part of the way (used for *end early* and *change destination*).

Create a `ChennaiPlaces` class holding `public static final Location` constants such as `EGMORE`, `T_NAGAR`, `CHENNAI_CENTRAL`, `KOYAMBEDU`, `CHENNAI_AIRPORT`, `TAMBARAM`, `CHROMEPET`, `PERUNGUDI`, `SHOLINGANALLUR` (use real coordinates).

### `ServiceArea`

The city the app serves. Chennai Metro = latitude `12.80 – 13.20`, longitude `80.00 – 80.32`.

| Rule | Detail |
|---|---|
| Inside the area | Pickup and drop must both be inside, else `OutOfServiceAreaException` |
| Hotspots (1.5 km radius) | Chennai Central, Koyambedu, Chennai Airport |
| Congested zones (3 km radius) | T. Nagar, Koyambedu, Perungudi, Sholinganallur |
| Peak hours | 8:00–11:00 AM and 5:00–9:00 PM |

## 2.2 Users

```text
            «abstract» User
           /               \
     Customer             Captain ──has-a──▶ Vehicle
```

### `User` (abstract)

- Fields: `id`, `name`, `phone`, `location`, rating count and total — all `private`.
- Phone must match `+91 98401 23456` format; name cannot be blank.
- `abstract String getRole()`
- `protected final void moveTo(Location)` — only subclasses can move a user.
- `receiveRating(int stars)` (1–5), `getAverageRating()`.
- `equals` / `hashCode` by **id** (mark them `final`).

### `Customer extends User`

| Member | Rule |
|---|---|
| id | Auto-generated `CUS-1001`, `CUS-1002` … (static counter) |
| `upiId` | Must contain `@` (e.g. `arun@okhdfcbank`) |
| `walletBalance` | `topUpWallet(Money)` — positive and at most ₹10,000 per top-up |
| `debitWallet(Money)` | All or nothing; throws `InsufficientWalletBalanceException` |
| `rideHistory` | Returned as an **unmodifiable** list |
| `outstandingFees` | Unpaid cancellation / no-show fees added to the **next** ride |
| `usedCoupons` | A `Set<String>`: a coupon can be used once per customer |

### `Captain extends User`

| Member | Rule |
|---|---|
| id | Auto-generated `CAP-2001`, `CAP-2002` … |
| `vehicle` | `final`, required (composition) |
| `status` | `CaptainStatus`: starts at `KYC_PENDING` |
| `maxPreferredTripKm` | Captain declines offers longer than this (default 60 km) |
| `duesOwed` | Platform’s share of cash collected; **blocked for cash rides above ₹500** |
| Flagged | Average rating below 4.0 after at least 5 ratings |
| Acceptance rate | `offersAccepted × 100 / offersReceived` |

Provide **three overloaded constructors** chained with `this(...)`: a simple one, one with a preferred trip length, and one for an existing captain who brings past ratings and opening dues.

`CaptainStatus` enum: `KYC_PENDING → OFFLINE → AVAILABLE ⇄ ON_RIDE`, with a method `canReceiveOffers()` (true only for `AVAILABLE`).

| Captain method | Allowed when | Otherwise |
|---|---|---|
| `verifyKyc()` | `KYC_PENDING` | `IllegalStateException` |
| `goOnline(Location, time)` | `OFFLINE` | `CaptainNotEligibleException` |
| `goOffline()` | Not on a ride | `CaptainBusyException` |
| `acceptRide(rideId, time)` | `AVAILABLE` | `CaptainBusyException` |
| `reachPickup(Location)` / `finishRide(Location, time)` | `ON_RIDE` | `IllegalStateException` |

## 2.3 Vehicles

```text
                 «abstract» Vehicle
               /        |          \
         Bike         Auto      «abstract» Cab
        (final)      (final)      /          \
                          CabEconomy     CabPremium
                           (final)         (final)
```

### `Vehicle` (abstract)

- `private final` fields: `registrationNumber`, `model`, `colour`.
- The number plate must match the Tamil Nadu format `TN-09-AB-1234` (regex `TN-\d{2}-[A-Z]{1,2}-\d{4}`).
- Two constructors: `(reg, model)` defaults colour to `"White"` via `this(...)`.
- **Abstract methods:** `getType()`, `baseFare()`, `perKmRate()`, `perMinuteRate()`, `minimumFare()`, `seatCapacity()`, `averageSpeedKmph()`, `peakSpeedKmph()`.
- **One concrete, `final` method** — the heart of polymorphism:

```java
public final Money calculateBaseFare(double distanceKm, long minutes) {
    // baseFare + perKmRate × km + perMinuteRate × minutes, but never below minimumFare
}
```

- `travelMinutes(km, peakHour, congestedZone)` — use peak speed in peak hours; in a congested zone during peak, speed drops to **60%** of the peak speed. Round up; minimum 1 minute.
- `equals` / `hashCode` by registration number.

### Rate Card

| Vehicle | Base | Per km | Per min | Minimum | Seats | Avg / Peak km/h |
|---|---|---|---|---|---|---|
| `Bike` | ₹15 | ₹5 | ₹0.50 | ₹25 | 1 | 35 / 28 |
| `Auto` | ₹25 | ₹11 | ₹1 | ₹35 | 3 | 30 / 22 |
| `CabEconomy` | ₹50 | ₹14 | ₹1.50 | ₹80 | 4 | 40 / 32 |
| `CabPremium` | ₹80 | ₹20 | ₹2 | ₹150 | 6 | 42 / 32 |

`Cab` (abstract) implements the shared speeds (40 / 32), adds `abstract int luggageCapacity()` (Economy 2, Premium 4) and `hasAirConditioning()` = `true`. `CabPremium` **overrides** the average speed to 42. `Cab.toString()` must reuse `super.toString()`.

### `VehicleType` enum

| Constant | Display name | Seats | Late-cancel fee | No-show fee |
|---|---|---|---|---|
| `BIKE` | Bike | 1 | ₹20 | ₹25 |
| `AUTO` | Auto | 3 | ₹30 | ₹30 |
| `CAB_ECONOMY` | Cab Economy | 4 | ₹30 | ₹40 |
| `CAB_PREMIUM` | Cab Premium | 6 | ₹30 | ₹50 |

Add a method `canCarry(int passengers)`.

## 2.4 Ride and its Life Cycle

### `RideStatus` enum

```text
REQUESTED ─▶ CAPTAIN_ASSIGNED ─▶ CAPTAIN_ARRIVED ─▶ IN_PROGRESS ─┬─▶ COMPLETED
    │               │                   │                        └─▶ PAYMENT_PENDING ─▶ COMPLETED
    └───────────────┴───────────────────┴──▶ CANCELLED
```

Each constant has a `label` and an `active` flag (`REQUESTED` to `IN_PROGRESS` are active). Add `canBeCancelled()`.

### `Ride`

- id `RIDE-5001`, `RIDE-5002` … ; a 4-digit OTP; the surge multiplier **locked at booking**; the fare estimate.
- Holds the `RideRequest` (customer, pickup, drop, vehicle type, passengers, payment method, coupon, requested time).
- **No setters.** Each transition is a method that first checks the current status and throws `InvalidRideStatusException` for an illegal move:

| Method | From status | To status | Extra rule |
|---|---|---|---|
| `assignCaptain(captain, at, eta)` | `REQUESTED` | `CAPTAIN_ASSIGNED` | Captain’s vehicle type must match |
| `markArrived(at)` | `CAPTAIN_ASSIGNED` | `CAPTAIN_ARRIVED` | Not before the ETA; captain within 100 m of pickup |
| `revealOtpTo(customer)` | any | — | Only the ride’s own customer may see the OTP |
| `start(otp, at, minutes)` | `CAPTAIN_ARRIVED` | `IN_PROGRESS` | 3 wrong OTPs → auto-cancel (`OTP_FAILED`, no fee) |
| `changeDestination(newDrop, at, min)` | `IN_PROGRESS` | `IN_PROGRESS` | Allowed **once** per ride |
| `endEarly(at)` | `IN_PROGRESS` | `IN_PROGRESS` | Current position becomes the drop |
| `reachDestination(at)` | `IN_PROGRESS` | `IN_PROGRESS` | Not before the expected drop time |
| `complete(method, at)` | `IN_PROGRESS` / `PAYMENT_PENDING` | `COMPLETED` | Needs a receipt; can never succeed twice |
| `markPaymentPending(...)` | `IN_PROGRESS` / `PAYMENT_PENDING` | `PAYMENT_PENDING` | — |
| `cancel(reason, party, fee, at)` | `REQUESTED` / `ASSIGNED` / `ARRIVED` | `CANCELLED` | `IN_PROGRESS` rides cannot be cancelled |

- Keep a **timeline** (`List<TimelineEntry>` of time, status, note) and print it with `timelineAsText()`.
- `actualDistanceKm()` = sum of the legs travelled (pickup → change point → drop). The captain’s drive to the pickup is **never billed**.

### `CancellationReason` enum (with a nested `Party` enum)

| Reason | Who may use it |
|---|---|
| `CUSTOMER_CHANGED_PLANS` | `CUSTOMER` |
| `CUSTOMER_NO_SHOW` | `CAPTAIN` |
| `OTP_FAILED` | `SYSTEM` |
| `NO_CAPTAIN_AVAILABLE` | `SYSTEM` |

## 2.5 Payments

```java
public interface Payable {
    PaymentStatus pay(Money amount) throws RideHailingException;
    PaymentMethod method();
    PaymentStatus status();
    String resultMessage();
}
```

| Class | Behaviour |
|---|---|
| `UpiPayment` | Fails when the customer’s bank is in an outage window; on success prints a 12-digit UPI reference from a seeded `Random` |
| `CashPayment` | Always succeeds; collected by the captain |
| `WalletPayment` | Debits the customer’s wallet; **narrows** the exception to `InsufficientWalletBalanceException` |

> 💡 An overriding method may declare **fewer** checked exceptions than the interface. Show this in `WalletPayment`, `UpiPayment` and `CashPayment`.

Each payment object may be used **once** (a second `pay()` throws `IllegalStateException`). Enums: `PaymentMethod { UPI, CASH, WALLET }`, `PaymentStatus { NOT_ATTEMPTED, SUCCESS, FAILED }`.

## 2.6 Notifications

```java
public interface Notifier {
    void notify(User recipient, RideEvent event, String message);
    default boolean handles(RideEvent event) { return true; }
}
```

- `PushNotifier` — handles every event.
- `SmsNotifier` — overrides `handles()` to send only **important** events (`CAPTAIN_ASSIGNED`, `RIDE_COMPLETED`, `PAYMENT_SUCCESS`, `PAYMENT_FAILED`, `RIDE_CANCELLED`).
- `RideService` holds a `List<Notifier>` and never checks which kind it is.
- `NotificationLog` stores every message so it can be printed per user.

## 2.7 Exceptions

```text
Exception
 └── RideHailingException            (checked — a business outcome the caller must handle)
      ├── InvalidBookingException
      ├── OutOfServiceAreaException
      ├── ActiveRideExistsException
      ├── PaymentPendingException
      ├── NoCaptainAvailableException
      ├── CaptainNotEligibleException
      ├── CaptainBusyException
      ├── InvalidRideStatusException
      ├── InvalidOtpException              (carries attemptsLeft)
      └── InsufficientWalletBalanceException (carries balance and required)
```

> **Note:** Programming mistakes (negative money, null location, malformed number plate) are **not** business outcomes. Throw the JDK’s unchecked `IllegalArgumentException` / `IllegalStateException` for those. Explain this choice in your README.

## Summary

| Group | Classes |
|---|---|
| Common | `Money`, `Location`, `ServiceArea`, `ChennaiPlaces` |
| Users | `User`, `Customer`, `Captain`, `CaptainStatus` |
| Vehicles | `Vehicle`, `Bike`, `Auto`, `Cab`, `CabEconomy`, `CabPremium`, `VehicleType` |
| Ride | `Ride`, `RideRequest`, `RideStatus`, `FareEstimate`, `FareReceipt`, `OutstandingFee`, `CancellationReason`, `TimelineEntry` |
| Payment | `Payable`, `UpiPayment`, `CashPayment`, `WalletPayment`, `PaymentMethod`, `PaymentStatus` |
| Notification | `Notifier`, `PushNotifier`, `SmsNotifier`, `NotificationLog`, `RideEvent` |

# Unit 3: Business Rules

## 3.1 Booking Rules

`RideService.bookRide(...)` must reject a booking with the right exception when:

| # | Condition | Exception |
|---|---|---|
| 1 | Pickup or drop outside Chennai Metro | `OutOfServiceAreaException` |
| 2 | Trip shorter than 0.5 km or longer than 60 km | `InvalidBookingException` |
| 3 | Customer already has an active ride | `ActiveRideExistsException` |
| 4 | Customer has a ride in `PAYMENT_PENDING` | `PaymentPendingException` |
| 5 | Passengers exceed the vehicle’s seats | `InvalidBookingException` |
| 6 | Pickup more than 1 km from the customer’s current location | `InvalidBookingException` |
| 7 | Unknown coupon, or coupon already used by this customer | `InvalidBookingException` |

Overload `bookRide`: without a payment method it defaults to **Cash**; another version accepts a payment method; a third also accepts a coupon code.

## 3.2 Matching a Captain

A captain is **eligible** only if **all** are true:

1. KYC verified, online and `AVAILABLE` (not already holding an offer).
2. Free since before “now” (a captain is never free before their last drop time).
3. Drives the **same vehicle type** as requested.
4. Within **7.5 km** of the pickup.
5. Not blocked for cash (dues > ₹500) — only checked on **cash** rides.
6. Has not already rejected or cancelled **this** ride.

`MatchingService.dispatch(ride)` offers the ride to eligible captains **nearest first** (ties broken by id). A captain rejects if the trip is longer than their `maxPreferredTripKm`. After **3 rejections**, or when nobody is left, throw `NoCaptainAvailableException` and cancel the ride as `NO_CAPTAIN_AVAILABLE`.

Also write `ineligibilityReason(...)` that returns `null` for an eligible captain or a readable reason (`"offline"`, `"too far (9.2 km at Guindy)"`, `"blocked for cash rides (owes ₹540.00)"`…).

## 3.3 Fare Rules

### Surge (locked when the customer books)

```text
surge = 1.0
if peak hour:            surge += 0.1
   and pickup is hotspot: surge += 0.3
demand = open requests near pickup + 1
supply = free captains of that type near pickup
if supply == 0:          surge += 0.5
else if demand > supply: surge += 0.25 × (demand − supply) / supply
round to 1 decimal (HALF_UP), cap at 2.0
```

### Final Receipt (built on the **actual** distance and time)

| Line | Rule |
|---|---|
| Fare before surge | `base + perKm × km + perMin × minutes`, topped up to the minimum fare |
| Waiting charge | First 3 minutes at pickup free, then ₹1 per minute |
| Surge charge | `fareBeforeSurge × (surge − 1)` |
| Night charge | 20% of `(fareBeforeSurge + surge)` when the trip **starts** between 11 PM and 5 AM |
| Trip fare | Fare + waiting + surge + night |
| Coupon `FIRSTRIDE` | ₹50 off, only if trip fare ≥ ₹100, and never below the vehicle’s minimum fare |
| Previous fees | Unpaid cancellation / no-show fees from earlier rides |
| GST | 5% of `(trip fare − coupon + previous fees)` |
| **Total** | Subtotal + GST |

`FareReceipt` must be **immutable** and calculate its own subtotal, GST and total from the line items, so the numbers can never disagree.

#### Worked Example 1: Day ride, Cab Economy, 10 km, 25 min, no surge

| Item | Amount |
|---|---|
| Base fare | ₹50.00 |
| Distance 10 km × ₹14 | ₹140.00 |
| Time 25 min × ₹1.50 | ₹37.50 |
| Subtotal | ₹227.50 |
| GST 5% | ₹11.38 |
| **Total** | **₹238.88** |

#### Worked Example 2: Night Auto, 8 km, 20 min, surge 1.2, waited 6 min, `FIRSTRIDE`, ₹25 old no-show fee

| Item | Amount |
|---|---|
| ₹25 + 8 × ₹11 + 20 × ₹1 | ₹133.00 |
| Waiting (6 − 3) × ₹1 | ₹3.00 |
| Surge ₹133 × 0.2 | ₹26.60 |
| Night 20% × (₹133 + ₹26.60) | ₹31.92 |
| Trip fare | ₹194.52 |
| Coupon `FIRSTRIDE` | − ₹50.00 |
| Previous no-show fee | ₹25.00 |
| Subtotal | ₹169.52 |
| GST 5% | ₹8.48 |
| **Total** | **₹178.00** |

> ✅ Your program must reproduce both examples exactly. Put them in your test class.

## 3.4 During the Trip

- **Travel time** comes from the vehicle’s speed (peak / congestion aware). A captain cannot arrive, nor a trip end, before that time — `"No teleporting"`.
- **OTP**: the captain enters the OTP the customer reads out. 3 wrong attempts cancel the ride automatically with no fee.
- **Change destination**: once per ride, from the vehicle’s current position. The fare follows the actual route.
- **End early**: the current position becomes the drop; the customer pays only for what was travelled.

## 3.5 Cancellations and No-Shows

| Situation | Fee to customer |
|---|---|
| Customer cancels while searching (`REQUESTED`) | Free |
| Customer cancels within **2 minutes** of a captain being assigned | Free |
| Customer cancels after 2 minutes, or after the captain arrived | Vehicle’s late-cancel fee |
| Captain waited **5+ minutes** at pickup and customer did not come | Vehicle’s no-show fee |
| Captain cancels after accepting | Free — ride goes back to matching, that captain is excluded |
| 3 wrong OTPs | Free (system cancel) |

A fee is **not** charged immediately. It is stored as an `OutstandingFee` on the customer and added to their **next** paid ride. The money goes to the captain who lost their time — not to the captain of the next ride.

## 3.6 Payment and Earnings

- Success → ride `COMPLETED`; failure (UPI outage, low wallet) → `PAYMENT_PENDING`. The customer can **retry** with any method. A pending customer cannot book again.
- A completed ride can never be paid twice.
- **Commission:** the platform keeps **20%** of each ride amount and of each previous fee. GST goes to the government.
- **Cash:** the captain keeps the cash and now **owes** the platform everything that is not theirs (commission + GST + fees belonging to other captains). Above ₹500 owed, they are blocked from cash rides until they call `settleDues()`.
- `EarningsService` keeps a per-captain, per-day record (use a **static nested class** `DayEarnings`) and an `isBalanced()` check:

```text
paid by customers  =  captain earnings + commission + GST
paid by customers  =  cash collected + digital collected
```

#### Worked Example 3: Splitting Example 2 (paid in cash)

| Who | Amount |
|---|---|
| Ride captain — ₹144.52 − 20% | ₹115.62 |
| Platform commission on ride | ₹28.90 |
| No-show captain — ₹25 − 20% | ₹20.00 |
| Platform commission on fee | ₹5.00 |
| GST | ₹8.48 |
| **Total** | **₹178.00** |

The ride captain collected ₹178.00 in cash and keeps ₹115.62, so **₹62.38** is added to their dues.

## 3.7 Ratings

- Only a `COMPLETED` ride can be rated, **once per side**, 1–5 stars.
- `RatingService.leaderboard()` — captains sorted by average (high to low), then by number of ratings. Use an explicit `Comparator`.
- `flaggedCaptains()` — average below 4.0 with at least 5 ratings.

## Summary

| Rule | Value |
|---|---|
| Match radius | 7.5 km, max 3 rejections |
| Free cancellation window | 2 minutes after assignment |
| No-show wait | 5 minutes |
| Free waiting | 3 minutes, then ₹1/min |
| Night charge | 20%, 11 PM – 5 AM |
| GST / Commission | 5% / 20% |
| Max surge | 2.0x |
| Cash dues limit | ₹500 |

# Unit 4: Tasks and Deliverables

## 4.1 Package Structure

```text
chennai-ride-app/
├── build.sh / build.bat          compile with javac --release 17 and run
├── README.md                     how to run + design decisions
└── src/com/ridehailing/
    ├── app/            ChennaiRideApp (main), ChennaiWorld (seed data)
    ├── model/common/   Money, Location, ServiceArea, ChennaiPlaces
    ├── model/user/     User, Customer, Captain, CaptainStatus
    ├── model/vehicle/  Vehicle, Bike, Auto, Cab, CabEconomy, CabPremium, VehicleType
    ├── model/ride/     Ride, RideRequest, RideStatus, FareEstimate, FareReceipt, ...
    ├── model/payment/  Payable, UpiPayment, CashPayment, WalletPayment, ...
    ├── notification/   Notifier, PushNotifier, SmsNotifier, NotificationLog, RideEvent
    ├── service/        RideService, MatchingService, FareService, PaymentService,
    │                   EarningsService, RatingService, CaptainService, CustomerService
    ├── time/           SimulatedClock
    ├── exception/      RideHailingException and its subclasses
    └── check/          SelfCheck (your test runner)
```

## 4.2 Milestones

| # | Milestone | What to deliver |
|---|---|---|
| M1 | Value objects | `Money`, `Location`, `ServiceArea`, `ChennaiPlaces` + checks for rounding, negative money, distance |
| M2 | Vehicles | Full vehicle hierarchy, `VehicleType`, `calculateBaseFare()`, `travelMinutes()` |
| M3 | Users | `User`, `Customer`, `Captain` with wallet, KYC, online/offline, dues |
| M4 | Ride state machine | `Ride`, `RideStatus`, `CancellationReason`, timeline, OTP |
| M5 | Fare | `FareService` surge, estimates and `FareReceipt` — Worked Examples 1 and 2 must match |
| M6 | Matching | `CaptainService`, `MatchingService` with all six eligibility rules |
| M7 | Payments | `Payable` + 3 implementations, `PaymentService`, retry, UPI outage |
| M8 | Orchestration | `RideService` (book → assign → arrive → start → complete → pay), cancellations, notifiers |
| M9 | Earnings & ratings | `EarningsService` (balanced books), `RatingService` |
| M10 | Simulated day | `ChennaiRideApp.main()` running the scenario in 4.3 |

## 4.3 The Simulated Day (`main` method)

Seed at least **4 customers** and **8 captains** (2 per vehicle type, spread across the city, one with KYC pending, one with high cash dues, one who only takes short trips). Use a `SimulatedClock` starting at **8:30 AM**. Then run and print:

1. **Fare estimates** for Egmore → Tambaram at 9:10 AM for all four vehicle types (show surge and ETA).
2. **Happy path:** a Cab Economy ride Egmore → Tambaram paid by Wallet. Print the offer log, timeline and receipt.
3. **Rejections:** a long trip that the nearest captain rejects (preferred trip length) and the next one accepts.
4. **Late cancellation:** customer cancels 4 minutes after assignment; the fee appears on their next ride.
5. **No-show:** captain waits 5 minutes and cancels; show the fee carried forward.
6. **Wrong OTP** twice, then the right one; then a separate ride with 3 wrong OTPs (auto-cancelled).
7. **Change destination** mid-trip and **end early** on another ride.
8. **UPI failure** during a bank outage → `PAYMENT_PENDING` → booking refused → retry with Cash succeeds.
9. **Cash dues:** a captain crosses ₹500 dues and is skipped for the next cash ride.
10. **Night ride** at 11:30 PM with the `FIRSTRIDE` coupon.
11. **Ratings** for every completed ride, the leaderboard and flagged captains.
12. **End-of-day report:** per-captain earnings, platform totals and `Books balanced: YES`.

> 💡 Every business failure must be **caught and printed** as a friendly message — the program must never crash with a stack trace.

## 4.4 Self-Check (Test Cases)

Write a `SelfCheck` class with a tiny `check(String name, boolean condition)` helper that prints `PASS` / `FAIL` and a final count. At least **25 checks**, including:

| # | Check | Expected |
|---|---|---|
| 1 | `Money.of("10.005")` | `₹10.01` |
| 2 | `Money.of(10).minus(Money.of(20))` | `IllegalArgumentException` |
| 3 | `new Bike("KA-01-AB-1234", "Splendor")` | `IllegalArgumentException` (not a TN plate) |
| 4 | Bike, 1 km, 3 min | Minimum fare ₹25.00 |
| 5 | Worked Example 1 | Total ₹238.88 |
| 6 | Worked Example 2 | Total ₹178.00 |
| 7 | Surge: peak, hotspot, 4 open requests, 2 free captains | `1.8` |
| 8 | Surge with 0 free captains at 3 PM | `1.5` |
| 9 | Booking with an active ride | `ActiveRideExistsException` |
| 10 | 4 passengers on an Auto | `InvalidBookingException` |
| 11 | Calling `start()` while `CAPTAIN_ASSIGNED` | `InvalidRideStatusException` |
| 12 | Cancelling an `IN_PROGRESS` ride | `InvalidRideStatusException` |
| 13 | Third wrong OTP | Ride `CANCELLED` with `OTP_FAILED`, fee ₹0 |
| 14 | Changing destination twice | Second call throws |
| 15 | Customer cancels within 2 min | Fee ₹0 |
| 16 | Wallet ₹50, fare ₹238.88 | `InsufficientWalletBalanceException`, balance still ₹50 |
| 17 | Paying a `COMPLETED` ride again | `InvalidRideStatusException` |
| 18 | Captain with ₹540 dues on a cash ride | Not eligible |
| 19 | Captain on a ride calls `goOffline()` | `CaptainBusyException` |
| 20 | Rating a cancelled ride | `InvalidRideStatusException` |
| 21 | `SmsNotifier.handles(RIDE_STARTED)` | `false` |
| 22 | Another customer asks for the OTP | `IllegalArgumentException` |
| 23 | `getRideHistory().add(...)` | `UnsupportedOperationException` |
| 24 | Two `Money.of(20)` objects | `equals` is `true` |
| 25 | End of the day | `EarningsService.isBalanced()` is `true` |

## 4.5 Bonus (Optional, +10 marks)

- **Interactive console menu:** Customer app, Captain app (accept / reject offers manually), Operations dashboard and a Clock menu — all using the same services.
- A **`WhatsAppNotifier`** added without changing a single line of `RideService` (prove the open/closed principle).
- A **class diagram** (Mermaid or draw.io) of your final design.

# Unit 5: Submission and Evaluation

## 5.1 What to Submit

1. The complete source folder zipped as `RollNo_ChennaiRideApp.zip` (no `.class` files).
2. `README.md` with: how to compile and run, a list of where each OOPs concept from 1.3 is used (class + method), and the checked vs unchecked exception decision.
3. `output.txt` — the full console output of `main()` and of `SelfCheck`.

> ⚠️ Code that does not compile with `javac --release 17` will be evaluated for design only (maximum 30 marks).

## 5.2 Evaluation Rubric (100 marks)

| Area | Marks | What we look for |
|---|---|---|
| Class design and OOPs concepts | 25 | Every concept in 1.3 used correctly and naturally |
| Encapsulation and state rules | 15 | No setters for status; every illegal transition rejected |
| Fare, surge and receipt | 15 | Worked examples match to the paisa; `BigDecimal` only |
| Matching and cancellations | 10 | All eligibility rules; fees carried to the next ride |
| Payments and earnings | 10 | Polymorphic payments; retry; books balance |
| Exception handling | 10 | Checked hierarchy; friendly messages; no crashes |
| Simulated day output | 10 | All 12 scenarios run and print clearly |
| Code quality and README | 5 | Naming, packages, comments, explanation |

## 5.3 Submission Checklist

| Item | Done? |
|---|---|
| Compiles with `javac --release 17`, no external jars | |
| No `double` used for money anywhere | |
| `Ride` has no `setStatus()` | |
| `Vehicle.calculateBaseFare()` is written once and is `final` | |
| `PaymentService` never uses `instanceof` on a payment | |
| `RideService` never checks which `Notifier` it holds | |
| Worked Examples 1, 2 and 3 reproduced | |
| `SelfCheck` has 25+ checks, all `PASS` | |
| Same output on every run (seeded `Random`, simulated clock) | |
| README explains where each OOPs concept is used | |

## Summary

| Deliverable | Description |
|---|---|
| Source code | Core Java 17 ride-hailing engine in the given package structure |
| `main()` | One simulated day covering the 12 scenarios |
| `SelfCheck` | 25+ automated checks with PASS / FAIL |
| README | Run steps, OOPs concept map, exception design |
