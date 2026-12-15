# Audit Logging & Compliance

> Recording an **immutable, tamper-evident, and PII-safe** trail of *"who did what, to which resource, when, and from where"* for security forensics and regulations (SOC 2, PCI-DSS, HIPAA, GDPR)—without blocking the hot request path.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`03-encryption-at-rest-and-in-transit.md`](./03-encryption-at-rest-and-in-transit.md) |
| **Time to Read** | 20–25 minutes |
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
- **Audit Logging:** Structured, append-only records of security-relevant events (logins, permission changes, admin actions, data exports, payment mutations), distinct from debug/application logs.
- **Why it exists:** Unlike debug logs (which can be sampled or dropped during a spike), **audit logs must be complete, tamper-evident, and retained for 1–7+ years** to satisfy legal discovery, incident forensics, and compliance frameworks (SOC 2, PCI-DSS, HIPAA).

---

## 2. Intuition & Mental Model
- **Application Logs = Security Camera DVR on a 7-Day Loop:** Useful for debugging; okay to drop frames or lower resolution when disk fills up.
- **Audit Logs = Flight Data Recorder (Black Box) + Notarized Ledger:** Must survive crashes, cannot be silently edited even by a compromised root admin, and links every entry to the previous one via cryptographic hashes (**hash chain / Merkle tree**).
- **Core Invariant:** **Separation of Duties**—the service or admin generating audit events must **never** have `DELETE` or `OVERWRITE` permissions on the audit archive.

---

## 3. How It Works Inside
1. **Structured Event Capture:** Services emit canonical JSON/Protobuf audit events (`actor_id`, `action`, `resource_id`, `ip`, `trace_id`, `timestamp_utc`, `outcome`) with **PII/secrets scrubbed**.
2. **Durable Async Pipeline:** Events are written to a local WAL/Kafka topic (decoupling latency from the hot API path) or synchronously via a **Transactional Outbox** for regulated financial/admin mutations.
3. **Tamper-Evident Sealing & WORM Storage:**
   - A batcher computes a **SHA-256 hash chain / Merkle root** over each 5-minute batch, signs it with an HSM/KMS key, and writes the compressed Parquet/JSONL batch to **WORM (Write-Once-Read-Many)** object storage (e.g., S3 Object Lock in Compliance Mode).
   - Cross-account replication sends a copy to an isolated **Security/Audit AWS Account** that production engineers cannot access.

