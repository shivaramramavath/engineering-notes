# Page Visibility and Window Focus

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 18+ `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; module-level `subscribe` and `getSnapshot` functions remain 100% stable across renders with React Compiler 1.0.

---

## 1. Concept Overview

Users constantly switch tabs, minimize windows, or click into another application. Running background polling, video playback, or animations while a tab is hidden wastes battery and server bandwidth.

In plain words, the browser exposes two complementary signals:
1. **Page Visibility API (`document.visibilityState` / `visibilitychange`)**: Tells you whether the tab is actually visible (`'visible'`) or hidden (`'hidden'`—minimized, background tab, or screen locked).
2. **Window Focus (`document.hasFocus()` / `window` `focus` & `blur`)**: Tells you whether the user's active keyboard/cursor focus is inside your window (a visible split-screen window might be `'visible'` yet blurred).

```mermaid
flowchart LR
    TAB["Tab Switched / Minimized"] -->|"visibilitychange"| VIS["shared/dom-hooks/usePageVisibility"]
    WIN["Window Alt-Tab / Click Outside"] -->|"focus / blur"| FOC["shared/dom-hooks/useWindowFocus"]
    VIS -->|"isVisible"| VM["model/ (pause polling, pause timer)"]
    FOC -->|"isFocused"| UI["ui/ Pure Component"]
```

Both are classic **external stores**—ideal for `useSyncExternalStore` in `shared/dom-hooks/`.

---

## 2. Key Mechanics & Architecture

### Visibility vs Focus: When to Use Which

| Signal | Use Case |
| :--- | :--- |
| `usePageVisibility()` (`document.visibilityState === 'visible'`) | Pausing TanStack Query `refetchInterval`, WebSocket heartbeats, auto-playing video/audio, or analytics active-time timers. |
| `useWindowFocus()` (`document.hasFocus()`) | Showing a subtle "Paused while unfocused" indicator in a proctored exam/game, or dimming active selection rings. |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot` reads `document.visibilityState` / `document.hasFocus()` during **Render Phase**; `subscribe` attaches DOM listeners during **Commit Phase**. |
| **Batching Semantics** | Updates inside `visibilitychange`, `focus`, and `blur` listeners batch automatically in React 19. |
| **StrictMode Behavior** | Module-level `subscribe` pairs `addEventListener` and `removeEventListener` cleanly on StrictMode double-mount. |
| **React Compiler Impact** | Static module-level `subscribe` and `getSnapshot` require zero manual memoization. |

---

## 3. Real-World Code Examples

### 3.1 `usePageVisibility` (`shared/dom-hooks/usePageVisibility.ts`)

```ts
// src/shared/dom-hooks/usePageVisibility.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof document === 'undefined') return () => {};
  document.addEventListener('visibilitychange', callback);
  return () => document.removeEventListener('visibilitychange', callback);
}

function getSnapshot(): boolean {
  if (typeof document === 'undefined') return true;
  return document.visibilityState === 'visible';
}

export function usePageVisibility(): boolean {
  return useSyncExternalStore(subscribe, getSnapshot, () => true);
}
```

### 3.2 `useWindowFocus` (`shared/dom-hooks/useWindowFocus.ts`)

```ts
// src/shared/dom-hooks/useWindowFocus.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('focus', callback);
  window.addEventListener('blur', callback);
  return () => {
    window.removeEventListener('focus', callback);
    window.removeEventListener('blur', callback);
  };
}

function getSnapshot(): boolean {
  if (typeof document === 'undefined') return true;
  return document.hasFocus();
}

export function useWindowFocus(): boolean {
  return useSyncExternalStore(subscribe, getSnapshot, () => true);
}
```

### 3.3 `model/` View-Model Pausing Polling + Pure `ui/` Status Indicator

```tsx
// src/features/monitoring/model/useClusterHealthViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { usePageVisibility } from '../../../shared/dom-hooks/usePageVisibility';
import { clusterHealthQueryOptions } from '../api/clusterApi';

export function useClusterHealthViewModel() {
  const isTabVisible = usePageVisibility();

  const query = useQuery({
    ...clusterHealthQueryOptions(),
    // Pause background polling when tab is hidden
    refetchInterval: isTabVisible ? 5_000 : false,
  });

  return {
    status: query.data?.status ?? 'loading',
    isPollingPaused: !isTabVisible,
  };
}
```

