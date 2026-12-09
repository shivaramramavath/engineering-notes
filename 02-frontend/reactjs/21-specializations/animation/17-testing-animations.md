# Testing Animations (Vitest, `MotionGlobalConfig`, Reduced Motion & Playwright)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Test code never ships in production bundles; `MotionGlobalConfig.skipAnimations` is a runtime flag on `motion/react` designed specifically for deterministic unit/component tests.

---

## 1. Concept Overview

Testing animated components often leads to flaky `waitFor` timeouts, mocked `requestAnimationFrame` hacks, or `getComputedStyle` returning intermediate `opacity: 0.37` values in jsdom. Because our architecture separates `domain/`, `model/`, and `ui/`, we test **each layer with the right tool**:

```text
domain/ (pure TS)    ──▶ Vitest unit tests (0ms, zero DOM)
model/  (ViewModel)  ──▶ Vitest + renderHook (fake APIs, state transitions)
ui/     (motion)     ──▶ Vitest + RTL + MotionGlobalConfig.skipAnimations = true
E2E / Visual / a11y  ──▶ Playwright (Chromium): real RAF, reducedMotion, getAnimations()
```

---

## 2. Key Mechanics & Architecture

1. **`MotionGlobalConfig.skipAnimations = true`**:
   - Exported from `motion/react`. When `true`, Motion skips interpolation frames and applies target styles/exit unmounts immediately.
   - Eliminates arbitrary `sleep()` or `vi.advanceTimersByTime()` hacks in Vitest + jsdom.
2. **Mocking `window.matchMedia` in jsdom**:
   - `jsdom` does not implement `window.matchMedia` by default. Provide a lightweight stub in `vitest.setup.ts` when testing `useReducedMotion()` or `<MotionConfig reducedMotion="user">`.
3. **Mocking `IntersectionObserver` for `whileInView`**:
   - `jsdom` lacks `IntersectionObserver`. Stub it in setup or verify scroll-reveal animations in Playwright.
4. **Playwright for real browser physics**:
   - Use `page.emulateMedia({ reducedMotion: 'reduce' })` and `el.getAnimations()` in Chromium to verify real CSS/WAAPI/Motion behavior.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `MotionGlobalConfig.skipAnimations = true` resolves `animate` and `exit` targets synchronously/microtask-fast. |
| **Batching Semantics** | React 19 async `act()` flushes `AnimatePresence` exit unmounts cleanly when `skipAnimations = true`. |
| **StrictMode Behavior** | Vitest tests with RTL mount normally; wrap in `<StrictMode>` when testing ref/effect cleanup. |
| **React Compiler Impact** | Compiled `ui/` components behave identically under Vitest with `skipAnimations`. |

---

## 3. Real-World Code Examples

### 3.1 Basic: `vitest.setup.ts` for Motion + `matchMedia`

```ts
// vitest.setup.ts
import { afterEach, beforeEach, vi } from 'vitest';
import { MotionGlobalConfig } from 'motion/react';

beforeEach(() => {
  MotionGlobalConfig.skipAnimations = true;
});

afterEach(() => {
  MotionGlobalConfig.skipAnimations = false;
});

Object.defineProperty(window, 'matchMedia', {
  writable: true,
  value: vi.fn().mockImplementation((query: string) => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  })),
});
```

### 3.2 Realistic Layered Example: Testing `domain/`, `model/`, and `ui/`

```tsx
// anim.test.tsx (Verified in rr-scratch-workspace)
import { describe, expect, it, vi } from 'vitest';
import { act, render, renderHook, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MotionGlobalConfig } from 'motion/react';
import { moveItemByIndex, transitionToast } from './domain/toastMachine';
import { useToastViewModel } from './model/useToastViewModel';
import { ToastCard } from './ui/ToastCard';

describe('toast animation layers', () => {
  it('transitions domain state machine cleanly', () => {
    expect(transitionToast('idle', { type: 'SHOW' })).toBe('entering');
    expect(transitionToast('entering', { type: 'ENTER_COMPLETE' })).toBe('visible');
    expect(transitionToast('visible', { type: 'DISMISS' })).toBe('exiting');
    expect(transitionToast('exiting', { type: 'EXIT_COMPLETE' })).toBe('dismissed');
    expect(moveItemByIndex(['a', 'b', 'c'], 0, 2)).toEqual(['b', 'c', 'a']);
  });

  it('derives animation phase in view-model hook', () => {
    const { result } = renderHook(() => useToastViewModel(false));
    expect(result.current.isVisible).toBe(false);
    act(() => result.current.show());
    expect(result.current.phase).toBe('entering');
    expect(result.current.isVisible).toBe(true);
    act(() => result.current.dismiss());
    expect(result.current.phase).toBe('exiting');
  });

  it('renders pure ui/ ToastCard with skipAnimations in tests', async () => {
    MotionGlobalConfig.skipAnimations = true;
    const onDismiss = vi.fn();
    render(<ToastCard isVisible={true} message="Saved!" onDismiss={onDismiss} />);
    expect(screen.getByRole('status')).toHaveTextContent('Saved!');
    await userEvent.click(screen.getByRole('button', { name: 'Dismiss' }));
    expect(onDismiss).toHaveBeenCalledTimes(1);
    MotionGlobalConfig.skipAnimations = false;
  });
});
```

