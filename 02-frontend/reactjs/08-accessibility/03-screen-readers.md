# Screen Readers

- **Topic**: `08-accessibility`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, axe-core 4.14
- **Bundle / compiler notes**: Live regions and `sr-only` utilities have zero bundle overhead; React 19 `<Context value={...}>` simplifies app-wide announcement providers.

---

## 1. Concept Overview

A screen reader converts your application's **Accessibility Tree** into speech or refreshable braille. Rather than reading pixels, it reads **name, role, and state** in DOM order—for example: `"Save, button"`, `"Email, edit text, required, invalid entry"`, `"Primary, navigation landmark"`.

Screen reader users navigate in two primary modes:
- **Browse / Reading mode**: Arrow keys read sequentially; single-letter shortcuts jump by **headings** (`H`), **landmarks** (`D`), **links** (`K`), **buttons** (`B`), and **form fields** (`F`).
- **Focus / Forms mode**: Keystrokes pass directly to interactive inputs or ARIA widgets (`textbox`, `combobox`, `listbox`).

```text
Dynamic Update Flow:
State changes without focus moving (e.g., "Saved", "12 results")
   │
   ▼
Pre-mounted Live Region (<div role="status" aria-live="polite">)
   │
   ▼
Text updates ("" ──▶ "Profile saved") ──▶ Screen reader speaks politely when idle
```

In our layered architecture:
- **`ui/`** renders `sr-only` text, `role="status"` / `role="alert"` containers, and `aria-busy` attributes.
- **`model/`** triggers announcement messages (e.g., after a mutation succeeds) via an injected `Announcer` interface or callback.
- **`domain/`** formats human-readable status strings without touching DOM APIs.

---

## 2. Key Mechanics & Architecture

### Live Region Semantics

| Attribute / Role | Implicit Politeness | When to Use |
| :--- | :--- | :--- |
| **`role="status"`** | `aria-live="polite"` | Non-urgent confirmations (`"Saved"`, `"14 results found"`, cart updates) |
| **`role="alert"`** | `aria-live="assertive"` | Urgent errors that must interrupt immediately (session timeout, form submit failure) |
| **`aria-live="polite"`** | Polite | Generic live region when no semantic role fits |
| **`aria-atomic="true"`** | — | Re-reads the entire region instead of only the changed text node |

### Screen Reader & Browser Pairings

| Screen Reader | Platform | Primary Browser | Key Shortcuts |
| :--- | :--- | :--- | :--- |
| **NVDA** (Free) | Windows | Firefox, Chrome | `H` (headings), `D` (landmarks), `NVDA+F7` (elements list) |
| **JAWS** (Paid) | Windows | Chrome, Edge | `H`, `F` (forms), `Insert+F7` (links) |
| **VoiceOver** (Built-in) | macOS, iOS | Safari | `Cmd+F5` (toggle), `VO+U` (Rotor), swipe/double-tap (iOS) |
| **TalkBack** (Built-in) | Android | Chrome | Swipe right (next), double-tap (activate) |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Live region containers MUST exist in the DOM **before** their text content changes |
| **Batching Semantics** | React batches state updates; clearing and setting identical messages requires a tick (`setTimeout` / `requestAnimationFrame`) |
| **StrictMode Behavior** | Double-mount in dev must clean up announcement timers to avoid duplicate announcements |
| **React Compiler Impact** | `useCallback` is optional under React Compiler 1.0, but timer cleanup in `useEffect` remains essential |

---

## 3. Real-World Code Examples

### Example 1: Basic — Visually Hidden (`sr-only`) Context

Use `sr-only` (never `display: none` or `visibility: hidden`, which remove nodes from the Accessibility Tree) to give icon buttons or ambiguous links full context.

```css
/* src/styles/a11y.css (built into Tailwind CSS v4 as `sr-only`) */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

```tsx
// src/features/invoices/ui/InvoiceRowActionsView.tsx
export interface InvoiceRowActionsViewProps {
  invoiceNumber: string;
  onDelete: () => void;
}

export function InvoiceRowActionsView({ invoiceNumber, onDelete }: InvoiceRowActionsViewProps) {
  return (
    <button type="button" onClick={onDelete}>
      <span aria-hidden="true">🗑</span>
      <span className="sr-only">{`Delete invoice ${invoiceNumber}`}</span>
    </button>
  );
}
```
```text
Output:
- Screen reader announces: "Delete invoice 1042, button"
- Visual UI shows only the trash icon
```

### Example 2: Realistic — Live Result Count & Loading State

Always render the `role="status"` container before results update, and pair loading spinners with a text equivalent.

```tsx
// src/features/orders/ui/OrderResultsView.tsx
export interface OrderResultsViewProps {
  isLoading: boolean;
  resultCount: number;
  orders: readonly { id: string; summary: string }[];
}

