# Testing Browser API Hooks

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Test-only setup (`vitest` + `@testing-library/react` + `@playwright/test`) has 0 KB production bundle impact.

---

## 1. Concept Overview

Browser API hooks sit at the boundary between React and the host environment (`window`, `document`, `navigator`, `IntersectionObserver`, `Worker`). Testing them well requires knowing **what jsdom can and cannot simulate**:

- **Vitest + jsdom (Fast unit layer)**: Great for testing hook state transitions, StrictMode cleanup symmetry, `AbortController` cancellation, and pure `ui/` components (props-only!). However, jsdom does **not** run real layout/paint, real `IntersectionObserver` geometry, real Top Layer `<dialog>`, real `Fullscreen`, or real `Permissions`.
- **Playwright Chromium (Real browser layer)**: Verifies actual compositor scrolling, real `IntersectionObserver` thresholds, real `Escape` exiting fullscreen, real clipboard/focus/inert behavior, and real Vite-bundled Web Workers.

```text
Layer              Tooling                      What It Proves
────────────────   ──────────────────────────   ─────────────────────────────────────────
domain/            Vitest (node)                Pure TS rules, clamping, validation
ui/                Vitest + RTL (props only)    Markup, ARIA, event callbacks (0 mocks!)
shared/dom-hooks/  Vitest + renderHook + mocks  SSR, StrictMode cleanup, event wiring
Full feature       Playwright (Chromium)        Real layout, Top Layer, permissions, Workers
```

---

## 2. Key Mechanics & Architecture

- **Restore globals after every test**: Whenever you use `vi.stubGlobal(...)` or `Object.defineProperty(...)` in Vitest, always call `vi.unstubAllGlobals()` and `vi.restoreAllMocks()` in `afterEach` so mocks never leak across test files.
- **Inject replaceable interfaces where possible**: For APIs like `Clipboard`, `Storage`, or `Notification`, accepting an optional adapter or using `vi.stubGlobal` cleanly isolates tests.
- **Keep `ui/` tests mock-free**: Because `ui/` components only receive props and emit callbacks, `ui/` tests NEVER need `vi.stubGlobal('IntersectionObserver', ...)` or fake timers!

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Vitest `renderHook` wraps hook calls in `act()`; Playwright drives real browser frames |
| **Batching Semantics** | Vitest 5.1 enforces awaiting async `act()` assertions cleanly |
| **StrictMode Behavior** | Passing `{ wrapper: StrictMode }` to `renderHook` tests double-mount + cleanup |
| **React Compiler Impact** | Tests verify observable behavior and DOM output, independent of compiler memoization |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (Testing a Pure `ui/` Component — Zero Mocks)

```tsx
// features/network/ui/NetworkStatusBanner.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { NetworkStatusBanner } from './NetworkStatusBanner';

describe('NetworkStatusBanner', () => {
  it('hides banner when online and shows alert when offline', () => {
    const { rerender } = render(<NetworkStatusBanner isOnline={true} />);
    expect(screen.queryByRole('status')).toBeNull();

    rerender(<NetworkStatusBanner isOnline={false} />);
    expect(screen.getByRole('status')).toHaveTextContent(/offline/i);
  });
});
```
Output:
```text
✓ NetworkStatusBanner > hides banner when online and shows alert when offline (4ms)
```

### Example 2: Production / Real-World Integration (`renderHook` with `IntersectionObserver` Fake in Vitest)

```ts
// shared/dom-hooks/useInView.test.ts
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { useInView } from './useInView';

describe('useInView', () => {
  afterEach(() => {
    vi.unstubAllGlobals();
  });

  it('updates isInView when observer fires and disconnects on unmount', () => {
    let trigger!: (entries: Partial<IntersectionObserverEntry>[]) => void;
    const observe = vi.fn();
    const disconnect = vi.fn();

    vi.stubGlobal(
      'IntersectionObserver',
      vi.fn((cb: (entries: Partial<IntersectionObserverEntry>[]) => void) => {
        trigger = cb;
        return { observe, disconnect, unobserve: vi.fn() };
      }),
    );

    const el = document.createElement('div');
    const { result, unmount } = renderHook(() => useInView({ current: el }));

    expect(observe).toHaveBeenCalledWith(el);
    expect(result.current).toBe(false);

    act(() => trigger([{ isIntersecting: true }]));
    expect(result.current).toBe(true);

    unmount();
    expect(disconnect).toHaveBeenCalledOnce();
  });
});
```
Output:
```text
✓ useInView > updates isInView when observer fires and disconnects on unmount (7ms)
```

