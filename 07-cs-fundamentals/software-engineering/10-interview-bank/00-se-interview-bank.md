# Software Engineering Interview Question Bank

> **Target Count:** 68 graded `<details>` Q&As + 30 rapid-fire one-liners | **Editorial Importance:** Core / Common / Advanced

## 1. How to Structure Your Answer
1. **Direct Answer First:** State the definition or outcome in 1–2 sentences.
2. **Mechanism:** Explain how it works internally or give a concrete example.
3. **Trade-Offs ("It Depends"):** Name the deciding factors and edge cases.

---

## 2. Rapid-Fire One-Liners
| # | Question | One-Line Answer |
| :-: | :--- | :--- |
| 1 | What are the 6 core SDLC phases? | Requirements, Design, Implementation, Testing, Deployment, Maintenance. |
| 2 | Verification vs. Validation? | Verification = "building the product right" (spec check); Validation = "building the right product" (user fit). |
| 3 | What drives the Spiral SDLC model? | Explicit risk analysis and prototyping in every cycle. |
| 4 | Difference between Iterative and Incremental? | Iterative refines a rough whole across passes; Incremental delivers finished slices piece by piece. |
| 5 | What are the 3 Scrum accountabilities? | Product Owner, Scrum Master, and Developers. |
| 6 | What is a Kanban WIP limit? | A cap on concurrent items in a workflow column to expose bottlenecks and cut cycle time. |
| 7 | State Little's Law for Kanban flow. | $\text{Average Cycle Time} = \text{Average WIP} / \text{Throughput}$. |
| 8 | Definition of Done vs. Acceptance Criteria? | DoD is a global quality bar for all increments; Acceptance Criteria are story-specific functional checks. |
| 9 | Functional vs. Non-Functional Requirement? | FR = *what* the system does; NFR = *how well* it performs (latency, security, availability). |
| 10 | What does INVEST stand for in User Stories? | Independent, Negotiable, Valuable, Estimable, Small, Testable. |
| 11 | What is MoSCoW prioritization? | Must-have, Should-have, Could-have, Won't-have (this release). |
| 12 | High Cohesion vs. Low Coupling? | High cohesion = focused single responsibility inside a module; low coupling = minimal dependency between modules. |
| 13 | UML Composition vs. Aggregation? | Composition owns child lifecycle (filled diamond); Aggregation allows independent child life (hollow diamond). |
| 14 | Sequence Diagram vs. State Diagram? | Sequence shows time-ordered interactions across objects; State shows one entity's lifecycle transitions. |
| 15 | What is the Test Pyramid? | Many fast unit tests at the base, moderate integration tests in the middle, few E2E tests at the top. |
| 16 | Stub vs. Mock vs. Fake? | Stub returns canned data; Mock asserts method calls; Fake is a working lightweight implementation. |
| 17 | Boundary Value Analysis (BVA) rule? | Test exact edges and adjacent values (`min-1, min, min+1, max-1, max, max+1`). |
| 18 | Statement vs. Branch coverage? | Statement checks every line ran; Branch checks every `if/else` took both `true` and `false`. |
| 19 | What data structure is Git's commit history? | A Directed Acyclic Graph (DAG) of immutable commit snapshots. |
| 20 | `git merge` vs. `git rebase`? | Merge creates a 2-parent merge commit preserving history; Rebase replays commits with new hashes for linear history. |
| 21 | `git revert` vs. `git reset`? | Revert adds a new inverse commit (safe on shared branches); Reset moves the pointer backward (local only). |
| 22 | Continuous Delivery vs. Continuous Deployment? | Delivery = always ready to ship with a manual gate; Deployment = every green build auto-ships to prod. |
| 23 | Blue-Green vs. Canary deployment? | Blue-Green flips 100% traffic between two full envs; Canary ramps traffic gradually (1% -> 10% -> 100%). |
| 24 | What are the 4 DORA metrics? | Deployment Frequency, Lead Time for Changes, Change Failure Rate, and MTTR. |
| 25 | PERT Expected Time formula? | $E = (O + 4M + P) / 6$, with $\sigma = (P - O) / 6$. |
| 26 | What is the Critical Path in CPM? | The longest-duration path through the task dependency DAG (zero slack). |
| 27 | State Brooks's Law. | Adding manpower to a late software project makes it later (onboarding + $O(n^2)$ communication). |
| 28 | Cyclomatic Complexity formula? | $M = E - N + 2P = 1 + \text{decision points}$. |
| 29 | What are the 4 types of maintenance? | Corrective (bugs), Adaptive (env/OS), Perfective (features/perf), Preventive (refactoring/tests). |
| 30 | What is the Strangler Fig Pattern? | Incrementally replacing a legacy system slice-by-slice via routing rather than a big-bang rewrite. |

---

## 3. Questions by Topic & Difficulty

### Topic 1: SDLC Models
<details>
<summary>1. [Basic] What are the core phases of the SDLC and why does order matter?</summary>

- **Concise Answer:** The six core phases are Requirements, Design, Implementation, Testing, Deployment, and Maintenance. Ordering them (or iterating through them) ensures teams validate what to build and how it fits together before writing expensive production code.
- **Go Deeper:** Even in Agile, every feature passes through all six phases—just in small 1–2 week slices rather than 12-month batches.
- **Likely Follow-Up:** *Which phase is historically the most expensive overall?* Maintenance, typically 60–80% of total lifecycle cost.
- **Common Trap:** Treating Deployment as the "end" of the SDLC.
</details>

<details>
<summary>2. [Basic] Differentiate Verification and Validation with a concrete example.</summary>

- **Concise Answer:** Verification asks "Are we building the product right?" (checking outputs against specs via reviews, static analysis, and unit tests). Validation asks "Are we building the right product?" (confirming the built system solves real user needs via UAT and beta testing).
- **Go Deeper:** For example, verifying a tax calculator matches the spec formula is Verification; discovering the spec missed state-specific exemptions is Validation.
- **Likely Follow-Up:** *Where do they sit on the V-Model?* Verification runs down the left leg and early test design; Validation culminates at the top right (System/UAT).
- **Common Trap:** Swapping the two phrases or claiming both mean "running automated tests."
</details>

<details>
<summary>3. [Basic] When is the V-Model superior to classic Waterfall?</summary>

- **Concise Answer:** The V-Model improves on Waterfall by mandating that test plans (unit, integration, system, UAT) be designed *in parallel* with each specification/design phase rather than waiting until coding finishes. This exposes untestable or ambiguous requirements early while preserving strict regulatory traceability.
- **Go Deeper:** Standard in automotive (ISO 26262), medical devices (IEC 62304), and avionics (DO-178C).
- **Likely Follow-Up:** *What weakness does V-Model share with Waterfall?* Poor adaptability if business requirements change mid-project.
- **Common Trap:** Thinking V-Model executes tests *during* the requirements phase (it *plans* them early, then executes them after coding).
</details>

<details>
<summary>4. [Intermediate] How does the Spiral Model reduce catastrophic project failure?</summary>

