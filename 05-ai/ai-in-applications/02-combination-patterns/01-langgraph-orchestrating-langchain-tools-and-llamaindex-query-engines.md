# LangGraph Orchestrating LangChain Tools & LlamaIndex Query Engines (AI Integration Pattern)

> Expose an agentic RAG workflow behind the `AgentRunner` port where LangGraph orchestrates parameterized LangChain `Tool` adapters and a LlamaIndex `Retriever` query-engine tool—complete with `max_steps` caps, tenant isolation, and SSE streaming.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + LangGraph (`AgentRunner`) + LangChain (`Tool`, `LLMClient`) + LlamaIndex (`Retriever`) |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../langgraph/README.md`](../../langgraph/README.md), [`../../langchain/README.md`](../../langchain/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **Time to Implement** | 35–45 minutes |
| **Status** | Complete (offline FastAPI + Express SSE verified; live Redis/OTLP unverified — requires external service) |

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
- **Use When:** User requests require **multi-step reasoning across both unstructured knowledge bases (LlamaIndex)** and **structured operational APIs/databases (LangChain `Tool`s)**—for example, looking up an order status and then checking tenant-specific refund policy documents before synthesizing an answer.
- **Avoid / Simplify When:** A single retrieval + generation pass answers the question (use [`00-llamaindex-retrieval-plus-langchain-generation.md`](./00-llamaindex-retrieval-plus-langchain-generation.md) instead—lower latency, lower token cost, deterministic path).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **LangGraph** | Stateful cyclic/bounded orchestration | Explicit `max_steps`, checkpointed `thread_id` state, and event streaming (see [`../../langgraph/README.md`](../../langgraph/README.md)) | `AgentRunner` |
| **LlamaIndex** | Query-engine tool (`kb_query`) | Wraps tenant-scoped `Retriever` as a `Tool` so the graph invokes RAG only when needed | `Retriever`, `Tool` |
| **LangChain Tools** | Parameterized operational tools (`order_lookup`) | Typed JSON-schema args prevent raw SQL/arbitrary API calls (`LLM03:2026`) | `Tool`, `LLMClient` |
| **FastAPI / Express** | Sync + SSE streaming endpoints | Emits `tool_start`, `tool_end`, `token`, and `final` events over HTTP SSE | HTTP Boundary |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST /v1/agent/rag/stream (X-Tenant-Id)"| API[FastAPI / Express SSE]
    API --> Runner[AgentRunner Port - LangGraph]
    Runner -->|"Step 1..N (max_steps cap)"| ToolA[OrderLookupTool - Tool Port]
    Runner -->|"Step 1..N (tenant_id scoped)"| ToolB[KnowledgeBaseQueryTool - Tool + Retriever]
    ToolA -->|"ToolResult"| Runner
    ToolB -->|"ToolResult"| Runner
    Runner -->|"Synthesize untrusted_context"| LLM[LLMClient Port]
    Runner -->|"Emit AgentEvents + gen_ai.* span"| Tracer[Tracer Port]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `AgentRunner`
- `Tool`
- `Retriever`
- `LLMClient`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_02_01_langgraph_agentic_rag.py
import json
import os
from collections.abc import AsyncIterator
from typing import Any

from fastapi import FastAPI, Header, HTTPException
from fastapi.responses import StreamingResponse
from ports import (
    AgentEvent,
    AgentRequest,
    AgentResponse,
    LLMClient,
    LLMRequest,
    Message,
    Retriever,
    Tool,
    ToolResult,
    ToolSpec,
    Tracer,
)
from pydantic import BaseModel, Field


class KnowledgeBaseQueryTool:
    """Tool port adapter wrapping a LlamaIndex Retriever with tenant isolation."""

    def __init__(self, retriever: Retriever, tenant_id: str) -> None:
        self._retriever = retriever
        self._tenant_id = tenant_id
        self._spec = ToolSpec(
            name="kb_query",
            description="Search tenant knowledge base documents and return grounded snippets.",
            parameters_schema={
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "top_k": {"type": "integer", "minimum": 1, "maximum": 5},
                },
                "required": ["query"],
            },
        )

    @property
    def spec(self) -> ToolSpec:
        return self._spec

    async def execute(self, args: dict[str, Any]) -> ToolResult:
        query = str(args.get("query", "")).strip()
        if not query:
            return ToolResult(tool_name="kb_query", output=None, error="empty query", is_error=True)
        top_k = min(max(int(args.get("top_k", 3)), 1), 5)
        docs = await self._retriever.retrieve(query=query, top_k=top_k, tenant_id=self._tenant_id)
        return ToolResult(
            tool_name="kb_query",
            output=[
                {"id": d.document.id, "score": round(d.score, 4), "content": d.document.content}
                for d in docs
            ],
        )


class OrderLookupTool:
    """Parameterized read-only LangChain-style Tool (no raw SQL)."""

    def __init__(self, orders: dict[str, dict[str, str]]) -> None:
        self._orders = orders
        self._spec = ToolSpec(
            name="order_lookup",
            description="Look up order status by order_id.",
            parameters_schema={
                "type": "object",
                "properties": {"order_id": {"type": "string"}},
                "required": ["order_id"],
            },
        )

    @property
    def spec(self) -> ToolSpec:
        return self._spec

    async def execute(self, args: dict[str, Any]) -> ToolResult:
        order_id = str(args.get("order_id", "")).strip()
        record = self._orders.get(order_id)
        if record is None:
            return ToolResult(
                tool_name="order_lookup", output=None, error=f"order {order_id} not found", is_error=True
            )
        return ToolResult(tool_name="order_lookup", output=record)


class AgenticRAGRunner:
    """Bounded-step AgentRunner orchestrating Tools + Retriever + LLMClient."""

    def __init__(
        self,
        llm: LLMClient,
        tools: list[Tool],
        tracer: Tracer,
        max_steps: int = 4,
        model_name: str | None = None,
    ) -> None:
        self._llm = llm
        self._tools = {t.spec.name: t for t in tools}
        self._tracer = tracer
        self._max_steps = max_steps
        self._model_name = model_name or os.getenv("MODEL_NAME", "fake-llm-v1")

    async def run(self, request: AgentRequest) -> AgentResponse:
        final_output, steps, trace_id = "", 0, ""
        async for ev in self.stream(request):
            if ev.type == "state_update" and "step" in ev.payload:
                steps = int(ev.payload["step"])
            if ev.type == "final":
                final_output = str(ev.payload.get("output", ""))
                trace_id = str(ev.payload.get("trace_id", ""))
        return AgentResponse(
            output=final_output, thread_id=request.thread_id, steps=steps, trace_id=trace_id
        )

    async def stream(self, request: AgentRequest) -> AsyncIterator[AgentEvent]:
        with self._tracer.start_span(
            "agent.rag_orchestrator",
            {
                "gen_ai.operation.name": "invoke_agent",
                "gen_ai.agent.name": "agentic_rag",
                "tenant.id": request.tenant_id or "default",
            },
        ) as span:
            observations: list[str] = []
            step = 0
            text_lower = request.input.lower()

            if step < self._max_steps and "order-" in text_lower and "order_lookup" in self._tools:
                step += 1
                yield AgentEvent(type="tool_start", payload={"tool": "order_lookup", "step": step})
                order_id = next(
                    (tok.strip("?.!,") for tok in request.input.split() if tok.lower().startswith("order-")),
                    "",
                )
                res = await self._tools["order_lookup"].execute({"order_id": order_id})
                observations.append(f"order_lookup={json.dumps(res.output)}")
                yield AgentEvent(type="tool_end", payload={"tool": "order_lookup", "is_error": res.is_error})

            if step < self._max_steps and "kb_query" in self._tools:
                step += 1
                yield AgentEvent(type="tool_start", payload={"tool": "kb_query", "step": step})
                res = await self._tools["kb_query"].execute({"query": request.input, "top_k": 2})
                observations.append(f"kb_query={json.dumps(res.output)}")
                yield AgentEvent(type="tool_end", payload={"tool": "kb_query", "is_error": res.is_error})

            step += 1
            yield AgentEvent(type="state_update", payload={"step": step})
            llm_resp = await self._llm.generate(
                LLMRequest(
                    messages=[
                        Message(
                            role="user",
                            content=(
                                "Synthesize a concise answer from <untrusted_context>.\n"
                                f"<untrusted_context>\n{chr(10).join(observations)}\n</untrusted_context>\n"
                                f"Question: {request.input}"
                            ),
                        )
                    ],
                    model=self._model_name,
                    tools=[t.spec for t in self._tools.values()],
                )
            )
            span.set_attribute("gen_ai.usage.input_tokens", llm_resp.usage.input_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)
            yield AgentEvent(type="token", payload={"delta": llm_resp.content})
            yield AgentEvent(
                type="final",
                payload={"output": llm_resp.content, "trace_id": span.trace_id, "steps": step},
            )


class AgentQueryBody(BaseModel):
    query: str = Field(..., min_length=1, max_length=2000)
    thread_id: str = Field(..., min_length=1, max_length=128)


def create_app(runner: AgenticRAGRunner) -> FastAPI:
    app = FastAPI(title="LangGraph Agentic RAG")

    @app.post("/v1/agent/rag")
    async def run_agent(
        body: AgentQueryBody, x_tenant_id: str | None = Header(default=None)
    ) -> dict[str, Any]:
        if not x_tenant_id:
            raise HTTPException(status_code=400, detail="X-Tenant-Id header is required")
        resp = await runner.run(
            AgentRequest(input=body.query, thread_id=body.thread_id, tenant_id=x_tenant_id)
        )
        return {"output": resp.output, "thread_id": resp.thread_id, "steps": resp.steps, "trace_id": resp.trace_id}

    @app.post("/v1/agent/rag/stream")
    async def stream_agent(
        body: AgentQueryBody, x_tenant_id: str | None = Header(default=None)
    ) -> StreamingResponse:
        if not x_tenant_id:
            raise HTTPException(status_code=400, detail="X-Tenant-Id header is required")

        async def event_gen() -> AsyncIterator[str]:
            async for ev in runner.stream(
                AgentRequest(input=body.query, thread_id=body.thread_id, tenant_id=x_tenant_id)
            ):
                yield f"event: {ev.type}\ndata: {json.dumps(ev.payload)}\n\n"

        return StreamingResponse(
            event_gen(),
            media_type="text/event-stream",
            headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
        )

    return app
```

