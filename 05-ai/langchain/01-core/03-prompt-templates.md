# Prompt Templates (Dual-Language Framework Note)

> Composable `ChatPromptTemplate`, dynamic conversation history via `MessagesPlaceholder`, and pre-bound `.partial()` variables in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./00-messages-and-content-blocks.md`](./00-messages-and-content-blocks.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS / 24, TS 5.x+ |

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
- **What It Is:**
  - `ChatPromptTemplate`: A `Runnable` that transforms a dictionary/object of input variables into a `PromptValue` (a typed sequence of `SystemMessage`, `HumanMessage`, `AIMessage`, etc.).
  - `MessagesPlaceholder`: A named slot inside a `ChatPromptTemplate` that expands into a variable-length list of prior messages (e.g., conversation `history` or `agent_scratchpad`).
  - **Partial Variables (`.partial()`):** Pre-fills a subset of template variables (or dynamic callables like `date` / `lang`) so callers only supply the remaining variables at `.invoke()` time.
- **Why It Exists:** Raw string f-strings / template literals break role boundaries, invite prompt-injection collisions when user text contains `{braces}`, and cannot cleanly inject variable-length message histories. `ChatPromptTemplate` is also a `Runnable`, so it composes directly with chat models (`prompt | model` / `prompt.pipe(model)`).
- **Setup Reference:** Shared fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    In["Input Dict/Object ({ role, history, question })"] --> Partial["ChatPromptTemplate (.partial lang)"]
    Partial --> PV["PromptValue (System + History Messages + Human)"]
    PV --> Model["BaseChatModel (Fake / Live)"]
    Model --> Out["AIMessage"]
```

---

## 3. Python Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a {role} assistant. Language: {lang}."),
    MessagesPlaceholder("history"),
    ("human", "{question}"),
]).partial(lang="Python")

model = GenericFakeChatModel(messages=iter([AIMessage(content="Use list comprehensions.")]))
chain = prompt | model

result = chain.invoke({
    "role": "senior",
    "history": [HumanMessage(content="Hi"), AIMessage(content="Hello!")],
    "question": "How do I transform a list?",
})

formatted_count = len(
    prompt.invoke({"role": "senior", "history": [], "question": "test"}).to_messages()
)
print("prompt formatted count:", formatted_count)
print("chain output:", result.content)
```

**Observed Output (Python, scratch-verified):**
```text
prompt formatted count: 2
chain output: Use list comprehensions.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses shared fake model conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { AIMessage, HumanMessage } from "@langchain/core/messages";
import { ChatPromptTemplate, MessagesPlaceholder } from "@langchain/core/prompts";
import { FakeListChatModel } from "@langchain/core/utils/testing";

const basePrompt = ChatPromptTemplate.fromMessages([
  ["system", "You are a {role} assistant. Language: {lang}."],
  new MessagesPlaceholder("history"),
  ["human", "{question}"],
]);
const prompt = await basePrompt.partial({ lang: "TypeScript" });

const model = new FakeListChatModel({ responses: ["Use .map() for immutable transforms."] });
const chain = prompt.pipe(model);

const result = await chain.invoke({
  role: "senior",
  history: [new HumanMessage("Hi"), new AIMessage("Hello!")],
  question: "How do I transform an array?",
});