- **Concise Answer:** Boehm's Spiral Model makes **risk analysis and prototyping** a mandatory quadrant in every cycle before committing full engineering effort. High-risk unknowns—like unproven latency targets or unclear UI workflows—are retired early via throwaway prototypes or benchmarks.
- **Go Deeper:** The four quadrants are: (1) Objectives/constraints, (2) Risk analysis & prototyping, (3) Engineering & verification, (4) Planning next cycle.
- **Likely Follow-Up:** *Why don't startups use formal Spiral?* Its governance and risk-modeling overhead is overkill for small, low-capital apps.
- **Common Trap:** Describing Spiral as "just Agile with a different name" without mentioning explicit risk-driven quadrants.
</details>

<details>
<summary>5. [Intermediate] Compare Incremental delivery vs. Iterative refinement.</summary>

- **Concise Answer:** Incremental delivery builds a system piece by piece where each piece is complete and usable (e.g., Auth first, then Billing). Iterative refinement starts with a rough end-to-end skeleton and repeatedly improves its fidelity across passes. Agile frameworks combine both.
- **Go Deeper:** Pure incremental risks integration mismatches later; pure iterative risks never shipping a polished production slice.
- **Likely Follow-Up:** *Give an example of combining both.* Building a thin checkout v1 (cards only), then iterating on UX while incrementally adding PayPal and Apple Pay.
- **Common Trap:** Using the terms interchangeably.
</details>

<details>
<summary>6. [Advanced] Why does the "Cost of Change" curve grow exponentially in Waterfall, and how do modern teams flatten it?</summary>

- **Concise Answer:** In Waterfall, a requirements error made in Month 1 gets baked into architecture, schemas, code, tests, and docs—so fixing it in Month 6 requires undoing months of downstream work. Modern teams flatten the curve using short iterations, automated regression suites, modular interfaces, CI/CD, and feature flags.
- **Go Deeper:** Barry Boehm estimated late production fixes can cost 10x–100x more than early spec fixes.
- **Likely Follow-Up:** *Can the curve ever be completely flat?* No—changing a core database primary key or public API contract in production still carries high migration cost.
- **Common Trap:** Claiming Agile eliminates the cost of architectural mistakes completely.
</details>

<details>
<summary>7. [Advanced] Design an SDLC for a regulated fintech product that still wants fast UI iteration.</summary>

- **Concise Answer:** Decouple the regulated core ledger (V-Model traceability, strict change control, formal security/audit gates) from the customer-facing web/mobile shell (2-week Agile sprints behind stable versioned APIs and feature flags). This satisfies compliance auditors without freezing UX experimentation.
- **Go Deeper:** Automate traceability in the core via commit-to-ticket linking and immutable CI test reports.
- **Likely Follow-Up:** *What risk arises at the boundary?* Version skew between fast-moving UI and slower core APIs—mitigated with contract testing.
- **Common Trap:** Forcing 6-month Waterfall cycles on button colors just because the ledger is regulated.
</details>

---

### Topic 2: Agile, Scrum & Kanban
<details>
<summary>8. [Basic] What are the 4 values of the Agile Manifesto?</summary>

- **Concise Answer:** (1) Individuals and interactions over processes and tools, (2) Working software over comprehensive documentation, (3) Customer collaboration over contract negotiation, (4) Responding to change over following a plan.
- **Go Deeper:** The manifesto explicitly notes that items on the right still have value—just less than those on the left.
- **Likely Follow-Up:** *How do you practice "working software over documentation" responsibly?* Write concise living docs (ADRs, OpenAPI specs, READMEs) instead of 200-page speculative specs.
- **Common Trap:** Claiming Agile means zero planning or zero documentation.
</details>

<details>
<summary>9. [Basic] Explain the 3 Scrum accountabilities and why PO and SM shouldn't be the same person.</summary>

- **Concise Answer:** The **Product Owner** maximizes value by ordering the Product Backlog; the **Scrum Master** coaches Scrum and removes impediments; **Developers** build and test the increment. Combining PO and SM creates a conflict of interest between pushing for more scope (PO) and protecting sustainable pace/process (SM).
- **Go Deeper:** Neither PO nor SM is a traditional boss; Scrum teams are self-managing.
- **Likely Follow-Up:** *Who writes the technical tasks in the Sprint Backlog?* The Developers during Sprint Planning.
- **Common Trap:** Calling the Scrum Master "the team's project manager or secretary."
</details>

<details>
<summary>10. [Basic] What is the purpose of the Sprint Review vs. Sprint Retrospective?</summary>

- **Concise Answer:** The **Sprint Review** inspects the *product* increment with stakeholders to gather feedback and adapt the Product Backlog. The **Sprint Retrospective** is an internal team meeting to inspect *how they worked* (process, tools, collaboration) and commit to concrete improvements for the next Sprint.
- **Go Deeper:** Never skip Retrospectives when behind schedule—that's when process bottlenecks hurt most.
- **Likely Follow-Up:** *Who attends the Sprint Retrospective?* The Scrum Team (PO, SM, Developers)—not external executives, so psychological safety stays high.
- **Common Trap:** Merging them into one meeting or treating Sprint Review as a one-way slide presentation.
</details>

<details>
<summary>11. [Intermediate] How do Kanban WIP limits improve delivery speed?</summary>

- **Concise Answer:** By Little's Law ($\text{Cycle Time} = \text{WIP} / \text{Throughput}$), capping Work-In-Progress reduces multitasking and context switching, helping items finish faster instead of sitting half-done. When a column hits its WIP limit, teammates swarm to clear the bottleneck rather than starting new work.
- **Go Deeper:** "Stop starting, start finishing" is the core Kanban operational rule.
- **Likely Follow-Up:** *How do you pick an initial WIP limit for "In Progress"?* Start around $1\times$ to $1.5\times$ the number of developers and tune based on cycle time data.
- **Common Trap:** Setting WIP limits so high (e.g., 20 for 4 devs) that they never trigger.
</details>

<details>
<summary>12. [Intermediate] Distinguish Cycle Time, Lead Time, and Velocity.</summary>

- **Concise Answer:** **Lead Time** measures total time from customer request/ticket creation to Done. **Cycle Time** measures active work time from when an engineer starts the ticket to Done. **Velocity** is the sum of story points a Scrum team completes per Sprint.
- **Go Deeper:** Lead Time = Queue Time + Cycle Time; high Lead Time with low Cycle Time means tickets sit too long in the backlog/triage queue.
- **Likely Follow-Up:** *Which metric works in both Scrum and Kanban?* Cycle Time and Lead Time (Velocity only exists in Scrum).
- **Common Trap:** Comparing Story Point Velocity across two different teams.
</details>

<details>
<summary>13. [Intermediate] When should a team switch from Scrum to Kanban (or Scrumban)?</summary>

- **Concise Answer:** Switch when Sprint plans are constantly invalidated by urgent interrupts (ops, support, security triage) or when mature CI/CD enables continuous daily releases where 2-week batching adds artificial delay. Scrumban keeps retrospectives and cadences while dropping rigid sprint commitments.
- **Go Deeper:** Pure feature teams building coordinated milestones often still benefit from Scrum's Sprint Goal focus.
- **Likely Follow-Up:** *How do you forecast dates in Kanban without Velocity?* Use historical **Throughput** (items/week) with Monte Carlo simulation or cycle-time percentiles.
- **Common Trap:** Switching to Kanban just to avoid estimating or doing retrospectives.
</details>

