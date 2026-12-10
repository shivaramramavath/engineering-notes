# Operating Systems Interview Question Bank

> **Target Count:** 156 graded `<details>` questions + 50 rapid-fire one-liners | **Editorial Importance:** Core / Common / Advanced

---

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition or outcome in 1–2 crisp sentences before diving into internals.
2. **Mechanism:** Explain how the kernel or hardware implements it (e.g., trap/syscall, page table walk, `futex`, `clone()`, cgroups) or walk through a concrete numerical example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors, performance/memory/security trade-offs, and edge cases.

---

## 2. Rapid-Fire One-Liners

| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What is the core difference between kernel mode and user mode? | Kernel mode (Ring 0) can execute privileged CPU instructions and access all hardware; user mode (Ring 3) traps to the kernel via syscalls. |
| 2 | How does a user program invoke a kernel service? | Via a software interrupt / `syscall` instruction that switches CPU privilege to Ring 0 and dispatches through the syscall table. |
| 3 | Interrupt vs Trap vs Exception? | Interrupts are asynchronous external hardware signals; traps are intentional synchronous syscalls/breakpoints; exceptions are synchronous CPU faults (e.g., divide-by-zero, page fault). |
| 4 | Monolithic kernel vs Microkernel? | Monolithic runs VFS, drivers, and networking in Ring 0 for speed (Linux); microkernel keeps only minimal IPC/scheduling in Ring 0 for fault isolation (seL4). |
| 5 | What is stored in a Process Control Block (PCB)? | PID, process state, CPU registers/PC, memory-management pointers (`CR3`), open file descriptor table, and scheduling/accounting info. |
| 6 | What does `fork()` return? | Returns `0` to the child process, the child's PID (`> 0`) to the parent, and `-1` on error. |
| 7 | What does `execve()` do? | Replaces the current process's code, data, heap, and stack with a new program while keeping the same PID and open FDs (unless `FD_CLOEXEC`). |
| 8 | Zombie vs Orphan process? | A zombie has exited but its parent hasn't called `wait()`; an orphan is still running after its parent died and is adopted by PID 1. |
| 9 | Why do threads switch faster than processes? | Threads share the same virtual address space (`CR3`/page tables), avoiding a TLB flush and full address-space teardown. |
| 10 | What is a race condition? | A bug where program correctness depends on the unpredictable interleaving of concurrent threads accessing shared mutable state. |
| 11 | Mutex vs Binary Semaphore? | A mutex has **ownership** (only the locking thread can unlock it); a semaphore is a **signalling** counter with no ownership. |
| 12 | Spinlock vs Mutex? | A spinlock busy-waits burning CPU (good for tiny critical sections in kernel/multiprocessors); a mutex sleeps and yields the CPU. |
| 13 | What is Priority Inversion? | A high-priority task waits on a lock held by a low-priority task that gets preempted by a medium-priority task; fixed by Priority Inheritance. |
| 14 | What are the 4 Coffman conditions for deadlock? | Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait—all four must hold simultaneously. |
| 15 | How does Banker's Algorithm handle deadlock? | Deadlock **avoidance**: checks before every allocation whether the resulting state leaves a valid Safe Sequence. |
| 16 | Deadlock vs Livelock vs Starvation? | Deadlock = blocked forever; Livelock = actively changing state without progress; Starvation = runnable but indefinitely denied CPU/resources. |
| 17 | Internal vs External Fragmentation? | Internal = wasted space *inside* an allocated fixed block/page; External = free memory scattered in small unusable holes *between* allocations. |
| 18 | What is the TLB? | Translation Lookaside Buffer—a fast hardware associative cache inside the MMU caching recent `VPN -> PFN` translations. |
| 19 | What is a Page Fault? | A CPU exception raised when a process accesses a virtual page not currently mapped in RAM (or with invalid permissions). |
| 20 | Major vs Minor Page Fault? | Minor = page is already in RAM (e.g., page cache/CoW), just needs PTE update; Major = requires slow disk/swap I/O. |
| 21 | What is Belady's Anomaly? | In FIFO page replacement, increasing the number of physical frames can counterintuitively *increase* page faults. |
| 22 | What is Thrashing? | A collapse in CPU utilisation when processes spend more time paging to/from disk than executing instructions because their working sets exceed RAM. |
| 23 | What is Copy-on-Write (CoW) in `fork()`? | Parent and child initially share read-only physical pages; the kernel only copies a page when either process attempts to write to it. |
| 24 | Stack vs Heap growth and speed? | Stack grows automatically via pointer arithmetic (fast, LIFO, per-thread); Heap is dynamically managed (`malloc`/`free`, shared, slower). |
| 25 | What is an inode in Linux? | A filesystem metadata struct storing file size, permissions, timestamps, link count, and block pointers—everything *except* the filename. |
| 26 | Hard Link vs Soft (Symbolic) Link? | Hard link is another directory entry pointing to the same inode number; symlink is a separate inode storing a target path string. |
| 27 | Why do filesystems use Journaling (e.g., ext4)? | To write metadata/data intentions to a sequential log before updating structures in place, enabling fast crash recovery without full `fsck`. |
| 28 | RAID 0 vs RAID 1 vs RAID 5 vs RAID 10? | RAID 0 = striping (no redundancy); RAID 1 = mirroring; RAID 5 = striping + single parity; RAID 10 = mirrored stripes (fast + fault-tolerant). |
| 29 | Why is SSD random write slower than SSD random read (Write Amplification)? | Flash memory can read/write pages (4–16 KB), but must erase entire blocks (MBs) via garbage collection before rewriting. |
| 30 | What is DMA (Direct Memory Access)? | Hardware controller transfers data directly between I/O devices and RAM, interrupting the CPU only once when finished. |
| 31 | What is the Linux Page Cache? | Unused physical RAM used by the kernel to cache disk blocks, making repeated file reads hit RAM instead of disk. |
| 32 | What is ASLR? | Address Space Layout Randomisation—randomising stack, heap, and library base addresses at process start to thwart memory-corruption exploits. |
| 33 | What is NX / DEP? | Non-Executable memory bit in page tables marking stack/heap pages non-executable to block shellcode injection. |
| 34 | What is a Stack Canary? | A random secret value placed before the saved return address on the stack, checked before `ret` to detect buffer overflows. |
| 35 | What is `seccomp-BPF`? | A Linux kernel filter using BPF rules to restrict which syscalls a sandboxed/container process is permitted to invoke. |
| 36 | VM vs Container? | VM virtualises hardware via a hypervisor and boots a Guest OS kernel; a container isolates user-space processes on a shared Host OS kernel. |
| 37 | Type 1 vs Type 2 Hypervisor? | Type 1 runs directly on bare metal (ESXi, KVM, Hyper-V); Type 2 runs as an app on a Host OS (VirtualBox, VMware Workstation). |
| 38 | Namespaces vs cgroups? | Namespaces isolate what a process can *see* (PID, net, mnt); cgroups limit what a process can *consume* (CPU, RAM, I/O, PIDs). |
| 39 | What is OverlayFS copy-up? | Copying an entire file from a read-only `lowerdir` image layer to the writable `upperdir` on its first modification. |
| 40 | `SIGTERM` (15) vs `SIGKILL` (9)? | `SIGTERM` is catchable for graceful shutdown; `SIGKILL` cannot be caught or ignored and immediately kills the process. |
| 41 | What does exit code `137` mean? | Process was terminated by `SIGKILL` ($128 + 9 = 137$), commonly from `kill -9` or the OOM killer. |
| 42 | What permission bit is needed to delete a file? | Write (`w`) + Execute (`x`) on the **parent directory**, not write permission on the file itself. |
| 43 | What does `umask 027` produce for new files and dirs? | `0666 & ~027 = 0640` (`rw-r-----`) for files; `0777 & ~027 = 0750` (`rwxr-x---`) for directories. |
| 44 | What are PID 1's two critical duties? | Starting/supervising system services and reaping orphaned zombie processes via `waitpid()`. |
| 45 | `/proc` vs `/sys`? | `/proc` exposes per-process state and `sysctl` tunables; `/sys` exposes structured hardware devices, drivers, and cgroups—both in RAM. |
| 46 | Why must `cd` be a shell builtin? | An external binary runs in a child process and cannot change its parent shell's current working directory. |
| 47 | What does `cmd > out.txt 2>&1` do? | Redirects stdout (1) to `out.txt`, then duplicates FD 1 onto stderr (2), sending both streams to `out.txt`. |
| 48 | What triggers `SIGPIPE`? | Writing to a pipe or socket whose reading end has already been closed. |
| 49 | What is `convoy effect` in CPU scheduling? | Short CPU-bound/I/O-bound jobs piling up behind one long CPU-bound job in non-preemptive FCFS scheduling. |
| 50 | What is `vruntime` in Linux CFS? | Virtual runtime—actual CPU execution time scaled inversely by process priority weight (`nice`), stored in a Red-Black Tree. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: Foundations & Kernel Architecture (Q1–Q13)

<details>
<summary>1. [Basic] What are the core responsibilities of an Operating System?</summary>

- **Concise Answer:** An OS acts as both a **resource manager** (multiplexing CPU, RAM, disk, and network fairly and safely across competing programs) and an **extended machine / abstraction layer** (turning messy hardware registers into clean abstractions like processes, virtual memory, files, and sockets).
- **Go Deeper:** Without an OS, every application would need its own hardware drivers and would overwrite other programs' memory.
- **Likely Follow-Up:** What is the difference between the OS and the Kernel? *The kernel is the core Ring-0 component running permanently in memory; the OS includes the kernel plus system libraries, shells, init, and utilities.*
- **Common Trap:** Describing the OS as "just the GUI or shell."
</details>

<details>
<summary>2. [Basic] Explain the transition from User Mode (Ring 3) to Kernel Mode (Ring 0) during a system call.</summary>

- **Concise Answer:** When a user program calls `read()`, `libc` places the syscall number and arguments into registers and executes `syscall` (on x86-64). The CPU hardware switches privilege to Ring 0, saves the user instruction pointer and stack pointer, switches to the kernel stack, and jumps to the kernel's syscall handler table.
- **Go Deeper:** On completion, `sysret` restores user registers and drops back to Ring 3. Because this privilege switch saves/restores registers and can pollute caches/Spectre mitigations (KPTI), syscalls are orders of magnitude slower than normal function calls.
- **Likely Follow-Up:** How does `vDSO` speed up `gettimeofday()`? *The kernel maps a read-only page with clock state into user space so `gettimeofday()` runs without a Ring-0 trap.*
- **Common Trap:** Saying a syscall triggers a full process context switch; it stays in the *same* process, just switching privilege mode.
</details>

<details>
<summary>3. [Basic] Compare Batch, Time-Sharing, and Real-Time Operating Systems (RTOS).</summary>

- **Concise Answer:** Batch OSes group jobs with no user interaction to maximise throughput. Time-sharing OSes (Linux, Windows, macOS) use rapid preemptive time-slicing for interactive responsiveness. Real-Time OSes (FreeRTOS, VxWorks) guarantee **deterministic bounded latency** (hard RTOS never misses a deadline; soft RTOS minimises misses).
- **Go Deeper:** In a hard RTOS (airbag controller, pacemaker), average throughput matters less than worst-case interrupt/scheduling latency.
- **Likely Follow-Up:** Is standard Linux a hard RTOS? *No, though the `PREEMPT_RT` patchset converts most kernel locks into preemptible mutexes for soft/near-hard real-time use.*
- **Common Trap:** Thinking "real-time" means "fastest average throughput."
</details>

<details>
<summary>4. [Intermediate] Compare Monolithic, Microkernel, and Hybrid kernel architectures.</summary>

- **Concise Answer:** Monolithic kernels (Linux) run scheduling, VFS, networking, and drivers in one Ring-0 address space for fast zero-copy calls, at the risk that a driver bug crashes the whole OS. Microkernels (MINIX 3, seL4) keep only IPC, basic scheduling, and memory mapping in Ring 0, running drivers in isolated user-space servers at the cost of IPC overhead. Hybrid kernels (Windows NT, XNU/macOS) keep performance-critical subsystems in Ring 0 while modularising others.
- **Go Deeper:** Linux mitigates monolithic risk via loadable kernel modules (`.ko`) and eBPF verification, though a bad `.ko` can still panic the kernel.
- **Likely Follow-Up:** Why did microkernels struggle historically? *Frequent user-kernel IPC context switches (e.g., Mach in the 1990s), though L4/seL4 dramatically reduced IPC cost.*
- **Common Trap:** Calling macOS (XNU) or Windows NT a pure microkernel; both run graphics/drivers/FS in Ring 0 as hybrids.
</details>

<details>
<summary>5. [Intermediate] Distinguish hardware interrupts, traps, and CPU exceptions with examples.</summary>

- **Concise Answer:** **Interrupts** are asynchronous external hardware signals (timer tick, NVMe completion, NIC packet). **Traps** are intentional synchronous instructions (`syscall`, `int 3` debugger breakpoint). **Exceptions (faults/aborts)** are synchronous errors triggered by the current instruction (page fault, divide-by-zero, general protection fault).
- **Go Deeper:** For a fault (like a page fault), the saved `RIP` points to the *faulting* instruction so it can be re-executed after the OS maps the page; for a trap (`syscall`), `RIP` advances to the *next* instruction.
- **Likely Follow-Up:** What is the Interrupt Descriptor Table (IDT)? *The x86 array mapping interrupt/exception vector numbers (0–255) to kernel handler addresses.*
- **Common Trap:** Treating interrupts and exceptions as identical; interrupts are asynchronous to the running instruction stream.
</details>

<details>
<summary>6. [Intermediate] Walk through the Linux boot sequence from power-on to user-space login.</summary>

- **Concise Answer:** On power-on, CPU firmware (**UEFI/BIOS**) runs POST, finds the EFI System Partition, and loads the bootloader (**GRUB2**). GRUB loads the compressed kernel (`vmlinuz`) and initial RAM disk (`initramfs`) into RAM. The kernel initialises CPU/MMU/drivers, mounts `initramfs` to load storage drivers, pivots to the real root filesystem, and executes `/sbin/init` (`systemd`) as **PID 1**.
- **Go Deeper:** `initramfs` solves the chicken-and-egg problem when `/` is on LVM, LUKS encryption, or NVMe/RAID requiring modules before `/` can be mounted.
- **Likely Follow-Up:** What happens if the kernel cannot mount `/`? *It drops into an `initramfs` rescue shell or panics with `VFS: Unable to mount root fs`.*
- **Common Trap:** Forgetting `initramfs` or thinking GRUB directly starts `systemd`.
</details>

<details>
<summary>7. [Intermediate] Why is buffered I/O (`stdio` `fwrite`) faster than raw `write()` syscalls for many small writes?</summary>

- **Concise Answer:** Calling `write(fd, &byte, 1)` 10,000 times triggers 10,000 expensive Ring-3-to-Ring-0 transitions. `libc` `fwrite()` buffers small writes in a user-space 4–8 KB buffer and issues a single `write()` syscall only when the buffer fills or `fflush()` is called.
- **Go Deeper:** This is why `\n` flushes line-buffered `stdout` on a terminal, whereas writing to a pipe/file uses full buffering unless explicitly flushed.
- **Likely Follow-Up:** What is the downside of user-space buffering if the process crashes (`SIGKILL`/`SIGSEGV`)? *Buffered data not yet flushed to the kernel is lost.*
- **Common Trap:** Confusing `libc` user-space buffering (`fflush`) with kernel page-cache buffering (`fsync`).
</details>

<details>
<summary>8. [Intermediate] What is the difference between `fflush()` and `fsync()`?</summary>

- **Concise Answer:** `fflush()` flushes **user-space** `libc` `FILE*` buffers into the kernel via `write()` (survives process crash, but NOT power loss). `fsync()` forces the **kernel** to flush dirty page-cache pages and disk write caches all the way to persistent physical storage (survives power loss).
- **Go Deeper:** Databases (PostgreSQL, SQLite) call `write()` + `fsync()` on their Write-Ahead Log (WAL) before acknowledging a `COMMIT`.
- **Likely Follow-Up:** What is `fdatasync()`? *Like `fsync()`, but skips flushing non-essential metadata (like `atime`) unless file size changed, saving an extra disk I/O.*
- **Common Trap:** Thinking `fflush()` guarantees crash-safe disk durability.
</details>

<details>
<summary>9. [Advanced] Why do modern CPUs use KPTI (Kernel Page-Table Isolation) and what is its performance cost?</summary>

- **Concise Answer:** Historically, the kernel mapped itself into the upper half of every process's page table for fast syscalls. Speculative execution attacks (**Meltdown**) allowed user code to leak kernel memory through CPU cache side channels. KPTI separates user and kernel page tables (leaving only a tiny trampoline mapped in user mode), requiring a `CR3` switch on every syscall/interrupt.
- **Go Deeper:** CPUs with **PCID** (Process-Context Identifiers) tag TLB entries to avoid flushing the entire TLB on each `CR3` switch, cutting KPTI overhead from ~30% to ~1–5%.
- **Likely Follow-Up:** Do newer CPUs still need KPTI? *Hardware-fixed CPUs (Meltdown-immune) disable KPTI automatically, though Spectre mitigations (`retpoline`/IBRS) remain.*
- **Common Trap:** Thinking KPTI was introduced for normal software isolation rather than speculative-execution hardware side channels.
</details>

<details>
<summary>10. [Advanced] How does `io_uring` dramatically outperform traditional `epoll` + `read()`/`write()` for high-IOPS workloads?</summary>

- **Concise Answer:** `epoll` still requires a syscall per `read()`/`write()`, and asynchronous file I/O on Linux was historically blocking or awkward. `io_uring` creates two lock-free ring buffers shared between user space and kernel space (Submission Queue & Completion Queue), allowing applications to submit batches of I/O requests and reap completions with **zero syscalls** (in `SQPOLL` mode).
- **Go Deeper:** It supports both network sockets and buffered/direct disk files uniformly.
- **Likely Follow-Up:** Why is `io_uring` sometimes restricted in container `seccomp` profiles? *Because its large kernel surface has had several privilege-escalation CVEs, leading some cloud sandboxes to disable it by default.*
- **Common Trap:** Thinking `epoll` makes disk file I/O non-blocking (`epoll` on regular files always reports ready and blocks on `read()`).
</details>

<details>
<summary>11. [Advanced] What is an Interrupt Storm (or Livelock under high packet rates), and how does Linux NAPI solve it?</summary>

- **Concise Answer:** At 10–100 Gbps, firing one hardware interrupt per incoming packet saturates the CPU in interrupt handlers, leaving 0% CPU for user-space apps (**receive livelock**). Linux **NAPI** handles the first interrupt, immediately **disables NIC interrupts**, and polls a budget of packets in a `softirq` batch before re-enabling interrupts.
- **Go Deeper:** Under light load, NAPI gives low interrupt-driven latency; under heavy load, it automatically switches to high-throughput polling.
- **Likely Follow-Up:** What is `top-half` vs `bottom-half` interrupt handling? *Top-half runs immediately with interrupts masked (tiny, fast ack); bottom-half (`softirq`/workqueue) does the heavier packet/block processing.*
- **Common Trap:** Thinking interrupts are always better than polling; at extreme rates, polling wins.
</details>

<details>
<summary>12. [Basic] What is the difference between a System Call and a Library Function?</summary>

