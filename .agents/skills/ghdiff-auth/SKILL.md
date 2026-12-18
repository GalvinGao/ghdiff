---
name: ghdiff-auth
description: >-
  GitHub App sign-in, sealed session cookie, refresh, sign-out, legacy token
  migration, account panel in ghdiff. Use when touching src/lib/session.ts,
  src/lib/server/session.ts, src/routes/api/auth/, resolveGitHubToken,
  authFetch.ts / withRefresh, legacyToken.ts, GitHubAccountPanel, or anything
  about credentials.
---

# GitHub App sign-in, sealed session cookie, refresh, sign-out, legacy token migration, account panel

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Auth and session

**The credential never reaches the server's disk, and no script can read it.** A
reviewer signs in through the ghdiff GitHub App. What comes back is a
user-to-server access token, good for eight hours, and a refresh token good for
six months; both go into one `httpOnly` cookie the Worker seals with AES-256-GCM
and hands to the browser. There is no session table, no per-reviewer record, and
nothing kept between requests — a dump of everything this Worker persists is one
KV key holding an integer, so `SESSION_SECRET` on its own opens nothing, because
nothing sealed is stored anywhere for it to open.

`httpOnly` is what the personal access token could not have. This app renders
comment bodies that any GitHub user can write, through `rehype-sanitize`, and a
credential in `localStorage` is one hole in that filter away from being read.

`resolveGitHubToken` in `src/lib/server/github.ts` is where the three sources
meet, most specific first: a `Bearer` header, then the sealed cookie, then
`GITHUB_TOKEN`. The header wins because a caller that named a credential meant
that one — which is what keeps curl and a script working with a personal access
token even though nothing in the interface offers one. `GITHUB_TOKEN` is last,
and it is a single-user deployment's way to skip the browser step entirely.

It also answers `fromSession`, and that is the only thing that reads it: a
viewer resolved from `GITHUB_TOKEN` has no sign-out to offer and one resolved
from the cookie does, so `viewer.get` forwards it and the account menu draws the
button from it rather than guessing from the viewer.

`accessTokenUsable` is asked there **without** the refresh skew, and
`accessTokenFresh` with it. They are two different questions. A token five
minutes from its expiry still works, so the first says yes; the second is what
the refresh route asks, and the skew is there because GitHub's clock and this
Worker's are not the same clock. Answering the first question with the skew
would drop a signed-in reviewer to anonymous for those five minutes.

**A sealed cookie is guarded by six things, and none of them is a store.** Each
is a few lines and none adds a dependency; `src/lib/session.ts` holds the ones
with no cipher in them and `src/lib/server/session.ts` the rest.

A **per-seal key**: `HKDF-SHA256` over `SESSION_SECRET` with sixteen fresh
random bytes as the salt, and the salt travels in the cookie. One key never
seals two cookies, so GCM's nonce-reuse cliff is not reachable even in
principle.

A **keyring, not a secret**: `SESSION_SECRET` parses as a comma-separated list.
The first seals and every one of them is tried on the way in. GCM authenticates
what it opens, so a wrong key simply fails and no key id has to travel — and a
rotation costs nobody their session, where one key would sign out every reviewer
at once. An unset secret answers with nothing, which is a deployment that serves
public diffs and cannot sign anybody in; a secret that is set and is not a key
throws, because that is a typo and a loud failure is what tells somebody so.

The **`__Host-` prefix** on both cookie names. The browser enforces it:
`Secure`, `Path=/`, and no `Domain` at all, so no subdomain of ghdiff.com can
write the session cookie and none can fix a session onto a reviewer.
`SameSite=Lax` plus `originAllowed` on every mutating route is the CSRF pair —
the first for every browser that honours it, the second for the check that does
not depend on one.

An **absolute lifetime**. The payload carries `issuedAt` and a refresh carries
it forward unchanged, so `SESSION_MAX_AGE_MS` is a ceiling and not a window that
rolls. 180 days, inside GitHub's own six months, so the ceiling and not GitHub
ends a session that is in use. It was thirty, and a month after each sign-in the
browser dropped the cookie with nothing on screen to say so: the next request
went to GitHub as nobody, and on ghdiff.com nobody is a Cloudflare address whose
anonymous quota other Workers have already spent, so the reviewer read "rate
limit reached" where they should have read "sign in again".

**Refresh reuse treated as theft.** Any failure but one clears the session.

**Revocation at GitHub on sign-out.** `DELETE /applications/{client_id}/token`
with the client id and secret as HTTP Basic, awaited inside the request rather
than in `waitUntil`: a sign-out that reported success before the revocation
landed would be reporting something it did not know. This is the answer to the
one thing a session table is genuinely good for — GitHub **is** the session
store, the reviewer can revoke ghdiff from their own settings page at any
moment, and every cookie dies with it. Both cookies go whatever GitHub says: a
revocation that failed leaves a token outliving its session, which is a shame,
where a cookie surviving the press would leave a reviewer signed in after asking
not to be.

