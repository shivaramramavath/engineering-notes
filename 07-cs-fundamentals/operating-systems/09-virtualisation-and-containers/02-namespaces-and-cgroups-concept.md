# Linux Namespaces and cgroups (Control Groups)

> **Summary:** Linux namespaces isolate what a process can *see* (PIDs, network, mounts, users), while cgroups limit and account for what a process can *use* (CPU, memory, disk I/O, PIDs).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Hypervisors](./01-hypervisors.md), [Process & PCB](../01-processes/README.md) |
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
**Namespaces** and **cgroups** are the two foundational Linux kernel mechanisms that make OS-level containerisation possible:
- **Namespaces** partition global kernel resources so a process group sees its own private instance of PIDs, network interfaces, mount points, hostnames, IPC queues, and user IDs.
- **Control Groups (cgroups)** organise processes into hierarchical groups and enforce limits, accounting, and prioritisation on hardware resources (CPU, RAM, block I/O, PIDs).

---

## 2. Why It Exists
Historically, Unix had a single global namespace for processes (`ps` showed everything), a single network stack, and flat resource sharing (`ulimit` only constrained individual processes, not a whole service tree). Without namespaces, two services could not both bind port `8080` or have their own `/etc` config without colliding. Without cgroups, a single memory-leaking worker could starve the entire server.

---

## 3. Intuition & Analogy
- **Namespaces = Frosted Glass Cubicles:** Each team sits in a cubicle where they can only see their own whiteboard (mounts), their own desk numbers starting at #1 (PIDs), and their own phone extension (network). They don't know other teams exist.
- **cgroups = Circuit Breakers & Water Meters:** Even inside a private cubicle, one team cannot plug in 50 space heaters and trip the whole building's power. The breaker (cgroup limit) caps their wattage (CPU/RAM) and shuts down only their circuit if they exceed it.

---

## 4. How It Works
```mermaid
flowchart LR
    Proc["Process (clone / unshare)"] --> NS["8 Linux Namespaces (Visibility)"]
    Proc --> CG["cgroups v2 Hierarchy (Resource Limits)"]
    NS --> NSList["PID | NET | MNT | UTS | IPC | USER | CGROUP | TIME"]
    CG --> CGList["cpu.max | memory.max | io.max | pids.max"]
```

### The 8 Linux Namespaces
| Namespace | Flag (`clone`) | What It Isolates |
| :--- | :--- | :--- |
| **Mount (`mnt`)** | `CLONE_NEWNS` | Filesystem mount points (each container gets its own rootfs) |
| **PID (`pid`)** | `CLONE_NEWPID` | Process ID number space (container sees its own `PID 1`) |
| **Network (`net`)** | `CLONE_NEWNET` | Network interfaces, IP addresses, routing tables, `iptables`, ports |
| **IPC (`ipc`)** | `CLONE_NEWIPC` | System V IPC and POSIX message queues / shared memory |
| **UTS (`uts`)** | `CLONE_NEWUTS` | Hostname and NIS domain name |
| **User (`user`)** | `CLONE_NEWUSER` | UID/GID mappings (UID 0 inside container -> UID 100000 on host) |
| **Cgroup (`cgroup`)** | `CLONE_NEWCGROUP` | Virtualises `/proc/self/cgroup` view |
| **Time (`time`)** | `CLONE_NEWTIME` | Boot and monotonic clocks (`CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`) |

### Key Syscalls
- `clone()`: Creates a new child process inside one or more newly created namespaces.
- `unshare()`: Moves the calling process into new namespaces without forking.
- `setns()`: Joins an existing namespace via its file descriptor in `/proc/<pid>/ns/<type>` (used by `docker exec`).

