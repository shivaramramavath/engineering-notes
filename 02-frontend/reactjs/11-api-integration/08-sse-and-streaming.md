# Server-Sent Events (SSE) & Streaming in React

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Uses native `EventSource`, `fetch` `ReadableStream`, and `TextDecoder` (`0 kB` bundle overhead); `requestAnimationFrame` batching prevents 60fps drops during high-rate LLM token streaming.

---

## 1. Concept Overview

Traditional HTTP waits for the server to finish computing the entire response before delivering a byte. For live feeds and Generative AI (LLM) responses, streaming delivers incremental chunks as they are produced:
1. **`EventSource` (SSE)**: W3C `text/event-stream` over `GET` with built-in browser auto-reconnect and `Last-Event-ID` resume, but **cannot send `POST` bodies or custom `Authorization` headers**.
2. **`fetch` + `ReadableStream`**: Supports `POST` payloads (prompts), custom headers (`Authorization: Bearer ...`), and `AbortController` cancellation—the standard for LLM token streaming.

```mermaid
sequenceDiagram
  participant UI as ui/StreamingChatBox (props in, events out)
  participant Model as model/useStreamViewModel (rAF batching)
  participant Port as api/StreamClient (interface)
  participant Server as Streaming HTTP Endpoint
  UI->>Model: onSubmit(prompt)
  Model->>Port: streamCompletion(prompt, onToken, signal)
  Port->>Server: POST /api/chat (Accept: text/event-stream)
  loop Chunked Transfer
    Server-->>Port: data: {"token":"React "} \n\n
    Port-->>Model: onToken("React ")
    Model-->>UI: batched text update (60fps)
  end
  Server-->>Port: data: [DONE]
```

---

## 2. Key Mechanics & Architecture

- **Chunk-boundary buffering**: A TCP/HTTP chunk can split a UTF-8 multi-byte character or split a JSON/SSE line in half. Always call `decoder.decode(value, { stream: true })` and retain the incomplete trailing line in a `buffer` until the next `\n`.
- **High-frequency batching**: Calling `setState` on every token at 100+ tokens/sec starves layout/paint. Buffer incoming tokens in a ref and flush once per `requestAnimationFrame`.
- **StrictMode & cancellation**: Pass `AbortController.signal` into `StreamClient.stream(...)` and abort on unmount or when the user clicks **Stop**. Ignore `AbortError` so stopping a stream never triggers an error banner.
- **Layering**: Keep `ReadableStream` / `EventSource` parsing inside `api/` behind a `StreamClient` interface; `model/` manages buffering and abort state; `ui/` renders plain `text`, `isStreaming`, `onSubmit`, and `onStop`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Stream loop runs asynchronously inside `api/`; `requestAnimationFrame` flushes into React state in `model/`. |
| **Batching Semantics** | `rAF` coalesces dozens of stream chunks into a single React 19 render per frame. |
| **StrictMode Behavior** | Double-mounted `EventSource` or stream effects must call `es.close()` / `controller.abort()` in cleanup. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes `startStream` and `stopStream` handlers passed to `ui/StreamingChatBox`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`StreamClient` + `FetchStreamClient` + `FakeStreamClient`) -> `model/` -> `ui/`

#### 1. `domain/stream.ts` (Pure TS Chunk & NDJSON/SSE Line Parser)
```ts
export function extractSseTokens(buffer: string): { tokens: string[]; remainder: string; done: boolean } {
  const lines = buffer.split("\n");
  const remainder = lines.pop() ?? "";
  const tokens: string[] = [];
  let done = false;

  for (const raw of lines) {
    const line = raw.trim();
    if (!line.startsWith("data: ")) continue;
    const payload = line.slice(6);
    if (payload === "[DONE]") {
      done = true;
      break;
    }
    try {
      const parsed = JSON.parse(payload) as { delta?: string; token?: string };
      tokens.push(parsed.delta ?? parsed.token ?? "");
    } catch {
      tokens.push(payload);
    }
  }
  return { tokens, remainder, done };
}
```

