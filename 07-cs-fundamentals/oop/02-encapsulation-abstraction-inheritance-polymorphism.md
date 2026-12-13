# Encapsulation, Abstraction, Inheritance & Polymorphism

> **Summary:** The four pillars of OOP work together to hide internal state (encapsulation), expose essential contracts (abstraction), reuse and specialize types (inheritance), and allow one interface to represent multiple runtime behaviors (polymorphism).

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Beginner |
| **Prerequisites** | [01 - Classes, Objects & Constructors](./01-classes-objects-constructors.md) |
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
The **four pillars of OOP** are:
1. **Encapsulation:** Bundling data and the methods that operate on it into a single unit while restricting direct external access to internal state.
2. **Abstraction:** Hiding complex implementation details and exposing only the essential operations and contracts relevant to the caller.
3. **Inheritance:** A mechanism where a subclass (child) acquires fields and methods from a superclass (parent) to model an **"is-a"** relationship and specialize behavior.
4. **Polymorphism:** "Many forms"—the ability of a single interface, reference type, or method name to represent different underlying implementations, resolved either at **compile time** (static) or **run time** (dynamic).

---

## 2. Why It Exists
- **Encapsulation** prevents external code from corrupting internal invariants (e.g., setting `balance = -100`).
- **Abstraction** reduces cognitive load—callers depend on *what* an object does (`cache.get(key)`), not *how* it works (hash table vs. Redis network call).
- **Inheritance** avoids duplicating common structure/behavior across related types (though composition is often preferred for behavior reuse).
- **Polymorphism** eliminates brittle `if/else` or `switch` chains on type tags, enabling extensible systems where new types plug in without modifying callers.

---

## 3. Intuition & Analogy
Think of a **car's dashboard**:
- **Encapsulation:** The engine's pistons, fuel injectors, and ECU sensors are sealed under the hood; you cannot manually poke a fuel injector while driving.
- **Abstraction:** You interact with a steering wheel, gas pedal, and brake pedal—simple controls hiding thousands of mechanical and electronic steps.
- **Inheritance:** A `Sedan` and an `ElectricCar` are both specialized forms of `Car` (sharing wheels, steering, and doors while specializing propulsion).
- **Polymorphism:** Pressing `accelerate()` works identically from the driver's perspective, whether the underlying car is gas-powered (combusts fuel) or electric (draws battery current).

---

## 4. How It Works
A central interview topic is **Compile-Time vs. Run-Time Polymorphism**:

```mermaid
flowchart TD
    P["Polymorphism"] --> CT["Compile-Time (Static Binding)"]
    P --> RT["Run-Time (Dynamic Binding / Late Binding)"]
    CT --> OL["Method Overloading (same name, diff params)"]
    CT --> OP["Operator Overloading (e.g. + in C++/Python)"]
    RT --> OR["Method Overriding (subclass overrides parent)"]
    OR --> VT["Resolved via vtable / virtual method dispatch at runtime"]
```

- **Compile-Time (Static) Polymorphism:** The compiler determines *which* exact function/method to call based on the **declared (static) types** of arguments and receiver at compile time. Zero runtime dispatch overhead.
- **Run-Time (Dynamic) Polymorphism:** A variable has a **static type** (`Shape s`) but holds a reference to a **runtime (dynamic) type** (`new Circle()`). At runtime, the JVM/C++ vtable looks up the actual object's class and invokes `Circle.area()`.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Encapsulation** | Restricting direct access to internal state and exposing controlled methods. |
| **Abstraction** | Exposing essential behavior while hiding implementation complexity. |
| **Inheritance** | Deriving a new class from an existing class to reuse and extend it ("is-a"). |
| **Polymorphism** | Treating objects of different concrete types uniformly through a common supertype or interface. |
| **Static Binding** | Resolving a method call at compile time (e.g., overloaded, `static`, `private`, or `final` methods). |
| **Dynamic Binding (Late Binding)** | Resolving an overridden method call at runtime based on the actual object instance. |
| **vtable (Virtual Method Table)** | A per-class lookup table of function pointers used by runtimes (C++, JVM) to implement dynamic dispatch. |

