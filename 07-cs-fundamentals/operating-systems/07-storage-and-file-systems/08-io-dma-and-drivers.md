# I/O, DMA, and Device Drivers

> **Summary:** The OS I/O subsystem connects user programs to hardware devices through **device drivers**, using **Programmed I/O (PIO)**, **interrupts**, and **Direct Memory Access (DMA)** to move data without tying up the CPU.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [SSD vs. HDD](./07-ssd-vs-hdd.md) |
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
- **Device Driver:** A kernel-level software module that translates generic OS I/O requests (`read`, `write`, `ioctl`) into hardware-specific register commands for a device controller.
- **Programmed I/O (PIO):** The CPU directly reads/writes every byte or word between device registers and RAM (often polling status bits).
- **Direct Memory Access (DMA):** A hardware controller transfers blocks of data directly between a device and main RAM—interrupting the CPU **only once** when the entire transfer finishes.

## 2. Why It Exists
Hardware devices vary wildly (NVMe, USB, NICs, GPUs) and operate orders of magnitude slower than CPU registers. Without device drivers and DMA:
- Every application would need custom code for every hardware vendor.
- The CPU would waste 100% of its cycles spinning in polling loops or copying gigabytes of disk/network data byte-by-byte instead of running user threads.

## 3. Intuition & Analogy
Imagine a **restaurant manager (CPU)** needing 1,000 boxes moved from a **delivery truck (Disk/NIC)** into the **pantry (RAM)**:
- **Polling + PIO:** The manager stands at the loading dock checking if the truck arrived every second, then carries all 1,000 boxes one by one personally. Zero other work gets done!
- **Interrupts + DMA:** The manager hands a **moving crew (DMA Controller)** a clipboard (*"Put 1,000 boxes starting at shelf #500"*), goes back to cooking, and the moving crew rings a **bell (IRQ Interrupt)** once all 1,000 boxes are safely in the pantry.

## 4. How It Works

```mermaid
sequenceDiagram
    participant CPU as CPU / Device Driver
    participant DMA as DMA Controller
    participant Dev as Disk / NIC Controller
    participant RAM as Main Memory (RAM)
    CPU->>DMA: 1. Program descriptor (Src=Dev, Dst=RAM addr, Len=64 KiB)
    CPU->>Dev: 2. Start I/O command (MMIO write)
    Note over CPU: CPU context-switches to run other threads!
    Dev->>DMA: 3. Device ready with data
    DMA->>RAM: 4. Bus-master transfer directly into RAM
    DMA-->>CPU: 5. Raise Hardware Interrupt (IRQ) on completion
    CPU->>CPU: 6. ISR wakes waiting process
```

### I/O Communication Mechanisms
1. **Port-Mapped I/O vs. Memory-Mapped I/O (MMIO):**
   - *Port-Mapped:* Dedicated CPU instructions (`in`/`out` on x86) addressing a separate I/O port space.
   - *MMIO:* Device control registers are mapped into the CPU's physical address space; normal `load`/`store` instructions (marked uncacheable) talk to the device. Standard in PCIe/ARM/modern x86.
2. **Polling vs. Interrupts:**
   - *Polling:* CPU spins checking a `READY` bit—wasted cycles for slow devices, **but faster than interrupts** for ultra-fast microsecond NVMe/100GbE devices (avoids ~1–5 µs interrupt/context-switch overhead!).
   - *Interrupts:* Device raises an electrical/MSI-X signal when done; CPU runs the **Interrupt Service Routine (ISR)** (top half: minimal ack) and schedules deferred work (bottom half / softirq).
3. **DMA & Scatter-Gather:**
   - Modern **bus-mastering** PCIe devices have built-in DMA engines. **Scatter-Gather DMA** takes a linked list/ring of `(phys_addr, length)` descriptors so a contiguous I/O can transfer directly into non-contiguous physical RAM pages without intermediate copying.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **MMIO (Memory-Mapped I/O)** | Mapping device registers into the physical memory address space so the CPU accesses them like RAM. |
