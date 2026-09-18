# Lib

`src/lib/` holds what every layer shares and that belongs to no layer: the database client, the error class, and the two halves of authentication that are pure computation. The test for putting something here is that it has no HTTP in it and no catalogue logic in it.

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

## `password.ts` — turning a password into something safe to store

```ts
import argon2 from "argon2";

// OWASP's argon2id parameters: 19 MiB of memory, two passes, one lane. They are meant to be
// raised as hardware gets faster, which is why they sit here in plain sight rather than in a
// library default. Memory-hard hashing is what makes a stolen table expensive to crack.
const options = {
  type: argon2.argon2id,
  memoryCost: 19456,
  timeCost: 2,
  parallelism: 1,
} as const;

export function hashPassword(password: string): Promise<string> {
  return argon2.hash(password, options);
}

export async function verifyPassword(hash: string, password: string): Promise<boolean> {
  try {
    const matches = await argon2.verify(hash, password);
    return matches;
  } catch {
    // A hash this build cannot read is not a match, and is not an error the caller can fix
    return false;
  }
}
```

**What a password hash is for.** The database stores something that can confirm a password without being able to produce it. A hash is one-way, so the only attack left is guessing: hash a candidate and compare. Everything about the parameters below is aimed at making each guess expensive.

**Why argon2id and not bcrypt or SHA-256.** A plain SHA-256 is designed to be fast, which is the opposite of what is wanted here: a GPU computes billions per second. bcrypt is deliberately slow but only stresses the CPU, and it silently truncates the password at 72 bytes. Argon2 is **memory-hard**: it forces each guess to allocate a block of memory, and memory is the resource an attacker's GPU farm cannot multiply cheaply. The `id` variant mixes the two modes of Argon2, resisting both side-channel attacks and GPU cracking, and it is the variant OWASP names first.

**The three numbers.** `memoryCost: 19456` is in kibibytes, so 19 MiB per hash. `timeCost: 2` is the number of passes over that memory. `parallelism: 1` is how many lanes are used. Together they come from OWASP's Password Storage Cheat Sheet. They are a **moving target**: the correct value in three years is larger, so they sit in a named constant with a comment rather than being buried in a library default.

**`as const`.** Freezes the object's inferred type, so `type` is the literal `argon2.argon2id` rather than the wider `number`. It also states the intent: this object is configuration, never mutated.

**No salt in sight.** `argon2.hash` generates a random salt itself and writes it into the output string, along with the algorithm and every parameter: `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>`. That is the PHC string format. Because the parameters travel with the hash, `verify` can check a password against an old hash after the numbers are raised, and a future version of the code can notice the parameters are stale and re-hash on next sign-in.

**Why `verify` swallows its error.** `argon2.verify` throws if the stored string is not a hash it can parse, for example a row written by an older system. The caller asked a yes-or-no question, and the honest answer is no. Returning `false` keeps every failure path at the call site identical.

## `tokens.ts` — minting and checking the two kinds of token

```ts
const ALGORITHM = "EdDSA";
const ISSUER = "webshow-core";
const AUDIENCE = "webshow";

// Short, because a JWT cannot be withdrawn before it expires
export const ACCESS_TOKEN_SECONDS = 15 * 60;
// Long, because this half is a random string this service can look up and revoke
export const REFRESH_TOKEN_SECONDS = 30 * 24 * 60 * 60;
```

**Two tokens, because they solve opposite problems.** The access token is a **JWT**: it carries its own proof, so any service holding the public key can check it without a database call. That is also its weakness, since nothing can withdraw it before it expires, which is why it lasts fifteen minutes. The refresh token is the opposite: an opaque random string that means nothing on its own and has to be looked up, which is exactly what makes it revocable. It lasts thirty days.

```ts
let keys: ReturnType<typeof importKeys> | null = null;

async function importKeys() {
  const raw = process.env.AUTH_PRIVATE_JWK;

  if (!raw) {
    throw new Error("AUTH_PRIVATE_JWK is not set");
  }

  const jwk = JSON.parse(raw) as JWK;

  if (!jwk.kid) {
    throw new Error("AUTH_PRIVATE_JWK needs a kid, so published keys can be told apart");
  }

  // Only these fields are published: the private scalar "d" stays in this process
  const publicJwk: JWK = {
    kty: jwk.kty,
    crv: jwk.crv,
    x: jwk.x,
    kid: jwk.kid,
    alg: ALGORITHM,
    use: "sig",
  };

  const [privateKey, publicKey] = await Promise.all([
    importJWK(jwk, ALGORITHM),
    importJWK(publicJwk, ALGORITHM),
  ]);

  return { privateKey, publicKey, publicJwk, kid: jwk.kid };
}

function loadKeys() {
  if (keys === null) {
    keys = importKeys();
  }

  return keys;
}
```