```tsx
// src/features/monitoring/ui/HealthStatusBadge.tsx
export interface HealthStatusBadgeProps {
  status: string;
  isPollingPaused: boolean;
}

export function HealthStatusBadge({ status, isPollingPaused }: HealthStatusBadgeProps) {
  return (
    <div className="inline-flex items-center gap-2 rounded-full border px-3 py-1 text-xs">
      <span className="font-semibold">{status}</span>
      {isPollingPaused ? <span className="text-amber-700">(Live updates paused)</span> : null}
    </div>
  );
}
```

### 3.4 Failure Mode & Fix: Using `unload` Instead of `visibilitychange` for Flush Telemetry

Modern browsers (especially mobile Safari/Chrome) often **skip `unload`/`beforeunload`** when suspending background tabs, and `unload` disables the Back/Forward Cache (`bfcache`). Always listen to `visibilitychange` (when `document.visibilityState === 'hidden'`) and send telemetry with `navigator.sendBeacon()` instead.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `useQuery` directly inside `ui/` with `usePageVisibility` | Violates `RR_ARCHITECTURE_RULES.md`; `ui/` must never import TanStack Query. | Compose `usePageVisibility` + `useQuery` in `model/` and pass plain props to `ui/`. |
| Confusing `window.blur` with tab hidden | A user in split-screen mode can still see your dashboard while typing in another window (`visibilityState === 'visible'`, `hasFocus() === false`). | Use `usePageVisibility` for pausing data/media; use `useWindowFocus` only for active-input/proctoring UX. |
| Sending `fetch` on `unload` instead of `visibilitychange` | Breaks `bfcache` and is unreliable on mobile browsers. | Trigger `navigator.sendBeacon` when `visibilitychange` transitions to `'hidden'`. |
| Returning `false` as `getServerSnapshot` for `usePageVisibility` | Causes SSR HTML to render "Paused" state before client hydration flips to "Live". | Return `true` from `getServerSnapshot` so SSR renders the active state. |
| Using `document.hidden` (legacy) without `visibilityState` | `visibilityState` is clearer (`'visible' \| 'hidden' \| 'prerender'`). | Check `document.visibilityState === 'visible'`. |
| Running `setInterval` timers without checking visibility | Drains mobile battery when tab sits in background for hours. | Pause or suspend intervals when `!isTabVisible`. |

---

## 5. React Internals: Beneath the Abstraction

When a user switches back to your tab after 20 minutes, `visibilitychange` fires synchronously. React's `useSyncExternalStore` sees `getSnapshot()` flip from `false` to `true`, schedules a re-render, and `useClusterHealthViewModel` updates `refetchInterval` from `false` to `5_000` (and TanStack Query's own `focusManager` automatically refetches stale queries).

---

## 6. Performance, Bundling & React Compiler

- **Battery & network savings**: Pausing 5-second polling when tabs are hidden reduces API load by 60–80% in typical multi-tab SaaS usage.
- **Zero dependencies**: Both hooks total ~30 lines of TypeScript.

---

## 7. Accessibility (a11y) & Usability

- **Avoid aggressive alerts on refocus**: Do not use `aria-live="assertive"` when polling resumes; use `aria-live="polite"` or subtle visual status text.
- **Preserve user scroll & focus**: Resuming live updates on tab focus should not jump scroll position or steal keyboard focus.

---

## 8. Testing & Verification Patterns

### 8.1 Testing `usePageVisibility` & `useWindowFocus` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/usePageVisibility.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it } from 'vitest';
import { usePageVisibility } from '../usePageVisibility';
import { useWindowFocus } from '../useWindowFocus';

afterEach(() => {
  Object.defineProperty(document, 'visibilityState', { configurable: true, value: 'visible' });
  Object.defineProperty(document, 'hasFocus', { configurable: true, value: () => true });
});

describe('usePageVisibility', () => {
  it('updates when visibilityState changes', () => {
    Object.defineProperty(document, 'visibilityState', { configurable: true, value: 'visible' });
    const { result } = renderHook(() => usePageVisibility());
    expect(result.current).toBe(true);

    act(() => {
      Object.defineProperty(document, 'visibilityState', { configurable: true, value: 'hidden' });
      document.dispatchEvent(new Event('visibilitychange'));
    });

    expect(result.current).toBe(false);
  });
});

