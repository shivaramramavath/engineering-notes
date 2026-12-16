# LLD Methodology & SOLID Review (Low-Level Design)

> A repeatable 45-minute framework for turning ambiguous product prompts into clean, extensible, thread-safe object-oriented designs.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) — Methodology |
| **Primary Sketch Language** | Java (interfaces, records, enums) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 20 minutes |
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

In an LLD interview (45–60 minutes), jumping straight into classes is the #1 failure mode. Instead, spend the first **5 minutes** bounding scope:

### Functional Scoping Checklist
- **Actors & Entry Points:** Who calls the system? (Users, hardware sensors, admin APIs, background timers).
- **Core Happy Path:** What are the 3–5 primary operations? (e.g., `park()`, `exit()`, `reserve()`).
- **State Transitions:** Which entities have lifecycles? (e.g., `AVAILABLE -> HELD -> BOOKED -> CANCELLED`).
- **Out of Scope:** Explicitly defer persistence (SQL/Redis), network RPC, UI, and auth unless asked—focus on **in-memory domain model + clean repository/storage interfaces**.

### Non-Functional & Burst Requirements
- **Thread Safety:** Multiple callers/threads mutating shared state concurrently (e.g., two gates, two users booking the last seat).
- **Extensibility (OCP):** Adding a new pricing rule, vehicle type, or eviction policy must not require rewriting core orchestrators.
- **10x / 100x Load & Unexpected Traffic:** Even in-process LLD systems experience bursty contention (flash-crowd seat booking, retry storms hitting a rate limiter, slow subscribers in a pub/sub broker). Every design must specify **lock granularity**, **backpressure/shedding**, and **bounded memory**.

---

## 2. Class Diagram (Mermaid)

The canonical LLD layered skeleton separates **API/Facade**, **Domain Services**, **Pluggable Policies (Strategies)**, and **Thread-Safe State/Repositories**:

```mermaid
classDiagram
    class ServiceFacade {
        -Repository repo
        -PolicyStrategy policy
        +execute(Command) Result
    }
    class PolicyStrategy {
        <<interface>>
        +evaluate(Context) Decision
    }
    class DomainEntity {
        -EntityId id
        -EntityState state
        +transitionTo(EntityState)
    }
    class Repository {
        <<interface>>
        +findById(EntityId) Optional~DomainEntity~
        +save(DomainEntity)
    }
    class EventPublisher {
        <<interface>>
        +publish(DomainEvent)
    }

    ServiceFacade --> Repository : persists via
    ServiceFacade --> PolicyStrategy : delegates rules
    ServiceFacade --> EventPublisher : notifies
    Repository o-- DomainEntity : manages
```

*Legend: `ServiceFacade` orchestrates use cases without owning business rules; `PolicyStrategy` isolates volatile rules; `Repository` decouples storage; `DomainEntity` enforces state invariants.*

---

## 3. Interfaces & Relationships (Java Sketches)

For canonical SOLID definitions and examples, see [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md). Below is how each SOLID principle maps directly to LLD interface design:

```java
// 1. SRP + Value Objects: immutable identifiers prevent primitive obsession
public record EntityId(String value) {}

// 2. OCP + Strategy: add new pricing/matching rules without editing the service
public interface PricingStrategy {
    long calculateCents(BookingContext ctx);
}

// 3. ISP: split read-only queries from mutating commands
public interface ReadRepository<T, ID> {
    Optional<T> findById(ID id);
}

public interface WriteRepository<T, ID> {
    void save(T entity);
}

// 4. DIP: high-level orchestrator depends on abstractions, not concrete DB/lock impls
public interface Clock {
    long nowMillis();
}
```