```mermaid
flowchart LR
    SVC[API Service] -->|1. Audit Event| K[Kafka / Durable WAL]
    K -->|2. Scrub PII + Batch| AGG[Audit Aggregator]
    AGG -->|3. Sign Merkle Root| KMS[KMS / HSM]
    AGG -->|4. Compressed Batch| WORM[(S3 Object Lock WORM)]
    WORM -.->|5. Cross-Account Copy| SEC[(Isolated Security Vault)]
```
*Legend: Solid lines = hot/nearline audit pipeline; dashed line = cross-account immutable replication.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_addendum.py`:

### 7-Year Audit Storage & Compression Math
Suppose a platform generates **10,000 auditable events/sec** at 1x baseline, with **1.5 KB** raw JSON per event and **5:1 zstd compression** (**300 B** compressed per event):
- **Daily raw volume:**
  $$10{,}000 \times 1{,}500\text{ B} \times 86{,}400\text{ s} = \mathbf{1{,}207.0\text{ GiB/day}}$$
- **Daily compressed volume (5:1):**
  $$1{,}207.0 / 5 = \mathbf{241.4\text{ GiB/day}}$$
- **7-Year WORM Retention:**
  $$241.4\text{ GiB/day} \times 365 \times 7 \approx \mathbf{602.3\text{ TiB}}$$
- **Takeaway:** At 602 TiB, keeping 7 years in hot Elasticsearch/SIEM would cost millions; instead, keep **30–90 days** indexed in a queryable SIEM/ClickHouse and tier the remaining **~600 TiB** to compressed Parquet on **S3 Glacier / Object Lock** (queryable on-demand via Athena/Trino).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | Audit Rate | Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 10k events/s | Minimal; Kafka + S3 batching handles easily. | Async Kafka -> S3 Object Lock + 30d SIEM index. |
| **10x (Spike)** | 100k events/s | SIEM indexing lags behind; synchronous audit writes slow down APIs. | Separate **hot SIEM indexing** (sampled/filtered) from **cold WORM archival** (100% lossless via Kafka -> S3). |
| **100x (Extreme)** | 1M events/s | Audit log volume (1.5 GB/s raw) saturates network/Kafka brokers during an attack or brute-force storm. | **Deduplicate/aggregate** repetitive `401/403` auth failures at the edge (e.g., *"10,000 failed logins from IP X in 10s"*) while keeping 100% of state-changing mutations. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Fail-Closed Audit Block** | Entire API goes down (`503`) when the audit pipeline lags. | Service blocks synchronously on HTTP call to central audit service. | Use **local disk WAL / Kafka** with async flush; only fail-closed on critical admin/IAM/financial mutations. |
| **Brute-Force / Scanner Log Flood** | Audit pipeline backs up 10x–100x; storage costs spike. | Botnet triggers millions of `401 Unauthorized` audit events per minute. | Rate-limit at WAF and emit **aggregated summary audit events** for repeated identical auth rejections. |
| **PII / Secret Leakage in Audit Trail** | Compliance violation (PCI/GDPR) inside immutable 7-year WORM storage! | Request body containing credit card/password logged verbatim. | Enforce **strict allowlist schemas** + regex/field-level redaction *before* writing to Kafka/WORM. |
| **Admin Tampering** | Compromised root admin deletes audit trail to hide tracks. | Audit bucket lives in the same account with `s3:DeleteObject` allowed. | Use **S3 Object Lock (Compliance Mode)** + **cross-account replication** to a Security-only account. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Async Kafka -> WORM Object Storage** | Zero hot-path latency impact; cheap 7-year storage; lossless. | Small window (milliseconds–seconds) of data loss if a node crashes before Kafka flush. | General API audit trails, data-access logs. |
| **Transactional Outbox (DB + Audit Row)** | Atomic: either both the business mutation and audit row commit, or neither does. | Adds write load to the OLTP database. | Financial ledgers, IAM permission changes, compliance-critical mutations. |
| **DB Triggers / CDC (Debezium)** | Captures every row change automatically even if an admin runs raw SQL. | Lacks app-level context (`trace_id`, end-user `actor_id`) unless passed via session variables. | Tracking table-level schema/data mutations for forensics. |

---

## 8. When to Use (and When NOT to Use)
- **Use WORM + Cross-Account Audit Logging** for all authentication, authorization, admin, and sensitive data-access events.
- **Do NOT sample audit logs** (unlike debug logs or traces)—an attacker will hide in the unsampled 99%.
- **Do NOT store raw PII or secrets** in immutable WORM logs—you cannot `DELETE` them later for GDPR without crypto-shredding.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do audit logs differ from application/debug logs?</summary>

- **Concise Answer:** Audit logs record *who did what, when, and to which resource* for security/compliance, must never be sampled or silently dropped, and must be tamper-evident and retained for years.
- **Go Deeper:** Application logs are ephemeral, high-volume, and safe to sample or shed under extreme load; audit logs require strict schema governance and WORM retention.
- **Common Trap:** Mixing audit events into `stdout` debug logs and dropping them when FluentBit/Logstash backs up during an outage.
</details>

<details>
<summary>2. [Intermediate] How do you prevent a compromised production root admin from deleting audit logs?</summary>

- **Concise Answer:** Ship logs immediately to an **isolated Security Account** and enable **WORM storage** (e.g., S3 Object Lock in Compliance Mode), which blocks even the root user from deleting objects before the retention date.
- **Go Deeper:** Combine WORM with signed Merkle roots so any gap or tampering in the sequence is cryptographically detectable.
- **Common Trap:** Relying on IAM permissions in the same AWS account—a root/admin compromise can simply alter the IAM policy and delete the logs.
</details>

<details>
<summary>3. [Intermediate] Should audit logging be synchronous (fail-closed) or asynchronous (fail-open)?</summary>

- **Concise Answer:** Use **Transactional Outbox** (synchronous atomicity) for high-stakes mutations (IAM changes, wire transfers), and **async buffered pipelines** (local WAL -> Kafka) for high-volume read/access audit events.
- **Go Deeper:** Synchronous HTTP calls to a remote audit service couple your API's availability to your logging pipeline's availability.
- **Common Trap:** Making every `GET` request block synchronously on an Elasticsearch audit write.
</details>

<details>
<summary>4. [Advanced] How do you verify that a 7-year-old audit archive hasn't been altered?</summary>

- **Concise Answer:** Chain each batch's SHA-256 hash to the previous batch (or build a **Merkle tree** per time window) and sign the root hash with an asymmetric KMS/HSM key.
- **Go Deeper:** Tools like AWS CloudTrail Log File Integrity Validation use this exact chained-digest + RSA-signature mechanism.
- **Common Trap:** Encrypting the log file without a MAC/signature—encryption alone doesn't prove completeness or detect deleted batches.
</details>

<details>
<summary>5. [Advanced] How do you store 600 TiB of 7-year audit logs affordably while still allowing fast incident queries?</summary>

- **Concise Answer:** Use a **two-tier architecture**: index the most recent 30–90 days in a fast SIEM/ClickHouse cluster, and store all 7 years as **zstd-compressed Parquet** partitioned by `date/tenant` on S3 Glacier/Object Lock for on-demand Athena/Trino queries.
- **Go Deeper:** Partitioning by `year/month/day` lets incident responders scan only a single day's partition (~240 GiB) in seconds instead of scanning 600 TiB.
- **Common Trap:** Keeping 7 years of raw JSON in Elasticsearch, which costs orders of magnitude more in NVMe/RAM than object storage.
</details>

---

## 10. Further Reading
- [AWS CloudTrail Log File Integrity Validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-enabling.html)
- [NIST SP 800-92 — Guide to Computer Security Log Management](https://csrc.nist.gov/publications/detail/sp/800-92/final)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

**Navigation:** [Prev: 03 Encryption at Rest & in Transit](./03-encryption-at-rest-and-in-transit.md) | [Module Index](./README.md) | [Next: 05 Observability: Metrics, Logs & Traces](./05-observability-metrics-logs-traces.md)
