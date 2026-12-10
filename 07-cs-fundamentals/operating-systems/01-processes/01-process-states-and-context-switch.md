# Process States & Context Switching

> **Summary:** Processes transition through well-defined lifecycle states (New, Ready, Running, Blocked, Terminated), and the OS uses context switching—saving and restoring PCB state—to multiplex CPU cores across runnable processes.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Processes & the PCB](./00-process-and-pcb.md) |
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
- **Process States:** The discrete lifecycle stages a process occupies as it executes, waits for CPU, or waits for I/O:
  1. **New:** Being created (`fork` allocating PCB and memory structures).
  2. **Ready (Runnable):** Loaded in memory and waiting in the **Ready Queue** for a CPU core.
  3. **Running:** Actively executing instructions on a CPU core.
  4. **Blocked (Waiting / Sleeping):** Paused in a **Wait Queue** until an external event occurs (disk read, network packet, mutex release, `sleep()`).
  5. **Terminated (Exit / Zombie):** Finished execution; resources freed, awaiting parent cleanup.
- **Context Switch:** The kernel mechanism of saving the CPU register state and memory context of the currently running process into its PCB, and loading the saved context of the next selected Ready process onto the CPU.

## 2. Why It Exists
A system typically has far more processes than CPU cores, and processes frequently stall on slow I/O (disks and networks are thousands to millions of times slower than CPU registers). Process states allow the OS to **never waste a CPU core** on a blocked process, while **context switching** enables preemptive multitasking so every runnable process makes fair progress.

## 3. Intuition & Analogy
Think of **a doctor seeing patients**:
- **Ready Queue:** Patients in the waiting room, fully checked in and ready to be seen.
- **Running:** The one patient currently in the exam room with the doctor.
- **Blocked:** A patient sent down the hall for an X-ray; the doctor doesn't sit idle waiting for the X-ray—they call the next Ready patient!
- **Context Switch:** Writing notes in Patient A's chart (save PCB), putting Patient A's file away, and opening Patient B's chart (load PCB) before starting the exam.

## 4. How It Works
Process state transitions and the 5-state lifecycle:

```mermaid
stateDiagram-v2
    [*] --> New: "fork()"
    New --> Ready: "Admitted to Ready Queue"
    Ready --> Running: "Scheduler Dispatches"
    Running --> Ready: "Timer Preemption / Yield"
    Running --> Blocked: "I/O Request / Mutex Wait"
    Blocked --> Ready: "I/O Complete / Signal"
    Running --> Terminated: "exit() / Fatal Signal"
    Terminated --> [*]
```

What happens during a **Context Switch** (`P1` -> `P2`):
1. **Trigger:** Timer interrupt fires (time slice expired) or `P1` blocks on a syscall (`read()`).
2. **Save `P1` Context:** Kernel saves `P1`'s registers (`RIP`, `RSP`, general-purpose registers, FPU/SIMD state if dirty) into `P1`'s PCB (`task_struct`).
3. **Move `P1`:** Move `P1` to the Ready Queue (if preempted) or a Wait Queue (if blocked).
4. **Select `P2`:** The CPU scheduler picks the next Ready process `P2`.
5. **Switch Address Space:** Kernel loads `P2`'s page table base into `CR3` (causing TLB invalidation unless tagged with PCID/ASID).
6. **Restore `P2` & Resume:** Restore `P2`'s registers from `P2`'s PCB and execute `IRET`/`SYSRET` into `P2` at its saved `RIP`.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Ready Queue** | Scheduler queue (or runqueue) holding all runnable processes waiting for a CPU core. |
| **Wait Queue** | Queue associated with a specific event (disk, socket, lock) holding Blocked processes. |
| **Dispatcher** | Kernel component that actually performs the context switch once the scheduler chooses the next task. |
| **Voluntary Context Switch** | Process gives up the CPU itself by blocking on I/O, a lock, or `sleep()`. |
| **Involuntary Context Switch** | OS preempts a runnable process because its time quantum expired or a higher-priority task woke up. |
| **TLB Shootdown / Flush** | Invalidation of cached virtual-to-physical translations when switching `CR3` to a different process. |

## 6. Worked Example / Numerical
**Scenario — Direct vs. Indirect Context-Switch Cost & CPU Utilization:**
Suppose a single core runs `2` CPU-bound processes with:
- Time quantum `Q = 10 ms`
- Direct context-switch time (save/restore PCB + scheduler) = `5 µs` (`0.005 ms`)
- Indirect cost (L1/L2 cache + TLB warm-up misses after switching) = `95 µs` (`0.095 ms`)
- **Total effective switch overhead** = `5 + 95 = 100 µs = 0.1 ms`.

