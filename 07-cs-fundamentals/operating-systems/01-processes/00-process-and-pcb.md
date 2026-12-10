# Processes & the Process Control Block (PCB)

> **Summary:** A process is an OS abstraction representing an actively executing program with its own isolated virtual address space, file descriptors, and kernel-managed Process Control Block (PCB).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Kernel vs. User Mode & System Calls](../00-foundations/02-kernel-vs-user-mode-and-system-calls.md) |
| **Interview Importance** | Editorial judgement: Core |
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
A **process** is a program *in execution*. Unlike a static executable file on disk (e.g., `/usr/bin/python3`), a process is a dynamic runtime entity consisting of:
- **Virtual Address Space:** Text (machine code), Data (initialized globals), BSS (zero-initialized globals), Heap (dynamic `malloc` growth upward), Memory-Mapped region (`mmap`/shared libraries), and Stack (local variables/call frames growing downward).
- **Execution Context:** Current program counter (`RIP`), stack pointer (`RSP`), and general-purpose CPU registers.
- **OS Resources:** Open file descriptors (`stdin`, `stdout`, sockets), signal handlers, user/group IDs.
- **Process Control Block (PCB):** The kernel's data structure (`task_struct` in Linux) that stores all metadata needed to manage, schedule, and pause/resume that process.

## 2. Why It Exists
If you launch two instances of a text editor simultaneously:
- Both share the exact same **program** binary on disk, yet each must edit a different document, maintain a different cursor position, and never corrupt the other's memory.
- The OS creates two distinct **processes**, giving each its own private virtual address space and its own **PCB** so the scheduler can pause one and resume the other without losing state.

## 3. Intuition & Analogy
Think of a **recipe vs. cooking sessions**:
- A **Program** is a printed recipe sitting on a bookshelf—passive, stateless, and takes no kitchen space while unused.
- A **Process** is a chef actively cooking that recipe at a dedicated kitchen station, with their own mixing bowls (heap/stack), open ingredients (file descriptors), and a bookmark on the current step (program counter).
- The **PCB** is the **kitchen manager's clipboard** tracking which station is cooking, which step they are paused on, and which ingredients they have checked out.

## 4. How It Works
A process's virtual memory layout and its kernel PCB (`task_struct`) work together:

```mermaid
flowchart LR
    subgraph Kernel["Kernel Space (Ring 0)"]
        PCB["PCB / task_struct (PID, State, Registers, Page Table Ptr CR3, FD Table, UID/GID)"]
    end

    subgraph User["Process Virtual Address Space (Ring 3)"]
        direction TB
        Stack["Stack (grows down)"]
        Mmap["Memory-Mapped / Shared Libs"]
        Heap["Heap (grows up)"]
        BSS["BSS (uninitialized globals)"]
        Data["Data (initialized globals)"]
        Text["Text (read-only machine code)"]
    end

    PCB -->|"CR3 points to page tables"| User
```

Key PCB fields:
- **Process Identification:** `PID` (Process ID), `PPID` (Parent PID), `UID`/`GID`.
- **Process State:** `Running`, `Ready`, `Blocked/Sleeping`, `Zombie`, etc.
- **CPU Context:** Saved `RIP`, `RSP`, `RFLAGS`, general-purpose registers when not currently running on a core.
- **Memory Management Info:** Pointer to the process's top-level page table (`CR3` / `mm_struct`).
- **I/O & File Info:** Open file descriptor table (`fd 0, 1, 2, ...`), current working directory.
- **Scheduling Info:** Priority, `nice` value, CPU time consumed (`vruntime` in Linux CFS).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Program** | A passive executable file on disk (e.g., ELF binary on Linux, PE on Windows). |
| **Process** | An active instance of a program in execution with isolated memory and OS resources. |
| **PCB (Process Control Block)** | Kernel-resident struct (`task_struct` on Linux) storing everything the OS needs to track and resume a process. |
| **Text / Code Segment** | Read-only, executable memory region holding compiled machine instructions. |
| **Data & BSS Segments** | Memory regions holding initialized (`Data`) and zero-initialized (`BSS`) static/global variables. |
| **Stack vs. Heap** | Stack stores LIFO function call frames and locals; Heap stores dynamically allocated memory (`malloc`/`new`). |

