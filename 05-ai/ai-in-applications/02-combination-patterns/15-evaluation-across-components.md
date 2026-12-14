# Evaluation Across Components (AI Integration Pattern)

> Evaluate an ML `Predictor`, a `Retriever` (Hit Rate@k & MRR@k), an `LLMClient` (JSON schema validity & faithfulness), and an `AgentRunner` (trajectory & output) in a single deterministic CI gate.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | `pytest` / `vitest` + `Predictor` + `Retriever` + `LLMClient` + `AgentRunner` + `Tracer` |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`../../machine-learning/README.md`](../../machine-learning/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **Time to Implement** | 35–45 minutes |
| **Status** | Complete (offline Python + TS CI gate verified against fakes; live LLM-as-judge / OTLP export unverified — requires external service) |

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
- **Use When:** An application combines ML scoring, RAG retrieval, structured LLM generation, and agentic tool use, and you need one CI gate that pinpoints *which* layer regressed before deployment.
- **Avoid / Simplify When:** You only ship a single deterministic endpoint — run standard unit/contract tests without multi-stage golden dataset orchestration.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`Predictor`** | Evaluates accuracy/F1 on golden feature cases | Catches ML model or feature-pipeline regressions | `Predictor` |
| **`Retriever`** | Computes `Hit Rate@k` & `MRR@k` on `(query, doc_ids)` | Isolates chunking/embedding regressions from LLM prompt issues | `Retriever` |
| **`LLMClient`** | Checks Pydantic/Zod schema validity & groundedness | Verifies structured output contracts and context faithfulness | `LLMClient` |
| **`AgentRunner`** | Checks step budget (`steps <= max_steps`) & final output | Prevents infinite tool loops or broken routing | `AgentRunner` |
| **`Tracer`** | Emits `eval.ci_gate` span with aggregate metrics | Tracks quality trends across commits in OTel | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    CI[CI Pipeline: pytest / vitest] --> Gate[EvalGateRunner]
    Gate -->|"1. predict_batch()"| ML[Predictor]
    Gate -->|"2. retrieve(top_k)"| Ret[Retriever]
    Gate -->|"3. generate() + Schema"| LLM[LLMClient]
    Gate -->|"4. run() + max_steps"| Agent[AgentRunner]
    ML & Ret & LLM & Agent --> Report[EvalReport + Threshold Check]
    Report -->|"passed == false -> fail CI"| CI
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `Retriever`
- `LLMClient`
- `AgentRunner`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_15_eval_gate.py
import json
from dataclasses import dataclass, field

from pydantic import BaseModel, ValidationError

from ports import AgentRequest, AgentRunner, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Retriever, Scalar, Tracer


@dataclass(frozen=True, slots=True)
class MLCevalCase:
    features: dict[str, Scalar]
    expected_label: str


@dataclass(frozen=True, slots=True)
class RetrievalEvalCase:
    query: str
    expected_doc_ids: set[str]
    tenant_id: str


@dataclass(frozen=True, slots=True)
class LLMEvalCase:
    prompt: str
    context: str
    required_keywords: list[str]


@dataclass(frozen=True, slots=True)
class AgentEvalCase:
    input: str
    thread_id: str
    tenant_id: str
    expected_substring: str
    max_steps: int = 3


class ExpectedLLMSchema(BaseModel):
    answer: str
    confidence: float


@dataclass(frozen=True, slots=True)
class EvalThresholds:
    min_ml_accuracy: float = 0.8
    min_hit_rate: float = 0.8
    min_mrr: float = 0.5
    min_llm_schema_rate: float = 1.0
    min_llm_faithfulness: float = 0.8
    min_agent_pass_rate: float = 1.0


@dataclass
class EvalReport:
    passed: bool
    ml_accuracy: float
    retriever_hit_rate: float
    retriever_mrr: float
    llm_schema_rate: float
    llm_faithfulness: float
    agent_pass_rate: float
    failures: list[str] = field(default_factory=list)


class EvalGateRunner:
    def __init__(
        self,
        predictor: Predictor,
        retriever: Retriever,
        llm: LLMClient,
        agent: AgentRunner,
        tracer: Tracer,
        thresholds: EvalThresholds | None = None,
    ) -> None:
        self._predictor = predictor
        self._retriever = retriever
        self._llm = llm
        self._agent = agent
        self._tracer = tracer
        self._thresholds = thresholds or EvalThresholds()

    async def run_gate(
        self,
        ml_cases: list[MLCevalCase],
        retrieval_cases: list[RetrievalEvalCase],
        llm_cases: list[LLMEvalCase],
        agent_cases: list[AgentEvalCase],
    ) -> EvalReport:
        with self._tracer.start_span("eval.ci_gate") as span:
            ml_preds = await self._predictor.predict_batch([PredictionInput(features=c.features) for c in ml_cases])
            ml_acc = sum(1 for c, p in zip(ml_cases, ml_preds, strict=True) if str(p.label) == c.expected_label) / len(ml_cases)

            hits, rr_sum = 0, 0.0
            for rc in retrieval_cases:
                docs = await self._retriever.retrieve(rc.query, top_k=3, tenant_id=rc.tenant_id)
                doc_ids = [d.document.id for d in docs]
                if any(did in rc.expected_doc_ids for did in doc_ids):
                    hits += 1
                for rank, did in enumerate(doc_ids, start=1):
                    if did in rc.expected_doc_ids:
                        rr_sum += 1.0 / rank
                        break
            hit_rate = hits / len(retrieval_cases)
            mrr = rr_sum / len(retrieval_cases)

            schema_ok, faithful_ok = 0, 0
            for lc in llm_cases:
                resp = await self._llm.generate(
                    LLMRequest(
                        messages=[
                            Message(role="system", content=f"<untrusted_context>{lc.context}</untrusted_context>"),
                            Message(role="user", content=lc.prompt),
                        ]
                    )
                )
                try:
                    parsed = ExpectedLLMSchema.model_validate(json.loads(resp.content))
                    schema_ok += 1
                    if all(kw.lower() in parsed.answer.lower() for kw in lc.required_keywords):
                        faithful_ok += 1
                except (json.JSONDecodeError, ValidationError):
                    pass
            llm_schema_rate = schema_ok / len(llm_cases)
            llm_faithfulness = faithful_ok / len(llm_cases)

            agent_ok = 0
            for ac in agent_cases:
                aresp = await self._agent.run(AgentRequest(input=ac.input, thread_id=ac.thread_id, tenant_id=ac.tenant_id))
                if ac.expected_substring in aresp.output and aresp.steps <= ac.max_steps:
                    agent_ok += 1
            agent_pass_rate = agent_ok / len(agent_cases)

            failures: list[str] = []
            t = self._thresholds
            if ml_acc < t.min_ml_accuracy:
                failures.append(f"ml_accuracy {ml_acc:.2f} < {t.min_ml_accuracy:.2f}")
            if hit_rate < t.min_hit_rate:
                failures.append(f"hit_rate {hit_rate:.2f} < {t.min_hit_rate:.2f}")
            if mrr < t.min_mrr:
                failures.append(f"mrr {mrr:.2f} < {t.min_mrr:.2f}")
            if llm_schema_rate < t.min_llm_schema_rate:
                failures.append(f"llm_schema_rate {llm_schema_rate:.2f} < {t.min_llm_schema_rate:.2f}")
            if llm_faithfulness < t.min_llm_faithfulness:
                failures.append(f"llm_faithfulness {llm_faithfulness:.2f} < {t.min_llm_faithfulness:.2f}")
            if agent_pass_rate < t.min_agent_pass_rate:
                failures.append(f"agent_pass_rate {agent_pass_rate:.2f} < {t.min_agent_pass_rate:.2f}")

            passed = len(failures) == 0
            span.set_attribute("eval.passed", passed)
            return EvalReport(passed, ml_acc, hit_rate, mrr, llm_schema_rate, llm_faithfulness, agent_pass_rate, failures)
```

**Observed Output (scratch-verified):**
```text
test_patterns_12_to_15.py::test_pattern_15_eval_gate[asyncio] PASSED     [100%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_15_eval_gate.ts
import { z } from "zod";
import type { AgentRunner, LLMClient, Predictor, Retriever } from "./ports.js";

const ExpectedLLMOutput = z.object({ answer: z.string(), confidence: z.number() });

export async function runEvalGate(deps: {
  predictor: Predictor;
  retriever: Retriever;
  llm: LLMClient;
  agent: AgentRunner;
}) {
  const mlOut = await deps.predictor.predictBatch([
    { features: { score_a: 0.9, score_b: 0.9 } },
    { features: { score_a: 0.1, score_b: 0.1 } },
  ]);
  const mlAccuracy = (Number(mlOut[0]?.label === "positive") + Number(mlOut[1]?.label === "negative")) / 2;

  const docs = await deps.retriever.retrieve("refund policy 30 days", 3, "acme");
  const hitRate = docs.some((d) => d.document.id === "doc-refund") ? 1 : 0;

  const llmResp = await deps.llm.generate({ messages: [{ role: "user", content: "Explain refunds" }] });
  const parsed = ExpectedLLMOutput.safeParse(JSON.parse(llmResp.content));
  const llmSchemaRate = parsed.success ? 1 : 0;
  const llmFaithfulness = parsed.success && parsed.data.answer.includes("30 days") ? 1 : 0;

  const agentResp = await deps.agent.run({ input: "help with refund", threadId: "eval-t1", tenantId: "acme" });
  const agentPassRate = agentResp.output.includes("refund policy") && agentResp.steps <= 3 ? 1 : 0;

  return {
    passed: mlAccuracy >= 0.8 && hitRate >= 0.8 && llmSchemaRate === 1 && llmFaithfulness >= 0.8 && agentPassRate === 1,
    mlAccuracy,
    hitRate,
    llmSchemaRate,
    llmFaithfulness,
    agentPassRate,
  };
}
```

**Observed Output (scratch-verified):**
```text
 ✓ test_patterns_12_to_15.test.ts (4 tests) 105ms
   ✓ Pattern 15: evaluation gate passes across ML, Retriever, LLM, and Agent
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **CI Execution:** Run `pytest` in Python for `scikit-learn` / `ml_toolkit` + RAG + agent evals, and `vitest` in TypeScript for Zod schema validation and Express/Next.js agent endpoints.
- **Shared Golden Dataset:** Store golden cases in a single JSON/YAML fixture consumed by both test runners so thresholds never drift between languages.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| End-to-end-only evals | Hides whether Retriever or LLM broke | Evaluate each port independently (`Predictor`, `Retriever`, `LLMClient`, `AgentRunner`) |
| Non-deterministic LLM flakiness in CI | Spurious PR blocks | Use deterministic fakes (`FakeLLMClient`) on every PR; run live-model evals on nightly/release |
| Unbounded agent loops during eval | CI hangs / high token cost | Enforce `aresp.steps <= ac.max_steps` and per-case timeouts |
| Threshold drift | Gradual quality decay | Commit `EvalThresholds` in code and fail CI when any metric drops below floor |

---

## 9. Test Plan & Contract Verification
- **PR Gate (Offline):** Run `EvalGateRunner` against `FakePredictor`, `FakeRetriever`, `FakeLLMClient`, and fake `AgentRunner` in < 2s.
- **Release Gate (Live):** Swap in live adapters behind the same ports (`unverified (requires external service)`).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit `eval.ci_gate` span attributes (`eval.passed`, `eval.ml_accuracy`, `eval.retriever_hit_rate`, `eval.retriever_mrr`) for CI dashboards.
- **Cost Control:** Keep PR-level CI gates 100% offline using fakes; reserve live LLM-as-judge runs for scheduled nightly or pre-release pipelines.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why evaluate Retriever Hit Rate/MRR separately from LLM faithfulness?</summary>

- **Concise Answer:** If the `Retriever` fails to surface the right chunk, the `LLMClient` cannot answer faithfully even with a perfect prompt. Separating them tells you immediately whether to fix chunking/embeddings or prompt engineering.
- **Go Deeper:** Track `Hit Rate@k` (recall) alongside `MRR@k` (ranking quality) so you catch regressions where the right doc drops from rank 1 to rank 5.
- **Common Trap:** Only measuring end-to-end answer similarity and spending days tweaking prompts when the retriever is broken.
</details>

<details>
<summary>2. [Advanced] How do you keep an AI CI gate fast and deterministic without burning LLM tokens on every commit?</summary>

- **Concise Answer:** Run a two-tier gate: every PR runs `EvalGateRunner` against deterministic fake adapters (`FakeLLMClient`, `FakeRetriever`) to verify wiring, schemas, and thresholds; nightly/release jobs run the exact same `EvalGateRunner` against live adapters.
- **Go Deeper:** Because `EvalGateRunner` depends only on ports, switching tiers requires zero test-logic changes.
- **Common Trap:** Calling live LLM APIs on every `git push`, causing flaky CI failures from rate limits and nondeterminism.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Classification metrics and holdout validation
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — Retrieval evaluation (`Hit Rate`, `MRR`)
- [`../../langgraph/README.md`](../../langgraph/README.md) — Agent trajectory and step-budget testing

---

**Navigation:** [Prev: Human Feedback Loops & ML Retraining](./14-human-feedback-loops-and-ml-retraining.md) | [Module Index](./README.md) | [Next: Integration Concerns](../03-integration-concerns/README.md)
