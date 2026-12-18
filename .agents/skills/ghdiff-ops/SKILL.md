---
name: ghdiff-ops
description: >-
  Worker build, GitHub App registration, environment, CI, lint exceptions,
  dependencies in ghdiff. Use when touching wrangler.jsonc, bindings, the GitHub
  App permissions, env vars / .dev.vars, .github/workflows, .oxlintrc.json, pnpm
  overrides, or adding a dependency.
---

# Worker build, GitHub App registration, environment, CI, lint exceptions, dependencies

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## The Worker

`wrangler.jsonc` sets `main` to `@tanstack/react-start/server-entry` and
`compatibility_flags: ["nodejs_compat"]`. The flag buys two things this app
needs: `AsyncLocalStorage` for the request logger, and a populated
`process.env`, which is where `resolveGitHubToken` finds `GITHUB_TOKEN` and
`readKeyring` finds `SESSION_SECRET`. Locally that variable comes from
`.dev.vars`; on Cloudflare it comes from a Worker secret.

`kv_namespaces` binds one namespace, `GHDIFF`, which is this app's own key-value
store. It holds one key today, the one the footer's **Served** counter reads and
writes, and it is named for the app rather than for that counter so the next
thing that needs a key has a place to go. The Worker reaches it through
`import('cloudflare:workers')` rather than through a handler argument, because
the counter is called from a route and from an RPC procedure and neither of them
is handed a Cloudflare `env`. The import is dynamic and sits in
`src/lib/server/servedBackend.ts`'s Cloudflare branch — the one the Node build's
dead-code elimination removes, so the specifier never enters a bundle that
cannot resolve it.

That import is typed by `worker-configuration.d.ts`, which `wrangler types`
generates from `wrangler.jsonc` and which is **not** committed — `.gitignore`
and both oxc tools already skip it. `pnpm typecheck` therefore runs
`wrangler types` first, so a fresh clone and CI both typecheck without a
separate step. Re-run it after any change to the bindings.

`vite build` writes `dist/client` (the static assets, which the generated
`dist/server/wrangler.json` binds) and `dist/server` (the Worker). Nothing in
the build reads a GitHub token.

The Worker script is about 3 MiB gzipped, and size is no longer the constraint
it was: the platform limit is 64 MiB uncompressed on every plan, and Cloudflare
sets no compressed-size limit. `pnpm exec wrangler deploy --dry-run` prints both
figures. Almost all of it is shiki: `@pierre/diffs`'s own entry imports the bare
`shiki` specifier, which carries the lazy loader for all 300-odd grammars, so
importing anything from that package pulls the whole registry into whichever
bundle it lands in. The server never highlights, so none of those chunks is ever
evaluated there. Both forges ship in every build, because which hosts a
deployment serves is a runtime answer, not a build-time one.

A dependency that only a stylesheet imports is not in that graph. The three
fontsource packages are reached from `globals.css`, which `__root.tsx` links as
a `?url` stylesheet, so their woff2 files are written to `dist/client` and
uploaded as assets. They cost the script nothing.

## The GitHub App

Two registrations, production and dev, so a laptop never holds the production
secret. Each is registered with these **repository** permissions and no others.
Metadata is mandatory on any App and GitHub grants it without being asked.

| Permission      | Level          | What it is for                                       |
| --------------- | -------------- | ---------------------------------------------------- |
| Contents        | Read-only      | A commit or compare diff, and one file's whole text. |
| Pull requests   | Read and write | A pull request's diff, its comments, its reviews.    |
| Commit statuses | Read-only      | The check half of the status square.                 |
| Checks          | Read-only      | The other half of it, via `statusCheckRollup`.       |
| Issues          | Read and write | A note filed as an issue from the comment composer.  |
| Deployments     | Read-only      | The header's deployment menu.                        |

This table is the whole of what a sign-in grants, and nothing in the code
enforces it: a permission added at github.com and not added here is a permission
granted with nothing written about it. The interface names none of them, on
purpose — GitHub's consent screen is the authoritative statement, and a copy in
a component would be free to drift from this one too.

Two settings matter. **Request user authorization (OAuth) during installation**
is on, so one press installs and authorizes together rather than making the
reviewer do both. **User-to-server token expiration** is on, which is GitHub's
default and its recommendation, and it is why `/api/auth/refresh` exists at all
— turning it off would make GitHub answer with a token that states no life and
no refresh token beside it, and `accessExpiresAt` absent is exactly that case.

