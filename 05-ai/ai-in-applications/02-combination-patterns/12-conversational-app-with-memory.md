# Conversational App with Memory (AI Integration Pattern)

> Combine a LangGraph checkpointer (`thread_id`), a LlamaIndex knowledge `Retriever`, LangChain `Tool`s, and a Redis session `Cache` behind FastAPI and Express endpoints with strict tenant-thread isolation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + LangGraph (Checkpointer) + LlamaIndex (`Retriever`) + LangChain (`Tool`) + Redis (`Cache`) |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`01-single-tool-patterns/08-langgraph-stateful-agent-api.md`](../01-single-tool-patterns/08-langgraph-stateful-agent-api.md), [`../../langgraph/README.md`](../../langgraph/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md), [`../../langchain/README.md`](../../langchain/README.md) |
| **Time to Implement** | 35–50 minutes |
| **Status** | Complete (offline HTTP + fake checkpointer/cache verified; live Redis/Postgres checkpointer/OTLP unverified — requires external service) |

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
- **Use When:** Users hold multi-turn conversations that require durable conversation state (`thread_id`), fresh tenant-scoped knowledge lookup (`Retriever`), deterministic action execution (`Tool`), and fast hot-session metadata/summaries in Redis (`Cache`).
- **Avoid / Simplify When:** The interaction is single-turn Q&A with no multi-turn state or tool calls — use a stateless `Retriever` + `LLMClient` service instead.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **LangGraph Checkpointer** | Durable multi-turn thread state keyed by `thread_id` | First-class graph state persistence and resume semantics (see [`../../langgraph/README.md`](../../langgraph/README.md)) | Internal to `AgentRunner` / service |
| **LlamaIndex** | Tenant-scoped knowledge retrieval | Clean `Retriever` abstraction over chunking, metadata filtering, and hybrid search (see [`../../llamaindex/README.md`](../../llamaindex/README.md)) | `Retriever` |
| **LangChain** | Parameterized, schema-validated tool execution | Standardized `Tool` / `ToolSpec` contract with deterministic argument validation (see [`../../langchain/README.md`](../../langchain/README.md)) | `Tool` |
| **Redis** | Hot session summary & turn-counter cache | Sub-ms TTL-bounded reads (`session:{tenant_id}:{thread_id}`) without hitting Postgres on every turn | `Cache` |
| **FastAPI / Express** | HTTP boundary (`POST /chat/{thread_id}`, `GET /chat/{thread_id}/history`) | Enforces `X-Tenant-Id` ownership before loading thread checkpoints | HTTP Boundary |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST /chat/{thread_id} + X-Tenant-Id"| API[FastAPI / Express]
    API --> Service[ConversationalAgentService]
    Service -->|"Verify tenant_id"| Ckpt[(LangGraph Checkpointer)]
    Service -->|"GET/SET session:{tenant}:{thread}"| Redis[(Redis Cache)]
    Service -->|"retrieve(tenant_id)"| Ret[LlamaIndex Retriever]
    Service -->|"execute(tenant_id, args)"| Tool[LangChain Tool]
    Service -->|"generate(messages)"| LLM[LLMClient]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `AgentRequest`, `AgentResponse` (via `ConversationalAgentService` / `AgentRunner`)
- `LLMClient`
- `Retriever`
- `Tool`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_12_conversational_memory.py
import json
from dataclasses import dataclass
from typing import Any

from fastapi import FastAPI, Header, HTTPException, status
from pydantic import BaseModel, Field

from ports import AgentRequest, AgentResponse, Cache, LLMClient, LLMRequest, Message, Retriever, Tool, Tracer


@dataclass
class _ThreadCheckpoint:
    tenant_id: str
    messages: list[dict[str, str]]
    steps: int = 0


