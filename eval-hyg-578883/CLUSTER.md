# eval-hyg-578883

Serverless edge function running on [Cluster](https://clusterbase.dev).

## Development

```bash
ccp dev                        # start local dev server on http://localhost:1234
ccp dev --public-dir public    # serve non-HTML assets (JS, CSS, images)
```

Dependencies were installed automatically by `ccp init`. Run `ccp dev`
directly to start the Cluster dev server; do not use `npm run dev` or `bun dev`.

## Deploy

```bash
ccp deploy --prod              # deploy to production
ccp deploy                     # deploy preview
```

## Handler

Your function exports a `handler` that receives a standard `Request` and returns a `Response`:

```ts
export function handler(request: Request): Response {
  return new Response("Hello!");
}
```

## Client-side code

Set `"client"` in `.ccp/config.json` (e.g. `"src/main.ts"`) to get a browser
bundle served at `/{stem}.js`. CSS imported from the client (multiple files,
`@import`, `*.module.css`) bundles into `/{stem}.css`. A root `index.html` is
inlined into `__pages` at build time with the client script reference rewritten
to the built bundle and the stylesheet link injected.

## Available APIs

- `Request` / `Response` / `Headers` / `URL` / `URLSearchParams`
- `fetch()` — make HTTP requests from your handler
- `crypto` (global) — Web Crypto API (SHA, HMAC, AES, RSA, ECDSA)
- `node:crypto` (import) — `createHash`, `createHmac`, `randomBytes`, `timingSafeEqual`, `pbkdf2` (bare `crypto` specifier also works)
- `node:buffer` (import) — `Buffer.from`, `Buffer.concat`, utf8/hex/base64/base64url encodings
- `TextEncoder` / `TextDecoder`
- `console.log()` / `console.error()`
- `setTimeout` / `setInterval`
- `atob` / `btoa`

No `fs`, `path`, or `child_process` yet. Use `fetch()` for external services.

## Database

```bash
ccp db create --name my-db     # create a managed Postgres database
ccp db connect                 # interactive SQL shell
ccp db exec "SELECT 1;"       # one-shot SQL
ccp db migrate                 # run migrations from ./migrations/
ccp db list                    # list databases
ccp db destroy <id>            # delete a database
```

Access from your handler via SQL-over-HTTP:

```ts
const res = await fetch(`https://${process.env.DATABASE_ID}.clusterbase.dev/query`, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.DATABASE_TOKEN}`,
  },
  body: JSON.stringify({ sql: "SELECT * FROM users", params: [] }),
});
const { rows } = await res.json();
```

## Storage

```bash
ccp store create assets         # create a named bucket
ccp store put logo.png          # upload; returns a content-addressed URL
ccp store ls                    # list every (filename, hash) pair
ccp store rm logo.png           # delete
```

URLs are immutable and Cloud CDN-cacheable forever. Append `?w=400&format=webp`
to the served URL for on-the-fly image transforms. For rare cases where a
stable URL is required (logo embedded in artifacts you can't reissue), use
`ccp store put --mutable` — that URL serves with `Cache-Control: no-store`
and bypasses the CDN.
