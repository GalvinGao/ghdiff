---
name: ghdiff-anchors-tree-panes
description: >-
  URL fragment anchors, jumps, file tree, pane resizing, sidebar strips in
  ghdiff. Use when touching diffAnchor.ts / useDiffAnchor, useActiveDiffItem,
  ReviewFileTree, diffLanguage.ts, gitPath.ts, usePaneWidth, treeStats.ts, the
  review sidebar, or its footer strip.
---

# URL fragment anchors, jumps, file tree, pane resizing, sidebar strips

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Anchors, jumps, tree, paths

**The address names the file and the lines.** `src/lib/diffAnchor.ts` owns the
fragment and `src/hooks/useDiffAnchor.ts` owns the two directions. The grammar
follows github.com's: a file part, then an optional line part of one or two
points, each a side letter and a line number, `R` for the new file and `L` for
the old one.

```
#diff-src/lib/reviewFilter.ts           the file, scrolled to its own top
#diff-src/lib/reviewFilter.ts:R42       one line of the new file
#diff-src/lib/reviewFilter.ts:R42-R58   a range down the new file
#diff-src/lib/reviewFilter.ts:L18-R24   a range across the two sides
#diff-<64 hex digits>R42-R58            github.com's own form, read only
```

The file part differs. GitHub writes the SHA-256 of the path, which a reader
cannot read and nobody can type; ghdiff writes the item id, which is the path,
and separates the line part with a `:`. Because a path can end in something that
reads as a line part, and can hold a `:`, `lookupDiffAnchor` tries each reading
against the files of the diff on screen rather than trusting the text. A
github.com anchor is tried last and resolved by digesting every path, so a link
pasted from a pull request works and is then rewritten in place into the
readable form.

ghdiff writes the fragment when the reviewer opens a file, which keeps a history
entry, and when the selection moves, which replaces one: a drag reports every
line it crosses. Scrolling writes nothing, the way github.com writes nothing. A
fragment typed into the address bar raises `hashchange` and nothing else, and
TanStack Router listens for `popstate` alone, so `useDiffAnchor` forwards that
event to the router itself.

**A fragment belongs to the page it was written on.** No `Link` in the app
states a fragment, so the router empties the address the moment a reviewer
leaves a review — and the viewer is taken down after that, reporting its
selection away as it goes. `syncSelection` answers a selection of nothing with
the last file's own fragment, so that write used to land on the page the
reviewer had just arrived at: the home page wearing `#diff-src/lib/byteSize.ts`,
or the next pull request wearing a file from the one before it. So
`useDiffAnchor` drops the file it is holding the moment the fragment goes empty.
An empty fragment names no file, and a file it does not hold is one it cannot
write back.

**A range anchor takes more than one frame.** `CodeView.scrollTo` resolves a
range through `getLinePosition`, which answers only for a file the viewer has
already rendered, and it drops a target it cannot resolve without a word. The
file an anchor names is almost always far off screen when the anchor arrives, so
`ReviewScreen` scrolls to the item first — its top is in the layout, so that one
always lands — and then asks for the range again on the next few frames, which
is what catches it once the scroll has rendered the file. The range is aligned
to `start`, not `center`: the viewer puts it directly under its own sticky
header, so the file at the top of the screen is the file the fragment names, and
the tree, which reads the top, marks the same one.

**A jump names its own file.** A scroll the viewer was told to make raises no
scroll report, so `useActiveDiffItem` cannot see it. Every jump — a row in the
tree, a thread in the comment list, a fragment in the URL — calls `select` as
well, or the file list goes on marking whichever file the reviewer last scrolled
past.

**And it keeps that name until the diff gets there.** A smooth jump does raise
reports, one per frame, for every file it crosses. Each is a true answer to what
is under the anchor and a wrong answer to what the reviewer is reading, and the
file list ran the whole run of them as a highlight travelling down the tree —
`src/terminal/PageList.zig` on ghostty-org/ghostty v1.3.0...v1.3.1 walked the
mark through six rows before it settled. So `select` holds the mark on the file
it named, and `useActiveDiffItem` throws away every measurement until one of
three things ends the hold: the diff arrives, the reviewer takes the scroll back
with a gesture of their own, or the reports stop for `JUMP_SETTLE_MS`.

