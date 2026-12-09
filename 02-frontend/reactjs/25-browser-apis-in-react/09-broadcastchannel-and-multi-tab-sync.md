# `BroadcastChannel` and Multi-Tab Sync

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 19.2+ `useEffectEvent`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; native `BroadcastChannel` works across tabs, iframes, and Service Workers on the same origin.

---

## 1. Concept Overview

Sometimes you need tabs on the same origin to coordinate **ephemeral events** without writing to `localStorage`—for example:
- Logging out in one tab immediately signs out all other open tabs.
- Pausing audio/video playback in Tab A when the user hits Play in Tab B.
- Notifying open tabs to invalidate a TanStack Query cache after a mutation.

In plain words: **`BroadcastChannel`** is a browser-native pub/sub message bus for tabs, windows, and workers on the **same origin** (`https://app.example.com`). Any tab can create `new BroadcastChannel('auth-events')`, call `.postMessage(payload)`, and every *other* tab listening on `'auth-events'` receives the message instantly.

```mermaid
flowchart LR
    TAB1["Tab 1 (model/ action)"] -->|"channel.postMessage({ type: 'LOGOUT' })"| BC["BroadcastChannel('app-sync')"]
    BC -->|"onmessage (other tabs only)"| TAB2["Tab 2 (shared/dom-hooks/useBroadcastChannel)"]
    TAB2 -->|"validated via domain/ Zod"| VM2["Tab 2 model/ -> queryClient.clear()"]
```

---

## 2. Key Mechanics & Architecture

### `BroadcastChannel` Rules

1. **Same-origin only**: Tabs on different origins cannot communicate.
2. **Other tabs only**: Just like `localStorage`'s `'storage'` event, `postMessage` on a `BroadcastChannel` instance delivers to *other* instances on the same channel name, **not** the sender instance itself.
3. **Structured Clone Algorithm**: You can send plain objects, arrays, numbers, and strings (no functions or DOM nodes).
4. **Explicit `channel.close()`**: Always close the channel in `useEffect` cleanup so tabs don't leak channel handles—especially in React 19 StrictMode.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `new BroadcastChannel(name)` and `onmessage` attachment run in `useEffect` (**Commit Phase**). |
| **Batching Semantics** | State updates inside `onmessage` batch automatically in React 19. |
| **StrictMode Behavior** | StrictMode mounts -> calls `channel.close()` -> re-opens cleanly in dev. |
| **React Compiler Impact** | `useEffectEvent(onMessage)` keeps the channel open even if the parent's `onMessage` callback changes identity. |

---

## 3. Real-World Code Examples

### 3.1 Neutral SSR-Safe `useBroadcastChannel` (`shared/dom-hooks/useBroadcastChannel.ts`)

```ts
// src/shared/dom-hooks/useBroadcastChannel.ts
import { useCallback, useEffect, useEffectEvent, useRef } from 'react';

export function useBroadcastChannel<TMessage>(
  channelName: string,
  onMessage: (data: TMessage) => void,
) {
  const channelRef = useRef<BroadcastChannel | null>(null);
  const handleMessage = useEffectEvent(onMessage);

  useEffect(() => {
    if (typeof BroadcastChannel === 'undefined') return;

    const channel = new BroadcastChannel(channelName);
    channelRef.current = channel;

    channel.onmessage = (event: MessageEvent<TMessage>) => {
      handleMessage(event.data);
    };

    return () => {
      channel.close();
      channelRef.current = null;
    };
  }, [channelName]);

  const postMessage = useCallback((data: TMessage) => {
    channelRef.current?.postMessage(data);
  }, []);

  return { postMessage };
}
```

### 3.2 Layered Auth Sync (`domain/` Schema + `model/` Hook + Pure `ui/`)

```ts
// src/features/auth/domain/authSyncMessage.ts
import { z } from 'zod';

export const AuthSyncMessageSchema = z.discriminatedUnion('type', [
  z.object({ type: z.literal('SIGNED_OUT') }),
  z.object({ type: z.literal('SESSION_REFRESHED'), userId: z.string().min(1) }),
]);

export type AuthSyncMessage = z.infer<typeof AuthSyncMessageSchema>;
```

