# Agent Workflows & Multi-Agent Handoff (Dual-Language Framework Note)

> Orchestrating multiple specialist agents (`FunctionAgent`) with explicit `can_handoff_to` routing in Python `AgentWorkflow`, paired with an honest TypeScript workflow-based handoff adapter and FastAPI edge pattern.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [`00-tools-and-function-tools.md`](./00-tools-and-function-tools.md), [`02-workflows-events-and-steps.md`](./02-workflows-events-and-steps.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), `llama-index-workflows >= 2.0` (`2.26.1`), Python 3.12+ |
| **TypeScript Baseline** | `@llamaindex/workflow >= 1.1.0` (`1.1.24` verified), Node 22+ LTS, TS 5.x |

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
- **What It Is:** `AgentWorkflow` is a prebuilt `Workflow` that manages one or more specialist agents (`FunctionAgent` or `ReActAgent`), shared `memory` + `state` in `Context`, and an automatic `handoff` tool generated from each agent's `can_handoff_to` list.
- **Why It Exists:** A single agent with 25 tools and a 4,000-token system prompt degrades in tool-selection accuracy. Splitting responsibilities across focused agents (e.g., `TriageAgent` -> `MathAgent` or `BillingAgent`) keeps each agent's prompt and toolset small while preserving shared conversation state across handoffs.
- **Setup Reference:** Provider interfaces and fake LLMs live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant User as User
    participant WF as AgentWorkflow
    participant Triage as TriageAgent
    participant Math as MathAgent
    participant Tool as FunctionTool (add_numbers)
    User->>WF: run(user_msg="What is 7 + 5?")
    WF->>Triage: Dispatch with handoff tool
    Triage-->>WF: ToolSelection("handoff", to_agent="MathAgent")
    WF->>Math: Update current_agent_name & hand off context
    Math-->>WF: ToolSelection("add_numbers", a=7, b=5)
    WF->>Tool: Execute add_numbers(7, 5)
    Tool-->>WF: "12"
    Math-->>WF: Final answer ("MathAgent computed 7 + 5 = 12.")
    WF-->>User: AgentOutput(response, current_agent_name="MathAgent")
```

---

## 3. Python Implementation
> **Setup:** Uses a deterministic offline `ScriptedFunctionLLM(FunctionCallingLLM)` (extending the fake-LLM pattern from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md)) so `AgentWorkflow` runs without API keys. Swap `llm` via `MODEL_NAME` in production.

```python
import asyncio
from typing import Any, Sequence

from llama_index.core.agent.workflow import AgentWorkflow, FunctionAgent
from llama_index.core.base.llms.types import (
    ChatMessage,
    ChatResponse,
    LLMMetadata,
    MessageRole,
)
from llama_index.core.llms.function_calling import FunctionCallingLLM, ToolSelection
from llama_index.core.tools import FunctionTool


def add_numbers(a: int, b: int) -> int:
    """Add two integers together."""
    return a + b


