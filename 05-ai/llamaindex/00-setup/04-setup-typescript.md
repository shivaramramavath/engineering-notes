# Setup — TypeScript (Node `24`, ESM, `llamaindex`, `zod`, `tsc`, `vitest`)

> Single source of truth for the LlamaIndex TypeScript toolchain—written once here using Node `24` LTS, ESM, `zod`, `tsc`, and `vitest`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`03-setup-python.md`](./03-setup-python.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Python Baseline** | See [`03-setup-python.md`](./03-setup-python.md) |
| **TypeScript Baseline** | Node `24.11.1` (`22+`), `llamaindex 0.12.1`, `@llamaindex/core 0.6.22`, `@llamaindex/workflow 1.1.24`, `zod 4.6.7` |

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
- **What It Is:** A strict ESM TypeScript workspace running on Node `24` (`node --experimental-strip-types` for quick `.mts` scripts, `tsc --noEmit` for strict typechecking, and `vitest` for tests).
- **Honest Parity Note:** `LlamaIndexTS` (`llamaindex@0.12.x`) is archived upstream. Keep your TypeScript domain logic behind `interface`s and use `zod` at API boundaries so you can swap in a FastAPI Python adapter whenever needed.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Node["Node 24 (ESM)"] --> LI["llamaindex (0.12.x) + @llamaindex/core (0.6.x)"]
    Node --> WF["@llamaindex/workflow (1.1.x)"]
    Node --> Zod["zod (Schema Validation)"]
    Node --> Check["tsc --noEmit --strict + vitest"]
```

---

## 3. Python Implementation
> **Setup:** Python setup lives in [`03-setup-python.md`](./03-setup-python.md). Minimal parity check command:

```powershell
.\.venv\Scripts\pytest.exe -s
.\.venv\Scripts\ruff.exe check .
```

**Observed Output (Python, scratch-verified):**
```text
3 passed in 2.12s (pytest)
All checks passed! (ruff)
```

---

## 4. TypeScript Implementation
> **Setup:** Run these commands once in your TypeScript scratch/project directory (outside the Markdown notes repo).

```powershell
npm init -y
npm pkg set type="module"
npm install llamaindex @llamaindex/core @llamaindex/workflow zod
npm install -D typescript vitest @types/node
```

Recommended `tsconfig.json` compiler options:
- `"target": "ES2022"`, `"module": "NodeNext"`, `"moduleResolution": "NodeNext"`, `"strict": true`, `"skipLibCheck": true`.

Verify types and tests:
```powershell
npx tsc --noEmit --target es2022 --module nodenext --moduleResolution nodenext --strict --skipLibCheck setup_notes.test.mts
npx vitest run setup_notes.test.mts
```

**Observed Output (TypeScript, scratch-verified):**
```text
Test Files  1 passed (1)
Tests       3 passed (3)
Duration    812ms
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Module System** | Standard packages (`import ...`) | ESM (`"type": "module"` or `.mts`) | CommonJS `require()` fails with modern ESM-first `@llamaindex/*` packages. |
| **Native TS Execution** | `python script.py` | `node --experimental-strip-types file.mts` | Node `24` strips types natively without a separate build step for scripts. |
| **Schema Validation** | Pydantic v2 | `zod` (`zod@4.x`) | `@llamaindex/workflow` also exports `zodEvent` for typed workflow events. |
| **Node Globals Typing** | Built-in `os.getenv` | Requires `@types/node` for `process.env` | `tsc --strict` flags `Cannot find name 'process'` without `@types/node`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Export `LlmProvider`, `EmbedderProvider`, and `RagQueryClient` `interface`s from a shared `ports.ts` file; never import `llamaindex` directly in UI or controller layers.
- **Caching & Queues:** Use `ioredis` + `bullmq` in Node/TS services for Redis response caching and background document-ingestion queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Leaving `"type": "commonjs"` in `package.json` | TypeScript | `ERR_REQUIRE_ESM` when importing `llamaindex` | Set `"type": "module"` in `package.json` or use `.mts` files. |
| Omitting `@types/node` when using `process.env.MODEL_NAME` | TypeScript | `tsc` error `TS2591: Cannot find name 'process'` | Install `@types/node` as a devDependency. |
| Missing `structuredOutput: false` in custom `BaseLLM.metadata` | TypeScript | `tsc` error `TS2741: Property 'structuredOutput' is missing` | Include `structuredOutput: false` in `LLMMetadata`. |
| Using Windows raw `E:\...` paths in dynamic `import()` | TypeScript | `ERR_UNSUPPORTED_ESM_URL_SCHEME` | Use relative imports or `pathToFileURL()` from `node:url`. |

---

## 8. When to Use (and When NOT to Use)
- **Use This Setup When:** Building Node/TypeScript APIs, BFFs, or `@llamaindex/workflow` pipelines with core vector RAG.
- **Avoid / Simplify When:** You need Python-only LlamaIndex features (`PropertyGraphIndex`, `BM25Retriever`, `FaithfulnessEvaluator`)—pair TS with a Python FastAPI service (`01-python-vs-typescript-feature-parity-table.md`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does modern LlamaIndex TypeScript require ESM (`"type": "module"` or `.mts`)?</summary>

- **Concise Answer:** `@llamaindex/core`, `@llamaindex/workflow`, and `llamaindex` ship ES modules; using ESM avoids `ERR_REQUIRE_ESM` and matches Node `24`'s native TypeScript stripping (`--experimental-strip-types`).
- **Go Deeper:** Pair `"type": "module"` with `"module": "NodeNext"` and `"moduleResolution": "NodeNext"` in `tsconfig.json` so `tsc` and Node resolve package `exports` identically.
- **Common Trap:** Mixing `commonjs` `tsconfig` settings with ESM-only packages.
</details>

<details>
<summary>2. [Intermediate] What role does `zod` play in a LlamaIndex TypeScript stack?</summary>

- **Concise Answer:** `zod` validates external inputs, environment variables (`MODEL_NAME`), structured LLM outputs, and `@llamaindex/workflow` event payloads (`zodEvent`) at runtime—filling the role Pydantic v2 plays in Python.
- **Go Deeper:** TypeScript interfaces vanish at runtime; `zod.parse()` guarantees that DTOs crossing the FastAPI bridge or LLM JSON boundary actually match their types.
- **Common Trap:** Casting `await res.json() as MyType` without runtime validation.
</details>

<details>
<summary>3. [Advanced] Why did `tsc --strict` fail on `FakeLLM.metadata` without `structuredOutput`?</summary>

- **Concise Answer:** `@llamaindex/core@0.6.x` defines `structuredOutput: boolean` as a required field on `LLMMetadata`.
- **Go Deeper:** Running `tsc --noEmit --strict` in CI catches upstream interface additions immediately, whereas plain `vitest` (which strips types) would silently pass.
- **Common Trap:** Relying solely on `vitest` without running `tsc --noEmit --strict`.
</details>

---

## 10. Further Reading
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)
- [Vitest](https://vitest.dev/) | [Zod](https://zod.dev/)

---

**Navigation:** [Prev: Python Setup](./03-setup-python.md) | [Module Index](./README.md) | [Next: Provider Interface & Fake LLM/Embedder](./05-provider-interface-and-fake-llm-and-embedder.md)
