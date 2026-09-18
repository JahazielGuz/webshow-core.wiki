# Services

## The layering

Every catalogue request passes through three files:

| Layer | File | Job | Knows about |
| --- | --- | --- | --- |
| route | `routes/catalogueRoutes.ts` | map a method and path to a controller function | Express |
| controller | `controllers/catalogueController.ts` | pull inputs off `req`, validate them, call the service, pick a status, `res.json` | Express, zod, the service |
| service | `services/catalogueService.ts` | run the database queries, return plain data | Prisma, the response types |

**Rule:** only the service imports Prisma, and the service never sees `req` or `res`. A service takes plain arguments (`listMovies(genre, page, limit)`) and returns plain objects. It does not know what a status code is: when a movie doesn't exist it returns `null` and lets the controller decide that means 404.

**Why.** The test of the boundary is that the service could be called from something that isn't an HTTP request. Later slices add a background worker (slice 6) and an ingest path (slice 7) that need catalogue logic with no request in sight. If that logic lived in a controller, the only way to reach it would be to fake a request object.

## The response types — `types/catalogue.ts`

```ts
export type Genre = { id: string; name: string; slug: string };

export type Actor = { id: string; name: string; profileUrl: string | null };

export type MovieSummary = { id: string; title: string; posterUrl: string; releaseYear: number };

export type Movie = MovieSummary & {
  overview: string;
  backdropUrl: string | null;
  runtime: number | null;
  genres: Genre[];
  cast: Actor[];
}
```

These are the shapes the API promises the frontend. `MovieSummary & { ... }` is an **intersection**: `Movie` has every field of `MovieSummary` plus the listed ones. `string | null` is a **union**: the field is always present, and its value is a string or `null`.

**Why they're written by hand instead of taken from Prisma.** Prisma's generated types describe database rows; these describe API responses, and the two change for different reasons. Prisma's `Movie` has `createdAt` and `popularity`, has no relations on it, and calls the relation `actors` where the API says `cast`; `MovieSummary` doesn't exist in Prisma at all. More important is the direction of checking: each service function is annotated with one of these types (`Promise<Genre[]>`), so if a `select` forgets `slug`, the build fails. A type derived from the query could never disagree with the query, and nothing would catch the omission. And `webshow-web` is a separate repository with no Prisma client, so twelve lines of plain TypeScript are copyable where a Prisma-derived type is not.

## `catalogueService.ts`, function by function

### The select constants

```ts
const genreSelect = { id: true, name: true, slug: true };
const movieSummarySelect = { id: true, title: true, posterUrl: true, releaseYear: true };
```

A Prisma `select` is an object whose keys are column names and whose values are `true`. Passing one means "return these columns and nothing else". These two are shared because each is used three times; the actor select is used once, so it is written inline where it's used.

**Why select at all.** Without `select`, Prisma returns every column. That means `createdAt`, `popularity`, and any column added next year silently become part of the API, and once a client depends on a field, removing it is a breaking change. Selecting explicitly makes the response shape a decision rather than an accident.

`...genreSelect` inside another object is **spread**: it copies the three keys into the new object, so `{ ...genreSelect, movies: {...} }` is `{ id: true, name: true, slug: true, movies: {...} }`.

### `listGenres`

```ts
export function listGenres(): Promise<Genre[]> {
  return prisma.genre.findMany({ select: genreSelect, orderBy: { name: "asc" }});
}
```

`findMany` with no `where` returns every genre. `orderBy: { name: "asc" }` sorts them by name, A to Z.

The function is not `async` because it doesn't `await` anything; it returns Prisma's promise as-is, and the `Promise<Genre[]>` annotation is satisfied by that. `async` is what makes `await` legal inside a function and wraps its return value in a promise; it is not what makes a function return one. For the caller, `async function f() { return await p; }` and `function f() { return p; }` behave the same.

### `browse` — one call, one row per genre

```ts
export async function browse(): Promise<{genre: Genre; movies: MovieSummary[]}[]> {
  const genres = await prisma.genre.findMany({
    where: { movies: { some: {} } },
    select: {
      ...genreSelect,
      movies: { select: movieSummarySelect, orderBy: [{ popularity: "desc"}, { id: "asc"}],
    take: 20},
    },
    orderBy: { name: "asc" }
  });

  return genres.map(({ movies, ...genre}) => ({ genre, movies }));
}
```

**`where: { movies: { some: {} } }`.** This is a **relation filter**. `movies` is the `Genre → Movie` relation, and for a to-many relation Prisma offers three quantifiers:

| Quantifier | Keeps the genre if |
| --- | --- |
| `some: <condition>` | **at least one** of its movies matches the condition |
| `every: <condition>` | **all** of its movies match |
| `none: <condition>` | **no** movie matches |

The condition `{}` is empty, and an empty condition matches any row. So `some: {}` reads "has at least one movie, whichever it is". Today every genre has movies, so the filter changes nothing. It is there so a genre with zero movies never produces an empty row on the home page.

**The nested `movies` select.** Inside `select`, a relation key can take its own `select`, `orderBy` and `take`. This is how one Prisma call returns each genre with its movies attached: each result row looks like `{ id, name, slug, movies: [{ id, title, posterUrl, releaseYear }, ...] }`. `take: 20` caps each genre's list at twenty. `orderBy` is an array because the sort has two keys: popularity descending, then `id` ascending as a tiebreaker (why the tiebreaker matters is under `listMovies`).

**One call for the whole home page.** The nested select is what makes this a single `prisma.genre.findMany` rather than one query per genre, which is what the ticket asks for.

**`genres.map(({ movies, ...genre}) => ({ genre, movies }))`.** Prisma returns each row flat: `{ id, name, slug, movies }`. The API promises `{ genre: { id, name, slug }, movies }`. The arrow function's parameter is a **destructuring pattern**: `{ movies, ...genre }` pulls `movies` out into its own variable and collects every remaining key (`id`, `name`, `slug`) into a new object called `genre`; that is the **rest** form of spread. The body then builds the row the API wants. One line, no loop, no temporary variables.

### `listMovies` — offset pagination

```ts
export async function listMovies(genre: string | undefined, page: number, limit: number) {
  const where = genre ? { genres: { some: { slug: genre }}} : {};

  const [items, total] = await Promise.all([
    prisma.movie.findMany({
      where,
      select: movieSummarySelect,
      orderBy: [{ popularity: "desc"}, {id: "asc"}],
      skip: (page - 1) * limit,
      take: limit,
    }),
    prisma.movie.count({ where }),
  ]);

  return { items, page, limit, total, hasMore: page * limit < total };
}
```

**The conditional `where`.** `genre ? A : B` is the ternary operator. When a slug was given, `where` filters through the many-to-many relation: `genres: { some: { slug: genre } }` means "keep the movie if at least one of its genres has this slug". When no slug was given, `where` is `{}`, which matches everything. An unknown slug matches no genre, so the result is an empty list, not an error.

**`Promise.all`.** The page of rows and the total count are two independent queries. `Promise.all([p1, p2])` starts both, waits for both, and resolves to an array of their results in the same order. `const [items, total] = ...` is array destructuring: first result into `items`, second into `total`. Running them concurrently means the request takes as long as the slower query, not the sum. `count({ where })` uses the same filter, so `total` is the size of the filtered set, not the whole table.

**`skip` and `take`.** This is offset pagination: `skip` says how many rows to jump over, `take` how many to return. Page 1 skips 0, page 2 skips `limit`, page 3 skips `2 * limit`. `hasMore` is `page * limit < total`: after this page, `page * limit` rows have been handed out, and if that is still fewer than `total` there is another page. On the last full page (page 50 of 1,000 at 20 per page) it is `1000 < 1000`, false. A page past the end returns an empty `items` with `hasMore: false` rather than an error.

**Why the `id` tiebreaker.** Many movies share the same popularity score. Sorting by popularity alone leaves Postgres free to return tied rows in any order, and it may pick a different order on the next query. With offset pagination, that means a film can appear on page 1 and again on page 2, or be skipped entirely. Adding `id: "asc"` as the second key makes the order total, so every query agrees. Verified: pages 1 and 2 of 50 share zero ids across repeated requests.

**Why no transaction.** The count and the page could in theory see different data if a row were inserted between them. Nothing writes to the catalogue while the server runs, and for a page listing that is harmless anyway, so the simpler `Promise.all` wins over `$transaction`.

### `getMovie` — one movie with its relations

```ts
export async function getMovie(id: string): Promise<Movie | null> {
  const movie = await prisma.movie.findUnique({
    where: { id },
    select: {
      ...movieSummarySelect,
      overview: true,
      backdropUrl: true,
      runtime: true,
      genres: { select: genreSelect, orderBy: { name: "asc" } },
      actors: { select: { id: true, name: true, profileUrl: true }, orderBy: { name: "asc" }},
    }
  })

  if (!movie) {
    return null;
  }

  const { actors, ...rest } = movie;
  return { ...rest, cast: actors };
}
```

