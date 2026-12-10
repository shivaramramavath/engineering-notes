# Realtime Communication in React

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Native `WebSocket` and `EventSource` cost `0 kB`; avoid stale wrapper packages like `socket.io-react-hook` (unmaintained—prefer `socket.io-client` or native `WebSocket` behind a `RealtimeClient` interface + `useSyncExternalStore`).

---

## 1. Concept Overview

Standard HTTP is request/response. Realtime features (chat, presence, live metrics, job progress) require the **server** to push updates. Choose the simplest transport that fits: **Polling** -> **SSE** -> **WebSockets**.

```mermaid
flowchart LR
  UI["ui/ChatRoom (props in, events out)"] --> Model["model/useChatViewModel (useSyncExternalStore + TanStack Query)"]
  Model --> Port["api/RealtimeClient (interface)"]
  Port -.->|prod| WsImpl["api/WebSocketRealtimeClient (wss:// + backoff + heartbeat)"]
  Port -.->|test| FakeImpl["api/FakeRealtimeClient (emit in-memory events)"]
  WsImpl -->|validates frames| Domain["domain/ServerMessageSchema (Zod v4)"]
```

| Transport | Direction | Auto-Reconnect | Best For |
| :--- | :--- | :--- | :--- |
| **Polling (`refetchInterval`)** | Client -> Server | N/A | Dashboards, job status |
| **SSE (`EventSource`)** | Server -> Client | Built-in (`Last-Event-ID`) | Notifications, live feeds, LLM streams |
| **WebSocket (`wss://`)** | Bidirectional | Manual (backoff + jitter) | Chat, presence, collaborative editing |

---

## 2. Key Mechanics & Architecture

- **One shared connection**: Never open a WebSocket per component. Instantiate a single `RealtimeClient` in `api/` and expose connection status via `useSyncExternalStore` in `model/`.
- **Socket updates the cache, not a rival store**: Let TanStack Query remain the source of truth—either patch hot paths with `queryClient.setQueryData` (deduped by ID) or call `queryClient.invalidateQueries`.
- **Reconnection & catch-up**: Exponential backoff with jitter (`min(30_000, 1000 * 2 ** retry) * (0.5 + Math.random() / 2)`) prevents reconnect storms. After reconnecting, resubscribe and refetch missed messages via REST.
- **Avoid `socket.io-react-hook`**: Marked **stale / unmaintained**. Wrap `socket.io-client` or native `WebSocket` behind `RealtimeClient` and subscribe with `useSyncExternalStore`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Socket connects imperatively in `api/` or `model/` `useEffect`; snapshots read via `useSyncExternalStore`. |
| **Batching Semantics** | Coalesce high-frequency bursts via `requestAnimationFrame` before committing to React state. |
| **StrictMode Behavior** | Dev double-mount runs connect -> cleanup (`stopped = true; ws.close()`) -> connect; `stopped` flag prevents zombie reconnects. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes `sendMessage` callbacks passed to `ui/ChatComposer`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` (`RealtimeClient` + WS & Fake) -> `model/` (`useSyncExternalStore`) -> `ui/`

#### 1. `domain/realtime.ts` (Pure TS + Zod v4 Discriminated Union)
```ts
import { z } from "zod";

export const ChatMessageSchema = z.object({
  id: z.string(),
  roomId: z.string(),
  text: z.string(),
});
export type ChatMessage = z.infer<typeof ChatMessageSchema>;

export const ServerMessageSchema = z.discriminatedUnion("type", [
  z.object({ type: z.literal("message.created"), message: ChatMessageSchema }),
  z.object({ type: z.literal("presence"), onlineCount: z.number().int().nonnegative() }),
]);

export type ServerMessage = z.infer<typeof ServerMessageSchema>;
export type ClientMessage =
  | { type: "subscribe"; roomId: string }
  | { type: "message.send"; roomId: string; text: string };
export type ConnectionStatus = "connecting" | "open" | "closed";
```

#### 2. `api/realtime-client.ts` (`RealtimeClient` interface + WebSocket + Fake)
```ts
import {
  ServerMessageSchema,
  type ClientMessage,
  type ConnectionStatus,
  type ServerMessage,
} from "../domain/realtime";

export interface RealtimeClient {
  getStatus(): ConnectionStatus;
  subscribeStatus(listener: () => void): () => void;
  subscribeMessages(listener: (msg: ServerMessage) => void): () => void;
  send(msg: ClientMessage): void;
  connect(): void;
  disconnect(): void;
}

export class WebSocketRealtimeClient implements RealtimeClient {
  private readonly url: string;
  private ws: WebSocket | null = null;
  private status: ConnectionStatus = "closed";
  private retry = 0;
  private stopped = false;
  private timer: ReturnType<typeof setTimeout> | null = null;
  private readonly statusListeners = new Set<() => void>();
  private readonly messageListeners = new Set<(msg: ServerMessage) => void>();