## 6. Worked Example / Numerical
**Scenario — Sharing Text Segment Across Multiple Processes:**
Suppose `/usr/bin/bash` has:
- Text (shared read-only code + shared `libc`): `4 MiB`
- Private Data + BSS + Heap + Stack per instance: `1.5 MiB`

If `20` users open `bash` simultaneously on a Linux server:
1. **Without code-page sharing:** `20 * (4 + 1.5) = 110 MiB` of physical RAM.
2. **With OS read-only Text sharing:** The kernel maps the *same* `4 MiB` of physical frames into all 20 processes' page tables (marked read-only + executable), while each process gets its own `1.5 MiB` private frames.
   - Total physical RAM = `4 MiB + (20 * 1.5 MiB) = 34 MiB` — saving **`76 MiB` (69%)** while preserving full isolation!

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Strong memory and fault isolation (a crash in Process A cannot corrupt Process B), clean security boundaries (per-process UID/permissions), and independent resource accounting.
- **Disadvantages:** Heavy creation cost (`fork` + page table setup), slower inter-process communication (requires kernel IPC or explicit shared memory), and higher memory footprint per instance compared to threads.

## 8. Comparison Table
| Dimension | Program | Process |
| :--- | :--- | :--- |
| **Nature** | Passive, static file on disk (ELF/PE) | Active, dynamic execution entity in RAM |
| **Lifespan** | Persistent until deleted from disk | Temporary; exists from `fork`/`exec` until `exit`/`wait` |
| **Resources** | Disk blocks only | Virtual address space, CPU state, FDs, PCB |
| **Multiplicity** | One binary file on disk | Many independent processes can run the same binary |
| **Isolation** | N/A | Isolated from all other processes via MMU |

## 9. Real-World Usage
- **Linux `task_struct`:** Defined in `<linux/sched.h>`, it is several kilobytes per task and tracks everything from `pid` and `mm` (memory descriptor) to `files` (open FDs) and `sighand` (signals).
- **Inspection via `/proc`:** Every running process has a directory `/proc/<PID>/` exposing its PCB state (`status`, `maps`, `fd/`, `cmdline`).
- **Process Tools:** `ps aux`, `top`/`htop`, and `pidstat` read `/proc` to display live PCB metrics. See [Linux](../../../04-devops/linux/README.md).

## 10. Common Misconceptions
1. **"A process and a program are the same thing."** — False. A program is a static file on disk; a process is a live instance in memory with a PID, stack, heap, and PCB.
2. **"The PCB lives inside the process's user-space memory."** — False. The PCB lives in **kernel space** (Ring 0). If user code could edit its own PCB, it could change its `UID` to `0` (root) or steal other processes' file descriptors!
3. **"Every process needs its own physical copy of shared libraries like `libc`."** — False. The kernel maps read-only executable pages of shared libraries into multiple processes' virtual address spaces pointing to the same physical RAM frames.

## 11. Quick Revision
- **Program** = static binary on disk; **Process** = active execution with isolated virtual memory + resources.
- **Address Space Layout:** Text (code), Data (init globals), BSS (zeroed globals), Heap (dynamic, grows up), `mmap`, Stack (frames/locals, grows down).
- **PCB (`task_struct` in Linux):** Kernel-space struct holding PID, state, saved registers, page table pointer (`CR3`), open FDs, and scheduling metadata.
- **Isolation:** Each process has its own page tables, so bugs cannot corrupt sibling processes.
- **1-Minute Spoken Interview Answer:** "A process is an active program in execution, whereas a program is just a static binary on disk. The OS gives each process its own isolated virtual address space—containing text, data, BSS, heap, and stack segments—along with open file descriptors and security credentials. To manage and schedule processes, the kernel maintains a Process Control Block, or `task_struct` in Linux, in protected kernel memory. The PCB stores the PID, process state, saved CPU registers when paused, the page-table pointer, and scheduling metadata, allowing the OS to cleanly suspend and resume processes without losing state."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between a Program and a Process?</summary>

