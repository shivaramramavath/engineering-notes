# Agile, Scrum, and Kanban

> **Summary:** Agile is a value system for adaptive software delivery, while Scrum (timeboxed sprints and roles) and Kanban (continuous flow and WIP limits) are the two primary frameworks used to execute it.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Beginner |
| **Prerequisites** | [00 — SDLC Models](./00-sdlc-models.md) |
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
**Agile** is an umbrella philosophy defined by the 2001 *Manifesto for Agile Software Development* (4 values, 12 principles) emphasizing individuals, working software, customer collaboration, and responding to change.
- **Scrum** is a structured Agile framework built around fixed-length **Sprints** (1–4 weeks), defined accountabilities (**Product Owner, Scrum Master, Developers**), and five events.
- **Kanban** is a lean **pull-based flow** method that visualizes work on a board, enforces **Work-In-Progress (WIP) limits**, and optimizes **cycle time** without mandatory fixed iterations.

## 2. Why It Exists
Traditional plan-driven processes fail when market needs shift faster than multi-month release cycles. Agile, Scrum, and Kanban exist to:
1. **Shrink feedback loops:** Put working software in front of stakeholders every few days or weeks.
2. **Prevent multitasking overload:** Limit concurrent work so items actually finish instead of stalling at 90% done.
3. **Empower cross-functional teams:** Reduce handoff delays between product, dev, and QA.

## 3. Intuition & Analogy
- **Scrum** is like a **sports season with weekly matches**: every 2 weeks (a Sprint), the team commits to a game plan, plays the match, reviews the film (Sprint Review & Retrospective), and adjusts for the next match.
- **Kanban** is like a **busy restaurant kitchen ticket rail**: orders enter continuously, each station (prep, grill, plating) has a maximum number of plates it can hold at once (**WIP limit**), and a cook only pulls the next ticket when a slot opens—preventing burnt food and bottlenecks.

## 4. How It Works
```mermaid
flowchart LR
    PB["Product Backlog"] --> SP["Sprint Planning"]
    SP --> SB["Sprint Backlog"]
    SB --> S["Sprint (1-4 Weeks) + Daily Scrum"]
    S --> INC["Potentially Shippable Increment"]
    INC --> SR["Sprint Review (Inspect Product)"]
    INC --> RET["Sprint Retrospective (Inspect Process)"]
    RET --> PB
```

### Scrum Mechanics
1. **Roles (Accountabilities):**
   - **Product Owner (PO):** Maximizes product value; owns and orders the Product Backlog.
   - **Scrum Master (SM):** Coaches the team on Scrum, removes organizational impediments (not a traditional boss).
   - **Developers:** Cross-functional builders responsible for quality and creating the increment.
2. **Artifacts & Commitments:**
   - **Product Backlog** (commitment: *Product Goal*)
   - **Sprint Backlog** (commitment: *Sprint Goal*)
   - **Increment** (commitment: *Definition of Done*)
3. **Events:** Sprint (container), Sprint Planning, Daily Scrum (15 min), Sprint Review, Sprint Retrospective.

### Kanban Mechanics
```text
| Backlog | Ready (WIP: 3) | In Progress (WIP: 2) | Code Review (WIP: 2) | Done |
|---------|----------------|----------------------|----------------------|------|
| T-104   | T-101          | T-99                 | T-97                 | T-95 |
| T-105   | T-102          | T-100  [FULL]        | T-98  [FULL]         | T-96 |
```
1. **Visualize workflow** across columns.
2. **Limit WIP** per column so bottlenecks become immediately visible (if *Code Review* is full, devs help review instead of starting new tickets).
3. **Manage flow** using **Lead Time** (request to done) and **Cycle Time** (work started to done).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Velocity** | Average story points completed per Sprint by a Scrum team; used for forecasting, never cross-team comparison. |
| **Story Point** | Relative unitless estimate of effort, complexity, and uncertainty (often Fibonacci: 1, 2, 3, 5, 8, 13). |
| **Definition of Done (DoD)** | Shared quality checklist (tests pass, reviewed, documented, deployable) every increment must meet. |
| **WIP Limit** | Maximum number of work items allowed in a Kanban column simultaneously. |
| **Cycle Time** | Elapsed time from when work actively begins on an item until it reaches Done. |
| **Lead Time** | Elapsed time from when an item is requested/added to the backlog until it reaches Done. |
| **Little's Law** | Flow law: $\text{Average Cycle Time} = \frac{\text{Average WIP}}{\text{Throughput}}$. |

