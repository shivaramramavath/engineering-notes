# Fullscreen API and Pointer Lock

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; native DOM APIs tree-shake cleanly. React Compiler 1.0 auto-memoizes callbacks passed from `model/` view-models to `ui/` components.

---

## 1. Concept Overview

The **Fullscreen API** (`element.requestFullscreen()`, `document.exitFullscreen()`) expands a specific DOM subtree—such as a video player, chart canvas, or presentation slide—to fill the entire screen. The **Pointer Lock API** (`element.requestPointerLock()`, `document.exitPointerLock()`) hides the cursor and streams raw relative mouse deltas (`movementX`, `movementY`) for 3D viewports, CAD tools, and browser games.

Both APIs share three traits that make naive React integration brittle:
1. **User-gesture requirement**: Browsers reject `requestFullscreen()` or `requestPointerLock()` unless called synchronously inside a user-activated event handler (`onClick`, `onKeyDown`).
2. **External exit paths**: Users can press `Escape` at any time to exit fullscreen or pointer lock without clicking your React button—so React state *must* subscribe to `fullscreenchange` and `pointerlockchange` events rather than tracking a local `useState` boolean.
3. **SSR & Permissions Policy**: Neither `document.fullscreenElement` nor `document.pointerLockElement` exists during SSR, and embedded `<iframe>`s may block both via `Permissions-Policy`.

```text
User Click / KeyDown ──▶ ui/ Button onClick ──▶ shared/dom-hooks (requestFullscreen)
                                                        │
Browser / Escape Key ──▶ document "fullscreenchange" ───┴──▶ useSyncExternalStore ──▶ model/ ──▶ ui/
```

In our layered architecture, `useFullscreen` and `usePointerLock` live in `shared/dom-hooks/` as neutral DOM hooks, `model/` view-models compose them with feature state, and `ui/` components remain pure (props in, events out).

---

## 2. Key Mechanics & Architecture

Because `document.fullscreenElement` and `document.pointerLockElement` are mutable browser-owned singletons that can change outside React (via `Escape`, OS window switching, or `Permissions-Policy` rejection), **`useSyncExternalStore`** is the cleanest way to mirror whether a target element is currently active.

- **Fullscreen lifecycle**: `requestFullscreen()` returns a `Promise<void>` that rejects if called without transient user activation or if `document.fullscreenEnabled` is `false`. Listening to `fullscreenchange` and `fullscreenerror` on `document` keeps every subscriber in sync.
- **Pointer Lock lifecycle**: `requestPointerLock()` may return a `Promise<void>` in modern Chromium or `undefined` in older engines; errors fire `pointerlockerror` on `document`. Once locked, `mousemove` events carry `e.movementX` and `e.movementY` even when the pointer would have hit the screen edge.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Imperative requests run in event handlers; `useSyncExternalStore` subscribes after commit |
| **Batching Semantics** | `fullscreenchange` / `pointerlockchange` dispatch asynchronously as browser tasks; React 19 batches state updates inside listeners |
| **StrictMode Behavior** | Double-mount attaches and detaches `document` listeners cleanly when cleanup removes the exact listener reference |
| **React Compiler Impact** | Auto-memoizes returned action wrappers when refs/callbacks are stable; `useSyncExternalStore` snapshot functions remain module-level |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useFullscreen.ts`)

```ts
// shared/dom-hooks/useFullscreen.ts
import { useCallback, useSyncExternalStore, type RefObject } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof document === 'undefined') return () => {};
  document.addEventListener('fullscreenchange', callback);
  document.addEventListener('fullscreenerror', callback);
  return () => {
    document.removeEventListener('fullscreenchange', callback);
    document.removeEventListener('fullscreenerror', callback);
  };
}

function getSnapshot(): Element | null {
  if (typeof document === 'undefined') return null;
  return document.fullscreenElement ?? null;
}

function getServerSnapshot(): Element | null {
  return null;
}

