---
name: ghdiff-diff-overlays
description: >-
  Line marks, lenses (localization, effect), cron hints, Cmd+F search inside the
  diff in ghdiff. Use when touching lineMarks.ts, diffLineMarks.ts,
  src/lib/lenses/, src/components/lenses/, cron.ts, diffCronSchedules.ts,
  effectHints.ts / diffEffectHints.ts, or diffSearch.ts / useDiffSearch /
  diffSearchMarks.ts — anything that decorates rows inside the @pierre/diffs
  shadow root.
---

# Line marks, lenses (localization, effect), cron hints, Cmd+F search inside the diff

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Overlays on the diff

**A changed line that says less than its colour claims is dimmed, and never
hidden.** `findLineMarks` in `src/lib/lineMarks.ts` reads each file's own change
blocks and names the pairs whose two sides differ only in whitespace — the
`git diff -w` rule — which are a formatting pass, so both sides go quiet. All of
it is text arithmetic over the patch, ready at parse time, and honest about its
limit: this is not SemanticDiff's syntax tree, and `0x80` against `128` still
reads as a change. Dim and never hide, because a hidden line would break the
promise this app is built on — a comment anchored to GitHub's own diff lines —
where a dim one can still be read, selected and commented on.

**The marks travel through the one per-line door the viewer has.**
`@pierre/diffs` draws each file in a shadow root and has no line-decoration
option, but `onPostRender` hands over the file's container after every render
pass, and `unsafeCSS` installs a stylesheet inside the root. So `applyLineMarks`
in `src/components/diffLineMarks.ts` stamps `data-ghdiff-quiet` onto the rows
each pass just built — matched by the library's own `data-line` and
`data-line-type`, in split and unified alike — and `LINE_MARKS_CSS` says what
the stamp looks like. A pass renders only the virtualized window, so a walk
touches tens of rows, and it re-runs because the next pass rebuilds them. The
display-menu switch costs no render at all: the stamps stay, and
`--ghdiff-quiet-opacity` — a custom property set beside the viewer and inherited
through the shadow boundary — is the whole toggle, the same trick `usePaneWidth`
plays. Marks are cached in a WeakMap per metadata object, which hydration
mutates in place and a filter change reuses, so an entry cannot go stale.
`CodeView` adds the current item context as `onPostRender`'s fourth argument, so
`ReviewViewer` passes `item.fileDiff` to every annotation pass through that
public contract rather than reaching into the renderer's protected cache.

One thing GitHub decides rather than this app: a line comment written on an
expanded line of a **pull request** is a line outside the diff, and the review
comment API refuses one. The failure arrives as GitHub's own sentence in the
strip along the foot of the screen, which is where every other comment failure
already lands. A commit and a compare range keep their comments in the browser
and take them anywhere.

**A lens reads one kind of file another way, and it is not a plugin.**
`src/lib/lenses/lenses.ts` lists every lens in `LENSES`, compiled in. A lens
claims files of the diff, builds a model of its own from their patches, and a
panel in `renderCodeViewHeader` draws that model above the first file, in the
diff's own scroll. A claimed file leaves the viewer's items and stays in the
tree, because it is still part of the review and the panel is where it is read:
a tree press on one scrolls to its panel, and a jump that names one of its lines
— a panel row, a comment, a fragment — puts the claimed files back into the diff
first and lands over the next frames through `runOnFrames`. The lenses run over
what the filter left, so a hidden file is in neither place. Add a lens by adding
its settings and model to `LensSettingsById` and `LensModelsById` and its entry
to `LENSES`; `applyLenses` gives a file to the first lens that claims it.

**A lens is per repository, kept in this browser, and one press turns it off.**
`ghdiff-repo-lenses` is one value keyed by `repoLensKey` — owner and name
without case, or `local:` and the root for the command — and nothing is read
from the repository itself: no `.gitattributes`, no committed file. That was
decided, not overlooked. Every panel sits in `LensFrame`, the tray whose strip
names it a beta lens and carries **Turn off** and a gear, and the display menu
has a **Lens** section with a switch per lens and a gear beside its name. **Turn
off** is one press and no dialog, and a `Toast` then says where the switch went
and offers Undo, because a panel that vanished with no word would leave the
reviewer hunting for it. There is no second way to hide a lens for the visit:
"show as files" and "turn off" read as the same press, so only turning off is
offered. A jump to a claimed line still draws the files, and a one-line bar
offers the table back.

