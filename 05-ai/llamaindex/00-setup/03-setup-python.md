# Setup — Python (`3.14`, `llama-index-core`, `ruff`, `mypy`, `pytest`)

> Single source of truth for the LlamaIndex Python toolchain—written once here so topic notes never repeat `pip install` or `.env` boilerplate.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`02-versions-and-migration-guide.md`](./02-versions-and-migration-guide.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Python Baseline** | Python `3.14.0` (`3.12+`), `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1` |
| **TypeScript Baseline** | See [`04-setup-typescript.md`](./04-setup-typescript.md) |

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
- **What It Is:** A minimal, modular Python workspace using `llama-index-core`, `llama-index-workflows`, `pydantic`, `pytest`, `ruff`, and `mypy`.
- **Why Modular Packages Matter:** Starting in LlamaIndex `0.10+`, `llama-index-core` contains only core abstractions (`Document`, `VectorStoreIndex`, `Settings`, `MockLLM`, `MockEmbedding`). Vendor integrations (OpenAI, Anthropic, Redis, Qdrant) are installed separately (`llama-index-llms-*`, `llama-index-vector-stores-*`).
- **Offline-First Testing:** All examples in this track run offline using `MockLLM` and `MockEmbedding` unless explicitly marked as requiring a live API key or external database.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Venv["Python 3.14 .venv"] --> Core["llama-index-core (0.14.26)"]
    Venv --> WF["llama-index-workflows (2.26.1)"]
    Venv --> Quality["ruff + mypy --strict + pytest"]
    Env[".env (MODEL_NAME)"] --> Settings["Settings / Provider Adapter"]
```

---

## 3. Python Implementation
> **Setup:** Run these commands once in your Python scratch/project directory (outside the Markdown notes repo).

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install llama-index-core llama-index-workflows pydantic pytest ruff mypy
```

Recommended `.env` (no real API key needed for offline `MockLLM` tests):
```text
MODEL_NAME=mock-llm
```

Verify formatting, static types, and tests:
```powershell
.\.venv\Scripts\ruff.exe check .
.\.venv\Scripts\mypy.exe . --ignore-missing-imports
.\.venv\Scripts\pytest.exe -s
```

**Observed Output (Python, scratch-verified):**
```text
Python 3.14.0
llama-index-core 0.14.26
llama-index-workflows 2.26.1
All checks passed! (ruff)
Success: no issues found in 1 source file (mypy)
3 passed in 2.12s (pytest)
```

---

## 4. TypeScript Implementation
> **Setup:** TypeScript setup lives in [`04-setup-typescript.md`](./04-setup-typescript.md). Minimal parity check command:

```powershell
# See 04-setup-typescript.md for package.json & tsconfig.json
npx vitest run
npx tsc --noEmit --strict
```

**Observed Output (TypeScript, scratch-verified):**
```text
Test Files  1 passed (1)
Tests       3 passed (3)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Runtime** | Python `3.14.0` (`3.12+`) | Node `24.11.1` (`22+`, ESM) | Both support modern async/await and strict typing. |
| **Core Package** | `llama-index-core` | `llamaindex`, `@llamaindex/core` | Python splits integrations into `llama-index-llms-*` subpackages. |
| **Lint & Typecheck** | `ruff` + `mypy` | `tsc --noEmit --strict` | Run both in CI before running live LLM evals. |
| **Test Runner** | `pytest` | `vitest` | Use `asyncio.run(...)` in sync tests or install `pytest-asyncio`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep `llama-index-core` imports inside adapter modules implementing `LlmProvider` / `EmbedderProvider` (`Protocol`) so unit tests and domain services remain decoupled from vendor subpackages.
- **Caching & Queues:** Add `redis` (`redis.asyncio`) only when wiring production embedding caches or background ingestion workers (`04-production/`).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Installing the legacy monolithic `llama-index` meta-package blindly | Python | Pulls unneeded OpenAI/NLTK/reader dependencies | Install `llama-index-core` + only the integrations you use. |
| Hard-coding `"gpt-4o"` in source files | Both | Fails offline and couples tests to a vendor model | Read `os.getenv("MODEL_NAME", "mock-llm")` and inject `MockLLM` in tests. |
| Calling `async def test_*` in `pytest` without `pytest-asyncio` | Python | `Failed: async def functions are not natively supported` | Either install `pytest-asyncio` or wrap `asyncio.run(main())` in a sync test. |
| Mixing global Python and `.venv` executables on Windows | Python | `ModuleNotFoundError` | Always invoke `.\.venv\Scripts\python.exe`, `ruff.exe`, `mypy.exe`, `pytest.exe`. |

---

## 8. When to Use (and When NOT to Use)
- **Use This Setup When:** Starting any LlamaIndex Python service, RAG pipeline, or evaluation harness.
- **Avoid / Simplify When:** You only need a one-off `curl` or `openai` SDK script without indexing or workflow abstractions.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why did LlamaIndex split `llama-index` into `llama-index-core` and integration packages?</summary>

- **Concise Answer:** Splitting into `llama-index-core` plus modular integration packages (`llama-index-llms-*`, `llama-index-vector-stores-*`) shrinks install size, avoids dependency conflicts, and lets teams ship only the providers they use.
- **Go Deeper:** Core abstractions (`BaseLLM`, `BaseEmbedding`, `VectorStoreIndex`) stay stable while vendor integrations release independent patch versions.
- **Common Trap:** Installing `llama-index` (umbrella) in a slim Docker container and wondering why image size balloons.
</details>

<details>
<summary>2. [Intermediate] How do you keep LlamaIndex tests fast, deterministic, and free in CI?</summary>

- **Concise Answer:** Inject `MockLLM` and `MockEmbedding` via `Settings` or explicit constructor kwargs, and gate live-provider integration tests behind an explicit marker/env flag.
- **Go Deeper:** Pair `pytest` with `ruff` and `mypy` so schema, type, and workflow wiring bugs fail in <2 seconds without network calls.
- **Common Trap:** Running live LLM calls on every PR, causing flaky CI and runaway token bills.
</details>

<details>
<summary>3. [Advanced] What `asyncio` warning appears when running `llama-index-workflows` on Python `3.14`?</summary>

- **Concise Answer:** `workflows` (`2.26.1`) triggers a `DeprecationWarning` on Python `3.14` for `asyncio.iscoroutinefunction` (scheduled for removal in Python `3.16` in favor of `inspect.iscoroutinefunction`).
- **Go Deeper:** Tests still pass cleanly; avoid turning third-party `DeprecationWarning`s into hard `-W error` failures without filtering `workflows.*` until upstream updates.
- **Common Trap:** Treating third-party deprecation warnings as runtime failures in `pytest` `-W error` mode.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Installation Docs](https://docs.llamaindex.ai/en/stable/getting_started/installation/)
- [Ruff](https://docs.astral.sh/ruff/) | [Mypy](https://mypy.readthedocs.io/) | [Pytest](https://docs.pytest.org/)

---

**Navigation:** [Prev: Versions & Migration Guide](./02-versions-and-migration-guide.md) | [Module Index](./README.md) | [Next: TypeScript Setup](./04-setup-typescript.md)
