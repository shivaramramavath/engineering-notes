# socket.io-react-hook (`socket.io-react-hook`) — Stale / Caution

- **Category**: Real-Time / WebSockets
- **Package**: `socket.io-react-hook` (Legacy/Stale) -> Prefer `socket.io-client` behind a `RealtimeClient` interface
- **Version tested**: `socket.io-react-hook@2.4.5` (stale) / `socket.io-client@4.8.x` (active, verified late 2026)
- **Maintenance status**: **Stale / Caution** (last release 2.4.5 is unmaintained) -> **Use `socket.io-client` + `RealtimeClient` interface + `useSyncExternalStore`**
- **Architecture layer**: `api/` (socket adapter) + `model/` (`useSyncExternalStore` / view-model hook)

---

## 1. Purpose & When to Use (and Not Use)

`socket.io-react-hook` (`IoProvider`, `useSocket`, `useSocketEvent`) was a small wrapper around `socket.io-client` 4.x. **Because `socket.io-react-hook` is stale and unmaintained**, new React 19 applications should **not** depend on it directly. Instead, wrap the actively maintained `socket.io-client` behind a typed `RealtimeClient` interface in `api/` and subscribe in `model/` with React's built-in `useSyncExternalStore` (or `useEffect` for event streams).

**Use `socket.io-client` behind `RealtimeClient` when:**
- You need bidirectional, low-latency real-time events (chat, live notifications, presence) against a Socket.IO backend (e.g. NestJS `@WebSocketGateway`).
- You want strict lifecycle control, auth-token rotation on reconnect, and zero risk from an unmaintained React wrapper.

**Do NOT use `socket.io-react-hook` (or Socket.IO) when:**
- You are starting a new greenfield feature — prefer `socket.io-client` directly behind `RealtimeClient`.
- You only need one-way server-to-client push — Server-Sent Events (`EventSource`) are simpler and HTTP-native.
- You are tempted to call `useSocket` or `io()` inside a `ui/` component — keep socket connections in `api/` + `model/` and pass plain props to `ui/`.

---

## 2. Installation & Setup

Install the official, actively maintained client (avoid `socket.io-react-hook` in new projects):

```bash
npm install socket.io-client
```

If maintaining a legacy codebase that still uses `socket.io-react-hook`:

```bash
npm install socket.io-react-hook socket.io-client
```

---

## 3. Minimal Layered Example

Define a `RealtimeClient` port in `api/`, implement it with `socket.io-client` (plus an in-memory fake for tests), subscribe via `useSyncExternalStore` in `model/`, and keep `ui/` 100% props-only:

```ts
// features/notifications/api/realtimeClient.ts
export interface NotificationPayload {
  id: string;
  message: string;
}

export interface RealtimeSnapshot {
  connected: boolean;
  items: NotificationPayload[];
}

export interface RealtimeClient {
  connect(token: string): void;
  disconnect(): void;
  markRead(notificationId: string): void;
  subscribe(listener: () => void): () => void;
  getSnapshot(): RealtimeSnapshot;
}
```

```ts
// features/notifications/api/socketIoRealtimeClient.ts
import { io, type Socket } from 'socket.io-client';
import type { NotificationPayload, RealtimeClient, RealtimeSnapshot } from './realtimeClient';

export class SocketIoRealtimeClient implements RealtimeClient {
  private socket: Socket | null = null;
  private snapshot: RealtimeSnapshot = { connected: false, items: [] };
  private listeners = new Set<() => void>();

  constructor(private readonly url: string) {}

  connect(token: string): void {
    this.disconnect();
    this.socket = io(this.url, { auth: { token }, autoConnect: false });

    this.socket.on('connect', () => this.update({ ...this.snapshot, connected: true }));
    this.socket.on('disconnect', () => this.update({ ...this.snapshot, connected: false }));
    this.socket.on('notification', (payload: NotificationPayload) => {
      this.update({
        ...this.snapshot,
        items: [payload, ...this.snapshot.items].slice(0, 50),
      });
    });

    this.socket.connect();
  }

  disconnect(): void {
    this.socket?.removeAllListeners();
    this.socket?.disconnect();
    this.socket = null;
    this.update({ ...this.snapshot, connected: false });
  }

  markRead(notificationId: string): void {
    this.socket?.emit('notification:read', { notificationId });
  }

  subscribe = (listener: () => void): (() => void) => {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  };

  getSnapshot = (): RealtimeSnapshot => this.snapshot;

  private update(next: RealtimeSnapshot): void {
    this.snapshot = next;
    this.listeners.forEach((l) => l());
  }
}
```

