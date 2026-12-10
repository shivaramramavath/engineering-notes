# Project 15: Tech Job Board with Multi-Facet Search (`job-board-search-filters`)

> A developer job search portal built with a strict 6-layer architecture, featuring `nuqs` v2.10 URL search-param state as the single source of truth, `JobsApiClient` dependency inversion with TanStack Query v5 `queryOptions`, pure facet matching in `domain/`, and zero-router presentational components in `ui/`.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-15-job-board` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | `nuqs` v2.10.3 (URL Search Params) + TanStack Query v5 + React Router v8.5 |
| **Styling** | Tailwind CSS v4 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Filter facets (`q`, `remote`, `minSalary`, `tags`) are synchronized to the URL query string by `state/useJobFilterParams.ts` using `nuqs`. `model/useJobBoardViewModel` feeds those parsed filters into `api/jobsApi.ts` (`queryOptions`) and passes plain data + callbacks down to `ui/FilterSidebar` and `ui/JobList`.

```text
+-------------------------------------------------------------------+
|                  Job Board Multi-Facet Search Flow                |
|                                                                   |
|  [ ui/FilterSidebar & ui/JobList ]  (Props in, Events out)        |
|                 |                                                 |
|                 v                                                 |
|  [ model/useJobBoardViewModel ]                                   |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ state/useJobFilterParams ] [ api/JobsApiClient ] [ domain/jobFilter ]
|  (nuqs v2.10 URL state)      (TanStack Query v5)   (Pure matcher) |
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── ui/
│       └── TagChip.tsx
├── features/
│   └── job-board/
│       ├── domain/
│       │   ├── jobTypes.ts          # JobPosting & JobFilterParams
│       │   └── jobFilterRules.ts    # Pure multi-facet filter & salary formatter
│       ├── api/
│       │   └── jobsApi.ts           # JobsApiClient + queryOptions + Fake
│       ├── state/
│       │   └── useJobFilterParams.ts# nuqs v2.10 type-safe URL state
│       ├── model/
│       │   ├── useJobBoardViewModel.ts
│       │   └── JobBoardContainer.tsx
│       └── ui/
│           ├── FilterSidebar.tsx
│           ├── JobCard.tsx
│           └── JobList.tsx
└── app/
    └── App.tsx                      # NuqsAdapter + QueryClientProvider
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/job-board/domain/jobTypes.ts`, `jobFilterRules.ts`)

```ts
// src/features/job-board/domain/jobTypes.ts
export interface JobPosting {
  id: string;
  title: string;
  company: string;
  location: string;
  remote: boolean;
  salaryMin: number;
  salaryMax: number;
  tags: string[];
}

export interface JobFilterParams {
  q: string;
  remote: boolean;
  minSalary: number;
  tags: string[];
}
```

```ts
// src/features/job-board/domain/jobFilterRules.ts
import type { JobFilterParams, JobPosting } from './jobTypes';

export function matchesJobFilters(job: JobPosting, filters: JobFilterParams): boolean {
  if (filters.remote && !job.remote) return false;
  if (filters.minSalary > 0 && job.salaryMax < filters.minSalary) return false;

  const q = filters.q.trim().toLowerCase();
  if (q && !job.title.toLowerCase().includes(q) && !job.company.toLowerCase().includes(q)) {
    return false;
  }

  if (filters.tags.length > 0 && !filters.tags.every((tag) => job.tags.includes(tag))) {
    return false;
  }

  return true;
}

export function formatSalaryRange(min: number, max: number): string {
  return `$${Math.round(min / 1000)}k – $${Math.round(max / 1000)}k`;
}
```

### 2.2 API Layer (`src/features/job-board/api/jobsApi.ts`)

```ts
// src/features/job-board/api/jobsApi.ts
import { keepPreviousData, queryOptions } from '@tanstack/react-query';
import type { JobFilterParams, JobPosting } from '../domain/jobTypes';
import { matchesJobFilters } from '../domain/jobFilterRules';

export interface JobsApiClient {
  searchJobs(filters: JobFilterParams): Promise<JobPosting[]>;
}

export const jobQueryKeys = {
  all: ['jobs'] as const,
  list: (filters: JobFilterParams) => [...jobQueryKeys.all, filters] as const,
};

