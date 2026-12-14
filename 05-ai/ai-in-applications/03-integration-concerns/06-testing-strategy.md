# Testing Strategy for AI Applications (AI Integration Pattern)

> Build deterministic, fast CI pipelines for non-deterministic AI systems using fake adapters, shared port contract tests, golden dataset regression gates, and agent trajectory assertions.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | `pytest` + `httpx` / `TestClient` + `vitest` + `supertest` + Shared Fakes |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md) |
| **Time to Implement** | 25–40 minutes |
| **Status** | Complete (offline fake/contract/golden/trajectory tests verified in `pytest` and `vitest` + `tsc --noEmit`; live LLM/OTLP eval runs marked unverified) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:**
  - Every PR needs sub-second deterministic unit/HTTP tests without burning LLM tokens or hitting rate limits.
  - You swap adapters (`FakeLLMClient` ↔ live provider, `InMemoryVectorStore` ↔ pgvector/Qdrant) and must prove behavioral parity.
  - Agents call tools in multi-step loops and you need to assert tool selection, ordering, and step bounds (trajectory tests) alongside final answer quality (golden datasets).
- **Avoid / Simplify When:**
  - A pure deterministic rule or classical ML model (`Predictor`) already has exact ground-truth labels—standard unit tests and `scikit-learn` metric assertions suffice without trajectory or LLM-as-judge harnesses.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Fake Adapters (`FakeLLMClient`, `InMemoryCache`, `FakePredictor`)** | Deterministic in-memory doubles for PR CI | Zero network flakiness, zero token cost, exact call recording | `LLMClient`, `Cache`, `Predictor` |
| **Contract Test Suite** | Shared assertions run against both fakes and real adapters | Catches adapter drift (missing `usage`, broken `stream()` termination) early | `LLMClient`, `VectorStore`, `Queue` |
| **Golden Dataset Gate** | Curated `(input, must_include / schema)` regression suite | Detects prompt/model/index regressions before deploy | `LLMClient`, `Retriever` |
| **Trajectory Assertions** | Verifies `AgentEvent` sequence (`tool_start` order & step budget) | Catches infinite tool loops or wrong tool choices even when final text looks plausible | `AgentRunner`, `Tool` |
| **Redis / OTel (`InMemoryTracer`)** | Records eval run spans and caches deterministic fixture responses | Keeps eval costs bounded and traces regressions by `gen_ai.*` attributes | `Cache`, `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    PR[PR / CI Trigger] --> Fast[Fast Lane: Fakes + Contract Tests]
    Fast --> Golden[Golden Dataset Gate]
    Golden --> Traj[Agent Trajectory Assertions]
    Fast --> Live[Nightly Lane: Live Provider Contract + Eval]
    Traj --> Gate{Pass Rate >= Threshold?}
    Gate -->|Yes| Deploy[Promote Artifact]
    Gate -->|No| Block[Block Merge / Rollback]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient`
- `AgentRunner`
- `Predictor`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# py/test_03_06_to_10.py (excerpt: contract, golden dataset, and trajectory checks)
from typing import Any
from fakes import FakeLLMClient
from ports import AgentEvent, AgentRequest, LLMClient, LLMRequest, Message


class _TrajectoryAgent:
    async def stream(self, _req: AgentRequest):
        for tool in ("search_docs", "calc"):
            yield AgentEvent(type="tool_start", payload={"tool": tool})
        yield AgentEvent(type="final", payload={"output": "Done"})


async def run_llm_contract(client: LLMClient) -> None:
    req = LLMRequest(messages=[Message(role="user", content="ping")], model="fake-1")
    resp = await client.generate(req)
    assert resp.model
    assert resp.usage.input_tokens >= 0
    assert resp.usage.output_tokens >= 0
    assert isinstance(resp.content, str) and len(resp.content) > 0

    chunks = [c async for c in client.stream(req)]
    assert len(chunks) >= 1
    assert chunks[-1].finish_reason is not None


def evaluate_golden_dataset(
    cases: list[dict[str, Any]], predict_fn: Any
) -> tuple[float, list[str]]:
    passed = 0
    failures: list[str] = []
    for case in cases:
        out = predict_fn(case["input"])
        if all(tok.lower() in out.lower() for tok in case["must_include"]):
            passed += 1
        else:
            failures.append(case["id"])
    return passed / len(cases), failures
