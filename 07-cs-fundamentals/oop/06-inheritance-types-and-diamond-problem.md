# Inheritance Types & the Diamond Problem

> **Summary:** Inheritance hierarchies take single, multilevel, hierarchical, multiple, or hybrid forms; multiple inheritance introduces the Diamond Problem, where a class inherits two conflicting paths to the same base ancestor.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [05 - Method Overloading vs. Overriding](./05-method-overloading-vs-overriding.md) |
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
The five classical **inheritance types** are:
1. **Single:** `B -> A` (one child extends one parent).
2. **Multilevel:** `C -> B -> A` (chain of inheritance).
3. **Hierarchical:** `B -> A` and `C -> A` (multiple children share one parent).
4. **Multiple:** `C -> A, B` (one child extends two or more parents).
5. **Hybrid:** A combination of the above (typically forming a diamond).

The **Diamond Problem** occurs in **multiple/hybrid inheritance** when class `D` inherits from both `B` and `C`, and both `B` and `C` inherit from a common ancestor `A`. Two ambiguities arise:
1. **State Ambiguity:** Does `D` contain *two* copies of `A`'s fields (one via `B`, one via `C`) or *one* shared copy?
2. **Method Ambiguity:** If `B` and `C` both override a method from `A` (and `D` does not), which version should `D` execute?

---

## 2. Why It Exists
Languages must decide how to balance **code reuse** against **simplicity and unambiguity**:
- **C++ & Python** allow multiple class inheritance and provide explicit resolution rules (virtual inheritance in C++, C3 Linearization MRO in Python).
- **Java & C#** forbid multiple *class* inheritance entirely to avoid state duplication and constructor-order complexity, while permitting multiple *interface* implementation (with explicit override rules for conflicting `default` methods).

---

## 3. Intuition & Analogy
Imagine a `SmartCopier` that inherits from both `Printer` and `Scanner`, both of which inherit from `PoweredDevice` (which has a `powerOn()` method and an `isPowered` flag):
- If `SmartCopier` calls `powerOn()`, does it turn on `Printer`'s copy of `PoweredDevice`, `Scanner`'s copy, or a single shared `PoweredDevice`?
- If `Printer` and `Scanner` both define `getStatus()`, which status string should `SmartCopier.getStatus()` return?

---

## 4. How It Works
```mermaid
flowchart TD
    A["A (Base: id, greet())"] --> B["B (overrides greet())"]
    A --> C["C (overrides greet())"]
    B --> D["D (inherits from B and C)"]
    C --> D
```

How different languages resolve the Diamond:
1. **C++ (`virtual` inheritance):**
   - Without `virtual`: `D` contains **two** `A` subobjects (`B::A` and `C::A`), making `d.id` ambiguous (`error: request for member 'id' is ambiguous`).
   - With `class B : virtual public A` and `class C : virtual public A`: `D` contains **one** shared `A` subobject, and `D`'s constructor is responsible for initializing `A` directly. Method ambiguity between `B::greet()` and `C::greet()` still requires `D` to override `greet()` or qualify `B::greet()`.
2. **Python (C3 Linearization / MRO):**
   - Python computes a deterministic **Method Resolution Order (MRO)** via the C3 algorithm: `D -> B -> C -> A -> object`.
   - `super()` does *not* strictly mean "my parent"; it means "the next class in `D`'s MRO"! Each class runs once, and `A.__init__` is called only once.
3. **Java / C# (Interfaces only):**
   - Multiple class inheritance is a compile-time error.
   - For interfaces with `default` methods, if `B` and `C` both define `default void greet()`, `D` **must** explicitly override `greet()` (optionally calling `B.super.greet()`).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Diamond Problem** | Ambiguity in multiple inheritance when two parent classes share a common ancestor. |
| **Virtual Inheritance (C++)** | Using `virtual` on base class inheritance so derived classes share a single instance of the common base subobject. |
| **MRO (Method Resolution Order)** | The deterministic linear order in which Python searches base classes for methods and attributes. |
| **C3 Linearization** | The algorithm Python uses to compute MRO while preserving local precedence order and monotonicity. |
| **Cooperative `super()`** | Python pattern where every class in a diamond calls `super()` so each ancestor in the MRO executes once. |

---

## 6. Worked Example / Numerical
Compare **C++ non-virtual vs. virtual inheritance** and **Python C3 MRO**:

