# ghdiff

A code review surface built on [`@pierre/diffs`](https://diffs.com) and
`@pierre/trees`, served at ghdiff.com. It renders one unified diff, filters the
file list by preset path rules, and carries line comments back to GitHub. A
review URL is github.com's path with the host swapped:
`ghdiff.com/owner/repo/pull/123`.

It has a second host: `ghdiff`, a command run inside a local repository that
serves the same surface over `git diff` (`cli/`). Both hosts answer the same two
routes, `/api/diff` and `/api/file`, and everything above them is shared code.

`diffs-hub` in `pierrecomputer/pierre` is the reference implementation. ghdiff
differs in: the filter (presets + git status + path query, applied to the tree
**and** the diff), comments (GitHub review comments, not client state), auth
(the ghdiff GitHub App in a sealed `httpOnly` cookie), and item ownership
(controlled `items`, whole patch in state).

## Skills hold the details

The design rules and the reasons behind them live in `.agents/skills/` (also
reachable as `.claude/skills/`). **Before changing an area, load its skill**;
when a change alters a rule, update the skill in the same commit.

| Skill                            | Covers                                                                   |
| -------------------------------- | ------------------------------------------------------------------------ |
| `ghdiff-app-shell`               | routes, left bar, home page, watch list and offer, footer, tooltips      |
| `ghdiff-userscript`              | the github.com button script                                             |
| `ghdiff-theming`                 | accent, colour tokens, code fonts, colour scheme wipe                    |
| `ghdiff-state-and-cache`         | jotai preferences, `AppDataProvider`, the cross-tab shared query cache   |
| `ghdiff-pull-list`               | list grouping, stacks, scope tabs, status square                         |
| `ghdiff-reviews-and-deployments` | verdicts, stack approve-and-next, GitHub errors, deployment menu         |
| `ghdiff-server-and-data`         | RPC contract, diff/file routes, hydration, size limits, counter, logging |
| `ghdiff-diff-overlays`           | whitespace marks, lenses, cron hints, Effect folds, Cmd+F search         |
| `ghdiff-failures-and-copy`       | rate limits, 404 → `/setup`, how on-screen copy is written               |
| `ghdiff-phone`                   | the <480px layout, sheets, touch menus, iOS zoom                         |
| `ghdiff-filter`                  | presets, statuses, path query                                            |
| `ghdiff-auth`                    | GitHub App sign-in, sealed cookie, refresh, sign-out, account panel      |
| `ghdiff-comments-and-viewed`     | comments, conversation, agent prompt, issues, viewed marks and folds     |
| `ghdiff-anchors-tree-panes`      | URL fragments, jumps, file tree, pane resizing, sidebar strips           |
| `ghdiff-dialogs-and-motion`      | `Dialog`, focus landing, `AnimatedHeight`, skeletons                     |
| `ghdiff-cli`                     | the local command and its security model                                 |
| `ghdiff-ops`                     | Worker, GitHub App registration, env vars, CI, lint exceptions, deps     |
| `high-quality-i18n`              | UI copy and translations (see also [I18N.md](I18N.md))                   |
| `pr-visual-evidence`             | screenshots for replies and PRs                                          |

## A UI change ends with a screenshot

A turn that changes what a reviewer sees — markup, a class, a token, copy, a
state, a layout — must include screenshots from the running app (`pnpm dev` and
a driven browser), saying what was on screen (target, width, signed in or not).
Cover each new state, a phone at 402 × 874 when the change reaches one, the
200px and 480px ends of a resizable pane, and both colour schemes for a colour
change. Changes that render identically need none. Keep image files out of the
repo (`.playwright-mcp/` is ignored). A PR puts the screenshot first. Details:
`pr-visual-evidence` (`SCREENSHOTS.md`).

## Stack

TanStack Start on Vite. Production is Cloudflare Workers; `pnpm dev` also runs
on workerd via `@cloudflare/vite-plugin`, so Node-only APIs fail locally too.
`GHDIFF_TARGET=node` swaps in Nitro for a self-hosted Node server
(`.output/server/index.mjs`, used by the `Dockerfile`). Every server env var is
validated by `parseDeploymentConfig` in `src/lib/server/config.ts` and passed
down as a parameter — no singletons.

## Commands

```bash
pnpm dev          # vite dev, on workerd
pnpm build        # Cloudflare build: dist/client and dist/server
pnpm build:node   # Node build (GHDIFF_TARGET=node)
pnpm build:cli    # dist/cli/web and dist/cli/bin
pnpm preview      # built Worker on workerd
pnpm start        # run the Node build
pnpm test         # node --test over src/lib and cli/src
pnpm typecheck    # wrangler types, then tsc --noEmit
pnpm lint         # oxlint
pnpm fmt          # oxfmt, in place (fmt:check reports only)
pnpm storybook    # component fixtures (storybook:shot / storybook:video)
npx prek run --all-files
pnpm exec wrangler deploy --dry-run   # what CI runs
```

## Layout

```
src/routes/        __root.tsx (AppShell), index.tsx, setup.tsx, $.tsx (review
                   splat), gh/$.tsx (old prefix redirect), api/* (diff, file,
                   rpc, auth)
src/components/    the left bar, the review surface, ui/ primitives, lenses/
src/hooks/         client state; preferences.ts holds the jotai atoms
src/lib/           pure, unit-tested domain logic
  rpc/             contract.ts (shared), router.ts (server), client.ts
  queryCache/      the cross-tab shared cache
  lenses/          lens frame and the localization / effect lenses
  server/          server-only: GitHub client, App calls, session cipher,
                   runtime seam, served counter backends
public/            ghdiff.user.js (generated from src/userscript.js)
cli/               the local command (src/) and its web entry (web/)
```

A route file has one `Route` export: page routes set `component`, API routes set
`server.handlers` only. `@/*` resolves to `./src/*`.

## Rules that break things if forgotten

- **Adding a top-level page route shadows a GitHub owner.** Only static `/api`
  routes and `/`, `/setup` exist besides the splat. Check first.
- **The filter drives both panes.** `applyReviewFilter` returns items and tree
  paths in one pass; never filter one without the other.
- **Presets are pure predicates** in `src/lib/filterRules.ts`, with tests.
- **Remembered settings are jotai atoms** (`src/lib/preferences.ts` +
  `src/hooks/preferences.ts`). Stored encodings are deployed and not free to
  change; prove new codecs in `preferences.test.ts`.
- **Shared app state** comes from `useAppData()`; don't call its hooks in a
  screen.
- **A GitHub request is a `useSharedQuery`**, waits for session confirmation,
  and never leaks across accounts.
- **Add an RPC procedure to `src/lib/rpc/contract.ts` first.** The client is
  built from the contract, never the router. No procedure takes a credential.
- **`/api/diff` and `/api/file` stay plain `text/plain` routes**, not RPC.
- **Never hydrate a side `patchFitsNewFile` has not checked.**
- **A comment card never changes height**; long comments open in
  `CommentExpansion`.
- **Bump an item's `version`** when its annotations or fold change.
- **Client hooks depend on derived strings**, not the loader's target object.
- **Don't mount a `CodeView` outside `WorkerPoolProvider`.**
- **Every GitHub call goes through `headers()`** (workerd sends no user agent;
  GitHub then answers 403).
- **API handlers are wrapped in `withEvlog`.**
- **Don't widen the `rehype-sanitize` schema** without writing down why it is
  safe.
- **Credentials live only in the sealed `httpOnly` cookie**; nothing signs in
  except `/setup`.
- **Every face in `CODE_FONTS` advances 0.6em.**
- **One filled (`solid`) control per screen**; the accent is ink, not a hue.
- **Every text field is 16px under `(pointer: coarse)`** — one global rule, not
  per field.
- **The status square matches GalvinGao/floodgate**; change both or neither.
- **Bump `@version` in the userscript** when it changes.
- **Don't remove the `@pierre/theming` override** in `pnpm-workspace.yaml`.
- **The CLI's `DEFAULT_PORT` (7171) is a storage origin**; don't change it.
- **Copy on screen is spoken, not written**; tests match meaning fragments, not
  whole sentences.

## Tests

`pnpm test` runs Node's test runner with `--experimental-strip-types`, no
bundler: **relative imports in `src/lib/` and `cli/src/` carry an explicit `.ts`
extension** (`cli/src` imports `../../src/lib/*.ts`, not `@/`). Only pure logic
is unit tested; the UI is checked in a browser, and `cli/src`'s process and
socket modules by running the command.

`worker-configuration.d.ts` is generated by `wrangler types` and not committed;
`src/routeTree.gen.ts` is generated, committed, and ignored by oxlint/oxfmt.