| **DMA (Direct Memory Access)** | Hardware mechanism allowing peripherals to read/write main RAM without CPU involvement per byte. |
| **IRQ / MSI-X** | Hardware interrupt request (or PCIe Message Signaled Interrupt) notifying the CPU of device completion. |
| **IOMMU** | Hardware MMU for I/O devices that translates device DMA addresses to physical RAM addresses and enforces isolation. |
| **Polling (`iopoll`)** | Busy-waiting on a device completion bit to eliminate interrupt latency on ultra-fast NVMe/network devices. |
| **Block vs. Character Device** | Block devices transfer fixed-size addressable blocks (disks); character devices transfer unbuffered byte streams (keyboards, serial ports). |

## 6. Worked Example / Numerical
Compare CPU overhead for reading **100 MB** from a disk in **4 KiB** chunks at **500 MB/s** on a **3 GHz** CPU:
- Total time for 100 MB transfer = $\frac{100\text{ MB}}{500\text{ MB/s}} = 0.2\text{ s} = 200\text{ ms}$.
- **With PIO (4-byte word reads, ~50 cycles per MMIO read):**
  - Words to read = $\frac{100\text{ MB}}{4\text{ B}} = 25,000,000$ words.
  - CPU cycles spent copying = $25\times 10^6 \times 50 = 1.25 \times 10^9$ cycles $= \mathbf{0.42\text{ s}}$ (100% CPU core pegged!).
- **With DMA (64 KiB scatter-gather chunks, 1 interrupt per 64 KiB, ~3,000 cycles setup+ISR):**
  - Number of DMA transfers = $\frac{100\text{ MB}}{64\text{ KiB}} \approx 1,600$ transfers.
  - CPU cycles spent = $1,600 \times 3,000 = 4.8 \times 10^6$ cycles $= \mathbf{1.6\text{ ms}}$ out of $200\text{ ms}$ (**< 1% CPU utilization**!).

## 7. Advantages, Disadvantages & Trade-Offs
- **Interrupts:** Great CPU efficiency for slow/medium devices (HDDs, keyboards, 1GbE), but under 1M+ IOPS NVMe or 100GbE traffic, interrupt storms thrash CPU caches—solved by **NAPI** (hybrid interrupt + polling) or `io_uring` `IOPOLL`.
- **DMA:** Frees CPU for compute, but introduces **DMA cache-coherency** concerns (on non-coherent architectures, CPU caches must be flushed/invalidated before/after DMA) and **security risks** if a rogue PCIe device writes anywhere in RAM (solved by the **IOMMU**).

## 8. Comparison Table
| Mechanism | CPU Involvement | Best For | Weakness |
| :--- | :--- | :--- | :--- |
| **Polling + PIO** | 100% busy-wait + byte copy | Tiny bootloaders, ultra-low-latency spin loops | Burns CPU cycles |
| **Interrupt + PIO** | CPU copies every byte on IRQ | Legacy low-speed serial/GPIO devices | High CPU copy cost for bulk data |
| **Interrupt + DMA** | Setup + 1 IRQ per transfer | Standard HDDs, SATA SSDs, NICs | IRQ overhead at 1M+ IOPS |
| **Hybrid Polling + DMA** | Setup + poll completion ring | 100GbE NICs (NAPI), NVMe (`io_uring` `IOPOLL`) | Consumes dedicated polling core if spin-only |

## 9. Real-World Usage
- **Linux `io_uring` & NVMe `IOPOLL`:** Shared user/kernel submission and completion ring buffers in RAM allow NVMe drivers to DMA directly and poll completions without syscalls or interrupts.
- **Linux Network NAPI:** On packet arrival, the NIC raises 1 interrupt, then the kernel *disables* NIC interrupts and polls a batch of DMA'd packets in a loop to avoid interrupt storms.
- **VFIO & IOMMU:** Cloud hypervisors (KVM/QEMU) use the **IOMMU** (`VT-d` / `AMD-Vi`) to safely pass a physical NVMe or GPU directly to a guest VM without letting the VM DMA into host kernel memory.

