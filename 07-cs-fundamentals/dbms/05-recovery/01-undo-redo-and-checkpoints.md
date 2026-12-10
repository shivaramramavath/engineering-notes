# Undo, Redo, and Checkpoints

> **Summary:** Crash recovery restores database consistency after failure by redoing committed changes missing from disk and undoing uncommitted changes that leaked to disk, using periodic checkpoints to bound recovery time.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Write-Ahead Logging](./00-write-ahead-logging.md) |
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
**Undo**, **Redo**, and **Checkpointing** are the core mechanisms of log-based crash recovery:
- **Redo (Forward Recovery):** Re-applies `after-image` values from the WAL for committed transactions whose dirty pages were not yet flushed to disk before a crash.
- **Undo (Backward Recovery):** Reverses `before-image` values from the WAL for uncommitted (active/aborted) transactions whose dirty pages were evicted to disk before the crash.
- **Checkpointing:** A periodic synchronization event that records a safe starting point in the WAL and flushes dirty buffer pool pages so recovery does not have to replay the entire log from the beginning of time.

## 2. Why It Exists
- **Bounding Recovery Time:** Without checkpoints, a database running for months would accumulate terabytes of WAL; recovering from a crash would require replaying every log record since database creation.
- **Reclaiming Log Space:** WAL segments older than the oldest LSN needed for crash recovery (determined by the checkpoint) can be safely recycled or archived.
- **Handling Both STEAL and NO-FORCE:** Undo handles uncommitted dirty pages written to disk (STEAL), while Redo handles committed dirty pages lost from RAM (NO-FORCE).

## 3. Intuition & Analogy
Think of a video game with **auto-save checkpoints** and an **action log**:
- If the console loses power, you don't replay the entire game from Level 1—you load the last **checkpoint** (the saved state on disk) and replay only the recorded actions after that point.
- A **sharp (blocking) checkpoint** pauses the game while saving everything to disk. A **fuzzy (non-blocking) checkpoint** saves in the background while you keep playing, noting which items were still mid-action when the save began.

## 4. How It Works
```mermaid
flowchart LR
    T0["Time: Older WAL (Recyclable)"] --> CP_START["BEGIN_CHECKPOINT"]
    CP_START -->|"Fuzzy: Flush Dirty Pages Async"| CP_END["END_CHECKPOINT (Active Txns + Dirty Page Table)"]
    CP_END --> RUN["Normal Txn Processing"]
    RUN --> CRASH["CRASH!"]
    CRASH --> REC["Recovery Starts at Earliest Needed LSN (min recLSN)"]
```

### Recovery Modes (Update Strategies)
1. **Immediate Update (Undo/Redo):** Updates may reach disk before commit (**STEAL**) and may stay in RAM after commit (**NO-FORCE**). Recovery runs **Undo** on uncommitted transactions and **Redo** on committed ones.
2. **Deferred Update (No-Undo/Redo):** Dirty pages are never written to disk before commit (**NO-STEAL**). Only `after-images` are needed; recovery only redoes committed transactions.
3. **Shadow / Force Update (Undo/No-Redo):** All dirty pages are flushed at commit (**FORCE**). Recovery only undoes uncommitted transactions.

### Sharp vs. Fuzzy Checkpoints
- **Sharp (Consistent) Checkpoint:**
  1. Stop accepting new transactions and wait for active transactions to finish (or quiesce).
  2. Flush WAL buffer to disk.
  3. Flush **all** dirty buffer pool pages to disk.
  4. Write a `CHECKPOINT` record to WAL.
  - *Problem:* Causes severe latency spikes / "checkpoint stalls" on large buffer pools.
- **Fuzzy (Non-Blocking) Checkpoint:**
  1. Write `BEGIN_CHECKPOINT` to WAL.
  2. Snapshot the **Active Transaction Table (ATT)** and **Dirty Page Table (DPT)** without stopping transactions.
  3. Flush dirty pages gradually in the background (throttled/spread over time).
  4. Write `END_CHECKPOINT` (containing ATT and DPT) to WAL and update the master record pointer.
  - *Result:* Zero downtime during checkpointing; recovery starts from the earliest `recLSN` in the DPT (or `BEGIN_CHECKPOINT` if DPT is empty), not necessarily from `END_CHECKPOINT`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Idempotence (of Redo/Undo)** | Applying the same Redo or Undo operation multiple times produces the exact same result as applying it once (critical if a crash occurs *during* recovery). |
| **Sharp Checkpoint** | Blocking checkpoint that pauses writes and flushes all dirty pages to disk before recording the checkpoint. |
| **Fuzzy Checkpoint** | Non-blocking checkpoint that logs active transactions and dirty pages while transactions continue running, flushing dirty pages asynchronously. |
| **Redo Point (Checkpoint LSN)** | The LSN from which crash recovery must begin scanning forward to redo missing updates. |
| **Checkpoint Storm / I/O Spike** | Performance degradation caused by flushing too many dirty pages aggressively at once. |

