# LangSmith Tracing & Datasets (Dual-Language Framework Note)

> Structured observability for LLM runs—capturing inputs, outputs, latency, tags, and `prompt_version` metadata locally or exporting to LangSmith for dataset-driven regression evaluation.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) + LangSmith (`langsmith`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md), [`../03-agents-and-tools/README.md`](../03-agents-and-tools/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (cloud LangSmith upload unverified: needs `LANGSMITH_API_KEY`) |
| **Python Baseline** | `langchain-core 1.9.4`, `langsmith 0.16.12`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, `langsmith 0.14.x`, Node `v24.11.1` |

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
- **What It Is:** Hierarchical execution tracing (`Run` trees of chains, model calls, and tool invocations) paired with curated input/reference-output **Datasets** for systematic evaluation.
- **Why It Exists:** Single-string logs cannot debug multi-step tool calls, prompt-template regressions, or token/latency spikes. Structured traces attach `tags` (e.g., `env:prod`, `feature:triage`) and `metadata` (e.g., `prompt_version`, `tenant_id`) to every span, and interesting production failures can be promoted directly into evaluation datasets.
- **Setup Reference:** Environment variables (`LANGSMITH_TRACING`, `LANGSMITH_API_KEY`, `MODEL_NAME`) and shared fake models live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application / Agent
    participant CB as Callback / Trace Recorder
    participant Port as TraceExporter Port
    participant LS as LangSmith Cloud (Optional)

    App->>CB: invoke(input, { tags, metadata })
    CB->>CB: Record run_id, start/end, outputs
    alt LANGSMITH_TRACING=false (Offline / CI)
        CB->>Port: Emit to local recorder / stdout
    else LANGSMITH_TRACING=true (Staging / Prod)
        CB->>Port: Batch async upload
        Port->>LS: POST /runs & dataset examples
    end
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` and `BaseCallbackHandler` per [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md). Set `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY` to export to LangSmith Cloud (cloud upload **unverified (needs `LANGSMITH_API_KEY`)**).

```python
import os
from langchain_core.callbacks import BaseCallbackHandler
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langsmith import traceable

os.environ["LANGSMITH_TRACING"] = "false"  # Set "true" + LANGSMITH_API_KEY for cloud export


class LocalTraceRecorder(BaseCallbackHandler):
    def __init__(self) -> None:
        self.events: list[dict[str, str]] = []

    def on_chat_model_start(self, serialized, messages, *, run_id, tags=None, metadata=None, **kwargs):
        self.events.append({
            "event": "chat_model_start",
            "run_id": str(run_id),
            "tags": ",".join(tags or []),
            "prompt_version": str((metadata or {}).get("prompt_version", "unknown")),
        })

    def on_llm_end(self, response, *, run_id, **kwargs):
        text = response.generations[0][0].text
        self.events.append({"event": "llm_end", "run_id": str(run_id), "output": text})


@traceable(name="support_triage", run_type="chain")
def run_triage(question: str, prompt_version: str) -> str:
    recorder = LocalTraceRecorder()
    model = FakeListChatModel(responses=["billing"])
    reply = model.invoke(
        [HumanMessage(content=question)],
        config={
            "callbacks": [recorder],
            "tags": ["env:test", "feature:triage"],
            "metadata": {"prompt_version": prompt_version},
        },
    )
    print("Captured local trace events:", len(recorder.events))
    for ev in recorder.events:
        print(" ", ev)
    return str(reply.content)


result = run_triage("Why was I charged twice?", prompt_version="v1.2")
print("Triage output:", result)
```

**Observed Output (Python, scratch-verified):**
```text
Captured local trace events: 2
  {'event': 'chat_model_start', 'run_id': '01a2737d-023a-72f7-a553-eaf422a32603', 'tags': 'env:test,feature:triage', 'prompt_version': 'v1.2'}
  {'event': 'llm_end', 'run_id': '01a2737d-023a-72f7-a553-eaf422a32603', 'output': 'billing'}
Triage output: billing
```

> **Dataset Upload Note (Python):** `Client().create_dataset(...)` and `Client().create_examples(...)` push curated inputs/reference outputs to LangSmith Cloud — **unverified (needs `LANGSMITH_API_KEY`)**.

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` and `BaseCallbackHandler` per [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md). Wrapping functions with `traceable` from `langsmith/traceable` and uploading datasets via `Client` from `langsmith` requires `LANGSMITH_API_KEY` (**unverified (needs `LANGSMITH_API_KEY`)**).

```typescript
import { BaseCallbackHandler } from "@langchain/core/callbacks/base";
import { HumanMessage } from "@langchain/core/messages";
import { FakeListChatModel } from "@langchain/core/utils/testing";

class LocalTraceRecorder extends BaseCallbackHandler {
  name = "LocalTraceRecorder";
  events: Array<Record<string, string>> = [];

  async handleChatModelStart(
    _llm: unknown,
    _messages: unknown,
    runId: string,
    _parentRunId?: string,
    _extraParams?: Record<string, unknown>,
    tags?: string[],
    metadata?: Record<string, unknown>
  ): Promise<void> {
    this.events.push({
      event: "chat_model_start",
      runId,
      tags: (tags ?? []).join(","),
      promptVersion: String(metadata?.prompt_version ?? "unknown"),
    });
  }

  async handleLLMEnd(output: { generations: Array<Array<{ text: string }>> }, runId: string): Promise<void> {
    const text = output.generations[0]?.[0]?.text ?? "";
    this.events.push({ event: "llm_end", runId, output: text });
  }
}

async function runTriage(question: string, promptVersion: string): Promise<string> {
  const recorder = new LocalTraceRecorder();
  const model = new FakeListChatModel({ responses: ["billing"] });
  const reply = await model.invoke([new HumanMessage(question)], {
    callbacks: [recorder],
    tags: ["env:test", "feature:triage"],
    metadata: { prompt_version: promptVersion },
  });
  console.log("Captured local trace events:", recorder.events.length);
  for (const ev of recorder.events) {
    console.log(" ", JSON.stringify(ev));
  }
  return String(reply.content);
}

runTriage("Why was I charged twice?", "v1.2").then((res) => {
  console.log("Triage output:", res);
});
```

**Observed Output (TypeScript, scratch-verified):**
```text
Captured local trace events: 2
  {"event":"chat_model_start","runId":"01a2737d-47af-773d-be08-03808c9e6b21","tags":"env:test,feature:triage","promptVersion":"v1.2"}
  {"event":"llm_end","runId":"01a2737d-47af-773d-be08-03808c9e6b21","output":"billing"}
Triage output: billing
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Function Wrapper** | `@traceable` decorator (`langsmith`) | `traceable(fn, opts)` wrapper (`langsmith/traceable`) | TS has no runtime decorators in standard ESM without experimental flags; use function wrapping. |
| **Callback Hook Names** | `on_chat_model_start`, `on_llm_end` | `handleChatModelStart`, `handleLLMEnd` | Snake_case `on_*` in Python vs camelCase `handle*` in TS. |
| **Async Flushing** | Background thread flushes before process exit | Serverless/short-lived Node processes must call `await awaitAllCallbacks()` or `client.awaitPendingTraceBatches()` | Missing flush in AWS Lambda / Edge drops tail traces. |
| **Feature Parity** | Full | Full | Both SDKs support nested runs, tags, metadata, and dataset management. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep trace/dataset export behind a `TraceExporter` `Protocol` (Python) or `interface` (TypeScript) so unit tests use `LocalTraceRecorder` while production binds LangSmith or OpenTelemetry without changing business logic.
- **Caching & Queues:** Never block user HTTP responses waiting on trace or dataset uploads. LangSmith batches spans asynchronously; for heavy post-hoc LLM-as-judge scoring or dataset curation from production logs, enqueue jobs onto a Redis queue ([`04-background-jobs-with-redis-queues.md`](./04-background-jobs-with-redis-queues.md)).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Logging unredacted PII in trace inputs | Both | Emails/SSNs/API keys persisted in cloud trace store | Apply PII redaction middleware before model calls and configure LangSmith `hide_inputs` / anonymizers. |
| Missing `awaitAllCallbacks()` in serverless | TypeScript | Traces disappear intermittently on short-lived requests | Flush pending callbacks/trace batches before returning from serverless handlers. |
| Omitting `prompt_version` / `tags` | Both | Cannot compare v1 vs v2 regressions in LangSmith | Always pass `tags` and `metadata: {"prompt_version": ...}` via `RunnableConfig`. |
| Tracing 100% of high-volume health checks | Both | Excessive trace volume and noisy dashboards | Filter health checks or sample high-QPS endpoints (`LANGSMITH_TRACING_SAMPLING_RATE`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Debugging multi-step tool/agent loops, comparing prompt versions side by side, or building regression datasets from real user queries.
- **Avoid / Simplify When:** Running deterministic unit tests in CI (disable cloud tracing with `LANGSMITH_TRACING=false` and use local callbacks or [`01-offline-evals-and-regression-tests.md`](./01-offline-evals-and-regression-tests.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `tags` and `metadata` in a LangChain trace?</summary>

- **Concise Answer:** `tags` are flat string labels (e.g., `env:prod`, `feature:triage`) optimized for filtering, whereas `metadata` is a key-value map (e.g., `{"prompt_version": "v1.2", "tenant_id": "t-9"}`) for structured context.
- **Go Deeper:** Both are passed in `RunnableConfig` and automatically propagate down to child runs (retrievers, chat models, tools).
- **Common Trap:** Putting high-cardinality IDs (like `request_id` or `user_id`) into `tags` instead of `metadata`, which pollutes tag indexes.
</details>

<details>
<summary>2. [Intermediate] How do you prevent tracing from slowing down or failing a production API?</summary>

- **Concise Answer:** LangChain/LangSmith trace exporters batch spans asynchronously in the background and fail open if the trace collector is unreachable.
- **Go Deeper:** In serverless environments (Lambda/Cloudflare/Vercel), background threads/promises freeze after response return, so you must explicitly await pending trace batches (`awaitAllCallbacks()`) with a short timeout.
- **Common Trap:** Writing synchronous HTTP calls inside custom `BaseCallbackHandler` methods, which blocks the model's hot path.
</details>

<details>
<summary>3. [Advanced] How do you turn a production bug into a repeatable regression test using LangSmith?</summary>

- **Concise Answer:** Filter the failed trace by `run_id` or `tags`, add its input and corrected expected output as an example in a versioned LangSmith Dataset, and run evaluators against that dataset on every prompt/model change.
- **Go Deeper:** Pair cloud dataset evals with fast offline fixture tests in `pytest`/`vitest` so deterministic regressions fail locally in milliseconds without API spend.
- **Common Trap:** Mutating a dataset in place without versioning, making historical experiment scores incomparable.
</details>

---

## 10. Further Reading
- [LangSmith Official Docs](https://docs.smith.langchain.com/)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Module Index](./README.md) | [Next: 01 Offline Evals & Regression Tests](./01-offline-evals-and-regression-tests.md)
