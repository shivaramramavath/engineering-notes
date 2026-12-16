# Parking Lot System (Low-Level Design)

> Multi-floor automated parking lot with polymorphic spot sizing, pluggable pricing & spot-assignment strategies, and concurrent multi-gate entry/exit locking.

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
1. **Multi-Floor & Multi-Spot Types:** Support multiple floors with spots of sizes `MOTORCYCLE`, `COMPACT`, `LARGE`, and optional capabilities (`EV_CHARGER`).
2. **Vehicle Compatibility:** A motorcycle fits in any spot; a car fits in `COMPACT` or `LARGE`; a bus/truck requires `LARGE` (or $K$ contiguous `LARGE` spots if configured).
3. **Multiple Entry & Exit Gates:** Vehicles enter at any `EntryGate`, receive a `Ticket` with timestamp + assigned spot, and exit at any `ExitGate` after paying.
4. **Live Display Board:** Each floor/entrance displays available spot counts per `SpotType` in near real time.
5. **Pluggable Pricing:** Hourly, flat-rate, weekend surge, and EV-charging surcharges.

### Non-Functional & Unexpected-Traffic Requirements
1. **Zero Double-Booking:** Two vehicles entering simultaneously at Gate A and Gate B must never be assigned the same `ParkingSpot`.
2. **O(1) / O(log S) Spot Allocation:** Entry gate barrier latency must stay `< 50 ms` even when the lot is 99% full.
3. **10x / 100x Burst (Concert / Stadium Rush):** When 500 cars arrive at 4 entry gates in 2 minutes, lock contention on the global lot must not stall gates; full-lot rejections must fail fast (`LotFullException`) without scanning all floors repeatedly.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class ParkingLot {
        -List~ParkingFloor~ floors
        -SpotAssignmentStrategy assignmentStrategy
        -PricingStrategy pricingStrategy
        +enter(Vehicle, GateId) Ticket
        +exit(Ticket, PaymentMethod) Receipt
    }
    class ParkingFloor {
        -int floorNumber
        -Map~SpotType, Deque~ParkingSpot~~ freeSpots
        +acquireSpot(SpotType) Optional~ParkingSpot~
        +releaseSpot(ParkingSpot)
    }
    class ParkingSpot {
        -String spotId
        -SpotType type
        -boolean hasEvCharger
        -SpotStatus status
    }
    class Vehicle {
        -String plate
        -VehicleType type
        -boolean needsEv
    }
    class Ticket {
        -String ticketId
        -ParkingSpot spot
        -long entryTimeMs
    }
    class SpotAssignmentStrategy {
        <<interface>>
        +findSpot(List~ParkingFloor~, Vehicle) Optional~ParkingSpot~
    }
    class PricingStrategy {
        <<interface>>
        +calculateCents(Ticket, long exitTimeMs) long
    }
    class DisplayObserver {
        <<interface>>
        +onAvailabilityChanged(int floor, SpotType, int freeCount)
    }

    ParkingLot "1" o-- "*" ParkingFloor
    ParkingFloor "1" o-- "*" ParkingSpot
    ParkingLot --> SpotAssignmentStrategy
    ParkingLot --> PricingStrategy
    ParkingLot --> DisplayObserver : notifies
    Ticket --> ParkingSpot
    Ticket --> Vehicle
