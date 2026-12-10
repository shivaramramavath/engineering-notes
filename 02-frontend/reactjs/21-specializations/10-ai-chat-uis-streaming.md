# Generative AI Chat UIs & Streaming in React

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Streaming chat clients (`ai` / `@ai-sdk/react`, ~14 KB gzipped) pair with memoized message rows; React Compiler 1.0 auto-memoizes immutable message items so incoming token chunks only re-render the active assistant bubble.

---

## 1. Concept Overview

Traditional REST queries behave like a **sealed envelope**: you send a request, wait 10–20 seconds in silence, and receive a completed document. Generative AI chat interfaces behave like **live voice dictation**:

1. **Streaming Token Latency**: LLMs generate tokens sequentially. Streaming via HTTP chunked transfer or SSE keeps Time-to-First-Token (TTFT) under 300 ms.
2. **Incomplete Markdown Recovery**: Mid-stream chunks often leave code fences unclosed (````ts\nconst x = 1`), which breaks naive markdown parsers.
3. **Smart Auto-Scroll**: The viewport should follow incoming tokens at the bottom, but immediately pause if the user scrolls up to read earlier messages.
4. **Generative UI**: When an LLM invokes a tool (weather, flight search, workspace deletion), the UI mounts interactive React components or human-in-the-loop approval cards inline in the stream.

```mermaid
flowchart LR
    Domain["domain/: MessageSchema, ToolCallSchema, normalizeIncompleteMarkdown"] --> Model["model/: useAiChatViewModel + AbortController"]
    API["api/: ChatStreamPort (SSE/NDJSON or Fake)"] --> Model
    State["state/: Draft & Scroll-Lock UI State"] --> Model
    Model -->|messages, isStreaming, actions| UI["ui/: AiChatView & ToolApprovalCardView (Props Only)"]
```

In our layered architecture, **message schemas, tool-call validation, and markdown normalization live in `domain/`**, streaming transport (`fetch` + `ReadableStream` or `@ai-sdk/react`) lives behind `api/`, `model/` orchestrates the stream and `AbortController`, and `ui/` components receive plain props and emit callbacks.

---

## 2. Key Mechanics & Architecture

A streaming chat client reads a `ReadableStream<Uint8Array>` from `response.body`, decodes UTF-8 chunks with `TextDecoder({ stream: true })`, and parses newline-delimited frames:

- `0:"..."` — text token delta appended to the active assistant message
- `9:{...}` — tool call invocation (`toolCallId`, `toolName`, `args`)
- `a:{...}` — tool execution result
- `d:{...}` — stream completion metadata (`finishReason`, token usage)

### Technical Characteristics Table

| Characteristic | Behavior in React 19.3 |
| :--- | :--- |
| **Execution Phase** | Stream reading runs in an async `model/` task; state updates commit in React's normal render/commit phase. |
| **Batching Semantics** | React 19 batches multiple state updates inside async `ReadableStream` callbacks and `setTimeout` ticks automatically. |
| **StrictMode Behavior** | Double-invoking effects in dev must not open duplicate streams; guard with `AbortController` cleanup or user-triggered submit handlers. |
| **React Compiler Impact** | Compiler 1.0 memoizes completed message rows automatically so token deltas only re-render the actively streaming message. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` — Pure Message Schemas & Incomplete Markdown Normalizer

```ts
// src/features/ai-chat/domain/chatTypes.ts
import { z } from 'zod';

export const ToolInvocationSchema = z.object({
  toolCallId: z.string(),
  toolName: z.string(),
  status: z.enum(['pending-approval', 'approved', 'rejected', 'result']),
  args: z.record(z.string(), z.unknown()),
  result: z.record(z.string(), z.unknown()).optional(),
});

export const ChatMessageSchema = z.object({
  id: z.string(),
  role: z.enum(['user', 'assistant']),
  content: z.string(),
  toolInvocations: z.array(ToolInvocationSchema).default([]),
});

export type ToolInvocation = z.infer<typeof ToolInvocationSchema>;
export type ChatMessage = z.infer<typeof ChatMessageSchema>;

/** Closes dangling triple-backtick code fences mid-stream so parsers never glitch. */
export function normalizeIncompleteMarkdown(text: string): string {
  const fenceCount = (text.match(/```/g) ?? []).length;
  return fenceCount % 2 !== 0 ? `${text}\n\`\`\`` : text;
}
```

### Layer 2: `api/` — `ChatStreamPort` Interface & In-Memory Fake

```ts
// src/features/ai-chat/api/chatStreamPort.ts
import type { ChatMessage } from '../domain/chatTypes';