  constructor(url: string) { this.url = url; }

  getStatus = () => this.status;
  subscribeStatus = (l: () => void) => { this.statusListeners.add(l); return () => this.statusListeners.delete(l); };
  subscribeMessages = (l: (m: ServerMessage) => void) => {
    this.messageListeners.add(l);
    return () => this.messageListeners.delete(l);
  };

  private setStatus(next: ConnectionStatus) {
    this.status = next;
    this.statusListeners.forEach((l) => l());
  }

  connect() {
    this.stopped = false;
    this.setStatus("connecting");
    const ws = new WebSocket(this.url);
    this.ws = ws;
    ws.onopen = () => { this.retry = 0; this.setStatus("open"); };
    ws.onmessage = (e) => {
      const parsed = ServerMessageSchema.safeParse(JSON.parse(String(e.data)));
      if (parsed.success) this.messageListeners.forEach((l) => l(parsed.data));
    };
    ws.onclose = () => {
      this.setStatus("closed");
      if (this.stopped) return;
      const delay = Math.min(30_000, 1000 * 2 ** this.retry++) * (0.5 + Math.random() / 2);
      this.timer = setTimeout(() => this.connect(), delay);
    };
  }

  send(msg: ClientMessage) {
    if (this.ws?.readyState === WebSocket.OPEN) this.ws.send(JSON.stringify(msg));
  }

  disconnect() {
    this.stopped = true;
    if (this.timer) clearTimeout(this.timer);
    this.ws?.close();
  }
}

export class FakeRealtimeClient implements RealtimeClient {
  private status: ConnectionStatus = "closed";
  readonly sent: ClientMessage[] = [];
  private readonly statusListeners = new Set<() => void>();
  private readonly msgListeners = new Set<(m: ServerMessage) => void>();

  getStatus = () => this.status;
  subscribeStatus = (l: () => void) => { this.statusListeners.add(l); return () => this.statusListeners.delete(l); };
  subscribeMessages = (l: (m: ServerMessage) => void) => {
    this.msgListeners.add(l);
    return () => this.msgListeners.delete(l);
  };

  connect() { this.status = "open"; this.statusListeners.forEach((l) => l()); }
  disconnect() { this.status = "closed"; this.statusListeners.forEach((l) => l()); }
  send(msg: ClientMessage) { this.sent.push(msg); }
  emitServerMessage(msg: ServerMessage) { this.msgListeners.forEach((l) => l(msg)); }
}
```

#### 3. `model/useChatRealtimeViewModel.ts` & `ui/ConnectionBadge.tsx`
```tsx
// model/useChatRealtimeViewModel.ts
import { useEffect, useSyncExternalStore } from "react";
import { useQueryClient } from "@tanstack/react-query";
import type { RealtimeClient } from "../api/realtime-client";
import type { ChatMessage } from "../domain/realtime";

export function useChatRealtimeViewModel(client: RealtimeClient, roomId: string) {
  const queryClient = useQueryClient();
  const status = useSyncExternalStore(client.subscribeStatus, client.getStatus, client.getStatus);

  useEffect(() => {
    client.connect();
    const unsub = client.subscribeMessages((msg) => {
      if (msg.type === "message.created" && msg.message.roomId === roomId) {
        queryClient.setQueryData<ChatMessage[]>(["messages", roomId], (old = []) =>
          old.some((m) => m.id === msg.message.id) ? old : [...old, msg.message],
        );
      }
    });
    return () => {
      unsub();
      client.disconnect();
    };
  }, [client, roomId, queryClient]);

  return {
    status,
    sendMessage: (text: string) => client.send({ type: "message.send", roomId, text }),
  };
}
```

```tsx
// ui/ConnectionBadge.tsx — Pure UI: Props in, Events out
type ConnectionBadgeProps = {
  status: "connecting" | "open" | "closed";
  onReconnect?: () => void;
};