#### 2. `api/stream-client.ts` (`StreamClient` interface + `FetchStreamClient` + `FakeStreamClient`)
```ts
import { extractSseTokens } from "../domain/stream";
import type { TokenStorage } from "./auth-client";

export interface StreamClient {
  streamPrompt(prompt: string, onToken: (token: string) => void, signal?: AbortSignal): Promise<void>;
}

export class FetchStreamClient implements StreamClient {
  private readonly endpoint: string;
  private readonly tokens: TokenStorage;

  constructor(endpoint: string, tokens: TokenStorage) {
    this.endpoint = endpoint;
    this.tokens = tokens;
  }

  async streamPrompt(prompt: string, onToken: (token: string) => void, signal?: AbortSignal): Promise<void> {
    const token = this.tokens.get();
    const res = await fetch(this.endpoint, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "text/event-stream",
        ...(token ? { Authorization: `Bearer ${token}` } : {}),
      },
      body: JSON.stringify({ prompt }),
      signal,
    });

    if (!res.ok || !res.body) throw new Error(`Stream failed: HTTP ${res.status}`);
    const reader = res.body.getReader();
    const decoder = new TextDecoder("utf-8");
    let buffer = "";

    try {
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        buffer += decoder.decode(value, { stream: true });
        const parsed = extractSseTokens(buffer);
        buffer = parsed.remainder;
        for (const t of parsed.tokens) onToken(t);
        if (parsed.done) break;
      }
    } finally {
      reader.releaseLock();
    }
  }
}

export class FakeStreamClient implements StreamClient {
  async streamPrompt(prompt: string, onToken: (token: string) => void, signal?: AbortSignal): Promise<void> {
    for (const word of ["Echo: ", ...prompt.split(" ")]) {
      if (signal?.aborted) throw new DOMException("Aborted", "AbortError");
      onToken(`${word} `);
    }
  }
}
```

#### 3. `model/useStreamViewModel.ts` & `ui/StreamingChatBox.tsx`
```tsx
// model/useStreamViewModel.ts
import { useEffect, useRef, useState } from "react";
import type { StreamClient } from "../api/stream-client";

export function useStreamViewModel(client: StreamClient) {
  const [content, setContent] = useState("");
  const [isStreaming, setIsStreaming] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const abortRef = useRef<AbortController | null>(null);
  const bufferRef = useRef("");
  const rafRef = useRef<number | null>(null);

  useEffect(() => {
    return () => {
      abortRef.current?.abort();
      if (rafRef.current !== null) cancelAnimationFrame(rafRef.current);
    };
  }, []);

  function flushBuffer() {
    rafRef.current = null;
    if (!bufferRef.current) return;
    const chunk = bufferRef.current;
    bufferRef.current = "";
    setContent((prev) => prev + chunk);
  }

  async function startStream(prompt: string) {
    abortRef.current?.abort();
    const controller = new AbortController();
    abortRef.current = controller;
    bufferRef.current = "";
    setContent("");
    setError(null);
    setIsStreaming(true);

    try {
      await client.streamPrompt(
        prompt,
        (token) => {
          bufferRef.current += token;
          rafRef.current ??= requestAnimationFrame(flushBuffer);
        },
        controller.signal,
      );
      if (bufferRef.current) flushBuffer();
    } catch (err: unknown) {
      if (!(err instanceof DOMException && err.name === "AbortError")) {
        setError(err instanceof Error ? err.message : "Stream error");
      }
    } finally {
      setIsStreaming(false);
    }
  }

  function stopStream() {
    abortRef.current?.abort();
    setIsStreaming(false);
  }

  return { content, isStreaming, error, startStream, stopStream };
}
```

```tsx
// ui/StreamingChatBox.tsx — Pure UI: Props in, Events out
import { useState } from "react";

type StreamingChatBoxProps = {
  content: string;
  isStreaming: boolean;
  error: string | null;
  onStart: (prompt: string) => void;
  onStop: () => void;
};

export function StreamingChatBox({ content, isStreaming, error, onStart, onStop }: StreamingChatBoxProps) {
  const [prompt, setPrompt] = useState("");

  return (
    <section>
      <div aria-live="off" aria-busy={isStreaming}>
        {content || "Responses stream here..."}
      </div>
      {error && <p role="alert">{error}</p>}
      <form
        onSubmit={(e) => {
          e.preventDefault();
          if (prompt.trim() && !isStreaming) onStart(prompt);
        }}
      >
        <input value={prompt} onChange={(e) => setPrompt(e.target.value)} disabled={isStreaming} />
        {isStreaming ? (
          <button type="button" onClick={onStop}>Stop</button>
        ) : (
          <button type="submit">Generate</button>
        )}
      </form>
    </section>
  );
}
```

