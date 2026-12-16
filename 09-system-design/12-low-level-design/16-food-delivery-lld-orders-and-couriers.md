# Food Delivery LLD: Orders & Couriers (Low-Level Design)

> Object-oriented design of a three-sided food delivery platform coordinating customer carts, restaurant prep-time workflows, courier batching/dispatch, and order state machines under mealtime spikes.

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
1. **Menu & Cart:** Browse restaurant menus with item availability, customization options (toppings/sizes), and a customer `Cart` (single-restaurant constraint per order).
2. **Order Placement & Restaurant Ack:** Place an `Order` with idempotent payment authorization; the restaurant must `ACCEPT` (with `estimatedPrepMinutes`) or `REJECT` before kitchen prep begins.
3. **Courier Dispatch & Batching:** Assign an `AVAILABLE` `Courier` timed to arrive near `readyAt` (Just-In-Time dispatch), optionally batching up to 2 nearby orders along the same route.
4. **Order State Machine:** Track `PLACED -> ACCEPTED -> PREPARING -> READY_FOR_PICKUP -> PICKED_UP -> DELIVERED` (or `CANCELLED` / `REJECTED`).
5. **Live Tracking & Proof of Delivery:** Stream courier GPS updates to the customer and record delivery confirmation (photo/PIN).

### Non-Functional Requirements
- **Strict State & Payment Consistency:** A rejected or unaccepted order (restaurant timeout) must automatically void/refund the payment hold.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x Friday dinner rush**, menu reads are served from CDN/Redis caches while order writes are partitioned by `restaurantId` / `cityZone`.
  - Under a **100x promo-code or rainstorm spike** (where order volume surges while courier supply drops), **circuit breakers + dynamic delivery-fee/ETA throttling + restaurant prep-capacity limits** shed or defer orders gracefully rather than letting orders sit `READY_FOR_PICKUP` getting cold for 90 minutes.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class OrderService {
        -OrderRepository orderRepo
        -RestaurantService restaurantService
        -CourierDispatchService dispatchService
        +placeOrder(cart, address, idempKey) Order
        +restaurantAccept(orderId, prepMinutes) Order
        +markReadyForPickup(orderId) Order
    }
    class Order {
        -UUID orderId
        -UUID customerId
        -UUID restaurantId
        -UUID courierId
        -OrderStatus status
        -List~OrderItem~ items
        -Instant estimatedReadyAt
        -BigDecimal totalAmount
    }
    class OrderItem {
        -UUID menuItemId
        -String name
        -int quantity
        -BigDecimal unitPrice
        -List~String~ customizations
    }
    class Courier {
        -UUID courierId
        -CourierStatus status
        -GeoPoint location
        -int activeOrderCount
    }
    class CourierDispatchService {
        -CourierAssignmentStrategy strategy
        +scheduleDispatch(Order) void
        +acceptDelivery(orderId, courierId) void
        +completeDelivery(orderId, proof) void
    }
    class CourierAssignmentStrategy {
        <<interface>>
        +selectCourier(Order, List~Courier~) Optional~Courier~
    }

    OrderService o-- Order
    Order "1" *-- "many" OrderItem
    OrderService --> CourierDispatchService
    CourierDispatchService --> CourierAssignmentStrategy
    CourierDispatchService o-- Courier