```

*Legend: `ParkingLot` coordinates gates and strategies; each `ParkingFloor` maintains per-type free-spot pools for fast allocation.*

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum VehicleType { MOTORCYCLE, CAR, TRUCK }
public enum SpotType { MOTORCYCLE, COMPACT, LARGE }
public enum SpotStatus { AVAILABLE, OCCUPIED, MAINTENANCE }

public record Vehicle(String licensePlate, VehicleType type, boolean needsEv) {}

public record Ticket(String ticketId, String plate, String spotId,
                     SpotType spotType, int floorNumber, long entryTimeMs) {}

public interface SpotAssignmentStrategy {
    Optional<ParkingSpot> allocate(List<ParkingFloor> floors, Vehicle vehicle);
}

public interface PricingStrategy {
    long calculateCents(Ticket ticket, long exitTimeMs);
}

public interface PaymentProcessor {
    PaymentResult charge(String ticketId, long amountCents);
}

public interface AvailabilityListener {
    void onFloorCountChanged(int floorNumber, SpotType type, int availableCount);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Applied To | Why (and Link to [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md)) |
| :--- | :--- | :--- |
| **Strategy** | `SpotAssignmentStrategy` (`NearestEntrance`, `LeastOccupiedFloor`) & `PricingStrategy` (`Hourly`, `FlatWeekend`) | Satisfies **OCP**: swap allocation or pricing rules at runtime without touching `ParkingLot`. |
| **Observer** | `AvailabilityListener` (`EntranceDisplayBoard`, `FloorLedBoard`) | Decouples display updates from gate transactions so slow LED hardware never blocks barrier opening. |
| **Factory** | `PricingStrategyFactory` / `SpotCompatibilityPolicy` | Centralizes vehicle-to-spot-type mapping (`CAR -> [COMPACT, LARGE]`) in one place. |
| **Facade** | `ParkingLot` | Gives entry/exit gates a clean `enter()` / `exit()` API hiding floor pools and payment orchestration. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant Gate as EntryGate
    participant Lot as ParkingLot
    participant Strat as AssignmentStrategy
    participant Floor as ParkingFloor
    participant Obs as DisplayBoard

    Gate->>Lot: enter(vehicle, gateId)
    Lot->>Strat: allocate(floors, vehicle)
    Strat->>Floor: tryAcquire(compatibleTypes)
    Floor-->>Strat: Optional<ParkingSpot>
    alt Spot found
        Lot->>Lot: create Ticket(spot, now)
        Lot-->>Obs: async notify(floor, type, freeCount)
        Lot-->>Gate: Ticket (open barrier)
    else Lot full
        Lot-->>Gate: throw LotFullException (fast fail)
    end
```

*Legend: `tryAcquire` atomically pops a spot from the floor's free pool; display notification is emitted asynchronously after releasing the floor lock.*

---

## 6. Core Algorithms (Pseudocode / Java)

### O(1) Per-Floor Free-Pool Allocation
Instead of scanning all spots ($O(N)$), each `ParkingFloor` maintains a `ConcurrentHashMap<SpotType, ConcurrentLinkedDeque<ParkingSpot>>` (or a per-floor `ReentrantLock` guarding `ArrayDeque<ParkingSpot>` + `Map<String, ParkingSpot>`).

```java
// Inside ParkingFloor (guarded by floorLock)
public Optional<ParkingSpot> tryAcquire(List<SpotType> preferredOrder, boolean needsEv) {
    floorLock.lock();
    try {
        for (SpotType type : preferredOrder) {
            Deque<ParkingSpot> pool = freePools.get(type);
            // Fast path: non-EV vehicle takes head in O(1)
            if (!needsEv && !pool.isEmpty()) {
                ParkingSpot spot = pool.pollFirst();
                spot.markOccupied();
                return Optional.of(spot);
            }
            // EV path: scan small EV subset or separate evFreePools
            if (needsEv) {
                Optional<ParkingSpot> evSpot = pollFirstEv(pool);
                if (evSpot.isPresent()) return evSpot;
            }
        }
        return Optional.empty();
    } finally {
        floorLock.unlock();
    }
}
```

### Exit & Fee Calculation
1. Look up active `Ticket` by `ticketId` in `ConcurrentHashMap<String, Ticket> activeTickets` (prevent double-exit via `activeTickets.remove(ticketId)`).
2. Compute `amountCents = pricingStrategy.calculateCents(ticket, clock.nowMillis())`.
3. Call `paymentProcessor.charge(ticketId, amountCents)`. Only if payment succeeds, return `spot` to its `ParkingFloor.release(spot)` pool and notify observers.

---

## 7. Extension Points

1. **Valet / Reserved VIP Spots:** Add `SpotStatus.RESERVED` and a `ReservationStrategy` that checks reservation tokens before falling back to general pools.
2. **Dynamic Surge Pricing:** Implement `SurgePricingStrategy` decorating `HourlyPricingStrategy` when lot occupancy `> 85%`.
3. **Multi-Spot Buses:** Add `acquireContiguous(int count)` on `ParkingFloor` backed by a `TreeSet<Integer>` of spot indices on each row.

---

## 8. Concurrency & Thread-Safety Considerations

