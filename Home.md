# webshow-core

How the code in this repository works: what each file does, what the syntax means, and which pattern it follows. Written for someone who has to explain every line.

| Page | Covers |
| --- | --- |
| [Middleware](Middleware) | the Express stack: `express.json()`, `notFound`, `errorHandler`, `requireUser`, and how Express decides what runs |
| [Controllers and Routes](Controllers-and-Routes) | `catalogueRoutes`, `catalogueController`, `authRoutes`, `authController`: paths, zod validation, and how a request reaches a service |
| [Services](Services) | `catalogueService` and `authService`: the Prisma queries, the tables behind them, and the response types |
| [Lib](Lib) | `prisma.ts`, `httpError.ts`, `password.ts` and `tokens.ts`: what every layer shares |

## Source tree

```
src/
  index.ts                     reads PORT and calls app.listen — the only file that does either
  app.ts                       createApp(): builds the Express app; declares GET /health inline
  lib/
    prisma.ts                  one PrismaClient for the whole process
    httpError.ts               the error class for every failure we raise on purpose
    password.ts                argon2id hashing, and the parameters it uses
    tokens.ts                  signs and checks access tokens, mints refresh tokens
  middleware/
    notFound.ts                turns "nothing matched" into a 404 HttpError
    errorHandler.ts            turns any error into a JSON response
    requireUser.ts             the gate on /auth/me: verifies the bearer token
  types/
    catalogue.ts               the four response shapes the API promises
    auth.ts                    the user and token shapes the auth endpoints return
  services/
    catalogueService.ts        the database queries; the only file that imports Prisma
    authService.ts             registering, signing in, rotating and revoking
  controllers/
    catalogueController.ts     validates inputs, calls the service, sends JSON
    authController.ts          validates credentials, calls the service, sends JSON
  routes/
    catalogueRoutes.ts         maps the four paths to controller functions
    authRoutes.ts              maps the five /auth paths and the JWKS path
```

## `app.ts`

```ts
import express from "express";
import { authRoutes } from "./routes/authRoutes.js";
import { catalogueRoutes } from "./routes/catalogueRoutes.js";
import { notFound } from "./middleware/notFound.js";
import { errorHandler } from "./middleware/errorHandler.js";

export function createApp() {
  const app = express();

  app.use(express.json());

  app.get("/health", (_req, res) => {
    res.json({ status: "ok", uptime: process.uptime() });
  });

  // custom routes
  app.use(authRoutes);
  app.use(catalogueRoutes);

  // error code middleware
  app.use(notFound);
  app.use(errorHandler);

  return app;
}
```

## The life of a request

1. Node hands the request to Express (`app.listen` in `index.ts`).
2. Express walks the stack built in `createApp()`, in registration order: `express.json()` → `GET /health` → `authRoutes` → `catalogueRoutes` → `notFound` → `errorHandler`.
3. The first entry whose method and path match runs. A route handler responds and the walk stops.
4. If nothing matched, `notFound` (which matches everything) runs and calls `next(err)` with a 404 `HttpError`.
5. Any `next(err)`, thrown error, or rejected `async` handler skips straight to `errorHandler`, which writes `{ error: { code, message } }` with the right status.

**Layering rule: routes → controllers → services.** Only services import Prisma. Services never see `req` or `res`. `/health` is the one route that skips the layers: it reads nothing and will never grow, so it lives inline in `app.ts`.

## Conventions

- **ESM with `moduleResolution: "nodenext"`.** Relative imports end in `.js` even though the files are `.ts`. TypeScript does not rewrite import specifiers and Node's resolver does no guessing, so the specifier names the file that will exist at runtime.
- **`verbatimModuleSyntax` is on.** Anything that is only a type (`Request`, `Response`, `NextFunction`, our own `Genre`) is imported with `import type`, so it disappears from the emitted JavaScript.
- **Folder is the role, file is the name.** `services/catalogueService.ts`, `middleware/errorHandler.ts`, `lib/httpError.ts`. The file is named after what it exports, in camelCase.
- **Every `await` is its own statement.** `const items = await catalogueService.listGenres();` then `res.json({ items })`, never `res.json(await ...)`. The pause is visible and the value has a name.
- **One error shape, always.** `{ "error": { "code": "NOT_FOUND", "message": "Movie not found" } }`.

## How signing in works

The pieces live in four folders, so here is the whole path in one place. The detail is on the pages linked from each step.

1. **Registering.** `POST /auth/register` → [`authController`](Controllers-and-Routes) validates the body with zod → [`authService`](Services) hashes the password with [argon2id](Lib) and inserts a `User`, letting the unique index decide whether the address was taken.
2. **Two tokens come back.** A fifteen-minute **access token**, an Ed25519 JWT signed in [`tokens.ts`](Lib), and a thirty-day **refresh token**, a random string whose SHA-256 is stored as a `Session` row. The plaintext is returned once and never stored.
3. **Using it.** The caller sends `Authorization: Bearer <access token>`. [`requireUser`](Middleware) checks the signature, the issuer, the audience and the expiry, then puts the user id in `res.locals` for the controller.
4. **Staying signed in.** When the access token expires, `POST /auth/refresh` spends the refresh token and issues a new pair. A token presented twice means a copy is loose, so [every session that user has is revoked](Services).
5. **Signing out.** `POST /auth/logout` revokes the refresh token. The access token keeps working until it expires, which is the price of a token that verifies without a database call.
6. **Other services.** `GET /.well-known/jwks.json` publishes the public key, so a future `recs-service` can verify an access token without calling this one and without being able to mint one.

**The one rule to remember:** a password hash never leaves `authService`, in any shape. Every response is built from `userSelect`, which does not include it.
