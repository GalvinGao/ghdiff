---
name: ghdiff-userscript
description: >-
  The github.com userscript (public/ghdiff.user.js, src/userscript.js) in
  ghdiff. Use when changing the userscript that adds the ghdiff button to
  github.com pull request and commit pages, its selectors, skins, or @version.
---

# The github.com userscript (public/ghdiff.user.js, src/userscript.js)

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Userscript

**The userscript makes that host swap a button, and the tab bar is where it
goes.** `public/ghdiff.user.js` adds one link to github.com, beside **Files
changed** at the end of the pull request's own tab row. That row is the one part
of the page that both of GitHub's headers still draw and that the conversation
and the diff share, so a single insertion point covers all four combinations:
`nav[aria-label="Pull request navigation"]` is the React header and
`.tabnav-tabs` is the one it has not replaced yet. Neither selector is a
contract, so `findRowByLinkTo` says what the row _is_ — the row that holds the
link to this pull request's own `/files` page — and finds it again when the
names change. The title-row actions were the other candidate and lost: GitHub
puts the review state, **Code** and **Preview** there, and it needs a second
selector for the same button.

**A commit is the other page that is one diff, and its button goes beside Browse
files.** A commit header has no tab row, so `findHost` sends a commit to the
same `findRowByLinkTo` with a different question: the row that holds the link to
this commit's own `/tree/<sha>` page. That row holds nothing but **Browse
files** — twice, in fact, a wide one with the words and a narrow icon, one of
which is always hidden — so the search takes whichever is on screen and they
share the one row either way. No selector is named for a commit at all, because
every class on that header is hashed per build.

The button wears two skins, and both were read off the live page rather than
guessed. In the tab row it is another one of github.com's own tabs — the same
`TabNavLink` the row draws for **Files changed**: transparent and borderless in
its unselected shape, `8px 12px` of padding at `--text-body-size-medium` and
weight 400, stretched to the row's height, with a leading `link-external`
octicon in `--fgColor-muted` the way every tab in the row carries one, gone
under github.com's `sm` breakpoint the way theirs are. Beside **Browse files**
on a commit it is Primer React's own default `Button`, the component github.com
draws next to it there — `prc-Button-ButtonBase`, a medium control at
`--control-medium-size` and weight 500, the 80 ms colour transition, the hover
and active backgrounds, and the focus ring. The custom properties are Primer's
design tokens, set by github.com itself on the document element for both colour
schemes, so the button follows the reviewer's scheme without a stylesheet of its
own to keep in step; the fallbacks are the ones Primer ships, for the day a
token is renamed.

The two rows are not the same row, and `data-ghdiff-place` on the button is what
lets one stylesheet dress it for both. The tab row has no gap of its own, so the
tab skin sits flush against **Files changed** and reads as the next tab; the
commit header's action row is a flex row with an 8px gap of its own, so the
button skin carries no margin there. The old server-rendered `.tabnav-tabs`
draws its tabs wider and quieter than the React one — muted at rest, spacious
padding, a colour-only hover — and a descendant override under the same selector
github.com scopes its own rules with follows it. Everything else the two places
share is stated once, above them both.

A move from a pull request to a commit is a navigation GitHub makes without
reloading, and it reuses this one button. So `sync` writes the href, the place
and the title on every pass rather than at build time.

A compare range is the third target ghdiff has an address for, and it has no
button. Its header carries no control of its own to sit beside.

The script matches every page on github.com and not the pull request paths
alone, because GitHub moves between its own pages without reloading the
document, and a userscript manager starts a script once per document. So a
`MutationObserver` re-appends the button that React's next render drops, and a
50 ms timer — not `requestAnimationFrame`, which a background tab never runs —
turns a diff's thousands of mutations into one `sync` at a time. The button
carries the fragment over only when it is github.com's own `#diff-<64 hex>` form
with an optional line part, which is the one fragment `lookupDiffAnchor` can
resolve.

`UserscriptInstall` offers it from the home page, under the form and above the
examples. The line above the button names one manager and links to its install
page, because Install pressed in a browser with no manager downloads a file that
browser can do nothing with. That link is what the address written out under the
card used to be for, and one of the two is enough. Its Install control is a
plain `<a>` and never a `Link`: a client-side navigation makes no request, and
the request is the whole point. Bump `@version` in the script when it changes,
or nobody who installed it gets the change — `@updateURL` is what every manager
re-reads, and the version is what it compares.