### Example 3: Edge Case / Complex Scenario (Testing StrictMode + SSR `renderToString`)

```tsx
// shared/dom-hooks/useOnlineStatus.test.tsx
import { StrictMode } from 'react';
import { renderToString } from 'react-dom/server';
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { useOnlineStatus } from './useOnlineStatus';

function StatusProbe() {
  const online = useOnlineStatus();
  return <span>{online ? 'online' : 'offline'}</span>;
}

describe('useOnlineStatus', () => {
  it('renders deterministically in SSR and cleans up in StrictMode', () => {
    const html = renderToString(<StatusProbe />);
    expect(html).toContain('online');

    const addSpy = vi.spyOn(window, 'addEventListener');
    const removeSpy = vi.spyOn(window, 'removeEventListener');
    const { result, unmount } = renderHook(() => useOnlineStatus(), { wrapper: StrictMode });

    act(() => {
      window.dispatchEvent(new Event('offline'));
    });
    expect(result.current).toBe(false);

    unmount();
    expect(addSpy.mock.calls.length).toBe(removeSpy.mock.calls.length);
  });
});
```
Output:
```text
✓ useOnlineStatus > renders deterministically in SSR and cleans up in StrictMode (6ms)
```

### Example 4: Failure Mode / Pitfall & Remediation

Forgetting `vi.unstubAllGlobals()` in `afterEach` leaks a mocked `IntersectionObserver` or `matchMedia` into subsequent test files, causing mysterious failures depending on test execution order:

```ts
// BAD: Global stub leaks into other test files!
it('mocks matchMedia', () => {
  vi.stubGlobal('matchMedia', vi.fn());
});

// GOOD: Always unstub globals and restore spies in afterEach
afterEach(() => {
  vi.unstubAllGlobals();
  vi.restoreAllMocks();
});
```
Output:
```text
BAD: Test B fails intermittently with "window.matchMedia(...).addEventListener is not a function".
GOOD: Every test file starts with clean globals.
```

### Example 5: Idiomatic Modern Verification (Playwright Chromium E2E Spec)

Use Playwright for real browser capabilities that jsdom cannot emulate (layout, scroll intersection, permissions, Top Layer):

