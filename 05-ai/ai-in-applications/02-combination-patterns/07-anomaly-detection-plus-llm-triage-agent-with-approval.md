# Anomaly Detection + LLM Triage Agent with Approval (AI Integration Pattern)

> Gate an expensive, stateful triage agent behind a fast anomaly `Predictor`: normal events return immediately with zero LLM cost, while anomalies invoke `TriageAgentRunner` to gather read-only context (`fetch_recent_logs`) and pause at `interrupt()` for human approval (`POST /v1/triage/{thread_id}/resume`) before executing any state-changing remediation (`isolate_host`).

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + `ml_toolkit` / scikit-learn (`IsolationForest`) + LangGraph (`interrupt`, `Command`) + Redis/Postgres |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../01-single-tool-patterns/08-langgraph-stateful-agent-api.md`](../01-single-tool-patterns/08-langgraph-stateful-agent-api.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Implement** | 40–50 minutes |
| **Status** | Complete (FastAPI `TestClient` + Express/Vitest + `tsc --noEmit` verified offline; live Postgres checkpointer/OTLP marked unverified) |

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
- **Use When:** High-volume telemetry/events must be screened cheaply for anomalies, and confirmed anomalies require multi-step context gathering (logs, recent deploys) plus human-in-the-loop (HITL) sign-off before executing destructive or state-changing remediation (`LLM03:2026` Excessive Agency mitigation).
- **Avoid / Simplify When:**
  - Remediation is read-only (e.g., posting a Slack alert)—you do not need `interrupt()` / resume checkpointing.
  - Every event requires LLM analysis regardless of score—skip the anomaly `Predictor` gate.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Anomaly `Predictor`** | Fast event gatekeeper | Filters out 95%+ normal events at sub-10 ms cost before any LLM call | `Predictor` |
| **Read-Only `Tool` (`fetch_recent_logs`)** | Gathers incident context | Safe, side-effect-free inspection before proposing action | `Tool` |
| **LangGraph (`interrupt` / `Command`)** | Stateful triage + HITL pause/resume | Persists checkpoint across operator approval latency (see [`../../langgraph/README.md`](../../langgraph/README.md)) | `TriageAgentRunner` |
| **Remediation `Tool` (`isolate_host`)** | State-changing action | Executed **only** after `approved=true` and `tenant_id` check | `Tool` |
| **OpenTelemetry** | Correlates `anomaly.detected` with `thread.id` & `hitl.approved` | Full audit trail from ML alert to human decision | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
sequenceDiagram
    participant Event as Telemetry / Client
    participant API as FastAPI / Express
    participant ML as Anomaly Predictor
    participant Agent as TriageAgentRunner (LangGraph)
    participant Operator as Human Operator

    Event->>API: POST /v1/events {thread_id, host, features} + X-Tenant-Id
    API->>ML: predict(features)
    alt Normal Event (p < threshold)
        ML-->>API: normal
        API-->>Event: 200 {status: "normal"} (0 LLM calls)
    else Anomaly Detected
        ML-->>API: anomaly
        API->>Agent: start_triage(AgentRequest)
        Agent->>Agent: ReadOnlyLogsTool.execute(host)
        Agent->>Agent: LLMClient.generate() -> summary
        Agent-->>API: interrupt() {proposed_action: "isolate_host"}
        API-->>Event: 200 {status: "interrupted", interrupt}
        Operator->>API: POST /v1/triage/{thread_id}/resume {approved: true} + X-Tenant-Id
        API->>Agent: resume_triage(thread_id, tenant_id, approved=true)
        Agent->>Agent: Verify tenant_id -> IsolateHostTool.execute(host)
        Agent-->>API: status="completed"
        API-->>Operator: 200 {status: "completed", output}
    end
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`model_version`, `predict`)
- `AgentRunner` (extended via `TriageAgentRunner` for `start_triage` / `resume_triage`)
- `LLMClient` (`generate`)
- `Tool` (`spec`, `execute`)
- `Tracer` (`start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_02_07_anomaly_triage_hitl.py
from dataclasses import dataclass
from typing import Any, Literal, Protocol

from ports import AgentRequest, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Scalar, Tool, Tracer


@dataclass(frozen=True, slots=True)
class TriageInterrupt:
    interrupt_id: str
    proposed_action: str
    action_args: dict[str, Any]
    triage_summary: str


@dataclass(frozen=True, slots=True)
class TriageRunState:
    thread_id: str
    tenant_id: str
    status: Literal["completed", "interrupted", "rejected"]
    output: str | None = None
    interrupt: TriageInterrupt | None = None


