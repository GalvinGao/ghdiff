---
name: ghdiff-pull-list
description: >-
  Pull request list: grouping, stacks, scope tabs, status square in ghdiff. Use
  when touching PullRequestList, pulls.list, pullStacks.ts, pullScope.ts,
  PullScopeSwitch, the bar header fit, stack blocks, GitHub links in rows, or
  PullStatusMark / pullStatus.ts.
---

# Pull request list: grouping, stacks, scope tabs, status square

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## List shape, scope, stacks, links

**The pull request list is repository, then author, then stack.**
`groupPullsByRepo` in `src/lib/pulls.ts` produces that shape, `buildPullStacks`
in `src/lib/pullStacks.ts` produces the stacks, and everything still level with
something else goes by pull request number, newest first. GitHub has no stack
object to ask for, so a stack is read off the branches: one open pull request
whose base branch is another open pull request's head branch is stacked on it.
Stacks are built inside an author group, so two people never share one chain.

**The list has one scope, and the bar's header is where it is set.**
`PullScopeSwitch` sits between the name and the collapse button. It is a set of
tabs with a count each, and one is always chosen: All, Mine and Others share one
frame, because Mine and Others split All between them, and This Stack sits
apart, because it is a question about the pull request on screen and is drawn
only while that pull request has a stack of more than one. All is a tab of its
own and not the absence of a press: the first version was toggles that undid
themselves on a second press, and a row of unpressed buttons meaning everything
was a thing the reviewer had to work out. The tabs are one `tablist`, with the
arrow keys, Home and End, and a tab with nothing in it is disabled unless it is
the one chosen. With one tab to offer — signed out, and no stack on screen — the
switch draws nothing. `src/lib/pullScope.ts` holds the rules, and
`effectivePullScope` turns a stored scope the moment cannot honour — `stack` on
the home page, `mine` signed out — into `all` rather than into an empty list.
The list, the narrow bar and the switch all read that answer through
`usePullScope`, so the tab chosen can never be one the list is not drawing. The
narrow bar has no room for the switch and follows it anyway.

On a phone the switch is the `toolbar` of the sheet `PullListButton` opens: a
row under the title, the way iOS puts a segmented control under a navigation
title, inside the sticky bar that does not scroll away. It is part of the bar's
height, which `Dialog` states as `--app-sticky-top`, so the repository headings
the list pins under the bar pin under the toolbar too. It is part of the drag
handle as well, and `useSheetDrag` already leaves a press on a button to the
button. Its tabs are 32px tall. The sheet's title is the chosen tab's name, so
it names the list on screen rather than "Open pull requests" over Mine alone.

**The sheet does not move while it fills.** Three things used to move it, and
each was a fix of its own. A sheet is always at its full height — iOS's large
detent — so a skeleton a third of the screen tall no longer shoots up to the
full height when the answer lands. The switch has a skeleton of its own,
`ScopeSkeleton`, drawn from `expectedPullScopes`: the tabs a signed-in reviewer
will get, the stored tab already chosen, and the stack only when the stored tab
was the stack, because whether the pull request on screen has one is part of the
answer still on its way. The title follows the same guess. And a sheet's body is
not inside `AnimatedHeight`: that box clips with `overflow: hidden` while it
travels, which makes it the scroll container of anything sticky inside it, so
for every frame a tab change spent travelling the repository heading was pinned
`--app-sticky-top` below the top of the box, over a row. A card keeps the box,
and nothing sticky inside a card's body may rely on the dialog's scroll while it
does.

The sheet mounts only past hydration, through `useHydrated`. `PullListButton`
sits in the review route, which hydrates as a lazy chunk after the bar has
already read the stored scope, so a sheet rendered on that pass titled itself
with the stored tab where the server had the fallback, and React rebuilt the
route over the difference. The sheet is closed on the server and on the first
paint, so the wait is invisible.

Every tab has a `Tooltip` with its name, in the bar and in the sheet alike: the
glyph and the count are all a tab draws, and a narrow desktop window gets the
sheet as well. A tap on a phone leaves no label on screen, because Tailwind
applies `hover:` and `group-hover:` only under `(hover: hover)`. The name is
also in each tab as `sr-only` text, so the tooltip, which is `aria-hidden`, is
not the only place it is.

GitHub has no glyph for "my pull requests", so Mine and Others are composed from
octicons: the pull request glyph with a solid person or the outlined pair in its
lower right corner. All is the pull request glyph alone. The corner is cut out
of the pull request glyph with a `mask-image`, never with a ring painted in a
background colour, because the tab behind it changes colour when it is chosen.

**The bar's header measures itself, because what is in it decides whether it
fits.** The name, four tabs and the collapse press do not fit the default 272px
once a count has three digits, and a container query answers for the row's width
and knows nothing of the counts. So `useRowFit` takes the steps in `HEADER_FIT`
until the row fits and writes the steps taken into `data-fit`, which the classes
read as `data-fit~=step`. The name gives way to a home glyph first, because a
name truncated to one letter is no name and the way home has to stay; then the
tabs take their padding in; then All's count goes, because Mine and Others add
up to it; and last the other counts go and the row takes in its own padding. A
count that is not drawn is still in the tab's accessible name. Measured with
counts of 100: at 480px the row draws everything, at 320px the name is a home
glyph, at 272px the tabs are tight as well, and the row ends inside the bar down
to 200px.

The scope is stored under `ghdiff-show-own-pulls`, which held a boolean when the
one choice was whether to show the viewer's own. Both of its values still read —
`true` as `all`, `false` as `others` — so a reviewer who hid their own pull
requests is not shown them again by a deploy.

