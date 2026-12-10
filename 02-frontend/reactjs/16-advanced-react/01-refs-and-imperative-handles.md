# Refs and Imperative Handles

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (`ref` as a regular prop, callback ref cleanups, Fragment Refs; `forwardRef` deprecated/legacy)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 enforces that `ref.current` is never read or written during render; `useImperativeHandle` deps are auto-tracked when Compiler is active.

---

## 1. Concept Overview

React is **declarative**: you describe UI as a function of state, and React reconciles the DOM. However, some browser operations are inherently **imperative**: focusing an input, scrolling to an element, controlling `<video>` playback, measuring layout boxes, or handing a node to a charting library.

**Refs** are React's escape hatch for holding a mutable reference across renders without triggering re-renders—either to a DOM node or to a restricted imperative API (`useImperativeHandle`).

```text
Parent (Declarative)
  │  passes ref={playerRef} (regular prop in React 19)
  ▼
Player (ui/)
  │  useImperativeHandle(ref, () => ({ play, pause, seek }), [])
  ▼
<video ref={videoRef} />  ◄── internal DOM node stays encapsulated
```

**Where it sits in the 6-layer architecture:** DOM refs, callback refs, and `useImperativeHandle` live in `ui/` and `shared/dom-hooks/` (purely visual/DOM behavior). `domain/` and `api/` must never touch `RefObject` or DOM nodes. `model/` may hold a `RefObject<Handle>` only to trigger high-level UI commands (like `focusFirstError()`) after validation.

---

## 2. Key Mechanics & Architecture

1. **React 19 `ref` as a regular prop**: Function components accept `ref` directly in `props` (`{ ref, ...rest }`). `forwardRef` is no longer needed.
2. **Callback ref cleanups (React 19)**: A callback ref `ref={(node) => { ...; return () => cleanup() }}` runs its returned cleanup function on unmount or ref change, instead of calling the callback with `null`.
3. **`useImperativeHandle(ref, createHandle, deps)`**: Exposes a curated command object (`{ focus, reset, seek }`) instead of leaking the raw DOM node.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `ref.current` is attached and callback refs run during **commit (layout phase)**, before `useLayoutEffect` |
| **Batching Semantics** | Mutating `ref.current` never schedules a render or enters React's lane queue |
| **StrictMode Behavior** | In dev, React runs ref attach -> cleanup -> attach again (just like effects) to verify cleanup symmetry |
| **React Compiler Impact** | Compiler 1.0 forbids reading/writing `ref.current` during render; flags violations via `eslint-plugin-react-hooks` |

---

## 3. Real-World Code Examples

### 3.1 Basic: React 19 `ref` Prop on a Design-System Input

```tsx
// shared/ui/TextInput.tsx — no forwardRef needed in React 19!
import type { ComponentProps } from "react";

export function TextInput({ ref, className = "", ...props }: ComponentProps<"input">) {
  return (
    <input
      ref={ref}
      className={`rounded border border-slate-300 px-3 py-2 ${className}`}
      {...props}
    />
  );
}
```

### 3.2 Realistic: Encapsulated `PlayerHandle` with `useImperativeHandle`

```tsx
// features/media/ui/VideoPlayerView.tsx — strict UI layer
import { useImperativeHandle, useRef, type Ref } from "react";

export interface VideoPlayerHandle {
  play: () => void;
  pause: () => void;
  seekTo: (seconds: number) => void;
}

export interface VideoPlayerViewProps {
  src: string;
  title: string;
  ref?: Ref<VideoPlayerHandle>;
}

export function VideoPlayerView({ src, title, ref }: VideoPlayerViewProps) {
  const videoRef = useRef<HTMLVideoElement>(null);

  useImperativeHandle(
    ref,
    () => ({
      play: () => {
        void videoRef.current?.play();
      },
      pause: () => videoRef.current?.pause(),
      seekTo: (seconds: number) => {
        if (videoRef.current) videoRef.current.currentTime = seconds;
      },
    }),
    []
  );

  return <video ref={videoRef} src={src} aria-label={title} controls className="w-full rounded" />;
}
```

### 3.3 Edge Case: Dynamic List Refs with `Map` + React 19 Callback Ref Cleanup

