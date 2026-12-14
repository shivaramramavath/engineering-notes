# SDLC Models (Waterfall, V-Model, Spiral, Incremental, Agile)

> **Summary:** Software Development Life Cycle (SDLC) models define the structured phases, feedback loops, and risk-management cadences used to plan, build, test, deploy, and maintain software systems.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Beginner |
| **Prerequisites** | None (entry point for Software Engineering) |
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
The **Software Development Life Cycle (SDLC)** is a systematic framework that describes the stages a software product goes through from initial idea to retirement: **Requirements -> Design -> Implementation -> Testing -> Deployment -> Maintenance**.

An **SDLC model** prescribes *how* these stages are ordered, repeated, verified, and governed:
- **Waterfall:** Linear, sequential phases with formal sign-off gates.
- **V-Model (Verification & Validation):** Pairs every development phase on the left with a corresponding testing phase on the right.
- **Incremental:** Delivers working subsets of functionality across multiple planned releases.
- **Spiral:** Risk-driven iterative model combining prototyping with controlled phases across four quadrants.
- **Agile:** Iterative, incremental, people-centric delivery optimized for changing requirements and rapid feedback.

## 2. Why It Exists
Without a process model, teams suffer from:
1. **Late defect discovery:** Fixing a requirements bug in production costs orders of magnitude more than fixing it during specification.
2. **Scope creep and rework:** Building features before clarifying constraints leads to wasted engineering effort.
3. **Uncontrolled risk:** Novel architectures, regulatory compliance, or unclear user needs can derail projects if not surfaced early.

SDLC models give teams a shared contract for predictability, quality gates, and risk reduction.

## 3. Intuition & Analogy
Think of building different types of structures:
- **Waterfall** is like building a **bridge**: you cannot pour concrete piers before finalizing load calculations and blueprints, because changing the span mid-construction is catastrophic.
- **V-Model** is like building an **airplane**: every blueprint (system, subsystem, component) has an explicit inspection and test plan written alongside it before flight.
- **Incremental** is like building a **modular house**: first build a livable 1-bedroom core, then add a second bedroom, then a garage—usable at each step.
- **Spiral** is like **deep-sea exploration**: before committing to a full dive, you test pressure seals in small, increasingly deep prototypes to retire the highest risk first.
- **Agile** is like **landscaping a community park**: you plant a small section, watch how visitors use the paths, and adapt the next section based on real behavior.

## 4. How It Works
```mermaid
flowchart LR
    subgraph Waterfall["Waterfall (Sequential)"]
        W1["Requirements"] --> W2["Design"] --> W3["Implementation"] --> W4["Verification"] --> W5["Maintenance"]
    end

    subgraph Spiral["Spiral (Risk-Driven Cycles)"]
        S1["1. Determine Objectives"] --> S2["2. Identify & Resolve Risks"]
        S2 --> S3["3. Develop & Test"]
        S3 --> S4["4. Plan Next Iteration"]
        S4 --> S1
    end
```

### V-Model Mapping
```text
Requirements Analysis  ---------------------->  Acceptance Testing (UAT)
   \                                            /
    System Design  ------------------------->  System Testing
       \                                    /
        Architecture Design  ------------>  Integration Testing
           \                            /
            Module Design  --------->  Unit Testing
                     \              /
                      Implementation
```

1. **Waterfall:** Each phase produces a frozen artifact (SRS, HLD/LLD, Code, Test Report). Moving backward is discouraged and costly.
2. **V-Model:** Test design happens *during* specification/design, not after coding. Left side = **Verification** ("Are we building the product right?"); Right side = **Validation** ("Are we building the right product?").
3. **Incremental:** Requirements are partitioned into increments ($I_1, I_2, \dots, I_n$). Each increment goes through mini-waterfall phases and adds usable capability.
4. **Spiral (Barry Boehm, 1986):** Each loop spirals outward through four quadrants—(1) Objectives & constraints, (2) Risk analysis & prototyping, (3) Engineering & verification, (4) Review & planning next loop.
5. **Agile:** Short timeboxed iterations (1–4 weeks) deliver potentially shippable increments, reprioritizing the backlog after each review.

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Verification** | Static/dynamic checks ensuring a phase's output satisfies its input specification ("building the product right"). |
| **Validation** | Evaluating the finished system against real user needs and business goals ("building the right product"). |
| **Phase Gate** | Formal review checkpoint where stakeholders approve artifacts before advancing to the next SDLC phase. |
| **Prototype** | Throwaway or evolutionary early model built to clarify requirements or validate technical feasibility. |
| **Risk Analysis** | Systematic identification and mitigation of technical, schedule, or requirement uncertainties (central to Spiral). |
| **Increment** | A functional, tested slice of the product delivered to users or stakeholders. |
| **Iteration** | A fixed-duration cycle of planning, building, and reviewing that refines or extends the system. |

