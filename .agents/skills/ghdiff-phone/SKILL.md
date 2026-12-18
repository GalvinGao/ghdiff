---
name: ghdiff-phone
description: >-
  Phone layout (<480px): sheets, header scroll, touch menus, iOS zoom in ghdiff.
  Use when a change reaches a phone-width screen: --breakpoint-phone,
  useIsPhone, PullListButton, sheet Dialog / useSheetDrag, useEdgeFade,
  DropdownMenuTrigger touch handling, field font size.
---

# Phone layout (<480px): sheets, header scroll, touch menus, iOS zoom

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Phone

**A phone gets one layout, and 480px is where it starts.** `--breakpoint-phone`
in `src/globals.css` is 30rem, and `useIsPhone` states the same figure for the
answers CSS cannot give. 480 sits above the widest phone held upright — an
iPhone 17 Pro Max reports 440 — and well under the 640 Tailwind calls `sm`, so a
tablet and a narrow desktop window keep the layout they had. Nothing below that
line is a second design: each of the app's two columns becomes a button, and the
diff takes the width they were using.

`PullRail`'s own element is `max-phone:hidden` and `PullListButton` stands in
for it, from the leftmost control on the screen. Hidden and not unmounted, so
the width, the collapse and the scroll the bar was left at survive the window
widening again. The button asks `useAppData()` itself rather than being handed
the list, the way the bar does, so the two cannot disagree about what is open.
Both the review header and the home page draw it: the home page is where a
reviewer starts, and it has no header of its own, so it sits in the top corner
opposite the colour toggle.

The file list is over the diff on a phone rather than beside it —
`absolute inset-0` and `hidden` when closed, never unmounted, so the tab, the
filter and the scroll are all still there next time. It opens from the second
button in the header and closes on the file that is picked, because the list is
covering the thing that file was chosen to show. The viewer underneath keeps its
own box throughout, which is what keeps the diff from being measured again on
every toggle.

Two columns of code on a phone is about twenty characters each, so
`defaultViewerControls` in `src/lib/viewerControls.ts` starts one unified. It is
a default and nothing else: the control in the header writes the whole set to
storage, and from that press the screen is not consulted again — this visit or
the next. `null` is what says nobody has pressed anything, which is why
`acceptViewerControls` refuses an object with none of the five fields in it
rather than reading it as the default set: those two answers differ on a phone.

**The pull request list on a phone is a sheet, not a card.** `Dialog` takes
`presentation="sheet"`, and `PullListButton` is the one caller that asks for it:
the window rises from the bottom edge, as wide as the screen, with a grabber and
a centred title, and the app behind it steps back — `[data-sheet-host]` on
`AppShell` scales to 94% and rounds its corners on a black document. The sheet
is in the top layer, so that transform never reaches it although the sheet sits
inside the host in the document. `useSheetDrag` lets it go on a swipe down:
pointer events on the title bar, which is `touch-action: none`, and touch events
on a list already at its top, because a scroll region ends the pointer stream in
`pointercancel` the moment a finger moves. The drag writes onto the nodes and
`--sheet-drag` onto the document element, so the backdrop and the page come
forward with the finger and React is told nothing until the release. A question
with two answers stays a card on every screen.

**The header scrolls sideways, and only a measurement may say so.** More
controls than 402px holds, so on a phone that row is `overflow-x-auto` and the
fade at an end says there is more that way. `useEdgeFade` writes
`data-fade-start` and `data-fade-end` and the stylesheet draws from them,
because whether a row overflows is a measurement and no CSS takes it: a scroll
timeline reports progress along a range and cannot say whether the range exists,
so at rest it draws one fade for "more to the right" and for "nothing to scroll"
alike — and the second is a claim about content that is not there. That is not
hypothetical: a commit target with a token signed in fits inside 402 and would
have carried a permanent fade. The hook writes onto the node and tells React
nothing, the way `usePaneWidth` does, so a gesture reported many times a second
costs no render. The pull request title takes `max-phone:min-w-44` for the same
row: it is the way in to what the pull request is for, and a control squeezed to
nothing is one nobody can read or aim at. The floor is 176px because the row
scrolls anyway — once it overflows, every pixel the title gives up is title lost
for no control gained.

**A menu opens on a tap, not on a touch.** Radix opens a `DropdownMenu` on
`pointerdown`, which is right for a mouse and wrong for a finger: a touch that
lands on a trigger starts a scroll as often as a tap, and the header above
scrolls sideways on a phone, so every swipe that began on the title opened its
card. `DropdownMenuTrigger` in `src/components/ui/DropdownMenu.tsx` calls
`preventDefault()` on a touch or pen `pointerdown` — Radix's own handler runs
only when the event is not default-prevented — and opens on `click`, which the
browser never sends for a touch that turned into a scroll. That needs the open
state, which Radix keeps out of reach, so `DropdownMenu` holds it and hands
Radix the controlled pair; a caller's own `open` still wins. A mouse and the
keyboard are unchanged.

**A field is 16px under a finger, or Safari zooms onto it.** Safari on iOS zooms
the page onto any field whose text is under 16px the moment the field takes
focus, and the page stays zoomed after. The line comment composer focuses itself
as it opens, so every comment zoomed the diff. One rule in `src/globals.css`
sets every text field to 16px under `(pointer: coarse)`, and it is unlayered on
purpose: Tailwind's utilities sit in a cascade layer, and an unlayered rule
outranks every layered one, so no `text-sm` on a field can undo it. A coarse
pointer and not a phone width, because an iPad zooms the same way at any width.
Do not answer this per field again — that is how the review popover had the fix
and the composer did not.
