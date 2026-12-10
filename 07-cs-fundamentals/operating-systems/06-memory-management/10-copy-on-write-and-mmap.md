# Copy-on-Write & `mmap`

> **Summary:** Copy-on-Write (CoW) defers duplicating physical memory pages on `fork()` until a process writes to a shared page, while `mmap()` maps files or anonymous memory directly into a process's virtual address space.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Thrashing & Working Set](./09-thrashing-and-working-set.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-is)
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
- **Copy-on-Write (CoW):** A virtual memory optimization used during `fork()`. Instead of eagerly copying all of the parent process's physical RAM frames for the child, the OS shares the parent's physical frames between parent and child and marks both sets of PTEs **Read-Only**. Only when either process attempts a **write** does the MMU trap (minor page fault), and the OS allocates a private copy of *just that single 4 KB page* and restores Read-Write permission.
- **`mmap()` (Memory Mapping):** A POSIX system call that maps a **file** (file-backed mapping) or **zeroed RAM** (`MAP_ANONYMOUS`) directly into a process's virtual address space, allowing programs to read/write files as ordinary memory pointers or share memory across processes (`MAP_SHARED`).

## 2. Why It Exists
- Without **CoW**, calling `fork()` in a 10 GB process just to immediately call `exec()` (which replaces the address space) would wastefully copy 10 GB of RAM!
- Without **`mmap()`**, reading a large file requires `read()` syscalls that copy bytes from the kernel page cache into a user-space buffer; `mmap` eliminates that extra copy and lets multiple processes share the same kernel page-cache frames directly.

## 3. Intuition & Analogy
- **Copy-on-Write:** Suppose two students need the same 500-page textbook. Instead of photocopying all 500 pages before class, you hand them **one shared copy** with a rule: *"You can both read it freely, but if either of you wants to highlight or scribble on Page 42, photocopy just Page 42 first and write on your own copy."*
- **`mmap()`:** Instead of copying a book onto your notepad line by line (`read()`), you place the book directly on your desk and point your finger at any page.

## 4. How It Works

```mermaid
flowchart LR
    F["fork() called"] --> SH["Parent & Child PTEs point to<br/>SAME Physical Frames (marked Read-Only)"]
    SH --> RD["Reads by either process:<br/>Zero copy, full speed"]
    SH --> WR["Write by Child to Page X"]
    WR --> PF["Protection Fault (Minor Page Fault)"]
    PF --> CP["OS allocates new frame,<br/>copies 4 KB Page X, sets RW=1"]
```

**`mmap()` Variants:**
- **`MAP_SHARED`:** Writes to the mapped region are visible to other processes mapping the same file and are eventually flushed back to the underlying file on disk.
- **`MAP_PRIVATE`:** Uses **Copy-on-Write**! Reads come from the shared kernel page cache, while any write creates a private CoW page for the writing process without modifying the file on disk (used for loading executables and `.so` libraries!).
- **`MAP_ANONYMOUS`:** Not backed by any file; provides zero-filled private (or shared) virtual memory—used by `malloc()` for large allocations (e.g., $\ge 128\text{ KB}$ in glibc).

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Copy-on-Write (CoW)** | Lazy page duplication: share physical frames Read-Only until a write triggers a minor page fault. |
| **`mmap()`** | Syscall mapping a file or anonymous region into a process's virtual address space. |
| **`MAP_SHARED`** | `mmap` mode where writes propagate to the underlying file and other mapping processes. |
| **`MAP_PRIVATE`** | `mmap` mode using CoW so writes stay private and never modify the underlying file. |
| **`MAP_ANONYMOUS`** | `mmap` mode backed by zeroed RAM/swap rather than a file. |
| **Page Cache** | Kernel-managed cache of file blocks in physical RAM, shared by `read()`/`write()` and `mmap()`. |

## 6. Worked Example / Numerical
**`fork()` Cost With vs. Without CoW:**
Suppose a web server process has **4 GB** of resident heap (`1,048,576` pages of 4 KB), and each PTE is 8 bytes (`8 MB` of leaf page tables).
- **Without CoW:** `fork()` must allocate 1,048,576 frames and copy **4 GB** of RAM ($\sim 200\text{ ms}$ at 20 GB/s), even if the child only touches 10 MB before exiting or calling `exec()`.
- **With CoW:** `fork()` only duplicates the process's page tables (~8 MB) and marks PTEs read-only ($\sim 1\text{–}2\text{ ms}$). If the child writes to `2,560` pages (10 MB), only **10 MB** is copied on demand!