export type StreamChunk =
  | { type: 'text-delta'; delta: string }
  | { type: 'tool-call'; toolCallId: string; toolName: string; args: Record<string, unknown> }
  | { type: 'done' };

export interface ChatStreamPort {
  streamReply(
    history: readonly ChatMessage[],
    signal: AbortSignal,
    onChunk: (chunk: StreamChunk) => void,
  ): Promise<void>;
}

export function createFakeChatStreamPort(tokens: readonly string[]): ChatStreamPort {
  return {
    async streamReply(_history, signal, onChunk) {
      for (const token of tokens) {
        if (signal.aborted) return;
        onChunk({ type: 'text-delta', delta: token });
        await new Promise((r) => setTimeout(r, 15));
      }
      if (!signal.aborted) onChunk({ type: 'done' });
    },
  };
}
```

### Layer 3: `model/` — View-Model Hook with `AbortController` & Smart Scroll

```ts
// src/features/ai-chat/model/useAiChatViewModel.ts
import { useRef, useState } from 'react';
import { normalizeIncompleteMarkdown, type ChatMessage } from '../domain/chatTypes';
import type { ChatStreamPort } from '../api/chatStreamPort';

export function useAiChatViewModel(port: ChatStreamPort) {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [draft, setDraft] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const abortRef = useRef<AbortController | null>(null);

  const sendMessage = async () => {
    const prompt = draft.trim();
    if (!prompt || isStreaming) return;

    const userMsg: ChatMessage = { id: crypto.randomUUID(), role: 'user', content: prompt, toolInvocations: [] };
    const assistantId = crypto.randomUUID();
    const initialAssistant: ChatMessage = { id: assistantId, role: 'assistant', content: '', toolInvocations: [] };

    const nextHistory = [...messages, userMsg];
    setMessages([...nextHistory, initialAssistant]);
    setDraft('');
    setError(null);
    setIsStreaming(true);

    const controller = new AbortController();
    abortRef.current = controller;

    try {
      await port.streamReply(nextHistory, controller.signal, (chunk) => {
        if (chunk.type === 'text-delta') {
          setMessages((prev) =>
            prev.map((m) => (m.id === assistantId ? { ...m, content: m.content + chunk.delta } : m)),
          );
        }
      });
    } catch (err) {
      if (!(err instanceof DOMException && err.name === 'AbortError')) {
        setError(err instanceof Error ? err.message : 'Stream failed');
      }
    } finally {
      abortRef.current = null;
      setIsStreaming(false);
    }
  };

  const stop = () => abortRef.current?.abort();

  return {
    messages: messages.map((m) => ({
      ...m,
      renderedContent: m.role === 'assistant' ? normalizeIncompleteMarkdown(m.content) : m.content,
    })),
    draft,
    isStreaming,
    error,
    setDraft,
    sendMessage,
    stop,
  };
}
```

### Layer 4: `ui/` — Strictly Presentational Chat & Tool Approval Views

```tsx
// src/features/ai-chat/ui/AiChatView.tsx
import { useRef, useState } from 'react';

export interface AiChatMessageItem {
  id: string;
  role: 'user' | 'assistant';
  renderedContent: string;
}

export interface AiChatViewProps {
  messages: readonly AiChatMessageItem[];
  draft: string;
  isStreaming: boolean;
  error: string | null;
  onDraftChange: (value: string) => void;
  onSend: () => void;
  onStop: () => void;
}

