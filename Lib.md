# Lib

`src/lib/` holds the two things every layer shares and that belong to no layer: the database client and the error class. The test for putting something here is that it has no HTTP in it and no catalogue logic in it.

## `prisma.ts` — one client for the whole process

```ts
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client.js";

try {
  process.loadEnvFile();
} catch {
  // no .env in production — the platform supplies the environment
}

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error("DATABASE_URL is not set");
}

const adapter = new PrismaPg({ connectionString });

export const prisma = new PrismaClient({ adapter });
```

**`process.loadEnvFile()`.** Built into Node since 20.12: reads `.env` from the working directory and copies its lines into `process.env`. It throws if the file doesn't exist, which is exactly the situation in production, where the platform injects the variables directly and there is no file. The empty `catch` says "that's fine". This replaces the `dotenv` package.

**Why check `DATABASE_URL` by hand.** `process.env.X` is typed `string | undefined`, and the adapter wants a `string`. Rather than asserting with `!`, the code checks and throws a written error at startup. A missing variable then fails in one obvious line instead of as a socket error on the first query.

**The adapter.** Prisma 7 removed its Rust query engine; the client talks to Postgres through an ordinary JavaScript driver that you hand to the constructor. `PrismaPg` wraps the `pg` driver and owns a **connection pool**. `new PrismaClient()` with no adapter throws.

**Why exactly one instance.** Every `PrismaClient` opens its own pool. Creating one per request would open a pool per request and exhaust Postgres's `max_connections` under load. Exporting a single `prisma` from this module means every importer shares one pool. In ESM a module is evaluated once, so `import { prisma }` from ten files gives ten references to the same object: the module system is the singleton.

**Where the generated client comes from.** `../generated/prisma/client.js` is written by `npx prisma generate` from `prisma/schema/` and is gitignored. A fresh clone must run `prisma generate` before the first build. This is the file that defines `prisma.movie.findMany(...)` and every type the services rely on.

## `httpError.ts` — the error we raise on purpose

```ts
export class HttpError extends Error {
  readonly status: number;
  readonly code: string;

  constructor(status: number, code: string, message: string) {
    super(message);
    this.status = status;
    this.code = code;
  }
}
```

**What it's for.** Anywhere in route or controller code that needs to say "this request fails with status X", the mechanism is this class and nothing else: `throw new HttpError(404, "NOT_FOUND", "Movie not found")` in an `async` controller, or `next(new HttpError(...))` in plain middleware. The error handler (see [Middleware](Middleware)) recognises it with `instanceof` and uses its fields to build the response. Because there is no other way to produce a 4xx, every 4xx looks the same.

**Syntax, line by line.**

- `class HttpError extends Error`: inherits from the built-in `Error`, so it has a `message` and a `stack`, and works with `throw`, `try/catch` and `instanceof` like any other error.
- `readonly status: number;`: declares a field that can be set in the constructor and never changed afterwards. TypeScript enforces the `readonly`; at runtime it is a normal property.
- `super(message)`: calls `Error`'s constructor with the message. In a subclass this must run before `this` is touched.
- `this.status = status;`: stores the argument on the instance.

Every line is plain JavaScript with a type annotation on it. TypeScript has a shorthand (`constructor(readonly status: number, ...)`) that does the declaration and assignment in one place. It was not used here because it is a TypeScript-only feature and the explicit form is easier to explain.

**Why a `code` as well as a status.** `status` is for HTTP: browsers, caches and proxies understand `404`. `code` is for the client's code: `"NOT_FOUND"`, `"VALIDATION_ERROR"` and `"INTERNAL_ERROR"` are stable strings a frontend can `switch` on without parsing a human sentence. The `message` is free to change wording; the `code` is not.

**Why one class, not a subclass per status.** `NotFoundError`, `BadRequestError` and friends would each be a class used in one place. A status and a code as constructor arguments express the same thing with no extra files.

**The error handler's `instanceof` check depends on this being a class.** `err instanceof HttpError` is true only for objects created by `new HttpError(...)`, which is what lets the handler tell "an error we raised, safe to show" from "an error something else raised, log it and hide it".
