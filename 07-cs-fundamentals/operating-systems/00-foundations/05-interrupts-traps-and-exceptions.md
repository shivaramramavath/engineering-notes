# Interrupts, Traps & Exceptions

> **Summary:** Interrupts, traps, and exceptions are the hardware-triggered control transfers that force the CPU out of normal instruction flow into privileged kernel handlers—enabling asynchronous I/O, preemption, system calls, and fault recovery.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Kernel vs. User Mode & System Calls](./02-kernel-vs-user-mode-and-system-calls.md) |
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
Modern CPUs are **interrupt-driven**. Three related hardware mechanisms transfer control to the OS kernel via an **Interrupt Vector / Descriptor Table (IVT/IDT)**:
- **Hardware Interrupt (Asynchronous):** External signal from a device (timer, NIC, NVMe, keyboard) arriving *between* instructions, unrelated to what the CPU is currently executing.
- **Exception (Synchronous, Unintentional):** CPU-detected error or condition triggered *by* the currently executing instruction:
  - **Fault:** Potentially recoverable; saved `RIP` points to the *faulting* instruction so it can be retried (e.g., **Page Fault**).
  - **Abort:** Unrecoverable hardware error (e.g., Machine Check); process/system cannot continue.
- **Trap (Synchronous, Intentional):** Programmed instruction explicitly requesting kernel service or debugging (e.g., `syscall`/`int 0x80` for system calls, `int3` for debugger breakpoints).

## 2. Why It Exists
Without interrupts:
- The CPU would have to **poll** every device ("Did a packet arrive? Did a key get pressed? Is the disk done?") in a tight loop, burning 100% CPU and missing time-sensitive events.
- A runaway `while (true)` user program could never be preempted without a **timer interrupt**.
- Virtual memory demand paging and copy-on-write could not work without **page-fault exceptions**.

## 3. Intuition & Analogy
Think of **working at your desk**:
- **Polling:** Checking your phone every 2 seconds to see if a text arrived—you get almost no real work done.
- **Hardware Interrupt:** Your phone chimes when a message arrives—you bookmark your page (save registers), reply to the text (ISR), and resume reading exactly where you left off.
- **Exception (Fault):** You try to read page 42 of a book, realize it's missing from the binder, fetch page 42 from the filing cabinet (page fault handler), insert it, and re-read page 42.
- **Trap:** You intentionally walk up to the reception desk to ask for a package (system call).

## 4. How It Works
The CPU checks for pending interrupts at the end of every instruction cycle (unless interrupts are masked). On an interrupt/exception:

```mermaid
flowchart LR
    U["User Code Running (Ring 3)"] -->|"IRQ / Fault / Trap"| HW["CPU Saves RIP, RFLAGS, RSP & Switches to Ring 0"]
    HW -->|"Looks up Vector # in IDT"| Top["Top Half (Hard IRQ Handler: Ack Device, Minimal Work)"]
    Top -->|"Schedules Deferred Work"| Bot["Bottom Half (SoftIRQ / Workqueue / Threaded IRQ)"]
    Bot --> Ret["IRET / SYSRET (Restore Registers & Ring 3)"]
```

Split interrupt handling (**Top Half vs. Bottom Half**) in Linux:
1. **Hardware Save & IDT Lookup:** CPU pushes state onto the kernel stack, disables interrupts briefly, and jumps to `IDT[vector]`.
2. **Top Half (Hard IRQ):** Runs immediately with interrupts disabled (or masked on that line). Does the bare minimum—acknowledges the hardware controller (APIC) and reads/queues urgent data—so other interrupts aren't starved.
3. **Bottom Half (SoftIRQ / Tasklet / Workqueue):** Runs later with interrupts enabled to do heavy work (e.g., processing TCP/IP packets or waking blocked threads).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **IDT (Interrupt Descriptor Table)** | x86 kernel table mapping interrupt/exception vector numbers (`0–255`) to handler addresses. |
| **ISR (Interrupt Service Routine)** | Kernel function executed in response to an interrupt vector. |
| **APIC / PIC** | Programmable Interrupt Controller hardware that routes and prioritizes IRQs from devices to CPU cores. |
| **Maskable vs. Non-Maskable (NMI)** | Maskable IRQs can be temporarily disabled (`CLI`); NMIs (e.g., hardware memory parity error) cannot be ignored. |
| **Top Half vs. Bottom Half** | Splitting IRQ handling into fast critical acknowledgment (top) and deferrable heavy processing (bottom). |
| **Interrupt Coalescing** | Hardware/driver batching multiple events (e.g., 10 NIC packets) into a single IRQ to prevent interrupt storms. |