class ScriptedFunctionLLM(FunctionCallingLLM):
    """Deterministic offline FunctionCallingLLM for testing AgentWorkflow handoffs."""

    @property
    def metadata(self) -> LLMMetadata:
        return LLMMetadata(
            context_window=4096,
            num_output=256,
            model_name="scripted-fc-llm",
            is_function_calling_model=True,
        )

    def chat(self, messages: Sequence[ChatMessage], **kwargs: Any) -> ChatResponse:
        return ChatResponse(message=ChatMessage(role=MessageRole.ASSISTANT, content="ok"))

    def complete(self, prompt: str, formatted: bool = False, **kwargs: Any) -> Any:
        raise NotImplementedError

    def stream_chat(self, messages: Sequence[ChatMessage], **kwargs: Any) -> Any:
        raise NotImplementedError

    def stream_complete(self, prompt: str, formatted: bool = False, **kwargs: Any) -> Any:
        raise NotImplementedError

    async def achat(self, messages: Sequence[ChatMessage], **kwargs: Any) -> ChatResponse:
        return self.chat(messages, **kwargs)

    async def acomplete(self, prompt: str, formatted: bool = False, **kwargs: Any) -> Any:
        raise NotImplementedError

    async def astream_chat(self, messages: Sequence[ChatMessage], **kwargs: Any) -> Any:
        raise NotImplementedError

    async def astream_complete(self, prompt: str, formatted: bool = False, **kwargs: Any) -> Any:
        raise NotImplementedError

    def _prepare_chat_with_tools(
        self, tools: Sequence[Any], user_msg: str | ChatMessage | None = None,
        chat_history: list[ChatMessage] | None = None, **kwargs: Any,
    ) -> dict[str, Any]:
        msgs = list(chat_history or [])
        if user_msg is not None:
            msgs.append(ChatMessage(role=MessageRole.USER, content=str(user_msg)))
        return {"messages": msgs, "tools": list(tools)}

    async def achat_with_tools(
        self, tools: Sequence[Any], user_msg: str | ChatMessage | None = None,
        chat_history: list[ChatMessage] | None = None, **kwargs: Any,
    ) -> ChatResponse:
        tool_names = [t.metadata.name for t in tools]
        last_tool_msgs = [m for m in (chat_history or []) if m.role == MessageRole.TOOL]

        if "add_numbers" in tool_names:
            if any(str(m.content).strip() == "12" for m in last_tool_msgs):
                return ChatResponse(
                    message=ChatMessage(
                        role=MessageRole.ASSISTANT,
                        content="MathAgent computed 7 + 5 = 12.",
                    )
                )
            return ChatResponse(
                message=ChatMessage(
                    role=MessageRole.ASSISTANT,
                    content="",
                    additional_kwargs={
                        "tool_calls": [
                            ToolSelection(
                                tool_id="call_add_1",
                                tool_name="add_numbers",
                                tool_kwargs={"a": 7, "b": 5},
                            )
                        ]
                    },
                )
            )
        if "handoff" in tool_names:
            return ChatResponse(
                message=ChatMessage(
                    role=MessageRole.ASSISTANT,
                    content="",
                    additional_kwargs={
                        "tool_calls": [
                            ToolSelection(
                                tool_id="call_handoff_1",
                                tool_name="handoff",
                                tool_kwargs={"to_agent": "MathAgent", "reason": "Requires arithmetic"},
                            )
                        ]
                    },
                )
            )
        return ChatResponse(message=ChatMessage(role=MessageRole.ASSISTANT, content="Done."))

    def get_tool_calls_from_response(
        self, response: ChatResponse, error_on_no_tool_call: bool = True, **kwargs: Any
    ) -> list[ToolSelection]:
        return list(response.message.additional_kwargs.get("tool_calls", []))


async def main() -> None:
    llm = ScriptedFunctionLLM()
    add_tool = FunctionTool.from_defaults(fn=add_numbers)

    triage_agent = FunctionAgent(
        name="TriageAgent",
        description="Routes incoming requests to specialist agents.",
        system_prompt="Route math questions to MathAgent.",
        can_handoff_to=["MathAgent"],
        streaming=False,
        llm=llm,
    )
    math_agent = FunctionAgent(
        name="MathAgent",
        description="Performs exact arithmetic calculations.",
        system_prompt="Use add_numbers to compute sums.",
        tools=[add_tool],
        streaming=False,
        llm=llm,
    )

    workflow = AgentWorkflow(agents=[triage_agent, math_agent], root_agent=triage_agent.name)
    result = await workflow.run(user_msg="What is 7 + 5?")
    print("03_AGENT_WORKFLOW:", result.response.content, "| current_agent:", result.current_agent_name)


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
03_AGENT_WORKFLOW: MathAgent computed 7 + 5 = 12. | current_agent: MathAgent
```

---

## 4. TypeScript Implementation
> **Honest Parity Note:** `LlamaIndexTS` (`llamaindex@0.12.x`) is archived upstream and lacks ongoing Python `AgentWorkflow` parity (though `@llamaindex/workflow@1.1.24` includes `agent`/`multiAgent` helpers). For reliable production TypeScript, implement an explicit `interface`-backed handoff adapter on `@llamaindex/workflow` (`createWorkflow` + `workflowEvent`)—or keep TS at the API edge and call Python `AgentWorkflow` behind FastAPI.

```typescript
import { createWorkflow, workflowEvent } from "@llamaindex/workflow";

