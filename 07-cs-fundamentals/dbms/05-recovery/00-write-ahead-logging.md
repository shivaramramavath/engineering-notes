# Write-Ahead Logging (WAL)

> **Summary:** Write-Ahead Logging guarantees durability and atomicity by requiring every modification to be recorded in a sequential, append-only log on stable storage before the corresponding modified data page is written to disk.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Transactions & Concurrency](../04-transactions-and-concurrency/README.md), [Disks, Pages, and the Buffer Pool](../06-storage-and-indexing/00-disks-pages-and-buffer-pool.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
**Write-Ahead Logging (WAL)** is a recovery protocol used by relational and modern storage engines to preserve **Atomicity** and **Durability** across crashes while avoiding random disk I/O on every transaction commit.

WAL enforces two strict ordering rules:
1. **Undo Rule (Before Dirty Page Eviction):** A modified (dirty) data page in the buffer pool **must not** be written to disk until all log records describing the updates on that page—specifically the `before-image` (undo information)—have been flushed to stable storage (`flushedLSN >= pageLSN`).
2. **Redo Rule (Before Commit Completes):** A transaction **cannot** be considered committed until all of its log records—including its `COMMIT` record and `after-image` (redo information)—are flushed to stable storage.

## 2. Why It Exists
- **Random vs. Sequential I/O:** A single transaction may modify rows scattered across dozens of 8 KB or 16 KB data pages. Flushing all modified data pages synchronously at commit (**FORCE** policy) causes expensive random disk writes and destroys throughput. Appending compact log records to a sequential WAL file is orders of magnitude faster.
- **Buffer Pool Eviction Pressure:** Under memory pressure, the buffer pool may need to evict a dirty page belonging to an **uncommitted** transaction (**STEAL** policy). Without WAL, that uncommitted change would overwrite disk state with no way to roll it back if the system crashes.
- **Crash Safety:** If power fails mid-transaction or mid-flush, the database needs a deterministic, durable record of what was committed (to redo) and what was uncommitted (to undo).

## 3. Intuition & Analogy
Imagine a bank teller updating ledgers in a vault:
- Updating the master ledger books (data pages) in the vault takes time because the books are heavy and stored on different shelves (random disk I/O).
- Instead of walking to the vault for every deposit, the teller writes a one-line receipt in a **chronological carbon-copy journal** on the desk (the WAL) before handing the customer a confirmation, and before ever altering a master ledger book.
- If the power goes out, the manager reads the chronological journal from the last known safe point: any transaction with a `COMMIT` entry is re-applied to the master ledgers, and any half-finished transaction without a `COMMIT` entry is reversed using the journal's "before" values.

## 4. How It Works
```mermaid
flowchart LR
    T["Transaction Modifies Tuple"] --> BP["Update Page in Buffer Pool (Dirty Bit = 1, Set pageLSN)"]
    T --> LB["Append Log Record to WAL Buffer (with LSN)"]
    BP -->|"Eviction Check: flushedLSN >= pageLSN?"| WAL["Flush WAL Buffer to Disk (fsync)"]
    LB -->|"On COMMIT or WAL Buffer Full"| WAL
    WAL -->|"Safe to Evict"| DP["Write Dirty Data Page to Disk"]
```

### Step-by-Step Mechanics
1. **In-Memory Modification:** A transaction updates a tuple in a buffer pool frame. The engine generates a log record containing `[LSN, TxnID, PrevLSN, Type, PageID, BeforeImage, AfterImage]`, appends it to the **WAL buffer** in RAM, and stamps the buffer page header with `pageLSN = LSN`.
2. **Commit Path (NO-FORCE):** When the client issues `COMMIT`, the engine appends a `COMMIT` log record and flushes the WAL buffer up to that LSN to disk via `fsync()` (or `fdatasync()`). The modified data pages remain dirty in RAM and are flushed lazily in the background.
3. **Eviction Path (STEAL):** If the buffer manager selects a dirty page for eviction, it checks `flushedLSN >= pageLSN`. If false, it forces a WAL flush up to `pageLSN` *first*, then writes the data page to disk.
4. **Torn-Page Protection:** Disk sectors (512 B or 4 KB) are smaller than DB pages (8 KB or 16 KB). A crash mid-page-write can leave a half-updated (**torn**) page on disk. Engines prevent this via **Full-Page Writes** (logging the entire page image on the first modification after a checkpoint, as in PostgreSQL) or a **Doublewrite Buffer** (writing pages to a contiguous staging area before writing to the tablespace, as in InnoDB).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **LSN (Log Sequence Number)** | Monotonically increasing identifier (often a byte offset in the WAL) uniquely ordering every log record. |
| **`pageLSN`** | Header field stored on each data page recording the LSN of the most recent log record that modified that page. |
| **`flushedLSN`** | Highest LSN guaranteed to be durably persisted on stable storage. |
| **STEAL Policy** | Buffer manager is allowed to write dirty pages of uncommitted transactions to disk before commit (requires Undo logging). |
| **NO-FORCE Policy** | Buffer manager is *not* required to flush all dirty pages to disk at transaction commit (requires Redo logging). |
| **Group Commit** | Batching multiple concurrent transactions' `COMMIT` log flushes into a single `fsync()` call to amortize disk sync latency. |
| **Full-Page Write (FPW)** | Writing the entire page image into the WAL the first time a page is dirtied after a checkpoint to protect against torn pages. |

## 6. Worked Example / Numerical
**Scenario:** Compare I/O latency for 1,000 concurrent `UPDATE` transactions, each modifying 4 scattered 8 KB pages, on an SSD with:
- Random 8 KB write latency = `0.15 ms`
- Sequential WAL `fsync` latency = `0.20 ms` (amortized across a group commit batch of 50 transactions)

1. **FORCE (no WAL, flush dirty data pages at commit):**
   - Each transaction performs 4 random page writes = $4 \times 0.15\text{ ms} = 0.60\text{ ms}$ (if serialized) or 4 IOPS per transaction.
   - Total I/Os for 1,000 transactions = $1,000 \times 4 = 4,000$ random data page writes.
2. **NO-FORCE + WAL + Group Commit (batch size 50):**
   - Each transaction appends ~200 B to the WAL buffer (in-memory).
   - 1,000 transactions require $1,000 / 50 = 20$ sequential `fsync()` calls.
   - Total WAL sync time = $20 \times 0.20\text{ ms} = 4.0\text{ ms}$ total for all 1,000 commits (0.004 ms amortized per commit), while dirty data pages are coalesced in the buffer pool and flushed asynchronously.

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Converts random commit-time I/O into sequential append-only I/O.
  - Supports **STEAL / NO-FORCE**, maximizing buffer pool efficiency and transaction throughput.
  - Enables asynchronous replication and Point-in-Time Recovery (PITR) by streaming/archiving the WAL.
- **Disadvantages:**
  - **Write Amplification:** Every modification is written twice (once to WAL, once to data files; even more with Full-Page Writes or Doublewrite Buffer).
  - **Recovery Time:** Crash recovery must scan and replay WAL records since the last checkpoint.
  - **Disk Space:** Active WAL segments must be retained until checkpoints and replication/archiving complete.

## 8. Comparison Table
| Policy Combination | Flush Dirty Pages at Commit? | Evict Uncommitted Dirty Pages? | Undo Needed? | Redo Needed? | Typical Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **STEAL / NO-FORCE** | No | Yes | Yes | Yes | Production OLTP (PostgreSQL, InnoDB, Oracle) |
| **NO-STEAL / FORCE** | Yes | No | No | No | Theoretical / impractical for large txns |
| **STEAL / FORCE** | Yes | Yes | Yes | No | Rare (high commit latency) |
| **NO-STEAL / NO-FORCE** | No | No | No | Yes | Small-transaction / memory-abundant systems |

## 9. Real-World Usage
- **PostgreSQL (`pg_wal`):** Stores 16 MB WAL segments by default; uses `full_page_writes = on` after checkpoints to guard against torn pages; `synchronous_commit` controls whether commit waits for WAL `fsync`.
- **MySQL InnoDB:** Uses a circular redo log (`#ib_redo` in MySQL 8.0.30+) for redo and separate **undo tablespaces** for undo/MVCC; uses the **doublewrite buffer** instead of full-page WAL writes for torn-page protection.
- **SQLite:** Supports both rollback journal mode (default) and `PRAGMA journal_mode = WAL`, where readers do not block writers and writes append to a `-wal` file.

## 10. Common Misconceptions
- *"WAL writes data pages to the log."* — False. Standard WAL records **changes** (before/after images or physiological deltas), except for the first modification after a checkpoint when Full-Page Writes are enabled.
- *"Disabling `fsync` or `synchronous_commit` makes WAL useless."* — Partially false: `synchronous_commit = off` in PostgreSQL still preserves database consistency (atomicity/page integrity), though the last few hundred milliseconds of committed transactions may be lost on a crash. Turning `fsync = off` altogether risks **database corruption** on power loss.
- *"WAL is only for crash recovery."* — False. Streaming replication, logical decoding/CDC (Change Data Capture), and Point-in-Time Recovery all consume the WAL.

## 11. Quick Revision
- WAL enforces two rules: **flush log before dirty page eviction** (Undo rule) and **flush log before commit returns** (Redo rule).
- Production DBMSs use **STEAL + NO-FORCE** for maximum performance, requiring both Undo and Redo.
- Every data page tracks `pageLSN`; the buffer manager ensures `flushedLSN >= pageLSN` before writing a dirty page.
- Group commit batches multiple transaction `COMMIT` records into one `fsync()`.
- Torn pages are prevented via **Full-Page Writes** (PostgreSQL) or a **Doublewrite Buffer** (InnoDB).
- **1-Minute Spoken Interview Answer:** "Write-Ahead Logging ensures atomicity and durability without forcing slow random data-page writes on every commit. Under a STEAL/NO-FORCE buffer pool, the DBMS can evict uncommitted dirty pages and defer flushing committed dirty pages, as long as it follows two rules: log records must be flushed to disk before any dirty page they modified is evicted (`flushedLSN >= pageLSN`), and all of a transaction's log records must be flushed before `COMMIT` succeeds. This turns commit I/O into fast sequential appends, amortizable via group commit."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the two fundamental rules of Write-Ahead Logging?</summary>

- **Concise Answer (2–5 sentences):** First, before a dirty page can be written from the buffer pool to disk, all log records pertaining to that page (including undo info) must be flushed to stable storage (`flushedLSN >= pageLSN`). Second, a transaction cannot commit until all of its log records, including the `COMMIT` record, are flushed to stable storage.
- **Go Deeper:** The first rule supports **STEAL** (allowing recovery to undo uncommitted changes that leaked to disk). The second rule supports **NO-FORCE** (allowing recovery to redo committed changes that were still only in RAM at crash time).
- **Likely Follow-Up:** What happens if you violate the first rule? *Answer:* An uncommitted change reaches disk, a crash occurs before the undo log is flushed, and recovery cannot roll back the partial transaction—violating Atomicity.
- **Common Trap:** Saying "the data page must be written before the log"—that is the exact opposite of WAL.
</details>

<details>
<summary>2. [Basic] Why do databases use STEAL and NO-FORCE buffer pool policies?</summary>

- **Concise Answer (2–5 sentences):** **STEAL** allows the buffer pool to evict dirty pages of long-running uncommitted transactions when memory is full, instead of stalling other queries. **NO-FORCE** avoids flushing scattered dirty data pages synchronously at every `COMMIT`, keeping commit latency low and allowing multiple updates to the same page to coalesce in RAM.
- **Go Deeper:** Together, STEAL + NO-FORCE maximize throughput and memory utilization, at the cost of requiring both Undo and Redo during crash recovery.
- **Likely Follow-Up:** Which policy eliminates the need for Undo? *Answer:* NO-STEAL.
- **Common Trap:** Confusing STEAL/NO-FORCE with isolation levels; they are buffer-manager recovery policies, not concurrency anomalies.
</details>

<details>
<summary>3. [Intermediate] How does `pageLSN` work with `flushedLSN` during buffer pool eviction?</summary>

- **Concise Answer (2–5 sentences):** Whenever a transaction modifies a page in RAM, it writes the LSN of the new log record into the page's `pageLSN` header. When the buffer manager wants to evict that dirty page, it checks if `flushedLSN >= pageLSN`. If not, it flushes the WAL buffer up to `pageLSN` before writing the page to disk.
- **Go Deeper:** This single comparison guarantees the WAL Undo rule without tracking per-page log queues.
- **Likely Follow-Up:** Does `pageLSN` live on disk too? *Answer:* Yes, it is part of the page header, which is also critical during Redo to skip already-applied log records.
- **Common Trap:** Thinking `pageLSN` is updated only at commit time; it is updated on every page modification.
</details>

<details>
<summary>4. [Intermediate] What is a torn page, and how does WAL protect against it?</summary>

- **Concise Answer (2–5 sentences):** A torn page occurs when a crash happens while writing an 8 KB or 16 KB database page onto smaller 512 B or 4 KB disk sectors, leaving a mix of old and new bytes on disk. Redo deltas cannot safely apply to a corrupted page. Databases prevent this using **Full-Page Writes** (logging the entire page image on its first modification after a checkpoint) or a **Doublewrite Buffer** (staging full pages sequentially before overwriting the tablespace).
- **Go Deeper:** PostgreSQL uses `full_page_writes`; InnoDB uses a doublewrite buffer, which avoids bloating the redo log at the cost of writing pages twice to the data volume.
- **Likely Follow-Up:** Why does PostgreSQL only need a Full-Page Write on the *first* modification after a checkpoint? *Answer:* Because once that full-page image is in the WAL, subsequent incremental WAL records can replay on top of it if the disk page tears later.
- **Common Trap:** Assuming RAID or SSDs eliminate torn pages; without atomic 16 KB hardware writes or CoW, power loss during a multi-sector write can still tear a page.
</details>

<details>
<summary>5. [Intermediate] What is Group Commit and why is it important?</summary>

- **Concise Answer (2–5 sentences):** Group commit batches the WAL flushes of multiple concurrent transactions that commit within a short window into a single `fsync()` system call. Because `fsync()` is limited by storage sync latency (e.g., 0.1–2 ms), group commit prevents `fsync()` from becoming a serial bottleneck under high concurrency.
- **Go Deeper:** In PostgreSQL, `commit_delay` and `commit_siblings` tune group commit; InnoDB automatically groups concurrent `trx_commit` flushes waiting on the log buffer mutex.
- **Likely Follow-Up:** Does group commit violate Durability? *Answer:* No—each transaction still waits until the shared `fsync()` completes before receiving a `COMMIT` acknowledgment.
- **Common Trap:** Confusing group commit with `synchronous_commit = off` (asynchronous commit, which returns before `fsync()`).
</details>

<details>
<summary>6. [Intermediate] What is the difference between physical, logical, and physiological logging?</summary>

- **Concise Answer (2–5 sentences):** **Physical logging** records exact byte-level before/after images at specific page offsets. **Logical logging** records high-level operations (e.g., "insert tuple X into table Y"). **Physiological logging**—used by ARIES and PostgreSQL—identifies a specific **page** physically, then describes the operation **logically** within that page (e.g., "insert slot 4 on page 102").
- **Go Deeper:** Pure logical logging breaks if a crash leaves a structural modification (like a B+ tree split) half-done. Pure physical logging creates huge logs when tuples shift inside a slotted page. Physiological logging combines compact records with page-level determinism.
- **Likely Follow-Up:** Why does logical replication (CDC) still exist if engines use physiological WAL? *Answer:* Logical decoding reconstructs row-level changes from WAL (or logs row events separately in MySQL binlog) for cross-version/cross-engine replication.
- **Common Trap:** Claiming PostgreSQL WAL is purely logical; PostgreSQL WAL is physical/physiological, which is why physical streaming replicas must match major version and CPU architecture.
</details>

<details>
<summary>7. [Advanced] Why does MySQL InnoDB have both a Redo Log and Undo Logs, while PostgreSQL has only WAL?</summary>

- **Concise Answer (2–5 sentences):** InnoDB modifies data pages **in place** and stores old row versions in separate **undo tablespaces** to support both MVCC snapshots and transaction rollback; its redo log records changes to both data pages and undo pages. PostgreSQL uses **append-only MVCC** (new tuple versions are written to new heap slots, leaving old tuples in place until `VACUUM`), so it never needs to physically undo an aborted tuple's values—it simply marks the transaction aborted in `pg_xact`.
- **Go Deeper:** Because PostgreSQL doesn't overwrite old tuple versions in place, its WAL primarily serves **Redo** (plus full-page images for torn pages), whereas InnoDB's redo log must protect undo segments too.
- **Likely Follow-Up:** What happens in PostgreSQL if a transaction aborts? *Answer:* An `ABORT` record is written to WAL and the transaction's commit-status bits in `pg_xact` (CLOG) remain marked aborted; readers ignore tuples created by aborted transactions.
- **Common Trap:** Assuming PostgreSQL has an undo log like Oracle or InnoDB.
</details>

<details>
<summary>8. [Advanced] What happens if the WAL disk fills up?</summary>

- **Concise Answer (2–5 sentences):** The database **halts all write transactions** (and may panic/shut down safely) because it cannot log new modifications without violating the WAL protocol. Read-only queries may continue until a write or checkpoint is needed.
- **Go Deeper:** Common causes include stuck replication slots retaining old WAL segments, failing archive commands (`archive_command`), or long-running transactions preventing log recycling.
- **Likely Follow-Up:** Can you simply delete old files in `pg_wal` to free space? *Answer:* Never manually delete files in `pg_wal`; doing so can corrupt the database and break recovery. Instead, drop stale replication slots or fix archiving and trigger a checkpoint.
- **Common Trap:** Thinking the database just overwrites old WAL segments unconditionally; it can only recycle segments that are no longer needed for crash recovery, archiving, or replication.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A buffer pool has 3 frames containing dirty pages `P1 (pageLSN=105)`, `P2 (pageLSN=120)`, and `P3 (pageLSN=98)`. Currently `flushedLSN = 100`. Which page(s) can be evicted *without* flushing the WAL buffer first?
   - **Solution:** Only `P3` (`pageLSN = 98 <= flushedLSN = 100`). Evicting `P1` or `P2` requires flushing the WAL buffer up to `105` or `120` first.
2. **Problem:** Transaction `T1` updates `P5` (`LSN=201`) and `P6` (`LSN=202`), then crashes *before* issuing `COMMIT`. Assume `P5` was evicted to disk before the crash (`flushedLSN` reached `201`), while `P6` remained only in RAM. What must recovery do to `P5` and `P6`?
   - **Solution:** Since `T1` has no `COMMIT` record, `T1` must be rolled back (**Undo**). `P5` on disk contains `T1`'s uncommitted write, so recovery applies `LSN=201`'s before-image to `P5`. `P6` was never written to disk, so its on-disk copy is already clean (though applying Undo of `202` is idempotent if replayed).

## 14. Further Reading
- [PostgreSQL Documentation: Write-Ahead Logging (WAL)](https://www.postgresql.org/docs/current/wal-intro.html)
- [MySQL 8.4 Reference Manual: InnoDB Redo Log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)
- [SQLite Documentation: Write-Ahead Logging](https://www.sqlite.org/wal.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Undo, Redo, and Checkpoints](./01-undo-redo-and-checkpoints.md)