<details>
<summary>14. [Advanced] How do you handle a Scrum team that consistently rolls over 40% of its Sprint Backlog?</summary>

- **Concise Answer:** Inspect root causes in the Retrospective: usually over-committing past historical velocity, oversized stories (>5–8 points) that aren't split vertically, hidden external dependencies, or unplanned mid-sprint interrupts. Fix by committing strictly to trailing 3-sprint average velocity, enforcing INVEST sizing before Sprint Planning, and limiting concurrent WIP inside the sprint.
- **Go Deeper:** Also check if stories are waiting on QA/review at Day 9—indicating a "mini-waterfall" inside the sprint.
- **Likely Follow-Up:** *Should unfinished stories get partial story points?* No—count 0 points toward velocity for incomplete work (and re-estimate remaining work next sprint) so velocity reflects *done* increments.
- **Common Trap:** Letting developers work overtime every second Thursday to mask over-commitment.
</details>

---

### Topic 3: Requirements Engineering
<details>
<summary>15. [Basic] Differentiate Functional and Non-Functional Requirements with examples.</summary>

- **Concise Answer:** Functional Requirements (FRs) specify *what* the system does (e.g., "Allow users to filter orders by date"). Non-Functional Requirements (NFRs) specify *how well* it operates—latency, availability, security, scalability (e.g., "Filter query returns in p95 < 150 ms under 1,000 RPS").
- **Go Deeper:** Missing an FR means a missing button; missing an NFR can require re-architecting the entire database or caching layer.
- **Likely Follow-Up:** *Name 5 ISO 25010 NFR categories.* Performance efficiency, Reliability/Availability, Security, Maintainability, Usability.
- **Common Trap:** Writing vague NFRs like "The app must be fast and scalable."
</details>

<details>
<summary>16. [Basic] What is the difference between a User Story and an Acceptance Criterion?</summary>

- **Concise Answer:** A User Story is a high-level, user-centered statement of value (`As a X, I want Y, so that Z`), whereas Acceptance Criteria are the specific, testable conditions (often Given-When-Then) that define when that story's behavior is complete.
- **Go Deeper:** Ron Jeffries' 3 Cs: **Card** (the story text), **Conversation** (clarifying details), **Confirmation** (acceptance criteria/tests).
- **Likely Follow-Up:** *Who writes Acceptance Criteria?* Usually the PO drafts them, and Developers + QA refine edge cases during backlog refinement.
- **Common Trap:** Treating the one-line User Story alone as enough detail to start coding.
</details>

<details>
<summary>17. [Basic] Explain MoSCoW prioritization.</summary>

- **Concise Answer:** MoSCoW categorizes requirements into **Must-have** (non-negotiable for launch), **Should-have** (important, but launchable with a workaround), **Could-have** (nice-to-have polish), and **Won't-have** (explicitly deferred out of this release).
- **Go Deeper:** A healthy release typically caps Must-haves at ~60% of capacity so unexpected complexity doesn't break the launch.
- **Likely Follow-Up:** *What happens if stakeholders label 100% of items as "Must-have"?* Force stack-ranking or show the timeline/budget trade-off for each item.
- **Common Trap:** Thinking "Won't-have" means "never ever"—it means "not in *this* release."
</details>

<details>
<summary>18. [Intermediate] How do you split a large Epic vertically instead of horizontally?</summary>

- **Concise Answer:** Instead of splitting into horizontal technical layers ("Backend API ticket", "Frontend UI ticket", "DB ticket")—none of which deliver user value alone—split vertically into thin end-to-end slices (e.g., "Checkout with saved card only" first, then "Add promo codes", then "Add Apple Pay").
- **Go Deeper:** Vertical slices allow early stakeholder demos, real integration testing, and immediate production value.
- **Likely Follow-Up:** *When is a technical-only ticket acceptable?* For foundational spikes or cross-cutting infrastructure (e.g., setting up CI/CD or database sharding).
- **Common Trap:** Closing a "Backend Done" ticket at Sprint Review when users still cannot perform the action.
</details>

<details>
<summary>19. [Intermediate] What is a Requirements Traceability Matrix (RTM) and how do Agile teams approximate it?</summary>

- **Concise Answer:** An RTM maps Requirement IDs forward to Design/Code/Test Cases and backward from Tests to Requirements to guarantee 100% verification and impact analysis. Agile teams approximate it lightly by linking Jira/Linear ticket IDs in Git commits, PRs, and automated BDD/test tags.
- **Go Deeper:** Bidirectional traceability is mandatory in medical, aerospace, and defense audits.
- **Likely Follow-Up:** *What is backward traceability?* Confirming every built feature/test maps back to an approved business need (catching gold plating).
- **Common Trap:** Maintaining a manual Excel RTM that goes stale the first week.
</details>

<details>
<summary>20. [Advanced] How do you handle conflicting requirements between Security, Performance, and Usability?</summary>

- **Concise Answer:** Surface the trade-off explicitly with quantitative options rather than guessing. For example, "Zero-step login" (Usability) conflicts with "Hardware MFA on every request" (Security) and "Extra token round-trip" (Latency)—so propose risk-based MFA (step-up auth only on new devices or high-value transfers) and get Product + Security sign-off.
- **Go Deeper:** Document the final decision and rejected alternatives in an ADR so future engineers don't undo the safeguard.
- **Likely Follow-Up:** *Who has final tie-breaking authority on business vs. compliance risk?* Legal/Security sets non-negotiable compliance floors; Product owns UX/revenue trade-offs above that floor.
- **Common Trap:** Silently weakening security or skipping NFRs to hit a deadline.
</details>

---

### Topic 4: UML & Design Basics
<details>
<summary>21. [Basic] Define High Cohesion and Low Coupling and why they belong together.</summary>

- **Concise Answer:** High cohesion means everything inside a single module works together toward one clear responsibility. Low coupling means separate modules depend only on stable public interfaces, not each other's internals. Together, they keep changes localized and modules easy to test and reuse.
- **Go Deeper:** You can't achieve low coupling with a giant low-cohesion God Class, because everything in the system ends up depending on that one class.
- **Likely Follow-Up:** *What is an example of high coupling?* Two services directly querying each other's internal database tables.
- **Common Trap:** Confusing the two or thinking "zero coupling" is possible.
</details>

<details>
<summary>22. [Basic] Compare UML Aggregation (`o--`) and Composition (`*--`).</summary>

- **Concise Answer:** Both model "has-a" relationships, but **Composition** implies exclusive lifecycle ownership—deleting the parent deletes the children (e.g., `House *-- Room`). **Aggregation** is a weaker association where children can exist independently of the parent (e.g., `Playlist o-- Song`).
- **Go Deeper:** Composition is drawn with a filled diamond on the owner side; Aggregation uses a hollow diamond.
- **Likely Follow-Up:** *How do these differ from Inheritance (`--|>`)?* Inheritance is an "is-a" specialization relationship; Aggregation/Composition are "has-a" delegation.
- **Common Trap:** Using Inheritance just to share a helper method between unrelated classes.
</details>

<details>
<summary>23. [Basic] Which UML diagram would you choose for: (a) API auth handshake, (b) Order payment states, (c) Domain entities?</summary>

