# Rich Text Editing: Tiptap (ProseMirror) vs. Lexical in React

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 memoizes toolbar button handlers; Lexical (`lexical` + `@lexical/react` ~22 KB) is significantly smaller than Tiptap (`@tiptap/react` + ProseMirror ~45 KB+), and both should be lazy-loaded on editor routes.

---

## 1. Concept Overview

Raw `contenteditable="true"` diverges wildly across Chrome, Safari, and Firefox (different `Enter` elements, bloated Word/Docs paste HTML, broken undo stacks). Modern React editors replace raw DOM editing with **headless document engines**:

1. **Tiptap (ProseMirror)**: Schema-driven tree of **Nodes** (blocks) and **Marks** (inline styles) with deterministic transactions and `ReactNodeViewRenderer` for embedding React components inside documents.
2. **Lexical (Meta)**: Ultra-lightweight (~22 KB) double-buffered editor state tree with `DecoratorNode`s and batched DOM reconciliation.

```mermaid
flowchart LR
    Input["Browser beforeinput / selectionchange"] --> Engine["Editor Engine (ProseMirror / Lexical)"]
    Engine -->|onUpdate JSON| Model["model/: useDocumentEditorViewModel"]
    Domain["domain/: DocSchema & wordCount"] --> Model
    API["api/: DocumentApiClient"] --> Model
    Model -->|toolbar state + callbacks| UI["ui/: RichTextToolbarView & EditorSlot"]
```

In our layered architecture, **document schemas, word-count/reading-time rules, and HTML sanitization live in `domain/`**, persistence lives in `api/` + `model/`, and `ui/` toolbar/shell components receive plain active-mark flags (`isBold`, `isItalic`, `canUndo`) and emit callbacks (`onToggleBold`, `onSave`).

---

## 2. Key Mechanics & Architecture

| Dimension | Tiptap (`@tiptap/react`) | Lexical (`@lexical/react`) |
| :--- | :--- | :--- |
| **Core Engine** | ProseMirror (Nodes + Marks schema) | Meta double-buffered node tree |
| **Custom React Blocks** | `ReactNodeViewRenderer` | `DecoratorNode` + React portal |
| **Bundle Footprint** | ~45 KB+ gzipped | ~22 KB gzipped |
| **Best Used For** | Notion-like docs, CMS, collaborative editors | Social composers, comments, lightweight inputs |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Editor state mutations run synchronously in `beforeinput` / command handlers; React re-renders toolbar UI on `transaction` / `registerUpdateListener`. |
| **Batching Semantics** | Tiptap `useEditor` triggers a React re-render on every transaction unless `shouldRerenderOnTransaction: false` is set with `useEditorState` selectors. |
| **StrictMode Behavior** | Double-mount in React 19 dev creates and destroys the editor instance twice; always return cleanup (`editor.destroy()`). |
| **React Compiler Impact** | Auto-memoizes toolbar buttons and `useEditorState` selector outputs, avoiding full-toolbar re-renders on every keystroke. |

---

## 3. Real-World Code Examples

### 3.1 `domain/` — Document Schema & Pure Metrics (No React)

```ts
// src/features/editor/domain/document.ts
import { z } from 'zod';

export const RichDocumentSchema = z.object({
  id: z.string().min(1),
  title: z.string().min(1).max(140),
  jsonContent: z.record(z.string(), z.unknown()),
  plainText: z.string(),
});

export type RichDocument = z.infer<typeof RichDocumentSchema>;

export function countWords(plainText: string): number {
  const trimmed = plainText.trim();
  return trimmed ? trimmed.split(/\s+/).length : 0;
}
```

### 3.2 `api/` & `model/` — Fake Persistence & View-Model Hook

```ts
// src/features/editor/api/documentClient.ts
import type { RichDocument } from '../domain/document';

export interface DocumentApiClient {
  saveDocument(doc: RichDocument): Promise<{ savedAt: string }>;
}

export function createFakeDocumentClient(): DocumentApiClient {
  return {
    async saveDocument(doc) {
      return { savedAt: `Saved "${doc.title}" (${doc.plainText.length} chars)` };
    },
  };
}
```