```text
Output:
 ✓ src/anim-verify/anim.test.tsx (3 tests) 491ms
   ✓ toast animation layers (3)
     ✓ transitions domain state machine cleanly
     ✓ derives animation phase in view-model hook
     ✓ renders pure ui/ ToastCard with skipAnimations in tests 406ms
```

### 3.3 Edge Case: Testing `AnimatePresence` Unmount Behavior

When `isVisible` flips from `true` to `false` with `MotionGlobalConfig.skipAnimations = true`, use `await waitFor(() => expect(screen.queryByRole('status')).not.toBeInTheDocument())` so React's microtask exit cleanup completes before the assertion.

### 3.4 Failure Mode & Fix: Asserting Physics/Timing in jsdom

- **Failure**: Writing `expect(el).toHaveStyle('transform: translateX(100px)')` mid-animation in jsdom fails because jsdom has no layout engine or real compositor.
- **Fix**: Assert **semantic DOM/accessibility state** in Vitest (`toBeVisible`, `aria-expanded`, `inert`), and test real `transform` / `opacity` / `reducedMotion` in Playwright.

### 3.5 Modern Playwright: Verifying Real Browser Animations & Reduced Motion

```ts
// e2e/toast.spec.ts
import { expect, test } from '@playwright/test';

test('toast enters smoothly and honors reduced motion', async ({ page }) => {
  await page.emulateMedia({ reducedMotion: 'reduce' });
  await page.goto('/dashboard');
  await page.getByRole('button', { name: 'Save' }).click();
  const status = page.getByRole('status');
  await expect(status).toBeVisible();
  const transform = await status.evaluate((el) => getComputedStyle(el).transform);
  expect(transform).toBe('none');
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `setTimeout(500)` in Vitest to wait for `AnimatePresence` exit | Flaky on slow CI runners and wastes test time | Set `MotionGlobalConfig.skipAnimations = true` in test setup |
| Leaving `skipAnimations = true` leaked across test files | Global flag mutates Motion state for subsequent tests | Reset `MotionGlobalConfig.skipAnimations = false` in `afterEach` |
| Mocking `motion/react` globally with `vi.mock('motion/react')` | Hides real `AnimatePresence` / `MotionConfig` bugs and prop errors | Keep real `motion/react` and toggle `skipAnimations` |
| Testing `getBoundingClientRect()` layout morphs in jsdom | jsdom always returns `0, 0, 0, 0` for rects | Test `layout` / `layoutId` visual geometry in Playwright |
| Forgetting to stub `matchMedia` in Vitest setup | `useReducedMotion()` or `MotionConfig` may hit missing browser API | Stub `window.matchMedia` in `vitest.setup.ts` |
| Testing business logic via `<motion.div>` clicks only | Slow, coupled to DOM | Unit-test `domain/` and `model/` directly in Vitest |

---

## 5. React Internals: Beneath the Abstraction

When `MotionGlobalConfig.skipAnimations` is `true`, Motion's animation controller short-circuits its `frameloop` spring/tween driver, sets target values immediately on the visual element, and invokes `onComplete` callbacks right away. This allows React's `AnimatePresence` to remove exiting Fiber subtrees cleanly inside Testing Library's `act()` boundary.

---

## 6. Performance, Bundling & React Compiler

- **Fast CI feedback**: Separating `domain/` (pure TS) and `model/` (`renderHook`) from `ui/` keeps 80%+ of tests running in milliseconds without jsdom animation overhead.
- **Playwright stability**: Pass `animations: 'disabled'` to Playwright's `expect(page).toHaveScreenshot({ animations: 'disabled' })` for deterministic visual regression snapshots.

---

## 7. Accessibility (a11y) & Usability

- Run `axe-core` (`vitest-axe` or `@axe-core/playwright`) on both open and closed states of animated dialogs/drawers to ensure `inert`, `aria-hidden`, and contrast remain valid after transitions settle.

---

## 8. Testing & Verification Patterns

Always include:
1. Pure `domain/` unit tests.
2. `model/` `renderHook` tests with injected fake `ApiClient`.
3. `ui/` props-only tests with `MotionGlobalConfig.skipAnimations = true`.
4. Playwright test with `emulateMedia({ reducedMotion: 'reduce' })`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Testing Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RTL 12** | Sync `act()`, often required mocking `framer-motion` | Upgrade to `motion/react` + `MotionGlobalConfig` |
| **React 18 + Vitest 1–3** | `MotionGlobalConfig.skipAnimations` introduced in Motion | Replace `vi.mock('framer-motion')` with `skipAnimations` |
| **React 19.3 + Vitest 5.1 + RTL 16** | Async `act()`, strict un-awaited assertion checks in Vitest 5 | Always `await userEvent.*` and `await waitFor(...)` on exits |

---

## 10. Security & Hardening

- **Never ship test flags**: `MotionGlobalConfig.skipAnimations` should only be toggled inside `*.test.ts` / `vitest.setup.ts`, never in application code where it could accidentally disable animations in production.

---

## 11. Real-World Case Study

A team's CI suite suffered from 15% intermittent failures on modal exit assertions because `setTimeout(350)` raced with React's unmount. Switching to `MotionGlobalConfig.skipAnimations = true` in `vitest.setup.ts` and moving reduced-motion geometry checks to Playwright cut CI test time from 42s to 6s with 0% flakiness.

---

## 12. Interview Q&A

<details>
<summary>1. Why is <code>MotionGlobalConfig.skipAnimations = true</code> preferred over <code>vi.mock('motion/react')</code>?</summary>

`skipAnimations = true` runs the real `motion/react` component tree, `AnimatePresence`, and `MotionConfig` context while simply skipping frame-by-frame interpolation—so you catch real prop or unmount bugs without flaky timers.

</details>

<details>
<summary>2. Why do <code>getBoundingClientRect()</code> and <code>layoutId</code> tests fail in jsdom?</summary>

`jsdom` does not perform CSS layout or rendering, so `getBoundingClientRect()` always returns zeros. Test real layout projections and visual geometry in Playwright (Chromium).

</details>

<details>
<summary>3. How do you test <code>useReducedMotion()</code> in Vitest?</summary>

Stub `window.matchMedia` in your test to return `matches: true` for `'(prefers-reduced-motion: reduce)'` and assert that `ui/` renders reduced-motion fallbacks (or omits transform attributes).

</details>

<details>
<summary>4. How do you verify <code>prefers-reduced-motion</code> in Playwright?</summary>

Call `await page.emulateMedia({ reducedMotion: 'reduce' })` before loading or interacting with the page, then assert computed styles or animation states.

</details>

<details>
<summary>5. What should you test in <code>ui/</code> vs <code>model/</code> vs <code>domain/</code>?</summary>

Test pure rules/FSMs in `domain/`, hook state/API orchestration via `renderHook` in `model/`, and props-to-DOM/ARIA/events in `ui/` with zero providers.

</details>

<details>
<summary>6. Why must you reset <code>MotionGlobalConfig.skipAnimations = false</code> in <code>afterEach</code>?</summary>

Because `MotionGlobalConfig` is a module-level singleton; leaving it `true` can leak into other tests in the same worker that expect default behavior.

</details>

<details>
<summary>7. How do you take deterministic Playwright screenshots of pages with looping animations?</summary>

Pass `{ animations: 'disabled' }` to `expect(page).toHaveScreenshot({ animations: 'disabled' })` so Playwright pauses CSS/WAAPI animations before capturing.

</details>

<details>
<summary>8. What happens in Vitest 5.1 if you forget to <code>await</code> a <code>waitFor</code> or <code>userEvent</code> call?</summary>

Vitest 5.1 enforces strict un-awaited async assertion checks and will fail or warn on dangling promises, preventing false-positive animation tests.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure <code>MotionGlobalConfig.skipAnimations</code> in a Test</summary>

Write a Vitest `beforeEach`/`afterEach` pair that enables `skipAnimations` cleanly.

```ts
import { afterEach, beforeEach } from 'vitest';
import { MotionGlobalConfig } from 'motion/react';