export function OrderResultsView({ isLoading, resultCount, orders }: OrderResultsViewProps) {
  return (
    <section aria-busy={isLoading} aria-labelledby="orders-heading">
      <h2 id="orders-heading">Orders</h2>
      <p role="status" aria-live="polite">
        {isLoading ? 'Loading orders...' : `${resultCount} orders found`}
      </p>
      {!isLoading && (
        <ul>
          {orders.map((order) => (
            <li key={order.id}>{order.summary}</li>
          ))}
        </ul>
      )}
    </section>
  );
}
```
```text
Output:
- Status paragraph stays mounted across loading -> loaded transitions
- Screen reader announces "Loading orders..." then "12 orders found"
```

### Example 3: Edge Case — App-Wide React 19 Announcer (`<Context value={...}>`)

Repeating the exact same status string (e.g., clicking "Save" twice) will not trigger a DOM mutation unless you clear and re-apply the message. React 19 lets you render `<AnnouncerContext value={...}>` directly.

```tsx
// src/shared/ui/AnnouncerProvider.tsx
import { createContext, useContext, useEffect, useRef, useState, type ReactNode } from 'react';

const AnnouncerContext = createContext<(message: string) => void>(() => {});

export function AnnouncerProvider({ children }: { children: ReactNode }) {
  const [message, setMessage] = useState('');
  const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  function announce(text: string) {
    if (timerRef.current) clearTimeout(timerRef.current);
    setMessage('');
    timerRef.current = setTimeout(() => {
      setMessage(text);
    }, 50);
  }

  useEffect(() => {
    return () => {
      if (timerRef.current) clearTimeout(timerRef.current);
    };
  }, []);

  return (
    <AnnouncerContext value={announce}>
      {children}
      <div role="status" aria-live="polite" aria-atomic="true" className="sr-only">
        {message}
      </div>
    </AnnouncerContext>
  );
}

export function useAnnounce() {
  return useContext(AnnouncerContext);
}
```
```text
Output:
- Calling announce("Changes saved") twice in a row announces both times reliably
```

### Example 4: Failure Mode & Fix — Mounting Live Region Together with Its Message

```tsx
// ❌ BAD: Mounting the live region and its text simultaneously is often silent in NVDA/VoiceOver
{saved && <div role="status">Changes saved</div>}

// ✅ GOOD: Keep the live region mounted; toggle only its text content
export function SaveStatusView({ savedMessage }: { savedMessage: string }) {
  return (
    <div role="status" aria-live="polite">
      {savedMessage}
    </div>
  );
}
```
```text
Output:
- Browser registers the live region on initial mount, so subsequent text updates are reliably spoken
```

### Example 5: Modern React 19 — Accessible Rating & Machine-Readable Dates

Avoid raw Unicode stars (`"★★★★☆"`) which screen readers read literally as `"black star black star..."`. Hide decorative symbols with `aria-hidden="true"` and provide readable text.

```tsx
// src/features/reviews/ui/ReviewMetaView.tsx
export interface ReviewMetaViewProps {
  rating: number;
  isoDate: string;
  displayDate: string;
}

