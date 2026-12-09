# Keyboard Shortcuts and Hotkeys

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies needed for clean `useHotkey` hooks. React 19.2+ `useEffectEvent` eliminates stale closure re-subscriptions when hotkey handlers read latest state.

---

## 1. Concept Overview

Global and scoped keyboard shortcuts (`Cmd+K` / `Ctrl+K` for command palettes, `Escape` to close modals, `/` to focus search) make power-user React apps feel instantaneous. However, naive `window.addEventListener('keydown', ...)` implementations suffer from four classic bugs:
1. **Input/IME hijacking**: Pressing `/` or `j` while typing inside an `<input>`, `<textarea>`, `<select>`, or `contentEditable`—or during Japanese/Chinese IME composition (`e.isComposing`)—accidentally triggers navigation or shortcuts.
2. **Key repeat spam**: Holding down a key fires `keydown` repeatedly with `e.repeat === true`.
3. **Platform modifier differences**: macOS uses `metaKey` (`⌘`), whereas Windows/Linux use `ctrlKey` (`Ctrl`).
4. **Stale closures & StrictMode leaks**: Re-attaching `window` listeners on every render churns event bindings, while omitting state deps leaves stale handlers.

```text
window "keydown" ──▶ Guard (e.isComposing, editable target, e.repeat)
                           │
                           ▼
                    Match combo (mod+k / Escape) ──▶ useEffectEvent(handler) ──▶ model/ action
```

In our layered architecture:
- `shared/dom-hooks/useHotkey.ts` handles SSR-safe `window` subscription, editable-element guards, IME `isComposing` checks, and `Mod` (`metaKey || ctrlKey`) normalization.
- `model/` binds feature actions (e.g., `openCommandPalette`, `saveDraft`) via `useHotkey`.
- `ui/` components stay pure—displaying shortcut badges (`⌘K` / `Ctrl+K`) via props (`shortcutLabel`) without attaching global `window` listeners.

---

## 2. Key Mechanics & Architecture

- **`e.key` vs `e.code`**: Use `e.key.toLowerCase()` for character shortcuts (`k`, `/`, `Escape`) across QWERTY/DVORAK layouts; use `e.code` (`KeyK`, `Space`) only for positional WASD game controls.
- **IME Composition (`e.isComposing`)**: Always return early if `e.isComposing || e.keyCode === 229` so pressing `Enter` or `Escape` to confirm/cancel an IME candidate doesn't submit a form or close a modal.
- **Editable Target Guard**: Check `target instanceof HTMLElement && (target.isContentEditable || /^(INPUT|TEXTAREA|SELECT)$/.test(target.tagName))` unless the shortcut explicitly opts in (like `Mod+K` or `Escape`).

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Global listener registered in `useEffect` (passive effect phase) |
| **Batching Semantics** | `keydown` fires as a discrete user-input task; React 19 flushes/batches `setState` synchronously |
| **StrictMode Behavior** | Double-mount attaches and cleans up exact `keydown` listener with zero duplicate triggers |
| **React Compiler Impact** | `useEffectEvent` (19.2+) keeps handler fresh without invalidating `useEffect` deps |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useHotkey.ts`)

```ts
// shared/dom-hooks/useHotkey.ts
import { useEffect, useEffectEvent } from 'react';

export interface HotkeyOptions {
  mod?: boolean;       // Cmd on macOS, Ctrl on Windows/Linux
  shift?: boolean;
  alt?: boolean;
  allowInInputs?: boolean;
  enabled?: boolean;
}

function isEditableTarget(target: EventTarget | null): boolean {
  if (!(target instanceof HTMLElement)) return false;
  return (
    target.isContentEditable ||
    target.tagName === 'INPUT' ||
    target.tagName === 'TEXTAREA' ||
    target.tagName === 'SELECT'
  );
}