```ts
// src/features/editor/model/useDocumentEditorViewModel.ts
import { useState } from 'react';
import { useEditor, useEditorState } from '@tiptap/react';
import StarterKit from '@tiptap/starter-kit';
import type { DocumentApiClient } from '../api/documentClient';
import { countWords, RichDocumentSchema } from '../domain/document';

export function useDocumentEditorViewModel(client: DocumentApiClient, docId: string, initialTitle: string) {
  const [title, setTitle] = useState(initialTitle);
  const [saveStatus, setSaveStatus] = useState('Idle');

  const editor = useEditor({
    extensions: [StarterKit],
    content: '<p>Start writing…</p>',
    shouldRerenderOnTransaction: false,
  });

  const toolbarState = useEditorState({
    editor,
    selector: (ctx) => ({
      isBold: ctx.editor?.isActive('bold') ?? false,
      isItalic: ctx.editor?.isActive('italic') ?? false,
      wordCount: countWords(ctx.editor?.getText() ?? ''),
    }),
  });

  const handleSave = async () => {
    if (!editor) return;
    const payload = RichDocumentSchema.parse({
      id: docId,
      title,
      jsonContent: editor.getJSON(),
      plainText: editor.getText(),
    });
    const res = await client.saveDocument(payload);
    setSaveStatus(res.savedAt);
  };

  return {
    editor,
    title,
    saveStatus,
    isBold: toolbarState?.isBold ?? false,
    isItalic: toolbarState?.isItalic ?? false,
    wordCount: toolbarState?.wordCount ?? 0,
    onTitleChange: setTitle,
    onToggleBold: () => editor?.chain().focus().toggleBold().run(),
    onToggleItalic: () => editor?.chain().focus().toggleItalic().run(),
    onSave: handleSave,
  };
}
```

### 3.3 `ui/` — Presentational Toolbar & Editor Shell (Props Only)

```tsx
// src/features/editor/ui/RichTextToolbarView.tsx
interface RichTextToolbarViewProps {
  title: string;
  isBold: boolean;
  isItalic: boolean;
  wordCount: number;
  saveStatus: string;
  onTitleChange: (next: string) => void;
  onToggleBold: () => void;
  onToggleItalic: () => void;
  onSave: () => void;
  editorSlot: React.ReactNode;
}

export function RichTextToolbarView({
  title,
  isBold,
  isItalic,
  wordCount,
  saveStatus,
  onTitleChange,
  onToggleBold,
  onToggleItalic,
  onSave,
  editorSlot,
}: RichTextToolbarViewProps) {
  return (
    <section className="rounded-xl border bg-white shadow-sm" aria-label="Document editor">
      <div className="flex flex-wrap items-center justify-between gap-2 border-b p-3">
        <input
          type="text"
          aria-label="Document title"
          value={title}
          onChange={(e) => onTitleChange(e.target.value)}
          className="rounded border px-2 py-1 text-sm font-medium"
        />
        <div role="toolbar" aria-label="Formatting" className="flex items-center gap-1">
          <button
            type="button"
            aria-pressed={isBold}
            onClick={onToggleBold}
            className={`rounded border px-2.5 py-1 text-xs ${isBold ? 'bg-blue-600 text-white' : ''}`}
          >
            Bold
          </button>
          <button
            type="button"
            aria-pressed={isItalic}
            onClick={onToggleItalic}
            className={`rounded border px-2.5 py-1 text-xs ${isItalic ? 'bg-blue-600 text-white' : ''}`}
          >
            Italic
          </button>
          <button type="button" onClick={onSave} className="rounded bg-slate-900 px-3 py-1 text-xs text-white">
            Save
          </button>
        </div>
      </div>

      <div className="min-h-48 p-4">{editorSlot}</div>

      <footer className="flex justify-between border-t px-3 py-2 text-xs text-slate-500">
        <span>{wordCount} words</span>
        <span role="status">{saveStatus}</span>
      </footer>
    </section>
  );
}
```

### 3.4 Edge Case: Lexical Read-Only Renderer & Controlled Sync Guard

In Lexical, calling `editor.update(...)` inside `useEffect` on every `onChange` creates an infinite cursor-jumping loop. Guard external sync by comparing serialized state or only hydrating once on mount/document-ID change.