```

**Legend:** `OrderService` owns the customer-restaurant lifecycle, while `CourierDispatchService` decouples courier matching and route batching.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum OrderStatus {
    PLACED, ACCEPTED, PREPARING, READY_FOR_PICKUP, PICKED_UP, DELIVERED, REJECTED, CANCELLED
}
public enum CourierStatus { OFFLINE, AVAILABLE, ASSIGNED, DELIVERING }

public interface CourierAssignmentStrategy {
    Optional<Courier> selectCourier(Order order, List<Courier> candidates);
}

public interface OrderService {
    Order placeOrder(UUID customerId, UUID restaurantId, List<OrderItem> items,
                     GeoPoint deliveryAddress, String idempotencyKey);
    Order restaurantAccept(UUID orderId, int estimatedPrepMinutes);
    Order restaurantReject(UUID orderId, String reason);
    Order markReadyForPickup(UUID orderId);
}

public interface CourierDispatchService {
    void scheduleDispatch(Order order);
    void acceptDelivery(UUID orderId, UUID courierId);
    void markPickedUp(UUID orderId, UUID courierId);
    void markDelivered(UUID orderId, UUID courierId, String proofOfDelivery);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **State** | `OrderStatus` | Prevents invalid transitions (e.g., courier cannot `markPickedUp` before `ACCEPTED`/`READY_FOR_PICKUP`). |
| **Strategy** | `CourierAssignmentStrategy` (JIT Single-Order, Batched Two-Order) | Swaps dispatch heuristics without changing `CourierDispatchService`. |
| **Saga / Event-Driven** | `OrderPlaced -> PaymentAuthorized -> RestaurantAccepted -> CourierDispatched` | Coordinates three independent actors with compensating refunds on rejection/timeout. |
| **Observer** | `OrderEventPublisher` | Notifies customer app, restaurant tablet, and courier app asynchronously on state changes. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant C as Customer
    participant OS as OrderService
    participant R as Restaurant
    participant CD as CourierDispatchService
    participant K as Courier

    C->>OS: placeOrder(cart, idempKey)
    OS-->>C: Order(PLACED)
    OS->>R: notifyNewOrder(orderId)
    R->>OS: restaurantAccept(orderId, prep=20m)
    OS->>OS: status = ACCEPTED, readyAt = now+20m
    OS->>CD: scheduleDispatch(order)
    Note over CD,K: JIT dispatch triggered near readyAt - travelTime
    CD->>K: offerDelivery(orderId)
    K->>CD: acceptDelivery(orderId, courierId)
    R->>OS: markReadyForPickup(orderId)
    K->>CD: markPickedUp(orderId)
    K->>CD: markDelivered(orderId, photoProof)
    CD-->>C: Order(DELIVERED)
```

**Legend:** Just-In-Time (JIT) dispatch schedules courier matching based on `estimatedReadyAt - courierTravelTime` so food does not sit waiting and couriers do not idle at the restaurant.

---

## 6. Core Algorithms (Pseudocode / Java)

### Just-In-Time Courier Scoring & Batching Check
```java
public Optional<Courier> selectCourier(Order order, List<Courier> candidates) {
    Instant targetPickup = order.getEstimatedReadyAt();
    Courier best = null;
    double bestScore = Double.MAX_VALUE;

    for (Courier c : candidates) {
        if (c.getActiveOrderCount() >= 2) continue; // cap batch size at 2
        if (c.getActiveOrderCount() == 1 && !canBatchSameRestaurantOrRoute(c, order)) {
            continue;
        }
        Duration travelToRest = routingEngine.estimateTravelTime(c.getLocation(), order.getRestaurantLocation());
        Instant courierEta = Instant.now().plus(travelToRest);

        // Penalize both early arrival (courier waits) and late arrival (food cools)
        long waitSeconds = Math.max(0, Duration.between(courierEta, targetPickup).getSeconds());
        long foodWaitSeconds = Math.max(0, Duration.between(targetPickup, courierEta).getSeconds());
        double score = (waitSeconds * 0.5) + (foodWaitSeconds * 2.0) + (c.getActiveOrderCount() * 120.0);

        if (score < bestScore) {
            bestScore = score;
            best = c;
        }
    }
    return Optional.ofNullable(best);
}
```

---

## 7. Extension Points

