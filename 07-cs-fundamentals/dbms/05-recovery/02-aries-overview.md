# ARIES Overview (Algorithms for Recovery and Isolation Exploiting Semantics)

> **Summary:** ARIES is the industry-standard WAL recovery algorithm that combines physiological logging, repeating history during Redo, and Compensation Log Records (CLRs) during Undo to achieve fast, idempotent, non-blocking crash recovery.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Advanced |
| **Prerequisites** | [Write-Ahead Logging](./00-write-ahead-logging.md), [Undo, Redo, and Checkpoints](./01-undo-redo-and-checkpoints.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 30–35 min |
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
**ARIES** (Algorithms for Recovery and Isolation Exploiting Semantics), published by C. Mohan et al. at IBM (1992), is the foundational crash-recovery algorithm behind most modern relational storage engines. It operates under a **STEAL / NO-FORCE** buffer pool policy and is built on three core principles:
1. **Write-Ahead Logging (WAL):** Log records are flushed before dirty pages or commits.
2. **Repeating History During Redo:** On restart, ARIES replays *all* logged actions—even those of uncommitted/aborted transactions—from the earliest dirty page `recLSN` up to the crash point, restoring the exact physical state of the database at crash time.
3. **Logging Changes During Undo:** When rolling back uncommitted ("loser") transactions, ARIES writes **Compensation Log Records (CLRs)** so that if a crash occurs *during* recovery, it never has to undo the same work twice.

## 2. Why It Exists
- **Supporting Fine-Grained Concurrency (Row-Level Locking & B+ Trees):** Older recovery algorithms required page-level locking or failed when multiple transactions modified different rows on the same page (e.g., B+ tree splits). ARIES uses **physiological logging** (physical page + logical slot operation) so concurrent transactions on the same page recover cleanly.
- **Crash-During-Recovery Safety:** Naive recovery algorithms could enter infinite undo loops or corrupt pages if power failed mid-recovery. ARIES CLRs + `UndoNextLSN` guarantee bounded, forward progress even across repeated crashes.
- **Non-Blocking Fuzzy Checkpoints:** ARIES tracks exact dirty-page ages via the Dirty Page Table (`recLSN`), allowing checkpoints without pausing transactions.

## 3. Intuition & Analogy
Imagine reconstructing a construction site after a sudden storm:
1. **Analysis:** Walk the site with the foreman's last checklist and the daily logbook to list which crews were still mid-job (losers) and which materials were touched since the last inspection.
2. **Redo (Repeating History):** Fast-forward through the logbook and replay *every* recorded step—even the half-built wall by the crew that quit—so the site matches the exact state before the storm.
3. **Undo (With CLRs):** Demolish only the half-built walls of the crews that didn't finish, writing a "demolished step X" note (CLR) after each brick removed. If another storm hits halfway through demolition, you won't try to demolish the same brick again!

## 4. How It Works
```mermaid
flowchart TD
    C["Crash & Restart"] --> A["Phase 1: ANALYSIS (Scan forward from last Checkpoint)"]
    A -->|"Produces ATT (Losers) & DPT (min recLSN)"| R["Phase 2: REDO (Scan forward from min recLSN)"]
    R -->|"Replays all updates where pageLSN < LSN"| U["Phase 3: UNDO (Scan backward using UndoNextLSN)"]
    U -->|"Writes CLRs for each undone record"| D["Database Consistent & Online"]
```

### Data Structures
- **Log Record:** `[LSN, PrevLSN, TxnID, Type, PageID, Redo/Undo Info]` (plus `UndoNextLSN` for CLRs).
- **Active Transaction Table (ATT):** Tracks active transactions at crash time, their status (`Running` / `Committing` / `Aborting`), and `lastLSN` (most recent LSN written by that transaction).
- **Dirty Page Table (DPT):** Tracks pages that were dirty in the buffer pool, along with **`recLSN`**—the LSN of the *first* log record that dirtied that page since it was last flushed.

### The Three Phases of ARIES
1. **Analysis Phase (Forward from last `BEGIN_CHECKPOINT`):**
   - Initializes ATT and DPT from `END_CHECKPOINT`.
   - Scans forward to the end of the log:
     - Adds new transactions to ATT; removes them upon `END` (or updates status on `COMMIT`).
     - Adds newly dirtied pages to DPT with `recLSN = LSN` (if not already in DPT).
   - Output: **Loser Transactions** (all txns remaining in ATT) and **`RedoLSN`** = $\min(\text{recLSN})$ in DPT.
2. **Redo Phase (Forward from `RedoLSN`):**
   - Scans forward from `RedoLSN` to the end of the log, replaying **all** update and CLR records unless:
     - The page is **not** in DPT, OR
     - `DPT[pageID].recLSN > LSN`, OR
     - `page.pageLSN >= LSN` (requires reading page from disk).
   - If applied, updates `page.pageLSN = LSN`.
3. **Undo Phase (Backward using a priority queue of `lastLSN`s):**
   - Initializes a `ToUndo` max-heap with the `lastLSN` of all loser transactions.
   - Repeatedly pops the largest LSN:
     - If it is a **CLR**: do not undo it; simply push `CLR.UndoNextLSN` (skipping already-undone work!).
     - If it is an **Update**: undo the change on the page, write a **CLR** with `UndoNextLSN = record.PrevLSN`, update `pageLSN = CLR.LSN`, and push `record.PrevLSN`.
     - When `PrevLSN == NULL` (or `UndoNextLSN == NULL`), write an `END` record for that transaction.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **ATT (Active Transaction Table)** | Table tracking active transactions and each transaction's `lastLSN`. |
| **DPT (Dirty Page Table)** | Table tracking dirty pages in the buffer pool and each page's `recLSN`. |
| **`recLSN`** | LSN of the first log record that dirtied a page since it was last flushed to disk; bounds where Redo starts. |
| **`PrevLSN`** | Pointer in a log record to the previous log record of the *same* transaction, forming a backward undo chain. |
| **CLR (Compensation Log Record)** | Log record written during Undo documenting the reversal of an update; it is redo-only and never undone itself. |
| **`UndoNextLSN`** | Field inside a CLR pointing to the next log record to undo for that transaction, allowing recovery to jump over already-undone steps. |

## 6. Worked Example / Numerical
**Scenario:** Crash occurs after `LSN 50`. Suppose `P1` and `P2` on disk both have `pageLSN = 0`. Last checkpoint at `LSN 10` had empty ATT and DPT.

| LSN | PrevLSN | Txn | Type | Page | Detail |
| :---: | :---: | :---: | :--- | :---: | :--- |
| 10 | — | — | `CHECKPOINT` | — | ATT={}, DPT={} |
| 20 | NULL | T1 | `UPDATE` | P1 | `100 -> 200` |
| 30 | NULL | T2 | `UPDATE` | P2 | `50 -> 80` |
| 40 | 20 | T1 | `COMMIT` | — | — |
| 45 | — | T1 | `END` | — | — |
| 50 | 30 | T2 | `UPDATE` | P1 | `200 -> 250` |
| — | — | — | **CRASH** | — | — |

1. **Analysis Phase (from LSN 10):**
   - `LSN 20`: ATT=`{T1: 20}`, DPT=`{P1: recLSN=20}`.
   - `LSN 30`: ATT=`{T1: 20, T2: 30}`, DPT=`{P1: 20, P2: 30}`.
   - `LSN 40–45`: `T1` commits & ends → removed from ATT.
   - `LSN 50`: ATT=`{T2: 50}` (**Loser = T2**).
   - `RedoLSN` = $\min(20, 30) = 20$.
2. **Redo Phase (from LSN 20):**
   - `LSN 20`: `P1.pageLSN (0) < 20` → apply `P1 = 200`, set `P1.pageLSN = 20`.
   - `LSN 30`: `P2.pageLSN (0) < 30` → apply `P2 = 80`, set `P2.pageLSN = 30`.
   - `LSN 50`: `P1.pageLSN (20) < 50` → apply `P1 = 250`, set `P1.pageLSN = 50`.
3. **Undo Phase (`ToUndo = {50}`):**
   - Pop `50` (`T2` on `P1`): restore `P1 = 200`, write **CLR** at `LSN 60` (`UndoNextLSN = 30`), set `P1.pageLSN = 60`, push `30`.
   - Pop `30` (`T2` on `P2`): restore `P2 = 50`, write **CLR** at `LSN 70` (`UndoNextLSN = NULL`), set `P2.pageLSN = 70`.
   - Write `END` for `T2` at `LSN 75`.
   - Final state: `P1 = 200` (committed by `T1`), `P2 = 50` (undone from `T2`).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Supports **STEAL / NO-FORCE** with fine-grained (row/tuple-level) locking.
  - **Idempotent** even across multiple consecutive crashes during recovery.
  - **Fast Redo:** Skips pages already flushed (`pageLSN >= LSN`) or not in DPT.
- **Disadvantages:**
  - **Implementation Complexity:** Managing `PrevLSN`, `UndoNextLSN`, CLRs, ATT, and DPT is notoriously tricky to implement bug-free.
  - **Space Overhead:** Each log record carries metadata pointers (`PrevLSN`, `TxnID`, etc.), and CLRs consume WAL space during large rollbacks.

## 8. Comparison Table
| Feature | Naive Undo/Redo | ARIES |
| :--- | :--- | :--- |
| **Logging Granularity** | Physical or Logical | Physiological (page + slot) |
| **Redo Scope** | Committed txns only | All txns (Repeating History) |
| **Crash During Undo** | May re-undo or corrupt | Safe via CLRs + `UndoNextLSN` |
| **Concurrency During Recovery** | Limited | Supports fine-grained locking & B+ tree splits |
| **Checkpoints** | Often blocking/sharp | Fuzzy (non-blocking) with DPT `recLSN` |

## 9. Real-World Usage
- **IBM DB2, Microsoft SQL Server, Oracle:** Use ARIES or direct ARIES-derived recovery engines.
- **MySQL InnoDB:** Uses an ARIES-inspired recovery model (LSNs, `pageLSN`, fuzzy checkpoints, physiological redo) combined with separate undo tablespaces for MVCC.
- **PostgreSQL:** Uses WAL with `pageLSN`, fuzzy checkpoints, and redo-only recovery for heap/index pages (because append-only MVCC avoids physical undo of tuples, though it still uses physiological WAL records for page splits/cleanups).

## 10. Common Misconceptions
- *"ARIES Redo only replays committed transactions."* — False! ARIES **repeats history**, redoing *both* committed and uncommitted updates (and CLRs) before Undo rolls back the losers.
- *"CLRs can be undone if a transaction aborts or crashes again."* — False. A CLR is **never** undone; its `UndoNextLSN` tells recovery to skip past the undone record.
- *"Recovery always starts Redo at `BEGIN_CHECKPOINT`."* — False. Analysis starts at `BEGIN_CHECKPOINT`, while Redo starts at **`min(recLSN)`** from the Dirty Page Table, which may be *earlier* than `BEGIN_CHECKPOINT`.

## 11. Quick Revision
- ARIES = **Analysis** (find losers & `RedoLSN`) → **Redo** (repeat history from `min(recLSN)`) → **Undo** (roll back losers backward).
- Three pillars: **WAL**, **Repeating History**, **Logging Undo via CLRs**.
- **ATT** tracks active transactions (`lastLSN`); **DPT** tracks dirty pages (`recLSN`).
- Redo skips a record if the page isn't in DPT, `DPT.recLSN > LSN`, or `pageLSN >= LSN`.
- **CLR** records have `UndoNextLSN = PrevLSN` so repeated crashes never re-undo the same record.
- **1-Minute Spoken Interview Answer:** "ARIES is the standard crash-recovery algorithm for STEAL/NO-FORCE databases. It runs in three phases: Analysis scans forward from the last checkpoint to identify active 'loser' transactions and the earliest dirty-page `recLSN`; Redo scans forward from that `recLSN` and repeats history—replaying all logged updates unless `pageLSN` shows they're already on disk; and Undo walks backward along each loser's `PrevLSN` chain, writing Compensation Log Records (CLRs) with `UndoNextLSN` so that even if the database crashes mid-recovery, it never undoes the same work twice."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the three phases of ARIES recovery and what does each do?</summary>

- **Concise Answer (2–5 sentences):** **Analysis** scans forward from the last checkpoint to rebuild the Active Transaction Table (identifying loser transactions) and the Dirty Page Table (finding the earliest `recLSN`). **Redo** scans forward from `min(recLSN)` and repeats history to restore the pre-crash state. **Undo** scans backward to roll back all loser transactions using `PrevLSN` and writes CLRs.
- **Go Deeper:** Only the Redo phase needs to read data pages to check `pageLSN`; Analysis works purely from the log.
- **Likely Follow-Up:** Which phase takes the longest in practice? *Answer:* Usually Redo if there are many dirty pages since the last checkpoint, or Undo if a massive uncommitted transaction was running at crash time.
- **Common Trap:** Mixing up the order (e.g., putting Undo before Redo).
</details>

<details>
<summary>2. [Basic] What is the purpose of `recLSN` in the Dirty Page Table?</summary>

- **Concise Answer (2–5 sentences):** `recLSN` is the LSN of the *first* log record that dirtied a page since it was last flushed to disk. During recovery, the minimum `recLSN` across all pages in the Dirty Page Table tells ARIES the exact earliest point where Redo must begin—no earlier log records could possibly be missing from disk.
- **Go Deeper:** Notice the difference: `pageLSN` (on the page) is the *latest* update; `recLSN` (in DPT) is the *oldest* unflushed update.
- **Likely Follow-Up:** What happens to `recLSN` when a dirty page is flushed to disk? *Answer:* The page is removed from the DPT. If dirtied again later, it gets a new `recLSN`.
- **Common Trap:** Confusing `recLSN` with `pageLSN`.
</details>

<details>
<summary>3. [Intermediate] Why does ARIES "repeat history" during Redo, even for uncommitted transactions?</summary>

- **Concise Answer (2–5 sentences):** Repeating history brings the database back to the exact physical state it was in at the moment of the crash. This ensures that `pageLSN` values and structural page layouts (such as B+ tree node splits) are completely consistent before Undo runs, and allows physiological undo records to execute safely.
- **Go Deeper:** Without repeating history, a loser transaction's partial update might not match the page state expected by a physiological undo record, or a committed transaction's B+ tree operation on the same page could be corrupted.
- **Likely Follow-Up:** Does repeating history violate Atomicity? *Answer:* No, because the Undo phase immediately rolls back all loser transactions before the database accepts new connections.
- **Common Trap:** Thinking repeating history leaves uncommitted data visible to users.
</details>

<details>
<summary>4. [Intermediate] What is a Compensation Log Record (CLR) and how does `UndoNextLSN` prevent infinite undo loops?</summary>

- **Concise Answer (2–5 sentences):** A CLR is a redo-only log record written when ARIES undoes an update during rollback. It contains `UndoNextLSN`, which points to the `PrevLSN` of the record just undone. If the system crashes again during Undo, Redo replays the CLR, and when Undo reaches the CLR, it jumps directly to `UndoNextLSN` without re-undoing the already-reversed step.
- **Go Deeper:** Because CLRs are never undone, the total amount of Undo work is strictly bounded and decreases monotonically across crashes.
- **Likely Follow-Up:** Are CLRs written during normal runtime `ROLLBACK` too, or only crash recovery? *Answer:* During normal runtime `ROLLBACK` as well, so a crash mid-rollback behaves identically.
- **Common Trap:** Thinking CLRs are undone if a crash happens during Undo.
</details>

<details>
<summary>5. [Intermediate] Under what three conditions does ARIES Redo skip a log record?</summary>

- **Concise Answer (2–5 sentences):** ARIES Redo skips a log record for page `P` at `LSN` if: (1) `P` is not in the Dirty Page Table, (2) `P` is in the DPT but `DPT[P].recLSN > LSN`, or (3) after reading `P` from disk, `P.pageLSN >= LSN`.
- **Go Deeper:** Conditions (1) and (2) avoid even reading the data page from disk! Condition (3) catches pages that were flushed to disk *after* the checkpoint but before the crash.
- **Likely Follow-Up:** Why might `P` be in the DPT with `recLSN <= LSN`, yet `P.pageLSN >= LSN` on disk? *Answer:* Because the buffer manager flushed `P` to disk after the `END_CHECKPOINT` snapshot was taken.
- **Common Trap:** Forgetting that conditions (1) and (2) don't require a disk read of the data page.
</details>

<details>
<summary>6. [Intermediate] Why does the Undo phase use a max-heap (priority queue) ordered by LSN instead of rolling back one transaction at a time?</summary>

- **Concise Answer (2–5 sentences):** Processing all loser transactions' `ToUndo` LSNs in strictly descending LSN order allows ARIES to read the WAL sequentially backward in a single pass, rather than jumping randomly back and forth across the log file for each transaction.
- **Go Deeper:** It also ensures that if multiple loser transactions modified the same page, their updates are undone in exact reverse chronological order.
- **Likely Follow-Up:** Does Undo need to read data pages? *Answer:* Yes, it reads the target page, restores the before-image, writes the CLR, and updates `pageLSN`.
- **Common Trap:** Thinking transactions are rolled back one-by-one sequentially.
</details>

<details>
<summary>7. [Advanced] How does ARIES handle a transaction that is in `COMMITTING` state (logged `COMMIT`, not yet `END`) at crash time?</summary>

- **Concise Answer (2–5 sentences):** Because the `COMMIT` record is already in the WAL, the transaction is a **winner**, not a loser. Analysis removes it from the loser set (or marks it `Committing`), Redo replays its updates, and Undo ignores it (writing an `END` record if needed).
- **Go Deeper:** Conversely, if a transaction was in `ABORTING` state at crash time, it *is* treated as a loser so any remaining un-rolled-back updates are undone.
- **Likely Follow-Up:** What if a `COMMIT` record was in the WAL buffer in RAM and lost in the crash? *Answer:* Then the client never received a `COMMIT` confirmation, the `COMMIT` record isn't on disk, and ARIES treats the transaction as a loser and rolls it back—preserving Durability and Atomicity.
- **Common Trap:** Assuming any transaction without an `END` record is a loser.
</details>

<details>
<summary>8. [Advanced] Why can't pure logical logging be used safely with STEAL / NO-FORCE and B+ tree index splits?</summary>

- **Concise Answer (2–5 sentences):** A B+ tree split modifies two or more pages simultaneously. If a crash happens after one page is flushed to disk and the other isn't, a logical "insert key K" redo cannot run on a structurally inconsistent tree. ARIES solves this with physiological logging for page-level changes and **nested top actions** (a dummy CLR) so completed structural splits are never undone even if the parent transaction aborts.
- **Go Deeper:** Nested top actions decouple physical structure modifications (latched briefly) from logical transaction duration (locked until commit).
- **Likely Follow-Up:** What is the difference between a lock and a latch in this context? *Answer:* Locks protect logical database contents for transaction duration; latches protect physical page structures in memory for the duration of a single page operation.
- **Common Trap:** Thinking B+ tree splits are rolled back when an `INSERT` transaction aborts.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** During Analysis, `DPT` has `P4` with `recLSN = 300`, and `P5` with `recLSN = 150`. What is `RedoLSN`? If Redo encounters a log record at `LSN = 220` for `P4`, does it read `P4` from disk?
   - **Solution:** `RedoLSN = min(300, 150) = 150`. For `LSN = 220` on `P4`, since `DPT[P4].recLSN (300) > 220`, Redo skips the record **without** reading `P4` from disk.
2. **Problem:** Transaction `T9` wrote updates at `LSN 10`, `LSN 25`, and `LSN 40`. It rolled back `LSN 40` before crashing, writing `CLR` at `LSN 55` (`UndoNextLSN = 25`). At crash, `T9`'s `lastLSN = 55`. Trace Undo for `T9`.
   - **Solution:** Undo pops `55` (a CLR) → does *not* undo `55`, pushes `UndoNextLSN = 25`. Next, Undo pops `25` → undoes `25`, writes `CLR(UndoNextLSN=10)`, pushes `10`. Next, Undo pops `10` → undoes `10`, writes `CLR(UndoNextLSN=NULL)`, writes `END`. `LSN 40` is never undone twice!

## 14. Further Reading
- [Mohan et al. (1992): ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging (ACM TODS)](https://dl.acm.org/doi/10.1145/128765.128770)
- [CMU 15-445 Database Systems: Logging & Recovery Notes](https://15445.courses.cs.cmu.edu/)

---
**Navigation:** [Previous: Undo, Redo, and Checkpoints](./01-undo-redo-and-checkpoints.md) | [Module Index](./README.md) | [Next: Shadow Paging](./03-shadow-paging.md)