## 6. Worked Example / Numerical
**Scenario — Polling vs. Interrupt-Driven I/O vs. Interrupt Coalescing (10 Gbps NIC):**
Suppose a `10 Gbps` NIC receives `1,000,000` small packets per second (`1 packet / µs`), and each IRQ + ISR takes `2 µs` of CPU time:
1. **Naive 1-IRQ-per-Packet:**
   - CPU time needed = `1,000,000 * 2 µs = 2,000,000 µs = 2.0 seconds` of CPU time *every second*!
   - A single core hits **100% CPU saturation** (livelock/interrupt storm) and drops packets.
2. **Interrupt Coalescing / Linux NAPI (Polling Hybrid):**
   - First packet triggers 1 IRQ (`2 µs`), then the driver disables that NIC's IRQ and polls a ring buffer in batches of `64` packets (`0.1 µs` per packet = `6.4 µs` per batch).
   - Total CPU per 64 packets = `2 µs + 6.4 µs = 8.4 µs` (`0.13 µs/packet`).
   - At `1,000,000 packets/sec`, CPU usage drops from `200%` (2 full cores) to **`13%` of 1 core**!

## 7. Advantages, Disadvantages & Trade-Offs
- **Interrupts vs. Polling:**
  - *Interrupts:* Near-zero CPU waste when idle; great for sporadic events (keyboard, disk).
  - *Polling:* Wastes CPU when idle, but avoids IRQ save/restore overhead under extreme sustained load (why Linux NAPI and DPDK switch to polling at high packet rates).
- **Top/Bottom Split:** Keeps interrupt-disabled windows tiny (low latency for timer/audio), at the cost of slightly higher scheduling complexity.

## 8. Comparison Table
| Feature | Hardware Interrupt | Trap | Exception (Fault / Abort) |
| :--- | :--- | :--- | :--- |
| **Trigger Source** | External hardware (Timer, NIC, Disk) | Intentional instruction (`syscall`, `int3`) | Faulting instruction (Div-by-0, Page Fault) |
| **Timing** | **Asynchronous** (any time) | **Synchronous** (exact instruction) | **Synchronous** (exact instruction) |
| **Saved `RIP` Points To** | Next instruction to resume | Next instruction after trap | Faulting instruction (for retry) or aborted |
| **Examples** | APIC timer tick, NVMe completion | System call, debugger breakpoint | Page fault (`#PF`), Divide error (`#DE`), `#GP` |

## 9. Real-World Usage
- **Linux `/proc/interrupts`:** Shows per-core interrupt counts for every device (timer, NVMe, NIC, rescheduling IPIs).
- **Virtual Memory (Page Faults):** When a program accesses unmapped or copy-on-write memory, the MMU raises `#PF` (vector 14 on x86); the kernel allocates a physical frame, updates the page table, and `IRET` retries the exact same instruction seamlessly.
- **Preemptive Scheduling:** The local APIC timer fires a periodic IRQ, letting the kernel check if the current thread's time slice has expired.
- See [Linux](../../../04-devops/linux/README.md) for `/proc` inspection tools.

## 10. Common Misconceptions
1. **"Interrupts and exceptions are the same thing."** — No: hardware interrupts are **asynchronous** (from external devices), while exceptions and traps are **synchronous** (caused directly by the current instruction).
2. **"Interrupts are always faster than polling."** — False under extreme load. At millions of events per second (100 Gbps NICs, fast NVMe), interrupt storms degrade throughput, so systems switch to **hybrid polling** (Linux NAPI, `io_uring` `IOPOLL`, DPDK).
3. **"A page fault always means a crash (Segmentation Fault)."** — False! Most page faults are **minor/soft faults** (allocating zeroed RAM on first touch, CoW) or **major faults** (paging in from disk), which the kernel resolves transparently. Only *invalid* memory accesses become `SIGSEGV`.

## 11. Quick Revision
- **Hardware Interrupt:** Asynchronous external signal (timer, I/O); resumes at *next* instruction.
- **Trap:** Synchronous, intentional instruction (`syscall`, breakpoint); resumes at *next* instruction.
- **Exception (Fault):** Synchronous error (`#PF`, divide-by-zero); **faults** retry the *same* instruction if resolved.
- **IDT:** Maps vector numbers to kernel ISR handlers.
- **Top Half vs. Bottom Half:** Fast IRQ ack with interrupts off vs. deferred heavy work with interrupts on.
- **Polling vs. Interrupts:** Interrupts win at low/medium rates; hybrid polling (NAPI) wins at extreme rates.
- **1-Minute Spoken Interview Answer:** "Interrupts, traps, and exceptions are the mechanisms that transfer CPU control into the kernel. Hardware interrupts are asynchronous signals from devices like timers, disks, or network cards—they let the OS avoid wasteful polling and enable preemptive multitasking. Traps are synchronous, intentional instructions used for system calls and debugger breakpoints. Exceptions are synchronous errors triggered by the current instruction, such as divide-by-zero or a page fault; for recoverable faults like a page fault, the kernel fixes the mapping and retries the exact same instruction. To stay responsive, OSes split interrupt handling into a fast top half that acknowledges hardware and a deferred bottom half for heavy processing, and use coalescing or NAPI polling to prevent interrupt storms at high packet rates."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between an Interrupt, a Trap, and an Exception?</summary>

