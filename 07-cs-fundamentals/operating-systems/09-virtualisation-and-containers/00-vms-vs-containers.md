# Virtual Machines vs Containers

> **Summary:** Virtual Machines virtualise physical hardware via a hypervisor to run full guest OSes, whereas containers virtualise the OS kernel via namespaces and cgroups to isolate user-space processes on a shared host kernel.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Kernel vs User Mode & Syscalls](../00-foundations/README.md), [Process & PCB](../01-processes/README.md) |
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
**Virtualisation** decouples workloads from underlying physical hardware.
- A **Virtual Machine (VM)** emulates an entire computer system (virtual CPU, virtual RAM, virtual NIC, virtual disk) using a **hypervisor**, allowing each VM to boot its own independent **Guest OS** kernel.
- A **Container** is a standard host OS process (or group of processes) isolated in user space using kernel primitives—primarily **Linux namespaces** (visibility isolation) and **cgroups** (resource limits)—sharing the single **Host OS kernel**.

---

## 2. Why It Exists
Running one application per physical server wastes CPU, memory, and power. However, running multiple applications directly on one OS causes:
1. **Dependency conflicts ("works on my machine"):** App A needs Python 3.8 + OpenSSL 1.1; App B needs Python 3.12 + OpenSSL 3.0.
2. **Blast-radius and noisy-neighbour problems:** One buggy or compromised app can exhaust host RAM or read another app's files.

VMs solved multi-tenancy with strong hardware-level isolation, while containers emerged to eliminate the heavy memory, storage, and boot-time tax of duplicating an entire OS kernel per workload.

---

## 3. Intuition & Analogy
- **Virtual Machine = Detached Houses:** Each house has its own plumbing, electrical panel, foundation, and roof. Strong privacy and different architectural styles (Windows house next to a Linux house), but expensive to build and slow to spin up.
- **Container = Apartments in One Building:** Every apartment has locked doors and separate utility meters (namespaces + cgroups), but all units share the building's central foundation, water main, and heating system (the host OS kernel). Fast to move into and high density, though a catastrophic failure in the shared foundation affects everyone.

---

## 4. How It Works
```mermaid
flowchart TB
    subgraph VM_Stack["Virtual Machine Architecture"]
        direction TB
        VApp1["App A + Bins/Libs"] --> GOS1["Guest OS Kernel"]
        VApp2["App B + Bins/Libs"] --> GOS2["Guest OS Kernel"]
        GOS1 --> Hyp["Hypervisor (KVM / ESXi)"]
        GOS2 --> Hyp
        Hyp --> HOS1["Host OS (if Type 2) / Bare Metal"]
        HOS1 --> HW1["Physical Hardware"]
    end

    subgraph Cont_Stack["Container Architecture"]
        direction TB
        CApp1["App A + Bins/Libs"] --> Runtime["Container Runtime (containerd / runc)"]
        CApp2["App B + Bins/Libs"] --> Runtime
        Runtime --> Kernel["Shared Host OS Kernel (Namespaces + cgroups)"]
        Kernel --> HW2["Physical Hardware"]
    end
```

1. **VM Execution Path:** When an app in a VM calls `read()`, it traps into the **Guest OS kernel**. When the guest kernel touches privileged hardware (e.g., page tables or I/O ports), the CPU triggers a **VM-exit** into the hypervisor, which emulates or passes through the operation.
2. **Container Execution Path:** When an app in a container calls `read()`, it traps directly into the **Host OS kernel** via a standard syscall. There is no second kernel and no VM-exit—only namespace translation (e.g., virtual PID -> host PID) and cgroup accounting.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Hypervisor** | Software/firmware layer that creates, schedules, and isolates VMs on physical hardware. |
| **Guest OS** | Full operating system running inside a VM on virtualised hardware. |
| **Host OS** | Operating system running directly on physical hardware (in Type 2 hypervisors or container hosts). |
| **Namespace** | Linux kernel feature that partitions global system resources (PIDs, network, mounts) per process group. |
| **cgroup (Control Group)** | Linux kernel feature that limits, accounts for, and isolates CPU, memory, I/O, and PID usage. |
| **OCI Image** | Standardised layered filesystem bundle containing an app's binaries, libraries, and metadata (no kernel). |
| **Attack Surface** | Total set of exposed entry points (syscalls, virtual devices, network ports) an attacker could target. |

---