## 6. Worked Example / Numerical
**Scenario:** Consider the following WAL sequence where a **fuzzy checkpoint** occurred and then the system crashed:

| LSN | Txn | Operation |
| :---: | :---: | :--- |
| 101 | T1 | `UPDATE P1 (old=10, new=20)` |
| 102 | — | `BEGIN_CHECKPOINT` |
| 103 | T2 | `UPDATE P2 (old=50, new=60)` |
| 104 | — | `END_CHECKPOINT (Active: [T1], DPT: [P1 recLSN=101])` |
| 105 | T1 | `COMMIT` |
| 106 | T3 | `UPDATE P3 (old=70, new=80)` |
| 107 | T2 | `UPDATE P1 (old=20, new=30)` |
| 108 | — | **CRASH** |

**Recovery Analysis:**
1. **Scan from `END_CHECKPOINT` (104) forward:**
   - At 104: Active = `{T1}`.
   - At 103 (before 104, but T2 was active or started at 103): `T2` is active. (In a real system, `BEGIN_CHECKPOINT` at 102 and `END_CHECKPOINT` at 104 capture all active txns; scanning from `min(recLSN)=101` discovers `T2`).
   - At 105: `T1` commits → move `T1` to **Committed**.
   - At 106: `T3` updates `P3` → `T3` is **Active (Uncommitted)**.
   - At 107: `T2` updates `P1` → `T2` is **Active (Uncommitted)**.
2. **Outcome:**
   - **REDO:** `T1` (`LSN 101`: `P1 = 20`) if `P1.pageLSN < 101`.
   - **UNDO (reverse LSN order):**
     - `LSN 107`: `P1` restored to `20` (for `T2`).
     - `LSN 106`: `P3` restored to `70` (for `T3`).
     - `LSN 103`: `P2` restored to `50` (for `T2`).
   - Final consistent state: `P1 = 20`, `P2 = 50`, `P3 = 70`.

## 7. Advantages, Disadvantages & Trade-Offs
- **Frequent Checkpoints:**
  - *Pro:* Fast crash recovery; less WAL disk space retained.
  - *Con:* Higher background write I/O; in PostgreSQL, more frequent **Full-Page Writes** right after each checkpoint, increasing WAL volume.
- **Infrequent Checkpoints:**
  - *Pro:* Better steady-state write coalescing in RAM (hot pages modified 100 times are flushed once); fewer Full-Page Writes.
  - *Con:* Longer crash recovery (RTO) and larger WAL retention on disk.

## 8. Comparison Table
| Feature | Deferred Update (NO-UNDO / REDO) | Immediate Update (UNDO / REDO) | Sharp Checkpoint | Fuzzy Checkpoint |
| :--- | :--- | :--- | :--- | :--- |
| **Buffer Policy** | NO-STEAL / NO-FORCE | STEAL / NO-FORCE | Any | STEAL / NO-FORCE |
| **Blocks Transactions?** | No (unless buffer full of uncommitted pages) | No | Yes (stalls writes) | No |
| **Undo Required?** | No | Yes | Depends on policy | Yes |
| **Recovery Start Point** | Last checkpoint | Earliest `recLSN` / active txn | Checkpoint LSN | Earliest `recLSN` in DPT |
| **Production Use** | Rare | Standard (ARIES, InnoDB) | Legacy / manual `CHECKPOINT` | Standard |

## 9. Real-World Usage
- **PostgreSQL:** Performs fuzzy checkpoints spread over `checkpoint_completion_target` (default `0.9`, meaning dirty page writes are paced across 90% of `checkpoint_timeout` to avoid I/O spikes). `max_wal_size` triggers earlier checkpoints if WAL grows too fast.
- **MySQL InnoDB:** Uses a **fuzzy checkpoint** mechanism ("adaptive flushing") that continuously flushes the oldest dirty pages based on `recLSN` age and redo log occupancy (`innodb_io_capacity`).
- **SQLite (WAL mode):** Checkpoints copy committed frames from `-wal` back into the main database file (`PASSIVE`, `FULL`, `RESTART`, `TRUNCATE` modes).

## 10. Common Misconceptions
- *"After a checkpoint, no log records before the checkpoint are ever needed."* — False for fuzzy checkpoints! If a dirty page was modified *before* `BEGIN_CHECKPOINT` and wasn't flushed yet, its `recLSN` precedes the checkpoint, so recovery must start from that earlier `recLSN`.
- *"Undo runs before Redo."* — In standard ARIES-style recovery, **Redo runs first** (to restore the exact pre-crash state, including uncommitted updates), and **Undo runs second**. Running Undo before Redo can cause Redo to overwrite undone values!
- *"Checkpoints are the same as backups."* — False. A checkpoint only synchronizes dirty buffer pool pages to the existing data files on disk; it does not create a separate copy against media failure.