The callback URL is not configured here. `callbackUrl` derives it from the
origin the request arrived on, so one App registered with both addresses serves
ghdiff.com and a laptop alike and neither can be sent to the other's. Register
`https://ghdiff.com/api/auth/callback` on the production App and
`http://localhost:3000/api/auth/callback` on the dev one. GitHub compares the
value against its own list, so an unregistered origin fails at GitHub with a
sentence about the redirect URI rather than landing somewhere unexpected.

PKCE is sent even though the exchange also carries the client secret. The code
travels back through the reviewer's own browser and whatever sits in front of
it, and `code_verifier` is the half of the pair that never leaves the Worker —
so a code lifted out of a redirect, a log or a referrer cannot be spent by
whoever lifted it.

## Environment

| Variable                   | Effect                                                      |
| -------------------------- | ----------------------------------------------------------- |
| `GITHUB_APP_CLIENT_ID`     | The App's client id. No App configured, no sign-in offered. |
| `GITHUB_APP_CLIENT_SECRET` | Signs the code exchange, the refresh, and the revocation.   |
| `GITHUB_APP_SLUG`          | The App's name in a URL, for the install link.              |
| `SESSION_SECRET`           | Seals the session cookie. A comma-separated keyring.        |
| `GITHUB_TOKEN`             | Fallback token when the request carries none.               |
| `GHDIFF_TARGET`            | Build-time: `node` builds the self-hosted server.           |
| `PORT` / `HOST`            | Node-only: where the self-hosted server listens.            |

All five are absent-tolerant except one: `SESSION_SECRET` set to something that
is not a key throws, while unset simply means no sign-in. Generate one with

```bash
node -e "console.log(Buffer.from(crypto.getRandomValues(new Uint8Array(32))).toString('base64url'))"
```

Put them in `.dev.vars` for `pnpm dev` and `pnpm preview`, and in Worker secrets
(`pnpm exec wrangler secret put <NAME>`) for a deployment. `.dev.vars.example`
is the file to copy, and it says what each name is for.

`.gitignore` covers `.dev.vars` and `.dev.vars.*`, and then names
`!.dev.vars.example` as the one exception. The negation has to be that narrow: a
broader one would stop ignoring `.dev.vars.production` as well, and wrangler
reads `.dev.vars.<environment>` for real when `--env <environment>` is passed.
Nothing loads the example, since nobody passes `--env example`.

| Binding  | Effect                                             |
| -------- | -------------------------------------------------- |
| `GHDIFF` | This app's KV namespace. Holds the served counter. |

`pnpm dev` and `pnpm preview` give that binding a local store of their own under
`.wrangler`, so a development run never touches the deployed figure.

## CI

`.github/workflows/ci.yml` runs two jobs in parallel, both through the
`.github/actions/setup` composite action.

- **check** — oxlint, oxfmt, tsc, and the unit tests.
- **build** — `pnpm build`, then a check that the build did not change the
  committed `src/routeTree.gen.ts`, then `wrangler deploy --dry-run`. The dry
  run packages the Worker exactly as a deploy would and needs no Cloudflare
  credentials, so a change workerd cannot run fails the pull request instead of
  the deploy. Then `pnpm build:node`, so a change that breaks the self-hosted
  build fails the same way.

A third job, **deploy**, waits on both and runs only on a push to `main`. It
builds again before it calls `cloudflare/wrangler-action`, because
`wrangler deploy` builds nothing: the Vite build writes
`.wrangler/deploy/config.json`, which redirects wrangler to the generated
`dist/server/wrangler.json`, and wrangler errors without that file. The account
id is in `wrangler.jsonc`, so `CLOUDFLARE_API_TOKEN` is the only secret the job
carries. The workflow cancels a superseded run only on a pull request, and the
deploy job holds a concurrency group of its own, so no deploy is killed halfway.

`workflow_dispatch` starts the two checks by hand and never the deploy, which
stays gated on a push to main. It is there because a push was once the only way
to ask for a run at all: an Actions outage stranded the run for a merge to main
for three hours, and a run stuck in the queue holds the `main` concurrency group
against the next push as well. Cancel a stranded run before pushing again.

GitHub Actions reserves every secret name that opens with `GITHUB_`. A Worker
`GITHUB_TOKEN` therefore cannot travel as a repository secret of the same name.

## Lint rules that are off, and why