```tsx
// shared/ui/TabStrip.tsx
import { useRef } from "react";

export interface TabItem {
  id: string;
  label: string;
}

export function TabStrip({ tabs, activeId, onSelect }: { tabs: readonly TabItem[]; activeId: string; onSelect: (id: string) => void }) {
  const buttonMapRef = useRef(new Map<string, HTMLButtonElement>());

  const focusTab = (id: string) => {
    buttonMapRef.current.get(id)?.focus();
  };

  return (
    <div role="tablist" className="flex gap-2">
      {tabs.map((tab, idx) => (
        <button
          key={tab.id}
          role="tab"
          aria-selected={tab.id === activeId}
          ref={(node) => {
            if (node) buttonMapRef.current.set(tab.id, node);
            return () => {
              buttonMapRef.current.delete(tab.id); // React 19 cleanup
            };
          }}
          onClick={() => onSelect(tab.id)}
          onKeyDown={(e) => {
            if (e.key === "ArrowRight") {
              const next = tabs[(idx + 1) % tabs.length];
              focusTab(next.id);
            }
          }}
        >
          {tab.label}
        </button>
      ))}
    </div>
  );
}
```

### 3.4 Failure Mode & Fix: Reading/Writing `ref.current` During Render

```tsx
// ✗ Failure: breaks React purity & fails React Compiler 1.0 validation
function BrokenCounter({ count }: { count: number }) {
  const prevRef = useRef(count);
  const diff = count - prevRef.current; // Reading ref during render!
  prevRef.current = count;              // Writing ref during render!
  return <span>Delta: {diff}</span>;
}

// ✓ Fix: derive during render with state or read/write refs only in effects/handlers
function CleanCounter({ count }: { count: number }) {
  const [prev, setPrev] = useState(count);
  const [diff, setDiff] = useState(0);
  if (count !== prev) {
    setDiff(count - prev);
    setPrev(count);
  }
  return <span>Delta: {diff}</span>;
}
```

```text
Output (ESLint eslint-plugin-react-hooks v7.1.1 / React Compiler):
Error: Cannot access refs during render. React refs are values that are not needed for rendering.
```

### 3.5 Modern React 19: Callback Ref Cleanup for `ResizeObserver`

```tsx
// shared/dom-hooks/useElementWidth.ts — neutral DOM hook
import { useCallback, useState } from "react";

export function useElementWidth() {
  const [width, setWidth] = useState(0);

  const ref = useCallback((node: HTMLElement | null) => {
    if (!node) return;
    const observer = new ResizeObserver(([entry]) => {
      setWidth(Math.round(entry.contentRect.width));
    });
    observer.observe(node);
    return () => observer.disconnect(); // Automatically runs on unmount
  }, []);

  return { ref, width };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `forwardRef` in new React 19 code** | `forwardRef` is legacy boilerplate; `ref` is now a standard prop | Accept `ref` directly in component props (`ComponentProps<"input">`) |
| **Accidental implicit return in arrow callback ref** | `ref={(n) => (myRef.current = n)}` returns `n`, which React 19 treats as a cleanup function | Use block body `{ myRef.current = n; }` |
| **Exposing raw DOM nodes from reusable widgets** | Leaks `.style`, `.remove()`, `.innerHTML` to parents | Use `useImperativeHandle` to expose a minimal command interface |
| **Using `modalRef.current.open()` for open/close state** | Imperative state control hides data flow and breaks predictability | Drive visibility via declarative `<Modal open={isOpen} />` props |
| **Calling `scrollIntoView()` right after `setState()`** | State updates are batched asynchronously; the new DOM node doesn't exist yet | Scroll inside a `useEffect` keyed on list length (or `flushSync` as last resort) |
| **Passing `RefObject` into `domain/` or `api/` functions** | Couples pure business logic to React/DOM primitives | Keep `domain/` pure TS; only pass plain values/callbacks |

---

## 5. React Internals: Beneath the Abstraction

On the Fiber node, `fiber.ref` holds either `{ current: T }` or a callback function `(instance) => cleanup | void`.
- **Commit (Before Mutation / Layout)**: If `fiber.flags` includes `Ref`, React first detaches the old ref (invoking the stored `refCleanup` function if one was returned in React 19, or setting `ref.current = null`).
- **Commit (Layout)**: `safelyAttachRef` assigns `ref.current = fiber.stateNode` (for host Fibers) or the return value of `useImperativeHandle` (for function components), or invokes the callback ref and stores any returned cleanup function on `fiber.refCleanup`.
- **React 19.3 Fragment Refs**: Allow attaching a `ref` to `<Fragment>` to observe/measure multiple child DOM nodes as a group without introducing wrapper `<div>` elements.

---

## 6. Performance, Bundling & React Compiler

- **Zero re-renders**: Updating `ref.current` bypasses `scheduleUpdateOnFiber`, making refs ideal for 60fps animation frames, timer IDs, and observer instances.
- **Compiler 1.0**: React Compiler skips memoizing `ref.current` reads and emits a diagnostic error if `ref.current` is accessed in render. `useImperativeHandle` factories are safely analyzed when their dependencies are explicit.
- **Stable callback refs**: Wrap callback refs in `useCallback` (or let React Compiler memoize them) so React does not detach and re-attach observers on every parent render.

---

## 7. Accessibility (a11y) & Usability

- **Focus management**: Refs are essential for WCAG 2.2 compliance—focusing the first invalid form field on submit, moving focus into an opened drawer, and returning focus to the triggering button on close.
- **Skip links & landmarks**: Use `ref.current?.focus()` on `<main tabIndex={-1}>` during client-side route transitions so screen-reader users start at the new page heading.

---

## 8. Testing & Verification Patterns

```tsx
// features/media/ui/VideoPlayerView.test.tsx — UI props & handle test
import { createRef } from "react";
import { render } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { VideoPlayerView, type VideoPlayerHandle } from "./VideoPlayerView";

