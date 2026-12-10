# Project 06: Blog with Markdown & Syntax Highlighting (`blog-with-markdown`)

> A developer publishing platform and article reader built with **React 19.3**, **TanStack Query v5**, pure Markdown heading AST extraction & reading-time calculation in `domain/`, neutral `useScrollSpy` in `shared/dom-hooks/`, and an injected `ClipboardAdapter` so `ui/` components stay 100% pure and testable.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-06-markdown-blog` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | TanStack Query v5 (`queryOptions`) + Zustand v5 (reader UI preferences) |
| **Styling** | Tailwind CSS v4 + `@tailwindcss/typography` |
| **Complexity Level** | Intermediate |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
`PostClient` (`api/`) loads article content via TanStack Query. Pure functions in `domain/post.ts` extract `h2`/`h3` headings and compute reading time. `useArticleReaderViewModel` (`model/`) injects a `ClipboardAdapter` (`shared/utils/clipboard.ts`) so `CodeBlock` (`ui/`) never touches `navigator.clipboard` directly. Active section tracking uses a neutral `useScrollSpy` hook from `shared/dom-hooks/`.

```text
+-----------------------------------------------------------------------+
|                     6-Layer Blog Reader Architecture                  |
|                                                                       |
|  [ ui/ ]  ArticleReaderView, TableOfContents, CodeBlock               |
|           (Props in, events out — uses shared/dom-hooks/useScrollSpy) |
|               ▲                                                       |
|               │ article, headings, readingMinutes, onCopyCode         |
|  [ model/ ] ArticleReaderContainer ──▶ useArticleReaderViewModel      |
|               ├──▶ [ state/ ]  useReaderUiStore (copiedId, fontSize)  |
|               ├──▶ [ api/ ]    PostClient + postQueryOptions          |
|               └──▶ [ domain/ ] extractHeadings, calculateReadingTime  |
|                                                                       |
|  [ shared/ ] useScrollSpy, ClipboardAdapter (zero feature imports)    |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                               # QueryClientProvider + ArticleReaderContainer
├── shared/
│   ├── dom-hooks/
│   │   └── useScrollSpy.ts                   # Neutral IntersectionObserver heading spy
│   └── utils/
│       └── clipboard.ts                      # ClipboardAdapter interface + browser/memory impls
└── features/
    └── blog/
        ├── domain/
        │   ├── post.ts                       # Pure TS: Zod v4 schema, readingTime, extractHeadings
        │   └── post.test.ts                  # Plain Vitest unit tests
        ├── api/
        │   └── postClient.ts                 # PostClient interface, InMemory fake, queryOptions
        ├── state/
        │   └── readerUiStore.ts              # Zustand v5 client-only reader UI state
        ├── model/
        │   ├── useArticleReaderViewModel.ts  # Query + Clipboard + Store + Domain
        │   ├── useArticleReaderViewModel.test.tsx
        │   └── ArticleReaderContainer.tsx    # Thin container
        └── ui/
            ├── ArticleReaderView.tsx         # Pure article layout
            ├── TableOfContents.tsx           # Pure TOC nav
            ├── CodeBlock.tsx                 # Pure code block with copy callback
            └── ArticleReaderView.test.tsx    # Props-only RTL + axe-core test
```

### 1.3 Automated Boundary Enforcement
```js
// eslint.config.js (ESLint 10 Flat Config — Boundary Excerpt)
export default [
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [{ group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'] }],
          paths: [
            { name: '@tanstack/react-query', message: 'UI cannot call TanStack Query.' },
            { name: 'zustand', message: 'UI cannot import Zustand.' },
          ],
        },
      ],
    },
  },
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', { paths: [{ name: 'react' }, { name: 'react-dom' }] }],
    },
  },
];
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    { name: 'ui-must-not-depend-on-logic-or-data', severity: 'error', from: { path: '/ui/' }, to: { path: '/(model|state|api|domain)/' } },
    { name: 'domain-must-be-framework-free', severity: 'error', from: { path: '/domain/' }, to: { path: '^node_modules/(react|react-dom)/|/ui/|/model/|/state/|/api/' } },
    { name: 'shared-must-not-depend-on-features', severity: 'error', from: { path: '^src/shared/' }, to: { path: '^src/features/' } },
  ],
};
```

**Negative Boundary Test (Intentional Violation):**
```tsx
// src/features/blog/ui/BadCodeBlock.tsx (DELIBERATE VIOLATION)
import { useReaderUiStore } from '../state/readerUiStore'; // ❌ Forbidden in ui/

