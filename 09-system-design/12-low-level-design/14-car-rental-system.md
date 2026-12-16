# Car Rental System (Low-Level Design)

> Object-oriented design of a multi-branch vehicle rental system handling fleet availability across date-time intervals, pickup/return at different branches, dynamic pricing with add-ons, damage inspection logs, and concurrent reservation locking.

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
1. **Multi-Branch Fleet:** Manage `Branch` locations with `Vehicle` instances categorized by `VehicleCategory` (`COMPACT`, `SEDAN`, `SUV`, `VAN`, `ELECTRIC`) and tracked by `VehicleStatus` (`AVAILABLE`, `RESERVED`, `RENTED`, `MAINTENANCE`).
2. **Search & One-Way Rentals:** Search available vehicles at a pickup `Branch` for a half-open `[pickupAt, returnAt)` interval, supporting both round-trip and one-way drop-offs (with a one-way relocation fee).
3. **Reservation & Add-Ons:** Reserve a vehicle with optional `AddOn` items (GPS, child seat, additional driver, insurance waiver) and an idempotency key.
4. **Pickup & Return Inspection:** Record odometer reading, fuel/battery level, and `DamageReport` at pickup and return; compute late fees or fuel/damage charges on return.
5. **Cancellation & No-Show:** Enforce tiered cancellation refunds and auto-release reservations if the renter does not pick up within a grace period.

### Non-Functional Requirements
- **Zero Double-Bookings:** A physical `Vehicle` cannot have two overlapping active reservations (`HELD`, `CONFIRMED`, `ACTIVE`).
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x holiday travel spike** (Thanksgiving / summer weekend), read-heavy search queries hit a branch-level availability cache (`(branchId, category, date) -> availableCount`) while writes lock only the specific `vehicleId`.
  - Under a **100x flash crowd** (e.g., airline cancellation wave at an airport branch where 5,000 stranded passengers try to book the last 20 cars), **short-lived reservation holds (10-min TTL)** + **optimistic/per-vehicle locking** + **fast-fail Redis inventory counters** shed doomed requests immediately without holding DB locks during payment authorization.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class RentalService {
        -VehicleRepository vehicleRepo
        -ReservationRepository reservationRepo
        -PricingStrategy pricingStrategy
        +searchAvailable(branchId, range, category) List~Vehicle~
        +createReservation(req, idempKey) Reservation
        +pickupVehicle(reservationId, inspection) void
        +returnVehicle(reservationId, inspection) Invoice
    }
    class Branch {
        -UUID branchId
        -String code
        -GeoLocation location
    }
    class Vehicle {
        -UUID vehicleId
        -String licensePlate
        -VehicleCategory category
        -VehicleStatus status
        -UUID currentBranchId
        -int odometerKm
    }
    class TimeInterval {
        +Instant start
        +Instant end
        +overlaps(other) boolean
    }
    class Reservation {
        -UUID reservationId
        -UUID vehicleId
        -UUID renterId
        -UUID pickupBranchId
        -UUID returnBranchId
        -TimeInterval interval
        -ReservationStatus status
        -List~AddOn~ addOns
    }
    class PricingStrategy {
        <<interface>>
        +calculateTotal(Reservation, Vehicle) BigDecimal
    }
    class InspectionRecord {
        -int odometerKm
        -int fuelPercent
        -List~String~ damageNotes
        -Instant recordedAt
    }

    Branch "1" o-- "many" Vehicle
    RentalService --> PricingStrategy
    RentalService o-- Reservation
    Reservation --> Vehicle : books
    Reservation --> TimeInterval
    Reservation "1" *-- "0..2" InspectionRecord
