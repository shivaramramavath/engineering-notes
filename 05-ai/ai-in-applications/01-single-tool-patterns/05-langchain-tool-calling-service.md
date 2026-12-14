# LangChain Tool-Calling Service (AI Integration Pattern)

> Wrap a bounded tool-calling loop behind `LLMClient` and `Tool` ports with strict tool allowlists, step budgets, OpenTelemetry `execute_tool` spans, and Redis idempotency caching.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + LangChain (`bind_tools` adapter) + Redis |
| **Prerequisites** | [Shared Interfaces](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [Fake Adapters & Contract Tests](../00-foundations/05-fake-adapters-and-contract-tests.md), [LangChain Agents & Tools](../../langchain/03-agents-and-tools/README.md) |
| **Time to Implement** | 35–45 minutes |
| **Status** | Complete (HTTP + contract tests verified offline with `FakeLLMClient` subclass; live Redis/OTLP unverified — requires external service) |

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
- **Use When:** An LLM needs to invoke 1–3 deterministic backend functions (order lookup, ticket creation, pricing quote) in a short bounded loop without needing durable graph checkpoints or multi-agent handoffs.
- **Avoid / Simplify When:** The workflow requires branching state machines, human-in-the-loop pause/resume across hours, or >5 steps — use LangGraph (`AgentRunner` port) instead; see [Overlap Map & How to Choose](../00-foundations/01-overlap-map-and-how-to-choose.md).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **LangChain (`bind_tools`)** | Tool-schema binding & tool-call parsing behind `LLMClient` | Keeps provider tool-calling formats out of application services; see [LangChain Agents & Tools](../../langchain/03-agents-and-tools/README.md) | `LLMClient` |
| **`Tool` Registry (Allowlist)** | Explicit `dict[str, Tool]` / `Map<string, Tool>` | Prevents `LLM03:2026` Excessive Agency by rejecting undeclared tool names | `Tool` |
| **Redis** | Request-level `Idempotency-Key` cache | Prevents duplicate side effects when clients retry timed-out HTTP requests | `Cache` |
| **OpenTelemetry (`gen_ai.*`)** | Parent `chat` span + child `execute_tool` spans | Pinpoints whether latency came from the LLM turn or a downstream tool API | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client["Client"] -->|"POST /v1/tools/run + Idempotency-Key"| API["FastAPI / Express"]
    API --> Service["ToolCallingService"]
    Service -->|"1. Check tool:idem:v1:tenant:key"| CachePort["Cache (Redis)"]
    CachePort -.->|"Replay Hit"| API
    Service -->|"2. generate(tools=allowlist)"| LLMPort["LLMClient"]
    LLMPort -->|"tool_calls?"| Check{"Step <= max_steps?"}
    Check -->|"No"| Err422["HTTP 422 Step Budget Exhausted"]
    Check -->|"Yes & in allowlist"| ToolPort["Tool.execute(args)"]
    ToolPort -->|"ToolResult"| Service
    LLMPort -->|"Final text"| CachePort
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient` (`generate(LLMRequest)` with `tools` and `LLMResponse.tool_calls`)
- `Tool` (`spec: ToolSpec`, `execute(args) -> ToolResult`)
- `Cache` (`get`, `set`)
- `Tracer` (`start_span` / `startSpan`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
import json
from fastapi import Depends, FastAPI, Header, HTTPException, Request
from pydantic import BaseModel, Field

from ports import Cache, LLMClient, LLMRequest, Message, Tool, ToolResult, Tracer


class ToolChatRequest(BaseModel):
    tenant_id: str = Field(min_length=1)
    query: str = Field(min_length=1, max_length=2000)


class ToolChatResponse(BaseModel):
    answer: str
    steps_used: int
    tool_calls_executed: list[str]
    from_idempotency_cache: bool = False


class ToolCallingService:
    def __init__(
        self,
        llm: LLMClient,
        tools: list[Tool],
        cache: Cache,
        tracer: Tracer,
        model_name: str,
        max_steps: int = 3,
    ) -> None:
        self._llm = llm
        self._allowed_tools: dict[str, Tool] = {t.spec.name: t for t in tools}
        self._cache = cache
        self._tracer = tracer
        self._model = model_name
        self._max_steps = max_steps

    async def run(
        self, tenant_id: str, query: str, idempotency_key: str | None = None
    ) -> ToolChatResponse:
        idem_cache_key: str | None = None
        if idempotency_key:
            idem_cache_key = f"tool:idem:v1:{tenant_id}:{idempotency_key}"
            if (cached := await self._cache.get(idem_cache_key)) is not None:
                return ToolChatResponse.model_validate_json(cached).model_copy(
                    update={"from_idempotency_cache": True}
                )

        messages: list[Message] = [
            Message(role="system", content="Use only declared tools when needed."),
            Message(role="user", content=query),
        ]
        tool_specs = [t.spec for t in self._allowed_tools.values()]
        executed: list[str] = []

        with self._tracer.start_span(
            "chat",
            {
                "gen_ai.operation.name": "chat",
                "gen_ai.request.model": self._model,
                "tenant.id": tenant_id,
            },
        ) as span:
            for step in range(1, self._max_steps + 1):
                resp = await self._llm.generate(
                    LLMRequest(
                        messages=messages,
                        model=self._model,
                        tools=tool_specs,
                        metadata={"tenant_id": tenant_id},
                    )
                )
                if not resp.tool_calls:
                    result = ToolChatResponse(
                        answer=resp.content,
                        steps_used=step,
                        tool_calls_executed=executed,
                    )
                    if idem_cache_key:
                        await self._cache.set(
                            idem_cache_key, result.model_dump_json(), ttl_seconds=600
                        )
                    span.set_attribute("agent.steps", step)
                    return result

                for call in resp.tool_calls:
                    tool = self._allowed_tools.get(call.name)
                    if tool is None:
                        tool_result = ToolResult(
                            tool_name=call.name,
                            output=None,
                            error=f"tool '{call.name}' is not in allowlist",
                            is_error=True,
                        )
                    else:
                        with self._tracer.start_span(
                            "execute_tool",
                            {
                                "gen_ai.operation.name": "execute_tool",
                                "gen_ai.tool.name": call.name,
                            },
                        ):
                            tool_result = await tool.execute(call.arguments)
                            executed.append(call.name)

                    messages.append(
                        Message(
                            role="tool",
                            name=call.name,
                            tool_call_id=call.id,
                            content=json.dumps(
                                {
                                    "output": tool_result.output,
                                    "error": tool_result.error,
                                    "is_error": tool_result.is_error,
                                }
                            ),
                        )
                    )

            raise RuntimeError(f"Step budget exhausted (max_steps={self._max_steps})")


def create_app(service: ToolCallingService) -> FastAPI:
    app = FastAPI()
    app.state.service = service

    def get_service(request: Request) -> ToolCallingService:
        return request.app.state.service

    @app.post("/v1/tools/run", response_model=ToolChatResponse)
    async def run_tools(
        body: ToolChatRequest,
        svc: ToolCallingService = Depends(get_service),  # noqa: B008
        idempotency_key: str | None = Header(default=None, alias="Idempotency-Key"),  # noqa: B008
    ) -> ToolChatResponse:
        try:
            return await svc.run(body.tenant_id, body.query, idempotency_key)
        except RuntimeError as exc:
            raise HTTPException(status_code=422, detail=str(exc)) from exc

    return app
```

**Observed Output (scratch-verified with `FakeLLMClient` subclass, `InMemoryCache`, `InMemoryTracer`):**
```text
..\AIA-scratch\py\test_05_tool_calling.py::test_tool_calling_allowlist_and_idempotency PASSED [ 85%]
..\AIA-scratch\py\test_05_tool_calling.py::test_tool_calling_blocks_disallowed_tool_and_enforces_step_budget PASSED [100%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import express from "express";
import type { Cache, LLMClient, Message, Tool, ToolResult, Tracer } from "./ports.js";

export interface ToolChatResult {
  answer: string;
  stepsUsed: number;
  toolCallsExecuted: string[];
  fromIdempotencyCache: boolean;
}

export class ToolCallingService {
  private readonly allowedTools: Map<string, Tool>;

  constructor(
    private readonly llm: LLMClient,
    tools: readonly Tool[],
    private readonly cache: Cache,
    private readonly tracer: Tracer,
    private readonly modelName: string,
    private readonly maxSteps = 3,
  ) {
    this.allowedTools = new Map(tools.map((t) => [t.spec.name, t]));
  }

  async run(
    tenantId: string,
    query: string,
    idempotencyKey?: string,
  ): Promise<ToolChatResult> {
    const idemKey = idempotencyKey ? `tool:idem:v1:${tenantId}:${idempotencyKey}` : undefined;
    if (idemKey) {
      const cached = await this.cache.get(idemKey);
      if (cached !== null) {
        return { ...(JSON.parse(cached) as ToolChatResult), fromIdempotencyCache: true };
      }
    }

    const messages: Message[] = [
      { role: "system", content: "Use only declared tools when needed." },
      { role: "user", content: query },
    ];
    const toolSpecs = Array.from(this.allowedTools.values(), (t) => t.spec);
    const executed: string[] = [];
    const span = this.tracer.startSpan("chat", {
      "gen_ai.operation.name": "chat",
      "gen_ai.request.model": this.modelName,
      "tenant.id": tenantId,
    });

    try {
      for (let step = 1; step <= this.maxSteps; step += 1) {
        const resp = await this.llm.generate({
          messages,
          model: this.modelName,
          tools: toolSpecs,
          metadata: { tenant_id: tenantId },
        });
        if (resp.toolCalls.length === 0) {
          const result: ToolChatResult = {
            answer: resp.content,
            stepsUsed: step,
            toolCallsExecuted: executed,
            fromIdempotencyCache: false,
          };
          if (idemKey) {
            await this.cache.set(idemKey, JSON.stringify(result), 600);
          }
          span.setAttribute("agent.steps", step);
          return result;
        }

        for (const call of resp.toolCalls) {
          const tool = this.allowedTools.get(call.name);
          let toolResult: ToolResult;
          if (!tool) {
            toolResult = {
              toolName: call.name,
              output: null,
              error: `tool '${call.name}' is not in allowlist`,
              isError: true,
            };
          } else {
            const toolSpan = this.tracer.startSpan("execute_tool", {
              "gen_ai.operation.name": "execute_tool",
              "gen_ai.tool.name": call.name,
            });
            try {
              toolResult = await tool.execute(call.arguments);
              executed.push(call.name);
            } finally {
              toolSpan.end();
            }
          }
          messages.push({
            role: "tool",
            name: call.name,
            toolCallId: call.id,
            content: JSON.stringify(toolResult),
          });
        }
      }
      throw new Error(`Step budget exhausted (maxSteps=${this.maxSteps})`);
    } finally {
      span.end();
    }
  }
}

export function createToolCallingApp(service: ToolCallingService): express.Express {
  const app = express();
  app.use(express.json());
  app.post("/v1/tools/run", async (req, res) => {
    const { tenantId, query } = req.body as { tenantId: string; query: string };
    try {
      res.status(200).json(await service.run(tenantId, query, req.header("Idempotency-Key")));
    } catch (err) {
      res.status(422).json({ error: err instanceof Error ? err.message : "Failed" });
    }
  });
  return app;
}
```

**Observed Output (scratch-verified with Vitest + Supertest + `tsc --noEmit`):**
```text
 ✓ test_05_tool_calling.test.ts (2 tests) 78ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Allowlist & Validation:** Both languages use a `dict`/`Map` keyed by `ToolSpec.name` so dynamic `getattr`/`eval` dispatch is impossible. Inside each `Tool.execute`, Python adapters validate `args` with Pydantic v2 while TypeScript adapters validate with Zod.
- **Span Lifecycle:** Python uses `with self._tracer.start_span(...)` context managers; TypeScript uses explicit `try { ... } finally { toolSpan.end(); }` blocks so exceptions inside tools never leak open spans.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Hallucinated or injected tool name (`LLM03:2026`)** | Unauthorized action or crash | Enforce `allowed_tools` lookup; return `ToolResult(is_error=True)` instead of raising or executing |
| **Infinite tool-call loop** | Runaway token cost and request hang | Hard `max_steps` budget (`3`); return HTTP `422` when exhausted |
| **Duplicate side effect on HTTP retry** | Double refund / duplicate ticket | Require `Idempotency-Key` header cached in Redis (`tool:idem:v1:{tenant}:{key}`, TTL 600s) |
| **Malformed tool arguments** | Downstream 500 or SQL/API error | Validate `call.arguments` inside `Tool.execute` and return structured `is_error=True` feedback |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify allowlisted tool execution, `Idempotency-Key` replay (`executions == 1` across 2 HTTP calls), disallowed tool blocking (`drop_database` never executes), and `max_steps` exhaustion (`422`).
- **Unit & HTTP Tests:** `pytest` + FastAPI `TestClient` (2/2 tests passed); `vitest` + `supertest` + `tsc --noEmit` (2/2 tests passed).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Parent `chat` span (`gen_ai.operation.name="chat"`, `agent.steps`) wraps child `execute_tool` spans (`gen_ai.operation.name="execute_tool"`, `gen_ai.tool.name`).
- **Caching:** Redis (`Cache` port) stores completed responses by `Idempotency-Key` per tenant; live Redis is *unverified (requires external service)*.
- **Cost Control:** `max_steps=3` caps worst-case LLM round-trips per HTTP request.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why return `ToolResult(is_error=True)` to the LLM for a disallowed or invalid tool call instead of immediately throwing HTTP 500?</summary>

- **Concise Answer:** Returning a structured error message in the `tool` role lets the LLM self-correct (e.g., fix a missing argument or pick a valid declared tool) within the remaining step budget.
- **Go Deeper:** Combine this with `max_steps` so repeated invalid tool calls still terminate cleanly with HTTP `422`.
- **Common Trap:** Raising an unhandled exception on the first bad tool call, which turns recoverable argument typos into 5xx outages.
</details>

<details>
<summary>2. [Advanced] How does `LLM03:2026` (Excessive Agency) apply to tool-calling services, and what three controls mitigate it?</summary>

- **Concise Answer:** Excessive Agency occurs when an LLM can invoke overly broad tools or mutate state without authorization; mitigate with least-privilege tool allowlists, per-user scoped credentials, and deterministic argument validation.
- **Go Deeper:** Never pass raw SQL or shell tools; expose narrow parameterized actions (`lookup_order`, `create_refund_draft`) and require HITL approval before irreversible mutations.
- **Common Trap:** Relying on system prompt instructions ("please only call safe tools") instead of enforcing the allowlist in application code.
</details>

---

## 12. Further Reading
- [OWASP Top 10 for LLM Applications (`LLM03:2026` Excessive Agency)](https://genai.owasp.org/llm-top-10/)
- [OpenTelemetry GenAI Agent & Tool Spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/)
- [Sibling Track: LangChain Agents & Tools](../../langchain/03-agents-and-tools/README.md)
- [Foundation: Shared Interfaces](../00-foundations/04-shared-interfaces-in-python-and-typescript.md)

---

**Navigation:** [Prev: LangChain Chat Endpoint with Streaming](./04-langchain-chat-endpoint-with-streaming.md) | [Module Index](./README.md) | [Next: LlamaIndex Document Q&A Service](./06-llamaindex-document-qa-service.md)
