# Temporal Workflow Engine (Component Deep Dive)

> Durable execution platform that turns multi-step, long-running distributed processes into deterministic, crash-resilient code backed by an append-only event history—trading database write amplification for automatic state recovery.

| Metadata | Value |
| :--- | :--- |
| **Category** | Orchestration / Durable Execution |
| **Level** | Advanced |
| **Prerequisites** | [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Kafka & Event Streaming](./04-kafka-and-event-streaming.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Implementing reliable multi-step business workflows (order fulfillment, payment sagas, ML pipelines, infrastructure provisioning) with ad-hoc queues and database state machines forces engineers to hand-code retry timers, idempotency tables, crash recovery, and dead-letter handling.

**Temporal** solves this via **Durable Execution**: you write normal sequential code (Workflows) that calls side-effecting steps (Activities). If a worker crashes mid-flight—even days later—Temporal replays the workflow's **append-only Event History** to reconstruct in-memory state up to the exact line of execution and resumes seamlessly.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client (Start / Signal)"] --> FE["Frontend Service (gRPC)"]
    FE --> Hist["History Service (Sharded State)"]
    Hist <-->|"Append Events"| DB["Persistence DB (Postgres / Cassandra)"]
    Hist -->|"Enqueue Tasks"| Match["Matching Service (Task Queues)"]
    Match -->|"Long-Poll"| WFWorker["Workflow Worker (Deterministic Replay)"]
    Match -->|"Long-Poll"| ActWorker["Activity Worker (Side Effects / Retries)"]
    WFWorker -->|"Commands (Schedule Activity)"| FE
    ActWorker -->|"Complete / Heartbeat"| FE
```

**Legend:**
- **Frontend Service:** Stateless gRPC gateway handling rate limiting, auth, and routing by `WorkflowID`.
- **History Service:** Partitioned into a fixed number of **History Shards** (consistent hashing on `WorkflowID`). Owns the mutable workflow state machine, timers, and atomic writes to the Persistence DB.
- **Matching Service:** Hosts **Task Queues** (Workflow Task Queues & Activity Task Queues) with in-memory matching and DB-backed persistence for backlogs.
- **Workers (Your Code):** Long-poll Task Queues over gRPC. **Workflow Workers** execute deterministic orchestration logic (replaying history on cache miss); **Activity Workers** execute non-deterministic I/O (HTTP calls, DB writes) with automatic exponential backoff retries.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **History Shard Count** | Immutable at cluster creation (e.g., `4,096` or `16,384` for large clusters) | Too few shards create lock contention per shard; too many increase memory/DB overhead |
| **Persistence Store** | PostgreSQL/MySQL for small–medium scale; Cassandra/ScyllaDB for high write throughput | Every state transition is a DB write; Persistence DB IOPS is the primary cluster bottleneck |
| **Determinism & `Continue-As-New`** | Never use `random()`, `time.Now()`, or direct I/O in Workflow code; call `Continue-As-New` every ~1,000–5,000 events | Prevents non-determinism errors during replay and bounds history size (default hard limit: 50,000 events / 50 MB) |
| **Activity Heartbeats** | Emit heartbeats for long-running activities (>30s) with `HeartbeatTimeout` | Detects dead workers in seconds instead of waiting hours for `StartToCloseTimeout` |
| **Sticky Execution Cache** | Keep workflow state cached in Worker RAM | Avoids re-fetching and replaying full event history on every task transition |

### Worked Sizing Example (Illustrative)
Assume **1,000 workflow starts/s**, averaging **10 activities/workflow** (**35 history events/workflow** at **500 B/event**) across **4,096 History Shards**:
- **State transitions/s:** `1,000 * 10 * 2 (schedule + complete) = 20,000 transitions/s` (`~4.88 transitions/s/shard`).
- **History write rate:** `1,000 * (35 * 500 B) = 17.5 KB/workflow * 1,000 = 17.5 MB/s` (`1.51 TB/day` raw before retention/archival).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Horizontal Scale (1x → 10x):** Frontend, Matching, History, and Worker pods scale horizontally. Workers are stateless and scale independently per Task Queue.
- **Where It Stops (10x → 100x):**
  1. **Persistence DB Write Bottleneck:** Unlike stateless microservices, *every* activity schedule, start, completion, and timer creates an event appended to Persistence. At 100x (`200,000+ transitions/s`), single-primary PostgreSQL saturates on `fsync`/IOPS; Cassandra/ScyllaDB or multi-cluster sharding is required.
  2. **Single-Workflow Throughput Limit:** A single `WorkflowID` is serialized on one History Shard. Sending 1,000 signals/s to *one* workflow hits shard lock contention and balloons event history.
  3. **Visibility Store (Elasticsearch/OpenSearch):** High-rate workflow starts/updates create indexing lag on advanced search queries.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Symptom | Mitigation |
| :--- | :--- | :--- |
| **Non-Deterministic Code Change** | `NonDeterminismError` on replay; workflow tasks stuck retrying | Use Temporal **Versioning (`GetVersion` / Worker Versioning)** whenever modifying live workflow code |
| **Unbounded Event History** | Latency spikes during replay; workflow terminated at 50k events | Call **`Continue-As-New`** periodically in long-running/entity workflows to reset history |
| **Worker Cache Eviction Storm** | Workers lose sticky cache; Frontend/History flooded with `GetWorkflowExecutionHistory` calls | Size Worker `MaxConcurrentWorkflowTaskPollers` and sticky cache appropriately; scale History read replicas |
| **Downstream API Outage** | Activity retries pile up in Matching Task Queues | Configure `MaximumInterval` backoff, **Task Queue Rate Limiting** (`MaxTaskQueueActivitiesPerSecond`), and Worker-side circuit breakers |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike (Batch Job or Flash Crowd):**
  - If Workers cannot keep up, tasks accumulate durably in **Matching Task Queues** (backed by the DB) without dropping requests. Adding more Activity Workers drains the backlog linearly.
  - Note: History Service memory and DB connection pools must be sized for the burst of `StartWorkflowExecution` + `RespondActivityTaskCompleted` calls.
- **100x Spike / Retry Storm:**
  - If a downstream payment gateway fails and 100k workflows simultaneously retry activities every 1s, **Temporal itself can become the retry-storm amplifier**, saturating History DB writes.
  - **Survival Pattern:** Enforce **jittered exponential backoff** on activities, cap **Task Queue dispatch rate** (`TaskQueueActivitiesPerSecond`), and shed/defer non-critical workflow starts at the Frontend using **namespace RPS limits**.

---

## 7. Trade-Offs & Alternatives

| Tool | Execution Model | State Model | Best Fit |
| :--- | :--- | :--- | :--- |
| **Temporal** | Code-first (Go/Java/TS/Python) | Event-sourced history replay | Complex, long-running business logic, sagas, human-in-the-loop approvals |
| **AWS Step Functions** | JSON/ASL state machine | Managed AWS service | AWS-native glue workflows with low-to-medium step volume (per-transition pricing gets expensive at high QPS) |
| **Kafka + Outbox + Cron** | Event-driven choreography | Custom DB tables | Ultra-high throughput (>100k events/s) simple pipelines where event replay overhead is undesirable |
| **Celery / BullMQ** | Task queue | Redis/Broker | Short-lived background jobs (<5 min) without multi-step saga orchestration |

---

## 8. When to Use (and When NOT to Use)

**Use Temporal when:**
- Workflows span **minutes to months**, involve **compensating transactions (Sagas)**, or require **reliable timers and external signals**.
- Developer velocity and debuggability (inspecting full execution history in the UI) outweigh raw per-message cost.

**Do NOT use Temporal when:**
- You are processing **high-throughput streaming data** (>50k–100k events/s of simple transforms—use Kafka + Flink).
- Workflows are **ultra-low-latency synchronous APIs** (<20 ms SLA)—each Temporal step incurs a DB round-trip.
- A single entity receives thousands of mutations per second (use an actor or streaming aggregator instead).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Temporal Server (OSS or Temporal Cloud), PostgreSQL / Cassandra / ScyllaDB (Persistence), Elasticsearch / OpenSearch (Visibility), Prometheus + Grafana.
- **Critical Monitoring Signals:**
  - `persistence_latency` & `persistence_errors` (first indicator of DB saturation).
  - `schedule_to_start_latency` on Workflow & Activity Task Queues (if rising, Workers are under-provisioned or rate-limited).
  - `workflow_task_replay_latency` & `sticky_cache_hit_rate`.
  - `history_size_bytes` per workflow (alerts before hitting 50 MB limit).
- **Cost Notes:** Self-hosting requires managing a high-IOPS Persistence DB + Visibility cluster; Temporal Cloud bills per **Action** (state transition), so chatty 1,000-activity workflows cost significantly more than coarse-grained activities.

---

## 10. Interview Questions

<details>
<summary>1. Why must Temporal Workflow code be deterministic, and what happens if it isn't?</summary>

Temporal reconstructs a workflow's local variables and call stack by **replaying** the Event History through the workflow code from the beginning whenever a worker restarts or its sticky cache misses. If the code branches on `time.Now()`, `rand()`, or an un-mocked HTTP call, the replay produces a different sequence of Commands than what is recorded in History, causing a `NonDeterminismError` and halting execution.

</details>

<details>
<summary>2. How does Temporal avoid replaying a 10,000-event workflow on every single step?</summary>

Two mechanisms: (1) **Sticky Execution**, where the Matching Service routes subsequent Workflow Tasks for an active execution back to the same Worker holding the state in RAM; and (2) **`Continue-As-New`**, where the application checkpoints its summary state and starts a fresh execution ID with an empty history.

</details>

<details>
<summary>3. Where does Temporal stop scaling, and how do you protect the Persistence DB?</summary>

Every state transition appends to the Persistence DB, making **DB write IOPS** the ceiling. You protect it by: (1) using **coarse-grained activities** (batching work instead of 1 activity per row), (2) choosing **Cassandra/ScyllaDB** over single-primary Postgres at high scale, (3) setting **Task Queue rate limits**, and (4) archiving/expiring closed histories via **Retention**.

</details>

<details>
<summary>4. How do you deploy a breaking change to a workflow that already has 100,000 in-flight executions?</summary>

Never edit the control flow directly for in-flight runs. Use Temporal's **Worker Versioning** (routing old executions to old worker builds via Build IDs) or **`Workflow.GetVersion()`** branching inside the code so old executions replay the legacy path while new executions take the new path.

</details>

<details>
<summary>5. Temporal vs. Kafka: when would you use each?</summary>

Use **Kafka** for high-throughput, decoupled event streaming (logs, metrics, CDC, pub/sub fan-out). Use **Temporal** for stateful, long-running **orchestration** of business processes with retries, timeouts, timers, and sagas. Many architectures use both: Kafka ingests events and triggers Temporal workflows for complex per-entity orchestration.

</details>

---

## 11. Further Reading

- Temporal Architecture & Core Concepts: https://docs.temporal.io/temporal
- Temporal Production Sizing & Persistence Guide: https://docs.temporal.io/self-hosted-guide
- Designing Data-Intensive Applications (Workflows & Sagas context)

---

**Navigation:** [Prev: Apache Flink](./13-apache-flink.md) | [Module Index](./README.md) | [Next: Prometheus & OpenTelemetry](./15-prometheus-and-opentelemetry.md)
