# Gmail: Planet-Scale Email, Spanner & Zero-Downtime Sync (Real-World Case Study)

> Designing a multi-billion-user email platform that filters 80%+ spam at the SMTP edge, stores exabytes of attachments with content-addressable deduplication, and guarantees strongly consistent multi-device inbox sync.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 35–45 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Send / Receive (SMTP + Web/Mobile):** Deliver and receive emails across external SMTP servers (SPF/DKIM/DMARC) and internal accounts.
- **Threads, Labels & Unread Counts:** Group messages into conversation threads (`In-Reply-To` / `References`), apply multiple labels (`Inbox`, `Starred`, custom tags) without duplicating message bodies, and maintain exact unread counts.
- **Full-Text Search:** Instant search across years of emails (`from:`, `has:attachment`, keywords).
- **Multi-Device Sync:** Read/archive/delete on mobile immediately reflects on desktop/tablet.
- **Spam, Phishing & Malware Defense:** Reject or quarantine malicious/bulk spam before it consumes storage.

### Non-Functional Requirements
- **Zero Data Loss (11-Nines Durability):** Never lose an accepted email once `250 OK` is returned over SMTP.
- **Strong Multi-Device Consistency:** Eliminate split-brain inbox states (e.g., an email reappearing as unread after being archived on another device).
- **High Availability:** `99.99%+` uptime for mail delivery and inbox reads.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** Figures below are **illustrative** for a 1.8B-account global email provider.

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **Active Accounts** | Global consumer + enterprise | `1.80B` accounts |
| **Daily Email Volume (incl. Spam)** | `300B` messages/day | `300.00B/day` |
| **SMTP Ingress Rate** | `300B / 86,400` avg; `3x` peak | `3.47M/s` avg, `10.42M/s` peak |
| **Raw Daily Ingress Size** | `300B * 75 KB` avg | `20.5 PB/day` |
| **Post-Spam Stored Volume** | `~80%` rejected/dropped at SMTP edge | `~4.1 PB/day` |
| **Annual New Storage (Deduped)** | `4.1 PB/day * 365 * 0.6` (dedup/compression) | `~898 PB/year` |

---

## 3. API Design

```http
# 1. Incremental Mailbox Sync (History-ID Cursor)
GET /v1/users/me/history?start_history_id=9948120
Response 200: {
  "history_id": "9948145",
  "changes": [ { "type": "MESSAGE_ADDED", "thread_id": "th_1", "labels": ["INBOX", "UNREAD"] } ]
}

# 2. Mutate Thread Labels (Idempotent)
POST /v1/users/me/threads/{thread_id}/modify
Headers: Idempotency-Key: <uuid_v7>
Body: { "add_labels": [], "remove_labels": ["UNREAD", "INBOX"] }
Response 200: { "thread_id": "th_1", "history_id": "9948146" }

# 3. Send Email
POST /v1/users/me/messages/send
Headers: Idempotency-Key: <uuid_v7>
Body: { "raw_rfc2822": "...", "thread_id": "th_1" }
Response 202: { "message_id": "msg_881", "status": "QUEUED_FOR_DELIVERY" }
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Rationale |
| :--- | :--- | :--- |
| **Mailbox Metadata, Threads, Labels, Unread Counts** | **Google Spanner** (Globally Distributed NewSQL) | Evolved from Bigtable -> Megastore -> Spanner. Provides planet-scale ACID transactions, synchronous Paxos replication, and TrueTime external consistency across devices. |
| **Email Bodies & Attachments** | **Colossus / Object Storage** (Content-Addressable Blob Store) | Attachments and viral/newsletter bodies stored once by `SHA-256` hash (`1000x` dedup savings on mass mailings). |
| **Full-Text Search Index** | Per-User Partitioned Inverted Index (SSD/RAM-backed) | Scoped strictly to `user_id` (most users have `< 100 MB` of text), enabling `< 50 ms` search without scanning global indexes. |
| **Inbound/Outbound Mail Queue** | Durable Distributed Queue (Spanner/Kafka-backed MTA spool) | Guarantees zero message loss between `250 OK` SMTP ack and mailbox delivery. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    EXT[External SMTP Servers] -->|Port 25 TLS| MX[Edge MX & Spam/AV Filter]
    MX -->|80% Rejected| DROP[Edge Drop / 550]
    MX -->|Clean Mail| MTA[Inbound MTA & Queue]
    MTA -->|SHA-256 Dedup| BLOB[Colossus Blob Store]
    MTA -->|ACID Tx| SPN[(Google Spanner: Mailboxes & Threads)]
    MTA --> IDX[Per-User Search Indexer]
    CLI[Web / Mobile Clients] -->|Sync / Mutate| API[Mailbox API]
    API <--> SPN
    API -->|Fetch Body| BLOB
    API -->|Query| IDX
    CLI -->|Send| OUT[Outbound MTA + DKIM Signer]
    OUT --> EXT
```

