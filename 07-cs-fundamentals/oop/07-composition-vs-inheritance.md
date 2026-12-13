# Composition vs. Inheritance

> **Summary:** Inheritance models a rigid compile-time "is-a" relationship by subclassing a parent, whereas composition models a flexible "has-a" relationship by assembling objects that delegate work to injected components.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [06 - Inheritance Types & the Diamond Problem](./06-inheritance-types-and-diamond-problem.md) |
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
- **Inheritance ("is-a"):** A subclass derives directly from a superclass, inheriting its fields and methods at compile time. Often called **white-box reuse** because the subclass is exposed to the parent's internals.
- **Composition ("has-a"):** A class holds references to other objects (ideally typed by interfaces) and **delegates** work to them. Often called **black-box reuse** because components interact strictly through public contracts.
  - **Aggregation** (weak "has-a"): The contained object can outlive the container (e.g., `Department` has `Professor`s).
  - **Composition** (strong "has-a"): The container owns the component's lifecycle (e.g., `Order` owns `OrderLine`s).

"Favor composition over inheritance" is one of the foundational rules of object-oriented design (Gang of Four, 1994).

---

## 2. Why It Exists
Overusing inheritance for code reuse leads to:
1. **Combinatorial Class Explosion:** `CoffeeWithMilk`, `CoffeeWithSugar`, `CoffeeWithMilkAndSugar`, `DecafCoffeeWithMilkAndSugar`...
2. **Fragile Base Class Problem:** Changing a parent method's internal call sequence breaks subclasses.
3. **Static Rigidity:** A `Duck` cannot change its `FlyBehavior` at runtime if flying is baked into a superclass.
4. **Violated Liskov Substitution:** Classic example—extending `ArrayList` to make a `Stack`, which exposes `insertAt(0, x)` and breaks LIFO invariants.

Composition solves all four by assembling behaviors as swappable, encapsulated parts.

---

## 3. Intuition & Analogy
Think of building a **PC** vs. **growing a biological species**:
- **Inheritance:** You inherit your DNA at birth and cannot swap out your lungs for gills at runtime.
- **Composition:** A `Computer` **has a** `CPU`, **has a** `GPU`, and **has a** `StorageDrive`. Want faster graphics? Swap the `GPU` component without redesigning the entire `Computer` class hierarchy.

---

## 4. How It Works
```mermaid
classDiagram
    class OrderProcessor {
        -PaymentGateway gateway
        -Notifier notifier
        +process(order) void
    }
    class PaymentGateway {
        <<interface>>
        +charge(amount) bool
    }
    class Notifier {
        <<interface>>
        +send(msg) void
    }
    class StripeGateway
    class EmailNotifier

    OrderProcessor *-- PaymentGateway : composes
    OrderProcessor *-- Notifier : composes
    PaymentGateway <|.. StripeGateway
    Notifier <|.. EmailNotifier
```

Instead of creating `StripeEmailOrderProcessor extends StripeOrderProcessor extends OrderProcessor`, `OrderProcessor` holds a `PaymentGateway` and a `Notifier` and delegates to them. Any combination (`Stripe + SMS`, `PayPal + Email`, `Mock + InMemory`) works with **zero** new subclasses.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Composition** | Strong "has-a" ownership where a class delegates behavior to contained component objects. |
| **Aggregation** | Weak "has-a" association where the referenced object has an independent lifecycle. |
| **Delegation / Forwarding** | A container object passing a method call directly to an internal helper component. |
| **White-Box Reuse** | Inheritance-based reuse where parent internals (`protected` state/self-calls) are visible to subclasses. |
| **Black-Box Reuse** | Composition-based reuse where components interact only through public interfaces. |
| **Class Explosion** | Exponential growth of subclasses when trying to model orthogonal feature combinations via inheritance. |

---

## 6. Worked Example / Numerical
Compare **inheritance** vs. **composition** for a `NotificationService` supporting 3 channels (`Email`, `SMS`, `Push`) and 2 formatting styles (`Plain`, `HTML`):

- **Inheritance approach:** Requires $3 \times 2 = 6$ subclasses (`PlainEmail`, `HtmlEmail`, `PlainSms`, `HtmlSms`, `PlainPush`, `HtmlPush`). Adding 1 more formatter (`Markdown`) forces 3 new subclasses; adding 1 more channel (`Slack`) forces 2–3 new subclasses.
- **Composition approach:** Requires $3 + 2 = 5$ small classes (`EmailSender`, `SmsSender`, `PushSender` implementing `Sender`; `PlainFormatter`, `HtmlFormatter` implementing `Formatter`) plus 1 `NotificationService(Sender, Formatter)`:

