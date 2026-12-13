# Generics (Parametric Polymorphism)

> **Summary:** Generics parameterize classes, interfaces, and methods over types so you can write reusable, type-safe algorithms and containers without sacrificing compile-time type checking or resorting to unsafe casts.

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [09 - Exceptions](./09-exceptions.md) |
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
**Generics** (also called **parametric polymorphism**, or **templates** in C++) allow types (`T`, `K`, `V`) to be parameters to classes, interfaces, and methods:
- `List<String>` is a list guaranteed to hold only `String`s.
- `Map<K, V>` maps keys of type `K` to values of type `V`.
- `<T extends Comparable<T>> T max(List<T> items)` is a generic method constrained to comparable types.

---

## 2. Why It Exists
Before generics (e.g., Java 1.4 `List` holding `Object`):
1. **Runtime Cast Failures:** You could accidentally insert an `Integer` into a `List` meant for `String`s; the bug wouldn't surface until a `ClassCastException` crashed at runtime.
2. **Manual Casting Boilerplate:** Every read required `(String) list.get(0)`.
3. **Code Duplication:** Without generics, achieving type safety required writing `StringList`, `IntList`, `UserList` separately.

Generics move type errors from **runtime** to **compile time** while keeping a single reusable implementation.

---

## 3. Intuition & Analogy
Think of a **labeled shipping box `Box<T>`**:
- Without generics (`Box<Object>`): An unlabeled box where anyone can toss in a book or a bowling ball, and you only find out your mistake when you drop it on your foot at runtime.
- With generics (`Box<Book>`): A box with a strict scanner at the opening—if someone tries to put a `Shoe` inside, the compiler rejects it at the factory door before the program ever runs.

---

## 4. How It Works
Two major implementation strategies exist across OOP languages:

```mermaid
flowchart LR
    G["Generic Source: Box&lt;T&gt;"] --> Java["Java: Type Erasure"]
    G --> Cpp["C++ / Rust: Monomorphization"]
    Java --> JDesc["1 bytecode class Box&lt;Object&gt; + compiler-inserted casts"]
    Cpp --> CDesc["Separate machine code generated per concrete type (Box&lt;int&gt;, Box&lt;User&gt;)"]
```