export function createJobsQueryOptions(client: JobsApiClient, filters: JobFilterParams) {
  return queryOptions({
    queryKey: jobQueryKeys.list(filters),
    queryFn: () => client.searchJobs(filters),
    placeholderData: keepPreviousData,
    gcTime: 1000 * 60 * 5,
  });
}

export class FakeJobsApiClient implements JobsApiClient {
  private readonly jobs: JobPosting[] = [
    {
      id: 'j1',
      title: 'Staff React Engineer',
      company: 'Acme Cloud',
      location: 'Remote',
      remote: true,
      salaryMin: 180000,
      salaryMax: 220000,
      tags: ['React', 'TypeScript'],
    },
    {
      id: 'j2',
      title: 'Frontend Architect',
      company: 'FinTech Core',
      location: 'New York, NY',
      remote: false,
      salaryMin: 165000,
      salaryMax: 195000,
      tags: ['React', 'GraphQL'],
    },
  ];

  async searchJobs(filters: JobFilterParams): Promise<JobPosting[]> {
    return this.jobs.filter((job) => matchesJobFilters(job, filters));
  }
}
```

### 2.3 State Layer (`src/features/job-board/state/useJobFilterParams.ts`)

```ts
// src/features/job-board/state/useJobFilterParams.ts
import { parseAsArrayOf, parseAsBoolean, parseAsInteger, parseAsString, useQueryStates } from 'nuqs';

export function useJobFilterParams() {
  return useQueryStates({
    q: parseAsString.withDefault(''),
    remote: parseAsBoolean.withDefault(false),
    minSalary: parseAsInteger.withDefault(0),
    tags: parseAsArrayOf(parseAsString).withDefault([]),
  });
}
```

### 2.4 Model Layer (`src/features/job-board/model/useJobBoardViewModel.ts`, `JobBoardContainer.tsx`)

```ts
// src/features/job-board/model/useJobBoardViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { createJobsQueryOptions, type JobsApiClient } from '../api/jobsApi';
import { formatSalaryRange } from '../domain/jobFilterRules';
import { useJobFilterParams } from '../state/useJobFilterParams';

export function useJobBoardViewModel(client: JobsApiClient) {
  const [filters, setFilters] = useJobFilterParams();
  const query = useQuery(createJobsQueryOptions(client, filters));

  const toggleTag = (tag: string) => {
    const exists = filters.tags.includes(tag);
    void setFilters({
      tags: exists ? filters.tags.filter((t) => t !== tag) : [...filters.tags, tag],
    });
  };

  return {
    filters,
    isLoading: query.isPending,
    jobs: (query.data ?? []).map((job) => ({
      ...job,
      salaryLabel: formatSalaryRange(job.salaryMin, job.salaryMax),
    })),
    onQueryChange: (q: string) => void setFilters({ q }),
    onRemoteToggle: (remote: boolean) => void setFilters({ remote }),
    onMinSalaryChange: (minSalary: number) => void setFilters({ minSalary }),
    onToggleTag: toggleTag,
  };
}
```

### 2.5 Presentational UI Layer (`src/features/job-board/ui/FilterSidebar.tsx`, `JobList.tsx`)

```tsx
// src/features/job-board/ui/FilterSidebar.tsx
export interface FilterSidebarProps {
  query: string;
  remoteOnly: boolean;
  selectedTags: readonly string[];
  availableTags: readonly string[];
  onQueryChange: (q: string) => void;
  onRemoteToggle: (remote: boolean) => void;
  onToggleTag: (tag: string) => void;
}