**A stack is a block, and both bar widths draw it.** A chain of more than one
pull request sits on a background of its own under `PullStackBadge`, the layers
glyph and the count. A pull request that stands alone gets neither, so the
background means one thing. The narrow bar draws the same block around the same
squares: which pull requests were chained, and whose they were, were the two
things collapsing the bar used to throw away. The block is an **inset ring**,
not a border — a border would indent the rows inside it by a pixel, and a
stacked row's square must land where a plain row's square lands.

The wide bar names the block. `Stack` sits at the left of the caption row and
the badge at the right, in the badge's own size and colour, so the two read as
one quiet line rather than a heading over the rows. The count alone left a
reader to work out what a background and a layers glyph meant, against an empty
half-row. The word is `PullRequestList`'s and never `PullStackBadge`'s: the
collapsed bar is the width of one square, and it draws the badge alone.

**A stack's caption opens the whole stack as one diff.** Beside the word,
`StackCompareLink` reads **Compare with main** — the base the stack lands on,
whatever its name — and opens the compare range from that base to the head of
the stack's last pull request, in ghdiff rather than on github.com. A row opens
one layer; this answers what all of them do to main before the first one merges.
The range is a merge-base range, so main's own later commits are not in it.
`stackCompareRange` in `src/lib/pullStacks.ts` draws nothing for a stack that
branches: two tips have no one head. The tip's head is read as a branch of the
base repository; a tip opened from a fork would need `owner:branch`, which
`PullSummary` does not carry.

**A group boundary is a rule, not a heading.** A heading sits closer to the rows
under it than the rows sit to each other, which is what a heading is for and why
it cannot also be the boundary: two authors read as one run. Both lists rule off
between repositories and between authors, and the rule is drawn from the index
rather than `:first-child`, because an author group is never the first child of
its section — the repository heading is.

**A name on screen that GitHub has a page for is a link to it, in a new tab.**
`src/lib/githubUrls.ts` builds every one of those addresses, so a query string
assembled at one call site cannot differ from the next: the repository heading
goes to the repository, the count beside it goes to the same rows on GitHub
(`is:pr is:open`, which is what GitHub's own Pull requests tab applies), the
author heading's arrow adds `author:` to that query, and the label in
`ReviewHeader` goes to the pull request, commit or compare range under review.
`GitHubTextLink` and `GitHubIconLink` in `src/components/GitHubLink.tsx` are the
two shapes: text that reads as itself until the pointer arrives, and a glyph
that is not there until the row is hovered. Both carry `target="_blank"` and
`rel="noreferrer"`, because ghdiff is a place a reviewer stays — a link that
replaced the diff would cost them the scroll position, the filter and the
fragment they had built up. An author's arrow keeps its space while it is
invisible, or every heading would move as the pointer crossed the list.

## Limits and status axes

**A repository answers with at most 100 open pull requests.**
`MAX_PULLS_PER_REPO` in `src/lib/rpc/router.ts` is 100 because that is the
largest single page GitHub gives: REST caps `per_page` there and GraphQL caps
`first`. Both queries sort by most recently updated, so what a busier repository
loses is what nobody has touched. Raising it past 100 buys nothing without
pagination.

**The review and the check axes need a credential.** `pulls.list` asks GraphQL
for `latestOpinionatedReviews`, `reviewDecision` and the head commit's
`statusCheckRollup`, none of which REST carries. GraphQL refuses an anonymous
caller, so a signed-out caller gets the REST list and `PullSummary.status` stays
**absent** — not `none`. Absent means "never asked", and `PullRow` leaves the
square off the row rather than claim there is no review and no CI. The lane the
square sits in is the list's to keep or drop, never one row's: one answer is
asked with a token or without one, so every row in it has the axes or none does.
A signed-out list drops the lane on every row and gives the titles its width; a
signed-in one keeps it on every row, so every number starts on the same pixel.

**The review axis is the reviews, and `reviewDecision` only adds to them.** That
field was the whole of the axis once, and it answers a different question:
GitHub computes it against the base branch's own rule about who has to approve,
so an unprotected repository answers `null` for every pull request it has, and
even a protected one goes stale — two pull requests on one branch each carried
one approval, in the same minute, and GitHub reported `APPROVED` for the first
and `null` for the second. So `reviewFromSource` in `src/lib/pullStatus.ts`
reads `latestOpinionatedReviews`, which is the newest verdict from each
reviewer, and lets `reviewDecision` contribute `APPROVED` or `CHANGES_REQUESTED`
on top. `REVIEW_REQUIRED` contributes nothing: it says a rule is unsatisfied,
and one approval out of the two a rule wants is still somebody's approval.
`DISMISSED` is the one state in that list which is not an opinion, and it counts
as unread. A grey square under a header that read **Approved** was the whole
complaint — `ReviewButton` asks `viewerLatestReview`, which is a review, and the
two now agree.

## The status square

**The square is the only glyph on a row.** The lifecycle octicon that stood
beside it repeated what the list already says — every pull request in the list
is open — and it took half the leading lane from the one glyph that carries new
information. `PullStateIcon` survives for `PullDetailsCard`, where the state is
named in words next to it. The one thing the square cannot carry is draft, so a
draft row gets a `Draft` chip and an open row pays nothing for it.

**The status square is GalvinGao/floodgate's, deliberately.** Left half review,
right half checks, white `+` when the author pushed after somebody asked for
changes. The colours are Primer's, defined per scheme as `--app-status-*` in
`src/globals.css`. floodgate paints the same square into the favicon of every
pull request tab, so a colour must keep meaning the same thing in both places:
change `src/lib/pullStatus.ts` and floodgate's `lib/pr-status.ts` together, or
not at all. floodgate's `normalize` still reads `reviewDecision` alone, so its
favicon is grey for the approved pull request whose square here is green. Carry
`latestOpinionatedReviews` over there.