interface SpecialistAgent {
  readonly name: string;
  run(input: string): Promise<{ reply: string; handoffTo?: string }>;
}

const agents = new Map<string, SpecialistAgent>([
  [
    "TriageAgent",
    {
      name: "TriageAgent",
      async run(input: string) {
        if (/\d+\s*\+\s*\d+/.test(input)) {
          return { reply: "Routing to MathAgent", handoffTo: "MathAgent" };
        }
        return { reply: `TriageAgent handled: ${input}` };
      },
    },
  ],
  [
    "MathAgent",
    {
      name: "MathAgent",
      async run(input: string) {
        const match = input.match(/(\d+)\s*\+\s*(\d+)/);
        const ans = match ? Number(match[1]) + Number(match[2]) : 0;
        return { reply: `MathAgent computed ${match?.[0] ?? input} = ${ans}.` };
      },
    },
  ],
]);

const startEv = workflowEvent<{ userMsg: string; agentName: string }>();
const handoffEv = workflowEvent<{ userMsg: string; targetAgent: string }>();
const doneEv = workflowEvent<{ agent: string; reply: string }>();

const wf = createWorkflow();

wf.handle([startEv], async (_ctx, ev) => {
  const agent = agents.get(ev.data.agentName);
  if (!agent) throw new Error(`Unknown agent: ${ev.data.agentName}`);
  const res = await agent.run(ev.data.userMsg);
  if (res.handoffTo) {
    return handoffEv.with({ userMsg: ev.data.userMsg, targetAgent: res.handoffTo });
  }
  return doneEv.with({ agent: agent.name, reply: res.reply });
});

wf.handle([handoffEv], async (_ctx, ev) => {
  const target = agents.get(ev.data.targetAgent);
  if (!target) throw new Error(`Unknown handoff target: ${ev.data.targetAgent}`);
  const res = await target.run(ev.data.userMsg);
  return doneEv.with({ agent: target.name, reply: res.reply });
});

const { sendEvent, stream } = wf.createContext();
sendEvent(startEv.with({ userMsg: "What is 7 + 5?", agentName: "TriageAgent" }));

