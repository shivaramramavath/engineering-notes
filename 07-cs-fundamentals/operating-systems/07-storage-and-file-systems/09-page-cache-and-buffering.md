# Page Cache and Buffering

> **Summary:** The **page cache** is an OS-managed pool of unused physical RAM that caches file data blocks to accelerate reads, batch writes, and unify buffered I/O with memory-mapped files (`mmap`), while **Direct I/O (`O_DIRECT`)** and **zero-copy (`sendfile`)** bypass or optimize copies across it.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [I/O, DMA, and Device Drivers](./08-io-dma-and-drivers.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
The **OS Page Cache** (unified with the **Buffer Cache** in modern Linux) uses free physical memory frames to cache disk-backed file pages (and raw block-device metadata). By default, standard `read()` and `write()` system calls interact with the page cache rather than waiting synchronously on physical disk hardware. Applications can customize this behavior using **`O_DIRECT`** (bypass page cache), **`O_SYNC` / `fsync()`** (force persistence), **`mmap()`** (map page cache frames directly into user virtual memory), or **`sendfile()`** (zero-copy transfer from page cache to network socket).

## 2. Why It Exists
Even fast NVMe SSDs are $100\times$–$1,000\times$ slower than DRAM (tens of microseconds vs. ~50–100 nanoseconds). Without the page cache:
- Every repeated `read()` of a hot config, binary, or database index would hit slow storage.
- Small 100-byte `write()` calls would trigger inefficient tiny disk writes instead of coalescing into contiguous 4 KiB+ flushes.
- `mmap()` and `read()` on the same file could see inconsistent views if they used separate caches (**unified page cache** solves this).

## 3. Intuition & Analogy
Think of a **kitchen counter (Page Cache)** next to a **basement pantry (Disk)**:
- **Buffered `read()`:** Instead of walking down to the basement for every spoonful of sugar, you bring up a whole jar (4 KiB page + **read-ahead** of adjacent jars) and leave it on the counter.
- **Buffered `write()` (Write-Back):** You jot updates onto the counter's jar (**dirty page**) and immediately get back to cooking; a helper (**flusher thread**) carries dirty jars back to the basement periodically.
- **`fsync()`:** *"Stop! Don't let me serve the next dish until that jar is physically locked in the basement!"*
- **`O_DIRECT`:** Used by a master chef (like PostgreSQL/MySQL) who already has their *own* organized fridge (**buffer pool**) and doesn't want two copies cluttering the counter (**double buffering**).

## 4. How It Works

```mermaid
flowchart TD
    App["User Process (User Buffer)"] -->|"1. Buffered read/write (copy)"| PC["Kernel Page Cache (4 KiB Pages)"]
    App -->|"2. mmap() (zero-copy via MMU)"| PC
    App -->|"3. O_DIRECT (bypass cache)"| Block["Block Layer / DMA"]
    PC -->|"Write-back flush / fsync()"| Block
    PC -->|"4. sendfile() (zero-copy to NIC)"| NIC["Socket Buffer / NIC DMA"]
    Block <--> Disk["NVMe / SSD / HDD"]
```

### Key Page Cache Mechanics
1. **Buffered Read & Read-Ahead:** `read()` checks the file's page-cache radix/XArray tree. On a **hit**, the kernel copies bytes to the user buffer (~nanoseconds). On a **miss**, it reads the page from disk *plus* adjacent pages (**read-ahead**) to turn sequential reads into cache hits.
2. **Write-Back Caching (`dirty` pages):** `write()` copies user bytes into a page-cache frame, marks it **dirty**, and returns immediately. Kernel flusher threads (`pdflush` / `flush-*`) write dirty pages to disk asynchronously when they age (e.g., `dirty_expire_centisecs = 30s`) or exceed memory thresholds (`dirty_ratio` / `dirty_background_ratio`).
3. **Zero-Copy (`sendfile` / `splice`):** Standard `read(file) -> write(socket)` copies data **4 times** (Disk->PageCache->UserBuf->SocketBuf->NIC). `sendfile()` instructs the NIC's scatter-gather DMA engine to read directly from the **Page Cache** frames, cutting CPU copies to **0**!

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Page Cache** | Kernel-managed RAM caching file-backed 4 KiB pages (and unified with `mmap`). |
| **Dirty Page** | A modified page in RAM whose new contents have not yet been written to persistent storage. |
| **Write-Back vs. Write-Through** | Write-back returns immediately after updating RAM and flushes later; write-through writes to disk before returning. |
| **Double Buffering** | Waste of RAM when both an application (e.g., database buffer pool) and the OS page cache cache the same disk blocks. |
| **`O_DIRECT`** | File open flag bypassing the OS page cache via aligned DMA directly between user-space buffers and storage. |
| **`fsync()` / `fdatasync()`** | Syscalls forcing dirty pages (and metadata for `fsync`, or essential size metadata for `fdatasync`) to durable storage. |
| **Read-Ahead** | Speculatively prefetching subsequent sequential file pages into the page cache before the application requests them. |

## 6. Worked Example / Numerical
**1. Understanding Linux `free -h` Output:**
Suppose a 16 GiB Linux server shows:
- `total: 16Gi`, `used: 3.0Gi`, `free: 1.0Gi`, `buff/cache: 12.0Gi`, `available: 12.5Gi`.
- Why is `free` only `1.0Gi`? Because Linux aggressively uses idle RAM for the **Page Cache** (`12.0Gi`)!
- If an application suddenly needs 8 GiB of heap, the kernel immediately **evicts clean page-cache pages** in microseconds (no disk write needed), giving **`available: 12.5Gi`**.

**2. `read() + write()` vs. `sendfile()` Data Copies (for a 1 GiB file):**
- **Traditional `read()` + `write()`:**
  1. DMA: Disk $\to$ Page Cache (`1 GiB`)
  2. CPU copy: Page Cache $\to$ User Buffer (`1 GiB`)
  3. CPU copy: User Buffer $\to$ Kernel Socket Buffer (`1 GiB`)
  4. DMA: Socket Buffer $\to$ NIC (`1 GiB`)
  - **Total:** **2 CPU copies + 2 DMA transfers + 4 context switches per chunk.**
- **`sendfile()` (with scatter-gather NIC):**
  1. DMA: Disk $\to$ Page Cache (`1 GiB`)
  2. DMA: Page Cache $\to$ NIC (`1 GiB`, passing only page descriptors to socket buffer)
  - **Total:** **0 CPU copies + 2 DMA transfers + 2 context switches.**

## 7. Advantages, Disadvantages & Trade-Offs
- **Page Cache (Buffered I/O):**
  - *Pros:* Huge speedup for repeated/sequential reads, write coalescing, zero extra config for normal apps.
  - *Cons:* Risk of data loss on crash without `fsync()`, **double buffering** for databases, unpredictable latency spikes when `dirty_ratio` forces synchronous throttling.
- **`O_DIRECT` (Direct I/O):**
  - *Pros:* Eliminates double buffering and OS cache pollution; gives databases (MySQL InnoDB, Oracle) full control over eviction (LRU/2Q) and write ordering.
  - *Cons:* Requires strict buffer/offset/size alignment (e.g., 512 B or 4 KiB), loses OS read-ahead and write coalescing unless implemented by the app, and bypasses `mmap` coherence.

## 8. Comparison Table
| Mode / Mechanism | Uses Page Cache? | CPU Copies (Disk $\leftrightarrow$ App/Net) | Durability on Return | Typical Use Case |
| :--- | :---: | :---: | :---: | :--- |
| **Buffered I/O (`read`/`write`)** | Yes | 1 CPU copy + 1 DMA | No (write-back in RAM) | General apps, compilers, logs |
| **`O_SYNC` / `fsync()`** | Yes | 1 CPU copy + 1 DMA | **Yes** (flushed to disk) | WAL commits, critical config saves |
| **`mmap()`** | Yes (shared) | **0 CPU copies** (MMU maps cache) | No (use `msync()`) | Shared libs, LMDB/SQLite, large read-only files |
| **`O_DIRECT`** | **No** | **0 OS copies** (DMA to user buf) | Depends (needs `O_SYNC`/`fsync` for drive cache) | MySQL InnoDB, Oracle, RocksDB |
| **`sendfile()`** | Yes | **0 CPU copies** (cache $\to$ NIC) | N/A (read-only send) | Nginx, Kafka, static file/media servers |

## 9. Real-World Usage
- **PostgreSQL vs. MySQL InnoDB:**
  - **MySQL InnoDB** uses `O_DIRECT` by default (`innodb_flush_method=O_DIRECT`) so its Buffer Pool caches pages once without OS double buffering.
  - **PostgreSQL** traditionally uses buffered I/O (relying on its Shared Buffers *plus* the OS Page Cache, though PostgreSQL 16+ introduced experimental `io_direct` options).
- **Apache Kafka:** Relies heavily on the **OS Page Cache** and **`sendfile()`** so consumers reading recent messages get zero-copy RAM-to-NIC transfers without touching JVM heap (avoiding GC pauses!).
- **Nginx (`sendfile on;`):** Serves static assets directly from the page cache to the network socket with zero user-space copies.

## 10. Common Misconceptions
- **"Linux is running out of RAM because `free` is near zero!"** -> False! Always check **`available`**, not `free`. Linux fills unused RAM with clean page cache and reclaims it instantly on demand.
- **"`O_DIRECT` guarantees durability without `fsync()`."** -> False! `O_DIRECT` bypasses the *OS page cache*, but the data can still sit in the *disk's volatile DRAM write cache* unless you also pass `O_SYNC` or call `fsync()`.
- **"`fdatasync()` is identical to `fsync()`."** -> Subtle difference: `fsync()` flushes data *and* all metadata (like `mtime`/`atime`), whereas `fdatasync()` skips non-essential metadata updates (saving an extra inode write when file size didn't change—crucial for database WALs!).

## 11. Quick Revision
- **Page Cache** caches file-backed 4 KiB pages in idle RAM, accelerating reads (via **read-ahead**) and batching writes (**write-back**).
- **Unified Page Cache** means `read()`/`write()` and `mmap()` share the exact same physical RAM frames—preventing stale reads.
- **`fsync()`** flushes dirty data + metadata; **`fdatasync()`** skips non-essential metadata like `mtime` when size hasn't changed.
- **`O_DIRECT`** bypasses the OS page cache to prevent **double buffering** in databases (requires sector alignment).
- **`sendfile()`** achieves **zero-copy** networking by DMA-ing directly from the page cache to the NIC.
- **1-Minute Spoken Interview Answer:** "The OS page cache uses idle physical RAM to cache file blocks, turning slow disk reads into nanosecond memory hits and batching small writes via write-back caching. Because modern Linux unifies the page cache with virtual memory, `read`/`write` and `mmap` see the exact same frames. However, databases like MySQL use `O_DIRECT` to bypass the page cache and avoid double buffering alongside their own buffer pool—while still needing `fsync` or `fdatasync` to flush the drive's hardware cache for durability. Meanwhile, high-throughput servers like Nginx and Kafka pair the page cache with `sendfile()` for zero-copy transfers straight from RAM to the NIC."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why does `free -h` on a healthy Linux server often show very little "free" memory and a huge "buff/cache" value?</summary>

- **Concise Answer (2–5 sentences):** Unused RAM is wasted RAM, so Linux dynamically allocates almost all idle physical memory to the **page cache** to speed up file reads and buffer writes. Clean page-cache frames can be reclaimed instantaneously whenever an application requests heap memory, which is why the **`available`** column—not `free`—shows how much memory processes can actually allocate.
- **Go Deeper:** Only **dirty** pages in the page cache must be written to disk before eviction; clean pages are simply dropped and reloaded from disk later if needed.
- **Likely Follow-Up:** What is `vm.swappiness`? (A kernel parameter tuning the balance between evicting page-cache pages vs. swapping anonymous process heap pages.)
- **Common Trap:** Panicking and clearing caches (`drop_caches`) in production when `free` is low.
</details>

<details>
<summary>2. [Basic] What is the difference between write-through and write-back caching?</summary>

- **Concise Answer (2–5 sentences):** In **write-through**, a `write()` does not return until the data is written to both the cache and persistent disk—safe, but slow. In **write-back** (Linux default), `write()` updates the page cache in RAM, marks the page dirty, and returns immediately; background flusher threads write dirty pages to disk asynchronously later.
- **Go Deeper:** Write-back improves throughput dramatically by coalescing repeated overwrites to the same page (e.g., updating a counter 1,000 times in 1 second triggers only 1 disk write) and enabling delayed extent allocation.
- **Likely Follow-Up:** How do you get write-through semantics on a specific file? (Open with `O_SYNC` / `O_DSYNC`, or call `fsync()` / `fdatasync()` after writing.)
- **Common Trap:** Assuming `write()` returning `0` bytes-remaining means the bytes are safe on disk.
</details>

<details>
<summary>3. [Intermediate] Why do databases like MySQL InnoDB use `O_DIRECT` instead of standard buffered I/O?</summary>

- **Concise Answer (2–5 sentences):** Databases maintain their own user-space cache (Buffer Pool) with workload-aware eviction policies (like 2Q/midpoint insertion) and strict WAL ordering. Using buffered I/O causes **double buffering**—storing the exact same 16 KiB database page in both InnoDB's Buffer Pool and the OS Page Cache, wasting up to 50% of RAM and adding extra CPU copies. `O_DIRECT` bypasses the OS page cache so DMA transfers straight into InnoDB's Buffer Pool.
- **Go Deeper:** `O_DIRECT` also avoids OS read-ahead polluting cache during random B-tree lookups.
- **Likely Follow-Up:** What constraints does `O_DIRECT` impose on the application? (Memory buffer address, file offset, and transfer length must be aligned to the device's logical block size, e.g., 512 B or 4 KiB.)
- **Common Trap:** Claiming `O_DIRECT` makes I/O faster for all apps (for small unaligned reads/writes without a user-space cache, `O_DIRECT` is much *slower* than the OS page cache!).
</details>

<details>
<summary>4. [Intermediate] Explain how `sendfile()` achieves "zero-copy" and why Kafka/Nginx rely on it.</summary>

- **Concise Answer (2–5 sentences):** Normally, sending a file over a socket with `read()` + `write()` copies data 4 times: Disk $\to$ Page Cache $\to$ User Buffer $\to$ Kernel Socket Buffer $\to$ NIC. `sendfile(out_fd, in_fd, ...)` keeps data entirely in kernel space: the file is DMA'd into the page cache once, and descriptors pointing directly to those page-cache frames are passed to the NIC's scatter-gather DMA engine—eliminating both CPU copies and extra context switches.
- **Go Deeper:** Note that if you enable TLS encryption *in user space* (OpenSSL), the CPU must read the plaintext bytes to encrypt them, breaking `sendfile()` zero-copy unless using **Kernel TLS (kTLS)** offload!
- **Likely Follow-Up:** Why does Kafka use the OS page cache instead of a giant JVM heap cache? (To leverage `sendfile()` zero-copy and avoid JVM Garbage Collection pauses on 64+ GiB caches.)
- **Common Trap:** Saying `sendfile()` has zero *DMA* copies (there are still 2 DMA transfers—Disk->RAM and RAM->NIC—and **0 CPU copies**).
</details>

<details>
<summary>5. [Intermediate] What is the difference between `fsync()` and `fdatasync()`, and why do databases prefer `fdatasync()` for WALs?</summary>

- **Concise Answer (2–5 sentences):** `fsync(fd)` flushes all dirty data pages *and* all modified inode metadata (including `mtime` and `ctime`) to disk. `fdatasync(fd)` flushes dirty data pages and only the metadata strictly needed to retrieve that data (like file size if the file grew). For pre-allocated WAL files where the size doesn't change, `fdatasync()` skips the extra inode timestamp disk write, nearly halving I/O latency.
- **Go Deeper:** Combining `posix_fallocate()` (pre-allocating WAL segments with zeros) + `fdatasync()` is a standard high-performance database pattern.
- **Likely Follow-Up:** On macOS, is `fsync()` enough to flush the drive's write cache? (No—macOS requires `fcntl(fd, F_FULLFSYNC)` to issue a physical disk barrier; standard `fsync()` only flushes to the drive cache.)
- **Common Trap:** Thinking `fflush()` in C stdio flushes to disk (`fflush()` only flushes the *user-space* `FILE*` buffer to the kernel page cache!).
</details>

<details>
<summary>6. [Intermediate] What is a "Unified Page Cache," and what bug does it prevent?</summary>

- **Concise Answer (2–5 sentences):** Historically, Unix kept two separate caches: a buffer cache for `read`/`write` and a VM page cache for `mmap`. If Process A `mmap()`ed a file while Process B `write()`d to it, the two caches could hold conflicting versions of the same block. A unified page cache uses the exact same physical RAM frames for both `read`/`write` and `mmap`, guaranteeing coherence.
- **Go Deeper:** Coherency between `mmap` and `read`/`write` is guaranteed, though `O_DIRECT` still bypasses the unified page cache and can race with buffered/mmap'd I/O on the same file.
- **Likely Follow-Up:** What is `msync()` used for? (Flushing dirty `mmap`-modified pages back to persistent storage.)
- **Common Trap:** Thinking `mmap()` creates a private copy of the file in RAM (with `MAP_SHARED`, it maps the live page-cache frames directly!).
</details>

<details>
<summary>7. [Advanced] What happens when a heavy writer fills the page cache with dirty pages faster than the disk can flush them?</summary>

- **Concise Answer (2–5 sentences):** Linux tracks dirty memory against two thresholds: `vm.dirty_background_ratio` (e.g., 10%, triggering asynchronous background flusher threads) and `vm.dirty_ratio` (e.g., 20%). If dirty pages hit `dirty_ratio`, the kernel **throttles** the writing process synchronously—forcing the app's `write()` calls to block while pages flush to disk, which can cause sudden tail-latency spikes.
- **Go Deeper:** On servers with 256 GiB of RAM, a 10% `dirty_ratio` means 25.6 GiB of dirty data! Tuning `vm.dirty_background_bytes` / `vm.dirty_bytes` (e.g., 64 MB / 256 MB) prevents massive multi-second flush stalls.
- **Likely Follow-Up:** Why do large percentage-based dirty ratios hurt NVMe/SSD latency? (Flushing tens of gigabytes at once saturates the SSD's SLC write cache and triggers heavy GC.)
- **Common Trap:** Assuming buffered `write()` can *never* block.
</details>

<details>
<summary>8. [Basic] What is "read-ahead" in the page cache, and when can it hurt performance?</summary>

- **Concise Answer (2–5 sentences):** Read-ahead detects sequential file access and speculatively fetches upcoming pages (e.g., 128 KiB) into the page cache before the application asks for them, turning future `read()` calls into instant RAM hits. However, for purely **random-access** workloads (like a B-tree database), aggressive read-ahead wastes disk bandwidth and evicts useful hot pages from the cache.
- **Go Deeper:** Applications can advise the kernel using `posix_fadvise(fd, ..., POSIX_FADV_RANDOM)` or `POSIX_FADV_SEQUENTIAL` (or `madvise` for `mmap`).
- **Likely Follow-Up:** What does `POSIX_FADV_DONTNEED` do? (Tells the kernel it can drop those pages from the page cache—useful for backup tools so reading a 100 GiB backup doesn't evict the working set!)
- **Common Trap:** Thinking read-ahead only happens when `mmap` is used.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A backup script reads a **50 GiB** file on a server with **32 GiB** of RAM. What happens to the page cache during the backup, and how can the script avoid thrashing the database's hot working set?
- **Solution:** As the script reads 50 GiB via standard buffered `read()`, the kernel fills the page cache with cold backup pages, evicting hot database/application pages (**cache pollution**). To prevent this, the backup tool can either use `O_DIRECT` or call `posix_fadvise(fd, 0, 0, POSIX_FADV_DONTNEED)` after reading chunks so the kernel immediately drops those pages from the page cache.

**Problem 2:** A developer writes a critical transaction log in C:
```c
fprintf(fp, "COMMIT tx=42\n");
fflush(fp);
```
Power fails 10 ms later, and the line is missing on reboot. Why?
- **Solution:** `fflush(fp)` only flushes C's user-space `FILE*` buffer into the kernel's **page cache** (via `write()`). The dirty page was still sitting in volatile RAM waiting for the kernel's background flusher. To survive power loss, the developer must call `fsync(fileno(fp))` (or `fdatasync`) after `fflush(fp)`.

## 14. Further Reading
- [Linux Kernel Page Cache & Dirty Writeback Documentation](https://docs.kernel.org/admin-guide/sysctl/vm.html)
- [Linux `sendfile(2)` Man Page](https://man7.org/linux/man-pages/man2/sendfile.2.html)
- [Linux `open(2)` (`O_DIRECT`, `O_SYNC`) Man Page](https://man7.org/linux/man-pages/man2/open.2.html)

---
**Navigation:** [Previous: I/O, DMA, and Device Drivers](./08-io-dma-and-drivers.md) | [Module Index](./README.md) | Next: —