### cgroups v1 vs cgroups v2
- **cgroups v1:** Had separate, independent directory trees per controller (`/sys/fs/cgroup/cpu/...`, `/sys/fs/cgroup/memory/...`), causing synchronisation headaches (e.g., buffered page-cache writeback didn't charge both `memory` and `blkio` cleanly).
- **cgroups v2 (Unified Hierarchy):** Single unified tree at `/sys/fs/cgroup/` where a process belongs to exactly one cgroup node, and controllers (`cpu`, `memory`, `io`, `pids`) are enabled down the tree.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`clone()` / `unshare()` / `setns()`** | Linux syscalls to create, detach into, or enter kernel namespaces. |
| **`veth` Pair** | Virtual Ethernet cable connecting a container's `net` namespace to a host bridge (e.g., `docker0`). |
| **`cpu.max` (cgroups v2)** | Hard CPU bandwidth cap formatted as `<quota> <period>` in microseconds (e.g., `50000 100000`). |
| **`memory.max` / `memory.high`** | Hard OOM limit (`max`) vs soft throttling pressure threshold (`high`) in cgroups v2. |
| **`pids.max`** | Maximum number of processes/threads allowed in a cgroup (stops fork bombs). |
| **Rootless Container** | Container using a `user` namespace so container root maps to an unprivileged host UID. |

---

## 6. Worked Example / Numerical
**Scenario:** A Kubernetes pod has `resources.limits.cpu: "500m"` (0.5 CPU) and `resources.requests.cpu: "250m"` on an 8-core Linux node using **cgroups v2**.
1. **CFS Bandwidth Cap (`cpu.max`):**
   - Standard Linux CFS period = $100,000\ \mu\text{s}$ ($100\text{ ms}$).
   - `500m` = $0.5 \times 100,000\ \mu\text{s} = \mathbf{50,000\ \mu\text{s}}$.
   - So `cpu.max` is set to `50000 100000`.
2. **What happens if a single-threaded CPU-bound app runs inside this container?**
   - It burns $50\text{ ms}$ of CPU time in the first $50\text{ ms}$ of the $100\text{ ms}$ period.
   - The kernel **throttles** it for the remaining $50\text{ ms}$ until the next $100\text{ ms}$ window begins!
3. **What if the app spawns 4 threads (`GOMAXPROCS=4` or 4 workers)?**
   - All 4 threads run in parallel across 4 physical cores, consuming $50\text{ ms} / 4 = \mathbf{12.5\text{ ms}}$ of wall-clock time before exhausting the $50\text{ ms}$ quota—and are then throttled for **$87.5\text{ ms}$**!
   - **Result:** Multi-threaded runtimes that don't check cgroup CPU limits suffer severe tail-latency spikes due to CFS throttling.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Feature | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Namespaces** | Zero-copy isolation; near-zero runtime overhead compared to VM hypervisors. | Shared kernel means a syscall bug can still bypass namespace checks. | Trades hardware-level isolation for process-level speed. |
| **cgroups v2** | Unified accounting (CPU + memory + page-cache writeback); prevents noisy neighbours and fork bombs. | Rigid `cpu.max` limits can cause unexpected CFS throttling latency spikes in multi-threaded apps. | Trades bursty peak CPU for predictable multi-service fairness. |

---

## 8. Comparison Table
| Aspect | Namespaces | cgroups |
| :--- | :--- | :--- |
| **Core Question** | "What can this process **see**?" | "How much can this process **consume**?" |
| **Primary Resources** | PIDs, mounts, network, IPC, hostname, UIDs, time | CPU time, RAM, swap, disk I/O, PID count |
| **Kernel Interface** | Syscalls (`clone`, `unshare`, `setns`) + `/proc/<pid>/ns/` | Virtual filesystem (`/sys/fs/cgroup/`) |
| **Failure Mode if Omitted** | Port conflicts, process interference, host visibility | OOM crash of host, CPU starvation, fork bomb |

---

## 9. Real-World Usage
- **Docker / containerd / Podman:** Every container gets its own `pid`, `net`, `mnt`, `ipc`, `uts` (and optionally `user`) namespaces plus a dedicated cgroup slice.
- **`systemd` Services:** Even without Docker, `systemd` places every Linux service into its own cgroup (e.g., `/sys/fs/cgroup/system.slice/nginx.service`) so all worker processes can be tracked and killed cleanly.
- **Kubernetes QoS Classes (`Guaranteed`, `Burstable`, `BestEffort`):** Implemented directly by setting `cpu.weight`, `cpu.max`, `memory.max`, and `oom_score_adj` on pod cgroups.

---

## 10. Common Misconceptions
1. **"Namespaces restrict CPU and RAM."** — False. Namespaces only restrict *visibility*; **cgroups** restrict *resource usage*.
2. **"A container is a single kernel object."** — False. There is no `struct container` in the Linux kernel. A container is simply a user-space convention combining namespaces, cgroups, capabilities, seccomp, and `pivot_root`.
3. **"`docker exec` starts a new container."** — False. It runs a new process that calls `setns()` to join the existing container's namespaces and enters its cgroup.

---

## 11. Quick Revision
- **Namespaces** = visibility isolation (8 types: `mnt`, `pid`, `net`, `ipc`, `uts`, `user`, `cgroup`, `time`).
- **cgroups** = resource limits and accounting (`cpu`, `memory`, `io`, `pids`).
- **`clone()`** creates namespaces at fork; **`unshare()`** detaches; **`setns()`** joins an existing namespace (`docker exec`).
- **cgroups v2** uses a single unified hierarchy at `/sys/fs/cgroup/` (solving v1's split-hierarchy writeback accounting bugs).
- **`user` namespace** maps container `UID 0` to an unprivileged host UID (foundation of rootless containers).
- **CFS `cpu.max`** throttles multi-threaded apps hard if they burn their quota early in the 100 ms period.

- **1-Minute Spoken Interview Answer:** "In Linux, there is no single kernel object called a container—instead, containers are built by combining namespaces and cgroups. Namespaces control what a process can see by partitioning global resources: PID, network, mount, UTS, IPC, user, cgroup, and time namespaces. For example, a PID namespace lets the container see its own process as PID 1, while a network namespace gives it a private IP and port table. Cgroups control how much a process group can consume—enforcing limits on CPU bandwidth, memory, disk I/O, and max PIDs via `/sys/fs/cgroup/`. When you run `docker exec`, the runtime simply launches a process and calls `setns()` to enter the existing container's namespaces and cgroup."

---

## 12. Interview Questions with Answers
> 9 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] What is the difference between Linux namespaces and cgroups?</summary>

- **Concise Answer (2–5 sentences):** Namespaces isolate visibility—determining what system resources (processes, files, network interfaces, hostnames) a process can see. Control groups (cgroups) isolate and limit resource consumption—determining how much CPU, memory, I/O, and how many PIDs a group of processes can use.
- **Go Deeper:** Both are required for containers: namespaces without cgroups allow noisy neighbours; cgroups without namespaces allow port and filesystem collisions.
- **Likely Follow-Up:** Which one stops a container from seeing host processes? *The PID namespace.*
- **Common Trap:** Mixing up which one handles memory limits (cgroups) vs mount isolation (mount namespace).
</details>

<details>
<summary>2. [Basic] How does `docker exec -it mycontainer bash` work at the kernel level?</summary>

- **Concise Answer (2–5 sentences):** The container runtime spawns a `bash` process on the host, opens the target container's namespace file descriptors in `/proc/<container-pid>/ns/`, calls `setns()` for each namespace (PID, NET, MNT, etc.), attaches the process to the container's cgroup, and `execve()`s `/bin/bash`.
- **Go Deeper:** Note that `setns()` on a PID namespace only affects *children* created after the call, so the runtime forks once after `setns(pid_fd)` so `bash` gets a PID inside the container's PID namespace.
- **Likely Follow-Up:** Does `docker exec` share the same network and filesystem as the main container process? *Yes, because it joins the exact same `net` and `mnt` namespaces.*
- **Common Trap:** Thinking `docker exec` SSHs into the container or boots a second container.
</details>

<details>
<summary>3. [Intermediate] Explain how the User Namespace enables "rootless" containers.</summary>

- **Concise Answer (2–5 sentences):** A `user` namespace maps UIDs and GIDs between the container and the host. Inside the container, a process can have `UID 0` (root) and full capabilities within its own namespaces, while on the host kernel it maps to an unprivileged user (e.g., `UID 100000`).
- **Go Deeper:** If a process breaks out of the container to the host filesystem, the host kernel sees it as `UID 100000`, so it cannot modify host `/etc/shadow` or root-owned files.
- **Likely Follow-Up:** Why didn't Docker enable user namespaces by default originally? *Because file ownership on shared host volumes (bind mounts) can have UID mismatch issues (`UID 100000` vs `UID 1000`), though ID-mapped mounts in modern kernels solve this.*
- **Common Trap:** Assuming `UID 0` inside a user namespace has real root privileges on the host kernel.
</details>

<details>
<summary>4. [Intermediate] Why did Linux introduce cgroups v2 to replace cgroups v1?</summary>

- **Concise Answer (2–5 sentences):** In cgroups v1, each resource controller (CPU, memory, blkio) had its own separate hierarchy, so a process could be in one group for memory and a completely different group for I/O. That made cross-controller accounting—like charging buffered disk writeback to the right container's memory and I/O limits—nearly impossible. cgroups v2 unifies all controllers into a single tree.
- **Go Deeper:** cgroups v2 also adds PSI (Pressure Stall Information) to measure CPU/memory/IO contention before an OOM happens, and supports `memory.high` for graceful throttling before `memory.max` triggers an OOM kill.
- **Likely Follow-Up:** Can a process belong to two different cgroups in cgroups v2? *No, every process belongs to exactly one cgroup node in the unified tree.*
- **Common Trap:** Thinking cgroups v2 just renamed files; it fundamentally fixed multi-controller accounting and race conditions.
</details>

<details>
<summary>5. [Intermediate] How do two containers on the same host both listen on port 80 without a "port already in use" error?</summary>

- **Concise Answer (2–5 sentences):** Each container runs in its own **network namespace (`net`)**, which gives it a completely separate TCP/UDP port table, loopback interface, and virtual Ethernet (`veth`) interface with its own IP address. Port 80 in Container A's namespace is independent of Port 80 in Container B's namespace.
- **Go Deeper:** To expose them externally on the host's single IP, Docker/Kubernetes maps distinct host ports (e.g., `8081 -> A:80`, `8082 -> B:80`) via `iptables`/NAT or routes directly to pod IPs.
- **Likely Follow-Up:** What happens if you run a container with `--network=host`? *It skips creating a new `net` namespace and shares the host's network stack directly, so two containers cannot bind host port 80.*
- **Common Trap:** Thinking containers use different IP addresses on the *same* network namespace to share port 80 (which still fails if binding `0.0.0.0:80`).
</details>

<details>
<summary>6. [Intermediate] Why can setting CPU limits (`cpu.max`) cause high tail latency in a Go or Java microservice?</summary>

- **Concise Answer (2–5 sentences):** Because `cpu.max` enforces a hard quota per 100 ms period across *all* threads in the cgroup combined. If a multi-threaded runtime spawns 8 threads on an 8-core host with a 1-vCPU limit (`100000 100000`), all 8 threads burn the 100 ms quota in just 12.5 ms of wall-clock time and are then frozen for the remaining 87.5 ms.
- **Go Deeper:** Modern Go (via `automaxprocs`) and JVM (cgroup-aware) read `cpu.max` to size thread pools, or operators remove hard CPU limits while keeping `cpu.weight` (requests) to avoid unnecessary throttling when the node is idle.
- **Likely Follow-Up:** What is the difference between `cpu.weight` (shares) and `cpu.max` (quota/limit)? *`cpu.weight` only applies during CPU contention (relative priority), whereas `cpu.max` is a hard ceiling even if the rest of the host is idle.*
- **Common Trap:** Assuming a `1.0 CPU` limit gives a container 1 dedicated core running continuously without throttling.
</details>

<details>
<summary>7. [Advanced] What is the difference between `memory.high` and `memory.max` in cgroups v2?</summary>

- **Concise Answer (2–5 sentences):** `memory.high` is a soft throttling threshold: when a cgroup exceeds it, the kernel aggressively reclaims pages and slows down the process's memory allocations, giving it a chance to back off. `memory.max` is a hard ceiling: if memory cannot be reclaimed below `memory.max`, the kernel invokes the cgroup OOM killer to terminate a process inside that cgroup.
- **Go Deeper:** In cgroups v1, there was only a hard limit (`memory.limit_in_bytes`) and a soft hint that only applied under global pressure, leading to sudden OOM kills.
- **Likely Follow-Up:** Does a cgroup OOM kill affect processes outside that cgroup? *No, it is scoped to the cgroup (unless `memory.oom.group` is set, which kills all processes in the cgroup atomically).*
- **Common Trap:** Thinking `memory.high` triggers the OOM killer immediately.
</details>

<details>
<summary>8. [Advanced] How does `memory.oom.group` in cgroups v2 prevent half-dead multi-process containers?</summary>

- **Concise Answer (2–5 sentences):** Normally, the OOM killer picks and kills a single process with the highest `oom_score` inside the cgroup, which can leave a multi-process app (like a database or worker supervisor) in a corrupted, half-broken state. Setting `memory.oom.group = 1` instructs the kernel to kill *every* process in that cgroup together as an atomic unit.
- **Go Deeper:** Kubernetes and systemd can leverage `memory.oom.group` so pods/services fail cleanly and restart rather than limping along with a dead worker.
- **Likely Follow-Up:** How does the kernel decide which process to kill if `memory.oom.group` is 0? *It picks the process in the cgroup with the highest `oom_score` (roughly proportional to its RSS + `oom_score_adj`).*
- **Common Trap:** Assuming OOM always kills PID 1 of the container.
</details>

<details>
<summary>9. [Advanced] Why does `Time` namespace (`CLONE_NEWTIME`) exist in Linux?</summary>

- **Concise Answer (2–5 sentences):** Before `CLONE_NEWTIME` (added in Linux 5.6), all processes shared the host's monotonic and boot clocks. If a container was checkpointed and restored (CRIU) on another host with a different uptime, apps relying on `CLOCK_MONOTONIC` could see time jump backward or forward unexpectedly; the `time` namespace lets each container have its own clock offsets.
- **Go Deeper:** Note that `CLOCK_REALTIME` (wall-clock UTC time) is *not* virtualised by the `time` namespace—only `CLOCK_MONOTONIC` and `CLOCK_BOOTTIME` are.
- **Likely Follow-Up:** Does `uptime` inside a container reflect the container's start time or host's boot time? *With a `time` namespace configured, it can reflect container uptime; without it, it shows host uptime.*
- **Common Trap:** Thinking `CLONE_NEWTIME` lets containers set different wall-clock dates/timezones (timezone is just an environment variable `TZ` / `/etc/localtime`).
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A container has `cpu.max` set to `200000 100000` on a 16-core host.
1. How many vCPUs is this container allowed to use?
2. If the container runs 8 CPU-bound threads simultaneously, how many milliseconds of wall-clock time will pass before it gets throttled in each 100 ms period?

<details>
<summary>Solution</summary>

1. $\frac{200,000\ \mu\text{s}}{100,000\ \mu\text{s}} = \mathbf{2.0\text{ vCPUs}}$.
2. 8 threads consume $200\text{ ms}$ of CPU time in $\frac{200\text{ ms}}{8} = \mathbf{25\text{ ms}}$ of wall-clock time, and are then throttled for the remaining $75\text{ ms}$ of the period.

</details>

---

## 14. Further Reading
- [`namespaces(7)` — Linux Manual Page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [`cgroups(7)` — Linux Manual Page](https://man7.org/linux/man-pages/man7/cgroups.7.html)
- [Linux Kernel cgroup v2 Documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)

---
**Navigation:** [Previous: Hypervisors](./01-hypervisors.md) | [Module Index](./README.md) | [Next: OS Features Behind Docker](./03-os-features-behind-docker.md)
