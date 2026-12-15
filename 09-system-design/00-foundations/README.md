# Module 00: System Design Foundations

> Core mental models, structured answering frameworks, requirement classification, capacity math, and traffic-shape literacy required before designing any distributed system.

---

## Learning Outcomes
By completing this module, you will be able to:
- Decompose any production architecture into the **Edge/Ingress**, **Compute/Application**, and **Data/State** layers.
- Run a **45-minute structured system design** from requirements to 100x scaling and failure modes without missing critical bottlenecks.
- Translate **Functional** and **Non-Functional Requirements** (SLAs, p99 latency, durability, consistency) into concrete architectural choices.
- Perform **back-of-the-envelope capacity estimations** (QPS, peak multipliers, storage, bandwidth, shards, and Little's Law concurrency) in under 5 minutes.
- Reason quantitatively about **hardware latencies**, **tail latency amplification**, **stateless vs stateful scaling**, and **unexpected traffic spikes** (viral loads, flash crowds, retry storms).

---

## Prerequisites & Cross-References
- **CS & System Design Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **Implementation Patterns (Idempotency, Caching, Queues, Auth):** [`../../06-project-patterns/README.md`](../../06-project-patterns/README.md)
- **Infrastructure & Reverse Proxies (Nginx, Docker, AWS, Linux):** [`../../04-devops/README.md`](../../04-devops/README.md)
- **SQL & Relational Indexing:** [`../../01-languages/sql/README.md`](../../01-languages/sql/README.md)

---

## Module Contents

| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [What Is System Design & the Three Layers](./00-what-is-system-design-and-the-three-layers.md) | Beginner | Trade-offs, Edge/Compute/Data layers, 10x–100x scaling | Complete |
| `01` | [The Answering Framework](./01-the-answering-framework.md) | Beginner | 9-step 45-minute blueprint & time-boxing | Complete |
| `02` | [Functional vs Non-Functional Requirements](./02-functional-vs-non-functional-requirements.md) | Beginner | FRs, NFRs, SLAs, serial/parallel availability math | Complete |
| `03` | [Back-of-the-Envelope Estimation](./03-back-of-the-envelope-estimation.md) | Intermediate | QPS, peak, storage, bandwidth, shards, Little's Law | Complete |
| `04` | [Numbers Every Engineer Should Know](./04-numbers-every-engineer-should-know.md) | Beginner | Modern hardware latencies (L1/RAM/NVMe/network/LLM) | Complete |
| `05` | [Latency, Throughput, Bandwidth & Little's Law](./05-latency-throughput-bandwidth-and-littles-law.md) | Intermediate | Tail percentiles, concurrency, queue buildup | Complete |
| `06` | [Availability, Reliability, Durability & Nines](./06-availability-reliability-durability-and-nines.md) | Beginner | Nines math, serial vs parallel availability, RPO/RTO | Complete |
| `07` | [SLO, SLI, SLA & Error Budgets](./07-slo-sli-sla-and-error-budgets.md) | Intermediate | Reliability targets, burn rates, release velocity | Complete |
| `08` | [Monolith vs Modular Monolith vs Microservices](./08-monolith-vs-modular-monolith-vs-microservices.md) | Intermediate | Blast radius, organizational scaling, migration | Complete |
| `09` | [Client-Server & N-Tier Architecture](./09-client-server-and-n-tier-architecture.md) | Beginner | Request-response tiers, stateless vs stateful boundaries | Complete |
| `10` | [How to Read and Draw Architecture Diagrams](./10-how-to-read-and-draw-architecture-diagrams.md) | Beginner | C4/Mermaid clarity, data vs control plane, legends | Complete |

---

**Navigation:** [Track Home](../README.md) | [Next: 00 What Is System Design](./00-what-is-system-design-and-the-three-layers.md)
