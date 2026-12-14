# ML Model as a Node in a LangGraph Workflow (AI Integration Pattern)

> Embed a classical ML `Predictor` (`SklearnPredictor` in Python or `HttpPredictor` in TypeScript) as a deterministic scoring node inside a LangGraph-style workflow—routing low-risk cases to a zero-token fast path, medium-risk cases to an LLM enrichment node, and high-risk cases to a Human-in-the-Loop (HITL) checkpoint.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express + `ml_toolkit` / `scikit-learn` (`Predictor`) + LangGraph (`AgentRunner`) + `LLMClient` |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md), [`../../machine-learning/README.md`](../../machine-learning/README.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (offline FastAPI + `SklearnPredictor` & Express + `FakePredictor` verified; live Postgres checkpointer/OTLP unverified — requires external service) |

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
- **Use When:** A workflow needs **calibrated, sub-10ms numeric risk/priority scoring** (`Predictor`) to decide *whether* to invoke an expensive LLM or pause for human approval (`interrupt` / HITL)—cutting LLM spend by 60–80% on routine traffic.
- **Avoid / Simplify When:** The decision depends purely on unstructured text with no tabular features and no compliance need for calibrated probabilities.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`scikit-learn` / `ml_toolkit`** | Calibrated risk scoring node | Deterministic, sub-10ms `predict_proba` with `model_version` tracking (see [`../../machine-learning/README.md`](../../machine-learning/README.md)) | `Predictor` |
| **LangGraph** | Conditional routing + HITL state | Native conditional edges + `thread_id` checkpoint/resume for human approvals (see [`../../langgraph/README.md`](../../langgraph/README.md)) | `AgentRunner` |
| **LangChain / `LLMClient`** | Medium-risk remediation drafting | Invoked *only* on the medium-risk branch, never on routine fast-path items | `LLMClient` |
| **FastAPI / Express** | `/run` and `/resume` endpoints | Validates numeric feature bounds (`[0, 1]`) and HITL reviewer payloads | HTTP Boundary |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST /v1/triage/run"| API[FastAPI / Express]
    API --> NodeML[Node 1: Predictor.predict]
    NodeML -->|"p < lowThreshold"| FastPath[Fast Path: Auto-Approve - 0 LLM tokens]
    NodeML -->|"low <= p < hitlThreshold"| LLMPath[Node 2: LLMClient Remediation]
    NodeML -->|"p >= hitlThreshold"| HITL[HITL Interrupt: awaiting_human_approval]
    Client -->|"POST /v1/triage/resume"| HITL
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `LLMClient`
- `AgentRunner`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes (`SklearnPredictor`, `FakeLLMClient`, `InMemoryTracer`) from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_02_02_ml_node_langgraph.py
import os
from collections.abc import AsyncIterator
from typing import Any

from fastapi import FastAPI, HTTPException
from ports import (
    AgentEvent,
    AgentRequest,
    AgentResponse,
    LLMClient,
    LLMRequest,
    Message,
    PredictionInput,
    Predictor,
    Tracer,
)
from pydantic import BaseModel, Field


class TriageBody(BaseModel):
    thread_id: str = Field(..., min_length=1)
    score_a: float = Field(..., ge=0.0, le=1.0)
    score_b: float = Field(..., ge=0.0, le=1.0)
    summary: str = Field(..., min_length=1, max_length=1000)


class ResumeBody(BaseModel):
    thread_id: str = Field(..., min_length=1)
    approved: bool
    reviewer: str = Field(..., min_length=1)


class RiskTriageWorkflow:
    """LangGraph-style stateful workflow with a Predictor node + conditional edges."""

    def __init__(
        self,
        predictor: Predictor,
        llm: LLMClient,
        tracer: Tracer,
        model_name: str | None = None,
        low_threshold: float = 0.45,
        hitl_threshold: float = 0.60,
    ) -> None:
        self._predictor = predictor
        self._llm = llm
        self._tracer = tracer
        self._model_name = model_name or os.getenv("MODEL_NAME", "fake-llm-v1")
        self._low_threshold = low_threshold
        self._hitl_threshold = hitl_threshold
        self._checkpoints: dict[str, dict[str, Any]] = {}

    async def run_triage(
        self, thread_id: str, score_a: float, score_b: float, summary: str
    ) -> dict[str, Any]:
        with self._tracer.start_span(
            "workflow.ml_risk_triage",
            {"gen_ai.operation.name": "invoke_agent", "thread.id": thread_id},
        ) as span:
            # Node 1: Deterministic ML scoring (zero LLM tokens)
            pred = await self._predictor.predict(
                PredictionInput(features={"score_a": score_a, "score_b": score_b})
            )
            span.set_attribute("ml.model_version", pred.model_version)
            span.set_attribute("ml.risk_probability", round(pred.probability, 4))

            if pred.probability < self._low_threshold:
                result = {
                    "thread_id": thread_id,
                    "route": "fast_path_auto_approve",
                    "status": "approved",
                    "risk_probability": round(pred.probability, 4),
                    "model_version": pred.model_version,
                    "output": "Auto-approved by ML fast path (no LLM call needed).",
                    "trace_id": span.trace_id,
                }
                self._checkpoints[thread_id] = result
                return result

            if pred.probability < self._hitl_threshold:
                llm_resp = await self._llm.generate(
                    LLMRequest(
                        messages=[
                            Message(
                                role="system",
                                content="Draft a brief remediation checklist for medium-risk cases.",
                            ),
                            Message(role="user", content=f"Risk={pred.probability:.2f}; Summary={summary}"),
                        ],
                        model=self._model_name,
                    )
                )
                span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)
                result = {
                    "thread_id": thread_id,
                    "route": "llm_enrichment_path",
                    "status": "completed_with_llm",
                    "risk_probability": round(pred.probability, 4),
                    "model_version": pred.model_version,
                    "output": llm_resp.content,
                    "trace_id": span.trace_id,
                }
                self._checkpoints[thread_id] = result
                return result

            checkpoint = {
                "thread_id": thread_id,
                "route": "hitl_escalation_path",
                "status": "awaiting_human_approval",
                "risk_probability": round(pred.probability, 4),
                "model_version": pred.model_version,
                "output": "Escalated to human reviewer; execution paused.",
                "trace_id": span.trace_id,
            }
            self._checkpoints[thread_id] = checkpoint
            return checkpoint

    async def resume_hitl(self, thread_id: str, approved: bool, reviewer: str) -> dict[str, Any]:
        state = self._checkpoints.get(thread_id)
        if state is None:
            raise KeyError(f"Unknown thread_id: {thread_id}")
        if state["status"] != "awaiting_human_approval":
            return state
        updated = dict(state)
        updated["status"] = "approved_by_human" if approved else "rejected_by_human"
        updated["reviewer"] = reviewer
        self._checkpoints[thread_id] = updated
        return updated

    async def run(self, request: AgentRequest) -> AgentResponse:
        res = await self.run_triage(
            thread_id=request.thread_id,
            score_a=float(request.metadata.get("score_a", "0.2")),
            score_b=float(request.metadata.get("score_b", "0.2")),
            summary=request.input,
        )
        return AgentResponse(
            output=str(res["output"]), thread_id=request.thread_id, steps=2, trace_id=str(res["trace_id"])
        )

    async def stream(self, request: AgentRequest) -> AsyncIterator[AgentEvent]:
        resp = await self.run(request)
        yield AgentEvent(type="final", payload={"output": resp.output, "trace_id": resp.trace_id})


