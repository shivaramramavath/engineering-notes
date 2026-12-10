# Kernel vs. User Mode & System Calls

> **Summary:** Dual-mode execution separates unprivileged user programs from the privileged OS kernel, using hardware-enforced system calls as the only controlled bridge for accessing protected hardware and OS services.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [What Is an OS?](./00-what-is-an-os.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
Modern CPUs enforce **dual-mode operation** via a hardware privilege bit (or ring level):
- **User Mode (Ring 3 on x86, EL0 on ARM64):** Unprivileged execution mode for applications. Programs can only access their own virtual address space and cannot execute privileged CPU instructions (e.g., halting the CPU, modifying page tables, or directly programming I/O devices).
- **Kernel Mode (Ring 0 on x86, EL1 on ARM64):** Privileged execution mode for the OS kernel. The CPU allows full access to all instructions, physical memory, and hardware registers.
- **System Call (Syscall):** A programmatic interface—implemented via a special trap/syscall instruction—that lets user-mode code safely request a kernel-mode service (e.g., `read`, `write`, `fork`, `mmap`).

## 2. Why It Exists
Without hardware-enforced privilege separation:
- Any user program could execute `HLT` (halt CPU), disable interrupts (`CLI`), or overwrite the kernel's page tables.
- A single null-pointer bug or malicious script could read passwords from another user's process or wipe raw disk blocks.
Dual-mode operation guarantees **containment**: crashes in user mode kill only that process, while the kernel remains intact.

## 3. Intuition & Analogy
Think of a **bank vault and teller window**:
- **User Mode** is the bank lobby: customers can write checks and fill out deposit slips, but they cannot walk into the vault or edit the bank's master ledger.
- **Kernel Mode** is inside the vault: tellers have keys to the cash drawers and master ledger.
- A **System Call** is passing a standardized request slip through the teller window: the teller validates your ID and account balance (argument validation), performs the transfer in the vault (kernel execution), and hands back a receipt (return value).

## 4. How It Works
When a C program calls `read(fd, buf, count)`, it actually calls a thin **libc wrapper**, which places the syscall number and arguments into CPU registers and executes a trap instruction (`syscall` on x86-64, `svc` on ARM64).

```mermaid
sequenceDiagram
    participant App as "User App (Ring 3)"
    participant Libc as "glibc Wrapper (Ring 3)"
    participant CPU as "CPU Hardware Trap"
    participant Kernel as "OS Kernel (Ring 0)"

    App->>Libc: "read(fd, buf, 1024)"
    Libc->>CPU: "Load syscall #0 into RAX, args in RDI/RSI/RDX; execute SYSCALL"
    CPU->>Kernel: "Switch to Ring 0, save RIP/RSP, jump to syscall handler"
    Kernel->>Kernel: "Validate fd & user pointer buf, read data into kernel/user buf"
    Kernel->>CPU: "Execute SYSRET (restore Ring 3 & user RIP/RSP)"
    CPU->>Libc: "Return bytes read in RAX"
    Libc->>App: "Return value (or -1 & set errno)"
```

Step-by-step:
1. **Wrapper Setup:** `libc` puts the syscall number (`SYS_read`) in `RAX` and arguments in registers (`RDI`, `RSI`, `RDX`).
2. **Mode Switch:** `syscall` instruction atomically switches the CPU to Ring 0, saves the user instruction pointer (`RIP`) and flags, switches to the kernel stack, and jumps to the kernel's syscall entry point (`LSTAR` MSR on x86-64).
3. **Dispatch & Validation:** The kernel indexes the **System Call Table** (`sys_call_table[RAX]`), verifies that `fd` is valid and `buf` points to writable user memory (preventing kernel memory corruption).
4. **Execution & Return:** The kernel performs the I/O, places the result in `RAX`, and executes `sysret` to drop back to Ring 3.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Mode Bit / Privilege Ring** | Hardware state (e.g., x86 Rings 0–3, ARM EL0–EL3) dictating which instructions and memory regions are permitted. |
| **Privileged Instruction** | CPU instruction (e.g., `LGDT`, `MOV CR3`, `HLT`, `IN`/`OUT`) that faults if executed in user mode. |
| **System Call Table** | Kernel array mapping integer syscall numbers to their corresponding C handler functions. |
| **vDSO (virtual Dynamic Shared Object)** | A small kernel-mapped read-only page in user space that accelerates read-only syscalls (like `gettimeofday`) without a Ring 0 trap. |
| **Trap / `syscall` Instruction** | Synchronous hardware instruction that transitions the CPU from user mode to kernel mode. |
| **`errno`** | Thread-local integer in `libc` set when a syscall returns a negative error code. |

## 6. Worked Example / Numerical
**Scenario — Cost of Syscall Overhead in a Loop:**
Suppose a program writes `4 MiB` (`4,194,304` bytes) to a file:
- **Case A (Unbuffered 1-byte `write()` syscalls):**
  - Number of syscalls = `4,194,304`.
  - If each syscall mode switch + kernel entry/exit takes `~200 ns` (`0.2 µs`):
  - Pure mode-switch overhead = `4,194,304 * 0.2 µs = 838,860.8 µs ≈ 0.84 seconds` wasted *just* crossing Ring 3 <-> Ring 0!
- **Case B (Buffered `4 KiB` writes via `stdio` / `fwrite`):**
  - Number of syscalls = `4,194,304 / 4,096 = 1,024`.
  - Pure mode-switch overhead = `1,024 * 0.2 µs = 204.8 µs ≈ 0.0002 seconds`.
- **Result:** Buffering in user space reduces syscall overhead by **4,096x**!

## 7. Advantages, Disadvantages & Trade-Offs
- **Advantages:** Strong isolation, security validation at a single choke point, hardware abstraction.
- **Disadvantages:**
  - **Mode-switch latency:** Saving registers, switching stacks, and flushing/isolating speculative state (e.g., Meltdown mitigations like KPTI) costs hundreds of nanoseconds per syscall.
  - **Cache pollution:** Kernel code and data can evict hot user-space L1/L2 cache lines.
- **Trade-Off:** Modern kernels minimize transitions via **batching** (`readv`/`writev`, `io_uring`) or **vDSO** (avoiding traps entirely for clock reads).

## 8. Comparison Table
| Feature | Regular Function Call (`strlen`) | Library Call (`printf`) | System Call (`write`) |
| :--- | :--- | :--- | :--- |
| **Privilege Mode** | User Mode (Ring 3) | User Mode (starts in Ring 3) | Transitions Ring 3 -> Ring 0 -> Ring 3 |
| **Hardware Access** | None | Only if it invokes a syscall | Full (via kernel) |
| **Overhead** | Few nanoseconds (call/ret) | Nanoseconds + possible syscall | Hundreds of nanoseconds |
| **Stack Used** | User stack | User stack | User stack -> Kernel stack -> User stack |
| **Failure Impact** | Bug can crash the process | Bug can crash the process | Kernel validates args; returns error (`-1`) |

## 9. Real-World Usage
- **Linux Syscall Categories:**
  - Process control: `fork`, `execve`, `wait4`, `exit`
  - File I/O: `openat`, `read`, `write`, `close`, `stat`
  - Memory: `brk`, `mmap`, `munmap`
  - IPC/Networking: `pipe`, `socket`, `connect`, `epoll_wait`
- **Observability:** Tools like `strace` on Linux trace every syscall a process makes (`strace -c ls` summarizes syscall counts and times).
- **High-Performance I/O:** Linux `io_uring` uses shared ring buffers between user and kernel space so apps can submit thousands of I/O requests with zero or minimal syscalls.
- See [Linux](../../../04-devops/linux/README.md) for `strace` and process tools.

## 10. Common Misconceptions
1. **"`printf()` and `malloc()` are system calls."** — False. They are **user-space C library (`libc`) functions**. `printf()` buffers output in user space and eventually calls `write()`. `malloc()` manages a user-space heap and only calls `brk()` or `mmap()` when it needs more pages from the kernel.
2. **"A syscall is a full process context switch."** — False. A syscall (mode switch) stays within the **same process/thread**—it does not change the CR3 page table base (unless KPTI is active) or pick a new process to run, though the kernel *may* choose to reschedule if the syscall blocks.
3. **"x86 uses all 4 rings (0, 1, 2, 3) in modern OSes."** — False. Linux and Windows use only **Ring 0 (Kernel)** and **Ring 3 (User)** for portability across architectures (like ARM/RISC-V) that only have two main privilege levels.

## 11. Quick Revision
- **User Mode (Ring 3):** Restricted instructions, isolated virtual memory.
- **Kernel Mode (Ring 0):** Unrestricted hardware access.
- **System Call:** Controlled trap (`syscall`/`svc`) from user mode to kernel mode.
- **Validation:** Kernel must always validate user-supplied pointers and permissions before acting.
- **Mode Switch != Context Switch:** Mode switch changes privilege level within the same thread; context switch swaps which thread/process owns the CPU.
- **Optimization:** User-space buffering, `vDSO`, and `io_uring` reduce expensive Ring 3 <-> Ring 0 crossings.
- **1-Minute Spoken Interview Answer:** "Modern CPUs enforce dual-mode execution: unprivileged user mode for applications and privileged kernel mode for the OS. User programs cannot directly execute hardware instructions or access other processes' memory. When an app needs a privileged service like reading a file or allocating memory, it calls a library wrapper that triggers a hardware trap—a system call—switching the CPU to kernel mode, validating arguments, executing the kernel handler, and returning to user mode. Importantly, a syscall is a mode switch within the same thread, which is much cheaper than a full context switch, though batching and vDSO are still used to minimize the hundreds of nanoseconds of trap overhead."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Kernel Mode and User Mode?</summary>

- **Concise Answer (2–5 sentences):** Kernel Mode (Ring 0) grants the CPU unrestricted access to all hardware, physical memory, and privileged instructions. User Mode (Ring 3) restricts a program to its own virtual address space and non-privileged instructions. If a user-mode program attempts a privileged operation, the CPU raises a hardware fault and the kernel terminates it.
- **Go Deeper:** The CPU tracks the current privilege level in a hardware register (e.g., CPL bits in the `CS` register on x86).
- **Likely Follow-Up:** How does the CPU switch from User Mode to Kernel Mode? *Answer:* Only via controlled hardware events: system calls (traps), hardware interrupts, or CPU exceptions.
- **Common Trap:** Thinking User Mode is enforced by software checks in the compiler rather than by CPU hardware.
</details>

<details>
<summary>2. [Basic] Is `malloc()` a system call? Explain what happens when you call it.</summary>

- **Concise Answer (2–5 sentences):** No, `malloc()` is a user-space library function in `libc`, not a system call. It maintains a pool of free memory blocks in user space; only when that pool runs low does `malloc()` invoke actual system calls like `brk()`/`sbrk()` or `mmap()` to request more virtual pages from the kernel.
- **Go Deeper:** For small allocations, `malloc` carves chunks from existing heap arenas with zero syscalls; for large allocations (e.g., >= 128 KiB in glibc), it often calls `mmap()` directly.
- **Likely Follow-Up:** Why doesn't `malloc()` call `mmap()` for every 16-byte allocation? *Answer:* Page granularity is 4 KiB (wasting memory) and syscall overhead on every small allocation would destroy performance.
- **Common Trap:** Listing `malloc` or `printf` as system calls.
</details>

<details>
<summary>3. [Basic] Walk through what happens during a `read()` system call.</summary>

- **Concise Answer (2–5 sentences):** The program calls `libc`'s `read()` wrapper, which places the syscall number and arguments into registers and executes `syscall`. The CPU switches to Ring 0, saves user state, and jumps to the kernel's syscall handler. The kernel validates the file descriptor and buffer pointer, fetches the data (from page cache or disk), copies it to the user buffer, and executes `sysret` to return to Ring 3.
- **Go Deeper:** Notice the kernel switches to a per-thread **kernel stack** upon entering Ring 0 so user-space stack corruption cannot compromise kernel execution.
- **Likely Follow-Up:** Why must the kernel validate the user buffer pointer? *Answer:* Otherwise a malicious user could pass a kernel address to `read()`, tricking the kernel into overwriting its own memory.
- **Common Trap:** Forgetting pointer/argument validation or thinking user and kernel share the same stack pointer.
</details>

<details>
<summary>4. [Intermediate] What is the difference between a Mode Switch and a Context Switch?</summary>

- **Concise Answer (2–5 sentences):** A **mode switch** changes the CPU's privilege level (User -> Kernel -> User) within the *same* process/thread, saving only minimal registers and not changing the active address space. A **context switch** saves the entire state of one process/thread and loads another, often switching page tables (`CR3`) and flushing/invalidating caches or TLBs.
- **Go Deeper:** A mode switch takes ~100–300 ns, whereas a full process context switch takes microseconds (plus indirect cache-miss warm-up costs).
- **Likely Follow-Up:** Can a mode switch trigger a context switch? *Answer:* Yes—if a `read()` syscall blocks waiting for disk I/O, the kernel puts the current thread to sleep and context-switches to another runnable thread.
- **Common Trap:** Equating every syscall with a full context switch.
</details>

<details>
<summary>5. [Intermediate] What is `vDSO`, and why does Linux use it?</summary>

- **Concise Answer (2–5 sentences):** `vDSO` (virtual Dynamic Shared Object) is a small shared library automatically mapped by the kernel into every user process's address space. It allows read-only, non-privileged kernel data—such as the system clock (`gettimeofday`, `clock_gettime`)—to be read directly in user space without paying the cost of a Ring 0 trap.
- **Go Deeper:** The kernel updates the time data in a read-only shared page; user code reads it with memory barriers in ~10–20 ns instead of ~200 ns.
- **Likely Follow-Up:** Why can't `read()` or `open()` be put in `vDSO`? *Answer:* Because they mutate state, require permission checks, and access protected hardware/VFS structures.
- **Common Trap:** Thinking `vDSO` bypasses security—it only exposes strictly read-only, non-sensitive per-system data.
</details>

<details>
<summary>6. [Intermediate] Why is a wrapper library like `glibc` used around raw system calls?</summary>

- **Concise Answer (2–5 sentences):** Raw syscalls are architecture-specific (different registers and trap instructions on x86-64 vs. ARM64) and return raw negative error codes. `libc` provides a portable POSIX C API, handles register marshaling, sets thread-local `errno`, and adds user-space optimizations like `stdio` buffering.
- **Go Deeper:** On Linux, the kernel guarantees ABI stability for syscalls, while `libc` provides API portability across Linux, macOS, and BSDs.
- **Likely Follow-Up:** Can a program invoke a syscall without `libc`? *Answer:* Yes—Go binaries on Linux historically invoked syscalls directly via assembly without `glibc`.
- **Common Trap:** Thinking `libc` is part of the kernel.
</details>

<details>
<summary>7. [Advanced] How did CPU speculative-execution vulnerabilities (like Meltdown) affect system call overhead?</summary>

- **Concise Answer (2–5 sentences):** Historically, the kernel remained mapped in the upper half of every process's virtual address space (marked kernel-only) so syscalls wouldn't need a page-table switch. Meltdown showed speculative execution could leak kernel memory from that mapping, forcing OSes to adopt **KPTI (Kernel Page Table Isolation)**, which swaps page tables on every syscall and increases trap overhead.
- **Go Deeper:** Hardware fixes in newer CPUs (Rogue Data Cache Load immunity) allow OSes to disable KPTI and recover fast syscall speeds, while PCID (Process-Context Identifiers) reduces TLB flush penalties when KPTI is enabled.
- **Likely Follow-Up:** Why didn't KPTI just unmap user memory too? *Answer:* The kernel needs access to user memory (`copy_from_user`/`copy_to_user`) to fulfill syscalls.
- **Common Trap:** Claiming syscalls never touch page tables—with KPTI enabled, they do.
</details>

<details>
<summary>8. [Advanced] How does `io_uring` reduce system call overhead for I/O-heavy servers?</summary>

- **Concise Answer (2–5 sentences):** `io_uring` establishes two shared ring buffers (Submission Queue and Completion Queue) in memory mapped between user space and the kernel. An application can enqueue dozens of reads/writes into the Submission Queue and notify the kernel with a single `io_uring_enter` syscall (or zero syscalls in polling mode), drastically cutting mode-switch overhead.
- **Go Deeper:** Unlike `epoll` (which only notifies readiness and still requires `read`/`write` syscalls), `io_uring` performs the actual asynchronous I/O operations in bulk.
- **Likely Follow-Up:** What is the trade-off with `io_uring`? *Answer:* Increased kernel complexity and a larger attack surface (some container environments restrict `io_uring` via `seccomp`).
- **Common Trap:** Confusing `io_uring` (completion-based async I/O) with `epoll` (readiness-based I/O multiplexing).
</details>

## 13. Practice Problems with Solutions
1. **Problem:** A web server handles `50,000` requests/sec. Each request previously made `10` syscalls (`accept`, `read`, `stat`, `open`, `read`, `close`, `write`, `gettimeofday`, etc.). By batching writes and using `vDSO` for time, syscalls drop to `6` per request. If each syscall costs `250 ns` of CPU overhead, how many milliseconds of CPU time per second are saved?
   - **Solution:** Syscalls saved per sec = `50,000 * (10 - 6) = 200,000 syscalls/s`. Time saved = `200,000 * 250 ns = 50,000,000 ns = 50 ms` of CPU time every second (5% of one CPU core).
2. **Problem:** Explain why the `getpid()` syscall cannot simply be a static constant compiled into the binary, even though a process's PID rarely changes.
   - **Solution:** If a process calls `fork()`, the child process inherits the same memory/code image but receives a *new* PID. A compiled constant would be wrong in the child (note: `glibc` used to cache `getpid()` and update it on `fork()`, which caused bugs when programs called raw `clone()` syscalls, so modern `glibc` removed the cache).

## 14. Further Reading
- [Linux Man-Page: `syscalls(2)`](https://man7.org/linux/man-pages/man2/syscalls.2.html)
- [Linux Man-Page: `vdso(7)`](https://man7.org/linux/man-pages/man7/vdso.7.html)
- [OSTEP — Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf)

---
**Navigation:** [Previous: Types of Operating Systems](./01-os-types.md) | [Module Index](./README.md) | [Next: Monolithic vs. Microkernel vs. Hybrid](./03-monolithic-vs-microkernel-vs-hybrid.md)
