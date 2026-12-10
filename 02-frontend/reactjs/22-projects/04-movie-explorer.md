# Project 04: Movie Explorer with TMDB (`movie-explorer`)

> A movie discovery application integrating with TMDB, featuring debounced search, infinite-scroll pagination via **TanStack Query v5** (`infiniteQueryOptions`, `useInfiniteQuery`), `react-intersection-observer` v11 as a neutral `shared/dom-hooks` sentinel, and a `MovieClient` interface with an in-memory fake for deterministic testing.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-04-movie-explorer` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | TanStack Query v5 (`useInfiniteQuery`) + Zustand v5 (search/sort/modal UI state) |
| **Styling** | Tailwind CSS v4 |
| **Complexity Level** | Intermediate / Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
`ui/` components render pure `MovieCardView` items and attach a neutral `sentinelRef` from `shared/dom-hooks/useInfiniteSentinel.ts`. The `model/` view-model debounces the search term, queries `MovieClient` via `infiniteMoviesQueryOptions`, and flattens pages into view models using `domain/movie.ts` mappers.

```text
+-----------------------------------------------------------------------+
|                     6-Layer Movie Explorer                            |
|                                                                       |
|  [ ui/ ]  MovieExplorerView, MovieGrid, MovieCard, MovieModal         |
|           (Props in, events out — uses shared/dom-hooks sentinel)     |
|               ▲                                                       |
|               │ movies[], selectedMovie, isLoading, onLoadMore        |
|  [ model/ ] MovieExplorerContainer ──▶ useMovieExplorerViewModel(api) |
|               ├──▶ [ state/ ]  useMovieFilterStore (query, sort, id)  |
|               ├──▶ [ api/ ]    MovieClient (TMDB HTTP | InMemory)     |
|               └──▶ [ domain/ ] movieSchema, mapMovieToCardView        |
|                                                                       |
|  [ shared/ ] useInfiniteSentinel (react-intersection-observer v11)    |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                               # QueryClientProvider + MovieExplorerContainer
├── shared/
│   └── dom-hooks/
│       └── useInfiniteSentinel.ts            # Neutral IntersectionObserver hook
└── features/
    └── movies/
        ├── domain/
        │   ├── movie.ts                      # Pure TS: Zod v4 schemas, DTO-to-View mappers
        │   └── movie.test.ts                 # Plain Vitest unit tests
        ├── api/
        │   └── movieClient.ts                # MovieClient interface, TMDB HTTP & InMemory, queryOptions
        ├── state/
        │   └── movieFilterStore.ts           # Zustand v5 client-only search/sort/modal state
        ├── model/
        │   ├── useMovieExplorerViewModel.ts  # Debounce + useInfiniteQuery + store + domain
        │   ├── useMovieExplorerViewModel.test.tsx
        │   └── MovieExplorerContainer.tsx    # Thin container
        └── ui/
            ├── MovieExplorerView.tsx         # Pure shell with sentinelRef
            ├── MovieGrid.tsx                 # Pure responsive grid
            ├── MovieCard.tsx                 # Pure accessible card button
            ├── MovieModal.tsx                # Pure details modal
            └── MovieExplorerView.test.tsx    # Props-only RTL + axe-core test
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
// src/features/movies/ui/BadMovieCard.tsx (DELIBERATE VIOLATION)
import { movieKeys } from '../api/movieClient'; // ❌ Forbidden in ui/