```pseudo
class NotificationService:
    private sender: Sender
    private formatter: Formatter

    constructor(sender: Sender, formatter: Formatter):
        this.sender = sender
        this.formatter = formatter

    public notify(user, rawMessage):
        body = this.formatter.format(rawMessage)
        this.sender.send(user, body)
```

With composition, adding `SlackSender` supports **all** existing formatters immediately ($O(M + N)$ classes instead of $O(M \times N)$).

---

## 7. Advantages, Disadvantages & Trade-Offs
| Dimension | Composition ("has-a") | Inheritance ("is-a") |
| :--- | :--- | :--- |
| **Coupling** | Loose (depends only on interfaces) | Tight (coupled to parent internals) |
| **Runtime Flexibility** | Can swap components dynamically at runtime | Fixed at compile time |
| **Encapsulation** | Preserved (black-box) | Weakened across parent-child boundary |
| **Boilerplate** | Requires writing forwarding/delegation methods | Automatic access to inherited methods |
| **Polymorphism** | Achieved via interfaces on components | Automatic subtype of parent class |

---

## 8. Comparison Table
| Feature | Inheritance | Aggregation | Composition |
| :--- | :--- | :--- | :--- |
| **Relationship** | "is-a" (`Dog` is an `Animal`) | "has-a" (shared, independent lifecycle) | "owns-a" (exclusive, dependent lifecycle) |
| **Lifetime Coupling** | Same object | Child outlives parent (`Team` -> `Player`) | Child dies with parent (`House` -> `Room`) |
| **UML Notation** | Hollow triangle arrow | Hollow diamond | Filled diamond |
| **Swappable at Runtime?** | No | Yes | Yes (if injected via interface) |
| **Best Use Case** | True subtype specialization (LSP holds) | Shared domain associations | Assembling behaviors, avoiding class explosion |

---

## 9. Real-World Usage
- **Go & Rust:** Neither language has class inheritance at all—both use **struct composition + interfaces/traits** exclusively.
- **Java `BufferedInputStream` / `Decorator`:** Wraps any `InputStream` via composition to add buffering without subclassing `FileInputStream`, `ByteArrayInputStream`, etc.
- **UI Frameworks (React / Flutter):** Components compose smaller components (`<Card><Header /><Body /></Card>`) rather than inheriting from `BaseCardWithHeader`.
- **Strategy & Dependency Injection:** Services compose `Repository`, `Cache`, and `Clock` interfaces rather than extending `BaseDatabaseService`.

---

## 10. Common Misconceptions
1. **"Composition means you never use inheritance."**
   False. Inheritance is great when a genuine **"is-a"** relationship exists *and* the Liskov Substitution Principle holds (e.g., `FileNotFoundException extends IOException`), or when implementing interfaces.
2. **"Composition and Aggregation are completely different keywords in code."**
   False. In code, both are just a field holding a reference to another object (`private Engine engine;`). The difference is **conceptual ownership and lifecycle**.
3. **"Subclassing `HashSet` to count insertions is harmless."**
   Classic Effective Java trap: `HashSet.addAll()` internally calls `add()`. If your subclass overrides both `add()` and `addAll()` to increment a counter, every `addAll()` call **double-counts**! Wrapping a `Set` via composition avoids this completely.

---

## 11. Quick Revision
- **Inheritance** = "is-a", compile-time, white-box reuse, tight coupling.
- **Composition** = "has-a", runtime-swappable, black-box reuse, loose coupling.
- **Composition vs. Aggregation:** Composition owns the child's lifecycle; aggregation shares an independent child.
- Inheritance across orthogonal dimensions causes $O(M \times N)$ **class explosion**; composition reduces it to $O(M + N)$.
- Never use inheritance *solely* for code reuse if the subclass is not a true behavioral subtype (LSP).
- **1-Minute Spoken Interview Answer:** "Inheritance models an 'is-a' relationship at compile time, giving a subclass all of a parent's structure and behavior, while composition models a 'has-a' relationship where a class holds references to other objects and delegates work to them. We favor composition over inheritance because inheritance tightly couples subclasses to parent implementation details—leading to the fragile base class problem and combinatorial class explosion—whereas composition depends only on interfaces, keeps encapsulation intact, and lets behaviors be swapped at runtime or mocked easily in tests."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What does "Favor composition over inheritance" mean?</summary>