## 7. Advantages, Disadvantages & Trade-Offs
- **CoW:**
  - *Pros:* Makes `fork()` near-instantaneous; saves massive RAM for `fork()+exec()` and prefork worker pools (e.g., Nginx/Gunicorn).
  - *Cons:* First write to each shared page pays a minor page-fault trap + 4 KB copy + TLB shootdown.
- **`mmap()`:**
  - *Pros:* Zero-copy from kernel page cache to user space; random access via pointers; effortless IPC via `MAP_SHARED`.
  - *Cons:* Harder error handling (disk I/O error on an `mmap` page raises `SIGBUS` instead of returning `-1`); TLB shootdowns on `munmap()`; 64-bit address space is huge so virtual fragmentation is rare, though 32-bit spaces can run out of virtual addresses.

## 8. Comparison Table

| Feature | `read()` / `write()` Syscalls | `mmap()` (File-Backed) |
| :--- | :--- | :--- |
| **Data Copies** | Kernel page cache $\leftrightarrow$ User buffer (1 copy) | **Zero copy** (user maps page cache directly) |
| **Syscall Overhead** | 1 syscall per `read`/`write` | 1 `mmap` syscall upfront; accesses are normal loads/stores |
| **Error Handling** | Returns `-1` + `errno` cleanly | I/O error / truncated file raises **`SIGBUS`** |
| **Best For** | Streaming sequential I/O, pipes, sockets | Random-access files, shared libraries, IPC, DB engines (LMDB) |

## 9. Real-World Usage
- **Redis `BGSAVE` (RDB Snapshots):** Redis calls `fork()` to snapshot its in-memory dataset to disk while the parent continues serving requests. Thanks to **CoW**, the child sees a frozen point-in-time snapshot of RAM, and only pages mutated by the parent during the snapshot are duplicated!
- **Shared Libraries & Binaries:** Every Linux executable and `.so` is loaded via `mmap(..., PROT_READ|PROT_EXEC, MAP_PRIVATE)`—100 running `bash` processes share the exact same physical code frames in RAM!
- **Databases (LMDB, SQLite WAL, RocksDB):** Use `mmap` for fast zero-copy reads of index/data files.

## 10. Common Misconceptions
- **Misconception:** *"`fork()` always copies the parent's entire memory."*
  - **Correction:** Modern OSes use **Copy-on-Write**, so `fork()` only copies the page tables initially and shares physical frames until a write occurs.
- **Misconception:** *"`mmap()` loads the entire file into RAM immediately."*
  - **Correction:** `mmap()` is lazy (demand-paged): it only creates a kernel VMA; pages are read from disk on first touch via major page faults.

## 11. Quick Revision
- **Copy-on-Write (`fork()`):** Share physical frames Read-Only; on write, fault $\to$ allocate new 4 KB frame $\to$ copy $\to$ mark Read-Write.
- **`mmap()`** maps files (`MAP_SHARED` / `MAP_PRIVATE`) or anonymous zeroed RAM (`MAP_ANONYMOUS`) into virtual memory.
- **`MAP_PRIVATE`** uses CoW (used for binaries/shared libraries); **`MAP_SHARED`** propagates writes to file/other processes.
- **`mmap` vs `read`:** `mmap` avoids kernel-to-user buffer copy and per-access syscalls, but I/O errors raise `SIGBUS`.
- **1-Minute Spoken Interview Answer:** *"Copy-on-Write is an optimization that makes `fork()` fast by sharing the parent's physical memory frames with the child and marking all PTEs read-only. Reads happen at full speed with zero copying; only when either process writes to a page does a minor page fault trigger, causing the OS to copy just that 4 KB page and mark it writable. `mmap()` maps a file or anonymous memory directly into a process's virtual address space, eliminating the kernel-to-user buffer copy of `read()` and `write()`. With `MAP_PRIVATE`, writes use CoW without altering the file, while `MAP_SHARED` lets multiple processes share the exact same physical page-cache frames for fast IPC."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How does Copy-on-Write (CoW) make `fork()` fast?</summary>

- **Concise Answer (2–5 sentences):** Instead of copying all physical memory pages of the parent process during `fork()`, the OS copies only the page tables (pointers) and marks all shared pages **Read-Only** in both parent and child. Only when one of them writes to a page does the MMU trap, and the OS copies that single 4 KB page. If the child immediately calls `exec()`, almost zero data pages are ever copied.
- **Go Deeper:** The kernel tracks a **reference count** (`_refcount`) on each physical frame (`struct page`). If a CoW fault occurs and the reference count has already dropped to `1` (because the other process exited), the OS doesn't even need to copy—it just marks the page writable!
- **Likely Follow-Up:** *What happens if the parent writes to a CoW page instead of the child?* The exact same thing—whichever process writes first gets a private copy, and the other keeps the original frame.
- **Common Trap:** Saying `fork()` copies zero metadata (it still duplicates the page tables and VMA list, which is why `vfork()` or `posix_spawn()` can still be faster for huge processes).
</details>

