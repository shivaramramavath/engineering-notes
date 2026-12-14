# Last-Day Revision Checklist (2-Hour Final Sprint)

> **Summary:** A focused 2-hour final-day checklist for the night before or morning of your interview—linking directly to cheatsheets, rapid-fire interview banks, essential formulas, and the most common conceptual traps.

---

## Rules for the Final 2 Hours

1. **Do NOT read long theory chapters.** Use cheatsheets, 1-minute spoken answers, and rapid-fire prompts only.
2. **Speak answers aloud.** Aim for 30–60 seconds per concept: *one-line definition -> why it exists -> trade-off/example*.
3. **Stop 30 minutes before the interview** to rest, hydrate, and clear your head.

---

## Time-Boxed 2-Hour Schedule

| Time | Activity | Target Resource |
| :--- | :--- | :--- |
| **0:00 – 0:30** | Cross-Subject Cheatsheet Sweep | [Cross-Subject Cheatsheets](../cheatsheets/README.md) |
| **0:30 – 1:00** | Subject Cheatsheets (Role-Specific Focus) | Subject cheatsheets below + [Priority Guide](./04-subject-wise-priority-guide.md) |
| **1:00 – 1:35** | Rapid-Fire Oral Drill (25–30 Qs) | [Cross-Subject Interview Bank](../interview-bank/README.md) |
| **1:35 – 1:55** | Formula & Top-Pitfall Sanity Check | Checklist tables below |
| **1:55 – 2:00** | Answer Framework & Mindset Reset | [System Design Outlines](../system-design-fundamentals/10-common-design-questions-outlines.md) |

---

## 1. Cheatsheets Quick-Launch

- [ ] **Cross-Subject Hub:** [../cheatsheets/README.md](../cheatsheets/README.md)
- [ ] **DBMS:** [../dbms/10-cheatsheets/README.md](../dbms/10-cheatsheets/README.md)
- [ ] **Operating Systems:** [../operating-systems/12-cheatsheets/README.md](../operating-systems/12-cheatsheets/README.md)
- [ ] **Computer Networks:** [../computer-networks/09-cheatsheets/README.md](../computer-networks/09-cheatsheets/README.md)
- [ ] **OOP:** [../oop/16-cheatsheets/README.md](../oop/16-cheatsheets/README.md)
- [ ] **Cyber Security:** [../cyber-security/11-cheatsheets/00-cyber-security-cheatsheets.md](../cyber-security/11-cheatsheets/00-cyber-security-cheatsheets.md)
- [ ] **Machine Learning Core:** [../machine-learning-core/11-cheatsheets/README.md](../machine-learning-core/11-cheatsheets/README.md)
- [ ] **COA:** [../computer-organization-and-architecture/13-cheatsheets/README.md](../computer-organization-and-architecture/13-cheatsheets/README.md)
- [ ] **Software Engineering:** [../software-engineering/11-cheatsheets/00-se-cheatsheets.md](../software-engineering/11-cheatsheets/00-se-cheatsheets.md)
- [ ] **TOC & Compilers:** [../theory-of-computation-and-compilers/11-cheatsheets/00-toc-compilers-cheatsheets.md](../theory-of-computation-and-compilers/11-cheatsheets/00-toc-compilers-cheatsheets.md)

---

## 2. Rapid-Fire & Interview Bank Check

- [ ] **Cross-Subject Rapid-Fire & Top 100 (`[editorial judgement]`):** [../interview-bank/README.md](../interview-bank/README.md)
- [ ] **DBMS Bank:** [../dbms/09-interview-bank/README.md](../dbms/09-interview-bank/README.md)
- [ ] **OS Bank:** [../operating-systems/11-interview-bank/README.md](../operating-systems/11-interview-bank/README.md)
- [ ] **CN Bank:** [../computer-networks/08-interview-bank/README.md](../computer-networks/08-interview-bank/README.md)
- [ ] **OOP Bank:** [../oop/15-interview-bank/README.md](../oop/15-interview-bank/README.md)
- [ ] **DSA Concepts Bank:** [../dsa-concepts/07-interview-bank/00-dsa-concepts-interview-bank.md](../dsa-concepts/07-interview-bank/00-dsa-concepts-interview-bank.md)
- [ ] **System Design Bank:** [../system-design-fundamentals/11-interview-bank/00-system-design-interview-bank.md](../system-design-fundamentals/11-interview-bank/00-system-design-interview-bank.md)
- [ ] **Cyber Security Bank:** [../cyber-security/10-interview-bank/00-cyber-security-interview-bank.md](../cyber-security/10-interview-bank/00-cyber-security-interview-bank.md)

