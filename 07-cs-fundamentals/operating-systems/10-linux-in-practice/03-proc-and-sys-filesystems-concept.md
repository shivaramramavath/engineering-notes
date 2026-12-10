# The `/proc` and `/sys` Virtual Filesystems (Concepts)

> **Summary:** `/proc` (`procfs`) and `/sys` (`sysfs`) are in-memory virtual filesystems exposed by the Linux kernel via VFS—using zero disk space—to let user-space tools inspect processes, memory, and hardware and tune kernel parameters at runtime.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [VFS & File Systems](../07-storage-and-file-systems/README.md), [Processes and Signals](./00-processes-and-signals.md) |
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
In Unix/Linux, "everything is a file." **`/proc` (`procfs`)** and **`/sys` (`sysfs`)** are **pseudo-filesystems** generated dynamically by the kernel in RAM—nothing inside them is stored on your SSD/HDD:
- **`/proc` (`procfs`):** Exposes per-process kernel state (`/proc/<pid>/...`), system-wide CPU/memory stats (`/proc/meminfo`, `/proc/cpuinfo`), and runtime kernel tunables (`/proc/sys/`).
- **`/sys` (`sysfs`):** Exposes a structured, object-oriented view of kernel **devices, drivers, buses, and cgroups** (`/sys/class/`, `/sys/devices/`, `/sys/fs/cgroup/`).

---

## 2. Why It Exists
If user-space tools (`ps`, `top`, `free`, `lsof`, `sysctl`) needed a custom binary syscall for every single kernel metric, the kernel ABI would explode with hundreds of brittle syscalls. By exposing kernel structs through the **VFS (Virtual File System)** as plain-text files, any language or shell tool can `open()` and `read()` kernel state with standard file I/O.

---

## 3. Intuition & Analogy
- **`/proc` & `/sys` = A Car's Digital Dashboard & Diagnostic Port:** The speedometer and oil-temperature gauges don't store paper records on a hard drive; they generate live readings on demand the moment you look at them (when you `read()` the file), and turning a dial (`/proc/sys/` via `sysctl`) adjusts engine tuning immediately without rebuilding the car.

---

## 4. How It Works
```mermaid
flowchart LR
    Tool["User Tool (ps / free / cat)"] -->|"read('/proc/meminfo')"| VFS["Linux VFS Layer"]
    VFS -->|"Dispatches to procfs"| Handler["Kernel procfs callback"]
    Handler -->|"Reads live kernel memory counters"| KernelData["RAM: mm_struct / task_struct / page counters"]
    KernelData -->|"Formats text on-the-fly"| Tool
```

### Key `/proc` Paths
| Path | What It Exposes |
| :--- | :--- |
| `/proc/<pid>/status` | Human-readable process state, UID/GID, memory (`VmRSS`), threads |
| `/proc/<pid>/fd/` | Symlinks to every open file descriptor (`0`, `1`, `2`, sockets, pipes) |
| `/proc/<pid>/maps` | Process virtual memory layout (code, heap, stack, `.so` mappings) |
| `/proc/<pid>/cmdline` | Null-separated command-line arguments |
| `/proc/<pid>/ns/` | Namespace handles (`pid`, `net`, `mnt`, etc.) used by `setns()` |
| `/proc/meminfo` | Live RAM, Buffers, Page Cache, Swap, Slab usage |
| `/proc/cpuinfo` | CPU cores, flags (`vmx`/`svm`), cache sizes |
| `/proc/sys/...` | Runtime kernel tunables (`sysctl`, e.g., `net.ipv4.ip_forward`) |

### Key `/sys` Paths
| Path | What It Exposes |
| :--- | :--- |
| `/sys/devices/` | Physical/virtual device tree (PCI, USB, CPU) |
| `/sys/class/net/` | Network interfaces (`eth0`, `lo`), MTU, RX/TX byte stats |
| `/sys/block/` | Block devices (`nvme0n1`, `sda`), scheduler queue (`mq-deadline`/`none`) |
| `/sys/fs/cgroup/` | cgroups v2 unified hierarchy (`cpu.max`, `memory.max`, `pids.max`) |

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Virtual / Pseudo-Filesystem** | Kernel-synthesised filesystem with zero disk backing; contents are generated on read. |
| **`procfs`** | Process and kernel-metric pseudo-filesystem mounted at `/proc`. |
| **`sysfs`** | Structured device/driver/subsystem pseudo-filesystem mounted at `/sys`. |
| **`/proc/self`** | Magic symlink resolving to `/proc/<caller_pid>` for whichever process reads it. |
| **`sysctl`** | Interface/tool for reading and writing runtime kernel parameters under `/proc/sys/`. |