- **Concise Answer (2–5 sentences):** A **program** is a passive, static file stored on disk containing compiled instructions and static data. A **process** is an active instance of that program in execution, possessing a virtual address space, CPU register state, open file descriptors, and a kernel-managed PCB. Multiple processes can run the same program concurrently without interfering with each other.
- **Go Deeper:** On Linux, a program is typically an ELF file; when executed, the kernel loads its segments into a process's address space.
- **Likely Follow-Up:** What happens to a process's memory when it exits? *Answer:* The kernel frees its virtual memory mappings, physical pages, and open file descriptors, leaving only a tiny PCB entry until the parent reaps its exit status.
- **Common Trap:** Saying "a process is just code in RAM"—missing the stack, heap, file descriptors, and PCB state.
</details>

<details>
<summary>2. [Basic] What is a Process Control Block (PCB), and what does it contain?</summary>

- **Concise Answer (2–5 sentences):** The PCB is a kernel data structure (`task_struct` in Linux) that represents a process inside the OS. It stores the process's ID (`PID`/`PPID`), current state (`Ready`, `Running`, `Blocked`), saved CPU registers (`RIP`, `RSP`, general registers), memory management pointers (page table base `CR3`), open file descriptor table, and scheduling/accounting info.
- **Go Deeper:** Without the PCB, the scheduler could not resume a preempted process from the exact instruction and register values where it left off.
- **Likely Follow-Up:** Where is the PCB stored? *Answer:* Strictly in protected kernel memory (Ring 0), never in user space.
- **Common Trap:** Forgetting that the PCB holds the page-table pointer and open file descriptors, not just CPU registers.
</details>

<details>
<summary>3. [Basic] Describe the memory layout of a typical process.</summary>

- **Concise Answer (2–5 sentences):** From low to high virtual addresses: **Text** (read-only machine code), **Data** (initialized global/static variables), **BSS** (zero-initialized globals), **Heap** (dynamically allocated memory growing upward), **Memory-Mapped Region** (shared libraries and `mmap`), and **Stack** (function call frames and local variables growing downward).
- **Go Deeper:** Leaving a large unmapped virtual gap between the upward-growing heap and downward-growing stack prevents them from colliding; a stack overflow hits an unmapped guard page and triggers `SIGSEGV`.
- **Likely Follow-Up:** Why are `Data` and `BSS` separate segments in the executable file on disk? *Answer:* `BSS` variables are all zero, so the binary only records their total size rather than wasting disk space storing megabytes of zeros.
- **Common Trap:** Confusing stack growth direction (downward toward lower addresses on x86) with heap growth (upward).
</details>

<details>
<summary>4. [Intermediate] Why is the PCB kept in kernel space rather than user space?</summary>

- **Concise Answer (2–5 sentences):** The PCB holds security-critical fields like user/group IDs (`UID`/`GID`), resource limits, page-table pointers, and file descriptor tables. If a process could access its own PCB in user space, it could escalate its privileges to root, bypass memory isolation, or hijack arbitrary files.
- **Go Deeper:** User space can *inspect* safe parts of its PCB indirectly via syscalls (`getpid`, `getuid`) or `/proc/self/`, which the kernel renders on demand.
- **Likely Follow-Up:** How does a debugger like `gdb` inspect or modify another process's registers? *Answer:* Via the `ptrace()` syscall, where the kernel checks permissions and safely reads/writes the target's saved PCB state on the debugger's behalf.
- **Common Trap:** Saying it's in kernel space "only so it doesn't get swapped out."
</details>

<details>
<summary>5. [Intermediate] If 10 processes run the same binary, do they duplicate the Text segment in physical RAM?</summary>

- **Concise Answer (2–5 sentences):** No. Because the Text segment is read-only and immutable, the OS maps the same physical memory frames into all 10 processes' virtual address spaces. Each process only gets private physical frames for writable segments like Data, BSS, Heap, and Stack (often allocated lazily via Copy-on-Write).
- **Go Deeper:** This also applies to shared libraries (`libc.so`), dramatically reducing RAM usage across the system.
- **Likely Follow-Up:** What if a debugger sets a software breakpoint (`int3`) in one process's Text segment? *Answer:* The kernel uses Copy-on-Write (`ptrace` write) to duplicate just that 4 KiB page for the debugged process so the other 9 processes don't hit the breakpoint.
- **Common Trap:** Claiming process isolation means zero physical RAM sharing.
</details>

<details>
<summary>6. [Intermediate] How does Linux represent processes vs. threads inside `task_struct`?</summary>

