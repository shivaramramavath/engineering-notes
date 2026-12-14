# 7-Day Interview Crash Plan

> **Summary:** Intensive 7-day (~4–5 hours/day, ~30–35 hours total) high-yield CS fundamentals crash plan linking directly to core notes across DBMS, OS, Computer Networks, OOP, System Design, Cyber Security, and DSA Concepts.

---

## Who This Plan Is For

- Your interview is **5–7 days away** and you already have basic programming familiarity.
- You need maximum interview return per hour (`[editorial judgement]` core topics only—skipping deep electives unless your role requires them; see [Subject-Wise Priority Guide](./04-subject-wise-priority-guide.md)).

### Daily Rhythm (4.5 Hours/Day)

| Block | Duration | Activity |
| :--- | :--- | :--- |
| **Block 1** | 1.5 hrs | Read core concept notes + study Mermaid/ASCII diagrams |
| **Block 2** | 1.5 hrs | Read second subject's core notes + work 2–3 numericals by hand |
| **Block 3** | 1.0 hr | Active recall: answer `<details>` interview questions aloud before expanding |
| **Block 4** | 0.5 hr | Review subject cheatsheets + log weak spots for Day 7 |

---

## 7-Day Schedule

### Day 1 — DBMS Core: SQL, Normalisation, Transactions & Indexing (~4.5 hrs)

- **Subject Hub:** [DBMS](../dbms/README.md)
- **Core Reading (3.0 hrs):**
  - Keys & Joins: [Keys in Depth](../dbms/01-er-and-relational-model/03-keys-in-depth.md), [Joins Explained](../dbms/02-sql-essentials/01-joins-explained.md), [DELETE vs TRUNCATE vs DROP](../dbms/02-sql-essentials/06-delete-vs-truncate-vs-drop.md), [NULLs and Three-Valued Logic](../dbms/02-sql-essentials/07-nulls-and-three-valued-logic.md)
  - Normalisation: [1NF, 2NF, 3NF, BCNF](../dbms/03-normalisation/03-1nf-2nf-3nf-bcnf.md), [Denormalisation](../dbms/03-normalisation/07-denormalisation-and-when-to-use.md)
  - Transactions: [ACID in Depth](../dbms/04-transactions-and-concurrency/00-acid-in-depth.md), [MVCC and Snapshot Isolation](../dbms/04-transactions-and-concurrency/06-mvcc-and-snapshot-isolation.md), [Isolation Levels & Anomalies](../dbms/04-transactions-and-concurrency/07-isolation-levels-and-anomalies.md)
  - Indexing: [B-Tree & B+ Tree](../dbms/06-storage-and-indexing/03-b-tree-and-b-plus-tree.md), [Covering & Composite Indexes](../dbms/06-storage-and-indexing/06-covering-and-composite-indexes.md), [When Indexes Hurt](../dbms/06-storage-and-indexing/07-when-indexes-hurt.md)
- **Active Recall & Cheatsheet (1.5 hrs):**
  - Drill 15–20 questions from [DBMS Interview Bank](../dbms/09-interview-bank/README.md)
  - Skim [DBMS Cheatsheets](../dbms/10-cheatsheets/README.md)
- **Day 1 Checkpoint:** Can you explain dirty read vs. phantom read vs. write skew, and why B+ trees beat hash indexes for range queries?

---

### Day 2 — Operating Systems: Processes, Threads, Sync, Deadlocks & Memory (~4.5 hrs)

- **Subject Hub:** [Operating Systems](../operating-systems/README.md)
- **Core Reading (3.0 hrs):**
  - Processes & Threads: [Kernel vs User Mode & System Calls](../operating-systems/00-foundations/02-kernel-vs-user-mode-and-system-calls.md), [Process States & Context Switch](../operating-systems/01-processes/01-process-states-and-context-switch.md), [fork, exec, wait](../operating-systems/01-processes/02-fork-exec-wait.md), [Threads vs Processes](../operating-systems/02-threads/00-threads-vs-processes.md)
  - Scheduling & Sync: [Scheduling Criteria](../operating-systems/03-cpu-scheduling/00-scheduling-criteria.md), [Round Robin & Priority](../operating-systems/03-cpu-scheduling/02-round-robin-and-priority.md), [Mutex, Spinlock, Semaphore](../operating-systems/04-synchronisation/02-mutex-spinlock-semaphore.md), [Monitors & Condition Variables](../operating-systems/04-synchronisation/03-monitors-and-condition-variables.md)
  - Deadlocks & Virtual Memory: [Four Conditions & RAG](../operating-systems/05-deadlocks/00-four-conditions-and-resource-allocation-graph.md), [Paging & Page Tables](../operating-systems/06-memory-management/02-paging-and-page-tables.md), [TLB & Effective Access Time](../operating-systems/06-memory-management/04-tlb-and-effective-access-time.md), [Virtual Memory & Demand Paging](../operating-systems/06-memory-management/06-virtual-memory-and-demand-paging.md), [Page Replacement](../operating-systems/06-memory-management/07-page-replacement.md)