```

**Legend:** `TimeInterval` uses half-open `[start, end)` bounds (plus an optional turnaround buffer for cleaning/inspection) so back-to-back rentals do not collide.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum VehicleCategory { COMPACT, SEDAN, SUV, VAN, ELECTRIC }
public enum VehicleStatus { AVAILABLE, RESERVED, RENTED, MAINTENANCE }
public enum ReservationStatus { HELD, CONFIRMED, ACTIVE, COMPLETED, CANCELLED, EXPIRED }

public record TimeInterval(Instant start, Instant end) {
    public TimeInterval {
        if (!end.isAfter(start)) throw new IllegalArgumentException("end must be after start");
    }
    public boolean overlaps(TimeInterval other) {
        return this.start.isBefore(other.end) && other.start.isBefore(this.end);
    }
}

public interface AddOn {
    String name();
    BigDecimal dailyRate();
}

public interface PricingStrategy {
    BigDecimal calculateTotal(Reservation reservation, Vehicle vehicle);
}

public interface RentalService {
    List<Vehicle> searchAvailable(UUID branchId, TimeInterval interval, VehicleCategory category);
    Reservation holdReservation(UUID renterId, UUID vehicleId, UUID pickupBranchId,
                                UUID returnBranchId, TimeInterval interval,
                                List<AddOn> addOns, String idempotencyKey);
    Reservation confirmReservation(UUID reservationId, PaymentToken token);
    void pickupVehicle(UUID reservationId, InspectionRecord pickupInspection);
    Invoice returnVehicle(UUID reservationId, InspectionRecord returnInspection);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Strategy** | `PricingStrategy` (Daily, Hourly, Weekend, One-Way Relocation) | Swaps rate calculation rules per market or promotion without touching `RentalService`. |
| **Decorator** | `AddOn` / `PricingDecorator` (GPS, Insurance, Child Seat, Late Fee) | Composes optional charges cleanly on top of base rental pricing. |
| **State** | `ReservationStatus` & `VehicleStatus` | Enforces valid transitions (e.g., cannot `returnVehicle` unless `ACTIVE`; `MAINTENANCE` vehicles cannot be reserved). |
| **Repository** | `VehicleRepository`, `ReservationRepository` | Decouples domain logic from SQL exclusion constraints or Redis fast-fail counters. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant R as Renter
    participant RS as RentalService
    participant Lock as VehicleLock/DB
    participant PG as PaymentGateway

    R->>RS: holdReservation(renterId, vehicleId, interval, idempKey)
    RS->>Lock: acquire per-vehicle lock
    RS->>Lock: check overlapping HELD/CONFIRMED/ACTIVE
    alt overlap or MAINTENANCE
        Lock-->>RS: conflict
        RS-->>R: 409 VehicleUnavailable
    else available
        RS->>Lock: insert Reservation(HELD, expires=+10m)
        Lock-->>RS: saved
        RS-->>R: Reservation(HELD)
    end
    Note over R,PG: Lock released before payment network I/O
    R->>PG: authorizePayment(token)
    PG-->>R: paymentOk
    R->>RS: confirmReservation(reservationId, receipt)
    RS->>Lock: CAS HELD -> CONFIRMED
    RS-->>R: Reservation(CONFIRMED)
```

**Legend:** Releasing the per-vehicle lock before calling `PaymentGateway` prevents slow payment providers from stalling concurrent renters.

---

## 6. Core Algorithms (Pseudocode / Java)

### Turnaround-Buffered Overlap Check & Hold
```java
public Reservation holdReservation(UUID renterId, UUID vehicleId, UUID pickupBranchId,
                                   UUID returnBranchId, TimeInterval interval,
                                   List<AddOn> addOns, String idempotencyKey) {
    Optional<Reservation> existing = reservationRepo.findByIdempotencyKey(idempotencyKey);
    if (existing.isPresent()) return existing.get();

    ReentrantLock lock = vehicleLocks.computeIfAbsent(vehicleId, id -> new ReentrantLock());
    lock.lock();
    try {
        Vehicle v = vehicleRepo.getOrThrow(vehicleId);
        if (v.getStatus() == VehicleStatus.MAINTENANCE) {
            throw new VehicleUnavailableException(vehicleId);
        }
        // Add 60-minute turnaround buffer for cleaning/inspection between rentals
        TimeInterval buffered = new TimeInterval(interval.start(), interval.end().plus(Duration.ofMinutes(60)));
        Instant now = Instant.now();
        for (Reservation r : reservationRepo.findActiveByVehicle(vehicleId, now)) {
            if (r.getInterval().overlaps(buffered)) {
                throw new VehicleUnavailableException(vehicleId);
            }
        }
        Reservation hold = Reservation.createHold(renterId, vehicleId, pickupBranchId, returnBranchId,
                interval, addOns, now.plusSeconds(600), idempotencyKey);
        return reservationRepo.save(hold);
    } finally {
        lock.unlock();
    }
}
```