class TriageAgentRunner(Protocol):
    async def start_triage(self, request: AgentRequest) -> TriageRunState: ...
    async def resume_triage(self, thread_id: str, tenant_id: str, approved: bool, reason: str = "") -> TriageRunState: ...


class InMemoryTriageAgentRunner:
    """Simulates LangGraph StateGraph + interrupt() / Command(resume=...) for triage."""

    def __init__(self, llm: LLMClient, context_tool: Tool, remediation_tool: Tool, tracer: Tracer) -> None:
        self._llm = llm
        self._context_tool = context_tool
        self._remediation_tool = remediation_tool
        self._tracer = tracer
        self._checkpoints: dict[str, dict[str, Any]] = {}

    async def start_triage(self, request: AgentRequest) -> TriageRunState:
        with self._tracer.start_span("triage_agent.start", {"gen_ai.agent.name": "anomaly_triage", "thread.id": request.thread_id}) as span:
            host = str(request.metadata.get("host", "node-unknown"))
            logs = await self._context_tool.execute({"host": host})
            resp = await self._llm.generate(
                LLMRequest(
                    messages=[
                        Message(role="system", content="Summarize the anomaly and propose whether to isolate the host."),
                        Message(role="user", content=f"Alert: {request.input}\nLogs: {logs.output}"),
                    ],
                    temperature=0.0,
                )
            )
            span.set_attribute("gen_ai.usage.output_tokens", resp.usage.output_tokens)
            interrupt = TriageInterrupt(
                interrupt_id=f"int-{request.thread_id}",
                proposed_action=self._remediation_tool.spec.name,
                action_args={"host": host},
                triage_summary=resp.content,
            )
            self._checkpoints[request.thread_id] = {"tenant_id": request.tenant_id, "interrupt": interrupt, "resolved": False}
            return TriageRunState(thread_id=request.thread_id, tenant_id=request.tenant_id, status="interrupted", interrupt=interrupt)

    async def resume_triage(self, thread_id: str, tenant_id: str, approved: bool, reason: str = "") -> TriageRunState:
        ckpt = self._checkpoints.get(thread_id)
        if ckpt is None:
            raise KeyError(f"Unknown thread_id: {thread_id}")
        if ckpt["tenant_id"] != tenant_id:
            raise PermissionError("Tenant mismatch for thread_id")
        if ckpt["resolved"]:
            raise ValueError("Thread already resolved")

        ckpt["resolved"] = True
        interrupt: TriageInterrupt = ckpt["interrupt"]
        with self._tracer.start_span("triage_agent.resume", {"thread.id": thread_id, "hitl.approved": approved}):
            if not approved:
                return TriageRunState(thread_id=thread_id, tenant_id=tenant_id, status="rejected", output=f"Remediation rejected: {reason or 'no reason given'}")
            tool_res = await self._remediation_tool.execute(interrupt.action_args)
            return TriageRunState(thread_id=thread_id, tenant_id=tenant_id, status="completed", output=f"Executed {interrupt.proposed_action}: {tool_res.output}")


class AnomalyTriageService:
    """Gatekeeper: Anomaly Predictor -> (if anomaly) TriageAgentRunner -> HITL approval."""

    def __init__(self, detector: Predictor, runner: TriageAgentRunner, tracer: Tracer, anomaly_threshold: float = 0.7) -> None:
        self._detector = detector
        self._runner = runner
        self._tracer = tracer
        self._threshold = anomaly_threshold

    async def evaluate_event(self, thread_id: str, host: str, features: dict[str, Scalar], tenant_id: str) -> dict[str, Any]:
        with self._tracer.start_span("anomaly_triage.evaluate", {"tenant.id": tenant_id, "ml.model_version": self._detector.model_version}) as span:
            pred = await self._detector.predict(PredictionInput(features=features, tenant_id=tenant_id))
            is_anomaly = pred.label == "positive" or pred.probability >= self._threshold
            span.set_attribute("anomaly.detected", is_anomaly)
            if not is_anomaly:
                return {"status": "normal", "probability": round(pred.probability, 4), "model_version": pred.model_version, "triage": None}

            state = await self._runner.start_triage(
                AgentRequest(input=f"Anomaly detected on {host} (p={pred.probability:.4f})", thread_id=thread_id, tenant_id=tenant_id, metadata={"host": host})
            )
            return {
                "status": state.status,
                "probability": round(pred.probability, 4),
                "model_version": pred.model_version,
                "thread_id": state.thread_id,
                "interrupt": {
                    "interrupt_id": state.interrupt.interrupt_id,
                    "proposed_action": state.interrupt.proposed_action,
                    "action_args": state.interrupt.action_args,
                    "triage_summary": state.interrupt.triage_summary,
                } if state.interrupt else None,
            }
