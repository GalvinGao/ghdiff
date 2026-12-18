---
name: ghdiff-app-shell
description: >-
  App shell, routes, left bar (PullRail), home page, watch list and watch offer,
  footer, tooltips in ghdiff. Use when touching __root.tsx/AppShell, the splat
  review route or adding a top-level route, PullRail visibility/width/collapse,
  the home page, WatchOfferDialog, the footer build sha, or Tooltip.
---

# App shell, routes, left bar (PullRail), home page, watch list and watch offer, footer, tooltips

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Shell, routes, left bar, home page

**The left bar belongs to the app, not to a screen.** `src/routes/__root.tsx`
mounts `AppShell`, which is the bar plus whatever page is open. Moving between
pull requests never unmounts it, so the list is fetched once per session. The
bar reads the pull request on screen out of `useLocation()` rather than being
told, which is what lets it sit above the home page, a review, and a 404 alike.

**A review URL is github.com's own path, at the root.** `src/routes/$.tsx` is a
splat over the whole path, so `ghdiff.com/owner/repo/pull/123` is the github.com
URL with the host swapped and nothing else. Every static route — `/` and each
`/api/...` handler — outranks the splat, so adding a static route is safe and
adding a top-level _page_ route is what would shadow a repository owner of that
name. `/setup` is the one static **page** route besides `/`, and it is the case
that rule is there to catch. `github.com/setup` is a real account — but ghdiff
has no route for a user profile and never did, so
`gitHubTargetFromSegments(['setup'])` answers with nothing and `/setup` was
already a 404. It claims a dead address rather than shadowing one a reviewer
could reach. Check that before adding another: a name GitHub serves a _diff_
under is a name this app cannot take.

`src/routes/gh/$.tsx` is the old prefix and holds no component: its loader
throws a `redirect`, which keeps every link already written alive. `PullRail`
reads through a leading `gh` segment for the one navigation the redirect takes.

**The left bar is not there when it has nothing to list.** `PullRail` returns
`null` while the watch list is empty, because an empty column beside a diff is a
promise the app cannot keep. The test is
`watched.hydrated && repos.length === 0` and not `repos.length` alone: browser
storage is read after mount, so an unread watch list looks empty, and hiding the
bar on that reading would unmount it and re-mount it on every load. With the bar
away, `ReviewHeader` takes its `showBrand` prop and carries the way home, so no
screen is a dead end.

**The first paint of that bar is settled in the document head.** `hydrated` is
false for one paint, and the server already sent the bar's markup, so a reviewer
who watches nothing saw the column arrive and then leave. `WatchedReposScript`
reads the same key before the body is parsed and writes `data-watching` on the
document; `html[data-watching='no'] [data-app-rail]` in `src/globals.css` keeps
that paint empty, and React's answer lands after it and agrees. Every reading
that leaves `useWatchedRepos` empty has to reach `'no'` there — no key, a value
that is not an array, and storage that throws alike — or the flash returns the
other way round. `PullRequestList` takes `hydrated` for the same reason: an
empty `repos` before the read is the default, not an answer, so it draws
`PullListSkeleton` and does not tell a reviewer who watches five that they watch
none. It draws the same skeleton whenever a request is in flight and it has no
rows, which is the other half of that: the moment after the first repository is
watched, `useOpenPulls` still holds the empty answer it gives an empty watch
list, and "no open pull requests in it" is a wrong answer to a question GitHub
has not been asked yet.

The attribute belongs to the watch list from then on, and `AppDataProvider`
writes it on every change once `hydrated`. The head script settles the first
paint and nothing else, so a stale `'no'` would go on hiding the bar with the
CSS after the reviewer watched their first repository — which is exactly the
reviewer the rule is there for, and exactly the moment the bar has to arrive.

**The home page holds the watch list itself, not the pull requests it makes.**
The bar lists those on every page, this one included, so a second copy of the
bar down the home page was the same rows twice. What the home page has that the
bar has not is the way to change the list, and `WatchedReposEditor` is there in
the open rather than behind a button: the bar is not drawn at all for a reviewer
who watches nothing, so on their first visit this section is the only way in.
`PullRail` keeps `WatchedReposDialog` for the same editor, because a reviewer
reading a diff cannot lose it to a navigation home.