export function useFullscreen(targetRef: RefObject<HTMLElement | null>) {
  const fullscreenElement = useSyncExternalStore(
    subscribe,
    getSnapshot,
    getServerSnapshot,
  );

  const isSupported =
    typeof document !== 'undefined' && Boolean(document.fullscreenEnabled);

  const isFullscreen =
    fullscreenElement !== null && fullscreenElement === targetRef.current;

  const enter = useCallback(async (): Promise<boolean> => {
    const el = targetRef.current;
    if (!el || typeof el.requestFullscreen !== 'function') return false;
    try {
      await el.requestFullscreen();
      return true;
    } catch {
      return false;
    }
  }, [targetRef]);

  const exit = useCallback(async (): Promise<void> => {
    if (typeof document !== 'undefined' && document.fullscreenElement) {
      await document.exitFullscreen();
    }
  }, []);

  const toggle = useCallback(async (): Promise<void> => {
    if (isFullscreen) {
      await exit();
    } else {
      await enter();
    }
  }, [isFullscreen, enter, exit]);

  return { isFullscreen, isSupported, enter, exit, toggle };
}
```
Output:
```text
Initial SSR / Mount: { isFullscreen: false, isSupported: true }
After enter() + fullscreenchange: { isFullscreen: true, isSupported: true }
After user presses Escape: { isFullscreen: false, isSupported: true }
```

### Example 2: Production / Real-World Integration (Pure `ui/` Stage + `model/` Container)

```tsx
// features/viewport/ui/ViewportStage.tsx — Pure UI component (props in, events out)
import type { RefObject } from 'react';

interface ViewportStageProps {
  stageRef: RefObject<HTMLDivElement | null>;
  isFullscreen: boolean;
  isSupported: boolean;
  onToggleFullscreen: () => void;
  children: React.ReactNode;
}

export function ViewportStage({
  stageRef,
  isFullscreen,
  isSupported,
  onToggleFullscreen,
  children,
}: ViewportStageProps) {
  return (
    <div ref={stageRef} className="relative rounded-lg border bg-slate-950 p-4 text-white">
      <div className="mb-2 flex items-center justify-between">
        <span className="text-sm font-medium">3D Viewport</span>
        {isSupported && (
          <button
            type="button"
            onClick={onToggleFullscreen}
            aria-pressed={isFullscreen}
            className="rounded bg-slate-800 px-3 py-1 text-xs hover:bg-slate-700"
          >
            {isFullscreen ? 'Exit Fullscreen' : 'Enter Fullscreen'}
          </button>
        )}
      </div>
      {children}
    </div>
  );
}
```

```tsx
// features/viewport/model/ViewportContainer.tsx — Thin container wiring shared/dom-hooks
import { useRef } from 'react';
import { useFullscreen } from '../../../shared/dom-hooks/useFullscreen';
import { ViewportStage } from '../ui/ViewportStage';

export function ViewportContainer({ children }: { children: React.ReactNode }) {
  const stageRef = useRef<HTMLDivElement | null>(null);
  const { isFullscreen, isSupported, toggle } = useFullscreen(stageRef);

  return (
    <ViewportStage
      stageRef={stageRef}
      isFullscreen={isFullscreen}
      isSupported={isSupported}
      onToggleFullscreen={() => void toggle()}
    >
      {children}
    </ViewportStage>
  );
}
```
Output:
```html
<div class="relative rounded-lg border bg-slate-950 p-4 text-white">
  <div class="mb-2 flex items-center justify-between">
    <span class="text-sm font-medium">3D Viewport</span>
    <button type="button" aria-pressed="false">Enter Fullscreen</button>
  </div>
</div>
```

### Example 3: Edge Case / Complex Scenario (Pointer Lock with Relative Deltas)

```ts
// shared/dom-hooks/usePointerLock.ts
import { useCallback, useEffect, useSyncExternalStore, type RefObject } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof document === 'undefined') return () => {};
  document.addEventListener('pointerlockchange', callback);
  document.addEventListener('pointerlockerror', callback);
  return () => {
    document.removeEventListener('pointerlockchange', callback);
    document.removeEventListener('pointerlockerror', callback);
  };
}

function getSnapshot(): Element | null {
  if (typeof document === 'undefined') return null;
  return document.pointerLockElement ?? null;
}