The card holds content and nothing else. What a lens lets the reviewer tune —
the localization lens's languages — is in the strip's gear menu, and a clean
check says nothing: a line that reads "all good" on every diff is a line nobody
reads on the day it reads otherwise, so the header prints a count only when
there is a problem.

**The localization lens reads a catalogue from the patch alone.** Detection in
`localePaths.ts` wants three or more JSON files that differ only by a locale
segment, so `messages/en.json` and `locales/en/app.json` are both found and two
stray files named `id` and `it` are not. `readFlatCatalogue` reads
`"key": "value"` lines and **refuses the whole file** for any changed line it
cannot read, or one deeper than the shallowest entry: a refused file stays in
the diff, because a table that guessed would cost the reviewer a change they
never saw. Nested catalogues and plural variants are that refusal today; the
whole-file reader that would lift it can use the hydration path. The checks in
`model.ts` compare placeholder names with the base and run only on the locales
the diff touches — a catalogue the pull request left alone is not in the patch
to be checked. A translation equal to the base is a note, never a problem. The
reviewer's language choice is one list per repository; the base is always shown,
generated locales (`key`, `pseudo`) never are, and a hidden locale's problem is
still printed under the rows that are.

**A cron expression says when it runs beside the code.** `src/lib/cron.ts`
recognizes whole quoted literals, bare `cron` / `schedule` fields, and entries
in `crontab`, `*.cron`, and `cron.d/` files. A syntax gate keeps the input to
standard five-field cron, then `cron-schedule` validates and expands it into
sorted, distinct field values. The gate is necessary even with a parser:
`cron-schedule` accepts numeric prefixes such as `1W` as 1. `normalizeField`
turns the parsed values into concise input for the English-only `cronstrue`
descriptor, which does not validate schedules itself. Six- and seven-field
dialects are left alone rather than guessing whether a field is seconds or a
year. Named months and weekdays, lists, ranges, steps and standard aliases are
read; `@reboot` names startup rather than inventing a period.

Two readings need more than the library's default words. A step resets at the
field boundary, so `*/35` is minute 0 and 35 of each hour, not an interval of 35
minutes. Overlapping lists and Sunday aliases are deduplicated before a
description is written. Restricted day-of-month and day-of-week fields are OR in
standard cron, so their descriptions are explicitly joined with **or**. That
decision uses the original fields: Vixie cron records a leading star, not a star
anywhere in a list, and normalization must not erase that distinction. No
timezone is inferred from the reviewer's browser.

`diffCronSchedules.ts` uses the same `onPostRender` and `unsafeCSS` seam as the
whitespace marks. It reads only rendered rows and caches by node, text and path,
so highlighting, hydration and virtualized replacements get a fresh answer. The
hint is absolutely positioned generated content after the code: it changes
neither the source text selected for copying nor the virtualizer's line height.
A narrow pane clips the hint; the row's native tooltip holds the complete
expression, description and timezone caveat. Split and unified views use the
same path, including deleted lines.

**Effect code is read between its `yield*`s, and the read is an island parse.**
Behind `Effect.gen` nearly every line opens on `yield*`, and it means one thing
each time: take the value, or leave the generator on failure — Go's
`if err != nil { return err }`, which GoLand folds to `: err ↗`. So
`src/lib/lenses/effect/effectHints.ts` finds every `yield*` for the viewer to
quiet, and names the few expressions whose meaning the keyword hides: a failure
made on the spot (`fails · NotFound ↗`), a defect or an interruption, a bare
PascalCase operand read as a service (`needs · UserRepo`), and the handlers —
`catchTag`'s strings and `catchTags`' keys by name, and the catch-everything and
`orDie` family by kind. The arrow is claimed only behind a `yield*`: an
`Effect.fail(…)` inside a ternary in a callback is a value that fails later, not
an exit, and it is labelled without one. A member handed over uncalled —
`Effect.partition(values, Effect.fail)` — is labelled nothing.

