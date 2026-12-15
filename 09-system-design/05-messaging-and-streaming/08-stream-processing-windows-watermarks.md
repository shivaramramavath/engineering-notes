# Stream Processing: Windows, Watermarks & Late Data

> Unbounded streams never "finish," so stream processors slice time into finite windows and use heuristic watermarks to decide when to emit results—balancing output latency, state memory, and late-event completeness.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [07. Ordering Guarantees & Partition Keys](./07-ordering-guarantees-and-partition-keys.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English definition:**
  - **Event Time vs. Processing Time:** *Event time* is when an action happened on the client/source; *processing time* is when the stream engine reads the event. Mobile offline queues, network retries, and partition lag cause events to arrive **out of order**.
  - **Window:** A finite bucket of time (tumbling, sliding/hopping, or session) over which aggregations (`COUNT`, `SUM`, `AVG`) are computed.
  - **Watermark:** A monotonically advancing timestamp $W(t)$ emitted by the stream engine asserting: *"We believe no more events with `event_time < W(t)` will arrive."* When $W(t)$ passes a window's end time, the window fires.
  - **Allowed Lateness:** An extra grace period after $W(t)$ closes a window during which late arrivals still update the window state (emitting retractions/corrections) before the state is garbage-collected.
- **Why it exists:** Without windows, aggregations over an infinite stream would grow state forever and never emit. Without event-time watermarks, a 10-minute network outage on a mobile app would corrupt "10:00 AM" metrics by dumping them into "10:10 AM" buckets.

## 2. Intuition & Mental Model
- **Waiting for a group photo:** You are taking a 10:00 AM group photo (the window). People arrive at different speeds (network latency). You wait 2 minutes past 10:00 (the watermark) and snap the photo (emit result). If a straggler runs up 30 seconds later (within allowed lateness), you retake/update the photo. If someone arrives an hour later (past allowed lateness), they go into a separate "late arrivals" log (side output).
- **Core invariants:**
  1. **Completeness vs. Latency:** Aggressive watermarks (low lag) emit fast but drop/delay more late events; conservative watermarks wait longer, increasing memory footprint and end-to-end latency.
  2. **Multi-partition minimum:** An operator reading from $P$ upstream partitions advances its watermark to $\min(W_1, W_2, \dots, W_P)$—meaning **one stalled partition freezes the watermark for the entire job**.

## 3. How It Works Inside
Stream engines like Apache Flink and Kafka Streams maintain per-key window state in local embedded storage (typically RocksDB backed by incremental checkpoints to S3/GCS).

```mermaid
flowchart LR
    S0["Partition 0 (W=10:05)"] --> OP["Window Operator: W = min(W0, W1)"]
    S1["Partition 1 (W=10:02)"] --> OP
    OP -->|"t <= W"| W["Active Window State (RocksDB)"]
    OP -->|"W < late <= W + grace"| L["Late Update / Retraction"]
    OP -->|"late > W + grace"| DLQ["Late-Data Side Output"]
    W -->|"W >= window_end"| OUT["Emit Window Result"]
```
*Legend: The operator's effective watermark is bounded by the slowest upstream partition (`10:02`). Events arriving within `allowed_lateness` trigger updated emissions; events beyond grace route to a side output.*

### Window Types
1. **Tumbling (Fixed):** Non-overlapping, fixed duration (e.g., every 1 minute: `[10:00, 10:01)`, `[10:01, 10:02)`).
2. **Sliding / Hopping:** Fixed size $S$, advancing by hop $H$ (e.g., 5-minute window every 10 seconds $\implies S/H = 30$ overlapping windows per event).
3. **Session:** Dynamic gap-based windows (e.g., closes after 30 minutes of inactivity per `user_id`). Requires merging adjacent windows when a late event bridges a gap.

## 4. Worked Math / Estimation / Simulation
**Scenario (simulation, illustrative):** An analytics pipeline tracks $5{,}000{,}000$ distinct active keys (`user_id`), with $128\text{ B}$ of aggregate state per `(key, window)`. Compare state footprint and watermark-stall buffering:

- **Formulas:**
  $$\text{Window State} = \text{Keys} \times \text{Open Panes per Key} \times \text{Bytes per State}$$
  $$\text{Stall Buffer} = \text{Event Rate} \times \text{Stall Duration} \times \text{Event Size}$$

| Configuration / Scenario | Calculation | Result |
| :--- | :--- | :--- |
| **1-min Tumbling + 5-min Allowed Lateness** | $5{,}000{,}000 \times 6\text{ panes} \times 128\text{ B}$ | **$3.58\text{ GiB}$** state |
| **5-min Sliding every 10s (30 panes)** | $5{,}000{,}000 \times 30\text{ panes} \times 128\text{ B}$ | **$17.88\text{ GiB}$** state |
| **Watermark Stall (120s) @ 1x ($100\text{k ev/s}$, $256\text{ B}$)** | $100{,}000 \times 120 \times 256\text{ B}$ | **$2.86\text{ GiB}$** buffered |
| **Watermark Stall (120s) @ 10x ($1\text{M ev/s}$, $256\text{ B}$)** | $1{,}000{,}000 \times 120 \times 256\text{ B}$ | **$28.61\text{ GiB}$** buffered |

*Key takeaway:* Sliding windows multiply state by $S/H$ ($5\times$ larger here than tumbling). Worse, if a single partition stalls for 2 minutes during a 10x spike, the frozen global watermark forces the operator to hold **$28.61\text{ GiB}$** of un-emitted window/event state in RocksDB/RAM!

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x ($100{,}000\text{ events/s}$):** In-memory heap state or local NVMe RocksDB handles windowing easily; incremental checkpoints finish in $<5\text{ s}$.
- **10x ($1{,}000{,}000\text{ events/s}$):** Heap-based state causes severe GC pauses; you must move to off-heap **RocksDB state backend** with incremental checkpointing and **pre-aggregation** (pane-level partial aggregates before shuffle).
- **100x ($10{,}000{,}000\text{ events/s}$):** Window joins and high-cardinality sliding windows saturate NVMe IOPS and network shuffle. Architecture adapts by: (1) **slice/pane optimization** (computing 10s sub-panes once and rolling up 30 panes at emit time rather than updating 30 windows per event), (2) **approximate sketches** (HyperLogLog for `COUNT DISTINCT`, t-digest for percentiles instead of storing raw sets), and (3) **regional pre-aggregation** before global merge.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Idle Partition Watermark Freeze** | Output stops completely even though 99% of partitions are active | One partition receives zero traffic (e.g., quiet region), freezing $\min(W_i)$ | Configure **idleness detection** (`withIdleness(Duration.ofSeconds(30))` in Flink) to exclude idle splits |
| **Skewed / Delayed Mobile Batch** | Sudden burst of "late" events triggers state explosion or dropped metrics | Offline mobile devices reconnect after flight/tunnel and flush hours-old events | Set bounded `allowed_lateness`, route older events to a **side output** for batch backfill |
| **Sliding Window Amplification** | RocksDB disk fills & checkpoint timeouts during 10x spike | Small hop $H$ creates $S/H$ state writes per single event | Use **pane-based pre-aggregation** (1 write per event into 10s pane, roll up on emit) |
| **Session Window Merge Storm** | CPU spikes to 100% during bursty reconnects | Out-of-order events repeatedly merge/split active session windows | Cap maximum session length and use RocksDB merge operators |
| **Checkpoint Barrier Alignment Stall** | Checkpoints time out under backpressure | Aligned checkpoints wait for slow channel barriers to catch up | Enable **unaligned checkpoints** (Flink) or buffer debloating |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Event-Time + Watermarks** | Accurate results despite out-of-order / delayed arrivals | Higher latency; complex state GC and idle-partition handling | Billing, SLA metrics, fraud detection, mobile telemetry |
| **Processing-Time Windows** | Minimal state, lowest latency, zero watermark stalls | Wrong buckets during consumer lag or network outages | Real-time ops dashboards where "now" approximates event time |
| **Approximate Sketches (HLL / Count-Min)** | Constant $O(1)$ memory per key-window | Bounded probabilistic error ($\sim 1$–$2\%$) | Distinct user counts, heavy-hitter detection at 100x scale |

## 8. When to Use (and When NOT to Use)
- **Use event-time windows & watermarks when:** Correctness depends on *when* events occurred (ad-click attribution, IoT sensor windows, rate-limiting/anomaly detection) and events can arrive out of order.
- **Do NOT use complex stateful windows when:** Simple stateless per-event enrichment/filtering suffices, or when exact historical reprocessing over months is better served by a batch/lakehouse job.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between event time, ingestion time, and processing time?</summary>

- **Concise Answer:** Event time is when the action occurred at the source; ingestion time is when it entered the message broker (e.g., Kafka); processing time is when the stream engine executes the operator.
- **Go Deeper:** If a consumer crashes for 20 minutes and restarts, processing-time windows will lump 20 minutes of backlog into a single "current" minute, creating a fake traffic spike. Event-time windows place events in their true historical buckets.
- **Common Trap:** Trusting client-generated `event_time` blindly without clamping—clock skew on mobile devices can set timestamps to the year 2099, permanently advancing or corrupting watermarks!
</details>

<details>
<summary>2. [Intermediate] Why does a single idle Kafka partition stall an entire Flink window?</summary>

- **Concise Answer:** An operator's watermark is the **minimum** of all upstream partition watermarks. If partition 7 has no traffic, its watermark never advances, pinning $\min(W_i)$ in the past.
- **Go Deeper:** Enable **partition idleness detection** so partitions with no events for $T$ seconds are temporarily marked idle and excluded from the $\min()$ calculation until new data arrives.
- **Common Trap:** Increasing watermark lag tolerance instead of enabling idleness detection—which doesn't fix an indefinitely idle partition.
</details>

<details>
<summary>3. [Intermediate] How do you handle events that arrive *after* a window has already fired?</summary>

- **Concise Answer:** Use `allowed_lateness` to keep window state alive for a grace period and emit updated/retracted results, and route events past the grace period to a **late-data side output**.
- **Go Deeper:** Downstream sinks must support **upserts** (e.g., PostgreSQL `ON CONFLICT DO UPDATE` or Kafka compacted topics) when `allowed_lateness` emits multiple updates for the same `(key, window_start)`.
- **Common Trap:** Emitting late updates to an append-only sink, which double-counts the window!
</details>

<details>
<summary>4. [Advanced] How can you implement a 1-hour sliding window advancing every 1 second without 3,600x write amplification?</summary>

- **Concise Answer:** Use **pane-based pre-aggregation**: bucket incoming events into 1-second tumbling panes (1 write per event) and combine the 3,600 panes only when emitting the 1-hour result.
- **Go Deeper:** For associative/commutative aggregates (`SUM`, `COUNT`, `MIN`, `MAX`, `HLL`), pane combination is $O(1)$ per pane. For non-decomposable metrics like exact `MEDIAN`, use mergeable quantile sketches like t-digest or KLL.
- **Common Trap:** Maintaining 3,600 independent RocksDB window entries per key and updating all 3,600 on every single incoming event.
</details>

<details>
<summary>5. [Advanced] What happens to stream processing state during a 10x traffic spike if RocksDB checkpoints start timing out?</summary>

- **Concise Answer:** Backpressure slows checkpoint barrier propagation; if aligned checkpoints time out repeatedly, the job fails and restarts from the last old checkpoint, creating a **recovery death spiral** (reprocessing even more backlog).
- **Go Deeper:** Enable **unaligned checkpoints** (persisting in-flight buffers alongside state so barriers don't wait behind backpressure) and incremental RocksDB checkpoints so only changed SSTables upload to object storage.
- **Common Trap:** Disabling checkpointing during a spike—which sacrifices fault tolerance and risks losing hours of window state on a single pod OOM.
</details>

<details>
<summary>6. [Scenario] A mobile game emits events with client timestamps. During a 10x launch spike, 1% of clients have clocks set 1 hour in the future. What breaks?</summary>

- **Concise Answer:** If watermarks track `max(event_time) - lag`, a single future timestamp jumps the watermark 1 hour ahead, **prematurely closing all current windows** and dropping 99% of legitimate traffic as "late."
- **Go Deeper:** Clamp `event_time` against `ingestion_time` (e.g., reject/cap timestamps $> \text{ingestion\_time} + 5\text{ min}$) or use percentile/bounded watermarks that ignore outlier timestamps.
- **Common Trap:** Assuming watermarks only lag behind real time and never jump ahead.
</details>

## 10. Further Reading
- [Apache Flink Documentation — Event Time & Watermarks](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/)
- [Tyler Akidau et al. — *Streaming Systems* (Watermarks & Triggers)](https://www.oreilly.com/library/view/streaming-systems/9781491983867/)
- [Kafka Streams — Windowing & Grace Periods](https://kafka.apache.org/documentation/streams/developer-guide/dsl-api.html#windowing)

---

**Navigation:** [Prev: 07. Ordering Guarantees & Partition Keys](./07-ordering-guarantees-and-partition-keys.md) | [Module Index](./README.md) | [Next: 09. Event Sourcing & CQRS](./09-event-sourcing-and-cqrs.md)