## 6. Worked Example / Numerical
**Scenario: Choosing an SDLC Model via Cost-of-Change & Risk Profile**
Suppose a team is building a **hospital infusion pump firmware** (safety-critical, FDA regulated, stable requirements) versus a **consumer social-shopping app** (unclear product-market fit, weekly UX experiments).

Compare expected rework cost under a 6-month project if **30% of requirements change** at Month 4:
- **Infusion Pump (Waterfall/V-Model):** Requirements are locked by regulatory spec; requirement volatility is near 0%. Formal V-Model traceability (Requirement ID -> Test Case ID) satisfies IEC 62304 / FDA auditability.
- **Social App under Waterfall:**
  - Months 1–4 spent building frozen spec = 16 person-months.
  - 30% change at Month 4 invalidates ~30% of design, code, and test scripts = $0.30 \times 16 = 4.8$ person-months of direct rework plus integration delays.
- **Social App under Agile (2-week sprints):**
  - Feedback arrives every 2 weeks (8 checkpoints in 4 months).
  - Pivots happen after 0.5–1 month of investment per feature, capping wasted effort to at most 1 sprint (~1–2 person-months) instead of 4 months of unvalidated work.

## 7. Advantages, Disadvantages & Trade-Offs
| Model | Advantages | Disadvantages | Best Fit |
| :--- | :--- | :--- | :--- |
| **Waterfall** | Clear milestones, easy contracting, strong documentation | Late testing, poor handling of changing requirements | Fixed-scope, well-understood domains |
| **V-Model** | Early test planning, high defect prevention, strict traceability | Rigid; assumes requirements are stable upfront | Safety-critical (medical, avionics, automotive) |
| **Incremental** | Early partial value, easier risk isolation per release | Architecture can degrade if later increments aren't anticipated | Multi-release enterprise platforms |
| **Spiral** | Explicit risk management, combines prototyping with rigor | Complex governance, expensive risk-assessment overhead | Large, high-risk, R&D-heavy systems |
| **Agile** | Fast feedback, embraces change, continuous value delivery | Harder fixed-price/fixed-date forecasting; requires active customer | Evolving products, SaaS, startups |

## 8. Comparison Table
| Dimension | Waterfall | V-Model | Incremental | Spiral | Agile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Requirement Stability** | Must be fixed | Must be fixed | Mostly known | Evolving / uncertain | Expected to change |
| **Testing Timing** | After coding | Planned early, run after coding | Per increment | End of each spiral | Continuous (every sprint) |
| **Customer Involvement** | Start & end | Start & UAT | Between increments | Each spiral review | Continuous |
| **Risk Focus** | Low | Medium (quality focus) | Medium | **Highest (core driver)** | Medium-High (fast feedback) |
| **Documentation Weight** | Heavy | Heavy | Moderate | Moderate-Heavy | Lightweight / working software |

## 9. Real-World Usage
- **Hybrid "Water-Scrum-Fall":** Many enterprises use Waterfall-style annual budgeting and quarterly compliance gates around Agile 2-week engineering sprints.
- **Aerospace & Medical Devices:** V-Model remains standard because regulators require bidirectional traceability matrices from requirements to verification tests.
- **Cloud & SaaS:** Agile/Scrum or Kanban paired with CI/CD delivers continuous increments to production daily or weekly.

## 10. Common Misconceptions
1. **"Waterfall means no documentation or no going back ever."** — Royce's original 1970 paper actually advocated feedback loops between adjacent stages and building a prototype first; "pure" zero-feedback Waterfall was a simplified misreading.
2. **"Agile means no planning or no documentation."** — Agile replaces *upfront speculative* documentation with *just-in-time* planning, backlog refinement, and living docs (ADRs, automated tests).
3. **"Iterative and Incremental are the same thing."** — *Incremental* adds finished pieces (1 module at a time); *Iterative* refines a rough whole across passes (sketch -> detail -> polish). Agile combines both.