```ts
// src/features/auth/model/useAuthTabSync.ts
import { useQueryClient } from '@tanstack/react-query';
import { useBroadcastChannel } from '../../../shared/dom-hooks/useBroadcastChannel';
import { AuthSyncMessageSchema, type AuthSyncMessage } from '../domain/authSyncMessage';

export function useAuthTabSync(onSignedOut: () => void) {
  const queryClient = useQueryClient();

  const { postMessage } = useBroadcastChannel<unknown>('auth-sync', (raw) => {
    const parsed = AuthSyncMessageSchema.safeParse(raw);
    if (!parsed.success) return;

    if (parsed.data.type === 'SIGNED_OUT') {
      queryClient.clear();
      onSignedOut();
    } else if (parsed.data.type === 'SESSION_REFRESHED') {
      void queryClient.invalidateQueries();
    }
  });

  const broadcastSignOut = () => {
    const msg: AuthSyncMessage = { type: 'SIGNED_OUT' };
    postMessage(msg);
  };

  return { broadcastSignOut };
}
```

```tsx
// src/features/auth/ui/SignOutButton.tsx
export interface SignOutButtonProps {
  onSignOut: () => void;
}

export function SignOutButton({ onSignOut }: SignOutButtonProps) {
  return (
    <button type="button" onClick={onSignOut} className="rounded border px-3 py-1.5 text-sm">
      Sign out everywhere
    </button>
  );
}
```

### 3.3 Failure Mode & Fix: Posting Before Mount or After Unmount

Calling `postMessage` after `channel.close()` throws `InvalidStateError: Failed to execute 'postMessage' on 'BroadcastChannel': Channel is closed`. Setting `channelRef.current = null` in cleanup and using optional chaining `channelRef.current?.postMessage(data)` prevents this completely.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Trusting `event.data` without runtime validation | Another script, extension, or older tab version can post malformed payloads. | Validate every incoming message with a `domain/` Zod schema (`safeParse`). |
| Calling `queryClient` inside `shared/dom-hooks/` | Couples neutral hook to TanStack Query. | Keep `useBroadcastChannel` generic; handle query invalidation in `model/`. |
| Forgetting `channel.close()` in `useEffect` cleanup | Leaks channel listeners in StrictMode and keeps background tabs alive. | Always call `channel.close()` and clear `channelRef.current = null`. |
| Using `BroadcastChannel` to send messages to the *same* component | `BroadcastChannel` does not echo messages back to the sender instance. | Update local state directly in the sender, and `postMessage` for other tabs. |
| Sending huge binary blobs every few milliseconds | Structured cloning large payloads blocks the main thread. | Send small event signals (`{ type: 'INVALIDATE', id }`) and let tabs fetch or read IndexedDB. |
| Skipping `typeof BroadcastChannel === 'undefined'` check | Crashes during SSR or older environments. | Guard inside `useEffect` before constructing `new BroadcastChannel`. |

---

## 5. React Internals: Beneath the Abstraction

Because `useBroadcastChannel` uses React 19.2's `useEffectEvent(onMessage)`, the `BroadcastChannel` connection only opens **once** per `channelName` mount—even if the parent re-renders with a fresh inline `onMessage` closure. On unmount (or StrictMode's simulated unmount), `channel.close()` detaches the port cleanly.

---

## 6. Performance, Bundling & React Compiler

- **Zero network cost**: Messages stay in-process/IPC inside the browser.
- **Zero bundle cost**: Native Web API, ~30 lines of TypeScript.

---

## 7. Accessibility (a11y) & Usability

- **Warn before redirecting**: If another tab triggers a sign-out, show a clear status banner or redirect cleanly with a message (`"You were signed out in another tab"`) rather than silently breaking buttons.

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `BroadcastChannel` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useBroadcastChannel.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { useBroadcastChannel } from '../useBroadcastChannel';