---

## 3. Must-Know Formulas Sanity Check

- [ ] **OS — Effective Access Time (TLB):** `EAT = h * (c + m) + (1 - h) * (c + 2m)` (for 1-level page table; `k+1` memory accesses on miss for `k`-level).
- [ ] **OS — CPU Scheduling:** `Turnaround = Completion - Arrival`; `Waiting = Turnaround - Burst`.
- [ ] **CN — Subnetting:** Usable hosts in `/n` IPv4 subnet = `2^(32 - n) - 2` (for `n ≤ 30`).
- [ ] **CN — Transmission vs. Propagation Delay:** `T_trans = L / R`; `T_prop = d / s`.
- [ ] **COA — Amdahl's Law:** `Speedup = 1 / ((1 - p) + p / s)`.
- [ ] **System Design — Latency & QPS:** `1 day ≈ 86,400 s ≈ 10^5 s`; `1M req/day ≈ 12 req/s` (peak ~2–5×).
- [ ] **ML — Classification Metrics:** `Precision = TP / (TP + FP)`; `Recall = TP / (TP + FN)`; `F1 = 2PR / (P + R)`.

---

## 4. Top 12 Interview Pitfalls to Avoid

| Subject | Common Trap | Crisp Truth |
| :--- | :--- | :--- |
| **DBMS** | "BCNF is always dependency-preserving" | **False.** 3NF guarantees lossless + dependency-preserving; BCNF guarantees lossless but not always dependency-preserving. |
| **DBMS** | "TRUNCATE cannot be rolled back" | **Nuanced.** In PostgreSQL/SQL Server, `TRUNCATE` inside a transaction *can* be rolled back; in MySQL/Oracle, DDL triggers implicit commit. |
| **DBMS** | "Snapshot Isolation = Serializable" | **False.** Snapshot Isolation prevents dirty/non-repeatable/phantom reads in many cases, but still allows **write skew**. |
| **OS** | "Concurrency = Parallelism" | **False.** Concurrency is *dealing with* multiple tasks (interleaving on 1 core); parallelism is *executing* multiple tasks simultaneously (multi-core). |
| **OS** | "Mutex and binary semaphore are identical" | **False.** Mutex has **ownership** (only the locking thread unlocks) and supports priority inheritance; semaphores are signalling mechanisms without ownership. |
| **OS** | "Virtual memory makes RAM faster" | **False.** Virtual memory provides isolation and larger address space; excessive paging causes **thrashing**, which degrades speed. |
| **CN** | "TCP flow control = congestion control" | **False.** Flow control (`rwnd`) protects the **receiver**; congestion control (`cwnd`) protects the **network**. |
| **CN** | "HTTPS encrypts DNS queries" | **False.** Standard DNS is unencrypted unless using **DoH** or **DoT**; TLS encrypts HTTP payload (SNI may still be visible without ECH). |
| **OOP** | "Overriding is resolved at compile time" | **False.** Overloading is compile-time (static); overriding is runtime (dynamic dispatch) via vtable/method table. |
| **OOP** | "Only `equals()` is needed for HashMap keys" | **False.** Equal objects *must* have equal `hashCode()`; breaking this contract causes lost lookups in hash-based collections. |
| **Security** | "Hashing and encryption are the same" | **False.** Encryption is reversible with a key; cryptographic hashing is one-way (and passwords need salted slow hashes like Argon2id/bcrypt). |
| **System Design** | "CAP says pick any 2 of 3" | **Nuanced.** Network partitions (`P`) are unavoidable in distributed systems, so the real choice during a partition is **CP vs. AP** (and latency vs. consistency in PACELC). |

---

**Navigation:** [Previous: 8-Week Deep Mastery Plan](./02-8-week-deep-plan.md) | [Module Index](./README.md) | [Next: Subject-Wise Priority Guide](./04-subject-wise-priority-guide.md)