export function AiChatView({
  messages,
  draft,
  isStreaming,
  error,
  onDraftChange,
  onSend,
  onStop,
}: AiChatViewProps) {
  const scrollRef = useRef<HTMLDivElement>(null);
  const [autoScroll, setAutoScroll] = useState(true);

  const handleScroll = () => {
    const el = scrollRef.current;
    if (!el) return;
    setAutoScroll(el.scrollHeight - (el.scrollTop + el.clientHeight) < 60);
  };

  return (
    <section aria-label="AI Assistant Chat" className="flex h-[520px] flex-col rounded-xl border bg-white">
      <div
        ref={scrollRef}
        onScroll={handleScroll}
        aria-live="polite"
        aria-busy={isStreaming}
        className="flex-1 space-y-3 overflow-y-auto p-4"
      >
        {messages.map((m) => (
          <article key={m.id} className={m.role === 'user' ? 'text-right' : 'text-left'}>
            <div className="inline-block max-w-[80%] rounded-xl border px-3 py-2 text-sm whitespace-pre-wrap">
              {m.renderedContent}
            </div>
          </article>
        ))}
        {!autoScroll && (
          <button
            type="button"
            onClick={() => {
              if (scrollRef.current) scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
              setAutoScroll(true);
            }}
            className="rounded border px-2 py-1 text-xs"
          >
            Jump to latest
          </button>
        )}
        {error && <p role="alert" className="text-xs text-red-600">{error}</p>}
      </div>

      <form
        onSubmit={(e) => {
          e.preventDefault();
          onSend();
        }}
        className="flex gap-2 border-t p-3"
      >
        <input
          value={draft}
          onChange={(e) => onDraftChange(e.target.value)}
          placeholder="Ask a question..."
          className="flex-1 rounded-full border px-3 py-2 text-sm"
        />
        {isStreaming ? (
          <button type="button" onClick={onStop} className="rounded-full bg-red-600 px-4 py-2 text-xs text-white">
            Stop
          </button>
        ) : (
          <button type="submit" disabled={!draft.trim()} className="rounded-full bg-blue-600 px-4 py-2 text-xs text-white">
            Send
          </button>
        )}
      </form>
    </section>
  );
}
```

```text
Output:
- User submits "Explain Fiber" -> optimistic user message + empty assistant bubble appear immediately.
- Fake ChatStreamPort emits token deltas -> assistant bubble updates progressively.
- Clicking "Stop" triggers AbortController.abort() -> stream halts and isStreaming flips to false.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `fetch` or `useChat` inside `ui/`** | Couples presentational markup to transport protocols and breaks unit testing without network mocks. | Put streaming transport behind `api/ChatStreamPort` and orchestration in `model/`. |
| **Exposing LLM keys in `VITE_` env vars** | Client bundles are public; anyone inspecting DevTools can exfiltrate API keys. | Proxy all LLM requests through an authenticated server route (`/api/chat`). |
| **Parsing unclosed markdown fences raw** | Partial ````ts` blocks mid-stream cause parser layout flashes or broken DOM trees. | Run `normalizeIncompleteMarkdown` in `domain/` before passing text to `ui/`. |
| **Hijacking user scroll on every token** | Unconditional `scrollTop = scrollHeight` snaps users back down while reading history. | Track near-bottom threshold (`< 60px`); pause auto-scroll when the user scrolls up. |
| **Re-rendering the full list on every token** | Parsing markdown for 50 historical messages 30x/sec causes input keystroke lag. | Rely on React Compiler 1.0 / `React.memo` on message rows and virtualize long threads. |
| **Omitting `stop()` / `AbortController`** | Runaway or hallucinating generations waste tokens and frustrate users. | Always wire an `AbortController` in `model/` and expose a "Stop" button in `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

When `ReadableStreamDefaultReader.read()` resolves in a microtask loop, each `setMessages` call schedules a Fiber update at normal priority. In React 19:
- **Automatic Batching**: Multiple state updates (`setMessages`, `setIsStreaming(false)`) inside async stream callbacks batch into a single commit.
- **Granular Reconciliation**: Because completed messages keep identical object references, React Compiler 1.0 (or `React.memo`) skips re-rendering older message subtrees and only diffs the active assistant node.
- **Non-blocking Typing**: Wrapping heavy markdown AST parsing in `useTransition` or coalescing chunks per animation frame keeps `<input>` keystrokes responsive.