- **Concise Answer (2–5 sentences):** In Linux, both processes and threads are represented as `task_struct` objects created via `clone()`. A single-threaded process has its own `mm_struct` (address space) and `files_struct` (FDs); threads in the same process are simply `task_struct`s that share the same `mm_struct` and `files_struct` while keeping their own kernel stack, registers, and `PID` (called `TID` in user space, sharing a `TGID`).
- **Go Deeper:** What user space calls `PID` (`getpid()`) is actually the **Thread Group ID (`TGID`)** in the kernel, while `gettid()` returns the individual `task_struct->pid`.
- **Likely Follow-Up:** Does that mean Linux schedules threads and processes with the exact same scheduler? *Answer:* Yes—CFS schedules `task_struct`s uniformly.
- **Common Trap:** Thinking Linux has a separate "Thread Control Block" completely unrelated to `task_struct`.
</details>

<details>
<summary>7. [Advanced] What is the difference between a process's `Real UID`, `Effective UID`, and `Saved Set-UID` in its PCB?</summary>

- **Concise Answer (2–5 sentences):** **Real UID** identifies who actually started the process. **Effective UID (EUID)** is what the kernel checks for permission decisions (e.g., opening `/etc/shadow`). **Saved Set-UID** stores the previous EUID so a privileged `setuid` binary (like `sudo` or `passwd`) can temporarily drop privileges and later restore them if needed.
- **Go Deeper:** When a user runs `/usr/bin/passwd` (owned by root with the `setuid` bit), Real UID stays the user's UID, while Effective UID becomes `0` (root) so it can update `/etc/shadow`.
- **Likely Follow-Up:** Why should a `setuid` program drop its EUID as soon as it finishes the privileged step? *Answer:* Principle of least privilege—if a bug occurs later, the attacker doesn't get root permissions.
- **Common Trap:** Assuming a process only has one single UID field.
</details>

<details>
<summary>8. [Advanced] Why does `ps` sometimes show a huge `VSZ` (Virtual Size) for a process while `RSS` (Resident Set Size) is tiny?</summary>

- **Concise Answer (2–5 sentences):** `VSZ` counts the total virtual address space reserved by the process (mapped libraries, `malloc` arenas, `mmap` files), whereas `RSS` counts only the physical RAM frames currently mapped and resident. Because OSes use **demand paging** (allocating physical frames only when pages are actually touched), a process can reserve gigabytes of `VSZ` while consuming only megabytes of `RSS`.
- **Go Deeper:** Furthermore, `RSS` includes shared library pages counted in every process using them; `PSS` (Proportional Set Size) divides shared pages by the number of sharing processes for accurate memory accounting.
- **Likely Follow-Up:** Which metric (`VSZ` or `RSS`) triggers the Linux OOM killer? *Answer:* Physical memory pressure (`RSS` + swap/commit), not unused `VSZ` reservations (unless `vm.overcommit_memory=2`).
- **Common Trap:** Panicking because a Java/Go process shows `10 GB` of `VSZ` on an `8 GB` machine.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** In a C program, where in the process address space are each of the following stored? (a) A local variable `int x = 5;` inside `main()`, (b) A global `int g_count = 0;`, (c) A global `int g_rate = 42;`, (d) Memory returned by `malloc(1024)`, (e) Compiled instructions of `main()`.
   - **Solution:** (a) Stack, (b) BSS (zero-initialized global), (c) Data (non-zero initialized global), (d) Heap, (e) Text.
2. **Problem:** Why can't a process's Stack and Heap collide silently? What happens if a recursive function never terminates?
   - **Solution:** The kernel places unmapped **guard pages** below the stack (and tracks `RLIMIT_STACK`, e.g., `8 MiB` on Linux). Infinite recursion hits the unmapped guard region, raising a page fault that the kernel cannot legally resolve, delivering `SIGSEGV` (Segmentation Fault) to terminate the process.

## 14. Further Reading
- [OSTEP — The Abstraction: The Process](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf)
- [Linux Kernel `task_struct` Source Reference](https://elixir.bootlin.com/linux/latest/source/include/linux/sched.h)
- [Linux Man-Page: `proc(5)`](https://man7.org/linux/man-pages/man5/proc.5.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Process States & Context Switching](./01-process-states-and-context-switch.md)