- **Lock Granularity:** **Per-floor `ReentrantLock`** rather than a single global `ParkingLot` lock. Four entry gates assigning spots across 6 floors rarely contend on the same floor.
- **Double-Exit / Replay Prevention:** `activeTickets.remove(ticketId)` is atomic on `ConcurrentHashMap`. If two exit threads submit the same ticket concurrently, only one gets non-null and charges/releases the spot.
- **Deadlock Prevention:** Each `enter()` or `exit()` acquires **at most one** `floorLock` at a time (`tryAcquire` locks floor $i$, unlocks floor $i$ before trying floor $i+1$).
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Stadium Exit Rush (100x exits):** `exit()` only locks the specific floor of `ticket.floorNumber()` to push the spot back in $O(1)$. Payment gateway calls happen **before** acquiring `floorLock`, so slow card networks never block other vehicles.
  - **Full-Lot Stampede:** Maintain an `AtomicInteger totalFreeSpots`. If `totalFreeSpots.get() == 0`, `enter()` fails in $O(1)$ without touching any floor lock.
  - **Display Board Backpressure:** Use a bounded single-slot conflating queue (latest count wins) so 10,000 updates/sec collapse into periodic board refreshes.

---

## 9. Test Cases

1. **Happy Path:** `CAR` enters, gets `COMPACT` spot (or `LARGE` if `COMPACT` full), exits after 90 mins, pays 2-hour rounded fee, spot returns to pool.
2. **Compatibility Boundary:** `TRUCK` rejected when only `COMPACT` and `MOTORCYCLE` spots remain; `MOTORCYCLE` succeeds in `LARGE` spot.
3. **Concurrent Last-Spot Race:** 20 threads call `enter()` simultaneously when 1 spot remains -> assert exactly 1 `Ticket` returned and 19 `LotFullException`s.
4. **Concurrent Double-Exit:** 2 threads call `exit(sameTicket)` -> assert `paymentProcessor.charge()` invoked exactly once.
5. **Deterministic Time:** Inject fake `Clock` advancing 2h 01m -> verify ceiling-hour billing.

---

## 10. Interview Follow-Ups

<details>
<summary>1. How do you assign the spot nearest to the specific EntryGate?</summary>

Maintain a `PriorityQueue<ParkingSpot>` (min-heap) per `(EntryGate, SpotType)` ordered by precomputed walking/driving distance to that gate, or a `ConcurrentSkipListSet` if spots are shared across gates. Note: when Gate A pops a spot, mark it `OCCUPIED` under the floor lock and lazily discard stale entries when other gates pop it.

</details>

<details>
<summary>2. What if a driver takes a ticket at the gate but never parks, or parks in the wrong spot?</summary>

Barrier sensors + per-spot ultrasonic/camera occupancy sensors emit `SpotOccupiedEvent(spotId)` / `SpotVacatedEvent(spotId)`. If a spot is not occupied within a 5-minute grace window, a background reaper can alert attendants. Wrong-spot parking triggers an attendant alert on sensor mismatch.

</details>

<details>
<summary>3. How do you handle payment failure at the ExitGate?</summary>

Never release the spot or open the barrier if `PaymentResult` fails. Because `activeTickets.remove()` would lose the ticket on failure, use a two-step state on `Ticket` (`ACTIVE -> PAYING -> PAID`) or `computeIfPresent` / re-insert on failure, and support a fallback payment method (cash/attendant override).

</details>

<details>
<summary>4. How would you support EV charging billing separately from parking duration?</summary>

Attach an `EvSession` (kWh metered) to `Ticket` when `spot.hasEvCharger()` is true, and compose `PricingStrategy` using a **Decorator** (`EvKwhPricingDecorator` wrapping `HourlyPricingStrategy`).

</details>

<details>
<summary>5. What breaks if you scale this to a 10,000-spot airport garage?</summary>

Per-floor locks still work if there are 10+ floors, or shard each floor by **zone** (`ZoneLock`) to keep lock hold time `< 10 us`. Persist `Ticket` and `ParkingSpot` state in PostgreSQL/Redis with `SELECT ... FOR UPDATE SKIP LOCKED` so gate controller restarts don't lose active tickets.

</details>

---

**Navigation:** [Prev: 00 LLD Methodology](./00-lld-methodology-and-solid-review.md) | [Module Index](./README.md) | [Next: 02 Elevator Control System](./02-elevator-control-system.md)