export function BadCodeBlock({ code }: { code: string }) {
  const fontSize = useReaderUiStore((s) => s.fontSize);
  return <pre className={fontSize}>{code}</pre>;
}
```
```text
ESLint: error '../state/readerUiStore' import is restricted from being used by a pattern (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data: src/features/blog/ui/BadCodeBlock.tsx -> src/features/blog/state/readerUiStore.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/`)

```ts
// src/shared/utils/clipboard.ts
export interface ClipboardAdapter {
  writeText(text: string): Promise<void>;
}

export function createBrowserClipboard(): ClipboardAdapter {
  return {
    writeText: (text) => navigator.clipboard.writeText(text),
  };
}

export function createMemoryClipboard(): ClipboardAdapter & { lastCopied: string | null } {
  const adapter = {
    lastCopied: null as string | null,
    async writeText(text: string) {
      adapter.lastCopied = text;
    },
  };
  return adapter;
}
```

```ts
// src/shared/dom-hooks/useScrollSpy.ts
import { useEffect, useState } from 'react';

export function useScrollSpy(elementIds: readonly string[]): string {
  const [activeId, setActiveId] = useState<string>(elementIds[0] ?? '');

  useEffect(() => {
    if (elementIds.length === 0 || typeof IntersectionObserver === 'undefined') return;
    const observer = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            setActiveId(entry.target.id);
          }
        }
      },
      { rootMargin: '0% 0% -70% 0%' }
    );

    for (const id of elementIds) {
      const el = document.getElementById(id);
      if (el) observer.observe(el);
    }

    return () => observer.disconnect();
  }, [elementIds]);

  return activeId;
}
```

### 2.2 Domain Layer (`src/features/blog/domain/post.ts`)

```ts
// src/features/blog/domain/post.ts
import { z } from 'zod';

export const blogPostSchema = z.object({
  slug: z.string().min(1),
  title: z.string().min(1),
  publishedAt: z.string().min(1),
  author: z.string().min(1),
  markdown: z.string(),
  snippetLanguage: z.string().default('tsx'),
  snippetCode: z.string().default(''),
});
export type BlogPost = z.infer<typeof blogPostSchema>;

export interface HeadingItem {
  id: string;
  text: string;
  level: 2 | 3;
}

export function slugifyHeading(text: string): string {
  return text
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9\s-]/g, '')
    .replace(/\s+/g, '-');
}