---

## 6. Worked Example / Numerical
**Scenario:** Why does `ls -l /proc/meminfo` report file size **`0` bytes**, yet `cat /proc/meminfo` prints ~1.5 KB of text?
- **Reason:** Because `/proc/meminfo` does not exist on disk, the kernel does not pre-compute its byte length in `stat()`. Its inode reports `st_size = 0`, and the kernel only formats the live memory counters into a temporary kernel buffer **when `read()` is called**.
- *(Note: `/proc/kcore` is an exception—it represents virtual physical-memory size so its `stat()` size looks as large as your RAM + virtual address space, even though it uses 0 disk bytes!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Text-based VFS (`/proc`, `/sys`)** | Inspectable with standard tools (`cat`, `grep`, `awk`); zero disk footprint; portable across languages. | Parsing text files at high frequency (e.g., scraping 10,000 PIDs) has CPU/syscall overhead compared to binary `netlink` APIs. | Trades binary parsing speed for universal human/tool readability. |

---

## 8. Comparison Table
| Dimension | `/proc` (`procfs`) | `/sys` (`sysfs`) | Regular Filesystem (`ext4`/`XFS`) |
| :--- | :--- | :--- | :--- |
| **Backing Store** | None (live kernel RAM) | None (live kernel RAM) | Persistent block device (SSD/HDD) |
| **Primary Focus** | Processes, CPU/RAM stats, `sysctl` | Hardware devices, drivers, buses, cgroups | User & OS persistent files |
| **Structure** | Historical, mixed text formats | Strict "one value per file" convention | Arbitrary user directories/files |
| **Persistence Across Reboot** | Ephemeral (recreated on boot) | Ephemeral (recreated on boot) | Persistent |

---

## 9. Real-World Usage
- **Debugging Production Incidents:** `lsof` reads `/proc/<pid>/fd` to find leaked file descriptors; `free` reads `/proc/meminfo`; `ps` and `top` iterate `/proc/[0-9]*/stat`.
- **Container & Networking Tuning:** Kubernetes nodes enable `net.ipv4.ip_forward = 1` in `/proc/sys/net/ipv4/ip_forward` so pod traffic routes across `veth` interfaces.

> **Practical Cross-Link:** For hands-on `sysctl`, `ps`, `lsof`, and `lsblk` usage, see [Linux](../../../04-devops/linux/README.md).

---

## 10. Common Misconceptions
1. **"`/proc` and `/sys` take up disk space on `/`."** — False. They are mounted in memory (`proc` and `sysfs` types) and consume **0 bytes** of disk space.
2. **"Writing to `/proc/sys/...` persists across reboots."** — False. Changes to `/proc/sys/` only live in kernel RAM until reboot; persistent settings must be saved in `/etc/sysctl.d/*.conf`.
3. **"Each container sees the host's `/proc` processes."** — False. Mounting a fresh `procfs` inside a container's PID namespace restricts `/proc/<pid>` to processes inside that container (though `/proc/meminfo` still shows host totals unless virtualised).

---

## 11. Quick Revision
- **`/proc` (`procfs`)** and **`/sys` (`sysfs`)** are virtual filesystems generated in RAM on `read()`—zero disk space.
- **`/proc/<pid>/`** exposes `fd/`, `maps`, `status`, `cmdline`, and `ns/`.
- **`/proc/sys/`** holds live kernel tunables (`sysctl`); changes are lost on reboot unless saved in `/etc/sysctl.d/`.
- **`/sys`** exposes hardware/driver hierarchy (`/sys/class/`, `/sys/devices/`) and **`/sys/fs/cgroup/`**.
- **`ls -l /proc/meminfo`** shows size `0` because content is generated dynamically on read.

- **1-Minute Spoken Interview Answer:** "`/proc` and `/sys` are virtual in-memory filesystems exposed by the Linux kernel through VFS, meaning they take up zero disk space and generate their contents dynamically when read. `/proc` (`procfs`) focuses on running processes and system-wide metrics—tools like `ps`, `top`, `free`, and `lsof` simply read `/proc/<pid>/status`, `/proc/<pid>/fd`, and `/proc/meminfo`. `/proc/sys/` also lets administrators tune live kernel parameters via `sysctl`. `/sys` (`sysfs`) was introduced later to provide a clean, structured hierarchy for hardware devices, drivers, block queues, and `cgroups` (`/sys/fs/cgroup/`). Together, they let user space inspect and configure the kernel using standard file I/O instead of hundreds of custom syscalls."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] What is the difference between `/proc` and `/sys`?</summary>