**Legend:**
- **Edge MX & Spam/AV Filter:** Rejects `~80%` of malicious/spam SMTP traffic *before* disk persistence.
- **Colossus Blob Store:** Stores immutable RFC-2822 bodies and attachments deduplicated by content hash.
- **Google Spanner:** Single source of truth for threads, labels, and monotonic `history_id` cursors across regions.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Storage Evolution: Bigtable -> Megastore -> Google Spanner
- **Early Era (Bigtable):** Fast single-row writes, but lacked multi-row ACID transactions (making atomic updates to *message + thread + unread count* hard) and relied on eventually consistent async replication.
- **Middle Era (Megastore):** Added ACID entity groups on top of Bigtable, but hit throughput and cross-datacenter latency limits.
- **Modern Era (Spanner):** Provides global external consistency via **Paxos + TrueTime** (GPS + atomic clocks). A user archiving an email on their phone in Tokyo and refreshing their laptop in New York sees a strongly consistent mailbox state. Migrating exabytes from Megastore to Spanner required **zero-downtime dual-writes and shadow verification** (overcoming legacy edge cases Google engineers dubbed **"Spannacles"**).

### 6.2 Incremental Sync via Monotonic `history_id`
- Downloading a 50,000-email inbox on every app open is impossible.
- Every mailbox mutation (new email, label change, delete) increments a per-mailbox monotonic `history_id` inside the Spanner transaction.
- Clients store their last synced `history_id` and call `GET /history?start_history_id=X` to receive only the delta changes (`MESSAGE_ADDED`, `LABEL_REMOVED`), keeping mobile sync payloads `< 5 KB`.

### 6.3 Content-Addressable Deduplication & Threading
- **Deduplication:** When a newsletter sends the same `5 MB` PDF to 10M Gmail users, storing 10M copies wastes `50 TB`. Hashing the attachment (`SHA-256`) stores **1 physical blob** in Colossus with 10M lightweight reference pointers in Spanner (with reference counting / delayed GC for deletes).
- **Exact Unread Counts:** Maintained transactionally in Spanner per `(user_id, label_id)` alongside label mutations so inbox badge counts never drift.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (1M users)** | Postfix/Dovecot + sharded PostgreSQL + S3 for attachments. |
| **10x (100M users)** | Dedicated Edge MX spam farm, content-addressable blob storage, per-user inverted search indexes. |
| **100x (1.8B+ users)** | Globally distributed **Spanner** for ACID mailbox metadata, Colossus distributed FS, ML-driven edge SMTP rejection, monotonic `history_id` delta sync. |
| **Multi-Region** | Spanner replicates each user's mailbox across multiple geographic Paxos replicas (synchronous quorum) so an entire datacenter outage causes zero data loss and `< 10s` failover. |

---

## 8. Bottlenecks & Hot Spots

