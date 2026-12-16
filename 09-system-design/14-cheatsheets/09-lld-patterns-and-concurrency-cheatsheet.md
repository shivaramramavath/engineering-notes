# 09 — LLD Patterns & Concurrency Cheatsheet

> SOLID principles, GoF design patterns map, concurrency primitives, lock-free vs Actor vs CSP, and thread-pool sizing.

---

## 1. SOLID Principles (1-Line Interview Triggers)

| Principle | Core Rule | System / LLD Example |
| :--- | :--- | :--- |
| **S** — Single Responsibility | One reason to change | Separate `OrderValidator`, `PaymentGateway`, `OrderRepository` |
| **O** — Open/Closed | Open for extension, closed for modification | Add new `DiscountStrategy` without editing `CheckoutService` |
| **L** — Liskov Substitution | Subtypes must honor parent contracts | `ReadOnlyCache` shouldn't inherit `WritableCache` and throw `UnsupportedOp` |
| **I** — Interface Segregation | Small role-specific interfaces | Split `Reader` and `Writer` instead of bloated `StorageClient` |
| **D** — Dependency Inversion | Depend on abstractions, not concretions | Inject `RateLimiter` interface into `ApiGateway` |

---

## 2. GoF Patterns Quick Map (High-Frequency LLD)

| Pattern | Category | When to Reach For It | Classic LLD Problem |
| :--- | :--- | :--- | :--- |
| **Strategy** | Behavioral | Swap algorithms at runtime | Pricing rules, eviction policies (`LRU`/`LFU`), payment methods |
| **Factory / Abstract Factory** | Creational | Decouple object creation from caller | Notification channels (`Email`/`SMS`/`Push`), DB drivers |
| **Singleton (Thread-Safe)** | Creational | Single shared config/pool (prefer DI) | Connection pool manager, metrics registry |
| **Builder** | Creational | Complex immutable object with optional fields | HTTP request, query builder, rate-limit config |
| **Observer / Pub-Sub** | Behavioral | Notify N subscribers on state change | Stock ticker, elevator/parking display, event bus |
| **Decorator** | Structural | Stack behaviors dynamically without subclassing | Adding retry, logging, caching around `HttpClient` |
| **Adapter** | Structural | Wrap incompatible 3rd-party API | Unifying Stripe & PayPal behind `PaymentProcessor` |
| **State** | Behavioral | Clean transitions instead of giant `if/switch` | Vending machine, order lifecycle, circuit breaker (`Closed/Open/Half`) |
| **Command** | Behavioral | Encapsulate request for queue/undo/retry | Job queue task, undoable editor action |

---

## 3. Concurrency Primitives & Latency Cost

| Primitive | Cost (Uncontended) | Use Case | Contention Risk |
| :--- | :--- | :--- | :--- |
| **Atomic / CAS** | `~5–15 ns` | Counters, flags, lock-free ring buffers | Cache-line bouncing across cores (`false sharing`) |
| **Mutex** | `17–25 ns` | Short critical sections (`< 1 us`) | Thread blocking & priority inversion under high contention |
| **RWLock** | `~25–40 ns` | Read-heavy (`> 90%`), rare writes | Writer starvation if readers continuously overlap |
| **Semaphore** | `~25–50 ns` | Bounding concurrency (`max N` permits) | Deadlock if permits aren't released in `finally`/`defer` |
| **Condition Variable** | Syscall on wait | Producer-consumer bounded queues | Spurious wakeups (always check predicate in `while` loop) |

---

## 4. Concurrency Models Decision Tree

```mermaid
flowchart TD
    A["Choose Concurrency Model"] --> B{"CPU-bound parallel compute?"}
    B -->|Yes| TP["Fixed Thread Pool (N_cores + 1)<br/>+ Work Stealing"]
    B -->|No| C{"10K+ concurrent I/O conns?"}
    C -->|Yes| EV["Async Event Loop / Virtual Threads<br/>(Netty, Tokio, Go, Java 21+)"]
    C -->|No| D{"Isolated stateful entities?"}
    D -->|Yes| ACT["Actor Model / CSP Channels<br/>(Akka, Erlang, Go channels)"]
    D -->|No| LK["Shared State + Fine-Grained Locks<br/>/ Striping (ConcurrentHashMap)"]
```
*Legend: Never block an async event loop with synchronous DB/disk calls; use lock striping or actors to eliminate shared-lock contention.*

---

## 5. Thread-Pool Sizing & 10x–100x Spike Behavior

- **CPU-Bound Pool:** `Threads = N_cores + 1` (more threads only add context-switch overhead).
- **Blocking I/O Pool:** `Threads = N_cores * (1 + Wait_time / Service_time)` (or size via Little's Law: `L = lambda * W`).
- **Bounded Queue Rule:** Always bound thread-pool queues (`e.g., 100–1,000`). Unbounded queues (`LinkedBlockingQueue` default) hide overload until the JVM/process OOMs.

| Spike Scenario | Concurrency Failure Mode | Mitigation |
| :--- | :--- | :--- |
| **10x Contention Spike** | Coarse global lock serializes all cores; throughput drops below single-thread speed | **Lock striping** (e.g., `64` shards), `LongAdder` / sharded counters, RCU / copy-on-write |
| **100x Slow-Downstream Spike** | Blocking I/O threads stall waiting on `30 s` timeouts -> pool exhausts -> health checks fail | Bulkhead pools per dependency, async non-blocking I/O, strict timeouts + `503` rejection |
| **Deadlock Under Load** | Two locks acquired in opposite orders (`A -> B` vs `B -> A`) only surface at high concurrency | Enforce **global lock ordering** (e.g., sort account IDs before locking) + lock-acquisition timeouts |

---

## 6. Quick Failure-Mode Checklist
- **Holding a lock across a network/DB call?** Blocks all other threads for milliseconds; compute outside the lock, swap state inside.
- **Sharing a single atomic counter across 64 cores?** Pad to `64 B` cache lines or use striped counters (`LongAdder`).
- **Unbounded goroutines / tasks on 100x spike?** Use a semaphore / worker pool to enforce backpressure.

---

**Navigation:** [Previous: 08 Networking & Protocols Cheatsheet](./08-networking-and-protocols-cheatsheet.md) | [Module Index](./README.md) | [Next: Track Home](../README.md)
