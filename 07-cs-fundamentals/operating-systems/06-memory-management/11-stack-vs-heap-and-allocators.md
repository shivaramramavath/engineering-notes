# Stack vs. Heap & Allocators

> **Summary:** The call stack is a LIFO per-thread region managed automatically by CPU stack-pointer arithmetic, while the heap is a shared dynamic pool managed by user-space allocators (`malloc`/`free`) atop OS syscalls (`brk`/`mmap`).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Copy-on-Write & `mmap`](./10-copy-on-write-and-mmap.md) |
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
Inside a process's virtual address space, dynamic runtime data lives in two primary regions:
- **Stack:** A contiguous, **per-thread** LIFO (Last-In, First-Out) region storing function call frames (return addresses, saved registers, local variables). Managed automatically by the compiler via single CPU instructions adjusting the Stack Pointer (`RSP`/`SP`).
- **Heap:** A **process-wide** (shared across threads) dynamic memory pool for data whose size is unknown at compile time or whose lifetime outlives a single function call. Managed by a **user-space memory allocator** (`ptmalloc`, `jemalloc`, `tcmalloc`, `mimalloc`) which requests large virtual chunks from the OS via `brk()`/`sbrk()` or `mmap()`.

## 2. Why It Exists
Function calls follow strict nested lifetimes (LIFO), so the stack can allocate and free frames in $O(1)$ with zero fragmentation. However, objects like dynamically sized arrays, graphs, or data returned from a function cannot obey LIFO lifetimes—requiring a general-purpose heap and an allocator that balances speed, fragmentation, and multithreaded scalability.

## 3. Intuition & Analogy
- **Stack:** A spring-loaded stack of cafeteria trays (**LIFO**). Putting a tray on top or taking the top tray off is instant—no searching, no gaps, but you can only remove the *top* tray, and if you stack too many trays, it hits the ceiling (**Stack Overflow**).
- **Heap:** A large warehouse floor managed by a **warehouse clerk (`malloc`)**. Customers request boxes of any size (`16 B`, `4 KB`, `10 MB`) and return them in *any* order. The clerk uses shelves grouped by box size (**size classes / bins**), merges empty adjacent spaces (**coalescing**), and only calls the city (**OS `brk`/`mmap`**) when the warehouse needs more floor space.

## 4. How It Works

```mermaid
flowchart TB
    subgraph VAS ["Process Virtual Address Space (High -> Low)"]
        K["Kernel Space (inaccessible to Ring 3)"]
        ST["Thread 1 Stack (grows DOWN ↓)<br/>+ Guard Page"]
        MM["mmap Region (Shared Libs, Large mallocs)"]
        HP["Heap (grows UP ↑ via brk/sbrk)"]
        DT["BSS & Data (Globals / Statics)"]
        TX["Text (Code, Read-Only)"]
    end
    ST -. "Guard Page traps<br/>Stack Overflow" .-> MM
```

**How a Modern User-Space Allocator (`malloc`/`free`) Works:**
1. **Do NOT make a syscall per `malloc()`:** Syscalls cost ~100–1,000 ns; `malloc` grabs large arenas (e.g., `128 KB`–`4 MB`) from the OS once via `brk()` or `mmap(MAP_ANONYMOUS)` and carves them in user space in ~10–30 ns.
2. **Thread-Local Caches (tcache / arenas):** Modern allocators (`ptmalloc2`, `jemalloc`, `tcmalloc`) give each thread a lock-free local cache for small objects so threads don't contend on a single global heap mutex.
3. **Size Classes & Free Lists (Bins):** Requests are rounded to size classes (e.g., `16, 32, 48, 64, ...` bytes) and stored in segregated free lists (`fastbins`, `tcache`, `smallbins`) for $O(1)$ lookup and low external fragmentation.
4. **Coalescing & Splitting:** Using boundary tags (chunk metadata headers), `free()` merges adjacent free chunks to prevent external fragmentation.
5. **Large Allocations:** Requests above a threshold (e.g., $\ge 128\text{ KB}$ in glibc) bypass the `brk` heap and use `mmap()` directly so `free()` can immediately `munmap()` them back to the OS.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Stack Frame (Activation Record)** | Contiguous stack slice holding one function call's return address, parameters, saved registers, and locals. |
| **Stack Overflow** | Exceeding the thread's fixed stack limit (e.g., 8 MB on Linux), hitting the unmapped **Guard Page** and raising `SIGSEGV`. |
| **Guard Page** | Unmapped (`PROT_NONE`) page placed right below a thread's stack to catch stack overflows safely. |
| **`brk()` / `sbrk()`** | Syscalls that move the "program break" (the top boundary of the contiguous data/heap segment). |
| **Slab / Size-Class Allocator** | Allocator grouping objects of the same size into dedicated pages/slabs to eliminate external fragmentation. |
| **Coalescing** | Merging two adjacent freed heap chunks into one larger free chunk. |
| **Memory Leak** | Heap memory that is no longer reachable by the program but was never passed to `free()` (or GC-collected). |

