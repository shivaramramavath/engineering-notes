# `MutationObserver` Use Cases in React

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 19.2+ `useEffectEvent`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; always scope `MutationObserver` narrowly (`attributes: true`, `attributeFilter`, or `childList: true` without `subtree: true` when possible) to avoid main-thread overhead.

---

## 1. Concept Overview

In a well-behaved React app, React owns its DOM subtree and you **never** need `MutationObserver` to watch your own JSX. However, real-world apps frequently integrate with **outside DOM actors**:
- Third-party embeds (payment iframes, rich-text editors, chat widgets) injecting DOM nodes.
- Browser extensions or `<html>` class toggles (e.g., `<html data-theme="dark">` or `class="dark"` managed by an inline script before hydration).
- Accessibility / portal wrappers mutating `aria-*` or `inert` attributes on `document.body`.

In plain words: **`MutationObserver`** is a browser API that watches a DOM node and notifies you asynchronously whenever its **attributes, child elements, or text content** are modified by something outside React.

```mermaid
flowchart LR
    EXT["External Script / Embed / <html class>"] -->|"DOM mutation"| DOM["Observed DOM Node"]
    DOM -->|"MutationRecord[] (microtask)"| MO["MutationObserver"]
    MO -->|"callback / snapshot"| HOOK["shared/dom-hooks/useMutationObserver"]
    HOOK --> UI["ui/ Pure Presentational Component"]
```

In our layered architecture:
- **`shared/dom-hooks/`** wraps `MutationObserver` cleanly with SSR guards, StrictMode cleanup (`observer.disconnect()`), and `attributeFilter` support.
- **`ui/`** stays pure—consuming either a derived boolean/string prop or a neutral hook for third-party container integration.

---

## 2. Key Mechanics & Architecture

### `MutationObserverInit` Options

- **`attributes: true`** + **`attributeFilter: ['data-theme', 'class']`**: Watch only specific attributes (huge performance win).
- **`childList: true`**: Watch direct children added or removed (e.g., third-party widget mounting inside a container `<div>`).
- **`subtree: true`**: Watch all descendants—use sparingly, as high-frequency DOM changes in large trees can fire hundreds of records.
- **`characterData: true`**: Watch text node changes.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `observer.observe(target, options)` runs in `useEffect` (**Commit Phase**); `MutationRecord[]` callbacks fire in a **microtask** after DOM mutations complete. |
| **Batching Semantics** | Multiple synchronous DOM mutations are coalesced into a single `MutationRecord[]` array delivered to the callback. |
| **StrictMode Behavior** | StrictMode double-mounts `useEffect`; `observer.disconnect()` in cleanup prevents duplicate callbacks. |
| **React Compiler Impact** | Keep `options` (`attributes`, `childList`, `attributeFilter`) primitive or module-constant so `useEffect` does not re-subscribe on every render. |

---

## 3. Real-World Code Examples

### 3.1 Neutral `useMutationObserver` Hook (`shared/dom-hooks/useMutationObserver.ts`)

```ts
// src/shared/dom-hooks/useMutationObserver.ts
import { useEffect, useEffectEvent } from 'react';

export interface UseMutationObserverOptions {
  attributes?: boolean;
  attributeFilter?: string[];
  childList?: boolean;
  subtree?: boolean;
  characterData?: boolean;
  disabled?: boolean;
}

export function useMutationObserver(
  targetRef: React.RefObject<Node | null> | (() => Node | null),
  onMutate: (mutations: MutationRecord[]) => void,
  options: UseMutationObserverOptions,
): void {
  const handleMutate = useEffectEvent(onMutate);
  const filterKey = options.attributeFilter?.join(',') ?? '';

  useEffect(() => {
    if (options.disabled || typeof MutationObserver === 'undefined') return;
    const target = typeof targetRef === 'function' ? targetRef() : targetRef.current;
    if (!target) return;

    const observer = new MutationObserver((records) => {
      handleMutate(records);
    });

    observer.observe(target, {
      attributes: options.attributes ?? false,
      attributeFilter: options.attributeFilter,
      childList: options.childList ?? false,
      subtree: options.subtree ?? false,
      characterData: options.characterData ?? false,
    });

    return () => observer.disconnect();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [
    targetRef,
    options.attributes,
    options.childList,
    options.subtree,
    options.characterData,
    options.disabled,
    filterKey,
  ]);
}
```

### 3.2 Watching `<html data-theme>` with `useSyncExternalStore`

When an external script toggles `data-theme="dark"` on `document.documentElement`, `useSyncExternalStore` + `MutationObserver` is even cleaner than `useState`:

