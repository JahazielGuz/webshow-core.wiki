# Controllers and Routes

## What each layer does

| Layer | File | Job | Knows about |
| --- | --- | --- | --- |
| route | `routes/catalogueRoutes.ts` | map a method and path to a controller function | Express |
| controller | `controllers/catalogueController.ts` | pull inputs off `req`, validate them, call the service, pick a status, `res.json` | Express, zod, the service |
| service | `services/catalogueService.ts` | run the database queries, return plain data | Prisma, the response types |

A controller is not a class. Express has no controller concept at all; a "controller" is a function with the `(req, res)` signature, and a controller module is a file that exports several of them. Classes would need `this` binding on every route or a dependency-injection framework, and these functions hold no state, so there is nothing for a class to hold. If a dependency ever needs swapping (a fake service in a unit test), the step is a factory function `createCatalogueController(service)` returning the same four functions.

## `catalogueRoutes.ts`

```ts
import { Router } from "express"
import * as catalogueController from "../controllers/catalogueController.js"

export const catalogueRoutes = Router();

catalogueRoutes.get("/genres", catalogueController.listGenres)
catalogueRoutes.get("/browse", catalogueController.browse)
catalogueRoutes.get("/movies", catalogueController.listMovies);
catalogueRoutes.get("/movies/:id", catalogueController.getMovie);
```

**`Router()`** creates a mini-application: it has its own stack of routes and is mounted into the main app with `app.use(catalogueRoutes)`. Mounting it with no path prefix means its routes are absolute (`/genres`, not `/api/genres`).

**`.get(path, handler)`** registers a handler for `GET` requests to that path. The handler is a reference to the controller function, not a call: `catalogueController.listGenres`, no parentheses. Express calls it later, per request.

**`:id`** is a path parameter. `/movies/:id` matches `/movies/anything-without-a-slash` and puts that segment on `req.params.id`. `/movies` and `/movies/:id` don't collide: the first matches exactly `/movies`, the second needs a second segment.

**`import * as catalogueController`** is a namespace import: every export of the file becomes a property of one object, so the routes read `catalogueController.listGenres` and there is no list of names to keep in sync.

## `catalogueController.ts`

```ts
import type { Request, Response } from "express";
import { z } from "zod";
import * as catalogueService from "../services/catalogueService.js"
import { HttpError } from "../lib/httpError.js"

const moviesQuery = z.object({
  genre: z.string().optional(),
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().positive().max(50).default(20),
})

const movieParams = z.object({
  id: z.uuid()
})

export async function listGenres(_req: Request, res: Response) {
  const items = await catalogueService.listGenres();
  res.json({ items });
}

export async function browse(_req: Request, res: Response) {
  const rows = await catalogueService.browse();
  res.json({ rows })
}

export async function listMovies(req: Request, res: Response) {
  const { genre, page, limit } = moviesQuery.parse(req.query);
  const result = await catalogueService.listMovies(genre, page, limit);
  res.json(result)
}

export async function getMovie(req: Request, res: Response) {
  const { id } = movieParams.parse(req.params);
  const movie = await catalogueService.getMovie(id);

  if (!movie) {
    throw new HttpError(404, "NOT_FOUND", "Movie not found");
  }

  res.json(movie)
}
```

### The schemas

`moviesQuery` and `movieParams` are **zod schemas**: declarations of what valid input looks like, defined once at the top of the file because this is the only file that uses them.

- `z.object({ ... })` — an object with these keys; unknown keys are ignored.
- `z.string().optional()` — a string, or absent. `genre` is `string | undefined` after parsing.
- `z.coerce.number()` — query strings arrive as text (`"20"`), so `coerce` converts with `Number()` before the checks run. `"abc"` becomes `NaN`, which then fails the number check.
- `.int().positive()` — whole numbers greater than zero. `1.5`, `0` and `-1` all fail.
- `.max(50)` — the cap on `limit`. `51` fails.
- `.default(20)` — the value to use when the key is absent. Defaults apply before coercion, so a missing `page` becomes `1` without going through `Number()`.
- `z.uuid()` — a string in UUID format. A non-UUID fails before it can reach Postgres, which would otherwise throw on an invalid `uuid` value and surface as a 500.

### `.parse()` throws, and that is the design

`moviesQuery.parse(req.query)` returns a typed object (`{ genre: string | undefined; page: number; limit: number }`) when the input is valid and **throws a `ZodError`** when it isn't. The controller does not catch it. The throw rejects the `async` function's promise, Express 5 hands the rejection to the error middleware, and the `ZodError` branch there turns it into a 400 (see [Middleware](Middleware)). One place formats validation errors; controllers only state what valid input is.

One Express 5 detail: `req.query` is a getter, so the Express 4 habit of writing `req.query = parsed` throws at request time. The parsed values live in a local instead: `const { genre, page, limit } = moviesQuery.parse(req.query);` is object destructuring, three named variables from one call.

### The four handlers

Each one follows the same three lines: get inputs, await the service, send. The `await` is always its own statement with a named result (`const items = await ...`), never nested inside `res.json(...)`, so the point where the function pauses is visible and the value has a name. `{ items }` is shorthand for `{ items: items }`.