- **Concise Answer:** (a) **Sequence Diagram** (shows time-ordered messages between Client, AuthServer, and ResourceServer); (b) **State Machine Diagram** (shows valid states, events, and guards); (c) **Class Diagram** (shows entities, attributes, methods, and multiplicity).
- **Go Deeper:** For high-level service topology and interfaces, add a **Component Diagram** (or C4 Container diagram).
- **Likely Follow-Up:** *What does a dashed arrow mean in a Sequence diagram?* A synchronous return message (or response).
- **Common Trap:** Drawing a Class diagram when asked to explain runtime request flow.
</details>

<details>
<summary>24. [Intermediate] Explain David Parnas's "Information Hiding" principle.</summary>

- **Concise Answer:** Information hiding states that modular boundaries should encapsulate design decisions that are likely to change (like storage engines, third-party vendor APIs, or data representations) behind a stable interface. That way, changing the hidden decision requires editing only one module.
- **Go Deeper:** It's broader than OOP `private` fields—returning raw SQL `ResultSet` or vendor-specific DTOs from a service leaks the hidden decision.
- **Likely Follow-Up:** *How does the Repository pattern apply Information Hiding?* It hides whether data lives in PostgreSQL, Redis, or an in-memory map behind domain-level methods.
- **Common Trap:** Thinking `private` fields with public getters/setters for every field equals information hiding.
</details>

<details>
<summary>25. [Intermediate] What is Fan-In vs. Fan-Out in modular design?</summary>

- **Concise Answer:** **Fan-In** is the number of modules that call a given module (high fan-in indicates good reuse of utility/core abstractions). **Fan-Out** is the number of other modules a module depends on (excessive fan-out indicates a God/Orchestrator module with high coupling and fragility).
- **Go Deeper:** Healthy architectures often look like an hourglass or layered tree: high fan-in on stable core abstractions, controlled fan-out at orchestration layers.
- **Likely Follow-Up:** *How do you reduce excessive Fan-Out?* Group related collaborations behind cohesive facades or use event-driven pub/sub.
- **Common Trap:** Trying to minimize Fan-In on shared utility/domain primitives.
</details>

<details>
<summary>26. [Intermediate] Why is "Prefer Composition over Inheritance" a standard design guideline?</summary>

- **Concise Answer:** Inheritance tightly couples subclasses to parent implementation details (fragile base class problem) and locks behavior at compile time. Composition injects collaborating interfaces at runtime, allowing flexible behavior swapping, avoiding deep fragile hierarchies, and simplifying unit testing with mocks/fakes.
- **Go Deeper:** Inheritance is still appropriate for true Liskov-substitutable "is-a" hierarchies, while Strategy/Decorator patterns exemplify composition.
- **Likely Follow-Up:** *What is the Fragile Base Class problem?* A seemingly harmless change in a superclass breaks assumptions in subclasses that override or rely on its internal methods.
- **Common Trap:** Claiming `extends` is always an anti-pattern.
</details>

<details>
<summary>27. [Advanced] How do you prevent illegal state transitions in a distributed order-processing system?</summary>

- **Concise Answer:** Model the complete lifecycle in a State Diagram first, centralize transition rules in one domain state machine, and enforce **optimistic concurrency / atomic guarded updates** in the database (`UPDATE orders SET state = 'SHIPPED', version = version + 1 WHERE id = ? AND state = 'PAID' AND version = ?`).
- **Go Deeper:** Pair guarded state transitions with idempotency keys so retried network requests don't trigger duplicate transitions.
- **Likely Follow-Up:** *Why isn't an in-memory `if (order.state == PAID)` check enough?* Two concurrent requests can both read `PAID` before either writes, causing a race condition (e.g., shipping and refunding simultaneously).
- **Common Trap:** Relying on frontend button disabling to prevent invalid state transitions.
</details>

---

### Topic 5: Software Testing Levels & Techniques
<details>
<summary>28. [Basic] Explain the four standard testing levels from lowest to highest scope.</summary>

- **Concise Answer:** (1) **Unit Testing** verifies isolated functions/classes with mocked dependencies; (2) **Integration Testing** verifies interactions between modules, databases, or APIs; (3) **System Testing** validates the complete end-to-end system including NFRs like load and security; (4) **UAT** confirms business workflows with stakeholders/users before release.
- **Go Deeper:** Moving up the pyramid increases realism and confidence, but also increases execution time, setup cost, and flakiness.
- **Likely Follow-Up:** *Which level catches SQL query syntax bugs?* Integration tests (against a real test DB/Testcontainer), not mocked unit tests.
- **Common Trap:** Thinking UAT is performed by developers on localhost.
</details>

<details>
<summary>29. [Basic] Differentiate Stub, Mock, and Fake test doubles.</summary>

- **Concise Answer:** A **Stub** supplies canned return values for indirect inputs. A **Mock** verifies *behavior*—asserting that specific methods were called with expected arguments. A **Fake** is a lightweight working implementation (e.g., an in-memory SQLite DB or fake email sink).
- **Go Deeper:** Overusing Mocks couples tests to internal call sequences; Fakes and state verification survive refactoring much better.
- **Likely Follow-Up:** *What is a Spy?* A test double that wraps a real object (or stub) and records calls made to it for later assertion.
- **Common Trap:** Calling every test double a "Mock."
</details>

<details>
<summary>30. [Basic] How do Equivalence Partitioning and Boundary Value Analysis work together?</summary>

- **Concise Answer:** Equivalence Partitioning (EP) divides inputs into classes expected to behave identically and picks one representative per class to avoid redundant tests. Boundary Value Analysis (BVA) targets the exact edges between partitions (`min-1, min, min+1, max-1, max, max+1`), where off-by-one bugs cluster.
- **Go Deeper:** Using both gives maximal defect detection with minimal test-case count.
- **Likely Follow-Up:** *Give EP + BVA inputs for a percentage field `[0, 100]`.* Invalid low: `-1, -50`; Valid: `0, 1, 50, 99, 100`; Invalid high: `101, 200`.
- **Common Trap:** Testing 50 random numbers inside `[10, 90]` while skipping `0` and `100`.
</details>

<details>
<summary>31. [Intermediate] Compare Black-Box and White-Box testing. Why do we need both?</summary>

- **Concise Answer:** Black-Box testing derives cases from specifications without seeing source code (catching missing requirements and spec mismatches). White-Box testing derives cases from internal control flow to hit every branch and edge path (catching dead code, hidden error handlers, and complex boolean bugs). Neither alone is sufficient: Black-Box misses hidden internal branches, while White-Box cannot detect a *missing* feature that wasn't coded.
- **Go Deeper:** Grey-Box testing combines both—using internal knowledge (e.g., DB schema/logs) to design better black-box API tests.
- **Likely Follow-Up:** *Can White-Box testing detect an omitted `else` requirement?* No—if the developer forgot to implement a requirement entirely, 100% branch coverage of the existing code won't notice it's missing.
- **Common Trap:** Claiming unit tests are always white-box and integration tests are always black-box.
</details>

<details>
<summary>32. [Intermediate] Why is 100% Branch Coverage stronger than 100% Statement Coverage, and what is Mutation Testing?</summary>