const formatted = await prompt.invoke({ role: "senior", history: [], question: "test" });
console.log("prompt formatted count:", formatted.toChatMessages().length);
console.log("chain output:", result.content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
prompt formatted count: 2
chain output: Use .map() for immutable transforms.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Message Tuple Syntax** | `("system", "...")` | `["system", "..."]` | Python uses tuples; TS uses 2-element string arrays. |
| **`.partial()` Return** | Synchronous `ChatPromptTemplate` | `Promise<ChatPromptTemplate>` (`await basePrompt.partial(...)`) | Forgetting `await` on `.partial()` in TS is a common error. |
| **`PromptValue` Conversion** | `.to_messages()` | `.toChatMessages()` | Different method names when inspecting formatted messages. |
| **Feature Parity** | Full | Full | Both support `MessagesPlaceholder(..., optional=True)` / `{ optional: true }`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Version prompts as configuration/templates behind a `PromptRepository` (`Protocol` / `interface`) so prompt edits can be tested or loaded from LangSmith Prompt Hub without redeploying code.
- **Caching & Queues:** Compute cache keys on the *formatted* `PromptValue` (after `.partial()` and `MessagesPlaceholder` expansion) in Redis so identical rendered prompts hit cache even when constructed from different template wrappers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Unescaped `{` or `}` in system prompt examples (e.g., JSON samples) | Both | `KeyError` / `Error: Missing value for input` at format time | Escape literal braces as `{{` and `}}` in template strings. |
| Passing user-controlled text into the template *string* instead of a `{variable}` | Both | Template injection / `KeyError` if user types `{foo}` | Always pass untrusted user text as an input variable (`{question}`), never string-interpolated before `from_messages`. |
| Forgetting `await` on `basePrompt.partial(...)` | TypeScript | Runtime error: `prompt.pipe is not a function` | Always `await basePrompt.partial(...)` in TypeScript. |
| Omitting `optional=True` on `MessagesPlaceholder` when history may be omitted | Both | `KeyError` / missing input error when caller omits `history` | Pass `MessagesPlaceholder("history", optional=True)` (Python) or `new MessagesPlaceholder({ variableName: "history", optional: true })` (TS). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You have reusable multi-role prompts, dynamic conversation histories (`MessagesPlaceholder`), or want prompts to participate in `Runnable` composition (`prompt | model`) and LangSmith tracing.
- **Avoid / Simplify When:** Building dynamic agent loops with conditional message injection—prefer LangGraph state + plain message construction or `create_agent` middleware instead of fighting rigid template placeholders.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use ChatPromptTemplate with variables instead of Python f-strings or JS template literals?</summary>

- **Concise Answer:** `ChatPromptTemplate` preserves message roles (`SystemMessage`, `HumanMessage`, `MessagesPlaceholder`), prevents `{brace}` injection errors in user input, and implements the `Runnable` interface for `.invoke()`, `.batch()`, and `.stream()`.
- **Go Deeper:** Because it's a `Runnable`, LangSmith traces the exact template inputs and rendered messages separately.
- **Common Trap:** Pre-formatting with an f-string and then passing the result to `ChatPromptTemplate.from_template()`, which fails if the user input contains JSON braces.
</details>

<details>
<summary>2. [Intermediate] How does MessagesPlaceholder work, and what happens if the variable is missing?</summary>

- **Concise Answer:** `MessagesPlaceholder("history")` expects a list/array of `BaseMessage` objects and splices them into that exact position in the message list. By default it is required and raises an error if missing, unless `optional=True` / `{ optional: true }` is set.
- **Go Deeper:** It is essential for injecting trimmed or summarized chat history between the `SystemMessage` and the latest `HumanMessage`.
- **Common Trap:** Passing a plain string instead of a list of messages to `MessagesPlaceholder`.
</details>

<details>
<summary>3. [Advanced] When should you use .partial() with a callable vs passing values at invoke time?</summary>

- **Concise Answer:** Use `.partial()` when a variable is fixed for a specific chain instance (e.g., `lang="Python"`, `format_instructions`) or computed per-invocation (e.g., `lambda: datetime.now(UTC).isoformat()`), keeping the caller's input schema minimal.
- **Go Deeper:** In TypeScript, `.partial()` is async, so initialize partialized templates once during setup rather than per request.
- **Common Trap:** Binding request-scoped user IDs with `.partial()` on a shared singleton template—causing cross-request data leaks.
</details>

---

## 10. Further Reading
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 02 Model Parameters, Retries & Timeouts](./02-model-parameters-retries-and-timeouts.md) | [Module Index](./README.md) | [Next: 04 Runnables, LCEL & Where It Fits](./04-runnables-and-lcel-and-where-it-fits.md)
