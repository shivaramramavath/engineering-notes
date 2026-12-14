# System Design Fundamentals

> **Scope:** Core distributed systems concepts, scalability patterns, back-of-the-envelope capacity math, reliability/observability, and structured interview blueprints—written for conceptual mastery and technical interviews.

---

## Learning Outcomes
By completing this module, you will be able to:
- Reason quantitatively about **latency, throughput, p99 tail amplification, and Little's Law**.
- Design scalable multi-tier architectures using **load balancers, distributed caches, read replicas, and sharded databases**.
- Evaluate **CAP / PACELC consistency trade-offs**, quorum math, and conflict resolution strategies.
- Decouple services with **message queues**, **transactional outbox**, **idempotency keys**, and **rate limiters**.
- Run **back-of-the-envelope QPS, bandwidth, and storage estimations** in under 5 minutes.
- Apply **SLIs/SLOs/SLAs, circuit breakers, bulkheads, and observability** to prevent cascading failures.

---

## Prerequisites
- Basic familiarity with HTTP, relational databases, and data structures.
- Cross-references for deeper implementation details:
  - SQL & indexing practice -> [`../../01-languages/sql/`](../../01-languages/sql/)
  - Networking & reverse proxies -> [`../../04-devops/nginx/`](../../04-devops/nginx/)

---

## Module Contents

| # | Topic | Level | Importance *(Editorial)* | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Scalability Basics](./00-scalability-basics.md) | Beginner | Core | Complete |
| `01` | [Load Balancing](./01-load-balancing.md) | Beginner | Core | Complete |
| `02` | [Caching](./02-caching.md) | Beginner | Core | Complete |
| `03` | [Databases at Scale](./03-databases-at-scale.md) | Intermediate | Core | Complete |
| `04` | [CAP Theorem & Consistency Models](./04-cap-and-consistency.md) | Intermediate | Core | Complete |
| `05` | [Message Queues & Async Processing](./05-message-queues.md) | Intermediate | Core | Complete |
| `06` | [API Design Basics](./06-api-design-basics.md) | Beginner | Core | Complete |
| `07` | [Rate Limiting](./07-rate-limiting.md) | Intermediate | Core | Complete |
| `08` | [Back-of-the-Envelope Estimation](./08-back-of-the-envelope-estimation.md) | Intermediate | Core | Complete |
| `09` | [Reliability & Observability](./09-reliability-and-observability.md) | Intermediate | Core | Complete |
| `10` | [Common Design Question Outlines](./10-common-design-questions-outlines.md) | Advanced | Core | Complete |
| `11` | [System Design Interview Bank](./11-interview-bank/README.md) | All Levels | Core | Complete |

---

## Recommended Next Steps
- Practice timed 45-minute mock designs using [`10-common-design-questions-outlines.md`](./10-common-design-questions-outlines.md).
- Drill the **30 rapid-fire one-liners** and **65+ graded Q&As** in [`11-interview-bank/00-system-design-interview-bank.md`](./11-interview-bank/00-system-design-interview-bank.md).