### C++ Virtual Inheritance
```cpp
struct A { int x = 10; };
struct B : virtual public A {};
struct C : virtual public A {};
struct D : public B, public C {};

// D d;
// d.x -> unambiguously accesses the single shared A::x (10)!
```
Without `virtual`, `sizeof(D)` holds **two** `A`s, and `d.x` fails to compile unless qualified as `d.B::x` or `d.C::x`.

### Python C3 MRO Trace
```python
class A:
    def greet(self): print("A")
class B(A):
    def greet(self): print("B"); super().greet()
class C(A):
    def greet(self): print("C"); super().greet()
class D(B, C):
    def greet(self): print("D"); super().greet()

# D.__mro__ == (D, B, C, A, object)
D().greet()
```
**Output:**
```text
D
B
C
A
```
Notice `B`'s `super().greet()` calls **`C.greet()`** (not `A.greet()`!) because `C` is next after `B` in `D`'s MRO! And `A.greet()` runs **only once**.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Approach | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Single + Interfaces (Java/C#)** | Simple object layout; no state duplication; clear constructor order. | Cannot share concrete instance state from two parents (must use composition). |
| **C++ Virtual Inheritance** | Supports true multiple state inheritance with single base subobject. | Extra pointer/offset indirection (`vbase` offset); most-derived class must initialize virtual base. |
| **Python C3 MRO** | Clean mixin composition; `A` runs once with cooperative `super()`. | MRO fails with `TypeError` if inheritance graph violates monotonicity; `super()` behavior surprises beginners. |

---

## 8. Comparison Table
| Language | Multiple Class Inheritance? | Multiple Interface / Mixin? | Diamond Resolution Mechanism |
| :--- | :--- | :--- | :--- |
| **Java** | No | Yes (`implements A, B`) | Compile error on conflicting `default` methods unless overridden |
| **C#** | No | Yes (`: IA, IB`) | Explicit override or interface-qualified implementation |
| **C++** | Yes | Yes (pure abstract classes) | `virtual` base inheritance (state) + explicit override / qualification (methods) |
| **Python** | Yes | Yes (Mixins / ABCs) | C3 Linearization MRO (`Class.__mro__`) |

---

## 9. Real-World Usage
- **C++ `iostream`:** `std::iostream` inherits from both `std::istream` and `std::ostream`, both of which **virtually inherit** from `std::ios_base` (`std::ios`)—the classic real-world diamond in the C++ Standard Library.
- **Python Mixins (Django / DRF):** `class UserView(LoginRequiredMixin, PermissionRequiredMixin, ListView)` composes orthogonal behaviors via MRO.
- **Java Interfaces:** `ArrayList` extends `AbstractList` (single class) and implements `List, RandomAccess, Cloneable, Serializable` (multiple interfaces).

---

## 10. Common Misconceptions
1. **"Java 8 `default` methods brought back the full Diamond Problem."**
   False. The hardest part of the Diamond Problem is **duplicated mutable state** and constructor order. Java interfaces still cannot have instance fields, and conflicting `default` methods force an explicit override at compile time.
2. **"In Python, `super()` always calls the immediate parent class."**
   False. `super()` delegates to the **next class in the runtime object's MRO**, which can be a sibling class in a multiple-inheritance diamond.
3. **"Deep multilevel inheritance (`A -> B -> C -> D -> E`) is good OOP."**
   False. Deep hierarchies are brittle and hard to understand; keep inheritance shallow (1–2 levels) and prefer composition.

---

## 11. Quick Revision
- Five inheritance types: **Single, Multilevel, Hierarchical, Multiple, Hybrid**.
- **Diamond Problem:** `D` inherits from `B` and `C`, both inheriting from `A`, causing state duplication and method ambiguity.
- **Java/C#** avoid it by allowing single class inheritance + multiple interfaces (explicit override required for conflicting `default` methods).
- **C++** solves state duplication with **`virtual` inheritance** and method ambiguity with explicit override/qualification.
- **Python** solves it with **C3 Linearization MRO** (`__mro__`), where `super()` follows the linearized chain.
- **1-Minute Spoken Interview Answer:** "The Diamond Problem happens in multiple inheritance when a class D inherits from B and C, and both B and C inherit from a common base class A. It creates two ambiguities: whether D gets one or two copies of A's fields, and which version of an overridden method D should inherit if B and C both override A. Java and C# avoid this by disallowing multiple class inheritance and requiring explicit overrides for conflicting interface default methods. C++ solves state duplication with `virtual` inheritance, while Python uses C3 Linearization MRO so each ancestor in the diamond executes deterministically once."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are the 5 types of inheritance, and which one causes the Diamond Problem?</summary>

- **Concise Answer (2–5 sentences):** The five types are Single (one parent, one child), Multilevel (grandparent-parent-child chain), Hierarchical (one parent, multiple children), Multiple (one child, multiple parents), and Hybrid (a combination). Multiple and hybrid inheritance cause the Diamond Problem when two parents share a common ancestor.
- **Go Deeper:** Single, multilevel, and hierarchical are trees (each node has at most one parent), so no path ambiguity exists. Multiple/hybrid turns the hierarchy into a DAG where two paths can reach the same ancestor.
- **Likely Follow-Up:** *Which types does Java support for classes?* Single, multilevel, and hierarchical—not multiple class inheritance.
- **Common Trap:** Confusing multilevel (`C -> B -> A`) with multiple (`C -> A, B`).
</details>

<details>
<summary>2. [Basic] Why don't Java and C# allow multiple inheritance of classes?</summary>

- **Concise Answer (2–5 sentences):** To avoid the Diamond Problem's complexity—specifically, duplicated base-class state, ambiguous method dispatch, and tricky virtual-base constructor ordering. Instead, they support multiple inheritance of **interfaces**, which define contracts without instance state.
- **Go Deeper:** Removing multiple class inheritance keeps object memory layout simple (single linear chain of fields) and avoids C++'s `virtual` base pointer overhead.
- **Likely Follow-Up:** *How can a Java class reuse behavior from two sources?* By holding references to helper objects (**composition**) and delegating to them.
- **Common Trap:** Saying Java doesn't allow multiple inheritance *at all* (it allows multiple *interface* inheritance).
</details>

<details>
<summary>3. [Intermediate] How does C++ solve the Diamond Problem?</summary>

- **Concise Answer (2–5 sentences):** C++ solves the state-duplication part using **virtual inheritance** (`class B : virtual public A`), which ensures the most-derived class `D` contains only one shared `A` subobject. For method ambiguity, `D` must either override the conflicting method itself or explicitly qualify which parent's version to call (`B::foo()`).
- **Go Deeper:** With virtual inheritance, `D`'s constructor is responsible for directly calling `A`'s constructor—the intermediate `B` and `C` constructor calls to `A` are skipped when constructing `D`.
- **Likely Follow-Up:** *What is the runtime cost of virtual inheritance in C++?* Objects store a hidden offset/pointer (`vbptr`) to locate the virtual base subobject at runtime, slightly increasing object size and member access indirection.
- **Common Trap:** Thinking `virtual` inheritance alone resolves conflicting method implementations in `B` and `C` (you still must override or qualify).
</details>

<details>
<summary>4. [Intermediate] How does Python's MRO (C3 Linearization) handle the Diamond Problem?</summary>

- **Concise Answer (2–5 sentences):** Python uses C3 Linearization to flatten the inheritance DAG into a single deterministic list (`Class.__mro__`). When a method or `super()` is called, Python walks this MRO list from left to right, ensuring every class in the diamond is visited at most once and subclasses always precede their parents.
- **Go Deeper:** You can inspect any class's resolution order with `D.mro()` or `D.__mro__`. If a class hierarchy creates a cyclic or inconsistent ordering (e.g., `class X(A, B)` and `class Y(B, A)` inherited together), Python raises a `TypeError: Cannot create a consistent method resolution order`.
- **Likely Follow-Up:** *What happens if `B` forgets to call `super().__init__()`?* `C.__init__()` and `A.__init__()` will be skipped, breaking cooperative initialization.
- **Common Trap:** Assuming Python uses simple depth-first search (which would call `A` twice or visit `A` before `C`).
</details>

<details>
<summary>5. [Intermediate] How does Java handle conflicting `default` methods in two interfaces?</summary>

- **Concise Answer (2–5 sentences):** If a class implements two interfaces that both provide a `default` method with the same signature, the code fails to compile unless the class explicitly overrides that method. Inside the override, the class can provide new logic or explicitly delegate to a specific parent interface via `InterfaceA.super.method()`.
- **Go Deeper:** There are three resolution rules in Java: (1) Classes always win over interfaces ("class wins" rule), (2) More specific sub-interfaces win over super-interfaces, and (3) Otherwise, the implementing class must override to disambiguate.
- **Likely Follow-Up:** *What if one parent is a concrete class and another is an interface with a `default` method?* The concrete class's method automatically wins.
- **Common Trap:** Thinking Java picks the first interface listed in `implements A, B`.
</details>

<details>
<summary>6. [Advanced] Why are "mixins" considered safer than full multiple inheritance of stateful base classes?</summary>

- **Concise Answer (2–5 sentences):** Mixins are small, focused classes (or traits in Rust/Scala) that add a single orthogonal capability—typically without owning complex mutable state or deep ancestor chains. Because they rarely share a common stateful base class, they avoid diamond state duplication while still enabling clean behavior reuse.
- **Go Deeper:** In Rust, **Traits** can have default methods and require no inheritance hierarchy at all; in Scala, **Traits** are linearized cleanly.
- **Likely Follow-Up:** *When should you prefer composition over mixins?* Whenever the relationship is "has-a" or needs runtime swapping (Strategy pattern).
- **Common Trap:** Turning mixins into bloated stateful base classes, which recreates the exact same coupling as multiple inheritance.
</details>

<details>
<summary>7. [Advanced] Why does the C++ Standard Library (`std::iostream`) use virtual inheritance?</summary>

- **Concise Answer (2–5 sentences):** `std::iostream` inherits from both `std::istream` (input) and `std::ostream` (output), which both inherit from `std::basic_ios`. Using `virtual` inheritance ensures `std::iostream` has only **one** stream buffer pointer and **one** error state (`eofbit`, `failbit`) rather than separate input and output states.
- **Go Deeper:** Without virtual inheritance, reading from `iostream` and checking `fail()` would be ambiguous between `istream::fail()` and `ostream::fail()`.
- **Likely Follow-Up:** *Why is `iostream` often cited as an example of why multiple inheritance is rare?* Because even the standard library needed careful virtual-base design to avoid state duplication.
- **Common Trap:** Claiming virtual inheritance is purely theoretical and never used in real libraries.
</details>

<details>
<summary>8. [Advanced] What is object slicing in C++ inheritance, and how is it avoided?</summary>

- **Concise Answer (2–5 sentences):** Object slicing happens in C++ when a `Derived` object is assigned or passed **by value** to a `Base` variable or parameter. Only the `Base` portion is copied; the `Derived` fields and `vptr` are "sliced off," losing polymorphism. It is avoided by passing objects by reference (`const Base&`) or pointer/smart pointer (`std::unique_ptr<Base>`).
- **Go Deeper:** Java and Python don't suffer from object slicing because object variables hold *references* to heap objects, not inline value copies.
- **Likely Follow-Up:** *How can you prevent callers from accidentally slicing a base class?* Make the base class abstract, or delete its copy constructor/assignment operator.
- **Common Trap:** Passing polymorphic C++ objects by value to functions taking `Base`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** What is the MRO of `D` in Python, and what does `D().show()` print?
```python
class A:
    def show(self): return "A"
class B(A):
    def show(self): return "B->" + super().show()
class C(A):
    def show(self): return "C->" + super().show()
class D(B, C):
    pass
```

<details>
<summary>Solution</summary>

- MRO: `(D, B, C, A, object)`
- Output: `"B->C->A"` (`D` inherits `B.show()`, whose `super()` goes to `C.show()`, whose `super()` goes to `A.show()`).
</details>

**Problem 2:** In Java, `class Child extends Parent implements I1, I2`. `Parent` has a concrete `public void log()` method, and `I1` has `default void log()`. Does `Child` compile without overriding `log()`, and which `log()` runs?

<details>
<summary>Solution</summary>

Yes, it compiles! Under Java's **"class wins"** rule, a concrete (or abstract) method in a superclass (`Parent`) always takes precedence over a `default` method in an interface (`I1`). `Parent.log()` runs.
</details>

---

## 14. Further Reading
- [Python Official Docs — The Python 2.3 Method Resolution Order (C3 Linearization)](https://www.python.org/download/releases/2.3/mro/)
- [cppreference — Derived classes & virtual inheritance](https://en.cppreference.com/w/cpp/language/derived_class)
- [Oracle Java Tutorials — Default Methods](https://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html)

---
**Navigation:** [Previous: Method Overloading vs. Overriding](./05-method-overloading-vs-overriding.md) | [Module Index](./README.md) | [Next: Composition vs. Inheritance](./07-composition-vs-inheritance.md)
