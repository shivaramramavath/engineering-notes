# Hypervisors (Type 1 vs Type 2 & Hardware Virtualisation)

> **Summary:** A hypervisor (Virtual Machine Monitor) multiplexes physical CPU, memory, and I/O across multiple isolated Virtual Machines using either bare-metal execution (Type 1) or a host operating system (Type 2).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [VMs vs Containers](./00-vms-vs-containers.md), [Protection Rings](../08-protection-and-security/README.md) |
| **Interview Importance** | Editorial judgement: Common |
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
A **hypervisor**—also called a **Virtual Machine Monitor (VMM)**—is the software or firmware layer that creates, schedules, and isolates Virtual Machines.
- **Type 1 (Bare-Metal) Hypervisor:** Runs directly on physical hardware without an underlying general-purpose OS (e.g., VMware ESXi, Xen, Microsoft Hyper-V, Linux KVM).
- **Type 2 (Hosted) Hypervisor:** Runs as a normal application on top of an existing Host OS (e.g., VirtualBox, VMware Workstation, QEMU without KVM).

---

## 2. Why It Exists
An operating system kernel assumes it owns the entire machine—it expects to run in **Ring 0** (highest CPU privilege), program the MMU page tables (`CR3`), and handle hardware interrupts directly. If two OSes try to run on the same CPU simultaneously without a referee, they overwrite each other's page tables and interrupt vectors. The hypervisor acts as that referee, trapping privileged operations and presenting each Guest OS with the illusion of dedicated hardware.

---

## 3. Intuition & Analogy
- **Type 1 Hypervisor = Air Traffic Control Tower at the Airport:** The tower directly manages every runway and airspace slot (CPU/RAM/I/O) with zero middlemen. Maximum efficiency and reliability.
- **Type 2 Hypervisor = A Flight Simulator Running Inside a Training Room:** The simulator must ask the building's manager (Host OS) for electricity, scheduling, and display access before it can run simulated flights. Convenient to install on a laptop, but adds an extra layer of latency.

---

## 4. How It Works
Modern x86 CPUs provide **hardware-assisted virtualisation** (**Intel VT-x** and **AMD-V**), adding a new privilege dimension: **VMX Root Mode** (for the hypervisor) and **VMX Non-Root Mode** (for the Guest OS). Inside Non-Root mode, the Guest OS still runs in its own Ring 0, while guest apps run in Ring 3—solving the classic "trap-and-emulate" problem on x86.

```mermaid
flowchart LR
    GuestApp["Guest App (Non-Root Ring 3)"] -->|"Syscall"| GuestOS["Guest OS (Non-Root Ring 0)"]
    GuestOS -->|"Privileged op / I/O -> VM-Exit"| VMM["Hypervisor (VMX Root Mode)"]
    VMM -->|"Emulate / Schedule -> VM-Entry"| GuestOS
    VMM -->|"Direct hardware access"| HW["Physical CPU / RAM / NIC"]
```