Those three cover the three ways a jump ends, and none of them is optional.
Arrival is the ordinary one. The gesture is what a reviewer who overrules the
jump mid-flight does, and the four events it watches are `CodeView`'s own list —
a smooth scroll there is the viewer's spring, not the browser's, and `wheel`,
`touchstart`, `pointerdown` and `keydown` are what it abandons the spring on.
The two lists have to stay the same list, or the mark is left behind by a scroll
that ended without the hold, or the crossed files come back on a hold that ended
without the scroll. The settle is the backstop for the jump that never arrives:
a scroll region that has bottomed out cannot bring the last file's top up to the
anchor, and the file the reviewer asked for is still the right answer there.

**One row in the tree, not a trail.** `FileTreeItemHandle.select()` **adds** to
the selection, and the diff's scroll selects a row on every file it passes. So
`ReviewFileTree` deselects `getSelectedPaths()` before it selects the new row.
Without that the tree fills with every file already read, and
`onSelectionChange` stops answering a click, because it only acts on a selection
of one.

**A file whose name is its type needs `lang`.** `getFiletypeFromFileName` reads
the text after the last dot of the whole path, so `docker/Dockerfile` and
`.env.local` both resolve to plain text. `src/lib/diffLanguage.ts` answers for
those two families and `buildReviewData` sets the answer on the item as `lang`,
which the renderer prefers over its own guess. Add a family there, with its
cases in `src/lib/diffLanguage.test.ts`.

