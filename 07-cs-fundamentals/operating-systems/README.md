# Operating Systems (`operating-systems/`)

> **Scope:** Kernel/user mode, processes, threads, CPU scheduling (Gantt numericals), synchronisation, deadlocks (Banker's algorithm), virtual memory & page replacement, storage/RAID/disk scheduling, OS security, containers/namespaces, Linux concepts, 150+ interview Q&As, and cheatsheets.

## Modules
| # | Module | Description | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-foundations`](./00-foundations/README.md) | OS role, OS types, kernel vs user mode & syscalls, kernel architectures, boot process, interrupts/traps/exceptions | Complete |
| 01 | [`01-processes`](./01-processes/README.md) | Process & PCB, states & context switch, fork/exec/wait, IPC, zombie & orphan processes | Complete |
| 02 | [`02-threads`](./02-threads/README.md) | Threads vs processes, threading models, user vs kernel threads, multicore/SMT, thread-safety basics | Complete |
| 03 | [`03-cpu-scheduling`](./03-cpu-scheduling/README.md) | Criteria, FCFS/SJF/SRTF, RR/Priority, MLQ/MLFQ, Linux CFS, Gantt numericals, convoy/starvation/aging | Complete |
| 04 | [`04-synchronisation`](./04-synchronisation/README.md) | Race conditions, Peterson/atomics, mutex/spinlock/semaphore, monitors, classical problems, priority inversion, lock-free | Complete |
| 05 | [`05-deadlocks`](./05-deadlocks/README.md) | 4 Coffman conditions & RAG, prevention, avoidance & Banker's algorithm, detection/recovery, livelock vs starvation | Complete |
| 06 | [`06-memory-management`](./06-memory-management/README.md) | MMU, contiguous/fragmentation, paging, multilevel/inverted page tables, TLB & EAT numericals, segmentation, virtual memory, page replacement, Belady's anomaly, thrashing, CoW/mmap, stack vs heap | Complete |
| 07 | [`07-storage-and-file-systems`](./07-storage-and-file-systems/README.md) | Files/dirs, allocation, free space, inodes/ext4/FAT/NTFS, journaling, disk scheduling, RAID, SSD vs HDD, DMA/drivers, page cache | Complete |
| 08 | [`08-protection-and-security`](./08-protection-and-security/README.md) | Protection rings, Linux permissions/ACLs, ASLR/NX/stack canaries, sandboxing & seccomp | Complete |
| 09 | [`09-virtualisation-and-containers`](./09-virtualisation-and-containers/README.md) | VMs vs containers, Type 1/2 hypervisors, namespaces & cgroups, OS features behind Docker | Complete |
| 10 | [`10-linux-in-practice`](./10-linux-in-practice/README.md) | Processes & signals, permissions & users, init & systemd, `/proc` & `/sys`, shells & pipes (concepts) | Complete |
| 11 | [`11-interview-bank`](./11-interview-bank/README.md) | 150+ graded OS interview Q&As, rapid-fire one-liners, and scenario/numerical sets | Complete |
| 12 | [`12-cheatsheets`](./12-cheatsheets/README.md) | Scheduling formulas, page replacement template, deadlock checklist, memory-size formulas, disk scheduling table | Complete |

**Cross-Link:** For hands-on Linux shell administration and Docker commands, see [Linux](../../04-devops/linux/README.md) and [Docker](../../04-devops/docker/README.md).