1. **VM-Entry:** The hypervisor loads the guest's CPU state from a **VMCS (Virtual Machine Control Structure)** and switches the CPU into VMX Non-Root mode.
2. **Direct Execution:** Guest user code and most guest kernel code execute natively on the physical CPU at near-100% speed.
3. **VM-Exit:** When the guest executes a sensitive instruction (e.g., `CPUID`, `HLT`, MMIO device access, or `IN`/`OUT` port I/O), the CPU hardware automatically saves guest state into the VMCS and traps to the hypervisor in VMX Root mode.
4. **Memory Virtualisation (EPT / NPT):** **Extended Page Tables (Intel EPT)** / **Nested Page Tables (AMD NPT)** let the hardware MMU translate `Guest Virtual Address -> Guest Physical Address -> Host Physical Address` in two dimensions without a VM-exit on every guest page-table update.
5. **Paravirtualisation (`virtio`):** Instead of emulating slow legacy hardware (like an Intel e1000 NIC), the guest uses **paravirtualised drivers** (`virtio-net`, `virtio-blk`) that communicate with the hypervisor via shared-memory ring buffers, drastically cutting VM-exits.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **VMM (Virtual Machine Monitor)** | Formal term for the hypervisor layer managing VM CPU, memory, and devices. |
| **VMX Root / Non-Root Mode** | Hardware execution modes in Intel VT-x separating hypervisor privilege from guest OS privilege. |
| **VM-Exit / VM-Entry** | Hardware context switch between a running VM (Non-Root) and the hypervisor (Root). |
| **EPT / NPT** | Hardware two-dimensional page-table walk translating Guest Virtual -> Guest Physical -> Host Physical addresses. |
| **Full Virtualisation** | Guest OS runs unmodified, unaware it is virtualised (hardware or binary translation handles traps). |
| **Paravirtualisation** | Guest OS or drivers (`virtio`) are hypervisor-aware and use explicit hypercalls/ring buffers for speed. |
| **Hypercall** | Explicit trap from a Guest OS to the hypervisor (analogous to a syscall from user space to OS). |
| **SR-IOV** | PCIe hardware feature allowing a physical NIC/GPU to expose multiple virtual functions directly to VMs. |

---

## 6. Worked Example / Numerical
**Scenario:** Compare the CPU overhead of **legacy emulated I/O** vs **paravirtualised (`virtio`) batching** for a VM sending **100,000 network packets/sec** on a **3.0 GHz** CPU (1 cycle = $0.333\text{ ns}$).
- Suppose one **VM-exit + VM-entry + hypervisor handling** costs **3,000 CPU cycles** ($1.0\ \mu\text{s}$).
- **Case A (Legacy emulated NIC):** Each packet triggers **2 VM-exits** (register write + interrupt ack) = **200,000 VM-exits/sec**.
- **Case B (`virtio` shared-memory ring buffer):** Batching processes **16 packets per notification** = **12,500 VM-exits/sec**.

**Step 1 — Case A CPU Time Spent in VM-Exits:**
$$\text{Time}_A = 200,000 \times 1.0\ \mu\text{s} = 200,000\ \mu\text{s} = 0.20\text{ s per second} = \mathbf{20\%\text{ of 1 CPU core}}$$

**Step 2 — Case B CPU Time Spent in VM-Exits:**
$$\text{Time}_B = 12,500 \times 1.0\ \mu\text{s} = 12,500\ \mu\text{s} = 0.0125\text{ s per second} = \mathbf{1.25\%\text{ of 1 CPU core}}$$

**Result:** Paravirtualised I/O reduces hypervisor trap overhead by **16x** (from 20% to 1.25% of a core).

---

## 7. Advantages, Disadvantages & Trade-Offs
| Type | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Type 1 (Bare-Metal)** | Minimal overhead; direct hardware scheduling; enterprise-grade reliability and security. | Dedicated server setup; harder to use on a personal desktop alongside daily apps. | Best for data centres and clouds; sacrifices desktop convenience. |
| **Type 2 (Hosted)** | Easy to install like any app; shares desktop peripherals (Wi-Fi, audio, display) effortlessly. | Extra scheduling/I/O hop through Host OS; higher latency and jitter. | Best for local dev/testing; sacrifices bare-metal predictability. |

---

## 8. Comparison Table
| Dimension | Type 1 Hypervisor | Type 2 Hypervisor |
| :--- | :--- | :--- |
| **Execution Layer** | Directly on physical hardware | On top of a Host OS |
| **Examples** | VMware ESXi, Xen, Hyper-V, Linux KVM | VirtualBox, VMware Workstation, Parallels |
| **CPU/RAM Scheduling** | Managed directly by hypervisor | Delegated to Host OS scheduler/allocator |
| **Performance Overhead** | Very low (~1–5% with VT-x + EPT + virtio) | Moderate (~5–15% due to Host OS layer) |
| **Primary Use Case** | Cloud data centres, production servers | Developer laptops, OS testing, education |

---

