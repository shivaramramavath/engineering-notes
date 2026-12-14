# Object-Oriented Programming (`oop/`)

> **Scope:** Core OOP theory, class/object mechanics, the four pillars, abstract classes vs. interfaces, access control, overloading vs. overriding, inheritance & the diamond problem, composition vs. inheritance, stack/heap/GC lifecycle, exceptions, generics, immutability, equality & hashing, design principles cross-linked to `08-solid-design-patterns`, and language-specific gotchas (Java, C++, Python, JavaScript).

---

## Contents

| # | Topic | Key Concepts | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-oop-fundamentals.md`](./00-oop-fundamentals.md) | State, behavior, identity, message passing, procedural vs. OOP vs. FP | Complete |
| 01 | [`01-classes-objects-constructors.md`](./01-classes-objects-constructors.md) | Blueprints, instantiation, constructor chaining, copy constructors, static factories | Complete |
| 02 | [`02-encapsulation-abstraction-inheritance-polymorphism.md`](./02-encapsulation-abstraction-inheritance-polymorphism.md) | Four pillars, compile-time vs. run-time polymorphism, vtables, fragile base class | Complete |
| 03 | [`03-abstract-class-vs-interface.md`](./03-abstract-class-vs-interface.md) | "Is-a" vs. "can-do", `default` methods, skeletal implementations, structural typing | Complete |
| 04 | [`04-access-modifiers-static-final.md`](./04-access-modifiers-static-final.md) | Visibility boundaries, class vs. instance members, method hiding, `final` semantics | Complete |
| 05 | [`05-method-overloading-vs-overriding.md`](./05-method-overloading-vs-overriding.md) | Signatures, `@Override`, covariant returns, widening vs. boxing, C++ name hiding | Complete |
| 06 | [`06-inheritance-types-and-diamond-problem.md`](./06-inheritance-types-and-diamond-problem.md) | 5 inheritance types, C++ `virtual` inheritance, Python C3 MRO, Java interface rules | Complete |
| 07 | [`07-composition-vs-inheritance.md`](./07-composition-vs-inheritance.md) | Aggregation vs. composition, delegation, class explosion, `InstrumentedHashSet` trap | Complete |
| 08 | [`08-object-lifecycle-and-memory.md`](./08-object-lifecycle-and-memory.md) | Stack vs. Heap, GC Roots, mark-and-sweep vs. ref-counting, RAII, escape analysis | Complete |
| 09 | [`09-exceptions.md`](./09-exceptions.md) | Checked vs. unchecked, stack unwinding, `try-with-resources`, `Result` trade-offs | Complete |
| 10 | [`10-generics-concept.md`](./10-generics-concept.md) | Parametric polymorphism, type erasure vs. monomorphization, variance & PECS | Complete |
| 11 | [`11-immutability.md`](./11-immutability.md) | Defensive copying, shallow vs. deep immutability, thread safety, structural sharing | Complete |
| 12 | [`12-equality-and-hashing-concept.md`](./12-equality-and-hashing-concept.md) | Identity vs. value equality, `equals`/`hashCode` contract, hash collisions, inheritance trap | Complete |
| 13 | [`13-design-principles-link-to-08.md`](./13-design-principles-link-to-08.md) | Cohesion, coupling, Tell-Don't-Ask, Law of Demeter, SOLID & GoF cross-link | Complete |
| 14 | [`14-language-specific-gotchas.md`](./14-language-specific-gotchas.md) | Java, C++, Python, JavaScript OOP differences, `virtual`, MRO, `this`, duck typing | Complete |
| 15 | [`15-interview-bank/00-oop-interview-bank.md`](./15-interview-bank/00-oop-interview-bank.md) | Graded OOP interview questions (108 Qs), rapid-fire one-liners (40), and scenario drills | Complete |
| 16 | [`16-cheatsheets/00-oop-cheatsheets.md`](./16-cheatsheets/00-oop-cheatsheets.md) | Four pillars, compile vs. runtime polymorphism, `equals`/`hashCode`, language matrix | Complete |

---

## Learning Outcomes
After completing this module, you will be able to:
1. Explain and contrast the four OOP pillars—including **compile-time vs. run-time polymorphism**—with concrete dispatch traces.
2. Choose cleanly between **abstract classes**, **interfaces**, and **composition** without falling into class explosion or fragile base class traps.
3. Reason about **stack vs. heap memory**, garbage collection vs. RAII, immutability, generics variance (PECS), and the `equals`/`hashCode` contract.
4. Navigate cross-language OOP differences across **Java, C++, Python, and JavaScript** in technical interviews.

## Prerequisites
- Basic programming fundamentals (variables, functions, conditionals, loops).

## Next Module & Cross-Links
- **Next Module:** [SOLID, Design Principles & Design Patterns Curriculum](../../08-solid-design-patterns/README.md) — full problem-first deep dives into SOLID, GoF patterns, enterprise patterns, and architecture with runnable Java, TypeScript, and Python code.