export function useHotkey(
  key: string,
  handler: (e: KeyboardEvent) => void,
  options: HotkeyOptions = {},
): void {
  const { mod = false, shift = false, alt = false, allowInInputs = false, enabled = true } = options;
  const onTrigger = useEffectEvent(handler);

  useEffect(() => {
    if (!enabled || typeof window === 'undefined') return;
    const normalizedKey = key.toLowerCase();

    const onKeyDown = (e: KeyboardEvent) => {
      if (e.isComposing || e.repeat) return;
      if (!allowInInputs && isEditableTarget(e.target)) return;

      const modPressed = e.metaKey || e.ctrlKey;
      if (mod !== modPressed) return;
      if (shift !== e.shiftKey) return;
      if (alt !== e.altKey) return;
      if (e.key.toLowerCase() !== normalizedKey) return;

      e.preventDefault();
      onTrigger(e);
    };

    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, [key, mod, shift, alt, allowInInputs, enabled]);
}
```
Output:
```text
Pressing Cmd+K (macOS) or Ctrl+K (Windows) -> e.preventDefault() + onTrigger(e)
Pressing "k" inside <input> when allowInInputs: false -> ignored cleanly
Pressing Escape during IME composition (isComposing: true) -> ignored cleanly
```

### Example 2: Production / Real-World Integration (`model/` + Pure `ui/` Trigger)

```tsx
// features/command-palette/ui/SearchTriggerButton.tsx — Pure UI (props in, events out)
interface SearchTriggerButtonProps {
  shortcutHint: string;
  onOpen: () => void;
}

export function SearchTriggerButton({ shortcutHint, onOpen }: SearchTriggerButtonProps) {
  return (
    <button
      type="button"
      onClick={onOpen}
      aria-keyshortcuts={shortcutHint}
      className="flex items-center gap-2 rounded border px-3 py-1.5 text-sm text-slate-600"
    >
      <span>Search docs...</span>
      <kbd className="rounded bg-slate-100 px-1.5 py-0.5 text-xs font-mono">{shortcutHint}</kbd>
    </button>
  );
}
```

```tsx
// features/command-palette/model/CommandPaletteContainer.tsx
import { useState } from 'react';
import { useHotkey } from '../../../shared/dom-hooks/useHotkey';
import { SearchTriggerButton } from '../ui/SearchTriggerButton';

export function CommandPaletteContainer({ isMac }: { isMac: boolean }) {
  const [isOpen, setIsOpen] = useState(false);

  useHotkey('k', () => setIsOpen((prev) => !prev), { mod: true, allowInInputs: true });
  useHotkey('Escape', () => setIsOpen(false), { enabled: isOpen, allowInInputs: true });

  return (
    <>
      <SearchTriggerButton
        shortcutHint={isMac ? 'Meta+K' : 'Control+K'}
        onOpen={() => setIsOpen(true)}
      />
      {isOpen && <div role="dialog" aria-label="Command palette">Palette open</div>}
    </>
  );
}
```
Output:
```html
<button type="button" aria-keyshortcuts="Control+K">
  <span>Search docs...</span>
  <kbd>Control+K</kbd>
</button>
```

### Example 3: Edge Case / Complex Scenario (Scoped Hotkeys on a Specific Container Ref)

Instead of binding every shortcut to `window`, bind local list navigation (`j`/`k`) to a container `ref` so multiple panels on screen never collide:

```ts
// shared/dom-hooks/useScopedHotkey.ts
import { useEffect, useEffectEvent, type RefObject } from 'react';

export function useScopedHotkey(
  targetRef: RefObject<HTMLElement | null>,
  key: string,
  handler: (e: KeyboardEvent) => void,
) {
  const onTrigger = useEffectEvent(handler);

  useEffect(() => {
    const el = targetRef.current;
    if (!el) return;
    const onKeyDown = (e: KeyboardEvent) => {
      if (e.isComposing || e.key.toLowerCase() !== key.toLowerCase()) return;
      e.preventDefault();
      onTrigger(e);
    };
    el.addEventListener('keydown', onKeyDown);
    return () => el.removeEventListener('keydown', onKeyDown);
  }, [targetRef, key]);
}
```
Output:
```text
Focus inside panel A -> 'j' advances panel A selection; panel B ignores it.
```

### Example 4: Failure Mode / Pitfall & Remediation

Forgetting `e.isComposing` or `isEditableTarget` breaks international text input and form fields:

```tsx
// BAD: Fires '/' search shortcut while user is typing a URL in an <input>
useEffect(() => {
  const onKey = (e: KeyboardEvent) => {
    if (e.key === '/') focusSearch();
  };
  window.addEventListener('keydown', onKey);
  return () => window.removeEventListener('keydown', onKey);
}, []);

// GOOD: Use useHotkey with automatic editable-target and IME composition guards
useHotkey('/', focusSearch);
```
Output:
```text
BAD: Typing "https://..." in comment box jumps focus to search bar!
GOOD: Typing inside <input> is uninterrupted; pressing '/' outside inputs focuses search.
```

### Example 5: Idiomatic Modern React 19 Pattern (`useEffectEvent` Prevents Listener Churn)

Before React 19.2, passing `() => saveItem(draft)` to `useHotkey` either re-subscribed `window.addEventListener` on every keystroke in `draft`, or captured a stale `draft` if omitted from deps. With `useEffectEvent`, `window.addEventListener` runs **once** on mount while always reading the latest `draft`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Triggering single-letter shortcuts inside `<input>`/`<textarea>` | Missing `isEditableTarget(e.target)` check | Guard editable elements unless `allowInInputs: true` |
| Ignoring `e.isComposing` | IME confirmation keys (`Enter`/`Escape`) trigger app shortcuts | Always `if (e.isComposing) return;` |
| Checking `e.ctrlKey` only without `e.metaKey` | Breaks `⌘` shortcuts on macOS | Support `mod` (`e.metaKey \|\| e.ctrlKey`) |
| Overriding browser-reserved shortcuts (`Mod+T`, `Mod+W`, `Mod+R`) | Prevents users from opening/closing tabs or reloading | Stick to app-safe combos (`Mod+K`, `Mod+S`, `/`, `?`, `Escape`) |
| Attaching `window` keydown listeners inside `ui/` primitives | Couples `ui/` components to global `window` state | Put `useHotkey` in `model/`; pass `shortcutHint` + `onOpen` to `ui/` |
| Hardcoding `⌘K` string during SSR without client detection | Causes hydration mismatch if server guesses OS | Pass OS hint from request headers or render neutral/client-updated hint |

---

## 5. React Internals: Beneath the Abstraction

Native `window.addEventListener('keydown', ...)` runs at the `window` capture/bubble phase outside React's root synthetic event container. If a React `onKeyDown` handler inside a child component calls `e.stopPropagation()`, it stops propagation between React fibers *and* native DOM ancestors above the root—unless `window` listener uses `{ capture: true }`. React 19.2's `useEffectEvent` stores the latest closure in a mutable ref-like slot updated during commit, so the native listener reference never changes.

---

## 6. Performance, Bundling & React Compiler

- **Single listener per shortcut (or shared registry)**: For apps with 30+ shortcuts, a single `window` listener in a `HotkeyRegistry` (`shared/dom-hooks/`) dispatches in O(1) map lookup instead of 30 separate `keydown` listeners.
- **Zero bundle cost**: `useHotkey` is ~40 lines of TypeScript with zero third-party dependencies.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.1.4 Character Key Shortcuts**: Single-character shortcuts (like `/` or `j`) MUST be remappable, disableable, or only active when a component has focus so speech-recognition users (e.g., Dragon NaturallySpeaking) don't trigger accidental actions while dictating.
- **`aria-keyshortcuts`**: Declare `aria-keyshortcuts="Control+K"` (or `"Meta+K"`) on the corresponding `<button>` so screen readers announce the shortcut.

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library)

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { SearchTriggerButton } from './SearchTriggerButton';

describe('SearchTriggerButton', () => {
  it('renders shortcut hint and aria-keyshortcuts', () => {
    render(<SearchTriggerButton shortcutHint="Control+K" onOpen={vi.fn()} />);
    const btn = screen.getByRole('button', { name: /search docs/i });
    expect(btn).toHaveAttribute('aria-keyshortcuts', 'Control+K');
  });
});
```

### Hook Test in Vitest (`useHotkey`)

```ts
import { renderHook } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { useHotkey } from './useHotkey';

describe('useHotkey', () => {
  it('triggers on Ctrl+K and ignores events inside input', () => {
    const spy = vi.fn();
    renderHook(() => useHotkey('k', spy, { mod: true }));

    window.dispatchEvent(new KeyboardEvent('keydown', { key: 'k', ctrlKey: true }));
    expect(spy).toHaveBeenCalledOnce();

    const input = document.createElement('input');
    document.body.appendChild(input);
    input.dispatchEvent(new KeyboardEvent('keydown', { key: 'k', ctrlKey: true, bubbles: true }));
    expect(spy).toHaveBeenCalledOnce(); // Still 1 because allowInInputs is false
    input.remove();
  });
});
```

### Playwright Chromium Verification

In Playwright, test `await page.keyboard.press('Control+k')` (or `Meta+k` on macOS), assert the `role="dialog"` command palette opens, then press `Escape` and assert it closes. Also focus an `<input>` and press `/` to verify the shortcut does not fire while typing.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useRef` handler pattern to avoid `window.addEventListener` churn | Required boilerplate `handlerRef.current = handler` |
| **React 18** | Automatic batching inside native `window` `keydown` listeners | Multiple `setState` calls in a hotkey handler batch cleanly |
| **React 19 (19.3)** | `useEffectEvent` (19.2+) natively solves stale closures in `window` listeners | Replace manual `handlerRef` boilerplate with `useEffectEvent(handler)` |

---

## 10. Security & Hardening

- **Never trigger destructive actions without confirmation**: Global hotkeys should open a confirm dialog or undoable toast—never permanently delete records on a single keystroke.
- **Cross-origin iframes**: `window` `keydown` listeners only receive events when your frame has focus, preventing keylogging across origins.

---

## 11. Real-World Case Study

An issue-tracker app added Vim-style shortcuts (`j`/`k` to navigate, `c` to create, `Cmd+K` for command palette) using `useHotkey` in `model/` view-models. Adding `isComposing` and `isEditableTarget` guards eliminated bug reports from CJK-IME users and comment authors, while `aria-keyshortcuts` made every shortcut discoverable to screen readers.

---

## 12. Interview Q&A

<details>
<summary>1. Why must global hotkey handlers check <code>e.isComposing</code>?</summary>
When typing in Chinese, Japanese, or Korean via an Input Method Editor (IME), keys like <code>Enter</code> and <code>Escape</code> confirm or cancel character composition. Ignoring <code>e.isComposing</code> prevents shortcuts from hijacking IME input.
</details>

<details>
<summary>2. How does <code>useEffectEvent</code> improve <code>useHotkey</code> in React 19.2+?</summary>
It lets the <code>keydown</code> listener call the latest <code>handler</code> closure without adding <code>handler</code> to the <code>useEffect</code> dependency array, avoiding listener teardown/re-attach on every render.
</details>

<details>
<summary>3. When should you use <code>e.key</code> vs <code>e.code</code>?</summary>
Use <code>e.key</code> for character/command shortcuts (like <code>k</code> or <code>/</code>) so they follow the user's keyboard layout. Use <code>e.code</code> (like <code>KeyW</code>) only for physical-position controls such as games.
</details>

<details>
<summary>4. Why check <code>e.repeat</code> in hotkey hooks?</summary>
Holding a key down fires continuous <code>keydown</code> events with <code>e.repeat === true</code>. Ignoring repeats prevents toggling a modal open and closed 20 times a second.
</details>

<details>
<summary>5. What is WCAG 2.1.4 (Character Key Shortcuts)?</summary>
Single-character shortcuts must be turn-offable, remappable, or only active when the target component has focus, so voice-dictation users aren't disrupted.
</details>

<details>
<summary>6. How do you handle macOS <code>Cmd</code> vs Windows/Linux <code>Ctrl</code> cleanly?</summary>
Normalize both behind a <code>mod</code> boolean (<code>e.metaKey || e.ctrlKey</code>) in <code>useHotkey</code>, and display <code>⌘</code> or <code>Ctrl</code> in <code>ui/</code> based on platform.
</details>

<details>
<summary>7. Why shouldn't a <code>ui/</code> button register a <code>window</code> <code>keydown</code> listener?</summary>
It violates layer boundaries, causes collisions if two instances mount, and makes <code>ui/</code> tests dependent on global <code>window</code> events. Register hotkeys in <code>model/</code>.
</details>

<details>
<summary>8. How do you test <code>useHotkey</code> with editable elements in Vitest?</summary>
Create an <code>&lt;input&gt;</code>, append it to <code>document.body</code>, dispatch a bubbling <code>KeyboardEvent('keydown', { bubbles: true })</code> on the input, and assert the handler was not called.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add a <code>disabled</code> / <code>enabled</code> Toggle to <code>useHotkey</code></summary>

Ensure a modal's `Escape` hotkey only listens when `isModalOpen` is `true` so it doesn't interfere with underlying views.

```ts
useHotkey('Escape', onClose, { enabled: isModalOpen, allowInInputs: true });
```
</details>

<details>
<summary>Exercise 2 (Easy): Render Accessible Shortcut Badges in <code>ui/</code></summary>

Create a pure `ui/` `<ShortcutKbd keys={['Ctrl', 'K']} />` component that renders `<kbd>` elements with `aria-hidden="true"` inside a button that carries `aria-keyshortcuts`.

```tsx
export function ShortcutKbd({ keys }: { keys: readonly string[] }) {
  return (
    <span aria-hidden="true" className="inline-flex gap-1">
      {keys.map((k) => (
        <kbd key={k} className="rounded border px-1 text-xs font-mono">
          {k}
        </kbd>
      ))}
    </span>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement a Sequence Hotkey (<code>g</code> then <code>i</code>)</summary>

Build a `useKeySequence(['g', 'i'], onGoToInbox, timeoutMs = 800)` hook that resets the buffer if the timeout expires or an unrelated key is pressed.

```ts
export function useKeySequence(seq: readonly string[], onMatch: () => void, timeoutMs = 800) {
  const indexRef = useRef(0);
  const timerRef = useRef<number | null>(null);
  const trigger = useEffectEvent(onMatch);

  useEffect(() => {
    const onKeyDown = (e: KeyboardEvent) => {
      if (e.isComposing || e.metaKey || e.ctrlKey) return;
      if (e.key.toLowerCase() === seq[indexRef.current]?.toLowerCase()) {
        indexRef.current += 1;
        if (timerRef.current) window.clearTimeout(timerRef.current);
        if (indexRef.current === seq.length) {
          indexRef.current = 0;
          trigger();
        } else {
          timerRef.current = window.setTimeout(() => { indexRef.current = 0; }, timeoutMs);
        }
      } else {
        indexRef.current = 0;
      }
    };
    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, [seq, timeoutMs]);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Test IME Composition Guard in Vitest</summary>

Write a Vitest test dispatching `{ key: 'Enter', isComposing: true }` and asserting `useHotkey` ignores it.

```ts
it('ignores keydown during IME composition', () => {
  const spy = vi.fn();
  renderHook(() => useHotkey('Enter', spy));
  window.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', isComposing: true }));
  expect(spy).not.toHaveBeenCalled();
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Centralized Hotkey Registry Context</summary>

Design a `HotkeyRegistry` in `model/` that detects duplicate shortcut registrations in development and powers a "Keyboard Shortcuts Help" (`?`) modal listing all active shortcuts.

```ts
export interface HotkeyEntry {
  combo: string;
  description: string;
}
// Store Map<string, HotkeyEntry> in a model/ context; warn in dev if combo already exists.
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Command Palette Shortcut E2E</summary>

Write a Playwright test that opens the command palette with `Control+k`, verifies focus moves into the palette search input, and closes it with `Escape`.

```ts
test('opens and closes command palette via keyboard', async ({ page }) => {
  await page.goto('/docs');
  await page.keyboard.press('Control+k');
  await expect(page.getByRole('dialog', { name: /command palette/i })).toBeVisible();
  await page.keyboard.press('Escape');
  await expect(page.getByRole('dialog', { name: /command palette/i })).toBeHidden();
});
```
</details>

---

**Navigation:** [← Previous: Pointer Events and Gesture Hooks](./18-pointer-events-and-gesture-hooks.md) | [Module Index](./README.md) | [Next: Focus Management and `inert` →](./20-focus-management-and-inert.md)
