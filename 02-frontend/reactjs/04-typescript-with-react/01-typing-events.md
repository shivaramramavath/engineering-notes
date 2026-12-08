# Typing Events

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Event type annotations are erased at compile time; React 19 delegates events at the root container via `SyntheticEvent` wrappers.

---

## 1. Concept Overview

React wraps browser events in `SyntheticEvent<T>` objects so event properties behave consistently across browsers. When you write an event handler **inline** in JSX, TypeScript infers the exact event type from the element and attribute name. When you **extract** a handler or define a callback prop, you annotate it explicitly.

In a layered architecture, `ui/` components act as **event translators**—converting low-level DOM events (`ChangeEvent<HTMLInputElement>`) into clean domain/UI callbacks (`(query: string) => void`) for `model/`:

```text
DOM <input onChange> ─▶ ui/SearchBox (ChangeEvent<HTMLInputElement>)
                              │ extracts e.target.value
                              ▼
                        onQueryChange(value: string) ─▶ model/useSearchViewModel
```

---

## 2. Key Mechanics & Architecture

### Synthetic Event Types vs Handler Aliases

| Event Attribute | Event Object Type | Handler Prop / Function Alias |
| :--- | :--- | :--- |
| `onChange` (`<input>`) | `ChangeEvent<HTMLInputElement>` | `ChangeEventHandler<HTMLInputElement>` |
| `onChange` (`<select>`) | `ChangeEvent<HTMLSelectElement>` | `ChangeEventHandler<HTMLSelectElement>` |
| `onClick` (`<button>`) | `MouseEvent<HTMLButtonElement>` | `MouseEventHandler<HTMLButtonElement>` |
| `onSubmit` (`<form>`) | `FormEvent<HTMLFormElement>` | `FormEventHandler<HTMLFormElement>` |
| `onKeyDown` | `KeyboardEvent<HTMLInputElement>` | `KeyboardEventHandler<HTMLInputElement>` |
| `onFocus` / `onBlur` | `FocusEvent<HTMLInputElement>` | `FocusEventHandler<HTMLInputElement>` |

### `currentTarget` vs `target`

- **`e.currentTarget`**: The element the handler is **attached to**. Strictly typed as `T` (e.g., `HTMLButtonElement`).
- **`e.target`**: The element that **originated** the event (could be a child `<span>` inside a `<button>`). Typed as `EventTarget` on most events, so narrow with `instanceof` before reading element-specific properties.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Event handlers execute during commit-triggered user interaction (outside render) |
| **Batching Semantics** | All state updates inside React event handlers (and async promises within them) are automatically batched in React 19 |
| **StrictMode Behavior** | Event handlers are **not** double-invoked by StrictMode (only render/effect/updater functions are) |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes inline and extracted event callbacks when dependencies are stable |

---

## 3. Real-World Code Examples

### 3.1 Basic: Inline Inference vs Extracted Handlers

```tsx
import type { ChangeEvent, ChangeEventHandler, KeyboardEvent } from "react";

export function QuickFilter({ onApply }: { onApply: (text: string) => void }) {
  // Extracted with explicit event parameter
  const handleKeyDown = (e: KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Enter") {
      onApply(e.currentTarget.value);
    }
  };

  // Extracted with Handler type alias (parameter `e` is inferred)
  const handleChange: ChangeEventHandler<HTMLInputElement> = (e) => {
    if (e.target.value === "") onApply("");
  };

  return (
    <input
      type="search"
      onChange={handleChange}
      onKeyDown={handleKeyDown}
      // Inline handler: `e` is inferred as FocusEvent<HTMLInputElement>
      onBlur={(e) => onApply(e.currentTarget.value)}
    />
  );
}
```

### 3.2 Realistic (Layered): `domain/` -> `api/` -> `model/` -> `ui/`

Here `ui/SearchToolbar.tsx` converts `ChangeEvent<HTMLInputElement>` and `FormEvent<HTMLFormElement>` into pure value callbacks for `model/`:

```ts
// domain/catalog.ts
export interface CatalogItem {
  id: string;
  name: string;
}
```