```ts
// features/notifications/model/useNotificationsViewModel.ts
import { useEffect, useSyncExternalStore } from 'react';
import type { RealtimeClient } from '../api/realtimeClient';

export function useNotificationsViewModel(client: RealtimeClient, token: string | null) {
  const snapshot = useSyncExternalStore(client.subscribe, client.getSnapshot, client.getSnapshot);

  useEffect(() => {
    if (!token) return;
    client.connect(token);
    return () => client.disconnect();
  }, [client, token]);

  return {
    connected: snapshot.connected,
    items: snapshot.items,
    onMarkRead: (id: string) => client.markRead(id),
  };
}
```

```tsx
// features/notifications/ui/NotificationsPanel.tsx
// Presentational UI ONLY — zero socket.io imports
export interface NotificationsPanelProps {
  connected: boolean;
  items: ReadonlyArray<{ id: string; message: string }>;
  onMarkRead: (id: string) => void;
}

export function NotificationsPanel({ connected, items, onMarkRead }: NotificationsPanelProps) {
  return (
    <section className="rounded-xl border p-4">
      <p className="text-xs font-medium text-slate-600">
        Status: {connected ? 'Connected' : 'Disconnected'}
      </p>
      <ul className="mt-3 space-y-2">
        {items.map((item) => (
          <li key={item.id} className="flex items-center justify-between rounded border p-2 text-sm">
            <span>{item.message}</span>
            <button type="button" onClick={() => onMarkRead(item.id)} className="text-xs underline">
              Mark read
            </button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `io(url, { auth, autoConnect: false })` | Creates `socket.io-client` instance | `api/` | Prefer explicit `connect()` / `disconnect()` lifecycle |
| `useSyncExternalStore(sub, get)` | Concurrent-safe React subscription | `model/` | `getSnapshot()` must return a cached/immutable reference |
| `socket.on(event, fn)` / `socket.off()` | Event subscription & cleanup | `api/` | Always clean up in `disconnect()` for Strict Mode idempotency |
| `IoProvider`, `useSocket` *(Legacy)* | Unmaintained `socket.io-react-hook` API | Legacy only | Shares connections by namespace; avoid in new code |

---

## 5. Gotchas & Common Mistakes

- **Relying on `socket.io-react-hook` in new production apps:** The package is stale (`2.4.5`) and risks React 19 peer-dependency or maintenance dead-ends.
- **Returning a fresh object literal from `getSnapshot()`:** Causes an infinite render loop in `useSyncExternalStore`. Only replace `this.snapshot` when an event actually mutates state.
- **Ignoring expired handshake tokens:** Socket.IO sends `auth: { token }` only during the initial handshake. Re-connect with the refreshed token when auth changes.
- **Not resyncing REST state on reconnect:** Events emitted while offline are missed; trigger TanStack Query invalidation on reconnect.

---

## 6. Layer Fit & Replaceability

`socket.io-client` belongs strictly inside **`api/`** behind a `RealtimeClient` interface, and `useSyncExternalStore` lives in **`model/`**. `ui/` components only receive `{ connected, items, onMarkRead }`. Because of this boundary, migrating off `socket.io-react-hook` (or swapping Socket.IO for native `WebSocket` / SSE / Ably) requires updating only the `api/` adapter without touching `model/`, `domain/`, or `ui/`.

---

## 7. Official Links & Further Reading

- [Socket.IO Client Docs (socket.io)](https://socket.io/docs/v4/client-api/)
- [React `useSyncExternalStore` Docs (react.dev)](https://react.dev/reference/react/useSyncExternalStore)
- Deep dive in this track: [Browser APIs in React](../25-browser-apis-in-react/README.md) & [API Integration](../11-api-integration/README.md)
