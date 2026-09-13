# webshow-core

How the code in this repository works: what each file does, what the syntax means, and which pattern it follows. Written for someone who has to explain every line.

| Page | Covers |
| --- | --- |
| [Middleware](Middleware) | the Express stack: `express.json()`, `notFound`, `errorHandler`, and how Express decides what runs |
| [Services](Services) | `catalogueService`: the Prisma queries behind the catalogue endpoints, and the response types |
| [Lib](Lib) | `prisma.ts` and `HttpError.ts`, the two utilities every layer shares |

## Source tree

```
src/
  index.ts                 reads PORT and calls app.listen — the only file that does either
  app.ts                   createApp(): builds the Express app; declares GET /health inline
  lib/
    prisma.ts              one PrismaClient for the whole process
    HttpError.ts           the error class for every failure we raise on purpose
  middleware/
    notFound.ts            turns "nothing matched" into a 404 HttpError
    errorHandler.ts        turns any error into a JSON response
  types/
    catalogue.ts           the four response shapes the API promises
  services/
    catalogueService.ts    the database queries; the only file that imports Prisma
  controllers/             translate HTTP into service calls (arrives with the endpoints)
  routes/                  map paths to controllers (arrives with the endpoints)
```

## The life of a request

1. Node hands the request to Express (`app.listen` in `index.ts`).
2. Express walks the stack built in `createApp()`, in registration order: `express.json()` → `GET /health` → the catalogue router → `notFound` → `errorHandler`.
3. The first entry whose method and path match runs. A route handler responds and the walk stops.
4. If nothing matched, `notFound` (which matches everything) runs and calls `next(err)` with a 404 `HttpError`.
5. Any `next(err)`, thrown error, or rejected `async` handler skips straight to `errorHandler`, which writes `{ error: { code, message } }` with the right status.

**Layering rule: routes → controllers → services.** Only services import Prisma. Services never see `req` or `res`. `/health` is the one route that skips the layers: it reads nothing and will never grow, so it lives inline in `app.ts`.

## Conventions

- **ESM with `moduleResolution: "nodenext"`.** Relative imports end in `.js` even though the files are `.ts`. TypeScript does not rewrite import specifiers and Node's resolver does no guessing, so the specifier names the file that will exist at runtime.
- **`verbatimModuleSyntax` is on.** Anything that is only a type (`Request`, `Response`, `NextFunction`, our own `Genre`) is imported with `import type`, so it disappears from the emitted JavaScript.
- **Folder is the role, file is the name.** `services/catalogueService.ts`, `middleware/errorHandler.ts`, `lib/HttpError.ts`. The file is named after what it exports.
- **One error shape, always.** `{ "error": { "code": "NOT_FOUND", "message": "Movie not found" } }`.
