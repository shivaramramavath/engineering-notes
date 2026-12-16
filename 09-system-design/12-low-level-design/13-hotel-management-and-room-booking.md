# Hotel Management & Room Booking (Low-Level Design)

> Object-oriented design of a hotel reservation system handling date-range availability, double-booking prevention under concurrent checkouts, dynamic seasonal pricing, and room housekeeping state machines.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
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
1. **Multi-Hotel & Room Types:** Support hotels with rooms categorized by `RoomType` (`STANDARD`, `DELUXE`, `SUITE`) and physical `Room` instances (`roomNumber`, `floor`, `RoomStatus`).
2. **Date-Range Search:** Search available rooms for `[checkIn, checkOut)` matching type, capacity, and price range.
3. **Booking & Idempotent Payment:** Reserve a room for `[checkIn, checkOut)` with an idempotency key, temporary hold (`PENDING_PAYMENT` TTL), and confirmation.
4. **Check-In / Check-Out & Housekeeping:** Track `AVAILABLE -> OCCUPIED -> CLEANING -> AVAILABLE` lifecycle and room-key issuance.
5. **Cancellation & Dynamic Pricing:** Support seasonal/weekend pricing and tiered refund policies based on hours before check-in.

### Non-Functional Requirements
- **Zero Double-Bookings:** Two guests must never be confirmed for overlapping `[checkIn, checkOut)` intervals on the same `Room`.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x spike** (e.g., holiday travel), search queries hit pre-computed availability caches (`(hotelId, roomType, date) -> availableCount`) while writes lock only the specific `Room` or `(hotelId, roomType)` inventory row.
  - Under a **100x flash crowd** (e.g., Taylor Swift concert city announcement where 10,000 users click "Book" on the last 5 rooms), **short-lived holds (e.g., 10-min TTL)** + **optimistic locking / PostgreSQL exclusion constraints** fail fast for losers without holding DB connections across slow payment gateway calls.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class BookingService {
        -RoomRepository roomRepo
        -BookingRepository bookingRepo
        -PricingStrategy pricingStrategy
        -PaymentGateway paymentGateway
        +searchAvailable(hotelId, range, type) List~Room~
        +createBooking(req, idempotencyKey) Booking
        +cancelBooking(bookingId) RefundReceipt
    }
    class Hotel {
        -UUID hotelId
        -String name
        -List~Room~ rooms
    }
    class Room {
        -UUID roomId
        -String roomNumber
        -RoomType type
        -RoomStatus status
        -long version
    }
    class DateRange {
        +LocalDate checkIn
        +LocalDate checkOut
        +overlaps(other) boolean
    }
    class Booking {
        -UUID bookingId
        -UUID roomId
        -UUID guestId
        -DateRange stay
        -BookingStatus status
        -Instant holdExpiresAt
        -BigDecimal totalPrice
    }
    class PricingStrategy {
        <<interface>>
        +quotePrice(room, DateRange) BigDecimal
    }
    class CancellationPolicy {
        <<interface>>
        +calculateRefund(Booking, Instant now) BigDecimal
    }

    Hotel "1" *-- "many" Room
    BookingService --> PricingStrategy
    BookingService --> CancellationPolicy
    BookingService o-- Booking
    Booking --> DateRange
    Booking --> Room : reserves
```

**Legend:** `DateRange` models half-open intervals `[checkIn, checkOut)` so a guest checking out on May 5 does not conflict with a guest checking in on May 5.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum RoomType { STANDARD, DELUXE, SUITE }
public enum RoomStatus { AVAILABLE, OCCUPIED, CLEANING, MAINTENANCE }
public enum BookingStatus { HELD, CONFIRMED, CHECKED_IN, COMPLETED, CANCELLED, EXPIRED }

public record DateRange(LocalDate checkIn, LocalDate checkOut) {
    public DateRange {
        if (!checkOut.isAfter(checkIn)) throw new IllegalArgumentException("checkOut must be after checkIn");
    }
    public boolean overlaps(DateRange other) {
        return this.checkIn.isBefore(other.checkOut) && other.checkIn.isBefore(this.checkOut);
    }
}

public interface PricingStrategy {
    BigDecimal quotePrice(Room room, DateRange stay);
}

public interface CancellationPolicy {
    BigDecimal calculateRefund(Booking booking, Instant cancelledAt);
}

public interface BookingService {
    List<Room> searchAvailable(UUID hotelId, DateRange stay, RoomType type);
    Booking holdRoom(UUID guestId, UUID roomId, DateRange stay, String idempotencyKey);
    Booking confirmBooking(UUID bookingId, PaymentToken token);
    void checkIn(UUID bookingId);
    void checkOut(UUID bookingId);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Strategy** | `PricingStrategy` (Base, Weekend, Seasonal, Surge) & `CancellationPolicy` | Composes dynamic rates and refund tiers without modifying `BookingService`. |
| **Decorator** | Stacked `PricingStrategy` (e.g., `WeekendDecorator(BaseRate)`) | Applies multiple pricing modifiers cleanly per night. |
| **State** | `BookingStatus` & `RoomStatus` | Prevents invalid transitions (e.g., checking in a `CANCELLED` booking or assigning a `CLEANING` room). |
| **Idempotency / Saga** | `holdRoom` -> external `PaymentGateway` -> `confirmBooking` | Avoids holding DB locks during 2-second payment network calls. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant G as Guest
    participant BS as BookingService
    participant Lock as RoomLock/DB
    participant PG as PaymentGateway

    G->>BS: holdRoom(guestId, roomId, stay, idempKey)
    BS->>Lock: acquire per-room lock
    BS->>Lock: check overlapping HELD/CONFIRMED bookings
    alt overlap exists
        Lock-->>BS: conflict
        BS-->>G: 409 RoomUnavailable
    else free
        BS->>Lock: insert Booking(HELD, expires=+10m)
        Lock-->>BS: saved
        BS-->>G: Booking(HELD)
    end
    Note over G,PG: DB lock released before network call
    G->>PG: authorizePayment(token)
    PG-->>G: paymentOk
    G->>BS: confirmBooking(bookingId, receipt)
    BS->>Lock: CAS status HELD -> CONFIRMED
    BS-->>G: Booking(CONFIRMED)
```

