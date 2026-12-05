# [End-to-End Flow Name]

> **Intent:** [One-line summary of the end-to-end user & system flow across browser, API, database, Redis, and queue.]

| Attribute | Value |
| :--- | :--- |
| **Level** | [Intermediate / Advanced] |
| **Area** | Both (Frontend + Backend + Store + Queue) |
| **Prerequisites** | [Relative links] |
| **Datastores** | [Primary SQL DB, Redis, Queue] |
| **Estimated Time** | [25–35 min] |
| **Status** | Complete |

---

## 1. Flow Overview & Requirements
[User goal, invariants, latency/consistency requirements.]

## 2. End-to-End Sequence Diagram
```mermaid
sequenceDiagram
    participant B as Browser / Client
    participant A as API Server
    participant D as Primary DB
    participant R as Redis
    participant Q as Queue / Worker
    B->>A: Action (with Idempotency-Key)
    A->>D: One-DB-hit / Atomic TX
    D-->>A: Result
    A-->>B: HTTP Status + Payload
    Q->>D: Async side effects
```

## 3. One-Database-Hit & Idempotency Choices Explained
- [Why specific steps are synchronous in 1 DB hit vs deferred to Redis/Queue.]

## 4. Pseudocode Per Tier
### Client / UI State Machine
```pseudo
// UI state transitions & retry/idempotency handling
```
### API & Service Layer
```pseudo
// Interface-driven handler
```
### Store & Worker
```sql
-- Atomic SQL / Outbox
```

## 5. Failure Matrix
| Step | Failure | Client Sees | System Recovery |
| :--- | :--- | :--- | :--- |
| ... | ... | ... | ... |

## 6. Test Checklist
| Scenario | Expected Outcome |
| :--- | :--- |
| ... | ... |

## 7. Related Patterns & Flows
- [Links]

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Prev](...) | [End-to-End Flows](./README.md) | [Next](...) |