<details>
<summary>2. [Basic] Explain the difference between `MAP_SHARED` and `MAP_PRIVATE` in `mmap()`.</summary>

- **Concise Answer (2–5 sentences):** With `MAP_SHARED`, writes to the mapped virtual memory are visible to other processes mapping the same object and are written back to the underlying file on disk. With `MAP_PRIVATE`, the mapping uses Copy-on-Write: reads come from the shared file/cache, while writes create private CoW pages that are never visible to other processes and never written back to the file.
- **Go Deeper:** Executable code and `.so` libraries use `MAP_PRIVATE` for data segments (`.data`) so global variables can be modified privately per process without corrupting the binary on disk.
- **Likely Follow-Up:** *Can `MAP_SHARED | MAP_ANONYMOUS` be used without a file?* Yes—it creates shared anonymous RAM inherited across `fork()` for fast parent-child IPC.
- **Common Trap:** Using `MAP_PRIVATE` when trying to share memory writes between two processes.
</details>

<details>
<summary>3. [Intermediate] Why does Redis `BGSAVE` rely on Copy-on-Write, and what is the risk?</summary>

- **Concise Answer (2–5 sentences):** Redis calls `fork()` so the child process sees a consistent, frozen snapshot of the in-memory database to serialize to disk while the parent keeps serving writes. Thanks to CoW, unchanged pages aren't copied. The risk is that under heavy write traffic during `BGSAVE`, the parent modifies most pages, triggering CoW copies that can **double RAM usage** and cause an OOM crash.
- **Go Deeper:** Also, if Transparent Huge Pages (2 MB) are enabled, modifying a single 64-byte key forces a **2 MB CoW copy** instead of 4 KB—causing latency spikes and massive memory amplification (which is why Redis recommends disabling THP!).
- **Likely Follow-Up:** *Why does Redis recommend disabling Transparent Huge Pages (THP)?* Because CoW faults copy an entire 2 MB huge page on a single small write, spiking latency and memory usage.
- **Common Trap:** Assuming `BGSAVE` uses zero extra RAM.
</details>

<details>
<summary>4. [Intermediate] When should you prefer `read()`/`write()` over `mmap()`?</summary>