- **Concise Answer:** A library function (e.g., `strlen()`, `qsort()`, `malloc()` when pool has free memory) runs entirely in user space (Ring 3) with normal `call`/`ret` overhead. A system call (`open()`, `fork()`, `mmap()`) traps into the kernel (Ring 0) to request privileged hardware or OS resources.
- **Go Deeper:** `libc` wraps syscalls in C functions (e.g., `printf()` is a library function that internally calls the `write()` syscall when flushing).
- **Likely Follow-Up:** How can you trace every syscall a binary makes? *Run `strace ./binary` on Linux.*
- **Common Trap:** Assuming `malloc()` always makes a syscall (`brk`/`mmap`); it only calls the kernel when its user-space arena runs low.
</details>

<details>
<summary>13. [Intermediate] What is `eBPF` and why has it revolutionised the Linux kernel?</summary>

- **Concise Answer:** `eBPF` lets user-space programs load small, sandboxed bytecode programs into the Linux kernel at runtime—without writing kernel modules or rebooting. Before attaching, an in-kernel **verifier** proves the program terminates (no infinite loops) and never dereferences unsafe pointers, then JIT-compiles it for native speed.
- **Go Deeper:** Used for zero-overhead observability (`bpftrace`), high-speed packet filtering/load balancing (`XDP`, Cilium), and runtime security (`Falco`, `seccomp`).
- **Likely Follow-Up:** Why is `eBPF` safer than a `.ko` kernel module? *A buggy `.ko` can panic the kernel; `eBPF` is statically verified and bounded.*
- **Common Trap:** Thinking `eBPF` only filters network packets (classic BPF did; `eBPF` attaches to kprobes, tracepoints, LSMs, and sockets).
</details>

---

### Topic 2: Processes, `fork`/`exec`, Zombies & IPC (Q14–Q26)

<details>
<summary>14. [Basic] Describe the 5-state / 7-state process lifecycle.</summary>

- **Concise Answer:** A process transitions through **New** (being created) $\to$ **Ready** (waiting in runqueue for CPU) $\to$ **Running** (executing on CPU) $\to$ **Waiting/Blocked** (sleeping on I/O or mutex) $\to$ **Terminated** (exited, waiting to be reaped). The 7-state model adds **Suspended Ready** and **Suspended Blocked** when swapped out to disk.
- **Go Deeper:** In Linux `ps`, `R` covers both Running and Ready; `S` is interruptible sleep; `D` is uninterruptible sleep; `Z` is zombie; `T` is stopped.
- **Likely Follow-Up:** Can a process transition directly from Blocked to Running? *No—when I/O completes, it moves to **Ready** first and waits for the scheduler.*
- **Common Trap:** Drawing a transition from Waiting/Blocked straight to Running.
</details>

<details>
<summary>15. [Basic] What happens during a Context Switch, and why is it pure overhead?</summary>

- **Concise Answer:** During a context switch, the kernel saves the outgoing process's CPU registers, Program Counter, stack pointer, and FPU state into its PCB, selects the next process, loads its registers and page-table base (`CR3`), and resumes execution. It is overhead because no user work happens during the switch, and switching `CR3` causes cold L1/L2 caches and TLB misses afterward.
- **Go Deeper:** Direct register save/restore takes ~1–5 microseconds, but the indirect cache/TLB warm-up penalty can cost tens of microseconds.
- **Likely Follow-Up:** What hardware feature avoids flushing the entire TLB on a context switch? *ASID / PCID (Address Space / Process-Context IDs).*
- **Common Trap:** Counting only register-save time and ignoring cache/TLB cold-miss penalty.
</details>

<details>
<summary>16. [Basic] Why does `fork()` return twice?</summary>

- **Concise Answer:** `fork()` clones the calling process into two identical processes (parent and child) executing at the exact same instruction right after the `fork()` call. The kernel sets the return register (`RAX`) to `0` in the child's PCB and to the child's PID in the parent's PCB so both can branch on `if (pid == 0)`.
- **Go Deeper:** On Linux, `fork()` uses the `clone()` syscall under the hood.
- **Likely Follow-Up:** Which runs first after `fork()`, parent or child? *Undefined—depends entirely on the OS scheduler.*
- **Common Trap:** Assuming the child starts from `main()` instead of the line immediately after `fork()`.
</details>

<details>
<summary>17. [Intermediate] How does Copy-on-Write (CoW) make `fork()` followed by `exec()` fast?</summary>

- **Concise Answer:** If a 4 GB database forks just to `exec("gzip")`, copying 4 GB of RAM would be wasteful and immediately thrown away by `exec()`. With CoW, `fork()` only duplicates the parent's page tables and marks all writable pages **read-only** in both parent and child; only if either writes before `exec()` does a page fault copy that single 4 KB page.
- **Go Deeper:** Redis uses `fork()` + CoW intentionally for `BGSAVE` snapshots so the child sees a point-in-time memory snapshot while the parent keeps serving requests.
- **Likely Follow-Up:** When does Redis `BGSAVE` cause a memory spike? *Under heavy write traffic during snapshot, because every mutated 4 KB page gets copied.*
- **Common Trap:** Thinking `fork()` physically copies the parent's RAM immediately.
</details>

<details>
<summary>18. [Intermediate] Explain how Zombie processes are created and how to prevent them.</summary>

- **Concise Answer:** When a child process exits, the kernel frees its memory and FDs but retains its PCB entry (holding PID and exit code) in the **`Z` (Zombie)** state until the parent reads it via `wait()` or `waitpid()`. If the parent never calls `wait()`, zombies pile up and can exhaust the system PID limit (`pid_max`).
- **Go Deeper:** Prevent zombies by calling `waitpid(-1, &status, WNOHANG)` inside a `SIGCHLD` handler loop, setting `SA_NOCLDWAIT`, or double-forking so `init` adopts and reaps the grandchild.
- **Likely Follow-Up:** Can you `kill -9` a zombie? *No—it is already dead; you must signal/fix or kill the parent.*
- **Common Trap:** Confusing zombies (dead child, alive parent not calling `wait`) with orphans (alive child, dead parent).
</details>

<details>
<summary>19. [Intermediate] What is a `D`-state (Uninterruptible Sleep) process in Linux, and why is it dangerous?</summary>

- **Concise Answer:** A `D`-state process is blocked inside a kernel syscall waiting for hardware/storage I/O (e.g., a hung NFS server or failing NVMe drive) where interrupting mid-operation could corrupt kernel state. It ignores all signals—even `SIGKILL`—until the I/O finishes or times out, and `D`-state processes count toward Linux **Load Average**.
- **Go Deeper:** A hung NFS mount can spike load average to 100+ with 0% CPU usage because dozens of processes stack up in `D` state.
- **Likely Follow-Up:** How do you clear a `D`-state process? *Fix/restore the underlying storage or unmount lazily (`umount -l`), or reboot if hardware is wedged.*
- **Common Trap:** Assuming high Linux load average always means high CPU usage.
</details>

<details>
<summary>20. [Intermediate] Compare Pipes, Message Queues, Shared Memory, and Sockets for IPC.</summary>

- **Concise Answer:** **Pipes** provide simple, synchronised byte streams between related processes (2 kernel copies). **Message Queues** pass structured discrete messages with priorities. **Shared Memory** (`shm_open` + `mmap`) maps the same physical pages into multiple processes for **zero-copy** speed, requiring explicit locks. **Sockets** (`AF_UNIX` or `AF_INET`) support bidirectional, unrelated-process, or cross-network communication.
- **Go Deeper:** Shared memory is fastest for large payloads (e.g., GPU/ML tensors), while Unix domain sockets are standard for local service RPCs.
- **Likely Follow-Up:** Why doesn't shared memory provide built-in synchronisation? *Because processes read/write raw RAM directly without kernel syscalls on each access.*
- **Common Trap:** Claiming pipes are faster than shared memory.
</details>

<details>
<summary>21. [Intermediate] What is `vfork()` vs `posix_spawn()`, and why do high-memory processes prefer `posix_spawn()`?</summary>

- **Concise Answer:** Even with CoW, `fork()` on a process with a 64 GB heap must duplicate gigabytes of page-table entries and temporarily reserve virtual commit charge (risking `ENOMEM` if overcommit is disabled). `posix_spawn()` (using `vfork()` or `clone(CLONE_VM | CLONE_VFORK)`) borrows the parent's memory without copying page tables until `execve()`, making spawning tiny helpers from huge processes fast and safe.
- **Go Deeper:** Java's `ProcessBuilder` and Go/Rust/Python subprocesses use `posix_spawn()` or `vfork()` on modern Linux for this exact reason.
- **Likely Follow-Up:** Why is raw `vfork()` hazardous in C? *The child shares the parent's exact stack and memory while the parent is suspended; modifying variables or returning from the calling function corrupts the parent.*
- **Common Trap:** Thinking CoW `fork()` has zero memory or latency cost for a 64 GB process.
</details>

<details>
<summary>22. [Advanced] How does `fork()` interact with multi-threaded programs, and why is it a classic deadlock trap?</summary>