```tsx
// src/features/editor/ui/LexicalComposerShell.tsx
import { LexicalComposer } from '@lexical/react/LexicalComposer';
import { RichTextPlugin } from '@lexical/react/LexicalRichTextPlugin';
import { ContentEditable } from '@lexical/react/LexicalContentEditable';
import { HistoryPlugin } from '@lexical/react/LexicalHistoryPlugin';
import { LexicalErrorBoundary } from '@lexical/react/LexicalErrorBoundary';

export function LexicalComposerShell({ namespace }: { namespace: string }) {
  const initialConfig = {
    namespace,
    onError: (err: Error) => {
      throw err;
    },
  };

  return (
    <LexicalComposer initialConfig={initialConfig}>
      <RichTextPlugin
        contentEditable={<ContentEditable className="min-h-40 p-3 outline-none" aria-label="Rich text input" />}
        placeholder={<div className="pointer-events-none p-3 text-slate-400">Type here…</div>}
        ErrorBoundary={LexicalErrorBoundary}
      />
      <HistoryPlugin />
    </LexicalComposer>
  );
}
```

```text
Output:
countWords('  Hello   world\nfrom React 19  ') -> 5
shouldRerenderOnTransaction: false prevents full component re-renders on every keystroke;
only useEditorState's sliced { isBold, isItalic, wordCount } triggers toolbar updates.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Re-rendering the entire editor on every ProseMirror transaction | Default `useEditor` re-renders on selection/cursor moves | Set `shouldRerenderOnTransaction: false` and subscribe via `useEditorState` |
| Feeding `onChange` HTML back into `editor.commands.setContent()` | Resets cursor selection to position 0 on every keystroke | Keep the editor as the source of truth during typing; only sync on `docId` change |
| Rendering unsanitized `editor.getHTML()` with `dangerouslySetInnerHTML` | Stored XSS via crafted paste or compromised API payload | Store structured JSON (`getJSON()`) or sanitize HTML with DOMPurify in `domain/` |
| Calling `fetch('/api/docs')` inside `<RichTextToolbarView>` | Violates `ui/` purity and makes toolbar untestable without network | Inject `DocumentApiClient` into `model/useDocumentEditorViewModel` |
| Recreating `extensions: [StarterKit]` inline without stable config | Forces Tiptap to re-initialize extensions on re-render | Define static extension arrays at module scope or inside `useEditor` |
| Skipping `immediatelyRender: false` in SSR / Next.js | ProseMirror accesses `document` during server render | Pass `immediatelyRender: false` to `useEditor` when SSR is enabled |

---

## 5. React Internals: Beneath the Abstraction

ProseMirror and Lexical both maintain **their own shadow document trees** outside React Fiber. When a user types a character, the browser's `beforeinput` event is intercepted, applied as an immutable transaction to the editor's AST, and patched directly onto the `contenteditable` DOM—bypassing React's reconciler for keystrokes so typing stays sub-millisecond. React only reconciles **toolbar controls** and **React Node Views** (`ReactNodeViewRenderer` / `DecoratorNode`), which are mounted into DOM placeholders via React portals.

---

## 6. Performance, Bundling & React Compiler

- **Granular subscriptions**: `useEditorState` acts like a Zustand selector for ProseMirror, ensuring `<RichTextToolbarView>` only re-renders when `isBold`, `isItalic`, or `wordCount` actually changes.
- **Lazy loading**: Split heavy ProseMirror/Lexical plugins (code-block syntax highlighters, tables, slash menus) with `React.lazy`.
- **React Compiler 1.0**: Auto-memoizes toolbar button props and `editorSlot` wrappers.

---

## 7. Accessibility (a11y) & Usability

- **ARIA Toolbar pattern**: Group formatting buttons inside `role="toolbar"` with `aria-label="Formatting"` and toggle buttons with `aria-pressed={isBold}`.
- **Focus management**: Always chain `.focus()` (`editor.chain().focus().toggleBold().run()`) so clicking a toolbar button returns focus to the editing surface.
- **Screen-reader labels**: Give `<ContentEditable>` or ProseMirror `editorProps.attributes` a clear `aria-label` and `role="textbox"` with `aria-multiline="true"`.

---

## 8. Testing & Verification Patterns

```ts
// src/features/editor/domain/document.test.ts
import { describe, it, expect } from 'vitest';
import { countWords, RichDocumentSchema } from './document';

