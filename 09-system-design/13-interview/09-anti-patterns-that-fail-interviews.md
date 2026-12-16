# Anti-Patterns That Fail Interviews

> Most strong engineers don't fail system design interviews because they lack knowledge—they fail because of predictable execution habits. Here are the 12 traps and how to recover mid-interview if you catch yourself in one.

| Metadata | Value |
| :--- | :--- |
| **Category** | Interview Execution |
| **Level** | All Levels |
| **Prerequisites** | [`01-the-45-minute-framework`](./01-the-45-minute-framework.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The 12 Fatal Anti-Patterns](#1-the-12-fatal-anti-patterns)
2. [How to Recover Mid-Interview](#2-how-to-recover-mid-interview)
3. [Interview Questions](#3-interview-questions)

---

## 1. The 12 Fatal Anti-Patterns

| # | Anti-Pattern | What It Looks Like | Why It Fails | Fix |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Jumping Straight to Boxes** | Drawing LB + API + DB at minute 1 | Solves the wrong scale/consistency problem | Spend 3–5 min on scope, SLOs, and constraints |
| **2** | **Buzzword Architecture** | *"We'll use Kafka, Redis, K8s, and Cassandra"* with no *why* | Signals memorization without engineering judgment | State the bottleneck *first*, then the tool that solves it |
| **3** | **Orphaned Math** | Calculating QPS/storage, then never using the numbers | Wastes 5 minutes; shows disconnect between math and design | End math with: *"This means we are read/egress/write bound, so..."* |
| **4** | **Premature Microservices** | Drawing 12 separate services for a simple CRUD app | Signals over-engineering and ignores network/ops tax | Start with logical modules; split only on distinct scaling/failure boundaries |
| **5** | **Silent Whiteboarding** | Drawing quietly for 3 minutes | Interviewer can't follow your reasoning or course-correct | Narrate *why* you're placing each box; check in every 5 min |
| **6** | **Hand-Waving the Hard Part** | *"The database handles sharding"* or *"We'll just autoscale"* | Avoids the exact depth the interviewer is testing | Explicitly trace shard keys, locks, fan-out, and overload shedding |
| **7** | **Ignoring Hot Keys & Spikes** | Assuming uniform distribution across all shards | Fails at 10x–100x real-world skew (celebrities, viral links) | Always check: *"What if 50% of traffic hits 1 key?"* |
| **8** | **Single Point of Failure (SPOF)** | 1 Master DB, 1 KGS node, or 1 un-replicated cache | Fails reliability bar for Senior+ | Identify SPOFs proactively and state replication/failover |
| **9** | **Defensive Pushback** | Arguing when the interviewer changes a constraint | Signals poor collaboration; misses the probe's purpose | Say *"Good catch—under that constraint, let's pivot to..."* |
| **10** | **Designing in a Vacuum** | Ignoring cost, migrations, or monitoring | Looks academic rather than production-ready | Spend 3–5 min on SLOs, alerts, and primary cost driver |
| **11** | **No Trade-Offs** | Presenting one choice as universally "best" | Shows narrow experience | Always give 1 rejected alternative and *why* |
| **12** | **Running Out of Time** | Still on APIs at minute 30 | Leaves no rubric signal for deep dives or reliability | Use strict 5/12/24/38/45-minute checkpoints |

---

## 2. How to Recover Mid-Interview

Catching yourself in an anti-pattern isn't fatal—**not recovering** is:

- **If you realized you over-complicated the board (Minute 22):**
  *"Looking at our QPS (~2k/s), we actually don't need Kafka and 4 microservices here. Let's simplify this to a modular service + Postgres so we have time to deep-dive on the locking/idempotency problem."*
- **If you're stuck on a detail (Minute 28):**
  *"I'm weighing two options for [X]: Option A gives lower latency, Option B gives stronger consistency. Let's pick Option B to satisfy the SLO and note the latency trade-off."*
- **If you're running low on time (Minute 35):**
  *"With 10 minutes left, let's skip the secondary analytics pipeline and focus on how the core read path survives a 100x spike and Redis failure."*

---

## 3. Interview Questions

<details>
<summary>1. [Execution] What is the #1 fastest way to recover if the interviewer looks confused or skeptical?</summary>

- **Concise Answer:** Pause immediately, summarize your last 2 sentences, and ask: *"I sense I might be glossing over a concern—which part feels risky or unclear?"*
- **Go Deeper:** Inviting critique turns an adversarial moment into a collaborative design review, which is exactly what Senior/Staff interviewers want to experience.
- **Common Trap:** Talking faster and adding more boxes when the interviewer frowns.
</details>

<details>
<summary>2. [Execution] Is it bad to admit "I don't know" about a specific technology's internals?</summary>

- **Concise Answer:** Admitting a gap honestly and reasoning from first principles is 10x better than bluffing.
- **Go Deeper:** Say: *"I haven't tuned ScyllaDB's compaction internals directly, but because it's an LSM-tree engine, I'd watch write amplification and tombstone accumulation on delete-heavy workloads."*
- **Common Trap:** Making up fake flags, guarantees, or numbers.
</details>

---

**Navigation:** [Prev: 08 Mock Interview 2: Live Video & Chat](./08-mock-interview-walkthrough-2-live-video-and-chat.md) | [Module Index](./README.md) | [Next: Cheatsheets](../14-cheatsheets/README.md)
