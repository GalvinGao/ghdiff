---
name: ghdiff-server-and-data
description: >-
  RPC contract, /api/diff and /api/file, private diff caps, hunk hydration, file
  limits, streaming, served counter, logging, workers in ghdiff. Use when
  touching src/lib/rpc/, src/routes/api/, src/lib/server/, diffHydration.ts,
  useDiffFileLoader, streamText.ts, the served counter, evlog logging, the
  GitHub user-agent, or the highlighter worker pool.
---

# RPC contract, /api/diff and /api/file, private diff caps, hunk hydration, file limits, streaming, served counter, logging, workers

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## API contract and the diff/file routes

**The API is one contract, and both sides read it.** `src/lib/rpc/contract.ts`
names every procedure, its input and its output, and imports nothing from a
server and nothing from a component. `router.ts` implements it and `client.ts`
calls it, so a field renamed in the contract fails to compile on both sides at
once. That split is also what keeps `@/lib/server/github` out of the client
bundle: the client is built from the **contract**, never from the router, so no
import path leads from a hook to the GitHub client.

No procedure takes a credential. The token is resolved once at the edge and
handed down as context, and on the client side there is no context at all: the
cookie is same-origin and the browser attaches it.

An input carries a zod schema, because it arrives from a browser and is not
trusted. An output carries `type<T>()`, which is a type and no runtime check:
`PullSummary`, `PullDetails` and `CommentPayload` each already have one home in
`src/lib`, and a second description of them in zod would be a copy free to
drift. Add a procedure by adding it to the contract first; the two
implementations will not compile until they agree with it.

**The diff is not a procedure.** `/api/diff` stays a plain route that answers
`text/plain`, because a patch runs to tens of megabytes — oven-sh/bun#30412 is
43 MB — and the route hands GitHub's own body straight to the browser. An RPC
envelope would make the Worker read all of it into memory and JSON-escape it
first, on a runtime with neither the memory nor the CPU time to spare. It is
also the one call whose HTTP status the client reads directly, for
`describeReviewFailure`. `/api/file` is a route for the same reason and answers
the same way; a source file is not much smaller than a patch.

**A private diff is capped, and the cap is GitHub App's fault.** github.com's
`.diff` host has no file or line limit and is the primary source — but it does
not authenticate a user-to-server token, which was measured rather than assumed:
a public pull request with no credential answers from `web-diff`, and the same
route with a live `ghu_` token on a private pull request answers from
`api-diff`. So a private diff gets the API's 300 files and 20000 lines, then
`synthesizePatch`, which is where GitHub omits `patch` on its larger files — a
162-file private pull request came back with 96 of them carrying no lines.

Public diffs are unaffected, and private diffs inside the cap are complete. What
a large private diff loses is content the personal access token used to fetch,
and `describeSynthesisGaps` is what says so on screen. That is a known and
accepted cost of shipping the App as the only credential path; the fallback for
it is a follow-up, and the seam it will use already exists — a `Bearer` header
still reaches the web host, and `resolveGitHubToken` honours one ahead of the
cookie. Whatever that follow-up does, it must not put a token form back in front
of a reviewer who has just finished authorizing an App: it asks only when a diff
has actually hit the limit, and nowhere else.

**The unmodified lines cost one request, and only for the new side.** A patch
carries three lines of context around each change, and `@pierre/diffs` draws the
rest of a file only once it has both whole sides — which is what `loadDiffFiles`
hands it, and what puts the expand controls on a hunk separator in the first
place. `/api/file` fetches the new side, and `src/lib/diffHydration.ts` rebuilds
the old side from it: outside a hunk the two sides are the same lines by
definition, and inside one the patch holds the old lines itself, so the old file
is the new file with each hunk's new-side lines swapped back. That is a
reverse-apply, it is exact, and it needs no merge base — which is the whole
reason it is done this way. A pull request's diff runs from the merge base,
`pull.base.sha` is not that commit, and asking GitHub for it costs a compare
call whose answer carries up to 300 file patches with it.

Exact only against the file the patch describes, though. A branch that moved
between the diff and the press gives a new side the patch does not fit, and
reverse-applying that would print lines nobody wrote — worse, it would corrupt
the changes as well, because `hydratePartialDiff` re-reads a hunk's own lines
out of the two arrays too. `patchFitsNewFile` is asked before every rebuild and
`useDiffFileLoader` rethrows what it refuses, so the file stays partial and the
foot of the screen says why. Never hydrate a side that has not been checked.