**A path is unquoted before anything reads it.** Git quotes a header path that
holds a `"`, a `\`, a control byte or — under the default `core.quotePath`,
which github.com's `.diff` host runs with — any byte above 0x7f, and writes each
as a C escape. `@pierre/diffs` strips the quotes and keeps the escapes, so
`docs/プライバシー.md` reached the tree, the header, the fragment and
`/api/file` as `docs/\343\203\227…`. `buildReviewData` puts every name through
`unquoteGitPath` in `src/lib/gitPath.ts`, once and only for a git patch: a path
git left bare holds no backslash, so a backslash there is always an escape.
`synthesizePatch` writes its headers through `quoteGitPath` for the same reason,
since a GitHub `filename` with a backslash in it written bare would read back as
an escape.

## Panes, tree stats, sidebar

**A pane drag renders nothing.** `src/hooks/usePaneWidth.ts` writes every
pointermove straight onto one custom property of the element that carries it,
and tells React once, on pointerup. The layout and the handle's own placement
both read that property, so the pane and the seam travel together while the
`CodeView` beside them is neither re-rendered nor re-measured. The drag's active
look comes from a `data-resizing` attribute on the handle for the same reason.
Two widths are kept apart on purpose: the width the reviewer chose, which goes
to browser storage, and the width on screen, which a window too narrow for both
panes squeezes. Widening the window gives the choice back, and a browser tab
reporting a viewport of zero — which happens while a page loads and while a tab
is hidden — is ignored rather than treated as a layout to shrink into.

**Two panes drag, and `room` is the whole of what separates them.**
`useSidebarWidth` is `room: 'self'`: the review sidebar is a grid column inside
the element that carries `--ghdiff-sidebar-width`, so that element is both what
the drag writes to and what says how much room there is. `useRailWidth` is
`room: 'parent'`: the left bar **is** the element the drag resizes, so its room
is its parent's width — measuring itself would chase its own tail, and the
ResizeObserver would answer its own drag. What each pane leaves behind is
`reserve`: the diff's minimum for the sidebar, and the sidebar's minimum plus
the diff's for the bar, so a bar dragged to its widest still leaves a review
screen that fits. The collapsed bar has no handle: it is the width of one
square, and a square is not a thing to resize.

**A file's diff stats belong to the tree's decoration lane.** `@pierre/trees`
draws `renderRowDecoration` after the name and before the git badge, so the
numbers land in a lane whose right edge does not move with the row's
indentation. `src/lib/treeStats.ts` sums each directory from its descendants and
reports the widest number in the diff; `ReviewFileTree` turns that into two
fixed column widths, so the additions of every row end on one pixel and the
deletions on another. The lane is `flex: 1 0 auto`: it grows into the space a
short name leaves and never shrinks, so a long name truncates and the figures
stay whole. **A directory row is keyed with a trailing slash**, because that is
how the tree names its own rows.

**Every row keeps the git badge's lane, badge or no badge.** The lane is the
library's, it is the last thing on a row, and `display: none` gave a directory
row its 12px and its flex gap back — so a directory's figures ended 17px right
of every file's. The stylesheet hides the folder dot inside the lane instead.
The lane also holds the regular font weight: a column measured in `ch` is the
width of a zero, and a directory row's heavier zero is a pixel wider.

**Whether that lane exists at all is the diff's answer, not ours.**
`@pierre/trees` resolves an empty git status list to nothing and leaves the lane
off every row, and `gitStatusEntries` skips `modified` — so a diff whose every
file is modified has no lane, and a diff with one added file has it on all of
them. `treeStatLaneInset(gitLaneActive)` is why the footer follows: it is the
scroll region's stable scrollbar gutter, the row's margin and padding, and then
the lane and its gap only when the lane is there. The two library defaults in
that sum are pinned as overrides in the same file, so a default that moved could
not take the footer out of the tree's columns without touching the number beside
it. A footer padded for a lane that no row has sits 17px inside the figures it
totals, which is the same error as the directory row, from the other side.

**A thread's opening author decides whether the sidebar lists it.** A review bot
writes most of the comments on a busy repository, so `src/lib/commentAuthors.ts`
splits them into People and Bots and the strip at the foot of the panel holds
one kind at a time. GitHub types an App's account as `Bot` and `/api/comments`
forwards that; `isBotLogin` is the fallback for a comment kept in browser
storage, which keeps the login and nothing else. A bot answering a person leaves
the thread under People.

**A path in the comment list is trimmed from its start.** The end of a path
identifies the file, and a column of `src/components/CommentThre…` against
`src/components/CommentsLi…` says nothing. `dir="rtl"` moves the ellipsis to the
other end while the letters stay left to right, and a leading U+200E keeps a
path that opens on a dot or a slash from being reordered around it. The pointer
on the row then reveals the rest of the path on the row's own line: the path is
anchored to the right edge of its box, so a box that grows to the right carries
every character already on screen right with it while the missing directories
arrive at the clip. The layer starts at the heading's own rectangle and grows by
exactly what the heading clips, which is what makes it read as the row
stretching rather than a second copy of it arriving, and it crosses the
sidebar's border and sits over the diff for the width it needs. That reach costs
a fixed layer in a portal: the list scrolls in a region that hides horizontal
overflow, and that region clips an absolute child of the heading just as hard.

**The footer strip belongs to the tab that is open.** The files tab has a size
to report and the comments tab has a filter to set, and neither has anything to
say about the other. The size it reports is `applyReviewFilter`'s own `stats`,
not the patch's: a footer that counted the whole patch while the tree listed a
third of it made the two panes disagree. Its two figures are the last row of the
tree's own columns, so it takes `treeStatLaneInset`, the tree's 5px gap, and the
tree's column widths as a **minimum** — a patch with two top-level directories
has a total wider than either of them, and a fixed width would spill. The right
padding belongs to each tab rather than the strip, because the filter bar runs
to the edge and the totals stop where the tree's figures stop.

**A strip states its height.** The review sidebar's foot and the left bar's
toolbar row both state `h-9` and neither takes its height from what is inside
it. A strip padded around its button measured 36px and the border took it to 37,
against the 36 an `h-9` strip counts its border inside. The two headers hold the
line across the seam between the panes the same way: `h-11` on each, stated
twice.
