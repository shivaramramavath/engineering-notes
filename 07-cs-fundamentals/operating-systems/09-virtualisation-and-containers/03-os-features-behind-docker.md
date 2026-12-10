# OS Features Behind Docker (OverlayFS, `pivot_root`, Capabilities & Seccomp)

> **Summary:** Beyond namespaces and cgroups, container runtimes rely on union filesystems (OverlayFS), `pivot_root`, Linux capabilities, and `seccomp-BPF` syscall filtering to build layered images and harden container boundaries.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [Namespaces and cgroups](./02-namespaces-and-cgroups-concept.md), [Sandboxing & Seccomp](../08-protection-and-security/README.md) |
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
A container runtime (`runc` / `containerd` / Docker) assembles five distinct Linux OS features to run an OCI container safely:
1. **Namespaces & cgroups** (isolation and resource limits).
2. **OverlayFS (Union Filesystem):** Stacks read-only image layers beneath a single writable container layer.
3. **`pivot_root()`:** Swaps the container's root directory (`/`) to the merged OverlayFS mount.
4. **Linux Capabilities:** Splits all-powerful `root` into ~40 fine-grained privileges and drops dangerous ones.
5. **`seccomp-BPF` + LSMs (AppArmor/SELinux):** Filters which syscalls and file paths the container is allowed to invoke.

---

## 2. Why It Exists
If you only put a process in namespaces and cgroups:
- It would still see the host's root filesystem unless its root directory is swapped (`pivot_root`).
- Duplicating a 500 MB rootfs for every container would waste gigabytes of disk (solved by **OverlayFS**).
- Running as `UID 0` inside a container without dropping capabilities or filtering syscalls would still let a process load kernel modules, mount host disks, or reboot the machine.

---

## 3. Intuition & Analogy
- **OverlayFS = Overhead Projector Transparencies:** You stack read-only base slides (Ubuntu layer + Python layer + App layer) on top of each other, then place one clear erasable sheet (`upperdir`) on top. You can see all the layers below, and when you draw or erase something, you only mark the top clear sheet without altering the original slides.
- **Capabilities & Seccomp = Hotel Keycard + Front Desk Rules:** Even if you are the "manager" of your suite (`UID 0` in the container), your keycard only opens your room (`CAP_NET_BIND_SERVICE`), not the building's boiler room (`CAP_SYS_ADMIN`), and the front desk (`seccomp`) blocks banned requests like `kexec_load`.

---

## 4. How It Works
```mermaid
flowchart TB
    Merged["Merged View (/ inside container)"] --> Upper["upperdir (Read-Write Container Layer)"]
    Merged --> Work["workdir (Atomic Copy-Up Scratch)"]
    Merged --> Lower3["lowerdir 3: App Code (Read-Only)"]
    Lower3 --> Lower2["lowerdir 2: Python 3.12 (Read-Only)"]
    Lower2 --> Lower1["lowerdir 1: Alpine Base (Read-Only)"]
```

### 1. OverlayFS & Copy-Up
- **`lowerdir`:** One or more read-only image layers shared across all containers using that image.
- **`upperdir`:** A single per-container read-write directory.
- **Reads:** Checked in `upperdir` first; if absent, served from `lowerdir`.
- **Writes / Modifies (Copy-Up):** If a container modifies a file in `lowerdir`, OverlayFS copies the entire file into `upperdir` first, then applies the edit there.
- **Deletes (Whiteout):** Deleting a `lowerdir` file creates a zero-byte character device `(0,0)` called a **whiteout file** in `upperdir` to hide the lower file without mutating `lowerdir`.

### 2. `pivot_root()` vs `chroot()`
- `chroot()` only changes the apparent `/` path for a process, leaving old directory file descriptors and mount tricks vulnerable to escape.
- `pivot_root(new_root, put_old)` atomically swaps the **entire mount namespace's** root filesystem and unmounts `put_old` (the host root), making filesystem escape much harder.