describe('document domain', () => {
  it('counts words accurately across whitespace', () => {
    expect(countWords('  React   19\neditor ')).toBe(3);
  });

  it('rejects empty titles via Zod', () => {
    expect(() =>
      RichDocumentSchema.parse({ id: '1', title: '', jsonContent: {}, plainText: '' }),
    ).toThrow();
  });
});
```

```tsx
// src/features/editor/ui/RichTextToolbarView.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { RichTextToolbarView } from './RichTextToolbarView';

describe('RichTextToolbarView', () => {
  it('emits onToggleBold and reflects aria-pressed', () => {
    const onToggleBold = vi.fn();
    render(
      <RichTextToolbarView
        title="Spec"
        isBold={true}
        isItalic={false}
        wordCount={12}
        saveStatus="Idle"
        onTitleChange={vi.fn()}
        onToggleBold={onToggleBold}
        onToggleItalic={vi.fn()}
        onSave={vi.fn()}
        editorSlot={<div>Editor</div>}
      />,
    );
    const boldBtn = screen.getByRole('button', { name: 'Bold' });
    expect(boldBtn).toHaveAttribute('aria-pressed', 'true');
    fireEvent.click(boldBtn);
    expect(onToggleBold).toHaveBeenCalledOnce();
  });
});
```

```text
Output:
 ✓ src/features/editor/domain/document.test.ts (2)
 ✓ src/features/editor/ui/RichTextToolbarView.test.tsx (1)
Test Files  2 passed (2)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy `Draft.js` still common; Tiptap v1/v2 used `flushSync` workarounds for node views. | Migrate off archived Draft.js to Lexical or Tiptap v2.10+. |
| **React 18** | Concurrent rendering caused SSR hydration mismatches in `useEditor`. | Use `immediatelyRender: false` in Tiptap and `useEditorState` for selective updates. |
| **React 19.3** | Native `ref` prop simplifies custom `NodeViewWrapper` / `ContentEditable` refs; React Compiler 1.0 removes manual `useCallback` on toolbar handlers. | Ensure `@tiptap/react` v2.11+ / `@lexical/react` v0.25+ for React 19 peer compatibility. |

---

## 10. Security & Hardening

- **JSON over HTML**: Persist `editor.getJSON()` (schema-validated AST) instead of raw HTML strings whenever possible.
- **Paste & render sanitization**: When rendering HTML previews outside the editor, sanitize with `DOMPurify.sanitize(html)` in `domain/` and strip `javascript:` links via schema link validation.

---

## 11. Real-World Case Study

A collaborative knowledge-base app suffered 120 ms keystroke lag because its `<DocumentEditor>` component held `content` in React state and passed `onUpdate` straight to a 40-button toolbar. Enabling `shouldRerenderOnTransaction: false`, moving word-count and mark checks into `useEditorState`, and isolating `<RichTextToolbarView>` as a pure props-only `ui/` component dropped keystroke overhead under 2 ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why not build a rich text editor with a raw `contenteditable` div and `useState`?</summary>

Browsers emit inconsistent DOM mutations for `Enter`, backspace, and paste across Chrome, Safari, and Firefox, and syncing React state back into `contenteditable` destroys cursor selection and undo history. Headless engines like ProseMirror and Lexical normalize input into deterministic transactions.

</details>

<details>
<summary>2. What is the difference between a Node and a Mark in Tiptap/ProseMirror?</summary>

A **Node** is a structural block or inline atom (paragraph, heading, code block, mention pill). A **Mark** is an inline formatting attribute attached to text ranges (bold, italic, link).

</details>

<details>
<summary>3. How does `useEditorState` prevent performance bottlenecks in Tiptap?</summary>

Paired with `shouldRerenderOnTransaction: false`, `useEditorState` subscribes only to a derived slice (e.g., `isBold`, `wordCount`) and skips React re-renders when only the cursor position moves.

</details>

<details>
<summary>4. When is Lexical a better fit than Tiptap?</summary>

Lexical shines when bundle size (~22 KB) and startup speed are critical (social feeds, comment boxes, chat composers) or when you want Meta's double-buffered tree reconciler without ProseMirror's heavier schema boilerplate.

</details>

<details>
<summary>5. How do you test a rich text toolbar without booting ProseMirror or JSDOM selection APIs?</summary>

Keep `ui/` strictly presentational (`RichTextToolbarView` receives `isBold`, `wordCount`, and `onToggleBold`), so Vitest + Testing Library can test all button states and callbacks with plain props.

</details>