```ts
// src/shared/dom-hooks/useDocumentThemeAttr.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof document === 'undefined' || typeof MutationObserver === 'undefined') {
    return () => {};
  }
  const observer = new MutationObserver(callback);
  observer.observe(document.documentElement, {
    attributes: true,
    attributeFilter: ['data-theme'],
  });
  return () => observer.disconnect();
}

function getSnapshot(): string {
  if (typeof document === 'undefined') return 'light';
  return document.documentElement.getAttribute('data-theme') ?? 'light';
}

export function useDocumentThemeAttr(): string {
  return useSyncExternalStore(subscribe, getSnapshot, () => 'light');
}
```

### 3.3 Pure `ui/` Third-Party Embed Wrapper

```tsx
// src/shared/ui/ExternalWidgetHost.tsx
import { useRef, useState } from 'react';
import { useMutationObserver } from '../dom-hooks/useMutationObserver';

export interface ExternalWidgetHostProps {
  widgetId: string;
  onWidgetReady?: () => void;
}

export function ExternalWidgetHost({ widgetId, onWidgetReady }: ExternalWidgetHostProps) {
  const hostRef = useRef<HTMLDivElement | null>(null);
  const [hasMountedChild, setHasMountedChild] = useState(false);

  useMutationObserver(
    hostRef,
    () => {
      if (hostRef.current && hostRef.current.childElementCount > 0 && !hasMountedChild) {
        setHasMountedChild(true);
        onWidgetReady?.();
      }
    },
    { childList: true, disabled: hasMountedChild },
  );

  return (
    <div className="relative rounded border p-4">
      {!hasMountedChild ? <p className="text-sm text-slate-500">Initializing widget...</p> : null}
      <div ref={hostRef} data-widget-id={widgetId} />
    </div>
  );
}
```

### 3.4 Failure Mode & Fix: Self-Inflicted Infinite Mutation Loop

If your `MutationObserver` watches `attributes: true` on `target` (without `attributeFilter`) and your callback modifies an attribute on `target` (e.g., `target.setAttribute('data-seen', '1')`), it triggers itself in an endless microtask loop! Always use `attributeFilter` and never mutate the observed attribute inside the callback.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `MutationObserver` to watch React-controlled children | React already knows when its own state/props change; observing React's DOM is redundant. | Derive state in `model/` or pass callbacks; reserve `MutationObserver` for non-React DOM actors. |
| Observing `document.body` with `{ subtree: true, attributes: true }` | Fires on every hover class, tooltip, or React commit across the entire page. | Scope to the narrowest container element and specify `attributeFilter`. |
| Mutating the observed node inside the `MutationObserver` callback | Triggers an infinite microtask mutation loop. | Update React state only, or guard with `disabled: true` after first detection. |
| Passing `new MutationObserver(...)` without `observer.disconnect()` | Memory leak and duplicate callbacks in React 19 StrictMode. | Always return `() => observer.disconnect()` in `useEffect` / `subscribe`. |
| Passing an inline `attributeFilter: ['class']` directly in `useEffect` deps | Recreates the observer on every render. | Join `attributeFilter.join(',')` into a stable string key. |
| Reading `document.documentElement` during render without `useSyncExternalStore` | Causes hydration mismatches in SSR apps. | Use `useSyncExternalStore` with a deterministic `getServerSnapshot`. |

---

## 5. React Internals: Beneath the Abstraction

