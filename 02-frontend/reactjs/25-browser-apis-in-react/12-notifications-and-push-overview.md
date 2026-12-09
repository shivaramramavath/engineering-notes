# Notifications and Push Overview

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 18+ `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; Notification permission is synchronized via `useSyncExternalStore` + Permissions API, while background Web Push requires a Service Worker (`PushManager`).

---

## 1. Concept Overview

Web apps often want to alert users about incoming messages, completed exports, or build status even when the user is looking at another window.

In plain words, there are **two distinct layers** to browser notifications:
1. **Local Notifications (`window.Notification`)**: Displayed by a currently open tab via `new Notification(title, { body, icon })` once `Notification.permission === 'granted'`.
2. **Web Push (`ServiceWorkerRegistration.pushManager`)**: Delivers notifications from your server via a browser push service *even when the tab is closed*, waking a registered Service Worker's `push` event handler.

```mermaid
flowchart LR
    PERM["Notification.permission + Permissions API"] -->|"useSyncExternalStore / effect"| HOOK["shared/dom-hooks/useNotifications"]
    CLICK["User Clicks 'Enable Alerts'"] -->|"requestPermission()"| HOOK
    HOOK -->|"permission, notify()"| VM["model/ ViewModel"]
    VM -->|"props"| UI["ui/ NotificationOptInCard"]
    SW["Service Worker (push event)"] -.->|"when tab closed"| OS["OS Notification Center"]
```

---

## 2. Key Mechanics & Architecture

### Permission Lifecycle

- `Notification.permission` can be `'default'` (not asked yet), `'granted'`, or `'denied'`.
- **Golden Rule**: Never call `Notification.requestPermission()` on page load! Browsers (Chrome, Firefox, Safari) increasingly block or auto-quiet unsolicited permission prompts. Always trigger `requestPermission()` from an explicit user click (`"Enable desktop alerts"`).
- **Secure context**: Requires `https://` or `http://localhost`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `requestPermission()` and `new Notification(...)` run in event handlers / `model/` actions; permission change listeners attach in `useEffect` (**Commit Phase**). |
| **Batching Semantics** | Async `await Notification.requestPermission()` state updates batch automatically in React 19. |
| **StrictMode Behavior** | Cleaning up `PermissionStatus` listeners and `notification.close()` on unmount keeps StrictMode clean. |
| **React Compiler Impact** | `requestPermission` and `notify` callbacks are automatically memoized or stabilized cleanly. |

---

## 3. Real-World Code Examples

### 3.1 Neutral SSR-Safe `useNotifications` Hook (`shared/dom-hooks/useNotifications.ts`)

```ts
// src/shared/dom-hooks/useNotifications.ts
import { useCallback, useEffect, useState } from 'react';

export type NotificationSupportState = NotificationPermission | 'unsupported';

export function useNotifications() {
  const isSupported = typeof window !== 'undefined' && 'Notification' in window;

  const [permission, setPermission] = useState<NotificationSupportState>(() =>
    isSupported ? window.Notification.permission : 'unsupported',
  );

  useEffect(() => {
    if (!isSupported || !navigator.permissions?.query) return;

    let cancelled = false;
    let statusRef: PermissionStatus | null = null;
    const sync = () => {
      if (!cancelled) setPermission(window.Notification.permission);
    };

    navigator.permissions
      .query({ name: 'notifications' })
      .then((status) => {
        if (cancelled) return;
        statusRef = status;
        sync();
        status.addEventListener('change', sync);
      })
      .catch(() => {
        // Safari/older browsers may not support querying 'notifications'
      });

    return () => {
      cancelled = true;
      statusRef?.removeEventListener('change', sync);
    };
  }, [isSupported]);

  const requestPermission = useCallback(async (): Promise<NotificationSupportState> => {
    if (!isSupported) return 'unsupported';
    const result = await window.Notification.requestPermission();
    setPermission(result);
    return result;
  }, [isSupported]);

  const notify = useCallback(
    (title: string, options?: NotificationOptions): Notification | null => {
      if (!isSupported || window.Notification.permission !== 'granted') return null;
      return new window.Notification(title, options);
    },
    [isSupported],
  );

  return { isSupported, permission, requestPermission, notify };
}
```

