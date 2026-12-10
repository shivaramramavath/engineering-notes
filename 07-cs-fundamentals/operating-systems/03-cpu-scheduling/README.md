# Module 03: CPU Scheduling (`03-cpu-scheduling/`)

> **Scope:** CPU scheduling performance criteria, classic algorithms (FCFS, SJF, SRTF, Round Robin, Priority, MLQ, MLFQ), modern Linux schedulers (CFS & EEVDF + Real-Time classes), step-by-step Gantt chart numericals, and scheduling pathologies (convoy effect, starvation, aging).

## Contents
| # | Topic | Level | Interview Importance | Status |
| :-: | :--- | :---: | :---: | :---: |
| 00 | [CPU Scheduling Criteria](./00-scheduling-criteria.md) | Beginner | Core | Complete |
| 01 | [FCFS, SJF, and SRTF Scheduling](./01-fcfs-sjf-srtf.md) | Beginner | Core | Complete |
| 02 | [Round Robin and Priority Scheduling](./02-round-robin-and-priority.md) | Beginner | Core | Complete |
| 03 | [Multilevel Queue (MLQ) and MLFQ](./03-multilevel-queue-and-mlfq.md) | Intermediate | Core | Complete |
| 04 | [Linux CFS, EEVDF, and Real-Time Scheduling](./04-linux-cfs-and-real-time-overview.md) | Intermediate | Common | Complete |
| 05 | [CPU Scheduling Gantt Chart Numericals](./05-gantt-chart-numericals.md) | Intermediate | Core | Complete |
| 06 | [Convoy Effect, Starvation, and Aging](./06-convoy-starvation-and-aging.md) | Beginner | Core | Complete |

## Learning Outcomes
- Compute `CT`, `TAT`, `WT`, `RT`, CPU utilization, and throughput accurately for any Gantt chart (including idle gaps and context-switch overhead).
- Compare FCFS, SJF, SRTF, Round Robin, Priority, MLQ, and MLFQ across latency, throughput, overhead, and starvation risk.
- Explain how Linux schedules normal (`CFS` / `EEVDF` in Linux 6.6+) and real-time (`SCHED_FIFO`, `SCHED_RR`, `SCHED_DEADLINE`) tasks.
- Diagnose and mitigate the convoy effect and starvation using preemption, aging, and fair-share scheduling.

## Prerequisites
- [Module 01: Processes](../01-processes/README.md) (process states, PCB, context switch)
- [Module 02: Threads](../02-threads/README.md) (kernel vs user threads)

---
**Next Module:** [Module 04: Synchronisation](../04-synchronisation/README.md)