**A reviewer who watches nothing is asked once per repository.** `PullRail`
draws nothing while the watch list is empty, so the one feature that makes
ghdiff somewhere to stay is invisible to exactly the reviewer who has not found
it yet — and a reviewer who arrived from the userscript button has never seen
the home page, where the editor sits in the open. `WatchOfferDialog` goes to
them instead, on the repository they are already reading, and offers to watch it
in one press.

Three things keep that from being a nag, and each of them is why it is a
component rather than a condition inside `PullRail`.

It is asked once per repository. `watchOfferPreference` holds the repositories
the offer has been made for, so **Not now** is final for the repository on
screen and says nothing about the next one — declining is an answer about this
diff, not about the feature, and a reviewer who has not found the bar yet is
still worth asking when they open somebody else's code. It records the asking
and not the answer, so Add lands there beside Not now: that costs nothing, since
the offer only reaches a reviewer whose watch list is empty and Add is what
fills it, and it buys the case no `onClose` can cover — a reviewer who closes
the tab with the window open has been asked, and the write on open is what
remembers it. Nothing trims the list: forty bytes a row against a five megabyte
store is no reason for a cap whose only effect would be to ask somebody twice.

That key held a bare `true` or `false` for one deploy, and the codec refuses
anything that is not an array, so a browser from that afternoon reads as the
empty list and is offered the repository in front of it once more. One dialog,
once. It is the one place the encoding rule in the `ghdiff-state-and-cache`
skill has been broken on purpose, and the alternative was a second key to
remember a shape that outlived nothing.

It waits for the diff, which is why `ReviewScreen` mounts it and `AppShell` does
not — `ready` is `patch.state === 'ready'`. A diff that would not load draws
`ReviewStatusPanel`, a failure with a fix in it and usually the 404 that sends
the reviewer to `/setup`, and a modal over that is a question stacked on a
problem. It also keeps the one offer for a repository the reviewer can read: a
404 leaves the setting alone, and the next diff that loads is offered.

And the press names the repository, so the label truncates rather than widen the
row. A name is as long as its owner made it, and this dialog scrolls vertically
— a box with `overflow-y: auto` takes an `overflow-x` of `auto` whether it asked
for one or not, so the overflow would arrive as a scrollbar across the window.
Nothing is lost to the clip, because the header above the diff names the
repository too.

The home page is offered nothing. It has the editor in the open already, and it
names no repository to offer.

**And the offer shows the bar rather than describe it.** A reviewer is being
asked to take a step on the strength of one sentence, and the sentence has to
name a thing they have never seen. So `WatchOfferPreview` draws it: the status
square is the whole point of the bar, and three of them say the three answers a
reviewer scans that column for — approved and green, changes requested with a
check failed, nobody looked yet and the checks still running.

The green square is the middle row of the five, and the middle of the three the
fade leaves legible. It is the answer a reviewer scans that column for, so it
sits where the eye lands first.

Five rows, because a list of exactly three reads as all there is. The first and
the last fade under one `mask-image` gradient whose stops sit at a fifth and
four fifths of the column, which is the whole of "fade one, three solid, fade
one" — and a mask reads alpha and never colour, so `transparent` to `#000`
serves both schemes with one figure. That is also why it is a mask rather than a
gradient painted over the rows: a paint would have to name the dialog's own
background and would drift the day that token moves.

The square is drawn at 30px where the real bar gives it 13, and the words beside
it stay at 12. In the bar the square is a mark on a row of text; here it is the
subject, and a mark at label size would read as a bullet in front of a list of
sentences. Nothing about the bar's figures follows from these two. No panel
behind it and the block centred, because a bordered box reads as a control to
press and this is a picture — `w-fit` on the column is what centres the block
while leaving every square on one pixel.

Every word in it comes from `describePullStatus`, the same function that names
the square for a screen reader on every row of the real bar, so the
advertisement cannot come to promise a state `PullStatusMark` does not paint.
The whole illustration is `aria-hidden`: it illustrates the paragraph above it,
and five marks each reading out their own `title` is noise in front of the two
buttons.

**The offer names a place, and a phone has a different one.** `PullRail` is
`max-phone:hidden` and `PullListButton` stands in for it, so "the bar on the
left" is false on the one screen that has no bar — a phone opens the same list
from the leftmost control in the review header, and the **Watched repos** button
sits at the head of that window instead of at the head of a bar. The offer names
the place twice, so complete phone and desktop catalog messages state both
readings and `useIsPhone` picks between them. A second caller of that hook costs
nothing: it is a media query and not a request.

