# Safe Code Execution (Dual-Language Framework Note)

> Isolate LLM-generated code behind container, microVM, or WASM sandbox boundaries with strict timeouts, disabled network egress, and output caps—never in-process `exec()`/`eval()`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [SQL & API Tools](./05-sql-and-api-tools.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models) |
| **Python Baseline** | `langchain >= 1.6.0`, `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `langchain >= 1.6.11`, `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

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
- **What It Is:** Executing untrusted, model-generated code inside a **hard isolation boundary** (microVM like Firecracker/E2B, rootless Docker container, or WASM/V8 isolate) with resource quotas.
- **Why In-Process `exec()` / `eval()` / Node `vm` Is Unsafe:**
  - **Python `exec()` / `eval()`:** Even with restricted `globals`, attackers escape via `().__class__.__mro__[1].__subclasses__()` to import `os` or `subprocess`, read `os.environ` secrets, or hang the GIL with `while True: pass`.
  - **Node.js `vm` module:** The official Node.js docs explicitly warn that `node:vm` is **not** a security mechanism—prototype chain escapes (`this.constructor.constructor("return process")()`) give full access to `process.env`, filesystem, and network.
- **Mandatory Sandbox Controls:**
  1. **Isolation Boundary:** Ephemeral container (`DockerExecutionPolicy` in LangChain Python `ShellToolMiddleware`), microVM (E2B / Firecracker), or WASM runtime.
  2. **Empty Environment & No Egress:** Strip host env vars (`env={}`) and disable outbound network (`--network=none`).
  3. **Resource & Output Caps:** Hard wall-clock timeout, CPU/memory/PID cgroup limits, and `stdout`/`stderr` byte truncation so a `print("A" * 10**9)` cannot OOM the agent or blow up the LLM context window.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Agent["Agent (create_agent / createAgent)"] --> Tool["Code Execution Tool"]
    Tool --> Port["CodeSandbox Interface"]
    Port -->|"Dev / Local"| Sub["Isolated Subprocess (timeout + empty env)"]
    Port -->|"Production"| VM["E2B MicroVM / Rootless Docker (--network=none)"]
    Sub --> Cap["Truncate stdout/stderr (max_bytes)"]
    VM --> Cap
    Cap --> Agent
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake-model pattern from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
> **Production Note:** In production Python LangChain, prefer `ShellToolMiddleware` with `DockerExecutionPolicy` or an external microVM (e.g., E2B) behind `CodeSandbox`; never use `HostExecutionPolicy` for untrusted code.

