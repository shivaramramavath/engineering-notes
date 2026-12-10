# Sandboxing and seccomp Overview

> **Summary:** **Sandboxing** confines an untrusted or high-risk process to a minimal set of files, namespaces, and system calls, with Linux **`seccomp-bpf`** filtering allowed syscalls at the kernel boundary to shrink the kernel attack surface.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Operating Systems |
| **Level** | Intermediate |
| **Prerequisites** | [ASLR, NX, and Stack Protection Concepts](./02-aslr-nx-stack-protection-concepts.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 20–30 min |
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
**OS sandboxing** restricts what a running process can see, modify, or invoke—even if the process itself is compromised. On Linux, a complete sandbox layers multiple kernel primitives:
- **Filesystem confinement:** `chroot` / `pivot_root`, Mount Namespaces, **Landlock** (unprivileged path-based rules).
- **Resource & visibility isolation:** **Namespaces** (PID, Network, Mount, User, IPC) and **cgroups** (CPU/memory limits).
- **Syscall filtering (`seccomp` / `seccomp-bpf`):** Secure Computing Mode attaches a **BPF (Berkeley Packet Filter)** program to a process that inspects every `syscall` number and its register arguments before the kernel executes it, returning `ALLOW`, `ERRNO`, `TRAP`, or `KILL`.

## 2. Why It Exists
The Linux kernel exposes **400+ system calls**, many of which are rarely needed by typical applications (e.g., `kexec_load`, `ptrace`, `bpf`, `io_uring`, `userfaultfd`, `mount`).
- Even an unprivileged Ring 3 process can invoke these syscalls and potentially trigger kernel-level bugs or container escapes.
- Standard DAC permissions (`rwx`) protect *files*, not *system calls*.
- `seccomp-bpf` enforces **Least Privilege at the syscall boundary**: a web renderer or PDF parser that only needs `read`, `write`, `brk`, and `exit` is blocked from calling `execve`, `socket`, or `openat`.

## 3. Intuition & Analogy
Imagine a **bank teller behind bulletproof glass**:
- **Namespaces / `pivot_root`:** The teller only sees their own small booth and cash drawer, unaware of the rest of the building.
- **DAC / Capabilities:** The teller's badge only opens their assigned drawer.
- **`seccomp-bpf`:** A **strict intercom menu**—the teller is only allowed to press 4 buttons (`deposit`, `withdraw`, `balance`, `help`). If a robber takes over the booth and tries to press `open_vault` or `fire_alarm` (`execve`, `socket`), the intercom hardware instantly disconnects the booth (`SECCOMP_RET_KILL_PROCESS`)!

## 4. How It Works

```mermaid
flowchart TD
    App["Sandboxed Process (Ring 3)"] -->|"syscall(nr, arg0, arg1, ...)"| Gate["Kernel Syscall Entry"]
    Gate --> Seccomp{"seccomp-bpf Filter"}
    Seccomp -->|SECCOMP_RET_ALLOW| Sys["Execute Kernel Syscall"]
    Seccomp -->|SECCOMP_RET_ERRNO| Err["Return -EPERM / -ENOSYS (no execution)"]
    Seccomp -->|SECCOMP_RET_KILL_PROCESS| Kill["Terminate Process (SIGSYS)"]
    Seccomp -->|SECCOMP_RET_USER_NOTIF| Broker["Forward to User-Space Supervisor"]
```

### Evolution of `seccomp`
1. **Strict Mode (`SECCOMP_SET_MODE_STRICT`, Linux 2.6.12):** Allows *only* 4 syscalls: `read`, `write`, `_exit`, and `sigreturn`. Anything else kills the thread with `SIGKILL`. Too rigid for most apps (can't even `malloc` via `brk`/`mmap`).
2. **Filter Mode (`SECCOMP_SET_MODE_FILTER` / `seccomp-bpf`, Linux 3.5+):** Runs an immutable, read-only **cBPF** program on `struct seccomp_data` (syscall number, architecture, instruction pointer, 6 register arguments).
   - **Rule of Irreversibility:** Once installed (typically with `PR_SET_NO_NEW_PRIVS` set first so `setuid` binaries can't regain privileges), a `seccomp` filter **cannot be removed** and is **inherited by all `fork()`/`execve()` children**.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **`seccomp-bpf`** | Linux kernel mechanism filtering syscalls per-process using a sandboxed BPF bytecode program. |
| **`PR_SET_NO_NEW_PRIVS`** | Process flag preventing `execve()` from granting elevated privileges (`setuid`/`setgid`/file caps), required for unprivileged `seccomp` installation. |
| **`chroot` / `pivot_root`** | Changing a process's root `/` directory (`pivot_root` swaps the actual mount root cleanly for containers). |
| **Namespaces** | Kernel isolation of global resources (PIDs, network interfaces, mounts, users, hostnames) per process group. |
| **Landlock** | Unprivileged Linux Security Module allowing processes to self-restrict filesystem and network access without `root`. |
| **TOCTOU (Time-of-Check to Time-of-Use)** | Race condition where a pointer argument checked by a filter is modified by another thread before the kernel reads it. |

## 6. Worked Example / Numerical
**Designing a Minimal `seccomp-bpf` Allowlist (Concept):**
Suppose a worker process parses untrusted JSON from stdin and writes results to stdout. After initialization (opening files and allocating initial memory), it drops privileges:
1. Call `prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0)` so future `execve` cannot elevate privileges.
2. Install a `seccomp-bpf` filter checking:
   - **Architecture check:** Verify `arch == AUDIT_ARCH_X86_64` (critical! Otherwise a 32-bit `int 0x80` syscall on x86-64 uses completely different syscall numbers!).
   - **Allowlist:**
     - `SYS_read`, `SYS_write`
     - `SYS_brk`, `SYS_mmap` (only if `!(prot & PROT_EXEC)`—enforcing `W^X`!)
     - `SYS_exit`, `SYS_exit_group`
   - **Default action:** `SECCOMP_RET_ERRNO | EPERM` (or `SECCOMP_RET_KILL_PROCESS`).
3. If a bug in the JSON parser tries to call `SYS_execve("/bin/sh")` or `SYS_socket()`, the kernel blocks it *before* the syscall handler ever runs!

## 7. Advantages, Disadvantages & Trade-Offs
- **`seccomp-bpf`:**
  - *Pros:* Minimal overhead (JIT-compiled BPF runs in nanoseconds), works without `root` (`PR_SET_NO_NEW_PRIVS`), shrinks kernel attack surface dramatically, inherited across `fork()`/`exec()`.
  - *Cons:* Cannot dereference **pointer arguments** (e.g., cannot inspect the filename string inside `openat(dirfd, path, flags)`—only register integers! That requires **Landlock**, **AppArmor/SELinux**, or **`SECCOMP_RET_USER_NOTIF`**); writing raw syscall allowlists is brittle across `glibc` upgrades (which may switch `open` $\to$ `openat` or `stat` $\to$ `newfstatat`).
- **`chroot`:** Easy, but **not a security boundary by itself** for `root` (a `root` process can escape `chroot` via open directory FDs or `mknod`). Containers use **`pivot_root` + Mount/User Namespaces + `seccomp` + Capabilities**.

## 8. Comparison Table
| Isolation Tool | Primary Scope | Requires `root`? | Inspects File Paths? | Typical Role |
| :--- | :--- | :---: | :---: | :--- |
| **`chroot`** | Swaps `/` path prefix | Yes (`CAP_SYS_CHROOT`) | Path prefix | Legacy isolation (not standalone security) |
| **Namespaces + `pivot_root`** | PID, Net, Mount, User, IPC | User NS: No (others via User NS) | Mount-table level | Container boundaries (Docker, Podman) |
| **`seccomp-bpf`** | Syscall numbers & register ints | No (with `NO_NEW_PRIVS`) | **No** (registers only) | Shrinks kernel syscall surface |
| **Landlock** | Filesystem hierarchies & ports | No | **Yes** (inode/path rules) | Unprivileged self-sandboxing |
| **SELinux / AppArmor** | System-wide MAC policy | Yes (admin policy) | **Yes** (labels / paths) | Host-wide daemon confinement |

## 9. Real-World Usage
- **Docker / containerd / Kubernetes:** Every container runs with a default **`seccomp-bpf` profile** that blocks ~44+ dangerous syscalls (`kexec_load`, `mount`, `reboot`, `ptrace`, `bpf`, `clock_settime`) out of 400+—protecting the shared host kernel.
- **Web Browsers (Chromium / Firefox):** Renderer processes run inside multi-layered sandboxes (`User Namespaces` + `seccomp-bpf` + `Landlock`) so even a renderer bug cannot read `~/.ssh` or launch shells.
- **OpenSSH (`sshd`):** Pre-authentication privilege-separated child runs in a tight `seccomp-bpf` + `chroot` sandbox.
- **systemd (`SystemCallFilter=`):** Services can declare `SystemCallFilter=@system-service` or `ProtectSystem=strict` directly in unit files.

## 10. Common Misconceptions
- **"`chroot` is a secure sandbox."** -> False! `chroot` only changes pathname resolution for `/`; it doesn't isolate PIDs, network, IPC, or `root` capabilities, and a `root` process can break out easily.
- **"`seccomp-bpf` can block opening `/etc/passwd` by inspecting the filename string."** -> False! `seccomp-bpf` only sees the 6 CPU register values (`uint64_t`) in `struct seccomp_data`—it cannot safely read user-space pointers like `const char *pathname` (to avoid TOCTOU races). Use **Landlock**, **Mount Namespaces**, or **SELinux/AppArmor** for path restrictions.
- **"Containers are lightweight VMs with their own kernels."** -> False! Containers share the **host OS kernel**, which is exactly why `seccomp-bpf`, namespaces, capabilities, and MAC are critical to prevent kernel-level escapes.

## 11. Quick Revision
- **Sandboxing** enforces least privilege by isolating visibility (Namespaces/`pivot_root`), resources (cgroups), paths (Landlock/MAC), and syscalls (`seccomp-bpf`).
- **`seccomp-bpf`** runs an immutable BPF filter at syscall entry, checking syscall numbers and integer register arguments.
- **`PR_SET_NO_NEW_PRIVS`** allows unprivileged processes to install `seccomp` filters safely because `setuid` binaries can no longer escalate.
- Always check **architecture (`AUDIT_ARCH`)** in `seccomp-bpf` to prevent 32-bit compatibility syscall bypasses.
- **`seccomp-bpf` cannot inspect pointer contents** (like file paths) due to TOCTOU races; pair it with **Mount Namespaces / Landlock / MAC**.
- **1-Minute Spoken Interview Answer:** "Sandboxing confines a process to the bare minimum files, resources, and kernel interfaces it needs, limiting damage if it's compromised. On Linux, containers and browsers layer namespaces and `pivot_root` for resource isolation with `seccomp-bpf` for syscall filtering. `seccomp-bpf` attaches an immutable BPF program to the kernel's syscall entry path, inspecting the architecture, syscall number, and integer arguments—allowing safe syscalls like `read` and `write` while blocking dangerous ones like `execve`, `mount`, or `ptrace`. Because `seccomp-bpf` can't safely dereference user-space pointer strings like file paths due to TOCTOU race conditions, it's paired with mount namespaces, Landlock, or SELinux/AppArmor for complete defense in depth."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is `seccomp-bpf`, and why do containers need it if they already have Namespaces and Capabilities?</summary>

- **Concise Answer (2–5 sentences):** `seccomp-bpf` is a Linux kernel feature that filters which system calls a process is allowed to make using a BPF program. While Namespaces isolate *what* resources a container sees and Capabilities limit `root` powers, all containers still share the **same host kernel** and its 400+ syscalls. `seccomp-bpf` blocks unnecessary or risky syscalls (like `kexec_load`, `userfaultfd`, or `bpf`) so bugs in those kernel paths cannot be reached from inside the container.
- **Go Deeper:** Docker's default seccomp profile blocks ~44+ syscalls while keeping normal workloads running transparently.
- **Likely Follow-Up:** What happens if a blocked syscall is called? (Depending on the filter's return action: `SECCOMP_RET_ERRNO` returns `-EPERM`/`-ENOSYS`, or `SECCOMP_RET_KILL_PROCESS` terminates the process immediately.)
- **Common Trap:** Thinking Docker namespaces alone block all dangerous syscalls.
</details>

<details>
<summary>2. [Basic] Why is `chroot` alone NOT considered a strong security boundary?</summary>

- **Concise Answer (2–5 sentences):** `chroot` only overrides how `/` is resolved for pathnames; it does not isolate processes (PIDs), networking, IPC, or `root` privileges. If a `root` process inside a `chroot` holds an open file descriptor to a directory outside, or calls `chroot` again without `chdir("/")`, it can break out—and it can still interact with hardware devices or kill host processes.
- **Go Deeper:** Containers use `pivot_root` inside a dedicated **Mount Namespace**, combined with dropping capabilities and User Namespaces, rather than relying on `chroot` alone.
- **Likely Follow-Up:** Why do services like `sshd` still use `chroot`? (As one *extra* layer alongside dropping to an unprivileged UID like `sshd` + `seccomp-bpf`!)
- **Common Trap:** Treating `chroot` as equivalent to a container or VM.
</details>

<details>
<summary>3. [Intermediate] Why can't `seccomp-bpf` inspect the filename string passed to `openat(dirfd, "/etc/shadow", flags)`?</summary>

- **Concise Answer (2–5 sentences):** `seccomp-bpf` only has read access to the CPU register values (`struct seccomp_data`) passed to the syscall—where `pathname` is just a virtual memory *pointer*, not the string itself. If `seccomp` dereferenced that user-space pointer to check the string, a second thread in the same process could overwrite the string in RAM right after the check and before `openat` reads it (**TOCTOU race condition**).
- **Go Deeper:** To enforce path-level restrictions, Linux provides **Landlock** (unprivileged), **AppArmor/SELinux** (kernel LSM hooks after the kernel copies the path safely), or **`SECCOMP_RET_USER_NOTIF`** (for supervisor-mediated opens).
- **Likely Follow-Up:** What *can* `seccomp-bpf` check on `mmap`? (Integer flags like `prot` and `flags`—e.g., blocking `PROT_WRITE | PROT_EXEC`!)
- **Common Trap:** Assuming `seccomp-bpf` filters by file path.
</details>

<details>
<summary>4. [Intermediate] Why is `PR_SET_NO_NEW_PRIVS` required before an unprivileged process can install a `seccomp-bpf` filter?</summary>

- **Concise Answer (2–5 sentences):** Without `NO_NEW_PRIVS`, an unprivileged user could install a `seccomp` filter that subtly breaks a `setuid root` binary (for example, making `setuid()` or `open()` return a fake error that tricks the `setuid` binary into skipping a security check or misbehaving) and then `execve()` that `setuid` binary. Setting `PR_SET_NO_NEW_PRIVS` ensures `execve()` can *never* grant new privileges, making unprivileged `seccomp` completely safe.
- **Go Deeper:** Once set, `NO_NEW_PRIVS` is irreversible for the process and all its descendants.
- **Likely Follow-Up:** Can `sudo` run inside a `NO_NEW_PRIVS` sandbox? (No—`sudo` will execute, but its `setuid` bit is ignored so it runs with the caller's unprivileged UID!)
- **Common Trap:** Thinking `seccomp` always requires `root` to install.
</details>

<details>
<summary>5. [Intermediate] Why must a `seccomp-bpf` filter always validate `seccomp_data.arch` first?</summary>

- **Concise Answer (2–5 sentences):** On x86-64 Linux, a 64-bit process can still invoke 32-bit compatibility syscalls (`int 0x80` or `x32` ABI), where syscall numbers are completely different (e.g., `SYS_exit` in 64-bit is `60`, whereas syscall `60` in 32-bit is `umask`; `execve` is `59` in 64-bit vs `11` in 32-bit). If a filter checks only the syscall number without verifying `arch == AUDIT_ARCH_X86_64`, a process could invoke blocked syscalls through the 32-bit table!
- **Go Deeper:** Best practice is to check `arch` in the very first BPF instruction and `KILL` on any unexpected architecture.
- **Likely Follow-Up:** What is the difference between allowlist vs. denylist in `seccomp-bpf`? (Allowlist—default `ERRNO`/`KILL`, explicitly permitting only needed syscalls—is far stronger than denylist, which misses new kernel syscalls.)
- **Common Trap:** Writing a `seccomp` filter that only checks `nr` without checking `arch`.
</details>

<details>
<summary>6. [Intermediate] Compare `SECCOMP_RET_ERRNO` vs. `SECCOMP_RET_KILL_PROCESS`.</summary>

- **Concise Answer (2–5 sentences):** `SECCOMP_RET_ERRNO` blocks the syscall from executing and returns a specified error code (like `-EPERM` or `-ENOSYS`) to user space, allowing well-behaved apps to fall back gracefully (e.g., if `clone3` is blocked, `glibc` falls back to `clone`). `SECCOMP_RET_KILL_PROCESS` immediately terminates the entire process with `SIGSYS`—ideal for strict sandboxes where an unexpected syscall indicates compromise.
- **Go Deeper:** Note the difference between `KILL_THREAD` (only kills the calling thread, potentially leaving other threads in a broken state) and `KILL_PROCESS` (kills the whole thread group cleanly).
- **Likely Follow-Up:** Why do container runtimes often return `ENOSYS` for unknown future syscalls rather than `EPERM`? (Because `glibc` treats `ENOSYS` as "kernel too old, use fallback," whereas `EPERM` causes immediate failure!)
- **Common Trap:** Using `KILL` on `clone3` or `statx` and breaking newer `glibc` versions.
</details>

<details>
<summary>7. [Advanced] What is Landlock, and how does it complement `seccomp-bpf`?</summary>

- **Concise Answer (2–5 sentences):** **Landlock** (introduced in Linux 5.13) is an unprivileged Linux Security Module that lets any process restrict its own future filesystem and network access (e.g., "I may only read `/app/data` and write `/tmp/out`") without needing `root`. It complements `seccomp-bpf` because `seccomp` filters *which syscalls* can run (no path inspection), while Landlock filters *which files/paths/ports* those syscalls may touch.
- **Go Deeper:** Like `seccomp` + `NO_NEW_PRIVS`, Landlock rulesets are stacked irreversibly and inherited across `fork()`/`exec()`.
- **Likely Follow-Up:** How does OpenBSD's `pledge` / `unveil` compare to Linux `seccomp` / Landlock? (`pledge` is conceptually like a high-level `seccomp` for syscall categories, and `unveil` is like Landlock for filesystem paths!)
- **Common Trap:** Thinking Landlock replaces `seccomp-bpf` (they protect orthogonal dimensions: paths/objects vs. kernel syscall surface).
</details>

<details>
<summary>8. [Basic] How does OS-level sandboxing (containers/`seccomp`) differ from a Virtual Machine (VM)?</summary>

- **Concise Answer (2–5 sentences):** A **VM** runs a full guest OS and its own kernel on virtualized hardware managed by a hypervisor (hardware Ring -1 / EL2 isolation). An **OS sandbox or container** runs processes directly on the **shared host kernel**, using software/kernel boundaries (`namespaces`, `cgroups`, `capabilities`, `seccomp-bpf`, `MAC`). Containers are lighter and faster to start, while VMs provide a smaller, hardware-enforced hypervisor boundary.
- **Go Deeper:** Tools like **Firecracker** (AWS Lambda) and **gVisor** bridge this gap by combining microVMs or user-space kernels with `seccomp-bpf` for multi-tenant untrusted code.
- **Likely Follow-Up:** When should you choose a microVM over a standard container? (When running arbitrary untrusted third-party code in multi-tenant clouds.)
- **Common Trap:** Assuming a container has its own isolated kernel.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** You are sandboxing a standalone image-decoding worker in Linux. It reads raw bytes from `fd 3` (stdin/pipe), decodes them in RAM, and writes pixels to `fd 4` (stdout/pipe). List the minimal kernel mechanisms you would layer to confine it without `root` privileges.
- **Solution:**
  1. Open `fd 3` and `fd 4` *before* activating the sandbox.
  2. Set `prctl(PR_SET_NO_NEW_PRIVS, 1, ...)`.
  3. Apply **Landlock** with an empty filesystem ruleset (denying all future `openat` path access).
  4. Apply **`seccomp-bpf`** (verifying `arch`) allowing only `read`, `write`, `brk`, `mmap`/`munmap` (without `PROT_EXEC`), `futex`, `exit`/`exit_group`, and returning `KILL_PROCESS` on everything else (blocking `execve`, `socket`, `openat`, `ptrace`).

**Problem 2:** A developer writes a `seccomp-bpf` rule to block `SYS_execve` (`59` on x86-64), but forgets to check `seccomp_data.arch`. Why is the sandbox incomplete?
- **Solution:** On x86-64 kernels with `IA32_EMULATION` enabled, a process can execute a 32-bit `int 0x80` syscall with `EAX = 11` (32-bit `execve`), bypassing the check for `59`! Always validate `arch == AUDIT_ARCH_X86_64` first.

## 14. Further Reading
- [Linux Kernel `seccomp(2)` Man Page](https://man7.org/linux/man-pages/man2/seccomp.2.html)
- [Linux Kernel Seccomp BPF Documentation](https://docs.kernel.org/userspace-api/seccomp_filter.html)
- [Linux Kernel Landlock Documentation](https://docs.kernel.org/userspace-api/landlock.html)

---
**Navigation:** [Previous: ASLR, NX, and Stack Protection Concepts](./02-aslr-nx-stack-protection-concepts.md) | [Module Index](./README.md) | Next: —