- **Concise Answer (2–5 sentences):** It means you should generally build complex behavior by assembling objects that delegate to smaller components ("has-a") rather than extending parent classes ("is-a"). Composition keeps coupling low, preserves encapsulation, and lets you change or mock behaviors at runtime without brittle class hierarchies.
- **Go Deeper:** For example, instead of `LoggingCachedUserRepo extends CachedUserRepo extends UserRepo`, compose a `UserRepo` with a `Cache` and a `Logger` (or wrap it with Decorators).
- **Likely Follow-Up:** *When is inheritance still the right choice?* When there is a true, stable "is-a" subtype relationship where the subclass satisfies every contract of the parent (LSP), or when extending a framework's skeletal base class.
- **Common Trap:** Interpreting the rule as "never use `extends` or interfaces."
</details>

<details>
<summary>2. [Basic] What is the difference between Composition and Aggregation?</summary>

- **Concise Answer (2–5 sentences):** Both represent "has-a" relationships where one class holds references to another, but they differ in ownership and lifecycle. In **composition**, the parent owns the child and destroying the parent destroys the child (e.g., `Order` and `OrderItem`). In **aggregation**, the child exists independently and can be shared or outlive the parent (e.g., `Playlist` and `Song`).
- **Go Deeper:** In C++, composition is often modeled by storing the child **by value** (`Engine engine;`) or `std::unique_ptr`, while aggregation uses non-owning pointers/references or `std::shared_ptr`.
- **Likely Follow-Up:** *What is Association?* The broadest term for any relationship where two classes interact (including aggregation and composition).
- **Common Trap:** Claiming there is a special keyword in Java/Python for aggregation vs. composition.
</details>

<details>
<summary>3. [Intermediate] Explain the `InstrumentedHashSet` bug (why inheritance breaks encapsulation).</summary>

- **Concise Answer (2–5 sentences):** If you subclass `HashSet` and override both `add()` and `addAll()` to increment an `addCount` counter, calling `addAll(listOf3)` increments `addCount` by 6 instead of 3! That happens because `HashSet.addAll()` internally calls `this.add()` for each element, and the subclass has no control over the parent's internal self-use.
- **Go Deeper:** Using composition (a `ForwardingSet` holding a `private final Set<E> s` and forwarding methods) completely eliminates this bug because `s.addAll()` calls `s.add()` on the inner `HashSet`, not on the wrapper's `add()`.
- **Likely Follow-Up:** *What if the parent class changes its internal implementation in a future library release?* Your subclass breaks silently; the composition wrapper remains unaffected.
- **Common Trap:** Assuming `super.addAll()` only touches internal array storage without calling `this.add()`.
</details>

<details>
<summary>4. [Intermediate] How does composition prevent "class explosion"?</summary>

- **Concise Answer (2–5 sentences):** When a class varies along $k$ independent dimensions (e.g., 4 notification channels $\times$ 3 formats $\times$ 2 retry policies), inheritance requires $4 \times 3 \times 2 = 24$ subclasses. Composition models each dimension as an independent interface, requiring only $4 + 3 + 2 = 9$ small classes that can be combined freely.
- **Go Deeper:** This is the core motivation behind the **Bridge** and **Strategy** design patterns (see `../../08-solid-design-patterns/README.md`).
- **Likely Follow-Up:** *How do you wire those components together cleanly?* Via Constructor Injection (Dependency Injection) or a Factory/Builder.
- **Common Trap:** Trying to solve multi-dimensional variation with deeper multilevel inheritance.
</details>

<details>
<summary>5. [Intermediate] Why is Java's `java.util.Stack extends Vector` considered a classic design mistake?</summary>

- **Concise Answer (2–5 sentences):** Because `Stack` inherited all of `Vector`'s public methods, callers can invoke `stack.insertElementAt(x, 0)` or `stack.remove(2)` on a `Stack`, violating the LIFO (Last-In, First-Out) invariant. `Stack` is *not* a true `Vector` ("is-a"); it should have used **composition** (`private List/Deque`) to expose only `push()`, `pop()`, and `peek()`.
- **Go Deeper:** Similarly, `java.util.Properties extends Hashtable` allows `props.put(123, new Object())`, bypassing `setProperty(String, String)`. Java now recommends `Deque` (`ArrayDeque`) instead of `Stack`.
- **Likely Follow-Up:** *Which SOLID principle did `Stack extends Vector` violate?* The Liskov Substitution Principle (LSP) and Interface Segregation Principle (ISP).
- **Common Trap:** Thinking `Stack extends Vector` was fine because `Stack` reused `Vector`'s array logic.
</details>

