# Project Setup

The baseline Node.js backend every later chapter builds on: Express for HTTP, MongoDB for accounts, Redis for sessions and temporary tokens. Get this skeleton right once and each auth feature becomes "add a service, a route and a middleware".

**Prerequisites:** Node.js 20+, npm, basic Express and async/await.

---

## Install

```text
mkdir server && cd server
npm init -y
npm pkg set type=module

npm i express mongoose redis argon2 jsonwebtoken cookie-parser cors helmet zod
```

`"type": "module"` enables `import` syntax, which all examples in this repo use.

Run with Node's built-in env loading (no `dotenv` needed, see [env-and-secrets.md](./01-env-and-secrets.md)):

```text
{
  "scripts": {
    "dev": "node --watch --env-file=.env src/server.js",
    "start": "node src/server.js"
  }
}
```

---

## Folder layout

```text
src/
├── app.js            # builds the Express app (no listen)
├── server.js         # connects DBs, then listens
├── config/           # env, db, redis
├── models/           # Mongoose schemas
├── routes/           # URL → controller wiring only
├── controllers/      # parse request, call services, send response
├── services/         # business logic (password, token, session, mfa...)
├── middleware/       # authenticate, rate-limit, validate, error-handler
└── utils/            # crypto helpers, cookies, logger
```

| Layer | Knows about | Should not |
|---|---|---|
| route | paths, middleware order | contain logic |
| controller | `req` / `res` | talk to Redis or Mongo directly |
| service | Mongo, Redis, crypto | touch `req` / `res` |

Keeping `req`/`res` out of services is what makes token and session logic testable and reusable (for example, password reset calls the same session-revocation service as logout-all).

---

## app.js vs server.js

Split them. Tests import `app` without opening a port or a database connection.

```pseudo
// src/app.js

const app = HttpRouter();

app.use(helmet());
app.use(cors({ origin: Config.get(FRONTEND_URL, credentials: true }));
app.use(HttpRouter.json());
app.use(cookieParser());

app.use("/api/auth", authRoutes);

app;
```

The mount path `/api/auth` matters: the refresh cookie is scoped to `/api/auth/refresh` (see the cookie chapter), so the route must really live there.

```pseudo
// src/server.js

CALL connectMongo();
CALL connectRedis();

app.listen(Config.get(PORT || 4000);
```

```pseudo
// src/config/db.js

const connectMongo = () => mongoose.connect(Config.get(MONGODB_URI);
```

```pseudo
// src/config/redis.js

const redis = createClient({ url: Config.get(REDIS_URL });

redis.on("error", (err) => LOG("Redis error:", err.message));

const connectRedis = () => redis.connect();
```

Fail fast: if either database is unreachable at boot, the process should exit rather than serve requests that can't authenticate anyone.

---

## Middleware order

Order is behavior in Express:

```text
helmet → cors → body parser → cookie parser → (rate limit) → routes → error handler
```

- Without `cookieParser()`, `req.cookies` is `undefined` and refresh silently fails.
- Without `express.json()`, `req.body` is `undefined`.
- The error handler must be registered **last**.

Behind a reverse proxy or load balancer, set `app.set("trust proxy", ...)` correctly, otherwise `req.ip` is the proxy's address and IP-based rate limiting treats all users as one.

---

## Common mistakes

| Symptom | Cause |
|---|---|
| `Cannot use import statement outside a module` | Missing `"type": "module"` |
| Redis commands throw "client is closed" | Forgot `await redis.connect()` |
| Browser blocks requests with credentials | `cors` origin is `*` or missing `credentials: true` |
| `req.cookies` is undefined | `cookie-parser` not registered, or registered after routes |
| Tests hang after finishing | `app.listen` called inside `app.js` |

---

## Quick summary

- Split `app.js` (build) from `server.js` (connect + listen).
- Routes wire, controllers translate HTTP, services hold logic.
- Connect MongoDB and Redis before listening.
- Middleware order matters; the error handler goes last.

**Next:** [env-and-secrets.md](./01-env-and-secrets.md)