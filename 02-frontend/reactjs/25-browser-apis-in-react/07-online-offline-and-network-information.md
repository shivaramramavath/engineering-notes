# Online/Offline and Network Information

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 18+ `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; cached snapshot reference in `useNetworkStatus` prevents infinite re-renders with `useSyncExternalStore`.

---

## 1. Concept Overview

Web applications run on trains, planes, and spotty cellular connections. Knowing when the device loses network connectivity—or is on a slow/metered connection—lets your app show an honest offline banner, disable destructive actions, or skip heavy video preloads.

In plain words, the browser provides two related APIs:
1. **`navigator.onLine` + `online` / `offline` events**: Reports whether the OS has a network interface up (`true` or `false`). Note: `navigator.onLine === true` does *not* guarantee internet reachability (e.g., captive hotel Wi-Fi), only that a local network link exists; `false` reliably means offline.
2. **Network Information API (`navigator.connection`)**: Chromium-only (experimental/optional) API exposing `effectiveType` (`'4g' | '3g' | '2g' | 'slow-2g'`), `saveData` (user enabled Data Saver), and `downlink`, plus a `'change'` event.

```mermaid
flowchart LR
    WIN["window online / offline"] -->|"useSyncExternalStore"| NET["shared/dom-hooks/useOnlineStatus"]
    CONN["navigator.connection (optional)"] -->|"change event"| INFO["shared/dom-hooks/useNetworkInfo"]
    NET --> VM["model/ ViewModel"]
    INFO --> VM
    VM -->|"isOnline, saveData"| UI["ui/ OfflineBanner / MediaCard"]
```

---

## 2. Key Mechanics & Architecture

### Caching Object Snapshots for `navigator.connection`

Because `navigator.connection` exposes multiple fields (`effectiveType`, `saveData`), returning a fresh `{ effectiveType, saveData }` object from `getSnapshot()` on every call would cause `useSyncExternalStore` to loop infinitely. Instead, cache the latest snapshot object in module scope and replace it **only** when a field actually changes.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot` runs during **Render Phase**; `subscribe` attaches `online`/`offline` and `connection.change` listeners during **Commit Phase**. |
| **Batching Semantics** | Network event callbacks batch state updates automatically in React 19. |
| **StrictMode Behavior** | Double subscribe/unsubscribe in dev verifies zero leaked `window` or `navigator.connection` listeners. |
| **React Compiler Impact** | Module-level `subscribe` and cached `getSnapshot` are stable; React Compiler 1.0 memoizes downstream JSX automatically. |

---

## 3. Real-World Code Examples

### 3.1 `useOnlineStatus` (`shared/dom-hooks/useOnlineStatus.ts`)

```ts
// src/shared/dom-hooks/useOnlineStatus.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

function getSnapshot(): boolean {
  return typeof navigator === 'undefined' ? true : navigator.onLine;
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(subscribe, getSnapshot, () => true);
}
```

### 3.2 `useNetworkInfo` with Cached Snapshot (`shared/dom-hooks/useNetworkInfo.ts`)

```ts
// src/shared/dom-hooks/useNetworkInfo.ts
import { useSyncExternalStore } from 'react';

export interface NetworkInfoSnapshot {
  effectiveType: '4g' | '3g' | '2g' | 'slow-2g' | 'unknown';
  saveData: boolean;
}

interface NavigatorConnection extends EventTarget {
  effectiveType?: '4g' | '3g' | '2g' | 'slow-2g';
  saveData?: boolean;
}

const SERVER_SNAPSHOT: NetworkInfoSnapshot = {
  effectiveType: 'unknown',
  saveData: false,
};

let cachedSnapshot: NetworkInfoSnapshot = SERVER_SNAPSHOT;

function getConnection(): NavigatorConnection | undefined {
  if (typeof navigator === 'undefined') return undefined;
  return (navigator as Navigator & { connection?: NavigatorConnection }).connection;
}

function subscribe(callback: () => void): () => void {
  const conn = getConnection();
  if (!conn) return () => {};
  conn.addEventListener('change', callback);
  return () => conn.removeEventListener('change', callback);
}

function getSnapshot(): NetworkInfoSnapshot {
  const conn = getConnection();
  if (!conn) return SERVER_SNAPSHOT;

  const nextType = conn.effectiveType ?? 'unknown';
  const nextSaveData = Boolean(conn.saveData);

  if (
    cachedSnapshot.effectiveType === nextType &&
    cachedSnapshot.saveData === nextSaveData
  ) {
    return cachedSnapshot;
  }

  cachedSnapshot = { effectiveType: nextType, saveData: nextSaveData };
  return cachedSnapshot;
}

export function useNetworkInfo(): NetworkInfoSnapshot {
  return useSyncExternalStore(subscribe, getSnapshot, () => SERVER_SNAPSHOT);
}
```

