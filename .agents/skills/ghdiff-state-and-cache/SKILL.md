---
name: ghdiff-state-and-cache
description: >-
  Preferences atoms, AppDataProvider, the cross-tab shared query cache, blob
  store in ghdiff. Use when adding a remembered setting, touching
  src/lib/preferences.ts, AppDataProvider, useSharedQuery, src/lib/queryCache/,
  session confirmation/namespaces, IndexedDB/BroadcastChannel/Web Locks, or
  patch/file ETag caching.
---

# Preferences atoms, AppDataProvider, the cross-tab shared query cache, blob store

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## State and the shared cache

**A remembered setting is a jotai atom, and that is the whole of why it
travels.** `src/lib/preferences.ts` names every setting the browser keeps — the
colour mode, the code font, the token, the watch list, the repositories that
list has been offered for, the viewer's five controls, the bar's collapse, the
two pane widths, the comment author filter, and the pull request list's scope —
as a key, a fallback, and the two directions between the value and the one
string a browser can hold. `src/hooks/preferences.ts` turns each of those into
one `atomWithStorage`, and `usePreference` is how a hook reads it.

Three things follow, and each of them was a rule or a bug before it. The store
is the owner, so two callers of a setting cannot come to disagree. A `storage`
event is what one tab hears when another writes, so a reviewer with four tabs
open changes the code font once — verified live for the nine that were there
then, sign-out included. And a setting is `undefined` until the browser's copy
has been read, which is where `hydrated` comes from: storage is read on mount
and never during a render, so the server's markup and the first client render
agree, and an unread watch list is not an empty one.

Add a setting by adding its codec to `src/lib/preferences.ts` and its atom
beside the others, then reading it with `usePreference`. The encodings there are
the ones already deployed and are not free to change: a reviewer's stored value
has to go on reading across a deploy, and three of those keys are read before
the first paint by a script in the document head. `src/lib/preferences.test.ts`
is where a new codec proves it can refuse what an older build wrote. The
watch-list offer's key is the one exception on record, written up with the offer
itself in the `ghdiff-app-shell` skill: it held a boolean for a single deploy,
and refusing that boolean is what carries the browsers still holding one.

Two settings are not settings and stay where they are. The comments and the
viewed-file marks a browser keeps are per target, they are content rather than a
preference, and `useReviewComments` and `useViewedFiles` go on reading their own
key through `readStoredJson`.

**One owner for the state the whole app shares.** `AppDataProvider` mounts
`useCodeFont`, `useColorMode`, `useGitHubToken`, `useWatchedRepos`, and
`useOpenPulls` once, above the bar and the page. Four of those now read an atom
and could safely be called anywhere. `useOpenPulls` and `useGitHubSession` are
shared queries now, so a second caller would join the first rather than ask
GitHub again — but it would also read the result through a different object, and
the rule costs nothing to keep. Call `useAppData()`, and do not call those five
hooks in a screen.

**A request to GitHub is a shared query, and every tab of the browser shares
it.** `useSharedQuery` in `src/hooks/useSharedQuery.ts` is React Query with one
`queryFn` behind it, `SharedCache.fetch` in `src/lib/queryCache/sharedCache.ts`,
and that is three things that each degrade on their own. A coordinator decides
which tab fetches a key when several want it; a `BroadcastChannel` carries the
answer to the others the moment it lands; and an IndexedDB store keeps it for
the next load, so a new tab draws what the last one had before GitHub has
answered it.

The coordinator is the strongest the browser offers, picked once by
`pickCoordinator`. Web Locks is exact, and it needs a secure context as well as
the API — a self-hosted deployment on plain http across a LAN has no
`navigator.locks` at all, which is the likely way to land on the next one. The
soft lease announces a fetch on the channel and has the other tabs wait for its
release, at most `LEASE_WAIT_MS`; two tabs that announce in the same moment both
fetch. With no channel either, every tab fetches for itself and still keeps its
answers on disk. None of them is trusted for correctness: a tab takes another's
answer only when it is younger than the query's share window and arrived without
this tab asking, so a coordinator that lets two tabs through costs a request,
never a wrong answer.

