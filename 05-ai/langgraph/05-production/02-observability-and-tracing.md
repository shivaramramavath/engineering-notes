# Observability and Tracing (Dual-Language Framework Note)

> Inspect superstep execution with `stream_mode="debug"`, emit structured JSON logs and per-node latencies via `BaseCallbackHandler`, and propagate `correlation_id` / OpenTelemetry `traceparent` metadata into LangSmith or OTel exporters.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`./01-evaluating-agent-trajectories.md`](./01-evaluating-agent-trajectories.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (local debug/callbacks verified; cloud LangSmith/OTel exporter unverified: requires external service) |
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
- **What It Is:** Three complementary observability layers in LangGraph:
  1. **Superstep Debug Stream (`stream_mode="debug"` / `streamMode: "debug"`):** Emits `checkpoint`, `task`, and `task_result` events with step numbers and node names.
  2. **Callback Handlers (`BaseCallbackHandler`):** Hook into `on_chain_start`/`on_chain_end` (`handleChainStart`/`handleChainEnd` in TS) to emit structured JSON logs, per-node duration metrics, and token counts.
  3. **Correlation IDs & Distributed Tracing:** Pass `correlation_id`, `thread_id`, and W3C `traceparent` via `config["metadata"]` so LangSmith runs and OpenTelemetry (OTel) spans correlate with upstream API gateway logs.
- **Why It Exists:** In production, an agent request may span an HTTP gateway, multiple LangGraph supersteps, and external tool APIs. Without shared correlation IDs and per-node timing, diagnosing tail-latency spikes or stuck threads is guesswork.
- **Setup Reference:** Environment variables (`LANGSMITH_TRACING`, `LANGSMITH_API_KEY`) and workspace setup live in [`../00-setup/README.md`](../00-setup/README.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant GW as API Gateway
    participant Graph as StateGraph (stream_mode="debug")
    participant CB as StructuredLogCallback
    participant Sink as Logs / OTel / LangSmith (unverified)

    GW->>Graph: invoke/stream(input, metadata={correlation_id, traceparent}, callbacks=[CB])
    Graph-->>CB: on_chain_start / handleChainStart (run_id, langgraph_node)
    Graph-->>Sink: debug event (step=1, type="task", name="enrich")
    Graph-->>CB: on_chain_end / handleChainEnd (duration_ms)
    CB-->>Sink: Structured JSON log with correlation_id + run_id
```

---

## 3. Python Implementation
> **Setup:** Local `stream_mode="debug"` and `BaseCallbackHandler` run offline; cloud LangSmith export (`LANGSMITH_TRACING=true`) is unverified (requires external service / API key).

```python
from __future__ import annotations

import json
import time
from typing import Any, TypedDict
from uuid import UUID

from langchain_core.callbacks import BaseCallbackHandler
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph


class StructuredLogCallback(BaseCallbackHandler):
    def __init__(self, correlation_id: str) -> None:
        self.correlation_id = correlation_id
        self.starts: dict[UUID, float] = {}
        self.events: list[dict[str, Any]] = []

    def on_chain_start(
        self,
        serialized: dict[str, Any],
        inputs: dict[str, Any],
        *,
        run_id: UUID,
        tags: list[str] | None = None,
        metadata: dict[str, Any] | None = None,
        **kwargs: Any,
    ) -> None:
        self.starts[run_id] = time.perf_counter()
        self.events.append({
            "event": "chain_start",
            "correlation_id": self.correlation_id,
            "run_id": str(run_id),
            "node": (metadata or {}).get("langgraph_node", "graph"),
        })

    def on_chain_end(
        self,
        outputs: dict[str, Any],
        *,
        run_id: UUID,
        metadata: dict[str, Any] | None = None,
        **kwargs: Any,
    ) -> None:
        elapsed_ms = round((time.perf_counter() - self.starts.pop(run_id, time.perf_counter())) * 1000, 2)
        self.events.append({
            "event": "chain_end",
            "correlation_id": self.correlation_id,
            "run_id": str(run_id),
            "node": (metadata or {}).get("langgraph_node", "graph"),
            "duration_ms": elapsed_ms,
        })


class ObsState(TypedDict):
    query: str
    answer: str


def enrich(state: ObsState) -> dict:
    return {"answer": f"processed:{state['query']}"}


builder = StateGraph(ObsState)
builder.add_node("enrich", enrich)
builder.add_edge(START, "enrich")
builder.add_edge("enrich", END)
graph = builder.compile(checkpointer=InMemorySaver())

cb = StructuredLogCallback(correlation_id="req-9f8e7d")
debug_steps: list[tuple[int, str, str]] = []

for event in graph.stream(
    {"query": "latency-check", "answer": ""},
    config={
        "configurable": {"thread_id": "obs-1"},
        "callbacks": [cb],
        "metadata": {
            "correlation_id": "req-9f8e7d",
            "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
        },
    },
    stream_mode="debug",
):
    debug_steps.append((event["step"], event["type"], event["payload"].get("name", "")))

print("Debug stream events:", debug_steps)
print("Callback JSON log sample:", json.dumps(cb.events[:2]))
```

**Observed Output (Python, scratch-verified for local debug & callbacks; cloud LangSmith/OTel exporter unverified: requires external service):**
```text
Debug stream events: [(-1, 'checkpoint', ''), (0, 'checkpoint', ''), (1, 'task', 'enrich'), (1, 'task_result', 'enrich'), (1, 'checkpoint', '')]
Callback JSON log sample: [{"event": "chain_start", "correlation_id": "req-9f8e7d", "run_id": "01a27425-4605-7511-a9a1-e6e9c66e5c72", "node": "graph"}, {"event": "chain_start", "correlation_id": "req-9f8e7d", "run_id": "01a27425-4614-75de-aee0-ff68a36d0484", "node": "enrich"}]
```

---

## 4. TypeScript Implementation
> **Setup:** Local `streamMode: "debug"` and `BaseCallbackHandler` run offline; cloud LangSmith export is unverified (requires external service / API key).

```typescript
import { BaseCallbackHandler } from "@langchain/core/callbacks/base";
import { Annotation, END, MemorySaver, START, StateGraph } from "@langchain/langgraph";

class StructuredLogCallback extends BaseCallbackHandler {
  name = "StructuredLogCallback";
  private starts = new Map<string, number>();
  private correlationId: string;
  events: Array<Record<string, unknown>> = [];

  constructor(correlationId: string) {
    super();
    this.correlationId = correlationId;
  }

  handleChainStart(
    _chain: unknown,
    _inputs: unknown,
    runId: string,
    _parentRunId?: string,
    _tags?: string[],
    metadata?: Record<string, unknown>
  ) {
    this.starts.set(runId, performance.now());
    this.events.push({
      event: "chain_start",
      correlation_id: this.correlationId,
      run_id: runId,
      node: metadata?.langgraph_node ?? "graph",
    });
  }

  handleChainEnd(
    _outputs: unknown,
    runId: string,
    _parentRunId?: string,
    _tags?: string[],
    metadata?: Record<string, unknown>
  ) {
    const start = this.starts.get(runId) ?? performance.now();
    this.starts.delete(runId);
    this.events.push({
      event: "chain_end",
      correlation_id: this.correlationId,
      run_id: runId,
      node: metadata?.langgraph_node ?? "graph",
      duration_ms: Number((performance.now() - start).toFixed(2)),
    });
  }
}

const ObsState = Annotation.Root({
  query: Annotation<string>(),
  answer: Annotation<string>(),
});

const enrich = (state: typeof ObsState.State) => ({ answer: `processed:${state.query}` });

const graph = new StateGraph(ObsState)
  .addNode("enrich", enrich)
  .addEdge(START, "enrich")
  .addEdge("enrich", END)
  .compile({ checkpointer: new MemorySaver() });

const cb = new StructuredLogCallback("req-9f8e7d");
const debugSteps: Array<[number, string, string]> = [];

const stream = await graph.stream(
  { query: "latency-check", answer: "" },
  {
    configurable: { thread_id: "obs-1" },
    callbacks: [cb],
    metadata: {
      correlation_id: "req-9f8e7d",
      traceparent: "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
    },
    streamMode: "debug",
  }
);

for await (const event of stream) {
  debugSteps.push([event.step, event.type, (event.payload as { name?: string })?.name ?? ""]);
}

console.log("Debug stream events:", debugSteps);
console.log("Callback JSON log sample:", JSON.stringify(cb.events.slice(0, 2)));
```

**Observed Output (TypeScript, scratch-verified for local debug & callbacks; cloud LangSmith/OTel exporter unverified: requires external service):**
```text
Debug stream events: [
  [ -1, 'checkpoint', '' ],
  [ 0, 'checkpoint', '' ],
  [ 1, 'task', 'enrich' ],
  [ 1, 'task_result', 'enrich' ],
  [ 1, 'checkpoint', '' ]
]
Callback JSON log sample: [{"event":"chain_start","correlation_id":"req-9f8e7d","run_id":"01a27426-7e5d-70cd-96e5-e86ca92df32b","node":"graph"},{"event":"chain_start","correlation_id":"req-9f8e7d","run_id":"01a27426-7e80-74da-b777-5a2434c9f185","node":"__start__"}]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Callback Base Class** | `BaseCallbackHandler` (`langchain_core.callbacks`) | `BaseCallbackHandler` (`@langchain/core/callbacks/base`) | Methods are `on_chain_start` (Py) vs `handleChainStart` (TS). |
| **Debug Stream Option** | `stream_mode="debug"` | `{ streamMode: "debug" }` | Both emit `checkpoint`, `task`, and `task_result` payloads with `step` numbers. |
| **Node Name Metadata** | `metadata.get("langgraph_node")` | `metadata?.langgraph_node` | Root graph run has no `langgraph_node`; TS also emits `__start__`. |
| **Feature Parity** | Full | Full | Identical correlation ID propagation via `config.metadata`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep trace export behind a `TelemetrySink` (`Protocol` / `interface`)—your `BaseCallbackHandler` emits normalized events to stdout JSON in local dev, OpenTelemetry OTLP in self-hosted prod, or LangSmith when `LANGSMITH_TRACING=true`.
- **Caching & Queues:** Never block the graph's hot path on synchronous HTTP trace exports; buffer spans and flush asynchronously or via a Redis-backed telemetry worker.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Logging raw `inputs` / `outputs` in callbacks | Both | PII, user prompts, or tokens leak into centralized log aggregators | Log `run_id`, `correlation_id`, `langgraph_node`, and `duration_ms`; redact or sample payloads. |
| Leaving `stream_mode="debug"` enabled in production APIs | Both | High serialization overhead because every checkpoint snapshot is emitted | Use `stream_mode="updates"` or `"messages"` in prod; reserve `"debug"` for staging/diagnostics. |
| Using TS parameter properties (`constructor(private id: string)`) with Node `--experimental-strip-types` | TypeScript | `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` at runtime | Declare class fields explicitly and assign them inside the constructor body. |
| Missing `correlation_id` in `config["metadata"]` | Both | Impossible to join HTTP gateway logs with LangGraph node traces | Inject `correlation_id` and `traceparent` at the API entrypoint for every `invoke`/`stream` call. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Running multi-node or tool-calling graphs in staging/production where you need per-node latency, error attribution, and cross-service request correlation.
- **Avoid / Simplify When:** Running a quick local unit test—`pytest`/`vitest` assertions on state are faster and cleaner than attaching full telemetry sinks.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What does `stream_mode="debug"` show that `stream_mode="updates"` does not?</summary>

- **Concise Answer:** `stream_mode="debug"` emits internal superstep lifecycle events (`checkpoint`, `task`, `task_result`) with step numbers (`-1`, `0`, `1`, ...), whereas `"updates"` only emits node output deltas.
- **Go Deeper:** Inspecting `checkpoint` vs `task` events helps pinpoint whether latency occurred inside a node or during checkpointer serialization.
- **Common Trap:** Streaming `"debug"` directly to end-user clients, which exposes internal state and increases bandwidth.
</details>

<details>
<summary>2. [Intermediate] How do you correlate a LangGraph execution with an upstream HTTP request and OpenTelemetry span?</summary>

- **Concise Answer:** Pass `correlation_id` and W3C `traceparent` in `config["metadata"]` at the graph entrypoint, then read `metadata` inside your `BaseCallbackHandler` (and LangSmith/OTel span attributes).
- **Go Deeper:** LangGraph automatically propagates `config["metadata"]` down to child nodes and LLM calls, giving every node log the same `correlation_id`.
- **Common Trap:** Storing `correlation_id` only in Python/TS local variables instead of `config["metadata"]`, which breaks correlation across async/parallel `Send` branches.
</details>

<details>
<summary>3. [Advanced] Why should callback handlers avoid synchronous I/O inside `on_chain_start` / `handleChainStart`?</summary>

- **Concise Answer:** Callbacks execute on the graph's execution path; blocking HTTP calls inside callbacks directly inflate per-node latency and can stall the event loop.
- **Go Deeper:** Use non-blocking in-memory ring buffers or batching exporters (like OTel `BatchSpanProcessor` or LangSmith's background thread) so telemetry never slows down the agent.
- **Common Trap:** Calling `requests.post(...)` synchronously inside `on_chain_end` for every node in a 10-step agent loop.
</details>

---

## 10. Further Reading
- [LangGraph Python Streaming & Debug Mode](https://langchain-ai.github.io/langgraph/concepts/streaming/)
- [LangSmith Tracing Docs](https://docs.smith.langchain.com/)

---

**Navigation:** [Prev: Evaluating Agent Trajectories](./01-evaluating-agent-trajectories.md) | [Module Index](./README.md) | [Next: Reliability](./03-reliability.md)