### Variance (Covariance, Contravariance, Invariance)
Even though `Dog` is a subtype of `Animal`, generic containers are **invariant** by default: `List<Dog>` is **not** a subtype of `List<Animal>`! (If it were, you could put a `Cat` into a `List<Dog>` via an `Animal` alias.)
To safely allow flexibility, languages use **bounded wildcards** (Java) or variance annotations (`in`/`out` in Kotlin/C#), summarized by **PECS**:
- **Producer `extends` (Covariant):** `? extends Animal` — you can **read** `Animal`s out safely, but cannot add unknown subtypes in.
- **Consumer `super` (Contravariant):** `? super Dog` — you can **write** `Dog`s in safely, but reading only guarantees `Object`.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Type Parameter (`<T>`)** | A placeholder type variable declared on a generic class, interface, or method. |
| **Bounded Type Parameter** | Restricting `T` to subtypes of a bound (e.g., `<T extends Number>`). |
| **Type Erasure** | Java's mechanism where generic type arguments are checked at compile time and erased to their bounds (`Object`) in bytecode. |
| **Monomorphization** | C++/Rust's mechanism generating specialized compiled code for each concrete type instantiation. |
| **Invariance** | `Container<Dog>` has no subtype relationship to `Container<Animal>`. |
| **Covariance (`? extends T`)** | Preserves subtype direction (`List<Dog>` fits `List<? extends Animal>`) for reading. |
| **Contravariance (`? super T`)** | Reverses subtype direction (`List<Animal>` fits `List<? super Dog>`) for writing. |

---

## 6. Worked Example / Numerical
Trace **why invariance protects type safety** and **how PECS wildcards work** in Java:

```java
// 1. Why arrays are unsafe (arrays are covariant in Java) vs. Generics (invariant):
Object[] arr = new String[2];
arr[0] = 42; // Compiles! Throws ArrayStoreException at RUNTIME.

// List<Object> list = new ArrayList<String>(); // COMPILE ERROR (safe!)

// 2. PECS: Copy from src (Producer) to dst (Consumer)
static <T> void copy(List<? extends T> src, List<? super T> dst) {
    for (T item : src) {   // src produces T (or subtype of T)
        dst.add(item);     // dst consumes T (accepts T or supertype of T)
    }
}
```

**Trace of `copy(dogs, animals)` where `dogs: List<Dog>`, `animals: List<Object>`:**
- Compiler infers `T = Dog` (or `Animal`).
- `src` is `List<? extends Dog>` -> `List<Dog>` matches! Reading yields `Dog`.
- `dst` is `List<? super Dog>` -> `List<Object>` matches (since `Object` is a supertype of `Dog`)! `dst.add(dog)` is 100% type-safe.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Strategy | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Type Erasure (Java)** | Binary backwards compatibility; zero code bloat (one class file). | Cannot do `new T()`, `instanceof T`, or `T[]`; primitives require boxing (`Integer` instead of `int`). |
| **Monomorphization (C++/Rust)** | Zero runtime overhead; works directly with primitives (`vector<int>`); enables inlining. | Larger binary size ("code bloat") and slower compile times. |
| **Reified Generics (C# CLR)** | Runtime knows `T` (`typeof(T)`); primitives work without boxing (`List<int>`). | Slightly more complex VM runtime support. |

---

## 8. Comparison Table
| Feature | Java Generics | C# Generics | C++ Templates | Python (`typing`) |
| :--- | :--- | :--- | :--- | :--- |
| **Mechanism** | Type Erasure | Reified in CLR (primitives specialized) | Compile-time Monomorphization | Type hints (static checkers like `mypy`; erased at runtime) |
| **Primitives Allowed?** | No (must box: `List<Integer>`) | Yes (`List<int>`) | Yes (`std::vector<int>`) | Everything is an object |
| **Runtime `typeof(T)`?** | No | Yes | Yes (compile-time `T`) | No (unless inspected via `typing.get_args`) |
| **Type Checking** | Compile time | Compile time + Runtime | Compile time (duck-typed until C++20 Concepts) | Optional static (`mypy`/`pyright`), not enforced at runtime |

---

## 9. Real-World Usage
- **Collections & Data Structures:** `List<T>`, `Map<K, V>`, `Optional<T>`, `CompletableFuture<T>`.
- **Generic Repositories & Services:** `interface Repository<T, ID> { Optional<T> findById(ID id); }` eliminates writing separate CRUD interfaces for `User`, `Order`, `Product`.
- **Functional Interfaces:** `Function<T, R>`, `Predicate<T>`, `Comparator<T>` power stream pipelines and sorting.

---

## 10. Common Misconceptions
1. **"If `Dog` extends `Animal`, then `List<Dog>` is a `List<Animal>`."**
   False. Generics are **invariant** by default. Use `List<? extends Animal>` when you only need to read `Animal`s.
2. **"In Java, `List<String>` and `List<Integer>` are two different classes at runtime."**
   False. Due to **type erasure**, both compile to the single raw `List` class—`list1.getClass() == list2.getClass()` is `true`!
3. **"Python type hints like `list[int]` enforce types at runtime."**
   False. Python's runtime ignores generic type annotations; they are checked by external tools (`mypy`, `pyright`, IDE) or validation libraries like `pydantic`.

---

## 11. Quick Revision
- **Generics** provide compile-time type safety and eliminate manual casts and duplicate container classes.
- **Java** uses **type erasure** (backwards compatible, no `new T()`, no primitives); **C++** uses **monomorphization** (fast, supports primitives, larger binaries); **C#** uses **reified generics**.
- Generics are **invariant** (`List<Dog>` $\neq$ `List<Animal>`).
- **PECS:** **P**roducer `extends` (`? extends T` for reading), **C**onsumer `super` (`? super T` for writing).
- **1-Minute Spoken Interview Answer:** "Generics—or parametric polymorphism—let us parameterize classes and methods by type so we can write reusable code with compile-time type safety and no unsafe casts. Because generic containers are invariant (`List<Dog>` is not a `List<Animal>`), languages provide variance wildcards—following the PECS rule: Producer `extends` when reading values out, and Consumer `super` when writing values in. Under the hood, Java implements generics via type erasure for backwards compatibility, C++ uses monomorphization to generate specialized code per type, and C# reifies generic types in the CLR."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are generics, and what problems do they solve?</summary>

- **Concise Answer (2–5 sentences):** Generics allow you to define classes, interfaces, and methods with type parameters (e.g., `List<T>`). They eliminate manual type-casting boilerplate, prevent code duplication across types, and catch type mismatches at compile time instead of crashing with `ClassCastException` at runtime.
- **Go Deeper:** For example, `List<String>` ensures the compiler rejects `list.add(123)` immediately, whereas a raw `List` would accept `123` and fail later when a reader casts it to `String`.
- **Likely Follow-Up:** *What happens if you use a raw type like `List` in modern Java?* You lose compile-time type safety and get compiler unchecked warnings; raw types exist only for pre-Java 5 backwards compatibility.
- **Common Trap:** Thinking generics are only for collections like `List` and `Map`.
</details>

<details>
<summary>2. [Basic] Why isn't `List<Dog>` a subtype of `List<Animal>` even though `Dog` is an `Animal`?</summary>

- **Concise Answer (2–5 sentences):** Because `List` is mutable! If `List<Dog>` were a subtype of `List<Animal>`, you could assign `List<Animal> animals = dogs;` and then call `animals.add(new Cat())`, corrupting a list that is supposed to contain only `Dog`s. Making generics **invariant** prevents this at compile time.
- **Go Deeper:** Java arrays *are* covariant (`Animal[] a = new Dog[2]`), which is widely considered a historical design flaw—assigning `a[0] = new Cat()` compiles and throws `ArrayStoreException` at runtime.
- **Likely Follow-Up:** *How do you write a method that accepts both `List<Dog>` and `List<Cat>` if it only reads?* Use `List<? extends Animal>`.
- **Common Trap:** Assuming subtype relationships carry over automatically into generic containers.
</details>

<details>
<summary>3. [Intermediate] Explain Type Erasure in Java and its limitations.</summary>

- **Concise Answer (2–5 sentences):** Type erasure means the Java compiler checks all generic types at compile time, then strips out the type arguments (replacing `T` with `Object` or its upper bound) and inserts casts in the generated bytecode. Because `T` doesn't exist at runtime, you cannot do `new T()`, `obj instanceof List<String>`, create `new T[]` arrays, or overload two methods that differ only by generic type (`foo(List<String>)` and `foo(List<Integer>)`).
- **Go Deeper:** Type erasure was chosen in Java 5 so old pre-generics bytecode could interoperate seamlessly with new generic libraries without changing the JVM bytecode format.
- **Likely Follow-Up:** *How do you work around `new T()` in Java?* Pass a `Class<T>` token or a `Supplier<T>` factory into the constructor/method.
- **Common Trap:** Trying to check `if (x instanceof T)` or `if (list instanceof List<String>)` at runtime in Java.
</details>

<details>
<summary>4. [Intermediate] Explain the PECS rule (`? extends T` vs. `? super T`).</summary>

- **Concise Answer (2–5 sentences):** PECS stands for **Producer `extends`, Consumer `super`**. Use `? extends T` when a parameter *produces* `T` values for you to read (e.g., `Collection<? extends Number>` lets you read `Number`s from `List<Integer>` or `List<Double>`). Use `? super T` when a parameter *consumes* `T` values that you write into it (e.g., `List<? super Integer>` lets you add `Integer`s into `List<Number>` or `List<Object>`).
- **Go Deeper:** If a parameter both produces and consumes `T`, use an exact invariant type `List<T>` (no wildcard). Notice `Comparator<? super T>` is a classic consumer: a `Comparator<Animal>` can compare `Dog`s!
- **Likely Follow-Up:** *Why can't you add a `Dog` to `List<? extends Animal>`?* Because at runtime the list might actually be a `List<Cat>`!
- **Common Trap:** Mixing up `extends` and `super` when writing library APIs.
</details>

<details>
<summary>5. [Intermediate] Compare Java Type Erasure vs. C++ Templates (Monomorphization).</summary>

- **Concise Answer (2–5 sentences):** Java compiles a generic class once into a single bytecode class (`List`), erasing type parameters and requiring reference types (boxing primitives). C++ templates stamp out separate specialized machine code for every concrete type used (`std::vector<int>`, `std::vector<double>`), supporting primitives directly with zero boxing or virtual dispatch overhead, at the cost of larger binaries and longer compile times.
- **Go Deeper:** C++ templates also support **template metaprogramming** and specialization (`template<> class Foo<bool>`), whereas Java generics are strictly for type-safe polymorphism.
- **Likely Follow-Up:** *Where does C# sit between Java and C++?* C# reifies generics in the CLR: reference types share one JITted implementation, while each value type (`int`, `struct`) gets specialized machine code with no boxing.
- **Common Trap:** Thinking Java generates separate `.class` files for `List<String>` and `List<Integer>`.
</details>

<details>
<summary>6. [Intermediate] Why doesn't Java allow `List<int>` (generic primitives)?</summary>

- **Concise Answer (2–5 sentences):** Because Java's type erasure replaces `T` with `Object` (a pointer/reference), and primitive types (`int`, `double`) do not inherit from `Object` and have varying byte sizes. Therefore, Java requires boxed wrapper types (`List<Integer>`), which incurs heap allocation and pointer-chasing overhead.
- **Go Deeper:** Project Valhalla in OpenJDK is working on value types and specialized generics to eventually bridge this gap. Meanwhile, performance-critical libraries use specialized primitive collections (e.g., `IntArrayList`) or `int[]`.
- **Likely Follow-Up:** *Why is `List<Integer>` much slower/heavier than `int[]`?* An `int[]` stores 4 bytes per element contiguously; `List<Integer>` stores an array of references pointing to heap-allocated `Integer` objects (16+ bytes each + header), hurting cache locality.
- **Common Trap:** Ignoring the memory and cache cost of autoboxing in generic collections.
</details>

<details>
<summary>7. [Advanced] What is a "type token" (or super type token) in Java, and why is it needed?</summary>

- **Concise Answer (2–5 sentences):** Because type erasure removes `T` at runtime, frameworks like Jackson or Spring cannot tell what `T` is in `deserialize(json)`. Passing a `Class<T>` parameter (`deserialize(json, User.class)`) provides a **type token** at runtime. For nested generics like `List<User>`, libraries use **super type tokens** (`new TypeReference<List<User>>() {}`)—an anonymous subclass whose superclass generic signature *is* preserved in bytecode metadata and readable via reflection.
- **Go Deeper:** `ParameterizedType` via `getClass().getGenericSuperclass()` is the reflection API that powers Jackson's `TypeReference` and Gson's `TypeToken`.
- **Likely Follow-Up:** *Does `new ArrayList<User>(){}` also preserve `User`?* Yes, because creating an anonymous subclass bakes `ArrayList<User>` into the subclass's class-file signature attribute.
- **Common Trap:** Saying *all* generic type info is 100% gone from `.class` files (class/field/superclass declarations retain signature metadata for reflection; *instance* runtime type args are erased).
</details>

<details>
<summary>8. [Advanced] What is Heap Pollution, and how does `@SafeVarargs` relate to it?</summary>

- **Concise Answer (2–5 sentences):** Heap pollution occurs when a variable of a parameterized type refers to an object that is *not* of that parameterized type (for example, mixing raw types with generics, or combining generics with varargs `T...` since varargs creates an `Object[]` array under the hood). `@SafeVarargs` asserts that a generic varargs method does not store unsafe elements into the varargs array or expose the array reference, suppressing compiler warnings.
- **Go Deeper:** If `static <T> void bad(List<T>... lists)` casts `Object[] arr = lists;` and puts a `List<Integer>` into `arr[0]`, a caller passing `List<String>` will crash later with `ClassCastException`.
- **Likely Follow-Up:** *Where can `@SafeVarargs` be applied?* Only on `static`, `final`, or `private` methods/constructors that cannot be overridden.
- **Common Trap:** Suppressing unchecked generic warnings blindly without verifying type safety.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Which lines compile in Java?
```java
List<Number> a = new ArrayList<Integer>();          // Line 1
List<? extends Number> b = new ArrayList<Integer>(); // Line 2
b.add(10);                                          // Line 3
Number n = b.get(0);                                // Line 4
```

<details>
<summary>Solution</summary>

- **Line 1:** **Fails** (generics are invariant).
- **Line 2:** **Compiles** (`Integer extends Number`).
- **Line 3:** **Fails** (cannot add to `? extends Number` because `b` could be a `List<Double>`).
- **Line 4:** **Compiles** (any element in `? extends Number` is guaranteed to be a `Number`).
</details>

**Problem 2:** Write a generic `Pair<K, V>` class and a generic static method `swap(Pair<A, B> p)` that returns `Pair<B, A>`.

<details>
<summary>Solution</summary>

```java
class Pair<K, V> {
    final K first;
    final V second;
    Pair(K first, V second) { this.first = first; this.second = second; }

    static <A, B> Pair<B, A> swap(Pair<A, B> p) {
        return new Pair<>(p.second, p.first);
    }
}
```
</details>

---

## 14. Further Reading
- [Oracle Java Tutorials — Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html)
- [cppreference — Templates](https://en.cppreference.com/w/cpp/language/templates)
- [Python Official Docs — `typing` (Support for type hints)](https://docs.python.org/3/library/typing.html)

---
**Navigation:** [Previous: Exceptions](./09-exceptions.md) | [Module Index](./README.md) | [Next: Immutability](./11-immutability.md)