## 11. Quick Revision
- **Redo** replays `after-images` of committed transactions (required by NO-FORCE).
- **Undo** reverses `before-images` of uncommitted transactions (required by STEAL).
- **Redo and Undo must be idempotent** in case the system crashes again during recovery.
- **Sharp checkpoints** stall traffic to flush all dirty pages; **fuzzy checkpoints** flush dirty pages asynchronously in the background.
- Tuning checkpoint frequency trades **recovery time + WAL size** against **steady-state write amplification**.
- **1-Minute Spoken Interview Answer:** "In a STEAL/NO-FORCE database, crash recovery uses Redo to replay committed changes that were only in memory and Undo to roll back uncommitted changes that were evicted to disk. Because replaying the entire WAL from day one would be too slow, the DBMS takes periodic checkpoints. Production databases use fuzzy checkpoints that snapshot the active transactions and dirty page table without blocking queries, then spread dirty-page flushes smoothly over time so neither normal latency nor crash recovery time suffers."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Redo and Undo in database recovery?</summary>

- **Concise Answer (2–5 sentences):** **Redo** re-applies the new values (`after-images`) of committed transactions whose modified pages were not yet flushed to disk before a crash. **Undo** restores the old values (`before-images`) of uncommitted transactions whose dirty pages were evicted to disk before the crash.
- **Go Deeper:** Redo scans **forward** from the recovery start point; Undo scans **backward** from the crash point in reverse LSN order.
- **Likely Follow-Up:** Why does Undo scan backward? *Answer:* If a transaction updated the same row twice (`A -> B -> C`), rolling back forward would leave `B` instead of `A`. Backward order restores `C -> B -> A`.
- **Common Trap:** Saying Redo is for uncommitted transactions and Undo is for committed ones.
</details>

<details>
<summary>2. [Basic] Why are checkpoints needed if we already have Write-Ahead Logging?</summary>

- **Concise Answer (2–5 sentences):** Without checkpoints, the WAL would grow indefinitely and crash recovery would have to replay every log record since the database was created. Checkpoints periodically flush dirty pages to disk and record a safe starting LSN, bounding recovery time and allowing older WAL segments to be recycled.
- **Go Deeper:** Checkpoints also limit how much disk space the WAL consumes on busy write-heavy systems.
- **Likely Follow-Up:** Does a manual `CHECKPOINT` command block queries in PostgreSQL? *Answer:* No, PostgreSQL checkpoints are non-blocking, though a manual `CHECKPOINT` flushes as fast as possible rather than spreading writes out.
- **Common Trap:** Confusing a checkpoint with a transaction `COMMIT`.
</details>

<details>
<summary>3. [Intermediate] Why must Redo and Undo operations be idempotent?</summary>

- **Concise Answer (2–5 sentences):** A database can crash *while* it is in the middle of crash recovery. When it restarts, recovery must run again over the same WAL records. Idempotence guarantees that re-applying a Redo or Undo operation multiple times leaves the database in the exact same state as applying it once.
- **Go Deeper:** `pageLSN` helps make Redo idempotent: if `pageLSN >= record.LSN`, the update is already on the page and Redo skips it. CLRs (Compensation Log Records) make Undo idempotent.
- **Likely Follow-Up:** What if a logical operation like `x = x + 1` is logged? *Answer:* `x = x + 1` is *not* idempotent! Logs must store physical/physiological values (`x = 5 -> x = 6`) or check `pageLSN` before applying.
- **Common Trap:** Assuming crashes only happen during normal operation and never during recovery.
</details>

<details>
<summary>4. [Intermediate] Explain the trade-off between sharp and fuzzy checkpoints.</summary>

- **Concise Answer (2–5 sentences):** A sharp checkpoint halts all write transactions and flushes every dirty page to disk, making recovery simple but causing severe latency stalls. A fuzzy checkpoint snapshots metadata (active transactions and dirty pages) and flushes dirty pages gradually in the background, eliminating stalls at the cost of slightly more complex recovery logic.
- **Go Deeper:** In a fuzzy checkpoint, recovery cannot just start at `END_CHECKPOINT`; it must start at the earliest `recLSN` among dirty pages recorded in the checkpoint.
- **Likely Follow-Up:** How does PostgreSQL prevent a fuzzy checkpoint from saturating disk I/O? *Answer:* Using `checkpoint_completion_target` (default 0.9) to pace writes evenly across the checkpoint interval.
- **Common Trap:** Thinking fuzzy checkpoints mean the database skips flushing dirty pages altogether.
</details>

<details>
<summary>5. [Intermediate] Why does increasing `checkpoint_timeout` (making checkpoints less frequent) reduce total disk writes?</summary>

