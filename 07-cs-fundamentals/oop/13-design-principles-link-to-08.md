# Design Principles & Link to SOLID / Design Patterns

> **Summary:** Good OOP relies on foundational design principles—low coupling, high cohesion, Tell-Don't-Ask, Law of Demeter, SOLID, and GoF design patterns—which are covered in full problem-first depth in the sibling `08-solid-design-patterns/` curriculum.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [12 - Equality and Hashing](./12-equality-and-hashing-concept.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–20 min |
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
Knowing OOP syntax (`class`, `extends`, `interface`) is only half the skill; **OOP design principles** guide *how* you structure classes so code stays maintainable as requirements change:
- **High Cohesion & Low Coupling:** Keep related responsibilities together in one module (high cohesion) while minimizing dependencies between modules (low coupling).
- **SOLID Principles (S, O, L, I, D):** Five core principles for class and interface design.
- **Design Patterns (GoF — Creational, Structural, Behavioral):** Proven reusable solutions to recurring object-design problems.
- **Clean OOP Heuristics:** DRY, KISS, YAGNI, Tell-Don't-Ask, and Law of Demeter.

> **Curriculum Cross-Link:** To avoid duplication, full problem-first deep dives, runnable Java/TypeScript/Python code, and pattern selection guides live in our dedicated **[SOLID, Design Principles & Design Patterns Curriculum](../../08-solid-design-patterns/README.md)**.

---

## 2. Why It Exists
Without design principles, OOP codebases quickly rot into **Big Balls of Mud**:
1. **God Objects:** A single `OrderManager` class with 3,000 lines doing validation, DB SQL, email formatting, and PDF rendering.
2. **Rigidity & Fragility:** Changing a tax rule breaks unrelated invoice printing code.
3. **Train-Wreck Chains:** `user.getAccount().getWallet().getCurrency().getSymbol()` couples callers to four internal object layers.

---

## 3. Intuition & Analogy
Think of **modular kitchen appliances** vs. a **wired-together custom contraption**:
- **High Cohesion:** A blender blends; a toaster toasts. Each appliance has one focused purpose.
- **Low Coupling:** Both plug into a standard wall outlet (interface). If your toaster breaks, you unplug it and plug in a new one without rewiring your house's electrical panel.

---

## 4. How It Works
```mermaid
flowchart LR
    OOP["OOP Mechanics (00–12)"] --> Principles["Core Principles: Cohesion, Coupling, Tell-Don't-Ask, LoD"]
    Principles --> SOLID["SOLID (SRP, OCP, LSP, ISP, DIP)"]
    SOLID --> Patterns["GoF Patterns (Creational, Structural, Behavioral)"]
    Patterns --> Deep["Full Track: 08-solid-design-patterns/"]
```