---

## 6. Worked Example / Numerical
Consider **Compile-Time vs. Run-Time Polymorphism** in one traced Java example:

```java
class Payment {
    void pay(double amount) { System.out.println("Generic pay: " + amount); }
}

class CardPayment extends Payment {
    @Override
    void pay(double amount) { System.out.println("Card pay: " + amount); }

    // Overloading (compile-time polymorphism)
    void pay(double amount, String currency) {
        System.out.println("Card pay: " + amount + " " + currency);
    }
}

public class Demo {
    public static void main(String[] args) {
        Payment p = new CardPayment(); // Static type: Payment, Dynamic type: CardPayment
        p.pay(50.0);                   // (1) Run-time polymorphism -> "Card pay: 50.0"

        CardPayment cp = new CardPayment();
        cp.pay(50.0, "USD");           // (2) Compile-time polymorphism -> "Card pay: 50.0 USD"
    }
}
```

**Dispatch Trace:**
- Line `(1)`: Compiler checks `Payment`—does `Payment` have `pay(double)`? Yes. At **runtime**, the JVM inspects `p`'s actual object (`CardPayment`), looks up `pay(double)` in `CardPayment`'s method table, and executes `"Card pay: 50.0"`.
- Line `(2)`: Compiler sees two `pay` methods on `CardPayment` (`pay(double)` and `pay(double, String)`). Based on the 2-argument signature, it binds directly to `pay(double, String)` at **compile time**.
- Note: Calling `p.pay(50.0, "USD")` would fail to compile because the **static type** `Payment` does not declare a 2-argument `pay` method!

---

## 7. Advantages, Disadvantages & Trade-Offs
| Pillar | Primary Benefit | Main Trade-Off / Risk |
| :--- | :--- | :--- |
| **Encapsulation** | Protects invariants; internal refactors don't break callers. | Boilerplate getters/setters if misused as anemic data bags. |
| **Abstraction** | Decouples callers from implementation details; improves testability. | Too many abstraction layers ("lasagna code") obscure control flow. |
| **Inheritance** | Eliminates duplicate boilerplate across closely related classes. | Tight coupling between parent and child (fragile base class problem). |
| **Polymorphism** | Open for extension without modifying callers; removes type `switch`es. | Slight indirection/vtable cost; harder to trace "jump to definition" statically. |

---

## 8. Comparison Table
### Encapsulation vs. Abstraction
| Dimension | Encapsulation | Abstraction |
| :--- | :--- | :--- |
| **Core Focus** | **How** data is hidden and protected (access control, private fields) | **What** an object does from the caller's perspective (essential contract) |
| **Mechanism** | `private`/`protected` modifiers, getters/setters, validation | Interfaces, abstract classes, public APIs |
| **Level** | Implementation / Data protection | Design / Conceptual boundary |

### Compile-Time vs. Run-Time Polymorphism
| Dimension | Compile-Time (Static) | Run-Time (Dynamic) |
| :--- | :--- | :--- |
| **Mechanism** | Method overloading, operator overloading, generics/templates | Method overriding via inheritance/interfaces |
| **Resolution Time** | Compile time | Run time (vtable / dynamic dispatch) |
| **Type Used** | Static (declared) reference type & argument types | Dynamic (actual) runtime object type |
| **Overhead** | Zero runtime dispatch cost | Minimal vtable pointer lookup (often devirtualized/inlined by JIT) |

---