**`findUnique`.** Looks up exactly one row by a unique field, here the primary key, and returns the row or `null`. It refuses non-unique fields at the type level, so you can't accidentally write a lookup that could match two rows. `where: { id }` is shorthand for `where: { id: id }`.

**Relations in the select.** `genres` and `actors` are the two many-to-many relations. Each gets its own `select` (which columns of the related row) and `orderBy: { name: "asc" }`. The schema has no billing order for cast, so sorting by name is what makes the response identical from one request to the next.

**`null` means "not found", and the service says nothing about 404.** The controller checks for `null` and throws `HttpError(404, ...)`. The status code is an HTTP concern, and the service doesn't know HTTP exists.

**Renaming `actors` to `cast`.** The database relation is called `actors`; the API calls it `cast`. `const { actors, ...rest } = movie` pulls `actors` out and collects everything else into `rest`; `{ ...rest, cast: actors }` rebuilds the object with the new key. Same destructure-and-spread pattern as `browse`.

**The return annotation is the contract check.** `Promise<Movie | null>` tells TypeScript what this function promises. If the `select` drops a field that `Movie` requires, or the schema changes a column's type, the file stops compiling. That is how the hand-written types earn their keep.

## Patterns to name in an interview

- **Explicit projection** (`select`): the API shape is chosen, not inherited from the table.
- **Relation filters** (`some` / `every` / `none`): filtering a parent by a property of its children.
- **Offset pagination** with a **total order** (`popularity, id`): stable pages.
- **Concurrent independent queries** with `Promise.all`.
- **Destructuring with rest** to reshape rows without loops.
- **Services return data; controllers pick status codes.**

## The auth tables

```prisma
model User {
  id String @id @default(uuid(7)) @db.Uuid
  email String @unique
  passwordHash String
  displayName String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  sessions Session[]
}
```

```prisma
// One row per refresh token. Only the token's SHA-256 is stored, so a leaked row cannot be
// replayed as a login, and a row can be revoked to end a session before its token expires.
model Session {
  id String @id @default(uuid(7)) @db.Uuid
  tokenHash String @unique
  expiresAt DateTime
  revokedAt DateTime?
  createdAt DateTime @default(now())

  userId String @db.Uuid
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
}
```

**`@unique` on email is the real guard against duplicate accounts**, not any check in the code. A unique index is enforced by Postgres inside the transaction, so two requests arriving in the same millisecond cannot both succeed. Application-level checks cannot promise that.

**`tokenHash @unique`** does double duty: it prevents a collision from ever mattering, and it gives the lookup on every refresh an index to use.

**`revokedAt DateTime?` rather than deleting the row.** A deleted row and a row that never existed are indistinguishable, and the difference is the whole of reuse detection: presenting a token that was revoked is evidence of theft, while presenting an unknown one is just wrong. Keeping the row keeps the evidence.

**`onDelete: Cascade`** means deleting a user takes their sessions with them, enforced by a foreign key in the database rather than by remembering to do it in code.

**`@@index([userId])`** exists because reuse detection revokes every session *for a user*, which is a query by `userId` rather than by the primary key.

## `authService.ts`, function by function

### Errors that give nothing away

```ts
// One message for a wrong password and for an address with no account, so this endpoint cannot
// be used to find out who is registered
function invalidCredentials() {
  return new HttpError(401, "INVALID_CREDENTIALS", "That email and password do not match");
}
```

If a wrong password said "wrong password" and an unknown address said "no such account", anyone could feed a list of emails to the endpoint and learn which ones are registered. That is a privacy leak on its own, and a list of confirmed addresses for a credential-stuffing run. One message, one code, one status.

### `register` — racing the index instead of checking first

```ts
function isDuplicateEmail(error: unknown): boolean {
  return (
    typeof error === "object" && error !== null && "code" in error && error["code"] === "P2002"
  );
}

export async function register(
  email: string,
  password: string,
  displayName: string,
): Promise<AuthResult> {
  const passwordHash = await hashPassword(password);

  try {
    const user = await prisma.user.create({
      data: { email: email.trim().toLowerCase(), passwordHash, displayName },
      select: userSelect,
    });

    const tokens = await issueTokens(user.id);

    return { user, ...tokens };
  } catch (error) {
    if (isDuplicateEmail(error)) {
      throw new HttpError(409, "EMAIL_TAKEN", "That email already has an account");
    }

    throw error;
  }
}
```