- **Concise Answer (2–5 sentences):** `/proc` (`procfs`) exposes per-process information (`/proc/<pid>/`), system-wide CPU/RAM stats (`/proc/meminfo`), and runtime kernel parameters (`/proc/sys/`). `/sys` (`sysfs`) exposes a structured hierarchy of kernel devices, drivers, buses, network/block classes, and cgroups (`/sys/fs/cgroup/`).
- **Go Deeper:** `sysfs` was added in Linux 2.6 because `/proc` had become a cluttered dumping ground for unrelated device and driver info.
- **Likely Follow-Up:** Do either of them use disk space? *No, both are virtual filesystems generated in RAM.*
- **Common Trap:** Confusing `/proc/sys/` (kernel `sysctl` tunables) with `/sys/` (`sysfs`).
</details>

<details>
<summary>2. [Basic] How do tools like `ps`, `top`, and `free` get their data without special privileges?</summary>

- **Concise Answer (2–5 sentences):** They open and read files under `/proc` (such as `/proc/<pid>/stat`, `/proc/<pid>/status`, `/proc/uptime`, and `/proc/meminfo`). Because those files are world-readable by default, unprivileged users can inspect system load and process stats using standard `open()` and `read()` calls.
- **Go Deeper:** Note that sensitive files like `/proc/<pid>/environ` or `/proc/<pid>/fd/` are restricted to the process owner (or root) so other users can't steal secrets or open FDs.
- **Likely Follow-Up:** What is `/proc/self`? *A symlink that always points to `/proc/<your-own-pid>` for whichever process accesses it.*
- **Common Trap:** Thinking `ps` queries a background daemon over a socket.
</details>

<details>
<summary>3. [Intermediate] If a process deletes an open log file (`rm app.log`), how can you still recover its data or see why disk space wasn't freed?</summary>

- **Concise Answer (2–5 sentences):** Unlinking `app.log` only removes its directory entry; the kernel keeps the inode and data blocks alive as long as the process holds an open file descriptor. You can inspect `/proc/<pid>/fd/` (which shows a symlink marked `(deleted)`) and read the file's contents directly through `/proc/<pid>/fd/<num>`!
- **Go Deeper:** To free the disk space without restarting the process, you can truncate `/proc/<pid>/fd/<num>` (e.g., `: > /proc/<pid>/fd/3`), whereas `rm` already ran.
- **Likely Follow-Up:** Why does `df -h` show 100% full while `du -sh /` shows 50% used? *Classic symptom of deleted-but-open files held by a running process.*
- **Common Trap:** Thinking `rm` immediately frees disk blocks even when a process has the file open.
</details>

<details>
<summary>4. [Intermediate] Why do changes written to `/proc/sys/` disappear after a reboot?</summary>

- **Concise Answer (2–5 sentences):** `/proc/sys/` is an in-memory interface directly modifying live kernel variables in RAM. Because `procfs` has no disk backing, any runtime change (like `echo 1 > /proc/sys/net/ipv4/ip_forward`) vanishes on reboot unless persisted in `/etc/sysctl.conf` or `/etc/sysctl.d/*.conf`.
- **Go Deeper:** On boot, `systemd-sysctl` reads `/etc/sysctl.d/*.conf` and writes those values back into `/proc/sys/`.
- **Likely Follow-Up:** Can you write to `/proc/sys/` inside a standard unprivileged Docker container? *No, `/proc/sys` is mounted read-only inside containers for security.*
- **Common Trap:** Editing `/proc/sys/` in production and forgetting `/etc/sysctl.d/`, causing an outage after the next kernel reboot.
</details>

<details>
<summary>5. [Intermediate] What information is inside `/proc/<pid>/maps`?</summary>

