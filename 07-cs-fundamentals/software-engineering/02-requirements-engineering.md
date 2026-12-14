# Requirements Engineering

> **Summary:** Requirements engineering is the disciplined process of eliciting, analyzing, specifying, validating, and managing what a software system must do (functional) and how well it must perform (non-functional).

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Beginner |
| **Prerequisites** | [00 — SDLC Models](./00-sdlc-models.md), [01 — Agile, Scrum, and Kanban](./01-agile-scrum-and-kanban.md) |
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
**Requirements Engineering (RE)** bridges the gap between vague business goals and unambiguous engineering specifications. It classifies requirements into:
- **Functional Requirements (FR):** *What* the system does—behaviors, inputs, outputs, business rules (e.g., "Send an OTP when a user logs in from a new device").
- **Non-Functional Requirements (NFR):** *How well* the system behaves—quality attributes like latency, availability, security, scalability, and maintainability (e.g., "99th-percentile API latency < 200 ms at 5,000 RPS").
- **Domain / Regulatory Constraints:** External rules imposed by law or standards (e.g., GDPR data deletion within 30 days).

Artifacts range from formal **Software Requirements Specifications (SRS)** (IEEE 830 / ISO 29148) to Agile **User Stories** with **Acceptance Criteria**.

## 2. Why It Exists
The #1 cause of software project failure is building the wrong thing or misunderstanding constraints:
1. **Ambiguity becomes expensive rework:** Words like "fast" or "user-friendly" mean different things to product, engineering, and QA.
2. **NFRs shape architecture:** You can add a button (FR) in an afternoon, but retrofitting 99.99% multi-region availability (NFR) after launch often requires rewriting the data layer.
3. **Traceability & alignment:** Clear requirements link stakeholder intent to test cases and release sign-off.

## 3. Intuition & Analogy
Imagine ordering a custom delivery van:
- **Functional Requirements** are the *features*: "Must have 4 doors, a cargo ramp, and GPS navigation."
- **Non-Functional Requirements** are the *quality constraints*: "Must carry 2,000 kg, get 15 km/L, and operate in -20°C winters."
If you only specify the doors and ramp, you might get a golf cart that technically has 4 doors and a ramp—but fails completely on the highway.

## 4. How It Works
```mermaid
flowchart LR
    E["1. Elicitation (Interviews, Workshops, Observation)"] --> A["2. Analysis & Negotiation (Resolve Conflicts, Prioritize)"]
    A --> S["3. Specification (SRS / User Stories + Acceptance Criteria)"]
    S --> V["4. Validation (Reviews, Prototypes, Testability Check)"]
    V --> M["5. Management (Versioning, Traceability, Change Control)"]
    M --> E
```