describe('useWindowFocus', () => {
  it('updates on window blur and focus', () => {
    let focused = true;
    Object.defineProperty(document, 'hasFocus', { configurable: true, value: () => focused });
    const { result } = renderHook(() => useWindowFocus());
    expect(result.current).toBe(true);

    act(() => {
      focused = false;
      window.dispatchEvent(new Event('blur'));
    });
    expect(result.current).toBe(false);
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Open a second tab via `const tab2 = await context.newPage(); await tab2.bringToFront();`—the first tab's `document.visibilityState` becomes `'hidden'` in real Chromium!
- Switch back with `await page.bringToFront()` and assert `HealthStatusBadge` resumes live updates.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useState` + `useEffect` listeners | Manual SSR checks needed. |
| **React 18** | `useSyncExternalStore` | Cleanly handles SSR + concurrent tearing. |
| **React 19 (19.2–19.3)** | `useSyncExternalStore` + `<Activity>` | Note that React 19.2's `<Activity mode="hidden">` hides a subtree *inside* the app, whereas `usePageVisibility` tracks the *browser tab* itself. |

---

## 10. Security & Hardening

- **Session lock / sensitive screens**: On banking or medical dashboards, `usePageVisibility` can trigger an automatic blur/privacy overlay or inactivity timer in `model/` when the tab is hidden for >N minutes.
- **No sensitive data in `sendBeacon` URLs**: Send telemetry in the `POST` body, never in query parameters.

---

## 11. Real-World Case Study

An observability platform ran 3-second polling across 8 widgets per open tab. Users frequently kept 5–10 tabs open all day, hammering backend APIs. Adding `shared/dom-hooks/usePageVisibility` into `model/useMetricsViewModel.ts` paused `refetchInterval` whenever `visibilityState !== 'visible'`, cutting idle API traffic by 72% overnight.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `document.visibilityState === 'hidden'` and `!document.hasFocus()`?</summary>

`visibilityState` checks if the tab is actually visible to the user (not minimized or behind another tab). `hasFocus()` checks if the window currently holds keyboard/input focus. A visible window in split-screen mode can have `visibilityState === 'visible'` while `hasFocus() === false`.

</details>

<details>
<summary>2. Why should you avoid `unload` listeners for analytics and use `visibilitychange` instead?</summary>

`unload` disables the browser's Back/Forward Cache (`bfcache`) and is frequently skipped on mobile browsers. `visibilitychange` to `'hidden'` paired with `navigator.sendBeacon()` is reliable and `bfcache`-friendly.

</details>

<details>
<summary>3. Why is `useSyncExternalStore` better than `useState` + `useEffect` for `usePageVisibility`?</summary>

`useSyncExternalStore` reads the current snapshot synchronously without an extra post-mount effect re-render, avoids concurrent tearing, and provides an explicit `getServerSnapshot`.

</details>

<details>
<summary>4. What should `getServerSnapshot` return for `usePageVisibility`?</summary>

`true` (assuming `'visible'`), so SSR renders the normal active UI rather than flashing a "Paused" banner before hydration.

</details>

<details>
<summary>5. How do you test `usePageVisibility` in Vitest/jsdom?</summary>

Override `document.visibilityState` via `Object.defineProperty` and dispatch `new Event('visibilitychange')` on `document` inside `act()`.

</details>

<details>
<summary>6. How do you test real tab switching in Playwright?</summary>

Open a second `Page` in the same `BrowserContext` (`await context.newPage()`) and call `bringToFront()` to make the original tab `'hidden'`, then bring the original tab back to front.

</details>

<details>
<summary>7. Does TanStack Query already use `visibilitychange`?</summary>

Yes, TanStack Query's `focusManager` listens to `visibilitychange` for `refetchOnWindowFocus`, and you can also pass `refetchInterval: isVisible ? 5000 : false` for explicit polling control.

</details>

<details>
<summary>8. Where should `usePageVisibility` live in our layered architecture?</summary>

The hook itself lives in `shared/dom-hooks/` (neutral, zero business logic); `model/` consumes it to control polling or timers and passes plain boolean props to `ui/`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pause a `<video>` element when the tab becomes hidden</summary>

Create a `VisibilityAwareVideo` component that pauses playback when `isVisible` becomes `false`.

```tsx
import { useEffect, useRef } from 'react';
import { usePageVisibility } from '../../../shared/dom-hooks/usePageVisibility';

export function VisibilityAwareVideo({ src }: { src: string }) {
  const videoRef = useRef<HTMLVideoElement | null>(null);
  const isVisible = usePageVisibility();

  useEffect(() => {
    if (!isVisible) videoRef.current?.pause();
  }, [isVisible]);

  return <video ref={videoRef} src={src} controls className="w-full" />;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a pure `ui/` `FocusDimmer` wrapper</summary>

Accept `isFocused: boolean` via props and dim opacity slightly when unfocused.

```tsx
export function FocusDimmer({ isFocused, children }: { isFocused: boolean; children: React.ReactNode }) {
  return <div className={isFocused ? 'opacity-100' : 'opacity-75 transition-opacity'}>{children}</div>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Track total active visible seconds in a `model/` hook</summary>

Build a `useActiveEngagementSeconds` hook that increments a counter only while `isVisible` is `true`.

```ts
import { useEffect, useState } from 'react';
import { usePageVisibility } from '../../../shared/dom-hooks/usePageVisibility';

export function useActiveEngagementSeconds(): number {
  const isVisible = usePageVisibility();
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    if (!isVisible) return;
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id);
  }, [isVisible]);

  return seconds;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Send a `navigator.sendBeacon` ping when tab hides</summary>

Write an effect that fires `navigator.sendBeacon('/api/telemetry', payload)` when `visibilityState` transitions to `'hidden'`.

```ts
import { useEffect, useEffectEvent } from 'react';

export function useOnTabHide(getPayload: () => string) {
  const readPayload = useEffectEvent(getPayload);

  useEffect(() => {
    const onVisChange = () => {
      if (document.visibilityState === 'hidden' && typeof navigator.sendBeacon === 'function') {
        navigator.sendBeacon('/api/telemetry', readPayload());
      }
    };
    document.addEventListener('visibilitychange', onVisChange);
    return () => document.removeEventListener('visibilitychange', onVisChange);
  }, []);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Test `useActiveEngagementSeconds` with `vi.useFakeTimers()`</summary>

Verify the counter pauses when `visibilityState` changes to `'hidden'` and resumes when `'visible'`.

```tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { useActiveEngagementSeconds } from '../useActiveEngagementSeconds';

beforeEach(() => vi.useFakeTimers());
afterEach(() => {
  vi.useRealTimers();
  Object.defineProperty(document, 'visibilityState', { configurable: true, value: 'visible' });
});

describe('useActiveEngagementSeconds', () => {
  it('pauses counting when tab is hidden', () => {
    Object.defineProperty(document, 'visibilityState', { configurable: true, value: 'visible' });
    const { result } = renderHook(() => useActiveEngagementSeconds());

    act(() => vi.advanceTimersByTime(3000));
    expect(result.current).toBe(3);

    act(() => {
      Object.defineProperty(document, 'visibilityState', { configurable: true, value: 'hidden' });
      document.dispatchEvent(new Event('visibilitychange'));
      vi.advanceTimersByTime(5000);
    });
    expect(result.current).toBe(3);
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a Playwright multi-tab visibility test</summary>

Open a second page in Playwright, bring it to front, assert the first page shows `"Live updates paused"`, then bring the first page back to front.

```ts
import { expect, test } from '@playwright/test';

test('pauses live updates when another tab is active', async ({ context, page }) => {
  await page.goto('/monitoring');
  await expect(page.getByText('(Live updates paused)')).toBeHidden();

  const secondTab = await context.newPage();
  await secondTab.bringToFront();
  await expect(page.getByText('(Live updates paused)')).toBeVisible();

  await page.bringToFront();
  await expect(page.getByText('(Live updates paused)')).toBeHidden();
});
```

</details>

---

**Navigation:** [← Previous: `matchMedia` & User Preference Hooks](./05-matchmedia-and-user-preference-hooks.md) | [Module Index](./README.md) | [Next: Online/Offline & Network Information →](./07-online-offline-and-network-information.md)