class MockBroadcastChannel {
  static channels = new Map<string, Set<MockBroadcastChannel>>();
  onmessage: ((ev: MessageEvent) => void) | null = null;
  constructor(public name: string) {
    const set = MockBroadcastChannel.channels.get(name) ?? new Set();
    set.add(this);
    MockBroadcastChannel.channels.set(name, set);
  }
  postMessage(data: unknown) {
    MockBroadcastChannel.channels.get(this.name)?.forEach((ch) => {
      if (ch !== this) ch.onmessage?.({ data } as MessageEvent);
    });
  }
  close() {
    MockBroadcastChannel.channels.get(this.name)?.delete(this);
  }
}

beforeEach(() => {
  vi.stubGlobal('BroadcastChannel', MockBroadcastChannel);
});

afterEach(() => {
  MockBroadcastChannel.channels.clear();
  vi.unstubAllGlobals();
});

describe('useBroadcastChannel', () => {
  it('delivers messages to other subscribers on the same channel', () => {
    const onReceiveB = vi.fn();
    const { result: sender } = renderHook(() => useBroadcastChannel('sync', vi.fn()));
    renderHook(() => useBroadcastChannel('sync', onReceiveB));

    act(() => {
      sender.current.postMessage({ type: 'PING' });
    });

    expect(onReceiveB).toHaveBeenCalledWith({ type: 'PING' });
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Open `tab1` and `tab2` in the same `BrowserContext`.
- Click `"Sign out everywhere"` in `tab1` and assert `tab2` clears its protected view and navigates to `/login`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `useRef` for `onMessage` | Required manual `onMessageRef.current = onMessage` boilerplate. |
| **React 18** | Automatic batching in `onmessage` | Multiple state updates in `onmessage` batch cleanly. |
| **React 19 (19.2–19.3)** | `useEffectEvent` | Replaces manual `onMessageRef` pattern cleanly inside `useBroadcastChannel`. |

---

## 10. Security & Hardening

- **Validate every message**: Treat `BroadcastChannel` payloads like untrusted external input—always run `Zod.safeParse()` in `domain/` before acting on them.
- **Same-origin isolation**: `BroadcastChannel` is already origin-scoped, but never put sensitive secrets in messages if third-party scripts run on the same origin.

---

## 11. Real-World Case Study

A SaaS audio/podcast player allowed users to open multiple tabs, leading to two tabs playing audio simultaneously. By adding `shared/dom-hooks/useBroadcastChannel('player-sync', ...)` in `model/useAudioPlayerViewModel.ts`, hitting Play in any tab broadcasts `{ type: 'PLAYING', tabId }` so all other tabs pause immediately.

---

## 12. Interview Q&A

<details>
<summary>1. How does `BroadcastChannel` differ from `localStorage` `'storage'` events?</summary>

`BroadcastChannel` is an in-memory pub/sub bus for ephemeral events without touching disk-backed storage, and works across tabs, iframes, and Service Workers on the same origin.

</details>

<details>
<summary>2. Does `BroadcastChannel.postMessage` trigger `onmessage` on the sender instance?</summary>

No—it delivers only to *other* `BroadcastChannel` instances with the same channel name on the same origin.

</details>

<details>
<summary>3. Why must you call `channel.close()` in `useEffect` cleanup?</summary>

To release browser IPC resources and prevent duplicate message handlers during React 19 StrictMode double-mounts or component unmounts.

</details>

<details>
<summary>4. Why validate incoming `BroadcastChannel` messages with Zod?</summary>

Different tab versions during a deployment (old tab vs new tab) or browser extensions can send unexpected shapes; `safeParse()` prevents runtime crashes.

</details>

<details>
<summary>5. How does `useEffectEvent` simplify `useBroadcastChannel`?</summary>

It lets `channel.onmessage` call the latest `onMessage` prop without closing and reopening the `BroadcastChannel` on every parent render.

</details>

<details>
<summary>6. What types of data can `BroadcastChannel.postMessage` send?</summary>

Anything supported by the Structured Clone Algorithm (objects, arrays, primitives, `Blob`, `ArrayBuffer`), but not functions or DOM nodes.

</details>

<details>
<summary>7. Can `BroadcastChannel` communicate across different subdomains?</summary>

No, it is strictly same-origin (protocol + domain + port must match).

</details>

<details>
<summary>8. How do you test `BroadcastChannel` in Playwright?</summary>

Create two `Page`s in the same `BrowserContext`, trigger an action in page 1, and assert the synced state change in page 2.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Broadcast a `"THEME_CHANGED"` event across tabs</summary>

Create a `useThemeBroadcast` hook in `model/` that posts `{ theme }` and updates local state when another tab posts.

```ts
import { useBroadcastChannel } from '../../../shared/dom-hooks/useBroadcastChannel';

export function useThemeBroadcast(onRemoteTheme: (theme: 'light' | 'dark') => void) {
  const { postMessage } = useBroadcastChannel<{ theme: 'light' | 'dark' }>('theme-sync', (msg) => {
    if (msg?.theme === 'light' || msg?.theme === 'dark') onRemoteTheme(msg.theme);
  });
  return { broadcastTheme: (theme: 'light' | 'dark') => postMessage({ theme }) };
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a pure `ui/` `"Synced across tabs"` toast trigger</summary>

Render a pure status message when `remoteSyncNotice` prop is non-null.

```tsx
export function SyncNotice({ message }: { message: string | null }) {
  if (!message) return null;
  return <p role="status" className="text-xs text-slate-600">{message}</p>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Deduplicate messages with a unique `senderId`</summary>

Generate a `crypto.randomUUID()` per hook instance and ignore messages whose `senderId` matches.

```ts
import { useRef } from 'react';
import { useBroadcastChannel } from './useBroadcastChannel';

export function useDeduplicatedChannel<T>(name: string, onMessage: (payload: T) => void) {
  const tabIdRef = useRef(typeof crypto !== 'undefined' ? crypto.randomUUID() : 'ssr');
  const { postMessage } = useBroadcastChannel<{ senderId: string; payload: T }>(name, (msg) => {
    if (msg.senderId !== tabIdRef.current) onMessage(msg.payload);
  });
  return { postMessage: (payload: T) => postMessage({ senderId: tabIdRef.current, payload }) };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Test `useAuthTabSync` with Zod rejection</summary>

Verify in Vitest that posting `{ type: 'UNKNOWN' }` does not call `onSignedOut`.

```tsx
// Using MockBroadcastChannel from Section 8.1:
// Post { type: 'UNKNOWN' } -> expect(onSignedOut).not.toHaveBeenCalled();
// Post { type: 'SIGNED_OUT' } -> expect(onSignedOut).toHaveBeenCalledTimes(1);
```

</details>

<details>
<summary>Exercise 5 (Hard): Coordinate single-active-audio across tabs</summary>

Write a `useSingleAudioCoordinator` hook that pauses a `<audio>` element when another tab broadcasts `PLAYING`.

```tsx
import { useRef } from 'react';
import { useBroadcastChannel } from '../../../shared/dom-hooks/useBroadcastChannel';

export function CoordinatedAudio({ src }: { src: string }) {
  const audioRef = useRef<HTMLAudioElement | null>(null);
  const { postMessage } = useBroadcastChannel<{ type: 'PLAYING' }>('audio-sync', (msg) => {
    if (msg.type === 'PLAYING') audioRef.current?.pause();
  });

  return <audio ref={audioRef} src={src} controls onPlay={() => postMessage({ type: 'PLAYING' })} />;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Playwright test for multi-tab sign-out</summary>

Open two tabs, sign out on tab 1, and assert tab 2 shows the signed-out state.

```ts
import { expect, test } from '@playwright/test';

test('signs out all open tabs via BroadcastChannel', async ({ context }) => {
  const tab1 = await context.newPage();
  const tab2 = await context.newPage();
  await tab1.goto('/dashboard');
  await tab2.goto('/dashboard');

  await tab1.getByRole('button', { name: /sign out everywhere/i }).click();
  await expect(tab2).toHaveURL(/\/login/);
});
```

</details>

---

**Navigation:** [← Previous: Storage Hooks with `useSyncExternalStore`](./08-storage-hooks-with-usesyncexternalstore.md) | [Module Index](./README.md) | [Next: Clipboard & Web Share →](./10-clipboard-and-web-share.md)
