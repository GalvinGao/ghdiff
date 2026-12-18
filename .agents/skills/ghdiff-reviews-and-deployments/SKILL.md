---
name: ghdiff-reviews-and-deployments
description: >-
  Review verdicts, stack approve-and-next, GitHub error messages, deployment
  menu in ghdiff. Use when touching ReviewSubmitDialog, reviewDecision.ts,
  ReviewButton, stackReview.ts, githubError.ts, DeploymentMenu, deployments.ts
  or useDeployments.
---

# Review verdicts, stack approve-and-next, GitHub error messages, deployment menu

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Reviews and deployments

**A failure GitHub explained must reach the reviewer explained.** GitHub answers
most failures with the useful sentence in the body's top-level `message` — "Not
Found", "Bad credentials", the rate limit's own line. A **validation** failure
is the exception: there `message` is only the status name, and the reason sits
in `errors[].message`. Reading the top level alone is what put **Unprocessable
Entity** in front of a reviewer who had tried to approve their own pull request,
which is a true sentence and the least useful one available.
`gitHubErrorMessage` in `src/lib/githubError.ts` takes the detail when there is
one and changes nothing otherwise, and `githubError.test.ts` pins both halves —
the 422 that has a reason, and the ordinary failures that must keep behaving as
they did.

**A review is a verdict, and it is one press.** `reviews.submit` posts to
`/pulls/{n}/reviews` with GitHub's own `event`, and `src/lib/reviewDecision.ts`
holds the three and the one rule that separates them: `REQUEST_CHANGES` and
`COMMENT` are nothing without words, and `canSubmitReview` is what disables
those buttons rather than letting a 422 arrive after the reviewer has written
them. `ReviewSubmitDialog` gives each event a button of its own instead of a
radio group and a Submit: GitHub asks twice because it has a batch of pending
line comments to send with the verdict, and this app has none — a line comment
is posted where it is written. A failure keeps the dialog open with GitHub's own
sentence in it, because GitHub is the one that knows a reviewer cannot approve
their own pull request. A verdict that lands reloads the open pull requests,
since the review half of every row's square has just changed.

**A grey button says why it is grey.** Two things stop a verdict, and they are
not the same kind of thing. A missing note is the reviewer's to fix and clears
the moment they type. Their own pull request never clears — GitHub refuses an
approval and a change request from whoever opened it, and answers 422 if asked,
which is how this was found: pressing **Approve** on your own pull request
returned a bare "Unprocessable Entity". So `reviewBlock` in
`src/lib/reviewDecision.ts` returns a reason rather than a boolean, and
`own-pull-request` is asked before `needs-note`: on your own pull request a note
would change nothing, and sending a reviewer to write one is sending them to do
work for no result. `isOwnPullRequest` compares logins without case and answers
no when either side is unknown, which is the safe default — it leaves all three
offered and lets GitHub decide.

The reason reaches the reviewer twice, because the two ways of reading a screen
need different things. A standing line beside the buttons is real text in the
DOM, so it is there without hovering and a screen reader gets it; only one
shows, and ownership wins over the note because it is the fact that cannot be
acted on. Per button, a `Tooltip` carries the precise sentence, and the button's
own `aria-label` becomes its label plus that sentence — the tooltip's text is
`aria-hidden`, so without that a screen reader is told a button is unavailable
and never why.

Two measurements shape those tooltips, and both were surprises. `buttonClass`
sets `disabled:pointer-events-none`, which sounds like it would kill a CSS-only
tooltip on a disabled control — it does not, because `Tooltip` hovers on the
wrapper it puts around the control and the pointer passes straight through to
it. And the buttons are the **last row of a scrolling dialog**, so `side`
matters twice over: a label below them is outside the content box and gets
clipped, and a centred label on the rightmost button hangs out the side — which
turns into a horizontal scrollbar across the whole dialog, because a box with
`overflow-y: auto` has an `overflow-x` of `auto` whether it asked for one or
not. `top-end` plus `wide` is what keeps a sixty-character reason inside a 480px
dialog, and it was verified by measuring all four edges rather than by looking.

**A verdict already given is what the button says.** `reviews.mine` asks GraphQL
for `viewerLatestReview`, the one field that answers "what did this token's own
user decide about this pull request" — REST answers with every review by
everybody, over as many pages as the pull request has collected, and the caller
would then have to ask GitHub who it is. `reviewVerdict` in
`src/lib/reviewDecision.ts` reads that state, and `PENDING` and `DISMISSED`
answer with nothing: a draft nobody sent and a verdict GitHub took back are not
decisions. `ReviewButton` then says **Approved** rather than **Review**, in the
tone `PullStatusMark` paints the same verdict in, so one green means one thing
in the header and in the left bar. The button still opens the same dialog,
because GitHub keeps every review and follows the newest — a second one is how a
reviewer changes their mind. Everything about this needs a token, since the
verdict is the token's own, and a failure to read it is reported nowhere: the
button falls back to the offer it would have made anyway.

**The team's verdicts sit above the reviewer's own.** `reviews.team` reads the
last fifty reviews through GraphQL, and `recentTeamReviews` in
`src/lib/reviewDecision.ts` keeps the five newest that are somebody else's
decision: not the viewer's own (`viewerDidAuthor`), not a bot's, not `PENDING`
or `DISMISSED`, and not a `COMMENTED` review with no body — that is how GitHub
files a reply in a line thread, and on a busy pull request those replies would
push every verdict off the list. `ReviewSubmitDialog` draws the list under its
title bar and draws nothing when it is empty. The rows are drawn on the
popover's first paint and only the ages wait for the open, because the ages sit
at the right edge of each row, where their arrival moves nothing. `VERDICT_ICON`
and `VERDICT_COLOR` in `src/components/reviewVerdictStyle.ts` are shared with
the header's button, so an approval is one glyph in one green in both places.