## 6. Worked Example / Numerical
**Scenario:** Compare packing 20 identical microservices (each needing **150 MB** of application RAM + runtime libraries) onto a **16 GB (16,384 MB)** physical host.
- Assume Host OS / Hypervisor overhead = **1,024 MB**.
- Assume each VM Guest OS kernel + systemd/daemons overhead = **512 MB** per VM.
- Assume each Container runtime/namespace overhead = **15 MB** per container.

**Step 1 — VM Memory per Instance:**
$$\text{RAM}_{\text{VM}} = 512\text{ MB} + 150\text{ MB} = 662\text{ MB}$$
Total for 20 VMs + Hypervisor:
$$1,024 + (20 \times 662) = 1,024 + 13,240 = 14,264\text{ MB} \approx 13.93\text{ GB}$$
Maximum VMs that fit on 16,384 MB:
$$\left\lfloor \frac{16,384 - 1,024}{662} \right\rfloor = \left\lfloor \frac{15,360}{662} \right\rfloor = 23\text{ VMs}$$

**Step 2 — Container Memory per Instance:**
$$\text{RAM}_{\text{Container}} = 15\text{ MB} + 150\text{ MB} = 165\text{ MB}$$
Total for 20 Containers + Host OS:
$$1,024 + (20 \times 165) = 1,024 + 3,300 = 4,324\text{ MB} \approx 4.22\text{ GB}$$
Maximum Containers that fit on 16,384 MB:
$$\left\lfloor \frac{16,384 - 1,024}{165} \right\rfloor = \left\lfloor \frac{15,360}{165} \right\rfloor = 93\text{ Containers}$$

**Result:** Containers achieve **~4x higher density** (93 vs 23 instances) and save **9.7 GB** of RAM for the 20-service workload because the OS kernel is not duplicated.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Approach | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Virtual Machines** | Strongest isolation (separate kernel + hardware VT-x/AMD-V boundary); can run mixed OSes (Windows + Linux on same host). | High RAM/disk overhead; slow boot (tens of seconds to minutes); extra kernel patching burden. | Trades density and startup speed for multi-tenant security and OS heterogeneity. |
| **Containers** | Sub-second startup; minimal RAM/disk overhead (shared kernel + CoW image layers); consistent dev-to-prod packaging. | Weaker isolation (shared kernel = single kernel exploit affects all containers); Linux containers require a Linux kernel. | Trades kernel-level isolation and OS heterogeneity for speed, portability, and density. |

---

## 8. Comparison Table
| Dimension | Virtual Machine | Container |
| :--- | :--- | :--- |
| **Virtualisation Layer** | Hardware abstraction (CPU, RAM, I/O) | OS / Kernel abstraction (syscalls) |
| **Kernel** | Dedicated Guest OS kernel per VM | Shared Host OS kernel |
| **Isolation Boundary** | Hardware-enforced (VT-x / AMD-V, EPT) | Software-enforced (namespaces, cgroups, seccomp) |
| **Boot Time** | 10s – 120s (BIOS/UEFI + OS init) | Milliseconds – < 2s (process `clone()`) |
| **Memory Overhead** | Hundreds of MBs to GBs per VM | Megabytes (process + libs only) |
| **Image / Disk Size** | GBs (full OS disk image) | Tens to hundreds of MBs (layered rootfs) |
| **OS Heterogeneity** | Yes (Linux, Windows, BSD on one host) | No (must match host kernel ABI) |
| **Typical Use Case** | Multi-tenant cloud IaaS, legacy monoliths, mixed OS | Microservices, CI/CD runners, auto-scaling APIs |

---

## 9. Real-World Usage
- **Cloud Providers (AWS EC2, GCP Compute Engine, Azure VMs):** Run customer workloads in VMs so untrusted tenants cannot exploit a shared kernel.
- **Kubernetes & Docker:** Run containers inside cloud VMs ("defense in depth": VMs provide tenant isolation, containers provide fast microservice packaging and scheduling).
- **MicroVMs (AWS Firecracker, Kata Containers):** Combine VM hardware isolation with container-like <125 ms boot times for serverless functions (AWS Lambda, Fargate).

> **Practical Cross-Link:** For hands-on Docker commands, `Dockerfile` authoring, and Compose workflows, see [Docker](../../../04-devops/docker/README.md).

---

