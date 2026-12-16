# Ride-Sharing LLD: Matching & Trips (Low-Level Design)

> Object-oriented design of a real-time ride-sharing dispatch and trip engine covering driver geo-indexing, atomic offer-and-accept matching, trip state machines, surge/fare calculation, and thundering-herd protection.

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
1. **Driver Availability & Location Updates:** Drivers stream GPS coordinates (`lat, lng`) and transition between `OFFLINE`, `AVAILABLE`, and `ON_TRIP`.
2. **Ride Request & Matching:** Riders request a `RideTier` (`ECONOMY`, `COMFORT`, `XL`) from `pickup` to `dropoff`. The matcher finds nearby `AVAILABLE` drivers and dispatches time-boxed `TripOffer`s (e.g., 15-second TTL).
3. **Atomic Acceptance:** If a driver accepts an offer, the trip is atomically assigned to that driver; concurrent accepts by other drivers or expired offers are rejected.
4. **Trip Lifecycle:** Track `REQUESTED -> DRIVER_ASSIGNED -> ARRIVED -> IN_PROGRESS -> COMPLETED` (or `CANCELLED`) with timestamps and route distance.
5. **Upfront & Final Fare:** Quote an upfront fare using base rate + distance/time estimate + surge multiplier; reconcile final fare if route deviates significantly.

### Non-Functional Requirements
- **Single-Driver Assignment Invariant:** At most one driver can be assigned to a `Trip`, and an `AVAILABLE` driver can accept at most one active `Trip` at a time.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x commute rush**, high-frequency driver location pings (`every 3–5s`) write to an in-memory/Redis geospatial index (`GEOADD` / H3 cell map) rather than a relational DB, keeping matching queries `< 20 ms`.
  - Under a **100x stadium/concert exit spike** (50,000 riders requesting rides from the same 1 km² block simultaneously), **spatial batching + per-H3-cell surge pricing + backpressure queues** prevent matching workers from scanning all drivers repeatedly or creating offer storms (only 1–2 offers per driver at a time).

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class DispatchService {
        -DriverLocationIndex geoIndex
        -MatchingStrategy matcher
        -TripRepository tripRepo
        -FareStrategy fareStrategy
        +requestRide(riderId, pickup, dropoff, tier) Trip
        +acceptOffer(offerId, driverId) Trip
        +updateTripState(tripId, event) Trip
    }
    class Driver {
        -UUID driverId
        -DriverStatus status
        -RideTier tier
        -GeoPoint lastLocation
    }
    class Trip {
        -UUID tripId
        -UUID riderId
        -UUID driverId
        -TripStatus status
        -GeoPoint pickup
        -GeoPoint dropoff
        -BigDecimal estimatedFare
    }
    class TripOffer {
        -UUID offerId
        -UUID tripId
        -UUID driverId
        -Instant expiresAt
        -OfferStatus status
    }
    class DriverLocationIndex {
        <<interface>>
        +updateLocation(driverId, GeoPoint) void
        +findNearbyAvailable(GeoPoint, radiusKm, RideTier) List~Driver~
    }
    class MatchingStrategy {
        <<interface>>
        +rankCandidates(Trip, List~Driver~) List~Driver~
    }
    class FareStrategy {
        <<interface>>
        +estimateFare(pickup, dropoff, RideTier, double surge) BigDecimal
    }

    DispatchService --> DriverLocationIndex
    DispatchService --> MatchingStrategy
    DispatchService --> FareStrategy
    DispatchService o-- Trip
    Trip "1" o-- "many" TripOffer
    Trip --> Driver : assignedTo