Quick map to **[`08-solid-design-patterns/`](../../08-solid-design-patterns/README.md)**:
- **SOLID Principles:** `02-solid-principles/` (SRP, OCP, LSP, ISP, DIP)
- **General Design Principles:** `03-design-principles/` (DRY, KISS, YAGNI, Law of Demeter, Tell-Don't-Ask, GRASP)
- **Creational Patterns:** `05-creational-patterns/` (Factory, Abstract Factory, Builder, Singleton, Prototype)
- **Structural Patterns:** `06-structural-patterns/` (Adapter, Bridge, Composite, Decorator, Facade, Proxy)
- **Behavioral Patterns:** `07-behavioral-patterns/` (Strategy, Observer, Command, State, Template Method)

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Cohesion** | How closely related and focused the responsibilities of a single class/module are (higher is better). |
| **Coupling** | The degree of interdependence between two classes/modules (lower is better). |
| **SOLID** | Acronym for Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion. |
| **Tell, Don't Ask** | Heuristic advising you to tell an object to perform an action rather than querying its state and acting on its behalf. |
| **Law of Demeter (LoD)** | "Only talk to your immediate friends"—avoid chaining calls through nested internal objects (`a.getB().getC().doX()`). |
| **Dependency Inversion (DIP)** | High-level business policy should depend on abstractions (interfaces), not concrete low-level details. |

---

## 6. Worked Example / Numerical
Apply **Tell, Don't Ask** and **Law of Demeter** to a wallet deduction:

```pseudo
// BEFORE: Violates Tell-Don't-Ask & Law of Demeter
function checkout(customer, amount):
    wallet = customer.getAccount().getWallet()
    if wallet.getBalance() >= amount:
        wallet.setBalance(wallet.getBalance() - amount)
    else:
        throw Error("Insufficient funds")
```

**Refactored (Tell, Don't Ask + Low Coupling):**
```pseudo
// AFTER: Caller tells Customer; Customer delegates to Wallet; Wallet enforces invariant
class Wallet:
    private balance: Decimal
    public debit(amount: Decimal):
        if amount > this.balance: throw Error("Insufficient funds")
        this.balance -= amount

class Customer:
    private wallet: Wallet
    public pay(amount: Decimal):
        this.wallet.debit(amount)

// Caller:
customer.pay(amount)
```
Now `checkout()` doesn't know `Customer` even *has* an `Account` or `Wallet`! If `Wallet` later adds overdraft rules or audit logging, `checkout()` needs zero edits.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Principle / Practice | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **SOLID & Interfaces** | Easy to extend, test, and swap implementations. | Over-applying interfaces to every single class adds indirection (YAGNI). |
| **Design Patterns** | Shared vocabulary among engineers; proven trade-offs. | "Patternitis"—forcing Singleton or AbstractFactory where a simple function or constructor suffices. |
| **Low Coupling / LoD** | Changes stay localized; fewer ripple effects. | Too many tiny wrapper methods can add boilerplate if overdone. |

---

## 8. Comparison Table
| Principle | Core Question It Answers | See Full Note In |
| :--- | :--- | :--- |
| **SRP** (Single Responsibility) | Does this class have only one reason to change (one actor)? | `08-solid-design-patterns/02-solid-principles/` |
| **OCP** (Open/Closed) | Can I add a new variant without editing existing tested code? | `08-solid-design-patterns/02-solid-principles/` |
| **LSP** (Liskov Substitution) | Can a subclass replace its parent without breaking caller expectations? | `08-solid-design-patterns/02-solid-principles/` |
| **ISP** (Interface Segregation) | Are clients forced to depend on methods they don't use? | `08-solid-design-patterns/02-solid-principles/` |
| **DIP** (Dependency Inversion) | Do high-level rules depend on interfaces rather than concrete DB/HTTP classes? | `08-solid-design-patterns/02-solid-principles/` |

---

## 9. Real-World Usage
- **Spring / ASP.NET Core / FastAPI:** Built around **Dependency Inversion** and **Dependency Injection**—services declare interface dependencies in constructors and containers wire concrete implementations at startup.
- **Java `InputStream` / `BufferedReader`:** Classic **Decorator** pattern composing stream capabilities dynamically.
- **Payment / Shipping Integrations:** **Strategy** + **Factory** + **Adapter** patterns isolate third-party SDK quirks behind clean domain interfaces.

---

## 10. Common Misconceptions
1. **"Single Responsibility Principle means a class can only have one method."**
   False. SRP means a class should have **one reason to change** (one cohesive responsibility or stakeholder/actor), which may involve several related methods.
2. **"More design patterns = better architecture."**
   False. Patterns have complexity cost; introduce a pattern only when it solves actual friction or likely variation (YAGNI).
3. **"Low coupling means classes shouldn't call each other."**
   False. Objects *must* collaborate; low coupling means they depend on **stable, minimal abstractions** rather than each other's internal implementation details.

---

## 11. Quick Revision
- Aim for **high cohesion** (focused classes) and **low coupling** (minimal, interface-based dependencies).
- **Tell, Don't Ask:** Ask objects to perform work instead of pulling their data out to decide externally.
- **Law of Demeter:** Avoid `a.getB().getC().doWork()` train-wrecks.
- **SOLID** (SRP, OCP, LSP, ISP, DIP) and **GoF Patterns** build directly on encapsulation, interfaces, and composition.
- For deep, runnable coverage of SOLID and GoF patterns, study **[`08-solid-design-patterns/`](../../08-solid-design-patterns/README.md)**.
- **1-Minute Spoken Interview Answer:** "OOP design principles turn language mechanics like encapsulation and interfaces into maintainable architecture. At the core are high cohesion—keeping related logic together in one class—and low coupling—minimizing dependencies between modules by programming to interfaces. Heuristics like Tell-Don't-Ask and the Law of Demeter prevent callers from reaching into an object's internals, while SOLID principles—Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion—guide how we split classes and invert dependencies so systems stay extensible and easy to test."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are High Cohesion and Low Coupling, and why do we want both?</summary>

- **Concise Answer (2–5 sentences):** Cohesion measures how closely related the responsibilities inside a single module or class are; coupling measures how strongly different modules depend on each other's internals. High cohesion makes each class focused and easy to understand, while low coupling ensures changing one module doesn't trigger a cascade of edits across others.
- **Go Deeper:** A God Class has *low cohesion* (does everything) and *high coupling* (everything depends on it). Splitting it along domain boundaries behind small interfaces raises cohesion and lowers coupling.
- **Likely Follow-Up:** *Can you have zero coupling?* No—a system with zero coupling couldn't pass any data or collaborate; the goal is *loose* coupling via stable abstractions.
- **Common Trap:** Confusing cohesion (within a module) with coupling (between modules).
</details>

<details>
<summary>2. [Basic] Explain the "Tell, Don't Ask" principle with a quick example.</summary>

- **Concise Answer (2–5 sentences):** Tell, Don't Ask states that instead of asking an object for its internal state and making decisions on its behalf, you should tell the object what to do and let it enforce its own rules. For example, call `account.withdraw(50)` instead of `if (account.getBalance() >= 50) account.setBalance(...)`.
- **Go Deeper:** It directly reinforces encapsulation and eliminates duplicated validation logic across callers.
- **Likely Follow-Up:** *When is "asking" an object okay?* When rendering a view/DTO or querying read-only metrics—just don't pull data out to mutate the object's state externally.
- **Common Trap:** Thinking Tell-Don't-Ask bans all getter methods.
</details>

<details>
<summary>3. [Basic] What is the Law of Demeter (Principle of Least Knowledge)?</summary>

- **Concise Answer (2–5 sentences):** The Law of Demeter says a method should only talk to its immediate friends—its own fields, parameters, objects it creates, or itself—and avoid chaining through nested objects (`order.getCustomer().getAddress().getZip()`). Adding a delegating method (`order.getShippingZip()`) hides the internal object graph.
- **Go Deeper:** Note that fluent builder/stream chains (`list.stream().filter(...).map(...)`) are *not* Law of Demeter violations because every step returns the same conceptual type (`Stream`), not an unrelated internal object.
- **Likely Follow-Up:** *What happens if you violate LoD everywhere?* Changing `Customer` to store multiple addresses forces edits in every caller that chained `.getAddress()`.
- **Common Trap:** Confusing fluent APIs / builders with Law of Demeter train-wrecks.
</details>

<details>
<summary>4. [Intermediate] Briefly summarize the 5 SOLID principles in one sentence each.</summary>

- **Concise Answer (2–5 sentences):** **SRP:** A class should have one reason to change. **OCP:** Software entities should be open for extension, closed for modification. **LSP:** Subtypes must be substitutable for their base types without breaking correctness. **ISP:** Clients shouldn't depend on fat interfaces with methods they don't use. **DIP:** High-level modules should depend on abstractions, not concrete low-level implementations.
- **Go Deeper:** See [`08-solid-design-patterns/README.md`](../../08-solid-design-patterns/README.md) for full production failure scenarios and code examples for each principle.
- **Likely Follow-Up:** *Which SOLID principle does `Square extends Rectangle` violate?* Liskov Substitution Principle (LSP), because setting width on a `Square` unexpectedly mutates height.
- **Common Trap:** Defining SRP as "one method per class."
</details>

<details>
<summary>5. [Intermediate] What is the difference between Dependency Inversion (DIP) and Dependency Injection (DI)?</summary>

- **Concise Answer (2–5 sentences):** **Dependency Inversion** is the design *principle* stating that high-level business logic should depend on interfaces rather than concrete low-level classes (like a specific SQL driver). **Dependency Injection** is the *technique* of passing those dependencies into a class (typically via its constructor) from the outside rather than creating them with `new` inside.
- **Go Deeper:** You can use DI without DIP (injecting a concrete `MySqlRepo`), and DIP without a DI framework (manually passing `new MySqlRepo()` into a `UserService(UserRepo)` constructor).
- **Likely Follow-Up:** *Why prefer constructor injection over field/setter injection?* Constructor injection makes dependencies explicit, guarantees they are non-null, and lets fields be `final`.
- **Common Trap:** Using "DIP" and "DI" interchangeably.
</details>

<details>
<summary>6. [Intermediate] What is YAGNI, and how does it guard against over-engineering in OOP?</summary>

- **Concise Answer (2–5 sentences):** YAGNI ("You Aren't Gonna Need It") warns against building speculative abstractions, plugin architectures, or design patterns for hypothetical future requirements that don't exist yet. Premature abstraction adds complexity and slows down current delivery; wait until a second or third real use case emerges ("Rule of Three") before generalizing.
- **Go Deeper:** Good OOP isn't about adding an `AbstractFactory` on day one—it's about keeping code clean enough that you *can* introduce a Strategy or Factory easily when variation actually arrives.
- **Likely Follow-Up:** *How do you balance OCP (Open/Closed) with YAGNI?* Apply OCP to axes of change that are already known or likely in the domain, not to every single class indiscriminately.
- **Common Trap:** Confusing YAGNI with writing messy, untested code (clean, simple code is *not* what YAGNI opposes).
</details>

<details>
<summary>7. [Advanced] How do you recognize when a design pattern is overkill?</summary>

- **Concise Answer (2–5 sentences):** A pattern is overkill when there is only one implementation that is unlikely to vary, when the pattern adds more boilerplate/indirection than the logic it organizes, or when it obscures a simple function or constructor. For example, wrapping a single-implementation helper in `IFooService`, `FooServiceImpl`, and `FooServiceFactory` adds pure ceremony without decoupling value.
- **Go Deeper:** In modern languages with first-class functions/lambdas, many classic GoF patterns (like simple Strategy or Command) collapse into passing a single function or lambda rather than creating an interface + class hierarchy.
- **Likely Follow-Up:** *Give an example of a pattern that became simpler with lambdas.* Strategy (`list.sort((a, b) -> ...)` instead of writing a `Comparator` class) and Command.
- **Common Trap:** Assuming more interfaces and pattern names automatically equal "senior-level" code.
</details>

<details>
<summary>8. [Advanced] What is an Anemic Domain Model vs. a Rich Domain Model?</summary>

- **Concise Answer (2–5 sentences):** An Anemic Domain Model puts all data in passive getter/setter classes (`Order`) and puts all business logic in procedural `*Service` classes (`OrderService`). A Rich Domain Model places domain invariants and state transitions directly on the domain entities (`order.cancel()`, `order.addItem()`), reserving services only for cross-entity orchestration and I/O.
- **Go Deeper:** Anemic models are common in simple CRUD apps, but as business rules grow, they scatter invariants across services and encourage invalid states.
- **Likely Follow-Up:** *Where do database calls belong in a Rich Domain Model?* Still in Repositories/Services—domain entities should stay pure and unaware of SQL/HTTP.
- **Common Trap:** Putting database/HTTP clients directly inside domain entities (Active Record coupling).
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Identify which design principles are violated in this snippet:
```pseudo
class ReportService:
    function generate(order):
        city = order.getCustomer().getBillingAddress().getCity()
        // connect directly to MySQLDriver, run SQL, format HTML, send SMTP email
```

<details>
<summary>Solution</summary>

1. **Law of Demeter:** `order.getCustomer().getBillingAddress().getCity()` chains through 3 internal objects.
2. **SRP (Single Responsibility):** `ReportService` handles SQL, HTML formatting, and SMTP email sending.
3. **DIP (Dependency Inversion):** Directly instantiates/depends on concrete `MySQLDriver` and SMTP instead of `OrderRepository` and `EmailSender` interfaces.
</details>

**Problem 2:** Where should you go next in this repository to practice SOLID and GoF patterns with runnable code?

<details>
<summary>Solution</summary>

See the sibling curriculum at [`../../08-solid-design-patterns/README.md`](../../08-solid-design-patterns/README.md), starting with `02-solid-principles/` and `05-creational-patterns/` through `07-behavioral-patterns/`.
</details>

---

## 14. Further Reading
- [Engineering Notes — SOLID, Design Principles & Design Patterns Curriculum](../../08-solid-design-patterns/README.md)
- [Martin Fowler — Anemic Domain Model](https://martinfowler.com/bliki/AnemicDomainModel.html)
- [Refactoring.Guru — Design Patterns Overview](https://refactoring.guru/design-patterns)

---
**Navigation:** [Previous: Equality & Hashing Concept](./12-equality-and-hashing-concept.md) | [Module Index](./README.md) | [Next: Language-Specific OOP Gotchas](./14-language-specific-gotchas.md)