## 10. Common Misconceptions
- **"Interrupts are always faster than polling."** -> False! Interrupts save *CPU utilization* on slow devices, but handling an interrupt (saving registers, entering kernel, running ISR, waking thread) costs ~1–5 µs. On a 10 µs NVMe read, polling is actually *lower latency* than interrupts!
- **"DMA transfers go through the CPU."** -> False. DMA controllers (or bus-mastering PCIe devices) talk directly to the memory controller over the system bus/PCIe root complex, bypassing CPU execution cores.
- **"A device driver runs in user space."** -> Usually false (most drivers are kernel modules for hardware access and interrupt handling), though microkernels and user-space frameworks like **DPDK** / **SPDK** / **FUSE** run drivers in user space for isolation or extreme poll-mode speed.

## 11. Quick Revision
- **Device Drivers** hide hardware register details behind uniform OS abstractions (`open`/`read`/`write`/`ioctl`).
- **MMIO** maps device registers into physical memory addresses; **Port I/O** uses special CPU instructions.
- **PIO** uses the CPU to copy every word; **DMA** lets hardware move blocks directly to/from RAM and interrupts the CPU once on completion.
- **Scatter-Gather DMA** transfers directly into non-contiguous physical pages without extra copies.
- **IOMMU** translates and restricts device DMA addresses, protecting RAM from buggy/malicious devices and enabling VM passthrough.
- **Hybrid Polling (NAPI / `IOPOLL`)** beats pure interrupts at million-IOPS/100GbE speeds by avoiding interrupt storms.
- **1-Minute Spoken Interview Answer:** "Device drivers are kernel modules that translate generic OS I/O calls into hardware register commands, typically via Memory-Mapped I/O. For data movement, Programmed I/O uses the CPU to copy every byte, which pegs the CPU on large transfers. Instead, modern systems use Direct Memory Access—the driver gives the device's DMA engine a physical memory address and length, letting the CPU run other threads while hardware transfers data directly into RAM and raises a single interrupt upon completion. Today, scatter-gather DMA handles non-contiguous pages, an IOMMU isolates device memory access for security and VM passthrough, and ultra-fast NVMe or 100-gigabit NICs often switch from interrupts to hybrid polling to avoid interrupt-storm overhead."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Programmed I/O (PIO) and Direct Memory Access (DMA)?</summary>

- **Concise Answer (2–5 sentences):** In PIO, the CPU explicitly executes instructions to copy every byte or word between device registers and RAM, keeping the CPU busy for the entire transfer. In DMA, the CPU only programs a DMA controller with the source, destination RAM address, and byte count; the DMA engine moves the data directly over the bus and interrupts the CPU once when finished.
- **Go Deeper:** DMA also frees the CPU to run other processes concurrently while the slow disk or network transfer occurs.
- **Likely Follow-Up:** Does DMA still contend with the CPU for anything? (Yes—memory bus/DRAM bandwidth, known as cycle stealing, though modern memory controllers handle this smoothly.)
- **Common Trap:** Saying DMA eliminates the CPU completely (the CPU still sets up the DMA descriptor and handles the completion interrupt/poll).
</details>

<details>
<summary>2. [Basic] Compare Polling vs. Interrupt-driven I/O. When is polling actually preferred?</summary>