- **Active Recall & Cheatsheet (1.5 hrs):**
  - Drill 15–20 questions from [OS Interview Bank](../operating-systems/11-interview-bank/README.md)
  - Skim [OS Cheatsheets](../operating-systems/12-cheatsheets/README.md)
- **Day 2 Checkpoint:** Can you compute EAT given TLB hit ratio, and explain mutex vs. binary semaphore + priority inversion?

---

### Day 3 — Computer Networks: OSI/TCP-IP, Subnetting, TCP/UDP, HTTP & DNS (~4.5 hrs)

- **Subject Hub:** [Computer Networks](../computer-networks/README.md)
- **Core Reading (3.0 hrs):**
  - Architecture & Addressing: [OSI vs TCP/IP](../computer-networks/00-foundations/02-osi-vs-tcp-ip.md), [Delays, Throughput & Bandwidth](../computer-networks/00-foundations/05-delays-throughput-and-bandwidth.md), [IPv4 Addressing & CIDR](../computer-networks/02-network-layer/00-ipv4-addressing-and-cidr.md), [NAT & Private Addresses](../computer-networks/02-network-layer/02-nat-and-private-addresses.md)
  - Transport Layer: [TCP Handshake & Teardown](../computer-networks/03-transport-layer/03-tcp-handshake-and-teardown.md), [TCP Reliability & Flow Control](../computer-networks/03-transport-layer/04-tcp-reliability-and-flow-control.md), [TCP Congestion Control](../computer-networks/03-transport-layer/05-tcp-congestion-control.md), [TCP States & TIME_WAIT](../computer-networks/03-transport-layer/06-tcp-states-and-time-wait.md), [TCP vs UDP](../computer-networks/03-transport-layer/07-tcp-vs-udp.md)
  - Application Layer: [HTTP Methods, Status, Cookies, Caching](../computer-networks/04-application-layer/01-http-methods-status-codes-headers-cookies-caching.md), [HTTPS & TLS Handshake](../computer-networks/04-application-layer/02-https-and-tls-handshake.md), [DNS in Depth](../computer-networks/04-application-layer/03-dns-in-depth.md)
- **Active Recall & Cheatsheet (1.5 hrs):**
  - Drill 15–20 questions from [CN Interview Bank](../computer-networks/08-interview-bank/README.md)
  - Skim [CN Cheatsheets](../computer-networks/09-cheatsheets/README.md)
- **Day 3 Checkpoint:** Walk through "What happens when you type a URL in the browser?" end-to-end (DNS -> TCP -> TLS -> HTTP -> CDN/LB).

---

### Day 4 — OOP & DSA Concepts (~4.5 hrs)

- **Subject Hubs:** [OOP](../oop/README.md) | [DSA Concepts](../dsa-concepts/README.md)
- **OOP Core (2.0 hrs):**
  - [Encapsulation, Abstraction, Inheritance, Polymorphism](../oop/02-encapsulation-abstraction-inheritance-polymorphism.md)
  - [Abstract Class vs Interface](../oop/03-abstract-class-vs-interface.md)
  - [Method Overloading vs Overriding](../oop/05-method-overloading-vs-overriding.md)
  - [Composition vs Inheritance](../oop/07-composition-vs-inheritance.md)
  - [Equality and Hashing Concept](../oop/12-equality-and-hashing-concept.md)
  - Drill [OOP Interview Bank](../oop/15-interview-bank/README.md) & skim [OOP Cheatsheets](../oop/16-cheatsheets/README.md)
- **DSA Concepts Core (2.5 hrs):**
  - [Complexity Analysis](../dsa-concepts/00-complexity-analysis.md)
  - [Arrays, Strings, Linked Lists](../dsa-concepts/01-arrays-strings-linked-lists.md)
  - [Stacks, Queues, Hashing](../dsa-concepts/02-stacks-queues-hashing.md)
  - [Trees and Heaps](../dsa-concepts/03-trees-and-heaps.md)
  - [Graphs and Traversals](../dsa-concepts/04-graphs-and-traversals.md)
  - [Sorting and Searching](../dsa-concepts/05-sorting-and-searching.md)
  - [Recursion, DP, Greedy, Backtracking](../dsa-concepts/06-recursion-dp-greedy-backtracking.md)
  - Drill [DSA Concepts Interview Bank](../dsa-concepts/07-interview-bank/00-dsa-concepts-interview-bank.md)
