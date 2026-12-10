# Segmentation

> **Summary:** Segmentation divides a process's logical address space into variable-sized, semantically meaningful segments (code, stack, heap, data) using a Segment Table of `(Base, Limit)` pairs.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [TLB & Effective Access Time](./04-tlb-and-effective-access-time.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 15–20 min |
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
**Segmentation** is a memory management scheme that supports the programmer's logical view of memory by partitioning a process into **variable-sized logical segments**—such as `Code` (text), `Global Data`, `Heap`, `Stack`, and shared libraries. A logical address consists of a 2-tuple: **`<segment-number (s), offset (d)>`**, which the MMU translates via a per-process **Segment Table** containing `(Base, Limit, Permissions)` for each segment.

## 2. Why It Exists
Pure paging slices a program into blind, fixed 4 KB chunks without knowing where code ends and stack begins, and a flat 1D address space makes growing two regions (stack and heap) or sharing a logical module awkward without sparse gaps. Segmentation gives each logical unit its own bounds, independent growth, and semantic protection (`Code = R-X`, `Stack = RW-`).

## 3. Intuition & Analogy
Think of a textbook divided into **chapters** of varying lengths (Chapter 1 is 12 pages, Chapter 2 is 45 pages, Chapter 3 is 8 pages):
- **Paging** is like ripping the book into uniform 4-page packets regardless of chapter boundaries.
- **Segmentation** keeps each chapter intact as a logical unit, and the **Segment Table** is the Table of Contents: *"Chapter 2 starts at physical page 120 and is 45 pages long."* If someone asks for Chapter 2, Page 50, the limit check (`50 >= 45`) immediately catches the out-of-bounds access.

## 4. How It Works

```mermaid
flowchart LR
    LA["Logical Address:<br/>&lt; Segment s | Offset d &gt;"] --> ST["Segment Table[s]<br/>(Base, Limit, Perm)"]
    ST --> CHK{"d < Limit<br/>& Perm OK?"}
    CHK -- "No" --> TRAP["Trap to OS:<br/>Segmentation Fault"]
    CHK -- "Yes" --> ADD["Physical Address =<br/>Base + d"]
    ADD --> RAM["Physical RAM (or Linear Address if Paged)"]
```

1. The CPU supplies `<s, d>`.
2. The MMU indexes `SegmentTable[s]` to fetch `(Base, Limit, R/W/X)`.
3. It checks **`0 <= d < Limit`** and verifies permissions. If violated, the hardware raises a **Segmentation Fault** (`SIGSEGV`).
4. Otherwise, it computes **`Physical Address = Base + d`**.

**Segmented Paging (e.g., 32-bit x86):**
Because pure segmentation places variable-sized segments contiguously in RAM, it suffers from **external fragmentation**. Combining **Segmentation + Paging** translates `<s, d>` into a **linear virtual address** (`Base + d`), which is then paged into 4 KB physical frames—getting both logical protection and zero external fragmentation.

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Segment** | Variable-sized logical region of a program (code, stack, heap, data). |
| **Segment Table** | Per-process table mapping segment number `s` to `(Base, Limit, Permissions)`. |
| **Segment Selector** | Register/identifier (`CS`, `DS`, `SS`, `FS`, `GS` on x86) holding the segment index. |
| **Segmentation Fault (`SIGSEGV`)** | Trap raised when offset `d >= Limit`, segment is invalid, or permissions are violated. |
| **Segmented Paging** | Two-step translation: Segmentation produces a linear address, which Paging maps to physical frames. |

## 6. Worked Example / Numerical
Consider the following **Segment Table**:

| Segment | Base | Limit (Size) | Permissions |
| :---: | :---: | :---: | :---: |
| `0` (Code) | `1200` | `400` | `R-X` |
| `1` (Data) | `4300` | `1000` | `RW-` |
| `2` (Stack) | `8000` | `500` | `RW-` |