### 3. Capabilities & Seccomp-BPF
- **Capabilities:** Docker drops most of the ~40 Linux capabilities by default (e.g., `CAP_SYS_ADMIN`, `CAP_SYS_MODULE`, `CAP_NET_ADMIN`), keeping only a minimal set like `CAP_NET_BIND_SERVICE` (bind ports < 1024) and `CAP_CHOWN`.
- **Seccomp-BPF:** Attaches a Berkeley Packet Filter to the process that inspects every syscall number and arguments before execution; Docker's default profile blocks ~44+ dangerous syscalls (e.g., `reboot`, `kexec_load`, `init_module`, `ptrace` on older kernels).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **OverlayFS** | Linux union filesystem stacking read-only `lowerdir`s under a writable `upperdir`. |
| **Copy-Up** | Copying a file from `lowerdir` to `upperdir` on its first write inside a container. |
| **Whiteout File** | Special marker in `upperdir` hiding a deleted file that still exists in `lowerdir`. |
| **`pivot_root()`** | Syscall that moves the root mount of the current mount namespace to a new directory. |
| **Linux Capabilities** | Fine-grained privilege bits splitting `root` power (e.g., `CAP_NET_BIND_SERVICE`). |
| **`seccomp-BPF`** | Kernel syscall filter using eBPF/cBPF rules to allow, deny (`EPERM`), or kill syscalls. |

---

## 6. Worked Example / Numerical
**Scenario:** An image has 3 read-only layers:
- Layer 1 (Base OS): **80 MB**
- Layer 2 (Runtime): **120 MB**
- Layer 3 (App): **50 MB** (includes a **40 MB** static lookup file `data.bin` and **10 MB** code).

You launch **10 containers** from this image:
- 9 containers only read `data.bin` and write **2 MB** of logs each.
- 1 container appends 1 byte to `data.bin` (triggering **copy-up**) and writes **2 MB** of logs.

**Total Disk Usage:**
1. **Shared read-only image layers (stored once):**
   $$80 + 120 + 50 = 250\text{ MB}$$
2. **9 read-only-data containers:**
   $$9 \times 2\text{ MB} = 18\text{ MB}$$
3. **1 container with copy-up on `data.bin`:**
   $$40\text{ MB (copied-up file)} + 2\text{ MB (logs)} = 42\text{ MB}$$
4. **Total Disk Used:**
   $$250 + 18 + 42 = \mathbf{310\text{ MB}}$$
*(Without OverlayFS layer sharing, 10 full copies would consume $10 \times 250 + 20 = \mathbf{2,520\text{ MB}}$!)*

---

## 7. Advantages, Disadvantages & Trade-Offs
| Mechanism | Advantages | Disadvantages | Trade-Off |
| :--- | :--- | :--- | :--- |
| **OverlayFS** | Fast image builds/pulls (cached layers); massive disk and page-cache savings. | First write to a large `lowerdir` file triggers full-file **copy-up** latency; poor performance for heavy database writes. | Trades write-heavy I/O performance (use Volumes instead) for image sharing. |
| **Seccomp + Capabilities** | Blocks entire classes of kernel exploits and container escapes with minimal CPU cost. | Overly strict profiles can break debugging tools (`strace`/`gdb` need `ptrace`) or legacy apps. | Trades unrestricted syscalls for least-privilege defence in depth. |

---

## 8. Comparison Table
| Feature | Purpose in Docker | Kernel Mechanism |
| :--- | :--- | :--- |
| **Layered Images** | Share base OS/libs across containers | OverlayFS (`lowerdir` / `upperdir`) |
| **Root Filesystem Switch** | Hide host `/` from container | `mnt` namespace + `pivot_root()` |
| **Privilege Reduction** | Prevent container `root` from acting as host `root` | Linux Capabilities + `user` namespace |
| **Syscall Filtering** | Block dangerous kernel APIs (`kexec_load`, `reboot`) | `seccomp-BPF` |
| **Mandatory Access Control** | Restrict file paths and socket access even for root | AppArmor / SELinux (LSM) |

---