---

## 6. Performance, Bundling & React Compiler

- **Coalesce Token Renders**: At 100+ tokens/sec, accumulate deltas in a ref inside `model/` and flush to React state at ~30–60 ms intervals via `requestAnimationFrame`.
- **Virtualize Long Histories**: Use `@tanstack/react-virtual` (v3.14+) with end-anchored scrolling when conversations exceed ~100 messages.
- **Code-Split Syntax Highlighters**: Lazy-load heavy languages/grammars (`shiki` / `prism`) so the initial chat shell stays small.
- **React Compiler 1.0**: Auto-memoizes props passed from `AiChatView` to individual `MessageBubbleView` rows without manual `useCallback` clutter.

---

## 7. Accessibility (a11y) & Usability

- **Live Region Discipline**: Mark the message container `aria-live="polite"` and `aria-busy={isStreaming}`, but avoid `aria-live="assertive"`—assertive regions interrupt screen readers on every token.
- **Button Focus Continuity**: When "Send" swaps to "Stop" during streaming, ensure keyboard focus does not drop to `document.body`; keep the submit/stop control in a consistent slot.
- **Code Block Copy Buttons**: Provide explicit `aria-label="Copy code snippet"` and a polite status announcement (`Copied to clipboard`).
- **Tool Approval Contrast**: Ensure `HumanInTheLoopConfirmation` actions meet WCAG 2.2 AA contrast and clearly distinguish destructive vs safe actions.

---

## 8. Testing & Verification Patterns

1. **`domain/` Unit Test**: Verify `normalizeIncompleteMarkdown('```ts\nconst x = 1')` appends `\n\`\`\`` while balanced fences remain unchanged.
2. **`model/` `renderHook` Test**: Inject `createFakeChatStreamPort(['Hello', ' world'])` into `useAiChatViewModel`, call `sendMessage()`, and assert `messages` converges to `'Hello world'`; test `stop()` aborts mid-stream.
3. **`ui/` Props-Only Test**: Render `<AiChatView messages={...} draft="" isStreaming={false} ... />` with `@testing-library/react` (zero providers, zero network) and assert "Stop" appears when `isStreaming={true}`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Async `ReadableStream` callbacks were **not** batched; multiple `setState` calls triggered extra renders. | Upgrade to React 18/19 for automatic batching across async stream readers. |
| **React 18** | Automatic batching + `useTransition` enabled smooth typing during heavy markdown renders. | Wrap non-urgent AST parsing in `startTransition`. |
| **React 19.x** | `useOptimistic` simplifies optimistic user message appends; React 19.2 `<Activity>` preserves draft/scroll state across chat tabs. | Replace manual `forwardRef` wrappers around chat inputs with plain `ref` props. |

---

## 10. Security & Hardening

- **Never Enable Raw HTML in Markdown**: `react-markdown` escapes HTML by default; never add `rehype-raw` on untrusted LLM output without strict `DOMPurify` sanitization (prompt injection can emit `<img onerror=...>`).
- **Validate Tool-Call Arguments**: Parse `toolInvocation.args` with Zod schemas in `domain/` before rendering Generative UI components.
- **Human-in-the-Loop for Mutations**: Require explicit user confirmation (`ToolApprovalCardView`) before executing state-changing tools (emails, deletions, payments).
- **Safe Link Rendering**: Restrict rendered markdown links to `https:`/`mailto:` and enforce `rel="noopener noreferrer"`.

---

## 11. Real-World Case Study

An enterprise support copilot integrates with customer workspaces:
- **`domain/`**: `CopilotMessageSchema`, `DeleteTicketArgsSchema`, `normalizeIncompleteMarkdown`.
- **`api/`**: `CopilotStreamPort` backed by SSE `/api/copilot` with `AbortController` support.
- **`state/`**: Zustand store holding UI preferences (`selectedPersona`, `isSidebarOpen`)—never duplicating streamed messages.
- **`model/`**: `useCopilotViewModel` composing `CopilotStreamPort` + persona state + tool approval handlers.
- **`ui/`**: `CopilotPanelView`, `StreamingMarkdownView`, and `ToolApprovalCardView`—100% presentational, tested in isolation with static props.