### 3.3 Pure `ui/` Offline Banner & Data-Saver Aware Image

```tsx
// src/shared/ui/OfflineBanner.tsx
export interface OfflineBannerProps {
  isOnline: boolean;
}

export function OfflineBanner({ isOnline }: OfflineBannerProps) {
  if (isOnline) return null;

  return (
    <div
      role="status"
      aria-live="polite"
      className="bg-amber-100 px-4 py-2 text-center text-sm font-medium text-amber-950"
    >
      You are currently offline. Changes will sync when your connection returns.
    </div>
  );
}
```

### 3.4 Failure Mode & Fix: Uncached Object in `useNetworkInfo`

Without `cachedSnapshot`, `getSnapshot()` would return a brand-new `{ effectiveType, saveData }` object on every render, causing React to throw `"The result of getSnapshot should be cached to avoid an infinite loop"`. Caching `cachedSnapshot` and checking field equality fixes it completely.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Assuming `navigator.onLine === true` means the API server is reachable | `onLine` only checks local network interface status (captive portals and server outages still report `true`). | Combine `useOnlineStatus()` with real request error/retry state from TanStack Query in `model/`. |
| Assuming `navigator.connection` exists in Safari or Firefox | Network Information API is Chromium-only and non-standard. | Always feature-detect `navigator.connection` and fall back to `{ effectiveType: 'unknown', saveData: false }`. |
| Returning a new object literal from `getSnapshot()` | Triggers infinite re-render loop in `useSyncExternalStore`. | Cache the snapshot object and only allocate a new one when values change. |
| Blocking all UI interactions when `isOnline` is `false` | Local drafts, cached reads, and offline queues can still work! | Disable only network-required mutations or queue them in `model/`/`api/`. |
| Rendering `"You are offline"` on SSR via wrong `getServerSnapshot` | Flashes an offline banner on initial page load. | Always return `true` from `getServerSnapshot` in `useOnlineStatus`. |
| Putting retry queue logic inside `ui/OfflineBanner.tsx` | Violates `RR_ARCHITECTURE_RULES.md`. | Keep `OfflineBanner` pure props-only; manage retry/sync in `model/` + `api/`. |

---

## 5. React Internals: Beneath the Abstraction

`useSyncExternalStore` uses `Object.is(prevSnapshot, nextSnapshot)` to decide if a re-render is needed. In `useNetworkInfo`, returning `cachedSnapshot` when `effectiveType` and `saveData` are unchanged ensures `Object.is` returns `true`—zero wasted renders.

---

## 6. Performance, Bundling & React Compiler

- **Data Saver optimization**: Reading `saveData || effectiveType === 'slow-2g' || effectiveType === '2g'` in `model/` lets you serve lower-resolution images or disable video auto-play, dramatically improving TTI and bandwidth on slow connections.
- **Zero bundle cost**: Pure Web APIs, ~50 lines total.

---

## 7. Accessibility (a11y) & Usability

- **Polite announcements**: Use `role="status"` and `aria-live="polite"` on `<OfflineBanner />` so screen-reader users are informed when connectivity drops without interrupting their current task.
- **Clear disabled states**: When a submit button is disabled due to being offline, pair `disabled={!isOnline}` with visible helper text explaining why.

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `navigator.onLine` and `navigator.connection` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useOnlineStatus.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it } from 'vitest';
import { useOnlineStatus } from '../useOnlineStatus';