- **`listGenres`** and **`browse`** take no input. They await the service and wrap the result in the envelope the API promises: `{ items }` and `{ rows }`.
- **`listMovies`** parses the query, passes the three values to the service as plain arguments, and sends the service's result as-is, because the service already returns the `{ items, page, limit, total, hasMore }` envelope.
- **`getMovie`** parses `req.params`, awaits the service, and if the result is `null` **throws** `new HttpError(404, "NOT_FOUND", "Movie not found")`. Throwing inside an `async` handler is enough: Express 5 routes the rejection to the error middleware, which sends the 404 JSON. No `try`/`catch`, no `next` parameter, no `return res.status(404)...`.

`_req` with an underscore means "this parameter exists because the signature requires it, and this function doesn't read it".

### Why validation lives here and not in the service

The service receives `genre: string | undefined, page: number, limit: number`, already typed and already checked. It never sees a query string and never has to defend itself. The controller is the boundary between the outside world (text in a URL) and the inside (typed values), and the boundary is where checking belongs.

## What the frontend calls

| Endpoint | Controller | Returns |
| --- | --- | --- |
| `GET /genres` | `listGenres` | `{ items: Genre[] }` |
| `GET /browse` | `browse` | `{ rows: [{ genre, movies: MovieSummary[] }] }` |
| `GET /movies?genre=&page=&limit=` | `listMovies` | `{ items: MovieSummary[], page, limit, total, hasMore }` |
| `GET /movies/:id` | `getMovie` | `Movie`, or 404 |

Every error, whatever the status, is `{ error: { code, message } }`.

## `authRoutes.ts`

```ts
export const authRoutes = Router();

authRoutes.post("/auth/register", authController.register);
authRoutes.post("/auth/login", authController.login);
authRoutes.post("/auth/refresh", authController.refresh);
authRoutes.post("/auth/logout", authController.logout);
authRoutes.get("/auth/me", requireUser, authController.me);

// Where other services look for the public key, so they can verify an access token without
// calling this service or sharing a secret with it
authRoutes.get("/.well-known/jwks.json", authController.jwks);
```

**Why these are `POST` and the catalogue's are `GET`.** A GET is meant to be safe and repeatable: caches, prefetchers and browsers may replay one without being asked. Registering, signing in, refreshing and signing out all change state, and a password has no business in a URL where it would land in logs and history. `/auth/me` reads, so it is a GET.

**The middleware argument.** `authRoutes.get("/auth/me", requireUser, authController.me)` registers two handlers for one path. Express runs them left to right and only reaches the controller if `requireUser` calls `next()`. This is how a single route is protected without the controller knowing anything about tokens.

**`/.well-known/` is a reserved prefix** defined by RFC 8615: a fixed place where a client can look for metadata about a host without being told where it is. JWKS at `/.well-known/jwks.json` is the convention every off-the-shelf verifier already knows, which is the whole reason to use it.

## `authController.ts`

### The schemas

```ts
const credentials = z.object({
  email: z.email().max(254),
  // Long enough to be worth hashing, capped so nobody can post a megabyte to burn our CPU
  password: z.string().min(8).max(200),
});

const registration = credentials.extend({
  displayName: z.string().trim().min(1).max(60),
});

const refreshBody = z.object({
  refreshToken: z.string().min(1),
});
```

**`.extend()`** builds the registration schema from the credentials one, so email and password rules are written once and cannot drift apart.

**The maximum on password is a denial-of-service control.** Argon2 deliberately costs memory and time, so an endpoint that hashes whatever arrives will happily hash a one-megabyte string on every request. 254 on email is the longest address SMTP permits.

**`.trim()` inside the schema** means the parsed value is already trimmed when the controller reads it, so a name of three spaces fails `min(1)` rather than being stored as blank.

### The handlers

```ts
export async function register(req: Request, res: Response) {
  const { email, password, displayName } = registration.parse(req.body);
  const result = await authService.register(email, password, displayName);
  res.status(201).json(result);
}

export async function logout(req: Request, res: Response) {
  const { refreshToken } = refreshBody.parse(req.body);
  await authService.logout(refreshToken);
  res.status(204).end();
}

export async function me(_req: Request, res: Response) {
  const user = await authService.findUser(res.locals.userId);

  // The token verified but its user is gone, so the token is worthless
  if (user === null) {
    throw new HttpError(401, "UNAUTHENTICATED", "Please sign in again");
  }

  res.json({ user });
}
```

**`201` for register, `204` for logout.** 201 says a resource was created; 204 says "done, and there is deliberately no body", which is why it ends with `.end()` rather than `.json()`.

**`me` reads `res.locals.userId`, never `req.body` or a param.** `res.locals` is Express's per-request scratch space, and the only thing that writes this field is `requireUser` after a signature check. A controller that read the id from the request would let anyone ask about anyone.

**Why `me` can still answer 401.** A valid signature proves the token was minted here and has not expired. It does not prove the account still exists, because the token was signed before the row was deleted. The database has the final say.
