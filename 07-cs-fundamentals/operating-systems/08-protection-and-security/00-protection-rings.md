# Protection Rings and Privilege Levels

> **Summary:** **Protection rings** are hardware-enforced CPU privilege levels (such as x86 Ring 0–Ring 3 or ARM EL0–EL3) that isolate untrusted user applications from the OS kernel, hypervisor, and firmware.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Beginner |
| **Prerequisites** | [Module 00: Foundations](../00-foundations/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–25 min |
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
**Protection rings** are hierarchical privilege domains enforced directly by the CPU hardware. On classic x86, there are four rings (**Ring 0** = most privileged kernel mode, **Ring 3** = least privileged user mode, with Rings 1 and 2 historically unused by modern OSes), alongside **Ring -1** (hypervisor/VMX root) and **Ring -2** (SMM). On ARM64, the equivalent hierarchy is **Exception Levels (EL0–EL3)**. Every instruction fetch, memory access, and privileged CPU instruction is checked against the processor's Current Privilege Level (CPL).

## 2. Why It Exists
Without hardware privilege separation, any buggy or malicious user program could:
- Overwrite kernel memory, page tables, or other processes' data.
- Disable interrupts (`cli`) and hang the entire machine in an infinite loop.
- Issue raw disk/NIC DMA commands directly, bypassing file permissions and firewalls.

Hardware rings guarantee that user programs can only request privileged services through controlled **system call** gates (`syscall` / `svc`).

## 3. Intuition & Analogy
Think of a **nuclear power plant**:
- **Ring 3 (User Mode):** Visitors in the observation lobby—they can walk around their designated room, press an intercom button (**system call**) to ask an operator for information, and cannot touch any valves.
- **Ring 0 (Kernel Mode):** Certified control-room engineers—they have keys to the reactor controls, memory page tables, and hardware switches.
- **Ring -1 (Hypervisor):** The regional grid inspector overseeing multiple independent power plants (VMs) running on the same site.

## 4. How It Works

```mermaid
flowchart TD
    R3["Ring 3 / EL0: User Space (Apps, Browser, DB)"] -->|"syscall / svc / trap"| R0["Ring 0 / EL1: OS Kernel & Drivers"]
    R0 -->|"vmcall / hvc (if virtualized)"| RM1["Ring -1 / EL2: Hypervisor (KVM, Xen, Hyper-V)"]
    RM1 --> HW["Hardware (CPU, MMU, RAM, PCIe)"]
    R0 -.->|"Direct Hardware if bare metal"| HW
```

### How Hardware Enforces Rings
1. **Current Privilege Level (CPL):** On x86, stored in the low 2 bits of the `CS` (Code Segment) register (`0` = Kernel, `3` = User). On ARM64, stored in `CurrentEL`.
2. **Privileged Instructions:** Instructions like `lgdt`, `lidt`, `mov cr3` (changing page tables), `hlt`, `in`/`out` (if `IOPL < CPL`) trigger a **General Protection Fault (`#GP`)** if executed in Ring 3.
3. **Page Table Protection (`U/S` bit):** Every virtual memory page table entry has a **User/Supervisor (`U/S`)** bit. Kernel pages have `U/S = 0` (Supervisor-only); if Ring 3 tries to read/write/execute them, the MMU raises a **Page Fault (`#PF`)**.
4. **Controlled Transitions:** User code enters Ring 0 *only* at OS-configured entry points via `syscall`/`sysenter` (x86) or `svc` (ARM) or hardware interrupts/exceptions—never by jumping to an arbitrary kernel address.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Ring 0 (Kernel Mode)** | Highest standard OS privilege level with unrestricted access to hardware, page tables, and privileged CPU instructions. |
| **Ring 3 (User Mode)** | Unprivileged execution mode for applications; restricted to user-mapped virtual memory and non-privileged instructions. |
| **CPL (Current Privilege Level)** | Hardware state indicating which privilege ring the CPU is currently executing in. |
| **U/S Bit (User/Supervisor)** | Page-table entry bit preventing Ring 3 code from accessing Ring 0 memory pages. |
| **SMAP / SMEP** | x86 CPU security features preventing Ring 0 from executing (`SMEP`) or reading/writing (`SMAP`) Ring 3 user pages inadvertently. |
| **Exception Levels (EL0–EL3)** | ARM64's privilege hierarchy: EL0 (App), EL1 (OS Kernel), EL2 (Hypervisor), EL3 (Secure Monitor / TrustZone). |

## 6. Worked Example / Numerical
**Tracing a `read(fd, buf, 4096)` Ring Transition:**
1. User process executes in **Ring 3 (`CPL = 3`)** and places syscall number `0` (`SYS_read`) in `RAX` (x86-64 Linux ABI) and arguments in `RDI`, `RSI`, `RDX`.
2. Process executes `syscall`:
   - CPU saves return `RIP` into `RCX` and `RFLAGS` into `R11`.
   - CPU switches `CPL` from `3` $\to$ **`0`** and jumps to the kernel's `LSTAR` MSR entry point.
3. Kernel validates `fd` and checks that `buf` (`RSI` to `RSI + 4096`) lies in valid Ring 3 user space (not a kernel address!).
4. Under **SMAP** (Supervisor Mode Access Prevention), the kernel temporarily enables user-memory access (`STAC`), copies data via `copy_to_user()`, and re-enables SMAP (`CLAC`).
5. Kernel executes `sysretq`:
   - CPU restores `CPL` from `0` $\to$ **`3`**, restores `RIP` and `RFLAGS`, and resumes user code.

## 7. Advantages, Disadvantages & Trade-Offs
- **Hardware Isolation:** Enforced at every instruction cycle with zero software emulation cost; prevents one crashed app from crashing the OS or reading kernel secrets.
- **Mode-Switch Overhead:** Crossing Ring 3 $\leftrightarrow$ Ring 0 via `syscall`/`sysret` (plus **KPTI** page-table switches on Meltdown-affected CPUs) costs ~100–1,000+ CPU cycles, motivating batching APIs like `io_uring` and `vDSO`.
- **Two-Ring Reality:** Having 4 rings (0–3) wasn't portable to RISC architectures (which had 2 modes), so Linux/Windows use only Ring 0 and Ring 3—meaning all kernel drivers share Ring 0 unless microkernel/user-space drivers are used.

## 8. Comparison Table
| Privilege Tier | x86 Name | ARM64 Name | Typical Software |
| :--- | :--- | :--- | :--- |
| **Application** | Ring 3 | EL0 | Browsers, databases, user binaries |
| **Driver / Service (Legacy)** | Ring 1 / Ring 2 | *(None)* | Unused by modern Linux/Windows (historically OS/2) |
| **OS Kernel** | Ring 0 | EL1 | Linux kernel, Windows `ntoskrnl.exe`, device drivers |
| **Hypervisor** | Ring -1 (VMX Root) | EL2 | KVM, Xen, VMware ESXi, Hyper-V |
| **Firmware / Secure Monitor** | Ring -2 (SMM) | EL3 | UEFI SMM, ARM TrustZone Secure Monitor |

## 9. Real-World Usage
- **Linux & Windows:** Both use a 2-ring model (**Ring 0** for kernel + drivers, **Ring 3** for all user processes) for portability across x86 and ARM.
- **SMEP & SMAP (x86) / PXN & PAN (ARM):** Enabled by default in modern kernels so even if a kernel bug dereferences a user-space pointer, the CPU blocks executing or accessing Ring 3 pages from Ring 0.
- **vDSO (Virtual Dynamic Shared Object):** Linux maps a tiny read-only kernel page into Ring 3 so `gettimeofday()` / `clock_gettime()` run in **Ring 3** with zero Ring 0 transition!

## 10. Common Misconceptions
- **"Linux uses all four x86 rings (0, 1, 2, 3)."** -> False. Linux, macOS, and Windows use **only Ring 0 and Ring 3** because RISC CPUs (ARM, MIPS, RISC-V) historically only had 2 privilege modes (though ARM64 adds EL2/EL3 for hypervisor/firmware).
- **"Device drivers run in Ring 1 or Ring 2."** -> False in modern monolithic/hybrid OSes (Linux/Windows). Third-party kernel drivers run in **Ring 0**, which is why a buggy GPU or antivirus driver can cause a kernel panic or BSOD!
- **"Virtualization runs the guest OS kernel in Ring 0 directly."** -> Historically tricky! Before Intel VT-x / AMD-V ("Ring -1"), x86 hypervisors used binary translation or paravirtualization (running guest kernel in Ring 1). With VT-x/AMD-V, the guest kernel runs in *VMX non-root Ring 0*, cleanly trapped by the hypervisor in *VMX root*.

## 11. Quick Revision
- **Protection rings** are CPU-enforced privilege levels isolating user apps (Ring 3 / EL0) from the OS kernel (Ring 0 / EL1).
- Hardware enforces rings via **CPL**, **privileged instructions** (`#GP` fault in Ring 3), and **page-table `U/S` bits** (`#PF` fault).
- Transitions happen strictly via **syscalls (`syscall`/`svc`)**, **interrupts**, or **exceptions**—never arbitrary jumps.
- Modern OSes use **2 rings** (0 and 3) for portability; **hypervisors** sit below Ring 0 (VMX root / EL2).
- **SMEP/SMAP** prevent Ring 0 from accidentally executing or accessing Ring 3 memory.
- **1-Minute Spoken Interview Answer:** "Protection rings are hardware-enforced CPU privilege levels that isolate unprivileged applications from the operating system kernel and hardware. On x86, Ring 0 is kernel mode and Ring 3 is user mode—mirroring ARM64's EL1 and EL0—while hypervisors operate in an even more privileged virtualization tier like VMX root or EL2. The CPU enforces this boundary by restricting privileged instructions and marking kernel memory pages as supervisor-only in the MMU page tables. User programs can only enter Ring 0 through controlled gates like `syscall` or hardware interrupts, and modern CPUs add SMEP and SMAP to stop the kernel from inadvertently executing or touching user-space memory."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why do modern operating systems use only Ring 0 and Ring 3 even though x86 provides Rings 0–3?</summary>

- **Concise Answer (2–5 sentences):** Modern OSes like Linux and Windows must run across multiple CPU architectures (x86, ARM, RISC-V), most of which only provide two standard OS/user privilege modes (e.g., User vs. Supervisor). Using only Ring 0 and Ring 3 keeps the OS security model portable and avoids the segment-switching overhead of x86's legacy Rings 1 and 2.
- **Go Deeper:** On x86-64, segmentation is largely flattened anyway, and paging only has a single `User/Supervisor` bit (1 bit = 2 privilege levels: 0–2 are all "Supervisor" to the MMU, and 3 is "User"!).
- **Likely Follow-Up:** What about Ring -1? (Not an official architectural ring number, but the common name for Intel VT-x / AMD-V hypervisor root mode.)
- **Common Trap:** Saying Linux puts device drivers in Ring 1.
</details>

<details>
<summary>2. [Basic] What happens if a Ring 3 program tries to execute a privileged instruction or read a kernel memory address?</summary>

- **Concise Answer (2–5 sentences):** If a Ring 3 program executes a privileged instruction (like `hlt` or `mov cr3`), the CPU immediately raises a **General Protection Fault (`#GP`)** and traps into the kernel, which typically terminates the process (`SIGILL`/`SIGSEGV`). If it tries to read/write/execute a kernel page (where the page table `U/S` bit is `0`), the MMU raises a **Page Fault (`#PF`)** and the kernel sends `SIGSEGV`.
- **Go Deeper:** In both cases, the hardware prevents the instruction from completing, keeping the kernel intact.
- **Likely Follow-Up:** Can a user process *read* kernel memory if it knows the exact virtual address? (No—except via speculative-execution side-channels like Meltdown on unpatched CPUs, which KPTI mitigates by unmapping kernel pages in Ring 3!)
- **Common Trap:** Thinking the compiler checks for privileged instructions rather than the CPU hardware.
</details>

<details>
<summary>3. [Intermediate] How does a system call safely transition from Ring 3 to Ring 0 without letting user code jump anywhere in the kernel?</summary>

- **Concise Answer (2–5 sentences):** User code cannot specify a target jump address when executing `syscall` (or `svc`). Instead, the CPU jumps to a single fixed kernel entry address stored in a privileged Model-Specific Register (`IA32_LSTAR` on x86-64) that only Ring 0 can write at boot. The user only passes a syscall *number* in a register, which the kernel validates against its read-only `sys_call_table`.
- **Go Deeper:** The kernel also switches from the user stack pointer (`RSP`) to a dedicated per-thread kernel stack (`swapgs` + kernel stack lookup) so user-controlled stack memory cannot corrupt kernel execution.
- **Likely Follow-Up:** Why must the kernel switch to a separate kernel stack on `syscall`? (If the kernel used the user stack, another thread in the same process could race and modify kernel return addresses on that stack!)
- **Common Trap:** Thinking `syscall` is just a regular `call` instruction to a kernel function pointer.
</details>

<details>
<summary>4. [Intermediate] Explain SMEP and SMAP and why they exist.</summary>

- **Concise Answer (2–5 sentences):** **SMEP (Supervisor Mode Execution Prevention)** prevents the CPU in Ring 0 from executing code located on pages marked as User (`U/S = 1`). **SMAP (Supervisor Mode Access Prevention)** prevents Ring 0 from even reading or writing User pages unless explicitly and temporarily allowed via `STAC`/`CLAC`. They defend against kernel bugs where an attacker tricks the kernel into dereferencing or jumping to a user-controlled buffer.
- **Go Deeper:** ARM64 has the exact equivalents: **PXN** (Privileged Execute-Never) and **PAN** (Privileged Access Never).
- **Likely Follow-Up:** How does `copy_from_user()` work if SMAP blocks Ring 0 from reading Ring 3 pages? (It executes `STAC` to temporarily set `EFLAGS.AC`, copies the validated buffer, and executes `CLAC` immediately after.)
- **Common Trap:** Confusing SMEP/SMAP (protecting Ring 0 from Ring 3 pages) with NX/DEP (preventing execution of data pages in general).
</details>

<details>
<summary>5. [Intermediate] How do hypervisors fit into protection rings (Ring -1 / EL2)?</summary>

- **Concise Answer (2–5 sentences):** Hardware virtualization (Intel VT-x, AMD-V, ARM EL2) introduces an orthogonal **root vs. non-root** mode beneath Ring 0. The hypervisor runs in **VMX root mode** (often nicknamed "Ring -1"), while the guest OS kernel runs in **VMX non-root Ring 0** and guest apps run in **VMX non-root Ring 3**. Sensitive guest kernel actions trigger a **VM Exit** to the hypervisor without the guest kernel realizing it isn't on bare metal.
- **Go Deeper:** Before VT-x/AMD-V, x86 had 17 sensitive instructions that failed silently or misbehaved in Ring 1 instead of trapping—making classic "trap-and-emulate" impossible without binary translation.
- **Likely Follow-Up:** What is a VM Exit vs. a syscall? (A syscall transitions Ring 3 $\to$ Ring 0 inside the guest; a VM Exit transitions VMX non-root $\to$ VMX root hypervisor.)
- **Common Trap:** Thinking a guest OS kernel runs in Ring 3 on modern VT-x/AMD-V CPUs.
</details>

<details>
<summary>6. [Intermediate] What is the trade-off between Monolithic Kernels and Microkernels regarding protection rings?</summary>

- **Concise Answer (2–5 sentences):** In a **monolithic kernel** (Linux), the scheduler, VFS, network stack, and all device drivers run together in **Ring 0**, giving maximum speed (direct function calls, zero IPC) at the cost of a larger Trusted Computing Base (a driver bug crashes the whole kernel). In a **microkernel** (seL4, MINIX 3), only minimal IPC and scheduling run in Ring 0, while drivers and filesystems run in isolated **Ring 3** servers—improving fault isolation at the cost of extra Ring 3 $\leftrightarrow$ Ring 0 IPC overhead.
- **Go Deeper:** Modern Linux also supports **FUSE** (filesystems in user space) and **VFIO/DPDK** (drivers in user space) to get microkernel-like isolation or bypass overhead selectively.
- **Likely Follow-Up:** How does eBPF safely extend Linux Ring 0 without full kernel-module risk? (The kernel's eBPF verifier statically proves termination, bounded loops, and memory safety before JIT-compiling the bytecode.)
- **Common Trap:** Claiming microkernels don't use Ring 0 at all (the microkernel core itself still runs in Ring 0).
</details>

<details>
<summary>7. [Advanced] What is KPTI (Kernel Page-Table Isolation), and what hardware issue motivated it?</summary>

- **Concise Answer (2–5 sentences):** Historically, kernels mapped both user space and kernel space in every process's page table (relying on the `U/S = 0` bit to block Ring 3 access) so `syscall` didn't need a TLB-flushing `CR3` switch. Speculative-execution side-channel vulnerabilities (**Meltdown**) showed that out-of-order CPUs could speculatively read `U/S = 0` kernel pages before the privilege check retired. **KPTI** splits the page tables so Ring 3 only maps a minimal trampoline of kernel pages, switching `CR3` on every syscall/interrupt at a measurable performance cost.
- **Go Deeper:** Modern CPUs with hardware Meltdown fixes (`RDCL_NO`) and **PCID** (Process-Context Identifiers) avoid full TLB flushes or disable KPTI safely.
- **Likely Follow-Up:** How does PCID reduce KPTI overhead? (PCID tags TLB entries with an address-space ID so switching `CR3` doesn't invalidate cached user/kernel TLB translations.)
- **Common Trap:** Confusing KPTI (mitigating Meltdown) with ASLR (randomizing address layout).
</details>

<details>
<summary>8. [Basic] How does `vDSO` avoid Ring 3 $\to$ Ring 0 overhead for certain syscalls?</summary>

- **Concise Answer (2–5 sentences):** `vDSO` (virtual Dynamic Shared Object) is a small shared library page mapped read-only by the kernel into every user process's Ring 3 address space. Read-only syscalls like `clock_gettime()` or `getpid()` read kernel-updated memory (e.g., the current time variables) directly in **Ring 3** without executing a `syscall` instruction or entering Ring 0.
- **Go Deeper:** You can see `[vdso]` in any Linux process's `/proc/<pid>/maps`.
- **Likely Follow-Up:** Why can't `read()` or `open()` use `vDSO`? (They mutate kernel state, check permissions, and interact with hardware—requiring Ring 0.)
- **Common Trap:** Thinking `vDSO` gives user processes write access to kernel memory (it is strictly read-only!).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A user-space program on x86-64 tries to run `mov cr3, rax` (to change the page table base register) and also tries to read virtual address `0xffff888000001000` (a kernel direct-map address). What two hardware exceptions are triggered, and in which ring is the handler executed?
- **Solution:**
  1. `mov cr3, rax` in Ring 3 triggers a **General Protection Fault (`#GP`)** because `mov cr3` is a privileged instruction (`CPL != 0`).
  2. Reading `0xffff888000001000` triggers a **Page Fault (`#PF`)** (or `U/S` violation if mapped, or not-present under KPTI).
  3. Both exception handlers execute in **Ring 0** (the OS kernel's Interrupt Descriptor Table handlers), which deliver `SIGILL`/`SIGSEGV` to terminate the offending Ring 3 process.

**Problem 2:** If a syscall round-trip takes **400 CPU cycles** on a 4 GHz CPU, how much time is spent purely in mode-switching if a program makes **2 million** 1-byte `read()` calls vs. **1,000** 2 KiB `read()` calls?
- **Solution:**
  - 2M calls: $2\times 10^6 \times 400 = 8\times 10^8\text{ cycles} = \frac{8\times 10^8}{4\times 10^9\text{ Hz}} = \mathbf{200\text{ ms}}$ pure mode-switch overhead!
  - 1,000 calls: $1,000 \times 400 = 4\times 10^5\text{ cycles} = \mathbf{0.1\text{ ms}}$ ($2,000\times$ less overhead).

## 14. Further Reading
- [OSDev Wiki: Security & Protection Rings](https://wiki.osdev.org/Security)
- [Linux Kernel `x86` Entry & KPTI Documentation](https://docs.kernel.org/arch/x86/pti.html)
- [ARM Architecture Exception Levels Overview](https://developer.arm.com/documentation/102412/latest/Privilege-and-Exception-levels)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Access Control and Linux Permissions](./01-access-control-and-linux-permissions.md)