The browser grants a lock and delivers a message on two separate queues, so a
tab that waited on a lock can be granted it before the answer it waited for has
arrived. That is why a fetch writes its record **before** it lets the lock go,
why a tab that waited reads the store first, and why it then gives the channel
`CHANNEL_GRACE_MS` before it fetches after all. A tab that did not wait does
none of that and costs nothing.

**What leaves a tab belongs to one account, and the session query says which.**
GitHub answers the same question differently for a signed-in reviewer and for
nobody, so a record is filed under `viewerNamespace`, a broadcast names it, and
a tab reads and takes only its confirmed account's. The session query,
`SESSION_QUERY_KEY`, is what confirms the account. It asks with this tab's own
cookie every time — another tab's answer to "who is this" may predate the
sign-in this document is the result of — and it is never borrowed, broadcast or
stored. An answer it got across a change of session is asked again, since React
Query hands an invalidated request already in flight back as it is.

Nothing leaves a tab before that confirmation, to the other tabs or to the disk,
and nothing reaches it. So every request waits for the confirmation, at most
`CONFIRM_WAIT_MS`. React runs a child's effects before its parent's, so the
review screen's queries start before the session query above them, and without
the wait each would start under a session nobody has vouched for. The wait is
also what lets a stored answer save a request: the store's records are read at
startup and held back until the confirmation places its own account's. A wait
that runs out lets the request go ahead, and its answer stays in this tab alone.

The session's answer says whose cookie it was when it was asked, so it vouches
for the fetches that began after it and for none that began before:
`confirmedFrom` is that moment. A fetch that began earlier and lands after the
confirmation is asked again, and an answer this tab already held from before it
is dropped and asked again at the confirmation. Every suspension and every
change of account raises the session's `generation`, and a fetch that lands
under a later one is asked again too — or handed back for React Query to drop,
when the reset cancelled it — and never shared. A confirmation of another
account resets every answer and deletes every record that is not this account's,
so the store holds one account at a time. A confirmed tab that hears another
confirm a different account drops every answer at once, the session's included;
an unconfirmed one takes it as a possible change and asks who it is.

**Answers are ordered by when their fetch began, never by when they landed.** A
read that began before a write can land after it, and a fetch another tab began
earlier can arrive later. `moment()` in `records.ts` is the clock: the wall
clock to a fraction of a millisecond, never the same value twice in one tab, so
two fetches that began in the same millisecond still have an order. Each answer
a tab holds notes its moment — its own fetch's, the broadcast's, or the moment
of a write it published — and a newer one is never replaced by an older one,
whether the older one arrives on the channel or lands from this tab's own fetch,
before its disk write or after it. A read that a reset cancelled notes nothing
at all, so it cannot lower the moment of an answer that replaced it. The store
keeps the same order: a record carries its fetch's moment, and a write never
replaces a record whose fetch began later — the read and the write are one
IndexedDB transaction, which another tab's write cannot interleave with. And a
stored answer keeps that moment when it comes back into memory, at startup and
when a tab that waited on the lock reads it, so a delayed broadcast of an older
fetch cannot replace it either. A write is a request like any other, so
`publish` takes the `ticket` the session had when the write was sent, and a
write that lands under a later session publishes nothing.

`useGitHubSession` is where the confirmation comes from, and signing out empties
the store. The press stops every write at once, and the store is cleared and the
other tabs told only **after** the Worker has ended the session: a tab told
earlier would ask who it is, be told the old account by the cookie still
standing, and write that account's answers straight back. The same happens when
`withRefresh` ends a session no refresh could mend — `onSessionEnded` in
`src/lib/authFetch.ts` is how the cache hears it.

The left bar's list is the answer this was built for. It is on every page of
every tab, so `useOpenPulls` keeps it for `PULLS_STALE_MS` and a new tab draws
the rows the last load left before GitHub has been asked. A change of watch list
keeps the old rows on screen until the new ones arrive, and only within one
session: a sign-out or a change of account resets every answer, and rows carried
across it would be the previous account's private ones.