## 9. Real-World Usage
- **Docker Volumes (`-v` / `--mount`):** Bypass OverlayFS completely by bind-mounting a host directory directly into the container's `mnt` namespace—essential for databases (PostgreSQL, MySQL) to avoid copy-up overhead and persist data.
- **Distroless / Minimal Images:** Pair `seccomp-BPF` and dropped capabilities with images containing no shell (`sh`/`bash`), shrinking the post-compromise attacker toolkit.

> **Practical Cross-Link:** For practical `Dockerfile` layer caching, multi-stage builds, and volume commands, see [Docker](../../../04-devops/docker/README.md).

---

## 10. Common Misconceptions
1. **"Deleting a large file in a later `Dockerfile` `RUN` step shrinks the final image."** — False! It only creates a **whiteout file** in the new layer; the original file remains in the lower layer unless you delete it in the *same* `RUN` command or use a multi-stage build.
2. **"Copy-up only copies the modified 4 KB block."** — False in OverlayFS! OverlayFS performs **file-level** copy-up: modifying 1 byte of a 500 MB file copies all 500 MB into `upperdir` first.
3. **"`chroot` is enough to jail a container securely."** — False. A `UID 0` process can break out of `chroot` using nested `chroot` + `chdir("..")` tricks; `pivot_root` + mount namespaces + dropping capabilities are required.

---

## 11. Quick Revision
- **OverlayFS** merges read-only `lowerdir` layers with one writable `upperdir` per container.
- Modifying a lower-layer file triggers **file-level copy-up** into `upperdir`; deleting it creates a **whiteout** entry.
- Use **Volumes** for databases and heavy writes to bypass OverlayFS copy-up overhead and persist data.
- **`pivot_root()`** replaces the mount namespace's `/` cleanly (much stronger than `chroot()`).
- **Capabilities** (dropping `CAP_SYS_ADMIN`, etc.) + **`seccomp-BPF`** (blocking ~44+ syscalls) + **LSMs** (AppArmor/SELinux) provide defence in depth.

- **1-Minute Spoken Interview Answer:** "Beyond namespaces and cgroups, Docker relies on four key Linux OS features. First, OverlayFS stacks read-only image layers (`lowerdir`) underneath a single writable container layer (`upperdir`), saving disk and RAM via page-cache sharing; modifying a lower-layer file triggers a file-level copy-up, which is why databases should use volumes instead. Second, the runtime uses `pivot_root` inside a mount namespace to swap the container's root directory cleanly, which is much harder to escape than `chroot`. Third, it drops dangerous Linux capabilities like `CAP_SYS_ADMIN` so container root isn't all-powerful. Fourth, it attaches a `seccomp-BPF` filter—alongside AppArmor or SELinux—to block dangerous syscalls like `kexec_load` or `reboot`."

---

## 12. Interview Questions with Answers
> 8 distinct graded questions (`[Basic]`, `[Intermediate]`, `[Advanced]`).

<details>
<summary>1. [Basic] Why shouldn't you store a production database's data files inside the container's writable OverlayFS layer?</summary>

- **Concise Answer (2–5 sentences):** First, the container's writable layer is ephemeral—when the container is removed, all data in `upperdir` is deleted. Second, OverlayFS adds copy-up overhead and extra VFS indirection on writes, whereas a bind mount or Docker volume writes directly to the host filesystem with native I/O speed and persistence.
- **Go Deeper:** Even `fsync()` durability guarantees can be trickier through layered filesystems than on a direct XFS/ext4 volume.
- **Likely Follow-Up:** Does a Docker volume use OverlayFS? *No, a volume is a direct mount into the container's mount namespace.*
- **Common Trap:** Thinking containers automatically persist files written to `/var/lib/postgresql/data` without a volume.
</details>

<details>
<summary>2. [Basic] Why does `rm bigfile.tar.gz` in a separate `Dockerfile` `RUN` instruction fail to reduce image size?</summary>

