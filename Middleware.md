# Middleware

## What middleware is

In Express, everything is a function of the shape `(req, res, next)`. `app.use(fn)` and `app.get(path, fn)` push those functions onto a list, the **stack**, in the order you call them. For every request, Express walks the stack from the top and runs each entry whose path and method match. Each function then does one of two things:

- **responds** (`res.json(...)`, `res.send(...)`) — the walk stops; nothing after it runs for this request
- **calls `next()`** — the walk continues to the next matching entry

That is the entire mechanism. There is no registry of "404 handlers" or "error handlers" that Express consults. There is a list and a pointer.

`createApp()` builds this stack:

```ts
app.use(express.json());      // 1  parse JSON bodies (matches every request)
app.get('/health', ...);      // 2  matches GET /health only
app.use(catalogueRoutes)      // 3  a router: matches the four catalogue routes
app.use(notFound);            // 4  matches every request that got this far
app.use(errorHandler);        // 5  runs only after next(err)
```

A router (`Router()`) is itself middleware. When a request enters it and none of its routes match, the router calls `next()` internally and the walk continues to entry 4.

## `express.json()`

Built-in middleware that reads a request body with `Content-Type: application/json`, parses it, and puts the result on `req.body`. For any other content type, or no body at all, it does nothing and calls `next()`. Every endpoint today is a `GET` with no body, so it currently has no work to do. It is mounted now so the first `POST` doesn't have to remember it.

## `notFound` — a 404 by position

```ts
import type { Request, Response, NextFunction } from "express";
import { HttpError } from "../lib/httpError.js";

export function notFound(req: Request, res: Response, next: NextFunction) {
  next(new HttpError(404, "NOT_FOUND", `No route for ${req.method} ${req.path}`));
}
```

**How it only runs for unknown paths.** It knows nothing about paths. `app.use(notFound)` with no path argument means "matches every request", and it is registered after every route. A request for `GET /health` matches entry 2, which responds, and the walk stops before reaching `notFound`. A request for `GET /nope` matches nothing above, so the walk continues to the first entry that matches everything, which is `notFound`. A `POST /health` lands here too, because entry 2 matches `GET` only. The name is just a name; the position is what makes it a 404 handler. If a route handler ever called `next()` after responding, `notFound` would run for that request as well.

**Is relying on position safe?** Yes; it is what the Express documentation prescribes, and the routes above rely on the same ordering rule (`/movies/:id` after `/movies`). The failure mode is loud, not silent: a router mounted below `notFound` returns 404 for every one of its routes on the first request. Keeping every `app.use` inside `createApp()` means the whole order is visible in one place.

**Why it calls `next(err)` instead of responding.** It could do `res.status(404).json(...)` itself. Handing an `HttpError` to `next()` means the 404 goes through the same code as every other error, so there is exactly one place that decides what an error body looks like. Two places drift.

**Why not `app.get("*", ...)`.** That was the Express 4 idiom. Express 5 upgraded its path matcher (path-to-regexp v8), where a bare `*` is no longer valid and throws at startup. A pathless `app.use` after the routers does the same job with no pattern at all.

**Syntax.** `import type { Request, ... }`: these three names are TypeScript types only; with `verbatimModuleSyntax` on, importing them as values would leave a runtime import of something that doesn't exist. The backtick string is a template literal: `${req.method}` and `${req.path}` are interpolated into it. `res` is declared because the middleware signature has three parameters, even though this function never touches it.

## `errorHandler` — selected by arity

```ts
import type { Request, Response, NextFunction } from "express";
import { ZodError } from "zod";
import { HttpError } from "../lib/httpError.js";

export function errorHandler(err: unknown, _req: Request, res: Response, next: NextFunction) {
  if (res.headersSent) {
    next(err);
    return;
  }

  if (err instanceof HttpError) {
    res.status(err.status).json({ error: { code: err.code, message: err.message }});
    return;
  }

  if (err instanceof ZodError) {
    const message = err.issues.map((issue) => `${issue.path.join(".")}:${issue.message}`).join("; ")
    res.status(400).json({ error: { code: "VALIDATION_ERROR", message }});
    return;
  }

  console.error(err);
  res.status(500).json({ error: { code: "INTERNAL_ERROR", message: "Something went wrong"}});
}
```

**How Express knows this one handles errors.** By counting its parameters. A function declared with exactly four (`err, req, res, next`) is an error handler; anything else is normal middleware. Once anyone calls `next(err)` with an argument, or a handler throws, Express skips every normal entry in the stack and runs only the four-parameter ones, in order. That is why the trailing `next` must stay even though most branches don't use it: remove it and the function has three parameters, Express treats it as ordinary middleware, and errors fall through to Express's built-in handler, which renders an HTML stack trace.

**Why it's mounted last.** Error handlers run in registration order too. Mounting it before the routers would mean an error thrown in a route has no error handler after it.

**How errors get here.** Three ways, all ending in the same place:

1. `next(err)`, which is what `notFound` does.
2. A synchronous `throw` inside a handler. Express catches it and calls `next(err)`.
3. An `async` handler whose promise rejects. Express 5 watches the returned promise and calls `next(err)` if it rejects. Express 4 did not: an `async` handler that threw left the request hanging until the client gave up, which is why Express 4 code is full of `asyncHandler(fn)` wrappers. Do not add one here. The limit to remember: only the promise the handler **returns** is covered. A rejection inside a `setTimeout` callback, or a promise fired without `await`, still escapes, and Node 24 exits the process on an unhandled rejection. Rule: `await` everything inside the handler.

**The branches, in order. The order matters, and every branch ends with `return;` so the ones below it don't also run.**

*`res.headersSent`.* A response goes out in two stages: status line and headers first, then the body. Once the headers have left the socket the status is frozen; `res.status(500)` can't change what the client already received, and writing a second response makes Node throw "Cannot set headers after they are sent", a new error on top of the original. So if the response is already partly on the wire, give up on it: `next(err)` passes the error to the next error handler. We have none, so it reaches Express's built-in final handler, which sees the headers are sent and closes the connection. The client gets a truncated response instead of hanging. When does this happen? A handler that calls `res.json()` and then throws, or a streamed body that fails halfway. Every response here is one `res.json()` call, so this branch almost never fires. It's four lines that turn "crash while handling a crash" into a clean close, and it is the guard from the Express documentation.

*`err instanceof HttpError`.* An error we raised on purpose (see [Lib](Lib)). It carries its own status and code, and its message was written by us, so it is safe to send to the client. A missing `return;` here is the bug to watch for: the 404 would be sent, execution would fall through to the bottom, and the handler would try to send a 500 on the same response, which throws `ERR_HTTP_HEADERS_SENT` into the server log on every 404.

*`err instanceof ZodError`.* Validation failed on a query or path parameter (see [Controllers and Routes](Controllers-and-Routes)). zod collects every problem into `err.issues`, an array of `{ path, message, ... }`. The `.map(...)` turns each issue into a string such as `limit:Too big: expected number to be <=50`; `issue.path` is an array of keys (`["limit"]`), joined with `.` in case of nesting; `.join("; ")` glues the strings into one message. Status 400: the client sent something wrong.

*Everything else.* A Prisma error, a bug, a `TypeError`: anything we did not raise. The client gets a fixed generic message and a 500. The real error goes to `console.error`, stack and all, so it is in the server log. This is deliberate. An arbitrary error's message is untrusted output: a Prisma error's text includes the failing query and column names, and a client should never see that.

**Syntax.** `err: unknown`, not `any`. `unknown` means "could be anything, and TypeScript won't let you touch it until you check what it is". That is why every branch starts with `instanceof`: each check narrows `err` to that class, so `err.status` and `err.issues` are typed on the lines that use them. `if (...) { ...; return; }` chains read top to bottom like a decision list.

## The one shape

Whatever the status, an error body is always:

```json
{ "error": { "code": "NOT_FOUND", "message": "Movie not found" } }
```

`code` is a short machine-readable string a client can `switch` on; `message` is for a human reading the response. The `error` envelope means a client can test `if (body.error)` without looking at the status, and a successful payload can never be mistaken for a failure because it never has an `error` key.

## `requireUser` — a gate on one route

```ts
function unauthenticated() {
  return new HttpError(401, "UNAUTHENTICATED", "This endpoint needs a valid access token");
}

// Puts the caller's user id in res.locals.userId, or refuses the request. Every reason to
// refuse looks the same from outside: a missing header tells an attacker as little as an
// expired token does.
export async function requireUser(req: Request, res: Response, next: NextFunction) {
  const [scheme, token] = (req.get("authorization") ?? "").split(" ");

  if (scheme !== "Bearer" || !token) {
    next(unauthenticated());
    return;
  }

  try {
    const userId = await verifyAccessToken(token);
    res.locals.userId = userId;
    next();
  } catch {
    next(unauthenticated());
  }
}
```

**Route middleware, not app middleware.** `notFound` and `errorHandler` are registered with `app.use` and apply to everything. This one is passed as an argument to a single route, so it guards `/auth/me` and nothing else. The catalogue stays public because it was never given this handler.

**`Authorization: Bearer <token>`.** The scheme name comes from RFC 6750: "bearer" means possession is the whole proof, which is why the token is short-lived. Splitting on a space and checking the scheme explicitly refuses a header with the right shape but the wrong scheme, such as `Basic`.

**`req.get("authorization")`** is Express's case-insensitive header read. HTTP header names are case-insensitive and clients disagree about capitalisation, so reading `req.headers.Authorization` would work by luck.

**Why the `try/catch` says nothing about which check failed.** `verifyAccessToken` throws for an expired token, a bad signature, a wrong issuer or audience, and a malformed string. Telling them apart would tell an attacker which part of a forged token to fix. One answer for all of them.

**`res.locals` is the handoff.** It is an object Express creates per request and throws away with the response, so writing to it cannot leak into another request. The controller downstream reads `res.locals.userId` knowing only a verified signature could have put it there.

**Why `next(err)` instead of `throw`.** Express 5 does forward a rejected promise from an async middleware, so throwing would work. Calling `next` with the error is explicit about the one thing this function does when it refuses, and matches `notFound` on the same page.