**A file's commit is `refs/pull/{n}/head`, its own sha, or the range's head.**
`newSideRef` in `src/routes/api/file.ts` answers for all three targets without a
second request, and the pull ref resolves in the base repository even when the
head belongs to a fork. A compare range typed across two forks addresses its
head as `owner:branch`, which no source can read, so that one range gets no
unmodified lines and says so.

**Which source answers turns on the credential, and only on that.** A caller
with none has sixty REST requests an hour and needs them for the comments and
the pull request list, so its file comes from `raw.githubusercontent.com`, the
host behind github.com's own **Raw** links, which spends none of them. A caller
with one has five thousand and may be reading a private repository, so its file
comes from the contents API, which is the only one of the two that answers for
one. One request per file either way, and the reviewer pays it once: the library
hydrates the metadata object in place, and `items` keeps the same `fileDiff`
reference through a filter change and a comment revision alike, so the lines
stay expanded.

**A big file is safe because the limits hold, which is why the header can offer
the whole of it.** The library reveals `expansionLineCount` lines — 100 — per
press on a region larger than that, and it hides its own **Expand all** control
on the separator, so the separator's visible affordance is the bounded one; a
shift-click is what asks for the whole region there. `ExpandFileButton` in
`ReviewViewer` is the unbounded press, beside the file's name where github.com
puts the same control: it sends the library's own shift-click call —
`expandHunk` with an infinite count, which each region clamps to its own size —
to every gap and to the tail, one file per press and never the diff. It appears
only where there is something to reveal, `change` and `rename-changed`: a new or
deleted file arrives whole, and a pure rename has no lines at all. Above 100 000
lines the library stops highlighting rather than tokenizing forever, and the
virtualizer lays out what it needs. So the only limit worth stating is the byte
one, and `MAX_FILE_BYTES` is 4 MiB. Verified with a 3 MB, 54 434-line file
expanded end to end — split and unified — which laid out to a million pixels and
scrolled.

**Both ends hold that limit, because neither one can hold it alone.**
`content-length` counts the bytes on the wire, and GitHub compresses: 4.8 MB of
word list arrives declaring 1.4 MB, and a chunked answer declares nothing. A
route that trusted the header would wave both through, which is exactly what the
deployed one did while the same check fired in development, where the runtime
negotiated no compression. So `statedSize` answers with nothing unless the
header is a figure about the file — no `content-encoding`, and a number — and
the route turns away only what it can prove. `readCapped` in `useDiffFileLoader`
counts the decoded bytes as they arrive and stops there, which is the guard that
always holds: the browser is where a file becomes a string, and the string is
the cost the limit is about. Both ends read `MAX_FILE_BYTES` and
`FILE_TOO_LARGE` from `src/lib/diffHydration.ts`, so they cannot come to differ
about the figure or the sentence.

## Streaming and the served counter

**The wait says how much has arrived, and never how much is left.** A patch of
tens of megabytes is a long stare at one sentence — oven-sh/bun#30412 is 43.3 MB
in 1,654 chunks over four seconds — so `useReviewPatch` reads the body through
`readStreamedText` and `ReviewStatusPanel` prints the count. A count and not a
percentage, because there is no total to divide by: github.com's `.diff` answers
chunked and states no `content-length`, and where GitHub does state one it
counts compressed bytes while the stream yields decoded ones. A bar filling
against an invented denominator would be a lie that runs past 100.

What reaches React is decided by the label, not the chunk: `formatBytes` is
compared before the count is written, which turned those 1,654 reports into
about 450 renders of a four-line panel. The figure is `tabular-nums`, or 9.9 MB
becoming 10.0 MB shifts every digit beside it and the number reads as the page
redrawing rather than as the download moving. It is shown only while `state` is
`'fetching'`: the parse and the highlighters are not measured in bytes, and a
figure left on screen through them would read as a download that had stalled.

`readStreamedText` in `src/lib/streamText.ts` is the one decode loop, and both
things this app fetches use it — the patch with no ceiling, because 43 MB is a
real diff, and a whole file with `MAX_FILE_BYTES`. `TextDecoder` is fed
`{ stream: true }`, or a character split across two chunks decodes as two
replacement characters.