<details>
<summary>6. Why is storing `getJSON()` safer than storing `getHTML()`?</summary>

JSON ASTs are constrained by the editor's strict schema of allowed Nodes and Marks and can be validated with Zod in `domain/`, whereas raw HTML can harbor `<script>` or `onerror=` XSS vectors if rendered unsanitized.

</details>

<details>
<summary>7. How do React Node Views work under the hood?</summary>

ProseMirror creates a wrapper DOM node inside `contenteditable` and asks React to mount a component into it via a React portal, keeping React's component tree connected to Context while ProseMirror owns document layout.

</details>

<details>
<summary>8. What causes cursor jumping in controlled React rich-text editors?</summary>

Calling `setContent(nextHtml)` on every `onChange` replaces the DOM nodes inside `contenteditable`, resetting the browser's `Selection` range to index 0.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Reading-Time Domain Helper</summary>

Write a pure `domain/` function `estimateReadingMinutes(plainText: string, wpm = 200): number` that returns at least `1` for non-empty text and `0` for empty text.

```ts
export function estimateReadingMinutes(plainText: string, wpm = 200): number {
  const words = plainText.trim() ? plainText.trim().split(/\s+/).length : 0;
  return words === 0 ? 0 : Math.max(1, Math.ceil(words / wpm));
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Accessible Character Limit Indicator</summary>

Add a `maxChars` prop to a `ui/` counter component that sets `aria-live="polite"` when remaining characters drop below 20.

```tsx
export function CharCounterView({ count, maxChars }: { count: number; maxChars: number }) {
  const remaining = maxChars - count;
  return (
    <span aria-live={remaining < 20 ? 'polite' : 'off'} className={remaining < 0 ? 'text-red-600' : 'text-slate-500'}>
      {remaining} characters remaining
    </span>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Debounced Autosave in `model/`</summary>

Update `useDocumentEditorViewModel` to schedule an autosave 800 ms after edits and clean up the timer on unmount.

```ts
// Inside model/: useEffect watching a `dirtyTick` counter from editor `onUpdate`,
// calling `const id = setTimeout(() => void handleSave(), 800); return () => clearTimeout(id);`.
```

</details>

<details>
<summary>Exercise 4 (Medium): Safe Link URL Validator</summary>

Write a `domain/` validator `isSafeEditorHref(url: string): boolean` that allows only `https:`, `http:`, and `mailto:` protocols.

```ts
export function isSafeEditorHref(url: string): boolean {
  try {
    const parsed = new URL(url, 'https://example.com');
    return ['https:', 'http:', 'mailto:'].includes(parsed.protocol);
  } catch {
    return false;
  }
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Custom Tiptap Callout Node View</summary>

Create a `ui/` presentational `CalloutBoxView` (`tone: 'info' | 'warn'`, `children`) and wrap it in a Tiptap `NodeViewWrapper` adapter in `model/` so `CalloutBoxView` stays framework-agnostic.

```tsx
export function CalloutBoxView({ tone, children }: { tone: 'info' | 'warn'; children: React.ReactNode }) {
  return (
    <aside role="note" className={`rounded border-l-4 p-3 ${tone === 'warn' ? 'border-amber-500 bg-amber-50' : 'border-blue-500 bg-blue-50'}`}>
      {children}
    </aside>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Lexical Word-Count Plugin</summary>

Write a Lexical plugin that listens to `editor.registerUpdateListener` and reports `plainText` to a callback prop without re-rendering the editor itself.

```tsx
import { useEffect } from 'react';
import { useLexicalComposerContext } from '@lexical/react/LexicalComposerContext';
import { $getRoot } from 'lexical';

export function PlainTextObserverPlugin({ onTextChange }: { onTextChange: (text: string) => void }) {
  const [editor] = useLexicalComposerContext();
  useEffect(() => {
    return editor.registerUpdateListener(({ editorState }) => {
      editorState.read(() => onTextChange($getRoot().getTextContent()));
    });
  }, [editor, onTextChange]);
  return null;
}
```

</details>

---

**Navigation:** [← Previous: 06 — Interactive Mapping: Leaflet vs. MapLibre GL](./06-maps-with-leaflet-maplibre.md) | [Module Index](./README.md) | [Next: 08 — Progressive Web Apps & Offline-First →](./08-pwa-and-offline-first.md)
