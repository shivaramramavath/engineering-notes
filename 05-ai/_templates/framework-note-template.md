# [Feature / Pattern Name] (Dual-Language Framework Note)

> [One-line summary explaining what this capability does in Python and TypeScript, and why it matters for LLM applications.]

| Metadata | Value |
| :--- | :--- |
| **Framework** | [LangChain / LangGraph / LlamaIndex] |
| **Level** | [Beginner / Intermediate / Advanced] |
| **Prerequisites** | [Link to 00-setup/ note(s)] |
| **Time to Read** | [20–30 minutes] |
| **Status** | [Complete / Draft (unverified: <reason>)] |
| **Python Baseline** | [package >= x.y, Python 3.12+] |
| **TypeScript Baseline** | [package >= x.y, Node 22 LTS, TS 5.x] |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** [Language-neutral explanation of the abstraction.]
- **Why It Exists:** [Problem solved in real LLM workflows.]
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in `[00-setup note link]`.

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant FW as Framework Abstraction
    participant Port as Model / Store Interface
    App->>FW: Invoke with typed input
    FW->>Port: Execute via swappable adapter
    Port-->>FW: Structured result / stream
    FW-->>App: Validated output
```

---

## 3. Python Implementation
> **Setup:** Imports shared provider/fake model from `[00-setup/01-shared-setup.md]`.

```python
# python/example.py
# Minimal Python snippet demonstrating the concept
```

**Observed Output (Python, scratch-verified):**
```text
[Exact output or "unverified: <reason>"]
```

---

## 4. TypeScript Implementation
> **Setup:** Imports shared provider/fake model from `[00-setup/01-shared-setup.md]`.

```typescript
// typescript/example.ts
// Minimal TypeScript snippet demonstrating the same concept
```

**Observed Output (TypeScript, scratch-verified):**
```text
[Exact output or "unverified: <reason>"]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | ... | ... | ... |
| **Schema / Validation** | Pydantic v2 | Zod | ... |
| **Async / Streaming** | `async for` / `astream` | `for await...of` / `.stream()` | ... |
| **Feature Parity** | [Full / Partial] | [Full / Partial] | ... |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM, retriever, and checkpoint store behind `Protocol` (Python) and `interface` (TypeScript).
- **Caching & Queues:** Use Redis for response/embedding caching and Redis-backed queues for async side effects (evaluations, trace export, ingestion).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| [Pitfall 1] | Both | ... | ... |
| [Pitfall 2] | Python | ... | ... |
| [Pitfall 3] | TypeScript | ... | ... |
| [Pitfall 4] | Both | ... | ... |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** [Condition]
- **Avoid / Simplify When:** [Condition — e.g. plain SDK call is simpler]

---

## 9. Interview Questions

<details>
<summary>1. [Basic] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

<details>
<summary>2. [Intermediate] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

<details>
<summary>3. [Advanced] [Question]</summary>

- **Concise Answer:** ...
- **Go Deeper:** ...
- **Common Trap:** ...
</details>

---

## 10. Further Reading
- [Official Python Docs](https://example.com)
- [Official TypeScript/JS Docs](https://example.com)

---

**Navigation:** [Prev: ...](./...) | [Module Index](./README.md) | [Next: ...](./...)