The parse is the other wait and it is not measured yet. `buildReviewData` runs
`parsePatchFiles` over the whole patch in one synchronous call, so the tab is
frozen for its duration and no message can update. Splitting the patch on its
own `diff --git` boundaries would give both a figure and a responsive tab; the
count of files is already known from `changed_files`.

**A serve is counted where the serve happens, and the figure is an estimate on
purpose.** The footer's **Served** line is one key, `served:total`, and
`src/lib/server/servedCount.ts` is what stands between a counter and a store
that is not one. The store is a `ServedBackend` from
`src/lib/server/servedBackend.ts`: Workers KV behind unstorage's binding driver
on workerd, an in-memory unstorage everywhere else. KV takes one write per
second per key and answers a second one with 429, and two writes that overlap
overwrite each other rather than add up. Neither is an edge case here: a
reviewer who opens three pull requests in three tabs is a burst of three serves
in one second. So a serve writes nothing. It adds one to a number the process
holds, and one flush later folds however many arrived into a single
read-add-write, kept alive past the response by the backend's `keepAlive` —
`waitUntil` on workerd, a floating promise in the fallback. `lastWritten` guards
the read, because a read that came back stale would take the figure backwards.
What is still lost is a process that dies with a flush outstanding, and two
locations that write in the same moment. A footer figure is allowed to be an
estimate. The exact one costs a strongly consistent store, which a footer line
is not worth.

Which backend a bundle gets is answered at build time, never sniffed at runtime,
and dead-code elimination drops the other half: `servedBackend()` compares the
target against `'cloudflare'` — KV exists only where the build says Cloudflare —
so the Cloudflare build never sees the in-memory backend, and the Node build
never sees `cloudflareBackend()` or its `cloudflare:workers` and unstorage
driver imports. The imports are dynamic because a static one would fail at
bundle resolution time on the Node build; here they sit in the branch DCE
removes. The tests share the in-memory backend, since their runner writes no
`import.meta.env`.

`/api/diff` takes the count and no other route does, because that route **is**
the serve: `gitHubResponse` returns only when a source answered, so a 404 and a
spent quota are not serves, and a target the query could not parse never reaches
it. `stats.served` is the read half, and it is the one procedure that asks
GitHub nothing — it carries no token, and it lets a store that cannot answer
throw. `ServedCount` then prints no figure at all, which is the right answer:
`Served 0 diffs` is what a failed read would otherwise say.

## Workers, user agent, logging

**Highlighting runs in workers.** `WorkerPoolProvider` wraps the whole app, and
the viewer waits for `useWorkerPoolReady`. Shiki on the main thread was the
whole cause of scroll stutter: on one large diff it gave a p99 frame of 135 ms
with 9% of frames dropped, and the pool took that to a p99 of 17 ms with none
dropped. Do not mount a `CodeView` outside the provider.

Two settings keep that worker alive under Vite. The `Worker` constructor names
`{ type: 'module' }`, because Vite otherwise builds a classic worker that
rejects the entry's first `import`. And `vite.config.ts` sets
`worker.format: 'es'`, because Vite's default `iife` flattens every grammar into
the entry: 834 kB up front instead of 211 kB plus one chunk per language.

**Every GitHub request names itself.** `src/lib/server/github.ts` sends a
`user-agent` header on every call, to `api.github.com` and to the web diff host
alike. Node's `fetch` supplies one; workerd supplies none, and GitHub answers a
header-less request with 403 "Request forbidden by administrative rules". A new
call path that bypasses `headers()` gets that 403 and nothing else.

**One wide event per request, through a hand-rolled integration.** evlog ships
adapters for Next, Nitro, and Hono, but not for a TanStack Start server route,
so `src/lib/logger.ts` builds one from `defineFrameworkIntegration` in
`evlog/toolkit`. `withEvlog` wraps a handler and `requestLog()` reads the logger
out of an `AsyncLocalStorage`, which is why `nodejs_compat` is not optional. The
diff route streams, so `withEvlog` finishes through `finishResponse`, which
holds the emit until the body ends. A handler that skips `withEvlog` throws from
`requestLog()`.