```text
Output:
- startStream("React 19") with FakeStreamClient -> content streams "Echo: React 19 " via rAF batching.
- Clicking Stop -> AbortController aborts stream; AbortError is ignored and partial content remains visible.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Splitting `chunk.split("\n")` without retaining the remainder | Network chunks split JSON/SSE lines mid-payload, causing `JSON.parse` `SyntaxError`s | Keep `remainder` in a `buffer` across `reader.read()` iterations |
| Calling `TextDecoder.decode(value)` without `{ stream: true }` | Splits multi-byte UTF-8 emojis/characters across chunks into replacement glyphs (``) | Always pass `{ stream: true }` while reading |
| Calling `setState` on every single token | Hundreds of renders/sec freeze scrolling and input responsiveness | Buffer tokens in a ref and flush via `requestAnimationFrame` |
| Trying to pass `Authorization` headers to `EventSource` | Native `EventSource` does not support custom headers | Use `fetch` + `ReadableStream` for header-authenticated streams or `withCredentials: true` cookies |
| Rendering streamed LLM HTML with `dangerouslySetInnerHTML` | Prompt-injection or model output can execute arbitrary XSS scripts | Render plain text or sanitize through a safe Markdown AST renderer |
| Forgetting `reader.releaseLock()` or `controller.abort()` on unmount | Leaks open HTTP/2 streams and causes `setState` warnings | Abort in `useEffect` cleanup and release reader lock in `finally` |

---

## 5. React Internals: Beneath the Abstraction

Because `ReadableStream` pumps chunks outside React's synthetic event loop, unthrottled `setContent` calls can trigger cascading layout recalculations. Queuing tokens in `bufferRef` and scheduling one `requestAnimationFrame` callback aligns React Fiber commits with the browser's 16.6ms vsync boundary.

---

## 6. Performance, Bundling & React Compiler

- **Zero dependencies**: `TextDecoder`, `ReadableStream`, and `EventSource` are native Web APIs.
- **HTTP/1.1 connection limit**: Browsers cap HTTP/1.1 to ~6 concurrent connections per origin; multiple tabs holding open `EventSource` streams can exhaust this unless served over **HTTP/2** (multiplexed).
- **React Compiler 1.0**: Auto-memoizes `onStart` and `onStop` callbacks in `model/` so `StreamingChatBox` avoids re-rendering static sibling controls.

---

## 7. Accessibility (a11y) & Usability

- Avoid `aria-live="polite"` on fast token-by-token containers—screen readers would interrupt themselves on every word. Use `aria-busy={isStreaming}` and announce completion or errors (`role="alert"`).
- Provide a prominent keyboard-accessible **Stop** button (`type="button"`) while streaming.

---

## 8. Testing & Verification Patterns

1. **Domain parser unit test**: Feed split SSE lines across two chunks (`'data: {"token":"Re'\n`, `'act"}\n\n'`) into `extractSseTokens` and verify zero `SyntaxError`s.
2. **View-model test**: Test `useStreamViewModel(new FakeStreamClient())` with `renderHook` and verify `content` accumulates and `AbortError` is swallowed on `stopStream()`.
3. **UI props-only test**: Render `<StreamingChatBox content="Hello" isStreaming onStart={vi.fn()} onStop={vi.fn()} error={null} />` and verify Stop button visibility.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Async `reader.read()` `setState` calls were unbatched. | Upgrade to React 18+ + `rAF` batching. |
| **React 18** | Automatic batching + StrictMode double-mount checks. | Pair `StreamClient` with `AbortController` cleanup. |
| **React 19.3** | Compiler 1.0 + `useTransition` for heavy streamed Markdown parsing. | Keep stream transport in `api/`, `rAF` batching in `model/`, and pure props in `ui/`. |

---

## 10. Security & Hardening

- **XSS via LLM output**: Never inject streamed text into `dangerouslySetInnerHTML`. Use safe React JSX or a sanitized Markdown AST library (e.g., `react-markdown` without raw HTML plugins).
- **Server-side stream timeouts & budgets**: Enforce max token/time limits on the backend and pass `AbortController.signal` on the client so abandoned tabs close streams promptly.
- **Token safety**: Inject `Authorization: Bearer ...` from `MemoryTokenStorage` in `FetchStreamClient` rather than putting tokens in `EventSource` query strings.

---

## 11. Real-World Case Study

An AI coding assistant rendered raw `setState` on every `ReadableStream` chunk and parsed chunks with `chunk.split("\n")` without buffering. Multi-byte code snippets broke with `SyntaxError`s and rapid streams locked the browser scroll bar. Moving SSE parsing into `domain/extractSseTokens`, isolating `FetchStreamClient` in `api/`, and adding `requestAnimationFrame` batching in `model/` eliminated parse failures and restored smooth 60fps scrolling.

---

## 12. Interview Q&A

<details>
<summary>1. When should you use <code>fetch</code> + <code>ReadableStream</code> instead of <code>EventSource</code>?</summary>
Use <code>fetch</code> + <code>ReadableStream</code> when you need <code>POST</code> request bodies (such as LLM prompts) or custom headers like <code>Authorization: Bearer ...</code>, both of which native <code>EventSource</code> lacks.
</details>

<details>
<summary>2. Why must you pass <code>{ stream: true }</code> to <code>TextDecoder.decode</code>?</summary>
Multi-byte UTF-8 characters can be split across two network chunks. <code>{ stream: true }</code> tells the decoder to hold incomplete trailing bytes until the next chunk arrives.
</details>

<details>
<summary>3. Why do naive line-by-line stream parsers crash on NDJSON/SSE?</summary>
A single HTTP chunk boundary can split a JSON object or <code>data: ...</code> line in half. You must buffer the trailing incomplete line and prepend it to the next chunk.
</details>

<details>
<summary>4. How do you prevent UI lag during high-frequency token streaming?</summary>
Accumulate incoming tokens in a mutable ref and flush them to React state once per <code>requestAnimationFrame</code> (~60fps) instead of calling <code>setState</code> per token.
</details>

<details>
<summary>5. What happens to <code>EventSource</code> connections over HTTP/1.1 with multiple browser tabs?</summary>
HTTP/1.1 limits browsers to ~6 concurrent connections per origin, so 6 open SSE tabs can block normal API requests. Serving over HTTP/2 removes this bottleneck via multiplexing.
</details>

<details>
<summary>6. Why is <code>aria-live="polite"</code> bad for a streaming token box?</summary>
Rapidly mutating live regions cause screen readers to restart announcements on every token. Use <code>aria-busy</code> during streaming and announce errors with <code>role="alert"</code>.
</details>

<details>
<summary>7. How do you safely render streamed Markdown from an LLM?</summary>
Never pass streamed output to <code>dangerouslySetInnerHTML</code>. Render via a safe React Markdown component that outputs React elements without raw HTML execution.
</details>

<details>
<summary>8. Why should <code>AbortController</code> always be wired to stream requests?</summary>
So navigating away, unmounting, or clicking Stop immediately closes the HTTP stream and prevents server token waste and stale state updates.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): UTF-8 safe NDJSON async generator</summary>

```ts
export async function* parseNdjson<T>(body: ReadableStream<Uint8Array>): AsyncGenerator<T> {
  const reader = body.getReader();
  const decoder = new TextDecoder("utf-8");
  let buffer = "";
  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });
      const lines = buffer.split("\n");
      buffer = lines.pop() ?? "";
      for (const line of lines) {
        if (line.trim()) yield JSON.parse(line) as T;
      }
    }
    if (buffer.trim()) yield JSON.parse(buffer) as T;
  } finally {
    reader.releaseLock();
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Test split-chunk SSE parsing</summary>

```ts
import { describe, expect, it } from "vitest";
import { extractSseTokens } from "../domain/stream";

describe("extractSseTokens", () => {
  it("retains incomplete trailing line across chunks", () => {
    const first = extractSseTokens('data: {"token":"Re"}\n\ndata: {"tok');
    expect(first.tokens).toEqual(["Re"]);
    const second = extractSseTokens(`${first.remainder}en":"act"}\n\n`);
    expect(second.tokens).toEqual(["act"]);
  });
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Reconnecting <code>EventSource</code> wrapper with cleanup</summary>