export function ConnectionBadge({ status, onReconnect }: ConnectionBadgeProps) {
  return (
    <div role="status" aria-live="polite">
      <span>Connection: {status}</span>
      {status === "closed" && onReconnect && (
        <button type="button" onClick={onReconnect}>Reconnect</button>
      )}
    </div>
  );
}
```

```text
Output:
- FakeRealtimeClient.connect() -> useSyncExternalStore updates status to "open".
- emitServerMessage({ type: "message.created", ... }) -> deduped and appended into TanStack Query ["messages", roomId].
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `socket.io-react-hook` | Stale / unmaintained package with React 19 compatibility risks | Wrap `socket.io-client` or `WebSocket` behind `RealtimeClient` + `useSyncExternalStore` |
| Opening a `WebSocket` per component | Multiplies server connections and breaks message ordering | Share one `RealtimeClient` instance and subscribe via `useSyncExternalStore` |
| Putting long-lived JWTs in `?token=` WS URLs | Query strings leak into server logs, proxies, and browser history | Use `HttpOnly` cookies or fetch a single-use short-lived WS ticket |
| Reconnecting in a tight loop without backoff | Thundering-herd reconnect storms crash recovering servers | Use exponential backoff with random jitter |
| Ignoring missed messages on reconnect | Sockets drop silently in background tabs or proxies | Resubscribe and refetch/resync via REST after `onopen` |
| Storing socket data in a separate store that fights TanStack Query | Causes stale duplicates between REST initial load and WS updates | Patch or invalidate the TanStack Query cache directly |

---

## 5. React Internals: Beneath the Abstraction

`useSyncExternalStore(subscribeStatus, getStatus, getStatus)` hooks directly into React 19's external store consistency check during concurrent renders—ensuring `ConnectionBadge` never tears between `connecting` and `open`. Meanwhile, `useEffect` manages socket lifecycle (`connect()` / `disconnect()`), so StrictMode's double-mount immediately exposes missing `disconnect()` or `stopped = true` cleanup bugs.

---

## 6. Performance, Bundling & React Compiler

- **Backpressure batching**: If a socket emits 100+ ticks/sec, buffer messages in a ref and flush once per `requestAnimationFrame` (~60 fps) instead of calling `setQueryData` per frame.
- **Zero-dependency option**: Native `WebSocket` + `EventSource` add `0 kB` to your bundle.
- **React Compiler 1.0**: Auto-memoizes `sendMessage` callbacks in `model/` so `ui/` chat composers don't re-render on status ticks.

---

## 7. Accessibility (a11y) & Usability