for await (const ev of stream.until(doneEv)) {
  if (doneEv.include(ev)) {
    console.log("03_HANDOFF_TS:", ev.data.reply, "| currentAgent:", ev.data.agent);
  }
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
03_HANDOFF_TS: MathAgent computed 7 + 5 = 12. | currentAgent: MathAgent
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `from llama_index.core.agent.workflow import AgentWorkflow, FunctionAgent` | `@llamaindex/workflow` (`createWorkflow`, `workflowEvent`; `multiAgent` exists in `1.1.24`) | Python `AgentWorkflow` is actively maintained; `LlamaIndexTS` (`llamaindex@0.12.x`) is archived upstream. |
| **Handoff Mechanism** | `can_handoff_to=["MathAgent"]` auto-injects a `handoff` tool | Explicit `handoffEv` in `createWorkflow` (or FastAPI edge call to Python) | Explicit workflow events in TS give deterministic routing without relying on archived agent wrappers. |
| **Shared State** | Built-in `state` + `memory` in `Context` across handoffs | Explicit state object via `createStatefulMiddleware` or event payload | In Python, `ctx.store.get("state")` lets tools mutate shared workflow state. |
| **Feature Parity** | Full (`FunctionAgent`, `ReActAgent`, `AgentWorkflow`, `handoff_prompt`) | Partial (workflow primitives work; full `AgentWorkflow` parity is best served via FastAPI Python service) | Recommended production pattern for TS/Next.js apps: UI/API edge in TS, `AgentWorkflow` in Python (`../../03-backend/fastapi/16-ai-and-ml-serving/README.md`). |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `AgentWorkflow` (Python) and the workflow handoff adapter (TypeScript) behind an `AgentOrchestrator` `Protocol` / `interface` (`runTurn(sessionId, userMsg) -> AgentReply`). Your API layer never couples to `FunctionAgent` internals.
- **Caching & Queues:**
  - **Session Memory & State:** Persist conversation memory and `AgentWorkflow` `state` in **Redis** keyed by `session_id` so multi-turn handoffs survive horizontal scaling across stateless API workers.
  - **Async Background Handoffs:** For long-running specialist agents (e.g., deep research), enqueue the workflow run onto a **Redis-backed queue** and stream progress events over SSE/WebSockets.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Ping-pong handoffs (`Agent A <-> Agent B`) | Both | Hits `Max iterations of 20 reached` (`WorkflowRuntimeError`) | Keep handoff graphs acyclic where possible, or enforce a `handoff_count` guard in state. |
| Passing `MockLLM` directly to `FunctionAgent` | Python | Fails or skips tool calls because `is_function_calling_model=False` | Subclass `FunctionCallingLLM` for offline tests (as shown above) or use `ReActAgent` for non-tool-calling models. |
| Overlapping `description` on specialist agents | Both | `TriageAgent` routes to the wrong specialist | Give each agent a crisp `description` stating its exact domain boundary. |
| Unbounded `memory` across 50+ turns | Both | Prompt bloat and rising token latency | Configure `ChatMemoryBuffer` / token limits on `AgentWorkflow` memory. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You have distinct specialist domains with separate toolsets (e.g., *Triage*, *SQL Analytics*, *Billing Actions*) where a single prompt/toolset becomes noisy.
  - You need shared state across handoffs with clean tool-call boundaries.
- **Avoid / Simplify When:**
  - A single `FunctionAgent` with 3–5 tools handles the task cleanly, or the routing rule is purely deterministic (use a plain `Workflow` from [`02-workflows-events-and-steps.md`](./02-workflows-events-and-steps.md) instead of paying an extra LLM handoff call).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does `can_handoff_to` work in LlamaIndex `AgentWorkflow`?</summary>

- **Concise Answer:** Setting `can_handoff_to=["MathAgent"]` on a `FunctionAgent` automatically injects a `handoff(to_agent, reason)` tool into that agent's tool list. When the LLM calls it, `AgentWorkflow` switches `current_agent_name` to the target agent and continues the run with shared memory.
- **Go Deeper:** You can customize `handoff_prompt` and `handoff_output_prompt` on `AgentWorkflow` to control how the receiving agent is informed of the handoff reason.
- **Common Trap:** Forgetting to set `description` on the target agent—the routing agent reads target agent `description`s to decide *when* to hand off.
</details>

<details>
<summary>2. [Intermediate] How do you prevent infinite handoff loops between two agents?</summary>

- **Concise Answer:** Bound `max_iterations` on `workflow.run(...)`, design a hierarchical/DAG handoff topology (e.g., `Triage -> Specialist`, not `Specialist <-> Specialist`), and track `handoff_count` in workflow state.
- **Go Deeper:** You can also set `early_stopping_method="generate"` on `AgentWorkflow` so that if max iterations are reached, the agent summarizes partial progress instead of raising `WorkflowRuntimeError`.
- **Common Trap:** Allowing every agent `can_handoff_to` every other agent, which encourages ping-pong loops on ambiguous queries.
</details>

<details>
<summary>3. [Advanced] Why might you choose a deterministic `Workflow` router over `AgentWorkflow` in production?</summary>

- **Concise Answer:** A deterministic `Workflow` (or fast classifier + `Workflow` steps) eliminates extra LLM handoff turns, guarantees bounded execution paths, and is easier to unit-test and audit.
- **Go Deeper:** A common hybrid architecture uses a deterministic `Workflow` for outer control flow and compliance gates, while delegating only genuinely open-ended sub-tasks to a single `FunctionAgent`.
- **Common Trap:** Using multi-agent `AgentWorkflow` for a fixed sequential pipeline (Research -> Draft -> Format), which doubles token cost and latency compared to 3 `@step` functions.
</details>

---

## 10. Further Reading
- [LlamaIndex Python AgentWorkflow Docs](https://docs.llamaindex.ai/en/stable/understanding/agent/multi_agent/)
- [LlamaIndex Python Workflows Docs](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 02 - Workflows: Events & Steps](./02-workflows-events-and-steps.md) | [Module Index](./README.md) | [Next: 04 - Human-in-the-Loop Workflows](./04-human-in-the-loop-workflows.md)