## 6. Worked Example / Numerical
**Scenario: Little's Law & WIP Limits in Kanban**
A platform team has **8 items in progress (WIP = 8)** and completes **4 items per week (Throughput = 4 items/week)**.
1. **Current Average Cycle Time:**
   $$\text{Cycle Time} = \frac{\text{WIP}}{\text{Throughput}} = \frac{8}{4} = 2\text{ weeks}$$
2. **Effect of halving WIP to 4** (assuming throughput stays 4 items/week because developers stop context-switching):
   $$\text{New Cycle Time} = \frac{4}{4} = 1\text{ week}$$
   By capping WIP, the team cuts delivery latency in half without working longer hours.

**Scenario: Scrum Velocity Forecasting**
A team's last 4 sprints completed **24, 28, 22, and 26** story points.
- Average velocity = $(24 + 28 + 22 + 26) / 4 = 25\text{ points/sprint}$.
- Remaining prioritized backlog = **125 points**.
- Forecasted sprints remaining = $125 / 25 = 5\text{ sprints}$ (10 weeks for 2-week sprints).

## 7. Advantages, Disadvantages & Trade-Offs
- **Scrum Advantages:** Predictable cadence, built-in reflection (Retrospective), clear product ownership.
- **Scrum Disadvantages:** Mid-sprint priority changes disrupt the Sprint Goal; ceremony overhead for pure support/ops teams.
- **Kanban Advantages:** Handles urgent interrupts gracefully, zero iteration-boundary overhead, exposes bottlenecks immediately via WIP limits.
- **Kanban Disadvantages:** Lacks built-in timeboxed demos/retrospectives unless added; can drift into an endless queue without strict prioritization.

## 8. Comparison Table
| Dimension | Scrum | Kanban | Scrumban (Hybrid) |
| :--- | :--- | :--- | :--- |
| **Cadence** | Fixed-length Sprints (1–4 weeks) | Continuous flow | Continuous flow + periodic planning/retros |
| **Roles** | PO, Scrum Master, Developers | No mandatory prescribed roles | Optional PO/coach |
| **Change Policy** | Protect Sprint Goal during Sprint | Pull new priority anytime slot opens | Pull anytime within WIP limits |
| **Primary Metric** | Velocity & Sprint Goal completion | Cycle time, Lead time, Throughput | Cycle time & Throughput |
| **Best Fit** | Product feature teams | SRE, Ops, Support, Continuous Delivery | Mature teams evolving past fixed sprints |

## 9. Real-World Usage
- **Product Engineering Teams:** Typically run 2-week Scrum sprints with Jira/Linear boards, planning poker, and sprint demos.
- **SRE / Platform / Incident Teams:** Prefer Kanban because production incidents cannot wait for the next sprint planning meeting.
- **Continuous Deployment Orgs:** Often start with Scrum to build cadence, then transition to Kanban/Scrumban once CI/CD lets them ship multiple times a day.

## 10. Common Misconceptions
1. **"Story points equal hours."** — Story points measure *relative* complexity, effort, and risk. Mapping 1 point = 8 hours destroys the abstraction and invites micromanagement.
2. **"Velocity can compare Team A and Team B."** — Each team's point scale is self-calibrated; comparing velocities across teams incentivizes point inflation.
3. **"Daily Scrum is a status report to the manager."** — It is a 15-minute peer synchronization for Developers to inspect progress toward the Sprint Goal and surface blockers.
4. **"Kanban is just a Scrum board without sprints."** — Without explicit **WIP limits** and **flow policies**, a board is just visual tracking, not Kanban.

## 11. Quick Revision
- Agile Manifesto: 4 values (Individuals/interactions, Working software, Customer collaboration, Responding to change).
- Scrum: 3 accountabilities (PO, SM, Developers), 3 artifacts (Product Backlog, Sprint Backlog, Increment), 5 events.
- **Definition of Done (DoD)** ensures quality is non-negotiable per increment.
- Kanban: Visualize work, **limit WIP**, manage flow, make policies explicit.
- **Little's Law:** $\text{Cycle Time} = \text{WIP} / \text{Throughput}$ — lower WIP yields faster delivery.
- **1-Minute Spoken Interview Answer:** "Agile is a mindset focused on delivering working software in small increments and adapting to feedback. Scrum implements Agile using fixed-length Sprints, clear roles—Product Owner, Scrum Master, and Developers—and regular events for planning, daily sync, demo, and retrospective. Kanban, by contrast, uses continuous flow with explicit Work-In-Progress limits to expose bottlenecks and minimize cycle time. I choose Scrum for product teams building planned features on a cadence, and Kanban for operations, support, or continuous-delivery teams with unpredictable incoming work."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What are the four values of the Agile Manifesto?</summary>