describe("VideoPlayerView", () => {
  it("exposes seekTo via imperative handle without exposing raw DOM", () => {
    const playerRef = createRef<VideoPlayerHandle>();
    const { container } = render(
      <VideoPlayerView ref={playerRef} src="/intro.mp4" title="Intro" />
    );

    playerRef.current?.seekTo(45);
    const video = container.querySelector("video")!;
    expect(video.currentTime).toBe(45);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | `forwardRef` required to pass `ref` to function components; callback refs called with `null` on unmount | Wrap UI primitives in `forwardRef` |
| **React 19.0** | `ref` is a regular prop; callback refs support `return () => cleanup()`; `useRef` requires an initial argument | Run `npx codemod@latest react/19/replace-forward-ref`; update `useRef<T>(null)` |
| **React 19.3** | Fragment Refs + strict `eslint-plugin-react-hooks` v7 ref-in-render checks | Remove `forwardRef` from all new `ui/` components |

---

## 10. Security & Hardening

- **Avoid `innerHTML` on refs**: Never write `divRef.current.innerHTML = userInput`; this bypasses React's XSS escaping.
- **Encapsulate DOM handles**: Prefer `useImperativeHandle` over forwarding raw DOM refs across feature boundaries so consumers cannot mutate `href`, `src`, or inject scripts onto child elements.

---

## 11. Real-World Case Study

In a collaborative code editor, a Monaco/CodeMirror instance lives inside `features/editor/ui/CodeEditorView.tsx`. Rather than passing the raw editor instance or DOM `div` up to the toolbar, `CodeEditorView` accepts `ref?: Ref<CodeEditorHandle>` and exposes `{ formatDocument, focusEditor, insertSnippet }` via `useImperativeHandle`.

- **`ui/CodeEditorView.tsx`**: Owns the DOM container ref, mounts the third-party editor in a callback ref cleanup, and exposes `CodeEditorHandle`.
- **`model/useEditorWorkspaceViewModel.ts`**: Holds `editorRef` and invokes `editorRef.current?.formatDocument()` when the user clicks "Format" or presses `Cmd+S`.
- **Result**: Swapping CodeMirror for Monaco required zero changes to `model/`, `state/`, or `domain/`.

---

## 12. Interview Q&A

<details>
<summary>1. Why did React 19 remove the need for forwardRef?</summary>

Previously, `ref` was stripped from `props` (like `key`) and handled specially, requiring `forwardRef` to opt in. React 19 passes `ref` as an ordinary prop to function components, simplifying TypeScript types (`ComponentProps<"input">`) and reducing wrapper Fiber overhead.
</details>

<details>
<summary>2. How do React 19 callback ref cleanups improve on the old null convention?</summary>

Previously, React called `ref(node)` on mount and `ref(null)` on unmount, forcing you to store observer/listener references in an external variable to clean them up. In React 19, returning a cleanup function from the callback ref lets setup and teardown share local closure scope, just like `useEffect`.
</details>

<details>
<summary>3. Why does React forbid reading or writing ref.current during render?</summary>

Concurrent rendering can pause, restart, or discard renders, and React Compiler 1.0 caches render outputs assuming pure functions. Mutating or reading `ref.current` during render causes torn UI and stale reads across interrupted renders.
</details>

<details>
<summary>4. When is useImperativeHandle preferable to forwarding a DOM ref?</summary>

When a component wraps a complex DOM structure or third-party widget and you want to expose only specific commands (`focus()`, `scrollToIndex()`, `reset()`) while hiding internal DOM nodes so callers cannot break layout or styles.
</details>

<details>
<summary>5. Why is ref.current null on the first render?</summary>

Refs are attached during the **commit phase** after React creates the DOM nodes, whereas the function body executes during the **render phase**. `ref.current` becomes available right before `useLayoutEffect` runs.
</details>

<details>
<summary>6. How do you manage refs for a dynamic list of items?</summary>

Since hooks cannot be called inside loops, create a single `useRef(new Map<string, HTMLElement>())` and use a callback ref on each item to `map.set(id, node)` on mount and `return () => map.delete(id)` on unmount.
</details>

<details>
<summary>7. Why can't you scroll to a newly added list item immediately after calling setItems()?</summary>

`setItems` queues a state update and schedules a render; the DOM has not been updated yet on the next line of the event handler. Perform the scroll inside a `useEffect` that watches `items.length`, or use `flushSync` in rare cases.
</details>

<details>
<summary>8. What happens if you omit the dependency array on useImperativeHandle?</summary>

React recreates the handle object on every render and re-attaches it to `ref.current`. Always pass a dependency array (often `[]` if the methods only read other refs).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): React 19 Button with Regular ref Prop</summary>

Write a `PrimaryButton` component in `shared/ui/` that accepts `ref` directly via `ComponentProps<"button">`.

```tsx
import type { ComponentProps } from "react";

export function PrimaryButton({ ref, className = "", children, ...props }: ComponentProps<"button">) {
  return (
    <button ref={ref} className={`rounded bg-blue-600 px-4 py-2 text-white ${className}`} {...props}>
      {children}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Store Previous Value Without Violating Render Purity</summary>

Build a `usePrevious(value)` hook that updates `ref.current` in `useEffect` instead of during render.

```ts
import { useEffect, useRef } from "react";

export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Callback Ref Cleanup for IntersectionObserver</summary>

Implement `useInView` in `shared/dom-hooks/` using React 19's callback ref cleanup.

```ts
import { useCallback, useState } from "react";

export function useInView(threshold = 0.1) {
  const [inView, setInView] = useState(false);

  const ref = useCallback(
    (node: Element | null) => {
      if (!node) return;
      const observer = new IntersectionObserver(
        ([entry]) => setInView(entry.isIntersecting),
        { threshold }
      );
      observer.observe(node);
      return () => observer.disconnect();
    },
    [threshold]
  );

  return { ref, inView };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): SearchInput with Curated SearchInputHandle</summary>

Expose `focusAndSelect()` and `clear()` from `SearchInput` via `useImperativeHandle` without exposing the underlying `<input>`.

```tsx
import { useImperativeHandle, useRef, type Ref } from "react";

export interface SearchInputHandle {
  focusAndSelect: () => void;
  clear: () => void;
}

export function SearchInput({
  value,
  onChange,
  ref,
}: {
  value: string;
  onChange: (next: string) => void;
  ref?: Ref<SearchInputHandle>;
}) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(
    ref,
    () => ({
      focusAndSelect: () => {
        inputRef.current?.focus();
        inputRef.current?.select();
      },
      clear: () => onChange(""),
    }),
    [onChange]
  );

  return <input ref={inputRef} value={value} onChange={(e) => onChange(e.target.value)} />;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Dynamic List Focus Manager with Map + Callback Ref</summary>

Create a `FocusList` component where pressing `ArrowDown` moves focus to the next item using a `Map<string, HTMLLIElement>`.

```tsx
import { useRef } from "react";

export function FocusList({ items }: { items: readonly { id: string; text: string }[] }) {
  const refs = useRef(new Map<string, HTMLLIElement>());

  return (
    <ul>
      {items.map((item, i) => (
        <li
          key={item.id}
          tabIndex={0}
          ref={(node) => {
            if (node) refs.current.set(item.id, node);
            return () => {
              refs.current.delete(item.id);
            };
          }}
          onKeyDown={(e) => {
            if (e.key === "ArrowDown" && i + 1 < items.length) {
              refs.current.get(items[i + 1].id)?.focus();
            }
          }}
        >
          {item.text}
        </li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Auto-Scrolling Chat Feed After State Update</summary>

Scroll a chat container to the bottom whenever `messages.length` increases, without using `flushSync`.

```tsx
import { useEffect, useRef } from "react";

export function ChatFeedView({ messages }: { messages: readonly { id: string; body: string }[] }) {
  const endRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    endRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages.length]);

  return (
    <div className="h-64 overflow-y-auto">
      {messages.map((m) => (
        <p key={m.id}>{m.body}</p>
      ))}
      <div ref={endRef} />
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: 00 — Portals](./00-portals.md) | [Module Index](./README.md) | [Next: 02 — External Stores →](./02-external-stores.md)