### 3.2 Pure `ui/` Opt-In Card

```tsx
// src/features/alerts/ui/NotificationOptInCard.tsx
export interface NotificationOptInCardProps {
  permission: NotificationPermission | 'unsupported';
  onEnable: () => void;
  onTestAlert: () => void;
}

export function NotificationOptInCard({
  permission,
  onEnable,
  onTestAlert,
}: NotificationOptInCardProps) {
  if (permission === 'unsupported') {
    return <p className="text-sm text-slate-600">Desktop notifications are not supported in this browser.</p>;
  }

  return (
    <section aria-label="Desktop alerts" className="rounded-lg border p-4">
      <p className="text-sm font-medium">Status: {permission}</p>
      {permission === 'default' ? (
        <button type="button" onClick={onEnable} className="mt-2 rounded bg-slate-900 px-3 py-1.5 text-sm text-white">
          Enable desktop alerts
        </button>
      ) : null}
      {permission === 'granted' ? (
        <button type="button" onClick={onTestAlert} className="mt-2 rounded border px-3 py-1.5 text-sm">
          Send test notification
        </button>
      ) : null}
      {permission === 'denied' ? (
        <p className="mt-2 text-xs text-amber-800">
          Notifications are blocked in your browser settings. Enable them in site permissions to receive alerts.
        </p>
      ) : null}
    </section>
  );
}
```

### 3.3 Web Push Architecture Overview (Service Worker + VAPID)

For notifications when the browser tab is **closed**, React's role is only to obtain permission and register the `PushSubscription` via `navigator.serviceWorker.ready`:
1. `model/` calls `registration.pushManager.subscribe({ userVisibleOnly: true, applicationServerKey: vapidPublicKey })`.
2. `api/` POSTs the resulting `PushSubscription` JSON (`endpoint`, `keys.p256dh`, `keys.auth`) to your backend.
3. Your backend sends encrypted Web Push payloads; the Service Worker (`sw.js`) receives `self.addEventListener('push', ...)` and calls `self.registration.showNotification(...)`.

### 3.4 Failure Mode & Fix: Calling `new Notification()` While Tab Is Visible Without Checking

Showing an OS notification when the user is *already looking* at the active tab feels noisy and redundant. Pair `useNotifications()` with `usePageVisibility()` in `model/`: show an in-app toast when `isVisible === true`, and fire an OS `Notification` only when `!isVisible`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `Notification.requestPermission()` on page mount | Triggers browser anti-spam quiet UI and high `'denied'` rates. | Only call `requestPermission()` inside an explicit user click handler. |
| Calling `new Notification(...)` without checking `permission === 'granted'` | Silently fails or throws in strict environments. | Guard with `permission === 'granted'` and `'Notification' in window`. |
| Firing OS notifications when the user is actively viewing the tab | Duplicate/annoying alert when an in-app toast is clearer. | Check `usePageVisibility()`: in-app toast if visible, OS `Notification` if hidden. |
| Assuming `new Notification()` works when all tabs are closed | `window.Notification` only lives inside an open tab. | Use Service Worker + `PushManager` for background push notifications. |
| Putting `fetch('/api/push-subscribe')` inside `ui/NotificationOptInCard.tsx` | Violates `RR_ARCHITECTURE_RULES.md`. | Keep `ui/` pure props-only; send subscription via `api/` called from `model/`. |
| Ignoring `notification.onclick` cleanup / `tag` deduplication | Clicking a notification doesn't focus the tab, or 10 updates spawn 10 popups. | Pass `tag: 'build-status'` to coalesce updates and attach `onclick` -> `window.focus()`. |

---

## 5. React Internals: Beneath the Abstraction

`Notification` instances live outside React's Fiber tree. Returning `Notification | null` from `notify()` lets `model/` attach `notification.onclick = () => window.focus()` or close stale notifications on unmount without storing DOM/OS handles in React state.