### SOLID Quick-Check Before Coding
| Principle | LLD Failure Smell | Fix |
| :--- | :--- | :--- |
| **SRP** | `ParkingLot` calculates fees, prints receipts, and manages spots. | Extract `PricingStrategy`, `TicketPrinter`, `FloorManager`. |
| **OCP** | `switch (vehicleType)` scattered across 5 classes. | Polymorphic `SpotType` / `PricingStrategy` registry. |
| **LSP** | `ElectricSpot extends Spot` throws `UnsupportedOperationException` on `park()`. | Model capabilities via composition (`ChargerAddon`) or `canFit(Vehicle)`. |
| **ISP** | `PaymentProcessor` forces `CashProcessor` to implement `refundToCard()`. | Split `Payable` and `Refundable` or return `PaymentResult`. |
| **DIP** | `System.currentTimeMillis()` hardcoded inside TTL checks. | Inject `Clock` so tests are deterministic. |

---

## 4. Design Patterns Used & Why

| Pattern | When to Reach for It in LLD | Common Over-Engineering Trap |
| :--- | :--- | :--- |
| **Strategy** | Interchangeable algorithms (pricing, elevator scheduling, eviction, rate limiting). | Creating strategies for rules that never vary. |
| **State** | Entity behavior changes drastically by lifecycle state (Vending Machine, Circuit Breaker). | Using State for a simple 2-value boolean flag. |
| **Factory / Abstract Factory** | Constructing polymorphic families (Vehicle/Spot, Payment methods, Notifications). | Adding factories when a single constructor suffices. |
| **Observer / Pub-Sub** | Decoupling side effects (notifications, audit logs, metrics) from core transactions. | Synchronous observers blocking the critical lock! |
| **Command** | Undo/redo (Chess, Splitwise), queued execution (Task Scheduler). | Wrapping trivial 1-line calls in Command objects. |
| **Decorator** | Composable behaviors (Logger formatting, Retry + CircuitBreaker). | Deep decorator stacks that obscure debugging. |

---

## 5. Key Flows (Sequence Diagram)

A standard 45-minute LLD interview timeline:

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer

    Note over C,I: 0-5 min: Clarify scope, actors, constraints
    C->>I: Confirm core use cases & out-of-scope items
    I-->>C: Agree on MVP + concurrency requirement

    Note over C,I: 5-15 min: Domain Model & Interfaces
    C->>I: Propose entities, states, Strategy/Repository interfaces

    Note over C,I: 15-30 min: Core Algorithms & Patterns
    C->>I: Walk through happy path + key pattern interactions

    Note over C,I: 30-40 min: Concurrency, Locks & Edge Cases
    C->>I: Define lock granularity, CAS/TTL, deadlock avoidance

    Note over C,I: 40-45 min: 10x/100x Spike & Extensions
    C->>I: Explain striping, backpressure, new-feature OCP fit
```

*Legend: Budget at least 10 minutes for concurrency and edge cases—that is where senior vs mid-level LLD candidates separate.*

---

## 6. Core Algorithms (Pseudocode / Java)

### Lock-Granularity Decision Matrix
When designing any in-process concurrent component, pick the **narrowest lock** that preserves the invariant:

```java
// Anti-pattern: Coarse global lock serializes unrelated keys/floors/groups
public synchronized Result process(String key) { ... }

// Pattern 1: Striped Locks (e.g., LRU Cache, Rate Limiter)
// N independent locks indexed by (key.hashCode() & (stripes - 1))
ReentrantLock lock = stripes[Math.floorMod(key.hashCode(), stripes.length)];

// Pattern 2: Entity-Level Lock with Canonical Ordering (e.g., Transfer, Splitwise)
// Always acquire lock(min(idA, idB)) before lock(max(idA, idB)) to prevent deadlock.