## 10. Common Misconceptions
1. **"Containers are lightweight VMs."** — False. Containers do not virtualise hardware and do not have a hypervisor or guest kernel. They are ordinary host processes with restricted views and resource caps.
2. **"A container is completely isolated like a VM."** — False. Because containers share the host kernel, any kernel vulnerability (e.g., a privilege-escalation bug in a syscall) can allow container escape unless hardened with seccomp, AppArmor/SELinux, and non-root users.
3. **"Docker containers can run Windows binaries natively on a Linux host."** — False. A Linux container requires a Linux kernel. Running Linux containers on macOS or Windows desktops actually spins up a hidden Linux VM under the hood.

---

## 11. Quick Revision
- **VMs** virtualise hardware; **containers** virtualise the OS kernel.
- VMs run a **full Guest OS** per instance; containers share the **Host OS kernel**.
- Containers rely on Linux **namespaces** (isolation), **cgroups** (resource limits), and **UnionFS/OverlayFS** (layered images).
- VMs boot in **tens of seconds** with **GB-scale** images; containers start in **milliseconds** with **MB-scale** layers.
- VMs provide **stronger multi-tenant security**; containers provide **higher density and faster scaling**.
- Production clouds often run **containers inside VMs** (or use **microVMs** like Firecracker) to get both security and speed.

- **1-Minute Spoken Interview Answer:** "A virtual machine virtualises physical hardware using a hypervisor, so each VM boots its own complete guest operating system and kernel. A container virtualises the operating system instead—it is just an isolated user-space process sharing the host kernel, using Linux namespaces for visibility isolation and cgroups for resource limits. Because containers skip booting a second kernel, they start in milliseconds and use a fraction of the RAM and disk compared to VMs, enabling much higher server density. The trade-off is isolation: VMs have a hardware-enforced boundary and can run different OSes like Windows on Linux, whereas containers share one kernel attack surface and must match the host kernel ABI. In production, teams often combine both by running Kubernetes containers inside cloud VMs."

---

## 12. Interview Questions with Answers
> 10 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] What is the fundamental architectural difference between a VM and a container?</summary>

- **Concise Answer (2–5 sentences):** A VM virtualises physical hardware via a hypervisor and runs a full Guest OS (including its own kernel) inside each instance. A container virtualises at the OS level, running isolated user-space processes directly on the shared Host OS kernel.
- **Go Deeper:** In a VM, syscalls hit the guest kernel first and privileged operations trap to the hypervisor. In a container, syscalls go straight to the host kernel, which enforces isolation using namespaces, cgroups, and LSMs (AppArmor/SELinux).
- **Likely Follow-Up:** Does a container have its own kernel? *No—if you run `uname -r` inside a Linux container, it prints the host kernel version.*
- **Common Trap:** Saying "containers have a smaller kernel." Containers have **no** kernel of their own.
</details>

<details>
<summary>2. [Basic] Why do containers start much faster than VMs?</summary>

- **Concise Answer (2–5 sentences):** Starting a VM requires emulating hardware boot (BIOS/UEFI), loading a kernel, probing virtual devices, and running an init system (like `systemd`) before the app starts. Starting a container only requires creating a new process with `clone()`, attaching namespaces/cgroups, and `execve()`-ing the application binary.
- **Go Deeper:** Because no OS boot sequence occurs, container startup is typically tens of milliseconds to under a second, compared to 15–90 seconds for a standard cloud VM.
- **Likely Follow-Up:** Can VMs ever boot in milliseconds? *Yes—stripped-down microVMs like AWS Firecracker skip BIOS/PCI probing and boot a minimal Linux kernel in ~125 ms.*
- **Common Trap:** Attributing the speed difference solely to "smaller disk images" while forgetting the kernel boot and init sequence.
</details>

<details>
<summary>3. [Basic] How does Docker Desktop run Linux containers on macOS or Windows?</summary>

- **Concise Answer (2–5 sentences):** Linux containers depend on Linux kernel syscalls, namespaces, and cgroups, which macOS (XNU) and Windows (NT) kernels do not natively provide in the same ABI. Docker Desktop automatically runs a lightweight Linux VM in the background and executes all Linux containers inside that VM.
- **Go Deeper:** On Windows, WSL 2 provides a Microsoft-maintained Linux kernel inside a lightweight Hyper-V utility VM, giving near-native container performance without manual VM management.
- **Likely Follow-Up:** Why do bind mounts from macOS into a Linux container feel slower than native Linux? *Because file I/O must cross the host-to-VM boundary (e.g., VirtioFS).*
- **Common Trap:** Assuming Docker on macOS runs Linux ELF binaries natively on the macOS kernel.
</details>