---

## 6. Performance, Bundling & React Compiler

- **Zero bundle cost**: Native Web Notifications API; no third-party wrapper needed.
- **Coalesce with `tag`**: Passing `{ tag: 'chat-room-1' }` lets the OS replace the previous notification instead of stacking duplicates.

---

## 7. Accessibility (a11y) & Usability

- **Never rely solely on OS notifications**: Screen-reader users or users with OS Do Not Disturb enabled will miss OS popups; always mirror critical alerts in an in-app `aria-live="polite"` region.
- **Clear permission recovery instructions**: When `permission === 'denied'`, explain in plain words how to re-enable notifications in browser site settings.

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `window.Notification` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useNotifications.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { useNotifications } from '../useNotifications';

afterEach(() => {
  vi.unstubAllGlobals();
});

describe('useNotifications', () => {
  it('requests permission and creates Notification when granted', async () => {
    const MockNotification = vi.fn() as unknown as typeof Notification;
    Object.defineProperty(MockNotification, 'permission', { configurable: true, value: 'default' });
    MockNotification.requestPermission = vi.fn().mockImplementation(async () => {
      Object.defineProperty(MockNotification, 'permission', { configurable: true, value: 'granted' });
      return 'granted';
    });

    vi.stubGlobal('Notification', MockNotification);

    const { result } = renderHook(() => useNotifications());
    expect(result.current.permission).toBe('default');

    await act(async () => {
      const next = await result.current.requestPermission();
      expect(next).toBe('granted');
    });

    act(() => {
      result.current.notify('Build passed', { body: 'All 42 checks succeeded' });
    });

    expect(MockNotification).toHaveBeenCalledWith('Build passed', { body: 'All 42 checks succeeded' });
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Grant notification permission via `await context.grantPermissions(['notifications']);`
- Verify `NotificationOptInCard` renders `"Status: granted"` and clicking `"Send test notification"` triggers `new Notification(...)` without throwing.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `Notification.requestPermission()` | Manual batching required in async `.then` handlers. |
| **React 18** | Automatic batching in async handlers | `setPermission` after `await requestPermission()` batches cleanly. |
| **React 19** | Actions (`useActionState`) + React Compiler 1.0 | Can wire opt-in toggle directly with React 19 form Actions if persisted to a backend `api/`. |

---

## 10. Security & Hardening

- **Sanitize notification text**: Notification bodies are plain text (not HTML), but still strip control characters or sensitive PII (like full account numbers or OTPs) so lock-screen previews don't leak secrets.
- **VAPID key hygiene**: Only the VAPID *public* key belongs in client code; the VAPID *private* key must stay strictly on the server.

---

## 11. Real-World Case Study

A CI/CD dashboard wanted to notify engineers when 10-minute production builds finished. By combining `usePageVisibility()` and `useNotifications()` in `model/useBuildAlertViewModel.ts`, builds finishing while the engineer is on the tab show a subtle Sonner toast, while builds finishing while the engineer is in their IDE fire a coalesced OS notification (`tag: buildId`) that focuses the browser tab on click.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `window.Notification` and Web Push (`PushManager`)?</summary>

`window.Notification` only works while your web page is open in a tab. Web Push uses a Service Worker (`PushManager` + VAPID) so your server can wake the browser and display notifications even when all tabs are closed.

</details>

<details>
<summary>2. Why should you never call `Notification.requestPermission()` on initial page load?</summary>

Modern browsers suppress or auto-block unsolicited permission prompts, and once a user clicks Block (`'denied'`), your app cannot prompt them again. Always ask after an explicit user click.

</details>

<details>
<summary>3. How do you prevent duplicate OS notifications for rapid updates?</summary>

Pass a shared `tag` option (`new Notification(title, { tag: 'job-123' })`) so the OS replaces the existing notification with the same tag.

</details>

<details>
<summary>4. Why combine `useNotifications` with `usePageVisibility`?</summary>

If the user is already viewing the tab (`isVisible === true`), an in-app toast is less intrusive than an OS popup; reserve OS notifications for when `!isVisible`.

</details>

<details>
<summary>5. How do you test `Notification` in Vitest/jsdom?</summary>

Stub `globalThis.Notification` with `vi.stubGlobal`, mock `Notification.requestPermission`, and assert the constructor was called with the expected title and options.

</details>

<details>
<summary>6. How does Playwright test notification permissions in Chromium?</summary>

Use `await context.grantPermissions(['notifications'])` on the `BrowserContext`.

</details>

<details>
<summary>7. What is `userVisibleOnly: true` in `pushManager.subscribe`?</summary>

It is a browser requirement guaranteeing that every Web Push message received by the Service Worker will display a visible notification to the user (preventing silent background tracking).

</details>

<details>
<summary>8. Where should `PushSubscription` persistence live in our layered architecture?</summary>

`api/` defines the `PushApiClient` interface to POST the subscription to your backend, `model/` coordinates `useNotifications` + `PushManager` + `api/`, and `ui/` stays pure props-only.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a visibility-aware `notifyIfHidden` helper in `model/`</summary>

Call `notify(title, { body })` only when `isVisible` is `false`, otherwise call `onInAppToast(title)`.

```ts
export function dispatchAlert({
  isVisible,
  title,
  body,
  notify,
  onInAppToast,
}: {
  isVisible: boolean;
  title: string;
  body: string;
  notify: (t: string, opts?: NotificationOptions) => unknown;
  onInAppToast: (t: string) => void;
}) {
  if (isVisible) onInAppToast(title);
  else notify(title, { body });
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Render a pure `ui/` notification preference toggle</summary>

Accept `enabled: boolean`, `disabled: boolean`, and `onToggle: () => void` props.

```tsx
export function AlertToggle({ enabled, disabled, onToggle }: { enabled: boolean; disabled: boolean; onToggle: () => void }) {
  return (
    <button type="button" role="switch" aria-checked={enabled} disabled={disabled} onClick={onToggle}>
      {enabled ? 'Alerts On' : 'Alerts Off'}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Auto-close a `Notification` on component unmount</summary>

Store the returned `Notification` in a `useRef` and call `notificationRef.current?.close()` in `useEffect` cleanup.

```ts
import { useEffect, useRef } from 'react';

export function useAutoClosingNotification() {
  const ref = useRef<Notification | null>(null);
  useEffect(() => () => ref.current?.close(), []);
  return ref;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Focus the browser window when user clicks a notification</summary>

Attach `n.onclick = () => { window.focus(); n.close(); }` inside a helper.

```ts
export function showFocusableNotification(title: string, body: string) {
  if (typeof window === 'undefined' || !('Notification' in window) || Notification.permission !== 'granted') {
    return null;
  }
  const n = new Notification(title, { body });
  n.onclick = () => {
    window.focus();
    n.close();
  };
  return n;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a `domain/` Zod schema for Web Push subscription JSON</summary>

Validate `{ endpoint, keys: { p256dh, auth } }` before sending to `api/`.

```ts
import { z } from 'zod';

export const PushSubscriptionSchema = z.object({
  endpoint: z.string().url(),
  keys: z.object({
    p256dh: z.string().min(1),
    auth: z.string().min(1),
  }),
});

export type PushSubscriptionDto = z.infer<typeof PushSubscriptionSchema>;
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Playwright test for granted notification UI</summary>

Grant `'notifications'` permission in Playwright, visit `/alerts`, and assert `"Send test notification"` is visible.

```ts
import { expect, test } from '@playwright/test';

test('shows test notification button when permission is granted', async ({ context, page }) => {
  await context.grantPermissions(['notifications']);
  await page.goto('/alerts');
  await expect(page.getByRole('button', { name: /send test notification/i })).toBeVisible();
});
```

</details>

---

**Navigation:** [← Previous: Geolocation & Permissions API](./11-geolocation-and-the-permissions-api.md) | [Module Index](./README.md) | [Next: Fullscreen & Pointer Lock →](./13-fullscreen-and-pointer-lock.md)