1. **Multi-Order Batching:** Extend `canBatchSameRestaurantOrRoute` to evaluate detour time (`detour <= 8 min`) when a courier already carries 1 active order.
2. **Restaurant Throttling / Auto-Pause:** Track `activePreparingCount` per restaurant; if it exceeds `kitchenCapacity`, auto-increase `estimatedPrepMinutes` or temporarily pause new orders.
3. **Alcohol / Age-Restricted Delivery:** Add a `VerificationRequirement` flag on `Order` that forces ID-scan confirmation before `markDelivered` succeeds.

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Order State Lock:** State transitions (`accept`, `cancel`, `markReady`, `assignCourier`) acquire an optimistic version check (`version` column) or per-`orderId` lock so a customer cancelling at the exact millisecond a restaurant accepts resolves deterministically.
- **Courier Capacity Guard:** `acceptDelivery` atomically checks and increments `Courier.activeOrderCount < maxBatchSize` under a per-`courierId` lock to prevent over-assigning a courier.
- **100x Rainstorm / Promo Spike:** When `pendingUnassignedOrders / availableCouriers` exceeds a threshold in a zone, apply **zone-level backpressure** (hide far-away restaurants, raise minimum order / dynamic delivery fee, or temporarily pause new orders) so the dispatch queue does not collapse.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Cancel vs Accept Race** | Customer cancels while restaurant simultaneously calls `restaurantAccept` | First to commit wins; loser gets `InvalidOrderStateException`. |
| **Restaurant Timeout** | Restaurant does not respond within 5 minutes of `PLACED` | Order auto-transitions to `CANCELLED` and payment hold is voided. |
| **Batching Cap** | Courier already has 2 active orders | `selectCourier` skips courier; `acceptDelivery` rejects with `CourierCapacityExceededException`. |
| **JIT Scoring** | Courier A arrives 10m early vs Courier B arrives 1m after `readyAt` | Courier B preferred if food-wait penalty is lower than idle-wait cost, or vice versa per weights. |
| **Idempotency** | Retry `placeOrder` with same `idempotencyKey` | Returns existing `Order` without double-charging. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. Why dispatch the courier based on `estimatedReadyAt` instead of immediately when the order is placed?</summary>

If a pizza takes 25 minutes to bake and a courier is 3 minutes away, immediate dispatch wastes 22 minutes of courier capacity. Scheduling dispatch for `estimatedReadyAt - travelTime` maximizes courier utilization and keeps food hot.
</details>

<details>
<summary>2. What if the restaurant marks an order `READY_FOR_PICKUP` 10 minutes earlier than `estimatedReadyAt`?</summary>

`markReadyForPickup` emits an `OrderReadyEarlyEvent` that immediately wakes the `CourierDispatchService` to pull forward dispatch (or re-match to a closer courier if none has been assigned yet).
</details>

<details>
<summary>3. How do you handle a menu item going out of stock *after* the customer placed the order?</summary>

Support a `PARTIAL_MODIFICATION` or `SUBSTITUTION_PENDING` sub-state where the restaurant proposes a replacement or removes the item, adjusts `totalAmount` (partial capture/refund), and notifies the customer.
</details>

<details>
<summary>4. How do you prevent a courier from marking `DELIVERED` without actually visiting the customer's address?</summary>

Validate geofence proximity (`distance(courierLocation, deliveryAddress) <= 150m`) inside `markDelivered` and require either a customer-provided 4-digit PIN or a photo proof-of-delivery.
</details>

<details>
<summary>5. How do you scale menu reads during a 100x Super Bowl / promo spike?</summary>

Menus change infrequently compared to order volume. Serve menus from edge CDN + Redis with short TTLs (`60s`), and invalidate only the specific `restaurantId` cache key when a manager toggles an item out of stock.
</details>

---

**Navigation:** [Prev: Ride-Sharing LLD: Matching & Trips](./15-ride-sharing-lld-matching-and-trips.md) | [Module Index](./README.md) | [Next: Snake and Ladder / Monopoly](./17-snake-and-ladder-or-monopoly.md)