<details>
<summary>4. [Intermediate] Why is VM isolation considered stronger than container isolation for untrusted multi-tenant workloads?</summary>

- **Concise Answer (2–5 sentences):** VMs are separated by a hardware-enforced hypervisor boundary (Intel VT-x/AMD-V and EPT), exposing a small, well-audited virtual device interface. Containers share the entire host Linux kernel—hundreds of syscalls and kernel subsystems—so a single kernel privilege-escalation bug can compromise every container on the host.
- **Go Deeper:** Mitigations like `seccomp-BPF` (blocking ~40+ dangerous syscalls), user namespaces (mapping container root to unprivileged host UID), and dropping Linux capabilities narrow the gap, but do not eliminate the shared kernel.
- **Likely Follow-Up:** What is a "container escape"? *When a process breaks out of its namespace/rootfs confinement to gain host-level access, typically via a misconfigured mount (e.g., `/var/run/docker.sock`), `CAP_SYS_ADMIN`, or a kernel exploit.*
- **Common Trap:** Claiming containers are "insecure by default." They are secure for trusted/semi-trusted microservices when hardened, but insufficient alone for hostile multi-tenancy (like public cloud PaaS running arbitrary user code).
</details>

<details>
<summary>5. [Intermediate] If a container runs `ps aux`, why does it only see its own processes even though the host kernel sees all of them?</summary>

- **Concise Answer (2–5 sentences):** The container runs inside a dedicated **PID namespace**, which gives it an independent process ID tree starting at PID 1. The host kernel maintains a mapping between the container's virtual PIDs and the host's global PIDs, and `/proc` mounted inside the container only exposes processes visible in that PID namespace.
- **Go Deeper:** On the host, you can inspect the exact same container process with its global host PID (e.g., PID 4821), whereas inside the container it appears as PID 1.
- **Likely Follow-Up:** What happens if PID 1 inside a container exits? *The kernel immediately sends `SIGKILL` to every other process in that PID namespace and tears down the container.*
- **Common Trap:** Thinking the container has a separate process scheduler. The host kernel scheduler schedules all threads globally.
</details>

<details>
<summary>6. [Intermediate] Why do production Kubernetes clusters usually run containers inside VMs rather than directly on bare metal?</summary>

- **Concise Answer (2–5 sentences):** Running containers inside cloud VMs provides defense in depth: VMs supply tenant isolation, cloud-provider IAM/networking/storage APIs, and easy node replacement, while containers supply fast deployment, dependency packaging, and bin-packing within each VM.
- **Go Deeper:** On bare metal, teams can avoid the ~5–10% hypervisor/nested overhead, but lose instant elastic VM provisioning and hardware-isolated tenant boundaries unless they adopt bare-metal orchestration or microVMs.
- **Likely Follow-Up:** When would you run containers directly on bare metal? *High-performance computing (HPC), GPU/ML training clusters, or ultra-low-latency trading where hypervisor overhead or NUMA abstraction hurts.*
- **Common Trap:** Assuming nesting containers inside VMs is redundant or an anti-pattern.
</details>

<details>
<summary>7. [Intermediate] What happens to container memory if you don't set a memory limit (`--memory`)?</summary>

- **Concise Answer (2–5 sentences):** Without a cgroup memory limit, a container can consume all available host RAM and swap. If the host runs out of memory, the host Linux OOM (Out-Of-Memory) killer may terminate critical host daemons or other healthy containers instead of the runaway container.
- **Go Deeper:** Setting `--memory` configures `memory.max` in cgroups v2, confining the OOM event to that container's cgroup so only the offending container is killed.
- **Likely Follow-Up:** Why does `free -m` inside a container sometimes show the host's total RAM? *Because `/proc/meminfo` is not virtualised by cgroups by default (unless tools like LXCFS are used); apps like the JVM must be cgroup-aware to size heaps properly.*
- **Common Trap:** Thinking namespaces limit memory. **Namespaces** isolate visibility; **cgroups** limit resources.
</details>

<details>
<summary>8. [Advanced] Compare microVMs (e.g., Firecracker, Kata Containers) to traditional VMs and containers.</summary>