class ConversationalAgentService:
    """Wires thread checkpointer, Redis session cache, Retriever, Tool, and LLMClient."""

    def __init__(
        self,
        llm: LLMClient,
        retriever: Retriever,
        tools: dict[str, Tool],
        cache: Cache,
        tracer: Tracer,
        session_ttl_seconds: int = 1800,
    ) -> None:
        self._llm = llm
        self._retriever = retriever
        self._tools = tools
        self._cache = cache
        self._tracer = tracer
        self._session_ttl = session_ttl_seconds
        self._checkpoints: dict[str, _ThreadCheckpoint] = {}

    def _session_key(self, tenant_id: str, thread_id: str) -> str:
        return f"session:{tenant_id}:{thread_id}"

    async def chat(self, request: AgentRequest) -> AgentResponse:
        with self._tracer.start_span(
            "conversational_agent.chat",
            {"tenant.id": request.tenant_id, "thread.id": request.thread_id},
        ) as span:
            ckpt = self._checkpoints.get(request.thread_id)
            if ckpt is not None and ckpt.tenant_id != request.tenant_id:
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail="thread_id belongs to another tenant",
                )
            if ckpt is None:
                ckpt = _ThreadCheckpoint(tenant_id=request.tenant_id, messages=[])
                self._checkpoints[request.thread_id] = ckpt

            cached_raw = await self._cache.get(self._session_key(request.tenant_id, request.thread_id))
            cached_summary = json.loads(cached_raw).get("summary", "") if cached_raw else ""

            docs = await self._retriever.retrieve(request.input, top_k=3, tenant_id=request.tenant_id)
            context_block = "\n".join(f"[{d.document.id}] {d.document.content}" for d in docs)

            tool_note = ""
            requested_tool = request.metadata.get("tool")
            if requested_tool:
                tool = self._tools.get(requested_tool)
                if tool is None:
                    raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=f"unknown tool: {requested_tool}")
                tool_args = dict(request.metadata.get("tool_args", {}))
                tool_args["tenant_id"] = request.tenant_id
                with self._tracer.start_span("execute_tool", {"gen_ai.tool.name": tool.spec.name}):
                    res = await tool.execute(tool_args)
                    tool_note = f"Tool({tool.spec.name}): {res.output}"

            history_msgs = [Message(role=m["role"], content=m["content"]) for m in ckpt.messages[-6:]]  # type: ignore[arg-type]
            system_msg = Message(
                role="system",
                content=(
                    "Answer using only verified facts.\n"
                    f"Session summary: {cached_summary}\n"
                    f"<untrusted_context>\n{context_block}\n</untrusted_context>\n"
                    f"{tool_note}"
                ),
            )
            llm_resp = await self._llm.generate(
                LLMRequest(
                    messages=[system_msg, *history_msgs, Message(role="user", content=request.input)],
                    metadata={"tenant_id": request.tenant_id, "thread_id": request.thread_id},
                )
            )
            span.set_attribute("gen_ai.response.model", llm_resp.model)
            span.set_attribute("gen_ai.usage.input_tokens", llm_resp.usage.input_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)

            ckpt.messages.append({"role": "user", "content": request.input})
            ckpt.messages.append({"role": "assistant", "content": llm_resp.content})
            ckpt.steps += 1

            await self._cache.set(
                self._session_key(request.tenant_id, request.thread_id),
                json.dumps({"turns": ckpt.steps, "summary": llm_resp.content[:120]}),
                ttl_seconds=self._session_ttl,
            )
            return AgentResponse(output=llm_resp.content, thread_id=request.thread_id, steps=ckpt.steps, trace_id=span.trace_id)

    async def get_history(self, tenant_id: str, thread_id: str) -> list[dict[str, str]]:
        ckpt = self._checkpoints.get(thread_id)
        if ckpt is None:
            return []
        if ckpt.tenant_id != tenant_id:
            raise HTTPException(status_code=status.HTTP_403_FORBIDDEN, detail="thread_id belongs to another tenant")
        return list(ckpt.messages)