## 9. Real-World Usage
- **Linux KVM (Kernel-based Virtual Machine):** Turns the Linux kernel itself into a Type 1 hypervisor (`/dev/kvm`) while using QEMU in user space for device emulation. Powers OpenStack, Proxmox, and major cloud providers.
- **AWS Nitro:** Offloads hypervisor I/O, networking, and security management onto dedicated Nitro hardware cards so the main CPU runs customer VMs with near-bare-metal performance.
- **Microsoft Hyper-V:** Powers Azure VMs and also underlies Windows 11's **WSL 2** and **Virtualization-Based Security (VBS)**.

---

## 10. Common Misconceptions
1. **"KVM is a Type 2 hypervisor because Linux is installed."** — Misleading/False. Once the `kvm.ko` kernel module is loaded, the Linux kernel *is* the bare-metal hypervisor running in VMX Root mode, scheduling vCPUs directly via the Linux CFS scheduler. Most engineers classify KVM as **Type 1** (or hybrid Type 1).
2. **"Hypervisors always emulate every CPU instruction."** — False. With VT-x/AMD-V, normal unprivileged and most guest-kernel instructions execute **directly** on the physical CPU without emulation.
3. **"Type 2 hypervisors cannot use VT-x/AMD-V."** — False. Modern Type 2 hypervisors (like VirtualBox) use VT-x/AMD-V when available; they are still Type 2 because they depend on the Host OS for scheduling and device I/O.

---

## 11. Quick Revision
- **Type 1** runs on bare metal (ESXi, Xen, Hyper-V, KVM); **Type 2** runs on a Host OS (VirtualBox, VMware Workstation).
- **Intel VT-x / AMD-V** add VMX Root (hypervisor) and Non-Root (guest) modes so unmodified Guest OSes run safely in Ring 0.
- **VM-exit** traps sensitive guest instructions to the hypervisor; **VM-entry** resumes the guest.
- **EPT / NPT** accelerates 2D memory translation (`GVA -> GPA -> HPA`) in hardware.
- **Paravirtualisation (`virtio`)** uses shared-memory ring buffers to slash VM-exit overhead on network and disk I/O.
- **SR-IOV** gives a VM direct hardware access to a slice of a physical NIC/GPU.

- **1-Minute Spoken Interview Answer:** "A hypervisor is the layer that multiplexes physical hardware across multiple Virtual Machines. A Type 1 hypervisor—like ESXi, Xen, Hyper-V, or Linux KVM—runs directly on bare metal, whereas a Type 2 hypervisor—like VirtualBox—runs as an application on top of a host OS. Modern CPUs accelerate both using hardware extensions like Intel VT-x and AMD-V, which separate the hypervisor in VMX Root mode from the guest OS in Non-Root mode. Most guest instructions execute natively on the CPU, and only sensitive operations trigger a VM-exit to the hypervisor. To keep I/O and memory fast, hypervisors use hardware Extended Page Tables for address translation and paravirtualised drivers like virtio to batch I/O and minimise VM-exits."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] What is the difference between a Type 1 and a Type 2 hypervisor?</summary>

- **Concise Answer (2–5 sentences):** A Type 1 (bare-metal) hypervisor runs directly on physical hardware and manages CPU, memory, and I/O itself (e.g., ESXi, Hyper-V, Xen). A Type 2 (hosted) hypervisor runs as a process inside a general-purpose Host OS like Windows or macOS (e.g., VirtualBox, VMware Workstation).
- **Go Deeper:** Type 1 avoids an extra OS scheduling and I/O layer, making it standard for production data centres, while Type 2 is convenient for desktop testing.
- **Likely Follow-Up:** Give two examples of each. *Type 1: ESXi, KVM, Xen, Hyper-V. Type 2: VirtualBox, VMware Workstation.*
- **Common Trap:** Calling KVM purely Type 2 just because you see a Linux user space.
</details>

<details>
<summary>2. [Basic] Why couldn't early x86 CPUs virtualise cleanly without hardware extensions like Intel VT-x?</summary>