## 6. Worked Example / Numerical
**Stack Allocation vs. Heap Allocation Cost & Fragmentation:**
1. **Stack:**
   - Function needs 64 bytes of locals: compiler emits `sub rsp, 64` (1 CPU cycle, ~0.3 ns).
   - Function returns: `add rsp, 64` (1 CPU cycle). **0 bytes metadata overhead, 0 fragmentation.**
2. **Heap (`malloc(24)` in 64-bit glibc `ptmalloc2`):**
   - Each allocated chunk carries an **8-byte size/flags header** (16 bytes total header+footer when free) and must be **16-byte aligned** on x86-64.
   - Requested: `24 bytes`.
   - Total needed with 8-byte header = `24 + 8 = 32 bytes` (already a multiple of 16, and $\ge$ minimum chunk size of 32 bytes).
   - Overhead = `8 / 32 = 25%` internal overhead! (For `malloc(1)`, it still allocates a **32-byte** chunk $\implies$ 31 bytes overhead!).
   - *Lesson:* Allocating millions of tiny heap objects (`new Node()`) wastes significant RAM in allocator headers/alignment and hurts cache locality compared to contiguous arrays or arena/slab pools.

## 7. Advantages, Disadvantages & Trade-Offs
- **Stack:**
  - *Pros:* Blazingly fast ($O(1)$ pointer bump), zero external fragmentation, great CPU cache locality, automatic cleanup, lock-free (per-thread).
  - *Cons:* Fixed max size (typically 1–8 MB); strictly LIFO lifetime (cannot return pointers to stack locals).
- **Heap:**
  - *Pros:* Arbitrary lifetimes, huge size (up to virtual/physical RAM limits), shared across threads.
  - *Cons:* Slower allocation/free, allocator metadata overhead, fragmentation risk, potential multithreaded lock contention (mitigated by per-thread caches), and manual memory bugs (leaks, use-after-free, double-free).

## 8. Comparison Table

| Property | Stack | Heap |
| :--- | :--- | :--- |
| **Management** | Automatic (compiler + CPU `SP`) | Manual (`malloc`/`free`) or GC |
| **Scope / Sharing** | **Per-thread** (private) | **Per-process** (shared across threads) |
| **Allocation Speed** | ~1 CPU cycle (`sub rsp, N`) | Tens of ns (allocator free-list / `mmap`) |
| **Lifetime** | Strictly LIFO (ends at function return) | Arbitrary (until `free()` / GC) |
| **Typical Size Limit** | Small & fixed (e.g., 8 MB Linux, 1 MB Windows) | Large (limited by RAM + swap + VA space) |
| **Growth Direction (x86)** | Downward (high $\to$ low addresses) | Upward (low $\to$ high addresses) |
| **Main Failure Mode** | **Stack Overflow** (deep recursion / huge local array) | **OOM / Fragmentation / Leaks / UAF** |

## 9. Real-World Usage
- **Linux Default Stack Size:** Typically **8 MB** (`ulimit -s`) for the main thread and **2 MB–8 MB** for `pthread` worker threads (virtual space reserved, backed lazily via demand paging!).
- **Production Allocators:**
  - **glibc `ptmalloc2`:** Default on Linux; uses per-thread `tcache` + arenas.
  - **`jemalloc` (Meta, FreeBSD, Rust default historically, Redis):** Excels at reducing long-term heap fragmentation via strict size classes and thread arenas.
  - **`tcmalloc` (Google) / `mimalloc` (Microsoft):** High-speed thread-local caching allocators for multithreaded C++ servers.