- **Concise Answer:** An `if` statement without an `else` hits 100% Statement Coverage on a single `true` test, completely skipping the `false` path—whereas Branch Coverage forces both `true` and `false` outcomes. **Mutation Testing** goes further by injecting small faults (e.g., `>` to `>=`, `+` to `-`) to verify that your assertions actually fail when code is wrong.
- **Go Deeper:** Even 100% branch coverage is worthless if a test has no `assert` statements; mutation testing exposes assertion-free "coverage padding."
- **Likely Follow-Up:** *Why isn't Mutation Testing run on every commit?* Re-running the test suite for hundreds of mutants is slow—teams run it nightly or on critical core modules.
- **Common Trap:** Enforcing a rigid "95% line coverage" gate without reviewing assertion quality.
</details>

<details>
<summary>33. [Intermediate] What is Consumer-Driven Contract Testing and why is it critical for microservices?</summary>

- **Concise Answer:** Consumer-Driven Contract Testing (e.g., Pact) lets each API consumer publish a contract of the exact request/response fields it relies on. The provider verifies those contracts in its own CI pipeline without spinning up all consumer services—catching breaking schema changes in seconds instead of needing fragile full-stack E2E environments.
- **Go Deeper:** It turns slow, flaky multi-service integration into fast, decoupled unit-speed CI checks.
- **Likely Follow-Up:** *What happens if a provider wants to rename a JSON field?* The provider's CI fails against the consumer contract before merge, prompting a backward-compatible additive change first.
- **Common Trap:** Thinking OpenAPI schema generation alone proves consumer compatibility without verifying real consumer expectations.
</details>

<details>
<summary>34. [Advanced] How do you eliminate flakiness in an E2E browser/integration test suite?</summary>

- **Concise Answer:** Replace fixed `sleep()` calls with deterministic event/DOM waits; give every test isolated data/tenants (no shared mutable DB rows); mock or stub unreliable third-party HTTP APIs at the boundary; inject deterministic clocks; and quarantine chronically flaky tests immediately so CI stays trustworthy.
- **Go Deeper:** Running tests in parallel with random ordering exposes hidden state leakage immediately.
- **Likely Follow-Up:** *Is auto-retrying failed E2E tests in CI good or bad?* Useful as a temporary mitigation while tracking flake rates, but dangerous if it hides real race conditions.
- **Common Trap:** Increasing `sleep(5000)` to `sleep(15000)` as a "fix."
</details>

---

### Topic 6: Version Control Concepts
<details>
<summary>35. [Basic] Explain Git's four core object types (Blob, Tree, Commit, Tag).</summary>

- **Concise Answer:** A **Blob** stores raw compressed file content (no filename). A **Tree** maps filenames and permissions to Blobs and sub-Trees (like a directory). A **Commit** points to a root Tree, parent commit(s), author, timestamp, and message. An annotated **Tag** points to a specific Commit with release metadata.
- **Go Deeper:** Every object is content-addressed by its SHA hash, making the history tamper-evident and automatically deduplicated.
- **Likely Follow-Up:** *What is a Git branch internally?* Just a 40/64-character text file containing the SHA hash of the tip commit.
- **Common Trap:** Thinking Git stores file diffs per commit in its object model.
</details>

<details>
<summary>36. [Basic] Compare `git merge` and `git rebase`. What is the Golden Rule of Rebasing?</summary>

- **Concise Answer:** `git merge` preserves exact branch history by creating a 2-parent merge commit. `git rebase` replays your commits onto a new base commit, generating brand-new commit hashes and a linear history. **Golden Rule:** Never rebase commits that have already been pushed to a shared public branch.
- **Go Deeper:** Rebasing a shared branch forces teammates into divergent histories and duplicate commits.
- **Likely Follow-Up:** *When is Squash-and-Merge better than either?* When a PR has 15 messy WIP commits and you want 1 clean, revertible commit on `main`.
- **Common Trap:** Running `git rebase` on `main` or a shared release branch.
</details>

<details>
<summary>37. [Basic] How do `git revert` and `git reset` differ?</summary>

- **Concise Answer:** `git revert` creates a *new* commit that applies the inverse diff of a past commit, keeping history intact and safe for shared branches. `git reset` moves the branch pointer backward (and optionally alters staging/working files), rewriting history—safe only for unpushed local commits.
- **Go Deeper:** `--soft` keeps changes staged; `--mixed` unstages them; `--hard` discards working directory changes too.
- **Likely Follow-Up:** *How do you recover from an accidental `git reset --hard`?* Check `git reflog` for the previous `HEAD` commit hash and reset/branch back to it.
- **Common Trap:** Using `git reset --hard` + `git push --force` on `main` to undo a bug.
</details>

<details>
<summary>38. [Intermediate] How does Git's 3-way merge work internally?</summary>