```ts
export function subscribeSse(url: string, eventName: string, onData: (raw: string) => void): () => void {
  const es = new EventSource(url, { withCredentials: true });
  const handler = (e: MessageEvent) => onData(String(e.data));
  es.addEventListener(eventName, handler);
  return () => {
    es.removeEventListener(eventName, handler);
    es.close();
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Stream timeout guard combining caller signal and inactivity timeout</summary>

```ts
export function createStreamSignal(callerSignal?: AbortSignal, maxMs = 60_000): AbortSignal {
  const timeout = AbortSignal.timeout(maxMs);
  return callerSignal ? AbortSignal.any([callerSignal, timeout]) : timeout;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): <code>useStreamViewModel</code> test with <code>FakeStreamClient</code></summary>

```tsx
import { act, renderHook, waitFor } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { FakeStreamClient } from "../api/stream-client";
import { useStreamViewModel } from "../model/useStreamViewModel";

describe("useStreamViewModel", () => {
  it("streams tokens and resets isStreaming when done", async () => {
    const { result } = renderHook(() => useStreamViewModel(new FakeStreamClient()));
    await act(async () => {
      await result.current.startStream("React 19");
    });
    await waitFor(() => expect(result.current.isStreaming).toBe(false));
    expect(result.current.content).toContain("React 19");
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Thin container wiring <code>useStreamViewModel</code> to <code>StreamingChatBox</code></summary>

```tsx
import type { StreamClient } from "../api/stream-client";
import { useStreamViewModel } from "../model/useStreamViewModel";
import { StreamingChatBox } from "../ui/StreamingChatBox";

export function StreamingChatContainer({ client }: { client: StreamClient }) {
  const vm = useStreamViewModel(client);
  return (
    <StreamingChatBox
      content={vm.content}
      isStreaming={vm.isStreaming}
      error={vm.error}
      onStart={(prompt) => void vm.startStream(prompt)}
      onStop={vm.stopStream}
    />
  );
}
```
</details>

---

**Navigation:** [← Previous: GraphQL and tRPC Clients](./07-graphql-and-trpc-clients.md) | [Module Index](./README.md) | [Next: OAuth and OIDC SPA Flows →](./09-oauth-oidc-spa-flows.md)