1. **Automated "No-Reply" / Mega-Inbox Accounts:** A corporate support alias receiving `100K` emails/hour creates a hot Spanner split and huge thread lists. **Mitigation:** Spanner automatic split-key load balancing + batching inbound deliveries into micro-transactions for high-velocity mailboxes.
2. **Search Index Bloat for Power Users:** Users with 1M+ emails. **Mitigation:** Tiered search index (hot RAM/SSD index for last 90 days; cold compressed index in Colossus for older mail, queried only if user scrolls/expands).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x Spam / Botnet Flood (`100M+` SMTP connections/sec):**
  - Drop known bad IPs at L4/BGP anycast edge; issue `421 Try again later` (SMTP greylisting/backpressure) to unknown bulk senders before parsing `DATA` payloads.
- **Thundering Herd on Mobile Push ("Breaking News" Mass Email):**
  - Stagger push notifications; clients use `history_id` delta sync (tiny payload) rather than full inbox reloads.
- **Graceful Degradation:**
  1. Disable heavy ML "Smart Reply" / "Nudges" inference.
  2. Defer search indexing for newly arrived mail by 1–2 minutes (keep mail readable in Inbox immediately).
  3. Serve cached read-only mailbox views if Spanner write latency spikes.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **Regional Datacenter Outage** | Users homed in that DC | Paxos quorum / healthcheck | Spanner automatically elects new Paxos leader in surviving AZ/region (`< 10s`); zero email loss. |
| **Outbound Recipient MTA Down** | Emails to `@example.com` delayed | SMTP `4xx` / TCP timeout | Exponential backoff retry queue (up to 48–72 hours) per RFC 5321 before generating bounce DSN. |
| **Search Indexer Lag** | New emails not searchable for 1–2m | Index lag metric | Emails still appear immediately in Inbox via Spanner; indexer catches up asynchronously. |
| **Spam Classifier False Positive Spike** | Legitimate mail quarantined | User "Not Spam" click spike | Canary ML model rollback + quarantine folder allows user recovery. |

---

## 11. Consistency & Correctness Choices

- **Mailbox State (Labels, Unread, Trash):** *Strict External Consistency* via Spanner Paxos + TrueTime.
- **SMTP Delivery:** *At-Least-Once* with deduplication on `(Message-ID, recipient_id)` so retries never create duplicate emails in the inbox.
- **Search Index:** *Eventual Consistency (1–5s lag)* after Spanner commit.

---

## 12. Security & Abuse Prevention

- **SMTP Authentication:** Strict enforcement of **SPF, DKIM, and DMARC** to block domain spoofing.
- **Zero-Day Phishing / Malware:** Sandboxed attachment detonation, URL rewriting/time-of-click inspection, and TLS (`MTA-STS` / `STARTTLS`) in transit.
- **Account Takeover:** Passkeys/2FA + anomalous login detection.

---

## 13. Observability & SLOs

- **SLOs:** `99.99%` web/API availability; `0` lost emails post-`250 OK`; Inbound SMTP-to-Inbox latency `p99 < 5s`; Delta sync `p99 < 150 ms`.
- **Metrics:** Edge spam rejection %, Spanner Paxos commit latency, outbound MTA retry queue depth, `history_id` sync lag.

---

## 14. Cost & Efficiency

- **Edge Spam Rejection:** Rejecting `80%` of `300B` daily emails at the SMTP edge saves `~16 PB/day` of unnecessary storage and indexing.
- **Content-Addressable Deduplication:** Storing 1 copy of viral/newsletter attachments saves petabytes annually.
- **Cold Blob Tiering:** Compressing and moving >1-year-old email bodies to cold erasure-coded Colossus tiers cuts storage cost by `> 60%`.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Metadata DB** | Google Spanner (Paxos + TrueTime) | Eventually consistent NoSQL (Cassandra) | Spanner costs more write latency (~10–30 ms cross-AZ) than local-quorum NoSQL, but eliminates multi-device sync anomalies and unread-count drift. |
| **Search Scope** | Per-User Partitioned Index | Global shared inverted index | Per-user index isolates noisy neighbors and simplifies ACLs/deletes, at the cost of managing billions of tiny index shards. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why did Google migrate Gmail from Bigtable/Megastore to Spanner if Bigtable was faster for single-row writes?</summary>