beforeEach(() => { MotionGlobalConfig.skipAnimations = true; });
afterEach(() => { MotionGlobalConfig.skipAnimations = false; });
```

</details>

<details>
<summary>Exercise 2 (Easy): Stub <code>window.matchMedia</code> for Reduced Motion</summary>

Write a helper `mockReducedMotion(enabled: boolean)` for Vitest tests.

```ts
import { vi } from 'vitest';

export function mockReducedMotion(enabled: boolean) {
  window.matchMedia = vi.fn().mockImplementation((query: string) => ({
    matches: query.includes('prefers-reduced-motion') ? enabled : false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  }));
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Test <code>AnimatePresence</code> Exit Removal</summary>

Render a toggleable `<ToastCard isVisible={open} ... />` and verify the `role="status"` element is removed from the DOM when `isVisible` flips to `false`.

```tsx
import { expect, it, vi } from 'vitest';
import { render, screen, waitFor } from '@testing-library/react';
import { MotionGlobalConfig } from 'motion/react';
import { ToastCard } from './ToastCard';

it('unmounts on exit', async () => {
  MotionGlobalConfig.skipAnimations = true;
  const { rerender } = render(<ToastCard isVisible={true} message="Hi" onDismiss={vi.fn()} />);
  expect(screen.getByRole('status')).toBeInTheDocument();
  rerender(<ToastCard isVisible={false} message="Hi" onDismiss={vi.fn()} />);
  await waitFor(() => expect(screen.queryByRole('status')).not.toBeInTheDocument());
  MotionGlobalConfig.skipAnimations = false;
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Test a View-Model Hook with <code>renderHook</code></summary>

Test `useToastViewModel` transitions without rendering any UI component.

```ts
import { expect, it } from 'vitest';
import { act, renderHook } from '@testing-library/react';
import { useToastViewModel } from './useToastViewModel';

it('opens and dismisses in model', () => {
  const { result } = renderHook(() => useToastViewModel(false));
  act(() => result.current.show());
  expect(result.current.isVisible).toBe(true);
  act(() => result.current.dismiss());
  expect(result.current.isVisible).toBe(false);
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Verify <code>onExitComplete</code> Callback Fires on Unmount</summary>

Assert that `<AnimatePresence onExitComplete={spy}>` invokes `spy` when `isVisible` becomes `false` under `skipAnimations = true`.

```tsx
import { expect, it, vi } from 'vitest';
import { render, waitFor } from '@testing-library/react';
import { MotionGlobalConfig } from 'motion/react';
import { ToastCard } from './ToastCard';

it('fires onExitComplete', async () => {
  MotionGlobalConfig.skipAnimations = true;
  const onExitComplete = vi.fn();
  const { rerender } = render(
    <ToastCard isVisible={true} message="Hi" onDismiss={vi.fn()} onExitComplete={onExitComplete} />
  );
  rerender(<ToastCard isVisible={false} message="Hi" onDismiss={vi.fn()} onExitComplete={onExitComplete} />);
  await waitFor(() => expect(onExitComplete).toHaveBeenCalledTimes(1));
  MotionGlobalConfig.skipAnimations = false;
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Playwright Visual Regression with Disabled Animations</summary>

Write a Playwright test that disables animations for a deterministic screenshot after opening a drawer.

```ts
import { expect, test } from '@playwright/test';

test('drawer visual snapshot', async ({ page }) => {
  await page.goto('/settings');
  await page.getByRole('button', { name: 'Open Drawer' }).click();
  await expect(page.getByRole('dialog')).toBeVisible();
  await expect(page).toHaveScreenshot('drawer-open.png', { animations: 'disabled' });
});
```

</details>

---

**Navigation:** [← Previous: 16 Animation State Machines](./16-animation-state-machines.md) | [Module Index](./README.md) | [Next: 18 CSS vs. Motion vs. Auto-Animate vs. GSAP →](./18-css-vs-motion-vs-auto-animate-vs-gsap.md)