- **Concise Answer (2–5 sentences):** The Agile Manifesto values: (1) Individuals and interactions over processes and tools, (2) Working software over comprehensive documentation, (3) Customer collaboration over contract negotiation, and (4) Responding to change over following a plan. While items on the right have value, Agile prioritizes the items on the left.
- **Go Deeper:** A common mistake is ignoring the right side completely; Agile still needs contracts, plans, and docs, just lightweight and outcome-driven ones.
- **Likely Follow-Up:** *How does "working software" affect documentation?* Teams document architecture decisions (ADRs) and APIs needed for maintenance, rather than 200-page speculative specs.
- **Common Trap:** Claiming Agile forbids documentation or planning.
</details>

<details>
<summary>2. [Basic] What is the difference between a Product Owner and a Scrum Master?</summary>

- **Concise Answer (2–5 sentences):** The Product Owner owns *what* gets built and in *what order*, managing the Product Backlog to maximize business value. The Scrum Master owns *how* the team practices Scrum, coaching the team, facilitating events, and removing organizational blockers. Neither role is a traditional command-and-control line manager.
- **Go Deeper:** Combining PO and SM in one person creates a conflict of interest: the PO pushes for more scope while the SM protects sustainable pace and process integrity.
- **Likely Follow-Up:** *Who assigns tasks to developers in Scrum?* Developers self-organize and pull tasks from the Sprint Backlog themselves.
- **Common Trap:** Calling the Scrum Master "the project manager who assigns tickets."
</details>

<details>
<summary>3. [Basic] When would you choose Kanban over Scrum?</summary>

- **Concise Answer (2–5 sentences):** Choose Kanban when work arrives unpredictably and priorities shift daily—such as SRE, production support, bug triage, or continuous-delivery teams. Kanban avoids waiting for a sprint boundary to start urgent work and uses WIP limits to keep flow smooth.
- **Go Deeper:** Kanban still benefits from regular cadence meetings (e.g., weekly replenishment and biweekly retrospectives) even without fixed-length sprints.
- **Likely Follow-Up:** *What happens if a Kanban team has no WIP limits?* Work piles up in "In Progress," context switching spikes, and cycle time degrades.
- **Common Trap:** Saying Kanban is "Scrum without meetings."
</details>

<details>
<summary>4. [Intermediate] Explain the difference between Definition of Done (DoD) and Acceptance Criteria.</summary>

- **Concise Answer (2–5 sentences):** Acceptance Criteria are specific conditions a *single* user story must satisfy to be accepted by the Product Owner (e.g., "User receives an email within 30 seconds of password reset"). Definition of Done is a *global* quality standard applied to *every* increment (e.g., unit tests pass, peer-reviewed, zero critical lint errors, deployed to staging).
- **Go Deeper:** A story cannot be marked complete unless it meets *both* its unique Acceptance Criteria and the team's shared DoD.
- **Likely Follow-Up:** *Can DoD evolve over time?* Yes—teams tighten DoD in retrospectives as automation matures (e.g., adding automated security scans).
- **Common Trap:** Treating DoD as per-story functional requirements.
</details>

<details>
<summary>5. [Intermediate] Why shouldn't management use Story Points or Velocity to evaluate developer performance?</summary>

- **Concise Answer (2–5 sentences):** Velocity is a planning tool for forecasting *team* capacity, not a productivity KPI. Tying story points to performance reviews triggers Goodhart's Law: teams inflate estimates (turning 3-pointers into 8-pointers), avoid helping teammates, and skip refactoring to hit point quotas.
- **Go Deeper:** Better engineering health signals include DORA metrics (deployment frequency, lead time for changes, change failure rate, MTTR) paired with customer outcomes.
- **Likely Follow-Up:** *How do you handle a team whose velocity fluctuates wildly?* Check for unplanned interrupts, unclear stories, oversized tickets, or inconsistent DoD.
- **Common Trap:** Suggesting normalizing story points across teams with a conversion formula.
</details>