**Legend:** Two-phase `HELD` -> `CONFIRMED` booking ensures slow payment gateways never hold row locks, while expired holds are reaped by a background scheduler.

---

## 6. Core Algorithms (Pseudocode / Java)

### Half-Open Interval Overlap Check & Per-Room Hold
```java
public Booking holdRoom(UUID guestId, UUID roomId, DateRange stay, String idempotencyKey) {
    Optional<Booking> existing = bookingRepo.findByIdempotencyKey(idempotencyKey);
    if (existing.isPresent()) return existing.get();

    ReentrantLock roomLock = roomLocks.computeIfAbsent(roomId, id -> new ReentrantLock());
    roomLock.lock();
    try {
        Instant now = Instant.now();
        List<Booking> active = bookingRepo.findActiveByRoom(roomId, now);
        for (Booking b : active) {
            if (b.getStay().overlaps(stay)) {
                throw new RoomUnavailableException(roomId, stay);
            }
        }
        BigDecimal price = pricingStrategy.quotePrice(roomRepo.get(roomId), stay);
        Booking hold = Booking.createHold(guestId, roomId, stay, price, now.plusSeconds(600), idempotencyKey);
        return bookingRepo.save(hold);
    } finally {
        roomLock.unlock();
    }
}
```

---

## 7. Extension Points

1. **PostgreSQL Exclusion Constraint:** In persistence, enforce `EXCLUDE USING gist (room_id WITH =, daterange(check_in, check_out) WITH &&) WHERE (status IN ('HELD','CONFIRMED','CHECKED_IN'))` as the ultimate DB-level safety net.
2. **Room-Type Pool Allocation:** Allow guests to book a `RoomType` (guaranteed Deluxe) and defer exact `roomNumber` assignment until check-in to reduce fragmentation.
3. **Housekeeping Dispatch:** Emit `RoomCheckedOut` event to auto-assign a housekeeping task.

---

## 8. Concurrency & Thread-Safety Considerations

- **Interval Locking:** `roomLocks` (striped or per-`roomId` `ReentrantLock`) serializes overlapping date checks for the *same* room while allowing 100% parallelism across different rooms.
- **No Locks Across Payment I/O:** `holdRoom` commits `HELD` and releases the lock *before* `PaymentGateway` is called. If `confirmBooking` arrives after `holdExpiresAt` and another guest already grabbed the room, `confirmBooking` triggers an automatic refund.
- **100x Flash-Crowd Mitigation:** Use an in-memory/Redis inventory counter (`availableCount`) as a fast-fail gate before hitting the transactional DB lock, shedding 99% of doomed requests during sold-out flash crowds.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Adjacent Stays** | Guest A `[May 1, May 5)`, Guest B `[May 5, May 8)` | Both succeed (`overlaps` returns `false`). |
| **Partial Overlap** | Guest A `[May 1, May 5)`, Guest B `[May 4, May 7)` | Guest B fails with `RoomUnavailableException`. |
| **Concurrency** | 50 threads call `holdRoom` for same `roomId` & `[May 1, May 3)` | Exactly 1 `HELD` booking; 49 fail fast. |
| **Hold Expiry** | Hold expires after 10 min without payment | New guest can book the same `DateRange`; late confirm fails. |
| **Idempotency** | Retry `holdRoom` twice with same `idempotencyKey` | Returns the exact same `Booking` without duplicate hold. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why model stays as `[checkIn, checkOut)` half-open intervals?</summary>

Half-open intervals make back-to-back bookings (`[May 1, May 5)` and `[May 5, May 8)`) cleanly non-overlapping with the simple formula `A.checkIn < B.checkOut && B.checkIn < A.checkOut`. It also matches `ChronoUnit.DAYS.between(checkIn, checkOut)` for night counts.
</details>

<details>
<summary>2. How do you prevent "calendar fragmentation" when assigning specific rooms?</summary>

Book by `RoomType` (inventory count per `(hotelId, roomType, date)`) rather than locking a physical `roomId` at booking time, and run a bin-packing / best-fit assignment at check-in.
</details>

<details>
<summary>3. What if a guest's payment succeeds 1 millisecond after the 10-minute hold expired and someone else booked the room?</summary>

`confirmBooking` checks `status == HELD && now <= holdExpiresAt` atomically. If expired or already evicted, `confirmBooking` rejects the confirmation and issues an idempotent refund via `PaymentGateway.refund(paymentId)`.
</details>

<details>
<summary>4. How do you scale availability search under 100x read traffic?</summary>

Maintain a denormalized `(hotelId, roomType, date) -> remainingCount` cache in Redis, invalidated/decremented asynchronously or via CDC, while keeping the transactional DB as the source of truth at `holdRoom` time.
</details>

<details>
<summary>5. How do you handle overbooking (e.g., airlines/hotels intentionally selling 105% capacity)?</summary>

Introduce an `OverbookingPolicy` strategy per `(hotelId, roomType)` that returns `effectiveCapacity = physicalRooms + allowedOverbookBuffer`, and track walk-compensation workflows if 100% of guests show up.
</details>

---

**Navigation:** [Prev: Library Management System](./12-library-management-system.md) | [Module Index](./README.md) | [Next: Car Rental System](./14-car-rental-system.md)
