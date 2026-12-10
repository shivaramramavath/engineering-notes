# Module 05: Recovery (`05-recovery/`)

> **Scope:** Crash recovery principles and disaster recovery mechanisms: Write-Ahead Logging (WAL), STEAL/NO-FORCE buffer policies, Undo/Redo recovery, sharp vs. fuzzy checkpoints, ARIES (Analysis, Redo, Undo, CLRs), Shadow Paging (Copy-on-Write), and Backups & Point-in-Time Recovery (PITR).

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Write-Ahead Logging](./00-write-ahead-logging.md) | WAL rules, STEAL/NO-FORCE, `pageLSN`/`flushedLSN`, group commit, torn-page protection | Complete |
| 01 | [Undo, Redo, and Checkpoints](./01-undo-redo-and-checkpoints.md) | Immediate vs. deferred updates, idempotence, sharp vs. fuzzy checkpoints, tuning | Complete |
| 02 | [ARIES Overview](./02-aries-overview.md) | Repeating history, ATT & DPT (`recLSN`), Analysis/Redo/Undo phases, CLRs & `UndoNextLSN` | Complete |
| 03 | [Shadow Paging](./03-shadow-paging.md) | Copy-on-Write page tables, atomic root swap, NO-UNDO/NO-REDO, LMDB/ZFS vs. OLTP | Complete |
| 04 | [Backup and Point-in-Time Recovery](./04-backup-and-point-in-time-recovery.md) | Physical vs. logical, Full/Diff/Incr, WAL archiving, PITR timelines, RPO vs. RTO | Complete |

## Learning Outcomes
- Explain how Write-Ahead Logging enables **STEAL / NO-FORCE** buffer pool management without sacrificing Atomicity or Durability.
- Trace **Undo**, **Redo**, and **Fuzzy Checkpoint** recovery, and explain why Redo runs before Undo and why both must be idempotent.
- Walk through all three phases of **ARIES** (**Analysis**, **Redo**, **Undo**) including `recLSN`, `pageLSN`, `PrevLSN`, and **CLRs** (`UndoNextLSN`).
- Contrast **Shadow Paging (CoW)** with **WAL**, articulating why WAL dominates high-concurrency OLTP while CoW excels in embedded/filesystem engines.
- Design a **Backup & PITR** strategy balancing **RPO**, **RTO**, storage cost, and single-table recovery.

## Prerequisites
- [Module 04: Transactions & Concurrency](../04-transactions-and-concurrency/README.md)
- [Disks, Pages, and the Buffer Pool](../06-storage-and-indexing/00-disks-pages-and-buffer-pool.md)

---
**Next Module:** [Module 06: Storage & Indexing](../06-storage-and-indexing/README.md)