```

**Legend:** `DispatchService` coordinates geospatial lookup, candidate ranking, and atomic offer acceptance without coupling to a specific geo-index implementation.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum DriverStatus { OFFLINE, AVAILABLE, OFFER_PENDING, ON_TRIP }
public enum TripStatus { REQUESTED, DRIVER_ASSIGNED, ARRIVED, IN_PROGRESS, COMPLETED, CANCELLED }
public enum OfferStatus { PENDING, ACCEPTED, DECLINED, EXPIRED }
public enum RideTier { ECONOMY, COMFORT, XL }

public record GeoPoint(double lat, double lng) {}

public interface DriverLocationIndex {
    void updateLocation(UUID driverId, GeoPoint point, Instant timestamp);
    List<Driver> findNearbyAvailable(GeoPoint center, double radiusKm, RideTier tier, int limit);
}

public interface MatchingStrategy {
    List<Driver> rankCandidates(Trip trip, List<Driver> candidates);
}

public interface FareStrategy {
    BigDecimal estimateFare(GeoPoint pickup, GeoPoint dropoff, RideTier tier, double surgeMultiplier);
}

public interface DispatchService {
    Trip requestRide(UUID riderId, GeoPoint pickup, GeoPoint dropoff, RideTier tier, String idempotencyKey);
    Trip acceptOffer(UUID offerId, UUID driverId);
    void startTrip(UUID tripId, UUID driverId);
    FareReceipt completeTrip(UUID tripId, double actualDistanceKm, Duration actualDuration);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Strategy** | `MatchingStrategy` (Nearest, ETA-based, Batched/Bipartite) & `FareStrategy` | Enables A/B testing dispatch algorithms and regional pricing rules independently. |
| **State** | `TripStatus` & `DriverStatus` | Prevents illegal jumps (e.g., completing a `REQUESTED` trip or assigning an `ON_TRIP` driver). |
| **Observer / Event** | `TripStateChangedEvent` | Decouples dispatch from push notifications, rider ETA updates, and billing receipts. |
| **Adapter** | `DriverLocationIndex` | Abstracts H3/QuadTree in-memory index vs. Redis `GEO` behind a single interface. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant R as Rider
    participant DS as DispatchService
    participant Geo as DriverLocationIndex
    participant D1 as Driver1
    participant D2 as Driver2

    R->>DS: requestRide(pickup, dropoff, ECONOMY)
    DS->>Geo: findNearbyAvailable(pickup, 3km, ECONOMY)
    Geo-->>DS: [Driver1, Driver2]
    DS->>D1: send TripOffer(ttl=15s)
    Note over D1,D2: Sequential or bounded-fanout offer
    D1-->>DS: DECLINED (or timeout)
    DS->>D2: send TripOffer(ttl=15s)
    D2->>DS: acceptOffer(offerId, Driver2)
    DS->>DS: CAS Trip(REQUESTED->DRIVER_ASSIGNED) & Driver2(AVAILABLE->ON_TRIP)
    DS-->>D2: Trip(DRIVER_ASSIGNED)
    DS-->>R: Driver2 assigned + ETA
```

**Legend:** Sequential (or small-batch) offers avoid spamming 20 drivers for 1 ride; `acceptOffer` uses atomic Compare-And-Swap (CAS) on both `Trip` and `Driver`.

---

## 6. Core Algorithms (Pseudocode / Java)

### Atomic Offer Acceptance (Two-Entity CAS)
```java
public Trip acceptOffer(UUID offerId, UUID driverId) {
    TripOffer offer = offerRepo.getOrThrow(offerId);
    if (!offer.getDriverId().equals(driverId)) {
        throw new UnauthorizedException("Offer does not belong to driver");
    }
    if (Instant.now().isAfter(offer.getExpiresAt()) || offer.getStatus() != OfferStatus.PENDING) {
        throw new OfferExpiredException(offerId);
    }

    // Lock in canonical order (Trip then Driver, or via single DB transaction) to prevent deadlocks
    ReentrantLock tripLock = tripLocks.computeIfAbsent(offer.getTripId(), id -> new ReentrantLock());
    ReentrantLock driverLock = driverLocks.computeIfAbsent(driverId, id -> new ReentrantLock());
    tripLock.lock();
    driverLock.lock();
    try {
        Trip trip = tripRepo.getOrThrow(offer.getTripId());
        Driver driver = driverRepo.getOrThrow(driverId);

        if (trip.getStatus() != TripStatus.REQUESTED) {
            throw new TripAlreadyAssignedException(trip.getTripId());
        }
        if (driver.getStatus() != DriverStatus.AVAILABLE && driver.getStatus() != DriverStatus.OFFER_PENDING) {
            throw new DriverNotAvailableException(driverId);
        }

        offer.markAccepted();
        trip.assignDriver(driverId);      // REQUESTED -> DRIVER_ASSIGNED
        driver.setStatus(DriverStatus.ON_TRIP);
        return trip;
    } finally {
        driverLock.unlock();
        tripLock.unlock();
    }
}
```