Translate these logical addresses `<s, d>`:
1. **`<0, 250>`:** `250 < 400` (valid) $\implies$ Physical = `1200 + 250 = 1450`.
2. **`<1, 1000>`:** `1000 < 1000` is **False** (valid offsets are `0..999`) $\implies$ **Trap: Segmentation Fault!**
3. **`<2, 499>`:** `499 < 500` (valid) $\implies$ Physical = `8000 + 499 = 8499`.
4. **Write to `<0, 100>`:** `100 < 400`, but Segment `0` is `R-X` (read/execute only) $\implies$ **Trap: Protection Fault (`SIGSEGV`)!**

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:**
  - Matches programmer's logical view; clean separation of Code, Data, Heap, Stack.
  - Supports **variable-sized** segments that can grow independently (e.g., stack/heap) without relocating other segments.
  - Easy sharing of whole logical modules (e.g., sharing Segment `0` code across processes).
- **Disadvantages / Trade-Offs:**
  - Pure segmentation suffers from **external fragmentation** (variable-size segments in physical RAM).
  - Requires extra `Base + d` hardware addition and segment-register management.

## 8. Comparison Table

| Feature | Paging | Pure Segmentation |
| :--- | :--- | :--- |
| **Block Size** | Fixed (e.g., 4 KB) | Variable (matches logical unit) |
| **Visible to Programmer?** | No (transparent) | Yes (logical segments) |
| **External Fragmentation** | **None** | **Yes** |
| **Internal Fragmentation** | **Yes** (last page) | **None** |
| **Address Format** | Single 1D integer (`VPN \| Offset`) | 2D `<Segment, Offset>` |
| **Modern Usage** | **Dominant** (x86-64, ARM64) | Mostly deprecated in 64-bit flat mode (except `FS`/`GS` TLS) |

## 9. Real-World Usage
- **32-bit x86:** Used Segmented Paging (`GDT`/`LDT` segment descriptors + 2-level page tables), though Linux/Windows set all segments (`CS`, `DS`, `SS`) to `Base = 0, Limit = 4 GB` (**Flat Memory Model**) to effectively bypass segmentation and rely on paging.
- **64-bit x86-64:** Hardware segmentation is largely disabled in 64-bit long mode (`CS`/`DS`/`ES`/`SS` bases forced to `0`), **except `FS` and `GS`**, which Linux and Windows still use as fast per-thread base pointers for **Thread-Local Storage (TLS)** (`%fs:0x28` for stack canaries!) and per-CPU kernel data (`%gs`).
- **Linux `SIGSEGV`:** Even though modern OSes use paging rather than hardware segments, the name **"Segmentation Fault"** (`SIGSEGV`) survived as the standard term for any invalid memory/permission access.

## 10. Common Misconceptions
- **Misconception:** *"A Segmentation Fault (`SIGSEGV`) means hardware segmentation is active."*
  - **Correction:** On modern 64-bit Linux/Windows, `SIGSEGV` is triggered by **page-table** faults (unmapped virtual page or R/W/X permission violation); the name is historical.
- **Misconception:** *"Segmentation has internal fragmentation."*
  - **Correction:** Pure segmentation allocates the exact requested `Limit` size, so it has **zero internal fragmentation**—its problem is **external fragmentation**.

## 11. Quick Revision
- **Segmentation** uses variable-sized logical segments (`<s, d>`) mapped via a Segment Table `(Base, Limit)`.
- Check `0 <= d < Limit` first; if valid, `Physical = Base + d`; else trap.
- Pure segmentation has **external fragmentation**, **zero internal fragmentation**.
- **Segmented paging** combines both (used on 32-bit x86), while **64-bit OSes** use a **flat paged model** (keeping `FS`/`GS` only for TLS / per-CPU state).
- **1-Minute Spoken Interview Answer:** *"Segmentation divides a process's address space into variable-sized logical regions like code, data, heap, and stack, translating a two-part address—segment number and offset—via a Segment Table of Base and Limit pairs. If the offset is less than Limit and permissions match, the physical address is Base plus offset; otherwise it traps with a segmentation fault. Because segments are variable-sized, pure segmentation suffers from external fragmentation, which is why modern 64-bit OSes use a flat paged memory model instead—only keeping x86's FS and GS segment registers for fast Thread-Local Storage and per-CPU kernel pointers."*

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare Paging and Segmentation across block size, fragmentation, and programmer visibility.</summary>