export function usePointerLock(
  targetRef: RefObject<HTMLElement | null>,
  onMove?: (dx: number, dy: number) => void,
) {
  const lockElement = useSyncExternalStore(subscribe, getSnapshot, () => null);
  const isLocked = lockElement !== null && lockElement === targetRef.current;

  useEffect(() => {
    if (!isLocked || !onMove) return;
    const handleMouseMove = (e: MouseEvent) => {
      onMove(e.movementX, e.movementY);
    };
    document.addEventListener('mousemove', handleMouseMove);
    return () => document.removeEventListener('mousemove', handleMouseMove);
  }, [isLocked, onMove]);

  const lock = useCallback(async () => {
    const el = targetRef.current;
    if (!el || typeof el.requestPointerLock !== 'function') return;
    try {
      await el.requestPointerLock();
    } catch {
      // Ignored: browser rejected lock (missing user gesture or iframe sandbox)
    }
  }, [targetRef]);

  const unlock = useCallback(() => {
    if (typeof document !== 'undefined' && document.pointerLockElement) {
      document.exitPointerLock();
    }
  }, []);

  return { isLocked, lock, unlock };
}
```
Output:
```text
Click canvas -> requestPointerLock() -> pointerlockchange -> isLocked: true
Mouse moves right 12px, up 4px -> onMove(12, -4)
User presses Escape -> pointerlockchange -> isLocked: false
```

### Example 4: Failure Mode / Pitfall & Remediation

Calling `requestFullscreen()` inside a `useEffect` on mount fails in every modern browser because there is no transient user activation (`TypeError` / `NotAllowedError`), and tracking fullscreen with `useState(false)` drifts out of sync when the user presses `Escape`:

```tsx
// BAD: Effect-triggered fullscreen + local boolean state
useEffect(() => {
  void ref.current?.requestFullscreen().then(() => setIsFullscreen(true));
}, []);

// GOOD: Trigger only from user event + derive from useSyncExternalStore(fullscreenchange)
<button type="button" onClick={() => void toggle()}>
  {isFullscreen ? 'Exit' : 'Fullscreen'}
</button>
```
Output:
```text
BAD: Unhandled Rejection (NotAllowedError): Permissions check failed / Failed to execute 'requestFullscreen' on 'Element': API can only be initiated by a user gesture.
GOOD: Triggered on click -> resolves cleanly; Escape key updates isFullscreen to false automatically.
```

### Example 5: Idiomatic Modern React 19 Pattern (`useEffectEvent` for Pointer Delta Callbacks)

In React 19.2+, `useEffectEvent` lets `usePointerLock` invoke the latest `onMove` callback without tearing down and re-attaching the `mousemove` listener whenever the parent passes a new inline function:

```ts
import { useEffect, useEffectEvent } from 'react';

export function usePointerDelta(isLocked: boolean, onMove: (dx: number, dy: number) => void) {
  const emitMove = useEffectEvent(onMove);

  useEffect(() => {
    if (!isLocked) return;
    const onMouseMove = (e: MouseEvent) => emitMove(e.movementX, e.movementY);
    document.addEventListener('mousemove', onMouseMove);
    return () => document.removeEventListener('mousemove', onMouseMove);
  }, [isLocked]);
}
```
Output:
```text
mousemove listener attaches once per lock session; latest onMove closure always runs.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Tracking `isFullscreen` in `useState` | User pressing `Escape` bypasses your toggle button | Subscribe to `fullscreenchange` via `useSyncExternalStore` |
| Calling `requestFullscreen()` in `useEffect` | Browsers require synchronous user gesture activation | Trigger `enter()` only inside `onClick` / `onKeyDown` handlers |
| Reading `document.fullscreenElement` in render without `getServerSnapshot` | Crashes during SSR (`ReferenceError: document is not defined`) | Guard `typeof document === 'undefined'` and pass `() => null` as server snapshot |
| Importing `useFullscreen` directly into a design-system `<Button>` | Couples generic `ui/` primitive to DOM fullscreen logic | Keep `ui/` props-only (`onToggleFullscreen`, `isFullscreen`); wire hook in `model/` |
| Ignoring `fullscreenerror` / `pointerlockerror` | Promise rejections or silent failures leave UI stuck in loading | Catch `requestFullscreen()` promises and listen to error events |
| Unbounded `setState` on every `mousemove` in Pointer Lock | 120Hz+ mouse polling triggers 120+ React re-renders/sec | Write `movementX`/`movementY` to a `useRef` or `requestAnimationFrame` loop for canvas |