```ts
// e2e/browser-apis.spec.ts
import { expect, test } from '@playwright/test';

test('lazy sentinel loads next page on real scroll', async ({ page }) => {
  await page.goto('/feed');
  const sentinel = page.getByTestId('feed-sentinel');
  await sentinel.scrollIntoViewIfNeeded();
  await expect(page.getByText('Item 21')).toBeVisible();
});
```
Output:
```text
Running 1 test using 1 worker
  ✓  [chromium] › e2e/browser-apis.spec.ts:3:1 › lazy sentinel loads next page on real scroll (410ms)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Testing `getBoundingClientRect()` layout math in jsdom | jsdom has no layout engine; all rects return `0` | Test layout/scroll geometry in Playwright Chromium |
| Mocking `window` globals inside `ui/` component tests | Indicates `ui/` component is violating layer boundaries | Keep `ui/` props-only; test `ui/` with zero browser mocks |
| Leaving `vi.stubGlobal` active without `afterEach` cleanup | Pollutes unrelated tests in the same worker | Always call `vi.unstubAllGlobals()` in `afterEach` |
| Forgetting `act()` when dispatching `window` events | React 19 / Vitest 5.1 warns about unwrapped state updates | Wrap `window.dispatchEvent(...)` in `act(() => ...)` |
| Skipping `StrictMode` wrapper in hook tests | Hides double-mount bugs (`OffscreenCanvas`, duplicate listeners) | Test critical hooks with `{ wrapper: StrictMode }` |
| Asserting implementation details instead of behavior | Brittle tests break on React Compiler or refactors | Assert rendered output, ARIA state, and cleanup counts |

---

## 5. React Internals: Beneath the Abstraction

When `renderHook` runs inside `<StrictMode>`, React 19 intentionally mounts the hook, runs `useEffect` / `useSyncExternalStore` subscribe, immediately runs all cleanups, and remounts—calling `getSnapshot` and `subscribe` a second time. Comparing `addSpy.mock.calls.length === removeSpy.mock.calls.length` after `unmount()` mathematically proves zero listener leaks.

---

## 6. Performance, Bundling & React Compiler

- **Fast feedback loop**: Keep 90% of tests in Vitest (sub-10ms per test) for `domain/`, `ui/`, and `shared/dom-hooks/` with lightweight fakes, and reserve Playwright (hundreds of ms per test) for high-value real-browser integration flows.

---

## 7. Accessibility (a11y) & Usability

- **Automated a11y checks in both layers**: Run `axe-core` (`vitest-axe` or `@axe-core/playwright`) on rendered `ui/` states and open `<dialog>` / `popover` flows to catch missing labels, contrast, or invalid ARIA attributes automatically.

---

## 8. Testing & Verification Patterns

Use this decision matrix when choosing where to test a Browser API feature:

| Behavior to Verify | Vitest (jsdom) | Playwright (Chromium) |
| :--- | :---: | :---: |
| Pure `domain/` validation & clamping | Yes | — |
| Pure `ui/` props, ARIA, click callbacks | Yes | — |
| Hook SSR `renderToString` & StrictMode cleanup | Yes | — |
| Real `IntersectionObserver` / `ResizeObserver` layout | — | Yes |
| Top Layer `<dialog>`, `inert` Tab trapping, Fullscreen `Escape` | — | Yes |
| Real Vite module Web Worker & `Clipboard` permissions | — | Yes |

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `@testing-library/react-hooks` separate package; sync `act()` | Migrate to `@testing-library/react` built-in `renderHook` |
| **React 18** | `renderHook` included in `@testing-library/react`; async `act()` | Set `IS_REACT_ACT_ENVIRONMENT = true` (handled by RTL v14+) |
| **React 19 (19.3)** | `@testing-library/react` v16 + Vitest 5.1 strict async assertions | Always `await act(async () => ...)` for async browser APIs (Fullscreen, Clipboard) |

---

## 10. Security & Hardening

- **Test permission denial paths**: Don't only test the happy path (`granted`); always add a Vitest/Playwright test where `Clipboard`, `Notification`, or `Fullscreen` rejects with `NotAllowedError` to prove your app degrades gracefully without unhandled rejections.

---

## 11. Real-World Case Study

A team had 100% unit test coverage in jsdom for a custom sticky-header + infinite-scroll feed, yet shipped a broken production build because jsdom returned `0` for `scrollY` and mocked `IntersectionObserver` unconditionally. Adding 3 targeted Playwright Chromium specs caught the missing `rootMargin` and passive listener regression in CI before release.

---

## 12. Interview Q&A

<details>
<summary>1. Why can't jsdom alone verify <code>IntersectionObserver</code> or <code>ResizeObserver</code> hooks?</summary>
jsdom does not perform CSS layout or paint—every element has a <code>0x0</code> bounding rect and no real viewport scrolling. jsdom tests verify your hook's wiring and cleanup with a fake, while Playwright verifies real layout geometry.
</details>

<details>
<summary>2. How do you prove a browser hook doesn't leak listeners in React 19 StrictMode?</summary>
Run <code>renderHook(..., { wrapper: StrictMode })</code>, spy on <code>addEventListener</code> and <code>removeEventListener</code> (or <code>observe</code>/<code>disconnect</code>), unmount, and assert call counts match.
</details>

<details>
<summary>3. Why must <code>vi.unstubAllGlobals()</code> run in <code>afterEach</code>?</summary>
Stubbing globals like <code>IntersectionObserver</code> or <code>navigator.clipboard</code> mutates the shared test environment. Restoring them in <code>afterEach</code> prevents cross-test contamination.
</details>

<details>
<summary>4. Why do pure <code>ui/</code> component tests need zero browser API mocks?</summary>
Because <code>ui/</code> components only accept props and emit callbacks—all <code>shared/dom-hooks/</code> and browser globals live in <code>model/</code> or <code>shared/dom-hooks/</code>.
</details>

<details>
<summary>5. How do you test an SSR-safe hook in Vitest?</summary>
Use <code>renderToString</code> from <code>react-dom/server</code> (or guard <code>typeof window === 'undefined'</code> in a Node-environment test file) to verify it renders deterministic markup without throwing.
</details>

<details>
<summary>6. Why should you test rejection paths for APIs like <code>Clipboard</code> or <code>Fullscreen</code>?</summary>
Browsers frequently reject these APIs when permissions are denied, user activation expired, or inside sandboxed iframes. Testing rejection ensures no unhandled promise rejections or stuck loading states occur.
</details>

<details>
<summary>7. How do you test <code>navigator.clipboard.writeText</code> in Playwright?</summary>
Grant clipboard permissions in the browser context (<code>context.grantPermissions(['clipboard-read', 'clipboard-write'])</code>), click the Copy button, and read back <code>await page.evaluate(() => navigator.clipboard.readText())</code>.
</details>

<details>
<summary>8. What is the advantage of Vitest Browser Mode vs jsdom for DOM hooks?</summary>
Vitest Browser Mode runs unit/hook tests directly inside a real Chromium/Playwright instance, giving you real <code>ResizeObserver</code>, <code>&lt;dialog&gt;</code>, and <code>matchMedia</code> without manual jsdom polyfills.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a Zero-Mock Pure <code>ui/</code> Test for <code>CopyButton</code></summary>

Test a `CopyButton` accepting `copied: boolean` and `onCopy: () => void`.

```tsx
it('shows Copied! when copied prop is true', () => {
  render(<CopyButton copied={true} onCopy={vi.fn()} />);
  expect(screen.getByRole('button')).toHaveTextContent(/copied/i);
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Add <code>afterEach</code> Global Cleanup to a Stubbed Test</summary>

Ensure a `vi.stubGlobal('matchMedia', ...)` test restores globals cleanly.

```ts
afterEach(() => {
  vi.unstubAllGlobals();
  vi.restoreAllMocks();
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Test <code>NotAllowedError</code> Rejection in <code>useClipboard</code></summary>

Mock `navigator.clipboard.writeText` to reject and assert the hook sets `error` without throwing an unhandled rejection.

```ts
it('handles clipboard permission rejection gracefully', async () => {
  vi.stubGlobal('navigator', {
    clipboard: { writeText: vi.fn().mockRejectedValue(new DOMException('Denied', 'NotAllowedError')) },
  });
  const { result } = renderHook(() => useClipboard());
  await act(async () => {
    const ok = await result.current.copy('hello');
    expect(ok).toBe(false);
  });
  expect(result.current.error).toBeTruthy();
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Verify <code>StrictMode</code> Observer Cleanup Symmetry</summary>

Wrap `useInView` in `StrictMode` and assert `observe` and `disconnect` are both called twice (once for StrictMode check, once for final unmount).

```ts
const { unmount } = renderHook(() => useInView({ current: el }), { wrapper: StrictMode });
unmount();
expect(observe).toHaveBeenCalledTimes(2);
expect(disconnect).toHaveBeenCalledTimes(2);
```
</details>

<details>
<summary>Exercise 5 (Hard): Playwright Clipboard Permission E2E Test</summary>

Grant `clipboard-read` and `clipboard-write` in Playwright, click Copy, and assert `navigator.clipboard.readText()` equals the expected snippet.

```ts
test('copies snippet to real browser clipboard', async ({ page, context }) => {
  await context.grantPermissions(['clipboard-read', 'clipboard-write']);
  await page.goto('/share');
  await page.getByRole('button', { name: /copy link/i }).click();
  const text = await page.evaluate(() => navigator.clipboard.readText());
  expect(text).toContain('https://');
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Reduced-Motion Emulation Test</summary>

Use `await page.emulateMedia({ reducedMotion: 'reduce' })` and assert your animated component disables motion transforms.

```ts
test('respects prefers-reduced-motion', async ({ page }) => {
  await page.emulateMedia({ reducedMotion: 'reduce' });
  await page.goto('/article');
  await page.evaluate(() => window.scrollTo(0, 500));
  const transform = await page.locator('[data-testid="progress-bar"]').evaluate((el) => el.style.transform);
  expect(transform).toBe('scaleX(0)');
});
```
</details>

---

**Navigation:** [← Previous: Writing a Browser Hook Checklist](./23-writing-a-browser-hook-checklist.md) | [Module Index](./README.md) | Next: —
