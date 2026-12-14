# UML and Software Design Basics

> **Summary:** Software design organizes systems into modular, maintainable structures using high cohesion and low coupling, visualized through Unified Modeling Language (UML) diagrams such as Class, Sequence, State, and Component diagrams.

| Attribute | Details |
| :--- | :--- |
| **Subject** | SE |
| **Level** | Intermediate |
| **Prerequisites** | [02 — Requirements Engineering](./02-requirements-engineering.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
**Software Design** translates requirements into blueprints at two levels:
- **High-Level Design (HLD / Architecture):** System boundaries, services, components, data stores, and communication protocols.
- **Low-Level Design (LLD / Detailed Design):** Classes, interfaces, algorithms, data structures, and state transitions.

**Unified Modeling Language (UML)** is a standardized visual notation for modeling software systems across two categories:
1. **Structural Diagrams (static):** Class, Component, Deployment, Object.
2. **Behavioral Diagrams (dynamic):** Sequence, State Machine, Activity, Use Case.

Two foundational design quality metrics govern modularity:
- **Cohesion:** How strongly related the responsibilities inside a *single* module are (aim for **high cohesion**).
- **Coupling:** How strongly *different* modules depend on each other's internals (aim for **low/loose coupling**).

## 2. Why It Exists
Jumping straight into code on non-trivial systems creates "big balls of mud":
1. **Shared mental model:** A 1-page diagram communicates interactions faster than 2,000 lines of code.
2. **Change isolation:** High cohesion + low coupling ensures modifying one feature does not break five unrelated modules.
3. **Early flaw detection:** Sequence and state diagrams expose race conditions, missing error states, and circular dependencies before implementation.

## 3. Intuition & Analogy
Think of a **modern desktop PC**:
- Each component (CPU, GPU, RAM, SSD) has **high cohesion**: the SSD only handles storage, the GPU only handles rendering—not half-storage, half-audio.
- Components have **low coupling**: they connect through standardized slots (PCIe, SATA, DDR5). You can upgrade your GPU without desoldering your CPU.
- **UML** is the set of engineering blueprints: a **Component diagram** shows how motherboard slots connect; a **Sequence diagram** traces a frame from SSD -> RAM -> CPU -> GPU -> Monitor; a **State diagram** shows the power states (Off -> Boot -> Active -> Sleep).

## 4. How It Works
### 1. Class Diagram (Static Structure & Relationships)
```mermaid
classDiagram
    class Order {
        +UUID id
        +Money total
        +place()
    }
    class OrderItem {
        +UUID sku
        +int qty
    }
    class PaymentGateway {
        <<interface>>
        +charge(amount) bool
    }
    class StripeGateway {
        +charge(amount) bool
    }
    Order "1" *-- "1..*" OrderItem : composition
    Order --> PaymentGateway : uses
    StripeGateway ..|> PaymentGateway : implements
```
- **Association (`-->`):** General "uses/knows" link.
- **Aggregation (`o--`):** "Has-a" where parts can outlive the whole (e.g., `Department o-- Professor`).
- **Composition (`*--`):** Strong "owns-a" lifecycle dependency; deleting `Order` deletes its `OrderItem`s.
- **Inheritance (`--|>`) vs. Realization (`..|>`):** Extending a base class vs. implementing an interface.

### 2. Sequence Diagram (Time-Ordered Interactions)
```mermaid
sequenceDiagram
    actor User
    participant API as OrderService
    participant Pay as PaymentGateway
    User->>API: POST /orders
    API->>Pay: charge(amount)
    Pay-->>API: 200 OK (txId)
    API-->>User: 201 Created
```

### 3. State Machine Diagram (Lifecycle Transitions)
```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Paid : payment_succeeded
    Pending --> Cancelled : user_cancelled
    Paid --> Shipped : carrier_picked_up
    Shipped --> Delivered : confirmed
    Delivered --> [*]
```

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cohesion** | Degree to which elements inside a module belong together and serve a single responsibility. |
| **Coupling** | Degree of interdependence between separate modules; lower coupling improves maintainability. |
| **Composition** | Strong ownership relationship where child lifecycle is tied to parent lifecycle. |
| **Aggregation** | Weak "has-a" relationship where child objects can exist independently of the parent. |
| **Modularity** | Dividing a system into discrete, interchangeable components with clear interfaces. |
| **Information Hiding** | Concealing internal data structures/implementation behind a stable public interface (Parnas, 1972). |
| **Fan-In / Fan-Out** | Fan-in = modules calling this module (reuse); Fan-out = modules called by this module (complexity/dependency). |

## 6. Worked Example / Numerical
**Quantifying Coupling & Cohesion (Design Evaluation)**
Suppose an `OrderManager` class has:
- **6 methods:** `createOrder()`, `calculateTax()`, `chargeCard()`, `sendEmail()`, `renderPdfInvoice()`, `connectToPostgres()`.
- **Fan-out = 5** external subsystems (DB driver, SMTP, Stripe SDK, PDF library, Tax API).

If you change the PDF library or SMTP provider, `OrderManager` must be modified and retested—**low cohesion** (coincidental/logical grouping) and **high coupling**.

**Refactored Design:**
Split into 4 cohesive modules behind interfaces: `OrderService` (orchestration, fan-out = 3 interfaces), `TaxCalculator`, `PaymentGateway` (interface), `NotificationService` (interface). Now swapping `StripeGateway` for `AdyenGateway` touches **0 lines** of `OrderService`.

## 7. Advantages, Disadvantages & Trade-Offs
- **UML Advantages:** Universal industry notation, clarifies complex concurrency (Sequence) and edge-case transitions (State), great for onboarding and design reviews.
- **UML Disadvantages:** Heavyweight diagrams rot quickly if treated as mandatory bureaucracy; over-diagramming trivial CRUD wastes time.
- **Modularity Trade-Off:** Too little modularity creates monolith spaghetti; *excessive* micro-splitting creates indirection, network/call overhead, and harder debugging.

## 8. Comparison Table
| UML Diagram | Category | Primary Question Answered | Best Used When |
| :--- | :--- | :--- | :--- |
| **Class Diagram** | Structural | What are the entities, attributes, and relationships? | Designing OOP domain models / LLD |
| **Component Diagram** | Structural | How are subsystems/services wired via interfaces? | High-level architecture & module boundaries |
| **Sequence Diagram** | Behavioral | In what order do objects/services exchange messages? | API flows, auth handshakes, distributed calls |
| **State Diagram** | Behavioral | What states can an entity be in and what triggers transitions? | Order lifecycles, payment states, protocols |
| **Use Case Diagram** | Behavioral | Who interacts with the system and for what goals? | Scoping functional requirements with stakeholders |

## 9. Real-World Usage
- **C4 Model + Mermaid:** Modern teams rarely draw exhaustive UML; instead they use lightweight **C4 diagrams** (Context, Container, Component, Code) alongside **Mermaid** Sequence and State diagrams embedded directly in Markdown PRs and RFCs.
- **SOLID & Design Patterns:** Cohesion and coupling are the theoretical foundation behind SOLID (SRP = high cohesion; DIP = low coupling). For implementation patterns, see `../../08-solid-design-patterns/`.

## 10. Common Misconceptions
1. **"High cohesion means putting everything related to 'User' in one giant `UserManager` class."** — That creates a God Class; high *functional* cohesion means one focused responsibility (e.g., `UserAuthenticator` vs. `UserProfileRepository`).
2. **"Zero coupling is the goal."** — Modules with zero coupling cannot communicate or form a system; the goal is *loose* coupling via stable abstractions/interfaces.
3. **"Composition and Inheritance are interchangeable."** — Inheritance creates tight compile-time coupling to parent internals; prefer composition ("has-a") unless a true behavioral "is-a" contract holds.

## 11. Quick Revision
- **High Cohesion** = focused single responsibility inside a module; **Low Coupling** = minimal dependency on other modules' internals.
- **Structural UML:** Class, Component, Deployment. **Behavioral UML:** Sequence, State, Activity, Use Case.
- **Composition (`*--`)** owns child lifecycle; **Aggregation (`o--`)** shares independent children.
- **Information Hiding (Parnas):** Hide what is likely to change behind stable interfaces.
- **1-Minute Spoken Interview Answer:** "Good software design centers on high cohesion—keeping each module focused on a single responsibility—and low coupling—minimizing how much modules depend on each other's internal implementation. We visualize these designs with UML: structural diagrams like Class and Component diagrams show static entities and boundaries, while behavioral diagrams like Sequence and State diagrams capture message ordering and lifecycle transitions. In practice, teams pair lightweight Sequence and State diagrams in design docs with SOLID principles so systems stay easy to test, change, and scale."

## 12. Interview Questions with Answers
<details>
<summary>1. [Basic] Explain Coupling and Cohesion. Which should be high and which should be low?</summary>

- **Concise Answer (2–5 sentences):** Cohesion measures how closely related the responsibilities inside a single module are, while coupling measures how strongly separate modules depend on one another. You want **high cohesion** (each module does one well-defined job) and **low coupling** (modules interact through clean interfaces without knowing internal details). Together, they localize changes and make unit testing straightforward.
- **Go Deeper:** Classic cohesion levels run from worst to best: Coincidental -> Logical -> Temporal -> Procedural -> Communicational -> Sequential -> Functional.
- **Likely Follow-Up:** *How do you spot tight coupling in code?* Changing one class forces edits or mock setups across many unrelated classes.
- **Common Trap:** Mixing up the two terms and saying "high coupling, low cohesion."
</details>

<details>
<summary>2. [Basic] What is the difference between Aggregation and Composition in UML?</summary>

- **Concise Answer (2–5 sentences):** Both represent a "has-a" relationship, but they differ in ownership and lifecycle. In **Aggregation** (hollow diamond), the child can exist independently of the parent—like a `Team` and its `Player`s. In **Composition** (filled diamond), the parent owns the child's lifecycle, so destroying the parent destroys the children—like an `Order` and its `OrderItem`s.
- **Go Deeper:** In code, composition often means the parent creates or exclusively owns the child instances, whereas aggregation typically receives references via dependency injection.
- **Likely Follow-Up:** *Which relationship is tighter coupling?* Composition is tighter because of lifecycle ownership, though both are looser than inheritance.
- **Common Trap:** Swapping the hollow and filled diamond symbols.
</details>

<details>
<summary>3. [Basic] When would you draw a Sequence diagram versus a State diagram?</summary>

- **Concise Answer (2–5 sentences):** Draw a **Sequence diagram** to show *how multiple actors or services collaborate over time* to complete a scenario (e.g., an OAuth2 login flow). Draw a **State diagram** to model the *complete lifecycle of a single entity* and all valid transitions, guards, and error states (e.g., an Order moving from `Pending` -> `Paid` -> `Shipped` -> `Refunded`).
- **Go Deeper:** Sequence diagrams excel at spotting chatty network calls; State diagrams excel at catching illegal transitions (like shipping a cancelled order).
- **Likely Follow-Up:** *Can a Sequence diagram show conditional branches?* Yes, using `alt`/`else` and `opt` combined fragments.
- **Common Trap:** Using a Class diagram to explain runtime execution order.
</details>

<details>
<summary>4. [Intermediate] What is the difference between High-Level Design (HLD) and Low-Level Design (LLD)?</summary>

- **Concise Answer (2–5 sentences):** High-Level Design defines the macro architecture—services, databases, caches, message queues, API contracts, and how data flows across network boundaries to satisfy NFRs. Low-Level Design zooms into a single service or module, specifying classes, interfaces, design patterns, schema tables, and algorithms.
- **Go Deeper:** HLD typically uses Component/Deployment/C4 diagrams; LLD uses Class, Sequence, and State diagrams.
- **Likely Follow-Up:** *Which comes first?* HLD establishes boundaries and contracts first, then teams iterate on LLD per service.
- **Common Trap:** Jumping into class fields and getter/setter methods during an HLD system design discussion.
</details>

<details>
<summary>5. [Intermediate] Why is "Prefer Composition over Inheritance" a core design rule?</summary>

- **Concise Answer (2–5 sentences):** Inheritance exposes parent implementation details to subclasses, creating tight coupling where a change in the base class can silently break subclasses (the fragile base class problem), and most languages restrict single inheritance. Composition delegates behavior to injected interfaces at runtime, allowing flexible swapping and easier unit testing.
- **Go Deeper:** Use inheritance only for true behavioral subtyping (Liskov Substitution Principle) or framework-mandated hierarchies; use composition for code reuse.
- **Likely Follow-Up:** *Which design pattern exemplifies composition over inheritance?* The Strategy or Decorator pattern.
- **Common Trap:** Claiming inheritance should never be used anywhere.
</details>

<details>
<summary>6. [Intermediate] What is Parnas's "Information Hiding" principle and why does it still matter?</summary>

- **Concise Answer (2–5 sentences):** Introduced by David Parnas in 1972, information hiding states that each module should encapsulate a design decision that is likely to change (like a storage format or third-party vendor) behind a stable interface. If that decision changes later, only that module needs modification, leaving callers untouched.
- **Go Deeper:** Information hiding is distinct from *syntax-level* `private` keywords; exposing raw DB rows through getters still leaks the storage decision.
- **Likely Follow-Up:** *How does this relate to microservices?* Services should hide their internal database schema behind versioned APIs rather than sharing tables.
- **Common Trap:** Equating information hiding with simply making fields `private` while still leaking internal types.
</details>

<details>
<summary>7. [Advanced] What are the types of Coupling from worst to best, and how do you reduce tight coupling?</summary>

- **Concise Answer (2–5 sentences):** From worst to best: Content coupling (modifying another module's internals) -> Common coupling (shared global state) -> Control coupling (passing flags that dictate internal branching) -> Stamp coupling (passing whole structs when one field is needed) -> Data coupling (passing only needed primitives/DTOs). You reduce coupling using dependency inversion, narrow interfaces, DTOs, and event-driven decoupling.
- **Go Deeper:** Even in microservices, "shared database" is Common coupling across service boundaries and causes deployment lockstep.
- **Likely Follow-Up:** *How do domain events reduce coupling?* A publisher emits `OrderPlaced` without knowing which downstream services (email, analytics, inventory) subscribe.
- **Common Trap:** Passing a giant `Context` or `Config` god-object everywhere and calling it loose coupling.
</details>

<details>
<summary>8. [Advanced] How do you design a state machine in code so illegal state transitions are impossible or caught early?</summary>

- **Concise Answer (2–5 sentences):** First, model all valid states, events, and transitions explicitly in a UML State diagram. In code, centralize transitions in an explicit transition table or State pattern rather than scattered `if/else` status checks, and enforce atomic compare-and-set updates in the database (`UPDATE orders SET status='SHIPPED' WHERE id=? AND status='PAID'`).
- **Go Deeper:** In strongly typed languages, encoding states as distinct types/enums prevents invalid method calls at compile time.
- **Likely Follow-Up:** *Why is the `WHERE status='PAID'` guard critical?* It prevents race conditions when two concurrent requests (e.g., `cancel` and `ship`) arrive simultaneously.
- **Common Trap:** Allowing arbitrary `order.setStatus(...)` setters from anywhere in the codebase.
</details>

## 13. Practice Problems with Solutions
**Problem 1:** A `ReportGenerator` class reads directly from a global `AppConfig` singleton, queries SQL tables inline, formats HTML strings, and writes files to `/tmp`. Identify the cohesion and coupling issues and propose a refactored module split.
- **Solution:**
  - *Issues:* Low cohesion (data access + formatting + I/O in one class), Common coupling (`AppConfig` global), Stamp/Data coupling to filesystem and SQL.
  - *Refactor:* Inject config values via constructor; split into `ReportRepository` (data), `HtmlReportFormatter` (formatting), and `ReportStorage` (I/O) behind interfaces.

**Problem 2:** Draw/list the transitions for a `PullRequest` state machine with states `Draft`, `Open`, `ChangesRequested`, `Approved`, `Merged`, `Closed`.
- **Solution:** `Draft -> Open (publish)`, `Open -> ChangesRequested (request_changes)`, `Open -> Approved (approve)`, `ChangesRequested -> Open (push_commit)`, `Approved -> Merged (merge)`, `Draft/Open/ChangesRequested/Approved -> Closed (close)`. `Merged` and `Closed` are terminal states (or `Closed -> Open` via `reopen`).

## 14. Further Reading
- [OMG Unified Modeling Language (UML) Specification](https://www.omg.org/spec/UML/)
- [Martin Fowler — UML Distilled (Overview & Modes)](https://martinfowler.com/bliki/UmlMode.html)
- [The C4 Model for Visualising Software Architecture](https://c4model.com/)

---
**Navigation:** [Previous: Requirements Engineering](./02-requirements-engineering.md) | [Module Index](./README.md) | [Next: Software Testing Levels & Techniques](./04-software-testing-levels-and-techniques.md)