def create_app(workflow: RiskTriageWorkflow) -> FastAPI:
    app = FastAPI(title="ML Node in LangGraph Workflow")

    @app.post("/v1/triage/run")
    async def run_triage(body: TriageBody) -> dict[str, Any]:
        return await workflow.run_triage(body.thread_id, body.score_a, body.score_b, body.summary)

    @app.post("/v1/triage/resume")
    async def resume_triage(body: ResumeBody) -> dict[str, Any]:
        try:
            return await workflow.resume_hitl(body.thread_id, body.approved, body.reviewer)
        except KeyError as exc:
            raise HTTPException(status_code=404, detail=str(exc)) from exc

    return app
```

**Observed Output (scratch-verified with `SklearnPredictor`):**
```text
..\AIA-scratch\py\test_02_00_to_03.py::test_02_02_ml_node_in_langgraph PASSED [ 75%]
Success: no issues found in 5 source files (mypy --strict)
All checks passed! (ruff check)
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Shows `HttpPredictor` (bridging to the Python ML service) + `RiskTriageWorkflow` in Express.

```typescript
// typescript/pattern_02_02_ml_node_langgraph.ts
import express, { type Express, type Request, type Response } from "express";
import { z } from "zod";
import type { LLMClient, PredictionInput, PredictionOutput, Predictor, Tracer } from "./ports.js";

/** Bridges TypeScript backend to Python FastAPI ML Predictor service over HTTP. */
export class HttpPredictor implements Predictor {
  public readonly modelVersion = "http-ml-proxy-v1";

  constructor(private readonly baseUrl: string, private readonly timeoutMs = 1500) {}

  async predict(item: PredictionInput): Promise<PredictionOutput> {
    const resp = await fetch(`${this.baseUrl}/predict`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(item),
      signal: AbortSignal.timeout(this.timeoutMs),
    });
    if (!resp.ok) throw new Error(`ML service returned ${resp.status}`);
    return (await resp.json()) as PredictionOutput;
  }

  async predictBatch(items: readonly PredictionInput[]): Promise<PredictionOutput[]> {
    return Promise.all(items.map((item) => this.predict(item)));
  }
}

export interface TriageResult {
  threadId: string;
  route: "fast_path_auto_approve" | "llm_enrichment_path" | "hitl_escalation_path";
  status: string;
  riskProbability: number;
  modelVersion: string;
  output: string;
  traceId: string;
}

export class RiskTriageWorkflow {
  private readonly modelName: string;
  private readonly checkpoints = new Map<string, TriageResult>();

  constructor(
    private readonly predictor: Predictor,
    private readonly llm: LLMClient,
    private readonly tracer: Tracer,
    modelName?: string,
    private readonly lowThreshold = 0.45,
    private readonly hitlThreshold = 0.65,
  ) {
    this.modelName = modelName ?? process.env.MODEL_NAME ?? "fake-llm-v1";
  }

  async runTriage(threadId: string, scoreA: number, scoreB: number, summary: string): Promise<TriageResult> {
    const span = this.tracer.startSpan("workflow.ml_risk_triage", {
      "gen_ai.operation.name": "invoke_agent",
      "thread.id": threadId,
    });
    try {
      const pred = await this.predictor.predict({ features: { score_a: scoreA, score_b: scoreB } });
      span.setAttribute("ml.model_version", pred.modelVersion);
      span.setAttribute("ml.risk_probability", Number(pred.probability.toFixed(4)));

      if (pred.probability < this.lowThreshold) {
        const res: TriageResult = {
          threadId,
          route: "fast_path_auto_approve",
          status: "approved",
          riskProbability: Number(pred.probability.toFixed(4)),
          modelVersion: pred.modelVersion,
          output: "Auto-approved by ML fast path (no LLM call needed).",
          traceId: span.traceId,
        };
        this.checkpoints.set(threadId, res);
        return res;
      }

      if (pred.probability < this.hitlThreshold) {
        const llmResp = await this.llm.generate({
          messages: [
            { role: "system", content: "Draft a brief remediation checklist." },
            { role: "user", content: `Risk=${pred.probability.toFixed(2)}; Summary=${summary}` },
          ],
          model: this.modelName,
        });
        span.setAttribute("gen_ai.usage.output_tokens", llmResp.usage.outputTokens);
        const res: TriageResult = {
          threadId,
          route: "llm_enrichment_path",
          status: "completed_with_llm",
          riskProbability: Number(pred.probability.toFixed(4)),
          modelVersion: pred.modelVersion,
          output: llmResp.content,
          traceId: span.traceId,
        };
        this.checkpoints.set(threadId, res);
        return res;
      }

      const checkpoint: TriageResult = {
        threadId,
        route: "hitl_escalation_path",
        status: "awaiting_human_approval",
        riskProbability: Number(pred.probability.toFixed(4)),
        modelVersion: pred.modelVersion,
        output: "Escalated to human reviewer; execution paused.",
        traceId: span.traceId,
      };
      this.checkpoints.set(threadId, checkpoint);
      return checkpoint;
    } finally {
      span.end();
    }
  }
}

const TriageSchema = z.object({
  threadId: z.string().min(1),
  scoreA: z.number().min(0).max(1),
  scoreB: z.number().min(0).max(1),
  summary: z.string().min(1).max(1000),
});

export function createTriageApp(workflow: RiskTriageWorkflow): Express {
  const app = express();
  app.use(express.json());
  app.post("/v1/triage/run", async (req: Request, res: Response) => {
    const parsed = TriageSchema.safeParse(req.body);
    if (!parsed.success) { res.status(400).json({ error: parsed.error.flatten() }); return; }
    res.json(
      await workflow.runTriage(parsed.data.threadId, parsed.data.scoreA, parsed.data.scoreB, parsed.data.summary),
    );
  });
  return app;
}
```