**A field's border is its promise of a click target.** The card around the home
page's URL box is that border, and the `<input>` is only the middle of it: the
row's padding, the gap, and the space around **Review** are not the field, so a
click there did nothing. `focusTargetField` in `HomeScreen` puts the caret in
the field for any `mousedown` on the row that misses a control of its own, and
the guard has to name every control the row nests. It is `mousedown` and not
`click`, because by the time a click is reported the caret has already moved and
the selection is gone. The button is not overlaid on the input instead, which is
the other answer: its width is its label's, and the input would have to reserve
a fixed strip for a control free to outgrow it.

**The footer names the commit it was built from.** A reviewer looking at a
deployment has one right answer to "which version is this", and the page could
not give it. `vite.config.ts` asks git at config time and writes the sha into
both bundles as `import.meta.env.VITE_COMMIT_SHA` — nothing at runtime can ask a
Worker what it was built from. Git is asked before `GITHUB_SHA`, because
`actions/checkout` leaves the deploy job on the very commit it deploys and a
developer's own `pnpm dev` then reports what they are working from. A build with
no repository around it writes an empty string, and `BuildCommit` draws nothing
rather than link to a commit that may not exist. `GHDIFF_REPO` in
`src/lib/githubUrls.ts` is this repository, so the two links in that footer
cannot name different ones.

That row reads as two pairs. **Source on GitHub** and **@imgggalvin** are
addresses off this site — the project, then the person who writes it — and the
sha and the served figure after them are about this deployment. Each of the two
links carries its own mark, and the X mark is drawn a pixel smaller than the
GitHub one: it fills its own box corner to corner where the GitHub mark keeps a
margin inside one, so equal boxes would not weigh the same. The X address is
written where it is used and not in `src/lib/githubUrls.ts`, which holds
github.com and nothing else.

The sha opens that commit **in ghdiff**, not on github.com: this app reads
diffs, and its own build is a diff like any other. It is the one link in the app
that is a `Link` in this tab rather than a new one. `GitHubTextLink` opens a new
tab to keep a reviewer's scroll position, filter and fragment, and the home page
has none of the three to lose — so the rule that sends every other name to a new
tab has nothing to protect here.

**A control that is only a glyph says what it is.**
`src/components/ui/Tooltip.tsx` is CSS and no JavaScript, the way `Dialog` is
the platform's own `<dialog>`: the browser already tracks hover and focus, and a
library for them would be a dependency in a Worker graph with about 130 KiB left
in it. The delay belongs to the shown state alone — half a second before it
appears, and gone the moment the pointer leaves, because a tooltip that lingers
stands in front of the next press. The label is `aria-hidden` and the control
keeps its `aria-label`, or a screen reader says it twice, and the control loses
its `title`, or the browser draws a second tooltip beside this one.

**The bar's two widths travel; a drag does not.** `PullRail` transitions `width`
over 200 ms, so a collapse reads as the reviewer's own press rather than as the
page breaking. A drag must not travel: `usePaneWidth` repaints the custom
property on every pointermove, and a transition would leave the bar behind the
pointer. `PaneResizeHandle` carries `data-resizing` for the length of a drag and
is a child of the bar, so `has-[[data-resizing]]:transition-none` is the whole
test. The toolbar row under the header clips for the same 200 ms: both buttons
in it are `shrink-0`, and a row narrower than the two of them would put them
over the diff. The list and the header need nothing — one scrolls and the other
truncates.

**The watch list and the reload sit at the top of the bar, not at its foot.**
They act on the list as a whole, and the top of the list is where a reviewer
starts to read it, so they are a second `h-9` row under the header and above the
rows. The phone sheet puts the same two controls above its list for the same
reason. The watch offer names that place in its sentence, so moving the row
means moving the words in every catalog with it.

**A row on a card hovers to `surface`, not to `raised`.** A card is `raised`
itself, so `hover:bg-raised` on a row inside one is the colour already under it
and nothing happens — which is what the examples list did for as long as it had
a hover. `surface` is the pair the `outline` button already uses for this. The
two tones are eight values apart, the whole distance this app keeps between a
card and the page, so a row that has more than a background to give should give
it: `ExampleTargets` lifts its size figures from `ink-faint` to `ink-muted` with
the same hover.