export function FilterSidebar({
  query,
  remoteOnly,
  selectedTags,
  availableTags,
  onQueryChange,
  onRemoteToggle,
  onToggleTag,
}: FilterSidebarProps) {
  return (
    <aside className="space-y-4 rounded-xl border border-slate-200 bg-white p-4">
      <input
        type="search"
        aria-label="Search jobs"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        placeholder="Role or company..."
        className="w-full rounded-md border border-slate-300 px-3 py-1.5 text-sm"
      />
      <label className="flex items-center gap-2 text-sm text-slate-700">
        <input
          type="checkbox"
          checked={remoteOnly}
          onChange={(e) => onRemoteToggle(e.target.checked)}
        />
        Remote only
      </label>
      <div className="flex flex-wrap gap-2">
        {availableTags.map((tag) => {
          const active = selectedTags.includes(tag);
          return (
            <button
              key={tag}
              type="button"
              aria-pressed={active}
              onClick={() => onToggleTag(tag)}
              className={`rounded-full px-2.5 py-1 text-xs font-medium ${
                active ? 'bg-blue-600 text-white' : 'bg-slate-100 text-slate-700'
              }`}
            >
              {tag}
            </button>
          );
        })}
      </div>
    </aside>
  );
}
```

```tsx
// src/features/job-board/ui/JobList.tsx
export interface JobListItem {
  id: string;
  title: string;
  company: string;
  location: string;
  salaryLabel: string;
  tags: readonly string[];
}

export function JobList({ jobs, isLoading }: { jobs: readonly JobListItem[]; isLoading: boolean }) {
  if (isLoading) {
    return <div className="h-40 animate-pulse rounded-xl bg-slate-100" aria-busy="true" />;
  }

  return (
    <div className="space-y-3">
      {jobs.map((job) => (
        <article key={job.id} className="rounded-xl border border-slate-200 bg-white p-4">
          <div className="flex items-start justify-between">
            <div>
              <h3 className="font-semibold text-slate-900">{job.title}</h3>
              <p className="text-sm text-slate-600">
                {job.company} • {job.location}
              </p>
            </div>
            <span className="text-sm font-medium text-emerald-700">{job.salaryLabel}</span>
          </div>
        </article>
      ))}
    </div>
  );
}
```

---

## 3. Automated Boundary Enforcement (ESLint 10 + Dependency Cruiser 18.9)

```js
// eslint.config.js
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  ...tseslint.configs.recommended,
  reactHooks.configs.flat.recommended,
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'nuqs', 'react-router', '@tanstack/react-query'] },
      ],
    },
  },
);
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-import-router-or-nuqs',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '(nuqs|react-router|@tanstack/react-query|^src/features/[^/]+/(api|state|model|domain)/)' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/job-board/ui/BadFilterSidebar.tsx — VIOLATION DEMO
import { useJobFilterParams } from '../state/useJobFilterParams'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/job-board/domain/jobFilterRules.test.ts
import { describe, expect, it } from 'vitest';
import { matchesJobFilters } from './jobFilterRules';

describe('matchesJobFilters', () => {
  it('filters by remote flag and required tags', () => {
    const job = {
      id: '1',
      title: 'React Dev',
      company: 'Acme',
      location: 'Remote',
      remote: true,
      salaryMin: 150000,
      salaryMax: 180000,
      tags: ['React', 'TypeScript'],
    };
    expect(matchesJobFilters(job, { q: '', remote: true, minSalary: 160000, tags: ['React'] })).toBe(true);
    expect(matchesJobFilters(job, { q: '', remote: true, minSalary: 190000, tags: ['React'] })).toBe(false);
  });
});
```

```tsx
// src/features/job-board/ui/FilterSidebar.test.tsx (Zero nuqs, Zero router)
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { FilterSidebar } from './FilterSidebar';

describe('FilterSidebar', () => {
  it('emits remote toggle events', () => {
    const onRemoteToggle = vi.fn();
    render(
      <FilterSidebar
        query=""
        remoteOnly={false}
        selectedTags={[]}
        availableTags={['React']}
        onQueryChange={vi.fn()}
        onRemoteToggle={onRemoteToggle}
        onToggleTag={vi.fn()}
      />,
    );
    fireEvent.click(screen.getByLabelText('Remote only'));
    expect(onRemoteToggle).toHaveBeenCalledWith(true);
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **`nuqs` v2.10 in `state/` instead of `useSearchParams` in `ui/`:** `nuqs` provides type-safe URL parsers (`parseAsInteger`, `parseAsArrayOf`) and shallow URL updates, while isolating URL state inside `state/` keeps `ui/` components testable with plain props.
2. **`placeholderData: keepPreviousData` in TanStack Query v5:** Prevents layout shift when toggling filter checkboxes while new results are loading.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint
npx depcruise src
npx tsc --noEmit
npx vitest run
npm run build
```