- `react/set-state-in-effect` — this app synchronizes React with two external
  systems (GitHub and browser storage). Reading browser storage after mount is
  also what keeps the server markup and the first client render equal.
- `react/react-in-jsx-scope` — React 19 uses the automatic JSX runtime.
- `no-underscore-dangle` — allowed for `_splat`, which is TanStack Router's own
  name for a wildcard path parameter, and for `__GHDIFF_VERSION__` and
  `__GHDIFF_LOCAL__`, which are the two names the local command's build and its
  server write into a bundle and a document. Both are conventions of the thing
  that writes them, not of this codebase.
- `sort-imports` — oxfmt owns import order through `experimentalSortImports`.
  The two tools disagreed on letter case.

`src/routeTree.gen.ts` is in the ignore list of both oxlint and oxfmt. The build
writes it, and a formatter that rewrote it would make CI's staleness check fail
on every run.

## Dependency note

`@pierre/trees` pins `@pierre/theming` 1.0.0 and `@pierre/diffs` pins 1.0.1. Two
copies give the two libraries two separate theme controllers, so the diff and
the tree drift apart. `pnpm-workspace.yaml` overrides both to 1.0.1. Do not
remove that override.

jotai is the one state library in the graph, and it holds the remembered
settings and nothing else. It cost about 9 KiB of the Worker's gzipped headroom,
new modules included, which is what a hand-written store over `localStorage`,
the `storage` event and a subscription per key would have cost anyway — with the
tab synchronization and the read-on-mount contract left to be got right here
rather than upstream. Everything else in this app is React state or a ref, and
adding a second store would be the change to argue for.

`@tanstack/react-query` holds the answers GitHub gives. Most of them go through
`useSharedQuery`, and the shared cache behind it is written by hand: small
modules over IndexedDB, `BroadcastChannel` and Web Locks, with no dependency
added. TanStack's own persister writes the whole client on every change and its
broadcast package is experimental and knows nothing of a lock, so neither was a
fit. In `useDeployments` the library is also a request scheduler: a poll that
stops, backs off, pauses in a hidden tab and never has two requests in flight is
what it does without being asked. In `useReviewPatch` it is the cache that lets
a prefetch and the screen that reads it share one download. The byte count rides
beside the patch under a key of its own, since a query reports no progress and
the screen may be waiting on a download another screen began. The server makes a
client per render in `AppShell`, for the same reason jotai's `Provider` sits
there; the browser makes one per document, because the document is the tab and
the tab is what the cache is shared between; and the local command makes one per
page. The browser client's defaults are the ones the hand-written hooks had — no
retry, no refetch on focus — because a failure from GitHub is usually an answer
and an anonymous reviewer has sixty requests an hour.

## Stack and layout, in full

TanStack Start on Vite, served by Cloudflare Workers in production at
ghdiff.com, and by plain Node.js wherever it is self-hosted.
`@cloudflare/vite-plugin` runs the server on workerd in development too, so
`pnpm dev` and the deployed Worker are the same runtime and a Node-only API
cannot pass locally and then fail after a deploy. `GHDIFF_TARGET=node` swaps
that plugin for Nitro's (`nitro/vite`) — one plugin line, the canonical setup —
which emits a directly runnable Node server at `.output/server/index.mjs` around
the same fetch handler the Worker runs.

Every environment variable the server reads is validated by one zod schema,
`parseDeploymentConfig` in `src/lib/server/config.ts` — parsed at each request
boundary and handed down as a plain parameter, so no process-wide singleton
exists for a test to poke. The build reads exactly one of them, `GHDIFF_TARGET`,
as one zod line — `cloudflare` when unset, a ZodError naming the two runtimes on
a typo. Cloudflare is the default runtime everywhere; Node is the branch that
gets named. The served counter's backend is the case in point: `servedBackend()`
in `src/lib/server/servedBackend.ts` compares the target against `'cloudflare'`,
and dead-code elimination drops the other half — the Cloudflare build never sees
the in-memory backend, the Node build never sees `cloudflareBackend()` or its
`cloudflare:workers` and unstorage driver imports. The imports are dynamic
because a static one would fail at bundle resolution time on the Node build;
here they sit in the branch DCE removes. The tests share the in-memory backend,
since their runner writes no `import.meta.env`.

The `Dockerfile` builds with `pnpm build:node` behind a BuildKit cache mount for
the pnpm store; the bundle Nitro emits is self-contained, so the runtime stage
copies only `.output/` and runs as `USER node`.