## 11. Quick Revision
- SDLC phases: Requirements -> Design -> Implementation -> Testing -> Deployment -> Maintenance.
- **Waterfall:** Sequential, gate-driven; best when requirements are stable and well-known.
- **V-Model:** Left = specification/design (Verification); Right = corresponding test levels (Validation).
- **Incremental:** Delivers usable subsets across staged releases.
- **Spiral:** Four quadrants driven by **risk analysis**; great for high-uncertainty, high-cost projects.
- **Agile:** Short iterations, continuous feedback, embraces changing requirements.
- **1-Minute Spoken Interview Answer:** "SDLC models structure how software moves from requirements to maintenance. Waterfall is sequential and works when requirements are stable and compliance-heavy, whereas the V-Model improves on it by pairing each design phase with a corresponding test phase early on. Incremental delivers the system in usable slices, and the Spiral model adds explicit risk analysis and prototyping at every loop for high-risk projects. Agile optimizes for uncertain, fast-changing requirements by delivering working software in short iterations with continuous stakeholder feedback."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] What is the difference between Verification and Validation in the V-Model?</summary>

- **Concise Answer (2–5 sentences):** Verification checks whether the software conforms to its specifications at each phase ("Are we building the product right?"), often via reviews, static analysis, and unit/integration tests. Validation checks whether the final system satisfies actual user needs and business requirements ("Are we building the right product?"), typically via system and user acceptance testing.
- **Go Deeper:** In the V-Model, verification activities live on the left descending leg (reviewing SRS, HLD, LLD) and early test design, while validation culminates on the upper right ascending leg (UAT).
- **Likely Follow-Up:** *Can a product pass verification and still fail validation?* Yes—if the SRS itself misunderstood the user's workflow, the code can match the spec 100% and still be unusable.
- **Common Trap:** Swapping the definitions or claiming verification only means "running unit tests."
</details>

<details>
<summary>2. [Basic] When would you still choose Waterfall or V-Model over Agile?</summary>

- **Concise Answer (2–5 sentences):** Choose Waterfall or V-Model when requirements are well-understood, stable, and legally or physically costly to change—such as firmware for medical devices, avionics, or fixed-scope government contracts with strict regulatory sign-off. In these domains, traceability and upfront hazard analysis matter more than rapid pivoting.
- **Go Deeper:** Standards like DO-178C (aviation) and IEC 62304 (medical) mandate documented requirement-to-test traceability before release.
- **Likely Follow-Up:** *Can you use Agile practices inside a regulated project?* Yes—teams often run internal 2-week sprints while generating the V-Model traceability artifacts at release boundaries.
- **Common Trap:** Saying "Waterfall is obsolete and never used anywhere."
</details>

<details>
<summary>3. [Basic] What is the difference between Iterative and Incremental development?</summary>

- **Concise Answer (2–5 sentences):** Incremental development builds and delivers a system piece by piece, where each piece is complete and usable (e.g., login module first, then checkout). Iterative development starts with a rough version of the whole system and repeatedly refines it based on feedback. Modern Agile frameworks combine both: delivering usable increments inside short iterations.
- **Go Deeper:** Pure incremental risks integration surprises if later pieces don't fit early assumptions; pure iterative risks never shipping a polished slice.
- **Likely Follow-Up:** *Which does Scrum use?* Both—each Sprint is an iteration that produces a potentially shippable product increment.
- **Common Trap:** Treating the two words as exact synonyms.
</details>

<details>
<summary>4. [Intermediate] How does the Spiral model handle risk compared to Waterfall?</summary>

- **Concise Answer (2–5 sentences):** Waterfall defers major risk discovery (like performance bottlenecks or misunderstood requirements) until integration and testing late in the schedule. The Spiral model makes risk analysis a mandatory quadrant in every cycle, using prototypes, simulations, or benchmarks early to retire the highest risks before committing full engineering budget.
- **Go Deeper:** Boehm's four quadrants are: (1) Determine objectives/alternatives/constraints, (2) Evaluate alternatives & identify/resolve risks, (3) Develop & verify next-level product, (4) Plan next phase.
- **Likely Follow-Up:** *Why isn't Spiral used for small web apps?* Risk-analysis overhead and specialized risk-assessment expertise make it too heavy for small, low-risk projects.
- **Common Trap:** Describing Spiral as "just Waterfall repeated in circles" without mentioning risk analysis.
</details>

<details>
<summary>5. [Intermediate] Why is fixing a defect in production much more expensive than fixing it during requirements?</summary>