1. **Elicitation:** Gather needs from users, domain experts, logs, and stakeholders (avoiding "just ask what they want" traps, since users often struggle to articulate tacit workflows).
2. **Analysis & Negotiation:** Detect contradictions (e.g., "zero-latency encryption" vs. "ultra-low battery usage"), classify FR vs. NFR, and prioritize (e.g., **MoSCoW**: Must, Should, Could, Won't).
3. **Specification:** Write verifiable statements:
   - **SRS (Plan-driven):** Numbered, testable requirements (`FR-101`, `NFR-204`).
   - **User Story (Agile):** `As a <role>, I want <capability>, so that <benefit>`, paired with **Given-When-Then** acceptance criteria.
4. **Validation:** Check that every requirement is **SMART** (Specific, Measurable, Achievable, Relevant, Testable) and **INVEST** (for stories).
5. **Management:** Maintain a **Requirements Traceability Matrix (RTM)** linking Requirement ID -> Design Component -> Test Case ID.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **SRS (Software Requirements Specification)** | Formal document describing functional/non-functional requirements, interfaces, and constraints (ISO/IEC/IEEE 29148). |
| **User Story** | Concise Agile placeholder for a conversation: *"As a [user], I want [goal], so that [value]."* |
| **Acceptance Criteria** | Testable conditions (often Given-When-Then) that define when a story or requirement is satisfied. |
| **INVEST** | Quality checklist for User Stories: Independent, Negotiable, Valuable, Estimable, Small, Testable. |
| **MoSCoW** | Prioritization technique: Must-have, Should-have, Could-have, Won't-have (this release). |
| **RTM (Requirements Traceability Matrix)** | Table mapping each requirement to design elements and verification test cases. |
| **Scope Creep** | Uncontrolled expansion of requirements without corresponding adjustments to time, budget, or resources. |

## 6. Worked Example / Numerical
**Converting Vague Stakeholder Requests into Testable FR & NFR Statements**

| Vague Request | Problem | Rewritten Testable Requirement |
| :--- | :--- | :--- |
| "The search bar should be fast." | Unmeasurable | **NFR-01:** Search API shall return top-20 results within **p95 < 150 ms** under **2,000 concurrent users**. |
| "Users should be able to reset passwords safely." | Missing flow & security bounds | **FR-01:** System shall send a single-use reset link expiring in **15 minutes** to the verified email.<br>**NFR-02:** Reset endpoint shall rate-limit requests to **5 attempts per IP per 15 min**. |

**User Story + Given-When-Then Example:**
```text
Story: As a registered buyer, I want to apply a promo code at checkout so that I receive the advertised discount.

Acceptance Criteria (Given-When-Then):
- Given a cart total of $100 and valid code "SAVE20" (20% off),
  When the buyer applies "SAVE20",
  Then the order total updates to $80 and displays "-$20.00 (SAVE20)".
- Given an expired promo code,
  When the buyer applies it,
  Then the total remains $100 and an inline error "Promo code expired" is shown.
```

## 7. Advantages, Disadvantages & Trade-Offs
- **Formal SRS:**
  - *Pros:* Unambiguous contract, strong audit trail, ideal for distributed/outsourced or regulated teams.
  - *Cons:* Slow to write, becomes stale quickly if requirements evolve, discourages conversation.
- **User Stories:**
  - *Pros:* Lightweight, user-value focused, easy to reprioritize in a backlog.
  - *Cons:* Can omit system-wide NFRs and cross-cutting constraints if teams don't track NFRs explicitly.

## 8. Comparison Table
| Dimension | Functional Requirement (FR) | Non-Functional Requirement (NFR) |
| :--- | :--- | :--- |
| **Focus** | System behavior / features ("What") | System quality / constraints ("How well") |
| **Examples** | Login, export CSV, calculate tax | Latency, availability, security, accessibility |
| **Testing Method** | Unit, integration, E2E functional tests | Load/stress tests, chaos tests, security audits |
| **Architectural Impact** | Often localized to modules/endpoints | Cross-cutting; drives tech stack & topology |
| **Failure Mode if Missed** | Missing feature | System crashes, breaches, or is unusable at scale |

## 9. Real-World Usage
- **Tech Specs / RFCs (Modern Engineering):** Many software companies replace giant SRS documents with 2–6 page **Design Docs / RFCs** that state explicit FRs, NFRs (SLOs, throughput, storage), and non-goals.
- **SLAs and SLOs:** Production NFRs become **Service Level Objectives** (e.g., 99.9% monthly availability) monitored continuously in observability dashboards.

## 10. Common Misconceptions
1. **"NFRs can be added at the end after features work."** — Security, scalability, and accessibility are architectural properties; bolting them on late is vastly more expensive.
2. **"A User Story is a complete specification."** — Ron Jeffries' "3 Cs" model defines a story as **Card, Conversation, Confirmation**; the card alone is just a reminder.
3. **"The customer always knows exact requirements upfront."** — Customers know their *problems*, not always the optimal software solution; prototypes and demos surface hidden requirements.

## 11. Quick Revision
- **FR** = *What* the system does; **NFR** = *How well* (performance, security, reliability, usability).
- RE lifecycle: **Elicitation -> Analysis -> Specification -> Validation -> Management**.
- Good requirements are **unambiguous, measurable, testable, and traceable**.
- User Stories follow **INVEST** and use **Given-When-Then** acceptance criteria.
- **MoSCoW** prioritizes scope; **RTM** ensures every requirement has a test.
- **1-Minute Spoken Interview Answer:** "Requirements engineering turns stakeholder needs into clear, testable specifications. We split them into Functional Requirements—what the system does, like checkout or authentication—and Non-Functional Requirements—how well it performs, such as p95 latency, availability, and security. In plan-driven projects these live in a formal SRS with a traceability matrix, while Agile teams use INVEST user stories with Given-When-Then acceptance criteria. The biggest pitfall is treating NFRs as an afterthought, because quality attributes like scalability and security shape the architecture from day one."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is the difference between Functional and Non-Functional Requirements? Give two examples of each.</summary>

- **Concise Answer (2–5 sentences):** Functional requirements define specific behaviors or features the system must perform (e.g., "Allow users to export invoices as PDF" and "Calculate sales tax by shipping ZIP code"). Non-functional requirements define quality attributes and operational constraints (e.g., "Support 10,000 concurrent users with p99 latency under 250 ms" and "Encrypt all PII at rest using AES-256").
- **Go Deeper:** NFRs are often grouped using ISO 25010 (performance, compatibility, usability, reliability, security, maintainability, portability).
- **Likely Follow-Up:** *Which is harder to retrofit later?* Non-functional requirements, because they dictate database choices, caching, replication, and security boundaries.
- **Common Trap:** Writing "The system should be secure and fast" without measurable numbers.
</details>

<details>
<summary>2. [Basic] What does INVEST stand for in User Stories?</summary>

- **Concise Answer (2–5 sentences):** INVEST stands for Independent, Negotiable, Valuable, Estimable, Small, and Testable. It serves as a checklist during backlog refinement to ensure stories are sized for a single sprint and deliver verifiable user value without hidden dependencies.
- **Go Deeper:** If a story is too large (an Epic), split it vertically—delivering a thin end-to-end slice rather than splitting into "Frontend ticket" and "Backend ticket."
- **Likely Follow-Up:** *Why "Negotiable"?* A story captures the user's goal, leaving room for developers and the PO to negotiate the simplest implementation.
- **Common Trap:** Splitting stories horizontally by technical layer, which fails the "Valuable" criterion.
</details>

<details>
<summary>3. [Basic] How do you handle ambiguous requirements from a stakeholder?</summary>

- **Concise Answer (2–5 sentences):** First, ask clarifying questions with concrete edge cases and examples ("What happens if the payment times out?"). Second, quantify vague adjectives into measurable targets (converting "fast" into "p95 < 200 ms"). Third, use low-fidelity wireframes or prototypes and Given-When-Then scenarios to confirm shared understanding before coding.
- **Go Deeper:** Documenting explicit "Non-Goals" (what is *out* of scope) is equally effective at eliminating ambiguity.
- **Likely Follow-Up:** *What if stakeholders disagree on a requirement?* Escalate to the Product Owner with trade-offs (cost/timeline impact) so one decision-maker resolves it.
- **Common Trap:** Guessing what the stakeholder meant and building it silently.
</details>

<details>
<summary>4. [Intermediate] How do you prevent Scope Creep without saying "no" to every new idea?</summary>

- **Concise Answer (2–5 sentences):** Capture every new idea in the backlog, but enforce a trade-off conversation: adding a new Must-Have means either moving an equal-sized item out of the current release or extending the timeline. Using MoSCoW prioritization and clear Definition of Done keeps current commitments protected while welcoming future improvements.
- **Go Deeper:** In Agile, scope changes *between* sprints are normal; scope creep is *untracked, un-traded* addition *inside* a fixed commitment.
- **Likely Follow-Up:** *What is gold plating?* Developers adding unrequested extra features or over-engineering on their own—internal scope creep.
- **Common Trap:** Confusing legitimate Agile backlog reprioritization with scope creep.
</details>

<details>
<summary>5. [Intermediate] What is a Requirements Traceability Matrix (RTM) and when is it worth the overhead?</summary>

- **Concise Answer (2–5 sentences):** An RTM maps each requirement ID forward to design modules and test cases, and backward from test results to business needs. It ensures 100% test coverage of critical specs and shows the impact of any requirement change. It is worth the overhead in regulated, safety-critical, or fixed-contract systems, though too heavy for fast-moving consumer startups.
- **Go Deeper:** Modern teams approximate lightweight traceability by tagging commits, PRs, and automated test suites with issue tracker IDs (e.g., `JIRA-412`).
- **Likely Follow-Up:** *What does "orphan requirement" mean in an RTM?* A requirement with no linked test case (unverified) or a test/feature with no linked requirement (potential gold plating).
- **Common Trap:** Assuming traceability requires manual spreadsheets; issue trackers and CI links automate much of it.
</details>

<details>
<summary>6. [Intermediate] How should Non-Functional Requirements be represented in an Agile backlog?</summary>

- **Concise Answer (2–5 sentences):** NFRs can be represented in three ways: (1) embedded in the **Definition of Done** for universal standards (e.g., accessibility, lint, latency budgets), (2) attached as **Acceptance Criteria** on specific stories, or (3) tracked as standalone **technical/architectural stories** or spikes when significant infrastructure work is needed (e.g., adding read replicas).
- **Go Deeper:** Pair NFR stories with automated fitness functions in CI (e.g., k6 load tests or Lighthouse budgets) so they don't regress.
- **Likely Follow-Up:** *Why shouldn't NFRs just be forgotten in a separate wiki page?* Out-of-sight wikis are ignored during sprint planning; putting them in DoD and CI makes them enforceable.
- **Common Trap:** Writing "Make app scalable" as a single vague ticket.
</details>

<details>
<summary>7. [Advanced] How do you elicit requirements when users don't know what they want or can't articulate their workflow?</summary>

- **Concise Answer (2–5 sentences):** Use observational and iterative techniques rather than relying solely on interviews: shadow users in their actual environment (contextual inquiry), analyze existing support tickets and usage telemetry, and build rapid throwaway prototypes or clickable mockups so users can react to something concrete.
- **Go Deeper:** Users often omit tacit workarounds (like copying data into Excel) because they seem obvious to them—observation catches these immediately.
- **Likely Follow-Up:** *What is the risk of showing a high-fidelity prototype too early?* Stakeholders may mistake it for a finished product and assume launch is days away.
- **Common Trap:** Sending a questionnaire and treating it as complete requirements discovery.
</details>

<details>
<summary>8. [Advanced] A product manager wants "100% uptime" and "instantaneous global sync" on a modest budget. How do you negotiate these NFRs?</summary>

- **Concise Answer (2–5 sentences):** Translate "100% uptime" into concrete availability tiers (e.g., 99.9% = ~43 min/month downtime vs. 99.99% = ~4.3 min/month) and show the exponential cost of multi-region active-active infrastructure. Similarly, explain CAP/PACELC trade-offs for global sync (strong consistency adds cross-region round-trip latency). Agree on realistic SLOs per endpoint instead of blanket perfection.
- **Go Deeper:** Not every feature needs the same SLO: payment processing may need 99.99%, while internal analytics exports can tolerate 99.5%.
- **Likely Follow-Up:** *What is an error budget?* The allowable downtime ($1 - \text{SLO}$) used to balance feature velocity against reliability work.
- **Common Trap:** Saying "Okay, we'll make it 100% reliable" without explaining physical and financial limits.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** Classify each statement as Functional (FR), Non-Functional (NFR), or Constraint, and fix any vagueness:
1. "The app must comply with GDPR data-deletion rules."
2. "The dashboard should load quickly."
3. "Admins can deactivate a user account."
- **Solution:**
  1. **Constraint (Regulatory):** Specify: "Upon user deletion request, all PII shall be purged or anonymized within 30 days."
  2. **NFR (Performance):** Specify: "Dashboard initial render shall complete in < 1.5 s at p95 on a 4G connection."
  3. **FR:** Specify: "Admins can deactivate an account, immediately revoking active refresh tokens and blocking login."

**Problem 2:** Split the oversized story *"As a user, I want full account management so I can control my profile"* into 3 INVEST-compliant smaller stories.
- **Solution:**
  1. "As a user, I want to update my display name and avatar so my profile reflects my identity."
  2. "As a user, I want to change my password with current-password verification so my account stays secure."
  3. "As a user, I want to view and revoke active login sessions so I can sign out lost devices."

## 14. Further Reading
- [ISO/IEC/IEEE 29148 — Systems and Software Engineering: Requirements Engineering](https://www.iso.org/standard/72089.html)
- [Atlassian — User Stories with Examples and Template](https://www.atlassian.com/agile/project-management/user-stories)
- [Google SRE Book — Service Level Objectives (NFRs in Practice)](https://sre.google/sre-book/service-level-objectives/)

---
**Navigation:** [Previous: Agile, Scrum, and Kanban](./01-agile-scrum-and-kanban.md) | [Module Index](./README.md) | [Next: UML and Design Basics](./03-uml-and-design-basics.md)