- **Concise Answer (2–5 sentences):** Prefer `read()`/`write()` for sequential streaming of huge files (where you only pass over data once), pipes/sockets (which aren't seekable/mappable), or when you need explicit error handling (`-1`/`errno`) rather than `SIGBUS`. `mmap()` shines for random-access reads, shared memory IPC, and mapping files accessed repeatedly via pointers.
- **Go Deeper:** Every `mmap`/`munmap` modifies kernel VMA trees and can trigger expensive cross-core **TLB shootdowns**, so `mmap`ping and unmapping tiny files frequently can be slower than a single `read()` syscall.
- **Likely Follow-Up:** *When does `mmap()` cause `SIGBUS`?* When a process accesses an `mmap`'d offset beyond the actual file size (e.g., if another process truncated the file) or when a hardware disk I/O error occurs on page-in.
- **Common Trap:** Claiming `mmap()` is always faster than `read()`/`write()` for every workload.
</details>

<details>
<summary>5. [Basic] What does `MAP_ANONYMOUS` do in `mmap()`, and how does `malloc()` use it?</summary>

- **Concise Answer (2–5 sentences):** `MAP_ANONYMOUS` maps zero-initialized virtual memory not backed by any file (`fd = -1`). `malloc()` implementations (like glibc `ptmalloc`) use `mmap(MAP_PRIVATE | MAP_ANONYMOUS)` for large allocations (typically $\ge 128\text{ KB}$) so that calling `free()` can immediately return those physical pages to the OS via `munmap()`.
- **Go Deeper:** Small allocations go on the `brk`/`sbrk` or chunked heap to avoid syscall and TLB-shootdown overhead on every small `malloc`/`free`.
- **Likely Follow-Up:** *What happens if you read a freshly `mmap(..., MAP_ANONYMOUS)` page before writing to it?* Linux maps it to a shared read-only physical **Zero Page** until you write to it (triggering CoW).
- **Common Trap:** Thinking `mmap()` only works with disk files.
</details>

<details>
<summary>6. [Intermediate] How does `msync()` relate to `mmap(MAP_SHARED)`?</summary>

- **Concise Answer (2–5 sentences):** Dirty pages in a `MAP_SHARED` mapping are flushed to disk lazily by the OS kernel. Calling `msync(addr, len, MS_SYNC)` forces the OS to synchronously flush all dirty pages in that range to storage before returning, providing durability guarantees (similar to `fsync()`).
- **Go Deeper:** Note that `munmap()` does **not** guarantee dirty `MAP_SHARED` pages have reached disk yet—you must call `msync()` before `munmap()` if durability is required.
- **Likely Follow-Up:** *Why do databases like PostgreSQL prefer explicit `write()` + `fsync()` over `mmap()`?* Because `write()`/`fsync()` gives the database explicit control over *when* dirty pages hit disk (preventing WAL ordering violations and `SIGBUS` crashes).
- **Common Trap:** Assuming `munmap()` flushes data to disk synchronously.
</details>

<details>
<summary>7. [Advanced] Why can `fork()` on a multithreaded process be dangerous even with Copy-on-Write?</summary>

- **Concise Answer (2–5 sentences):** `fork()` only duplicates the **calling thread** into the child process; all other threads vanish immediately. If another thread was holding a `malloc` lock or mutex at the exact instant `fork()` ran, that lock remains permanently locked in the child, causing a deadlock if the child calls `malloc()` or any non-async-signal-safe function before `exec()`.
- **Go Deeper:** This is why POSIX recommends only calling **async-signal-safe** functions between `fork()` and `exec()` in multithreaded programs, or using `posix_spawn()`.
- **Likely Follow-Up:** *How does `pthread_atfork()` help?* It registers callbacks to acquire/release locks safely around `fork()`, though `posix_spawn()` is cleaner.
- **Common Trap:** Thinking `fork()` clones all threads of the parent process.
</details>

<details>
<summary>8. [Basic] What is the kernel Page Cache, and how does `mmap` interact with it?</summary>

- **Concise Answer (2–5 sentences):** The Page Cache is the kernel's unified RAM cache of recently accessed disk file blocks. When a process `mmap`s a file, its page table entries point directly to those same **Page Cache** physical frames—meaning `read()`/`write()` and `mmap()` stay coherent with each other without duplicating file data in RAM.
- **Go Deeper:** On Linux, this unified buffer/page cache means you don't pay double RAM when one tool `read()`s a file and another `mmap()`s it.
- **Likely Follow-Up:** *What flag bypasses the Page Cache for `read()`/`write()`?* `O_DIRECT` (used by databases that manage their own buffer pool).
- **Common Trap:** Thinking `mmap()` creates a separate copy of the file in RAM apart from the OS page cache.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A 2 GB process calls `fork()`. Before the child calls `execve()`, it modifies 100 local variables scattered across **3 different 4 KB pages**. Assuming CoW, how much data memory is copied?

<details>
<summary>Solution</summary>

- CoW copies at **page granularity** (4 KB), not per variable or per process.
- 3 modified pages $\times 4\text{ KB} = \mathbf{12\text{ KB}}$ of data copied.

</details>

**Problem 2:** Process A and Process B both `mmap` the same 1 MB file `data.bin`. Process A uses `MAP_SHARED` and writes `"HELLO"` at offset 0. Process B uses `MAP_PRIVATE` and reads offset 0 (before writing anything). Does Process B see `"HELLO"`? What if Process B then writes `"WORLD"` at offset 0—does Process A see `"WORLD"`?

<details>
<summary>Solution</summary>

1. **Does B see `"HELLO"`?** **Yes** (assuming B hasn't already CoW-copied page 0), because both map the same underlying kernel page cache frames.
2. **Does A see `"WORLD"`?** **No**, because B's `MAP_PRIVATE` write triggers a **Copy-on-Write** fault, giving B a private copy of page 0 without modifying the shared page cache or `data.bin`.

</details>

## 14. Further Reading
- Linux `mmap(2)` man page: https://man7.org/linux/man-pages/man2/mmap.2.html
- Linux `fork(2)` man page: https://man7.org/linux/man-pages/man2/fork.2.html
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Sections: Copy-on-Write, Memory-Mapped Files)

---
**Navigation:** [Previous: Thrashing & Working Set](./09-thrashing-and-working-set.md) | [Module Index](./README.md) | [Next: Stack vs. Heap & Allocators](./11-stack-vs-heap-and-allocators.md)
