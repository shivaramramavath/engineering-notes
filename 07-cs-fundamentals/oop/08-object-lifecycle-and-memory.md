# Object Lifecycle & Memory (Stack, Heap, and Garbage Collection)

> **Summary:** Objects live through allocation, initialization, active use, and reclamation; local variables and references live on the thread-private Stack, while dynamically allocated objects live on the shared Heap and are reclaimed manually (C++) or via Garbage Collection (Java, Python, JS).

| Attribute | Details |
| :--- | :--- |
| **Subject** | OOP |
| **Level** | Intermediate |
| **Prerequisites** | [07 - Composition vs. Inheritance](./07-composition-vs-inheritance.md) |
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
Every object passes through four lifecycle phases:
1. **Allocation:** Memory is reserved (on the Stack or Heap).
2. **Initialization:** Constructors set initial fields and invariants.
3. **Active Use:** Methods read/mutate the object via stack references or pointers.
4. **Reclamation / Destruction:** Memory and OS resources are released when the object is no longer needed.

Two primary memory regions govern OOP execution:
- **Stack:** A fast, LIFO, per-thread memory region storing function call frames, local primitives, and **object references** (pointers). Freed automatically when a function returns.
- **Heap:** A larger, shared memory pool storing dynamically allocated **objects** (and their instance fields) whose lifetimes can outlive the function that created them. Reclaimed manually (`delete`/`free`), via reference counting/RAII, or by a **Garbage Collector (GC)**.

---

## 2. Why It Exists
- **Why Stack alone isn't enough:** Stack frames vanish as soon as a method returns, and stack size is small/fixed (typically 1–8 MB). Returning a newly created object or sharing it across threads requires **Heap** allocation.
- **Why Garbage Collection exists:** Manual `malloc`/`free` or `new`/`delete` in C/C++ causes catastrophic bugs: **memory leaks** (forgetting to free), **dangling pointers** (use-after-free), and **double frees**. Tracing GC and smart pointers automate reclamation safely.

---

## 3. Intuition & Analogy
Think of a **chef's workbench (Stack)** vs. a **walk-in pantry (Heap)**:
- **Stack:** The small cutting board right in front of you. You put a sticky note (`ref = #402`) and a timer (`int x = 5`) on it while prepping a dish. The moment you finish the dish (method returns), you wipe the cutting board clean.
- **Heap:** The large pantry where actual ingredients (`User` objects) sit on numbered shelves (`#402`). Even if you throw away one sticky note, if another chef still has a sticky note pointing to `#402`, the ingredient stays.
- **Garbage Collector:** The overnight janitor who walks in, checks every active sticky note on all cutting boards (GC Roots), marks every shelf still referenced, and clears out unmarked shelves.

---

## 4. How It Works
```mermaid
flowchart LR
    subgraph Stack["Thread Stack (LIFO)"]
        F1["main() frame: int a = 10; User u = 0x100"]
        F2["helper() frame: String s = 0x200"]
    end
    subgraph Heap["Shared Heap"]
        O1["0x100: User { name: 0x200 }"]
        O2["0x200: String 'Alice'"]
        O3["0x300: Unreachable TempUser (Garbage)"]
    end
    F1 -->|"reference"| O1
    F2 -->|"reference"| O2
    O1 -->|"field ref"| O2
```