## 9. Real-World Usage
- **Encapsulation:** `java.util.ArrayList` hides its internal `Object[] elementData` array and `size` counter so callers cannot corrupt `size` out of sync with the array.
- **Abstraction:** A `PaymentProcessor` interface exposes `charge(amount)` while hiding Stripe HTTP retries, signatures, and serialization.
- **Inheritance:** GUI frameworks (`Widget` -> `Button`, `TextBox`) or Exception hierarchies (`Exception` -> `IOException` -> `FileNotFoundException`).
- **Polymorphism:** Database drivers (`JDBC` `Connection`, `Statement`) let your app execute SQL against PostgreSQL or MySQL identically through one interface.

---

## 10. Common Misconceptions
1. **"Encapsulation and Abstraction are the same thing."**
   False. Encapsulation is *hiding internal state/implementation* (data protection); abstraction is *exposing only essential behavior* (design simplification). Encapsulation is a mechanism that helps achieve abstraction.
2. **"Making fields `private` and adding public getters and setters for every field is good encapsulation."**
   False. Blindly adding getters and setters for every field still exposes internal representation and lets callers mutate state arbitrarily. True encapsulation exposes domain operations (`withdraw()`, `enroll()`) rather than raw field mutators.
3. **"Polymorphism only happens with inheritance."**
   False. Ad-hoc polymorphism (overloading), parametric polymorphism (generics), and structural/duck typing (Python, Go interfaces) all provide polymorphism without class inheritance.
4. **"Method overloading is resolved at runtime."**
   False. In Java, C++, and C#, overload selection is strictly a **compile-time** decision based on static types.

---

## 11. Quick Revision
- **Encapsulation:** Bundle data + methods and restrict direct access to state.
- **Abstraction:** Expose *what* an object does while hiding *how* it does it.
- **Inheritance:** Subclass reuses/specializes superclass ("is-a"); creates tight coupling.
- **Polymorphism:** One interface, many implementations.
- **Compile-time polymorphism** = overloading (static binding); **Run-time polymorphism** = overriding (dynamic binding via vtable).
- Dynamic dispatch uses the **actual runtime object type** for overridden methods, but the **static reference type** determines which methods are visible at compile time.
- **1-Minute Spoken Interview Answer:** "The four pillars of OOP are encapsulation, abstraction, inheritance, and polymorphism. Encapsulation bundles data and behavior while hiding internal state to protect invariants. Abstraction hides implementation complexity behind a clean contract. Inheritance lets a subclass specialize a parent type in an is-a relationship. Polymorphism allows one interface to take many forms—either at compile time via method overloading (static binding) or at runtime via method overriding (dynamic binding through virtual dispatch), letting callers work with diverse implementations uniformly."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the four pillars of OOP with one-line examples.</summary>

- **Concise Answer (2–5 sentences):** Encapsulation hides internal state (e.g., `private balance` only modified via `deposit()`). Abstraction exposes only essential contracts (e.g., a `CoffeeMachine.brew()` button hiding heating and pumping). Inheritance derives specialized types from a base type (`SavingsAccount extends BankAccount`). Polymorphism lets callers invoke `account.calculateInterest()` uniformly on any `BankAccount` subtype.
- **Go Deeper:** Together, these pillars localize change: encapsulation protects data, abstraction defines clean boundaries, inheritance shares common structure, and polymorphism decouples callers from concrete implementations.
- **Likely Follow-Up:** *Which pillar is most important?* Encapsulation and abstraction are foundational; inheritance is optional and often replaced by composition + interfaces.
- **Common Trap:** Mixing up encapsulation and abstraction definitions.
</details>

<details>
<summary>2. [Basic] What is the difference between Encapsulation and Abstraction?</summary>

- **Concise Answer (2–5 sentences):** Encapsulation is about *protecting data* by bundling fields with methods and restricting direct access (using `private` modifiers). Abstraction is about *simplifying complexity* by exposing only the relevant operations of an entity through interfaces or public APIs. Encapsulation is a concrete implementation technique; abstraction is a design-level concept.
- **Go Deeper:** You can have encapsulation without good abstraction (e.g., a class with 50 private fields and 50 public getters/setters protects direct field access, yet fails to abstract anything meaningful).
- **Likely Follow-Up:** *How does data hiding relate to encapsulation?* Data hiding is the access-restriction part of encapsulation (`private` fields), whereas encapsulation also includes bundling data and behavior together.
- **Common Trap:** Saying "encapsulation uses classes and abstraction uses interfaces" as the sole distinction.
</details>