- **Concise Answer (2–5 sentences):** Hot pages (like index root pages or frequently updated counters) are modified many times in RAM between checkpoints; fewer checkpoints mean more updates coalesce into a single page flush. Additionally, in engines using Full-Page Writes (like PostgreSQL), fewer checkpoints mean fewer full-page images written to the WAL.
- **Go Deeper:** The trade-off is a larger `pg_wal` directory and longer crash recovery time (higher RTO).
- **Likely Follow-Up:** What happens if `max_wal_size` is too small even with a large `checkpoint_timeout`? *Answer:* The database hits `max_wal_size` early and triggers forced checkpoints anyway, causing frequent checkpoint spikes.
- **Common Trap:** Assuming more frequent checkpoints always improve performance.
</details>

<details>
<summary>6. [Intermediate] In immediate-update recovery, why do we run Redo before Undo?</summary>

- **Concise Answer (2–5 sentences):** Redo reconstructs the exact state of the database at the moment of the crash (including both committed and uncommitted changes that were in the log). Undo then cleanly rolls back only the uncommitted transactions. If Undo ran first, a subsequent Redo pass could re-apply an uncommitted transaction's updates!
- **Go Deeper:** This is the "repeating history" principle formalized in ARIES.
- **Likely Follow-Up:** Could you skip Redo for uncommitted transactions? *Answer:* Only if you track which transactions committed before redoing, which complicates handling structural page modifications (like B+ tree splits) and `pageLSN` invariants.
- **Common Trap:** Reversing the order to "Undo then Redo."
</details>

<details>
<summary>7. [Advanced] Under Deferred Update (NO-STEAL / NO-FORCE), what happens if a single transaction updates more pages than fit in the buffer pool?</summary>

- **Concise Answer (2–5 sentences):** Under strict NO-STEAL, uncommitted dirty pages cannot be evicted to disk. If a single transaction modifies more pages than the buffer pool holds, the buffer pool fills up and the transaction must abort or deadlock—which is why production OLTP engines use STEAL instead.
- **Go Deeper:** Even in-memory or append-only engines must spill or abort huge uncommitted transactions if they forbid stealing.
- **Likely Follow-Up:** How do production systems handle huge bulk loads without blowing up undo/redo? *Answer:* By batching commits or using minimally logged operations / unlogged tables where appropriate.
- **Common Trap:** Claiming NO-STEAL has no downsides compared to STEAL.
</details>

<details>
<summary>8. [Advanced] What causes a "checkpoint storm" in production databases, and how do you mitigate it?</summary>

- **Concise Answer (2–5 sentences):** A checkpoint storm happens when a massive batch of dirty pages is flushed to disk simultaneously—typically due to `max_wal_size` being too low, `checkpoint_completion_target` being too aggressive, or OS dirty-page writeback (`vm.dirty_bytes`) flushing all at once. It is mitigated by increasing WAL capacity, spreading checkpoint writes over 90% of the interval, and tuning OS dirty ratios.
- **Go Deeper:** When a checkpoint storm saturates disk IOPS, foreground `fsync()` calls for `COMMIT` stall behind dirty page writes, causing application-wide latency spikes.
- **Likely Follow-Up:** How do you diagnose a checkpoint storm in PostgreSQL? *Answer:* Enable `log_checkpoints = on` and inspect the logs for frequent checkpoints triggered by `wal` rather than `time`, alongside high `write`/`sync` durations.
- **Common Trap:** Blaming CPU or network when the root cause is I/O saturation from unthrottled checkpointing.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Suppose `T1` committed, `T2` was active at crash, and `T3` aborted *before* the crash. Using Immediate Update (Undo/Redo), which transactions are Redone and which are Undone?
   - **Solution:** `T1` is Redone. `T2` is Undone. `T3` was already rolled back before the crash (its rollback records/CLRs are in the log), so `T3` needs no further Undo (and under ARIES, any missing CLR/updates up to the crash are redone so history repeats cleanly, leaving `T3` rolled back).
2. **Problem:** A database generates 2 GB/min of WAL. `checkpoint_timeout` is 15 minutes, and `max_wal_size` is 10 GB. Which limit triggers checkpoints?
   - **Solution:** At 2 GB/min, 10 GB of WAL is reached in 5 minutes—well before 15 minutes. Therefore `max_wal_size` triggers checkpoints every ~5 minutes.

## 14. Further Reading
- [PostgreSQL Documentation: WAL Configuration & Checkpoints](https://www.postgresql.org/docs/current/wal-configuration.html)
- [MySQL 8.4 Reference Manual: InnoDB Checkpoints & Flushing](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-flushing.html)

---
**Navigation:** [Previous: Write-Ahead Logging](./00-write-ahead-logging.md) | [Module Index](./README.md) | [Next: ARIES Overview](./02-aries-overview.md)