- **Concise Answer (2–5 sentences):** A **hardware interrupt** is an *asynchronous* signal from an external device (e.g., timer, keyboard, NIC) unrelated to the current instruction. A **trap** is a *synchronous, intentional* control transfer triggered by an instruction like `syscall` or a debugger breakpoint. An **exception** is a *synchronous, unintentional* error condition detected by the CPU while executing an instruction, such as a page fault or division by zero.
- **Go Deeper:** On x86, all three index into the same 256-entry Interrupt Descriptor Table (IDT), though modern CPUs also have dedicated fast `syscall`/`sysret` MSRs.
- **Likely Follow-Up:** Which instruction pointer is saved for a Page Fault vs. a Trap? *Answer:* A Page Fault saves the address of the faulting instruction (to retry it); a Trap saves the address of the *next* instruction.
- **Common Trap:** Calling a syscall an "asynchronous interrupt."
</details>

<details>
<summary>2. [Basic] Why are interrupts superior to polling for general-purpose I/O?</summary>

- **Concise Answer (2–5 sentences):** Polling wastes CPU cycles repeatedly checking device status registers when no data is available. Interrupts let the CPU sleep or run other processes while waiting for slow I/O, reacting only when the device signals completion.
- **Go Deeper:** Interrupts also improve latency for low-rate sporadic events (like mouse clicks) without burning power in a busy-wait loop.
- **Likely Follow-Up:** When is polling actually *better* than interrupts? *Answer:* Under extremely high, sustained I/O rates (e.g., 100 Gbps networking or ultra-low-latency NVMe), where per-event interrupt overhead would cause an interrupt storm.
- **Common Trap:** Saying polling is *never* used in modern OSes.
</details>

<details>
<summary>3. [Basic] What is an Interrupt Vector Table (IVT) / Interrupt Descriptor Table (IDT)?</summary>

- **Concise Answer (2–5 sentences):** The IDT (on x86) is a kernel-managed lookup table in memory whose base address is stored in a privileged CPU register (`IDTR`). Each entry maps an interrupt or exception vector number (`0–255`) to the Ring 0 handler address and privilege attributes.
- **Go Deeper:** Vectors `0–31` are reserved by Intel/AMD for CPU exceptions (like `#DE` = 0, `#PF` = 14); `32–255` are available for hardware IRQs and OS use.
- **Likely Follow-Up:** What happens if a user-mode program tries to modify the IDT? *Answer:* It cannot—`LIDT` is a privileged instruction and the IDT pages are marked kernel-only, so attempting it raises a `#GP` fault.
- **Common Trap:** Confusing the IDT (interrupt handlers) with the System Call Table (`sys_call_table`).
</details>

<details>
<summary>4. [Intermediate] Explain Top-Half vs. Bottom-Half interrupt handling in Linux.</summary>

- **Concise Answer (2–5 sentences):** The **top half** (hard IRQ handler) runs immediately when an interrupt arrives, with that interrupt line masked/disabled, so it must finish as fast as possible—typically just acknowledging the device and copying urgent metadata. The **bottom half** (SoftIRQ, tasklet, or threaded workqueue) runs later with interrupts enabled to perform slower work like network protocol processing.
- **Go Deeper:** If a slow driver ran everything in the top half, timer ticks and other critical interrupts on that core would be delayed or lost.
- **Likely Follow-Up:** Can a top-half handler sleep (e.g., call `mutex_lock` or `kmalloc(..., GFP_KERNEL)`)? *Answer:* No! Interrupt context has no backing process/thread to schedule back to, so sleeping in a hard IRQ causes a kernel panic ("scheduling while atomic").
- **Common Trap:** Saying the bottom half also runs with all hardware interrupts disabled.
</details>

<details>
<summary>5. [Intermediate] What is a Non-Maskable Interrupt (NMI), and when is it used?</summary>

- **Concise Answer (2–5 sentences):** An NMI is a high-priority hardware interrupt that cannot be disabled or ignored by software (`CLI` has no effect). It is reserved for critical events such as unrecoverable hardware memory errors, watchdog lockup detection (detecting a hung kernel stuck with interrupts disabled), and hardware performance profiling.
- **Go Deeper:** Linux's NMI watchdog periodically fires an NMI; if a CPU hasn't incremented its timer interrupt counter, the kernel knows that core is deadlocked with interrupts off.
- **Likely Follow-Up:** Why not make *all* interrupts non-maskable? *Answer:* Kernel code needs to temporarily mask normal interrupts during tiny critical sections (e.g., spinlock_irqsave) to prevent re-entrant corruption.
- **Common Trap:** Thinking `CLI` (Clear Interrupt Flag) disables NMIs.
</details>

