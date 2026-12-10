# File System Journaling

> **Summary:** **Journaling** is a crash-recovery technique that records intended file system changes in a sequential write-ahead log (the journal) before applying them to their permanent on-disk locations, enabling fast, consistent recovery after power loss.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Inodes, ext4, FAT, and NTFS](./03-inodes-and-ext4-fat-ntfs.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
**File system journaling** (an application of Write-Ahead Logging, or WAL) maintains a dedicated circular log region on disk—the **journal**. Before updating scattered on-disk structures (inodes, bitmaps, directory blocks), the file system writes a description of the pending transaction to the journal and commits it. After a crash, the OS simply replays committed journal transactions in seconds instead of scanning the entire disk.

## 2. Why It Exists
Updating a file (e.g., appending a block) requires modifying **multiple** separate disk locations:
1. The **free-space bitmap** (mark block `B` as used).
2. The **inode** (add pointer to `B`, update size and `mtime`).
3. The **data block `B`** itself.

Disks only guarantee single-sector atomic writes. If power fails halfway through, the filesystem is left in a **torn, inconsistent state**:
- Bitmap updated, inode not updated -> **space leak**.
- Inode updated, bitmap not updated -> **double allocation** (two files share block `B`).
- Inode updated before data written -> **garbage/stale data** exposed inside the file.

Without journaling, recovery requires `fsck` to scan *every* inode and bitmap on a multi-terabyte disk—taking hours.

## 3. Intuition & Analogy
Think of a **bank accountant** updating two ledgers (checking account and savings account) for a transfer:
- Instead of erasing and rewriting both ledgers directly (where a blackout mid-edit leaves money vanished or duplicated), the accountant first writes on a **sticky scratchpad (the journal)**: *"Tx#42: -$100 Checking, +$100 Savings. COMMITTED."*
- Only *after* the scratchpad line is complete does the accountant update the main ledgers (**checkpoint**).
- If the lights go out, the accountant wakes up, reads the last few lines of the scratchpad, and finishes any `COMMITTED` transactions—ignoring any half-written, uncommitted lines!

## 4. How It Works

```mermaid
sequenceDiagram
    participant App as Application / VFS
    participant J as Journal (Sequential Log)
    participant FS as Main FS (Inode, Bitmap, Data)
    App->>J: 1. Write TxBegin + Metadata (and Data if data=journal)
    App->>FS: 2. (If data=ordered) Write Data Block B first
    App->>J: 3. Write TxCommit (flush/barrier)
    Note over J: Crash before here -> Tx discarded (FS untouched)
    Note over J: Crash after here -> Tx replayed on mount!
    J->>FS: 4. Checkpoint: Write Inode & Bitmap to home locations
    J->>J: 5. Free journal space once checkpointed
```

### The Three Journaling Modes (ext4)
1. **`data=journal` (Full Data Journaling):** Writes *both* metadata and file data to the journal before checkpointing to home locations. Safest, but doubles all data writes ($2\times$ write traffic).
2. **`data=ordered` (Default in ext4):** Journals *only metadata*, but enforces a strict ordering rule: **write data blocks to their home locations *before* committing the metadata transaction** to the journal. Prevents exposing garbage/someone else's old deleted data after a crash.
3. **`data=writeback`:** Journals *only metadata* with no ordering constraint on data blocks. Fastest, but a crash after metadata commit can leave the file pointing to uninitialized/stale disk blocks.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Journal (`jbd2`)** | Circular on-disk log storing pending metadata (and optionally data) transactions. |
| **Write-Ahead Logging (WAL)** | The principle that log records must be persisted before the main data structures are modified in place. |
| **Checkpoint** | Flushing committed journal updates to their permanent home locations on disk so journal space can be reclaimed. |
| **Redo / Replay** | Re-applying committed transactions from the journal to the main filesystem during mount after a crash. |
| **`data=ordered`** | Default ext4 mode that flushes file data blocks before committing their metadata transaction to the journal. |
| **Barrier / Cache Flush** | Disk command (`FLUSH CACHE` / FUA) ensuring writes actually hit non-volatile media rather than sitting in volatile disk write cache. |

## 6. Worked Example / Numerical
Suppose a 1 GiB file append writes **40 MiB** of new data blocks plus **12 KiB** of metadata (bitmap + inode + extent block) on a disk with **100 MB/s** sequential throughput:
- **`data=ordered` (metadata journaling):**
  1. Write 40 MiB data blocks to home locations: $\frac{40\text{ MB}}{100\text{ MB/s}} = 0.40\text{ s}$.
  2. Write 12 KiB metadata + TxBegin/TxCommit to journal: $\approx 0.00012\text{ s}$ (+ flush latency).
  3. Checkpoint 12 KiB metadata later in background.
  - **Total data written:** $40\text{ MiB} + 24\text{ KiB} \approx 40.02\text{ MiB}$ (**~1x write amplification**).
- **`data=journal` (full data journaling):**
  1. Write 40 MiB data + 12 KiB metadata to journal: $0.40\text{ s}$.
  2. Checkpoint 40 MiB data + 12 KiB metadata to home locations: $0.40\text{ s}$.
  - **Total data written:** $\approx 80.02\text{ MiB}$ (**2x write amplification**).

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Crash recovery takes milliseconds–seconds (bounded by journal size, e.g., 128 MiB) instead of scanning terabytes with `fsck`; preserves structural invariants (no orphaned blocks or cross-linked files).
- **Disadvantages & Trade-Offs:**
  - **Extra writes:** Metadata (or data in `data=journal`) is written twice (journal + checkpoint).
  - **Ordering barriers:** Flush commands (`fsync` / write barriers) stall disk pipelines, hurting random-write latency unless backed by battery-backed cache or fast NVMe.
  - **Metadata-only limits:** `data=ordered` guarantees filesystem *structure* consistency, not application-level *data* atomicity—unless the app uses `fsync()` + atomic `rename()`.

## 8. Comparison Table
| Mode / Approach | What Is Journaled | Data-Before-Metadata Order | Crash Safety | Write Overhead |
| :--- | :--- | :--- | :--- | :--- |
| **No Journal (`ext2`, `FAT32`)** | Nothing | No | Poor (needs full `fsck`) | $1\times$ |
| **`data=writeback`** | Metadata only | No | Structure safe; file data may be stale | $\approx 1\times$ (tiny metadata log) |
| **`data=ordered` (Default)** | Metadata only | Yes (data flushed first) | Structure safe; no stale-block exposure | $\approx 1\times$ (tiny metadata log) |
| **`data=journal`** | Metadata + Data | N/A (both in journal) | Highest (even partial data overwrites atomic) | $2\times$ (all data written twice) |
| **Copy-on-Write (ZFS/Btrfs)** | Never overwrites in place | Atomic root pointer swap | Highest + checksums + snapshots | CoW fragmentation / metadata tree |

## 9. Real-World Usage
- **Linux `ext4` (`jbd2`):** Uses `data=ordered` by default with a circular journal (often 128 MiB–1 GiB).
- **XFS & NTFS:** Both use **metadata-only journaling** (XFS log, NTFS `$LogFile`) for fast recovery without paying the $2\times$ data-write penalty.
- **Databases (PostgreSQL / MySQL InnoDB):** Implement their own application-level WAL (see `dbms/05-recovery/`) because OS metadata journaling alone does not make multi-page database transactions atomic.

## 10. Common Misconceptions
- **"A journaling file system guarantees you never lose recently written data on power loss."** -> False! Metadata journaling (`data=ordered`, NTFS, XFS) guarantees *file system structural consistency* (no corrupt trees/bitmaps). Unflushed data sitting in the OS page cache without `fsync()` can still be lost on power loss.
- **"With journaling, you never need `fsck`."** -> Mostly true for clean crash recovery, but hardware bit-rot, firmware bugs, or disk controller failures can still corrupt metadata, requiring `fsck` (or `xfs_repair`).
- **"Journaling is the same as Copy-on-Write (CoW)."** -> False. Journaling logs updates and still overwrites home blocks in place during checkpointing; CoW (ZFS, Btrfs) writes new blocks elsewhere and atomically swaps tree root pointers.

## 11. Quick Revision
- **Journaling** applies Write-Ahead Logging (WAL) to file system updates so crash recovery replays a small log instead of scanning the entire disk.
- Without journaling, crashes between bitmap, inode, and data writes cause **space leaks**, **double allocations**, or **garbage data**.
- **Two-phase flow:** Log `TxBegin + updates + TxCommit` to journal -> **Checkpoint** to home locations -> Reclaim journal space.
- **`data=ordered` (ext4 default):** Journals metadata only, but flushes data blocks *before* committing metadata—avoiding $2\times$ writes and stale-block exposure.
- **`data=journal`:** Logs both data and metadata ($2\times$ writes); **`data=writeback`:** Logs metadata without data ordering.
- **1-Minute Spoken Interview Answer:** "File system journaling uses write-ahead logging to prevent structural corruption and avoid hours-long `fsck` scans after a crash. Because updating a file modifies multiple scattered blocks—like the bitmap, inode, and data—a power failure mid-update can leave them inconsistent. A journaled file system writes a transaction record to a sequential circular log first, commits it, and only later checkpoints those changes to their permanent locations. On crash recovery, it simply replays committed journal entries in seconds. Most systems like ext4, XFS, and NTFS default to metadata journaling (`data=ordered` in ext4), which flushes file data before committing metadata so you get crash consistency without writing all data twice."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What problem does file system journaling solve?</summary>

- **Concise Answer (2–5 sentences):** Updating a file requires modifying multiple separate structures (bitmap, inode, directory, data). If a crash occurs mid-update, the filesystem becomes inconsistent (leaked blocks or cross-linked files), traditionally requiring a full-disk `fsck` scan on reboot. Journaling logs the intended updates sequentially first, allowing recovery in seconds by replaying committed transactions.
- **Go Deeper:** On a 10 TiB disk with millions of files, `fsck` can take hours, whereas replaying a 128 MiB journal takes under a second.
- **Likely Follow-Up:** Does journaling prevent hardware bad-sector corruption? (No; it protects against *crash* inconsistency, not silent disk corruption—that requires end-to-end checksums like ZFS/Btrfs.)
- **Common Trap:** Thinking journaling is a backup mechanism for deleted files.
</details>

<details>
<summary>2. [Basic] Compare `data=journal`, `data=ordered`, and `data=writeback` in ext4.</summary>

- **Concise Answer (2–5 sentences):** `data=journal` logs both file data and metadata to the journal, giving maximum safety at the cost of $2\times$ write traffic. `data=ordered` (the default) logs only metadata, but forces new data blocks to be written to disk *before* the metadata transaction commits. `data=writeback` logs only metadata without ordering data writes, making it fastest but risking stale/garbage data inside newly extended files after a crash.
- **Go Deeper:** `data=ordered` prevents a security/privacy leak where an inode points to a newly allocated block that still contains another user's previously deleted file data.
- **Likely Follow-Up:** Which mode do XFS and NTFS resemble? (`data=ordered`—metadata journaling with data ordering.)
- **Common Trap:** Saying `data=ordered` journals file data.
</details>

<details>
<summary>3. [Intermediate] Why must `TxBegin` and `TxCommit` be separated, and what happens if the disk reorders writes?</summary>

- **Concise Answer (2–5 sentences):** Writing a multi-block journal transaction isn't atomic; if a crash occurs halfway through writing the transaction, `TxCommit` won't be present, so recovery safely ignores the partial record. However, modern disks have volatile write caches that reorder writes—if `TxCommit` is written before the payload blocks, recovery would replay garbage! File systems issue **write barriers / cache flushes** (or compute **journal checksums**) before writing `TxCommit`.
- **Go Deeper:** In ext4, journal checksums (`journal_checksum`) allow `TxCommit` and payload to be written together in one batch, because a torn transaction fails checksum verification during replay.
- **Likely Follow-Up:** What is the performance cost of write barriers? (Flushing the drive's DRAM cache stalls pipelined I/O, especially on consumer SSDs without power-loss protection capacitors.)
- **Common Trap:** Assuming sequential writes in the OS are always persisted in that exact order by the disk controller.
</details>

<details>
<summary>4. [Intermediate] Why is a journal circular, and when can old journal entries be overwritten?</summary>

- **Concise Answer (2–5 sentences):** The journal has a fixed size (e.g., 128 MiB) organized as a ring buffer. Once a committed transaction's updates have been **checkpointed** (written to their permanent home locations on disk and flushed), that journal space is no longer needed for crash recovery and can be reclaimed by advancing the journal tail.
- **Go Deeper:** If the journal fills up faster than checkpointing can drain it, incoming filesystem metadata operations block until space is freed.
- **Likely Follow-Up:** What if a transaction is replayed twice during recovery? (Physical block logging in `jbd2` is **idempotent**—writing the same block image twice yields the exact same final state.)
- **Common Trap:** Thinking the journal grows indefinitely over time.
</details>

<details>
<summary>5. [Intermediate] Why doesn't `data=ordered` eliminate the need for `fsync()` in applications?</summary>

- **Concise Answer (2–5 sentences):** `data=ordered` only ensures that *when* the kernel decides to flush dirty pages and commit metadata (e.g., every 5–30 seconds), data hits disk before metadata. It does not force an immediate flush when `write()` returns—if power fails before the next journal commit, recent `write()` calls are still lost. Applications requiring durability must explicitly call `fsync()`.
- **Go Deeper:** Furthermore, when creating a new file via `write(tmp) -> close(tmp) -> rename(tmp, target)`, an app must `fsync(tmp)`, `rename`, and `fsync(parent_dir)` to guarantee both data and directory entry survive a crash.
- **Likely Follow-Up:** Why `fsync` the parent directory too? (Because the directory entry mapping `target -> inode` is data inside the parent directory!)
- **Common Trap:** Confusing filesystem *consistency* (valid metadata) with application *durability* (written bytes preserved).
</details>

<details>
<summary>6. [Advanced] Compare Journaling vs. Copy-on-Write (CoW) for crash recovery.</summary>

- **Concise Answer (2–5 sentences):** Journaling writes updates to a log and then overwrites home blocks in place (requiring a replay step on crash). Copy-on-Write (used by ZFS and Btrfs) never overwrites live blocks; instead, it writes modified data and metadata tree nodes to free blocks and atomically updates a single superblock root pointer. CoW requires zero log replay on mount and enables instant snapshots, but can suffer from fragmentation under random writes.
- **Go Deeper:** CoW also avoids the "write hole" and pairs naturally with block-level checksums stored in parent pointers.
- **Likely Follow-Up:** Why do high-throughput databases sometimes disable CoW or prefer `ext4`/`XFS`? (Random-write workloads on CoW fragment files and trigger metadata tree cascading updates, increasing write amplification.)
- **Common Trap:** Claiming CoW never needs a journal or log (ZFS still uses the ZIL—ZFS Intent Log—to accelerate synchronous `fsync()` writes!).
</details>

<details>
<summary>7. [Intermediate] What is "metadata journaling" vs. "physical vs. logical logging" in file systems?</summary>

- **Concise Answer (2–5 sentences):** Physical logging records the exact raw byte/block image of modified metadata blocks (simple and idempotent, used by `ext4` `jbd2`), whereas logical logging records high-level operations like "insert entry X into directory Y" (more compact, used by XFS for some structures). Physical logging uses more journal bandwidth when only a few bytes in a 4 KiB metadata block change.
- **Go Deeper:** `jbd2` logs full 4 KiB metadata blocks, which is why a heavy `touch`/`unlink` workload can saturate the journal even if individual directory entries are tiny.
- **Likely Follow-Up:** Why is physical block logging easy to make idempotent? (Overwriting block `B` with the exact same 4 KiB bytes 10 times produces the identical result.)
- **Common Trap:** Assuming all journals store tiny 20-byte diffs.
</details>

<details>
<summary>8. [Basic] What happens on mount if the file system detects an incomplete (uncommitted) transaction in the journal?</summary>

- **Concise Answer (2–5 sentences):** Any transaction in the journal lacking a valid `TxCommit` record (or failing its checksum) is simply ignored and discarded. Because the home locations on disk were never modified for that transaction (the WAL rule), the filesystem remains in its consistent pre-transaction state.
- **Go Deeper:** Only transactions with a valid `TxBegin` and `TxCommit` are replayed in order.
- **Likely Follow-Up:** What if a transaction *was* committed, AND partially checkpointed before the crash? (Replaying it overwrites the home blocks cleanly, completing the checkpoint.)
- **Common Trap:** Thinking recovery tries to "undo" uncommitted transactions in the main filesystem (there's nothing to undo because home blocks weren't touched yet!).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A file system writes **100 MB** of new file data and **512 KB** of metadata. Compare the total bytes written to disk under `data=ordered` vs. `data=journal` (ignoring journal header/commit overhead).
- **Solution:**
  - `data=ordered`: Data written once (`100 MB`) + metadata written twice (journal + checkpoint = `1,024 KB` = `1 MB`) = **101 MB**.
  - `data=journal`: Data written twice (`200 MB`) + metadata written twice (`1 MB`) = **201 MB**.

**Problem 2:** Why is `data=writeback` considered a potential security risk on multi-user systems after a crash?
- **Solution:** Under `data=writeback`, the metadata transaction (allocating block `B` and increasing file size) can commit to the journal *before* block `B` is overwritten with the user's new data. If power fails in between, the file now points to block `B`, which still holds whatever deleted data (e.g., another user's private file) previously occupied block `B`.

## 14. Further Reading
- [OSTEP Chapter 42: Crash Consistency: FSCK and Journaling](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf)
- [Linux Kernel `jbd2` Journaling Documentation](https://docs.kernel.org/filesystems/ext4/journal.html)

---
**Navigation:** [Previous: Inodes, ext4, FAT, and NTFS](./03-inodes-and-ext4-fat-ntfs.md) | [Module Index](./README.md) | [Next: Disk Scheduling](./05-disk-scheduling.md)