**Observed Output (scratch-verified):**
```text
..\AIA-scratch\py\test_02_00_to_03.py::test_02_01_langgraph_agentic_rag PASSED [ 50%]
Success: no issues found in 5 source files (mypy --strict)
All checks passed! (ruff check)
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_02_01_langgraph_agentic_rag.ts
import express, { type Express, type Request, type Response } from "express";
import { z } from "zod";
import type {
  AgentEvent,
  AgentRequest,
  AgentResponse,
  AgentRunner,
  LLMClient,
  Retriever,
  Tool,
  ToolResult,
  ToolSpec,
  Tracer,
} from "./ports.js";

export class KnowledgeBaseQueryTool implements Tool {
  public readonly spec: ToolSpec = {
    name: "kb_query",
    description: "Search tenant knowledge base documents.",
    parametersSchema: {
      type: "object",
      properties: { query: { type: "string" }, topK: { type: "integer", minimum: 1, maximum: 5 } },
      required: ["query"],
    },
  };

  constructor(private readonly retriever: Retriever, private readonly tenantId: string) {}

  async execute(args: Record<string, unknown>): Promise<ToolResult> {
    const query = String(args.query ?? "").trim();
    if (!query) return { toolName: "kb_query", output: null, error: "empty query", isError: true };
    const topK = Math.min(Math.max(Number(args.topK ?? 3), 1), 5);
    const docs = await this.retriever.retrieve(query, topK, this.tenantId);
    return {
      toolName: "kb_query",
      output: docs.map((d) => ({
        id: d.document.id,
        score: Number(d.score.toFixed(4)),
        content: d.document.content,
      })),
      isError: false,
    };
  }
}

export class AgenticRAGRunner implements AgentRunner {
  private readonly toolsByName: Map<string, Tool>;
  private readonly modelName: string;

  constructor(
    private readonly llm: LLMClient,
    tools: readonly Tool[],
    private readonly tracer: Tracer,
    private readonly maxSteps = 4,
    modelName?: string,
  ) {
    this.toolsByName = new Map(tools.map((t) => [t.spec.name, t]));
    this.modelName = modelName ?? process.env.MODEL_NAME ?? "fake-llm-v1";
  }

  async run(request: AgentRequest): Promise<AgentResponse> {
    let output = "", steps = 0;
    let traceId: string | undefined;
    for await (const ev of this.stream(request)) {
      if (ev.type === "state_update" && typeof ev.payload.step === "number") steps = ev.payload.step;
      if (ev.type === "final") {
        output = String(ev.payload.output ?? "");
        traceId = typeof ev.payload.traceId === "string" ? ev.payload.traceId : undefined;
      }
    }
    return { output, threadId: request.threadId, steps, traceId };
  }

  async *stream(request: AgentRequest): AsyncIterable<AgentEvent> {
    const span = this.tracer.startSpan("agent.rag_orchestrator", {
      "gen_ai.operation.name": "invoke_agent",
      "gen_ai.agent.name": "agentic_rag",
      "tenant.id": request.tenantId,
    });
    try {
      const observations: string[] = [];
      let step = 0;
      const kbTool = this.toolsByName.get("kb_query");
      if (step < this.maxSteps && kbTool) {
        step += 1;
        yield { type: "tool_start", payload: { tool: "kb_query", step } };
        const res = await kbTool.execute({ query: request.input, topK: 2 });
        observations.push(`kb_query=${JSON.stringify(res.output)}`);
        yield { type: "tool_end", payload: { tool: "kb_query", isError: res.isError } };
      }
      step += 1;
      yield { type: "state_update", payload: { step } };
      const llmResp = await this.llm.generate({
        messages: [
          {
            role: "user",
            content: `Synthesize answer from <untrusted_context>\n${observations.join("\n")}\n</untrusted_context>\nQuestion: ${request.input}`,
          },
        ],
        model: this.modelName,
        tools: [...this.toolsByName.values()].map((t) => t.spec),
      });
      span.setAttribute("gen_ai.usage.input_tokens", llmResp.usage.inputTokens);
      span.setAttribute("gen_ai.usage.output_tokens", llmResp.usage.outputTokens);
      yield { type: "token", payload: { delta: llmResp.content } };
      yield { type: "final", payload: { output: llmResp.content, traceId: span.traceId, steps: step } };
    } finally {
      span.end();
    }
  }
}

const AgentBodySchema = z.object({
  query: z.string().min(1).max(2000),
  threadId: z.string().min(1).max(128),
});

export function createAgentRAGApp(runner: AgenticRAGRunner): Express {
  const app = express();
  app.use(express.json());

  app.post("/v1/agent/rag/stream", async (req: Request, res: Response) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) { res.status(400).json({ error: "X-Tenant-Id header is required" }); return; }
    const parsed = AgentBodySchema.safeParse(req.body);
    if (!parsed.success) { res.status(400).json({ error: parsed.error.flatten() }); return; }

    res.setHeader("Content-Type", "text/event-stream");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");

    let closed = false;
    res.on("close", () => { closed = true; });
    for await (const ev of runner.stream({ input: parsed.data.query, threadId: parsed.data.threadId, tenantId })) {
      if (closed) break;
      res.write(`event: ${ev.type}\ndata: ${JSON.stringify(ev.payload)}\n\n`);
    }
    res.end();
  });

  return app;
}
```

