# Movie Ticket Booking Concurrency (Low-Level Design)

> Concurrent theater seat-booking engine using two-phase seat holds (`AVAILABLE -> HELD -> BOOKED`), TTL expiration, and fine-grained locking to prevent double-booking under flash crowds.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, records, enums) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Catalog & Showtimes:** `Theater` -> `Screen` -> `Show` (movie, startTime, `ShowSeat`s with `SeatCategory`: `REGULAR`, `PREMIUM`, `RECLINER`).
2. **Seat Availability:** View real-time seat map for a `Show` (`AVAILABLE`, `HELD`, `BOOKED`).
3. **Two-Phase Seat Hold:** User selects 1..K seats; system atomically transitions all K seats to `HELD` with a `holdTTL` (e.g., 5 minutes) and returns a `Booking` in `PENDING_PAYMENT`.
4. **Confirm or Release:** On payment success before `holdExpiresAt`, transition seats to `BOOKED` and booking to `CONFIRMED`. On cancellation or TTL expiry, release seats back to `AVAILABLE`.

### Non-Functional & Unexpected-Traffic Requirements
1. **Zero Double-Booking:** Two concurrent users selecting overlapping seats (e.g., `{A1, A2}` and `{A2, A3}`) must never both succeed, and must never deadlock.
2. **Automatic Hold Reclamation:** Abandoned checkouts must not lock seats forever; expired holds must be reclaimable lazily *and* via background expiry.
3. **10x / 100x Burst (Blockbuster Opening / Concert Drop):**
   - **Thundering Herd on Popular Show:** 50,000 users clicking the same `Show` at 12:00:00 must not hold a global lock while waiting for payment gateways.
   - **Seat-Map Read Storm:** Serve cached/snapshot seat availability for reads (`getSeatMap`) while reserving locks strictly for short in-memory `holdSeats` / `confirmBooking` mutations.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class BookingService {
        -ShowRepository shows
        -BookingRepository bookings
        -PaymentGateway payment
        -PricingStrategy pricing
        +holdSeats(String userId, String showId, List~String~ seatIds) Booking
        +confirmBooking(String bookingId, String paymentToken) Booking
        +releaseExpiredHolds()
    }
    class Show {
        -String showId
        -Map~String, ShowSeat~ seats
        -ReentrantLock showLock
        +tryHoldSeats(List~String~ seatIds, String userId, Instant expiresAt) boolean
        +confirmSeats(List~String~ seatIds, String userId) boolean
        +releaseSeats(List~String~ seatIds, String userId)
    }
    class ShowSeat {
        -String seatId
        -SeatStatus status
        -String heldByBookingId
        -Instant holdExpiresAt
        -long version
    }
    class Booking {
        -String bookingId
        -String userId
        -String showId
        -List~String~ seatIds
        -BookingStatus status
        -long totalCents
    }
    class PricingStrategy {
        <<interface>>
        +calculateTotal(Show, List~ShowSeat~) long
    }

    BookingService --> Show
    BookingService --> PricingStrategy
    BookingService ..> Booking : manages
    Show *-- ShowSeat