- **Concise Answer:** `fork()` only clones the **calling thread** into the child process—all other threads vanish instantly. If another vanished thread happened to hold a mutex (such as `malloc()`'s internal arena lock) at the exact moment of `fork()`, that mutex remains permanently locked in the child, deadlocking the child if it calls `malloc()` or `printf()`.
- **Go Deeper:** That is why POSIX requires calling only **async-signal-safe** functions between `fork()` and `execve()` in multi-threaded apps, or using `pthread_atfork()` / `posix_spawn()`.
- **Likely Follow-Up:** Does `fork()` clone all threads? *No, only the thread that called `fork()`.*
- **Common Trap:** Assuming `fork()` duplicates all threads in the process.
</details>

<details>
<summary>23. [Advanced] How does Linux `pid_max` wrap around, and what is PID reuse?</summary>

- **Concise Answer:** Linux assigns PIDs sequentially up to `/proc/sys/kernel/pid_max` (default `32768`, often raised to `4194304` on 64-bit) and then wraps around to reuse freed PIDs. If a monitoring script reads a stale `.pid` file and runs `kill`, it may accidentally kill an unrelated newer process that reused that PID.
- **Go Deeper:** Linux 5.3+ introduced **`pidfd` (`pidfd_open()`, `pidfd_send_signal()`)**, a race-free file descriptor referencing a specific process instance rather than a reusable integer PID.
- **Likely Follow-Up:** How does `systemd` avoid PID-reuse races? *By tracking services via cgroups and `pidfd`s rather than `.pid` files.*
- **Common Trap:** Assuming PIDs are globally unique over a machine's uptime.
</details>

<details>
<summary>24. [Basic] What is the difference between `exit(0)` and `_exit(0)`?</summary>

- **Concise Answer:** `exit(0)` is a C library function that flushes `stdio` buffers (`stdout`/`FILE*`), runs `atexit()` cleanup handlers, and then calls `_exit(0)`. `_exit(0)` is a direct kernel syscall that terminates the process immediately without flushing user-space `stdio` buffers.
- **Go Deeper:** In a `fork()` child that fails `exec()`, you should call `_exit()` so the child doesn't double-flush the parent's inherited `stdio` buffers!
- **Likely Follow-Up:** What happens if both parent and child call `exit()` after `printf("hi")` without `\n`? *`"hi"` gets printed **twice** because the unflushed `stdout` buffer was duplicated by `fork()`.*
- **Common Trap:** Calling `exit()` in a forked child on `exec` failure, causing duplicate output.
</details>

<details>
<summary>25. [Intermediate] How can two unrelated processes share memory on Linux?</summary>

- **Concise Answer:** They can open the same named POSIX shared memory object via `shm_open("/my_shm", ...)` (backed by `/dev/shm` `tmpfs`) or the same regular file, and map it into their virtual address spaces using `mmap(..., MAP_SHARED, ...)`.
- **Go Deeper:** They must also coordinate access with a named semaphore (`sem_open`) or a `pthread_mutex` placed inside the shared memory with `PTHREAD_PROCESS_SHARED`.
- **Likely Follow-Up:** What happens if one process maps with `MAP_PRIVATE` instead of `MAP_SHARED`? *Writes become private copy-on-write and are invisible to the other process.*
- **Common Trap:** Forgetting `MAP_SHARED` or inter-process synchronisation.
</details>

<details>
<summary>26. [Advanced] What is `SCM_RIGHTS` on Unix domain sockets?</summary>

- **Concise Answer:** `SCM_RIGHTS` is ancillary control data sent over `AF_UNIX` sockets via `sendmsg()`/`recvmsg()` that lets one process **pass open file descriptors** (files, sockets, pipes) to an unrelated process—even across namespaces!
- **Go Deeper:** The kernel duplicates the `struct file` reference into the receiving process's FD table (possibly assigning a different integer FD number). Used by `systemd` socket activation, privilege-separated servers (OpenSSH), and Wayland.
- **Likely Follow-Up:** Can you pass a file descriptor over TCP (`AF_INET`)? *No, only over local `AF_UNIX` sockets on the same kernel.*
- **Common Trap:** Thinking you can just send the integer `3` over a socket and have another process `read(3)`.
</details>

---

### Topic 3: Threads, Concurrency Models & SMT (Q27–Q39)

<details>
<summary>27. [Basic] What does a thread share with other threads in the same process, and what is private to each thread?</summary>

- **Concise Answer:** Threads in the same process **share** code (`.text`), global/static data (`.data`/`.bss`), heap, open file descriptors, and signal dispositions. Each thread has its **own private** Thread ID (TID), CPU registers, Program Counter (`RIP`), **Stack**, and `errno` / thread-local storage (TLS).
- **Go Deeper:** Because they share the heap and globals, inter-thread communication is fast (direct pointers) but requires synchronisation (`mutex`/atomics) to avoid data races.
- **Likely Follow-Up:** Can Thread A access a local variable on Thread B's stack if Thread B passes a pointer to it? *Yes—all stacks live in the same virtual address space—though it's dangerous if Thread B's function returns.*
- **Common Trap:** Saying threads have separate heaps or separate file descriptor tables.
</details>

<details>
<summary>28. [Basic] Compare User-Level Threads (ULT / Green Threads) vs Kernel-Level Threads (KLT).</summary>

- **Concise Answer:** **User-level threads** are scheduled in user space by a runtime (e.g., Go goroutines, Erlang processes) with ultra-fast switching and tiny stacks (KB), but the kernel sees only the underlying OS threads. **Kernel-level threads** (`pthread` / Linux `task_struct`) are scheduled directly by the OS kernel across multiple CPU cores, so one thread blocking on I/O doesn't stall others, at the cost of kernel context-switch overhead.
- **Go Deeper:** Pure `N:1` user threads cannot use multiple CPU cores and stall the whole process on a single blocking syscall; modern runtimes use **`M:N` hybrid scheduling** (like Go's GMP scheduler).
- **Likely Follow-Up:** How does Go prevent a blocking syscall in one goroutine from stalling all other goroutines? *Go's runtime hands off the logical processor `P` to another OS thread `M` while the blocked `M` waits.*
- **Common Trap:** Claiming user-level threads always run faster on multi-core CPUs (`N:1` only uses 1 core!).
</details>

<details>
<summary>29. [Intermediate] How does Linux implement `pthreads` internally?</summary>

- **Concise Answer:** Linux uses a **`1:1` threading model** (NPTL): every `pthread_create()` calls the `clone()` syscall with `CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD`, creating a kernel `task_struct` (Lightweight Process) that shares the parent's memory and FD table.
- **Go Deeper:** In Linux `/proc`, each thread has its own kernel TID (`gettid()`), while all threads in the group report the same TGID (`getpid()`).
- **Likely Follow-Up:** How do you view individual threads in `top` or `ps`? *`top -H` or `ps -eLf`.*
- **Common Trap:** Thinking Linux has a completely separate kernel struct for threads vs processes; both are `task_struct`s sharing resources selectively.
</details>

<details>
<summary>30. [Intermediate] What is Simultaneous Multithreading (SMT / Hyper-Threading), and how does it differ from having two physical cores?</summary>

- **Concise Answer:** SMT (Intel Hyper-Threading) duplicates only the architectural register state and instruction pointer on **one physical core**, letting two hardware threads share the same ALU/FPU execution units and L1/L2 caches. While Thread 1 stalls on an L3 cache miss, Thread 2 keeps the execution pipeline busy—typically yielding **~15–30%** extra throughput, NOT 2x.
- **Go Deeper:** Two physical cores have completely separate execution pipelines and L1/L2 caches, scaling CPU-bound work near 2x.
- **Likely Follow-Up:** When can Hyper-Threading actually *hurt* latency? *When two cache-hungry threads thrash the shared L1/L2 cache, or in HPC floating-point workloads.*
- **Common Trap:** Treating 8 vCPUs (4 cores $\times$ 2 SMT) as equivalent to 8 physical cores for CPU-bound throughput.
</details>

<details>
<summary>31. [Intermediate] Explain Concurrency vs Parallelism.</summary>

- **Concise Answer:** **Concurrency** is about *structure*—dealing with multiple tasks making overlapping progress (possible even on a single CPU core via time-slicing or `async/await`). **Parallelism** is about *execution*—literally running multiple tasks at the exact same instant on multiple CPU cores.
- **Go Deeper:** A single-core Node.js event loop is concurrent (handles thousands of sockets) but not parallel; a 4-core video encoder running 4 threads is both concurrent and parallel.
- **Likely Follow-Up:** Can you have parallelism without concurrency? *Yes, SIMD vector instructions or data-parallel GPU kernels execute the same operation simultaneously across data without independent concurrent control flows.*
- **Common Trap:** Using concurrency and parallelism as synonyms.
</details>

<details>
<summary>32. [Intermediate] What is False Sharing in multi-threaded programs, and how do you fix it?</summary>

- **Concise Answer:** False sharing occurs when two threads on different CPU cores modify **independent variables** that happen to sit on the **same 64-byte CPU cache line**. Because cache coherence (MESI) invalidates the entire cache line on each write, both cores ping-pong the cache line back and forth, destroying performance.
- **Go Deeper:** Fix it by padding/aligning hot per-thread counters to 64 bytes (`alignas(64)` in C++, `@Contended` in Java, or thread-local accumulators).
- **Likely Follow-Up:** Is false sharing a correctness bug? *No—it produces correct results, just catastrophically slow.*
- **Common Trap:** Confusing false sharing (performance bug on adjacent variables) with a data race (correctness bug on the *same* variable).
</details>

<details>
<summary>33. [Intermediate] Why is `fork()` + multi-process sometimes preferred over threads (e.g., Nginx workers, Chrome tabs)?</summary>

- **Concise Answer:** Processes provide **fault and security isolation**: a segfault, memory leak, or RCE exploit in one Chrome tab process doesn't crash or read passwords from other tabs. Threads share one address space, so one wild pointer or unhandled exception crashes the entire process.
- **Go Deeper:** Nginx uses one master + $N$ single-threaded worker processes pinned to CPU cores, avoiding lock contention and memory corruption across workers.
- **Likely Follow-Up:** How do separate processes still achieve high performance? *By using non-blocking event loops (`epoll`) per worker and avoiding shared-memory lock contention.*
- **Common Trap:** Assuming threads are *always* better than multi-process architectures.
</details>

<details>
<summary>34. [Intermediate] What is Thread-Local Storage (TLS) and when is it useful?</summary>

- **Concise Answer:** TLS (`thread_local` in C++, `ThreadLocal` in Java, `__thread` in GCC) gives each thread its own private instance of a global/static variable, accessed via a segment register (`FS`/`GS` on x86-64). It avoids mutexes for per-thread state like `errno`, RNG seeds, or DB transaction contexts.
- **Go Deeper:** In thread pools (e.g., web servers), forgetting to clear `ThreadLocal` values after a request leaks user context to the next request reusing that thread!
- **Likely Follow-Up:** Why isn't `errno` a simple global `int` in C? *If it were global, Thread B's syscall could overwrite Thread A's `errno` before Thread A checked it; `glibc` defines `errno` as a macro expanding to a thread-local function `(*__errno_location())`.*
- **Common Trap:** Forgetting to clean up `ThreadLocal`s in pooled worker threads.
</details>

<details>
<summary>35. [Advanced] Why do `async/await` event loops (Node.js, Python `asyncio`, Rust `tokio`) scale better to 100k connections than 100k OS threads?</summary>

- **Concise Answer:** Each OS thread reserves a large stack (often 1–8 MB virtual, ~tens of KB RSS) and requires kernel context switches + scheduler overhead across 100k `task_struct`s. An event loop multiplexes 100k sockets using `epoll`/`kqueue` on a handful of threads, storing only tiny state-machine structs (~hundreds of bytes) per connection with zero kernel thread-switch overhead.
- **Go Deeper:** The trade-off is that any CPU-bound work or accidental blocking call on an event-loop thread stalls all 100k connections on that thread.
- **Likely Follow-Up:** How do you handle CPU-bound work in an event-loop server? *Offload it to a bounded worker thread pool (`libuv` threadpool / `spawn_blocking`).*
- **Common Trap:** Thinking `async/await` speeds up CPU-bound computation; it only scales **I/O concurrency**.
</details>

<details>
<summary>36. [Advanced] What is the "Thundering Herd" problem in multi-threaded servers, and how does `EPOLLEXCLUSIVE` fix it?</summary>

- **Concise Answer:** When multiple worker threads block on `accept()` or `epoll_wait()` for the same listening socket, a single incoming TCP connection can wake up **all** sleeping threads at once—only one succeeds while the rest wastefully wake up, fail with `EAGAIN`, and go back to sleep. `EPOLLEXCLUSIVE` (and modern kernel `accept()` wake-one semantics) wakes only a single waiting thread.
- **Go Deeper:** Another modern pattern is `SO_REUSEPORT`, giving each worker thread its own independent listening socket so the kernel hashes incoming connections directly to one worker.
- **Likely Follow-Up:** Does `SO_REUSEPORT` share one accept queue? *No, each socket has its own accept queue, eliminating accept-queue lock contention.*
- **Common Trap:** Assuming waking all threads is harmless at 100k req/s.
</details>

<details>
<summary>37. [Basic] What is Thread Safety, and is a function using only local variables thread-safe?</summary>

- **Concise Answer:** Code is thread-safe if it behaves correctly when executed concurrently by multiple threads without external locking. A pure function using only local stack variables (no shared globals, static state, or shared mutable pointers) is inherently thread-safe because each thread has its own private stack.
- **Go Deeper:** Classic non-thread-safe C functions like `strtok()` use hidden `static` buffers; their thread-safe variants (`strtok_r()`) take a caller-provided state pointer.
- **Likely Follow-Up:** What is the difference between **reentrant** and **thread-safe**? *Reentrant means a function can be safely interrupted mid-execution (e.g., by a signal handler) and called again before finishing—even on the same thread; a mutex-protected function is thread-safe but NOT reentrant (it deadlocks if re-entered by a signal handler!).*
- **Common Trap:** Treating "thread-safe" and "reentrant" as identical.
</details>

<details>
<summary>38. [Intermediate] How big is a default Linux thread stack, and how can stack overflow happen faster in threads?</summary>

- **Concise Answer:** On x86-64 Linux, `pthread` defaults to an **8 MB** virtual stack (backed lazily by RAM on page faults, with a 4 KB guard page at the bottom). Deep recursion or large stack arrays (`char buf[10*1024*1024]`) hit the guard page and trigger `SIGSEGV`, while spawning thousands of threads on 32-bit systems exhausts virtual address space.
- **Go Deeper:** Go goroutines start at **2 KB** and dynamically grow/shrink their stacks on the heap, allowing millions of concurrent goroutines.
- **Likely Follow-Up:** Does an 8 MB `pthread` stack immediately consume 8 MB of physical RAM? *No, only pages actually touched are faulted into physical RAM.*
- **Common Trap:** Thinking `pthread_create` allocates 8 MB of physical RAM upfront.
</details>

<details>
<summary>39. [Advanced] Why does `Amdahl's Law` limit multi-core scaling?</summary>

- **Concise Answer:** Amdahl's Law states that if fraction $s$ of a program is strictly serial (e.g., single global lock, serial init/aggregation), the maximum speedup on $N$ cores is $\frac{1}{s + (1-s)/N}$, which is capped at $\frac{1}{s}$ even with infinite cores.
- **Go Deeper:** If just 10% ($s = 0.1$) of a program is serialised behind a single mutex, even 1,000 cores can never exceed **10x** speedup!
- **Likely Follow-Up:** Compute the max speedup for $s = 0.05$ with 16 cores. *$\frac{1}{0.05 + 0.95/16} \approx \mathbf{9.14\text{x}}$ (max cap at $\infty$ cores = 20x).*
- **Common Trap:** Expecting 16 cores to yield 16x speedup when lock contention exists.
</details>


---

### Topic 4: CPU Scheduling & Numericals (Q40–Q52)

<details>
<summary>40. [Basic] Define Turnaround Time, Waiting Time, and Response Time in CPU Scheduling.</summary>

- **Concise Answer:** **Turnaround Time (TAT)** is total time from arrival to completion ($\text{CT} - \text{AT}$). **Waiting Time (WT)** is total time spent sitting in the ready queue ($\text{TAT} - \text{BT}$). **Response Time (RT)** is time from arrival until the process *first* gets the CPU ($\text{First Run} - \text{AT}$).
- **Go Deeper:** Batch systems optimise TAT and Throughput; interactive systems optimise Response Time.
- **Likely Follow-Up:** When are Waiting Time and Response Time identical? *In non-preemptive scheduling (FCFS, SJF), because once a process starts, it runs to completion.*
- **Common Trap:** Computing $\text{WT} = \text{First Run} - \text{AT}$ in preemptive scheduling (ignoring later queue waits).
</details>

<details>
<summary>41. [Basic] What is the Convoy Effect in FCFS scheduling?</summary>

- **Concise Answer:** In non-preemptive FCFS, if one long CPU-bound process arrives first, dozens of short I/O-bound processes pile up behind it in the ready queue—leaving I/O devices idle while everyone waits for the single CPU hog, causing terrible average waiting time and low overall utilisation.
- **Go Deeper:** Preemptive time-slicing (Round Robin) or SJF/SRTF eliminates the convoy effect.
- **Likely Follow-Up:** Can SJF suffer from the convoy effect? *No, because SJF puts short jobs ahead of long ones—though long jobs may suffer **starvation** instead.*
- **Common Trap:** Confusing the convoy effect (short jobs delayed by one long job) with starvation (indefinite postponement).
</details>

<details>
<summary>42. [Basic] Why is Shortest Job First (SJF) / SRTF optimal for average waiting time, and why is it impossible to implement literally?</summary>

- **Concise Answer:** Scheduling the shortest remaining burst first always minimises total waiting time across all remaining jobs (provable by exchange argument). However, an OS cannot know a process's *future* CPU burst length in advance, so it can only **predict** it using exponential moving averages of past bursts: $\tau_{n+1} = \alpha t_n + (1-\alpha)\tau_n$.
- **Go Deeper:** SRTF (preemptive SJF) is even better than SJF when a short job arrives while a long job is mid-burst.
- **Likely Follow-Up:** What is the main drawback of SJF/SRTF? *Starvation of long CPU-bound jobs if short jobs keep arriving.*
- **Common Trap:** Saying SJF minimises *response time* for all jobs (long jobs can starve).
</details>

<details>
<summary>43. [Intermediate] Numerical: Compute average TAT and WT for FCFS vs SRTF on P1(AT=0, BT=8), P2(AT=1, BT=4), P3(AT=2, BT=2).</summary>

- **Concise Answer:** Under **FCFS**, order is `P1[0-8], P2[8-12], P3[12-14]` $\implies \text{Avg TAT} = (8 + 11 + 12)/3 = \mathbf{10.33}$, $\text{Avg WT} = (0 + 7 + 10)/3 = \mathbf{5.67}$. Under **SRTF**, `P1[0-1], P2[1-2], P3[2-4], P2[4-7], P1[7-14]` $\implies \text{Avg TAT} = (14 + 6 + 2)/3 = \mathbf{7.33}$, $\text{Avg WT} = (6 + 2 + 0)/3 = \mathbf{2.67}$.
- **Go Deeper:** SRTF cuts average waiting time by more than half (5.67 $\to$ 2.67) by preempting P1 at $t=1$ and P2 at $t=2$.
- **Likely Follow-Up:** Which process waits longer under SRTF? *P1 (longest job) waits 6 units instead of 0.*
- **Common Trap:** Forgetting to subtract Arrival Time (`AT`) when calculating TAT and WT.
</details>

<details>
<summary>44. [Intermediate] How does choosing the time quantum $q$ affect Round Robin scheduling?</summary>

- **Concise Answer:** If $q$ is **too large** (larger than the longest burst), Round Robin degenerates into **FCFS** with poor interactive response time. If $q$ is **too small**, the CPU spends a huge fraction of its time performing **context switches** instead of useful work, hurting throughput.
- **Go Deeper:** Rule of thumb: pick $q$ (typically 10–100 ms) so ~80% of CPU bursts finish within one quantum, while context-switch overhead ($\sim 10\ \mu\text{s}$) stays $<1\%$.
- **Likely Follow-Up:** Does a smaller $q$ always reduce average turnaround time? *No! It can actually increase TAT if context-switch overhead or incomplete bursts delay completions.*
- **Common Trap:** Assuming smaller time quantum is strictly better.
</details>

<details>
<summary>45. [Intermediate] How does Aging prevent Starvation in Priority Scheduling?</summary>

- **Concise Answer:** Aging gradually increases the priority of a ready process the longer it waits in the ready queue (e.g., boosting priority every 15 minutes or N ticks). Eventually, even the lowest-priority job's priority rises high enough to outrank newly arriving high-priority jobs, guaranteeing bounded wait time.
- **Go Deeper:** Note that aging *also* helps break priority-based starvation in MLFQ (via periodic priority boosts).
- **Likely Follow-Up:** Does Round Robin need aging? *No, Round Robin is inherently starvation-free because every ready process gets a turn in FIFO order.*
- **Common Trap:** Confusing Priority Inheritance (fixes priority inversion on a lock) with Aging (fixes starvation in scheduler queues).
</details>

<details>
<summary>46. [Intermediate] How does a Multi-Level Feedback Queue (MLFQ) achieve both low response time and high throughput without knowing burst times?</summary>

- **Concise Answer:** MLFQ starts every new job in the **highest-priority queue** (short quantum). If a job uses its entire quantum (CPU-bound), it is demoted to a lower-priority queue with a larger quantum; if it yields early for I/O (interactive), it stays at high priority. Periodic priority boosts move all jobs back to the top queue to prevent starvation.
- **Go Deeper:** This approximates SJF/SRTF dynamically: short interactive bursts get immediate CPU, while long CPU-bound batch jobs run efficiently with fewer context switches at the bottom.
- **Likely Follow-Up:** How could a malicious process "game" a naive MLFQ? *By issuing a dummy 1-byte I/O right before its quantum expires to stay in the top queue forever.*
- **Common Trap:** Confusing MLQ (static fixed queues) with MLFQ (processes move dynamically between queues).
</details>

<details>
<summary>47. [Intermediate] Explain Linux CFS (Completely Fair Scheduler) and `vruntime`.</summary>

- **Concise Answer:** CFS models an "ideal multi-tasking CPU" where $N$ runnable tasks each get $1/N$ of the CPU. It tracks each task's **virtual runtime (`vruntime`)**—actual CPU nanoseconds scaled inversely by its priority weight (`nice` `-20` to `+19`)—in a **Red-Black Tree** and always picks the task with the **smallest `vruntime`** (leftmost node).
- **Go Deeper:** Low-`nice` (high-priority) tasks accumulate `vruntime` slower, so they get more physical CPU time; sleeping I/O tasks fall behind in `vruntime` and get immediate CPU when they wake up.
- **Likely Follow-Up:** What is the time complexity of picking the next task in CFS? *$O(1)$ using a cached pointer to the leftmost node; $O(\log N)$ on re-insertion.*
- **Common Trap:** Thinking CFS uses fixed time slices like classic Round Robin; CFS computes dynamic slices from `sched_latency / N` (with a minimum granularity).
</details>

<details>
<summary>48. [Intermediate] What is EEVDF in newer Linux kernels (Linux 6.6+), and why did it replace CFS?</summary>

- **Concise Answer:** **EEVDF (Earliest Eligible Virtual Deadline First)** replaced CFS in Linux 6.6 to improve **latency predictability**. While CFS could let a latency-sensitive task wait behind a batch task that had slightly lower `vruntime`, EEVDF assigns each task a virtual deadline based on its requested slice and runs the earliest-deadline *eligible* task.
- **Go Deeper:** EEVDF eliminates many ad-hoc CFS heuristics (`wakeup_granularity`, `sleeper_fairness`) with a clean, mathematically bounded latency model.
- **Likely Follow-Up:** Does EEVDF still use `vruntime` and a Red-Black Tree? *Yes—it extends `vruntime` with eligibility and virtual deadlines.*
- **Common Trap:** Thinking CFS is still the only Linux default scheduler on modern 6.6+ kernels.
</details>

<details>
<summary>49. [Advanced] What is Processor Affinity (soft vs hard) and why does NUMA make scheduling harder?</summary>

- **Concise Answer:** **Processor affinity** keeps a thread on the same CPU core so its L1/L2 cache stays warm (**soft affinity** = scheduler preference; **hard affinity** = `sched_setaffinity` / `taskset` pinning). On **NUMA** (Non-Uniform Memory Access) servers with multiple sockets, accessing RAM attached to a *remote* socket is ~1.5–2x slower, so the scheduler must balance load without migrating threads away from their local memory node.
- **Go Deeper:** Linux uses **NUMA balancing** and **scheduling domains** to migrate only within a socket first before crossing QPI/UPI interconnects.
- **Likely Follow-Up:** When is hard pinning (`taskset`) harmful? *If you pin two busy threads to the same core while other cores sit idle.*
- **Common Trap:** Assuming all physical RAM has uniform access latency on multi-socket servers.
</details>

<details>
<summary>50. [Advanced] Numerical: Round Robin with $q = 2$ on P1(AT=0, BT=5), P2(AT=1, BT=3), P3(AT=2, BT=1). What is the Gantt chart and Avg WT?</summary>

- **Concise Answer:** Queue trace: `t=0`: `[P1]` runs `0..2` (P2 arrives at 1, P3 at 2 -> queue `[P2, P3, P1]`). `t=2`: `P2` runs `2..4` (rem 1 -> queue `[P3, P1, P2]`). `t=4`: `P3` runs `4..5` (done). `t=5`: `P1` runs `5..7` (rem 1 -> `[P2, P1]`). `t=7`: `P2` runs `7..8` (done). `t=8`: `P1` runs `8..9` (done).
  - Completion: `P1=9, P2=8, P3=5`. TAT: `P1=9, P2=7, P3=3`. WT: `P1=4, P2=4, P3=2`. **Avg WT = $(4+4+2)/3 = 3.33$**.
- **Go Deeper:** Notice the tie-breaking rule: when P1's quantum expires at `t=2` simultaneously with P3 arriving at `t=2`, newly arrived P3 is typically enqueued before re-enqueuing P1.
- **Likely Follow-Up:** What happens if $q = 10$? *Becomes FCFS: `P1[0-5], P2[5-8], P3[8-9]`.*
- **Common Trap:** Putting P1 back into the ready queue *before* processes that arrived during P1's quantum.
</details>

<details>
<summary>51. [Basic] What is the difference between Preemptive and Non-Preemptive scheduling?</summary>

- **Concise Answer:** In **non-preemptive** scheduling, once a process gets the CPU, it keeps it until it voluntarily blocks on I/O or terminates. In **preemptive** scheduling, the OS can forcibly pause a running process (on a timer interrupt or higher-priority wakeup) and move it back to the Ready queue.
- **Go Deeper:** All modern desktop/server OSes use preemptive scheduling; otherwise a single `while(1) {}` loop would freeze the entire machine.
- **Likely Follow-Up:** Does Linux allow kernel-mode preemption (`CONFIG_PREEMPT`)? *Yes—modern Linux kernels are preemptible even while executing most kernel code (outside spinlocks/interrupts).*
- **Common Trap:** Thinking preemption only happens when a process makes a syscall.
</details>

<details>
<summary>52. [Intermediate] What is Real-Time Scheduling (`SCHED_FIFO` vs `SCHED_RR`) in Linux?</summary>

- **Concise Answer:** Linux real-time classes (`1–99` priority) strictly outrank all normal CFS/EEVDF tasks (`nice`). **`SCHED_FIFO`** runs the highest-priority task until it blocks, yields, or is preempted by a strictly higher RT priority. **`SCHED_RR`** adds a fixed time quantum to round-robin among tasks of the *same* RT priority.
- **Go Deeper:** By default, Linux reserves 5% CPU (`sched_rt_runtime_us = 950000` per `1000000`) so a runaway `SCHED_FIFO` loop doesn't completely lock out SSH/system daemons.
- **Likely Follow-Up:** What happens if a `SCHED_FIFO` task at priority 50 enters an infinite loop on a 1-core system with RT throttling disabled? *The machine freezes completely.*
- **Common Trap:** Confusing `nice` values (`-20` to `+19`) with real-time priorities (`1–99`).
</details>

---

### Topic 5: Synchronisation, Locks & Lock-Free (Q53–Q65)

<details>
<summary>53. [Basic] What is a Critical Section and what 3 requirements must any solution satisfy?</summary>

- **Concise Answer:** A critical section is a code segment accessing shared mutable state. Any valid solution must satisfy: (1) **Mutual Exclusion** (at most one thread inside at a time), (2) **Progress** (if empty and threads want in, selection cannot be postponed indefinitely by outside threads), and (3) **Bounded Waiting** (a waiting thread must eventually get a turn—no starvation).
- **Go Deeper:** Peterson's algorithm satisfies all 3 in software for 2 threads, assuming sequential consistency (modern CPUs need memory barriers!).
- **Likely Follow-Up:** Why doesn't disabling interrupts work for user-space or multi-core synchronisation? *User space isn't allowed to disable interrupts, and disabling interrupts on Core 0 doesn't stop Core 1 from entering the critical section.*
- **Common Trap:** Naming only Mutual Exclusion and forgetting Progress and Bounded Waiting.
</details>

<details>
<summary>54. [Basic] Compare a Mutex vs a Semaphore (Binary & Counting).</summary>

- **Concise Answer:** A **Mutex** is a locking mechanism with **strict ownership**: only the thread that locked it can unlock it. A **Semaphore** is a signalling/resource-counting mechanism (`wait`/`P` decrements, `signal`/`V` increments) with **no ownership**—Thread A can `wait()` and Thread B can `post()`.
- **Go Deeper:** Because a mutex has ownership, the OS can apply **Priority Inheritance** to its owner; it cannot do so for a semaphore because the kernel doesn't know who will call `post()`.
- **Likely Follow-Up:** When is a counting semaphore ideal? *Rate-limiting / connection pooling (e.g., allowing at most $N = 10$ concurrent DB connections).*
- **Common Trap:** Saying "a binary semaphore is identical to a mutex." Ownership is the key difference!
</details>

<details>
<summary>55. [Intermediate] When should you use a Spinlock instead of a Mutex?</summary>

- **Concise Answer:** Use a **spinlock** only on multi-core systems when the critical section is **tiny** (a few nanoseconds / a handful of instructions) and **never sleeps**, so spinning costs less than two context switches ($\sim 2\text{–}10\ \mu\text{s}$). Use a **mutex** for longer critical sections or anything involving I/O, freeing the CPU for other threads.
- **Go Deeper:** Inside the Linux kernel, **interrupt handlers** cannot sleep, so they *must* use spinlocks (`spin_lock_irqsave`), never sleeping mutexes!
- **Likely Follow-Up:** Why is a spinlock catastrophic on a single-core CPU? *The spinning thread burns its entire time quantum waiting for a lock held by a thread that cannot run until the spinner is preempted!*
- **Common Trap:** Using spinlocks in user space (where the OS can preempt the lock holder mid-critical-section, causing massive spinning waste).
</details>

<details>
<summary>56. [Intermediate] How does a Linux `futex` (Fast Userspace Mutex) work?</summary>

- **Concise Answer:** A `futex` optimises the uncontended case: acquiring or releasing an uncontended lock is a single atomic CAS instruction in **user space** with **zero syscalls**. Only when **contention** actually occurs does the thread call the `futex(FUTEX_WAIT)` syscall to sleep in a kernel wait queue until the owner calls `futex(FUTEX_WAKE)`.
- **Go Deeper:** `pthread_mutex`, Go `sync.Mutex`, and Rust `std::sync::Mutex` on Linux all build on `futex`.
- **Likely Follow-Up:** What is an adaptive mutex? *Spins briefly for ~100 cycles hoping the lock frees, then falls back to `futex` sleep.*
- **Common Trap:** Thinking `pthread_mutex_lock()` always makes a kernel syscall even when uncontended.
</details>

<details>
<summary>57. [Intermediate] Explain the Producer-Consumer (Bounded Buffer) problem with Semaphores.</summary>

- **Concise Answer:** Use three primitives: `mutex = 1` (protects buffer indices), `empty = N` (counts free slots), and `full = 0` (counts filled items). Producer does `wait(empty)` $\to$ `wait(mutex)` $\to$ insert $\to$ `post(mutex)` $\to$ `post(full)`. Consumer does `wait(full)` $\to$ `wait(mutex)` $\to$ remove $\to$ `post(mutex)` $\to$ `post(empty)`.
- **Go Deeper:** **Critical order:** `wait(empty)` / `wait(full)` MUST come *before* `wait(mutex)`. If you acquire `mutex` first when the buffer is full, Producer sleeps holding `mutex`, deadlocking Consumer!
- **Likely Follow-Up:** How do you solve this with a Mutex + Condition Variables instead? *`while (count == N) cond_wait(&not_full, &mutex);`—always use a `while` loop, never `if`!*
- **Common Trap:** Reversing `wait(empty)` and `wait(mutex)` (instant deadlock) or using `if` instead of `while` with condition variables (spurious wakeups).
</details>

<details>
<summary>58. [Intermediate] Why must `pthread_cond_wait()` ALWAYS be wrapped in a `while` loop instead of an `if` statement?</summary>

- **Concise Answer:** Two reasons: (1) **Spurious wakeups**—OS kernels/futexes may occasionally wake a waiting thread even though no `signal()` was sent; (2) **Stolen wakeups**—between `cond_signal()` and the woken thread re-acquiring the mutex, another thread may grab the mutex and consume the item/condition first.
- **Go Deeper:** Re-checking the predicate in a `while` loop guarantees the invariant actually holds when the thread proceeds.
- **Likely Follow-Up:** Does `pthread_cond_wait()` hold the mutex while sleeping? *No—it atomically releases the mutex when going to sleep and re-acquires it before returning.*
- **Common Trap:** Writing `if (queue.empty()) cond_wait(...)`.
</details>

<details>
<summary>59. [Intermediate] Explain Priority Inversion and how Priority Inheritance solves it (Mars Pathfinder example).</summary>

- **Concise Answer:** Priority inversion happens when High-priority task $H$ blocks on a mutex held by Low-priority task $L$, and Medium-priority task $M$ preempts $L$—effectively letting $M$ delay $H$ indefinitely. **Priority Inheritance** temporarily boosts $L$'s priority to $H$'s priority until $L$ releases the mutex, preventing $M$ from preempting $L$.
- **Go Deeper:** This famously caused watchdog resets on the **1997 Mars Pathfinder** spacecraft until the RTOS's priority-inheritance flag was enabled remotely.
- **Likely Follow-Up:** What is Priority Ceiling Protocol? *Each mutex has a ceiling priority equal to the highest-priority task that ever uses it, raising the holder immediately on lock.*
- **Common Trap:** Confusing Priority Inversion with Deadlock ($L$ isn't blocked on $H$; $L$ is just starved by $M$).
</details>

<details>
<summary>60. [Intermediate] Compare Readers-Writers Locks (`rwlock`): Reader-Preference vs Writer-Preference.</summary>

- **Concise Answer:** An `rwlock` allows multiple concurrent readers OR one exclusive writer. **Reader-preference** lets new readers enter as long as a reader is active, which can **starve writers** under heavy read load. **Writer-preference** blocks new readers as soon as a writer is waiting, preventing writer starvation (at the risk of reader starvation under heavy writes).
- **Go Deeper:** For read-mostly kernel structures (routing tables, RCU), **Read-Copy-Update (RCU)** lets readers run completely lock-free while writers publish a new copy and wait for a grace period.
- **Likely Follow-Up:** When is an `rwlock` actually *slower* than a normal mutex? *When critical sections are tiny and read-heavy across many cores, because incrementing the shared reader count still causes cache-line bouncing!*
- **Common Trap:** Assuming `rwlock` is always faster than a `mutex` for read-heavy workloads.
</details>

<details>
<summary>61. [Advanced] What is Compare-And-Swap (CAS) and the ABA problem in lock-free programming?</summary>

- **Concise Answer:** `CAS(addr, expected, new)` atomically updates `*addr = new` only if `*addr == expected`, returning success/failure without locks. The **ABA problem** occurs when Thread 1 reads `A`, gets preempted, Thread 2 changes `A -> B -> A` (e.g., pops, frees, and re-allocates the same node pointer), and Thread 1's CAS sees `A` and falsely succeeds—corrupting a lock-free stack!
- **Go Deeper:** Fix ABA with **tagged/versioned pointers** (double-width CAS storing `(pointer, counter)`), **Hazard Pointers**, or **Epoch-Based Reclamation**.
- **Likely Follow-Up:** Is a CAS loop starvation-free? *No—it is **lock-free** (system-wide progress guaranteed), not **wait-free** (one unlucky thread could keep failing CAS forever).*
- **Common Trap:** Thinking lock-free means "zero contention" or "wait-free."
</details>

<details>
<summary>62. [Advanced] How does RCU (Read-Copy-Update) in the Linux kernel achieve zero-overhead reads?</summary>

- **Concise Answer:** RCU readers enter a read-side critical section (`rcu_read_lock()`) with **zero atomic writes or memory barriers** on most architectures—just disabling preemption. A writer never mutates data in place; it allocates a **new version**, atomically swaps the pointer, and waits for a **grace period** (until every CPU has passed through a quiescent state) before freeing the old version.
- **Go Deeper:** Used heavily in Linux VFS dentry cache, routing tables, and module lists where reads outnumber writes 1000:1.
- **Likely Follow-Up:** Can an RCU reader sleep/block? *Classic RCU readers cannot sleep; Sleepable RCU (`SRCU`) is a separate variant for blocking readers.*
- **Common Trap:** Thinking RCU eliminates locks for writers (multiple writers still synchronise with a mutex/spinlock).
</details>

<details>
<summary>63. [Basic] What is a Monitor in concurrency (e.g., Java `synchronized`)?</summary>

- **Concise Answer:** A **Monitor** is a high-level synchronisation construct encapsulating shared state, a mutual-exclusion lock, and one or more condition variables inside a single module/object—guaranteeing only one thread executes inside the monitor at a time.
- **Go Deeper:** Java's `synchronized` + `wait()`/`notifyAll()` implements a single-condition-queue monitor per object.
- **Likely Follow-Up:** Why prefer `notifyAll()` over `notify()` in Java? *If multiple threads wait on different conditions on the same object monitor, `notify()` might wake a thread whose condition is still false, causing a missed signal.*
- **Common Trap:** Confusing a monitor with a semaphore.
</details>

<details>
<summary>64. [Intermediate] Explain the Dining Philosophers problem and two ways to prevent deadlock.</summary>

- **Concise Answer:** 5 philosophers sit around a table with 5 chopsticks; each needs both left and right chopsticks to eat. If all 5 pick up their left chopstick simultaneously, all 5 deadlock waiting for the right. Fix it by: (1) **Asymmetric / Resource Ordering** (always pick up the lower-numbered chopstick first, breaking Circular Wait), or (2) limiting at most 4 philosophers at the table (`semaphore = 4`).
- **Go Deeper:** Using `trylock` + backoff avoids deadlock, though without randomised backoff it can cause **livelock**.
- **Likely Follow-Up:** Which Coffman condition does numbered chopstick ordering break? **Circular Wait**.
- **Common Trap:** Forgetting that `trylock` without jitter can turn deadlock into livelock.
</details>

<details>
<summary>65. [Advanced] Why do modern CPUs need Memory Barriers (`fence`), and why can't `volatile` in C/C++ replace `std::atomic`?</summary>

- **Concise Answer:** Both compilers and CPUs (via store buffers and out-of-order execution) reorder independent reads and writes, so Thread 2 can observe a `ready = true` flag before seeing the data written before it. C/C++ `volatile` only prevents compiler optimisation for memory-mapped I/O—it provides **no atomicity** and **no CPU memory fence**. `std::atomic` emits proper acquire/release barriers.
- **Go Deeper:** Note that in **Java** and **C#**, `volatile` *does* establish happens-before memory ordering (unlike C/C++!).
- **Likely Follow-Up:** What is Acquire-Release ordering? *`release` on a store ensures prior writes aren't reordered after it; `acquire` on a load ensures subsequent reads aren't reordered before it.*
- **Common Trap:** Using C/C++ `volatile bool ready` for thread synchronisation.
</details>

---

### Topic 6: Deadlocks & Banker's Algorithm (Q66–Q78)

<details>
<summary>66. [Basic] State the 4 Coffman conditions for Deadlock and how each can be broken.</summary>

- **Concise Answer:** (1) **Mutual Exclusion** (break by using lock-free/spooling/read-only sharing), (2) **Hold and Wait** (break by requesting all resources atomically upfront), (3) **No Preemption** (break by releasing held locks if a `trylock` fails), and (4) **Circular Wait** (break by imposing a strict global ordering on resource acquisition).
- **Go Deeper:** In practice, breaking **Circular Wait** via consistent lock ordering is the cleanest and most common production fix.
- **Likely Follow-Up:** Are the 4 conditions necessary, sufficient, or both? *Necessary (and sufficient for single-instance resources; for multi-instance resources, a cycle in RAG is necessary but not sufficient).*
- **Common Trap:** Thinking a cycle in a multi-instance Resource Allocation Graph *always* means deadlock.
</details>

<details>
<summary>67. [Basic] Compare Deadlock Prevention, Avoidance, Detection/Recovery, and Ostrich Algorithm.</summary>

- **Concise Answer:** **Prevention** structurally forbids one of the 4 Coffman conditions (e.g., global lock order). **Avoidance** dynamically checks every request with future max claims (Banker's Algorithm) to stay in a Safe State. **Detection & Recovery** lets deadlocks happen, detects cycles periodically, and kills/rolls back a victim. **Ostrich** ignores rare deadlocks (used by most general-purpose OSes for user-space locks).
- **Go Deeper:** Databases (PostgreSQL, MySQL InnoDB) use **Detection & Recovery**—running a wait-for-graph cycle detector and aborting the youngest/smallest transaction.
- **Likely Follow-Up:** Why don't Linux/Windows use Banker's Algorithm for process scheduling? *Processes don't declare their maximum future RAM/file/lock needs upfront, and $O(m \cdot n^2)$ per allocation is too slow.*
- **Common Trap:** Confusing Prevention (static rules breaking Coffman conditions) with Avoidance (dynamic safe-state check).
</details>

<details>
<summary>68. [Intermediate] Distinguish Safe State, Unsafe State, and Deadlock in Banker's Algorithm.</summary>

- **Concise Answer:** A **Safe State** guarantees there exists at least one execution order (Safe Sequence) where every process can finish without deadlock even if all demand their Max. An **Unsafe State** means *no* such guarantee exists—deadlock **might** occur if processes request their worst-case Max, though it is not yet deadlocked.
- **Go Deeper:** All deadlocked states are unsafe, but not all unsafe states lead to deadlock.
- **Likely Follow-Up:** If a request moves the system into an Unsafe State, what does Banker's Algorithm do? *It denies/blocks the request and forces the process to wait, even if enough free resources currently exist!*
- **Common Trap:** Equating "Unsafe State" with "Already Deadlocked."
</details>

<details>
<summary>69. [Intermediate] Numerical (Banker's Algorithm): Available = `[3, 3, 2]`. Check if P0(Alloc `0,1,0`, Max `7,5,3`), P1(Alloc `2,0,0`, Max `3,2,2`), P2(Alloc `3,0,2`, Max `9,0,2`), P3(Alloc `2,1,1`, Max `2,2,2`), P4(Alloc `0,0,2`, Max `4,3,3`) is safe.</summary>

- **Concise Answer:** `Need = Max - Alloc`: `P0[7,4,3]`, `P1[1,2,2]`, `P2[6,0,0]`, `P3[0,1,1]`, `P4[4,3,1]`. Start `Work = [3,3,2]`:
  1. `P1` (`Need [1,2,2] <= [3,3,2]`) $\to$ `Work = [5,3,2]`
  2. `P3` (`Need [0,1,1] <= [5,3,2]`) $\to$ `Work = [7,4,3]`
  3. `P4` (`Need [4,3,1] <= [7,4,3]`) $\to$ `Work = [7,4,5]`
  4. `P0` (`Need [7,4,3] <= [7,4,5]`) $\to$ `Work = [7,5,5]`
  5. `P2` (`Need [6,0,0] <= [7,5,5]`) $\to$ `Work = [10,5,7]`.
  **Safe State!** Safe sequence: `<P1, P3, P4, P0, P2>`.
- **Go Deeper:** Multiple valid safe sequences may exist (e.g., `<P1, P3, P4, P2, P0>` also works).
- **Likely Follow-Up:** In the same state, if `P1` requests `[1, 0, 2]`, should it be granted? *Check `Req <= Need` (`[1,0,2] <= [1,2,2]` yes) and `Req <= Avail` (`[1,0,2] <= [3,3,2]` yes). Pretend `Avail=[2,3,0]`, `P1 Alloc=[3,0,2]`, `P1 Need=[0,2,0]`: `<P1, P3, P4, P0, P2>` is still safe $\implies$ **Grant**!*
- **Common Trap:** Adding `Max` instead of `Allocation` to `Work` when a process finishes!
</details>

<details>
<summary>70. [Intermediate] Deadlock vs Livelock vs Starvation — give a concrete example of each.</summary>

- **Concise Answer:** **Deadlock:** Thread A holds Lock 1 waiting for Lock 2; Thread B holds Lock 2 waiting for Lock 1 (both sleep forever, 0% CPU). **Livelock:** Two people in a hallway step left/right in sync forever, or two threads keep releasing and re-acquiring `trylock`s in lockstep (100% CPU, zero progress). **Starvation:** Low-priority thread is ready to run, but high-priority threads keep taking the CPU so it never runs.
- **Go Deeper:** Livelock is fixed by **randomised exponential backoff** (just like Ethernet CSMA/CD).
- **Likely Follow-Up:** How do you detect deadlock vs livelock in production? *Deadlocked threads sit at 0% CPU in `futex_wait`; livelocked threads burn 100% CPU without completing requests.*
- **Common Trap:** Thinking livelock means "frozen"; livelocked threads are actively executing instructions.
</details>

<details>
<summary>71. [Intermediate] How do you recover from a Deadlock once detected?</summary>

- **Concise Answer:** Either **Process Termination** (abort all deadlocked processes, or abort one victim at a time—picking the lowest priority, least work done, or fewest locks held—and re-run detection) or **Resource Preemption** (forcibly roll back a victim to a safe checkpoint and hand its resource to another process).
- **Go Deeper:** In databases, transaction rollback via the Undo Log makes aborting a single victim cheap and safe; in OS processes, killing a process mid-file-write can leave corrupt state.
- **Likely Follow-Up:** Why must victim selection track how many times a process was rolled back? *To prevent **starvation** of the same victim!*
- **Common Trap:** Thinking you can simply "unlock another thread's mutex" safely without rolling back its partially mutated data structures.
</details>

<details>
<summary>72. [Intermediate] When does a cycle in a Resource Allocation Graph (RAG) NOT mean deadlock?</summary>

- **Concise Answer:** When resource types in the cycle have **multiple instances**. For example, if $P_1 \to R_1 \to P_2 \to R_2 \to P_1$ forms a cycle, but $R_1$ has a second instance held by $P_3$ (which is NOT in any cycle and will soon finish and release it), $P_1$ can acquire that freed instance and break the cycle.
- **Go Deeper:** For **single-instance** resources, a cycle is both *necessary and sufficient* for deadlock. For **multi-instance** resources, a cycle is *necessary* but *not sufficient* (you need a Wait-For/Banker's reduction).
- **Likely Follow-Up:** How does a Wait-For Graph simplify a single-instance RAG? *It collapses resource nodes, leaving only Process $\to$ Process wait edges.*
- **Common Trap:** Concluding "cycle = deadlock" on multi-instance RAGs without checking if an outside process can release an instance.
</details>

<details>
<summary>73. [Intermediate] Why does Lock Ordering (e.g., `lock(min(a,b)); lock(max(a,b))`) prevent deadlock in bank transfers?</summary>

- **Concise Answer:** If Thread 1 runs `transfer(A, B)` and Thread 2 runs `transfer(B, A)`, naive locking (`lock(from); lock(to)`) deadlocks. Sorting locks by a global total order (e.g., account ID or memory address) ensures both threads acquire `A` first and `B` second, making a **Circular Wait** cycle mathematically impossible.
- **Go Deeper:** C++17 `std::scoped_lock(m1, m2)` uses a deadlock-avoidance algorithm (`std::lock`) under the hood to lock multiple mutexes safely in any argument order.
- **Likely Follow-Up:** What edge case exists if `from == to`? *Self-deadlock on a non-recursive mutex! Always check `if (from == to) return;`.*
- **Common Trap:** Forgetting the `from == to` self-transfer case.
</details>

<details>
<summary>74. [Advanced] What is the time complexity of Banker's Algorithm, and why is it impractical in general-purpose OSes?</summary>

- **Concise Answer:** For $n$ processes and $m$ resource types, each safety check takes **$O(m \cdot n^2)$** time (up to $n$ passes scanning up to $n$ processes of $m$-vector comparisons). Besides the quadratic cost on thousands of threads, general-purpose OSes cannot know a process's **Max** future resource claims in advance, and processes/resources appear dynamically.
- **Go Deeper:** Static embedded/avionics systems with fixed task sets can use Banker's-style admission control.
- **Likely Follow-Up:** Can Banker's Algorithm handle dynamically arriving new resources or failed hardware? *No—it assumes a fixed `Total` resource vector.*
- **Common Trap:** Saying Banker's Algorithm is $O(n)$.
</details>

<details>
<summary>75. [Basic] Minimum resources needed to guarantee NO deadlock: 3 processes each need at most 4 units of resource R. What is the minimum number of units of R?</summary>

- **Concise Answer:** In the worst case, every process holds `Max - 1` units and waits for 1 more: $3 \times (4 - 1) = 9$ units can deadlock. Adding **1 more unit** ($9 + 1 = \mathbf{10}$) guarantees at least one process can reach 4, finish, and release its units.
- **Go Deeper:** General formula for $n$ processes each needing $k$ units: $\text{Min Resources} = n(k - 1) + 1$.
- **Likely Follow-Up:** What if processes need different maxes: $k_1=3, k_2=4, k_3=5$? *$\sum (k_i - 1) + 1 = (2 + 3 + 4) + 1 = \mathbf{10}$.*
- **Common Trap:** Answering $3 \times 4 = 12$ (sufficient, not minimum) or $9$ (which still deadlocks!).
</details>

<details>
<summary>76. [Intermediate] How does Linux `lockdep` detect potential deadlocks *before* they actually happen in production?</summary>

- **Concise Answer:** `lockdep` (the Linux kernel lock validator) tracks every lock-acquisition order at runtime as a directed graph of **lock classes** (e.g., `Lock A -> Lock B`). The instant any code path acquires `Lock B -> Lock A`, `lockdep` flags a potential **AB-BA inversion** warning immediately—even if two threads haven't collided yet!
- **Go Deeper:** This turns rare timing-dependent deadlocks into deterministic warnings during testing.
- **Likely Follow-Up:** Is `lockdep` enabled in production kernels? *Usually disabled in prod due to ~5–15% CPU/memory tracking overhead, and enabled in debug/CI kernels.*
- **Common Trap:** Thinking `lockdep` only detects deadlocks after threads freeze.
</details>

<details>
<summary>77. [Advanced] Can a single thread deadlock with itself?</summary>

- **Concise Answer:** **Yes!** Two classic ways: (1) acquiring a **non-recursive mutex** twice on the same thread (e.g., recursive function or `from == to`), or (2) a **signal handler** firing while the thread holds `malloc()`'s lock and the handler itself calls `malloc()`/`printf()`.
- **Go Deeper:** Calling `fork()` in a multi-threaded process where another thread held a lock is a third related single-thread deadlock in the child.
- **Likely Follow-Up:** Does a `recursive_mutex` fix all self-deadlocks? *It fixes re-locking the same mutex on the same thread, though it's often a code smell hiding broken invariants.*
- **Common Trap:** Saying "deadlock requires at least two threads."
</details>

<details>
<summary>78. [Intermediate] What is a Deadlock in SQL Databases (e.g., InnoDB / PostgreSQL), and how does the DB handle it?</summary>

- **Concise Answer:** Transaction 1 locks Row A and requests Row B; Transaction 2 locks Row B and requests Row A. Neither can proceed. The database's **deadlock detector** spots the cycle in the lock wait-for graph (usually within milliseconds) and **aborts one victim transaction** (rolling it back and returning a deadlock error so the app can retry).
- **Go Deeper:** Applications should wrap DB transactions in an idempotent retry loop for serialization/deadlock errors (`40P01` in Postgres, `1213` in MySQL).
- **Likely Follow-Up:** How can you prevent DB deadlocks in application code? *Always update rows/tables in a consistent deterministic order (e.g., sort account IDs before `SELECT ... FOR UPDATE`).*
- **Common Trap:** Expecting the database to hang forever or automatically merge the transactions.
</details>


---

### Topic 7: Memory Management, Paging & TLB (Q79–Q91)

<details>
<summary>79. [Basic] What does the MMU (Memory Management Unit) do on every memory access?</summary>

- **Concise Answer:** The MMU is CPU hardware that translates every **Virtual Address (VA)** generated by a process into a **Physical Address (PA)** in RAM using the current process's page tables (pointed to by `CR3` on x86) and checks read/write/execute/user permission bits.
- **Go Deeper:** If the translation is cached in the **TLB**, translation takes < 1 CPU cycle; if not, a hardware page-table walker traverses RAM (or triggers a page fault if unmapped).
- **Likely Follow-Up:** Does the CPU cache (L1/L2) use virtual or physical addresses? *L1 is typically **VIPT** (Virtually Indexed, Physically Tagged) for speed; L2/L3 are **PIPT** (Physically Indexed, Physically Tagged).*
- **Common Trap:** Thinking the OS kernel translates every memory pointer in software (it only sets up page tables; the MMU translates in hardware).
</details>

<details>
<summary>80. [Basic] Compare Internal vs External Fragmentation.</summary>

- **Concise Answer:** **Internal fragmentation** is wasted space *inside* an allocated fixed-size block (e.g., a process needs 100 bytes on a 4,096-byte page, wasting 3,996 bytes). **External fragmentation** is free memory broken into tiny non-contiguous holes *between* variable-sized allocations (e.g., 1 GB total free RAM, but no single contiguous 100 MB block).
- **Go Deeper:** Paging eliminates **external** fragmentation completely (any free frame works), leaving only **internal** fragmentation in the last partial page.
- **Likely Follow-Up:** Which fragmentation does Segmentation suffer from? **External fragmentation** (variable-sized segments).
- **Common Trap:** Swapping internal and external fragmentation.
</details>

<details>
<summary>81. [Basic] Numerical: A 32-bit virtual address space has 4 KB pages and 4-byte PTEs. How large is a single-level page table per process?</summary>

- **Concise Answer:** Page size $4\text{ KB} = 2^{12}$ bytes $\implies$ 12 offset bits. Remaining VPN bits $= 32 - 12 = 20$ bits $\implies 2^{20} = 1,048,576$ pages. Single-level PT size $= 2^{20} \times 4\text{ B} = \mathbf{4\text{ MB}}$ per process.
- **Go Deeper:** Now consider **64-bit** (48-bit VA): $2^{36} \times 8\text{ B} = 512\text{ GB}$ per process! That is why 64-bit CPUs *must* use **4-level (or 5-level) paging**—only allocated branches of the tree exist in RAM.
- **Likely Follow-Up:** What is the downside of 4-level paging on a TLB miss? *4 extra memory reads to walk the page table before accessing the actual data.*
- **Common Trap:** Confusing physical RAM size with virtual address space when sizing a single-level page table (number of entries depends on **virtual** pages!).
</details>

<details>
<summary>82. [Intermediate] How does an Inverted Page Table save memory, and what is its trade-off?</summary>

- **Concise Answer:** Instead of one page table per process sized by virtual address space, an **Inverted Page Table** has **one global table** with one entry per **physical frame** in RAM, storing `(PID, VPN)`. This caps page-table memory to RAM size regardless of how many processes exist, at the trade-off of slower lookups (requires hashing + chaining on TLB miss, and complicates shared memory).
- **Go Deeper:** Used historically on PowerPC and IA-64; x86-64 and ARM64 use 4/5-level hierarchical forward page tables instead.
- **Likely Follow-Up:** Why does an inverted page table complicate shared memory between two processes? *Because each physical frame has only one `(PID, VPN)` slot in the global table.*
- **Common Trap:** Thinking inverted page tables are indexed by VPN (they are indexed by **PFN** or searched by hash of `PID+VPN`).
</details>

<details>
<summary>83. [Intermediate] Numerical (EAT with TLB): TLB hit ratio = `98%`, TLB lookup = `10 ns`, RAM access = `100 ns` (single-level paging). What is the Effective Access Time (EAT)?</summary>

- **Concise Answer:**
  - **TLB Hit (98%):** $\text{TLB} + \text{RAM} = 10 + 100 = 110\text{ ns}$
  - **TLB Miss (2%):** $\text{TLB} + \text{PT read} + \text{Data read} = 10 + 100 + 100 = 210\text{ ns}$
  - $\text{EAT} = 0.98(110) + 0.02(210) = 107.8 + 4.2 = \mathbf{112\text{ ns}}$.
- **Go Deeper:** Notice how a 98% hit ratio keeps EAT within 12% of raw RAM speed, whereas a 50% hit ratio would jump EAT to $160\text{ ns}$ (60% slower).
- **Likely Follow-Up:** What if it's 4-level paging and TLB lookup is `1 ns`, RAM is `80 ns`, hit ratio `99%`? *$0.99(81) + 0.01(1 + 5 \times 80) = 80.19 + 4.01 = \mathbf{84.2\text{ ns}}$.*
- **Common Trap:** Forgetting to include the TLB lookup time in the miss path, or forgetting the extra RAM read for the data itself.
</details>

<details>
<summary>84. [Intermediate] What are Huge Pages (2 MB / 1 GB), and why do databases (PostgreSQL, Redis, JVM) enable them?</summary>

- **Concise Answer:** Standard pages are 4 KB, so a 100 GB database needs 25 million PTEs—far exceeding a CPU's ~1,500-entry TLB, causing constant TLB misses. **Huge Pages (2 MB or 1 GB)** let each TLB entry cover 512x to 262,144x more RAM, slashing TLB misses and shrinking page-table memory dramatically.
- **Go Deeper:** Trade-offs: higher **internal fragmentation** and **Transparent Huge Pages (THP)** compaction stalls—which is why Redis/MongoDB/PostgreSQL often recommend disabling *auto* THP in favour of explicit static HugePages.
- **Likely Follow-Up:** Why do Redis and databases warn against Transparent Huge Pages (THP)? *During `fork()` + CoW, modifying 4 KB inside a 2 MB THP copies all **2 MB** instead of 4 KB, spiking latency and memory!*
- **Common Trap:** Enabling THP blindly on latency-sensitive databases without testing CoW/compaction spikes.
</details>

<details>
<summary>85. [Intermediate] Compare Paging vs Segmentation.</summary>

- **Concise Answer:** **Paging** divides virtual memory into **fixed-size** blocks (4 KB pages) transparent to the programmer, eliminating external fragmentation. **Segmentation** divides memory into **variable-size** logical regions (code, stack, heap) matching program structure, making protection/sharing per segment natural, at the cost of external fragmentation.
- **Go Deeper:** Modern x86-64 effectively disables classic segmentation (flat `0..2^64` segments) and uses paging exclusively for memory protection (`R/W/X` bits per page).
- **Likely Follow-Up:** What is a "Segmentation Fault" (`SIGSEGV`) on modern Linux if x86-64 uses flat segments? *Historical name—today it is raised by the **paging** MMU when accessing an unmapped page or violating page permissions (e.g., writing to a read-only `.rodata` page).*
- **Common Trap:** Thinking `SIGSEGV` means x86 segmentation registers failed.
</details>

<details>
<summary>86. [Intermediate] Compare Stack vs Heap memory allocation.</summary>

- **Concise Answer:** The **Stack** is per-thread, LIFO-ordered, grows/shrinks automatically via a single CPU register (`RSP`) instruction (nanoseconds), has fixed small size (~8 MB), and zero fragmentation. The **Heap** is process-wide, dynamically allocated (`malloc`/`free`), requires allocator metadata/locking (`ptmalloc`/`jemalloc`), is slower, and can suffer fragmentation or memory leaks.
- **Go Deeper:** Heap allocations exceeding `MMAP_THRESHOLD` (e.g., 128 KB in glibc) use `mmap()` directly so `free()` can return pages immediately to the OS via `munmap()`.
- **Likely Follow-Up:** Why doesn't `free()` always reduce `VmRSS` immediately in `top`? *Because `malloc()` keeps small freed chunks in its user-space free lists (arenas) for reuse rather than calling `brk`/`madvise(MADV_DONTNEED)` immediately.*
- **Common Trap:** Assuming `free()` always returns RAM straight back to the OS.
</details>

<details>
<summary>87. [Advanced] What is TLB Shootdown, and why does it hurt scaling on 64-core servers?</summary>

- **Concise Answer:** Each CPU core has its own private TLB. When one core unmaps or changes permissions on a shared page (`munmap()`, `mprotect()`, CoW), the kernel must send **Inter-Processor Interrupts (IPIs)** to every other core running threads of that process, forcing them to flush the stale TLB entry and acknowledge—known as a **TLB shootdown**.
- **Go Deeper:** Frequent `mmap`/`munmap` in multi-threaded apps can stall all 64 cores waiting on IPIs. Allocators like `jemalloc`/`tcmalloc` batch `madvise(MADV_DONTNEED)` calls to minimise shootdowns.
- **Likely Follow-Up:** Does a thread context switch always flush the TLB? *No—if the next thread belongs to the same process (same `CR3`), or if PCID/ASID tags are used, no flush is needed.*
- **Common Trap:** Thinking TLBs are hardware-coherent across cores like L1/L2 caches (on x86, TLBs are NOT hardware-coherent; the OS must invalidate them via IPIs!).
</details>

<details>
<summary>88. [Basic] What is the difference between Virtual Memory Size (`VSZ` / `VmSize`) and Resident Set Size (`RSS` / `VmRSS`)?</summary>

- **Concise Answer:** **`VSZ`** is the total virtual address space reserved by a process (including unallocated `mmap` regions, lazy 8 MB thread stacks, and unpaged shared libraries). **`RSS`** is the actual physical RAM pages currently mapped to that process.
- **Go Deeper:** For comparing memory across processes sharing libraries (`libc.so`), **PSS (Proportional Set Size)** divides shared pages by the number of processes sharing them, avoiding double-counting.
- **Likely Follow-Up:** Why can a process have `VSZ = 10 GB` on a machine with only `4 GB` of RAM? *Because Linux uses lazy demand paging—virtual reservations don't consume physical frames until touched.*
- **Common Trap:** Using `VSZ` to diagnose an OOM leak instead of `RSS` / `PSS`.
</details>

<details>
<summary>89. [Intermediate] How does Linux Memory Overcommit work, and what triggers the OOM Killer?</summary>

- **Concise Answer:** By default (`vm.overcommit_memory = 0`), Linux heuristically allows processes to `malloc`/`mmap` more virtual memory than physical RAM + swap, betting that processes won't touch all of it. If processes actually fault in more physical pages than RAM + swap available, the kernel invokes the **OOM Killer**, which scores processes (`oom_score`) and sends `SIGKILL` to the biggest memory hog to save the system.
- **Go Deeper:** Setting `vm.overcommit_memory = 2` (strict accounting) prevents overcommit, which can break `fork()` on large processes unless huge swap exists.
- **Likely Follow-Up:** How can you protect a critical daemon (like `sshd`) from the OOM killer? *Set `oom_score_adj = -1000` (or `-999` in Kubernetes `Guaranteed` pods).*
- **Common Trap:** Thinking `malloc()` returns `NULL` on Linux as soon as physical RAM is full (it usually succeeds and OOMs later when pages are *touched*!).
</details>

<details>
<summary>90. [Advanced] What is `mmap()` and how does it enable zero-copy file reading?</summary>

- **Concise Answer:** `mmap()` maps a file's kernel **page cache** pages directly into a process's virtual address space. Reading the file becomes ordinary pointer dereferencing—avoiding the `read()` syscall's extra copy from kernel page cache into a user-space buffer.
- **Go Deeper:** Used by SQLite, LMDB, dynamic linkers (`ld.so` loading `.so` files), and Kafka (alongside `sendfile()`).
- **Likely Follow-Up:** What happens if you `mmap()` a 10 GB file and access a byte at offset 5 GB? *A minor/major page fault loads just that 4 KB page from disk into the page cache; the other 9.999 GB isn't read.*
- **Common Trap:** Thinking `mmap()` loads the entire file into RAM upfront.
</details>

<details>
<summary>91. [Intermediate] What are the 4 bits typically found in a Page Table Entry (PTE)?</summary>

- **Concise Answer:** A PTE stores the **Physical Frame Number (PFN)** plus control bits: **Present/Valid** (is it in RAM?), **Read/Write (`R/W`)**, **User/Supervisor (`U/S`)**, **Execute-Disable (`NX`/`XD`)**, **Accessed (`A`)** (set by hardware on read, used by LRU/Clock), and **Dirty (`D`)** (set by hardware on write, tells OS whether eviction needs disk writeback).
- **Go Deeper:** Hardware setting `A` and `D` bits is what makes the **Clock (Second-Chance)** algorithm practical without software page faults on every read.
- **Likely Follow-Up:** What happens if a process writes to a page whose `R/W` bit is 0? *The MMU raises a Page Fault; the OS checks if it's a valid **Copy-on-Write** page (copies it) or an illegal write (sends `SIGSEGV`).*
- **Common Trap:** Confusing the **Valid** bit (page is in RAM) with the **Dirty** bit (page was modified).
</details>

---

### Topic 8: Virtual Memory, Page Replacement & Thrashing (Q92–Q104)

<details>
<summary>92. [Basic] What is Demand Paging, and walk through what happens on a Page Fault.</summary>

- **Concise Answer:** Demand paging loads pages from disk into RAM **only when accessed**, never upfront. On a **Page Fault**: (1) MMU traps to OS; (2) OS checks if the address is valid in the process's VMA (`mm_struct`)—if not, sends `SIGSEGV`; (3) OS finds a free frame (evicting a victim if full, writing back if Dirty); (4) OS schedules disk I/O to load the page and blocks the thread; (5) OS updates the PTE (`Present = 1`) and **re-executes** the faulting instruction.
- **Go Deeper:** Notice step 5: the CPU restarts the exact instruction that faulted, which now succeeds seamlessly.
- **Likely Follow-Up:** Why is a Page Fault orders of magnitude slower than a TLB miss? *A TLB miss is a ~10–100 ns RAM walk; a major page fault is a ~100 µs–10 ms SSD/HDD I/O!*
- **Common Trap:** Thinking every page fault is a crash/bug (`SIGSEGV`). Normal programs have thousands of valid page faults during startup.
</details>

<details>
<summary>93. [Basic] Distinguish Minor, Major, and Invalid Page Faults.</summary>

- **Concise Answer:** A **Minor (soft) page fault** happens when the page is already in RAM (e.g., shared library loaded by another process, page cache hit, or CoW fault) and only needs a PTE update—microseconds, zero disk I/O. A **Major (hard) page fault** requires reading the page from disk/swap—milliseconds. An **Invalid fault** is an illegal address/permission violation $\implies$ `SIGSEGV`.
- **Go Deeper:** `ps -eo min_flt,maj_flt,cmd` shows minor vs major faults per process on Linux.
- **Likely Follow-Up:** Does allocating memory with `malloc()` and zeroing it trigger minor or major faults? *Minor faults (kernel maps the shared zero page, then allocates fresh zeroed frames on write).*
- **Common Trap:** Assuming all page faults hit disk/swap.
</details>

<details>
<summary>94. [Intermediate] Numerical (Page Replacement): Reference string `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` with 3 frames. Compare FIFO vs LRU page faults.</summary>

- **Concise Answer:**
  - **FIFO (3 frames):** `1(F), 2(F), 3(F), 4(F:ev 1), 1(F:ev 2), 2(F:ev 3), 5(F:ev 4), 1(H), 2(H), 3(F:ev 1), 4(F:ev 2), 5(H)` $\implies$ **9 page faults**.
  - **LRU (3 frames):** `1(F), 2(F), 3(F), 4(F:ev 1), 1(F:ev 2), 2(F:ev 3), 5(F:ev 4), 1(H), 2(H), 3(F:ev 5), 4(F:ev 1), 5(F:ev 2)` $\implies$ **10 page faults**.
- **Go Deeper:** Wait—notice that **for 3 frames** on this exact Belady string, FIFO actually had 9 faults while LRU had 10! Now test **4 frames** with FIFO: `1,2,3,4` (4F), `1,2` (2H), `5`(F:ev 1), `1`(F:ev 2), `2`(F:ev 3), `3`(F:ev 4), `4`(F:ev 5), `5`(F:ev 1) = **10 page faults** (up from 9!). That is **Belady's Anomaly**!
- **Likely Follow-Up:** Why can't LRU or Optimal suffer from Belady's Anomaly? *Because both are **stack algorithms**: the set of pages in $k$ frames is always a subset of the pages in $k+1$ frames.*
- **Common Trap:** Assuming LRU *always* beats FIFO on every single reference string for a fixed $k$.
</details>

<details>
<summary>95. [Intermediate] Why don't real OSes implement exact LRU in hardware for every memory access?</summary>

- **Concise Answer:** Exact LRU would require updating a timestamp or moving a doubly-linked list node in RAM on **every single CPU memory instruction** (billions of times/sec), which is prohibitively expensive in hardware. Instead, OSes approximate LRU using the **Clock (Second-Chance)** algorithm with the single hardware-set `Accessed` bit.
- **Go Deeper:** Linux actually uses a **two-list Clock / 2Q** variant (`Active` list and `Inactive` list, or **MGLRU** Multi-Gen LRU in Linux 6.1+) to distinguish one-hit streaming scans from genuinely hot pages.
- **Likely Follow-Up:** How does **MGLRU** (Linux 6.1+) improve over classic Active/Inactive LRU? *It tracks multiple page generations using fast page-table walks, cutting kswapd CPU usage and reducing thrashing.*
- **Common Trap:** Claiming Linux runs exact LRU on every memory read.
</details>

<details>
<summary>96. [Intermediate] What is Thrashing, and how does the Working Set Model prevent it?</summary>

- **Concise Answer:** **Thrashing** occurs when the sum of active processes' **working sets** (pages actively used in the last $\Delta$ time) exceeds physical RAM: processes constantly page fault, CPU utilisation plummets to ~0%, and the OS mistakenly admits *more* processes seeing low CPU usage! The **Working Set Model** prevents thrashing by suspending/swapping out entire processes whenever $\sum WS_i > \text{Available Frames}$.
- **Go Deeper:** Linux also uses **PSI (Pressure Stall Information)** and `systemd-oomd` to detect thrashing early and kill/throttle workloads before the system locks up.
- **Likely Follow-Up:** Why is thrashing worse on HDDs than NVMe SSDs, and still bad on NVMe? *HDDs collapse at ~100 IOPS; even NVMe (~500k IOPS) is ~1,000x slower than RAM.*
- **Common Trap:** Thinking adding more swap space fixes thrashing (swap gives capacity, NOT speed—it can prolong thrashing!).
</details>

<details>
<summary>97. [Intermediate] Compare `zram` / `zswap` vs disk-backed Swap.</summary>

- **Concise Answer:** Disk swap writes cold anonymous pages to SSD/HDD (milliseconds). **`zram`** creates a compressed block device **in RAM** (~2:1 to 3:1 compression) so cold pages stay in RAM at microsecond decompression speed with zero disk wear. **`zswap`** acts as a compressed RAM write-back cache sitting *in front* of disk swap.
- **Go Deeper:** Android, ChromeOS, and Fedora enable `zram` by default because compressing a 4 KB page in RAM takes microseconds vs milliseconds for flash I/O.
- **Likely Follow-Up:** Does `zram` completely replace disk swap for hibernation? *No—hibernation (suspend-to-disk) requires persistent disk swap.*
- **Common Trap:** Thinking swap is obsolete on modern high-RAM servers (having small swap/zram lets the kernel evict cold anonymous leaks like startup buffers instead of only squeezing the file page cache!).
</details>

<details>
<summary>98. [Intermediate] Numerical (EAT with Page Faults): RAM access = `100 ns`, Page Fault Service Time = `8 ms` (`8,000,000 ns`). What is the max page-fault rate $p$ to keep slowdown under `10%` ($\text{EAT} \le 110\text{ ns}$)?</summary>

- **Concise Answer:**
  $$(1 - p) \cdot 100 + p \cdot 8,000,000 \le 110$$
  $$100 + 7,999,900\,p \le 110 \implies p \le \frac{10}{7,999,900} \approx \mathbf{1.25 \times 10^{-6}}$$
  Less than **1 page fault per 800,000 memory accesses**!
- **Go Deeper:** This shows why even a tiny 0.01% page-fault rate ($10^{-4}$) destroys performance: $0.0001 \times 8\text{ ms} = 800\text{ ns}$ (8x slowdown).
- **Likely Follow-Up:** Why must $p$ be so tiny? *Because disk/SSD latency is ~$10^5\times$ slower than DRAM.*
- **Common Trap:** Forgetting to convert milliseconds to nanoseconds!
</details>

<details>
<summary>99. [Intermediate] What is Swap Space used for, and why can't File-Backed pages go to Swap?</summary>

- **Concise Answer:** **Swap space** is only for **anonymous memory** (heap, stack, `MAP_ANONYMOUS`) that has no backing file on disk. **File-backed pages** (executables, `.so` libraries, `mmap`ed files) don't need swap—clean ones are simply discarded and re-read from their original file, and dirty ones are written back to their own file.
- **Go Deeper:** Linux `vm.swappiness` (0–200, default 60) tunes how aggressively the kernel swaps anonymous pages vs reclaiming file-backed page cache.
- **Likely Follow-Up:** What happens if you run `swapoff -a` on Kubernetes nodes? *Kubernetes disables swap by default (historically) so pods fail fast via OOMKilled instead of silently thrashing on disk.*
- **Common Trap:** Thinking executables (`.text` code pages) are written to the swap partition on eviction.
</details>

<details>
<summary>100. [Advanced] How does the Clock (Second-Chance) and Enhanced Clock (NRU) algorithm work?</summary>

- **Concise Answer:** **Clock** arranges frames in a ring with a hand pointer. On eviction, if the pointed frame has `R = 1` (recently accessed), clear `R = 0` and advance; if `R = 0`, evict it. **Enhanced Clock** checks `(R, D)` pairs in 4 classes—preferring `(0, 0)` (not used, clean) over `(0, 1)` (not used, dirty, costs disk writeback) before `(1, 0)` and `(1, 1)`.
- **Go Deeper:** Avoiding evicting dirty pages saves an expensive disk write!
- **Likely Follow-Up:** What is the worst-case time for one Clock eviction? *$O(F)$ (one full sweep of $F$ frames if all had `R = 1`, setting them to `0` and evicting the starting frame).*
- **Common Trap:** Forgetting to clear `R = 0` when giving a page its second chance.
</details>

<details>
<summary>101. [Basic] What is the difference between Global and Local Page Replacement?</summary>

- **Concise Answer:** **Local replacement** restricts a process to evict only from its *own* allocated frames (isolates noisy neighbours, but can't borrow idle RAM). **Global replacement** lets a faulting process steal frames from *any* process (higher overall throughput, but one memory-hungry process can cause others to thrash).
- **Go Deeper:** cgroups `memory.max` brings **scoped** global replacement—stealing only within that container's cgroup!
- **Likely Follow-Up:** Which does Linux use by default without cgroup limits? **Global** replacement.
- **Common Trap:** Assuming global replacement always prevents thrashing.
</details>

<details>
<summary>102. [Intermediate] Why does Optimal (Belady's) Page Replacement require future knowledge, and why do we study it?</summary>

- **Concise Answer:** Optimal evicts the page that will not be used for the **longest time in the future**. Since an OS cannot predict future branches/inputs, it is unimplementable in general, but serves as the **theoretical lower bound** (benchmark) to measure how close LRU/Clock/MGLRU get to perfection.
- **Go Deeper:** Specialised domains like compiler register allocation or static video/ML pipelines with known access schedules *can* use Belady's MIN algorithm.
- **Likely Follow-Up:** On `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` with 3 frames, how many faults does Optimal get? *7 faults (`1,2,3,4`->evict `3`; `5`->evict `4`; `3,4`->evict `1`/`2`).*
- **Common Trap:** Confusing Optimal (furthest in *future*) with LRU (furthest in *past*).
</details>

<details>
<summary>103. [Advanced] What is Copy-on-Write (CoW) Memory Deduplication (KSM — Kernel Same-page Merging)?</summary>

- **Concise Answer:** KSM is a Linux background kernel thread (`ksmd`) that scans designated memory regions (`madvise(MADV_MERGEABLE)`), hashes pages, and merges identical pages across VMs/processes into **one shared read-only CoW page**.
- **Go Deeper:** Useful for packing many identical Linux VMs onto one KVM host, at the cost of `ksmd` CPU scanning overhead and potential **side-channel attacks** (Rowhammer / flush+reload timing to detect if another VM has the same page).
- **Likely Follow-Up:** Why do security-sensitive cloud hosts often disable KSM? *Because CoW write-latency differences let an attacker VM probe whether a victim VM has specific data in RAM.*
- **Common Trap:** Thinking KSM merges all process memory automatically without `MADV_MERGEABLE`.
</details>

<details>
<summary>104. [Intermediate] What is Memory-Mapped I/O (MMIO) vs Port-Mapped I/O (PMIO)?</summary>

- **Concise Answer:** In **MMIO**, device control registers are mapped into the physical memory address space, so the CPU uses normal `MOV`/load/store instructions (uncached) to talk to hardware. In **PMIO**, the CPU uses dedicated `IN`/`OUT` instructions on a separate I/O port address space (x86 legacy).
- **Go Deeper:** Modern PCIe devices (NVMe, GPUs, NICs) predominantly use MMIO + DMA.
- **Likely Follow-Up:** Why must MMIO regions be marked **uncacheable** in page tables? *Because reading a status register from CPU L1 cache instead of the device would return stale hardware state!*
- **Common Trap:** Confusing **MMIO** (hardware device registers mapped into physical addresses) with **`mmap()`** (mapping disk files into virtual memory).
</details>

---

### Topic 9: Storage, File Systems, RAID & Disk Scheduling (Q105–Q117)

<details>
<summary>105. [Basic] What is stored in a Linux `inode`, and where is the filename stored?</summary>

- **Concise Answer:** An **inode** stores all file metadata: file type, permissions, UID/GID, size, timestamps (`atime`/`mtime`/`ctime`), hard-link count, and pointers to data blocks (direct, indirect, or extents). The **filename is NOT in the inode**—filenames live in the **parent directory's** data blocks as `(filename -> inode_number)` pairs.
- **Go Deeper:** Because filenames are in directory entries, the same inode can have multiple filenames (**hard links**), and renaming a file within the same filesystem is an $O(1)$ directory-entry update!
- **Likely Follow-Up:** Can you run out of inodes even when `df -h` shows 50% free disk space? *Yes! Millions of tiny 1-byte files can exhaust all inodes (`df -i` shows 100%) on fixed-inode filesystems like ext4.*
- **Common Trap:** Saying the filename is stored inside the inode.
</details>

<details>
<summary>106. [Basic] Compare Hard Links vs Symbolic (Soft) Links.</summary>

- **Concise Answer:** A **hard link** is another directory entry pointing to the **exact same inode number** (and increments `link_count`); deleting the original name leaves the data intact until `link_count == 0`, but it cannot span filesystems or link directories. A **symlink** is a separate inode containing a **path string**; it can span filesystems and link directories, but becomes a dangling/broken link if the target is deleted.
- **Go Deeper:** If you `rm` a file with `link_count == 2`, the data remains accessible via the second hard link.
- **Likely Follow-Up:** Why aren't hard links allowed for directories? *Because they could create cycles in the directory tree, breaking `find`/`rm -r` and reference counting.*
- **Common Trap:** Thinking deleting the "original" file breaks a hard link.
</details>

<details>
<summary>107. [Intermediate] How does Filesystem Journaling (e.g., ext4) prevent corruption on power loss?</summary>

- **Concise Answer:** Creating or appending a file requires multiple separate metadata updates (bitmap, inode, directory entry). A power loss mid-update leaves the filesystem inconsistent. A **journaling** filesystem first writes a sequential **journal record** (Write-Ahead Log) describing the intended changes, commits it, and then applies updates in place—so on reboot, it only replays the tiny journal instead of scanning the entire disk with `fsck`.
- **Go Deeper:** `ext4` supports three modes: `journal` (logs data + metadata, slowest), `ordered` (default: writes data blocks *before* committing metadata journal so no stale garbage appears in files), and `writeback` (logs metadata only, fastest, risks stale data after crash).
- **Likely Follow-Up:** Does journaling protect against silent bit-rot or bad disk sectors? *No—checksummed CoW filesystems like ZFS or Btrfs are needed for end-to-end data integrity.*
- **Common Trap:** Thinking `ordered` mode journals file data; it only journals metadata while enforcing write ordering.
</details>

<details>
<summary>108. [Intermediate] Compare Contiguous, Linked, Indexed (ext2/ext3), and Extent-based (ext4/XFS) file allocation.</summary>

- **Concise Answer:** **Contiguous** is fast sequentially but suffers severe external fragmentation. **Linked** (FAT) has zero external fragmentation but terrible random access ($O(N)$ pointer chasing). **Indexed** (ext2/3 direct + indirect blocks) supports fast random access via tree pointers. **Extents** (ext4/XFS) store compact `(start_block, length)` ranges, slashing metadata size for large files.
- **Go Deeper:** A single 12-byte extent in ext4 can represent up to 128 MB of contiguous blocks (32,768 blocks), replacing thousands of individual 4-byte block pointers!
- **Likely Follow-Up:** Why does FAT32 have a 4 GB max file size? *Because the file size field in FAT32 directory entries is an unsigned 32-bit integer ($2^{32}-1 \approx 4\text{ GB}$).*
- **Common Trap:** Thinking ext4 still uses purely 4 KB block pointers like ext2.
</details>

<details>
<summary>109. [Intermediate] Compare RAID 0, RAID 1, RAID 5, RAID 6, and RAID 10.</summary>

- **Concise Answer:** **RAID 0** stripes data (fastest, $N\times$ capacity, **zero** fault tolerance). **RAID 1** mirrors disks (100% redundancy, 50% capacity). **RAID 5** stripes data + 1 distributed parity block (survives 1 failure, $N-1$ capacity, slow small-write penalty). **RAID 6** uses dual parity (survives 2 failures, $N-2$ capacity). **RAID 10** stripes across mirrored pairs (survives 1+ failures, 50% capacity, no parity write penalty).
- **Go Deeper:** On huge multi-TB HDDs, RAID 5 is risky because rebuilding after one drive dies takes days and a second URE (Unrecoverable Read Error) destroys the array—prefer **RAID 6** or **RAID 10**.
- **Likely Follow-Up:** Why does RAID 5 have a "write penalty" for small random writes? *Updating 1 block requires **4 I/Os**: read old data, read old parity, write new data, write new parity.*
- **Common Trap:** Calling RAID a backup! RAID protects against *hardware drive failure*, NOT `rm -rf`, ransomware, or corruption.
</details>

<details>
<summary>110. [Intermediate] Numerical (Disk Scheduling): Head at cylinder `53`, moving toward `0` (range `0–199`). Queue: `98, 183, 37, 122, 14, 124, 65, 67`. Compute total head movement for FCFS, SSTF, SCAN, and C-LOOK (no return jump counted, or note both).</summary>

- **Concise Answer:**
  - **FCFS:** `53->98(45) + 183(85) + 37(146) + 122(85) + 14(108) + 124(110) + 65(59) + 67(2)` = **`640` cylinders**.
  - **SSTF:** `53->65(12)->67(2)->37(30)->14(23)->98(84)->122(24)->124(2)->183(59)` = **`236` cylinders**.
  - **SCAN (toward `0` first):** `53->37->14->0` (`53`) + `0->65->67->98->122->124->183` (`183`) = **`236` cylinders**.
  - **C-LOOK (toward `0` first):** `53->37->14` (`39`), jump `14->183` (`169` if counted), `183->124->122->98->67->65` (`118`) $\implies$ **`157`** (without jump) or **`326`** (with jump).
- **Go Deeper:** Notice SCAN goes all the way to `0`, whereas LOOK stops at `14` (saving $14 \times 2 = 28$ cylinders).
- **Likely Follow-Up:** Which algorithm can starve requests? **SSTF** (edge cylinders starve if middle requests keep arriving).
- **Common Trap:** Forgetting the initial direction in SCAN/LOOK or going to `199` when moving toward `0`.
</details>

<details>
<summary>111. [Intermediate] Why do SSDs need TRIM and Wear Leveling, and what is Write Amplification?</summary>

- **Concise Answer:** NAND flash can read/write at **page** granularity (4–16 KB) but can only **erase** entire **blocks** (several MBs) and cannot overwrite in place. When files are deleted, **TRIM** tells the SSD controller those pages are dead so background Garbage Collection doesn't wastefully copy them during block erases (**Write Amplification**). **Wear leveling** spreads writes evenly because flash cells wear out after finite P/E cycles.
- **Go Deeper:** Keeping an SSD 95%+ full leaves little free space for GC, causing severe write amplification and latency spikes.
- **Likely Follow-Up:** Why do we still use I/O schedulers (`none` vs `mq-deadline`) on NVMe SSDs? *NVMe has 64k parallel hardware queues and no seek time, so `none` (no-op) avoids CPU scheduling overhead.*
- **Common Trap:** Defragmenting an SSD (pointless for seek time and wastes P/E write cycles!).
</details>

<details>
<summary>112. [Intermediate] How does the Linux Page Cache work, and why does `free -h` show very little "free" RAM on healthy servers?</summary>

- **Concise Answer:** Linux treats unused physical RAM as wasteful and uses it as the **Page Cache** to cache disk blocks (`buff/cache`). When an application needs RAM, the kernel instantly reclaims clean page-cache frames—so look at **`available`** memory in `free -h`, NOT `free`!
- **Go Deeper:** Dirty page-cache writes are flushed asynchronously by kernel `flusher` threads (controlled by `vm.dirty_ratio`) unless `fsync()` or `O_DIRECT` is used.
- **Likely Follow-Up:** When does a database like PostgreSQL or MySQL use `O_DIRECT`? *MySQL InnoDB uses `O_DIRECT` to bypass the OS page cache because InnoDB already manages its own Buffer Pool, avoiding double-caching.*
- **Common Trap:** Panicking when `free` is 200 MB on a 64 GB server that has 50 GB in `buff/cache` (`available`).
</details>

<details>
<summary>113. [Intermediate] How does DMA (Direct Memory Access) improve I/O performance?</summary>

- **Concise Answer:** Without DMA (Programmed I/O), the CPU must copy every byte between a disk/NIC controller and RAM, wasting 100% of CPU cycles during I/O. With **DMA**, the CPU programs the DMA controller with `(device_addr, RAM_addr, length)`, goes off to run other processes, and the DMA hardware transfers the entire block directly to RAM, firing **one interrupt** on completion.
- **Go Deeper:** On virtualised hosts, the **IOMMU** translates DMA addresses so a VM's device can only DMA into that VM's RAM.
- **Likely Follow-Up:** What is Scatter-Gather DMA? *A single DMA transfer spanning multiple non-contiguous physical RAM pages using a descriptor list.*
- **Common Trap:** Thinking DMA completely eliminates CPU involvement (the CPU still sets up the descriptor and handles the completion interrupt).
</details>

<details>
<summary>114. [Advanced] What is Copy-on-Write (CoW) in filesystems like ZFS and Btrfs, and how does it enable instant snapshots?</summary>

- **Concise Answer:** In a CoW filesystem, modifying a block never overwrites the existing disk block in place; instead, it writes the new data to a **free block** and updates the parent B-tree pointers up to the root (**uberblock**) atomically. Creating a **snapshot** simply pins the current root tree pointer—taking $O(1)$ time and 0 extra bytes until blocks diverge!
- **Go Deeper:** Because updates are atomic at the root pointer, CoW filesystems are crash-consistent without a separate journal, and pair naturally with per-block **checksums** to detect and heal silent bit-rot (with mirrors/RAID-Z).
- **Likely Follow-Up:** What is the main drawback of CoW filesystems for databases? **Write amplification and fragmentation** on random in-place updates (mitigated with `nodatacow` or tuning recordsize).
- **Common Trap:** Confusing filesystem CoW snapshots with OverlayFS container layers (which copy whole files, not 4–128 KB blocks).
</details>

<details>
<summary>115. [Basic] What is the VFS (Virtual File System) layer in Linux?</summary>

- **Concise Answer:** VFS is an object-oriented abstraction layer inside the Linux kernel defining common interfaces (`superblock`, `inode`, `dentry`, `file`) so user-space syscalls (`open`, `read`, `write`) work identically across `ext4`, `XFS`, `NFS`, `tmpfs`, `/proc`, and `OverlayFS`.
- **Go Deeper:** The **dentry cache** (`dcache`) caches path-to-inode lookups in RAM so resolving `/usr/lib/libc.so.6` doesn't hit disk on every `open()`.
- **Likely Follow-Up:** What is the difference between a `dentry` and an `inode`? *`dentry` maps a filename/path component to an `inode`; `inode` holds the file's metadata and data pointers.*
- **Common Trap:** Thinking `read()` calls `ext4` directly without VFS.
</details>

<details>
<summary>116. [Intermediate] What is `sendfile()` (Zero-Copy Networking) and why do Nginx/Kafka use it?</summary>

- **Concise Answer:** Normally, sending a static file over a socket requires `read()` (disk $\to$ kernel page cache $\to$ user buffer) + `write()` (user buffer $\to$ kernel socket buffer $\to$ NIC) = **4 context switches and 4 copies**. `sendfile(out_fd, in_fd, ...)` instructs the kernel to transfer data directly from the **page cache** to the **NIC** via DMA scatter-gather—**0 user-space copies** and **2 context switches**.
- **Go Deeper:** Note that TLS encryption (`HTTPS`) traditionally broke `sendfile()` because user-space OpenSSL needed to encrypt the bytes—solved today by **kTLS** (kernel TLS).
- **Likely Follow-Up:** Why doesn't `sendfile()` help when serving dynamic JSON generated in RAM? *Because the data isn't sitting in a file's kernel page cache.*
- **Common Trap:** Claiming `sendfile()` eliminates all memory copies; it eliminates **CPU copies** to/from user space.
</details>

<details>
<summary>117. [Advanced] Why does `rm -rf` on a directory with 1 million files take much longer than deleting one 50 GB file?</summary>

- **Concise Answer:** Deleting one 50 GB file updates 1 directory entry, 1 inode, and frees a few large extents. Deleting 1 million tiny files requires 1 million directory-entry lookups/removals, 1 million inode deallocations, and 1 million synchronous/journaled metadata transactions—hammering random metadata IOPS and directory lock contention.
- **Go Deeper:** `ls -f` (unsorted) or `rsync --delete` / `perl -e 'unlink'` avoids sorting 1M entries in user space first.
- **Likely Follow-Up:** Why does `ls` hang on a 1M-file directory? *Because `ls` sorts all 1M filenames in RAM and calls `stat()` on every entry by default.*
- **Common Trap:** Assuming deletion time scales with byte size rather than file count.
</details>


---

### Topic 10: Protection, Security & Sandboxing (Q118–Q130)

<details>
<summary>118. [Basic] What are CPU Protection Rings (Ring 0 vs Ring 3), and why do modern OSes mostly ignore Rings 1 and 2?</summary>

- **Concise Answer:** x86 CPUs define 4 privilege rings (`0` = highest, `3` = lowest). Modern OSes use only **Ring 0** (kernel) and **Ring 3** (user applications) because hardware architectures like ARM and RISC-V historically had only 2 privilege modes (Supervisor/User), so portable OSes (Linux, Windows) avoided relying on Rings 1–2.
- **Go Deeper:** Hardware virtualisation adds **VMX Root Mode** ("Ring -1") underneath Ring 0 for the hypervisor.
- **Likely Follow-Up:** What happens if Ring-3 code executes `HLT` or `LGDT`? *The CPU raises a General Protection Fault (`#GP`), and the kernel sends `SIGSEGV`/`SIGILL`.*
- **Common Trap:** Saying Linux runs device drivers in Ring 1 (standard Linux runs all `.ko` drivers in Ring 0).
</details>

<details>
<summary>119. [Basic] How do ASLR, NX/DEP, and Stack Canaries work together to defend against memory exploits?</summary>

- **Concise Answer:** **Stack Canaries** place a random secret word before the saved return address and verify it before `ret` to catch sequential stack buffer overflows. **NX/DEP** marks stack and heap pages non-executable so injected shellcode cannot run. **ASLR** randomises stack, heap, and library base addresses so attackers cannot hardcode `system()` or ROP gadget addresses.
- **Go Deeper:** Together with **PIE (Position-Independent Executable)** and **RELRO** (read-only GOT), they force attackers to find a separate info-leak vulnerability just to locate gadgets.
- **Likely Follow-Up:** Why isn't NX/DEP alone enough? *Because **Return-Oriented Programming (ROP)** chains existing executable instructions (`ret` gadgets in `libc`) without injecting new code—which is why **ASLR** is needed.*
- **Common Trap:** Thinking ASLR fixes buffer overflows; it only makes exploitation probabilistic/harder.
</details>

<details>
<summary>120. [Intermediate] Compare DAC (Discretionary Access Control) vs MAC (Mandatory Access Control).</summary>

- **Concise Answer:** Under **DAC** (standard Linux `rwx` / ACLs), the file owner decides who can access a file (`chmod 777`), and `root` bypasses all checks. Under **MAC** (SELinux, AppArmor), a system-wide kernel security policy confines every process (even `root`!) to strictly allowed files, ports, and capabilities.
- **Go Deeper:** If an Nginx worker running as root is compromised, DAC won't stop it from reading `/etc/shadow`, whereas an AppArmor/SELinux profile confines `nginx` to `/var/www` and `/var/log/nginx` only.
- **Likely Follow-Up:** How do AppArmor and SELinux differ? *AppArmor confines programs by **file path** (easier to write, vulnerable if paths/hardlinks shift); SELinux confines by **inode security labels** (stronger, steeper learning curve).*
- **Common Trap:** Disabling SELinux (`setenforce 0`) instead of fixing labels (`restorecon`).
</details>

<details>
<summary>121. [Intermediate] What is the Principle of Least Privilege, and how do Linux Capabilities enforce it?</summary>

- **Concise Answer:** Least privilege means giving a process only the bare minimum permissions required for its job. Instead of granting full `UID 0` (SUID root) to bind port 80 or send ICMP pings, Linux splits root into ~40 **Capabilities** (e.g., `CAP_NET_BIND_SERVICE`, `CAP_NET_RAW`) so a compromised binary cannot load kernel modules or read `/etc/shadow`.
- **Go Deeper:** Docker drops most capabilities by default and recommends `--cap-drop=ALL` plus `--cap-add` only for what is strictly required.
- **Likely Follow-Up:** Why is `CAP_SYS_ADMIN` dangerous? *It bundles dozens of powerful mount/namespace/BPF operations and is practically equivalent to full root.*
- **Common Trap:** Assuming a non-root process has zero capabilities (file capabilities via `setcap` can grant specific bits to unprivileged binaries).
</details>

<details>
<summary>122. [Intermediate] How does `seccomp-BPF` sandbox a process?</summary>

- **Concise Answer:** `seccomp-BPF` attaches an immutable eBPF/cBPF filter program to a process that inspects every syscall number and scalar arguments before the kernel executes it, allowing, denying (`EPERM`), or killing (`SIGSYS`) disallowed syscalls.
- **Go Deeper:** Used by Docker, Chrome/Firefox renderer sandboxes, OpenSSH, and `systemd` (`SystemCallFilter=`).
- **Likely Follow-Up:** Why can't `seccomp` filter by file path string in `openat()`? *Because the path is a user-space pointer, vulnerable to TOCTOU races if another thread mutates the string after `seccomp` checks it; use Landlock or AppArmor for paths.*
- **Common Trap:** Thinking `seccomp` filters can be loosened later by the sandboxed process (once applied, `seccomp` filters are strictly monotonic—child processes inherit them and cannot remove them).
</details>

<details>
<summary>123. [Intermediate] What is a TOCTOU (Time-of-Check to Time-of-Use) race condition in file security?</summary>

- **Concise Answer:** TOCTOU happens when a privileged program checks a file path (e.g., `access("/tmp/log", W_OK)`) and then opens it (`open("/tmp/log", O_WRONLY)`). Between those two syscalls, an attacker swaps `/tmp/log` for a symlink to `/etc/passwd`, tricking the privileged program into overwriting `/etc/passwd`.
- **Go Deeper:** Fix TOCTOU by using file-descriptor-relative syscalls (`openat()`, `fstat()` on the already-open FD, and `O_NOFOLLOW`) instead of path-based checks.
- **Likely Follow-Up:** Why did Linux disable SUID on `#!` scripts? *Classic TOCTOU race between kernel reading `#!` and interpreter opening the script path.*
- **Common Trap:** Thinking `access()` + `open()` is atomic.
</details>

<details>
<summary>124. [Intermediate] Why is ASLR ineffective on 32-bit systems or if an executable is compiled without PIE?</summary>

- **Concise Answer:** On 32-bit systems, ASLR only has ~8–16 bits of entropy (~256–65,536 guesses), which can be brute-forced in seconds. Without **PIE (Position-Independent Executable)**, the main binary's `.text` code and `.got` sit at fixed deterministic addresses even when stack/heap/libs are randomised, giving attackers fixed ROP gadgets.
- **Go Deeper:** Modern Linux distributions compile system binaries with `-fPIE -pie` and Full RELRO by default.
- **Likely Follow-Up:** What does `fork()` (without `exec()`) do to ASLR? *Because `fork()` clones the parent's exact address space, every forked worker child shares the **exact same** ASLR layout—which is why Apache/forking servers can be probed byte-by-byte!*
- **Common Trap:** Assuming ASLR randomises the main executable without `-pie`.
</details>

<details>
<summary>125. [Advanced] Compare Spectre vs Meltdown at a high level.</summary>

- **Concise Answer:** **Meltdown** exploited out-of-order CPU execution on certain processors that transiently read Ring-0 kernel memory before checking Ring-3 page permissions, leaking kernel data via cache timing (mitigated by **KPTI** and hardware fixes). **Spectre** tricks CPU **branch predictors** into speculatively executing valid-permission gadgets that leak secrets within the same privilege domain via cache side channels (mitigated by `retpoline`, `IBRS`, and site isolation).
- **Go Deeper:** Chrome implemented **Site Isolation** (separate OS process per origin) specifically because Spectre lets malicious JS read *any* memory inside the same renderer address space!
- **Likely Follow-Up:** Did KPTI fix Spectre? *No—KPTI only isolates kernel pages from user space (Meltdown), not same-address-space Spectre gadgets.*
- **Common Trap:** Treating Spectre and Meltdown as the same bug with the same fix.
</details>

<details>
<summary>126. [Advanced] What is Landlock LSM in modern Linux, and how does it differ from `seccomp`?</summary>

- **Concise Answer:** **Landlock** (Linux 5.13+) is an unprivileged Linux Security Module allowing **any** process to sandbox *itself* by restricting which filesystem paths and TCP ports it (and its children) can access—without needing `root` or `CAP_SYS_ADMIN`. Unlike `seccomp` (which only sees syscall numbers), Landlock operates safely inside kernel VFS hooks on resolved inodes/paths.
- **Go Deeper:** Used by modern sandboxes, `tar`, and CI runners to drop filesystem write access everywhere except a single temp directory.
- **Likely Follow-Up:** Can a child process undo a Landlock restriction? *No, like `seccomp`, it is irreversible.*
- **Common Trap:** Thinking only `root` can apply path-based confinement on Linux.
</details>

<details>
<summary>127. [Basic] Why should `sudo` / `passwd` never use `strcpy()` or `gets()`?</summary>

- **Concise Answer:** `gets()` and unbounded `strcpy()` do not check destination buffer length, allowing user-supplied input to overflow a stack buffer, overwrite local variables or the saved return address, and hijack control flow as `UID 0`.
- **Go Deeper:** Use bounded functions (`fgets`, `snprintf`), compiler stack canaries (`-fstack-protector-strong`), and memory-safe languages (Rust/Go) for security-critical tools.
- **Likely Follow-Up:** What is `_FORTIFY_SOURCE`? *A glibc/compiler feature that replaces unsafe `strcpy`/`memcpy` calls with bounds-checked versions whenever buffer sizes are known at compile time.*
- **Common Trap:** Thinking compiler warnings alone prevent buffer overflows at runtime.
</details>

<details>
<summary>128. [Intermediate] What is Control-Flow Integrity (CFI) / Intel CET?</summary>

- **Concise Answer:** **CFI** restricts indirect jumps/calls and returns so control flow can only target valid pre-computed destinations, blocking ROP/JOP exploits. **Intel CET (Shadow Stack)** maintains a hardware-protected copy of return addresses separate from the normal data stack; if `ret` pops a tampered address that doesn't match the Shadow Stack, the CPU faults immediately.
- **Go Deeper:** Shadow Stack defeats ROP even when an attacker leaks ASLR addresses and bypasses stack canaries via arbitrary write.
- **Likely Follow-Up:** Does Shadow Stack stop data-only attacks (e.g., overwriting `is_admin = 1`)? *No—data-only attacks don't alter control flow.*
- **Common Trap:** Assuming NX + ASLR completely prevents control-flow hijacking.
</details>

<details>
<summary>129. [Intermediate] Why is mounting `/var/run/docker.sock` inside a container equivalent to giving the container root on the host?</summary>

- **Concise Answer:** `/var/run/docker.sock` is the Docker daemon's privileged API socket (running as `root` on the host). Any container that can talk to it can send a single HTTP request to spin up a new `--privileged -v /:/host` container and read/write the entire host filesystem.
- **Go Deeper:** Avoid mounting `docker.sock` in CI/CD or monitoring containers; use rootless Docker, BuildKit/Kaniko for image builds, or read-only socket proxies.
- **Likely Follow-Up:** Does `--cap-drop=ALL` protect the host if `docker.sock` is mounted? *No, because the container isn't escaping via syscalls—it's asking the host's root Docker daemon to launch a second unrestricted container!*
- **Common Trap:** Mounting `docker.sock` in untrusted CI runners thinking "it's just inside a container."
</details>

<details>
<summary>130. [Advanced] What is IOMMU (Intel VT-d / AMD-Vi) security, and what is a DMA attack?</summary>

- **Concise Answer:** Without an IOMMU, a physical PCIe/Thunderbolt device can use DMA to read or overwrite **any** physical RAM address directly, bypassing OS page tables and CPU ring protections. The **IOMMU** enforces per-device I/O page tables, restricting each device (or VFIO-assigned VM) to only its own authorised RAM pages.
- **Go Deeper:** This is why modern OSes lock down Thunderbolt/PCIe hotplug DMA when the screen is locked (Kernel Lockdown / IOMMU).
- **Likely Follow-Up:** Does the normal CPU MMU protect against malicious DMA? *No—DMA bypasses the CPU MMU completely; only the **IOMMU** sits on the device-to-RAM path.*
- **Common Trap:** Confusing the CPU MMU with the IOMMU.
</details>

---

### Topic 11: Virtualisation, Hypervisors & Containers (Q131–Q143)

<details>
<summary>131. [Basic] VM vs Container: compare kernel, boot time, memory overhead, and isolation.</summary>

- **Concise Answer:** A **VM** virtualises hardware via a hypervisor and boots its own Guest OS kernel (10–90 s boot, hundreds of MBs overhead, hardware VT-x/EPT isolation, can run Windows on Linux). A **Container** virtualises the OS via namespaces and cgroups on a shared Host kernel (< 1 s boot, MBs overhead, software/kernel isolation, must match host kernel ABI).
- **Go Deeper:** Production clouds combine both: containers inside VMs, or **microVMs** (AWS Firecracker) for <125 ms hardware-isolated serverless workloads.
- **Likely Follow-Up:** What does `uname -r` return inside a Linux container? *The host's kernel version.*
- **Common Trap:** Saying "containers have a lightweight kernel."
</details>

<details>
<summary>132. [Basic] Type 1 vs Type 2 Hypervisor — and where does Linux KVM fit?</summary>

- **Concise Answer:** **Type 1** runs directly on bare metal (ESXi, Xen, Hyper-V). **Type 2** runs on top of a general-purpose Host OS (VirtualBox, VMware Workstation). **KVM** turns the Linux kernel itself into a Type 1 bare-metal hypervisor (running in VMX Root mode and scheduling vCPUs directly), while QEMU provides user-space device emulation.
- **Go Deeper:** KVM's `virtio` paravirtualised drivers use shared-memory ring buffers to slash VM-exit overhead.
- **Likely Follow-Up:** What is a VM-exit? *A hardware trap from Guest (VMX Non-Root) to Hypervisor (VMX Root) when the guest executes a sensitive/emulated instruction.*
- **Common Trap:** Calling KVM a Type 2 hypervisor without explaining its kernel-level Type 1 execution.
</details>

<details>
<summary>133. [Intermediate] Name the 8 Linux Namespaces and what each isolates.</summary>

- **Concise Answer:** (1) `pid` (process IDs), (2) `net` (interfaces, IPs, ports, routing), (3) `mnt` (mount points/rootfs), (4) `uts` (hostname), (5) `ipc` (SysV/POSIX IPC), (6) `user` (UID/GID mapping), (7) `cgroup` (`/proc/self/cgroup` view), and (8) `time` (`CLOCK_MONOTONIC` / `CLOCK_BOOTTIME` offsets).
- **Go Deeper:** Created via `clone()`/`unshare()`, joined via `setns()` (`docker exec`).
- **Likely Follow-Up:** Which namespace enables rootless containers? *The `user` namespace (mapping container `UID 0` to unprivileged host `UID 100000`).*
- **Common Trap:** Claiming namespaces limit CPU or RAM (that's **cgroups**).
</details>

<details>
<summary>134. [Intermediate] Why does a container with `--cpus="0.5"` suffer latency spikes if it runs 8 worker threads?</summary>

- **Concise Answer:** `--cpus="0.5"` sets cgroup `cpu.max` to `50000 100000` (50 ms of CPU time per 100 ms period across **all** threads combined). Eight active threads burn 50 ms of CPU in just **6.25 ms** of wall-clock time and are then **CFS-throttled** (frozen) for the remaining **93.75 ms**!
- **Go Deeper:** Runtimes like Go (`GOMAXPROCS`) and JVM must read `/sys/fs/cgroup/cpu.max` to size thread pools, or operators remove hard CPU limits in favour of `cpu.weight`.
- **Likely Follow-Up:** What is the difference between `cpu.weight` (requests) and `cpu.max` (limits)? *`cpu.weight` only applies under contention; `cpu.max` is a hard cap even on an idle host.*
- **Common Trap:** Thinking `0.5` CPU slows down clock speed to 50% smoothly instead of periodic burst-then-throttle windows.
</details>

<details>
<summary>135. [Intermediate] How does OverlayFS work in Docker, and what are `lowerdir`, `upperdir`, and `whiteout` files?</summary>

- **Concise Answer:** OverlayFS stacks immutable read-only image layers (`lowerdir`) beneath one per-container writable layer (`upperdir`). Modifying a `lowerdir` file triggers **file-level copy-up** into `upperdir`; deleting a `lowerdir` file creates a `(0,0)` character-device **whiteout** file in `upperdir` to hide it.
- **Go Deeper:** Because deleting a file in a later `Dockerfile` `RUN` step only adds a whiteout, temporary build artifacts must be removed in the *same* `RUN` step or via multi-stage builds.
- **Likely Follow-Up:** Why shouldn't databases write to OverlayFS? *Ephemeral lifecycle + file-level copy-up latency; use a bind mount / Volume instead.*
- **Common Trap:** Thinking OverlayFS does block-level copy-on-write.
</details>

<details>
<summary>136. [Intermediate] Why does `pivot_root()` beat `chroot()` for container filesystem isolation?</summary>

- **Concise Answer:** `chroot()` only changes `/` path resolution without unmounting the host root, allowing privileged processes to escape via open directory FDs and `..` traversal. `pivot_root()` atomically swaps the entire mount namespace's root mount and unmounts the old host root completely.
- **Go Deeper:** Must be paired with a private `mnt` namespace so swapping `/` doesn't affect the host.
- **Likely Follow-Up:** Can an unprivileged user run `pivot_root`? *Yes, inside a `user` + `mnt` namespace.*
- **Common Trap:** Using `chroot` as a security boundary for root processes.
</details>

<details>
<summary>137. [Intermediate] How does EPT (Extended Page Tables) speed up VM memory virtualisation, and what is the 2D walk cost?</summary>

- **Concise Answer:** EPT (Intel) / NPT (AMD) lets the hardware MMU translate `Guest Virtual -> Guest Physical -> Host Physical` automatically without VM-exits on guest page-table updates. On a complete TLB miss with 4-level guest PT and 4-level EPT, the worst-case walk takes $(4+1)(4+1)-1 = \mathbf{24}$ memory accesses!
- **Go Deeper:** Huge pages (2 MB/1 GB) and VPID-tagged TLBs are critical in VMs to avoid 24-hop TLB misses.
- **Likely Follow-Up:** What did hypervisors use before EPT? *Software **shadow page tables** (trapping every guest PT write via VM-exit).*
- **Common Trap:** Thinking EPT only adds 1 extra memory read on a TLB miss.
</details>

<details>
<summary>138. [Intermediate] What is `memory.high` vs `memory.max` in cgroups v2?</summary>

- **Concise Answer:** `memory.high` is a soft throttling threshold that triggers aggressive kernel page reclaim and slows allocations to warn/back-pressure a runaway container. `memory.max` is a hard ceiling that invokes the cgroup-scoped OOM killer if memory cannot be reclaimed below the limit.
- **Go Deeper:** Setting `memory.oom.group = 1` kills all processes in the cgroup atomically on OOM, preventing half-dead multi-process containers.
- **Likely Follow-Up:** Why did cgroups v2 replace v1? *v1 had separate trees per controller, breaking cross-controller accounting like buffered page-cache writeback.*
- **Common Trap:** Thinking `memory.high` kills the container immediately.
</details>

<details>
<summary>139. [Advanced] How do MicroVMs (AWS Firecracker) boot in ~125 ms while keeping VM-level hardware isolation?</summary>

- **Concise Answer:** Firecracker uses KVM + VT-x/EPT for hardware-enforced kernel isolation, but strips out legacy PC emulation (no BIOS, PCI bus, USB, VGA, or ACPI) and implements only minimal `virtio-net`, `virtio-block`, and serial console in Rust—booting a stripped Linux kernel directly into user space in ~125 ms with <5 MB overhead.
- **Go Deeper:** Powers AWS Lambda and Fargate multi-tenant serverless isolation.
- **Likely Follow-Up:** How do MicroVMs differ from Unikernels? *MicroVMs run a standard Linux kernel and unmodified Linux binaries; unikernels compile one app + minimal OS library into a single binary.*
- **Common Trap:** Calling Firecracker a container runtime (it's a VMM for microVMs).
</details>

<details>
<summary>140. [Advanced] How does VM Live Migration copy RAM without dropping active TCP connections?</summary>

- **Concise Answer:** Pre-copy live migration transfers RAM pages over the network while the VM keeps running, then iteratively sends only pages dirtied in the previous round. When remaining dirty pages are small, it pauses the VM for ~10–50 ms, sends CPU/device state + final dirty pages, resumes on the destination, and sends a gratuitous ARP so switches reroute TCP packets seamlessly.
- **Go Deeper:** Requires shared storage (or storage migration) and compatible CPU features (or lowest-common-denominator CPU masking).
- **Likely Follow-Up:** Why is live migration hard with SR-IOV hardware passthrough? *Because device state lives in physical NIC/GPU silicon rather than hypervisor software.*
- **Common Trap:** Thinking live migration restarts the VM on the new host.
</details>

<details>
<summary>141. [Basic] How does Docker Desktop run Linux containers on macOS and Windows?</summary>

- **Concise Answer:** Linux containers require Linux kernel syscalls, namespaces, and cgroups. Since macOS (XNU) and Windows (NT) kernels lack the Linux ABI, Docker Desktop runs a lightweight Linux VM (via Apple Virtualization.framework on macOS or WSL 2 / Hyper-V on Windows) and executes containers inside that Linux VM.
- **Go Deeper:** File sharing across the host-to-VM boundary (VirtioFS / 9P) is why bind mounts on macOS/Windows are slower than native Linux.
- **Likely Follow-Up:** Can Windows run *Windows* containers natively without a Linux VM? *Yes, using Windows Server containers (process isolation on the NT kernel) or Hyper-V isolation.*
- **Common Trap:** Assuming Linux containers run natively on the macOS kernel.
</details>

<details>
<summary>142. [Intermediate] What happens if you run `docker run --network=host`?</summary>

- **Concise Answer:** `--network=host` skips creating a new `net` namespace, so the container shares the host's network interfaces, IP address, routing table, and port space directly—eliminating NAT/`veth` overhead at the cost of network isolation and port conflicts.
- **Go Deeper:** Two `--network=host` containers cannot both bind port 80 on the same host.
- **Likely Follow-Up:** What is a `veth` pair in default bridge networking? *A virtual Ethernet cable with one end inside the container's `net` namespace (`eth0`) and the other plugged into the host's `docker0` bridge.*
- **Common Trap:** Using `--network=host` on Docker Desktop (macOS/Windows) expecting `localhost` on your Mac/Windows host—it shares the *Linux VM's* network, not the macOS/Windows host!
</details>

<details>
<summary>143. [Advanced] Why does `free -m` inside a container show the host's total RAM, and how do JVM/Go apps handle it?</summary>

- **Concise Answer:** `/proc/meminfo` is not virtualised by cgroups—it always reports host physical RAM. Modern JVM (`-XX:+UseContainerSupport`) and Go (`GOMAXPROCS` via `automaxprocs`) read `/sys/fs/cgroup/memory.max` and `cpu.max` directly (or hosts use `LXCFS`) so apps don't size heaps/threads for the entire 128 GB host inside a 1 GB container.
- **Go Deeper:** Legacy JVMs (Java 8 pre-u191) routinely crashed with `OOMKilled` (exit 137) in containers for this exact reason.
- **Likely Follow-Up:** What exit code does an OOMKilled container report? **`137`** ($128 + 9$ `SIGKILL`).
- **Common Trap:** Relying on `free` or `nproc` inside containers without checking cgroup limits.
</details>

---

### Topic 12: Linux in Practice & System Troubleshooting (Q144–Q156)

<details>
<summary>144. [Basic] What does `SIGTERM` (15) vs `SIGKILL` (9) do, and why does `docker stop` sometimes take 10 seconds?</summary>

- **Concise Answer:** `SIGTERM` is catchable for graceful shutdown; `SIGKILL` cannot be caught and kills immediately. `docker stop` sends `SIGTERM` to PID 1, waits 10 seconds, and then sends `SIGKILL`. If your app runs as PID 1 without a `SIGTERM` handler (Linux protects PID 1 from default `SIGTERM`!) or via a shell `sh -c` that doesn't `exec`, it ignores `SIGTERM` and gets `SIGKILL`ed after 10 s (exit `137`).
- **Go Deeper:** Fix with `CMD ["node", "app.js"]` (exec form) + explicit `SIGTERM` handler, or `docker run --init` (`tini`).
- **Likely Follow-Up:** What exit code means `SIGTERM` terminated the process? **`143`** ($128 + 15$).
- **Common Trap:** Blaming Docker for a slow shutdown when PID 1 signal-protection or shell-form `CMD` is the culprit.
</details>

<details>
<summary>145. [Basic] Why does deleting a file require permission on the *parent directory*, not the file itself?</summary>

- **Concise Answer:** Deleting a file (`unlink()`) removes a `(filename -> inode)` entry from the **parent directory's** contents; it doesn't modify the file's data blocks. Thus, you need `w` + `x` on the parent directory (unless the **Sticky bit** `1000` like on `/tmp` restricts deletion to the file/dir owner).
- **Go Deeper:** Even if a file is `0444` owned by `root`, a user who owns the containing `0755` directory can `rm -f` it.
- **Likely Follow-Up:** What does `x` on a directory allow? *Traversing/entering (`cd`) and accessing inodes inside.*
- **Common Trap:** Assuming `chmod 444 file` prevents someone with directory write access from deleting it.
</details>

<details>
<summary>146. [Basic] Calculate permissions for `umask 027` and `umask 002`.</summary>

- **Concise Answer:** Formula: `Base & ~umask` (`0666` for files, `0777` for dirs).
  - `umask 027`: File = `0666 & ~0027` = **`0640`** (`rw-r-----`); Dir = `0777 & ~0027` = **`0750`** (`rwxr-x---`).
  - `umask 002`: File = `0666 & ~0002` = **`0664`** (`rw-rw-r--`); Dir = `0777 & ~0002` = **`0775`** (`rwxrwxr-x`).
- **Go Deeper:** Always use bitwise `AND NOT`, never arithmetic subtraction (e.g., `0666 & ~0111 = 0666`, not `0555`).
- **Likely Follow-Up:** Why do newly created regular files never have `x` by default? *Because the base for files is `0666`, not `0777`.*
- **Common Trap:** Subtracting `umask` arithmetically instead of bitwise masking.
</details>

<details>
<summary>147. [Intermediate] How do you diagnose a server where `df -h` says `/` is 100% full, but `du -sh /*` only adds up to 45%?</summary>

- **Concise Answer:** A running process still holds an open file descriptor to a large file that was **deleted (`rm`)**. `unlink` removed the filename (so `du` can't see it), but the kernel cannot free the disk blocks until the open FD closes (so `df` still counts them). Run `lsof +L1` (or scan `/proc/*/fd` for `(deleted)`) and restart/reload that process or truncate `/proc/<pid>/fd/<num>`.
- **Go Deeper:** A second rarer cause is files hidden *under* a mount point (data written to `/mnt/data` before the external disk was mounted over `/mnt/data`).
- **Likely Follow-Up:** Why shouldn't you delete active log files with `rm` without `logrotate` `copytruncate` or `USR1` reload? *Because the daemon keeps writing to the unlinked inode invisibly until disk fills up.*
- **Common Trap:** Rebooting blindly without checking `lsof +L1`.
</details>

<details>
<summary>148. [Intermediate] Explain how `systemd` Socket Activation and Cgroup tracking improve service reliability.</summary>

- **Concise Answer:** **Socket activation** lets `systemd` bind listening sockets upfront and buffer incoming connections in the kernel while dependencies boot—eliminating startup race conditions and enabling zero-downtime restarts. **Cgroup tracking** places every service in its own `/sys/fs/cgroup/` slice so `systemd` reliably tracks and stops all forked worker processes without brittle `.pid` files.
- **Go Deeper:** `Requires=` activates a dependency, while `After=` controls startup ordering—you usually need both!
- **Likely Follow-Up:** What happens if a `systemd` unit has `Requires=db.service` without `After=db.service`? *They start in parallel!*
- **Common Trap:** Confusing `Requires=` (activation) with `After=` (ordering).
</details>

<details>
<summary>149. [Intermediate] Walk through what the shell does to execute `cat access.log | grep 500 > errors.txt 2>&1`.</summary>

- **Concise Answer:** The shell calls `pipe(pfd)` to create a 64 KB kernel buffer, forks `cat` (`dup2(pfd[1], 1)` $\to$ `execve("cat")`), and forks `grep` (`dup2(pfd[0], 0)`, opens `errors.txt` on FD 3, `dup2(3, 1)` for `>`, `dup2(1, 2)` for `2>&1` $\to$ `execve("grep")`). Both run concurrently in the same foreground PGID while the shell closes its pipe FDs and `waitpid()`s.
- **Go Deeper:** Evaluating `2>&1 > errors.txt` instead would leave `grep`'s `stderr` on the terminal because redirections evaluate left-to-right.
- **Likely Follow-Up:** Why must the parent shell close its own `pfd[1]`? *Otherwise `grep` never receives EOF when `cat` exits.*
- **Common Trap:** Thinking `|` runs `cat` to completion before starting `grep`.
</details>

<details>
<summary>150. [Intermediate] Why does `sudo echo 1 > /proc/sys/net/ipv4/ip_forward` fail with Permission Denied?</summary>

- **Concise Answer:** Because the current unprivileged shell parses and opens `/proc/sys/net/ipv4/ip_forward` for the `>` redirection *before* invoking `sudo`. `sudo` only elevates `echo`, not the shell performing `open()`. Fix with `echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward`.
- **Go Deeper:** Also note that writes to `/proc/sys/` are ephemeral in kernel RAM and disappear on reboot unless saved in `/etc/sysctl.d/*.conf`.
- **Likely Follow-Up:** What size does `ls -l /proc/meminfo` report? *`0` bytes, because `procfs` generates text dynamically on `read()`.*
- **Common Trap:** Thinking `sudo` wraps shell redirection operators.
</details>

<details>
<summary>151. [Intermediate] What does Linux "Load Average" (`uptime` / `top`) actually measure?</summary>

- **Concise Answer:** Linux Load Average (1, 5, 15 min) is the exponentially damped moving average of the number of tasks in **`R` (Runnable/Running)** OR **`D` (Uninterruptible I/O Sleep)** states. On an 8-core machine, a load of `8.0` means cores are roughly saturated; `24.0` means heavy CPU queuing or blocked disk/NFS I/O.
- **Go Deeper:** Unlike other Unixes, Linux includes `D`-state tasks—so a dead NFS mount can push load average to `50+` even when CPU usage is `1%`!
- **Likely Follow-Up:** How do you tell if high load is CPU-bound vs I/O-bound? *Check `vmstat 1` or `mpstat`: high `%us`/`%sy` + `r` queue = CPU-bound; high `%wa` (iowait) + `b` (`D`-state) = I/O-bound.*
- **Common Trap:** Assuming Load Average = CPU percentage.
</details>

<details>
<summary>152. [Intermediate] Why must `cd`, `export`, and `umask` be shell builtins?</summary>

- **Concise Answer:** External commands run in a forked child process, which receives a *copy* of the parent's working directory, environment, and umask. Any changes made by a child exit with the child and cannot modify the parent shell—so `cd`, `export`, and `umask` must run inside the shell process itself.
- **Go Deeper:** Similarly, every stage of a Bash pipeline (`cmd1 | cmd2`) runs in a subshell, so variable assignments inside a pipeline stage don't persist in the parent shell!
- **Likely Follow-Up:** How do you avoid the subshell trap in `cat file | while read line; do ((c++)); done`? *Use process substitution: `while read line; do ((c++)); done < <(cat file)`.*
- **Common Trap:** Expecting `export` inside a subshell `(export FOO=1)` to affect the parent shell.
</details>

<details>
<summary>153. [Advanced] You have high `iowait` (`%wa`) in `top`. Does `iowait` mean the CPU is 100% busy?</summary>

- **Concise Answer:** **No!** `iowait` is actually **idle** CPU time during which the CPU had nothing runnable *and* at least one outstanding disk I/O request was in flight. If another CPU-bound process starts on that core, `iowait` drops to 0% even though the disk is just as slow!
- **Go Deeper:** `iowait` is a useful hint for storage bottlenecks, but always verify actual disk queue depth and await latency with `iostat -xz 1`.
- **Likely Follow-Up:** What if `%wa` is 0% while a single-threaded app is slow on disk? *If 7 other cores are busy running CPU jobs, the scheduler runs them instead of idling, hiding `iowait` in global stats!*
- **Common Trap:** Treating `iowait` as CPU saturation rather than idle-while-waiting-for-I/O.
</details>

<details>
<summary>154. [Advanced] How do you debug a process that is "hung" with 0% CPU vs 100% CPU?</summary>

- **Concise Answer:**
  - **0% CPU (hung/blocked):** Check `ps -o pid,stat,wchan` (kernel wait channel) and `/proc/<pid>/stack` to see if it's in `futex_wait` (deadlock), `ep_poll` (waiting on network/upstream), or `D` state (stuck disk/NFS I/O), or attach `strace -p <pid>`.
  - **100% CPU (spin/livelock):** Profile with `perf top -p <pid>` or `perf record -g -p <pid>` to generate a flamegraph showing which user/kernel function is burning cycles.
- **Go Deeper:** For `futex` deadlocks across threads, `gdb -p <pid> -ex "thread apply all bt"` (or `jstack` / `SIGQUIT` in Java/Go) dumps every thread's stack trace.
- **Likely Follow-Up:** Why shouldn't you attach `strace` blindly to a high-throughput production process? *`strace` uses `ptrace`, pausing the target process twice on every single syscall—which can degrade latency by 10–100x! Prefer `perf` or `eBPF` (`bpftrace`).*
- **Common Trap:** Running `strace` on a busy production database or API under load.
</details>

<details>
<summary>155. [Intermediate] What is `/proc/<pid>/maps` vs `/proc/<pid>/smaps` vs `/proc/<pid>/fd`?</summary>

- **Concise Answer:** `/proc/<pid>/maps` shows all mapped virtual memory regions (code, heap, stack, `.so` files) and their `rwxp` permissions. `/proc/<pid>/smaps` adds detailed physical memory accounting (`RSS`, `PSS`, `Private_Dirty`, `Swap`) per region. `/proc/<pid>/fd/` contains magic symlinks to every open file descriptor (files, sockets, pipes) held by the process.
- **Go Deeper:** Checking `ls /proc/<pid>/fd | wc -l` quickly reveals file-descriptor leaks approaching `ulimit -n`.
- **Likely Follow-Up:** What happens when a process hits `ulimit -n` (max open FDs)? *`open()`, `socket()`, and `accept()` fail with `EMFILE` ("Too many open files").*
- **Common Trap:** Confusing `RLIMIT_NOFILE` (`EMFILE`, per-process FD limit) with `ENFILE` (system-wide kernel file-table limit).
</details>

<details>
<summary>156. [Advanced] Why do `TIME_WAIT` sockets not indicate a memory leak, and when can they cause port exhaustion?</summary>

- **Concise Answer:** `TIME_WAIT` (lasting $2 \times \text{MSL} \approx 60\text{ s}$ on Linux) is normal TCP behaviour on the side that **actively closes** a connection—ensuring delayed packets from the old connection aren't misdelivered to a new connection on the same 4-tuple. Each `TIME_WAIT` socket uses only ~200 bytes of kernel memory. However, if a client/proxy opens > 28,000 outbound connections/min to the **same** `(dest_ip, dest_port)`, it can exhaust **ephemeral source ports** (`32768–60999`).
- **Go Deeper:** Fix outbound `TIME_WAIT` port exhaustion with **HTTP keep-alive / connection pooling**, widening `net.ipv4.ip_local_port_range`, or multiple client IPs—NOT `tcp_tw_recycle` (which was removed in Linux 4.12 because it broke NAT!).
- **Likely Follow-Up:** Which side enters `TIME_WAIT`? *Whichever side sends the first `FIN` (active close).*
- **Common Trap:** Enabling deprecated `tcp_tw_recycle` or panicking over 2,000 `TIME_WAIT` sockets on a busy web server.
</details>

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next Module: OS Cheatsheets](../12-cheatsheets/README.md)