- Announce connection drops/recoveries using `role="status"` with `aria-live="polite"` (avoid `assertive` so live chat doesn't interrupt screen readers on every message).
- Provide a keyboard-accessible **Reconnect** button when `status === "closed"`.

---

## 8. Testing & Verification Patterns

1. **UI props-only test**: Render `<ConnectionBadge status="closed" onReconnect={vi.fn()} />` and assert status text and Reconnect button.
2. **View-model test**: Inject `FakeRealtimeClient` into `renderHook(() => useChatRealtimeViewModel(fake, "room-1"))`, emit duplicate message IDs, and assert `queryClient.getQueryData(["messages", "room-1"])` deduplicates them.
3. **Protocol unit test**: Feed malformed JSON or unknown `type` into `ServerMessageSchema.safeParse` and assert it fails safely without crashing.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useState` + `useEffect` socket subscriptions. | Migrate to `useSyncExternalStore` in React 18+. |
| **React 18** | `useSyncExternalStore` introduced; StrictMode double-mounts expose leaked sockets. | Add `stopped` flag and `ws.close()` cleanup. |
| **React 19.3** | Compiler 1.0 + `useSyncExternalStore`; `socket.io-react-hook` deprecated/stale. | Use `RealtimeClient` interface in `api/` + `useSyncExternalStore` in `model/`. |

---

## 10. Security & Hardening

- **Always use `wss://` (TLS)** in production; plain `ws://` is vulnerable to MITM interception.
- **Authentication**: Browsers cannot set custom `Authorization` headers on `new WebSocket(url)`. Use same-site `HttpOnly` cookies or exchange an authenticated REST call for a **single-use, 30-second ticket** before opening `wss://`.
- **Validate every inbound frame**: Parse incoming messages with Zod v4 (`ServerMessageSchema.safeParse`) before touching query caches or UI state.

---

## 11. Real-World Case Study

A live support chat app used `socket.io-react-hook` in 6 components, opening 6 parallel sockets per tab and leaking connections on route changes. Replacing it with a single `RealtimeClient` interface in `api/`, `useSyncExternalStore` in `model/`, and ID-deduped `queryClient.setQueryData` reduced server socket count by 83% and eliminated duplicate message renders in StrictMode.

---

## 12. Interview Q&A

<details>
<summary>1. When should you pick Polling vs SSE vs WebSockets?</summary>
Start with Polling (<code>refetchInterval</code>) for slow-changing data. Use SSE for one-way server-to-client push (notifications, LLM streams). Use WebSockets only when you need low-latency bidirectional messaging.
</details>

<details>
<summary>2. Why should you avoid <code>socket.io-react-hook</code> in React 19?</summary>
It is stale/unmaintained. Wrap <code>socket.io-client</code> or native <code>WebSocket</code> behind a typed <code>RealtimeClient</code> interface and subscribe with React's built-in <code>useSyncExternalStore</code>.
</details>

<details>
<summary>3. Why can't you pass an <code>Authorization: Bearer</code> header to <code>new WebSocket(url)</code>?</summary>
The browser WebSocket API does not allow custom headers on the upgrade request. Use <code>HttpOnly</code> cookies or fetch a short-lived, single-use ticket from your REST API.
</details>

<details>
<summary>4. How do you prevent a reconnect storm when a server restarts?</summary>
Apply exponential backoff with random jitter so thousands of disconnected clients spread their reconnect attempts over time instead of hitting the server at the exact same millisecond.
</details>

<details>
<summary>5. How do you handle missed messages during a temporary disconnect?</summary>
Never assume a WebSocket stream is gapless. On reconnect, resubscribe to rooms and refetch or query events since the last received ID via REST/TanStack Query.
</details>

<details>
<summary>6. Should WebSocket data live in its own Zustand store or TanStack Query?</summary>
Keep TanStack Query as the single source of truth for server data; let socket events call <code>setQueryData</code> (deduped by ID) or <code>invalidateQueries</code>.
</details>

<details>
<summary>7. Why is a <code>stopped</code> flag needed in WebSocket cleanup?</summary>
Closing a socket intentionally during unmount triggers <code>onclose</code>. Without <code>stopped = true</code>, the <code>onclose</code> handler would schedule a reconnect timer for an unmounted connection.
</details>

<details>
<summary>8. How do you protect UI frame rates during a high-frequency WebSocket burst?</summary>
Buffer incoming messages in a mutable ref/queue and flush them to state/cache at most once per <code>requestAnimationFrame</code> (~16ms).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Exponential backoff with jitter helper</summary>

```ts
export function nextReconnectDelayMs(attempt: number, baseMs = 1000, maxMs = 30_000): number {
  const exp = Math.min(maxMs, baseMs * 2 ** attempt);
  return Math.round(exp * (0.5 + Math.random() / 2));
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Deduplicate incoming chat messages by ID</summary>

```ts
export function appendUniqueMessage<T extends { id: string }>(list: readonly T[], incoming: T): T[] {
  return list.some((m) => m.id === incoming.id) ? [...list] : [...list, incoming];
}
```
</details>

<details>
<summary>Exercise 3 (Medium): TanStack Query polling that stops on completion</summary>

```ts
import { queryOptions } from "@tanstack/react-query";

export const jobStatusQueryOptions = (fetchJob: (id: string, s?: AbortSignal) => Promise<{ status: string }>, id: string) =>
  queryOptions({
    queryKey: ["job", id],
    queryFn: ({ signal }) => fetchJob(id, signal),
    refetchInterval: (query) => (query.state.data?.status === "done" ? false : 2000),
  });
```
</details>

<details>
<summary>Exercise 4 (Medium): Heartbeat ping interval inside a WebSocket wrapper</summary>

```ts
export function startHeartbeat(ws: WebSocket, intervalMs = 25_000): () => void {
  const id = setInterval(() => {
    if (ws.readyState === WebSocket.OPEN) ws.send(JSON.stringify({ type: "ping" }));
  }, intervalMs);
  return () => clearInterval(id);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Batch high-frequency events with <code>requestAnimationFrame</code></summary>

```ts
export function createRafBatcher<T>(onFlush: (batch: T[]) => void) {
  let queue: T[] = [];
  let rafId: number | null = null;
  return {
    push(item: T) {
      queue.push(item);
      if (rafId !== null) return;
      rafId = requestAnimationFrame(() => {
        rafId = null;
        const batch = queue;
        queue = [];
        onFlush(batch);
      });
    },
    cancel() {
      if (rafId !== null) cancelAnimationFrame(rafId);
      rafId = null;
      queue = [];
    },
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test <code>useChatRealtimeViewModel</code> with <code>FakeRealtimeClient</code></summary>

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { FakeRealtimeClient } from "../api/realtime-client";
import { useChatRealtimeViewModel } from "../model/useChatRealtimeViewModel";

describe("useChatRealtimeViewModel", () => {
  it("deduplicates incoming messages in query cache", () => {
    const qc = new QueryClient();
    const fake = new FakeRealtimeClient();
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useChatRealtimeViewModel(fake, "r1"), { wrapper });
    expect(result.current.status).toBe("open");
    act(() => {
      fake.emitServerMessage({ type: "message.created", message: { id: "m1", roomId: "r1", text: "Hi" } });
      fake.emitServerMessage({ type: "message.created", message: { id: "m1", roomId: "r1", text: "Hi" } });
    });
    expect(qc.getQueryData(["messages", "r1"])).toHaveLength(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: API Error Handling](./05-api-error-handling.md) | [Module Index](./README.md) | [Next: GraphQL and tRPC Clients →](./07-graphql-and-trpc-clients.md)