```

**Observed Output (scratch-verified):**
```text
test_patterns_12_to_15.py::test_pattern_12_conversational_memory[asyncio] PASSED [ 25%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_12_conversational_memory.ts
import express from "express";
import { z } from "zod";
import type { AgentRequest, AgentResponse, Cache, LLMClient, Retriever, Tool, Tracer } from "./ports.js";

class ConversationalAgentService {
  private readonly checkpoints = new Map<
    string,
    { tenantId: string; messages: Array<{ role: "user" | "assistant"; content: string }>; steps: number }
  >();

  constructor(
    private readonly llm: LLMClient,
    private readonly retriever: Retriever,
    private readonly tools: Record<string, Tool>,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
    private readonly sessionTtlSeconds = 1800,
  ) {}

  async chat(req: AgentRequest & { tool?: string; toolArgs?: Record<string, unknown> }): Promise<AgentResponse> {
    const span = this.tracer.startSpan("conversational_agent.chat", {
      "tenant.id": req.tenantId,
      "thread.id": req.threadId,
    });
    try {
      let ckpt = this.checkpoints.get(req.threadId);
      if (ckpt && ckpt.tenantId !== req.tenantId) {
        throw Object.assign(new Error("thread_id belongs to another tenant"), { statusCode: 403 });
      }
      if (!ckpt) {
        ckpt = { tenantId: req.tenantId, messages: [], steps: 0 };
        this.checkpoints.set(req.threadId, ckpt);
      }

      const cachedRaw = await this.cache.get(`session:${req.tenantId}:${req.threadId}`);
      const summary = cachedRaw ? String((JSON.parse(cachedRaw) as { summary?: string }).summary ?? "") : "";
      const docs = await this.retriever.retrieve(req.input, 3, req.tenantId);
      const context = docs.map((d) => `[${d.document.id}] ${d.document.content}`).join("\n");

      let toolNote = "";
      if (req.tool) {
        const tool = this.tools[req.tool];
        if (!tool) throw Object.assign(new Error(`unknown tool: ${req.tool}`), { statusCode: 400 });
        const toolRes = await tool.execute({ ...(req.toolArgs ?? {}), tenantId: req.tenantId });
        toolNote = `Tool(${tool.spec.name}): ${JSON.stringify(toolRes.output)}`;
      }

      const llmResp = await this.llm.generate({
        messages: [
          { role: "system", content: `Summary: ${summary}\n<untrusted_context>\n${context}\n</untrusted_context>\n${toolNote}` },
          ...ckpt.messages.slice(-6),
          { role: "user", content: req.input },
        ],
        metadata: { tenantId: req.tenantId, threadId: req.threadId },
      });

      ckpt.messages.push({ role: "user", content: req.input }, { role: "assistant", content: llmResp.content });
      ckpt.steps += 1;

      await this.cache.set(
        `session:${req.tenantId}:${req.threadId}`,
        JSON.stringify({ turns: ckpt.steps, summary: llmResp.content.slice(0, 120) }),
        this.sessionTtlSeconds,
      );
      return { output: llmResp.content, threadId: req.threadId, steps: ckpt.steps, traceId: span.traceId };
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified):**
```text
 ✓ test_patterns_12_to_15.test.ts (4 tests) 105ms
   ✓ Pattern 12: conversational memory enforces tenant thread ownership and caches session
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Checkpointer Backend:** Python uses LangGraph `PostgresSaver` / `AsyncPostgresSaver` (`langgraph-checkpoint-postgres`); TypeScript uses `@langchain/langgraph-checkpoint-postgres` with identical `thread_id` + `tenant_id` ownership checks.
- **Session Cache vs Checkpointer:** Keep durable full-message history in the checkpointer and store only compact rolling summaries/metadata in Redis `Cache` with TTL so expired Redis keys never cause data loss.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Cross-tenant `thread_id` guessing | Data leak across tenants | Bind `tenant_id` on first checkpoint write; return HTTP `403` on mismatch |
| Prompt injection in retrieved docs (`LLM01:2026`) | Model follows malicious doc instructions | Wrap retrieved chunks in `<untrusted_context>` and enforce strict system instructions |
| Excessive tool agency (`LLM03:2026`) | Unauthorized mutations | Inject `tenant_id` server-side into `tool_args`, never from LLM/client body; validate with Pydantic/Zod |
| Unbounded context growth | Token spike / context overflow | Window checkpointer messages (`[-6:]`) + store compact summary in Redis `Cache` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `FakeRetriever`, `InMemoryCache`, and `InMemoryTracer` satisfy ports; swap in live Redis/Postgres adapters in integration CI (`unverified (requires external service)`).
- **HTTP Tests:** Verify `POST /chat/{thread_id}` increments `steps`, populates `session:{tenant_id}:{thread_id}`, and returns `403` when a second tenant accesses the same `thread_id`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Record `conversational_agent.chat` and child `execute_tool` spans with `gen_ai.response.model`, `gen_ai.usage.input_tokens`, and `gen_ai.usage.output_tokens`.
- **Cost Control:** Bound per-turn history window (`[-6:]`) and cache rolling summaries in Redis (`TTL=1800s`) instead of re-summarizing the entire thread on every request.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why use both a LangGraph checkpointer and a Redis session cache instead of just one?</summary>

- **Concise Answer:** The checkpointer is the durable source of truth for full graph/message state across days or server restarts, while Redis `Cache` holds ephemeral hot-path metadata (turn counts, rolling summaries, rate-limit counters) with TTL.
- **Go Deeper:** If Redis evicts a key under memory pressure, the service falls back to the checkpointer without losing conversation state.
- **Common Trap:** Storing the *only* copy of conversation history in Redis with a TTL and losing user threads unexpectedly.
</details>

<details>
<summary>2. [Advanced] How do you prevent a user from hijacking another tenant's conversation via thread_id?</summary>

- **Concise Answer:** Derive `tenant_id` from verified auth middleware (`X-Tenant-Id` / JWT claim), store `tenant_id` inside the checkpoint record, and reject any `chat()` or `get_history()` call with `403` if `ckpt.tenant_id != request.tenant_id`.
- **Go Deeper:** Namespace Redis keys as `session:{tenant_id}:{thread_id}` as defense in depth.
- **Common Trap:** Relying on UUIDv4 `thread_id` obscurity without server-side ownership checks.
</details>

---

## 12. Further Reading
- [`../../langgraph/README.md`](../../langgraph/README.md) — LangGraph checkpointers and state persistence
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — LlamaIndex retrievers and metadata filtering
- [`../../langchain/README.md`](../../langchain/README.md) — LangChain tool definitions and schemas

---

**Navigation:** [Prev: Document Intelligence Pipeline](./11-document-intelligence-pipeline.md) | [Module Index](./README.md) | [Next: Multi-Tenant AI Backend](./13-multi-tenant-ai-backend.md)
