# [Pattern Name]

> **Intent:** [One-line summary of the problem solved and the core mechanical pattern.]

| Attribute | Value |
| :--- | :--- |
| **Level** | [Beginner / Intermediate / Advanced] |
| **Area** | [Backend / Frontend / Both] |
| **Prerequisites** | [Relative links to prerequisite notes] |
| **Datastores** | [e.g. SQL (Postgres/MySQL/SQLite), Redis, MongoDB, DynamoDB, or Client State] |
| **Estimated Time** | [e.g. 20–30 min] |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem
[Concrete real-world scenario, user/business impact, and what breaks at scale.]

## 2. The Naive Approach (and Why It Fails)
```pseudo
// Naive approach (e.g. check-then-act)
```
[Explain the race condition, extra round trips, or duplicate side effects.]

## 3. Forces and Constraints
- [Concurrency, latency budget, consistency, failure handling, UX constraints.]

## 4. The Pattern
[Plain-English explanation + structural diagram.]

```mermaid
flowchart LR
    Client --> API --> Store
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode
```pseudo
INTERFACE ExampleStore
    // Port definition
END INTERFACE

FUNCTION handleRequest(store, input)
    // Fixed one-hit or atomic logic
END FUNCTION
```

### JavaScript Implementation & Explanation
```js
// Dependency-free Ports & Adapters JavaScript (ES2024+)
export async function handleRequest(store, input) {
  return store.executeAtomically(input);
}
```
**How it works:**
- Injects `store` as a port interface so storage can be swapped without changing business logic.
- Performs validation and persistence in a single atomic round trip.

## 6. Sequence Diagram
```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant S as Store
    participant Q as Queue
    C->>A: Request
    A->>S: Atomic operation
    S-->>A: Result
    A-->>C: Response
```

## 7. Data Model & Constraints Required
```sql
-- Required tables, UNIQUE indexes, version columns, or keys
```

## 8. Trace Tables (Naive vs Fixed)
**Naive (Race):**
| Step | Request A | Request B | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | ... | ... | ... | ... |

**Fixed (Atomic / One-Hit):**
| Step | Request A | Request B | Store State | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | ... | ... | ... | ... |

## 9. Round Trips, Locks & Consistency Level
- **Naive round trips:** N
- **Fixed round trips:** 1 (or stated)
- **Locking / Isolation:** [Unique index lock / row lock / CAS / `READ COMMITTED`]
- **Observed verification:** [Observed SQLite 3.50.4 / verified datastore behavior]

## 10. Failure Modes & Edge Cases
| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Client retry / duplicate** | ... | ... |
| **Network timeout** | ... | ... |
| **Partial failure** | ... | ... |
| **Clock skew** | ... | ... |
| **Replica lag** | ... | ... |

## 11. Security & Privacy Notes
- [Threats, mitigations, PII/log hygiene.]

## 12. Datastore Variants
| Datastore | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **PostgreSQL** | ... | ... |
| **MySQL** | ... | ... |
| **SQLite** | ... | ... |
| **MongoDB** | ... | ... |
| **DynamoDB** | ... | ... |
| **Redis** | ... | ... |

## 13. Test Checklist
| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Happy path | ... | ... |
| Concurrent duplicate | ... | ... |
| Timeout & retry | ... | ... |

## 14. When NOT to Use It
- [Cases where simpler alternatives suffice.]

## 15. Related Patterns
- [Cross-links within `06-project-patterns/` and sibling tracks (`08-solid-design-patterns`, `01-languages/sql`, etc.).]

## 16. Interview Questions
<details>
<summary>1. [Question]</summary>
[Answer]
</details>

## 17. Exercises
<details>
<summary>Exercise 1: [Title]</summary>
```pseudo
// Worked pseudocode solution
```
</details>

## 18. Summary
- [3–5 crisp takeaways.]

## 19. Further Reading
- [Verified URLs only]

---

| Previous | Section Index | Next |
| :--- | :--- | :--- |
| [Prev](...) | [Module README](./README.md) | [Next](...) |