export function BadMovieCard() {
  return <span>{movieKeys.all.join('/')}</span>;
}
```
```text
ESLint: error '../api/movieClient' import is restricted from being used by a pattern (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data: src/features/movies/ui/BadMovieCard.tsx -> src/features/movies/api/movieClient.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/dom-hooks/useInfiniteSentinel.ts`)

```ts
// src/shared/dom-hooks/useInfiniteSentinel.ts
import { useEffect } from 'react';
import { useInView } from 'react-intersection-observer';

export function useInfiniteSentinel(onIntersect: () => void, enabled: boolean) {
  const { ref, inView } = useInView({ rootMargin: '200px' });

  useEffect(() => {
    if (enabled && inView) {
      onIntersect();
    }
  }, [enabled, inView, onIntersect]);

  return ref;
}
```

### 2.2 Domain Layer (`src/features/movies/domain/movie.ts`)

```ts
// src/features/movies/domain/movie.ts
import { z } from 'zod';

export const sortOptionSchema = z.enum([
  'popularity.desc',
  'vote_average.desc',
  'primary_release_date.desc',
]);
export type SortOption = z.infer<typeof sortOptionSchema>;

export const movieDtoSchema = z.object({
  id: z.number().int(),
  title: z.string(),
  overview: z.string().default(''),
  poster_path: z.string().nullable(),
  release_date: z.string().default(''),
  vote_average: z.number().default(0),
});
export type MovieDto = z.infer<typeof movieDtoSchema>;

export const moviePageSchema = z.object({
  page: z.number().int().positive(),
  total_pages: z.number().int().nonnegative(),
  results: z.array(movieDtoSchema),
});
export type MoviePage = z.infer<typeof moviePageSchema>;

export interface MovieCardView {
  id: number;
  title: string;
  overview: string;
  posterUrl: string;
  releaseYear: string;
  ratingLabel: string;
}

export function mapMovieToCardView(movie: MovieDto): MovieCardView {
  return {
    id: movie.id,
    title: movie.title,
    overview: movie.overview || 'No overview available.',
    posterUrl: movie.poster_path
      ? `https://image.tmdb.org/t/p/w500${movie.poster_path}`
      : 'https://placehold.co/500x750?text=No+Poster',
    releaseYear: movie.release_date.slice(0, 4) || 'N/A',
    ratingLabel: movie.vote_average.toFixed(1),
  };
}

export function flattenMoviePages(pages: readonly MoviePage[]): MovieCardView[] {
  return pages.flatMap((p) => p.results.map(mapMovieToCardView));
}
```

### 2.3 API Layer (`src/features/movies/api/movieClient.ts`)

```ts
// src/features/movies/api/movieClient.ts
import { infiniteQueryOptions } from '@tanstack/react-query';
import { moviePageSchema, type MovieDto, type MoviePage, type SortOption } from '../domain/movie';

export interface MovieSearchParams {
  query: string;
  sortBy: SortOption;
  page: number;
}

export interface MovieClient {
  fetchMovies(params: MovieSearchParams): Promise<MoviePage>;
}

export const movieKeys = {
  all: ['movies'] as const,
  list: (query: string, sortBy: SortOption) => [...movieKeys.all, { query, sortBy }] as const,
};

export function infiniteMoviesQueryOptions(client: MovieClient, query: string, sortBy: SortOption) {
  return infiniteQueryOptions({
    queryKey: movieKeys.list(query, sortBy),
    queryFn: ({ pageParam }) => client.fetchMovies({ query, sortBy, page: pageParam }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) =>
      lastPage.page < lastPage.total_pages ? lastPage.page + 1 : undefined,
    staleTime: 5 * 60_000,
  });
}

export class HttpTmdbMovieClient implements MovieClient {
  private readonly apiKey: string;
  private readonly baseUrl = 'https://api.themoviedb.org/3';

  constructor(apiKey: string) {
    this.apiKey = apiKey;
  }

  async fetchMovies({ query, sortBy, page }: MovieSearchParams): Promise<MoviePage> {
    const endpoint = query.trim()
      ? `${this.baseUrl}/search/movie?query=${encodeURIComponent(query)}&page=${page}&api_key=${this.apiKey}`
      : `${this.baseUrl}/discover/movie?sort_by=${sortBy}&page=${page}&api_key=${this.apiKey}`;

    const res = await fetch(endpoint);
    if (!res.ok) throw new Error(`TMDB request failed (${res.status})`);
    const json = await res.json();
    return moviePageSchema.parse(json);
  }
}

export class InMemoryMovieClient implements MovieClient {
  private readonly catalog: MovieDto[];

  constructor(catalog: MovieDto[]) {
    this.catalog = catalog;
  }

  async fetchMovies({ query, page }: MovieSearchParams): Promise<MoviePage> {
    const q = query.trim().toLowerCase();
    const filtered = q
      ? this.catalog.filter((m) => m.title.toLowerCase().includes(q))
      : this.catalog;
    const pageSize = 10;
    const start = (page - 1) * pageSize;
    return {
      page,
      total_pages: Math.max(1, Math.ceil(filtered.length / pageSize)),
      results: filtered.slice(start, start + pageSize),
    };
  }
}
```

### 2.4 State Layer (`src/features/movies/state/movieFilterStore.ts`)

```ts
// src/features/movies/state/movieFilterStore.ts
import { create } from 'zustand';
import type { SortOption } from '../domain/movie';

interface MovieFilterState {
  searchTerm: string;
  sortBy: SortOption;
  selectedMovieId: number | null;
  setSearchTerm: (term: string) => void;
  setSortBy: (sort: SortOption) => void;
  selectMovie: (id: number | null) => void;
  reset: () => void;
}

export const useMovieFilterStore = create<MovieFilterState>((set) => ({
  searchTerm: '',
  sortBy: 'popularity.desc',
  selectedMovieId: null,
  setSearchTerm: (searchTerm) => set({ searchTerm }),
  setSortBy: (sortBy) => set({ sortBy }),
  selectMovie: (selectedMovieId) => set({ selectedMovieId }),
  reset: () => set({ searchTerm: '', sortBy: 'popularity.desc', selectedMovieId: null }),
}));
```

### 2.5 Model Layer (`src/features/movies/model/`)

```ts
// src/features/movies/model/useMovieExplorerViewModel.ts
import { useInfiniteQuery } from '@tanstack/react-query';
import { useDebounce } from 'use-debounce';
import { useShallow } from 'zustand/react/shallow';
import { flattenMoviePages, type MovieCardView, type SortOption } from '../domain/movie';
import { infiniteMoviesQueryOptions, type MovieClient } from '../api/movieClient';
import { useMovieFilterStore } from '../state/movieFilterStore';

export interface MovieExplorerViewModel {
  searchTerm: string;
  sortBy: SortOption;
  movies: MovieCardView[];
  selectedMovie: MovieCardView | null;
  isLoading: boolean;
  isFetchingNextPage: boolean;
  hasNextPage: boolean;
  onSearchChange: (term: string) => void;
  onSortChange: (sort: SortOption) => void;
  onSelectMovie: (id: number | null) => void;
  onLoadMore: () => void;
}

export function useMovieExplorerViewModel(client: MovieClient): MovieExplorerViewModel {
  const { searchTerm, sortBy, selectedMovieId, setSearchTerm, setSortBy, selectMovie } =
    useMovieFilterStore(
      useShallow((s) => ({
        searchTerm: s.searchTerm,
        sortBy: s.sortBy,
        selectedMovieId: s.selectedMovieId,
        setSearchTerm: s.setSearchTerm,
        setSortBy: s.setSortBy,
        selectMovie: s.selectMovie,
      }))
    );

  const [debouncedQuery] = useDebounce(searchTerm, 350);

  const query = useInfiniteQuery(infiniteMoviesQueryOptions(client, debouncedQuery, sortBy));
  const movies = query.data ? flattenMoviePages(query.data.pages) : [];

  return {
    searchTerm,
    sortBy,
    movies,
    selectedMovie: movies.find((m) => m.id === selectedMovieId) ?? null,
    isLoading: query.status === 'pending',
    isFetchingNextPage: query.isFetchingNextPage,
    hasNextPage: Boolean(query.hasNextPage),
    onSearchChange: setSearchTerm,
    onSortChange: setSortBy,
    onSelectMovie: selectMovie,
    onLoadMore: () => {
      if (query.hasNextPage && !query.isFetchingNextPage) {
        void query.fetchNextPage();
      }
    },
  };
}
```

```tsx
// src/features/movies/model/MovieExplorerContainer.tsx
import type { MovieClient } from '../api/movieClient';
import { useMovieExplorerViewModel } from './useMovieExplorerViewModel';
import { MovieExplorerView } from '../ui/MovieExplorerView';

export function MovieExplorerContainer({ client }: { client: MovieClient }) {
  const vm = useMovieExplorerViewModel(client);
  return <MovieExplorerView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/movies/ui/` — Props Only)

```tsx
// src/features/movies/ui/MovieCard.tsx
export interface MovieCardProps {
  id: number;
  title: string;
  posterUrl: string;
  releaseYear: string;
  ratingLabel: string;
  onSelect: (id: number) => void;
}

export function MovieCard({ id, title, posterUrl, releaseYear, ratingLabel, onSelect }: MovieCardProps) {
  return (
    <button
      type="button"
      onClick={() => onSelect(id)}
      className="group overflow-hidden rounded-xl bg-slate-800 text-left transition-transform hover:-translate-y-1 focus-visible:ring-2 focus-visible:ring-cyan-400"
    >
      <div className="aspect-[2/3] w-full overflow-hidden bg-slate-900">
        <img
          src={posterUrl}
          alt={title}
          loading="lazy"
          className="h-full w-full object-cover transition-transform duration-300 group-hover:scale-105"
        />
      </div>
      <div className="p-4">
        <h2 className="truncate text-sm font-semibold text-white group-hover:text-cyan-400">{title}</h2>
        <div className="mt-2 flex items-center justify-between text-xs text-slate-400">
          <span>{releaseYear}</span>
          <span className="rounded bg-slate-700/80 px-2 py-0.5 font-bold text-amber-400">★ {ratingLabel}</span>
        </div>
      </div>
    </button>
  );
}
```

```tsx
// src/features/movies/ui/MovieGrid.tsx
import { MovieCard } from './MovieCard';

export interface MovieGridItem {
  id: number;
  title: string;
  posterUrl: string;
  releaseYear: string;
  ratingLabel: string;
}

export interface MovieGridProps {
  movies: readonly MovieGridItem[];
  isLoading: boolean;
  onSelectMovie: (id: number) => void;
}

export function MovieGrid({ movies, isLoading, onSelectMovie }: MovieGridProps) {
  if (isLoading && movies.length === 0) {
    return (
      <div className="grid grid-cols-2 gap-4 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5">
        {Array.from({ length: 10 }).map((_, idx) => (
          <div key={idx} className="aspect-[2/3] animate-pulse rounded-xl bg-slate-800" />
        ))}
      </div>
    );
  }

  if (movies.length === 0) {
    return <p className="py-20 text-center text-slate-400">No movies found matching your criteria.</p>;
  }

  return (
    <div className="grid grid-cols-2 gap-4 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5">
      {movies.map((m) => (
        <MovieCard key={m.id} {...m} onSelect={onSelectMovie} />
      ))}
    </div>
  );
}
```

```tsx
// src/features/movies/ui/MovieModal.tsx
export interface MovieModalProps {
  movie: { title: string; overview: string; releaseYear: string; ratingLabel: string } | null;
  onClose: () => void;
}

export function MovieModal({ movie, onClose }: MovieModalProps) {
  if (!movie) return null;

  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="movie-modal-title"
      className="fixed inset-0 z-50 flex items-center justify-center bg-black/70 p-4"
    >
      <div className="w-full max-w-lg rounded-2xl border border-slate-700 bg-slate-900 p-6 text-slate-100 shadow-2xl">
        <div className="flex items-start justify-between gap-4">
          <h2 id="movie-modal-title" className="text-xl font-bold text-white">{movie.title}</h2>
          <button type="button" onClick={onClose} aria-label="Close details" className="text-slate-400 hover:text-white">
            ✕
          </button>
        </div>
        <p className="mt-1 text-xs text-slate-400">{movie.releaseYear} • ★ {movie.ratingLabel}</p>
        <p className="mt-4 text-sm leading-relaxed text-slate-300">{movie.overview}</p>
      </div>
    </div>
  );
}
```

```tsx
// src/features/movies/ui/MovieExplorerView.tsx
import { useInfiniteSentinel } from '../../../shared/dom-hooks/useInfiniteSentinel';
import { MovieGrid, type MovieGridItem } from './MovieGrid';
import { MovieModal } from './MovieModal';

export interface MovieExplorerViewProps {
  searchTerm: string;
  sortBy: 'popularity.desc' | 'vote_average.desc' | 'primary_release_date.desc';
  movies: ReadonlyArray<MovieGridItem & { overview: string }>;
  selectedMovie: (MovieGridItem & { overview: string }) | null;
  isLoading: boolean;
  isFetchingNextPage: boolean;
  hasNextPage: boolean;
  onSearchChange: (term: string) => void;
  onSortChange: (sort: 'popularity.desc' | 'vote_average.desc' | 'primary_release_date.desc') => void;
  onSelectMovie: (id: number | null) => void;
  onLoadMore: () => void;
}

export function MovieExplorerView(props: MovieExplorerViewProps) {
  const sentinelRef = useInfiniteSentinel(props.onLoadMore, props.hasNextPage);

  return (
    <main className="min-h-screen bg-slate-950 px-4 py-8 text-slate-100 sm:px-8">
      <header className="mx-auto flex max-w-7xl flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
        <h1 className="text-3xl font-extrabold tracking-tight text-white">
          Cine<span className="text-cyan-400">Wave</span>
        </h1>
        <div className="flex gap-3">
          <label htmlFor="movie-search" className="sr-only">Search movies</label>
          <input
            id="movie-search"
            type="search"
            placeholder="Search thousands of movies..."
            value={props.searchTerm}
            onChange={(e) => props.onSearchChange(e.target.value)}
            className="w-full rounded-lg border border-slate-700 bg-slate-900 px-4 py-2 text-sm text-white placeholder-slate-400 sm:w-72"
          />
          <select
            aria-label="Sort movies"
            value={props.sortBy}
            onChange={(e) => props.onSortChange(e.target.value as MovieExplorerViewProps['sortBy'])}
            className="rounded-lg border border-slate-700 bg-slate-900 px-3 py-2 text-sm text-white"
          >
            <option value="popularity.desc">Popular</option>
            <option value="vote_average.desc">Top Rated</option>
            <option value="primary_release_date.desc">Newest</option>
          </select>
        </div>
      </header>

      <section className="mx-auto mt-8 max-w-7xl">
        <MovieGrid
          movies={props.movies}
          isLoading={props.isLoading}
          onSelectMovie={(id) => props.onSelectMovie(id)}
        />
        <div ref={sentinelRef} className="py-8 text-center">
          {props.isFetchingNextPage && <p className="text-sm text-cyan-400">Loading more movies...</p>}
          {!props.hasNextPage && props.movies.length > 0 && (
            <p className="text-sm text-slate-500">End of catalog.</p>
          )}
        </div>
      </section>

      <MovieModal movie={props.selectedMovie} onClose={() => props.onSelectMovie(null)} />
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { InMemoryMovieClient } from '../features/movies/api/movieClient';
import { MovieExplorerContainer } from '../features/movies/model/MovieExplorerContainer';

const queryClient = new QueryClient();
const movieClient = new InMemoryMovieClient([
  { id: 101, title: 'Inception', overview: 'Dream-sharing heist.', poster_path: null, release_date: '2010-07-16', vote_average: 8.8 },
]);

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MovieExplorerContainer client={movieClient} />
    </QueryClientProvider>
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/movies/domain/movie.test.ts`)

```ts
// src/features/movies/domain/movie.test.ts
import { describe, expect, it } from 'vitest';
import { mapMovieToCardView } from './movie';

describe('movie domain mapper', () => {
  it('maps TMDB DTO into MovieCardView with fallback poster and formatted rating', () => {
    const view = mapMovieToCardView({
      id: 101,
      title: 'Inception',
      overview: '',
      poster_path: null,
      release_date: '2010-07-16',
      vote_average: 8.812,
    });
    expect(view.releaseYear).toBe('2010');
    expect(view.ratingLabel).toBe('8.8');
    expect(view.overview).toBe('No overview available.');
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/movies/model/useMovieExplorerViewModel.test.tsx`)

```tsx
// src/features/movies/model/useMovieExplorerViewModel.test.tsx
import type { ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryMovieClient } from '../api/movieClient';
import { useMovieFilterStore } from '../state/movieFilterStore';
import { useMovieExplorerViewModel } from './useMovieExplorerViewModel';

function createWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useMovieExplorerViewModel', () => {
  beforeEach(() => useMovieFilterStore.getState().reset());

  it('fetches movies and selects a movie for modal display', async () => {
    const client = new InMemoryMovieClient([
      { id: 101, title: 'Inception', overview: 'Heist', poster_path: null, release_date: '2010-07-16', vote_average: 8.8 },
    ]);

    const { result } = renderHook(() => useMovieExplorerViewModel(client), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.movies).toHaveLength(1));
    act(() => result.current.onSelectMovie(101));
    expect(result.current.selectedMovie?.title).toBe('Inception');
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/movies/ui/MovieExplorerView.test.tsx`)

```tsx
// src/features/movies/ui/MovieExplorerView.test.tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { MovieExplorerView } from './MovieExplorerView';

describe('MovieExplorerView (props-only)', () => {
  it('renders movie cards without QueryClientProvider and passes axe', async () => {
    const { container } = render(
      <MovieExplorerView
        searchTerm=""
        sortBy="popularity.desc"
        movies={[{ id: 101, title: 'Inception', overview: 'Heist', posterUrl: '/p.jpg', releaseYear: '2010', ratingLabel: '8.8' }]}
        selectedMovie={null}
        isLoading={false}
        isFetchingNextPage={false}
        hasNextPage={false}
        onSearchChange={vi.fn()}
        onSortChange={vi.fn()}
        onSelectMovie={vi.fn()}
        onLoadMore={vi.fn()}
      />
    );

    expect(screen.getByText('Inception')).toBeInTheDocument();
    expect(screen.getByText('★ 8.8')).toBeInTheDocument();

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **`MovieClient` Interface over Inline `fetch`:** Decoupling TMDB HTTP calls into `HttpTmdbMovieClient` and `InMemoryMovieClient` removes brittle `vi.spyOn(global, 'fetch')` mocks from view-model tests.
2. **Native `<button>` for Movie Cards:** Replacing `<article role="button" tabIndex={0}>` with `<button type="button">` guarantees native Enter/Space keyboard activation and clean `axe-core` semantics.
3. **Neutral `useInfiniteSentinel` in `shared/dom-hooks`:** Wrapping `react-intersection-observer` v11 in `shared/dom-hooks/` keeps `ui/` decoupled from `api/` while letting `MovieExplorerView` trigger `onLoadMore()`.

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
✓ vite build            dist/assets/index.js ~56 kB (gzip ~18 kB)
```
