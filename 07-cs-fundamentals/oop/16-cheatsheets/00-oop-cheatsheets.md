# Object-Oriented Programming Cheatsheets

> **Summary:** One-stop last-minute reference for OOP interviews: 4 pillars, class vs abstract class vs interface, UML relationships, vtable dispatch mechanics, Rule of 0/3/5, access modifiers, SOLID quick reference, and cross-language gotchas.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Object-Oriented Programming (OOP) |
| **Level** | All Levels |
| **Prerequisites** | [OOP Interview Question Bank](../15-interview-bank/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 10–15 min (Quick Reference) |
| **Status** | Complete |

---

## Table of Contents
- [1. The Four Pillars of OOP](#1-the-four-pillars-of-oop)
- [2. Class vs Abstract Class vs Interface vs Trait/Mixin](#2-class-vs-abstract-class-vs-interface-vs-traitmixin)
- [3. UML Relationships & Ownership](#3-uml-relationships--ownership)
- [4. Inheritance vs Composition Decision Matrix](#4-inheritance-vs-composition-decision-matrix)
- [5. Polymorphism, Binding & vtable Layout](#5-polymorphism-binding--vtable-layout)
- [6. Overloading vs Overriding vs Hiding](#6-overloading-vs-overriding-vs-hiding)
- [7. Object Lifecycle & Rule of 0 / 3 / 5](#7-object-lifecycle--rule-of-0--3--5)
- [8. Access Modifiers & Coupling/Cohesion](#8-access-modifiers--couplingcohesion)
- [9. SOLID Principles Quick Reference](#9-solid-principles-quick-reference)
- [10. Cross-Language Gotchas (Java, C++, Python, JS/TS)](#10-cross-language-gotchas-java-c-python-jsts)

---

## 1. The Four Pillars of OOP

| Pillar | Core Idea | Mechanism | Primary Benefit |
| :--- | :--- | :--- | :--- |
| **Encapsulation** | Bundle state + behaviour; restrict direct access to invariants | Access modifiers (`private`/`protected`), validated methods | Protects object invariants; localises state mutations |
| **Abstraction** | Expose *what* an object does, hide *how* it does it | Interfaces, abstract classes, public APIs | Reduces cognitive load; decouples callers from implementation |
| **Inheritance** | Reuse and extend a base type's contract/implementation ("is-a") | `extends` / `:` / subclassing | Polymorphic substitutability; shared base behaviour |
| **Polymorphism** | One interface, multiple runtime behaviours | Dynamic dispatch (`virtual`/override), generics, overloading | Extensibility without modifying callers (OCP) |

> **Key Distinction:** **Encapsulation** is *data hiding & invariant protection* (how state is guarded); **Abstraction** is *interface simplification* (what operations are exposed).

---

## 2. Class vs Abstract Class vs Interface vs Trait/Mixin

| Feature | Concrete Class | Abstract Class | Interface (Modern Java/C#) | Trait / Mixin |
| :--- | :--- | :--- | :--- | :--- |
| **Instantiable?** | Yes | No | No | No |
| **Mutable Instance Fields?** | Yes | Yes | No (constants only; C# properties excepted) | Depends on language (Rust traits: no fields; Python mixins: yes) |
| **Constructors?** | Yes | Yes (called via `super()`) | No | No (or cooperative `super().__init__`) |
| **Multiple Inheritance?** | Single in Java/C#; Multiple in C++/Python | Single in Java/C#; Multiple in C++/Python | **Yes** (multiple `implements`) | **Yes** (composed horizontally) |
| **Method Implementations?** | All | Mix of abstract + concrete | Abstract + `default`/`static` | Concrete reusable methods |
| **Use When** | Complete domain entity/value | Shared state + partial template ("is-a") | Pure capability contract ("can-do") | Orthogonal reusable behaviour across unrelated classes |

---

## 3. UML Relationships & Ownership

| Relationship | Meaning | Lifetime Ownership | Multiplicity / Coupling | Code Example |
| :--- | :--- | :--- | :--- | :--- |
| **Dependency** | "uses-a" (temporary) | None | Weakest (parameter / local var) | `void print(Formatter f)` |
| **Association** | "knows-a" (peer link) | Independent lifetimes | Loose | `Teacher` <-> `Student` |
| **Aggregation** | "has-a" (shared whole-part) | Part **outlives** Whole | Moderate (injected via constructor/setter) | `Department` o-- `Professor` |
| **Composition** | "owns-a" (exclusive whole-part) | Part **dies with** Whole | Strongest ownership | `House` *-- `Room` |
| **Generalisation** | "is-a" (class inheritance) | Subclass extends Base | Tightest coupling (white-box) | `Dog` --|> `Animal` |
| **Realisation** | "can-do" (implements contract) | N/A | Loose (contract-only) | `ArrayList` ..|> `List` |

```text
Tightest Coupling:  Inheritance > Composition > Aggregation > Association > Dependency
```

---

## 4. Inheritance vs Composition Decision Matrix

| Criterion | Choose Inheritance ("is-a") | Choose Composition ("has-a") |
| :--- | :--- | :--- |
| **LSP Check** | Subclass satisfies *every* behavioural contract of Base | Behaviour is delegated; no substitutability promise needed |
| **Runtime Flexibility** | Static—bound at compile/class-definition time | **Dynamic**—can swap strategies at runtime |
| **Coupling** | White-box: subclass depends on base internals | Black-box: depends only on component's public interface |
| **Multiple Behaviours** | Causes class explosion (`BufferedEncryptedCompressedStream`) | Composes cleanly via decorators/strategies |
| **Fragile Base Class Risk** | High (base changes can silently break subclasses) | Low (isolated behind interface) |

---

## 5. Polymorphism, Binding & vtable Layout

### Static vs Dynamic Binding
| Aspect | Static (Early) Binding | Dynamic (Late) Binding |
| :--- | :--- | :--- |
| **Resolved At** | Compile time | Runtime |
| **Applies To** | Overloading, `static`, `private`, `final`/non-`virtual` methods | Overridden `virtual` / interface methods |
| **Mechanism** | Direct function call (`CALL addr`) | Indirect lookup via `vptr -> vtable[slot]` |
| **Overhead** | Zero indirection; easily inlined | 1–2 pointer dereferences; devirtualised by JIT/PGO when monomorphic |

### C++ / JVM vtable Memory Layout (Conceptual)
```text
Stack / Reference           Heap / Object Instance              Class Metadata (Read-Only)
+-----------+               +--------------------+              +------------------------+
| Animal* p | ------------> | vptr               | -----------> | Dog::vtable            |
+-----------+               | age = 4            |              | [0] &Dog::speak()      |
                            | breed = "Beagle"   |              | [1] &Dog::~Dog()       |
                            +--------------------+              | [2] &Animal::breathe() |
                                                                +------------------------+
```
- Every class with at least one virtual method has **one `vtable`** shared across all its instances.
- Every object instance carries **one hidden `vptr`** (8 bytes on 64-bit) pointing to its runtime class's `vtable`.

---

## 6. Overloading vs Overriding vs Hiding

| Property | Method Overloading | Method Overriding | Method Hiding (`static` / non-`virtual`) |
| :--- | :--- | :--- | :--- |
| **Where** | Same class (or subclass adding new signature) | Subclass | Subclass |
| **Method Name** | Same | Same | Same |
| **Parameter List** | **Must differ** (count, types, or order) | **Must be identical** | Identical |
| **Return Type** | Can differ (cannot differ *only* by return type) | Same or **covariant** (subtype) | Same |
| **Binding** | Compile-time (static type of arguments) | Runtime (actual object type) | Compile-time (reference type) |
| **Access Modifier** | Any | Cannot be *more* restrictive than parent | Any |

---

## 7. Object Lifecycle & Rule of 0 / 3 / 5

### C++ Resource Management Rules
| Rule | When It Applies | Special Member Functions |
| :--- | :--- | :--- |
| **Rule of Zero** | Class manages no raw resources (uses `std::unique_ptr`, `std::vector`, `std::string`) | Write **none**; compiler generates optimal defaults |
| **Rule of Three** | Pre-C++11 class manually manages a raw resource | Destructor + Copy Constructor + Copy Assignment (`=`) |
| **Rule of Five** | Modern C++ class manually manages a raw resource | Rule of Three + **Move Constructor** (`&&`) + **Move Assignment** (`&&`) |

### Copy vs Move Semantics
```text
Copy (lvalue):  Allocates new resource -> duplicates bytes -> source remains unchanged.
Move (rvalue):  Steals pointer/handle  -> nulls out source -> O(1), noexcept!
```

### Construction & Destruction Order
```text
Construction: Base fields -> Base ctor -> Derived fields -> Derived ctor
Destruction:  Derived dtor -> Derived fields -> Base dtor -> Base fields
```
> **Rule:** Never call `virtual` methods inside a constructor or destructor—in C++ it dispatches to the *current* class (not Derived); in Java/C# it runs on an *uninitialised* Derived object!

---

## 8. Access Modifiers & Coupling/Cohesion

### Visibility Matrix (Java / C++ / C# Comparison)
| Modifier | Same Class | Same Package / Namespace | Subclass (Other Package) | World |
| :--- | :---: | :---: | :---: | :---: |
| `private` | Yes | No | No | No |
| *(default / package-private in Java)* | Yes | Yes | No | No |
| `protected` (Java) | Yes | **Yes** | Yes | No |
| `protected` (C++ / C#) | Yes | No | Yes | No |
| `public` | Yes | Yes | Yes | Yes |

### Coupling & Cohesion Spectrum
- **Cohesion (aim HIGH):** Functional (best) > Sequential > Communicational > Procedural > Temporal > Logical > Coincidental (worst).
- **Coupling (aim LOW):** Message/Data (best) > Stamp > Control > External > Common (global state) > Content (worst: reaching into private internals).
- **Law of Demeter:** Only talk to `this`, parameters, objects you create, or direct fields—avoid train wrecks (`a.getB().getC().doX()`).

---

## 9. SOLID Principles Quick Reference

| Letter | Principle | One-Line Rule | Classic Violation |
| :---: | :--- | :--- | :--- |
| **S** | **Single Responsibility** | A class should have only **one reason to change** (one actor/axis of change). | `UserService` handling DB SQL, password hashing, and email formatting. |
| **O** | **Open/Closed** | Open for **extension**, closed for **modification**. | `switch(paymentType)` edited every time a new payment method is added. |
| **L** | **Liskov Substitution** | Subtypes must be **behaviourally substitutable** for their base types. | `Square extends Rectangle` breaking `setWidth`/`setHeight` independence. |
| **I** | **Interface Segregation** | Clients should not be forced to depend on methods they **do not use**. | Fat `Worker` interface forcing `Robot` to implement `eat()`. |
| **D** | **Dependency Inversion** | High-level policy depends on **abstractions**, not concrete details. | `OrderProcessor` directly instantiating `new MySQLDatabase()`. |

---

## 10. Cross-Language Gotchas (Java, C++, Python, JS/TS)

| Topic | Java | C++ | Python | JS / TypeScript |
| :--- | :--- | :--- | :--- | :--- |
| **Multiple Inheritance** | Classes: Single; Interfaces: Multiple | Classes: Multiple (`virtual` base solves diamond) | Multiple via **C3 Linearization (MRO)** | Single prototype chain (TS supports multiple interfaces) |
| **Destruction** | GC (non-deterministic); use `try-with-resources` (`AutoCloseable`) | **Deterministic RAII**; always mark base dtor `virtual` | Refcounting + cyclic GC; use `with` (`__enter__`/`__exit__`) | GC; no deterministic destructor (`using` in newer TS) |
| **Equality** | `==` is reference identity; `.equals()` is value (must pair with `hashCode()`) | `==` is operator-overloadable value equality | `is` is identity; `==` calls `__eq__()` | `===` is strict identity/primitive equality (no operator overloading) |
| **Generics** | **Type Erasure** at runtime (`List<String>` -> `List`) | **Templates**: monomorphised at compile time (zero runtime cost, code bloat) | Runtime type hints only (erased unless inspected) | TS types erased completely in emitted JS |
| **`this` / `self`** | Implicit `this` (always bound to instance) | Implicit `this` pointer (`const` methods make `this` `const T*`) | Explicit `self` first parameter | **Dynamic `this`** based on *call site*; arrow functions capture lexical `this` |
| **Default Virtual?** | **Yes** (all non-`static`, non-`private`, non-`final` methods) | **No** (must explicitly write `virtual`; zero overhead otherwise) | **Yes** (all attribute lookups are dynamic) | **Yes** (prototype chain lookup) |
| **Classic Pitfall** | String pool `==`, `Cloneable` broken contract, `HashMap` key mutation | **Object slicing** when passing Derived by value, missing `virtual` dtor | **Mutable default arg** (`def f(x=[])`), class var vs instance var shadowing | Detached method loses `this` (`const fn = obj.method; fn()`) |

---
**Navigation:** [Previous: OOP Interview Question Bank](../15-interview-bank/00-oop-interview-bank.md) | [Module Index](./README.md)