- **Day 4 Checkpoint:** Can you explain dynamic dispatch, hash contract (`equals` + `hashCode`), and BFS vs. DFS trade-offs in under 60 seconds each?

---

### Day 5 — System Design Fundamentals (~4.5 hrs)

- **Subject Hub:** [System Design Fundamentals](../system-design-fundamentals/README.md)
- **Core Reading (3.0 hrs):**
  - [Scalability Basics](../system-design-fundamentals/00-scalability-basics.md)
  - [Load Balancing](../system-design-fundamentals/01-load-balancing.md)
  - [Caching](../system-design-fundamentals/02-caching.md)
  - [Databases at Scale](../system-design-fundamentals/03-databases-at-scale.md)
  - [CAP and Consistency](../system-design-fundamentals/04-cap-and-consistency.md)
  - [Message Queues](../system-design-fundamentals/05-message-queues.md)
  - [API Design Basics](../system-design-fundamentals/06-api-design-basics.md)
  - [Rate Limiting](../system-design-fundamentals/07-rate-limiting.md)
  - [Back-of-the-Envelope Estimation](../system-design-fundamentals/08-back-of-the-envelope-estimation.md)
- **Practice & Recall (1.5 hrs):**
  - Outline 2–3 designs using [Common Design Questions Outlines](../system-design-fundamentals/10-common-design-questions-outlines.md)
  - Drill [System Design Interview Bank](../system-design-fundamentals/11-interview-bank/00-system-design-interview-bank.md)
- **Day 5 Checkpoint:** Can you estimate QPS/storage for a URL shortener and justify cache-aside + consistent hashing?

---

### Day 6 — Cyber Security + Software Engineering Essentials (~4.5 hrs)

- **Subject Hubs:** [Cyber Security](../cyber-security/README.md) | [Software Engineering](../software-engineering/README.md)
- **Cyber Security (3.0 hrs, defensive/educational framing):**
  - Crypto: [Symmetric Encryption & Modes](../cyber-security/01-cryptography/00-symmetric-encryption-and-modes.md), [Asymmetric Encryption (RSA & ECC)](../cyber-security/01-cryptography/01-asymmetric-encryption-rsa-and-ecc.md), [Hashing & Integrity](../cyber-security/01-cryptography/03-hashing-and-integrity.md), [Password Storage](../cyber-security/01-cryptography/07-password-storage.md)
  - Web & Auth: [OWASP Top 10 Overview](../cyber-security/03-web-security/00-owasp-top-10-overview.md), [SQL Injection](../cyber-security/03-web-security/01-sql-injection.md), [XSS](../cyber-security/03-web-security/02-xss.md), [CSRF](../cyber-security/03-web-security/03-csrf.md), [Broken Access Control & IDOR](../cyber-security/03-web-security/05-broken-access-control-and-idor.md)
  - Drill [Cyber Security Interview Bank](../cyber-security/10-interview-bank/00-cyber-security-interview-bank.md)
- **Software Engineering (1.5 hrs):**
  - [Software Testing Levels & Techniques](../software-engineering/04-software-testing-levels-and-techniques.md)
  - [Version Control Concepts](../software-engineering/05-version-control-concepts.md)
  - [CI/CD Concepts](../software-engineering/06-ci-cd-concepts.md)
  - [Code Quality & Reviews](../software-engineering/08-code-quality-and-reviews.md)
- **Day 6 Checkpoint:** Can you explain parameterised queries (SQLi prevention), CSP/output encoding (XSS prevention), and Argon2id/bcrypt for password hashing?

---

### Day 7 — Cross-Subject Mock Sets, Rapid-Fire & Final Polish (~4.5 hrs)

- **Cross-Subject Hubs:** [Interview Bank](../interview-bank/README.md) | [Cheatsheets](../cheatsheets/README.md)
- **Schedule:**
  1. **Hour 1–2:** Run through cross-subject rapid-fire & mock interview sets in [Interview Bank](../interview-bank/README.md) (speak every answer aloud, time yourself to 60–90 seconds per answer).
  2. **Hour 3:** Re-read your Day 1–6 weak-spot notes and re-solve any numericals you missed (EAT, subnetting, FD closure, QPS estimation).
  3. **Hour 4:** Review [Cheatsheets](../cheatsheets/README.md) and bookmark [Last-Day Revision Checklist](./03-last-day-revision-checklist.md) for the morning of your interview.

---

**Navigation:** [Previous: Study Plans Index](./README.md) | [Module Index](./README.md) | [Next: 30-Day Balanced Plan](./01-30-day-plan.md)