A hunk is not a program, so there is no syntax tree: a real parser over a
fragment that opens halfway through a call is a tree of error nodes, and every
tolerant one would be a dependency for a readability hint. A tokenizer knows
comments, the three kinds of string and a regular expression, because those are
what would put a `yield*` where there is none, and the recognizers match their
shapes and skip everything else. Nothing needs the brackets to balance, so a
closer whose opener is off screen costs nothing and a call that runs past the
end of a hunk is read to the end of the hunk. A run is each hunk until the file
is hydrated and the whole file after it, keyed on `isPartial`, so expanding a
file improves the reading. A run that opens inside a JSDoc block is read as
comment only when its first line looks like one — a bare `*/` is also what
`"**/*.ts"` contains. The whole thing is gated on a script path that names
`Effect` in the lines the diff holds, because `yield*` is plain JavaScript and a
redux-saga file must not be told its `yield* Foo` is a service.

**A label stands in for the code it reads, and a press gives the code back.** A
reading whose expression sits on one line is an `EffectFold`: GoLand draws
`if err != nil { return err }` as `: err ↗`, and ghdiff draws
`yield* Effect.fail(new NotFound({ id }))` as one button reading
`fails · NotFound ↗`. The press shows the code on a faint ground, with a `−`
where the label was to fold it again, and the choice is kept per file by fold,
because a row is rebuilt every time it scrolls back into the window. The outer
fold wins, so `Effect.catchTag("E", (e) => Effect.die(e))` is one label and not
two. This is the one place the app hides text, against the rule the whitespace
dim follows, and three things make it a fold rather than a hide: one press opens
it, the tooltip quotes the code it stands for, and a fold over a changed word
wears the change's colour along its bottom edge.

A fold never crosses a line. The viewer lays a diff out one row per line, the
virtualizer counts them, and a split view holds the other side's rows level with
them — a row hidden in one column is a row the other column still draws. So
`return yield* Effect.fail(` with its argument on the next line keeps its label
after the code, where it was before folds existed.

`diffEffectHints.ts` is the one module that changes the library's own nodes, and
it is safe for three reasons, all of them read out of the library. Rows are
built from HTML strings and a column's rows are counted by its children, so the
change stays inside a row. A scroll pass keeps the rows still in the window with
the change on them, so a row already painted for its hint is left alone. And the
change adds no text: the text nodes are split at the fold's edges and wrapped,
which leaves shiki's spans where they are, and the button's label is generated
content — so every column counted from the start of the line, by the search, the
cron hint and the `yield*` ranges, is the column it was. The button stops its
own `pointerdown` and `click`, because the viewer's click handler reads no
target and would take the press for a press on the line. It is 16px in a 20px
row, since out of wrap mode no row is measured. The search opens a fold that
hides its current match, and only that one: opening every fold a query touched
would unfold the file for a search for `Effect`. Two costs remain: a copy across
a closed fold leaves its text out, and opening one in wrap mode changes a height
the virtualizer measured on the pass before.

The keyword is a CSS custom highlight on `--app-effect-yield-ink`, and the
trailing label is generated content after the code, a chip exactly the row's
height. Every label's `content` carries an empty alternative after a `/`, or a
screen reader reads it as code; the button's `aria-label` and the row's `title`
say the reading instead.

**It is a lens, and the first one that claims nothing.** `effect` sits in
`LENSES` beside the localization lens, so it is on or off per repository, under
the same **Lens** heading of the display menu, in the same browser store. It
takes no file out of the diff and draws no panel — the reading happens on the
rows the diff already draws — so its model is empty and its row in the menu has
no gear, which is what `onOpenSettings` being absent means. The switch is the
whole of its settings, and the lens starts on: it only ever touches a script
that names `Effect`. `ReviewViewer` takes it as `effectLens` and walks the
rendered files through a ref when it flips, the way a search query does, so the
options object — and every file — is not rebuilt for it, and turning it off
unwraps every fold it made. A row with a cron schedule as well shows both in one
chip and keeps the schedule's tooltip.