```

*Legend:* `Show` owns per-show concurrency control over its `ShowSeat`s; `BookingService` coordinates pricing, payment, and booking lifecycle without holding locks across external payment calls.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum SeatStatus { AVAILABLE, HELD, BOOKED }
public enum BookingStatus { PENDING_PAYMENT, CONFIRMED, CANCELLED, EXPIRED }

public interface PricingStrategy {
    long calculateTotalCents(Show show, List<ShowSeat> seats);
}

public interface PaymentGateway {
    PaymentResult charge(String bookingId, long amountCents, String paymentToken);
}

public interface SeatLockManager {
    boolean tryHold(Show show, List<String> seatIds, String bookingId, Instant expiresAt);
    void confirm(Show show, List<String> seatIds, String bookingId);
    void release(Show show, List<String> seatIds, String bookingId);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **State** | `SeatStatus` (`AVAILABLE -> HELD -> BOOKED`) & `BookingStatus` | Enforces valid transitions (cannot confirm an `EXPIRED` booking or hold a `BOOKED` seat). |
| **Strategy** | `PricingStrategy` (`BasePricing`, `WeekendSurgePricing`, `PromoPricing`) | Keeps dynamic pricing and tax rules independent of seat-locking logic. |
| **Observer** | `BookingEventPublisher` (`SeatHoldExpired`, `BookingConfirmed`) | Triggers waitlist notifications, email/QR ticket generation, and seat-map cache invalidation asynchronously. |
| **Optimistic / Two-Phase Locking** | `ShowSeat` hold + `version` / `heldByBookingId` | Separates fast in-memory/DB seat reservation from slow external payment I/O. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User
    participant Svc as BookingService
    participant Show as Show
    participant Pay as PaymentGateway

    User->>Svc: holdSeats(userId, showId, [A1, A2])
    Svc->>Show: lock(showId)
    Show->>Show: reclaim expired holds on [A1, A2]
    alt all seats AVAILABLE
        Show->>Show: set HELD + expiresAt (5m)
        Show-->>Svc: true
        Svc-->>User: Booking(PENDING_PAYMENT)
    else any seat HELD/BOOKED
        Show-->>Svc: false
        Svc-->>User: SeatUnavailableException
    end
    Show->>Show: unlock(showId)

    User->>Svc: confirmBooking(bookingId, token)
    Svc->>Pay: charge(bookingId, amount, token)
    Note over Svc,Pay: NO lock held during payment RPC!
    Pay-->>Svc: SUCCESS
    Svc->>Show: lock(showId) & verify still HELD by bookingId
    Show->>Show: set BOOKED
    Show->>Show: unlock(showId)
    Svc-->>User: Booking(CONFIRMED)
```

---

## 6. Core Algorithms (Pseudocode / Java)

### Atomic All-or-Nothing Seat Hold (With Lazy Expiry Reclamation)
```java
public boolean tryHoldSeats(List<String> seatIds, String bookingId, Instant now, Instant expiresAt) {
    // Sort seatIds to guarantee deterministic ordering if per-seat locks are ever used
    showLock.lock();
    try {
        // Phase 1: Validate all requested seats (lazy-reclaim expired holds)
        for (String id : seatIds) {
            ShowSeat seat = seats.get(id);
            if (seat == null) return false;
            if (seat.status() == SeatStatus.HELD && seat.holdExpiresAt().isBefore(now)) {
                seat.release(); // lazy expiry!
            }
            if (seat.status() != SeatStatus.AVAILABLE) {
                return false; // fail fast; nothing mutated
            }
        }
        // Phase 2: Mutate all seats atomically
        for (String id : seatIds) {
            seats.get(id).hold(bookingId, expiresAt);
        }
        return true;
    } finally {
        showLock.unlock();
    }
}
```
*Confirm Guard:* When `confirmBooking` re-acquires `showLock` after payment, it verifies `seat.status() == HELD && bookingId.equals(seat.heldByBookingId()) && !seat.holdExpiresAt().isBefore(now)`. If the user paid *after* the 5-minute TTL expired and another user grabbed the seat, **refund the payment** rather than double-booking!

---

## 7. Extension Points

1. **Waitlist / Queueing:** When a show sells out (`available == 0`), register users in a FIFO `WaitlistObserver` notified on `SeatHoldExpired`.
2. **Adjacent-Seat Preference:** Add a `SeatSelectionAdvisor` that suggests contiguous seats without leaving orphan single seats.
3. **Distributed Multi-Node Locking:** Swap `Show.showLock` for Redis `SET NX PX` (per-seat sorted keys) or DB `SELECT ... FOR UPDATE SKIP LOCKED` / optimistic `UPDATE ... WHERE status='AVAILABLE' AND version=?`.

---

## 8. Concurrency & Thread-Safety Considerations