<details>
<summary>3. [Basic] Compare compile-time polymorphism and run-time polymorphism.</summary>

- **Concise Answer (2–5 sentences):** Compile-time (static) polymorphism is resolved by the compiler using method signatures and static types—typically via method overloading or operator overloading. Run-time (dynamic) polymorphism is resolved at runtime based on the actual object's class—typically via method overriding in an inheritance or interface hierarchy.
- **Go Deeper:** Compile-time polymorphism has zero runtime dispatch overhead. Run-time polymorphism uses a virtual method table (vtable) lookup (though modern JITs can inline monomorphic call sites).
- **Likely Follow-Up:** *Can you override a `static` method in Java?* No—static methods belong to the class and use static binding; redefining one in a subclass is **method hiding**, not overriding.
- **Common Trap:** Thinking method overloading is resolved at runtime based on the object's actual type.
</details>

<details>
<summary>4. [Intermediate] What happens if you pass a subclass object to an overloaded method whose parameter is declared as the parent type?</summary>

- **Concise Answer (2–5 sentences):** Overload resolution happens at **compile time** based on the variable's declared (static) type, not its runtime type. If `Animal a = new Dog()`, calling `feed(a)` invokes `feed(Animal)` even if a `feed(Dog)` overload exists.
- **Go Deeper:** This is a classic distinction between **single dispatch** (Java/C++/Python) and **multiple dispatch** (Julia/Common Lisp). In single dispatch, only the *receiver* (`obj.speak()`) is dispatched dynamically; method arguments are resolved statically.
- **Likely Follow-Up:** *How do you achieve dispatch on both receiver and argument in Java/C++?* Using the Visitor pattern (double dispatch).
- **Common Trap:** Expecting `feed(a)` to call `feed(Dog)` because `a` holds a `Dog` at runtime.
</details>

<details>
<summary>5. [Intermediate] How does dynamic dispatch (vtable) actually work under the hood?</summary>

- **Concise Answer (2–5 sentences):** Each class with virtual/overridable methods has a compiler-generated **vtable** (virtual method table) mapping method slots to concrete function addresses. Every object instance stores a hidden pointer (`vptr` or class metadata pointer) to its class's vtable. When a virtual method is called, the runtime follows `obj -> vptr -> vtable[slot]` and jumps to the target implementation.
- **Go Deeper:** Subclasses copy the parent's vtable and overwrite slots for any methods they override, adding new slots for new virtual methods. Because slots are at fixed offsets, `vtable[slot]` is an $O(1)$ lookup.
- **Likely Follow-Up:** *Does every method call go through a vtable?* No—`private`, `static`, `final` (Java), and non-`virtual` (C++) methods are statically bound and called directly.
- **Common Trap:** Thinking dynamic dispatch searches class names by string at runtime in compiled languages like C++ or Java.
</details>

<details>
<summary>6. [Intermediate] Why is "getters and setters for every private field" often considered an anti-pattern?</summary>

- **Concise Answer (2–5 sentences):** Exposing public getters and setters for every field breaks true encapsulation because external code can read and mutate the object's internal representation freely, turning the class into a passive data structure. Instead, objects should expose meaningful behavioral methods (`account.withdraw(50)`) that enforce invariants and hide internal field layout.
- **Go Deeper:** If you change a field from `double balance` to `Money balance`, callers using `getBalance()`/`setBalance()` break across the codebase. Behavioral methods insulate callers from representation changes.
- **Likely Follow-Up:** *When are simple getters/setters okay?* In pure DTOs (Data Transfer Objects) or immutable value objects (getters only, no setters).
- **Common Trap:** Believing `private` + `getX()`/`setX()` automatically equals good OOP encapsulation.
</details>