<details>
<summary>6. [Intermediate] What is "Interrupt Livelock" (Interrupt Storm), and how does Linux NAPI solve it?</summary>

- **Concise Answer (2–5 sentences):** Under heavy packet arrival rates, a CPU can spend 100% of its time servicing NIC hardware interrupts and never run user-space applications to drain the packets—this is interrupt livelock. Linux **NAPI** solves it by using an interrupt to wake up on the first packet, then disabling that NIC's IRQ and polling the ring buffer in bounded batches until the queue is empty.
- **Go Deeper:** This combines the zero-idle-overhead of interrupts with the high-throughput batching of polling.
- **Likely Follow-Up:** What is hardware interrupt coalescing? *Answer:* Configuring the NIC to wait for *N* packets or *T* microseconds before raising a single IRQ.
- **Common Trap:** Assuming faster CPUs alone prevent interrupt livelock without batching/polling.
</details>

<details>
<summary>7. [Advanced] Why can't an Interrupt Service Routine (ISR) acquire a sleeping mutex?</summary>

- **Concise Answer (2–5 sentences):** A sleeping mutex puts the current *task* on a wait queue and invokes the scheduler to switch away. A hard IRQ handler runs in **interrupt context**, borrowing whatever thread happened to be on the CPU when the IRQ hit—it has no independent task structure to suspend and wake up, and sleeping while holding/blocking an IRQ would deadlock or panic the kernel.
- **Go Deeper:** Instead, hard IRQs use `spin_lock` (never sleeping) or defer sleeping work to a **kernel thread / workqueue** (`request_threaded_irq`).
- **Likely Follow-Up:** What happens if a hard IRQ tries to acquire a spinlock already held by the *same* CPU core it just interrupted? *Answer:* Instant deadlock! That's why code sharing a spinlock with an ISR must use `spin_lock_irqsave()` to disable interrupts on that core before acquiring the lock.
- **Common Trap:** Saying "spinlocks are used just because they are faster" without understanding the interrupt-context and same-CPU deadlock rules.
</details>

<details>
<summary>8. [Advanced] What is an IPI (Inter-Processor Interrupt), and how do multi-core OSes use it?</summary>

- **Concise Answer (2–5 sentences):** An IPI is an interrupt sent by one CPU core to another via the Local APIC bus. OSes use IPIs for **TLB shootdowns** (telling other cores to invalidate stale page table entries after `munmap`), waking an idle core to run a newly scheduled thread (`reschedule IPI`), or halting all cores during a kernel panic.
- **Go Deeper:** Frequent TLB shootdown IPIs across many cores can become a major scalability bottleneck in multi-threaded apps doing heavy `mmap`/`munmap`.
- **Likely Follow-Up:** Can an IPI be sent to a core that is running in user mode? *Answer:* Yes—just like any hardware IRQ, it preempts that core into Ring 0 to run the IPI handler.
- **Common Trap:** Thinking interrupts only come from external I/O peripherals like disks and NICs.
</details>

## 13. Practice Problems with Solutions
1. **Problem:** Classify each event as **Hardware Interrupt**, **Trap**, or **Exception**: (a) Division by zero, (b) `syscall` instruction for `write()`, (c) Timer tick at 1000 Hz, (d) Accessing an unmapped virtual page (`#PF`), (e) Debugger `int3` breakpoint.
   - **Solution:** (a) Exception, (b) Trap, (c) Hardware Interrupt, (d) Exception (Fault), (e) Trap.
2. **Problem:** A core runs at `2 GHz` (`0.5 ns/cycle`). A device fires `100,000` interrupts/sec, and each ISR takes `2,000` cycles. What percentage of that core's time is spent in ISRs?
   - **Solution:** Cycles/sec in ISRs = `100,000 * 2,000 = 200,000,000` cycles/sec. Core capacity = `2,000,000,000` cycles/sec. Percentage = `200M / 2000M = 10%`.

## 14. Further Reading
- [Linux Kernel Documentation — Interrupts & SoftIRQs](https://www.kernel.org/doc/html/latest/core-api/genericirq.html)
- [OSDev Wiki — Interrupts & Exceptions](https://wiki.osdev.org/Interrupts)
- [OSTEP — Beyond Physical Memory / Page Faults](https://pages.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf)

---
**Navigation:** [Previous: The Boot Process](./04-boot-process.md) | [Module Index](./README.md) | Next: —