- **Linux Kernel Slab/SLUB Allocator:** Uses object-caching slabs for fixed-size kernel structs (`task_struct`, `inode`, `dentry`) on top of the Buddy Allocator.

## 10. Common Misconceptions
- **Misconception:** *"Every `malloc()` makes a system call to the OS."*
  - **Correction:** `malloc()` is a **user-space library function** (`libc`). It only calls `brk()` or `mmap()` occasionally to grow/shrink its pool; 99% of `malloc()`/`free()` calls stay completely in user space.
- **Misconception:** *"Calling `free()` immediately returns RAM to the OS."*
  - **Correction:** For small/medium chunks on the `brk` heap, `free()` usually keeps the chunk in the allocator's free list (`tcache`/bins) for future `malloc()` calls—so `RSS` in `top` may not drop immediately unless `munmap()` or `madvise(MADV_DONTNEED)` runs.

## 11. Quick Revision
- **Stack:** Per-thread, LIFO, $O(1)$ pointer bump, small fixed limit (~8 MB), protected by a **Guard Page**.
- **Heap:** Process-wide, arbitrary lifetimes, managed by user-space allocator (`malloc`/`free`) over `brk()`/`mmap()`.
- **Modern allocators (`jemalloc`, `tcmalloc`, `ptmalloc2`):** Use thread-local caches (no global lock) + size classes (low fragmentation) + `mmap` for large chunks.
- **Kernel SLUB/Slab:** Caches fixed-size kernel objects over the Buddy Allocator.
- **1-Minute Spoken Interview Answer:** *"The stack is a per-thread, LIFO memory region managed automatically by the CPU stack pointer—allocating or freeing a frame takes a single instruction, has zero fragmentation, and is bounded by a fixed limit protected by a guard page. The heap is a process-wide pool for dynamic lifetimes, managed by a user-space allocator like ptmalloc or jemalloc on top of OS syscalls like brk and mmap. Rather than hitting the kernel on every malloc, modern allocators grab large arenas and serve small requests from thread-local caches and size-classed free lists, avoiding lock contention and fragmentation while using mmap directly for large allocations."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Stack and Heap memory in terms of speed, lifetime, thread-safety, and failure modes.</summary>

- **Concise Answer (2–5 sentences):** Stack allocation is a single CPU instruction (`sub rsp, N`), strictly LIFO, naturally thread-safe (each thread has its own stack), and fails with a Stack Overflow on deep recursion or huge local arrays. Heap allocation is slower (free-list search/metadata), supports arbitrary lifetimes, is shared across threads (requiring synchronization or thread-local caches), and fails via OOM, fragmentation, memory leaks, or use-after-free bugs.
- **Go Deeper:** On modern OSes, stack space is also demand-paged: an 8 MB `pthread` stack doesn't consume 8 MB of physical RAM unless the thread actually touches 8 MB of stack frames.
- **Likely Follow-Up:** *Why is returning a pointer to a local stack variable undefined behavior in C/C++?* Because the stack frame is popped on `return`, so the next function call overwrites that memory.
- **Common Trap:** Saying the stack is "stored in CPU registers" (it lives in RAM, just like the heap—only the `RSP` pointer is in a register, and the top of the stack is usually hot in L1 cache).
</details>

<details>
<summary>2. [Basic] How does `malloc()` interact with the OS kernel (`brk` vs. `mmap`)?</summary>

- **Concise Answer (2–5 sentences):** `malloc()` is a user-space library function, not a syscall. When its internal free lists run low, it requests memory from the kernel using `brk()`/`sbrk()` (to extend the contiguous heap break) for small/medium arenas, or `mmap(MAP_ANONYMOUS)` for large allocations (e.g., $\ge 128\text{ KB}$) so they can be cleanly returned via `munmap()` on `free()`.
- **Go Deeper:** Modern allocators like `jemalloc` rely almost exclusively on `mmap()` chunks/arenas rather than `brk()` because `mmap` supports arbitrary non-contiguous regions and selective `madvise(MADV_DONTNEED)` page release.
- **Likely Follow-Up:** *Why doesn't `free()` always shrink `RSS` in `top`?* Because freeing a small chunk returns it to `malloc`'s user-space free list rather than calling `munmap()` or `brk()` downward.
- **Common Trap:** Thinking `malloc()` is a Linux system call.
</details>