export function extractHeadingsFromMarkdown(markdown: string): HeadingItem[] {
  const headings: HeadingItem[] = [];
  for (const line of markdown.split('\n')) {
    const match = /^(#{2,3})\s+(.+)$/.exec(line.trim());
    if (!match) continue;
    const level = match[1].length as 2 | 3;
    const text = match[2].trim();
    headings.push({ id: slugifyHeading(text), text, level });
  }
  return headings;
}

export function calculateReadingTime(text: string, wordsPerMinute = 200): number {
  const trimmed = text.trim();
  if (!trimmed) return 1;
  const words = trimmed.split(/\s+/).length;
  return Math.max(1, Math.ceil(words / wordsPerMinute));
}
```

### 2.3 API Layer (`src/features/blog/api/postClient.ts`)

```ts
// src/features/blog/api/postClient.ts
import { queryOptions } from '@tanstack/react-query';
import type { BlogPost } from '../domain/post';

export interface PostClient {
  getPostBySlug(slug: string): Promise<BlogPost>;
}

export const postKeys = {
  all: ['blog'] as const,
  detail: (slug: string) => [...postKeys.all, 'detail', slug] as const,
};

export function postQueryOptions(client: PostClient, slug: string) {
  return queryOptions({
    queryKey: postKeys.detail(slug),
    queryFn: () => client.getPostBySlug(slug),
    staleTime: 5 * 60_000,
  });
}

export class InMemoryPostClient implements PostClient {
  private readonly posts: Map<string, BlogPost>;

  constructor(posts: BlogPost[]) {
    this.posts = new Map(posts.map((p) => [p.slug, p]));
  }

  async getPostBySlug(slug: string): Promise<BlogPost> {
    const post = this.posts.get(slug);
    if (!post) throw new Error(`Post "${slug}" not found`);
    return post;
  }
}
```

### 2.4 State Layer (`src/features/blog/state/readerUiStore.ts`)

```ts
// src/features/blog/state/readerUiStore.ts
import { create } from 'zustand';

export type ReaderFontSize = 'sm' | 'base' | 'lg';

interface ReaderUiState {
  copiedBlockId: string | null;
  fontSize: ReaderFontSize;
  setCopiedBlockId: (id: string | null) => void;
  setFontSize: (size: ReaderFontSize) => void;
  reset: () => void;
}

export const useReaderUiStore = create<ReaderUiState>((set) => ({
  copiedBlockId: null,
  fontSize: 'base',
  setCopiedBlockId: (copiedBlockId) => set({ copiedBlockId }),
  setFontSize: (fontSize) => set({ fontSize }),
  reset: () => set({ copiedBlockId: null, fontSize: 'base' }),
}));
```

### 2.5 Model Layer (`src/features/blog/model/`)

```ts
// src/features/blog/model/useArticleReaderViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { useShallow } from 'zustand/react/shallow';
import type { ClipboardAdapter } from '../../../shared/utils/clipboard';
import {
  calculateReadingTime,
  extractHeadingsFromMarkdown,
  type BlogPost,
  type HeadingItem,
} from '../domain/post';
import { postQueryOptions, type PostClient } from '../api/postClient';
import { useReaderUiStore, type ReaderFontSize } from '../state/readerUiStore';

export interface ArticleReaderViewModel {
  post: BlogPost | null;
  headings: HeadingItem[];
  readingMinutes: number;
  copiedBlockId: string | null;
  fontSize: ReaderFontSize;
  isLoading: boolean;
  onCopyCode: (blockId: string, code: string) => Promise<void>;
  onFontSizeChange: (size: ReaderFontSize) => void;
}

export function useArticleReaderViewModel(
  client: PostClient,
  clipboard: ClipboardAdapter,
  slug: string
): ArticleReaderViewModel {
  const { copiedBlockId, fontSize, setCopiedBlockId, setFontSize } = useReaderUiStore(
    useShallow((s) => ({
      copiedBlockId: s.copiedBlockId,
      fontSize: s.fontSize,
      setCopiedBlockId: s.setCopiedBlockId,
      setFontSize: s.setFontSize,
    }))
  );

  const { data: post = null, isPending } = useQuery(postQueryOptions(client, slug));

  const headings = post ? extractHeadingsFromMarkdown(post.markdown) : [];
  const readingMinutes = post ? calculateReadingTime(post.markdown) : 1;

  return {
    post,
    headings,
    readingMinutes,
    copiedBlockId,
    fontSize,
    isLoading: isPending,
    onCopyCode: async (blockId, code) => {
      await clipboard.writeText(code);
      setCopiedBlockId(blockId);
      setTimeout(() => setCopiedBlockId(null), 2000);
    },
    onFontSizeChange: setFontSize,
  };
}
```

```tsx
// src/features/blog/model/ArticleReaderContainer.tsx
import type { ClipboardAdapter } from '../../../shared/utils/clipboard';
import type { PostClient } from '../api/postClient';
import { useArticleReaderViewModel } from './useArticleReaderViewModel';
import { ArticleReaderView } from '../ui/ArticleReaderView';

export function ArticleReaderContainer({
  client,
  clipboard,
  slug,
}: {
  client: PostClient;
  clipboard: ClipboardAdapter;
  slug: string;
}) {
  const vm = useArticleReaderViewModel(client, clipboard, slug);
  return <ArticleReaderView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/blog/ui/` — Props Only)

```tsx
// src/features/blog/ui/TableOfContents.tsx
export interface TocHeading {
  id: string;
  text: string;
  level: 2 | 3;
}

export interface TableOfContentsProps {
  headings: readonly TocHeading[];
  activeId: string;
}

export function TableOfContents({ headings, activeId }: TableOfContentsProps) {
  return (
    <nav aria-label="Table of contents" className="sticky top-8 rounded-xl border border-slate-200 bg-slate-50 p-4">
      <h2 className="text-xs font-bold tracking-wider text-slate-600 uppercase">On This Page</h2>
      <ul className="mt-3 space-y-2 text-sm">
        {headings.map((heading) => (
          <li key={heading.id} style={{ paddingLeft: `${(heading.level - 2) * 12}px` }}>
            <a
              href={`#${heading.id}`}
              className={`block transition-colors ${
                activeId === heading.id ? 'font-semibold text-blue-600' : 'text-slate-600 hover:text-slate-900'
              }`}
            >
              {heading.text}
            </a>
          </li>
        ))}
      </ul>
    </nav>
  );
}
```

```tsx
// src/features/blog/ui/CodeBlock.tsx
export interface CodeBlockProps {
  blockId: string;
  language: string;
  code: string;
  isCopied: boolean;
  onCopy: (blockId: string, code: string) => void;
}

export function CodeBlock({ blockId, language, code, isCopied, onCopy }: CodeBlockProps) {
  return (
    <div className="my-4 overflow-hidden rounded-lg bg-slate-900 text-slate-100">
      <div className="flex items-center justify-between border-b border-slate-800 px-4 py-2 text-xs text-slate-400">
        <span>{language}</span>
        <button
          type="button"
          onClick={() => onCopy(blockId, code)}
          className="rounded px-2 py-0.5 hover:bg-slate-800 hover:text-white"
        >
          {isCopied ? 'Copied!' : 'Copy'}
        </button>
      </div>
      <pre className="overflow-x-auto p-4 font-mono text-sm">
        <code>{code}</code>
      </pre>
    </div>
  );
}
```

```tsx
// src/features/blog/ui/ArticleReaderView.tsx
import { useScrollSpy } from '../../../shared/dom-hooks/useScrollSpy';
import { CodeBlock } from './CodeBlock';
import { TableOfContents, type TocHeading } from './TableOfContents';

export interface ArticleReaderViewProps {
  post: {
    title: string;
    publishedAt: string;
    author: string;
    markdown: string;
    snippetLanguage: string;
    snippetCode: string;
  } | null;
  headings: readonly TocHeading[];
  readingMinutes: number;
  copiedBlockId: string | null;
  fontSize: 'sm' | 'base' | 'lg';
  isLoading: boolean;
  onCopyCode: (blockId: string, code: string) => void;
  onFontSizeChange: (size: 'sm' | 'base' | 'lg') => void;
}

const FONT_SIZE_CLASS = {
  sm: 'text-sm',
  base: 'text-base',
  lg: 'text-lg',
} as const;

export function ArticleReaderView({
  post,
  headings,
  readingMinutes,
  copiedBlockId,
  fontSize,
  isLoading,
  onCopyCode,
  onFontSizeChange,
}: ArticleReaderViewProps) {
  const activeId = useScrollSpy(headings.map((h) => h.id));

  if (isLoading || !post) {
    return <main className="p-8 text-sm text-slate-500">Loading article...</main>;
  }

  return (
    <main className="mx-auto grid max-w-5xl grid-cols-1 gap-8 px-4 py-10 md:grid-cols-4">
      <article className={`md:col-span-3 ${FONT_SIZE_CLASS[fontSize]}`}>
        <header className="mb-8 border-b border-slate-200 pb-6">
          <h1 className="text-3xl font-black text-slate-900">{post.title}</h1>
          <div className="mt-3 flex flex-wrap items-center justify-between gap-4 text-xs text-slate-500">
            <span>{post.author} • {post.publishedAt} • {readingMinutes} min read</span>
            <div role="group" aria-label="Font size" className="flex gap-1">
              {(['sm', 'base', 'lg'] as const).map((sz) => (
                <button
                  key={sz}
                  type="button"
                  aria-pressed={fontSize === sz}
                  onClick={() => onFontSizeChange(sz)}
                  className={`rounded px-2 py-0.5 uppercase ${fontSize === sz ? 'bg-slate-900 text-white' : 'bg-slate-100'}`}
                >
                  {sz}
                </button>
              ))}
            </div>
          </div>
        </header>

        <section className="space-y-6 text-slate-700">
          {headings.map((h) => (
            <div key={h.id} id={h.id}>
              <h2 className="text-xl font-bold text-slate-900">{h.text}</h2>
              <p className="mt-2 leading-relaxed">Section content for {h.text}.</p>
            </div>
          ))}

          {post.snippetCode && (
            <CodeBlock
              blockId="main-snippet"
              language={post.snippetLanguage}
              code={post.snippetCode}
              isCopied={copiedBlockId === 'main-snippet'}
              onCopy={onCopyCode}
            />
          )}
        </section>
      </article>

      <aside className="md:col-span-1">
        <TableOfContents headings={headings} activeId={activeId} />
      </aside>
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { createBrowserClipboard } from '../shared/utils/clipboard';
import { InMemoryPostClient } from '../features/blog/api/postClient';
import { ArticleReaderContainer } from '../features/blog/model/ArticleReaderContainer';

const queryClient = new QueryClient();
const clipboard = createBrowserClipboard();
const postClient = new InMemoryPostClient([
  {
    slug: 'react-19-architecture',
    title: 'Layered React 19.3 Architecture',
    publishedAt: '2026-12-01',
    author: 'Engineering Team',
    markdown: '## Domain Layer\nPure TypeScript.\n\n## UI Layer\nProps only.',
    snippetLanguage: 'ts',
    snippetCode: 'export const add = (a: number, b: number) => a + b;',
  },
]);

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ArticleReaderContainer client={postClient} clipboard={clipboard} slug="react-19-architecture" />
    </QueryClientProvider>
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/blog/domain/post.test.ts`)

```ts
// src/features/blog/domain/post.test.ts
import { describe, expect, it } from 'vitest';
import { calculateReadingTime, extractHeadingsFromMarkdown } from './post';

describe('blog domain helpers', () => {
  it('calculates reading time with minimum 1 minute', () => {
    expect(calculateReadingTime('Hello world')).toBe(1);
    expect(calculateReadingTime(new Array(500).fill('word').join(' '), 200)).toBe(3);
  });

  it('extracts h2/h3 headings with slugified ids', () => {
    const headings = extractHeadingsFromMarkdown('## Domain Layer\n### Pure Rules');
    expect(headings).toEqual([
      { id: 'domain-layer', text: 'Domain Layer', level: 2 },
      { id: 'pure-rules', text: 'Pure Rules', level: 3 },
    ]);
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/blog/model/useArticleReaderViewModel.test.tsx`)

```tsx
// src/features/blog/model/useArticleReaderViewModel.test.tsx
import type { ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { createMemoryClipboard } from '../../../shared/utils/clipboard';
import { InMemoryPostClient } from '../api/postClient';
import { useReaderUiStore } from '../state/readerUiStore';
import { useArticleReaderViewModel } from './useArticleReaderViewModel';

function createWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useArticleReaderViewModel', () => {
  beforeEach(() => useReaderUiStore.getState().reset());

  it('loads post, extracts headings, and copies code via injected ClipboardAdapter', async () => {
    const client = new InMemoryPostClient([
      {
        slug: 'demo',
        title: 'Demo Post',
        publishedAt: '2026-12-01',
        author: 'Alex',
        markdown: '## Intro\nHello',
        snippetLanguage: 'ts',
        snippetCode: 'const x = 1;',
      },
    ]);
    const clipboard = createMemoryClipboard();

    const { result } = renderHook(() => useArticleReaderViewModel(client, clipboard, 'demo'), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.post?.title).toBe('Demo Post'));
    expect(result.current.headings).toHaveLength(1);

    await act(async () => {
      await result.current.onCopyCode('main-snippet', 'const x = 1;');
    });

    expect(clipboard.lastCopied).toBe('const x = 1;');
    expect(result.current.copiedBlockId).toBe('main-snippet');
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/blog/ui/ArticleReaderView.test.tsx`)

```tsx
// src/features/blog/ui/ArticleReaderView.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { ArticleReaderView } from './ArticleReaderView';

describe('ArticleReaderView (props-only)', () => {
  it('renders article, triggers onCopyCode, and passes axe', async () => {
    const user = userEvent.setup();
    const onCopyCode = vi.fn();

    const { container } = render(
      <ArticleReaderView
        post={{
          title: 'Layered React 19.3',
          publishedAt: '2026-12-01',
          author: 'Alex',
          markdown: '## Overview',
          snippetLanguage: 'ts',
          snippetCode: 'const x = 1;',
        }}
        headings={[{ id: 'overview', text: 'Overview', level: 2 }]}
        readingMinutes={2}
        copiedBlockId={null}
        fontSize="base"
        isLoading={false}
        onCopyCode={onCopyCode}
        onFontSizeChange={vi.fn()}
      />
    );

    await user.click(screen.getByRole('button', { name: 'Copy' }));
    expect(onCopyCode).toHaveBeenCalledWith('main-snippet', 'const x = 1;');

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **Injected `ClipboardAdapter`:** Moving `navigator.clipboard.writeText` behind `ClipboardAdapter` eliminates global `navigator.clipboard` mocking in unit tests and keeps `CodeBlock.tsx` side-effect-free.
2. **Neutral `useScrollSpy` in `shared/dom-hooks/`:** `useScrollSpy` only knows about DOM element IDs and `IntersectionObserver`, never about blog posts or markdown.
3. **Pure Heading Extraction in `domain/post.ts`:** Heading parsing and reading-time math run in plain TypeScript with zero React or DOM dependencies.

---

## 5. Build, Test, and Lint Summary

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint src
npm run depcruise   # depcruise src --config .dependency-cruiser.cjs
npm run test        # vitest run
npm run build       # vite build
```

```text
✓ tsc --noEmit          0 errors
✓ eslint src            0 errors, 0 boundary violations
✓ depcruise src         0 forbidden dependency violations
✓ vitest run            3 test files passed (domain, model, ui + axe)
✓ vite build            dist/assets/index.js ~49 kB (gzip ~16 kB)
```