**How Tracing Garbage Collection Works (Mark-and-Sweep / Generational):**
1. **GC Roots:** Start from live references on thread stacks, CPU registers, `static` class variables, and JNI handles.
2. **Mark Phase:** Traverse the object graph from GC Roots, marking every reachable object as live. (Notice cycles like `A <-> B` with no path from any root are **not** marked—unlike naive reference counting!)
3. **Sweep / Compact Phase:** Reclaim unmarked objects (`0x300`) and optionally compact live objects together to eliminate heap fragmentation and allow fast bump-pointer allocation.
4. **Generational Hypothesis:** Most objects die young! Modern GCs (JVM G1/ZGC, .NET, V8) partition the heap into **Young Generation** (Eden + Survivor spaces, collected frequently and fast) and **Old/Tenured Generation** (long-lived objects).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Stack Frame** | Per-call memory block holding local variables, parameters, and return address. |
| **Heap** | Dynamic memory pool for objects whose lifetimes are independent of call-stack scope. |
| **GC Root** | An entry point for reachability tracing (stack locals, static fields, active threads). |
| **Mark-and-Sweep** | Tracing GC algorithm that marks reachable objects from roots, then frees unmarked objects. |
| **Reference Counting** | Tracking how many pointers reference an object; frees at count 0 (fails on cycles without cycle detector). |
| **Memory Leak (Managed)** | Holding unintended references (e.g., static caches, unclosed listeners) so GC cannot reclaim unused objects. |
| **Escape Analysis** | JIT optimization that allocates an object on the Stack (or eliminates it via scalar replacement) if it never escapes the method. |
| **RAII** | C++ idiom tying resource lifetime (memory, locks, files) to stack object scope/destructors. |

---

## 6. Worked Example / Numerical
Trace **object reachability** and **reference-counting vs. tracing GC** on a cyclic graph:

```java
class Node {
    Node next;
}

void buildCycle() {
    Node a = new Node(); // Heap @ 0x100
    Node b = new Node(); // Heap @ 0x200
    a.next = b;          // 0x100 -> 0x200
    b.next = a;          // 0x200 -> 0x100
} // Stack frame pops: local refs 'a' and 'b' are destroyed!
```