- **Concise Answer (2–5 sentences):** A requirements defect propagates into architecture, database schemas, application code, automated tests, documentation, and user workflows. Fixing it in production requires reversing all downstream artifacts, migrating live data, re-testing, and deploying hotfixes—often 10x to 100x the cost of editing a requirement document.
- **Go Deeper:** This "cost-of-change curve" is why V-Model writes test cases early and Agile uses short feedback loops with real demos.
- **Likely Follow-Up:** *How do modern teams flatten the cost-of-change curve?* Through automated tests, CI/CD, modular architecture, and feature flags.
- **Common Trap:** Assuming the extra cost is just developer typing time rather than downstream rework and coordination.
</details>

<details>
<summary>6. [Intermediate] What is "Water-Scrum-Fall" and why does it happen in organizations?</summary>

- **Concise Answer (2–5 sentences):** Water-Scrum-Fall is a hybrid anti-pattern (or pragmatic compromise) where upfront budgeting and requirements approval are Waterfall, engineering execution uses Scrum sprints, and release/QA/ops handoffs revert to Waterfall gates. It happens when engineering adopts Agile without leadership changing annual budgeting or release governance.
- **Go Deeper:** While it limits true end-to-end agility, it is common in banks and large enterprises transitioning away from legacy processes.
- **Likely Follow-Up:** *What is the biggest bottleneck in Water-Scrum-Fall?* Usually the "Fall" phase—quarterly QA/release freezes delay feedback from real users.
- **Common Trap:** Claiming any hybrid model is automatically a failure without considering organizational constraints.
</details>

<details>
<summary>7. [Advanced] How would you design an SDLC for a greenfield AI/ML product with high technical uncertainty?</summary>

- **Concise Answer (2–5 sentences):** Combine a Spiral-inspired risk-first phase with Agile/Incremental delivery. Start with short timeboxed spikes and data-feasibility prototypes to retire model-accuracy and latency risks before committing to full infrastructure, then transition to iterative sprints with continuous evaluation metrics and shadow deployments.
- **Go Deeper:** ML projects fail most often on data quality and evaluation mismatch, not code syntax—so early risk retirement on data pipelines is essential.
- **Likely Follow-Up:** *How do you handle non-deterministic outputs in testing?* By tracking offline benchmark datasets, regression thresholds, and online A/B guardrails rather than exact-match assertions alone.
- **Common Trap:** Proposing pure Waterfall for an exploratory ML system where model feasibility isn't proven yet.
</details>

<details>
<summary>8. [Advanced] Why did Winston Royce's 1970 paper actually warn against a rigid single-pass Waterfall?</summary>

- **Concise Answer (2–5 sentences):** Royce presented the single-pass sequential diagram as an example of a flawed, risky process that fails on large software systems because testing comes too late. He recommended iterative feedback between adjacent phases, preliminary design, and building a pilot/prototype ("do it twice")—though industry later adopted the simplified diagram without his safeguards.
- **Go Deeper:** Understanding this clarifies that even early theorists recognized feedback loops as essential; the debate is about *how fast* and *how formal* those loops should be.
- **Likely Follow-Up:** *How does Agile's "do it twice" differ from Royce's?* Agile evolves the product continuously in small slices rather than building one full throwaway pilot.
- **Common Trap:** Claiming Royce invented and endorsed rigid no-feedback Waterfall.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A fintech startup wants to launch a peer-to-peer payment feature in 10 weeks, expects user feedback to reshape the UI twice, and must still pass PCI-DSS security checks before launch. Recommend an SDLC approach and justify it.
- **Solution:** Use **Agile (2-week sprints)** with a **hardening/compliance gate** (or continuous compliance checks built into the Definition of Done). Sprints allow UI adaptation every 2 weeks, while integrating security scans and threat modeling into every sprint avoids a massive Waterfall surprise in Week 10.

**Problem 2:** Map each activity to the correct V-Model side and level: (a) Checking if two microservices honor the same OpenAPI contract, (b) Verifying a single tax-calculation function, (c) Business analyst signing off on checkout workflow.
- **Solution:** (a) **Integration Testing** (paired with Architecture/High-Level Design), (b) **Unit Testing** (paired with Module/Low-Level Design), (c) **User Acceptance Testing / UAT** (paired with Requirements Analysis).

## 14. Further Reading
- [Agile Manifesto (Principles & Values)](https://agilemanifesto.org/)
- [Barry Boehm — A Spiral Model of Software Development and Enhancement (IEEE, 1988)](https://ieeexplore.ieee.org/document/59)
- [NIST — Systems Development Life Cycle (SDLC) Overview](https://csrc.nist.gov/glossary/term/system_development_life_cycle)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Agile, Scrum, and Kanban](./01-agile-scrum-and-kanban.md)