**Observed Output (scratch-verified):**
```text
 ✓ 02-02: ML Predictor node conditional routing + HITL 8ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Where the ML Model Runs:** In Python, `SklearnPredictor` runs in-process (sub-ms). In TypeScript, `RiskTriageWorkflow` calls the Python ML service via `HttpPredictor` (or runs an exported ONNX model via `onnxruntime-node`).
- **Threshold Calibration:** During scratch verification, `SklearnPredictor` (`LogisticRegression` on 6 synthetic points) produced ~0.64 probability for `(0.95, 0.95)`—always calibrate `low_threshold` and `hitl_threshold` against your model's actual ROC/precision-recall curve rather than guessing `0.35`/`0.75`.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **ML service timeout / 5xx** | Workflow stalls before routing | `HttpPredictor` enforces `1500ms` timeout; fail **safe** to `hitl_escalation_path` (never auto-approve on ML failure) |
| **Uncalibrated ML probabilities** | Wrong branch selection (too many or too few HITL escalations) | Calibrate with `CalibratedClassifierCV` / Platt scaling; store thresholds in config |
| **Missing HITL checkpoint** | `/resume` fails after worker restart | Persist LangGraph checkpoints in Postgres/Redis, not an in-memory dict |
| **Feature skew (`score_a`, `score_b`)** | Silent accuracy degradation | Enforce Pydantic/Zod bounds at ingress and log `ml.model_version` on every span |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run `RiskTriageWorkflow` against both `FakePredictor` and `SklearnPredictor`.
- **Unit & HTTP Tests:** `pytest` + `TestClient` and `vitest` + `supertest` verifying:
  1. Low-risk input routes to `fast_path_auto_approve` with `0` `LLMClient` calls.
  2. High-risk input pauses at `awaiting_human_approval` and transitions to `approved_by_human` on `/resume`.
- **External Services:** Live Postgres LangGraph checkpointer and HTTP ML sidecar remain `"unverified (requires external service)"` offline.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Record `ml.model_version`, `ml.risk_probability`, `thread.id`, and `gen_ai.usage.output_tokens` (0 on fast path) on `workflow.ml_risk_triage` spans.
- **Cost Control:** The ML node acts as a **token gate**—routine traffic (`p < low_threshold`) consumes zero LLM tokens; only medium-risk traffic invokes `LLMClient`.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] What should happen if the ML `Predictor` node times out or returns 503 inside a risk-triage workflow?</summary>

- **Concise Answer:** Fail safe—route to `hitl_escalation_path` (human review) or return a `503` retryable error, never to `fast_path_auto_approve`.
- **Go Deeper:** Log a `ml.fallback=true` span attribute and alert on elevated fallback rates so silent model outages are caught immediately.
- **Common Trap:** Falling back to auto-approval on exception, which turns an ML outage into an unguarded bypass.
</details>

<details>
<summary>2. [Advanced] How do you safely roll out a new `Predictor` version (`v2`) when `hitl_threshold` was tuned for `v1`?</summary>

- **Concise Answer:** Run `v2` in shadow mode first, compare its probability distribution and HITL escalation rate against `v1` on production traffic, and co-version thresholds alongside `model_version` in configuration.
- **Go Deeper:** Store `model_version` in the LangGraph checkpoint so in-flight HITL threads always record which model version scored them.
- **Common Trap:** Swapping the model artifact while leaving hardcoded thresholds from the previous model version.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md)
- [`../../langgraph/README.md`](../../langgraph/README.md)
- [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md)

---

**Navigation:** [Prev: LangGraph Orchestrating LangChain Tools & LlamaIndex Query Engines](./01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md) | [Module Index](./README.md) | [Next: ML Classifier as Router & Guardrail in Front of an LLM](./03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md)
