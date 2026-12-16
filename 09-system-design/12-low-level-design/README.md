# 12 — Low-Level Design (LLD)

> Object-oriented domain modeling, SOLID principles in practice, GoF design patterns, and concurrency/locking invariants for classic LLD interviews and single-node/in-process systems.

| Metadata | Value |
| :--- | :--- |
| **Module** | `12-low-level-design` |
| **Notes** | 20 (`00`–`19`) |
| **Primary Sketch Language** | Java (interfaces, records, enums, and core algorithm sketches) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Status** | Complete |

---

## How to Use This Module

- **Do not duplicate theory:** Pattern definitions and SOLID foundations live in [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md). Each note here focuses on **domain modeling, interface boundaries, concurrency invariants, and burst/contention behavior** (10x–100x load).
- **Start with `00`** to internalize the 45-minute LLD interview loop (clarify -> entities -> interfaces -> patterns -> concurrency -> edge cases).
- **Study by theme:**
  - **State & Physical/Hardware Control:** `01`, `02`, `03`, `07`, `17`
  - **In-Memory Infrastructure & Concurrency:** `04`, `05`, `09`, `10`, `11`, `19`
  - **Booking, Ledger & Marketplace Domains:** `06`, `08`, `12`, `13`, `14`, `15`, `16`
  - **Extensibility & Query Engines:** `18`

---

## Module Index (`00`–`19`)

| # | Note | Core Patterns | Primary Concurrency / Scale Focus |
| :--- | :--- | :--- | :--- |
| `00` | [LLD Methodology & SOLID Review](./00-lld-methodology-and-solid-review.md) | SOLID, GRASP, Composition | 45-min interview rubric & lock-granularity checklist |
| `01` | [Parking Lot System](./01-parking-lot-system.md) | Strategy, Factory, Observer | Concurrent gate entry/exit, spot-allocation locking |
| `02` | [Elevator Control System](./02-elevator-control-system.md) | State, Strategy (SCAN/LOOK), Command | Multi-car dispatch, request-queue synchronization |
| `03` | [Vending Machine (State Pattern)](./03-vending-machine-state-pattern.md) | State, Strategy, Chain of Responsibility | Atomic dispense-and-change, invalid-transition guards |
| `04` | [In-Process Rate Limiter](./04-rate-limiter-in-process.md) | Strategy, Factory | Lock-free CAS token bucket, striped sliding-window |
| `05` | [LRU and LFU Cache Implementation](./05-lru-and-lfu-cache-implementation.md) | Facade, Strategy (Eviction) | Striped `ReentrantLock` / `ReadWriteLock`, O(1) eviction |
| `06` | [Splitwise Expense Sharing](./06-splitwise-expense-sharing.md) | Strategy, Factory, Command | Group-level locking, min-cash-flow debt simplification |
| `07` | [Chess / Tic-Tac-Toe Game Engine](./07-chess-or-tic-tac-toe-game-engine.md) | Command (Undo), Strategy, State | Turn serialization, immutable move snapshots |
| `08` | [Movie Ticket Booking Concurrency](./08-movie-ticket-booking-concurrency.md) | State, Strategy, Observer | Two-phase seat hold (`HOLD` -> `BOOKED`), TTL expiry |
| `09` | [In-Memory Pub/Sub Message Broker](./09-pub-sub-message-broker-in-memory.md) | Observer, Strategy, Proxy | Per-partition/subscriber queues, slow-consumer backpressure |
| `10` | [Task Scheduler and Thread Pool](./10-task-scheduler-and-thread-pool.md) | Command, Producer-Consumer, Strategy | `DelayQueue` / timing wheel, graceful shutdown |
| `11` | [Logger and Log Appender Framework](./11-logger-and-log-appender-framework.md) | Singleton, Strategy, Chain, Decorator | Async ring-buffer logging, drop vs block under burst |
| `12` | [Library Management System](./12-library-management-system.md) | Repository, Strategy, Observer | Book-copy reservation, optimistic versioning on checkout |
| `13` | [Hotel Management and Room Booking](./13-hotel-management-and-room-booking.md) | State, Strategy, Factory | Interval overlap locking, overbooking guardrails |
| `14` | [Car Rental System](./14-car-rental-system.md) | State, Strategy, Builder | Fleet-tier allocation, return-damage state machine |
| `15` | [Ride-Sharing LLD: Matching & Trips](./15-ride-sharing-lld-matching-and-trips.md) | Strategy, State, Observer | Spatial grid matching, atomic driver-offer acceptance |
| `16` | [Food Delivery LLD: Orders & Couriers](./16-food-delivery-lld-orders-and-couriers.md) | State, Observer, Strategy | Order-courier saga states, kitchen-capacity throttling |
| `17` | [Snake & Ladder / Monopoly](./17-snake-and-ladder-or-monopoly.md) | State, Strategy, Command | Turn loop, board-cell polymorphism |
| `18` | [Unix File Search (Specification Pattern)](./18-unix-file-search-specification-pattern.md) | Specification, Composite, Visitor | Streaming directory traversal, bounded recursion |
| `19` | [Circuit Breaker and Retry Policy LLD](./19-circuit-breaker-and-retry-policy-lld.md) | State, Decorator, Strategy | Lock-free state transitions, half-open probe gating |

---

**Navigation:** [Track Home](../README.md) | [Prev: Technology Deep Dives](../11-technology-deep-dives/README.md) | [Start: 00 LLD Methodology](./00-lld-methodology-and-solid-review.md)