```python
import subprocess
import sys
from typing import Protocol

from langchain.agents import create_agent
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langchain_core.tools import tool


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):
        return self


class CodeSandbox(Protocol):
    def run(self, code: str, timeout_s: float = 2.0, max_bytes: int = 1024) -> str: ...


class SubprocessSandbox:
    """Isolated child process with empty env, timeout, and output cap (use Docker/E2B in prod)."""

    def run(self, code: str, timeout_s: float = 2.0, max_bytes: int = 1024) -> str:
        try:
            proc = subprocess.run(
                [sys.executable, "-I", "-c", code],
                capture_output=True,
                text=True,
                timeout=timeout_s,
                env={},
            )
            output = (proc.stdout or proc.stderr)[:max_bytes]
            return f"exit={proc.returncode} output={output.strip()}"
        except subprocess.TimeoutExpired:
            return f"error=timeout after {timeout_s}s"


sandbox: CodeSandbox = SubprocessSandbox()


@tool
def run_python(code: str) -> str:
    """Execute short Python snippet inside an isolated sandbox."""
    return sandbox.run(code, timeout_s=1.0, max_bytes=256)


print("Timeout test:", sandbox.run("while True: pass", timeout_s=0.3))

model = FakeToolChatModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[
                {"name": "run_python", "args": {"code": "print(sum([10, 20, 30]))"}, "id": "py_1"}
            ],
        ),
        AIMessage(content="The sum is 60."),
    ])
)
agent = create_agent(model, [run_python])
res = agent.invoke({"messages": [("user", "Sum 10, 20, 30")]})
print("Agent Sandbox reply:", res["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
Timeout test: error=timeout after 0.3s
Agent Sandbox reply: The sum is 60.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain` following [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { execFileSync } from "node:child_process";
import { createAgent, FakeToolCallingModel, tool } from "langchain";
import { z } from "zod";

interface CodeSandbox {
  run(code: string, timeoutMs?: number, maxBytes?: number): string;
}

class SubprocessSandbox implements CodeSandbox {
  run(code: string, timeoutMs = 2000, maxBytes = 1024): string {
    try {
      const stdout = execFileSync(process.execPath, ["-e", code], {
        timeout: timeoutMs,
        env: {},
        encoding: "utf8",
        maxBuffer: maxBytes * 4,
      });
      return `exit=0 output=${stdout.slice(0, maxBytes).trim()}`;
    } catch (err: unknown) {
      const e = err as { killed?: boolean; signal?: string; message?: string };
      if (e.killed || e.signal === "SIGTERM") {
        return `error=timeout after ${timeoutMs}ms`;
      }
      return `error=${e.message ?? "execution failed"}`.slice(0, maxBytes);
    }
  }
}

const sandbox: CodeSandbox = new SubprocessSandbox();

const runJs = tool(
  async ({ code }) => sandbox.run(code, 1000, 256),
  {
    name: "run_js",
    description: "Execute short JS snippet inside an isolated subprocess sandbox.",
    schema: z.object({ code: z.string() }),
  }
);

console.log("Timeout test:", sandbox.run("while (true) {}", 300));

const model = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "run_js", args: { code: "console.log([10,20,30].reduce((a,b)=>a+b,0))" }, id: "js_1" }],
    [],
  ],
});
const agent = createAgent({ model, tools: [runJs] });
const res = await agent.invoke({
  messages: [{ role: "user", content: "Sum 10, 20, 30" }],
});
console.log("Agent Sandbox reply:", res.messages[res.messages.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Timeout test: error=timeout after 300ms
Agent Sandbox reply: Sum 10, 20, 30-Sum 10, 20, 30-exit=0 output=60
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Built-in Sandbox Middleware** | `ShellToolMiddleware` + `DockerExecutionPolicy` / `CodexSandboxExecutionPolicy` | Custom `tool` wrapping Docker/E2B/WASM SDK | Python ships first-party execution policies; TS wraps external sandbox SDKs |
| **In-Process Trap** | `exec()` / `eval()` | `eval()` / `new Function()` / `node:vm` | Both are trivially escapable; neither is a security boundary |
| **Subprocess Isolation** | `subprocess.run([sys.executable, "-I", ...], env={})` | `execFileSync(process.execPath, [...], { env: {} })` | Subprocess stops crashes/env leaks, but still shares host kernel/FS—use Docker/microVM in prod |
| **Feature Parity** | Full (plus built-in policies) | Full (via `CodeSandbox` adapter) | Both bind identically to `create_agent` / `createAgent` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define `CodeSandbox` (`Protocol` in Python, `interface` in TypeScript) with `run(code, timeout, max_bytes)`. Swap `SubprocessSandbox` (offline/unit tests) for `DockerSandbox` or `E2BSandbox` (production) without touching the agent or tool definition.
- **Caching & Queues:** For deterministic pure-function snippets, cache `(code_hash, runtime_version)` results in Redis. Route long-running batch jobs (>10s) to a Redis-backed worker queue and return a `job_id` instead of holding an HTTP/WebSocket connection open.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `exec()` / `eval()` with custom `__builtins__` | Python | Sandbox escape via `__subclasses__()` leaks `os` and secrets | Move execution out-of-process into Docker (`--network=none`) or a microVM |
| Using `node:vm` for untrusted LLM code | TypeScript | Escape via `this.constructor.constructor("return process")()` | Use `isolated-vm`, WASM, or a container/microVM |
| Inheriting `os.environ` / `process.env` in child process | Both | Generated code prints `OPENAI_API_KEY` or DB passwords | Always pass `env={}` and mount zero host secrets |
| Unbounded `stdout` / `stderr` | Both | Huge output OOMs worker or overflows LLM context window | Set `maxBuffer` / slice output to a strict `max_bytes` cap (e.g., 4 KB) |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Users need ad-hoc data analysis, chart generation, math verification, or AST transformations where enumerating fixed tools is impossible.
- **Avoid / Simplify When:** You only need arithmetic, JSON filtering, or SQL aggregation—use a safe expression evaluator (e.g., AST-restricted math parser) or parameterized SQL tool instead of a general code sandbox.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is Python's `exec(code, {"__builtins__": {}})` or Node's `node:vm` not safe for LLM-generated code?</summary>

- **Concise Answer:** Both run in the same OS process and share object prototypes/class hierarchies with the host runtime, allowing trivial escapes to `os`/`process` and offering no CPU/memory isolation.
- **Go Deeper:** In Python, `().__class__.__mro__[1].__subclasses__()` locates loaded wrapper classes to regain `import` or file access; in Node `vm`, `this.constructor.constructor("return process")()` escapes the context.
- **Common Trap:** Thinking a keyword blocklist (`if "import os" in code: raise`) makes `exec()` safe—string concatenation or `getattr` bypasses static checks easily.
</details>

<details>
<summary>2. [Intermediate] What are the four essential controls for a production code-execution sandbox?</summary>

- **Concise Answer:** Process/kernel isolation (container/microVM/WASM), disabled network egress, strict CPU/memory/timeout limits, and empty environment variables with capped `stdout`/`stderr`.
- **Go Deeper:** Egress blocking prevents SSRF and secret exfiltration; PID/memory cgroups stop fork bombs (`:(){ :|:& };:`); output truncation protects the agent's context window from token explosion.
- **Common Trap:** Running Docker with default bridge networking or mounting the host Docker socket (`/var/run/docker.sock`) inside the sandbox.
</details>

<details>
<summary>3. [Advanced] How do you keep a code-execution tool swappable between local CI tests and production microVMs?</summary>

- **Concise Answer:** Wrap the runtime behind a `CodeSandbox` `Protocol` (Python) or `interface` (TypeScript) injected into the `@tool` / `tool` factory.
- **Go Deeper:** CI tests can use a deterministic `FakeSandbox` or `SubprocessSandbox` with no external services, while staging/production binds `E2BSandbox` or `DockerExecutionPolicy` via environment configuration.
- **Common Trap:** Hardcoding E2B or Docker client calls inside the `@tool` function, making offline unit tests impossible.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Middleware & Execution Policies](https://docs.langchain.com/)

---

**Navigation:** [Prev: SQL & API Tools](./05-sql-and-api-tools.md) | [Module Index](./README.md) | [Next: Memory & State (Link to LangGraph)](./07-memory-and-state-link-to-langgraph.md)