- **Concise Answer (2–5 sentences):** Early x86 was not "Popek-Goldberg virtualisable": roughly 17 sensitive instructions (like `SGDT`, `SIDT`, or `POPF`) could execute in unprivileged Ring 3 without trapping, silently returning host state or failing instead of notifying the hypervisor.
- **Go Deeper:** Before VT-x (2005) and AMD-V (2006), VMware had to use **binary translation**—scanning guest kernel code at runtime and rewriting sensitive instructions into safe traps.
- **Likely Follow-Up:** How did VT-x fix this? *By introducing VMX Root and Non-Root modes so the guest OS runs in Non-Root Ring 0 while the hypervisor intercepts sensitive events via VM-exits.*
- **Common Trap:** Thinking x86 virtualisation was impossible before VT-x; it was possible via binary translation or paravirtualisation (early Xen), just slower and more complex.
</details>

<details>
<summary>3. [Intermediate] What happens during a VM-exit and why do hypervisors try to minimise them?</summary>

- **Concise Answer (2–5 sentences):** A VM-exit is a hardware-triggered transition from the guest VM (VMX Non-Root) to the hypervisor (VMX Root) when the guest performs a privileged or emulated operation. It is expensive—costing hundreds to thousands of CPU cycles—because CPU state must be saved to the VMCS, hypervisor state restored, and TLB/cache locality disrupted.
- **Go Deeper:** High-frequency I/O or timer interrupts can cause tens of thousands of VM-exits per second if not batched.
- **Likely Follow-Up:** How do you reduce VM-exits for disk and network I/O? *Use paravirtualised drivers (`virtio`), interrupt coalescing, or hardware passthrough (SR-IOV).*
- **Common Trap:** Confusing a VM-exit with a normal OS context switch between two processes.
</details>

<details>
<summary>4. [Intermediate] Explain Full Virtualisation vs Paravirtualisation.</summary>

- **Concise Answer (2–5 sentences):** In full virtualisation, the Guest OS is completely unmodified and believes it is running on real hardware; the hypervisor traps and emulates everything transparently. In paravirtualisation, the Guest OS (or its drivers, like `virtio`) is modified to know it is virtualised and communicates with the hypervisor via efficient hypercalls and shared-memory ring buffers.
- **Go Deeper:** Pure paravirtualisation (e.g., original Xen) required patching the guest kernel, which prevented running closed-source Windows guests. Modern systems use hardware full virtualisation for CPU/RAM plus paravirtualised `virtio` drivers for I/O.
- **Likely Follow-Up:** What is `virtio`? *A standard paravirtualised I/O framework (for disk, network, ballooning) supported out-of-the-box by Linux and installable on Windows.*
- **Common Trap:** Saying paravirtualisation requires rewriting the application code; it only affects OS drivers/kernel.
</details>

<details>
<summary>5. [Intermediate] How does EPT (Extended Page Tables) speed up VM memory access?</summary>

- **Concise Answer (2–5 sentences):** Without EPT, the hypervisor had to maintain "shadow page tables" in software and trap every guest page-table modification via a VM-exit. With EPT (or AMD NPT), the hardware MMU walks both the guest page table (`GVA -> GPA`) and the hypervisor's EPT (`GPA -> HPA`) automatically without hypervisor intervention.
- **Go Deeper:** A TLB miss in a 4-level guest page table + 4-level EPT can require up to $4 \times 4 + 4 + 4 = 24$ memory accesses in the worst case, which is why **huge pages** (2 MB / 1 GB) and **VPID** (tagged TLBs) are heavily used in VMs.
- **Likely Follow-Up:** What is the 2D walk worst-case formula? *For $m$-level guest PT and $n$-level EPT, $(m+1)(n+1) - 1$ memory accesses (24 for 4-level + 4-level).*
- **Common Trap:** Thinking EPT eliminates the TLB; the TLB still caches final `GVA -> HPA` translations.
</details>

<details>
<summary>6. [Intermediate] What is Memory Ballooning in a hypervisor?</summary>