None of this stops a stolen cookie, and nothing here pretends to. A cookie is a
bearer credential. What the six do is bound how long one lasts and give the
reviewer one press that kills it.

The split-key design — ciphertext in KV, half the key in a cookie and stored
nowhere — is the right answer the day ghdiff keeps anything server-side per
reviewer. Not before: there is nothing to keep, and KV is eventually consistent,
so a refresh written in one location can be invisible in another for up to a
minute. That is a session that breaks at random for a travelling reviewer, and
strong consistency means a Durable Object, which this file already turned down
for the served counter.

**One route spends a refresh token, and the cookie is the single-flight.**
GitHub's refresh token is single-use: spending it invalidates it and the access
token beside it, and a second caller spending the same one gets nothing. A
refresh folded into each request would race itself the first time a reviewer had
two tabs open. So `/api/auth/refresh` is the only place, and two of its answers
make the race harmless without a lock or a store.

A refresh that is **not needed** answers 204 and writes no cookie. The tab that
arrives a moment after another one refreshed finds a live token in the cookie
the browser now holds, and is told there is nothing to do.

A refresh GitHub refuses with `bad_refresh_token` **also** answers 204 and
writes no cookie. That answer means somebody already spent this refresh token,
and the overwhelmingly likely somebody is another tab whose new cookie the
browser is holding right now — a cookie this request cannot see, because the
browser sent the old one before the new one existed. So the route breaks nothing
and lets the caller retry, and the retry carries the newer cookie. In the other
case — a refresh token spent where this browser will never see the result,
revoked at github.com or taken — the retry carries the same dead cookie and gets
the same 401, and `withRefresh` ends the session on that second 401 through
`/api/auth/signout`, the route that already knows how to end one. It is the one
place that sees both answers: a 401 after a 204 is the proof the race had no
winner here, and without that press a cookie no refresh can mend would cost a
refresh and an error on every load for the rest of its 180 days. The wrong guess
costs one request; the opposite wrong guess would sign a reviewer out for having
two tabs open.

**A spent token is answered 401, because nothing else asks for a refresh.**
`withRefresh` calls the refresh route after a 401 and at no other time, and for
one deploy no read produced one: `resolveGitHubToken` found the dead token,
answered with no token, and every read went on anonymously — `viewer.get` said
nobody was signed in and a private diff came back Not Found, eight hours into a
sign-in good for 180 days. Only a write reached `requireToken`'s 401, so
pressing Approve mended a session a page load could not. `refreshDue` in
`src/lib/session.ts` names the one state — inside the ceiling, access token
spent, refresh token live — and the three routes that read the cookie answer it
with 401 before GitHub is asked: the RPC handler through one middleware over
every procedure, so the client decodes a sentence rather than a body it cannot
parse, and `/api/diff` and `/api/file` as `text/plain`. It outranks
`GITHUB_TOKEN`, or that reviewer's ninth hour would be spent as the deployment's
own account. A session past the ceiling or with no refresh token gets no 401 and
is anonymous, as it always was: there is nothing to send the browser to fetch.
`describeReviewFailure` gives the status the setup button, since by the time a
401 reaches the panel the refresh has failed and the session is gone.

Inside one tab the same job is a promise. `withRefresh` in
`src/lib/authFetch.ts` wraps every call this app makes to its own Worker: a 401
asks `/api/auth/refresh` once, through one module-level promise however many
requests hit 401 together, and then sends the request again. It takes a
**function** and not a request, because sending reads a body and a body is a
stream — the RPC link takes its `Request` apart and rebuilds it per attempt,
which also sidesteps `worker-configuration.d.ts` putting Cloudflare's own
generic `Request` in the global scope of a browser module.

**No hook carries a credential any more.** The cookie is same-origin and the
browser attaches it itself, so `useOpenPulls`, `usePullDetails`,
`useSubmitReview`, `useReviewComments`, `useReviewPatch` and `useDiffFileLoader`
each lost a `token` option, a dependency, and the chance of sending a stale one.
`RpcContext` on the client is gone with them.

`useGitHubSession` has no version counter either, and that is deliberate rather
than an omission. A sign-in leaves the site and comes back to a fresh document.
A sign-out calls `location.assign('/')` — the one moment when everything already
fetched under a credential should stop being on screen, rather than re-render a
private diff into an error panel. Neither press needs a hook told to re-run.

**The one redirect nobody asked for, and the gate that keeps it rare.** An older
build kept a reviewer's personal access token in browser storage under
`ghdiff-github-token`. Nothing sends it any more, so it authenticates nothing —
and honouring it for a release was the other plan and is wrong: the header beats
the cookie in `resolveGitHubToken`, so a browser still sending an old token
would go on using it after the reviewer had signed in, with no way to tell whose
account their comments carried.