Unlike `IntersectionObserver` (which runs in the browser's layout/rendering loop), `MutationObserver` delivers records in the **microtask queue** immediately after the synchronous DOM mutation completes and before the next frame paints. In `useDocumentThemeAttr`, pairing `MutationObserver` with `useSyncExternalStore` guarantees that even if an external script toggles `data-theme` mid-transition, React detects the snapshot mismatch and commits a consistent tree without tearing.

---

## 6. Performance, Bundling & React Compiler

- **Narrow observation**: `attributeFilter: ['data-theme']` filters mutations inside C++ Blink/Gecko before allocating JS `MutationRecord` objects.
- **Disconnect early**: Set `disabled: true` once a one-time external widget mount is detected (`hasMountedChild === true`).
- **Bundle size**: 0 KB external library cost.

---

## 7. Accessibility (a11y) & Usability

- **Third-party widget readiness**: Showing a polite loading indicator (`aria-busy` or status text) until `MutationObserver` confirms the third-party widget injected its DOM prevents screen-reader users from landing on an empty container.
- **Avoid overriding `aria-*` attributes**: If an external library manages `aria-expanded` on its own node, observe it read-only rather than fighting it with React props.

---

## 8. Testing & Verification Patterns

### 8.1 Testing `useDocumentThemeAttr` in Vitest / `jsdom`

`jsdom` natively supports `MutationObserver`! Remember that `MutationObserver` callbacks fire asynchronously in a microtask, so wrap assertions in `waitFor`:

```tsx
// src/shared/dom-hooks/__tests__/useDocumentThemeAttr.test.tsx
import { renderHook, waitFor } from '@testing-library/react';
import { afterEach, describe, expect, it } from 'vitest';
import { useDocumentThemeAttr } from '../useDocumentThemeAttr';

afterEach(() => {
  document.documentElement.removeAttribute('data-theme');
});

describe('useDocumentThemeAttr', () => {
  it('reacts when external code mutates data-theme on <html>', async () => {
    document.documentElement.setAttribute('data-theme', 'light');
    const { result } = renderHook(() => useDocumentThemeAttr());
    expect(result.current).toBe('light');

    document.documentElement.setAttribute('data-theme', 'dark');

    await waitFor(() => {
      expect(result.current).toBe('dark');
    });
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Inject a simulated third-party script via `page.evaluate(() => { document.querySelector('[data-widget-id]')?.appendChild(document.createElement('iframe')); })` and verify `<ExternalWidgetHost />` hides `"Initializing widget..."` and fires `onWidgetReady`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `MutationObserver` | Required manual `useCallback` for `onMutate` to avoid re-subscribing. |
| **React 18** | `useSyncExternalStore` for attribute stores | Ideal for `<html data-theme>` / `dir="rtl"` external attribute sync. |
| **React 19 (19.2–19.3)** | `useEffectEvent` + `ref` prop | `useEffectEvent(onMutate)` keeps observer subscriptions stable even when `onMutate` closes over fresh props. |

---

## 10. Security & Hardening

- **Untrusted injected DOM**: If a third-party script injects nodes into `ExternalWidgetHost`, never read `innerHTML` from those nodes and re-render it via `dangerouslySetInnerHTML`.
- **Iframe sandboxing**: When `MutationObserver` detects a newly injected third-party `<iframe>`, verify or enforce `sandbox` / `allow` policies if your host controls the embed loader.

---

## 11. Real-World Case Study

A fintech checkout page embeds a third-party card-input iframe that injects its own DOM nodes and swaps `data-valid="true"` on the host `<div>` outside React. Using `shared/dom-hooks/useMutationObserver` with `attributeFilter: ['data-valid']`, the checkout view-model (`model/`) receives `onValidityChange(isValid)` cleanly while `ui/` remains a pure, props-driven form layout.

---

## 12. Interview Q&A

<details>
<summary>1. When is `MutationObserver` appropriate in React, and when is it an anti-pattern?</summary>

It is appropriate for watching DOM changes made *outside* React (third-party scripts, browser extensions, `<html data-theme>`). Using it to watch React's own rendered JSX is an anti-pattern—use state/props instead.

</details>

<details>
<summary>2. Why is `attributeFilter` critical for `MutationObserver` performance?</summary>

Without `attributeFilter`, the browser fires `MutationRecord` callbacks for *every* attribute change (e.g., `style`, `class` animations). Filtering to specific attributes avoids unnecessary microtask allocations.

</details>

<details>
<summary>3. When do `MutationObserver` callbacks execute relative to the event loop?</summary>

They execute asynchronously in the **microtask queue** after the current synchronous DOM mutations complete, coalesced into a `MutationRecord[]` array.

</details>

<details>
<summary>4. How can `MutationObserver` cause an infinite loop?</summary>

If the observer watches `attributes: true` and the callback mutates an observed attribute on the same node, each callback schedules another microtask forever.

</details>

<details>
<summary>5. Why does `useDocumentThemeAttr` use `useSyncExternalStore` instead of `useState` + `useEffect`?</summary>

`data-theme` on `<html>` is a readable external store. `useSyncExternalStore` handles SSR fallback (`getServerSnapshot`) and prevents concurrent tearing across components.

</details>

<details>
<summary>6. Does `jsdom` support `MutationObserver` in Vitest?</summary>

Yes, `jsdom` implements `MutationObserver`. Because callbacks run in microtasks, use `await waitFor(...)` in Testing Library tests.

</details>

<details>
<summary>7. How does `useEffectEvent` (React 19.2+) help `useMutationObserver`?</summary>

It lets `useMutationObserver` invoke the latest `onMutate` callback without placing `onMutate` in the `useEffect` dependency array, preventing observer teardown/recreation when parent renders pass new inline functions.

</details>

<details>
<summary>8. How do you make `useMutationObserver` StrictMode-safe?</summary>

Call `observer.disconnect()` in the `useEffect` cleanup function and avoid mutating the DOM inside the setup body.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Observe `dir="rtl" | "ltr"` on `<html>`</summary>

Write a `useDocumentDirection` hook using `useSyncExternalStore` + `MutationObserver` watching `attributeFilter: ['dir']`.

```ts
import { useSyncExternalStore } from 'react';

function subscribe(cb: () => void): () => void {
  if (typeof document === 'undefined' || typeof MutationObserver === 'undefined') return () => {};
  const obs = new MutationObserver(cb);
  obs.observe(document.documentElement, { attributes: true, attributeFilter: ['dir'] });
  return () => obs.disconnect();
}

export function useDocumentDirection(): 'ltr' | 'rtl' {
  return useSyncExternalStore(
    subscribe,
    () => (typeof document !== 'undefined' && document.documentElement.dir === 'rtl' ? 'rtl' : 'ltr'),
    () => 'ltr',
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Render a pure `ui/` direction badge</summary>

Create a `DirectionBadge` component accepting `direction: 'ltr' | 'rtl'` via props.

```tsx
export function DirectionBadge({ direction }: { direction: 'ltr' | 'rtl' }) {
  return <span className="rounded border px-2 py-0.5 text-xs uppercase">{direction}</span>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Detect when an external portal adds a modal to `document.body`</summary>

Use `useMutationObserver` with `childList: true` on `() => document.body` to count direct children with `role="dialog"`.

```ts
import { useState } from 'react';
import { useMutationObserver } from './useMutationObserver';

export function useExternalDialogCount(): number {
  const [count, setCount] = useState(0);

  useMutationObserver(
    () => (typeof document === 'undefined' ? null : document.body),
    () => {
      setCount(document.body.querySelectorAll(':scope > [role="dialog"]').length);
    },
    { childList: true },
  );

  return count;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Write a Vitest test for `ExternalWidgetHost`</summary>

Append a child `<div>` to `[data-widget-id="chat"]` and assert `onWidgetReady` is called once.

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { ExternalWidgetHost } from '../ExternalWidgetHost';

describe('ExternalWidgetHost', () => {
  it('calls onWidgetReady when external child mounts', async () => {
    const onWidgetReady = vi.fn();
    const { container } = render(<ExternalWidgetHost widgetId="chat" onWidgetReady={onWidgetReady} />);
    const host = container.querySelector('[data-widget-id="chat"]')!;
    host.appendChild(document.createElement('div'));

    await waitFor(() => expect(onWidgetReady).toHaveBeenCalledTimes(1));
    expect(screen.queryByText('Initializing widget...')).not.toBeInTheDocument();
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Watch a third-party editor's `data-dirty` attribute safely</summary>

Observe `attributeFilter: ['data-dirty']` on a ref and disable observation once `onDirtyChange` fires if `once` is true.

```ts
import { useRef, useState } from 'react';
import { useMutationObserver } from './useMutationObserver';

export function useExternalDirtyFlag(once = false) {
  const ref = useRef<HTMLDivElement | null>(null);
  const [isDirty, setIsDirty] = useState(false);

  useMutationObserver(
    ref,
    () => {
      const dirty = ref.current?.getAttribute('data-dirty') === 'true';
      setIsDirty(dirty);
    },
    { attributes: true, attributeFilter: ['data-dirty'], disabled: once && isDirty },
  );

  return { ref, isDirty };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a `takeRecords()` flush helper before unmount</summary>

Explain and implement a pattern that flushes pending `MutationRecord`s synchronously before disconnecting on unmount when final DOM telemetry is needed.

```ts
import { useEffect, useEffectEvent } from 'react';

export function useFlushingMutationObserver(
  ref: React.RefObject<Node | null>,
  onRecords: (records: MutationRecord[]) => void,
) {
  const handle = useEffectEvent(onRecords);
  useEffect(() => {
    const node = ref.current;
    if (!node || typeof MutationObserver === 'undefined') return;
    const obs = new MutationObserver((records) => handle(records));
    obs.observe(node, { childList: true });
    return () => {
      const pending = obs.takeRecords();
      if (pending.length > 0) handle(pending);
      obs.disconnect();
    };
  }, [ref]);
}
```

</details>

---

**Navigation:** [← Previous: ResizeObserver](./03-resize-observer.md) | [Module Index](./README.md) | [Next: `matchMedia` & User Preference Hooks →](./05-matchmedia-and-user-preference-hooks.md)
