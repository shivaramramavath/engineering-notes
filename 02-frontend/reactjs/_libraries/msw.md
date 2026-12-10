# Mock Service Worker / MSW (`msw`)

- **Category**: Testing & API Mocking
- **Package**: `msw`
- **Version tested**: `2.6+` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `api/` (test & dev transport-layer mocks)

---

## 1. Purpose & When to Use (and Not Use)

MSW v2 intercepts HTTP (and GraphQL/WebSocket) requests at the network transport layer — via a Service Worker in browsers and Node.js request interceptors in Vitest — without monkey-patching `fetch` or Axios. The exact same handler definitions work across Vitest integration tests, local development, and Playwright/Storybook.

**Use MSW when:**
- Testing `api/` HTTP clients (`HttpApiClient`) and container integration flows (`<FeatureContainer />`) against realistic HTTP status codes, headers, and error payloads.
- Developing frontend features locally before the backend endpoint is deployed.

**Do NOT use MSW when:**
- Unit-testing pure `domain/` functions or `ui/` presentational components — `domain/` has no network calls, and `ui/` receives props with zero providers.
- Unit-testing `model/` view-model hooks where an in-memory fake `ApiClient` interface implementation is faster and simpler than HTTP serialization.

---

## 2. Installation & Setup

```bash
npm install -D msw
```

For browser dev mode, generate the Service Worker once:

```bash
npx msw init public/ --save
```

Configure the Node/Vitest server in `src/test/mswServer.ts` and `src/test/setupTests.ts`:

```ts
// src/test/setupTests.ts
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server } from './mswServer';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## 3. Minimal Layered Example

MSW tests your real `api/` HTTP adapter (`HttpUserApiClient`) without touching `ui/` or monkey-patching `fetch`:

```ts
// features/users/api/userApiClient.ts
export interface UserDto {
  id: string;
  name: string;
}

export interface UserApiClient {
  listUsers(signal?: AbortSignal): Promise<UserDto[]>;
  createUser(input: { name: string }): Promise<UserDto>;
}

export class HttpUserApiClient implements UserApiClient {
  async listUsers(signal?: AbortSignal): Promise<UserDto[]> {
    const res = await fetch('/api/users', { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json() as Promise<UserDto[]>;
  }

  async createUser(input: { name: string }): Promise<UserDto> {
    const res = await fetch('/api/users', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(input),
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json() as Promise<UserDto>;
  }
}
```

```ts
// features/users/api/userHandlers.ts
import { HttpResponse, http } from 'msw';

export const userHandlers = [
  http.get('/api/users', () =>
    HttpResponse.json([
      { id: '1', name: 'Alice' },
      { id: '2', name: 'Bob' },
    ]),
  ),
  http.post('/api/users', async ({ request }) => {
    const body = (await request.json()) as { name: string };
    return HttpResponse.json({ id: '3', name: body.name }, { status: 201 });
  }),
];
```

```ts
// features/users/api/userApiClient.test.ts
import { HttpResponse, http } from 'msw';
import { describe, expect, it } from 'vitest';
import { server } from '../../../test/mswServer';
import { HttpUserApiClient } from './userApiClient';

describe('HttpUserApiClient', () => {
  it('fetches users from /api/users', async () => {
    const client = new HttpUserApiClient();
    const users = await client.listUsers();
    expect(users).toHaveLength(2);
    expect(users[0].name).toBe('Alice');
  });

  it('throws on 500 error', async () => {
    server.use(
      http.get('/api/users', () => new HttpResponse(null, { status: 500 })),
    );
    const client = new HttpUserApiClient();
    await expect(client.listUsers()).rejects.toThrow('HTTP 500');
  });
});
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `http.get()`, `http.post()` | Request matcher & handler | `api/` (mocks) | Replaces legacy MSW v1 `rest.get()` |
| `HttpResponse.json(body, init)` | Constructs JSON response | `api/` (mocks) | Replaces v1 `res(ctx.json(...))` |
| `delay(ms)` | Simulates network latency | `api/` (mocks) | Useful for testing loading skeletons and abort signals |
| `setupServer(...handlers)` | Node.js / Vitest interceptor | `test/` | Import from `msw/node` |
| `setupWorker(...handlers)` | Browser Service Worker | `mocks/` | Import from `msw/browser` |
| `server.use(...overrides)` | Per-test handler override | `*.test.ts` | Always pair with `server.resetHandlers()` in `afterEach` |

---

## 5. Gotchas & Common Mistakes

- **Forgetting `server.resetHandlers()` in `afterEach`:** Per-test `server.use(...)` overrides leak into later tests, causing flaky failures.
- **Setting `onUnhandledRequest: 'bypass'` in CI:** Unmocked requests silently hit real URLs or fail unpredictably. Use `onUnhandledRequest: 'error'` in tests.
- **Using MSW v1 syntax (`rest.get`, `res`, `ctx`):** Removed in MSW v2; always use `http.get` and `HttpResponse.json`.
- **Mocking `fetch` with `vi.fn()` alongside MSW:** Masks header serialization, `AbortSignal` handling, and real status parsing. Let `HttpApiClient` run real `fetch` and let MSW intercept at the transport layer.

---

## 6. Layer Fit & Replaceability

MSW lives at the **outer edge of `api/`** (contract tests for `Http*ApiClient` and container integration tests). Because `model/` depends on an `ApiClient` interface rather than `fetch` directly, unit tests for `model/` can use a fast in-memory `FakeApiClient`, while `api/` contract tests use MSW to verify real HTTP serialization. Swapping MSW for another mock server or real staging API requires zero changes to `domain/`, `model/`, `state/`, or `ui/`.

---

## 7. Official Links & Further Reading

- [Official Docs (mswjs.io)](https://mswjs.io/docs/)
- Deep dive in this track: [Testing & Debugging](../18-testing-and-debugging/README.md) & [API Integration](../11-api-integration/README.md)