- **Concise Answer (2–5 sentences):** MicroVMs use hardware virtualisation (KVM) like traditional VMs, giving each workload its own minimal kernel and hardware-enforced isolation, but strip out legacy hardware emulation (BIOS, PCI, USB) to boot in ~100 ms with <5 MB overhead. They bridge the gap between container speed and VM security.
- **Go Deeper:** Firecracker implements only minimal `virtio-net`, `virtio-block`, serial console, and keyboard controller in Rust, keeping its trusted computing base tiny.
- **Likely Follow-Up:** Where are microVMs used in industry? *Serverless platforms (AWS Lambda, AWS Fargate) and multi-tenant Kubernetes pods (Kata Containers).*
- **Common Trap:** Confusing microVMs with unikernels; microVMs still run a standard Linux kernel, whereas unikernels compile app + minimal OS library into a single address space.
</details>

<details>
<summary>9. [Advanced] How does copy-on-write (CoW) in container images save both disk and memory?</summary>

- **Concise Answer (2–5 sentences):** Container images are stacked read-only layers merged with a thin writable layer via OverlayFS. Multiple containers from the same image share the identical read-only files on disk and in the host kernel's page cache in RAM; a file is only copied to the container's writable upper layer when modified.
- **Go Deeper:** If 50 containers run the same 200 MB Python base image, the host stores the 200 MB image once on disk and maps its shared libraries (`.so` files) once into physical RAM via the page cache.
- **Likely Follow-Up:** What happens to files written to the container's writable layer when the container is deleted? *They are permanently lost unless stored in a mounted volume.*
- **Common Trap:** Thinking every container copies the entire 200 MB image onto disk before starting.
</details>

<details>
<summary>10. [Advanced] Can a container experience a "noisy neighbour" problem on CPU or disk I/O even if memory is capped?</summary>

- **Concise Answer (2–5 sentences):** Yes. Even with memory limits, an uncapped container can saturate shared CPU cores, thrash L3 CPU caches, or monopolise disk IOPS and network bandwidth because all containers share the same physical hardware and kernel queues.
- **Go Deeper:** You must also configure cgroup CPU quotas (`cpu.max`), I/O weights/throttling (`io.max`), and PID limits (`pids.max`) to prevent fork bombs or I/O starvation.
- **Likely Follow-Up:** How do you prevent a fork bomb inside a container from crashing the host? *Set `pids.max` (e.g., `--pids-limit=256`) in the container's cgroup.*
- **Common Trap:** Assuming setting only `-m` (memory) and `-c` (CPU shares) isolates disk I/O and process creation.
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A physical server has **64 GB RAM** (65,536 MB). The host hypervisor/OS reserves **4 GB**. You want to deploy a stateless API that needs **400 MB** of application RAM per instance.
- Option A (VMs): Each VM requires **600 MB** for its Guest OS.
- Option B (Containers): Each container requires **20 MB** for runtime overhead.
Calculate the maximum number of instances under Option A and Option B.

<details>
<summary>Solution</summary>

- **Available RAM:** $65,536 - 4,096 = 61,440\text{ MB}$
- **Option A (VMs):** Each VM = $600 + 400 = 1,000\text{ MB}$.
  $$\left\lfloor \frac{61,440}{1,000} \right\rfloor = \mathbf{61\text{ VMs}}$$
- **Option B (Containers):** Each container = $20 + 400 = 420\text{ MB}$.
  $$\left\lfloor \frac{61,440}{420} \right\rfloor = \mathbf{146\text{ Containers}}$$

</details>

**Problem 2:** You need to run (1) a legacy Windows .NET Framework 4.8 service, (2) a multi-tenant code-execution sandbox for untrusted student submissions, and (3) 30 internal Python microservices on Linux hosts. Recommend VM, Container, or MicroVM for each and justify briefly.

<details>
<summary>Solution</summary>

1. **Legacy Windows .NET 4.8:** **VM** (Windows Server guest) — requires the Windows NT kernel, which cannot run natively on a Linux host kernel.
2. **Untrusted code-execution sandbox:** **VM or MicroVM** (e.g., Firecracker) — untrusted arbitrary code requires hardware-enforced kernel isolation to prevent kernel-exploit container escapes.
3. **30 internal Python microservices:** **Containers** (e.g., Docker/Kubernetes) — trusted internal workloads benefit from fast startup, small images, and high density on a shared Linux kernel.

</details>

---

## 14. Further Reading
- [Linux Namespaces Man Page (`namespaces(7)`)](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [Linux Control Groups v2 (`cgroups(7)`)](https://man7.org/linux/man-pages/man7/cgroups.7.html)
- [OCI Runtime Specification](https://github.com/opencontainers/runtime-spec)
- [Firecracker MicroVM Architecture](https://firecracker-microvm.github.io/)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Hypervisors](./01-hypervisors.md)
