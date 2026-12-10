# Module 06: Storage & Indexing (`06-storage-and-indexing/`)

> **Scope:** Physical storage hierarchy (disks, slotted pages, buffer pool), file organisation (heap, sorted, hash, clustered), ordered indexes, B/B+ trees with block-size/order/height numericals, static and dynamic hashing, specialised indexes (Bitmap, GIN, GiST, BRIN, partial), covering & composite indexes, and when indexes hurt.

## Contents
| # | Note | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [Disks, Pages, and the Buffer Pool](./00-disks-pages-and-buffer-pool.md) | Slotted pages, buffer frames, pin count, dirty bit, Clock/LRU-K, sequential flooding | Complete |
| 01 | [File Organisation](./01-file-organisation.md) | Heap files (FSM), sorted files, hash files, blocking factor, PostgreSQL vs InnoDB | Complete |
| 02 | [Ordered Indexes](./02-ordered-indexes.md) | Dense vs. sparse, clustered vs. non-clustered (and why clustered isn't faster for everything) | Complete |
| 03 | [B-Tree and B+ Tree](./03-b-tree-and-b-plus-tree.md) | Internal vs. leaf nodes, splits, latch crabbing, block-size/order/height numericals | Complete |
| 04 | [Hashing (Static and Extendible)](./04-hashing-static-and-extendible.md) | Static hashing, overflow chains, extendible hashing trace, linear hashing | Complete |
| 05 | [Bitmap and Specialised Indexes](./05-bitmap-and-specialised-indexes.md) | Bitmap (OLAP vs OLTP), GIN, GiST, BRIN, partial & expression indexes | Complete |
| 06 | [Covering and Composite Indexes](./06-covering-and-composite-indexes.md) | Leftmost-prefix rule, equality-before-range, `INCLUDE`, Index-Only Scans & VM | Complete |
| 07 | [When Indexes Hurt](./07-when-indexes-hurt.md) | Write amplification, low selectivity, SARGability, bloat, redundant indexes | Complete |

## Learning Outcomes
- Explain how DBMSs bridge the memory–disk latency gap using slotted pages and scan-resistant buffer pools.
- Distinguish dense vs. sparse and clustered vs. non-clustered indexes—and articulate when a clustered index is *not* faster.
- Calculate B+ tree internal order ($p$), leaf capacity ($p_{\text{leaf}}$), and height ($h$) from block and key/pointer sizes.
- Trace extendible hashing splits and directory doublings, and choose between B+ trees, hash, bitmap, GIN, GiST, and BRIN indexes.
- Design optimal composite covering indexes using the leftmost-prefix rule and diagnose when indexes degrade performance.

## Prerequisites
- [Module 00: DBMS Foundations](../00-foundations/README.md)
- [Module 05: Recovery](../05-recovery/README.md) (for WAL ordering on dirty buffer pool evictions)

---
**Next Module:** [Module 07: Query Processing](../07-query-processing/README.md)