---

## 7. Extension Points

1. **Batched Bipartite Matching:** Swap `MatchingStrategy` to collect requests over a 2-second window per H3 cell and solve minimum-cost bipartite matching (Hungarian / min-cost max-flow) to minimize global ETA instead of greedy nearest-driver.
2. **Ride-Pooling (Shared Rides):** Extend `Trip` to hold a list of `RiderSegment`s with `maxDetourMinutes` constraints.
3. **Safety & Anomaly Hooks:** Subscribe to location-stream events to detect route deviations or unexpected prolonged stops.

---

## 8. Concurrency & Thread-Safety Considerations

- **Deadlock-Free Lock Ordering:** Always acquire `tripLock` before `driverLock` (or acquire locks in UUID lexicographical order) when mutating both `Trip` and `Driver`, or execute both updates inside one ACID transaction.
- **Offer Expiry Race:** A driver might tap "Accept" at `t = 15.01s` right as the dispatcher expires the offer and sends it to `Driver2`. Checking `trip.getStatus() == REQUESTED` and `offer.getStatus() == PENDING` under lock guarantees only one winner.
- **100x Stadium Spike:** Partition matching workers by H3 spatial cell (`cellId % numWorkers`), cap pending offers per driver to `1`, and shed/queue excess `requestRide` calls with estimated wait times rather than timing out.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Concurrent Accept** | Two drivers accept offers for the same `Trip` simultaneously | Exactly 1 driver transitions to `ON_TRIP`; the other receives `TripAlreadyAssignedException`. |
| **Offer Expiry** | Driver calls `acceptOffer` after `expiresAt` | Fails with `OfferExpiredException`; `Trip` remains `REQUESTED`. |
| **Driver Double-Assign** | Same driver tries to accept two different offers concurrently | `driverLock` serializes; second accept fails with `DriverNotAvailableException`. |
| **State Guard** | Call `completeTrip` while `TripStatus == DRIVER_ASSIGNED` | Throws `IllegalStateException` (must be `IN_PROGRESS`). |
| **Idempotency** | Rider retries `requestRide` with same `idempotencyKey` | Returns existing `Trip` without creating duplicate dispatch. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why not broadcast every ride request to all 50 nearby drivers at once?</summary>

Broadcasting causes a thundering herd: 50 drivers see the popup, 10 tap Accept, 9 get rejected (bad UX), and during a spike, drivers are flooded with notifications for already-claimed rides. Sequential or small-batch (e.g., top 1–3) offers with short TTLs keep acceptance rates high and driver distraction low.
</details>

<details>
<summary>2. How do you handle stale driver locations in `DriverLocationIndex`?</summary>

Attach a `lastUpdatedAt` timestamp and TTL (e.g., 30 seconds) to every driver entry in the geo-index. If a driver goes into a tunnel or force-closes the app, the entry expires automatically so they are not matched to new rides.
</details>

<details>
<summary>3. How do you prevent a rider from being charged twice if `completeTrip` times out and retries?</summary>

Use an idempotency key derived from `tripId` (`"charge-" + tripId`) when calling the payment gateway, and persist the `FareReceipt` atomically with `TripStatus.COMPLETED`.
</details>

<details>
<summary>4. How does surge pricing stay consistent between the upfront quote and actual booking?</summary>

Bind a short-lived `fareQuoteToken` (e.g., valid for 3 minutes) containing `(surgeMultiplier, estimatedFare, expiresAt, HMAC)` to the quote response. When `requestRide` arrives, verify the signature and expiry so the rider pays the quoted surge even if the cell's surge ticks up 10 seconds later.
</details>

<details>
<summary>5. What happens if a driver cancels *after* accepting (`DRIVER_ASSIGNED -> CANCELLED_BY_DRIVER`)?</summary>

Transition `Driver` back to `AVAILABLE` (with a cancellation-rate penalty metric), reset `Trip` to `REQUESTED` (preserving `tripId`), and re-enter the matching pipeline immediately with elevated priority so the rider does not wait from scratch.
</details>

---

**Navigation:** [Prev: Car Rental System](./14-car-rental-system.md) | [Module Index](./README.md) | [Next: Food Delivery LLD: Orders & Couriers](./16-food-delivery-lld-orders-and-couriers.md)