- **Concise Answer (2–5 sentences):** Paging divides memory into fixed-size blocks (e.g., 4 KB) transparently to the programmer, eliminating external fragmentation at the cost of internal fragmentation in the last page. Segmentation divides memory into variable-sized logical units (code, stack, heap) visible to the compiler/OS, eliminating internal fragmentation at the cost of external fragmentation.
- **Go Deeper:** Modern OSes prefer paging because external fragmentation is harder to manage than tiny 2 KB average internal fragmentation, and paging maps cleanly onto fixed-size disk blocks/swap.
- **Likely Follow-Up:** *Can you combine paging and segmentation?* Yes—32-bit x86 supported segmented paging, where segmentation outputs a linear address that is then paged.
- **Common Trap:** Mixing up which one has internal vs. external fragmentation.
</details>

<details>
<summary>2. [Basic] Why is an invalid memory access on Linux still called a "Segmentation Fault" (`SIGSEGV`) if Linux uses paging?</summary>

- **Concise Answer (2–5 sentences):** The term originated in early Unix/hardware systems (like Multics and PDP-11/x86) that used hardware segmentation to isolate memory regions. When POSIX standardized signals, `SIGSEGV` ("Segmentation Violation") became the universal signal for any invalid virtual memory reference or permission violation, even when enforced by page tables.
- **Go Deeper:** On Linux, the kernel's `vm_area_struct` (VMA) tree tracks valid virtual memory regions (which conceptually act like software segments: text, data, heap, mmap, stack) backed by hardware page tables.
- **Likely Follow-Up:** *What is `SIGBUS` vs. `SIGSEGV`?* `SIGSEGV` is an invalid virtual address or permission error; `SIGBUS` typically indicates a physical bus/alignment error or accessing beyond the end of an `mmap`'d file.
- **Common Trap:** Thinking Linux actively uses 16-bit/32-bit hardware segments for every `malloc` or stack frame on x86-64.
</details>

<details>
<summary>3. [Intermediate] How does x86-64 use segmentation today if 64-bit mode uses a flat address space?</summary>

- **Concise Answer (2–5 sentences):** In 64-bit long mode, x86-64 forces `CS`, `DS`, `ES`, and `SS` base addresses to `0` (flat model), but preserves non-zero base addresses for the **`FS` and `GS`** segment registers. Linux uses `FS` to point to each thread's **Thread-Local Storage (TLS)** (and stack canary) in user space, and `GS` to point to per-CPU kernel structures in kernel space.
- **Go Deeper:** Using `%fs:offset` lets a thread read its own `errno` or stack canary in a single instruction without computing a thread-ID lookup.
- **Likely Follow-Up:** *What instruction/MSR sets `FS`/`GS` bases on x86-64?* `arch_prctl(ARCH_SET_FS)` (writing `MSR_FS_BASE`), or the `WRFSBASE` instruction on newer CPUs.
- **Common Trap:** Claiming segmentation is 100% dead and unused in x86-64.
</details>

<details>
<summary>4. [Intermediate] Why is sharing code or data easier in pure segmentation than in pure flat paging?</summary>

- **Concise Answer (2–5 sentences):** In segmentation, an entire logical module (e.g., a 100 KB shared library) is a single Segment Table entry `(Base, Limit, R-X)`. Two processes simply point one Segment Table entry each to the same `(Base, Limit)`. In paging, sharing that 100 KB library requires copying/sharing 25 separate PTEs across both processes' page tables.
- **Go Deeper:** However, in practice, page-table sharing is easy for the OS kernel to manage via shared `mmap` VMAs, and avoids external fragmentation.
- **Likely Follow-Up:** *What happens if a shared segment contains absolute internal pointers?* Both processes must either map it at the same segment number/base or use position-independent offsets.
- **Common Trap:** Forgetting that segmented sharing works at whole-module granularity.
</details>

<details>
<summary>5. [Basic] What happens during segment translation if `d == Limit`?</summary>

- **Concise Answer (2–5 sentences):** It triggers a **Segmentation Fault** trap. Because byte offsets are zero-indexed (`0` to `Limit - 1`), an offset equal to `Limit` is 1 byte past the end of the segment, so the MMU enforces `d < Limit` strictly.
- **Go Deeper:** Note that on x86 hardware, a segment's `Limit` field is actually `size - 1` (so the hardware checks `d <= Limit_field`), whereas OS textbooks define `Limit` as the segment *size* (checking `d < Limit`). Always state which convention you are using!
- **Likely Follow-Up:** *What if a stack segment grows downward?* Some architectures include an "expand-down" bit where valid offsets are `> Limit` instead of `< Limit`.
- **Common Trap:** Off-by-one error (`d <= Limit` when `Limit` is the segment size).
</details>

