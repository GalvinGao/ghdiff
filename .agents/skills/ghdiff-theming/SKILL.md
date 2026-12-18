---
name: ghdiff-theming
description: >-
  Accent colour, code fonts, colour scheme wipe in ghdiff. Use when touching
  globals.css tokens, --app-accent, buttonClass variants, the code font selector
  (codeFonts.ts, CodeFontScript), or the colour scheme view-transition wipe.
---

# Accent colour, code fonts, colour scheme wipe

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Colour and type

**The accent is ink, not a hue.** `--app-accent` is near-black in the light
scheme and near-white in the dark one, and `--app-accent-ink` is its opposite,
so the one filled control on a screen is the app's only colour and every other
colour on screen belongs to the diff. That is also why `--app-accent-hover`
exists: a `brightness` filter moves near-black and near-white by nothing, so the
`solid` variant in `src/components/ui/buttonClass.ts` names a second tone
instead. A link inside a comment body is `text-accent` and reads as body text;
its underline is what marks it.

`/setup` is the screen that tests this rule hardest: three steps, each with an
action of its own. Only the step that is actually next takes `solid`, and the
other two take `outline` — two filled controls on one screen was the first thing
a measurement of that page caught.

**The code font is a choice; the interface font is not.** A review is almost
entirely code, so `--app-font-mono` is the one typeface worth offering — it sets
the diff's own lines, the paths in the tree and the comment list, and every sha
on screen. `src/lib/codeFonts.ts` holds the choices and their whole stacks, and
`useCodeFont` applies one by setting that property on the document element,
which is the same element `:root` matches, so the inline value wins over the
stylesheet's default. `--app-font-mono-system` is the platform's own mono, and
every stack ends in it: a face that fails to download still leaves a monospace
behind it, and the system stack is written once. The control is a radio group in
the review header's display menu, where each row is drawn in the face it names,
because what a typeface looks like is the whole of what the choice is about.

**The diff has to be told, because it draws in a shadow root.** `@pierre/diffs`
reads `--diffs-font-family` and falls back to a stack of its own that happens to
be the same one, so changing `--app-font-mono` alone moved the chrome and left
the code as it was. `:root` in `src/globals.css` now points both of the
library's properties at the app's two, which carries the reviewer's choice into
the code and leaves one statement of each face rather than two free to drift.

**Every face the selector offers advances 0.6em, and that is load-bearing.** The
viewer measures the width of `0` once — `Metrics.init()` returns early on every
call after the first, and its `document.fonts.ready` re-measure is a one-shot —
so a face picked mid-review lays the diff out against the figure taken from the
face before it. SF Mono, JetBrains Mono, Geist Mono and Fira Code all measure
7.80px at 13px, which is why a switch needs no remount and why wrap points,
selection rectangles and the horizontal extent all stay correct. Verified on
ghostty-org/ghostty v1.3.0...v1.3.1, split and unified, wrapped and scrolled: no
element overflowed. **A candidate whose advance is not 0.6em cannot simply be
added to `CODE_FONTS`** — it needs the `CodeView` remounted on the change, and a
remount costs the reviewer their scroll position.

**Those three faces cost bytes only when one is picked.** Each is a fontsource
**variable** package, so one file covers the weight range shiki and the chrome
both draw from; a static package would cost a download per weight. `globals.css`
imports all three statically, which is a couple of kilobytes of `@font-face`
rules split by `unicode-range` and not one byte of woff2 until a face is chosen
— the browser fetches a subset only when it has a character to draw with it. A
face picked mid-review fetches exactly one file, the 40 KB latin subset. Lazily
importing a stylesheet per press was the other answer and it loses: it arrives
after the diff has already measured itself. None of it reaches the Worker, which
is built from the modules and never from this stylesheet.

**And the first paint has to be the chosen face, not just the chosen colour.**
`CodeFontScript` sits beside `ColorModeScript` in the document head for a reason
the colour scheme does not have: the measurement above is taken from whatever is
on screen when the viewer initializes, so a face applied after mount is a layout
computed against the wrong one. The script and the hook both read their stacks
out of `codeFonts.ts`, so they cannot come to disagree about what a choice
means.

**The colour scheme arrives from the press, and not as a new frame.** A theme
swap is every pixel on screen changing at once, which reads as the page
reloading. `src/lib/colorSchemeWipe.ts` puts it inside a same-document view
transition instead: the outgoing scheme is held still as the
`::view-transition-old(root)` snapshot while the incoming one is revealed above
it by a feathered circle growing from the pointer, so the two schemes never
cross-fade as two flat pages. `--scheme-wipe-radius` is a registered property,
because a plain custom property is not animatable and the mask reads it — the
whole reveal is that one length growing, and every other figure in it is stated
once in `src/globals.css` under the `data-scheme-wipe` marker. The marker is
what scopes it: those pseudo-elements belong to the document rather than to a
component, so a navigation that is view-transitioned later must not inherit a
theme wipe. The circle has to reach the viewport corner farthest from the press,
or that corner never changes scheme, and the radius decelerates because the area
it covers grows with the square — a linear one reads as acceleration.

The wipe is `useColorMode`'s and not the control's, and `flushSync` inside it is
load-bearing. A view transition captures the page the moment the update callback
returns, and the scheme reaches two props by render — the tree's own scheme and
the viewer's `themeType` — so without the flush the code and the file list would
be captured in the old scheme and pop into place once the wipe had finished.
That callback writes `data-color-scheme` itself for the same reason, rather than
leave it to the effect that ordinarily maintains it; the effect then writes the
same value a second time, which changes nothing. And resolving a mode to a
scheme needs the platform's own answer, which the hook already holds: the
control knows which mode it is asking for and cannot know whether that changes
anything on screen.

Three presses get no wipe, and each of them is a press that would pay for one
and get nothing. A browser with no view transitions — Firefox ships none — and a
reviewer who asks for reduced motion both apply the mode instantly. So does
picking Light while Auto already resolves to light: the stored choice changes
and the screen does not, and half a second of blocked rendering between two
identical frames is the one cost with no reveal to show for it. Two generation
counters carry the rest, because a press can supersede a wipe without starting
one: `latestRequest` decides which press may still write the mode, and
`latestWipe` owns the marker and the three lengths. One counter cannot do both
jobs — an instant press would revoke the running wipe's claim on the cleanup and
leave all four stranded on the document element.