- **Concise Answer (2–5 sentences):** Interrupt-driven I/O lets the CPU do other work until a device signals completion, making it far more efficient for slow devices (keyboards, HDDs). Polling busy-waits on a status register, wasting CPU cycles on slow devices—**but** on ultra-fast NVMe SSDs or 100GbE NICs (microsecond latency, millions of IOPS), polling avoids expensive interrupt/context-switch overhead and delivers lower tail latency.
- **Go Deeper:** Modern kernels use **hybrid** approaches (like Linux NAPI): take 1 interrupt to wake up, then poll a batch of completions before re-arming interrupts.
- **Likely Follow-Up:** What is "interrupt coalescing"? (Hardware waiting briefly to batch multiple completions into a single interrupt, trading tiny latency for much lower CPU overhead.)
- **Common Trap:** Claiming polling is always bad.
</details>

<details>
<summary>3. [Intermediate] What is Memory-Mapped I/O (MMIO) vs. Port-Mapped I/O?</summary>

- **Concise Answer (2–5 sentences):** Port-Mapped I/O assigns devices a separate address space accessed via dedicated CPU instructions (`in`/`out` on x86). Memory-Mapped I/O maps device control registers into the normal physical RAM address space, allowing the CPU to use standard `load`/`store` instructions (with caching disabled for those pages).
- **Go Deeper:** MMIO is universal across ARM, RISC-V, and modern PCIe devices because it needs no special instructions and works cleanly with CPU protection/paging.
- **Likely Follow-Up:** Why must MMIO pages be mapped *uncacheable* in the page table? (Otherwise, CPU writes to a device control register would sit in L1 cache instead of reaching the device, or reads would return stale cached status!)
- **Common Trap:** Confusing MMIO (hardware device registers) with `mmap()` (mapping a disk file into virtual memory).
</details>

<details>
<summary>4. [Intermediate] What is Scatter-Gather DMA, and why is it essential for virtual memory?</summary>

- **Concise Answer (2–5 sentences):** A user buffer that looks contiguous in *virtual* memory (e.g., 64 KiB) is usually scattered across 16 non-contiguous 4 KiB *physical* RAM frames. Scatter-Gather DMA accepts an array of `(physical_address, length)` descriptors so the device can transfer directly into/out of those scattered physical pages in one operation—avoiding allocating huge contiguous physical buffers or copying through a bounce buffer.
- **Go Deeper:** The kernel must also **pin** (`mlock`/page-pin) those physical pages before starting DMA so the page-replacement daemon doesn't swap them out mid-transfer!
- **Likely Follow-Up:** What happens if a 32-bit PCI device can't address RAM above 4 GiB? (The kernel uses a **bounce buffer** / SWIOTLB below 4 GiB and copies to/from the target page.)
- **Common Trap:** Thinking DMA uses virtual addresses directly without an IOMMU.
</details>

<details>
<summary>5. [Intermediate] What is an IOMMU, and what two problems does it solve?</summary>

- **Concise Answer (2–5 sentences):** An IOMMU (Input-Output Memory Management Unit, e.g., Intel VT-d / AMD-Vi) sits between PCIe devices and RAM, translating device I/O virtual addresses (IOVAs) to physical RAM addresses—just like the CPU's MMU does for processes. It solves **security/isolation** (preventing a buggy or malicious device from DMA-reading/writing arbitrary kernel memory) and enables **safe VM device passthrough** (giving a guest VM direct control of a physical GPU or NVMe).
- **Go Deeper:** Without an IOMMU, any Thunderbolt/PCIe device with bus-mastering DMA could bypass OS permissions and read all physical RAM.
- **Likely Follow-Up:** Does the IOMMU add latency? (Yes, a small translation overhead, mitigated by an IOTLB—I/O Translation Lookaside Buffer.)
- **Common Trap:** Confusing the CPU MMU with the IOMMU.
</details>

<details>
<summary>6. [Intermediate] Why do Linux device drivers split interrupt handling into a "Top Half" and a "Bottom Half"?</summary>