- **Concise Answer (2–5 sentences):** Each `RUN` instruction creates an immutable read-only image layer. Deleting a file in a later layer only writes a **whiteout** marker in the new layer to hide the file; the original `bigfile.tar.gz` bytes remain stored inside the earlier layer.
- **Go Deeper:** To avoid shipping temporary build artifacts, chain download + extract + delete inside a single `RUN` command (`&& rm ...`) or use **multi-stage builds**.
- **Likely Follow-Up:** How does OverlayFS represent a whiteout file on Linux? *As a character device with major/minor numbers `0, 0` matching the deleted filename in `upperdir`.*
- **Common Trap:** Assuming Docker automatically compacts or garbage-collects deleted files across read-only layers.
</details>

<details>
<summary>3. [Intermediate] What is OverlayFS copy-up, and when does it hurt performance?</summary>

- **Concise Answer (2–5 sentences):** Copy-up occurs the first time a container opens a file from a read-only `lowerdir` for writing or metadata changes (like `chmod`/`chown`). OverlayFS copies the *entire* file from `lowerdir` into `upperdir` before allowing the modification, which causes a latency spike if the file is large (e.g., an SQLite file or large log).
- **Go Deeper:** Subsequent writes to that file hit `upperdir` directly with no further copy-up.
- **Likely Follow-Up:** Does `chown -R` on a large `lowerdir` directory in a Dockerfile `RUN` step double the image size? *Yes! Because changing ownership triggers copy-up of every file into the new layer.*
- **Common Trap:** Thinking OverlayFS does block-level copy-on-write like Btrfs or ZFS.
</details>

<details>
<summary>4. [Intermediate] Why do container runtimes use `pivot_root()` instead of `chroot()`?</summary>

- **Concise Answer (2–5 sentences):** `chroot()` only changes the process's `/` path lookup without unmounting the host filesystem, so a privileged process can escape using open directory file descriptors and relative `..` traversal. `pivot_root()` atomically replaces the root mount of the entire mount namespace and allows the runtime to `umount` the old host root completely.
- **Go Deeper:** After `pivot_root(".", "put_old")` and `umount2("/put_old", MNT_DETACH)`, the host filesystem is no longer reachable in that mount namespace at all.
- **Likely Follow-Up:** Why must `pivot_root` be combined with a `mnt` namespace? *Because `pivot_root` affects the entire mount namespace; without a private `mnt` namespace, it would swap `/` for the whole host!*
- **Common Trap:** Using `chroot` and `pivot_root` interchangeably.
</details>

<details>
<summary>5. [Intermediate] Why is granting `--cap-add=SYS_ADMIN` (or `--privileged`) to a container dangerous?</summary>

- **Concise Answer (2–5 sentences):** `CAP_SYS_ADMIN` is the "new root" capability in Linux, granting permission to mount filesystems, manipulate namespaces, load BPF programs, and configure kernel interfaces. With `CAP_SYS_ADMIN`, a container can often mount the host disk or abuse cgroup `release_agent` hooks to achieve a full container escape.
- **Go Deeper:** `--privileged` is even worse: it grants *all* capabilities, disables `seccomp`, disables AppArmor/SELinux, and exposes all host `/dev` devices.
- **Likely Follow-Up:** What is the principle of least privilege for capabilities in Docker? *`--cap-drop=ALL` followed by `--cap-add` for only the exact capability needed (e.g., `NET_BIND_SERVICE`).*
- **Common Trap:** Thinking `--privileged` just means "run as root user inside the container."
</details>

<details>
<summary>6. [Intermediate] How does `seccomp-BPF` protect the host kernel from containers?</summary>

- **Concise Answer (2–5 sentences):** `seccomp-BPF` attaches a kernel-enforced filter to container processes that intercepts every system call before it executes in the kernel. Docker's default profile uses an allowlist blocking ~44+ high-risk or rarely needed syscalls (like `kexec_load`, `reboot`, `init_module`, `keyctl`), returning `EPERM` so bugs in those kernel code paths cannot be exploited.
- **Go Deeper:** `seccomp` runs in kernel space on the syscall boundary, adding negligible overhead (nanoseconds) while dramatically shrinking the kernel attack surface.
- **Likely Follow-Up:** Why can't `strace` or `gdb` attach to processes inside a default Docker container? *Because `ptrace` is blocked by default (unless `SYS_PTRACE` and an adjusted seccomp profile are enabled) to prevent process memory injection.*
- **Common Trap:** Confusing `seccomp` (filters syscalls) with Linux capabilities (gates privileged operations) or AppArmor (gates file/network paths).
</details>