<details>
<summary>3. [Intermediate] How do modern allocators (`jemalloc`, `tcmalloc`, glibc `tcache`) avoid lock contention in multithreaded programs?</summary>

- **Concise Answer (2–5 sentences):** Instead of protecting the entire heap with one global mutex, modern allocators give each thread a **thread-local cache** (`tcache` / thread cache) for small objects and partition the heap into multiple **arenas**. Most `malloc()`/`free()` calls hit the thread's own cache with **zero locks**, only touching an arena lock when refilling or flushing batches.
- **Go Deeper:** When Thread A allocates an object and Thread B frees it (producer-consumer pattern), `jemalloc`/`tcmalloc` handle cross-thread frees via lock-free remote free lists or per-arena locks.
- **Likely Follow-Up:** *What is "false sharing" in heap allocations?* When two threads allocate adjacent small objects that land in the same 64-byte CPU cache line, causing cache-line ping-ponging across cores.
- **Common Trap:** Assuming `malloc` still uses one global mutex across all threads.
</details>

<details>
<summary>4. [Intermediate] How does the OS detect a Stack Overflow instead of letting the stack silently overwrite the heap?</summary>

- **Concise Answer (2–5 sentences):** The OS places an unmapped, `PROT_NONE` **Guard Page** (4 KB or larger) immediately below each thread's stack region in virtual memory. When infinite recursion or a huge stack allocation pushes `RSP` into the Guard Page, the MMU immediately raises a protection fault and the OS delivers `SIGSEGV`—before the stack can touch any adjacent heap or other thread's stack.
- **Go Deeper:** Note that if a function allocates a local array *larger* than the guard page (e.g., `char buf[65536]`) and jumps straight over the guard page without touching it, it could bypass a 4 KB guard page—which is why compilers emit **stack probing** (`__chkstk` on Windows, `-fstack-clash-protection` on GCC/Linux) to touch every 4 KB page sequentially!
- **Likely Follow-Up:** *Why do Go goroutines or Rust/C# async tasks have tiny stacks compared to OS threads?* Goroutines start with a 2 KB heap-allocated segmented/resizable stack and copy/grow it dynamically, letting a server run 100,000+ goroutines instead of hitting OS thread stack limits.
- **Common Trap:** Thinking the stack grows infinitely until it collides with the heap.
</details>

<details>
<summary>5. [Intermediate] What is the difference between `malloc()` and `calloc()` at the OS/allocator level?</summary>

- **Concise Answer (2–5 sentences):** `malloc(size)` returns uninitialized memory (which may contain leftover data from previously freed chunks in the same process), whereas `calloc(n, size)` guarantees all bytes are **zero-initialized**. Interestingly, for large `calloc()` requests served via `mmap(MAP_ANONYMOUS)`, the kernel already hands out zeroed pages on demand—so `calloc()` doesn't even need to run `memset(0)` in user space!
- **Go Deeper:** `calloc` also checks for integer overflow in `n * size` before allocating.
- **Likely Follow-Up:** *Why does the OS zero out fresh `mmap` pages before giving them to a process?* **Security:** to prevent one process from reading another process's leftover passwords or keys in recycled physical RAM frames.
- **Common Trap:** Thinking `calloc` is always slower than `malloc` + `memset` (for large `mmap` allocations, `calloc` can actually be *faster* because it skips touching untouched pages!).
</details>

<details>
<summary>6. [Basic] What are Use-After-Free (UAF) and Double-Free bugs, and why can't the OS MMU always catch them?</summary>

- **Concise Answer (2–5 sentences):** **Use-After-Free** occurs when a program dereferences a pointer after calling `free()` on it; **Double-Free** occurs when `free()` is called twice on the same pointer, corrupting allocator free lists. Because `free()` usually keeps the chunk inside the process's still-mapped virtual heap page, the MMU sees a valid `RW` page and **does not trap**—making these silent memory-corruption and security vulnerabilities.
- **Go Deeper:** Tools like **AddressSanitizer (ASan)** and Valgrind catch UAF/double-free during testing by poisoning freed shadow memory, while languages like **Rust** prevent them at compile time via ownership/borrowing.
- **Likely Follow-Up:** *How do `jemalloc`/glibc harden against double-free?* By adding magic cookies/key checks in `tcache` entries and pointer mangling (`safe-linking`).
- **Common Trap:** Assuming `free()` unmaps the pointer's page so any UAF immediately segfaults.
</details>