afterEach(() => {
  Object.defineProperty(navigator, 'onLine', { configurable: true, value: true });
});

describe('useOnlineStatus', () => {
  it('updates when browser goes offline and online', () => {
    Object.defineProperty(navigator, 'onLine', { configurable: true, value: true });
    const { result } = renderHook(() => useOnlineStatus());
    expect(result.current).toBe(true);

    act(() => {
      Object.defineProperty(navigator, 'onLine', { configurable: true, value: false });
      window.dispatchEvent(new Event('offline'));
    });
    expect(result.current).toBe(false);

    act(() => {
      Object.defineProperty(navigator, 'onLine', { configurable: true, value: true });
      window.dispatchEvent(new Event('online'));
    });
    expect(result.current).toBe(true);
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

Playwright supports real network offline emulation via `BrowserContext`:
- `await context.setOffline(true)` triggers the real `'offline'` event and sets `navigator.onLine = false` in Chromium!
- Assert `<OfflineBanner />` becomes visible, then call `await context.setOffline(false)` and assert it disappears.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useState` + `useEffect` on `online`/`offline` | Required manual SSR guards and could tear during async updates. |
| **React 18** | `useSyncExternalStore` | Standard pattern for `navigator.onLine` and `navigator.connection`. |
| **React 19** | `useSyncExternalStore` + React Compiler 1.0 | Zero breaking changes; works alongside React 19 Actions (`useActionState`) for offline form error handling. |

---

## 10. Security & Hardening

- **Never trust `navigator.onLine` for auth/security**: Always enforce authorization and idempotency keys on the server for queued offline mutations.
- **Data-Saver respect**: Never bypass `saveData` to force-preload large tracking/analytics bundles.

---

## 11. Real-World Case Study

A field-inspection tablet app used in basements with intermittent Wi-Fi needed clear connectivity feedback and bandwidth-aware photo uploads. `shared/dom-hooks/useOnlineStatus` and `useNetworkInfo` fed `model/useInspectionViewModel.ts`, which showed `<OfflineBanner />` when offline and automatically switched photo thumbnails to compressed previews when `saveData` or `2g` was detected.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `navigator.onLine === true` not guarantee internet access?</summary>

`navigator.onLine` only indicates that the OS has an active network interface (e.g., connected to Wi-Fi or Ethernet). Captive portals, DNS failures, or backend outages still report `navigator.onLine === true`.

</details>

<details>
<summary>2. Which browsers support `navigator.connection`?</summary>

Chromium-based browsers (Chrome, Edge, Android WebView). Firefox and Safari do not ship it, so you must feature-detect `navigator.connection` and provide a safe fallback.

</details>

<details>
<summary>3. How do you avoid infinite loops when returning an object from `useSyncExternalStore`?</summary>

Cache the snapshot object in module/closure scope and return the exact same object reference unless one of its fields actually changed.

</details>

<details>
<summary>4. How does Playwright test offline mode in a real browser?</summary>

Call `await context.setOffline(true)` on the Playwright `BrowserContext`, which simulates network disconnection and fires the browser's native `'offline'` event.

</details>

<details>
<summary>5. What is `navigator.connection.saveData` used for?</summary>

It signals that the user enabled Data Saver mode in their browser/OS, so your app should skip heavy auto-playing media or serve lower-resolution images.

</details>

<details>
<summary>6. What should `getServerSnapshot` return for `useOnlineStatus`?</summary>

`true`, because if the browser is receiving SSR HTML it is online, and returning `true` avoids flashing an offline banner during hydration.

</details>

<details>
<summary>7. How does TanStack Query interact with online/offline status?</summary>

TanStack Query's `onlineManager` listens to `online`/`offline` events and pauses retries while offline, resuming automatically when connectivity returns.

</details>

<details>
<summary>8. Why should `OfflineBanner` use `role="status"` and `aria-live="polite"`?</summary>

So assistive technologies announce connectivity loss politely without interrupting the user's current screen-reader utterance.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a pure `ui/` `AdaptiveMediaSlot`</summary>

Render a high-res `<video>` only when `!isLowBandwidth`, otherwise render a static poster `<img>` with a `"Load video"` button.

```tsx
export function AdaptiveMediaSlot({
  isLowBandwidth,
  posterSrc,
  videoSrc,
  onForceLoad,
}: {
  isLowBandwidth: boolean;
  posterSrc: string;
  videoSrc: string;
  onForceLoad: () => void;
}) {
  if (isLowBandwidth) {
    return (
      <div>
        <img src={posterSrc} alt="Video preview" />
        <button type="button" onClick={onForceLoad}>Load video (Data Saver active)</button>
      </div>
    );
  }
  return <video src={videoSrc} poster={posterSrc} controls />;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Classify low bandwidth in `domain/`</summary>

Write a pure `domain/` function `isLowBandwidth(info: { effectiveType: string; saveData: boolean }): boolean`.

```ts
export function isLowBandwidth(info: { effectiveType: string; saveData: boolean }): boolean {
  return info.saveData || info.effectiveType === '2g' || info.effectiveType === 'slow-2g';
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Test `useNetworkInfo` caching in Vitest</summary>

Verify `useNetworkInfo` returns the exact same object reference across re-renders when `connection` fields haven't changed, and updates when `'change'` fires.

```tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it } from 'vitest';
import { useNetworkInfo } from '../useNetworkInfo';

afterEach(() => {
  delete (navigator as Navigator & { connection?: unknown }).connection;
});

describe('useNetworkInfo', () => {
  it('caches snapshot and updates on change', () => {
    const target = new EventTarget() as EventTarget & { effectiveType: string; saveData: boolean };
    target.effectiveType = '4g';
    target.saveData = false;
    Object.defineProperty(navigator, 'connection', { configurable: true, value: target });

    const { result, rerender } = renderHook(() => useNetworkInfo());
    const firstRef = result.current;
    rerender();
    expect(result.current).toBe(firstRef);

    act(() => {
      target.effectiveType = '2g';
      target.dispatchEvent(new Event('change'));
    });
    expect(result.current.effectiveType).toBe('2g');
  });
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Render `<OfflineBanner />` in a pure `ui/` test</summary>

Assert `OfflineBanner` renders nothing when `isOnline={true}` and renders `role="status"` when `isOnline={false}`.

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { OfflineBanner } from '../OfflineBanner';

describe('OfflineBanner', () => {
  it('renders only when offline', () => {
    const { rerender } = render(<OfflineBanner isOnline />);
    expect(screen.queryByRole('status')).not.toBeInTheDocument();

    rerender(<OfflineBanner isOnline={false} />);
    expect(screen.getByRole('status')).toHaveTextContent(/offline/i);
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Playwright offline/online E2E test</summary>

Use `context.setOffline(true)` and `context.setOffline(false)` to verify `<OfflineBanner />` appears and disappears in Chromium.

```ts
import { expect, test } from '@playwright/test';

test('shows offline banner when network disconnects', async ({ context, page }) => {
  await page.goto('/');
  await context.setOffline(true);
  await expect(page.getByRole('status')).toContainText(/offline/i);

  await context.setOffline(false);
  await expect(page.getByRole('status')).toBeHidden();
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a `model/` hook disabling form submit while offline</summary>

Combine `useOnlineStatus()` with a `submit` action in `model/` so `canSubmit` is `false` offline and returns a user-friendly status message.

```ts
import { useOnlineStatus } from '../../../shared/dom-hooks/useOnlineStatus';

export function useCheckoutSubmitModel(isPending: boolean) {
  const isOnline = useOnlineStatus();
  return {
    canSubmit: isOnline && !isPending,
    offlineHint: isOnline ? null : 'Reconnect to the internet to complete your order.',
  };
}
```

</details>

---

**Navigation:** [← Previous: Page Visibility & Window Focus](./06-page-visibility-and-window-focus.md) | [Module Index](./README.md) | [Next: Storage Hooks with `useSyncExternalStore` →](./08-storage-hooks-with-usesyncexternalstore.md)
