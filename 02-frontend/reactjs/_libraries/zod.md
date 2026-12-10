# Zod (`zod`)

- **Category**: Schema Validation & Parsing
- **Package**: `zod` (and `zod/mini` for bundle-sensitive trees)
- **Version tested**: `4.6.7` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `domain/` (and `api/` boundary DTO parsing) — NEVER in `ui/`

---

## 1. Purpose & When to Use (and Not Use)

Zod v4 is a TypeScript-first schema validation and parsing library. It acts as a **single source of truth**: define a runtime schema once in `domain/` and infer static TypeScript types via `z.infer<typeof schema>`. Zod v4 introduces `z.compile()` for JIT-compiled fast parsing, ~14x faster string validation, a unified `{ error: '...' }` option, and `zod/mini` for ultra-small client bundles.

**Use `zod` when:**
- Validating untrusted external boundaries: HTTP API responses in `api/`, URL search params, `localStorage` payloads, and form inputs (`@hookform/resolvers/zod` in `model/`).
- Enforcing `domain/` invariants and deriving TypeScript types without drift.

**Do NOT use `zod` when:**
- Validating internal TypeScript-to-TypeScript function calls inside already-trusted `domain/` code — TypeScript's static type checker handles that at zero runtime cost.
- Calling `schema.parse()` inside a React render body — use `safeParse()` in `domain/`/`api/` or form resolvers in `model/`.
- Importing Zod schemas inside `ui/` components — `ui/` should receive already-validated data and plain error strings as props.

---

## 2. Installation & Setup

```bash
npm install zod
```

For bundle-constrained micro-apps, `zod/mini` provides functional, tree-shakable constructors (`import * as z from 'zod/mini'`).

---

## 3. Minimal Layered Example

Keep schemas and `safeParse` mappers in `domain/`, validate network DTOs in `api/`, and pass plain typed entities + error strings to `ui/`:

```ts
// features/profile/domain/profileSchema.ts
// Pure TypeScript — ZERO React or DOM imports
import { z } from 'zod';

export const userProfileSchema = z.object({
  id: z.uuid(),
  username: z.string().min(3, { error: 'Username must be at least 3 characters' }).max(20),
  email: z.email({ error: 'Invalid email address' }),
  role: z.enum(['admin', 'member', 'guest']).default('member'),
});

export type UserProfile = z.infer<typeof userProfileSchema>;

// Optional in hot loops: pre-compile validator in Zod v4
export const parseUserProfileDto = (raw: unknown): { ok: true; data: UserProfile } | { ok: false; error: string } => {
  const result = userProfileSchema.safeParse(raw);
  if (!result.success) {
    return { ok: false, error: result.error.issues[0]?.message ?? 'Invalid profile payload' };
  }
  return { ok: true, data: result.data };
};
```

```ts
// features/profile/api/profileApiClient.ts
import { parseUserProfileDto, type UserProfile } from '../domain/profileSchema';

export interface ProfileApiClient {
  fetchProfile(userId: string, signal?: AbortSignal): Promise<UserProfile>;
}

export class HttpProfileApiClient implements ProfileApiClient {
  async fetchProfile(userId: string, signal?: AbortSignal): Promise<UserProfile> {
    const res = await fetch(`/api/profiles/${userId}`, { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const parsed = parseUserProfileDto(await res.json());
    if (!parsed.ok) throw new Error(`Malformed API response: ${parsed.error}`);
    return parsed.data;
  }
}
```

```tsx
// features/profile/ui/ProfileCard.tsx
// Presentational UI ONLY — zero Zod imports
export interface ProfileCardProps {
  username: string;
  email: string;
  role: string;
}

export function ProfileCard({ username, email, role }: ProfileCardProps) {
  return (
    <article className="rounded-lg border p-4">
      <h3 className="font-semibold text-slate-900">{username}</h3>
      <p className="text-sm text-slate-600">{email}</p>
      <span className="mt-2 inline-block rounded bg-slate-100 px-2 py-0.5 text-xs">{role}</span>
    </article>
  );
}
```

---

## 4. Key API Reference

| Export / Method / Type | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `z.object({ ... })` | Defines typed object schema | `domain/` | Use `z.email()`, `z.uuid()` top-level formats in v4 |
| `z.infer<typeof schema>` | Extracts static TypeScript type | `domain/` | Eliminates duplicate interface definitions |
| `schema.safeParse(input)` | Non-throwing validation result | `domain/` / `api/` | Returns `{ success: true, data }` or `{ success: false, error }` |
| `z.compile(schema)` | Pre-compiles fast validator (v4) | `domain/` | Speeds up high-throughput parsing |
| `z.coerce.number()` / `z.coerce.date()` | Coerces string inputs (URL/form) | `domain/` | Ideal for query params and `<input>` strings |
| `{ error: '...' }` | Unified v4 error customization | `domain/` | Replaces mixed `message` / `invalid_type_error` in v3 |

---

## 5. Gotchas & Common Mistakes

- **Calling `schema.parse()` inside React render:** Throws an uncaught `ZodError` on malformed input, crashing to the nearest Error Boundary. Always use `safeParse()` or form resolvers.
- **Duplicating TypeScript interfaces alongside Zod schemas:** Leads to type/runtime drift. Derive types with `z.infer<typeof schema>`.
- **Omitting `path` in `.refine()`:** Cross-field errors (like password mismatch) attach to the form root instead of the target input field unless `path: ['confirmPassword']` is set.
- **Validating in `ui/` components:** Keep schemas in `domain/`, resolver wiring in `model/`, and DTO checks in `api/`.

---

## 6. Layer Fit & Replaceability

Zod belongs strictly in **`domain/`** (schemas, `z.infer` types, pure `safeParse` helpers) and is consumed at boundaries by **`api/`** (DTO validation) and **`model/`** (`zodResolver`). `ui/` components never import `zod`. Because `domain/` exposes plain TypeScript types and `{ ok, data } | { ok, error }` results, you can swap Zod for Valibot or ArkType inside `domain/` without touching `ui/` or `state/`.

---

## 7. Official Links & Further Reading

- [Official Docs (zod.dev)](https://zod.dev/)
- Deep dive in this track: [Forms in React](../06-forms/README.md) & [TypeScript with React](../04-typescript-with-react/README.md)