Records expire after `CACHE_MAX_AGE_MS`, a day, and `CACHE_SCHEMA_VERSION` is
the one thing to raise when a procedure's output changes shape — never the
commit sha, which would empty every reviewer's cache on every deploy. An answer
may go to disk only in part, through a function such as `withoutAttachments`; a
record that lost something on the way is marked incomplete, drawn on arrival and
fetched behind at once, and never taken in place of a fetch. The same function
answers `undefined` for an answer that must not be kept at all — one that
carries a failure, which the next load would otherwise show before it had failed
at anything. The channel carries the whole answer, because a message is not
storage.

A signed attachment address never reaches the disk. `pulls.get` and
`comments.conversation` are stored through `withoutAttachments`, so a reload
draws the title and the conversation at once and fetches the signatures behind
them. A viewed mark made in another tab moves the box here and leaves every fold
alone: `useViewedFiles` seeds `loaded` once per diff, and a later answer moves
`viewed` only, with the presses still in flight laid over it. The marks are
shared between open tabs and never stored, because the first answer for a diff
decides what starts folded and a mark GitHub has since dismissed would fold a
file nobody has read again. A press asks GitHub for the list afresh once it
lands rather than patching the list it holds: two tabs patching the same old
list at once would each erase the other's mark. A verdict is the one write that
is published as it is — a single value with nothing to merge — and it carries
the session's `ticket` from the moment it was sent.

A pull request's line comments are shared the same way, and the merge is the
part to get right. `useReviewComments` seeds its threads from the first answer
for a diff, and every later one — a comment posted in another tab, a reload —
goes through `mergeGitHubThreads` in `src/lib/commentMerge.ts`. What only this
tab knows survives it: an open composer, a message still on its way, a failure
with the reviewer's text in it, and the issue link a thread holds in memory. A
thread GitHub already has keeps the key this tab gave it, so its card is not
mounted again. A message that never reached GitHub is laid after GitHub's own
messages in that thread, failure and all, rather than lost to a later reply that
did — and a thread deleted elsewhere stays as this tab drew it while it holds
such a message, since that text is the reviewer's and nowhere else. After a
write GitHub took — a post, a reply, a delete — the tab asks for the list afresh
instead of patching it and publishing the result: two tabs patching the same old
list at once would each erase the other's comment. The answer reaches every tab
on the pull request, and each merges it in, the writing tab included.

**A patch and a whole file are kept too, and GitHub says whether they are still
right.** They are too large for the channel and too large to trust by age, so
they go to a store of their own, `blobs`, under the same account rules and a
budget of `BLOB_BUDGET_BYTES`, oldest use first out. The next ask sends the
stored ETag as `If-None-Match`; `/api/diff` and `/api/file` hand it to GitHub,
and a 304 comes back as a 304 with no body, which is the stored text confirmed
and none of the quota spent. Both the web diff host and the raw file host answer
it, and so does the API. A synthesized patch has no ETag and is never stored. A
tab that waited on another's download takes the stored text if it is younger
than the share window, and does not ask GitHub at all. A stored copy is read
under the confirmed account and no other, and a download waits for the
confirmation the way every request does. The whole read — the store, GitHub, and
the store again — is asked again when the session moves under it, and never
answers with a copy or a text from a session that is not the one on screen: a
file load runs outside React Query, and nothing would cancel it. A newer answer
that cannot be kept — no ETag, or over `MAX_BLOB_BYTES` — deletes the stored
one, so a tab waiting on the download never takes the copy it replaced. Every
write sweeps the expired blobs as well as the ones over budget, because a tab
left open past a day keeps writing and startup is not the only sweep it gets.

`patchQueryOptions` finds the cache through `sharedCacheOf(client)`, the client
its `queryFn` is handed, so the review dialog's prefetch of the next layer is
stored and checked the same way as the screen's own read, with no hook in reach.
React Query still holds the text for its five minutes; the blob store is what
the next load and the other tabs start from.

jotai's own `Provider` sits above all of it, in `AppShell`, and it is there for
the Worker rather than for the browser. Without it every atom would resolve
against one store held by the module, and a Worker isolate serves many requests
in turn: a value written while one page rendered would be a value the next
reader inherited.