```

**Observed Output (scratch-verified via `pytest`):**
```text
test_03_06_to_10.py::test_06_contract_golden_and_trajectory PASSED       [ 20%]
```
*(Live LLM provider contract runs and OTLP export: unverified (requires external service).)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// ts/test_03_06_to_10.test.ts (excerpt: contract, golden dataset, and trajectory checks)
import { expect } from "vitest";
import { FakeLLMClient } from "./fakes.js";
import type { AgentEvent, LLMClient } from "./ports.js";

async function runLlmContract(client: LLMClient): Promise<void> {
  const req = { messages: [{ role: "user" as const, content: "ping" }], model: "fake-1" };
  const resp = await client.generate(req);
  expect(resp.model.length).toBeGreaterThan(0);
  expect(resp.usage.inputTokens).toBeGreaterThanOrEqual(0);
  expect(resp.usage.outputTokens).toBeGreaterThanOrEqual(0);

  const chunks = [];
  for await (const c of client.stream(req)) {
    chunks.push(c);
  }
  expect(chunks.length).toBeGreaterThanOrEqual(1);
  expect(chunks[chunks.length - 1]?.finishReason).toBeDefined();
}

// Golden + trajectory assertions inside Vitest:
// const passRate = passCount / golden.length; expect(passRate).toBeGreaterThanOrEqual(0.8);
// const toolTrace = events.filter((ev) => ev.type === "tool_start").map((ev) => String(ev.payload.tool));
// expect(toolTrace).toEqual(["search_docs", "calc"]);
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit`):**
```text
 ✓ test_03_06_to_10.test.ts > 03-integration-concerns (06-10) > 06: contract, golden dataset, and trajectory verification 5ms
```
*(Live provider evals: unverified (requires external service).)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Async Iteration & Streaming:** Python uses `async for c in client.stream(req)` (`AsyncIterator[StreamChunk]`), while TypeScript uses `for await (const c of client.stream(req))` (`AsyncIterable<StreamChunk>`). Contract tests in both languages must assert that the final chunk carries `finish_reason` / `finishReason` so SSE endpoints know when to emit `[DONE]`.
- **Cross-Language Golden Datasets:** Store golden cases as language-neutral JSONL (`id`, `input`, `must_include`, `expected_tools`) so both FastAPI and Express/NestJS services run the exact same regression suite.
- **ML `Predictor` Parity:** Python runs `SklearnPredictor` directly in contract tests; TypeScript tests `HttpPredictor` against a mocked `fetch` (and nightly against the live Python container) to verify `snake_case` ↔ `camelCase` translation.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Fakes drift from real adapters** | PRs pass with fakes, fail in production | Run the identical contract test function against real adapters in nightly/staging CI |
| **Flaky live-LLM assertions in PR CI** | Blocked merges, developer retry fatigue | Keep PR CI 100% deterministic with `Fake*`; gate live golden evals on statistical pass rate (e.g. `>= 0.85`) in staging |
| **Final-answer-only evals miss tool loops** | High token cost and latent tool bugs | Add trajectory assertions checking exact tool sequence and `max_steps` |
| **Golden dataset data leakage** | Overfitted prompts, false confidence | Version golden sets separately from few-shot examples; rotate holdout cases |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Execute `run_llm_contract` / `runLlmContract` against `FakeLLMClient` on every commit, and against live adapters via an opt-in marker (`@pytest.mark.live` / `RUN_LIVE=1`).
- **Golden Dataset Regression:** Assert pass rate `>= threshold` and log failing `case.id`s with `model_version` and `prompt_version`.
- **Trajectory Verification:** Assert `tool_start` ordering and bounded `len(events)` for every agentic workflow.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Tag eval spans with `gen_ai.operation.name = "eval"`, `gen_ai.request.model`, and `eval.dataset.version` via `InMemoryTracer` (CI) or OTLP (staging, *unverified (requires external service)*).
- **Caching & Cost Control:** Cache deterministic embedding/retrieval fixtures in Redis during staging evals to avoid re-embedding unchanged golden corpora; keep PR CI at `$0` using `FakeLLMClient` and `FakeEmbedder`.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why aren't unit tests with mocks enough for AI applications, and how do contract tests + golden datasets complement them?</summary>

- **Concise Answer:** Unit tests with mocks prove your wiring works, but they cannot detect if a real LLM adapter changed its streaming termination or if a prompt edit degraded answer quality. Contract tests verify adapter invariants against both fakes and real providers, while golden datasets measure end-to-end quality regressions against a threshold.
- **Go Deeper:** Split CI into a fast deterministic lane (fakes + contract tests on every PR) and a statistical staging lane (golden dataset + trajectory evals with `>= 85%` pass-rate gates).
- **Common Trap:** Running live LLM calls on every PR commit—this makes CI slow, expensive, and flaky.
</details>

<details>
<summary>2. [Advanced] What is an agent trajectory test, and why is it necessary even when final-answer evals pass?</summary>

- **Concise Answer:** A trajectory test asserts the sequence of intermediate `AgentEvent`s (tools called, arguments validated, total step count) rather than only the final output string.
- **Go Deeper:** An agent can hallucinate a correct-looking final answer after calling the wrong tool, retrying 12 times, or leaking PII into a search query. Asserting `tool_trace` and `step_count <= max_steps` catches cost and safety regressions immediately.
- **Common Trap:** Asserting brittle exact-string equality on intermediate thought tokens instead of structured `tool_start` / `tool_end` events.
</details>

---

## 12. Further Reading
- [`../00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md)
- [`../../langgraph/README.md`](../../langgraph/README.md)
- [`../../langchain/README.md`](../../langchain/README.md)

---

**Navigation:** [Prev: Observability](./05-observability.md) | [Module Index](./README.md) | [Next: Versioning Models, Prompts, Indices & Schemas](./07-versioning-models-prompts-indices-and-schemas.md)