<details>
<summary>6. [Intermediate] How does Little's Law apply to a Kanban board?</summary>

- **Concise Answer (2–5 sentences):** Little's Law states that Average Cycle Time equals Average WIP divided by Throughput. To deliver features faster without hiring more engineers, a team can lower its WIP limits—reducing context switching and queue wait times so items move from start to finish more quickly.
- **Go Deeper:** Little's Law assumes a stable system where arrival rate roughly equals departure rate over the measurement window.
- **Likely Follow-Up:** *What should a developer do if the "Code Review" column hits its WIP limit?* Stop picking up new coding tickets and review a teammate's PR to unblock the flow.
- **Common Trap:** Trying to boost throughput by starting *more* tickets at once, which actually increases WIP and lengthens cycle time.
</details>

<details>
<summary>7. [Advanced] What should a Scrum team do when an urgent P0 production bug arrives mid-Sprint?</summary>

- **Concise Answer (2–5 sentences):** A true P0 outage takes immediate priority over Sprint scope. The Developers and Product Owner assess the impact: if the fix is small, absorb it and drop a low-priority item; if it invalidates the Sprint Goal, the Product Owner can cancel or re-scope the Sprint. Afterward, use the Retrospective to address why the bug escaped and reserve capacity buffers if interrupts are frequent.
- **Go Deeper:** If interrupts happen every sprint, switching to Kanban or allocating a rotating "interrupt/batman" engineer protects sprint predictability.
- **Likely Follow-Up:** *Who has the authority to cancel a Sprint?* Only the Product Owner, according to the Scrum Guide.
- **Common Trap:** Saying "Scrum rules forbid fixing production bugs until the Sprint ends."
</details>

<details>
<summary>8. [Advanced] How do you scale Agile across 5+ teams working on the same product without creating heavy bureaucracy?</summary>

- **Concise Answer (2–5 sentences):** Keep teams small, cross-functional, and aligned to vertical business domains (e.g., Checkout, Search) rather than horizontal layers (Frontend, Backend, DB) to minimize cross-team handoffs. Use a single shared Product Backlog or clear API contracts, lightweight cross-team syncs (Scrum of Scrums), and automated integration tests rather than heavy top-down frameworks if simpler coordination suffices.
- **Go Deeper:** Frameworks like LeSS (Large-Scale Scrum) keep one PO and one backlog, whereas SAFe adds program-level planning (PI Planning) for large enterprises—trading agility for coordination.
- **Likely Follow-Up:** *What is Conway's Law's relevance here?* System architecture mirrors team communication paths; organizing teams around coupled layers forces constant cross-team meetings.
- **Common Trap:** Blindly installing heavy multi-layer governance before fixing team boundaries and CI/CD.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A Scrum team has a 2-week sprint. In the last 3 sprints they completed 18, 22, and 20 points. Mid-sprint in Sprint 4, a stakeholder asks to add an urgent 8-point feature. What should the PO and team do?
- **Solution:** The PO evaluates whether the new feature is critical enough to displace ~8 points of unstarted Sprint Backlog items without breaking the Sprint Goal. If yes, negotiate a scope swap with Developers; if no, place it at the top of the Product Backlog for Sprint 5.

**Problem 2:** A Kanban board shows 12 tickets in "In Progress" for a 4-person team, and average throughput is 3 tickets/week. Calculate the current average cycle time and suggest a concrete WIP limit.
- **Solution:** $\text{Cycle Time} = 12 / 3 = 4\text{ weeks}$. Setting a WIP limit of **4 or 5** (roughly 1 per developer + 1 buffer for blocked items) should cut cycle time toward $4/3 \approx 1.3\text{ weeks}$ once the queue drains.

## 14. Further Reading
- [The Scrum Guide (Official)](https://scrumguides.org/scrum-guide.html)
- [Manifesto for Agile Software Development](https://agilemanifesto.org/)
- [Atlassian Agile Coach — Kanban vs. Scrum](https://www.atlassian.com/agile/kanban/kanban-vs-scrum)

---
**Navigation:** [Previous: SDLC Models](./00-sdlc-models.md) | [Module Index](./README.md) | [Next: Requirements Engineering](./02-requirements-engineering.md)
