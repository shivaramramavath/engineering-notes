# Upgrades & Version Pinning (Dual-Language Framework Note)

> Keeping LangChain v1.x dependencies reproducible with lockfiles, isolating `langchain-classic` legacy code, and gating upgrades with offline CI regression tests.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `langchain-core` / `langgraph`) |
| **Level** | Intermediate |
| **Prerequisites** | [01-versions-and-migration-guide.md](../00-setup/01-versions-and-migration-guide.md), [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain >= 1.6.0`, `langchain-core >= 1.9.4`, Python `3.12+` |
| **TypeScript Baseline** | `langchain >= 1.6.11`, `@langchain/core >= 1.5.4`, Node `22 LTS` |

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
- **What It Is:** Disciplined dependency management for LangChain's multi-package ecosystem: pinning compatible `langchain-core` / `@langchain/core` ranges in `pyproject.toml` and `package.json`, committing `uv.lock` / `package-lock.json`, isolating legacy `langchain-classic` imports behind an adapter, and running deterministic CI regression gates before merging bumps.
- **Why It Exists:** LangChain splits core abstractions (`langchain-core`), orchestration (`langgraph`), and partner integrations (`langchain-openai`, `@langchain/mcp-adapters`). Unpinned floating installs cause subtle peer-dependency mismatches or breaking prompt/tool-schema regressions in production.
- **Setup Reference:** Version baselines and migration mapping live in [01-versions-and-migration-guide.md](../00-setup/01-versions-and-migration-guide.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Bump["Dependabot / Renovate PR (pyproject.toml / package.json + lockfile)"] --> Gate1["Gate 1: Lockfile & Core Peer Check"]
    Gate1 --> Gate2["Gate 2: Offline Fake-Model Contract Tests (FakeListChatModel)"]
    Gate2 --> Gate3["Gate 3: Schema & Agent Parity Checks (Pydantic v2 / Zod)"]
    Gate3 --> Gate4["Gate 4: Golden Eval Suite (Staging, MODEL_NAME)"]
    Gate4 -- Pass --> Merge["Safe Merge & Deploy"]
```

---

## 3. Python Implementation
> **Setup:** Uses `pyproject.toml` + lockfile (`uv.lock` / `poetry.lock`) and offline `FakeListChatModel` per [02-setup-python.md](../00-setup/02-setup-python.md). Isolate any legacy `langchain-classic` chains in a dedicated adapter module while migrating to `create_agent` and `Runnable`.

```python
# Example pyproject.toml constraints (reference):
# [project]
# dependencies = [
#   "langchain>=1.6.0,<2.0.0",
#   "langchain-core>=1.9.4,<2.0.0",
#   "langgraph>=1.3.3,<2.0.0",
# ]
# # Optional, isolated only for legacy migration:
# # "langchain-classic>=1.0.0,<2.0.0"

import asyncio
import json

import langchain
import langchain_core
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage


async def run_regression_gate() -> None:
    gate_model = FakeListChatModel(responses=['{"status": "ok", "version": 1}'])
    out = await gate_model.ainvoke([HumanMessage(content="healthcheck")])
    parsed = json.loads(str(out.content))
    assert parsed["status"] == "ok"
    print(f"Pinned versions: langchain={langchain.__version__}, core={langchain_core.__version__}")
    print(f"Regression gate passed: {parsed}")


asyncio.run(run_regression_gate())
```

**Observed Output (Python, scratch-verified):**
```text
Pinned versions: langchain=1.6.0, core=1.9.4
Regression gate passed: {'status': 'ok', 'version': 1}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `package.json` + `package-lock.json` (or `pnpm-lock.yaml`) and `zod` contract gates per [03-setup-typescript.md](../00-setup/03-setup-typescript.md).

```typescript
// Example package.json constraints (reference):
// "dependencies": {
//   "langchain": "^1.6.11",
//   "@langchain/core": "^1.5.4",
//   "@langchain/langgraph": "^1.8.0",
//   "zod": "^4.6.7"
// }
// Always commit package-lock.json and install in CI with `npm ci`.

import { FakeListChatModel } from "@langchain/core/utils/testing";
import { HumanMessage } from "@langchain/core/messages";
import { z } from "zod";

const GateSchema = z.object({
  status: z.literal("ok"),
  version: z.number().int(),
});

const gateModel = new FakeListChatModel({ responses: ['{"status": "ok", "version": 1}'] });
const out = await gateModel.invoke([new HumanMessage("healthcheck")]);
const parsed = GateSchema.parse(JSON.parse(String(out.content)));
console.log("Regression gate passed:", JSON.stringify(parsed));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Regression gate passed: {"status":"ok","version":1}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Lockfile Tooling** | `pyproject.toml` + `uv.lock` / `poetry.lock` | `package.json` + `package-lock.json` (`npm ci`) | Never run unpinned `pip install langchain` in Dockerfiles. |
| **Core Alignment** | Single `langchain-core` in `.venv` | Watch for duplicate `@langchain/core` in `node_modules` | Duplicate `@langchain/core` copies break `instanceof BaseMessage` checks. |
| **Legacy Isolation** | `langchain-classic` package for old `LLMChain` / `RetrievalQA` | `@langchain/classic` / v0.x patterns | Keep legacy imports in one `legacy_adapter` file; ban them in lint rules. |
| **Feature Parity** | Full | Full | Both support deterministic CI gates with `FakeListChatModel`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Because `ChatProvider` (`Protocol` / `interface`) hides vendor packages behind `BaseChatModel`, upgrading `langchain-openai` or swapping to another provider only touches the adapter module—never your agent or prompt logic.
- **Caching & Queues:** Invalidate Redis prompt/embedding cache keys with a `CACHE_SCHEMA_VERSION` prefix whenever upgrading LangChain serialization or embedding models, and run async golden-dataset evals on a Redis worker queue during release candidates.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Duplicate `@langchain/core` in `node_modules` | TypeScript | `Expected BaseMessage` or callback type errors at runtime | Run `npm dedupe` / check `npm ls @langchain/core` to ensure one resolved version. |
| Mixing `langchain-classic` and v1 `create_agent` in one chain | Python | Incompatible memory/callback contracts | Isolate `langchain-classic` behind a clean boundary and migrate feature-by-feature. |
| Running `pip install` without lockfile in prod Docker | Python | Tuesday's container build breaks Monday's passing code | Export/sync exact hashes (`uv sync --frozen` or `pip install -r requirements.lock`). |
| Upgrading without golden eval regression gates | Both | Subtle prompt/tool-calling accuracy drop reaches users | Gate major/minor bumps on offline contract tests + staging golden eval thresholds. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Operating any production service—commit lockfiles, enforce single `@langchain/core` resolution, and gate upgrades on CI tests.
- **Avoid / Simplify When:** Building throwaway 1-file prototypes in a scratch folder; even then, keep `langchain-core` aligned with your target baseline.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is `package-lock.json` or `uv.lock` critical for LangChain production deployments?</summary>

- **Concise Answer:** LangChain spans multiple fast-moving packages (`langchain`, `langchain-core`, `langgraph`, provider adapters); lockfiles guarantee that CI, staging, and production resolve identical transitive versions.
- **Go Deeper:** In CI/Docker, always install with `npm ci` or `uv sync --frozen` rather than `npm install` or unpinned `pip install`, so builds are bit-for-bit reproducible.
- **Common Trap:** Pinning only `langchain` in `pyproject.toml` while letting `langchain-core` or `langgraph` float.
</details>

<details>
<summary>2. [Intermediate] What causes duplicate `@langchain/core` errors in TypeScript monorepos, and how do you fix them?</summary>

- **Concise Answer:** When two LangChain packages request incompatible `@langchain/core` ranges, npm/pnpm nests two copies, causing `instanceof` checks (like `BaseMessage` or `CallbackManager`) to fail across boundaries.
- **Go Deeper:** Align all `@langchain/*` packages to compatible minor versions, run `npm ls @langchain/core` / `npm dedupe`, and add a CI check failing if more than one copy resolves.
- **Common Trap:** Casting `as any` to silence TypeScript errors instead of fixing the duplicate package resolution.
</details>

<details>
<summary>3. [Advanced] How do you safely migrate a production app from `langchain-classic` (`LLMChain` / `AgentExecutor`) to LangChain v1.x?</summary>

- **Concise Answer:** Isolate legacy imports behind a domain `ChatService` interface, build new features with `create_agent` + `AgentMiddleware` + LangGraph checkpointers, and migrate endpoints one by one behind regression gates.
- **Go Deeper:** Use offline `FakeListChatModel` tests to verify HTTP/SSE and structured-output contracts remain identical before and after each endpoint migration, then remove `langchain-classic` once zero imports remain.
- **Common Trap:** Attempting a big-bang rewrite of all chains and prompts in a single PR without a golden evaluation baseline.
</details>

---

## 10. Further Reading
- [LangChain v1 Migration & Middleware](https://docs.langchain.com/)
- [LangChain Python Docs](https://python.langchain.com/docs/introduction/)
- [LangChain TypeScript Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Resilience Patterns](./09-resilience-patterns.md) | [Module Index](./README.md) | [Next: Integrations Guide](../06-integrations-guide/README.md)