- **Concise Answer (2–5 sentences):** When an interrupt fires, further interrupts on that line (or CPU) may be masked, so the **Top Half (ISR)** must do only the bare minimum work—acknowledging the hardware and queuing a job—in microseconds. Heavy work (processing network packets, waking threads, completing block I/O) is deferred to the **Bottom Half** (`softirq`, tasklet, or threaded IRQ) with interrupts re-enabled so the system stays responsive.
- **Go Deeper:** Top halves run in interrupt context and **cannot sleep/block** (cannot acquire sleeping mutexes or allocate blocking memory).
- **Likely Follow-Up:** What happens if a driver sleeps inside a Top Half? (Kernel panic / deadlock!)
- **Common Trap:** Thinking the entire I/O completion happens inside the disabled-interrupt ISR.
</details>

<details>
<summary>7. [Advanced] What is the "DMA Cache Coherency" problem?</summary>

- **Concise Answer (2–5 sentences):** On some architectures (especially ARM/embedded SoCs without hardware I/O coherency), DMA writes directly to main RAM *without* updating or invalidating the CPU's L1/L2 caches. If the CPU previously cached that buffer, it will read stale data after DMA completes; conversely, dirty CPU cache lines might not be flushed to RAM before an outbound DMA read. Drivers must use DMA-coherent allocations or explicit cache flush/invalidate barriers (`dma_sync_*`).
- **Go Deeper:** On x86, PCIe DMA is hardware cache-coherent (snooping CPU caches), so drivers rarely need manual cache flushes there—making bugs when porting x86 drivers to ARM common!
- **Likely Follow-Up:** Why do we also need `volatile` / memory barriers around DMA descriptor rings? (To prevent the compiler or out-of-order CPU from updating the "doorbell" register before the descriptor is written to RAM.)
- **Common Trap:** Assuming all CPUs automatically snoop DMA traffic.
</details>

<details>
<summary>8. [Basic] Distinguish between a Block Device and a Character Device in Unix/Linux.</summary>

- **Concise Answer (2–5 sentences):** A **character device** transfers an unbuffered stream of bytes sequentially (e.g., keyboards, mice, `/dev/tty`, `/dev/urandom`) and does not support random seeking. A **block device** transfers data in fixed-size addressable blocks (e.g., 512 B or 4 KiB on HDDs, SSDs, `/dev/nvme0n1`), supports random seeking, and is typically buffered through the OS page/buffer cache.
- **Go Deeper:** Network interfaces (NICs) are a third category in Linux—packet-oriented sockets rather than `/dev` nodes.
- **Likely Follow-Up:** Can you read a block device like `/dev/sda` directly? (Yes, with root privileges, bypassing the filesystem—useful for `dd` or raw DBs, though risky.)
- **Common Trap:** Saying character devices are always slower than block devices (they differ by *interface semantics*, not necessarily speed).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A 100 Gbps NIC receives **10 million small packets per second**. If each packet triggered a hardware interrupt costing **1 µs** of CPU time, how many CPU cores would be consumed just handling interrupts?
- **Solution:**
  - $10,000,000\text{ IRQs/s} \times 1\ \mu\text{s/IRQ} = 10\text{ seconds of CPU time per second}$ = **10 full CPU cores** burned purely on interrupts! (This illustrates why NAPI batching/polling and RSS multi-queue are mandatory at 100 GbE.)

**Problem 2:** A user-space buffer of **12 KiB** spans 3 non-contiguous 4 KiB physical frames (`0x20000`, `0x55000`, `0x12000`). How does DMA transfer this buffer in one I/O?
- **Solution:** The driver constructs a **3-entry Scatter-Gather list**: `[(0x20000, 4096), (0x55000, 4096), (0x12000, 4096)]`, pins all three frames in RAM, and hands the list's physical address to the device's DMA engine.

## 14. Further Reading
- [OSTEP Chapter 36: I/O Devices](https://pages.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf)
- [Linux Kernel DMA API Documentation](https://docs.kernel.org/core-api/dma-api.html)

---
**Navigation:** [Previous: SSD vs. HDD](./07-ssd-vs-hdd.md) | [Module Index](./README.md) | [Next: Page Cache and Buffering](./09-page-cache-and-buffering.md)