<details>
<summary>6. [Intermediate] How does Segmented Paging work, and what problem does it solve?</summary>

- **Concise Answer (2–5 sentences):** Segmented paging applies segmentation first (`<s, d> -> linear address = Base + d`) and then feeds that linear address into a standard page table (`VPN -> PFN`) to produce the physical address. It solves pure segmentation's external fragmentation problem by allowing each variable-sized segment to be backed by scattered 4 KB physical frames.
- **Go Deeper:** The downside is higher translation overhead (segment lookup + multilevel page walk), which is why 64-bit architectures dropped segmentation in favor of pure paging.
- **Likely Follow-Up:** *Where was segmented paging famously used?* Intel 80386 / 32-bit x86 (IA-32) and the classic Multics OS.
- **Common Trap:** Reversing the order (it is segmentation *then* paging, never paging *then* segmentation).
</details>

<details>
<summary>7. [Basic] Why does pure segmentation have zero internal fragmentation?</summary>

- **Concise Answer (2–5 sentences):** Because each segment's `Limit` is set to the exact byte size of the logical region requested by the program (e.g., 1,347 bytes), so no unused padding is allocated inside the segment.
- **Go Deeper:** However, as segments of varying sizes are allocated and freed in physical RAM, gaps of unusable sizes accumulate *between* segments—creating external fragmentation.
- **Likely Follow-Up:** *Why do we accept internal fragmentation in paging instead?* Because internal fragmentation is bounded ($\le \text{Page Size} - 1$ per region, ~2 KB average) and never requires expensive memory compaction.
- **Common Trap:** Saying segmentation has internal fragmentation.
</details>

<details>
<summary>8. [Intermediate] If a system has 16-bit segment numbers and 16-bit offsets, what is the maximum segment size and maximum number of segments per process?</summary>

- **Concise Answer (2–5 sentences):** With a 16-bit segment number, a process can have at most $2^{16} = 65,536$ segments. With a 16-bit offset, each segment can be at most $2^{16} = 65,536\text{ bytes} = 64\text{ KB}$, giving a maximum logical address space of $2^{32} = 4\text{ GB}$.
- **Go Deeper:** This exact 16-bit offset limit (`64 KB` segments) was the infamous constraint of 16-bit x86 (`8086`/`80286`) real mode!
- **Likely Follow-Up:** *Does every process actually allocate all 65,536 segments?* No, the Segment Table Length Register (STLR) tracks how many segments are actually in use.
- **Common Trap:** Confusing maximum segment *count* with maximum segment *size*.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given Segment Table: `0: (Base=219, Limit=600)`, `1: (Base=2300, Limit=14)`, `2: (Base=90, Limit=100)`, `3: (Base=1327, Limit=580)`, `4: (Base=1952, Limit=96)`. Translate:
1. `<0, 430>`
2. `<1, 10>`
3. `<2, 500>`
4. `<3, 400>`
5. `<4, 96>`

<details>
<summary>Solution</summary>

1. `<0, 430>`: `430 < 600` $\implies 219 + 430 = \mathbf{649}$.
2. `<1, 10>`: `10 < 14` $\implies 2300 + 10 = \mathbf{2310}$.
3. `<2, 500>`: `500 >= 100` $\implies$ **Trap (Illegal Address / Segmentation Fault)**.
4. `<3, 400>`: `400 < 580` $\implies 1327 + 400 = \mathbf{1727}$.
5. `<4, 96>`: `96 >= 96` $\implies$ **Trap (Illegal Address / Segmentation Fault)**.

</details>

## 14. Further Reading
- Silberschatz, Galvin, Gagne — *Operating System Concepts* (Section: Segmentation)
- Arpaci-Dusseau — *OSTEP*, Segmentation: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-segmentation.pdf

---
**Navigation:** [Previous: TLB & Effective Access Time](./04-tlb-and-effective-access-time.md) | [Module Index](./README.md) | [Next: Virtual Memory & Demand Paging](./06-virtual-memory-and-demand-paging.md)