**Inside a stack, Approve is Approve and next.** A stack is reviewed in order,
so an approval ends one layer and starts the next, and the dialog makes that one
press. `stackPosition` in `src/lib/stackReview.ts` reads the place off the same
list the left bar draws — `flattenStacks` order, so the next layer is the row
under this one — which means a repository nobody watches has no stack here and
Approve behaves as it always did. The dialog names the next layer before the
press, by number and title, and on the last one it says why Approve stays put: a
reviewer who has pressed it three times expects a fourth to move. Request
changes and Comment never move, and a failure keeps the dialog open as before.
The line is not drawn on your own pull request, where Approve is not offered.

The screen is keyed by target, so the screen that pressed is gone before it
could say the verdict landed. `useStackHandoff` is a jotai atom that carries the
one fact across the navigation, and the screen it names takes it on mount and
shows a `Toast`; the last layer sets the same toast on itself. Nothing is
stored, because a reload is a new visit.

**And the next layer's patch is already downloading.** The patch is a React
Query query, `patchQueryOptions` in `src/hooks/useReviewPatch.ts`, keyed by
`reviewTargetKey`. The dialog opening on a stack prefetches the next layer's,
and that screen's own query finds the answer — or the download still on its way
— under the same key. The dialog and not the screen is the trigger, because a
patch fetched when a twenty-minute read began is twenty minutes old. A patch is
fresh and kept for five minutes, one figure for both: long enough for a note to
be written between the open and the press, short enough that the branch has not
moved under it, and short enough that tens of megabytes are not held for
nothing. It never refetches on focus or reconnect, since a diff must not change
under its reader, and never retries, since a 404 or a spent quota is an answer.
Only the text is cached: parsing a prefetch would freeze the tab under a
reviewer still typing a note, so the screen that reads the patch parses it. A
prefetch is a serve to the footer's counter whether or not it is read.

**The deployments sit first in the header's right group, and arrive last.**
`DeploymentMenu` reads GitHub's Deployments API and nothing else. That is where
GitHub's own **View deployment** button reads from, and it is provider-neutral:
Vercel, wrangler-action with a `gitHubToken`, and every workflow that calls
`createDeployment` land there. A provider that only posts a bot comment is not
read, because a parser per bot is a parser that breaks the day the bot rewords
itself. The button is drawn only once GitHub says there is something deployed,
and the group is pinned to the right edge, so arriving at its left end moves
nothing.

The menu answers two questions, in that order. **Latest** is one row per
environment, in name order so a poll never moves a row under the pointer, and
each row says where that environment stands against the head —
`latestByEnvironment` in `src/lib/deployments.ts` reads it as `current`,
`building`, `failed`, `waiting` (no build of the head yet, and its checks are
still running) or `outdated` (no build of the head, and nothing running that
will make one). A press opens the newest build that works, which is older than
the head for every reading but `current`, and the row prints that build's sha,
not the head's. **All** is every deployment, newest first, and an older commit's
row is drawn faint. It is left out when it would only repeat the rows above.

`inactive` is not a failure. GitHub marks a deployment inactive when a newer one
in the same environment succeeds, and a preview host keeps every build at its
own address, so the link still answers. A deployment with no status for an hour
is `unknown` rather than in progress forever, because Actions can create one and
be cancelled before it reports anything.

**A Cloudflare Pages branch alias is rebuilt, not read.** wrangler-action
records the build's own address, `<8 hex>.<project>.pages.dev`, and the alias
that follows the branch's newest build — the address a preview comment calls
**Branch (latest)** — reaches GitHub nowhere. `pagesBranchAlias` makes it from
the branch the deployment names by Cloudflare's rule: lower case, every
character that is not a letter or a digit replaced by `-`, cut at 28, and no `-`
left at the end. Four live aliases on troph-team/lilja pin it in the tests, one
cut mid-word and one cut on a `-`. Only the Latest row uses it; a row in All
opens its own build.

wrangler-action creates its deployment after the upload succeeds, with one
`success` status. A Pages build in progress or failed is therefore not a
deployment at all, and `waiting` and `outdated` are how the menu reports it: the
head's check rollup, read in the same query, says whether something is still
running.

**`environment_url` is untrusted.** Anybody who can create a deployment writes
it, and a `javascript:` address in an `href` runs in this origin.
`safeDeploymentUrl` keeps http and https and drops everything else, on the
server, before the address reaches a component.

**The poll is React Query's, and it stops.** `useDeployments` polls every 15
seconds while `deploymentsInFlight` says the answer is about to change — a build
of the head still going, or head checks running while an environment has no
build of the head — for ten minutes per head at most, backing off on failure,
and not at all while the tab is hidden. A pull request with no deployments is
never polled: most repositories deploy nothing, and every one of them has checks
that run. The schedule, the single request in flight, the retry and the answer
kept through a failure are all the library's. The share window is a little under
the poll, so two tabs on the same diff make one request per poll between them,
and nothing about a build is written to disk: last load's state of a build is
the one answer here certain to be wrong.

A caller with no token is asked once and never polled. GraphQL refuses it, so
the server reads REST instead — the head, its deployments, and one status per
environment, at most three — which is up to five of sixty requests an hour. It
gets the head's builds alone and no check rollup. A signed-in reviewer gets one
GraphQL query: the newest twenty commits of the pull request, ten deployments
each, and the head's rollup.

The App needs **Deployments: Read-only** for any of this, and an owner has to
accept the new permission before GitHub will answer. Until then GitHub answers
"Resource not accessible by integration", and `readDeployments` reads that as an
empty list: the header draws no menu, which is what a repository that deploys
nothing draws too, and a reviewer cannot fix somebody else's installation from a
diff.