---

## 5. React Internals: Beneath the Abstraction

`useSyncExternalStore` registers a synchronous snapshot check during render and a passive-phase subscription in `commitPassiveMountEffects`. When `document` fires `fullscreenchange`, React invokes the subscriber callback, compares `Object.is(prevSnapshot, nextSnapshot)` (`document.fullscreenElement`), and schedules a synchronous re-render if the active element changed. Because `fullscreenElement` is compared by reference, two components observing different `targetRef` elements can share the exact same `subscribe` and `getSnapshot` functions without extra DOM listeners.

---

## 6. Performance, Bundling & React Compiler

- **Listener deduplication**: Keeping `subscribe` and `getSnapshot` at module scope avoids re-subscribing on re-renders.
- **High-frequency pointer deltas**: Never pipe `movementX`/`movementY` straight into `useState` for 3D cameras; mutate a ref or WebGL camera matrix directly and only sync HUD readouts on a throttled cadence.
- **React Compiler 1.0**: Automatically memoizes the `{ isFullscreen, isSupported, enter, exit, toggle }` return object or JSX props in `ViewportContainer`.

---

## 7. Accessibility (a11y) & Usability

- **Button semantics**: Use `<button type="button" aria-pressed={isFullscreen}>` with a clear label (`Enter Fullscreen` / `Exit Fullscreen`).
- **Escape key affordance**: Never intercept `Escape` to block exiting fullscreen or pointer lock; announce state changes politely if needed via an `aria-live="polite"` status region.
- **Pointer Lock warning**: Always display an explicit instruction ("Click canvas to lock pointer; press Esc to release") before locking, as hiding the cursor disorients keyboard and assistive-tech users.

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library — Props Only)

```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { ViewportStage } from './ViewportStage';

describe('ViewportStage', () => {
  it('renders exit label when fullscreen and invokes callback', () => {
    const onToggle = vi.fn();
    const ref = { current: null };
    render(
      <ViewportStage
        stageRef={ref}
        isFullscreen={true}
        isSupported={true}
        onToggleFullscreen={onToggle}
      >
        <div>Canvas</div>
      </ViewportStage>,
    );
    const btn = screen.getByRole('button', { name: /exit fullscreen/i });
    expect(btn).toHaveAttribute('aria-pressed', 'true');
    fireEvent.click(btn);
    expect(onToggle).toHaveBeenCalledOnce();
  });
});
```

### Hook Test in jsdom (`renderHook` with mocked `fullscreenElement`)

```ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { useFullscreen } from './useFullscreen';

describe('useFullscreen', () => {
  it('syncs when fullscreenchange fires', async () => {
    const el = document.createElement('div');
    let active: Element | null = null;
    Object.defineProperty(document, 'fullscreenEnabled', { configurable: true, value: true });
    Object.defineProperty(document, 'fullscreenElement', { configurable: true, get: () => active });
    el.requestFullscreen = vi.fn(async () => {
      active = el;
      document.dispatchEvent(new Event('fullscreenchange'));
    });

    const { result } = renderHook(() => useFullscreen({ current: el }));
    expect(result.current.isFullscreen).toBe(false);
    await act(async () => {
      await result.current.enter();
    });
    expect(result.current.isFullscreen).toBe(true);
  });
});
```

### Playwright Chromium Verification

