# CS Fundamentals Learning Roadmap (`ROADMAP.md`)

> **Summary:** Visual dependency roadmap and role-based study tracks across all 11 CS Fundamentals subjects, with time estimates and links to detailed schedules in [`study-plans/`](./study-plans/README.md).

---

## Table of Contents

- [1. Visual Dependency Roadmap](#1-visual-dependency-roadmap)
- [2. Time-Based Study Tracks](#2-time-based-study-tracks)
  - [7-Day Crash Track](#7-day-crash-track)
  - [30-Day Balanced Track](#30-day-balanced-track)
  - [8-Week Deep Mastery Track](#8-week-deep-mastery-track)
- [3. Role-Based Tracks](#3-role-based-tracks)
  - [Backend & Full-Stack Engineer](#backend--full-stack-engineer)
  - [Systems & Infrastructure Engineer](#systems--infrastructure-engineer)
  - [ML & Data Engineer](#ml--data-engineer)
  - [Security & AppSec Engineer](#security--appsec-engineer)
- [4. Interview Prep Loop](#4-interview-prep-loop)

---

## 1. Visual Dependency Roadmap

```mermaid
flowchart TD
    COA["1. Computer Org & Architecture (Hardware & Memory)"] --> OS["2. Operating Systems (Processes, Memory, I/O)"]
    DSA["3. DSA Concepts (Complexity, Trees, Graphs)"] --> DBMS["4. DBMS (Indexing, ACID, Query Plans)"]
    DSA --> TOC["5. TOC & Compilers (Automata, Parsing, P vs NP)"]
    OS --> CN["6. Computer Networks (TCP/IP, HTTP, DNS)"]
    OS --> DBMS
    OOP["7. OOP (Abstraction, Polymorphism, Lifecycle)"] --> SE["8. Software Engineering (SDLC, Testing, CI/CD)"]
    CN --> SEC["9. Cyber Security (Crypto, Auth, OWASP)"]
    DBMS --> SD["10. System Design Fundamentals (Scaling, CAP, Caching)"]
    CN --> SD
    OS --> SD
    DSA --> ML["11. Machine Learning Core (Optimisation, Models, MLOps)"]

    SD --> IB["Cross-Subject Interview Bank & Mock Sets"]
    SEC --> IB
    ML --> IB
    SE --> IB
```

---

## 2. Time-Based Study Tracks

Detailed day-by-day checklists live in [`study-plans/README.md`](./study-plans/README.md).

### 7-Day Crash Track
- **Estimated Time:** ~2–3 hours/day (15–20 hours total)
- **Goal:** Refresh high-yield core concepts and 1-minute spoken answers before an upcoming interview.
- **Focus:**
  - **Day 1:** [`dbms/`](./dbms/README.md) — Normalisation (1NF–BCNF), ACID/MVCC, B+ Trees.
  - **Day 2:** [`operating-systems/`](./operating-systems/README.md) — Processes vs. threads, deadlocks, virtual memory & paging.
  - **Day 3:** [`computer-networks/`](./computer-networks/README.md) — TCP handshake/congestion, HTTP/1.1–3, DNS, TLS 1.3.
  - **Day 4:** [`oop/`](./oop/README.md) & [`dsa-concepts/`](./dsa-concepts/README.md) — Polymorphism, composition vs. inheritance, Big-O, trees/graphs.
  - **Day 5:** [`system-design-fundamentals/`](./system-design-fundamentals/README.md) — Load balancing, caching, sharding, CAP/PACELC.
  - **Day 6:** [`cyber-security/`](./cyber-security/README.md) — Hashing vs. encryption, OAuth 2.0/OIDC, OWASP Top 10:2025.
  - **Day 7:** [`interview-bank/README.md`](./interview-bank/README.md) & [`cheatsheets/README.md`](./cheatsheets/README.md) — Rapid-fire drills and mock Q&A.
- **Schedule Link:** [`study-plans/README.md`](./study-plans/README.md)

### 30-Day Balanced Track
- **Estimated Time:** ~1.5–2 hours/day (45–60 hours total)
- **Goal:** Solid conceptual mastery + worked numericals across the core interview subjects.
- **Focus:**
  - **Week 1:** [`dbms/`](./dbms/README.md) + [`oop/`](./oop/README.md)
  - **Week 2:** [`operating-systems/`](./operating-systems/README.md) + [`computer-organization-and-architecture/`](./computer-organization-and-architecture/README.md) (cache & virtual memory)
  - **Week 3:** [`computer-networks/`](./computer-networks/README.md) + [`cyber-security/`](./cyber-security/README.md)
  - **Week 4:** [`system-design-fundamentals/`](./system-design-fundamentals/README.md) + [`dsa-concepts/`](./dsa-concepts/README.md) + [`interview-bank/README.md`](./interview-bank/README.md)
- **Schedule Link:** [`study-plans/README.md`](./study-plans/README.md)

### 8-Week Deep Mastery Track
- **Estimated Time:** ~2 hours/day (100–115 hours total)
- **Goal:** Complete coverage of all 11 subjects, including numericals, compiler theory, ML core, and full interview banks.
- **Focus:**
  - **Weeks 1–2:** [`computer-organization-and-architecture/`](./computer-organization-and-architecture/README.md) & [`operating-systems/`](./operating-systems/README.md)
  - **Weeks 3–4:** [`dsa-concepts/`](./dsa-concepts/README.md) & [`dbms/`](./dbms/README.md)
  - **Weeks 5–6:** [`computer-networks/`](./computer-networks/README.md), [`cyber-security/`](./cyber-security/README.md), & [`oop/`](./oop/README.md)
  - **Week 7:** [`system-design-fundamentals/`](./system-design-fundamentals/README.md) & [`software-engineering/`](./software-engineering/README.md)
  - **Week 8:** [`theory-of-computation-and-compilers/`](./theory-of-computation-and-compilers/README.md), [`machine-learning-core/`](./machine-learning-core/README.md), & [`interview-bank/README.md`](./interview-bank/README.md)
- **Schedule Link:** [`study-plans/README.md`](./study-plans/README.md)

---

## 3. Role-Based Tracks

| Role | Primary Subjects (Must-Master) | Secondary Subjects | Estimated Time | Study Plan |
| :--- | :--- | :--- | :--- | :--- |
| **Backend & Full-Stack** | `dbms/`, `computer-networks/`, `system-design-fundamentals/`, `oop/` | `operating-systems/`, `cyber-security/`, `software-engineering/` | 35–45 hrs | [`study-plans/README.md`](./study-plans/README.md) |
| **Systems & Infrastructure** | `operating-systems/`, `computer-organization-and-architecture/`, `computer-networks/` | `dbms/` (storage/WAL), `system-design-fundamentals/`, `cyber-security/` | 40–50 hrs | [`study-plans/README.md`](./study-plans/README.md) |
| **ML & Data Engineer** | `machine-learning-core/`, `dsa-concepts/`, `dbms/` (SQL/distributed) | `system-design-fundamentals/`, `operating-systems/` (threads/memory) | 35–45 hrs | [`study-plans/README.md`](./study-plans/README.md) |
| **Security & AppSec** | `cyber-security/`, `computer-networks/`, `operating-systems/` (protection) | `dbms/` (SQLi/ACID), `software-engineering/` (SDLC/CI-CD) | 35–45 hrs | [`study-plans/README.md`](./study-plans/README.md) |

### Backend & Full-Stack Engineer
- **Core Path:** [`dbms/`](./dbms/README.md) (transactions, MVCC, indexing) $\rightarrow$ [`computer-networks/`](./computer-networks/README.md) (HTTP, TCP, DNS, TLS) $\rightarrow$ [`oop/`](./oop/README.md) $\rightarrow$ [`system-design-fundamentals/`](./system-design-fundamentals/README.md).
- **Recommended Sibling Tracks:** [`01-languages/sql/`](../01-languages/sql/), [`06-project-patterns/`](../06-project-patterns/), [`08-solid-design-patterns/`](../08-solid-design-patterns/).

### Systems & Infrastructure Engineer
- **Core Path:** [`computer-organization-and-architecture/`](./computer-organization-and-architecture/README.md) (cache, pipelining, DMA) $\rightarrow$ [`operating-systems/`](./operating-systems/README.md) (scheduling, deadlocks, virtual memory, containers) $\rightarrow$ [`computer-networks/`](./computer-networks/README.md) (L2–L4, routing, QUIC).
- **Recommended Sibling Tracks:** [`04-devops/linux/`](../04-devops/linux/), [`04-devops/docker/`](../04-devops/docker/), [`04-devops/nginx/`](../04-devops/nginx/).

### ML & Data Engineer
- **Core Path:** [`dsa-concepts/`](./dsa-concepts/README.md) (complexity, trees, graphs) $\rightarrow$ [`machine-learning-core/`](./machine-learning-core/README.md) (all 10 modules) $\rightarrow$ [`dbms/`](./dbms/README.md) (query processing, distributed/NoSQL) $\rightarrow$ [`system-design-fundamentals/`](./system-design-fundamentals/README.md).

### Security & AppSec Engineer
- **Core Path:** [`cyber-security/`](./cyber-security/README.md) (cryptography, IAM, OWASP Top 10:2025, defensive ops, governance) $\rightarrow$ [`computer-networks/`](./computer-networks/README.md) (TLS 1.3, PKI, firewalls) $\rightarrow$ [`operating-systems/`](./operating-systems/README.md) (protection & containers).

---

## 4. Interview Prep Loop

1. **Learn:** Read Sections 1–10 of a topic note.
2. **Verify:** Walk through Section 6 (Worked Example / Numerical) on paper.
3. **Compress:** Practice the **1-Minute Spoken Interview Answer** in Section 11 out loud.
4. **Test:** Answer Section 12 (`[Basic]` $\rightarrow$ `[Advanced]`) without peeking at `<details>`.
5. **Drill:** Use the subject's `interview-bank/` and cross-subject [`interview-bank/README.md`](./interview-bank/README.md) for timed mock rounds.
