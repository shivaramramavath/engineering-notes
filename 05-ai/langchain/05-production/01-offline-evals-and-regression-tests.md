# Offline Evals & Regression Tests (Dual-Language Framework Note)

> Deterministic, zero-API-cost `pytest` and `vitest` evaluation suites that score structured outputs, required domain terms, and pass-rate thresholds over versioned fixtures.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) + `pytest` / `vitest` |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md), [`00-langsmith-tracing-and-datasets.md`](./00-langsmith-tracing-and-datasets.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core 1.9.4`, `pytest 9.2.0`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, `vitest ^5.1.2`, Node `v24.11.1` |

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
- **What It Is:** Automated test suites (`pytest` in Python, `vitest` in TypeScript) that run your prompt formatting, parsing, and scoring logic against fixed golden fixtures using fake models.
- **Why It Exists:** Running live LLM calls on every pull request is slow, expensive, and flaky. Offline evals catch schema breaks, parser regressions, prompt-template bugs, and threshold drops in <1 second with zero network calls.
- **Setup Reference:** Fake chat models and provider ports live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    F["Golden Fixtures (EvalCase[])"] --> R["Eval Runner (pytest / vitest)"]
    M["FakeListChatModel (Scripted JSON)"] --> R
    R --> S["Deterministic Scorer (Label + Required Terms)"]
    S --> G{"Pass Rate >= Threshold?"}
    G -- Yes --> OK["CI Green"]
    G -- No --> FAIL["CI Fail + Diff Reasons"]
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) and `pytest`.

```python
import json
import time
from dataclasses import dataclass
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage


@dataclass(frozen=True)
class EvalCase:
    case_id: str
    prompt: str
    expected_label: str
    required_terms: tuple[str, ...]


FIXTURES: list[EvalCase] = [
    EvalCase("billing-dup", "I was charged twice on invoice #99", "billing", ("refund", "invoice")),
    EvalCase("auth-reset", "My SSO login fails with 403", "auth", ("sso", "reset")),
    EvalCase("bug-crash", "Export CSV returns 500 error", "bug", ("csv", "500")),
]


def classify_and_reply(model: FakeListChatModel, prompt: str) -> dict[str, object]:
    start = time.perf_counter()
    raw = str(model.invoke([HumanMessage(content=prompt)]).content)
    latency_ms = round((time.perf_counter() - start) * 1000, 3)
    parsed = json.loads(raw)
    return {"label": parsed["label"], "reply": parsed["reply"], "latency_ms": latency_ms}


def score_case(case: EvalCase, output: dict[str, object]) -> tuple[bool, list[str]]:
    reasons: list[str] = []
    if output["label"] != case.expected_label:
        reasons.append(f"label mismatch: {output['label']} != {case.expected_label}")
    reply_lower = str(output["reply"]).lower()
    for term in case.required_terms:
        if term not in reply_lower:
            reasons.append(f"missing term: {term}")
    return len(reasons) == 0, reasons


def test_offline_eval_regression_suite() -> None:
    scripted = [
        json.dumps({"label": "billing", "reply": "We will refund the duplicate invoice charge."}),
        json.dumps({"label": "auth", "reply": "Please reset your SSO session and retry."}),
        json.dumps({"label": "bug", "reply": "We logged the CSV 500 error for engineering."}),
    ]
    model = FakeListChatModel(responses=scripted)
    passed = 0
    for case in FIXTURES:
        out = classify_and_reply(model, case.prompt)
        ok, reasons = score_case(case, out)
        assert ok, f"{case.case_id} failed: {reasons}"
        passed += 1
    assert (passed / len(FIXTURES)) >= 1.0
```

**Observed Output (Python, scratch-verified via `pytest`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\LC-scratch\py\.venv\Scripts\python.exe
collecting ... collected 1 item

..\LC-scratch\py\test_01_evals.py::test_offline_eval_regression_suite PASSED [100%]

============================== 1 passed in 0.98s ==============================
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` from [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md) and `vitest`.

```typescript
import { describe, expect, it } from "vitest";
import { HumanMessage } from "@langchain/core/messages";
import { FakeListChatModel } from "@langchain/core/utils/testing";

interface EvalCase {
  caseId: string;
  prompt: string;
  expectedLabel: string;
  requiredTerms: string[];
}

const FIXTURES: EvalCase[] = [
  { caseId: "billing-dup", prompt: "I was charged twice on invoice #99", expectedLabel: "billing", requiredTerms: ["refund", "invoice"] },
  { caseId: "auth-reset", prompt: "My SSO login fails with 403", expectedLabel: "auth", requiredTerms: ["sso", "reset"] },
  { caseId: "bug-crash", prompt: "Export CSV returns 500 error", expectedLabel: "bug", requiredTerms: ["csv", "500"] },
];

async function classifyAndReply(
  model: FakeListChatModel,
  prompt: string
): Promise<{ label: string; reply: string; latencyMs: number }> {
  const start = performance.now();
  const res = await model.invoke([new HumanMessage(prompt)]);
  const latencyMs = Number((performance.now() - start).toFixed(3));
  const parsed = JSON.parse(String(res.content)) as { label: string; reply: string };
  return { ...parsed, latencyMs };
}

function scoreCase(c: EvalCase, output: { label: string; reply: string }): { ok: boolean; reasons: string[] } {
  const reasons: string[] = [];
  if (output.label !== c.expectedLabel) {
    reasons.push(`label mismatch: ${output.label} != ${c.expectedLabel}`);
  }
  const replyLower = output.reply.toLowerCase();
  for (const term of c.requiredTerms) {
    if (!replyLower.includes(term)) reasons.push(`missing term: ${term}`);
  }
  return { ok: reasons.length === 0, reasons };
}

describe("offline eval regression suite", () => {
  it("passes 100% of deterministic fixture cases", async () => {
    const model = new FakeListChatModel({
      responses: [
        JSON.stringify({ label: "billing", reply: "We will refund the duplicate invoice charge." }),
        JSON.stringify({ label: "auth", reply: "Please reset your SSO session and retry." }),
        JSON.stringify({ label: "bug", reply: "We logged the CSV 500 error for engineering." }),
      ],
    });

    let passed = 0;
    for (const c of FIXTURES) {
      const out = await classifyAndReply(model, c.prompt);
      const { ok, reasons } = scoreCase(c, out);
      expect(ok, `${c.caseId} failed: ${reasons.join(", ")}`).toBe(true);
      passed += 1;
    }
    expect(passed / FIXTURES.length).toBeGreaterThanOrEqual(1.0);
  });
});
```

**Observed Output (TypeScript, scratch-verified via `npx vitest run`):**
```text
 RUN  v5.1.2 E:/Learning/LC-scratch/ts

 ✓ test_01_evals.test.ts (1 test) 12ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
   Duration  1.40s (import 90%, transform 8%, tests 2%, worker 1%)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Test Runner** | `pytest` | `vitest` | Both support parametrized / table-driven fixture suites and custom failure messages. |
| **High-Res Timer** | `time.perf_counter()` | `performance.now()` | Avoid `time.time()` / `Date.now()` for sub-millisecond latency checks. |
| **Fixture Typing** | `@dataclass(frozen=True)` | `interface EvalCase` | Both keep fixtures immutable and self-documenting. |
| **Feature Parity** | Full | Full | Identical deterministic scoring semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject `ChatProvider` (`Protocol` / `interface`) into your evaluation harness so the exact same suite runs against `FakeChatProvider` on every PR and against a live `MODEL_NAME` provider in nightly staging jobs.
- **Caching & Queues:** Large eval suites (hundreds of live-model cases) should be offloaded to a Redis-backed worker queue ([`04-background-jobs-with-redis-queues.md`](./04-background-jobs-with-redis-queues.md)) rather than blocking CI PR checks.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Running live LLM calls on every PR | Both | Slow, flaky CI and runaway token bills | Gate PRs with offline fake-model evals; run live evals nightly or on release tags. |
| Asserting exact full-sentence string equality | Both | Brittle tests break on harmless punctuation changes | Assert structured fields (`label`), JSON validity, and required domain terms. |
| Sharing mutable fixture lists across tests | Both | Order-dependent test failures | Use frozen dataclasses / `readonly` fixture arrays. |
| Ignoring latency regressions in offline harnesses | Both | Accidental O(N²) prompt assembly slips into prod | Record `perf_counter()` / `performance.now()` per case even in offline runs. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Validating prompt formatting, structured output parsers, routing logic, and regression thresholds on every commit.
- **Avoid / Simplify When:** Measuring subjective open-ended prose quality (use LangSmith LLM-as-judge evaluators or human review on staging datasets instead).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why run offline evals with fake models if they don't test the real LLM's intelligence?</summary>

- **Concise Answer:** Offline evals test everything *around* the model—prompt construction, tool schemas, JSON/Pydantic/Zod parsing, fallback branches, and scoring logic—deterministically in milliseconds at zero cost.
- **Go Deeper:** In production LLM apps, a large share of regressions come from template edits, schema mismatches, and parser bugs rather than model weights.
- **Common Trap:** Confusing offline unit/regression evals with live model quality benchmarks; you need both at different cadences.
</details>

<details>
<summary>2. [Intermediate] How should you structure pass/fail thresholds in a CI eval suite?</summary>

- **Concise Answer:** Combine hard invariants (100% valid JSON/schema conformance) with a configurable pass-rate floor (e.g., `>= 0.95` on semantic fixtures) and per-case failure reasons.
- **Go Deeper:** Printing `case_id` + `reasons` makes regressions immediately actionable without re-running locally.
- **Common Trap:** Using a single opaque `assert score > 0.9` without logging which cases failed and why.
</details>

<details>
<summary>3. [Advanced] How do you reuse the same eval suite for both offline CI and nightly live-model runs?</summary>

- **Concise Answer:** Parameterize the runner with a `ChatProvider` interface: CI injects `FakeChatProvider` (or recorded responses), while nightly CI injects the live `MODEL_NAME` adapter.
- **Go Deeper:** Record live responses into versioned JSON fixtures so new edge cases discovered nightly become fast offline tests.
- **Common Trap:** Hard-coding `ChatOpenAI` inside the test helper, making offline execution impossible without monkeypatching internals.
</details>

---

## 10. Further Reading
- [LangSmith Evaluation Docs](https://docs.smith.langchain.com/)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 00 LangSmith Tracing & Datasets](./00-langsmith-tracing-and-datasets.md) | [Module Index](./README.md) | [Next: 02 Testing with Fakes](./02-testing-with-fakes.md)