<details>
<summary>7. [Intermediate] Explain how the Linux Kernel Slab (SLUB) allocator differs from the Buddy Allocator.</summary>

- **Concise Answer (2–5 sentences):** The **Buddy Allocator** manages physical RAM at **page granularity** ($2^k$ pages, e.g., 4 KB, 8 KB, 16 KB), which would waste huge amounts of memory if used directly for small 200-byte kernel structs. The **SLUB/Slab Allocator** sits *on top* of the Buddy Allocator, carving pages into caches of fixed-size objects (`task_struct`, `inode`, `sk_buff`), eliminating internal fragmentation and reusing pre-initialized objects in $O(1)$.
- **Go Deeper:** Slab allocators also reduce CPU cache misses by keeping hot kernel objects packed tightly and aligned.
- **Likely Follow-Up:** *Where can you inspect Linux kernel slab usage?* `/proc/slabinfo` or the `slabtop` command.
- **Common Trap:** Confusing user-space `malloc` with the kernel's Buddy + SLUB allocators.
</details>

<details>
<summary>8. [Basic] If a 64-bit Linux process has 1,000 threads each with an 8 MB stack limit, does it immediately use 8 GB of physical RAM?</summary>

- **Concise Answer (2–5 sentences):** No! It reserves $1,000 \times 8\text{ MB} = 8\text{ GB}$ of **virtual address space** (`VSZ`), but thanks to **demand paging**, physical RAM frames (`RSS`) are only allocated for stack pages each thread actually touches—typically just 4 KB–32 KB per thread (~4–32 MB total).
- **Go Deeper:** On 32-bit systems (only 4 GB total VA space), 1,000 × 8 MB stacks would exhaust *virtual* address space immediately (`ENOMEM`), which is why 32-bit apps had to shrink `pthread_attr_setstacksize`.
- **Likely Follow-Up:** *Is there any cost to 1,000 OS threads even if their stacks are mostly untouched?* Yes: kernel `task_struct` + kernel stacks (~16–32 KB pinned RAM per thread) and scheduler/context-switch overhead.
- **Common Trap:** Confusing virtual stack reservation (`8 MB`) with physical RAM consumption.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A 64-bit allocator uses an 8-byte header per allocated chunk and enforces 16-byte alignment (minimum chunk size = 32 bytes). A program allocates **1,000,000** objects of size **20 bytes** each.
1. How many bytes does each chunk actually occupy?
2. How much total heap memory is consumed, and what percentage is allocator/alignment overhead?

<details>
<summary>Solution</summary>

1. Requested `20 B` + `8 B` header = `28 B`. Rounded up to 16-byte alignment $\implies$ **32 bytes per chunk**.
2. Total memory = $1,000,000 \times 32\text{ B} = \mathbf{32\text{ MB}}$ (for only $20\text{ MB}$ of actual user data).
3. Overhead = $12 / 32 = \mathbf{37.5\%}$.

</details>

**Problem 2:** Why does the following C snippet fail, and how do you fix it?
```c
int* make_array(int n) {
    int arr[10];
    return arr;
}
```

<details>
<summary>Solution</summary>

- `arr` is allocated on `make_array`'s **stack frame**, which is popped/invalidated as soon as `make_array` returns (returning a dangling pointer—Undefined Behavior).
- **Fix:** Allocate on the **heap** (`int* arr = malloc(n * sizeof(int)); return arr;`) and have the caller `free(arr)` when done.

</details>

## 14. Further Reading
- Arpaci-Dusseau — *OSTEP*, Free-Space Management: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf
- glibc `malloc` internals: https://sourceware.org/glibc/wiki/MallocInternals
- Linux `brk(2)` man page: https://man7.org/linux/man-pages/man2/brk.2.html
- `jemalloc` documentation: https://jemalloc.net/

---
**Navigation:** [Previous: Copy-on-Write & `mmap`](./10-copy-on-write-and-mmap.md) | [Module Index](./README.md) | Next: —