// Pattern 3: CAS / Optimistic Versioning (e.g., Seat Hold, Token Bucket)
// Retry loop on AtomicReference or version column; zero blocking on read path.
```

---

## 7. Extension Points

Every LLD design should explicitly name **2–3 realistic future requirements** and verify that adding them touches **only new classes + wiring**:
1. **New Rule / Policy:** Implement `PricingStrategy` or `MatchingStrategy` and register it.
2. **New Storage Backend:** Implement `Repository` (e.g., `InMemorySeatRepo` -> `JdbcSeatRepo`) without changing domain services.
3. **Async Side Effects:** Swap synchronous `EventPublisher` for an async bounded-queue dispatcher.

---

## 8. Concurrency & Thread-Safety Considerations

1. **Never hold locks across I/O or external callbacks:** Compute decisions under the lock, release the lock, then emit events or call payment gateways.
2. **Deadlock Prevention:**
   - Single-lock acquisition where possible.
   - Strict total lock ordering (e.g., sort `seatIds` or `accountIds` before locking).
   - Bounded `tryLock(timeout)` for fallible operations.
3. **Behavior Under 10x / 100x Load & Unexpected Traffic:**
   - **Lock Contention Collapse:** A single `synchronized` method collapses at ~10x threads due to context switching. Fix via **lock striping** (64–256 shards) or **lock-free CAS** (`AtomicLong` / `AtomicReference`).
   - **Thundering Herd on Expiry:** If 10,000 seat holds or cache keys expire simultaneously, jitter TTLs and use single-flight / per-key locks.
   - **Unbounded Queues = OOM:** Always bound internal queues (`ArrayBlockingQueue`) and define a **shedding policy** (`CallerRuns`, `DropOldest`, or `Reject` with `429`/`503`).

---

## 9. Test Cases

Every LLD solution should be verifiable with four test categories:
1. **Happy Path:** Standard lifecycle from creation to completion.
2. **Boundary / Invalid Input:** Null IDs, negative amounts, full capacity, invalid state transitions.
3. **Concurrency Stress Test:** `ExecutorService` with `CountDownLatch` launching $N$ threads racing for 1 resource (assert `successCount == 1`).
4. **Deterministic Time Test:** Inject fake `Clock` to verify TTL expiry, rate-limit refill, and late-fee calculation without `Thread.sleep()`.

---

## 10. Interview Follow-Ups

<details>
<summary>1. How do you know when you are over-engineering an LLD?</summary>

If you create an interface with only one implementation *and* no foreseeable variation (e.g., `IUserNameFormatter` for `first + " " + last`), you are over-engineering. Use interfaces at **real seams**: volatile business rules (pricing, matching), external boundaries (clock, payment, storage), and concurrency primitives.

</details>

<details>
<summary>2. When should you prefer Composition over Inheritance in LLD?</summary>

Almost always—especially when entities have orthogonal axes of variation. For example, a `ParkingSpot` with an `EVCharger` and `CoveredRoof` explodes into $2 \times 2 \times 3 = 12$ subclasses under inheritance, but stays 1 class + capability flags/components under composition.

</details>

<details>
<summary>3. In-memory `ConcurrentHashMap` vs `ReentrantLock` — when is `ConcurrentHashMap` NOT enough?</summary>

`ConcurrentHashMap` makes single-key operations (`put`, `computeIfAbsent`) atomic, but **multi-key invariants** (e.g., moving a node between two doubly-linked list buckets in LFU, or reserving 3 adjacent movie seats atomically) require explicit locking or CAS over a combined state object.

</details>

<details>
<summary>4. How does your in-process LLD evolve into a distributed system?</summary>

Because we depend on `Repository` and `EventPublisher` interfaces (DIP):
- In-memory `ConcurrentHashMap` -> Redis / PostgreSQL with `SELECT ... FOR UPDATE` or optimistic `version` column.
- In-process `ReentrantLock` -> Distributed lease / fencing token or DB row lock.
- In-process `BlockingQueue` -> Kafka / SQS topic.

</details>

<details>
<summary>5. What happens if an `Observer` throws an exception or hangs?</summary>

If observers run synchronously inside the publisher's lock or transaction, one slow observer stalls all callers (cascading failure). Always publish events **after** releasing domain locks, isolate failures per subscriber (`try/catch`), and dispatch via a bounded async executor.

</details>

---

**Navigation:** [Prev: Technology Deep Dives](../11-technology-deep-dives/README.md) | [Module Index](./README.md) | [Next: 01 Parking Lot System](./01-parking-lot-system.md)
