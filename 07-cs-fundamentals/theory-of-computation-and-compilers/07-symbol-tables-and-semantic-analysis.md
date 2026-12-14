# Symbol Tables and Semantic Analysis

> **Summary:** Semantic analysis verifies context-sensitive language rules—such as type compatibility, variable declaration before use, and scope resolution—using a Symbol Table and Syntax-Directed Translation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | TOC & Compilers |
| **Level** | Intermediate |
| **Prerequisites** | [Parsing: Top-Down and Bottom-Up](./06-parsing-top-down-bottom-up.md) |
| **Interview Importance** | Editorial judgement: Common |
| **Estimated Time** | 25–35 min |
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
**Semantic Analysis** is the final front-end phase before IR generation. While parsing checks whether a program has valid *shape* (syntax), semantic analysis checks whether it has valid *meaning* according to the language's rules:
- **Name & Scope Resolution:** Is every identifier declared before use? Which declaration does `x` refer to in nested blocks?
- **Type Checking & Inference:** Do operands match operator types? Are function arguments compatible with parameters? Where are implicit coercions (like `int` $\to$ `float`) needed?
- **Control-Flow & Definiteness Checks:** Is `break` inside a loop? Do all non-void paths `return` a value? Are variables initialized before use?

The **Symbol Table** is the central data structure supporting this phase—a scoped mapping from identifier names to attributes (type, kind, scope level, memory offset/storage class).

## 2. Why It Exists
- **CFGs Cannot Express Context-Sensitive Rules:** A Context-Free Grammar cannot enforce "every variable must be declared before use" or "function call argument count/types must match its definition" (these are context-sensitive constraints).
- **Early Bug Detection:** Catches type mismatches and scoping errors at compile time rather than crashing at runtime.
- **Preparing for IR Generation:** Annotates AST nodes with resolved types and memory offsets so IR generation knows whether `+` means integer add (`ADD`) or float add (`FADD`).