**Why there is no "is this email taken?" query.** Checking and then inserting is two steps with a gap between them, and two requests can both pass the check before either inserts. The insert would then fail with a database error and the visitor would see a 500. Letting the insert run and catching Postgres's unique violation closes the gap, because the database decides. This is the **optimistic** version of the same rule the schema states.

**`P2002` is Prisma's code for a unique constraint violation.** The guard narrows `unknown` step by step, `typeof`, `!== null`, `"code" in error`, because the thrown value could be anything. `throw error` at the end matters: only the duplicate is translated, and every other failure keeps its identity instead of being reported as a taken email.

**`email.trim().toLowerCase()`** happens here so that one place decides what an address means. Addresses are case-insensitive in practice, and storing them lowered makes the unique index agree with that.

**The hash is computed before the `try`.** It is the slow part, around fifty milliseconds, and it has nothing to do with the database. Keeping it outside makes the `try` cover exactly the statement whose failure is being interpreted.

### `login` — and why a failure still hashes

```ts
export async function login(email: string, password: string): Promise<AuthResult> {
  const user = await prisma.user.findUnique({ where: { email: email.trim().toLowerCase() } });

  if (user === null) {
    // Hash anyway, so an address with no account does not answer measurably faster than one
    // with a wrong password
    await hashPassword(password);
    throw invalidCredentials();
  }

  const matches = await verifyPassword(user.passwordHash, password);

  if (!matches) {
    throw invalidCredentials();
  }

  const tokens = await issueTokens(user.id);
  ...
}
```

**The wasted hash is the point.** Identical messages are not enough if the two paths take different amounts of time: an unknown address would return in a few milliseconds while a real one spends fifty in argon2, and that gap is measurable over a network. Hashing a throwaway value puts the same work on both paths. This is a **timing side channel**, and it is the kind of detail an interviewer asks about after you say "we return the same error".

**This is the one query that does not use `userSelect`.** It needs `passwordHash`, which no response is ever allowed to contain, so the returned user is rebuilt field by field for the caller rather than spread.

### `refresh` — rotation, and what a reused token means

```ts
export async function refresh(token: string): Promise<TokenPair> {
  const session = await prisma.session.findUnique({ where: { tokenHash: hashRefreshToken(token) } });

  if (session === null || session.expiresAt <= new Date()) {
    throw invalidRefreshToken();
  }

  if (session.revokedAt !== null) {
    // This token was already exchanged, so the copy being presented now was probably stolen.
    // End every session the user has and make them sign in again.
    await prisma.session.updateMany({
      where: { userId: session.userId, revokedAt: null },
      data: { revokedAt: new Date() },
    });

    throw invalidRefreshToken();
  }

  await prisma.session.update({ where: { id: session.id }, data: { revokedAt: new Date() } });

  const tokens = await issueTokens(session.userId);

  return tokens;
}
```

**Rotation.** Each refresh token is spent on first use and replaced. A token that leaks is therefore only useful until the legitimate holder next refreshes.

**Reuse detection is what rotation is for.** If a spent token turns up again, two parties hold it: the real user and whoever copied it. There is no way to tell which one is calling, so the safe move is to end every session that user has. They sign in again; the thief is left with nothing. Without this step, rotation alone would quietly hand the thief a fresh token.

**The lookup hashes the presented token** rather than storing it, so this query is also the proof that the plaintext is never in the database.

### `logout` — `updateMany` for a reason

```ts
export async function logout(token: string): Promise<void> {
  await prisma.session.updateMany({
    where: { tokenHash: hashRefreshToken(token), revokedAt: null },
    data: { revokedAt: new Date() },
  });
}
```

`update` throws when nothing matches; `updateMany` updates zero rows and returns. Signing out with a token that was already revoked, or was never real, is not a failure the caller can act on, so the endpoint answers 204 either way. **Idempotence**: the second call leaves the world exactly as the first did.

### `issueTokens` — the private half

```ts
async function issueTokens(userId: string): Promise<TokenPair> {
  const accessToken = await signAccessToken(userId);
  const refresh = createRefreshToken();

  await prisma.session.create({
    data: { userId, tokenHash: refresh.tokenHash, expiresAt: refresh.expiresAt },
  });

  return { accessToken, refreshToken: refresh.token, expiresIn: ACCESS_TOKEN_SECONDS };
}
```

Not exported: registering, signing in and refreshing all end the same way, and that sameness is worth one function. It is the only place a `Session` row is created, so "every refresh token in the database was minted here" is true by construction.