- **Concise Answer:** Git finds the Lowest Common Ancestor (**merge base**) of the two branch tips in the DAG and compares the base snapshot against each tip. Changes made on only one side are applied automatically; lines modified differently on both sides (or edit/delete clashes) produce a merge conflict for human resolution.
- **Go Deeper:** Without the common ancestor, Git wouldn't know whether a line missing on one side was *deleted* by Branch A or *newly added* by Branch B.
- **Likely Follow-Up:** *What is a "criss-cross merge" problem?* When two branches merge into each other repeatedly, creating multiple Lowest Common Ancestors (Git's `ort`/`recursive` strategy handles this by creating a virtual merge base).
- **Common Trap:** Assuming Git only compares the two branch tips.
</details>

<details>
<summary>39. [Intermediate] Compare Trunk-Based Development (Trunk-Based Dev) and GitFlow.</summary>

- **Concise Answer:** GitFlow uses long-lived `main`, `develop`, `release`, and `hotfix` branches suited to scheduled versioned releases, but suffers from heavy merge conflicts and slow integration. Trunk-Based Development keeps branches tiny (<1 day) or commits straight to `main` using feature flags—enabling high-frequency CI/CD.
- **Go Deeper:** DORA research links Trunk-Based Development to elite delivery velocity and lower change failure rates.
- **Likely Follow-Up:** *When does GitFlow still make sense?* Maintaining multiple concurrent supported versions (e.g., on-prem enterprise `v3.1` and `v3.2`, or mobile apps waiting on App Store review).
- **Common Trap:** Thinking Trunk-Based Dev means committing broken code directly to `main` without CI gates.
</details>

<details>
<summary>40. [Intermediate] Explain `git fetch`, `git pull`, and `git pull --rebase`.</summary>

- **Concise Answer:** `git fetch` downloads remote commits into remote-tracking refs (`origin/main`) without altering your local branches or working files. `git pull` runs `git fetch` + `git merge`, while `git pull --rebase` runs `git fetch` + `git rebase`, avoiding noisy local merge commits when syncing unpushed work.
- **Go Deeper:** Running `git fetch` + `git diff HEAD..origin/main` lets you inspect incoming changes safely before integrating.
- **Likely Follow-Up:** *What does `--force-with-lease` do when pushing after a rebase?* It refuses the force-push if the remote branch has new commits you haven't fetched, preventing you from overwriting a teammate's push.
- **Common Trap:** Blindly using `git push --force` on shared feature branches.
</details>

<details>
<summary>41. [Advanced] You committed an AWS secret key 5 commits ago and pushed it to a feature branch. What are the exact remediation steps?</summary>

- **Concise Answer:** Step 1: **Immediately revoke and rotate the key** (assume it's compromised the instant it was pushed). Step 2: Purge it from branch history (using `git filter-repo` or interactive rebase) and force-push with `--force-with-lease`. Step 3: Add pre-commit/CI secret scanning so it cannot recur.
- **Go Deeper:** Adding a new commit that merely deletes the key leaves the secret permanently readable in prior commit history.
- **Likely Follow-Up:** *Why isn't rewriting history alone sufficient?* Clones, forks, CI caches, and automated scrapers may have already read the exposed commit.
- **Common Trap:** Forgetting to rotate the credential after cleaning Git history.
</details>

---

### Topic 7: CI/CD Concepts
<details>
<summary>42. [Basic] Distinguish Continuous Integration, Continuous Delivery, and Continuous Deployment.</summary>

- **Concise Answer:** **CI** merges code to `main` frequently and runs automated builds/tests on every push. **Continuous Delivery** keeps the packaged artifact always ready to ship to production with one manual approval click. **Continuous Deployment** removes the manual gate, shipping every green build automatically to production.
- **Go Deeper:** Continuous Deployment requires rock-solid automated tests, feature flags, and automated rollback monitoring.
- **Likely Follow-Up:** *Can you have Continuous Deployment without Continuous Integration?* No—without frequent integration and automated tests, auto-deploying would ship broken code constantly.
- **Common Trap:** Using "CI/CD" as a buzzword for "a script that builds a Docker image."
</details>

<details>
<summary>43. [Basic] Why should pipelines "Build Once, Deploy Everywhere"?</summary>

- **Concise Answer:** Rebuilding from source separately for staging and production risks dependency drift or compiler differences, invalidating staging tests. Building an immutable artifact (e.g., Docker image by SHA digest) once and injecting environment config at runtime guarantees identical code runs in every environment.
- **Go Deeper:** Follows the 12-Factor App principle of strictly separating Build, Release, and Run stages.
- **Likely Follow-Up:** *Where do environment-specific secrets live if not in the artifact?* In a secret manager or runtime environment variables injected by the orchestrator.
- **Common Trap:** Baking `.env` files into Docker images.
</details>

<details>
<summary>44. [Basic] Compare Rolling Update, Blue-Green, and Canary deployments.</summary>

- **Concise Answer:** **Rolling Update** replaces instances in batches (low cost, mixed versions live briefly). **Blue-Green** runs two full production environments and flips the load balancer atomically (2x cost, instant rollback). **Canary** shifts a small traffic percentage (1% -> 10% -> 100%) while watching SLOs (lowest user blast radius).
- **Go Deeper:** Canary is ideal for catching load-sensitive or edge-case regressions before 100% of users see them.
- **Likely Follow-Up:** *Which strategy is hardest if your database isn't backward-compatible?* All zero-downtime strategies fail if old and new versions can't share the schema during rollout/rollback.
- **Common Trap:** Assuming Blue-Green gives zero-cost instant rollback without considering database state written by Green.
</details>

<details>
<summary>45. [Intermediate] What are the four DORA metrics and why do speed and stability improve together?</summary>

- **Concise Answer:** The four DORA metrics are **Deployment Frequency**, **Lead Time for Changes** (velocity), **Change Failure Rate**, and **MTTR** (stability). Speed and stability reinforce each other because shipping smaller batches more often makes each change easier to test, review, debug, and roll back quickly.
- **Go Deeper:** Elite teams deploy on-demand multiple times/day, have <1 hour lead time, <5% CFR, and <1 hour MTTR.
- **Likely Follow-Up:** *How do Feature Flags improve MTTR?* Turning off a flag reverts a broken feature in seconds without waiting for a full CI rebuild/redeploy.
- **Common Trap:** Believing slower, larger quarterly releases are inherently "safer."
</details>

<details>
<summary>46. [Intermediate] Explain the Expand-and-Contract pattern for zero-downtime database migrations.</summary>

- **Concise Answer:** Never rename or drop a column in the same deploy as code changes, because old and new app instances run concurrently during rollout/rollback. First **expand** (add new nullable column, dual-write), then **backfill** existing rows, then switch reads to the new column, and finally **contract** (drop old column in a later release).
- **Go Deeper:** Each step is independently deployable and safely reversible.
- **Likely Follow-Up:** *How do you avoid locking a 100M-row table during `ALTER TABLE`?* Use online schema migration tools (`gh-ost`, `pt-online-schema-change`) or non-blocking Postgres operations.
- **Common Trap:** Running `ALTER TABLE RENAME COLUMN` right before a rolling deploy.
</details>

<details>
<summary>47. [Intermediate] How do Feature Flags decouple deployment from release?</summary>

- **Concise Answer:** Deployment puts new binaries onto production servers; release exposes the feature to users. Wrapping unfinished code in a disabled runtime flag lets engineers merge to `main` daily (true CI) and later roll out to 1% -> 10% -> 100% of users—or kill-switch it instantly if errors spike.
- **Go Deeper:** Clean up temporary release flags promptly after 100% rollout so dead branches don't accumulate technical debt.
- **Likely Follow-Up:** *What happens if a flag configuration service goes down?* Apps should fall back to safe default values cached locally.
- **Common Trap:** Leaving permanent `if (enable_v2)` flags everywhere for years.
</details>

<details>
<summary>48. [Advanced] How do you speed up a 40-minute CI pipeline without reducing test coverage?</summary>

- **Concise Answer:** Run lint/unit/SAST/build stages in parallel, cache language dependencies and Docker layers, shard large test suites across multiple workers, use affected-package detection in monorepos, and split slow E2E/load tests into a post-merge or merge-queue stage while keeping PR feedback under 5–10 minutes.
- **Go Deeper:** Using a **Merge Queue** (like GitHub Merge Queue) batches and tests sequential PRs against `main` without blocking local developer iteration.
- **Likely Follow-Up:** *What is the danger of running E2E tests only nightly?* Multiple PRs land between runs, making blame and rollback slow.
- **Common Trap:** Disabling integration tests to hit an arbitrary 2-minute CI target.
</details>

---

### Topic 8: Estimation & Project Management
<details>
<summary>49. [Basic] Explain PERT 3-point estimation and why variances add instead of standard deviations.</summary>

- **Concise Answer:** PERT computes expected duration as $E = (O + 4M + P)/6$ and task standard deviation as $\sigma = (P - O)/6$, capturing asymmetric right-skewed risk. For sequential tasks, variances add ($\sigma_{\text{total}} = \sqrt{\sum \sigma_i^2}$) because independent optimistic/pessimistic surprises partially cancel out rather than all hitting worst-case simultaneously.
- **Go Deeper:** This gives a 68% confidence range ($E \pm 1\sigma$) and 95% range ($E \pm 2\sigma$).
- **Likely Follow-Up:** *What if tasks are NOT independent (e.g., all depend on one flaky third-party API)?* Then variances understate risk—model the shared dependency explicitly.
- **Common Trap:** Summing $\sigma_1 + \sigma_2 + \sigma_3$ directly.
</details>

<details>
<summary>50. [Basic] What is the Critical Path Method (CPM) and what does Slack mean?</summary>

- **Concise Answer:** CPM finds the longest-duration chain of dependent tasks in a project DAG, which sets the minimum possible project completion time. **Slack (Float)** is how much a task can slip without delaying the project; Critical Path tasks have **zero slack**.
- **Go Deeper:** Computed via Forward Pass ($ES, EF$) and Backward Pass ($LS, LF$), where $\text{Slack} = LS - ES$.
- **Likely Follow-Up:** *If a non-critical task has 4 days of slack and slips by 6 days, what happens?* The project slips by 2 days and that task's chain becomes the new Critical Path.
- **Common Trap:** Thinking the Critical Path is the path with the most tasks rather than the longest total duration.
</details>

<details>
<summary>51. [Basic] Why does Brooks's Law hold true on late software projects?</summary>

- **Concise Answer:** Adding engineers to an already-late project slows it further because existing engineers must pause work to onboard newcomers, and communication overhead scales quadratically as $\frac{n(n-1)}{2}$ channels.
- **Go Deeper:** It's sharpest when tasks are tightly coupled and sequential ("nine women can't make a baby in one month").
- **Likely Follow-Up:** *What should a manager do instead when a project is behind?* Cut non-critical scope, remove blockers, or add specialists *only* to cleanly decoupled workstreams early on.
- **Common Trap:** Assuming 2x headcount = 0.5x calendar time.
</details>

<details>
<summary>52. [Intermediate] What is the Cone of Uncertainty and how should you communicate early estimates?</summary>

- **Concise Answer:** At initial concept, estimates can be off by up to **4x** (0.25x to 4x) because requirements and architecture are still fluid; accuracy narrows as decisions solidify. Communicate early estimates as wide **ranges** (e.g., "4–12 weeks") and narrow them after discovery spikes.
- **Go Deeper:** Giving a fake precise number ("37 days") early anchors stakeholders to an impossible expectation.
- **Likely Follow-Up:** *What shrinks the Cone fastest?* Prototyping the riskiest unknowns and locking down MVP scope.
- **Common Trap:** Confusing an early rough-order-of-magnitude (ROM) estimate with a binding deadline.
</details>

<details>
<summary>53. [Intermediate] Explain Basic COCOMO's modes (Organic, Semi-Detached, Embedded) and its main limitation.</summary>

- **Concise Answer:** COCOMO estimates Effort $= a(\text{KLOC})^b$ and Duration $= c(\text{Effort})^d$ across Organic (small, familiar), Semi-Detached (mixed), and Embedded (tight hardware/regulatory constraints, $b=1.20$ nonlinear penalty). Its main limitation is relying on **KLOC**, which is hard to predict upfront and meaningless in modern library/cloud-heavy codebases.
- **Go Deeper:** Notice $d \approx 0.32\text{–}0.38$, showing calendar time scales sub-linearly with effort—confirming Brooks's Law mathematically.
- **Likely Follow-Up:** *What replaced KLOC in COCOMO II?* Function Points and Object Points, though Agile teams largely use relative story points and historical throughput.
- **Common Trap:** Assuming COCOMO effort scales linearly with KLOC ($b > 1$ means larger systems cost *more* per line).
</details>

<details>
<summary>54. [Advanced] Compare Crashing vs. Fast-Tracking when compressing a project schedule.</summary>

- **Concise Answer:** **Crashing** adds resources/cost specifically to Critical Path tasks to shorten them (increasing budget and risking Brooks's Law). **Fast-Tracking** overlaps tasks originally planned sequentially, like starting frontend work against mocked APIs before backend finishes (no extra headcount, but high rework risk if contracts change).
- **Go Deeper:** Crashing non-critical tasks wastes money because they already have slack.
- **Likely Follow-Up:** *What is usually better than both?* Scope reduction (shipping a smaller MVP on time without sacrificing quality).
- **Common Trap:** Fast-tracking tightly coupled tasks without locking API contracts first.
</details>

---

### Topic 9: Code Quality & Reviews
<details>
<summary>55. [Basic] What should a code reviewer focus on vs. what should be automated?</summary>

- **Concise Answer:** Automate formatting, import sorting, lint rules, type checks, and basic security scans (SAST) in CI. Human reviewers should focus on correctness, edge cases, architectural fit, readability, naming clarity, and whether tests meaningfully verify behavior.
- **Go Deeper:** Checking the tests and PR description first clarifies the author's intent before reading implementation details.
- **Likely Follow-Up:** *How do you signal non-blocking feedback?* Prefix comments with `nit:` or `suggestion:` (Conventional Comments).
- **Common Trap:** Spending 20 minutes arguing about whitespace or bracket placement in PR comments.
</details>

<details>
<summary>56. [Basic] Define Cyclomatic Complexity and how to reduce it.</summary>

- **Concise Answer:** Cyclomatic Complexity ($M = 1 + \text{decision points}$) counts independent execution paths through a function. Reduce high complexity ($M > 10\text{–}15$) by extracting cohesive helper functions, using early-return guard clauses, or replacing `if/else` chains with lookup maps or polymorphism.
- **Go Deeper:** $M$ also gives the minimum number of test cases needed for full branch coverage.
- **Likely Follow-Up:** *How does Cognitive Complexity improve on Cyclomatic Complexity?* It penalizes nested loops/conditionals heavily, matching human mental effort.
- **Common Trap:** Confusing Cyclomatic Complexity with Big-O runtime complexity.
</details>

<details>
<summary>57. [Intermediate] Why does PR size correlate inversely with defect detection?</summary>

- **Concise Answer:** Reviewer attention and working memory degrade rapidly past ~200–400 LOC; giant 1,500-line PRs trigger fatigue and "LGTM" rubber-stamping, letting subtle bugs slip through. Small, focused PRs get faster, deeper reviews and are trivial to revert.
- **Go Deeper:** Use stacked PRs or feature flags to land large features in small, reviewable increments.
- **Likely Follow-Up:** *What if a PR has 1,000 lines of auto-generated code?* Put generated files in a separate PR from hand-written business logic.
- **Common Trap:** Telling reviewers to "just spend 3 hours reading the giant PR."
</details>

<details>
<summary>58. [Intermediate] Compare SAST, DAST, and SCA in a CI quality gate.</summary>

- **Concise Answer:** **SAST** scans source/bytecode statically for insecure patterns (SQLi, hardcoded secrets); **DAST** probes a running app externally for runtime/config flaws; **SCA** (Software Composition Analysis) audits third-party dependencies for known CVEs and license issues.
- **Go Deeper:** Together they provide defense-in-depth across your code, your dependencies, and your deployed runtime.
- **Likely Follow-Up:** *Which has more false positives?* SAST typically has more false positives than DAST, requiring rule tuning.
- **Common Trap:** Running SAST only and ignoring vulnerable third-party libraries (Log4j-style risk).
</details>

<details>
<summary>59. [Intermediate] What is Bus Factor and how do engineering practices improve it?</summary>

- **Concise Answer:** Bus Factor is the minimum number of team members whose sudden absence would stall a project due to unshared knowledge. Improve it via mandatory peer code reviews, rotating reviewers, pair programming, runbooks, and Architecture Decision Records (ADRs).
- **Go Deeper:** A Bus Factor of 1 on a critical service (e.g., billing or auth) is a major operational risk.
- **Likely Follow-Up:** *Can strict single-person CODEOWNERS hurt Bus Factor?* Yes—it creates a knowledge silo and review bottleneck; prefer team-level owners.
- **Common Trap:** Assuming a 50-page stale onboarding doc fixes Bus Factor.
</details>

<details>
<summary>60. [Advanced] How do you introduce strict linting and formatting into a 5-year-old legacy repo without breaking `git blame`?</summary>

- **Concise Answer:** Run the formatter once in a dedicated, standalone commit (no logic changes), record that commit SHA in a `.git-blame-ignore-revs` file (supported natively by Git and GitHub), and then enforce formatting on all future PRs in CI.
- **Go Deeper:** For linters with noisy existing violations, enforce new lint rules only on *changed lines/files* initially and burn down old warnings incrementally.
- **Likely Follow-Up:** *Why separate formatting from logic commits?* Mixing 500 formatting diffs with a 3-line bug fix makes code review impossible.
- **Common Trap:** Turning on 200 strict lint rules at once and blocking every PR for a week.
</details>

---

### Topic 10: Maintenance & Technical Debt
<details>
<summary>61. [Basic] Name and give examples of the 4 types of Software Maintenance (ISO 14764).</summary>

- **Concise Answer:** **Corrective** (fixing bugs, e.g., null check crash), **Adaptive** (adjusting to new OS/API/compliance, e.g., Python 3.12 upgrade), **Perfective** (enhancing features or performance, e.g., caching), and **Preventive** (refactoring and adding tests to lower future risk).
- **Go Deeper:** Maintenance typically consumes 60–80% of total software lifecycle cost, with Perfective and Adaptive taking the bulk.
- **Likely Follow-Up:** *Which type is dependency security patching?* Adaptive (or Preventive if proactively hardening before an exploit).
- **Common Trap:** Thinking maintenance only means fixing bugs.
</details>

<details>
<summary>62. [Basic] Explain Technical Debt using the financial principal-and-interest metaphor.</summary>

- **Concise Answer:** Taking a shortcut to ship faster is borrowing **principal**; the extra time every future feature takes because of that messy code is ongoing **interest**. Paying down principal (refactoring) eliminates future interest, whereas ignoring it compounds until velocity stalls.
- **Go Deeper:** Unlike reckless sloppy code, *prudent deliberate* debt is a conscious trade-off made to hit a critical deadline with a repayment plan.
- **Likely Follow-Up:** *Why isn't "zero tech debt" optimal?* Over-engineering everything before product-market fit wastes time on code that may be deleted.
- **Common Trap:** Labeling incompetence or lack of tests as "strategic tech debt."
</details>

<details>
<summary>63. [Basic] What is Refactoring, and why are tests required first?</summary>

- **Concise Answer:** Refactoring restructures internal code (extracting methods, renaming, decoupling) to improve clarity and maintainability **without changing external behavior**. Automated tests are required beforehand to prove that behavior remained identical after each small edit.
- **Go Deeper:** Keep refactoring commits separate from feature/bugfix commits so regressions are easy to bisect.
- **Likely Follow-Up:** *What if the legacy module has zero tests?* Write high-level characterization tests around its current inputs/outputs before refactoring internals.
- **Common Trap:** Changing business logic during a "refactor" and breaking production silently.
</details>

<details>
<summary>64. [Intermediate] Explain Martin Fowler's Technical Debt Quadrant.</summary>

- **Concise Answer:** Fowler categorizes debt along **Reckless vs. Prudent** and **Deliberate vs. Inadvertent**: e.g., *Prudent-Deliberate* ("Ship now for the deadline, refactor next sprint"), *Prudent-Inadvertent* ("Now that we built it, we see a better design"), *Reckless-Deliberate* ("No time for design/tests"), and *Reckless-Inadvertent* ("What's layering?").
- **Go Deeper:** Most healthy teams still incur *Prudent-Inadvertent* debt simply because domain understanding grows as you build.
- **Likely Follow-Up:** *Which quadrant is actually healthy?* Prudent-Deliberate (when repaid) and Prudent-Inadvertent (inevitable learning).
- **Common Trap:** Assuming all tech debt is Reckless-Deliberate.
</details>

<details>
<summary>65. [Intermediate] How do you prioritize which Technical Debt to pay down first?</summary>

- **Concise Answer:** Prioritize by **Hotspots (Change Frequency $\times$ Complexity/Defect Rate)**, not code ugliness. A tangled module edited 20 times a month costs massive ongoing interest and should be refactored first; an ugly stable script touched once every 3 years costs near-zero interest.
- **Go Deeper:** Extract file churn from `git log` and cross-reference with Cyclomatic Complexity or incident postmortems.
- **Likely Follow-Up:** *How do you justify debt paydown to non-technical stakeholders?* Quantify the interest in engineering days lost, incident frequency, or slower feature lead time.
- **Common Trap:** Refactoring low-churn code just because it uses an older syntax.
</details>

<details>
<summary>66. [Intermediate] Explain the Strangler Fig Pattern and why it beats a Big-Bang Rewrite.</summary>

- **Concise Answer:** The Strangler Fig Pattern routes traffic via a proxy/gateway to incrementally replace a legacy system slice by slice—delivering production value early with easy per-endpoint rollback. Big-bang rewrites almost always fail because they miss years of undocumented legacy edge cases while starving the business of new features.
- **Go Deeper:** Data synchronization (dual-writes or Change Data Capture) is the key architectural challenge during migration.
- **Likely Follow-Up:** *How do you verify the new slice matches legacy behavior?* Use **shadow/dark traffic** (mirroring read requests to both and comparing diffs).
- **Common Trap:** Sharing mutable database tables directly between old and new systems without clear ownership.
</details>

<details>
<summary>67. [Advanced] What are Lehman's Laws of Software Evolution and what do they imply for architecture?</summary>

- **Concise Answer:** Lehman's Laws state that real-world software must continually adapt or become progressively less useful (Law of Continuing Change), and as it evolves, its complexity increases unless active work is done to simplify it (Law of Increasing Complexity). Architecturally, this means continuous preventive refactoring and modular boundaries are mandatory survival costs, not optional polish.
- **Go Deeper:** Without complexity-reduction budgets, every system naturally drifts toward a "Big Ball of Mud."
- **Likely Follow-Up:** *How do teams operationalize complexity control?* Boy Scout Rule, 15–20% tech-health capacity, and automated fitness functions in CI.
- **Common Trap:** Treating software as "finished" after v1.0 launch.
</details>

<details>
<summary>68. [Advanced] What is an Architecture Decision Record (ADR) and why does it prevent accidental regressions years later?</summary>

- **Concise Answer:** An ADR is a concise, version-controlled Markdown document stored in the repo capturing *context, decision, alternatives considered, and consequences*. Years later, future maintainers understand *why* a seemingly odd constraint or pattern exists (avoiding Chesterton's Fence mistakes) before ripping it out.
- **Go Deeper:** Keep ADRs immutable—if a decision changes, write a new ADR that supersedes the old one rather than overwriting history.
- **Likely Follow-Up:** *When should you write an ADR?* For hard-to-reverse choices: database selection, auth protocols, messaging patterns, or API versioning.
- **Common Trap:** Writing giant unmaintained wiki pages instead of short repo-colocated ADRs.
</details>

---
**Navigation:** [Module Index](../README.md) | [Cheatsheets](../11-cheatsheets/README.md)
