# Abstract Class vs. Interface

> **Summary:** An abstract class defines a partial implementation and shared state for closely related classes ("is-a"), whereas an interface defines a pure behavioral contract ("can-do") that unrelated classes can implement.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Beginner |
| **Prerequisites** | [02 - Encapsulation, Abstraction, Inheritance & Polymorphism](./02-encapsulation-abstraction-inheritance-polymorphism.md) |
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
- **Abstract Class:** A class that **cannot be instantiated directly** (`new AbstractClass()` is illegal). It may contain both **abstract methods** (no body, must be overridden by concrete subclasses) and **concrete methods** (with implementation), as well as instance fields and constructors.
- **Interface:** A pure **behavioral contract** specifying *what* methods a class must provide without dictating *how* they are implemented or storing instance state. A class can implement **multiple** interfaces, even across unrelated hierarchies.

*(Note: C++ has no `interface` keyword and models interfaces as abstract classes with only pure virtual functions `= 0` and no data members. Modern Java 8+ and C# 8+ allow `default`/`static` methods in interfaces, though interfaces still cannot hold instance state.)*

---

## 2. Why It Exists
1. **Enforcing Contracts:** Both prevent incomplete base types from being instantiated directly while forcing concrete subclasses to supply missing behavior.
2. **Supporting Multiple Capabilities without Multiple Inheritance:** Single-inheritance languages (Java, C#) forbid extending two classes (`class Duck extends Bird, Swimmer`) to avoid the Diamond Problem. Interfaces let `Duck` implement `Flyable, Swimmable, Serializable` cleanly.
3. **Sharing Template Logic vs. Pure Decoupling:** Abstract classes share common fields and skeleton algorithms (Template Method); interfaces decouple consumers from any specific class hierarchy.

---

## 3. Intuition & Analogy
- **Abstract Class = Vehicle Chassis ("is-a"):** Every `Car` and `Motorcycle` *is a* `MotorVehicle` sharing common state (`vin`, `fuelLevel`) and shared logic (`refuel()`), while leaving `drive()` abstract for each vehicle type to implement.
- **Interface = Power Outlet / USB-C ("can-do"):** A laptop, a desk lamp, and a phone charger are completely unrelated devices, yet all implement the `Pluggable` contract. The wall socket doesn't care *what* you are—only that you conform to the plug shape.

---

## 4. How It Works
```mermaid
classDiagram
    class PaymentGateway {
        <<interface>>
        +charge(amount) bool
    }
    class BaseHttpGateway {
        <<abstract>>
        #apiKey: string
        +BaseHttpGateway(apiKey)
        +logAttempt(amount) void
        +charge(amount)* bool
    }
    class StripeGateway {
        +charge(amount) bool
    }
    class MockGateway {
        +charge(amount) bool
    }
    PaymentGateway <|.. BaseHttpGateway : implements
    BaseHttpGateway <|-- StripeGateway : extends
    PaymentGateway <|.. MockGateway : implements
```

- `PaymentGateway` is an **interface**: both `StripeGateway` (via `BaseHttpGateway`) and an unrelated `MockGateway` (for unit tests) implement it.
- `BaseHttpGateway` is an **abstract class**: it holds shared state (`apiKey`), a constructor, and concrete helper `logAttempt()`, while deferring `charge()` to concrete subclasses.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Abstract Method** | A method declaration without an implementation body that concrete subclasses must override. |
| **Concrete Class** | A class that implements all inherited abstract methods and can be instantiated. |
| **Interface Contract** | A set of method signatures (and constants) defining a capability without instance state. |
| **Default Method (Java 8+ / C# 8+)** | A concrete method inside an interface with a fallback body, allowing interfaces to evolve without breaking existing implementers. |
| **Pure Virtual Function (C++)** | A virtual function declared with `= 0`, making its enclosing class abstract. |
| **Marker Interface** | An empty interface with no methods (e.g., `Serializable`, `Cloneable`) used to tag metadata. |

---

## 6. Worked Example / Numerical
Consider an e-commerce checkout system needing **abstraction** for notifications:

```java
// Interface: pure contract ("can-do")
interface Notifier {
    void send(String recipient, String message);
}

// Abstract class: shared state & template for HTTP-based notifiers
abstract class HttpNotifier implements Notifier {
    protected final String endpoint;

    protected HttpNotifier(String endpoint) {
        this.endpoint = endpoint;
    }

    // Concrete shared helper
    protected void log(String recipient) {
        System.out.println("Sending via " + endpoint + " to " + recipient);
    }
}

class EmailNotifier extends HttpNotifier {
    EmailNotifier(String endpoint) { super(endpoint); }

    @Override
    public void send(String recipient, String message) {
        log(recipient);
        // SMTP/HTTP send logic
    }
}

// Unrelated test double implements Notifier directly without HttpNotifier state
class InMemoryNotifier implements Notifier {
    @Override
    public void send(String recipient, String message) {
        System.out.println("Captured in memory for " + recipient);
    }
}
```

**Why both are useful here:**
- `CheckoutService` depends only on `Notifier` (interface), so production uses `EmailNotifier` and tests use `InMemoryNotifier` with zero HTTP setup.
- `EmailNotifier` and `SmsNotifier` share `endpoint` and `log()` via `HttpNotifier` (abstract class) without duplicating HTTP boilerplate.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Construct | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Abstract Class** | Shares instance state, constructors, and non-public helpers; easy to add new concrete methods later. | Single-inheritance limit (Java/C#); tightly couples subclasses to the parent hierarchy. |
| **Interface** | Multiple implementation ("can-do"); decouples unrelated classes; ideal for DI and mocking. | Cannot hold instance state (`fields`) or constructors; adding a non-default method breaks all implementers. |

---

## 8. Comparison Table
| Feature | Abstract Class (Java/C#) | Interface (Java/C#) |
| :--- | :--- | :--- |
| **Intent** | Shared identity & partial implementation ("is-a") | Behavioral contract / capability ("can-do") |
| **Multiple Inheritance** | A class can extend only **one** abstract class | A class can implement **many** interfaces |
| **Instance Fields (State)** | Allowed (mutable or `final`) | Not allowed (only `static final` constants) |
| **Constructors** | Allowed (called by subclasses via `super()`) | Not allowed |
| **Access Modifiers** | `public`, `protected`, `private`, package-private | Methods are `public` by default (Java 9+ allows `private` helpers) |
| **Method Implementations** | Abstract and concrete methods | Abstract methods, plus `default` / `static` methods (Java 8+) |
| **Instantiation** | Cannot be instantiated directly | Cannot be instantiated directly |

---

## 9. Real-World Usage
- **Java Collections Framework:** `List`, `Set`, `Map` are **interfaces**; `AbstractList` and `AbstractMap` are **abstract classes** providing skeletal implementations (`AbstractList` implements `iterator()` and `equals()` so custom `List`s only implement `get()` and `size()`).
- **Python `abc` Module:** Python uses `ABC` and `@abstractmethod` to define abstract base classes (serving both roles, since Python supports multiple inheritance).
- **Go Interfaces:** Implicitly satisfied by any struct implementing the required methods (`io.Reader`, `io.Writer`), keeping contracts tiny and decoupled.

---

## 10. Common Misconceptions
1. **"Interfaces cannot have any method implementations."**
   Outdated in Java 8+ and C# 8+. Interfaces can have `default` and `static` methods (and `private` helper methods in Java 9+), though they still cannot have **instance fields** or **constructors**.
2. **"Abstract classes must contain at least one abstract method."**
   False. You can mark a class `abstract` even if all its methods are concrete, simply to prevent direct instantiation (e.g., `HttpServlet` in older Java EE).
3. **"If you have an abstract class, you don't need an interface."**
   False. If callers depend on the abstract class, you lock every implementation (including test mocks or third-party adapters) into extending that class hierarchy.
4. **"Abstract classes can be instantiated if they have a constructor."**
   False. An abstract class's constructor exists solely to be invoked by concrete subclasses via `super(...)`.

---

## 11. Quick Revision
- **Abstract class** = partial implementation + shared state ("is-a"); single inheritance in Java/C#.
- **Interface** = pure behavioral contract ("can-do"); multiple implementation allowed.
- Neither can be instantiated directly with `new`.
- Interfaces cannot hold **instance fields** or **constructors**, even with modern `default` methods.
- Prefer **interfaces** for API boundaries, dependency injection, and decoupling; use **abstract classes** for skeletal code reuse among tightly related classes.
- **1-Minute Spoken Interview Answer:** "An abstract class is a partial blueprint that can hold instance state, constructors, and both concrete and abstract methods, modeling an 'is-a' relationship within a single-inheritance hierarchy. An interface is a pure behavioral contract without instance state or constructors, modeling a 'can-do' capability that any number of unrelated classes can implement. In practice, I use interfaces at module boundaries and for dependency injection so implementations are easy to swap and mock, and I use abstract classes internally only when closely related implementations genuinely share state or skeletal template logic."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the core difference between an abstract class and an interface?</summary>

- **Concise Answer (2–5 sentences):** An abstract class can contain instance fields, constructors, and both concrete and abstract methods, and a class can extend only one of them (in Java/C#). An interface defines a behavioral contract with no instance state or constructors, and a class can implement multiple interfaces. Abstract classes model "is-a" hierarchies; interfaces model "can-do" capabilities.
- **Go Deeper:** Think of Java's `AbstractList` (skeletal implementation with shared logic) vs. `List` (the public contract). Callers should type variables as `List`, not `AbstractList`.
- **Likely Follow-Up:** *Can an abstract class implement an interface?* Yes—and it doesn't even have to implement all of the interface's methods, leaving the rest to concrete subclasses.
- **Common Trap:** Saying "interfaces have no method bodies" without acknowledging `default` methods in modern Java/C#.
</details>

<details>
<summary>2. [Basic] When should you choose an interface over an abstract class?</summary>

- **Concise Answer (2–5 sentences):** Choose an interface when defining a contract for unrelated classes, when a class needs to support multiple capabilities (`Comparable`, `Serializable`), or when designing APIs and dependency-injection boundaries. Interfaces keep consumers decoupled from inheritance hierarchies and make unit testing with mocks trivial.
- **Go Deeper:** Effective Java (Item 20) explicitly advises: "Prefer interfaces to abstract classes." You can always pair an interface with a skeletal abstract class (`Interface` + `AbstractInterface`) to get both decoupling and code reuse.
- **Likely Follow-Up:** *When is an abstract class the better choice?* When you need to share non-public state (`protected` fields), constructors, or template-method skeletons among closely related classes you own.
- **Common Trap:** Using an abstract class just because two classes share one helper method (composition is cleaner).
</details>

<details>
<summary>3. [Basic] Can an abstract class have a constructor if it cannot be instantiated?</summary>

- **Concise Answer (2–5 sentences):** Yes. Even though you cannot call `new AbstractClass()`, its constructor is invoked by concrete subclasses via `super(...)` to initialize the abstract class's own fields and enforce its invariants.
- **Go Deeper:** If you don't write one, the compiler provides a default no-arg constructor. Making it `protected` signals that only subclasses should call it.
- **Likely Follow-Up:** *What happens if an abstract class has only a parameterized constructor?* Every concrete subclass must explicitly call `super(args)` in its constructor.
- **Common Trap:** Answering "No, because you can't instantiate it."
</details>

<details>
<summary>4. [Intermediate] Why did Java 8 introduce `default` methods in interfaces, and what problem does that create?</summary>

- **Concise Answer (2–5 sentences):** Java 8 added `default` methods so existing interfaces (like `Collection`) could gain new methods (like `.stream()` and `.forEach()`) without breaking millions of existing implementing classes. This reintroduces a limited form of the Diamond Problem if a class implements two interfaces that provide conflicting `default` methods with the same signature.
- **Go Deeper:** If `InterfaceA` and `InterfaceB` both define `default void log()`, the implementing class fails to compile unless it explicitly overrides `log()` (and can optionally delegate using `InterfaceA.super.log()`).
- **Likely Follow-Up:** *Does this make interfaces identical to abstract classes?* No—interfaces still cannot have instance fields (mutable state) or constructors.
- **Common Trap:** Thinking `default` methods allow interfaces to store instance state.
</details>

<details>
<summary>5. [Intermediate] How does C++ represent interfaces without an `interface` keyword?</summary>

- **Concise Answer (2–5 sentences):** C++ models an interface as an abstract class containing only pure virtual functions (`virtual void draw() = 0;`), no data members, and a `virtual` destructor. Because C++ supports multiple inheritance, a class can inherit from multiple such pure abstract classes cleanly without state-duplication issues.
- **Go Deeper:** A **virtual destructor** (`virtual ~IShape() = default;`) is critical in C++ interfaces; without it, `delete basePtr` on a derived object causes undefined behavior (derived destructor won't run).
- **Likely Follow-Up:** *What happens if you try to instantiate a class with a pure virtual function?* Compilation error: cannot declare variable of abstract type.
- **Common Trap:** Forgetting the virtual destructor in a C++ interface/base class.
</details>

<details>
<summary>6. [Intermediate] What is a marker interface, and what is the modern alternative?</summary>

- **Concise Answer (2–5 sentences):** A marker interface is an empty interface with no methods (such as `java.io.Serializable` or `Cloneable`) that signals to the runtime or compiler that a class has a special property. Today, **annotations** (Java) or **attributes** (C#) are usually preferred because they can carry metadata parameters and don't pollute the type hierarchy—though marker interfaces still allow compile-time type checking.
- **Go Deeper:** Because `Serializable` is a type, a method parameter `void save(Serializable obj)` enforces serializability at compile time, whereas an annotation `@Serializable` can only be checked at runtime via reflection (or annotation processors).
- **Likely Follow-Up:** *Why is `Cloneable` considered a flawed design in Java?* It has no `clone()` method (`Object.clone()` is `protected`), so implementing `Cloneable` doesn't guarantee a public `clone()` contract.
- **Common Trap:** Saying marker interfaces are completely obsolete; they remain useful when you want a compile-time type constraint.
</details>

<details>
<summary>7. [Advanced] What is a "skeletal implementation" (Interface + Abstract Class pair)?</summary>

- **Concise Answer (2–5 sentences):** A skeletal implementation combines an interface (defining the public type) with an abstract class (implementing the boilerplate methods of that interface). Callers depend strictly on the interface, while implementers can either extend the abstract class for free boilerplate or implement the interface directly if they already extend another class.
- **Go Deeper:** Java's `List` + `AbstractList` and `Map` + `AbstractMap` follow this exact pattern. It gives you the flexibility of interfaces and the code reuse of abstract classes simultaneously.
- **Likely Follow-Up:** *What if a class already extends another class and wants to reuse the skeletal implementation?* It can hold a private inner class that extends `AbstractList` and forward calls to it (simulated multiple inheritance).
- **Common Trap:** Exposing the `Abstract*` class in public method signatures instead of the interface.
</details>

<details>
<summary>8. [Advanced] How does Go's structural (implicit) interface satisfaction differ from Java/C#'s nominal interfaces?</summary>

- **Concise Answer (2–5 sentences):** In Java and C# (nominal typing), a class must explicitly declare `implements Foo` to satisfy an interface. In Go (structural typing), a type satisfies an interface automatically simply by implementing all of its required methods—no `implements` keyword is needed. This allows you to define interfaces *after the fact* for third-party types you don't control.
- **Go Deeper:** TypeScript interfaces also use structural typing. The trade-off is that accidental signature collisions can match an interface unintendedly, whereas nominal interfaces make intent explicit.
- **Likely Follow-Up:** *What is the "Interface Segregation Principle" in this context?* Keep interfaces small (1–3 methods) so many types can satisfy them easily; Go's `io.Reader` has just one method.
- **Common Trap:** Assuming every OOP language requires an explicit `implements` keyword.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** You are designing a plugin system for exporting reports (`PDF`, `CSV`, `JSON`) and also want some exporters to support `Compressible` and `Encryptable` capabilities. Should `Exporter`, `Compressible`, and `Encryptable` be abstract classes or interfaces?

<details>
<summary>Solution</summary>

All three should be **interfaces** (`Exporter`, `Compressible`, `Encryptable`) because a single exporter (e.g., `PdfExporter`) may implement multiple capabilities, and callers only depend on contracts. If `PdfExporter` and `CsvExporter` share file-writing boilerplate, you can optionally add an internal `AbstractFileExporter implements Exporter` abstract class.
</details>

**Problem 2:** Identify why this Java code fails to compile:
```java
interface A { default void greet() { System.out.println("A"); } }
interface B { default void greet() { System.out.println("B"); } }
class C implements A, B {}
```

<details>
<summary>Solution</summary>

`C` inherits two conflicting `default greet()` implementations from `A` and `B` (interface Diamond Problem). Fix it by overriding `greet()` in `C`:
```java
class C implements A, B {
    @Override
    public void greet() {
        A.super.greet(); // explicitly choose A, B, or custom logic
    }
}
```
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Abstract Methods and Classes](https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html)
- [Oracle Java Tutorials — Interfaces](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)
- [Python Official Docs — `abc` (Abstract Base Classes)](https://docs.python.org/3/library/abc.html)

---
**Navigation:** [Previous: Encapsulation, Abstraction, Inheritance & Polymorphism](./02-encapsulation-abstraction-inheritance-polymorphism.md) | [Module Index](./README.md) | [Next: Access Modifiers, `static`, and `final`](./04-access-modifiers-static-final.md)