export function ReviewMetaView({ rating, isoDate, displayDate }: ReviewMetaViewProps) {
  return (
    <div className="flex items-center gap-2">
      <span aria-hidden="true">{'★'.repeat(rating) + '☆'.repeat(5 - rating)}</span>
      <span className="sr-only">{`${rating} out of 5 stars`}</span>
      <time dateTime={isoDate}>{displayDate}</time>
    </div>
  );
}
```
```text
Output:
- Screen reader announces: "4 out of 5 stars, December 9, 2026"
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `display: none` for screen-reader text** | Removes the element from both screen and Accessibility Tree. | Use `sr-only` CSS class. |
| **Mounting `<div role="status">{msg}</div>` conditionally** | Screen readers miss live regions inserted already containing text. | Mount container permanently; update `{msg}` inside it. |
| **Using `role="alert"` for routine confirmations** | Interrupts whatever the user is currently reading. | Reserve `role="alert"` for urgent errors; use `role="status"` (`polite`). |
| **Moving focus AND announcing the same message** | Screen reader reads the focused element AND the live region (double speech). | Pick one: move focus OR announce via live region. |
| **Auto-dismissing toasts in 2 seconds** | Disappears before slower screen readers finish announcing. | Keep important messages persistent or reviewable. |
| **Calling `fetch` or `useMutation` inside `AnnouncerProvider`** | Violates `shared/ui` boundary. | Keep `AnnouncerProvider` purely for DOM live regions; call `announce` from `model/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **DOM Mutation Observers in AT**: Screen readers hook into browser Accessibility APIs (UIA on Windows, NSAccessibility on macOS) that watch text mutations inside already-registered `aria-live` nodes.
2. **React 19 `<Context value={...}>`**: Replaces `<Context.Provider value={...}>` with cleaner syntax and identical subscription propagation.
3. **Timer Cleanup**: Clearing `timerRef.current` in `useEffect` cleanup prevents stale announcements if the provider unmounts under StrictMode or route teardown.

---

## 6. Performance, Bundling & React Compiler

- **Throttling Live Updates**: Never put a 60fps counter or keystroke-by-keystroke validation inside `aria-live`. Debounce or announce only on submit/completion.
- **React Compiler 1.0**: `AnnouncerProvider` and pure `ui/` status components compile with zero manual `useMemo` wrappers.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.2 SC 4.1.3 (Status Messages)**: Status updates that do not receive focus MUST be programmatically determinable via `role="status"` or `role="alert"`.
- **WCAG 2.2 SC 1.3.3 (Sensory Characteristics)**: Never write `"click the green button on the right"`—refer to controls by their accessible name (`"click Save"`).
- **Manual Spot-Checks**: Turn on VoiceOver (`Cmd+F5` + Caption Panel) or NVDA (+ Speech Viewer) and complete your core flow with the monitor dimmed.

---

## 8. Testing & Verification Patterns

Verify live region text in Vitest without needing audio output:

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { OrderResultsView } from './OrderResultsView';

describe('OrderResultsView live status', () => {
  it('updates pre-mounted status region from loading to result count', () => {
    const { rerender } = render(
      <OrderResultsView isLoading={true} resultCount={0} orders={[]} />,
    );
    const status = screen.getByRole('status');
    expect(status).toHaveTextContent('Loading orders...');

    rerender(
      <OrderResultsView
        isLoading={false}
        resultCount={1}
        orders={[{ id: '1', summary: 'Order #101' }]}
      />,
    );
    expect(status).toHaveTextContent('1 orders found');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `Context.Provider` required; live regions often broke on partial hydration. | Upgrade to React 18+ concurrent hydration. |
| **React 18** | Automatic batching kept `aria-busy` and status updates synchronized. | Render live regions unconditionally. |
| **React 19** | `<Context value={...}>` shorthand; `useActionState` simplifies pending/error status announcements. | Migrate `Context.Provider` to `<Context value={...}>`. |

---

## 10. Security & Hardening

- **Sensitive Data in Live Regions**: Avoid announcing full credit card numbers, passwords, or PII in `aria-live` regions—screen readers may speak them aloud or log them in speech history viewers.
- **Plain-Text Announcements**: Sanitize or strip HTML from server messages before placing them in `role="status"`.

---

## 11. Real-World Case Study

**Checkout Live Announcements**: A retail checkout flow displayed a toast `"Order #8421 confirmed"` by conditionally mounting `<div role="status">`, which NVDA ignored 70% of the time. Keeping a single `<AnnouncerProvider>` mounted at the app root and calling `announce('Order confirmed')` from the checkout `model/` hook made announcements 100% deterministic across NVDA, JAWS, and VoiceOver.

---

## 12. Interview Q&A

<details>
<summary>1. Why must a live region container exist in the DOM before its content changes?</summary>

Screen readers register observers on `aria-live` / `role="status"` nodes when they mount. If you mount the container and its text simultaneously, the screen reader often misses the initial text and stays silent.
</details>

<details>
<summary>2. What is the difference between role="status" and role="alert"?</summary>

`role="status"` has implicit `aria-live="polite"` and waits until the user is idle before speaking. `role="alert"` has implicit `aria-live="assertive"` and interrupts current speech immediately—reserve it for urgent errors.
</details>

<details>
<summary>3. Why does sr-only work when display: none fails for screen readers?</summary>

`display: none` and `visibility: hidden` remove elements from both visual rendering and the Accessibility Tree. `sr-only` shrinks the visual box to 1px and clips it while keeping it in the Accessibility Tree.
</details>

<details>
<summary>4. How do you announce identical consecutive messages in a live region?</summary>

Clear the message state to `""` and then set the new message inside a short `setTimeout` (e.g., 50ms) so the browser observes a genuine DOM text change.
</details>

<details>
<summary>5. What are the two navigation modes in desktop screen readers?</summary>

Browse/Reading mode (single-key navigation by headings, landmarks, links, form fields) and Focus/Forms mode (keys go directly into inputs and interactive ARIA widgets).
</details>

<details>
<summary>6. Why should you avoid moving focus AND triggering a live region for the same action?</summary>

Moving focus causes the screen reader to announce the newly focused element; firing a live region at the same time causes double or overlapping announcements.
</details>

<details>
<summary>7. How do you make decorative Unicode stars or emojis accessible?</summary>

Wrap the decorative glyphs in `<span aria-hidden="true">` and provide a human-readable `<span className="sr-only">4 out of 5 stars</span>` alternative.
</details>

<details>
<summary>8. What is aria-atomic="true" used for?</summary>

`aria-atomic="true"` instructs the screen reader to read the entire live region container whenever any part of it changes, rather than only the modified text node.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Visually Hidden Icon Button</summary>

**Specification**: Create an `ExportButtonView` with a decorative icon and `sr-only` label `"Export report as PDF"`.

```tsx
export function ExportButtonView({ onExport }: { onExport: () => void }) {
  return (
    <button type="button" onClick={onExport}>
      <span aria-hidden="true">⬇</span>
      <span className="sr-only">Export report as PDF</span>
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Pre-Mounted Polite Status Region</summary>

**Specification**: Render a permanent `role="status"` element that announces filter count changes.

```tsx
export function FilterStatusView({ count }: { count: number }) {
  return (
    <p role="status" aria-live="polite">
      {count === 1 ? '1 matching item' : `${count} matching items`}
    </p>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Accessible Loading Section with `aria-busy`</summary>

**Specification**: Pair `aria-busy` on a `<section>` with a polite loading/loaded status announcement.

```tsx
import { useId } from 'react';

export function MetricsSectionView({ isLoading, total }: { isLoading: boolean; total: number }) {
  const headingId = useId();
  return (
    <section aria-busy={isLoading} aria-labelledby={headingId}>
      <h2 id={headingId}>Monthly Metrics</h2>
      <p role="status" className="sr-only">
        {isLoading ? 'Loading metrics...' : `Metrics loaded: ${total} events`}
      </p>
      {!isLoading && <p>{total} events</p>}
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Progress Bar with Accessible Value</summary>

**Specification**: Use native `<progress>` with `<label htmlFor>` to announce upload completion percentage.

```tsx
import { useId } from 'react';

export function UploadProgressView({ percent }: { percent: number }) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>Upload progress: {percent}%</label>
      <progress id={id} value={percent} max={100}>{percent}%</progress>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Debounced Live Search Announcer</summary>

**Specification**: Announce search result counts only after `isFetching` settles, avoiding keystroke-by-keystroke spam.

```tsx
import { useEffect, useState } from 'react';

export function SearchAnnouncerView({ isFetching, count }: { isFetching: boolean; count: number }) {
  const [announcement, setAnnouncement] = useState('');

  useEffect(() => {
    if (!isFetching) {
      setAnnouncement(`${count} results available`);
    }
  }, [isFetching, count]);

  return (
    <div role="status" aria-live="polite" className="sr-only">
      {announcement}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): React 19 Announcer Context with Repeat Support</summary>

**Specification**: Build a `useAnnounce()` hook backed by `<AnnouncerContext value={...}>` that cleans up its timeout on unmount.

```tsx
import { createContext, useContext, useEffect, useRef, useState, type ReactNode } from 'react';

const AnnouncerCtx = createContext<(msg: string) => void>(() => {});

export function RootAnnouncer({ children }: { children: ReactNode }) {
  const [msg, setMsg] = useState('');
  const timer = useRef<ReturnType<typeof setTimeout> | null>(null);

  function announce(next: string) {
    if (timer.current) clearTimeout(timer.current);
    setMsg('');
    timer.current = setTimeout(() => setMsg(next), 50);
  }

  useEffect(() => () => { if (timer.current) clearTimeout(timer.current); }, []);

  return (
    <AnnouncerCtx value={announce}>
      {children}
      <div role="status" aria-live="polite" aria-atomic="true" className="sr-only">{msg}</div>
    </AnnouncerCtx>
  );
}

export const useAnnounce = () => useContext(AnnouncerCtx);
```
</details>

---

**Navigation:** [← Previous: Keyboard and Focus Management](./02-keyboard-and-focus-management.md) | [Module Index](./README.md) | [Next: Accessibility Checklist →](./04-accessibility-checklist.md)