**Analysis:**
- **Reference Counting alone:**
  - `0x100` has refcount = 2 (`a` + `b.next`). `0x200` has refcount = 2 (`b` + `a.next`).
  - When `buildCycle()` returns, `a` and `b` pop off the stack -> `0x100` refcount drops to **1** (`b.next`), `0x200` refcount drops to **1** (`a.next`).
  - Neither reaches 0 -> **Memory leak** unless a cyclic GC runs (Python's `gc` module) or weak references (`weak_ptr`) are used!
- **Tracing GC (Java / C# / V8):**
  - After `buildCycle()` returns, no GC Root points to `0x100` or `0x200`.
  - Mark phase marks neither -> Sweep phase reclaims **both** `0x100` and `0x200` immediately.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Memory Strategy | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **Manual / RAII (`C++`)** | Deterministic destruction; zero GC pauses; minimal memory overhead. | Risk of dangling pointers/leaks if raw pointers are misused; developer manages ownership. |
| **Tracing GC (`Java`, `C#`, `Go`)** | Eliminates use-after-free and cyclic leaks; fast bump-pointer allocation. | Stop-the-world (STW) tail latency pauses (mitigated by ZGC/Shenandoah); ~2–3x RAM headroom needed. |
| **Reference Counting (`Swift ARC`, `Python` primary)** | Immediate reclamation when count hits 0; no big STW sweeps. | Atomic increment/decrement overhead on every copy; requires `weak` refs or cycle collector for cycles. |

---

## 8. Comparison Table
| Dimension | Stack Memory | Heap Memory |
| :--- | :--- | :--- |
| **Allocation / Free** | Automatic (LIFO stack pointer move, $O(1)$) | Dynamic (allocator free-list / bump pointer + GC/free) |
| **Lifetime** | Tied strictly to function/block scope | Independent; lives until freed or unreachable |
| **Thread Sharing** | Thread-private (no synchronization needed) | Shared across all threads (requires thread-safe allocation/GC) |
| **Size Limit** | Small & fixed (e.g., 1 MB/thread; `StackOverflowError`) | Large, grows up to OS/VM limits (`OutOfMemoryError`) |
| **Contents (Java/Python)** | Primitives & object references | All object instances and arrays |
| **Contents (C++)** | Local objects (`Foo f;`), primitives, pointers | `new Foo()` / `std::make_unique<Foo>()` |

---

## 9. Real-World Usage
- **JVM (G1GC / ZGC):** Enterprise Java services tune heap sizes and use generational GC to keep pause times under a few milliseconds.
- **C++ Smart Pointers (`std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr`):** Express single vs. shared ownership explicitly; `weak_ptr` breaks parent-child reference cycles.
- **Python (`CPython`):** Combines **reference counting** (for immediate cleanup of non-cyclic objects) with a **generational cyclic garbage collector** (to break reference cycles).
- **Non-Memory Resources (`try-with-resources` / `with`):** Even in GC languages, file handles, sockets, and DB connections must be closed deterministically via `AutoCloseable` (Java) or context managers (`with` in Python), never left to GC.

---

## 10. Common Misconceptions
1. **"In Java, you can force garbage collection with `System.gc()`."**
   False. `System.gc()` is only a *suggestion* to the JVM; the collector may ignore it, and calling it in production often causes unnecessary full-GC pauses.
2. **"Garbage-collected languages cannot have memory leaks."**
   False. A **logical memory leak** happens whenever your code keeps a reference to objects it no longer needs (e.g., an unbounded `static Map` cache, unremoved event listeners, or `ThreadLocal` variables in thread pools).
3. **"In Java, `new` always allocates on the Heap."**
   Mostly true conceptually, *except* when the JIT's **Escape Analysis** proves an object never escapes a method or thread—HotSpot can allocate it on the Stack or scalar-replace its fields into CPU registers!
4. **"In Java/Python, objects are passed by reference; primitives are passed by value."**
   Precise answer: **Everything in Java is passed by value**—for objects, the *value of the reference* (pointer) is copied, so reassigning the parameter inside a method does not change the caller's variable, though mutating the object's fields does.

---

## 11. Quick Revision
- **Stack:** Thread-private, LIFO, stores call frames, locals, and references; fast and auto-freed on return.
- **Heap:** Shared across threads, stores objects whose lifetime outlives a function call.
- **Tracing GC** starts from **GC Roots** (stack, statics), marks reachable objects, and reclaims unreachable ones (handles cycles naturally).
- **Reference Counting** frees immediately at 0 but leaks cycles unless paired with `weak` refs or a cycle collector.
- **Managed memory leaks** happen via unintentional retained references (caches, listeners, `ThreadLocal`).
- **OS resources** (files, sockets, DB connections) require deterministic closing (`try-with-resources`, `with`, RAII), not GC.
- **1-Minute Spoken Interview Answer:** "In OOP runtimes, the Stack holds per-thread execution frames, local primitives, and object references, and is automatically reclaimed in LIFO order when a method returns. The Heap holds dynamically allocated objects that can outlive a single call frame or be shared across threads. In C++, heap objects are managed via RAII and smart pointers, whereas Java, Python, and JavaScript use Garbage Collection—tracing reachability from GC Roots like stack variables and static fields to reclaim unreachable objects, including cycles. Even with GC, logical memory leaks still occur if code retains unneeded references in static caches or listeners, and non-memory resources like files or sockets must still be closed deterministically."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Stack and Heap memory in OOP?</summary>

- **Concise Answer (2–5 sentences):** The Stack is a thread-private, LIFO memory region that stores method call frames, local primitives, and object references; memory is automatically freed when a method returns. The Heap is a shared memory pool where objects themselves are allocated so they can outlive the creating method or be shared across threads.
- **Go Deeper:** Stack allocation is a single pointer increment and has great CPU cache locality, whereas Heap allocation requires allocator/GC management and is bounded by available RAM rather than a small per-thread stack limit.
- **Likely Follow-Up:** *What causes `StackOverflowError` vs. `OutOfMemoryError`?* Unbounded recursion exhausts the Stack (`StackOverflowError`); retaining too many live objects exhausts the Heap (`OutOfMemoryError`).
- **Common Trap:** Saying "strings and objects live on the stack if declared as local variables" in Java/Python (only the *reference* lives on the stack; the object lives on the heap).
</details>

<details>
<summary>2. [Basic] How does a tracing Garbage Collector know which objects can be safely deleted?</summary>

- **Concise Answer (2–5 sentences):** A tracing GC uses **reachability** from **GC Roots** (local variables on active thread stacks, `static` fields, and active thread references). It traverses the object graph from those roots, marks everything it can reach as live, and reclaims any unmarked object as unreachable garbage.
- **Go Deeper:** Because reachability is computed from roots rather than local reference counts, isolated reference cycles (`A <-> B`) with no external pointer are automatically reclaimed.
- **Likely Follow-Up:** *What is the Generational Hypothesis?* The empirical observation that most objects become unreachable very quickly after creation, so GCs collect the Young Generation frequently while scanning the Old Generation rarely.
- **Common Trap:** Saying GC checks if `refCount == 0` in Java/C# (that's reference counting, not tracing GC).
</details>

<details>
<summary>3. [Basic] Can you have a memory leak in Java or Python? Give an example.</summary>

- **Concise Answer (2–5 sentences):** Yes. A memory leak in a garbage-collected language happens when objects are no longer logically needed by the program, yet remain **reachable** from a GC Root so the GC cannot reclaim them. Common examples include unbounded `static` caches, registered event listeners that are never unregistered, and `ThreadLocal` values in pooled threads.
- **Go Deeper:** Another classic Java leak is using mutable objects as `HashMap` keys and mutating them after insertion—the entry can never be found or removed, yet stays referenced in the map forever.
- **Likely Follow-Up:** *How do you fix a cache that leaks memory?* Use bounded eviction (LRU) or `WeakHashMap` / weak references so entries can be collected when no strong references remain.
- **Common Trap:** Claiming GC makes memory leaks impossible.
</details>

<details>
<summary>4. [Intermediate] Compare Reference Counting vs. Tracing Garbage Collection.</summary>

- **Concise Answer (2–5 sentences):** Reference counting tracks the number of pointers to each object and reclaims it the instant the count drops to zero, giving predictable, incremental cleanup—but it fails on reference cycles and adds atomic counter updates on every pointer copy. Tracing GC periodically scans from GC Roots, handles cycles automatically, and allows ultra-fast allocation, at the cost of higher memory headroom and occasional GC pause overhead.
- **Go Deeper:** Swift (ARC) and Objective-C use reference counting and require developers to mark back-references `weak` or `unowned` to prevent retain cycles. Python uses reference counting *plus* a periodic cycle detector.
- **Likely Follow-Up:** *Why does `std::shared_ptr` in C++ need `std::weak_ptr`?* For the exact same reason: two `shared_ptr`s pointing to each other form a cycle that never drops to 0.
- **Common Trap:** Thinking reference counting has zero runtime overhead (updating reference counts on every assignment/multithreaded atomic increment is expensive).
</details>

<details>
<summary>5. [Intermediate] What is RAII in C++, and why is it superior to `finalize()` in Java?</summary>

- **Concise Answer (2–5 sentences):** RAII (Resource Acquisition Is Initialization) ties the lifetime of a resource (heap memory, file handle, mutex) to the lifetime of a stack-allocated object: the constructor acquires it, and the deterministic destructor releases it when the scope exits (even if an exception is thrown). Java's `finalize()` is non-deterministic, may never run before the JVM exits, and hurts GC performance—which is why `try-with-resources` (`AutoCloseable`) replaced it.
- **Go Deeper:** RAII makes C++ exception-safe without needing `finally` blocks everywhere, because stack unwinding automatically invokes destructors for all constructed local objects.
- **Likely Follow-Up:** *What is the Python equivalent of deterministic resource cleanup?* Context managers (`with open(...) as f:`), which call `__exit__` deterministically when leaving the block.
- **Common Trap:** Treating GC finalizers as deterministic destructors.
</details>

<details>
<summary>6. [Intermediate] Explain "pass-by-value" vs. "pass-by-reference" for objects in Java and Python.</summary>

- **Concise Answer (2–5 sentences):** In Java, *everything* is **pass-by-value**: when you pass an object, a copy of the **reference** (pointer) is passed on the stack. Inside the method, you can mutate the object's fields through that copied reference, but reassigning the parameter (`obj = new Foo()`) only updates the local copy and does not affect the caller's variable.
- **Go Deeper:** Python is often called "pass-by-object-reference" (or pass-by-assignment), which behaves identically: mutating a passed `list` (`lst.append(1)`) is visible to the caller, whereas rebinding `lst = []` inside the function is local only. In C++, you can explicitly choose pass-by-value (`Foo f`) or true pass-by-reference (`Foo& f`, which *can* rebind the caller's object).
- **Likely Follow-Up:** *Why does `swap(a, b)` not work in Java for two `Integer` objects?* Because Java copies the references into `swap`'s stack frame; swapping local copies doesn't swap the caller's variables.
- **Common Trap:** Saying "Java passes objects by reference" (strictly speaking, true pass-by-reference would let `swap(a, b)` modify the caller's `a` and `b`).
</details>

<details>
<summary>7. [Advanced] What are Weak References (`WeakReference` / `weak_ptr`), and when are they used?</summary>

- **Concise Answer (2–5 sentences):** A weak reference points to an object without preventing the Garbage Collector (or reference counter) from reclaiming it. If only weak references remain to an object, it is eligible for collection and the weak reference becomes `null`/expired. They are used to break reference cycles (e.g., parent-child links, observer/listener registries) and build memory-sensitive caches.
- **Go Deeper:** In Java, `WeakHashMap` stores keys as weak references—when a key object is no longer referenced elsewhere, its map entry is automatically removed.
- **Likely Follow-Up:** *What is the difference between `WeakReference` and `SoftReference` in Java?* A `WeakReference` is collected eagerly on the next GC cycle; a `SoftReference` is kept until the JVM actually faces memory pressure (useful for memory caches).
- **Common Trap:** Confusing weak references with normal strong references in caches.
</details>

<details>
<summary>8. [Advanced] How does Escape Analysis allow Stack Allocation in a JVM language?</summary>

- **Concise Answer (2–5 sentences):** Escape Analysis is a JIT compiler optimization that determines whether an object created inside a method is ever visible outside that method or thread (e.g., returned, stored in a static/heap field). If it does *not* escape, the JIT can eliminate the heap allocation entirely—either allocating it on the Stack or **scalar-replacing** its fields into local primitives/registers, eliminating GC pressure.
- **Go Deeper:** Escape Analysis can also perform **lock elision**: if a `synchronized` object never escapes the current thread, the JIT removes the lock acquisition completely.
- **Likely Follow-Up:** *Does Java guarantee stack allocation when an object doesn't escape?* No—it is an opportunistic JIT optimization, not a language-level guarantee like C++ value types or C# `struct`.
- **Common Trap:** Assuming every `new` in Java always incurs heap allocation and GC cost.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** Trace what happens to `u1` and `u2` in memory after `run()` finishes:
```java
class User { String name; User(String n) { name = n; } }
static User globalUser;
void run() {
    User u1 = new User("Alice");
    User u2 = new User("Bob");
    globalUser = u1;
    u1 = null;
}
```

<details>
<summary>Solution</summary>

- `"Alice"` `User` object: **Still reachable!** Even though local `u1` was set to `null`, `globalUser` (a `static` GC Root) still points to it.
- `"Bob"` `User` object: **Eligible for GC!** When `run()` returns, local `u2` pops off the stack and no other reference points to `"Bob"`.
</details>

**Problem 2:** What does this Java method print, and why?
```java
void modify(StringBuilder sb) {
    sb.append(" World");
    sb = new StringBuilder("Replaced");
}
// Caller:
StringBuilder s = new StringBuilder("Hello");
modify(s);
System.out.println(s);
```

<details>
<summary>Solution</summary>

Prints `"Hello World"`. `modify` receives a *copy* of the reference `s`. `sb.append(" World")` mutates the shared heap object, while `sb = new StringBuilder("Replaced")` only reassigns the local parameter copy on `modify`'s stack frame.
</details>

---

## 14. Further Reading
- [Oracle — Java Garbage Collection Basics](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html)
- [cppreference — `std::unique_ptr` and `std::shared_ptr`](https://en.cppreference.com/w/cpp/memory)
- [Python Official Docs — `gc` (Garbage Collector interface)](https://docs.python.org/3/library/gc.html)

---
**Navigation:** [Previous: Composition vs. Inheritance](./07-composition-vs-inheritance.md) | [Module Index](./README.md) | [Next: Exceptions](./09-exceptions.md)