- **Concise Answer (2–5 sentences):** `/proc/<pid>/maps` lists every virtual memory region (VMA) mapped into that process's address space—including the executable's text/data segments, heap, stack, anonymous `mmap` regions, and shared libraries (`.so`), along with their start/end addresses and `rwxp` permissions.
- **Go Deeper:** Debuggers, ASLR checks, and memory-leak profilers read `/proc/<pid>/maps` (and `/proc/<pid>/smaps` for RSS/PSS breakdown).
- **Likely Follow-Up:** What does `p` vs `s` mean in `r-xp`? *`p` = private (copy-on-write), `s` = shared mapping.*
- **Common Trap:** Confusing `/proc/<pid>/maps` virtual address ranges with physical RAM usage (use `smaps` / `VmRSS` for physical resident memory).
</details>

<details>
<summary>6. [Advanced] Why does `free -m` inside a container often show the host's total RAM instead of the container's cgroup memory limit?</summary>

- **Concise Answer (2–5 sentences):** Because `free -m` reads `/proc/meminfo`, and the Linux kernel's `procfs` does not virtualise `/proc/meminfo` or `/proc/cpuinfo` per cgroup—those files always report global host hardware counters. Container-aware runtimes (JVM, Go, Python apps) must read `/sys/fs/cgroup/memory.max` (or use `LXCFS` FUSE overlays) to see their actual container limit.
- **Go Deeper:** Older JVMs that didn't check cgroups would allocate a 32 GB heap on a 64 GB host even inside a 1 GB container, triggering instant `OOMKilled`!
- **Likely Follow-Up:** Which `/proc` files *are* isolated per container? *`/proc/<pid>/` entries (filtered by the PID namespace) and `/proc/net/` (filtered by the network namespace).*
- **Common Trap:** Trusting `top` or `free` inside a container as accurate container resource limits.
</details>

<details>
<summary>7. [Advanced] Why does `/proc/<pid>/fd/3` work even though `ls -l` shows it as a symlink?</summary>

- **Concise Answer (2–5 sentences):** Although `/proc/<pid>/fd/3` looks like a symlink to `/var/log/app.log`, it is actually a special **"magic link"** in `procfs`: opening it resolves directly to the kernel's `struct file` / inode pointer rather than re-traversing the filesystem path—which is why it still works even if the file was deleted or is in another mount namespace!
- **Go Deeper:** This also means `open("/proc/self/fd/3")` can bypass directory `x` permissions if a process already holds an open FD, which is why `procfs` restricts `/proc/<pid>/fd` access carefully.
- **Likely Follow-Up:** How does `/proc/<pid>/ns/net` work with `setns()`? *Opening that magic link gives a file descriptor referencing the kernel's network namespace object.*
- **Common Trap:** Treating `/proc/<pid>/fd/*` as ordinary path-based symlinks.
</details>

<details>
<summary>8. [Advanced] What is the "one value per file" rule in `sysfs` (`/sys`), and why was it enforced?</summary>

- **Concise Answer (2–5 sentences):** Kernel developers designed `sysfs` with a strict convention that each attribute file should contain a single scalar value (or simple list) in plain ASCII, rather than complex multi-column tables like `/proc/stat` or `/proc/meminfo`. This makes parsing in scripts and libraries trivial and prevents breaking user-space parsers when new fields are added.
- **Go Deeper:** Adding a new metric in `sysfs` means adding a new attribute file rather than changing the layout of an existing file.
- **Likely Follow-Up:** Give an example of a `sysfs` single-value file. *`/sys/class/net/eth0/mtu` (contains `1500`) or `/sys/block/sda/queue/rotational` (`0` for SSD, `1` for HDD).*
- **Common Trap:** Assuming `/sys` uses binary structs; it uses single-value ASCII text.
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** You see `df -h` reporting `/var` at 100% capacity, but `du -sh /var/*` only accounts for 40% of the disk. Which `/proc` directory helps you find the culprit, and why?

<details>
<summary>Solution</summary>

Check **`/proc/<pid>/fd/`** (or run `lsof +L1`, which scans `/proc/*/fd/`). A running process still holds an open file descriptor to a large file that was `unlink`ed (`rm`ed), so the kernel cannot free its disk blocks until the process closes that FD or restarts.

</details>

---

## 14. Further Reading
- [`proc(5)` — Linux Manual Page](https://man7.org/linux/man-pages/man5/proc.5.html)
- [`sysfs(5)` — Linux Manual Page](https://man7.org/linux/man-pages/man5/sysfs.5.html)

---
**Navigation:** [Previous: Init and systemd](./02-init-and-systemd-concept.md) | [Module Index](./README.md) | [Next: Shells and Pipes](./04-shells-and-pipes-concept.md)