1. **With `Q = 10 ms`:**
   - Every `10.1 ms` cycle, `10 ms` is useful work and `0.1 ms` is overhead.
   - CPU efficiency = `10 / 10.1 = 99.01%` (overhead = `0.99%`).
2. **If quantum is shrunk too aggressively to `Q = 0.2 ms` (`200 µs`):**
   - Every `0.3 ms` cycle, `0.2 ms` is useful work and `0.1 ms` is overhead.
   - CPU efficiency drops to `0.2 / 0.3 = 66.7%` (**33.3% wasted** on context switches!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Benefits of Preemptive Switching:** Prevents CPU-bound loops from starving interactive apps; keeps I/O devices busy by overlapping compute with waiting.
- **Costs:**
  - **Direct cost:** Saving/restoring registers, updating scheduler structures, switching `CR3`.
  - **Indirect cost (often larger!):** Cold L1/L2/L3 CPU caches, evicted TLB entries, and cleared branch-predictor state.
- **Trade-Off:** Larger time quanta reduce switch overhead (better throughput), while smaller quanta improve interactive responsiveness.

## 8. Comparison Table
| State | Holds CPU? | In RAM? | Waiting For | Example |
| :--- | :---: | :---: | :--- | :--- |
| **New** | No | Being allocated | Kernel initialization | Mid-`fork()` |
| **Ready** | No | Yes | CPU core assignment | Runnable worker waiting in runqueue |
| **Running** | **Yes** | Yes | Nothing (executing) | Thread currently on Core 2 |
| **Blocked** | No | Yes (or swapped) | External event / I/O / lock | Waiting on `read(socket)` |
| **Terminated** | No | Freed (except PCB) | Parent `wait()` (if Zombie) | After `exit(0)` |

*(Note: Some textbooks add **Suspended Ready / Suspended Blocked** for processes swapped out to disk under extreme memory pressure.)*

## 9. Real-World Usage
- **Linux Process States (`ps` / `/proc/<pid>/stat`):**
  - `R` = Running or Runnable (Ready) — Linux groups both under `TASK_RUNNING`!
  - `S` = Interruptible Sleep (Blocked, wakes on event or signal)
  - `D` = Uninterruptible Sleep (Blocked on disk/NFS I/O; ignores signals until I/O finishes)
  - `T` = Stopped (by `SIGSTOP` or debugger)
  - `Z` = Zombie (Terminated, awaiting `wait()`)
- **Monitoring:** `vmstat 1` (`cs` column) and `pidstat -w 1` (`cswch/s` voluntary vs. `nvcswch/s` involuntary switches). See [Linux](../../../04-devops/linux/README.md).

## 10. Common Misconceptions
1. **"A Blocked process goes straight to Running when its I/O finishes."** — False! It transitions from **Blocked -> Ready** (placed in the Ready Queue) and must wait for the scheduler to dispatch it to a core.
2. **"Context-switch cost is just the few microseconds to copy CPU registers."** — False! The **indirect cost**—rebuilding evicted L1/L2 cache lines and TLB entries—often dominates by 10x–50x.
3. **"In Linux `ps`, state `R` means the process is currently executing on a CPU core."** — Not necessarily; `R` (`TASK_RUNNING`) means *either* Running *or* Ready in the runqueue.

## 11. Quick Revision
- **5 Core States:** New -> Ready <-> Running -> Terminated, with Running -> Blocked -> Ready for I/O.
- **Blocked -> Ready (never Running directly):** Must go through the scheduler.
- **Context Switch:** Saves old PCB, picks new task, switches page tables (`CR3`), restores new PCB.
- **Voluntary vs. Involuntary Switch:** Blocking on I/O/lock vs. timer preemption.
- **Indirect Cost:** Cold CPU caches and TLB misses hurt performance far more than register copying.
- **1-Minute Spoken Interview Answer:** "A process moves through five main states: New while being created, Ready when waiting in the runqueue for a CPU core, Running when actively executing, Blocked when waiting on I/O or a lock, and Terminated on exit. Crucially, when I/O completes, a Blocked process moves to Ready—not directly to Running—and waits for the scheduler. When the OS switches cores between processes, it performs a context switch: saving the current process's registers into its PCB, updating the page table register `CR3` to the new process, and restoring the new process's registers. Beyond the direct register-copy cost, context switches carry a larger indirect cost from cold CPU caches and TLB misses, which is why modern OSes balance time-quantum length carefully."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Draw/list the 5 standard process states and explain each transition.</summary>

- **Concise Answer (2–5 sentences):** The 5 states are **New**, **Ready**, **Running**, **Blocked**, and **Terminated**. A process goes `New -> Ready` once initialized, `Ready -> Running` when dispatched by the scheduler, `Running -> Ready` on timer preemption, `Running -> Blocked` when waiting on I/O or a lock, `Blocked -> Ready` when that event completes, and `Running -> Terminated` on `exit()`.
- **Go Deeper:** In Linux, `Ready` and `Running` are both represented as `TASK_RUNNING` (`R`), while `Blocked` is split into `TASK_INTERRUPTIBLE` (`S`) and `TASK_UNINTERRUPTIBLE` (`D`).
- **Likely Follow-Up:** Can a process transition directly from Ready to Terminated? *Answer:* Yes, if killed by a signal (e.g., `SIGKILL`) while waiting in the Ready Queue.
- **Common Trap:** Drawing an arrow directly from `Blocked` to `Running`.
</details>

<details>
<summary>2. [Basic] What is a Context Switch, and what steps does the kernel perform?</summary>

- **Concise Answer (2–5 sentences):** A context switch is the process of suspending one running task and resuming another on a CPU core. The kernel saves the outgoing process's CPU registers into its PCB, calls the scheduler to pick the next Ready process, switches the memory management context (page table register `CR3`), and restores the incoming process's registers from its PCB.
- **Go Deeper:** On x86-64, large FPU/AVX/AVX-512 register banks may also need to be saved/restored if used.
- **Likely Follow-Up:** How is a thread context switch cheaper than a process context switch? *Answer:* Threads in the same process share the same address space, so `CR3` does not change and the TLB is not flushed.
- **Common Trap:** Confusing a system call (mode switch) with a full context switch.
</details>

<details>
<summary>3. [Basic] What is the difference between a Voluntary and an Involuntary context switch?</summary>

- **Concise Answer (2–5 sentences):** A **voluntary context switch** happens when a process cannot continue and yields the CPU by blocking on I/O, `sleep()`, or an unavailable lock. An **involuntary context switch** happens when the OS forcibly preempts a runnable process—either because its time slice expired or a higher-priority task became Ready.
- **Go Deeper:** High voluntary switches (`cswch/s` in `pidstat`) indicate I/O-bound or lock-contended workloads; high involuntary switches (`nvcswch/s`) indicate CPU saturation (too many runnable threads competing for cores).
- **Likely Follow-Up:** Which one is a sign of CPU starvation/contention? *Answer:* High involuntary context switches.
- **Common Trap:** Thinking all context switches are caused by timer preemption.
</details>

<details>
<summary>4. [Intermediate] Why is the indirect cost of a context switch often much higher than the direct cost?</summary>

- **Concise Answer (2–5 sentences):** The direct cost (saving/restoring registers and running the scheduler) takes only a few microseconds. However, switching processes invalidates TLB entries (unless tagged with PCID/ASID) and causes the new process to overwrite L1/L2/L3 cache lines and branch-predictor tables, resulting in thousands of slow cache/RAM stalls when either process resumes.
- **Go Deeper:** This is why **CPU affinity** (pinning a thread to a core) and minimizing thread pool sizes to match core count can dramatically improve throughput.
- **Likely Follow-Up:** How do hardware features like **PCID** (Process-Context Identifiers) help? *Answer:* PCID tags TLB entries with an address-space ID so switching `CR3` no longer requires flushing the entire TLB.
- **Common Trap:** Measuring context-switch cost solely by timing register saves in a microbenchmark.
</details>

<details>
<summary>5. [Intermediate] What is Linux's `D` state (Uninterruptible Sleep), and why can't `kill -9` kill a process in `D` state?</summary>

- **Concise Answer (2–5 sentences):** `D` state (`TASK_UNINTERRUPTIBLE`) is a Blocked state used when a process is waiting on critical hardware or kernel I/O (like disk or hung NFS) where interrupting mid-operation would leave kernel/hardware state inconsistent. Signals—including `SIGKILL` (`kill -9`)—are queued and only delivered once the process wakes up from the I/O call.
- **Go Deeper:** If an NFS server goes offline with a `hard` mount, client processes reading files get stuck in `D` state until the NFS server recovers or the machine reboots.
- **Likely Follow-Up:** How does `S` state (`TASK_INTERRUPTIBLE`) differ? *Answer:* A process in `S` state wakes up immediately if a signal arrives.
- **Common Trap:** Telling an interviewer "`kill -9` always kills any process immediately."
</details>

<details>
<summary>6. [Intermediate] How does swapping (Suspended states) interact with the 5-state model?</summary>

- **Concise Answer (2–5 sentences):** Under severe memory pressure, the OS may swap a process's pages out to disk to free RAM, moving it to **Suspended Blocked** (waiting on I/O *and* on disk) or **Suspended Ready** (event completed, but still swapped to disk). Before it can run again, the OS must swap its working set back into RAM.
- **Go Deeper:** Modern Linux rarely swaps entire processes out as a unit; instead, its page-reclaim daemon (`kswapd`) pages out individual cold anonymous pages while keeping active processes in RAM.
- **Likely Follow-Up:** Why swap a *Blocked* process before a *Ready* process? *Answer:* A Blocked process isn't going to use the CPU soon anyway, whereas a Ready process needs its pages immediately.
- **Common Trap:** Confusing normal per-page swapping with the process-level 7-state suspended model.
</details>

<details>
<summary>7. [Advanced] Why do high-concurrency servers (like Nginx or Node.js) prefer single-threaded event loops over spawning 10,000 processes?</summary>

- **Concise Answer (2–5 sentences):** With 10,000 processes/threads handling I/O, the OS spends massive amounts of time context-switching, polluting CPU caches, and burning RAM on per-task stacks and PCBs. An event loop (`epoll`/`kqueue`) keeps one process per CPU core, multiplexing thousands of sockets in user space with zero context switches per connection.
- **Go Deeper:** In the 1990s this was known as the **C10K problem**; event-driven non-blocking I/O solved it by eliminating 1-thread-per-connection context-switch thrashing.
- **Likely Follow-Up:** When does an event loop fail? *Answer:* When a handler performs blocking CPU work or synchronous disk I/O, stalling all other connections on that core's loop.
- **Common Trap:** Claiming event loops are faster because "they have no syscalls"—they still use `epoll_wait`, `read`, and `write`, they just avoid *context switches*.
</details>

<details>
<summary>8. [Advanced] What happens if a kernel thread is running on a core and a higher-priority process wakes up? Can the kernel itself be preempted?</summary>

- **Concise Answer (2–5 sentences):** It depends on the kernel's preemption model. In a **non-preemptive kernel**, a task executing in Ring 0 runs until it blocks, finishes its syscall, or explicitly yields. In a **preemptive kernel** (like modern Linux with `CONFIG_PREEMPT`), the scheduler can preempt a task even inside kernel mode as soon as it is not holding a spinlock or inside an atomic/IRQ-disabled section.
- **Go Deeper:** Linux offers compile/boot options (`none`, `voluntary`, `full` preemption) trading server throughput (fewer switches) for desktop/audio low latency.
- **Likely Follow-Up:** Why can't the kernel preempt a task holding a spinlock? *Answer:* If another task on the same core tried to acquire that spinlock, it would spin forever waiting for the preempted holder—instant deadlock.
- **Common Trap:** Assuming kernel code is always unpreemptible or always preemptible without checking `PREEMPT` settings.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Trace the state transitions of a process `P` that: (a) is created by `fork()`, (b) waits in the runqueue, (c) runs for `4 ms`, (d) calls `read()` on a socket with no data, (e) receives a packet from the NIC, (f) is dispatched again, and (g) calls `exit(0)`.
   - **Solution:** `New -> Ready -> Running -> Blocked -> Ready -> Running -> Terminated`.
2. **Problem:** A single-core CPU has `10` runnable processes. Each gets a `5 ms` quantum and context switching takes `0.2 ms` (direct + indirect). How long does it take for a Ready process to get its next turn (worst-case round-robin wait), and what is the CPU utilization?
   - **Solution:** Cycle per process = `5 + 0.2 = 5.2 ms`. Wait for 9 other processes = `9 * 5.2 = 46.8 ms` (plus `0.2 ms` for its own switch in = `47.0 ms`). CPU utilization = `5 / 5.2 = 96.15%`.

## 14. Further Reading
- [OSTEP — Mechanism: Limited Direct Execution](https://pages.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf)
- [Linux Kernel Documentation — Scheduler & Process States](https://www.kernel.org/doc/html/latest/scheduler/index.html)
- [Linux Man-Page: `ps(1)` (Process State Codes)](https://man7.org/linux/man-pages/man1/ps.1.html)

---
**Navigation:** [Previous: Processes & the PCB](./00-process-and-pcb.md) | [Module Index](./README.md) | [Next: `fork()`, `exec()`, and `wait()`](./02-fork-exec-wait.md)