- **Concise Answer (2–5 sentences):** Memory ballooning is a technique where a `virtio-balloon` driver inside the Guest OS allocates pinned, unused guest memory pages and hands their physical page numbers back to the hypervisor so another VM can use that host RAM.
- **Go Deeper:** Without ballooning, a hypervisor cannot easily tell which guest RAM pages are genuinely free vs holding stale disk cache, because the guest OS never frees physical RAM back to hardware.
- **Likely Follow-Up:** What happens if the guest actually needs that memory later? *The hypervisor deflates the balloon, allowing the guest driver to free those pages back to the guest OS.*
- **Common Trap:** Confusing memory ballooning with KSM (Kernel Same-page Merging), which deduplicates identical read-only pages across VMs.
</details>

<details>
<summary>7. [Advanced] What is SR-IOV and when would you choose it over `virtio`?</summary>

- **Concise Answer (2–5 sentences):** Single Root I/O Virtualization (SR-IOV) is a PCIe standard that lets a physical device (like a 100 Gbps NIC) present multiple independent Virtual Functions (VFs) directly to VMs via IOMMU/VT-d, bypassing the hypervisor's software switch. You choose it for ultra-low latency and line-rate packet processing (e.g., NFV, HFT).
- **Go Deeper:** The trade-off is that SR-IOV pins hardware resources to a VM, complicating **live migration** because the hypervisor cannot transparently snapshot device state in software.
- **Likely Follow-Up:** What is the role of the IOMMU (Intel VT-d / AMD-Vi) here? *It translates DMA addresses from the physical NIC/GPU into the specific VM's Host Physical Addresses so a VM cannot DMA into another VM's RAM.*
- **Common Trap:** Assuming SR-IOV gives you free live migration like `virtio`.
</details>

<details>
<summary>8. [Advanced] How does Live Migration of a VM work without dropping active TCP connections?</summary>

- **Concise Answer (2–5 sentences):** Pre-copy live migration copies the VM's RAM pages over the network to the destination host in iterative rounds while the VM keeps running; only dirty pages modified during the previous round are re-sent. Once the dirty-page rate is small enough, the hypervisor briefly pauses the VM (tens of milliseconds), transfers CPU/device state and final dirty pages, and resumes it on the destination.
- **Go Deeper:** Storage must either be on shared SAN/NAS or migrated separately; a gratuitous ARP updates network switches so incoming TCP packets route to the new host.
- **Likely Follow-Up:** What if a VM dirties memory faster than the network can copy it? *The hypervisor either throttles the guest CPU (auto-converge) or switches to post-copy migration (resuming on destination and fault-fetching missing pages).*
- **Common Trap:** Thinking live migration shuts down the VM and restarts it on the other host.
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A guest VM uses 4-level paging and the hypervisor uses 4-level EPT. On a complete TLB miss, what is the maximum number of memory accesses required just to walk the page tables (excluding the final data access)?

<details>
<summary>Solution</summary>

Each of the 4 guest page-table levels (plus the final GPA itself) must be translated through the 4-level EPT:
- 4 guest PT levels $\times$ 4 EPT walks = 16 accesses (Wait: plus the 4 guest PT reads = 20), plus 4 EPT reads to translate the final `GPA -> HPA` = **24 memory accesses** (using $(m+1)(n+1) - 1 = 5 \times 5 - 1 = 24$).

</details>

---

## 14. Further Reading
- [Linux KVM Documentation](https://www.kernel.org/doc/html/latest/virt/kvm/index.html)
- [OASIS Virtio Specification](https://docs.oasis-open.org/virtio/virtio/v1.2/virtio-v1.2.html)
- [Intel 64 and IA-32 Architectures Software Developer's Manual (Vol. 3C: VMX)](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)

---
**Navigation:** [Previous: VMs vs Containers](./00-vms-vs-containers.md) | [Module Index](./README.md) | [Next: Namespaces and cgroups](./02-namespaces-and-cgroups-concept.md)