In real Chromium (`@playwright/test`), click the fullscreen button, assert `page.evaluate(() => document.fullscreenElement !== null)`, then press `Escape` (`await page.keyboard.press('Escape')`) and assert `document.fullscreenElement === null` and `aria-pressed="false"`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` + `useState` listeners; `forwardRef` required for custom containers | Prone to tearing and missed updates between render and effect |
| **React 18** | `useSyncExternalStore` introduced for tear-free DOM event subscriptions | Migrate `fullscreenchange` / `pointerlockchange` listeners to `useSyncExternalStore` |
| **React 19 (19.3)** | Native `ref` prop replaces `forwardRef`; `useEffectEvent` (19.2+) stabilizes delta callbacks | Pass `ref` as a normal prop to `ui/` wrappers; use `useEffectEvent` for `mousemove` |

---

## 10. Security & Hardening

- **Iframe `allow` attribute**: Embedded frames must declare `allow="fullscreen"` (or `allow="pointer-lock"` via Permissions Policy) or `requestFullscreen()` will reject.
- **Clickjacking / UI spoofing**: Browsers display an OS-level toast ("Press Esc to exit full screen") to prevent malicious sites from faking desktop/browser chrome. Never attempt to hide or obscure user exit cues.

---

## 11. Real-World Case Study

In a browser-based CAD viewer, the `ViewportContainer` (`model/`) composes `useFullscreen` and `usePointerLock` (`shared/dom-hooks/`), while camera orbit deltas write directly to a Three.js `useRef` controller. The pure `ViewportStage` (`ui/`) renders only the canvas mount point and toolbar buttons from props, allowing Storybook and Vitest to test every state (`supported`, `unsupported`, `fullscreen`, `locked`) with zero browser mocks.

---

## 12. Interview Q&A

<details>
<summary>1. Why should fullscreen state come from <code>useSyncExternalStore</code> instead of <code>useState</code>?</summary>
Because users can exit fullscreen via the browser's <code>Escape</code> key or OS shortcuts without clicking your React button. <code>useSyncExternalStore</code> reads <code>document.fullscreenElement</code> directly and re-renders whenever <code>fullscreenchange</code> fires, preventing stale UI state.
</details>

<details>
<summary>2. Why does <code>requestFullscreen()</code> fail when called inside <code>useEffect</code>?</summary>
The Fullscreen API requires transient user activation (a synchronous user gesture like <code>click</code> or <code>keydown</code>). Calling it on mount in <code>useEffect</code> rejects with a permissions/gesture error.
</details>

<details>
<summary>3. How do you make <code>useFullscreen</code> SSR-safe?</summary>
Guard every <code>document</code> access with <code>typeof document !== 'undefined'</code> and pass <code>() => null</code> as the third argument (<code>getServerSnapshot</code>) to <code>useSyncExternalStore</code>.
</details>

<details>
<summary>4. What is the difference between <code>clientX</code>/<code>clientY</code> and <code>movementX</code>/<code>movementY</code> in Pointer Lock?</summary>
When pointer lock is active, the cursor is hidden and pinned, so <code>clientX</code>/<code>clientY</code> stop changing at screen edges. <code>movementX</code>/<code>movementY</code> provide raw relative pixel deltas since the previous <code>mousemove</code> event.
</details>

<details>
<summary>5. Why shouldn't Pointer Lock <code>mousemove</code> deltas be stored in <code>useState</code>?</summary>
High-polling gaming mice fire <code>mousemove</code> hundreds of times per second. Triggering a React state update on every event causes severe frame drops; instead, mutate a ref or canvas state and sync React UI only when needed.
</details>

<details>
<summary>6. How does React 19 simplify passing refs to custom <code>ui/</code> stage components?</summary>
React 19 supports <code>ref</code> as a standard prop on function components, eliminating the <code>forwardRef</code> wrapper previously required to attach <code>stageRef</code> to an inner <code>&lt;div&gt;</code>.
</details>

<details>
<summary>7. What happens in React StrictMode with <code>useSyncExternalStore</code> subscriptions?</summary>
React mounts, unmounts, and remounts the component in development. Because <code>subscribe</code> returns a cleanup function removing the exact <code>fullscreenchange</code> and <code>fullscreenerror</code> listeners, no duplicate listeners leak.
</details>

<details>
<summary>8. Why do Vitest jsdom tests need Playwright backup for Fullscreen and Pointer Lock?</summary>
jsdom does not implement real compositor fullscreen transitions, transient user-activation checks, or OS cursor locking. Unit tests verify hook state transitions with mocked properties, while Playwright verifies real Chromium behavior.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Pure FullscreenToggleButton Component</summary>

Create a pure `ui/` button component that accepts `isFullscreen`, `isSupported`, and `onToggle` props, hides itself when `!isSupported`, and sets `aria-pressed`.

```tsx
interface FullscreenToggleButtonProps {
  isFullscreen: boolean;
  isSupported: boolean;
  onToggle: () => void;
}

