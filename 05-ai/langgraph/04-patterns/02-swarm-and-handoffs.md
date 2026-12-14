# Swarm & Handoffs (Dual-Language Framework Note)

> Build decentralized peer-to-peer multi-agent systems where specialist agents hand off control directly to one another via handoff tools returning `Command(goto=..., update=...)` and persist `active_agent` across turns.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`./01-supervisor-multi-agent.md`](./01-supervisor-multi-agent.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** A **swarm** is a decentralized multi-agent topology with no central supervisor. Each agent node (`triage`, `billing`, `tech_support`) can either respond directly to the user (`goto=END`) or invoke a **handoff tool** that returns `Command(goto=target, update={"active_agent": target, "messages": [ToolMessage(...)]})`.
- **Why It Exists:** In customer support or multi-turn specialist workflows, bouncing every user message through a central supervisor adds an extra LLM hop and loses conversational continuity. Tracking `active_agent` in state lets the next user turn resume directly with the last active specialist via `START -> route_active`.
- **Tool Message Pairing:** Whenever a handoff is modeled as a tool call, always append a matching `ToolMessage(tool_call_id=...)` so chat history remains valid for downstream LLM providers.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S((START)) -->|route_active| Tri["triage"]
    S -->|active_agent='billing'| Bill["billing"]
    S -->|active_agent='tech_support'| Tech["tech_support"]
    Tri -- "transfer_to_billing<br/>Command(goto='billing')" --> Bill
    Tri -- "transfer_to_tech_support<br/>Command(goto='tech_support')" --> Tech
    Bill -- "transfer_to_tech_support<br/>Command(goto='tech_support')" --> Tech
    Tri & Bill & Tech -- "respond" --> E((END))
```

---

## 3. Python Implementation
> **Setup:** Uses `@tool` with `InjectedToolCallId` returning `Command(goto=..., update=...)`; when invoked directly in a stubbed node, pass a full `tool_call` dict (`name`, `args`, `id`, `type="tool_call"`).

```python
from typing import Annotated, Literal, TypedDict
from langchain_core.messages import AIMessage, AnyMessage, HumanMessage, ToolMessage
from langchain_core.tools import InjectedToolCallId, tool
from langgraph.graph import StateGraph, START, END, add_messages
from langgraph.types import Command


class SwarmState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    active_agent: str


def make_handoff_tool(target: Literal["triage", "billing", "tech_support"]):
    @tool(f"transfer_to_{target}")
    def handoff_tool(
        reason: str,
        tool_call_id: Annotated[str, InjectedToolCallId],
    ) -> Command:
        """Transfer conversation directly to a peer specialist agent."""
        return Command(
            goto=target,
            update={
                "active_agent": target,
                "messages": [
                    ToolMessage(
                        content=f"Transferred to {target}: {reason}",
                        tool_call_id=tool_call_id,
                    )
                ],
            },
        )

    return handoff_tool


transfer_to_billing = make_handoff_tool("billing")
transfer_to_tech = make_handoff_tool("tech_support")


def build_swarm_graph():
    def route_active(state: SwarmState) -> str:
        return state.get("active_agent") or "triage"

    def triage_agent(
        state: SwarmState,
    ) -> Command[Literal["billing", "tech_support", "__end__"]]:
        last_text = str(state["messages"][-1].content).lower()
        if "invoice" in last_text or "refund" in last_text:
            return transfer_to_billing.invoke(
                {
                    "name": "transfer_to_billing",
                    "args": {"reason": "billing inquiry"},
                    "id": "call_triage_1",
                    "type": "tool_call",
                }
            )
        if "crash" in last_text or "error" in last_text:
            return transfer_to_tech.invoke(
                {
                    "name": "transfer_to_tech_support",
                    "args": {"reason": "technical issue"},
                    "id": "call_triage_2",
                    "type": "tool_call",
                }
            )
        return Command(
            goto=END,
            update={"messages": [AIMessage(content="[triage] How can I help?")]},
        )

    def billing_agent(state: SwarmState) -> Command[Literal["tech_support", "__end__"]]:
        last_text = str(state["messages"][-1].content).lower()
        if "error" in last_text:
            return transfer_to_tech.invoke(
                {
                    "name": "transfer_to_tech_support",
                    "args": {"reason": "escalate API error"},
                    "id": "call_bill_1",
                    "type": "tool_call",
                }
            )
        return Command(
            goto=END,
            update={
                "messages": [
                    AIMessage(content="[billing] Refund #INV-42 processed.")
                ]
            },
        )

    def tech_support_agent(state: SwarmState) -> Command[Literal["__end__"]]:
        return Command(
            goto=END,
            update={
                "messages": [
                    AIMessage(content="[tech_support] Cleared cache and reset token.")
                ]
            },
        )

    builder = StateGraph(SwarmState)
    builder.add_node("triage", triage_agent)
    builder.add_node("billing", billing_agent)
    builder.add_node("tech_support", tech_support_agent)
    builder.add_conditional_edges(
        START,
        route_active,
        {"triage": "triage", "billing": "billing", "tech_support": "tech_support"},
    )
    return builder.compile()


if __name__ == "__main__":
    swarm = build_swarm_graph()
    out = swarm.invoke(
        {
            "messages": [HumanMessage(content="I need a refund for my invoice.")],
            "active_agent": "triage",
        },
        config={"recursion_limit": 8},
    )
    print("active_agent:", out["active_agent"])
    print("last_message:", out["messages"][-1].content)
    print("message_count:", len(out["messages"]))
```

**Observed Output (Python, scratch-verified):**
```text
active_agent: billing
last_message: [billing] Refund #INV-42 processed.
message_count: 3
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent `SwarmState` with `messagesStateReducer`, `activeAgent`, and `makeHandoffCommand` returning `new Command({ goto, update })`.

```typescript
import {
  Annotation,
  Command,
  StateGraph,
  START,
  END,
  messagesStateReducer,
} from "@langchain/langgraph";
import {
  AIMessage,
  BaseMessage,
  HumanMessage,
  ToolMessage,
} from "@langchain/core/messages";

const SwarmState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
  activeAgent: Annotation<string>(),
});

function makeHandoffCommand(
  target: "triage" | "billing" | "tech_support",
  reason: string,
  toolCallId: string
) {
  return new Command({
    goto: target,
    update: {
      activeAgent: target,
      messages: [
        new ToolMessage({
          content: `Transferred to ${target}: ${reason}`,
          tool_call_id: toolCallId,
        }),
      ],
    },
  });
}

function buildSwarmGraph() {
  const triageAgent = (state: typeof SwarmState.State) => {
    const lastText = String(state.messages.at(-1)?.content ?? "").toLowerCase();
    if (lastText.includes("invoice") || lastText.includes("refund")) {
      return makeHandoffCommand("billing", "billing inquiry", "call_triage_1");
    }
    if (lastText.includes("crash") || lastText.includes("error")) {
      return makeHandoffCommand("tech_support", "technical issue", "call_triage_2");
    }
    return new Command({
      goto: END,
      update: { messages: [new AIMessage("[triage] How can I help?")] },
    });
  };

  const billingAgent = (state: typeof SwarmState.State) => {
    const lastText = String(state.messages.at(-1)?.content ?? "").toLowerCase();
    if (lastText.includes("error")) {
      return makeHandoffCommand("tech_support", "escalate API error", "call_bill_1");
    }
    return new Command({
      goto: END,
      update: {
        messages: [new AIMessage("[billing] Refund #INV-42 processed.")],
      },
    });
  };

  const techSupportAgent = (_state: typeof SwarmState.State) =>
    new Command({
      goto: END,
      update: {
        messages: [new AIMessage("[tech_support] Cleared cache and reset token.")],
      },
    });

  return new StateGraph(SwarmState)
    .addNode("triage", triageAgent, { ends: ["billing", "tech_support", END] })
    .addNode("billing", billingAgent, { ends: ["tech_support", END] })
    .addNode("tech_support", techSupportAgent, { ends: [END] })
    .addConditionalEdges(
      START,
      (state) => state.activeAgent || "triage",
      {
        triage: "triage",
        billing: "billing",
        tech_support: "tech_support",
      }
    )
    .compile();
}

const swarm = buildSwarmGraph();
const out = await swarm.invoke(
  {
    messages: [new HumanMessage("I need a refund for my invoice.")],
    activeAgent: "triage",
  },
  { recursionLimit: 8 }
);
console.log("activeAgent:", out.activeAgent);
console.log("lastMessage:", out.messages.at(-1)?.content);
console.log("messageCount:", out.messages.length);
```

**Observed Output (TypeScript, scratch-verified):**
```text
activeAgent: billing
lastMessage: [billing] Refund #INV-42 processed.
messageCount: 3
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Message Reducer** | `Annotated[list[AnyMessage], add_messages]` | `messagesStateReducer` | Both deduplicate/update messages by ID. |
| **Tool Call ID Injection** | `InjectedToolCallId` (requires full `type="tool_call"` dict when invoked directly) | `config.toolCall.id` inside `tool(...)` or explicit helper | Calling a Python `@tool` with `InjectedToolCallId` using a plain args dict raises `ValueError`; pass `{ name, args, id, type: "tool_call" }`. |
| **Multi-Agent Entry** | `add_conditional_edges(START, route_active, ...)` | `.addConditionalEdges(START, ...)` | Routes directly to `active_agent` on resumed threads. |
| **Feature Parity** | Full | Full | Identical swarm handoff semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap each specialist agent's model call behind `ChatProvider` (`Protocol` / `interface`) or `create_agent` / `createAgent` (never deprecated `create_react_agent` / `createReactAgent`).
- **Thread Persistence:** Attach `SqliteSaver` or `PostgresSaver` with `thread_id` so `active_agent` and `messages` persist across user turns; enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `@tool` with `InjectedToolCallId` using plain args | Python | `ValueError: When tool includes an InjectedToolCallId argument...` | Invoke with a full `ToolCall` dict (`name`, `args`, `id`, `type="tool_call"`). |
| Ping-pong handoffs (`billing <-> tech_support`) | Both | `GraphRecursionError` | Always set `recursion_limit` / `recursionLimit` and restrict allowed `ends` targets per agent. |
| Returning `Command` from a handoff tool inside a subgraph without `graph=Command.PARENT` | Both | Target agent not found in local subgraph | When each agent is a subgraph with a `ToolNode`, set `graph=Command.PARENT` on the handoff `Command`. |
| Forgetting to update `active_agent` on handoff | Both | Next user turn routes back to `triage` instead of the active specialist | Always include `"active_agent": target` in the handoff `Command.update`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Agents are peer specialists (triage, billing, tech support) and users converse across multiple turns with whichever specialist currently holds the floor.
- **Avoid / Simplify When:**
  - A central planner must synthesize outputs from multiple workers in a single request—use a Supervisor ([`01-supervisor-multi-agent.md`](./01-supervisor-multi-agent.md)) or Hierarchical Team ([`03-hierarchical-teams.md`](./03-hierarchical-teams.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does a Swarm differ from a Supervisor architecture?</summary>

- **Concise Answer:** A Supervisor routes all turns through a central hub node, whereas a Swarm lets peer agents transfer control directly to each other via handoff tools returning `Command(goto=target)` and tracks `active_agent` in state.
- **Go Deeper:** Swarms reduce latency and token cost in multi-turn conversations because follow-up user messages go straight to `active_agent` via `START -> route_active`.
- **Common Trap:** Allowing unrestricted all-to-all handoffs without `recursion_limit`, which can cause ping-pong loops.
</details>

<details>
<summary>2. [Intermediate] Why must a handoff tool append a `ToolMessage` with `tool_call_id`?</summary>

- **Concise Answer:** When an LLM emits an `AIMessage` with `tool_calls`, chat APIs require a corresponding `ToolMessage` with the matching `tool_call_id` before the next model invocation; omitting it causes provider 400 errors.
- **Go Deeper:** In Python, `InjectedToolCallId` automatically injects the `tool_call_id` when invoked via `ToolNode` or a full `ToolCall` dict.
- **Common Trap:** Updating `active_agent` without appending the `ToolMessage`, breaking the message sequence for the receiving agent's LLM.
</details>

<details>
<summary>3. [Advanced] What happens if a handoff tool is executed inside an agent subgraph?</summary>

- **Concise Answer:** By default, `Command(goto=...)` targets nodes in the **current** graph. To jump to a sibling agent in the parent swarm graph, the tool must return `Command(goto=target, graph=Command.PARENT, update=...)`.
- **Go Deeper:** Make sure the parent graph and agent subgraphs share the `messages` and `active_agent` keys (or map them cleanly) when using `Command.PARENT`.
- **Common Trap:** Omitting `graph=Command.PARENT` inside a subgraph `ToolNode`, causing a node-not-found error.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Supervisor Multi-Agent](./01-supervisor-multi-agent.md) | [Module Index](./README.md) | [Next: Hierarchical Teams](./03-hierarchical-teams.md)