```ts
// api/catalogApi.ts
import type { CatalogItem } from "../domain/catalog";

export interface CatalogApiClient {
  search(query: string): Promise<CatalogItem[]>;
}

export const fakeCatalogApi: CatalogApiClient = {
  async search(query) {
    const items: CatalogItem[] = [
      { id: "1", name: "Mechanical Keyboard" },
      { id: "2", name: "USB-C Hub" },
    ];
    return items.filter((i) => i.name.toLowerCase().includes(query.toLowerCase()));
  },
};
```

```ts
// model/useCatalogSearchViewModel.ts
import { useState } from "react";
import type { CatalogApiClient } from "../api/catalogApi";
import type { CatalogItem } from "../domain/catalog";

export type CatalogSearchViewModel = {
  query: string;
  results: CatalogItem[];
  onQueryChange: (nextQuery: string) => void;
  onSubmitSearch: () => Promise<void>;
};

export function useCatalogSearchViewModel(
  api: CatalogApiClient
): CatalogSearchViewModel {
  const [query, setQuery] = useState("");
  const [results, setResults] = useState<CatalogItem[]>([]);

  return {
    query,
    results,
    onQueryChange: setQuery,
    onSubmitSearch: async () => {
      const data = await api.search(query);
      setResults(data);
    },
  };
}
```

```tsx
// ui/SearchToolbar.tsx (Props in, value callbacks out — zero DOM event leakage)
import type { FormEvent } from "react";

export type SearchToolbarProps = {
  query: string;
  onQueryChange: (nextQuery: string) => void;
  onSubmitSearch: () => void;
};

export function SearchToolbar({
  query,
  onQueryChange,
  onSubmitSearch,
}: SearchToolbarProps) {
  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    onSubmitSearch();
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="search"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        aria-label="Search catalog"
      />
      <button type="submit">Search</button>
    </form>
  );
}
```

### 3.3 Edge Case: Event Delegation & `target` Narrowing

```tsx
import type { MouseEvent } from "react";

export function ActionList({ onSelectId }: { onSelectId: (id: string) => void }) {
  function handleClick(e: MouseEvent<HTMLUListElement>) {
    // e.target may be a child element inside <ul>; narrow before reading dataset
    if (e.target instanceof HTMLElement) {
      const btn = e.target.closest("button[data-item-id]");
      if (btn instanceof HTMLButtonElement && btn.dataset.itemId) {
        onSelectId(btn.dataset.itemId);
      }
    }
  }

  return (
    <ul onClick={handleClick}>
      <li>
        <button type="button" data-item-id="item-1">Select Item 1</button>
      </li>
    </ul>
  );
}
```

### 3.4 Failure Mode & Fix: `FormData.get()` and DOM vs React Event Clash

```tsx
import { useEffect, type FormEvent } from "react";

// ❌ BAD: Treating FormData.get() as string without narrowing (can be File | null)
// const email = formData.get("email").trim();

// ✅ GOOD: Narrow FormDataEntryValue and separate React vs DOM KeyboardEvent
export function InviteForm({ onInvite }: { onInvite: (email: string) => void }) {
  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    const rawEmail = formData.get("email");
    if (typeof rawEmail === "string" && rawEmail.trim() !== "") {
      onInvite(rawEmail.trim());
    }
  }

  useEffect(() => {
    // Global window listener uses DOM KeyboardEvent (NOT React.KeyboardEvent)
    const onGlobalKey = (e: globalThis.KeyboardEvent) => {
      if (e.key === "Escape") console.debug("Escape pressed");
    };
    window.addEventListener("keydown", onGlobalKey);
    return () => window.removeEventListener("keydown", onGlobalKey);
  }, []);

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" required />
      <button type="submit">Invite</button>
    </form>
  );
}
```

### 3.5 Modern React 19: Typed `<form action>` Handler

React 19 natively types `<form action={fn}>` with `(formData: FormData) => void | Promise<void>`:

