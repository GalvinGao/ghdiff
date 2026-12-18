---
name: ghdiff-failures-and-copy
description: >-
  Rate limits, 404s, /setup, and how on-screen copy is written in ghdiff. Use
  when touching reviewFailure.ts, rateLimit.ts, ReviewStatusPanel, /setup,
  installations.ts, or writing any user-facing message.
---

# Rate limits, 404s, /setup, and how on-screen copy is written

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Failures, /setup, copy

**A spent quota is one status, and the panel asks for a sign-in.** GitHub
reports the primary rate limit as 403 on `api.github.com` and as 429 on the web
diff host, and a 403 is also its answer to an invisible repository and to a
request that names no user agent. `rateLimitedStatus` in `src/lib/rateLimit.ts`
reads `retry-after` and `x-ratelimit-remaining: 0` to tell those apart, and
every throw in `src/lib/server/github.ts` reports 429 for a quota that is gone,
so nothing downstream has to ask which 403 it holds. `describeReviewFailure` in
`src/lib/reviewFailure.ts` then turns that status into the panel's copy and its
button: a signed-out browser over the limit leads with **Sign in with GitHub**,
because "Try again" against a spent anonymous quota does nothing for the rest of
the hour while signing in takes the ceiling from 60 requests to 5000 on the next
one. A signed-in reviewer over quota gets the retry alone — there is no second
account to add, and the hour is all that is left. That button is one press and
no dialog: `session.signIn()` leaves the site, and `returnTo` carries the
fragment, so the sign-in comes back to the very lines the reviewer was reading.

Not Found is the other failure with a fix, and the one that does not look like
it has one. GitHub answers 404 both for a diff that is not there and for a diff
the caller may not see, deliberately: an answer that told the two apart would
confirm that a private repository exists. So the panel guesses out loud, and the
guess turns on whether the reviewer is signed in.

Signed out, the answer is the repository is probably private, and the fix is to
sign in. Signed in, it is almost never the credential: the sign-in worked, and
telling that reviewer to sign in again sends them to redo a step that already
did what it could. It is the step a personal access token never had. A GitHub
App reaches only the repositories it is **installed** on, so a signed-in 404
means ghdiff is not installed on this one — `ReviewFailureAction` calls that
`install`, and it leads to `/setup` rather than to github.com.

**`/setup` is where a 404 gets answered instead of described.** A panel can say
one sentence and offer one button. What it cannot do is answer the question
behind the sentence, which is not "what went wrong" but "what is still missing"
— and under a GitHub App two things can be, in a fixed order. Signed in with no
installation reads exactly like signed out. An installation on the wrong account
reads exactly like no installation at all. An installation whose chosen list is
empty reads like success from every angle and still answers 404 for everything.

So the page checks each in turn, and every step reports its own state from what
GitHub answered rather than from what the reviewer was told to do — a step is
done because it is done, and the rail cannot claim progress the App does not
have. `installations.list` is what it asks: `GET /user/installations` is a
user-to-server endpoint, so it answers for this token's own user and this App
with no App-level JWT, and `src/lib/server/installations.ts` counts the reach of
each chosen list with one further request apiece. That count is the whole point
of the row — "installed" is the fact the reviewer already believes by the time
they are reading it, and the figure beside it is what explains the 404 they are
still getting. `describeInstallationReach` gives zero its own sentence for the
same reason.

Two callers, and they know different things. The review panel knows the path the
diff would not load from and sends `from`, which also gives step three somewhere
to go back to. `PullRequestList` knows only that a repository would not list and
sends `account` — that list used to print GitHub's own "Could not resolve to a
Repository" and stop, which was the least useful message in the app for the one
condition a reviewer meets most. It still cannot say whether the repository is
absent or merely unreachable, because GitHub deliberately answers both the same
way, and it does not pretend to: it names the one cause that can be acted on. It
offers that once, and only when signed in, and only when every failing row
shares one owner — two accounts failing is a general question, and `undefined`
is what asks it.

Step three is a plain `<a>` and a whole page load, not a `Link`. The point of
going back is a fresh request to GitHub under an installation that did not exist
a minute ago. And nothing polls for step two: a reviewer installs in the other
tab, comes back knowing they have finished, and presses **Check again**.

**Copy on screen is spoken, not written.** Every line a reviewer reads — the
error panels, the empty states, the account panel, the buttons, the server's own
failures — says the likely cause and the next step and then stops. The comments
in this repository are composed prose and stay that way; the interface is not. A
reviewer meets a message when something has gone wrong, or when they do not yet
know what to do, and a sentence they have to parse twice costs them more than it
tells them. `agy -p` wrote the current wording against that brief — every line
of `/setup`, the four failure panels, the four sign-in failures in
`githubApp.ts`, the reach captions in `installations.ts`, and the three
entry-point labels. Write a new message the same way, not in the register of the
code around it.

Which is why no test asserts a whole sentence. `reviewFailure.test.ts` and
`installations.test.ts` check the decision — which button appears, that zero is
not a plural, that a signed-in reviewer is never told to sign in again — and
match the message only against the fragment that carries its meaning. A test
that pinned the prose would fail on every copy pass and would have said nothing
about whether the panel offers the right thing.