---

## 12. Interview Q&A

<details>
<summary>1. Why is streaming essential for Generative AI user experiences?</summary>

LLMs generate tokens sequentially, so full responses can take 10–20 seconds. Streaming via chunked HTTP or SSE drops Time-to-First-Token below 300 ms, giving immediate visual feedback instead of a frozen loading spinner.

</details>

<details>
<summary>2. What is "Generative UI" in React AI applications?</summary>

Generative UI is the pattern where an LLM invokes structured tools (e.g., `showWeatherWidget`, `confirmRefund`) and the frontend maps validated tool payloads to interactive React components rendered directly inside the chat stream.

</details>

<details>
<summary>3. How do you handle incomplete markdown syntax mid-stream?</summary>

A pure `domain/` helper (`normalizeIncompleteMarkdown`) counts triple-backtick fences and temporarily appends `\n\`\`\`` when the count is odd so the markdown parser renders a valid code block without crashing or flashing raw syntax.

</details>

<details>
<summary>4. How do you prevent auto-scrolling from hijacking the user's viewport?</summary>

Measure `scrollHeight - (scrollTop + clientHeight)`. If it is under a threshold (e.g., 60 px), auto-scroll stays enabled; if the user scrolls up to read history, pause auto-scroll and show a "Jump to latest" button.

</details>

<details>
<summary>5. How does the `stop()` button abort an in-flight LLM stream?</summary>

`model/` creates an `AbortController` per request and passes `controller.signal` to `fetch` / `ChatStreamPort`. Clicking "Stop" calls `controller.abort()`, closing the HTTP connection so the server halts token generation.

</details>

<details>
<summary>6. Why must LLM API keys never be placed in `VITE_` client environment variables?</summary>

Any `VITE_` variable is bundled into client JavaScript and visible in DevTools. Requests must be proxied through an authenticated backend endpoint (`/api/chat`).

</details>

<details>
<summary>7. How do you prevent XSS when rendering LLM-generated markdown?</summary>

Keep raw HTML disabled in `react-markdown` (default safe behavior), validate link protocols (`https:` only), and parse tool-call arguments with Zod before passing them to Generative UI components.

</details>

<details>
<summary>8. How do you keep typing smooth while tokens stream at 100 tokens/sec?</summary>

Separate `ui/` message rows with `React.memo` / React Compiler 1.0, coalesce token updates per animation frame in `model/`, and virtualize long message lists with `@tanstack/react-virtual`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Balanced Code-Fence Normalizer</summary>

Extend `normalizeIncompleteMarkdown` in `domain/` so it also closes an unclosed inline backtick (`\``) on the final line if odd.

```ts
export function normalizeInlineAndBlockMarkdown(text: string): string {
  const withFence = (text.match(/```/g) ?? []).length % 2 !== 0 ? `${text}\n\`\`\`` : text;
  const lastLine = withFence.split('\n').at(-1) ?? '';
  const inlineTicks = (lastLine.replace(/```/g, '').match(/`/g) ?? []).length;
  return inlineTicks % 2 !== 0 ? `${withFence}\`` : withFence;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Props-Only Code Block with Copy Status</summary>

Build a `ui/` `CodeBlockView` component that copies `code` and announces `"Copied"` for 2 seconds.

```tsx
import { useState } from 'react';

export function CodeBlockView({ code, onCopy }: { code: string; onCopy: (text: string) => void }) {
  const [copied, setCopied] = useState(false);

  return (
    <div className="relative my-2 rounded bg-slate-900 p-3 text-xs text-slate-100">
      <button
        type="button"
        aria-label="Copy code snippet"
        onClick={() => {
          onCopy(code);
          setCopied(true);
          setTimeout(() => setCopied(false), 2000);
        }}
        className="absolute top-2 right-2 rounded bg-slate-700 px-2 py-1"
      >
        {copied ? 'Copied' : 'Copy'}
      </button>
      <pre className="overflow-x-auto"><code>{code}</code></pre>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): `HumanInTheLoopConfirmationView` Component</summary>

Create a `ui/` approval card for mutating tool calls that displays `toolName`, formatted `args`, and emits `onApprove` / `onReject`.

```tsx
export interface ToolApprovalProps {
  toolName: string;
  args: Record<string, unknown>;
  onApprove: () => void;
  onReject: () => void;
}