<details>
<summary>7. [Advanced] What is the "fragile base class problem" in inheritance?</summary>

- **Concise Answer (2–5 sentences):** The fragile base class problem occurs when seemingly safe modifications to a parent class break subclasses that depend on the parent's internal call patterns. For example, if a parent's `addAll()` starts calling `add()` internally (or stops calling it), a subclass overriding `add()` to count elements will double-count or miss elements.
- **Go Deeper:** Inheritance exposes a subclass to the parent's *implementation details*, violating encapsulation across the inheritance boundary. Effective Java recommends documenting self-use patterns or preferring composition + forwarding over inheritance.
- **Likely Follow-Up:** *How do you prevent this?* Mark classes `final` (or `sealed`) unless explicitly designed for inheritance, or use composition.
- **Common Trap:** Assuming inheritance preserves full encapsulation between parent and child.
</details>

<details>
<summary>8. [Advanced] What is ad-hoc vs. parametric vs. subtype polymorphism?</summary>

- **Concise Answer (2–5 sentences):** **Subtype polymorphism** lets a subtype be used wherever a supertype is expected (inheritance/interfaces, dynamic dispatch). **Parametric polymorphism** writes type-agnostic code parameterized by type variables (Generics / C++ templates). **Ad-hoc polymorphism** provides different implementations for the same name depending on argument types (method/operator overloading).
- **Go Deeper:** All three are forms of polymorphism, though OOP interviews typically focus on subtype polymorphism (run-time) and ad-hoc overloading (compile-time). Parametric polymorphism (generics) is covered in detail in [10 - Generics Concept](./10-generics-concept.md).
- **Likely Follow-Up:** *Which of these requires runtime overhead?* Subtype polymorphism (typically vtable/itable lookup), whereas ad-hoc overloading and C++ templates are resolved at compile time.
- **Common Trap:** Assuming "polymorphism" only means subtype method overriding.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Predict the output of this Java snippet and identify where compile-time vs. run-time polymorphism applies:
```java
class Printer {
    void print(Object o) { System.out.println("Object"); }
    void print(String s) { System.out.println("String"); }
}
class ColorPrinter extends Printer {
    @Override
    void print(Object o) { System.out.println("Color Object"); }
}
// In main:
Printer p = new ColorPrinter();
Object x = "hello";
p.print(x);
```

<details>
<summary>Solution</summary>

Output: `Color Object`
1. **Compile-time (Overload resolution):** `x` has static type `Object`, so the compiler binds to `Printer.print(Object)` (not `print(String)`).
2. **Run-time (Override resolution):** `p` has runtime type `ColorPrinter`, which overrides `print(Object)`, so dynamic dispatch executes `ColorPrinter.print(Object)`.
</details>

**Problem 2:** Refactor this `switch`-based procedural function into polymorphic OOP:
```pseudo
function shippingCost(orderType, weight):
    if orderType == "STANDARD": return weight * 1.5
    if orderType == "EXPRESS": return weight * 3.0 + 10
```

<details>
<summary>Solution</summary>

Define an interface `ShippingMethod` with `cost(weight)` and implement `StandardShipping` and `ExpressShipping`. Callers simply call `method.cost(weight)`—new shipping tiers (e.g., `OvernightShipping`) can be added without modifying existing code.
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Inheritance & Polymorphism](https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html)
- [cppreference — Virtual function specifier](https://en.cppreference.com/w/cpp/language/virtual)
- [MDN — Classes and Inheritance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

---
**Navigation:** [Previous: Classes, Objects & Constructors](./01-classes-objects-constructors.md) | [Module Index](./README.md) | [Next: Abstract Class vs. Interface](./03-abstract-class-vs-interface.md)