So `useGitHubSession` deletes it. Not quietly, though, and this is the part
worth getting right: **deleting it from storage revokes nothing.** That token is
live at GitHub for whatever is left of the ninety days the old form asked for,
and a reviewer who is never told it was there will leave it valid. Wording that
called it cleared, revoked or safe would read as "the credential is dead" and
produce exactly that outcome. So the first load after this change sends them to
`/setup?migrated=true`, and `MigrationNotice` says the token is gone from this
browser **and** that GitHub still accepts it, with a link to
`personalAccessTokensUrl()`. Naming GitHub as the one that still accepts it is
what shuts the wrong reading down — "it has been removed" alone invites "so it
is dealt with".

A notice on that page rather than a dialog over it. The page exists to explain
this, so a modal would have to be dismissed before any of the three steps could
be read — and it would take the revoke link with it, which is the one thing in
there to act on.

The gate is `heldLegacyToken` in `src/lib/legacyToken.ts` and nothing else,
because ghdiff works signed out and an anonymous visitor pulled off the diff
they asked for is a plain regression. Four readings, one of which moves:

| The browser              | The key                                                             | What happens       |
| ------------------------ | ------------------------------------------------------------------- | ------------------ |
| never set a token        | absent                                                              | nothing            |
| set one, then cleared it | absent — the old `writeStoredString(key, null)` called `removeItem` | nothing            |
| set one and left it      | present                                                             | one redirect, ever |
| refuses storage          | unreadable, and the read throws                                     | nothing            |

An empty value is checked for as well, though nothing ever wrote one: the cost
is one condition and the failure it prevents is a navigation nobody asked for.
The key is deleted **before** the navigation, so a reviewer who presses back
arrives at a browser with nothing left to migrate. `legacyToken.test.ts` is what
holds all of that, and it is the anonymous rows it is really about.

**Nothing signs in except `/setup`.** The home page row, the header control and
the failure panel are all plain links to that page; `session.signIn()` has one
caller left, which is step one of the page itself.

That is one press more than going straight to GitHub, and it is the trade this
app wants. Signing in is only the first of two things GitHub needs, and a
control that jumped to GitHub left the second to be discovered later as a 404 —
the exact confusion `/setup` exists to remove. It is also why none of those
three says **Sign in with GitHub** any more: a button promising a redirect it
does not make is a small lie, so each says where it goes.

**The account popup manages accounts, not just the account.** A GitHub App keeps
two facts apart: who a reviewer signed in as, which decides whose name their
comments carry, and which accounts ghdiff is installed on, which decides what it
can read at all. `GitHubAccountPanel` shows both — the identity, then every
installation with its reach and a **Configure** link to GitHub's own settings
for it, then a way to add another, then **Sign out**. A panel that showed only
the first would answer the less useful of the two questions, and a reviewer
would have to leave the diff to answer the other.

It is only ever opened by somebody already signed in; both entries to it are
drawn from the viewer, and a signed-out reviewer gets a link to `/setup`
instead.

`active` is not decoration. The Radix menu it sits in is unmounted while closed,
so being rendered there is the same fact as being on screen — but `Dialog` is
the platform's `<dialog>` and keeps its children mounted either way, so the home
page's copy would spend two GitHub requests on every visit, opened or not. The
menu passes `active`, the dialog passes its own `open`.

Which row belongs to the diff on screen is read off the path by
`useCurrentAccount`, the way the left bar reads the pull request it marks —
nothing hands it down, and it is right over a review, the home page and a 404
alike. `useCurrentPull` answers only for pull requests; this one answers for any
target, because a commit and a compare range have owners too.

`InstallationRow` is shared with `/setup` and takes its wrapper's classes from
the caller. The page puts these on cards down a wide column and the popup puts
them bare in about 296px; everything inside is the same at both widths and the
box around them is not. Measured at 296px, a long organization name truncates
rather than pushing **Configure** off the row. The reach caption is allowed to
wrap to two lines there — "No repositories selected" is the line that explains a
404 nothing else explains, and clipping it to fit would hide the one thing the
row is for.

It names no permissions. GitHub's own consent screen names every one the App
asks for, it is the only authoritative statement of them, and a list here would
be free to drift from the registration it described. The registration is written
in the `ghdiff-ops` skill instead.

A sign-in that fails has nowhere to draw a panel — the callback is a redirect —
so `authFailureUrl` puts the reason on the address as `ghdiff_auth`, the screen
reads it once and takes it back out with `replaceState`, and the line appears
under the home page's sign-in row or on the review screen's own notice strip.
`authFailureMessage` uses `Object.hasOwn` and not `in`: the value arrives in the
address bar where anybody can type one, and `in` walks the prototype chain, so
`?ghdiff_auth=toString` would otherwise put a function's source on screen as a
sentence.