<details>
<summary>7. [Advanced] How does OverlayFS + the Linux page cache save RAM when running 50 copies of the same container?</summary>

- **Concise Answer (2–5 sentences):** Because all 50 containers read the exact same `lowerdir` inode on the host filesystem, the Linux kernel's VFS page cache caches each shared binary or `.so` page **once** in physical RAM and maps it read-only into all 50 containers' virtual address spaces.
- **Go Deeper:** Note that this page-cache sharing works cleanly with **OverlayFS** (which passes reads down to the underlying ext4/xfs inode), whereas some older block-level storage drivers (like `devicemapper`) could duplicate pages if not carefully configured.
- **Likely Follow-Up:** What happens to RAM sharing if one container modifies a shared library file? *Copy-up creates a new inode in that container's `upperdir`, so only that container gets a private copy in the page cache.*
- **Common Trap:** Thinking each container loads its own separate copy of `libc.so` into physical RAM.
</details>

<details>
<summary>8. [Advanced] Compare `seccomp` vs AppArmor/SELinux in container security.</summary>

- **Concise Answer (2–5 sentences):** `seccomp-BPF` operates at the **system call interface**, filtering *which* syscalls (and scalar arguments) a process may invoke, but it cannot dereference pointer arguments like file paths. AppArmor and SELinux are **Linux Security Modules (LSMs)** that operate inside kernel hooks *after* the syscall resolves paths/inodes, enforcing Mandatory Access Control on specific files, capabilities, and sockets.
- **Go Deeper:** Because `seccomp` cannot safely inspect user-space pointers (due to TOCTOU races), LSMs are essential for path-based confinement (e.g., blocking writes to `/proc/sysrq-trigger`).
- **Likely Follow-Up:** Why can't `seccomp` safely filter by filename string? *Because the filename is a user-space pointer; another thread could overwrite the string in memory between seccomp's check and the kernel's `openat()` read (TOCTOU).*
- **Common Trap:** Thinking `seccomp` replaces AppArmor/SELinux or vice versa; they are complementary layers.
</details>

---

## 13. Practice Problems with Solutions
**Problem 1:** A `Dockerfile` has:
1. `FROM ubuntu:24.04` (80 MB)
2. `RUN apt-get update && apt-get install -y python3` (adds 120 MB)
3. `COPY large_dataset.csv /app/` (adds 300 MB)
4. `RUN rm /app/large_dataset.csv`

What is the final image size, and why? How would you fix it?

<details>
<summary>Solution</summary>

- **Final size:** **~500 MB** ($80 + 120 + 300 + \text{tiny whiteout}$). Step 4 only adds a whiteout file in Layer 4; Layer 3 still retains all 300 MB of `large_dataset.csv`.
- **Fix:** Never copy temporary files you intend to delete in a later layer—either remove them in the *same* `RUN` step (e.g., download, process, and `rm` in one `RUN`) or use a **multi-stage build** (`COPY --from=builder`) so only final artifacts enter the runtime image.

</details>

---

## 14. Further Reading
- [Linux Kernel OverlayFS Documentation](https://docs.kernel.org/filesystems/overlayfs.html)
- [`capabilities(7)` — Linux Manual Page](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [`seccomp(2)` — Linux Manual Page](https://man7.org/linux/man-pages/man2/seccomp.2.html)
- [Docker Engine Security Documentation](https://docs.docker.com/engine/security/)

---
**Navigation:** [Previous: Namespaces and cgroups](./02-namespaces-and-cgroups-concept.md) | [Module Index](./README.md) | Next: —