export function FullscreenToggleButton({
  isFullscreen,
  isSupported,
  onToggle,
}: FullscreenToggleButtonProps) {
  if (!isSupported) return null;
  return (
    <button type="button" aria-pressed={isFullscreen} onClick={onToggle}>
      {isFullscreen ? 'Exit Fullscreen' : 'Fullscreen'}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add an Error Message State to <code>useFullscreen</code></summary>

Extend `useFullscreen` so that if `requestFullscreen()` rejects or `fullscreenerror` fires, it exposes `error: string | null` and clears `error` on the next successful `enter()`.

```ts
const [error, setError] = useState<string | null>(null);
const enter = useCallback(async () => {
  setError(null);
  try {
    await targetRef.current?.requestFullscreen();
    return true;
  } catch (err) {
    setError(err instanceof Error ? err.message : 'Fullscreen request failed');
    return false;
  }
}, [targetRef]);
```
</details>

<details>
<summary>Exercise 3 (Medium): Track Accumulated Pointer Lock Delta in a Ref</summary>

Write a `usePointerOrbit` hook that accumulates `movementX` and `movementY` into a `useRef<{ yaw: number; pitch: number }>` while locked, clamping `pitch` to `[-89, 89]` without triggering React re-renders on `mousemove`.

```ts
export function usePointerOrbit(targetRef: RefObject<HTMLElement | null>) {
  const anglesRef = useRef({ yaw: 0, pitch: 0 });
  const { isLocked, lock, unlock } = usePointerLock(targetRef, (dx, dy) => {
    anglesRef.current.yaw += dx * 0.2;
    anglesRef.current.pitch = Math.max(-89, Math.min(89, anglesRef.current.pitch - dy * 0.2));
  });
  return { anglesRef, isLocked, lock, unlock };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Support Vendor-Prefixed Safari Fullscreen Fallbacks</summary>

Update `getSnapshot` and `enter` to fall back cleanly to `webkitFullscreenElement` / `webkitRequestFullscreen` when standard properties are absent, using a typed helper without `any`.

```ts
interface WebKitDocument extends Document {
  webkitFullscreenElement?: Element | null;
}
function getFullscreenElement(): Element | null {
  if (typeof document === 'undefined') return null;
  const doc = document as WebKitDocument;
  return doc.fullscreenElement ?? doc.webkitFullscreenElement ?? null;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a Playwright E2E Test for Fullscreen + Escape</summary>

Write a Playwright test that clicks `[aria-pressed]` to enter fullscreen, verifies `document.fullscreenElement` is non-null, presses `Escape`, and asserts the button returns to `aria-pressed="false"`.

```ts
import { expect, test } from '@playwright/test';

test('toggles fullscreen and exits on Escape', async ({ page }) => {
  await page.goto('/viewport');
  const btn = page.getByRole('button', { name: /enter fullscreen/i });
  await btn.click();
  await expect(btn).toHaveAttribute('aria-pressed', 'true');
  const hasFs = await page.evaluate(() => document.fullscreenElement !== null);
  expect(hasFs).toBe(true);
  await page.keyboard.press('Escape');
  await expect(btn).toHaveAttribute('aria-pressed', 'false');
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Mutual Exclusion Between Fullscreen Video and Pointer Lock</summary>

In a `model/` view-model, ensure that calling `exitFullscreen()` automatically unlocks pointer lock if active so the user is never trapped with a hidden cursor outside the stage.

```ts
const handleToggleFullscreen = useCallback(async () => {
  if (isFullscreen) {
    if (isLocked) unlock();
    await exit();
  } else {
    await enter();
  }
}, [isFullscreen, isLocked, unlock, exit, enter]);
```
</details>

---

**Navigation:** [← Previous: Notifications and Push Overview](./12-notifications-and-push-overview.md) | [Module Index](./README.md) | [Next: Idle Callbacks and Scheduler APIs →](./14-idle-callbacks-and-scheduler-apis.md)