<details>
<summary>6. [Advanced] How does composition improve unit testability compared to inheritance?</summary>

- **Concise Answer (2–5 sentences):** Composition lets you inject lightweight fake or mock implementations of collaborator interfaces (e.g., `FakeClock`, `InMemoryRepo`) through the constructor. With inheritance, testing a subclass often forces you to instantiate heavy parent machinery (network clients, database pools) baked into `super`.
- **Go Deeper:** Composition creates explicit **seams** at every dependency boundary, enabling fast, deterministic, isolated unit tests without reflection hacks.
- **Likely Follow-Up:** *What if a legacy class uses inheritance and static calls?* Extract an interface, wrap the legacy dependency, and inject it via composition.
- **Common Trap:** Using subclassing in tests ("test-specific subclass") when a simple interface + composition would be cleaner.
</details>

<details>
<summary>7. [Advanced] How do you get polymorphism when using composition instead of inheritance?</summary>

- **Concise Answer (2–5 sentences):** You combine composition with **interfaces** (or traits/protocols). The container class composes an interface type (`private final PaymentStrategy strategy`), and different concrete classes implement that interface, giving you full runtime polymorphism without class inheritance.
- **Go Deeper:** You can even expose a public interface on the container itself and forward calls to the composed object (the **Decorator** or **Proxy** pattern).
- **Likely Follow-Up:** *What is the downside of manual forwarding in composition?* Boilerplate forwarding methods—though languages like Kotlin (`by` delegation) and Go (struct embedding) automate forwarding at the language level.
- **Common Trap:** Thinking you lose polymorphism if you stop using `extends`.
</details>

<details>
<summary>8. [Advanced] When is inheritance genuinely better than composition?</summary>

- **Concise Answer (2–5 sentences):** Inheritance is better when you have a true, permanent "is-a" subtype relationship where Liskov Substitution holds and callers need to pass the subtype anywhere the parent class is expected (e.g., custom `Exception` hierarchies, AST nodes in a compiler, or extending a skeletal `AbstractList` where you control both classes).
- **Go Deeper:** Also, if you are extending a class within the *same package/module* under your own team's control, inheritance risk is lower than extending third-party classes across package boundaries.
- **Likely Follow-Up:** *How do you protect a class if you do design it for inheritance?* Document self-use of overridable methods, keep constructors free of overridable calls, and use `protected` hooks intentionally.
- **Common Trap:** Applying "never use inheritance" dogmatically even for clear subtype hierarchies.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** You have a `Bird` base class with `fly()`, `eat()`, and `swim()`. You need to model `Eagle`, `Penguin` (cannot fly, can swim), and `RubberDuck` (cannot fly, cannot eat, floats). Why does inheritance fail here, and how would you redesign it with composition + interfaces?

<details>
<summary>Solution</summary>

Inheritance fails because `Penguin` and `RubberDuck` would inherit `fly()` (violating LSP) and `RubberDuck` isn't even a biological bird.
Redesign using small capability interfaces (`Flyable`, `Swimmable`, `Quackable`) and composition:
- `Bird` (or `Duck`) composes a `FlyBehavior` (`WingsFly` or `NoFly`) and `SoundBehavior` (`Quack` or `Squeak`).
- Now `RubberDuck` can safely compose `NoFly` and `Squeak` without inheriting `eat()` or throwing `UnsupportedOperationException` in `fly()`.
</details>

**Problem 2:** Classify each relationship as **Inheritance**, **Aggregation**, or **Composition**:
1. `Car` and `Engine` (car owns its engine; if car is scrapped, engine instance goes with it).
2. `Library` and `Book` (books exist independently and can move to another library).
3. `SavingAccount` and `BankAccount`.

<details>
<summary>Solution</summary>

1. **Composition** (strong "has-a" lifecycle ownership)
2. **Aggregation** (weak "has-a", independent lifecycle)
3. **Inheritance** ("is-a" subtype)
</details>

---

## 14. Further Reading
- [Design Patterns & SOLID Curriculum (sibling track)](../../08-solid-design-patterns/README.md)
- [Wikipedia — Composition over inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance)
- [Effective Java (Item 18: Favor composition over inheritance) — Oracle / Addison-Wesley](https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html)

---
**Navigation:** [Previous: Inheritance Types & the Diamond Problem](./06-inheritance-types-and-diamond-problem.md) | [Module Index](./README.md) | [Next: Object Lifecycle & Memory (Stack, Heap, GC)](./08-object-lifecycle-and-memory.md)