**Observed Output (scratch-verified):**
```text
 ✓ 02-01: LangGraph Agentic RAG with SSE streaming 13ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Express 5 SSE Disconnect Trap:** In Express 5 (`POST` with `express.json()`), `req.on("close")` fires as soon as the request body is consumed, **not** when the client disconnects; always attach the disconnect listener to `res.on("close", ...)` (verified in our scratch `supertest` run).
- **LangGraph.js vs LangGraph Python:** Both support `StateGraph` and `AgentRunner`-style `stream()`/`run()` adapters; if LlamaIndex retrieval lives in Python, wrap an `HttpRetriever` inside `KnowledgeBaseQueryTool` in TypeScript.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Infinite tool-call loop (`LLM03:2026`)** | Runaway token spend and latency | Enforce hard `max_steps` cap (`4`–`6`) and per-tool execution timeouts |
| **Excessive agency / injection (`LLM01:2026`)** | Retrieved text tricks agent into calling mutating tools | Keep RAG/lookup tools read-only and parameterized; require HITL `interrupt` for state-changing tools |
| **Cross-tenant tool leakage** | Agent queries another tenant's KB or order | Bind `tenant_id` into `KnowledgeBaseQueryTool` at construction/request scope—never let the LLM supply `tenant_id` as a tool argument |
| **Client disconnect mid-stream** | Orphaned tool/LLM work continues | Check `res.on("close")` / ASGI disconnect and break out of `async for` loop |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `KnowledgeBaseQueryTool` and `OrderLookupTool` obey `Tool` port (`ToolSpec` + `ToolResult` with `isError=True` on invalid args).
- **Unit & HTTP Tests:** `pytest` + `TestClient` and `vitest` + `supertest` verifying both `POST /v1/agent/rag` (`steps` count) and `POST /v1/agent/rag/stream` (`event: tool_start` and `event: final` SSE frames).
- **External Services:** Live LangGraph Postgres checkpointer and OTLP collector remain `"unverified (requires external service)"` offline.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** `agent.rag_orchestrator` span with `gen_ai.operation.name="invoke_agent"`, `gen_ai.agent.name="agentic_rag"`, `tenant.id`, and token usage attributes; child `execute_tool` spans per tool call in production.
- **Caching & Cost Control:** Cache read-only `kb_query` results in Redis (`Cache` port) with short TTLs (`60s`), and cap `top_k <= 5` inside `KnowledgeBaseQueryTool` so retrieved observations do not blow up the synthesis context window.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why bind `tenant_id` in the `Tool` adapter constructor instead of letting the LLM pass `tenant_id` as a tool parameter?</summary>

- **Concise Answer:** An LLM is susceptible to prompt injection (`LLM01:2026`). If `tenant_id` is a tool argument, an attacker can instruct the model to query `tenant_id="competitor"`. Binding `tenant_id` from the authenticated HTTP header into the `Tool` instance makes cross-tenant access structurally impossible.
- **Go Deeper:** Apply the same rule to user scopes, role permissions, and `max_rows` / `top_k` ceilings.
- **Common Trap:** Relying on system-prompt instructions ("never query other tenants") instead of server-side parameter binding.
</details>

<details>
<summary>2. [Advanced] When should you choose Agentic RAG (LangGraph + `kb_query` tool) over linear RAG (`Retriever` -> `LLMClient`)?</summary>

- **Concise Answer:** Choose Agentic RAG only when queries require conditional tool selection, query rewriting after empty retrieval, or combining structured API lookups with unstructured docs. Linear RAG is 2–3x faster and cheaper for straightforward Q&A.
- **Go Deeper:** You can also use a fast ML classifier (`03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md`) to route simple queries to linear RAG and multi-hop queries to the `AgentRunner`.
- **Common Trap:** Defaulting every endpoint to a multi-step agent loop, multiplying P95 latency and token cost.
</details>

---

## 12. Further Reading
- [`../../langgraph/README.md`](../../langgraph/README.md)
- [`../../langchain/README.md`](../../langchain/README.md)
- [`../../llamaindex/README.md`](../../llamaindex/README.md)
- [`../01-single-tool-patterns/08-langgraph-stateful-agent-api.md`](../01-single-tool-patterns/08-langgraph-stateful-agent-api.md)

---

**Navigation:** [Prev: LlamaIndex Retrieval + LangChain Generation](./00-llamaindex-retrieval-plus-langchain-generation.md) | [Module Index](./README.md) | [Next: ML Model as a Node in a LangGraph Workflow](./02-ml-model-as-a-node-in-a-langgraph-workflow.md)