**Cmd+F is answered by the app, because the browser's find reads the DOM and
most of the diff is not in it.** The viewer renders the files under the viewport
and nothing else, so a browser find lands on a word on screen and misses the
same word two files down, with nothing to say it did. `useDiffSearch` takes the
shortcut over on the review screen — Cmd+F on a Mac and Ctrl+F everywhere else,
since Ctrl+F in a field on a Mac moves the caret — and `searchDiff` in
`src/lib/diffSearch.ts` walks the patch instead of the page: every line of every
hunk, in the order the viewer draws them, case-insensitive and literal like the
browser's own. A match is a place on screen and the count is the count of
places, which is why the walk is told the diff style: a context line is drawn
once in a unified view and twice in a split one, under the old number on the
left and the new on the right, so it is one match or two by the same rule — and
Enter takes a split row left to right before it goes down, where unified prints
a block's deletions before its additions. Counting it once while both copies lit
was the first bug: two highlights, a count of one, and an Enter that went
nowhere. What the walk does not read is the unmodified lines a reviewer has
expanded around a hunk. Those live in the viewer's rendered instance, which
nothing outside it can read, and github.com's find never renders them either.
`MAX_SEARCH_MATCHES` is where the walk stops, and the bar prints the cap with a
plus after it.

It searches the filtered items, because a match in a hidden file cannot be
scrolled to, and the unannotated ones, because the annotated array is rebuilt
for every comment and every fold and a search that re-ran for each would re-pick
its match on every press of a chevron. A change of query jumps to the nearest
match — the first in the file on screen, or in the first file after it — the way
the browser's find moves while you type. A change of diff under the same query,
which is a filter moving or a new patch arriving, keeps the match the reviewer
was on if it is still there and jumps nowhere.

The marks go through the same door as the whitespace dim and are painted
differently. `applySearchMarks` in `src/components/diffSearchMarks.ts` walks the
rows each pass rendered, the way `applyLineMarks` does, and again from
`ReviewViewer` over every rendered file when the query or the current match
changes — read through a ref, because closing over the marks in `options` would
hand the viewer a new options object and re-render every item. The marks
themselves are CSS custom highlights, `StaticRange`s registered under
`ghdiff-search` and `ghdiff-search-current`, and never a `<mark>`: a match can
start in one of shiki's spans and end in the next, and splitting the library's
nodes is splitting what its next pass rebuilds and its selection code reads.
Static, because a live `Range` is moved by the engine on every insertion under
it and a render pass is nothing but insertions, where a static one over a node
the pass threw away simply paints nothing. A scroll pass keeps the rows still in
the window and adds the ones that arrived, so each row remembers the marks it
was painted for and a pass paints only the rows that lack them; the rows a pass
trimmed give their ranges back on the next, or the registry grows by a window's
worth per scroll. A change of query or of current match is a new marks object,
which is what repaints every rendered file. `::highlight()` is styled inside the
shadow root through `unsafeCSS`, on the four `--app-search-*` tokens — yellow
and orange with their own ink, which is the one hue the chrome owns besides the
diff's, because that is what a find highlight has meant in every browser.
`forEachRenderedRow` in `diffLineMarks.ts` names the side a row is drawn on
once, for both kinds of mark: its own column in a split view, and in a unified
view the old side for a deleted line and the new for everything else. A search
mark is then `lines[side].get(line)` and nothing more, since the walk indexed a
context row under each column it is drawn in. A browser without custom
highlights — none that still receives updates — marks nothing, and the count and
the jump still work.

The bar is a strip above the diff and not a panel over it, for the reason the
sidebar's path search is a strip: a panel at the top right would sit on the
sticky header's **Viewed** toggle for as long as it was open. A jump is centred
where an anchor is aligned to the start — a match is a place to look at, not a
place to start reading from — and instant, so a run of Enter steps rather than
glides. It opens a folded file on the way and asks for the line again over the
next frames through `runOnFrames`, the loop the range anchor already needed,
because the fold comes off on the render after the press.

Three keys are left to whoever owns them. The shortcut stands aside while a
dialog is open: a modal makes the rest of the document inert, the bar's field
with it, and the browser's own find is the one that reads a dialog. The field
ignores the Enter and Escape an IME sends to commit or drop a composition, or a
Chinese query would step the old search instead of landing. And opening the bar
takes a phone's file list away, which sits over the very column the bar is in.