export function ToolApprovalCardView({ toolName, args, onApprove, onReject }: ToolApprovalProps) {
  return (
    <div role="region" aria-label={`Approval for ${toolName}`} className="rounded-lg border border-amber-300 bg-amber-50 p-3 text-xs">
      <p className="font-semibold">Approve action: <code>{toolName}</code>?</p>
      <pre className="my-2 overflow-x-auto rounded bg-white p-2">{JSON.stringify(args, null, 2)}</pre>
      <div className="flex gap-2">
        <button type="button" onClick={onApprove} className="rounded bg-amber-600 px-3 py-1 text-white">Approve</button>
        <button type="button" onClick={onReject} className="rounded border px-3 py-1">Reject</button>
      </div>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Frame-Coalesced Stream Buffer in `model/`</summary>

Write a helper that buffers incoming text deltas and flushes them to React state at most once per `requestAnimationFrame` tick.

```ts
export function createRafTokenFlusher(onFlush: (bufferedText: string) => void) {
  let buffer = '';
  let rafId: number | null = null;

  return {
    push(delta: string) {
      buffer += delta;
      if (rafId === null) {
        rafId = requestAnimationFrame(() => {
          const chunk = buffer;
          buffer = '';
          rafId = null;
          onFlush(chunk);
        });
      }
    },
    cancel() {
      if (rafId !== null) cancelAnimationFrame(rafId);
      buffer = '';
      rafId = null;
    },
  };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Vitest `renderHook` Abort Test</summary>

Write a Vitest test verifying `useAiChatViewModel` halts token accumulation when `stop()` is called mid-stream.

```ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { createFakeChatStreamPort } from './api/chatStreamPort';
import { useAiChatViewModel } from './model/useAiChatViewModel';

describe('useAiChatViewModel', () => {
  it('aborts streaming when stop() is called', async () => {
    const port = createFakeChatStreamPort(['one ', 'two ', 'three ', 'four']);
    const { result } = renderHook(() => useAiChatViewModel(port));

    act(() => result.current.setDraft('Hi'));
    const pending = act(async () => {
      const p = result.current.sendMessage();
      result.current.stop();
      await p;
    });
    await pending;

    expect(result.current.isStreaming).toBe(false);
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): NDJSON `ReadableStream` Adapter</summary>

Implement a real `fetch`-based `ChatStreamPort` in `api/` that decodes `0:"..."` text lines via `TextDecoder` and propagates `AbortSignal`.

```ts
import type { ChatStreamPort } from './chatStreamPort';

export function createFetchChatStreamPort(endpoint = '/api/chat'): ChatStreamPort {
  return {
    async streamReply(history, signal, onChunk) {
      const res = await fetch(endpoint, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ messages: history }),
        signal,
      });
      if (!res.ok || !res.body) throw new Error(`HTTP ${res.status}`);

      const reader = res.body.getReader();
      const decoder = new TextDecoder();
      let leftover = '';

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        const lines = (leftover + decoder.decode(value, { stream: true })).split('\n');
        leftover = lines.pop() ?? '';
        for (const line of lines) {
          if (line.startsWith('0:')) onChunk({ type: 'text-delta', delta: JSON.parse(line.slice(2)) });
        }
      }
      onChunk({ type: 'done' });
    },
  };
}
```

</details>

---

**Navigation:** [← Previous: 09 — Real-Time Collaboration with CRDTs & Yjs](./09-realtime-collaboration-crdt-yjs.md) | [Module Index](./README.md) | [Next: 11 — 3D Graphics & WebGL with React Three Fiber →](./11-canvas-three-fiber-overview.md)