---

## 7. Extension Points

1. **One-Way Fleet Rebalancing:** Emit `VehicleReturnedAtDifferentBranch` events to a fleet-logistics service that adjusts one-way surcharges dynamically based on branch surplus/deficit.
2. **EV Charging & Range Buffer:** For `VehicleCategory.ELECTRIC`, extend the turnaround buffer dynamically if `returnInspection.fuelPercent < 80%`.
3. **PostgreSQL Exclusion Constraint:** Enforce `EXCLUDE USING gist (vehicle_id WITH =, tstzrange(start_at, end_at) WITH &&)` in persistence as a hard DB-level invariant.

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Vehicle Striped Locking:** `vehicleLocks` serializes reservation checks for the same `vehicleId` while allowing full concurrency across different vehicles and branches.
- **No-Show Expiry Sweeper:** A background job transitions expired `HELD` reservations (`now > holdExpiresAt`) to `EXPIRED` and decrements branch hold counters.
- **100x Airport Flash-Crowd Mitigation:** When an airport branch runs low on cars, maintain an atomic Redis counter per `(branchId, category, date)` to reject 99% of excess requests before acquiring DB locks, and rate-limit per renter.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Turnaround Buffer** | Rental A ends `10:00`, Rental B starts `10:30` (60-min buffer) | Rental B rejected due to turnaround buffer overlap. |
| **Valid Back-to-Back** | Rental A ends `10:00`, Rental B starts `11:00` | Both succeed cleanly. |
| **Concurrency** | 100 threads call `holdReservation` for same `vehicleId` & interval | Exactly 1 `HELD` reservation; 99 fail fast. |
| **One-Way Return** | Pickup at Branch A, return at Branch B | `Vehicle.currentBranchId` updated to Branch B; one-way fee applied. |
| **Idempotency** | Retry `holdReservation` with same `idempotencyKey` | Returns original `Reservation` without duplicate hold. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. How do you handle a renter returning a car 3 hours late when another reservation starts in 1 hour?</summary>

Treat late returns as an operational exception: trigger an `OverdueReturnAlert` as soon as `now > returnAt + gracePeriod`, automatically reassign the next customer's `Reservation` to another `AVAILABLE` vehicle in the same `VehicleCategory` (or upgrade them), and bill the late renter per the late-fee `PricingStrategy`.
</details>

<details>
<summary>2. Should users reserve a specific `vehicleId` or a `VehicleCategory`?</summary>

In production car rentals, users book a `VehicleCategory` (e.g., "Midsize SUV") at a branch rather than a specific license plate, and physical `vehicleId` assignment happens at pickup (or via a category-level inventory pool) to eliminate calendar fragmentation.
</details>

<details>
<summary>3. How do you prevent double-booking across multiple application instances?</summary>

In-memory `ReentrantLock` only protects a single JVM. Across multiple instances, use either DB row-level `SELECT ... FOR UPDATE` on the `Vehicle` row, optimistic locking (`version` column), or a PostgreSQL `EXCLUDE USING gist` constraint on `(vehicle_id, tstzrange)`.
</details>

<details>
<summary>4. How do you model dynamic surge pricing during an airport weather disruption?</summary>

Inject a `SurgePricingDecorator` into `PricingStrategy` that reads the branch's current utilization ratio (`reservedCount / totalFleetCount`) from cache and applies a bounded multiplier (capped to prevent runaway gouging) at quote time, locking the quoted price into the `Reservation` upon `HELD`.
</details>

<details>
<summary>5. How do you handle offline pickup/return in an underground airport garage with poor connectivity?</summary>

Issue signed, short-lived offline tokens (JWT/QR) for confirmed reservations, allow the garage tablet to record `InspectionRecord` locally with a client-generated UUID idempotency key, and sync idempotently when connectivity resumes.
</details>

---

**Navigation:** [Prev: Hotel Management & Room Booking](./13-hotel-management-and-room-booking.md) | [Module Index](./README.md) | [Next: Ride-Sharing LLD: Matching & Trips](./15-ride-sharing-lld-matching-and-trips.md)