```tsx
export function QuickNoteForm({ onSave }: { onSave: (note: string) => Promise<void> }) {
  async function submitNote(formData: FormData) {
    const note = formData.get("note");
    if (typeof note === "string" && note.trim()) {
      await onSave(note.trim());
    }
  }

  return (
    <form action={submitNote}>
      <input name="note" aria-label="Note" />
      <button type="submit">Save</button>
    </form>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Typing `e: any` on extracted handlers | Disables target/key checks and hides bugs | Use `ChangeEvent<HTMLInputElement>`, `MouseEvent<HTMLButtonElement>`, etc. |
| Exposing `ChangeEvent` in `ui/` callback props | Leaks DOM implementation details into `model/` | Translate in `ui/` and pass `(value: string) => void` |
| Reading `e.target.disabled` on `MouseEvent` | `e.target` is `EventTarget`, not `HTMLButtonElement` | Use `e.currentTarget.disabled` or narrow `e.target instanceof HTMLButtonElement` |
| Mixing `React.KeyboardEvent` with `window.addEventListener` | DOM listeners emit native `KeyboardEvent`, not `SyntheticEvent` | Import React types explicitly or use `globalThis.KeyboardEvent` |
| Assuming `FormData.get()` returns `string` | Returns `FormDataEntryValue \| null` (`string \| File \| null`) | Check `typeof val === "string"` before calling string methods |
| Annotating inline handlers redundantly | Adds noise when TypeScript already infers `e` from JSX | Let inline handlers infer `e`; annotate only extracted handlers |

---

## 5. React Internals: Beneath the Abstraction

- **Root Event Delegation**: React 19 attaches listeners at the root DOM container (`createRoot`), not on individual DOM nodes. When a native event bubbles to the root, React constructs or reuses a `SyntheticEvent` wrapper (`nativeEvent` holds the underlying browser event).
- **TypeScript Lookup**: In `@types/react`, `DOMAttributes<T>` maps `onChange` to `ChangeEventHandler<T>` and `onClick` to `MouseEventHandler<T>`, where `T` is bound to the intrinsic element's DOM interface (`HTMLInputElement`, `HTMLButtonElement`).
- **No Event Pooling**: Since React 17+, `SyntheticEvent` objects are not pooled, so reading `e.currentTarget` asynchronously after `await` is safe (though extracting needed values synchronously before `await` remains best practice).

---

## 6. Performance, Bundling & React Compiler

- **Zero Type Overhead**: Event type imports (`import type { ChangeEvent } from "react"`) emit zero JavaScript in Vite 8.4.
- **Event Delegation**: Attaching a single `onClick` handler on a parent `<ul>` with `e.target` narrowing avoids allocating hundreds of closure functions in large lists.
- **React Compiler 1.0**: Inline handlers like `onChange={(e) => onQueryChange(e.target.value)}` are automatically memoized by React Compiler when `onQueryChange` is stable.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard Parity**: Never attach `onClick` to a `<div>` or `<span>`. Use `<button type="button">` or `<a href>` so `Enter` and `Space` key events fire natively and `MouseEvent<HTMLButtonElement>` stays accurate.
- **Keyboard Shortcuts**: Type `KeyboardEvent<HTMLElement>` handlers to handle `Enter`, `Escape`, and arrow keys (`e.key`) for roving tabindex menus and dialogs (WCAG 2.2 Keyboard Accessible).
- **Form Labels**: Associate `<label htmlFor={id}>` or `aria-label` with every typed `<input>` so screen readers announce controls clearly.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { SearchToolbar } from "./SearchToolbar";

describe("SearchToolbar", () => {
  it("passes typed query values and submits without leaking DOM events", async () => {
    const onQueryChange = vi.fn();
    const onSubmitSearch = vi.fn();
    render(
      <SearchToolbar
        query=""
        onQueryChange={onQueryChange}
        onSubmitSearch={onSubmitSearch}
      />
    );

    await userEvent.type(screen.getByRole("searchbox"), "key");
    expect(onQueryChange).toHaveBeenCalledWith("k");

    await userEvent.click(screen.getByRole("button", { name: "Search" }));
    expect(onSubmitSearch).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Removed event pooling; moved root delegation from `document` to root container | `e.persist()` no longer needed |
| **React 18** | Automatic batching extended to async callbacks inside event handlers | Multiple `setState` calls after `await` in `onClick` batch into one render |
| **React 19** | `<form action={fn}>` and `button formAction` natively typed for `FormData` | Prefer `action={(formData: FormData) => ...}` over `onSubmit` + `preventDefault` for form mutations |

---

## 10. Security & Hardening

- **Narrow `FormDataEntryValue` before processing**: A malicious client can submit a `File` where a `string` is expected; always check `typeof entry === "string"` and validate with Zod in `domain/`/`api/`.
- **Prevent Double-Submit**: Combine `isPending` from `useActionState` or `model/` loading state with `disabled={isPending}` on submit `<button>`s.
- **Sanitize `e.target.closest()` lookups**: Verify `instanceof HTMLElement` and validate `dataset` IDs before passing them to `api/` calls.

---

## 11. Real-World Case Study

In an enterprise order-entry table, every row previously passed `onRowClick={(e: React.MouseEvent) => ...}` into a shared `ui/OrderRow` component, coupling `model/` tests to synthetic `MouseEvent` mocks. Refactoring:
1. `ui/OrderRow.tsx` handles `onClick` and `onKeyDown` internally and invokes `onSelectOrder(orderId: string)`.
2. `model/useOrderTableViewModel.ts` exposes `onSelectOrder: (id: string) => void` with zero React event imports.
3. Unit tests for `useOrderTableViewModel` call `result.current.onSelectOrder("ord-42")` directly without constructing fake DOM events.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between e.target and e.currentTarget in React TypeScript events?</summary>

`e.currentTarget` is the element the event handler is attached to and is strictly typed as the generic parameter `T` (e.g., `HTMLButtonElement`). `e.target` is the element that triggered the event (which could be a nested child) and is typed as `EventTarget` on most events, requiring an `instanceof` check before accessing element properties.
</details>

<details>
<summary>2. When should you use ChangeEvent&lt;HTMLInputElement&gt; vs ChangeEventHandler&lt;HTMLInputElement&gt;?</summary>

`ChangeEvent<HTMLInputElement>` types the event parameter in a function declaration (`function handleChange(e: ChangeEvent<HTMLInputElement>)`). `ChangeEventHandler<HTMLInputElement>` types the entire function expression or component prop (`onChange: ChangeEventHandler<HTMLInputElement>`), allowing `e` to be inferred.
</details>

<details>
<summary>3. Why should presentational ui/ components usually accept value callbacks instead of raw event props?</summary>

Passing `(value: string) => void` decouples `model/` view-models and tests from DOM event objects. Reserve raw event props (`onChange?: ChangeEventHandler<HTMLInputElement>`) only for low-level `shared/ui` wrappers that mirror native HTML elements via `ComponentProps<"input">`.
</details>

<details>
<summary>4. Why does window.addEventListener("keydown", handler) fail if handler uses React.KeyboardEvent?</summary>

`window.addEventListener` dispatches native DOM `KeyboardEvent` objects, whereas `React.KeyboardEvent` is a `SyntheticEvent` wrapper with extra React-specific properties (`nativeEvent`, `isDefaultPrevented`). Use the global DOM `KeyboardEvent` type for `addEventListener`.
</details>

<details>
<summary>5. How do you safely type FormData.get("email") in TypeScript?</summary>

`FormData.get()` returns `FormDataEntryValue | null` (`string | File | null`). Narrow it with `if (typeof value === "string")` before calling string methods or passing it to a `domain/` validator.
</details>

<details>
<summary>6. How do you find the exact event type for an unfamiliar JSX event like onPointerMove?</summary>

Write an inline arrow function `onPointerMove={(e) => {}}` in your editor and hover over `e`. TypeScript displays the exact contextual type (e.g., `React.PointerEvent<HTMLDivElement>`), which you can copy to an extracted handler.
</details>

<details>
<summary>7. How does React 19 type &lt;form action={...}&gt;?</summary>

React 19 types the `action` prop on `<form>` as `string | ((formData: FormData) => void | Promise<void>)`, eliminating the need to type `FormEvent<HTMLFormElement>` and call `e.preventDefault()` for standard form actions.
</details>

<details>
<summary>8. Are React event handlers double-invoked in StrictMode?</summary>

No. StrictMode double-invokes render functions, state updater callbacks, and effects in development to detect impurities, but it does not double-invoke user-triggered event handlers.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Extracted Select Change Handler</summary>

Create a `SortSelect` component with an extracted `ChangeEventHandler<HTMLSelectElement>` that calls `onSortChange(sortBy: "asc" | "desc")`.

```tsx
import type { ChangeEventHandler } from "react";

