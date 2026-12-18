---
name: ghdiff-filter
description: >-
  The review filter: presets, statuses, path query in ghdiff. Use when touching
  applyReviewFilter, filterRules.ts, FILTER_PRESETS, FilterMenu,
  PathSearchField, or stored review filters.
---

# The review filter: presets, statuses, path query

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Filter

**The filter drives both panes.** `applyReviewFilter` returns the items for the
viewer and the paths for the tree from one pass. Never filter one without the
other.

**The path search is the filter's query, not the tree's search.**
`@pierre/trees` has a search box of its own, and it is off (`search: false`). It
rendered inside the tree's scroll region, below the sidebar's own controls, and
it narrowed the tree while the diff kept every file. `PathSearchField` in
`ReviewSidebar` writes `filter.query` instead, which `applyReviewFilter` tests
along with the preset and the statuses. Closing the field clears the query, so
no hidden control can hide files.

**Presets are pure predicates over a path.** Add a rule to `FILTER_PRESETS` in
`src/lib/filterRules.ts` and add its cases to `src/lib/filterRules.test.ts`. Do
not put path parsing in a component.

**The presets are kinds, and a reviewer reads all of them or picks some.** **All
files** is one answer; the six kinds — Source, Tests, Config, Docs, Generated
and Other — are the other, and the kinds picked add up. There is no "hide" rule.
"Hide tests" was one in the first version and it read wrongly beside the others,
because a picker that both adds and takes away has two grammars. `isOtherPath`
is what makes the kinds cover every path, so "all but the tests" is five boxes
ticked. Every kind ticked is the same as all of them, and `togglePreset` answers
it as **All files**. `matchesPresets` and `togglePreset` hold the whole rule.

The presets, the statuses and the untracked switch are kept per
`reviewTargetKey` in `ghdiff-review-filters`, so a pull request opens with the
filter it was left with. The path query is not kept: its field opens empty, and
a query nobody can see must not hide files. A stored status the diff no longer
contains is dropped on read, for the same reason — the branch moves between
visits, and the menu offers a status only when the diff has two. A filter that
hides nothing removes its row, and the store keeps the 500 newest writes.