**What a JWK is.** A key as JSON. For Ed25519 it is `{ kty: "OKP", crv: "Ed25519", x, d, kid }`: `x` is the public point, `d` is the private scalar, and `kid` is a name so a verifier can tell one key from another when several are published during a rotation. The whole object lives in one environment variable, which is why it is stored as a single JSON line rather than a PEM block with newlines in it.

**The public key is built by listing fields, not by deleting one.** Copying `kty`, `crv`, `x` and `kid` into a new object means adding a field to the private JWK later cannot accidentally publish it. Dropping `d` with a rest destructure would be shorter and would fail open.

**Memoising a promise, not a value.** `importJWK` is async, so the cache holds the **promise** it returned. Two requests arriving together both call `loadKeys()`, both get the same pending promise, and the key is imported once. Caching the resolved value instead would need a lock to get the same guarantee.

**Why it is lazy at all.** `process.loadEnvFile()` runs inside `prisma.ts`. Reading `process.env` at the top level of this module would depend on which file the module graph evaluated first. Reading it inside a function that only runs while serving a request removes the ordering question.

```ts
export async function signAccessToken(userId: string): Promise<string> {
  const { privateKey, kid } = await loadKeys();

  const token = await new SignJWT()
    .setProtectedHeader({ alg: ALGORITHM, kid })
    .setSubject(userId)
    .setIssuer(ISSUER)
    .setAudience(AUDIENCE)
    .setIssuedAt()
    .setExpirationTime(`${ACCESS_TOKEN_SECONDS}s`)
    .sign(privateKey);

  return token;
}
```

**What the claims are for.** `sub` is who the token is about. `iss` and `aud` say who minted it and who it is for, so a token issued by some other system, or meant for a different audience, is rejected rather than accidentally honoured. `iat` and `exp` bound its life. The `kid` in the **protected header** tells a verifier which published key to use; "protected" means the header is covered by the signature, so nobody can swap the algorithm.

**Why EdDSA rather than HS256.** HMAC signing uses one shared secret, so every service that verifies a token can also mint one. Ed25519 is asymmetric: this service holds the private half, everyone else gets the public half and can only check. That is what makes it safe to publish the key at all.

```ts
export async function verifyAccessToken(token: string): Promise<string> {
  const { publicKey } = await loadKeys();

  const { payload } = await jwtVerify(token, publicKey, {
    issuer: ISSUER,
    audience: AUDIENCE,
    algorithms: [ALGORITHM],
  });

  if (!payload.sub) {
    throw new Error("Access token has no subject");
  }

  return payload.sub;
}
```

**`algorithms: [ALGORITHM]` is a security control, not a formality.** Without it a verifier will honour whatever the token's own header claims, which is the classic JWT attack: re-sign a token with `alg: "none"`, or with HMAC using the public key as the secret, and it verifies. Pinning the list means the header is checked against what we accept before the signature is examined.

**Returning the subject rather than the payload.** Everything else in the token is either bookkeeping or already validated. Handing back one string keeps the caller from reading claims it has not checked.

```ts
export function hashRefreshToken(token: string): string {
  return createHash("sha256").update(token).digest("hex");
}

// An opaque random string: there is nothing to verify offline, and its point is to be revocable
export function createRefreshToken() {
  const token = randomBytes(32).toString("base64url");

  return {
    token,
    tokenHash: hashRefreshToken(token),
    expiresAt: new Date(Date.now() + REFRESH_TOKEN_SECONDS * 1000),
  };
}
```

**`randomBytes`, not `Math.random`.** `crypto.randomBytes` is a cryptographically secure generator; `Math.random` is a fast statistical one whose output can be predicted from previous values. Thirty-two bytes is 256 bits of entropy, far past guessing.

**`base64url`.** The same alphabet as base64 with `-` and `_` instead of `+` and `/`, and no padding, so the string can sit in a URL or a header untouched.

**Why SHA-256 here when passwords needed argon2.** The threat is different. A password is short and human-chosen, so an attacker with the table guesses candidates: the hash must be slow. A refresh token is 256 random bits, so guessing is hopeless no matter how fast the hash is. What SHA-256 buys is that a leaked `Session` row cannot be replayed, and it is fast enough to run on every refresh.

**Why the function returns three things.** The plaintext goes to the caller once and is never stored; the hash is what the row holds; the expiry is computed here so the lifetime lives next to the constant that defines it.
