# 07 — LangGraph Interview Preparation

> **Scope:** 65 graded interview Q&As (`[Basic]`, `[Intermediate]`, `[Advanced]`) + 25 rapid-fire one-liners covering LangGraph v1.x across Python (`langgraph`) and TypeScript (`@langchain/langgraph`).

---

## Module Contents

| File | Description | Questions |
| :--- | :--- | :---: |
| [`00-langgraph-interview-bank.md`](./00-langgraph-interview-bank.md) | Comprehensive dual-language LangGraph interview bank with concise answers, deep dives, follow-ups, common traps, and rapid-fire drills | 65 Q&As + 25 Rapid-Fire |

---

## Topic & Difficulty Breakdown

| # | Topic Area | Basic | Intermediate | Advanced | Total |
| :-: | :--- | :---: | :---: | :---: | :---: |
| 1 | Graph Concepts, State Schemas & Reducers | 4 | 5 | 4 | 13 |
| 2 | Persistence, Threads & Time Travel | 3 | 6 | 4 | 13 |
| 3 | Interrupts, Resume & Durable Execution | 3 | 5 | 5 | 13 |
| 4 | Multi-Agent & Graph Patterns | 3 | 6 | 4 | 13 |
| 5 | Production, Testing & Licensing | 3 | 5 | 5 | 13 |
| — | **Rapid-Fire One-Liners** | — | — | — | **25** |
| | **Total** | **16** | **27** | **22** | **90** |

---

## How to Use This Module
1. **Self-Test First:** Read each `<summary>` prompt and formulate your answer out loud before expanding `<details>`.
2. **Watch the Traps:** Every question includes a **Common Trap**—these are the exact misconceptions interviewers probe (e.g., `interrupt()` re-executing from the start of the node, deprecated `create_react_agent` / `createReactAgent`, Elastic License 2.0 vs MIT core, and unserializable state).
3. **Cross-Language Fluency:** Note Python vs TypeScript API differences (`TypedDict` / `BaseModel` vs `Annotation.Root` / Zod, `Command(...)` vs `new Command({...})`, `InMemorySaver` vs `MemorySaver`).
4. **Rapid-Fire Drill:** Use the 25 one-liners at the end for 5-minute pre-interview warmups.

---

**Navigation:** [Prev: ../06-recipes/README.md](../06-recipes/README.md) | [LangGraph Track](../README.md) | [Next: ../08-cheatsheets/README.md](../08-cheatsheets/README.md)