- **Never Hold Locks Across Payment I/O:** Payment gateways take `200 ms – 5 s`. Holding `showLock` during payment would freeze the entire theater show for everyone else. Use the 2-phase `HELD` state instead.
- **Deadlock Freedom:** Locking at `Show` granularity (or sorting `seatIds` lexicographically if locking per seat) guarantees zero lock-ordering cycles when booking `{A1, A2}` vs `{A2, A1}`.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Blockbuster Drop (100x Contention on 1 Show):** `showLock` only guards in-memory map checks (`< 5 us`), supporting ~200,000 hold checks/sec per show. Read-only `getSeatMap()` queries read a cached/debounced snapshot (`100 ms` TTL) so 50,000 browsers refreshing the seat map never touch `showLock`.
  - **Bot Scalper Hold-and-Abandon Storm:** Cap max active `HELD` seats per `userId` / `sessionId` (e.g., max 6 seats) and shorten `holdTTL` during high-demand drops.

---

## 9. Test Cases

1. **Overlapping Concurrent Holds:** Thread 1 requests `[A1, A2]` and Thread 2 requests `[A2, A3]` simultaneously -> exactly one succeeds; the other gets `SeatUnavailableException`; `A1, A2, A3` remain consistent.
2. **TTL Lazy Expiry:** User 1 holds `[A1]` for 5m; advance `FakeClock` by 5m01s -> User 2 can immediately hold `[A1]` even before the background sweeper runs.
3. **Late Payment After Expiry:** User 1's hold expires, User 2 holds `[A1]`, then User 1's payment callback arrives -> `confirmBooking` detects mismatch, refuses `BOOKED`, and triggers automatic refund.
4. **No Deadlock on Reverse Seat Order:** 20 threads hold `[A1, A5]` and 20 threads hold `[A5, A1]` -> completes without deadlock.

---

## 10. Interview Follow-Ups

<details>
<summary>1. What if payment succeeds right as the hold TTL expires?</summary>

Always re-check `heldByBookingId` and `status == HELD` under the lock during `confirmBooking`. If the seat is still `HELD` by this `bookingId` (or `AVAILABLE` and not yet taken), you may optionally allow a small grace window (e.g., 15s) to confirm; if another user already took it, issue an idempotent **compensating refund** and mark the booking `FAILED_EXPIRED`.

</details>

<details>
<summary>2. How do you reclaim expired holds without scanning all shows every second?</summary>

Combine **lazy expiry** inside `tryHoldSeats()` with a **`DelayQueue<HoldExpiryTask>`** (or Redis keyspace expiration / DB index on `(status, hold_expires_at)`) so only holds that actually reach their `expiresAt` are visited.

</details>

<details>
<summary>3. Pessimistic locking (`SELECT FOR UPDATE`) vs. Optimistic locking (`version` column) in DB?</summary>

- **Optimistic (`UPDATE show_seats SET status='HELD', version=version+1 WHERE seat_id IN (...) AND status='AVAILABLE'`):** Zero lock wait; great for normal traffic, but under 100x blockbuster contention on row `A1`, 99% of transactions fail and retry.
- **Pessimistic / Redis Lease + Virtual Queue:** Under extreme contention, serialize per-show or gate entry with a virtual waiting room so only N users per second hit the seat-lock layer.

</details>

<details>
<summary>4. Why sort `seatIds` before locking?</summary>

If you ever lock at `ShowSeat` granularity instead of `Show` granularity, Thread 1 locking `A1 -> A2` and Thread 2 locking `A2 -> A1` will deadlock. Sorting `seatIds` lexicographically enforces a global total lock order, eliminating circular wait.

</details>

<details>
<summary>5. How do you prevent a user from refreshing the seat map and seeing stale `AVAILABLE` seats?</summary>

Accept slight eventual consistency (`100–500 ms` cached snapshot) on the read-only seat map for scale, and enforce **strict linearizability** only at `holdSeats()`—returning a clear `"Seats just taken, please pick others"` response on conflict.

</details>

---

**Navigation:** [Prev: 07 Chess / Tic-Tac-Toe Game Engine](./07-chess-or-tic-tac-toe-game-engine.md) | [Module Index](./README.md) | [Next: 09 In-Memory Pub/Sub Message Broker](./09-pub-sub-message-broker-in-memory.md)