```
src/
  router.tsx               createRouter, and the `getRouter` export Start calls
  routeTree.gen.ts         generated by the build, committed, linted by nobody
  globals.css              imported by __root.tsx as a `?url` stylesheet link
  routes/
    __root.tsx             the document, then AppShell: the left bar, then the page
    index.tsx              home: a box for any GitHub URL, and the watch list
    setup.tsx              why a private diff will not load, as three steps
    healthz.ts             the liveness probe's one-word answer
    $.tsx                  mirrors github.com paths: /owner/repo/pull/123
    gh/$.tsx               the old /gh prefix, redirected to the route above
    api/diff.ts            one unified diff, as text/plain
    api/file.ts            one whole file, as text/plain
    api/rpc/$.ts           the oRPC handler: every JSON call the app makes
    api/auth/start.ts      begins a sign-in: 302 to GitHub, handoff put aside
    api/auth/callback.ts   GitHub's answer: the code spent, the session sealed
    api/auth/refresh.ts    the one route that spends a refresh token
    api/auth/signout.ts    revokes at GitHub, then drops both cookies
  components/              the left bar, the review surface, and their chrome
  hooks/                   client state: the session, patch, comments, pulls,
                           the URL fragment, the files a hunk expansion reads,
                           and whether this is a phone
  hooks/preferences.ts     every remembered setting, as one jotai atom each
  lib/                     pure domain logic, unit tested
  lib/preferences.ts       what each of those settings is, and how it is stored
  lib/lenses/              a file kind the diff draws badly, read another way:
                           the frame, the per-repository store, and one lens,
                           localization, with its reader, model and checks
  components/lenses/       the panels a lens draws above the diff, the frame
                           around them, and each lens's settings dialog
  lib/githubUrls.ts        every address on github.com this app links to
  lib/githubApp.ts         every address the ghdiff GitHub App has there
  lib/session.ts           the cookies, the two clocks, and where a redirect may go
  lib/installations.ts     how far an installation reaches, in words
  lib/base64url.ts         both directions, for a cookie and for a `state`
  lib/fileLimit.ts         the cap on a whole file, where three hosts can read it
  lib/prePaintScripts.ts   the colour mode and the code font, as source text
  lib/authFetch.ts         every call to this Worker, with one retry behind it
  lib/deployments.ts       where each environment stands, and the Pages alias
  lib/queryCache/          the cache every tab shares: which tab fetches, the
                           channel between them, the store, and the account
                           its records belong to
  lib/rpc/contract.ts      the API, stated once: shared by both sides
  lib/rpc/router.ts        the Worker's half of it, server-only
  lib/rpc/client.ts        the browser's half of it
  lib/server/              server-only: the GitHub client, the App's own three
                           calls, the cipher half of the session, where the App
                           is installed, the runtime seam and the counter's two
                           backends
public/
  ghdiff.user.js           the userscript, copied to dist/client as it is
cli/
  package.json             the published manifest: name, bin, files
  src/args.ts              the command citty parses, and what it means
  src/gitRange.ts          the argument vectors handed to git
  src/guards.ts            the host check and the token check
  src/git.ts               one spawn, one ReadableStream, no shell
  src/repo.ts              the three questions asked before the socket binds
  src/server.ts            the Hono app: /api/diff, /api/file, the document
  src/main.ts              the bin: parse, resolve, listen, print, open
  web/index.html           the document the server fills in and serves
  web/main.tsx             ReviewScreen, its own router, and nothing else
  web/LocalAppData.tsx     what AppDataProvider is with no GitHub in the picture
  web/localFetch.ts        the run's token, onto every /api request
```

A route file holds one `Route` export. A page route sets `component`; an API
route sets `server.handlers` and no component, which is what keeps it off the
client. `@/*` resolves to `./src/*`, for both tsc and Vite.

`public/` is Vite's own directory and this app has one file in it. The app does
not bundle that artifact: the build copies it to `dist/client`, wrangler uploads
it with the rest of the assets, and Cloudflare answers `/ghdiff.user.js` from
the asset store before the Worker runs — which is why the splat route does not
catch it. The artifact is generated from `src/userscript.js` by
`scripts/build-userscript.mjs`, which bundles its Paraglide messages and
preserves the userscript metadata. Lint and format the source, not the generated
artifact. See [I18N.md](../../../I18N.md) for catalog ownership and localization
checks.