```

**Observed Output (scratch-verified with FastAPI `TestClient`):**
```text
test_02_07_anomaly_triage_hitl.py::test_normal_event_skips_llm_and_agent PASSED [ 80%]
test_02_07_anomaly_triage_hitl.py::test_anomaly_interrupts_then_approves_and_enforces_tenant PASSED [ 90%]
test_02_07_anomaly_triage_hitl.py::test_anomaly_rejection_skips_remediation PASSED [100%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_02_07_anomaly_triage_hitl.ts
import type { AgentRequest, LLMClient, Predictor, Scalar, Tool, Tracer } from "./ports";

interface TriageInterrupt {
  interruptId: string;
  proposedAction: string;
  actionArgs: Record<string, unknown>;
  triageSummary: string;
}

interface TriageRunState {
  threadId: string;
  tenantId: string;
  status: "completed" | "interrupted" | "rejected";
  output?: string;
  interrupt?: TriageInterrupt;
}

export class InMemoryTriageAgentRunner {
  private readonly checkpoints = new Map<string, { tenantId: string; interrupt: TriageInterrupt; resolved: boolean }>();

  constructor(
    private readonly llm: LLMClient,
    private readonly contextTool: Tool,
    private readonly remediationTool: Tool,
    private readonly tracer: Tracer,
  ) {}

  async startTriage(req: AgentRequest): Promise<TriageRunState> {
    const span = this.tracer.startSpan("triage_agent.start", { "gen_ai.agent.name": "anomaly_triage", "thread.id": req.threadId });
    try {
      const host = String(req.metadata?.host ?? "node-unknown");
      const logs = await this.contextTool.execute({ host });
      const resp = await this.llm.generate({
        messages: [
          { role: "system", content: "Summarize anomaly and propose remediation." },
          { role: "user", content: `Alert: ${req.input}\nLogs: ${JSON.stringify(logs.output)}` },
        ],
        temperature: 0,
      });
      const interrupt: TriageInterrupt = {
        interruptId: `int-${req.threadId}`,
        proposedAction: this.remediationTool.spec.name,
        actionArgs: { host },
        triageSummary: resp.content,
      };
      this.checkpoints.set(req.threadId, { tenantId: req.tenantId, interrupt, resolved: false });
      return { threadId: req.threadId, tenantId: req.tenantId, status: "interrupted", interrupt };
    } finally {
      span.end();
    }
  }

  async resumeTriage(threadId: string, tenantId: string, approved: boolean, reason = ""): Promise<TriageRunState> {
    const ckpt = this.checkpoints.get(threadId);
    if (!ckpt) throw new Error("NOT_FOUND");
    if (ckpt.tenantId !== tenantId) throw new Error("FORBIDDEN");
    if (ckpt.resolved) throw new Error("CONFLICT");
    ckpt.resolved = true;
    if (!approved) {
      return { threadId, tenantId, status: "rejected", output: `Remediation rejected: ${reason || "no reason given"}` };
    }
    const res = await this.remediationTool.execute(ckpt.interrupt.actionArgs);
    return { threadId, tenantId, status: "completed", output: `Executed ${ckpt.interrupt.proposedAction}: ${JSON.stringify(res.output)}` };
  }
}

export class AnomalyTriageService {
  constructor(
    private readonly detector: Predictor,
    private readonly runner: InMemoryTriageAgentRunner,
    private readonly tracer: Tracer,
    private readonly threshold = 0.7,
  ) {}

  async evaluateEvent(threadId: string, host: string, features: Record<string, Scalar>, tenantId: string): Promise<Record<string, unknown>> {
    const span = this.tracer.startSpan("anomaly_triage.evaluate", { "tenant.id": tenantId, "ml.model_version": this.detector.modelVersion });
    try {
      const pred = await this.detector.predict({ features, tenantId });
      const isAnomaly = pred.label === "positive" || pred.probability >= this.threshold;
      span.setAttribute("anomaly.detected", isAnomaly);
      if (!isAnomaly) {
        return { status: "normal", probability: Number(pred.probability.toFixed(4)), modelVersion: pred.modelVersion, triage: null };
      }
      const state = await this.runner.startTriage({
        input: `Anomaly detected on ${host} (p=${pred.probability.toFixed(4)})`,
        threadId,
        tenantId,
        metadata: { host },
      });
      return { status: state.status, probability: Number(pred.probability.toFixed(4)), modelVersion: pred.modelVersion, threadId: state.threadId, interrupt: state.interrupt };
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified with Vitest + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_02_07_anomaly_triage_hitl.test.ts (1 test) 93ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Checkpointer Persistence:** In production, `InMemoryTriageAgentRunner` is backed by LangGraph's `PostgresSaver` / `AsyncPostgresSaver` (Python) or `@langchain/langgraph-checkpoint-postgres` (TypeScript) so pending `interrupt()` states survive pod restarts.
- **ML Gatekeeper:** Python runs `IsolationForest` in-process; TypeScript calls the Python anomaly `Predictor` over HTTP (`HttpPredictor`) before invoking the LangGraph.js triage runner.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Agent executes `isolate_host` without approval (`LLM03:2026`) | Production outage on false positive | Hard-split read-only tools from remediation tools; `interrupt()` before remediation |
| Cross-tenant resume attack on `thread_id` | Tenant B approves/rejects Tenant A's host | Enforce `ckpt["tenant_id"] == x_tenant_id` (`403 Forbidden`) |
| Duplicate resume click by operator | Double remediation execution | Mark checkpoint `resolved = True` and return `409 Conflict` on replay |
| Prompt injection inside fetched logs (`LLM01:2026`) | Agent proposes wrong `host` argument | Bind `action_args` (`host`) from the trusted alert metadata, not LLM free-text |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `Predictor` gatekeeps normal events (`len(llm.calls) == 0`) and `TriageAgentRunner` never calls `remediation_tool` before `resume_triage(..., approved=True)`.
- **Unit & HTTP Tests:**
  - Normal event -> `status: "normal"`, zero LLM calls, zero remediations.
  - Anomaly event -> `status: "interrupted"`, wrong `X-Tenant-Id` -> `403`, valid `approved: true` -> `status: "completed"` and `isolate_host` executed once; `approved: false` -> `status: "rejected"`.
- **Live External Dependencies:** Live Postgres checkpointer and OTLP exporter are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit `anomaly.detected` on `anomaly_triage.evaluate`, `gen_ai.agent.name` on `triage_agent.start`, and `hitl.approved` on `triage_agent.resume`.
- **Cost Control:** The ML `Predictor` gatekeeper ensures 95%+ of normal telemetry events never touch an LLM (*indicative only*).
- **Caching:** Do **not** cache `start_triage` / `resume_triage` state transitions; use a durable checkpointer instead.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why place an ML anomaly detector in front of the triage agent instead of letting the agent inspect every event?</summary>

- **Concise Answer:** Telemetry streams are high-volume and mostly normal; an ML `Predictor` filters out normal events in < 10 ms at negligible cost, invoking the multi-step LLM agent only on true anomalies.
- **Go Deeper:** You can tune `anomaly_threshold` dynamically to trade off false-positive triage cost against recall without changing agent prompts.
- **Common Trap:** Calling the LLM on every metric tick, causing rate-limit exhaustion during traffic spikes.
</details>

<details>
<summary>2. [Advanced] How do you prevent prompt injection in `fetch_recent_logs` from hijacking `isolate_host` arguments?</summary>

- **Concise Answer:** Never let the LLM's free-text summary supply the target `host` for `isolate_host`; bind `action_args={"host": host}` directly from the authenticated alert payload and validate against an allowlist.
- **Go Deeper:** Combine argument binding with `interrupt()` human approval and `tenant_id` ownership verification on `POST /v1/triage/{thread_id}/resume`.
- **Common Trap:** Passing `resp.content` tool-call arguments straight from untrusted log strings into a cluster-drain API.
</details>

---

## 12. Further Reading
- [`../../langgraph/README.md`](../../langgraph/README.md) — `StateGraph`, `interrupt()`, and `Command(resume=...)`
- [`../01-single-tool-patterns/08-langgraph-stateful-agent-api.md`](../01-single-tool-patterns/08-langgraph-stateful-agent-api.md) — Stateful HITL Run & Resume API

---

**Navigation:** [Prev: Explaining ML Predictions with an LLM](./06-explaining-ml-predictions-with-an-llm.md) | [Module Index](./README.md) | [Next: Forecasting + LLM Report Generation](./08-forecasting-plus-llm-report-generation.md)