type SortOrder = "asc" | "desc";

export function SortSelect({
  value,
  onSortChange,
}: {
  value: SortOrder;
  onSortChange: (order: SortOrder) => void;
}) {
  const handleChange: ChangeEventHandler<HTMLSelectElement> = (e) => {
    const next = e.target.value;
    if (next === "asc" || next === "desc") {
      onSortChange(next);
    }
  };

  return (
    <select aria-label="Sort order" value={value} onChange={handleChange}>
      <option value="asc">Ascending</option>
      <option value="desc">Descending</option>
    </select>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Keyboard Escape Handler</summary>

Write a `FilterInput` component that clears the input when `Escape` is pressed using `KeyboardEvent<HTMLInputElement>`.

```tsx
import type { KeyboardEvent } from "react";

export function FilterInput({
  value,
  onChange,
}: {
  value: string;
  onChange: (next: string) => void;
}) {
  function handleKeyDown(e: KeyboardEvent<HTMLInputElement>) {
    if (e.key === "Escape") {
      onChange("");
    }
  }

  return (
    <input
      value={value}
      onChange={(e) => onChange(e.target.value)}
      onKeyDown={handleKeyDown}
      aria-label="Filter"
    />
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Event Delegation with Narrowing</summary>

Build a `TagBar` that attaches a single `onClick` handler to a `<div>` and extracts `data-tag` safely using `instanceof`.

```tsx
import type { MouseEvent } from "react";

export function TagBar({
  tags,
  onRemove,
}: {
  tags: string[];
  onRemove: (tag: string) => void;
}) {
  function handleClick(e: MouseEvent<HTMLDivElement>) {
    if (e.target instanceof HTMLButtonElement && e.target.dataset.tag) {
      onRemove(e.target.dataset.tag);
    }
  }

  return (
    <div onClick={handleClick}>
      {tags.map((tag) => (
        <button key={tag} type="button" data-tag={tag}>
          {tag} ×
        </button>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Multi-Input FormData Extractor</summary>

Implement a `LoginForm` using React 19 `<form action={...}>` that safely narrows both `email` and `password` from `FormData`.

```tsx
export function LoginForm({
  onLogin,
}: {
  onLogin: (creds: { email: string; password: string }) => void;
}) {
  function handleAction(formData: FormData) {
    const email = formData.get("email");
    const password = formData.get("password");
    if (typeof email === "string" && typeof password === "string") {
      onLogin({ email, password });
    }
  }

  return (
    <form action={handleAction}>
      <input name="email" type="email" required />
      <input name="password" type="password" required />
      <button type="submit">Sign In</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Window Resize & Escape Listener Hook</summary>

Write a `shared/dom-hooks/useEscapeKey.ts` hook using native DOM `KeyboardEvent` without colliding with `React.KeyboardEvent`.

```ts
import { useEffect } from "react";

export function useEscapeKey(onEscape: () => void) {
  useEffect(() => {
    const handleKeyDown = (e: globalThis.KeyboardEvent) => {
      if (e.key === "Escape") onEscape();
    };
    window.addEventListener("keydown", handleKeyDown);
    return () => window.removeEventListener("keydown", handleKeyDown);
  }, [onEscape]);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Layered Event Translation Test</summary>

Write a Vitest test for `TagBar` verifying that clicking a tag button invokes `onRemove` with the exact string tag.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { TagBar } from "./TagBar";

describe("TagBar", () => {
  it("delegates click and emits the tag name", async () => {
    const onRemove = vi.fn();
    render(<TagBar tags={["react", "ts"]} onRemove={onRemove} />);
    await userEvent.click(screen.getByRole("button", { name: "ts ×" }));
    expect(onRemove).toHaveBeenCalledWith("ts");
  });
});
```
</details>

---

**Navigation:** [← Previous: Typing Components and Props](./00-typing-components-and-props.md) | [Module Index](./README.md) | [Next: Typing Hooks →](./02-typing-hooks.md)