**Answer:** Email operations frequently touch multiple entities atomically (e.g., insert message + update thread timestamp + increment unread count + append to `history_id` log). Bigtable only guaranteed single-row atomicity, and Megastore hit cross-DC throughput bottlenecks. Spanner provides full multi-row ACID transactions, SQL, automatic resharding, and global external consistency with five-nines availability.

</details>

<details>
<summary>2. How do you delete an attachment safely when using SHA-256 content-addressable deduplication?</summary>

**Answer:** Never delete the blob immediately when 1 user clicks "Delete Forever". Maintain a reference count (or periodic mark-and-sweep garbage collector over Spanner attachment pointers) and only physically reclaim the Colossus blob once zero active mailboxes reference that `SHA-256` hash.

</details>

<details>
<summary>3. What happens if an email is sent to a 10,000-person mailing list (`all-staff@company.com`)?</summary>

**Answer:** Fan-out the delivery asynchronously via the MTA queue: store the `5 MB` body/attachment **once** in Colossus, and fan out lightweight metadata pointers to each recipient's Spanner mailbox shard in parallel batches, throttling per-shard write rate to avoid hot-spotting.

</details>

<details>
<summary>4. How do you handle "Undo Send" (the 5–30 second delay after clicking Send)?</summary>

**Answer:** `POST /messages/send` schedules the outbound MTA job with a `deliver_at = NOW() + 10s` timestamp (holding the draft in a `SENDING` state). Clicking "Undo" simply cancels/deletes the pending scheduled job before `deliver_at` is reached and reverts the message to `DRAFT`.

</details>

<details>
<summary>5. How do you migrate exabytes of live mailboxes to a new database (like Spanner) with zero downtime?</summary>

**Answer:** Use a multi-phase dual-write + backfill pipeline: (1) Dual-write new mutations to both legacy and Spanner, (2) Background-backfill historical data, (3) Shadow-read and diff-check 100% of responses to catch discrepancies ("Spannacles"), (4) Gradually shift read/write authority per-user cohort with instant rollback capability.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use Postfix, store emails in MySQL, and put attachments in S3." (Fails on `300B/day` spam filtering, attachment deduplication, multi-device sync `history_id`, and cross-region consistency.)
- **Strong Answer:** Separates **Edge SMTP/Spam defense** (rejecting ~80% before disk), **Content-Addressable Blob Storage** (`SHA-256` dedup), **Globally Consistent Metadata** (Spanner evolution from Bigtable -> Megastore -> Spanner for atomic thread/unread/`history_id` updates), and **Per-User Search Indexes**.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - Gmail's storage architecture evolved from **Bigtable** (single-row consistency, Colossus/GFS) -> **Megastore** (entity-group ACID over Bigtable) -> **Google Spanner** (globally distributed NewSQL with Paxos + TrueTime), migrating exabytes with zero downtime while resolving legacy edge cases termed **"Spannacles"** (Google Cloud / SRE & Engineering talks, 2018–2023, https://cloud.google.com/spanner).
- **INFERRED:**
  - Exact `history_id` delta-sync schema details, `SHA-256` blob GC cadence, and per-user search index sharding thresholds are inferred from public Gmail API specs and standard distributed storage patterns.
- **OUR DESIGN:**
  - The `1.8B` accounts / `300B` daily emails / `20.5 PB/day` raw -> `4.1 PB/day` post-spam worked math and the graceful degradation ladder are our first-principles design.

---

## 19. Sources & Further Reading
- Google Cloud — Spanner Overview & TrueTime: https://cloud.google.com/spanner
- Gmail API — History & Incremental Sync Docs: https://developers.google.com/gmail/api/guides/sync
- Megastore: Providing Scalable, Highly Available Storage for Interactive Services (Baker et al., CIDR 2011)

---

**Navigation:** [Prev: Google Maps Routing & Live Traffic](./31-google-maps-routing-and-live-traffic.md) | [Module Index](./README.md) | [Next: Reddit Trees, Votes & Caching](./33-reddit-trees-votes-and-caching.md)