## 3. Intuition & Analogy
Think of **grammar vs. meaning in English**:
- *"Colorless green ideas sleep furiously."* is **syntactically valid** (`Adjective Adjective Noun Verb Adverb`)—a parser accepts it!
- Yet it is **semantically nonsensical** ("ideas" can't be "green" or "sleep").
- The **Symbol Table** is like a **cast list / dictionary** for a play: whenever a character name appears on stage, you look up who they are in the current act (scope) to verify their role, props (type), and whether they've been introduced yet.

## 4. How It Works
Semantic analysis traverses the AST (often using **Syntax-Directed Definitions / Attribute Grammars**) while maintaining a **scoped Symbol Table**:

```mermaid
flowchart LR
    AST["Untyped AST"] --> PASS1["Pass 1: Scope & Declaration<br/>(Build Scoped Symbol Table)"]
    PASS1 --> PASS2["Pass 2: Type Checking & Inference<br/>(Synthesized & Inherited Attributes)"]
    PASS2 --> PASS3["Pass 3: Control/Definiteness Checks<br/>(Return paths, break/continue)"]
    PASS3 --> TAST["Type-Annotated AST<br/>(Ready for IR Gen)"]
```

- **Lexical (Static) Scoping via Stack of Hash Tables:**
  - Entering a `{ ... }` block pushes a new scope hash table onto a scope stack.
  - Declarations insert into the **top** (innermost) table (checking for duplicate declarations in *that* scope).
  - Lookups search from **top to bottom** (innermost to global), naturally implementing **shadowing**.
  - Exiting the block pops the scope table (or links it as a child in a **scope tree** if needed by later passes).
- **Attribute Grammars (S-attributed vs. L-attributed):**
  - **Synthesized Attributes:** Computed bottom-up from children (e.g., `E.type` of `a + b` comes from `a.type` and `b.type`).
  - **Inherited Attributes:** Passed top-down from parent or left siblings (e.g., `int a, b;` passes `int` down to `a` and `b`).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Symbol Table** | Scoped dictionary mapping identifiers to metadata (type, scope, offset, mutability). |
| **Static (Lexical) Scope** | Variable binding determined by source-code block nesting at compile time. |
| **Dynamic Scope** | Variable binding determined by the runtime call stack (used in early Lisp, Bash). |
| **Shadowing** | An inner-scope declaration with the same name hiding an outer-scope declaration. |
| **Type Checking vs. Type Inference** | Checking verifies explicit types match; inference (e.g., Hindley-Milner in ML/Rust/Haskell) deduces omitted types automatically. |
| **Type Coercion** | Implicit compiler-inserted conversion (e.g., `int` to `float` in `3 + 2.5`). |
| **Synthesized Attribute** | Attribute of an AST/parse-tree node computed solely from its children's attributes. |
| **Inherited Attribute** | Attribute computed from a node's parent or siblings (e.g., declaration type, symbol table pointer). |

## 6. Worked Example / Numerical
**Problem:** Trace the scoped Symbol Table (stack of hash tables) and type checking for:
```c
int x = 10;
void f(float y) {
    int x = 2;
    float z = x + y;
}
```

**Trace:**
1. **Global Scope (`Scope 0`):**
   - `x`: `{kind: var, type: int, offset: 0}`
   - `f`: `{kind: func, params: [float], ret: void}`
2. **Enter `f` (`Scope 1`, parent = `Scope 0`):**
   - `y`: `{kind: param, type: float, offset: 0}`
3. **Enter `f`'s body (or same `Scope 1`):**
   - `int x = 2;` $\to$ inserts `x: {kind: var, type: int, offset: 4}` into `Scope 1` (**shadows** global `x`).
4. **Type-check `float z = x + y;`:**
   - Lookup `x` $\to$ found in `Scope 1` (`int`).
   - Lookup `y` $\to$ found in `Scope 1` (`float`).
   - Binary `+` on `(int, float)`: widen `x` via `int_to_float(x)`, result type is `float`.
   - LHS `z` has type `float` == RHS `float` $\to$ **Valid!** Insert `z: {type: float}` into `Scope 1`.
5. **Exit `f`:** Pop `Scope 1` (global `x` is visible again).

## 7. Advantages, Disadvantages & Trade-Offs
- **Static Type Checking Advantages:** Catches entire classes of bugs before execution; enables aggressive compiler optimizations (unboxed primitives, direct static dispatch, no runtime type tags).
- **Disadvantages:** Stricter upfront boilerplate (unless mitigated by type inference); conservative rejection of some safe dynamic patterns (Rice's Theorem).
- **Symbol Table Implementation Trade-Off:**
  - *Stack of Hash Tables:* $O(1)$ insert, $O(\text{depth})$ lookup; simple, but popped scopes are lost unless saved.
  - *Scope Tree (Parent-Pointer Hash Tables):* Keeps all scopes alive in memory for later IR/debug-info generation.

## 8. Comparison Table
| Type System Dimension | Static vs. Dynamic | Strong vs. Weak | Nominal vs. Structural |
| :--- | :--- | :--- | :--- |
| **Meaning** | Checked at **compile time** vs. **runtime** | Forbids implicit unsafe casts vs. allows silent reinterpretation | Types match by **explicit name** vs. **shape/fields** |
| **Examples (Left)** | C, Rust, Java, Go, Haskell | Python, Rust, Java, Haskell | Java, C++, Rust |
| **Examples (Right)** | Python, JavaScript, Ruby | C (`void*`/unions), JS (`"5" + 1`) | TypeScript, Go interfaces, OCaml |

## 9. Real-World Usage
- **Rust's Borrow Checker:** An advanced semantic analysis pass on MIR that enforces ownership, lifetimes, and aliasing rules statically with zero runtime overhead.
- **TypeScript (`tsc`) & Hindley-Milner (OCaml/Haskell/Rust):** Sophisticated type inference engines that propagate constraints across expressions without requiring annotations everywhere.
- **Language Servers (LSP / `clangd` / `rust-analyzer`):** Keep the scoped Symbol Table in memory to power "Go to Definition," "Rename Symbol," and hover type tooltips in IDEs.

## 10. Common Misconceptions
1. **"Python is weakly typed because it is dynamically typed."** — False! Python is **dynamically** typed *and* **strongly** typed (`"5" + 1` raises `TypeError`, unlike JavaScript's `"5" + 1 == "51"`).
2. **"Type inference means dynamic typing."** — False! Languages like Rust, Haskell, and Go (`x := 5`) are 100% **statically** typed—the compiler just deduces the static type at compile time.
3. **"A Symbol Table is discarded right after parsing."** — False! Type info, variable sizes, and memory offsets in the Symbol Table are needed during IR generation, debug info (`DWARF`) emission, and sometimes code generation.
4. **"Dynamic scoping is the same as dynamic typing."** — False! Scoping is *where* a name is resolved (lexical source vs. call stack); typing is *when* types are checked (compile time vs. runtime).

## 11. Quick Revision
- **Semantic Analysis Checks:** Scope/declaration resolution, type checking/inference, control-flow validity (`return`, `break`).
- **Symbol Table:** Scoped map of `name -> {type, kind, scope, offset}`; implemented as a stack of hash tables or a parent-linked scope tree.
- **Attribute Grammars:** **Synthesized** (bottom-up) vs. **Inherited** (top-down / left-to-right).
- **Type Dimensions:** Static/Dynamic (when checked), Strong/Weak (coercion strictness), Nominal/Structural (name vs. shape).
- **1-Minute Spoken Interview Answer:** "Semantic analysis is the front-end phase after parsing that verifies context-sensitive rules a CFG can't express—such as ensuring variables are declared before use, resolving scopes, and type-checking expressions. It relies on a Symbol Table, typically structured as a stack or tree of hash tables representing nested lexical scopes, to map each identifier to its type, kind, and memory offset. As the compiler walks the AST using synthesized and inherited attributes, it validates operator types, inserts implicit coercions like int-to-float, and annotates the AST so IR generation knows the exact machine operations to emit."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Why can't type checking and declaration-before-use be enforced during Parsing (with a CFG)?</summary>

- **Concise Answer (2–5 sentences):** A Context-Free Grammar only enforces local structural patterns and cannot remember arbitrarily many declared variable names or match an identifier's type across distant parts of a file. Enforcing "variable `x` was declared earlier with type `int`" is equivalent to matching $\{w c w\}$, which is context-sensitive and not context-free.
- **Go Deeper:** Even if you tried to encode finite types into non-terminals (`IntExpr`, `FloatExpr`), user-defined structs/classes create infinitely many possible types, which a finite CFG cannot enumerate.
- **Likely Follow-Up:** *What data structure bridges this gap?* The Symbol Table.
- **Common Trap:** Saying "CFGs can't handle expressions"—CFGs handle expression *syntax* (`a + b`), just not *semantic* type compatibility.
</details>

<details>
<summary>2. [Basic] How is a Symbol Table implemented to support nested scopes and variable shadowing?</summary>

- **Concise Answer (2–5 sentences):** Typically as a **stack of hash tables** (or a **tree of scope tables** with parent pointers). Entering a block pushes a new hash table; declarations go into the innermost table; lookups walk from innermost to outermost, naturally finding the shadowing inner variable first; exiting a block pops the innermost table.
- **Go Deeper:** In a multi-pass compiler, a **scope tree** (where each AST block node points to its own `Scope` object with a `parent` pointer) is preferred over a transient stack so later passes (IR gen, debug info) can still query symbol metadata.
- **Likely Follow-Up:** *What is the time complexity of a lookup?* $O(d)$ average case, where $d$ is the lexical nesting depth (usually small, e.g., $\le 5$).
- **Common Trap:** Using a single flat global hash table without scope chaining, which breaks shadowing and block-local reuse of names like `i`.
</details>

<details>
<summary>3. [Intermediate] What is the difference between Static Scoping and Dynamic Scoping?</summary>

- **Concise Answer (2–5 sentences):** Under **Static (Lexical) Scoping**, a non-local variable reference is resolved by looking outward through enclosing *source-code blocks* at compile time. Under **Dynamic Scoping**, it is resolved by walking backward through the *runtime call stack* to find the most recently active caller that defined that variable.
- **Go Deeper:** Almost all modern languages (C, Java, Python, Rust, JS) use lexical scoping because it makes functions modular and predictable regardless of who calls them. Bash variables (without `local`) and Emacs Lisp (historically) are classic examples of dynamic scoping.
- **Likely Follow-Up:** *How do closures work with lexical scoping?* A closure captures a pointer/environment to its enclosing lexical scope frame so it can still access outer variables even after the outer function returns.
- **Common Trap:** Confusing dynamic scoping with dynamic typing.
</details>

<details>
<summary>4. [Intermediate] Explain Synthesized vs. Inherited attributes in Syntax-Directed Translation.</summary>

- **Concise Answer (2–5 sentences):** A **synthesized attribute** at a node is computed solely from the attributes of its **children** (bottom-up)—for example, computing the `type` or `value` of `E1 + E2` from `E1` and `E2`. An **inherited attribute** is computed from a node's **parent or left siblings** (top-down)—for example, passing the `int` type down to each variable in `int a, b, c;`.
- **Go Deeper:** Grammars with only synthesized attributes are **S-attributed** (easily evaluated bottom-up during LR parsing); **L-attributed** definitions allow synthesized attributes plus inherited attributes that depend only on parent and *left* siblings (evaluable in one left-to-right DFS pass).
- **Likely Follow-Up:** *Why can't an L-attributed grammar depend on a right sibling?* Because a single-pass top-down parser hasn't visited the right sibling yet!
- **Common Trap:** Reversing the definitions (thinking inherited comes from children).
</details>

<details>
<summary>5. [Intermediate] Compare Nominal Typing vs. Structural Typing with examples.</summary>

- **Concise Answer (2–5 sentences):** In **Nominal Typing** (Java, C++, Rust), two types are compatible only if they share the exact same declared name/inheritance hierarchy—even if two classes `Point2D { int x, y; }` and `Vec2D { int x, y; }` have identical fields, they are incompatible. In **Structural Typing** (TypeScript, Go interfaces, OCaml), compatibility depends purely on whether the *shape* (fields/methods) matches.
- **Go Deeper:** Structural typing is flexible for interoperability (e.g., Go's `io.Reader` works without explicit `implements`), while nominal typing prevents accidental conflation of semantically distinct types (like `Meters` vs `Seconds`).
- **Likely Follow-Up:** *How does Duck Typing differ from Structural Typing?* Structural typing is checked *statically* at compile time; Duck Typing (Python/Ruby) is checked *dynamically* at runtime.
- **Common Trap:** Thinking TypeScript is nominal because it has `class` and `interface` keywords—TypeScript is structural!
</details>

<details>
<summary>6. [Intermediate] Why are two passes often needed for semantic analysis in languages like Java or Rust?</summary>

- **Concise Answer (2–5 sentences):** Languages like Java, Rust, and C# allow **forward references**—a function `foo()` can call `bar()` or use class `B` declared later in the file (or in another file). A single pass cannot type-check `foo()` before seeing `bar()`'s signature. Therefore, Pass 1 collects all top-level declarations (classes, function signatures) into the Symbol Table, and Pass 2 resolves bodies and type-checks expressions.
- **Go Deeper:** C avoids this second pass by requiring explicit forward declarations (header files / prototypes) before a symbol is called.
- **Likely Follow-Up:** *What happens if two structs mutually reference each other by value?* Pass 2 (or layout calculation) detects an infinite-size cycle and rejects it unless one uses a pointer/reference.
- **Common Trap:** Assuming all compilers can type-check a file in one single top-to-bottom pass.
</details>

<details>
<summary>7. [Advanced] How does Hindley-Milner type inference work at a high level?</summary>

- **Concise Answer (2–5 sentences):** Hindley-Milner (used in ML, Haskell, and core Rust) assigns fresh **type variables** (`'a`, `'b`) to every expression, traverses the AST to generate **type equations** (constraints, e.g., `f` called with `int` implies `'f = int -> 'ret`), and solves them using **Unification** (Robinson's algorithm).
- **Go Deeper:** It supports **let-polymorphism** (generalizing a function like `id :: 'a -> 'a` so it can be instantiated with different types at different call sites) and includes an **occurs check** to prevent infinite recursive types like `'a = List<'a>`.
- **Likely Follow-Up:** *What is the worst-case complexity of Hindley-Milner?* Exponential in theory, though nearly linear in practice on normal programs.
- **Common Trap:** Confusing local `var`/`auto` inference (C++/Go) with full global Hindley-Milner inference.
</details>

<details>
<summary>8. [Advanced] How are closures and non-local variable accesses implemented by the compiler when lexical scoping meets nested functions?</summary>

- **Concise Answer (2–5 sentences):** If an inner function only runs while its outer function is on the stack, the compiler can use an **access link (static link)** in each stack frame pointing to the enclosing lexical frame. However, if the inner function can outlive the outer function (a **first-class closure**), captured variables must be **heap-allocated** (closure conversion), and the closure becomes a pair `(code_ptr, env_ptr)`.
- **Go Deeper:** Go's compiler performs **escape analysis** during semantic/middle-end analysis to decide whether a captured variable can stay on the stack or must "escape" to the heap.
- **Likely Follow-Up:** *Why does Rust have `Fn`, `FnMut`, and `FnOnce` traits for closures?* Because Rust makes the closure's captured environment explicit—borrowing immutably, mutably, or moving ownership into the closure struct.
- **Common Trap:** Thinking captured variables in closures always live on the call stack (which would cause dangling pointers once the outer function returns).
</details>

## 13. Practice Problems with Solutions

**Problem 1:** Given the C-like snippet below, what is printed under **Static (Lexical) Scoping** vs. **Dynamic Scoping**?
```text
int x = 10;
void f() { print(x); }
void g() { int x = 20; f(); }
main() { g(); }
```
- **Solution:**
  - **Static Scoping:** `f` was *defined* in the global scope where `x = 10`. Prints **`10`**.
  - **Dynamic Scoping:** `f` was *called* by `g`, whose active frame has `x = 20`. Prints **`20`**.

**Problem 2:** Design a type-checking rule for an `if (cond) then e1 else e2` expression (like in Rust/ML where `if` returns a value).
- **Solution:**
  1. Check `cond.type == bool` (else type error).
  2. Check `e1.type == e2.type` (or find their common supertype/join).
  3. The type of the whole `if` expression is `e1.type`.

## 14. Further Reading
- [Stanford CS143 — Semantic Analysis & Type Checking](https://web.stanford.edu/class/cs143/)
- [Crafting Interpreters — Resolving and Binding](https://craftinginterpreters.com/resolving-and-binding.html)
- [Wikipedia — Hindley-Milner Type System](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system)

---
**Navigation:** [Previous: Parsing: Top-Down and Bottom-Up](./06-parsing-top-down-bottom-up.md) | [Module Index](./README.md) | [Next: Intermediate Code and Optimisation](./08-intermediate-code-and-optimisation.md)
