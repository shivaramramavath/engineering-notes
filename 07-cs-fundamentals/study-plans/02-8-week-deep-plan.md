# 8-Week Deep Mastery Plan

> **Summary:** Comprehensive 8-week (56-day, ~1.5–2 hours/day, ~84–112 hours total) CS fundamentals mastery plan covering full theory, worked numericals, interview banks, and practical cross-links to `01-languages/`, `08-solid-design-patterns/`, and `06-project-patterns/`.

---

## Who This Plan Is For

- You have **2 months** to build deep, durable mastery—not just memorised definitions.
- You want to **derive** numericals by hand (scheduling, EAT, subnetting, FD closures, B+ tree height, Amdahl's law, confusion matrices) and connect CS theory directly to SQL, OOP/SOLID, and production backend patterns.

### Weekly Structure (~1.5–2 hrs/day, 7 days/week)

- **Days 1–5 of each week:** Deep concept reading + worked numericals (write out calculations on paper).
- **Day 6 of each week:** Cross-link lab (apply the week's theory in `01-languages/`, `08-solid-design-patterns/`, or `06-project-patterns/`).
- **Day 7 of each week:** Subject interview bank drill + cheatsheet synthesis + rest/review.

---

## 8-Week Roadmap

```mermaid
flowchart TD
    W1["Week 1: DBMS Theory & SQL"] --> W2["Week 2: DBMS Internals & OS Core"]
    W2 --> W3["Week 3: OS Memory, Storage & Linux"]
    W3 --> W4["Week 4: Computer Networks & Protocols"]
    W4 --> W5["Week 5: OOP, SOLID & DSA Concepts"]
    W5 --> W6["Week 6: System Design & Project Patterns"]
    W6 --> W7["Week 7: Cyber Security & COA"]
    W7 --> W8["Week 8: ML Core, SE, TOC & Full Mocks"]
```

---

## Week 1 — DBMS: Foundations, SQL & Normalisation

- **CS Fundamentals:** [DBMS](../dbms/README.md)
  - Days 1–2: [00-foundations](../dbms/00-foundations/README.md), [01-er-and-relational-model](../dbms/01-er-and-relational-model/README.md) (ER-to-relational mapping, keys, relational algebra)
  - Days 3–4: [02-sql-essentials](../dbms/02-sql-essentials/README.md) (joins, correlated subqueries, 3-valued logic, classic SQL problems)
  - Day 5: [03-normalisation](../dbms/03-normalisation/README.md) (FD closure, Armstrong's axioms, candidate keys, 1NF–BCNF, lossless join, minimal cover)
- **Day 6 Cross-Link Practice:** Practice writing joins, window functions, and schema design in [01-languages/sql](../../01-languages/sql/README.md).
- **Day 7 Recall:** Drill 25 questions from [DBMS Interview Bank](../dbms/09-interview-bank/README.md).

---

## Week 2 — DBMS Internals & Operating Systems Core

- **CS Fundamentals:** [DBMS](../dbms/README.md) + [Operating Systems](../operating-systems/README.md)
  - Days 1–2: [04-transactions-and-concurrency](../dbms/04-transactions-and-concurrency/README.md) (ACID, serialisability, 2PL, MVCC, isolation levels), [05-recovery](../dbms/05-recovery/README.md) (WAL, ARIES overview)
  - Day 3: [06-storage-and-indexing](../dbms/06-storage-and-indexing/README.md) (B+ tree height numericals, covering indexes), [07-query-processing](../dbms/07-query-processing/README.md), [08-distributed-and-nosql](../dbms/08-distributed-and-nosql/README.md)
  - Days 4–5: [OS 00-foundations](../operating-systems/00-foundations/README.md), [01-processes](../operating-systems/01-processes/README.md), [02-threads](../operating-systems/02-threads/README.md), [03-cpu-scheduling](../operating-systems/03-cpu-scheduling/README.md) (Gantt chart numericals)
- **Day 6 Cross-Link Practice:** Connect DB transactions & locking to [Data Access Patterns](../../06-project-patterns/data-access/README.md) and [Consistency & Concurrency](../../06-project-patterns/consistency-and-concurrency/README.md).
- **Day 7 Recall:** Review [DBMS Cheatsheets](../dbms/10-cheatsheets/README.md) + drill 15 OS process/scheduling questions from [OS Interview Bank](../operating-systems/11-interview-bank/README.md).

---

## Week 3 — OS Synchronisation, Deadlocks, Memory & Linux

- **CS Fundamentals:** [Operating Systems](../operating-systems/README.md)
  - Days 1–2: [04-synchronisation](../operating-systems/04-synchronisation/README.md) (mutex, semaphore, monitors, classical problems, priority inversion), [05-deadlocks](../operating-systems/05-deadlocks/README.md) (Banker's algorithm numericals)
  - Days 3–4: [06-memory-management](../operating-systems/06-memory-management/README.md) (paging, multi-level page tables, TLB/EAT numericals, FIFO/LRU/Optimal page replacement, Belady's anomaly, thrashing, CoW)
  - Day 5: [07-storage-and-file-systems](../operating-systems/07-storage-and-file-systems/README.md) (disk scheduling numericals, inodes), [08-protection-and-security](../operating-systems/08-protection-and-security/README.md), [09-virtualisation-and-containers](../operating-systems/09-virtualisation-and-containers/README.md), [10-linux-in-practice](../operating-systems/10-linux-in-practice/README.md)
- **Day 6 Cross-Link Practice:** Trace concurrency primitives in [01-languages/java](../../01-languages/java/README.md) or [01-languages/javascript](../../01-languages/javascript/README.md) (event loop vs. OS threads).
- **Day 7 Recall:** Drill 30 questions from [OS Interview Bank](../operating-systems/11-interview-bank/README.md) and review [OS Cheatsheets](../operating-systems/12-cheatsheets/README.md).

---

## Week 4 — Computer Networks: Full Stack & Numericals

- **CS Fundamentals:** [Computer Networks](../computer-networks/README.md)
  - Day 1: [00-foundations](../computer-networks/00-foundations/README.md) (OSI vs. TCP/IP, encapsulation, delays/throughput numericals)
  - Day 2: [01-physical-and-data-link](../computer-networks/01-physical-and-data-link/README.md) (CRC, Hamming code, ARQ/sliding window, ARP, VLAN/STP)
  - Day 3: [02-network-layer](../computer-networks/02-network-layer/README.md) (CIDR, subnetting/VLSM numericals, NAT, routing algorithms, BGP/OSPF, IPv6, DHCP)
  - Day 4: [03-transport-layer](../computer-networks/03-transport-layer/README.md) (TCP handshake/teardown, flow vs. congestion control, TIME_WAIT, QUIC)
  - Day 5: [04-application-layer](../computer-networks/04-application-layer/README.md) (HTTP/1.1–3, TLS handshake, DNS, WebSockets/SSE, CDN/LB), [05-network-security](../computer-networks/05-network-security/README.md), [06-modern-networking](../computer-networks/06-modern-networking/README.md)
- **Day 6 Cross-Link Practice:** Walk through [07-scenarios](../computer-networks/07-scenarios/README.md) and connect HTTP/API mechanics to [API Patterns](../../06-project-patterns/api-patterns/README.md).
- **Day 7 Recall:** Drill [CN Interview Bank](../computer-networks/08-interview-bank/README.md) + [CN Cheatsheets](../computer-networks/09-cheatsheets/README.md).

---

## Week 5 — OOP, SOLID Design Patterns & DSA Concepts

- **CS Fundamentals:** [OOP](../oop/README.md) + [DSA Concepts](../dsa-concepts/README.md)
  - Days 1–2: All 15 topic notes in [OOP](../oop/README.md) (`00`–`14`, including composition vs. inheritance, object lifecycle, generics, immutability, equality/hashing, language gotchas)
  - Days 3–5: All 7 topic notes in [DSA Concepts](../dsa-concepts/README.md) (`00`–`06`: complexity analysis, arrays/lists, stacks/queues/hashing, trees/heaps, graphs, sorting/searching, DP/greedy/backtracking)
- **Day 6 Cross-Link Practice:** Study SOLID principles & GoF patterns in [08-solid-design-patterns](../../08-solid-design-patterns/README.md) and language idioms in [01-languages/python cheatsheets](../../01-languages/python/28-cheatsheets/README.md) or [01-languages/java](../../01-languages/java/README.md).
- **Day 7 Recall:** Drill [OOP Interview Bank](../oop/15-interview-bank/README.md) + [DSA Concepts Interview Bank](../dsa-concepts/07-interview-bank/00-dsa-concepts-interview-bank.md).

---

## Week 6 — System Design Fundamentals & Production Patterns

- **CS Fundamentals:** [System Design Fundamentals](../system-design-fundamentals/README.md)
  - Days 1–2: [00-scalability](../system-design-fundamentals/00-scalability-basics.md), [01-load-balancing](../system-design-fundamentals/01-load-balancing.md), [02-caching](../system-design-fundamentals/02-caching.md), [03-databases-at-scale](../system-design-fundamentals/03-databases-at-scale.md)
  - Days 3–4: [04-cap-and-consistency](../system-design-fundamentals/04-cap-and-consistency.md), [05-message-queues](../system-design-fundamentals/05-message-queues.md), [06-api-design](../system-design-fundamentals/06-api-design-basics.md), [07-rate-limiting](../system-design-fundamentals/07-rate-limiting.md)
  - Day 5: [08-back-of-the-envelope-estimation](../system-design-fundamentals/08-back-of-the-envelope-estimation.md), [09-reliability-and-observability](../system-design-fundamentals/09-reliability-and-observability.md), [10-common-design-questions-outlines](../system-design-fundamentals/10-common-design-questions-outlines.md)
- **Day 6 Cross-Link Practice:** Connect caching, queues, idempotency, and anti-patterns to [06-project-patterns](../../06-project-patterns/README.md) ([Async & Caching](../../06-project-patterns/async-and-caching/README.md), [Anti-Patterns & Decisions](../../06-project-patterns/anti-patterns-and-decisions/README.md)).
- **Day 7 Recall:** Drill [System Design Interview Bank](../system-design-fundamentals/11-interview-bank/00-system-design-interview-bank.md).

---

## Week 7 — Cyber Security & Computer Organisation and Architecture

- **CS Fundamentals:** [Cyber Security](../cyber-security/README.md) + [COA](../computer-organization-and-architecture/README.md)
  - Days 1–2: [Security 00-foundations](../cyber-security/00-foundations/README.md), [01-cryptography](../cyber-security/01-cryptography/README.md), [02-identity-and-access](../cyber-security/02-identity-and-access/README.md), [03-web-security](../cyber-security/03-web-security/README.md) (defensive/educational framing)
  - Day 3: [04-network-security](../cyber-security/04-network-security/README.md), [06-appsec-sdlc](../cyber-security/06-application-security-and-sdlc/README.md), [07-cloud-security](../cyber-security/07-cloud-and-infrastructure-security/README.md), [08-defensive-ops](../cyber-security/08-defensive-operations/README.md), [09-governance-and-law](../cyber-security/09-governance-and-law/README.md)
  - Days 4–5: All 12 notes in [COA](../computer-organization-and-architecture/README.md) (`00`–`11`: number representation, pipelining hazards, cache mapping numericals, virtual memory hardware link, DMA, Amdahl's law numericals)
- **Day 6 Cross-Link Practice:** Map IAM, tokens, and session hardening to [06-project-patterns/auth](../../06-project-patterns/auth/README.md).
- **Day 7 Recall:** Drill [Security Interview Bank](../cyber-security/10-interview-bank/00-cyber-security-interview-bank.md) + [COA Interview Bank](../computer-organization-and-architecture/12-interview-bank/README.md).

---

## Week 8 — ML Core, Software Engineering, TOC/Compilers & Full Mock Interviews

- **CS Fundamentals:** [ML Core](../machine-learning-core/README.md) + [SE](../software-engineering/README.md) + [TOC & Compilers](../theory-of-computation-and-compilers/README.md)
  - Days 1–2: [ML Core](../machine-learning-core/README.md) (`00`–`09`: foundations, feature engineering, supervised/unsupervised, evaluation metrics numericals, optimisation, DL/LLM basics, MLOps)
  - Day 3: [Software Engineering](../software-engineering/README.md) (`00`–`09`: SDLC, Agile, UML, testing, Git, CI/CD, estimation, code reviews, tech debt)
  - Day 4: [TOC & Compilers](../theory-of-computation-and-compilers/README.md) (`00`–`09`: FA/regex, CFG/PDA, Turing machines, P vs. NP, compiler phases, parsing, IR/optimisation)
  - Days 5–6: Full-length timed mock interviews using [Cross-Subject Interview Bank](../interview-bank/README.md) (Top 100 `[editorial judgement]`, Rapid-Fire, Scenarios, Behavioural/Answer Frameworks)
  - Day 7: Final review via [Cross-Subject Cheatsheets](../cheatsheets/README.md) & [Last-Day Revision Checklist](./03-last-day-revision-checklist.md).

---

**Navigation:** [Previous: 30-Day Balanced Plan](./01-30-day-plan.md) | [Module Index](./README.md) | [Next: Last-Day Revision Checklist](./03-last-day-revision-checklist.md)
