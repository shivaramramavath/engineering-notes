# Software Engineering Master Cheatsheet

> **Summary:** Rapid-review reference for SDLC models, Agile/Kanban, Requirements, UML, Testing, Git, CI/CD, Estimation formulas, Code Quality, and Maintenance.

---

## 1. SDLC Models at a Glance
| Model | Core Driver | Best When | Key Risk |
| :--- | :--- | :--- | :--- |
| **Waterfall** | Sequential phase gates | Stable, fixed requirements | Late defect discovery |
| **V-Model** | Early test planning + traceability | Safety-critical / regulated | Rigid against change |
| **Incremental** | Staged usable slices | Multi-release platforms | Architecture drift |
| **Spiral** | **Risk analysis** + prototyping | High-risk / R&D systems | Heavy governance overhead |
| **Agile** | Short iterations + feedback | Evolving / uncertain products | Harder fixed-date forecasting |

---

## 2. Agile, Scrum & Kanban
- **Scrum:** 3 roles (**PO**, **Scrum Master**, **Developers**); 3 artifacts (**Product Backlog** -> Product Goal, **Sprint Backlog** -> Sprint Goal, **Increment** -> Definition of Done); 5 events (Sprint, Planning, Daily Scrum 15m, Review, Retrospective).
- **Kanban:** Visualize work + **WIP Limits** + Manage Flow.
- **Little's Law:** $\text{Avg Cycle Time} = \frac{\text{Avg WIP}}{\text{Throughput}}$

---

## 3. Requirements & UML
- **FR** = *What* system does; **NFR** = *How well* (latency, availability, security, maintainability).
- **User Story:** `As a <role>, I want <goal>, so that <value>` (**INVEST**: Independent, Negotiable, Valuable, Estimable, Small, Testable).
- **UML Structural:** Class (`*--` Composition = owns lifecycle, `o--` Aggregation = independent), Component, Deployment.
- **UML Behavioral:** Sequence (time-ordered messages), State (entity lifecycle transitions), Activity, Use Case.
- **Design Mantra:** **High Cohesion** (single focused responsibility) + **Low Coupling** (depend on stable interfaces).

---

## 4. Testing Pyramid & Coverage
```text
        /  E2E / UAT  \        (Few, slow, critical user journeys)
       /  Integration  \       (Moderate, real DB/API contracts)
      /   Unit Tests    \      (Many, fast, isolated via Stub/Mock/Fake)
```
- **Black-Box:** Equivalence Partitioning (1 per class) + Boundary Value Analysis (`min-1, min, min+1, max-1, max, max+1`).
- **White-Box Strength:** $\text{Statement} < \text{Branch (Decision)} < \text{Condition} < \text{MC/DC}$.

---

## 5. Git & CI/CD Quick Reference
| Command / Strategy | Behavior | Safe on Shared `main`? |
| :--- | :--- | :--- |
| `git merge` | 3-way merge via LCA; creates 2-parent merge commit | Yes |
| `git rebase` | Replays commits with **new SHA hashes** (linear) | **No** (local feature branches only) |
| `git revert <sha>` | Creates new inverse commit | Yes |
| `git reset --hard` | Moves branch pointer back + discards working tree | **No** (local only) |
| `git bisect` | Binary search for breaking commit in $O(\log N)$ | Read-only / local |

- **CI:** Frequent merges to `main` + automated build/test on every push.
- **Continuous Delivery:** Always deployable; manual approval click to prod.
- **Continuous Deployment:** Every passing build auto-deploys to prod.
- **Rollout Strategies:** Rolling Update (low cost, mixed versions) | Blue-Green (2x infra, instant LB rollback) | Canary (1% -> 10% -> 100%, lowest blast radius).
- **DORA Metrics:** Deployment Frequency, Lead Time for Changes, Change Failure Rate, MTTR.

---

## 6. Key Formulas (Estimation & Quality)
- **PERT Expected Time:** $E = \frac{O + 4M + P}{6}$
- **PERT Std Dev & Variance:** $\sigma = \frac{P - O}{6}$, $\quad \sigma_{\text{total}} = \sqrt{\sum \sigma_i^2}$
- **Critical Path Method (CPM):** Longest path in DAG; $\text{Slack} = LS - ES = LF - EF$ (`0` on critical path).
- **COCOMO (Basic):** $\text{Effort} = a(\text{KLOC})^b$ PM, $\quad \text{TDEV} = c(\text{Effort})^d$ months.
- **Brooks's Law Channels:** $\frac{n(n-1)}{2}$ communication paths.
- **Cyclomatic Complexity:** $M = E - N + 2P = 1 + \text{decision points}$ (aim for $M \le 10$).

---

## 7. Maintenance & Tech Debt
- **4 Maintenance Types:** Corrective (bugs), Adaptive (OS/API/deps), Perfective (features/perf), Preventive (refactor/tests).
- **Fowler's Debt Quadrant:** Prudent vs. Reckless $\times$ Deliberate vs. Inadvertent.
- **Prioritize Paydown:** Target **Hotspots** ($\text{Churn} \times \text{Complexity}$); use **Strangler Fig** instead of big-bang rewrites.

---
**Navigation:** [Module Index](../README.md) | [Interview Bank](../10-interview-bank/README.md)
