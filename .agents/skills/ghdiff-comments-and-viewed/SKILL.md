---
name: ghdiff-comments-and-viewed
description: >-
  Line comments, conversation, agent prompt export, issue filing, viewed marks
  and folds, comment cards in ghdiff. Use when touching useReviewComments,
  comment cards/expansion, CommentBody sanitizing, attachments, agentPrompt.ts,
  commentLine.ts, issue creation, useViewedFiles, file collapse, or annotation
  versions.
---

# Line comments, conversation, agent prompt export, issue filing, viewed marks and folds, comment cards

The reasons behind these rules are load-bearing: read the section for the code
you are changing before changing it, and update it in the same change.

## Comments, viewed marks, folds

**Comments belong to their target.** A GitHub pull request is the only target
with an upstream review thread, so only `supportsGitHubComments` targets post to
GitHub. Every other target keeps comments in browser storage, and the sidebar
says so.

Which means the rest of the comment surface has to ask the store rather than
assume GitHub. `CommentThreadCard` names GitHub in its delete confirmation only
when the comment is actually there — asking a reviewer to confirm deleting
something on GitHub that was never on GitHub is the wrong sentence in the one
place a wrong sentence costs the most. `CommentAuthorFilterBar` is not drawn at
all over a browser store: those threads are one reviewer's own notes and can
hold no bot, so two of its three segments could never do anything. The strip
stays behind it, because its height is what keeps that foot level with the left
bar's.

**A pull request's conversation leads the comment list.** Line threads were all
the list held, so a summary written above the lines, or a remark under the
description, could not be read here at all. `comments.conversation` reads
GitHub's two lists — `/issues/{n}/comments` and `/pulls/{n}/reviews` — and
`buildConversation` in `src/lib/pullConversation.ts` makes one timeline of them,
oldest first, the way github.com reads. A verdict with no words is an entry and
a remark with no words is not, for the same reason the dialog drops one: its
words are line comments, and those are threads in the diff already. The section
has no line to scroll to, so a press opens the whole body in place under its
fixed-height row. The People and Bots filter and its counts cover the section as
well. A commit and a compare range have no conversation, and
`usePullConversation` asks for nothing there.

**A browser-stored comment is a note to a coding agent, and that is the way out
of the browser.** A comment that only one browser can see used to be a dead end
— a reviewer read their own working tree, wrote a note on a line, closed the tab
and that was that. `src/lib/agentPrompt.ts` is the exit: the whole review as one
block of markdown, a `##` per file in diff order and a `###` per thread, each
note under the lines it is about, fenced and tagged from the path's own
extension. The copy button sits at the end of the sidebar's top row, which is
the slot that already holds one control per tab — the path search belongs to the
files tab and this belongs to the comments tab — and never in the footer strip,
where the author filter is already fighting for room on a pull request.

It is offered on every target that has comments and not on local diffs alone,
because handing a review to an agent is at least as useful when the notes are
somebody else's. Two things turn on the store rather than the host: a GitHub
thread is a conversation, so every message is named, and a browser thread is one
reviewer talking to themselves, where a name in front of each note is noise.

`commentLineText` in `commentLine.ts` is what finds the code, and it is the
sibling of `classifyCommentLineType` — the same walk over a hunk's blocks,
reading the index into `FileDiffMetadata.additionLines` rather than the block's
type. Two traps in there, both found by checking the walk against the file on
disk rather than by reading the types. `Hunk.additionLines` is a **count** of
`+` lines and `FileDiffMetadata.additionLines` is the **array of text**, and
this reads the second through the first's indices. And those strings carry the
line terminator the patch gave them, so quoting several back to back put a blank
line between every pair until `commentLineText` took it off. Verified against
`src/lib/reviewFilter.ts`: all 51 reachable addition lines equal to the working
tree, all 27 deletion lines equal to `git show HEAD:`.

`MAX_QUOTED_LINES` is 20, and a cap is right here where it is wrong for the
untracked list: the output is an agent's context window, and a drag across four
hundred lines would spend it on a quotation nobody reads. What is cut is counted
and said, so the `### lines 2-58` heading always names what the reviewer
selected while the fence says what it left out. A selection whose two ends sit
on opposite sides of a split diff has no one side to quote, so it falls back to
the line the annotation is anchored to — the line GitHub would file the comment
against.

The prompt is built on the press and never before: it walks every thread's hunks
for the lines it quotes, and a reviewer who never presses it pays nothing. It
reads the whole comment list and not the author-filtered one, because that
filter is about what is comfortable to read in the panel and says nothing about
which notes are worth acting on. `navigator.clipboard` can simply refuse, so the
button reports that where it reports success, rather than leaving a reviewer to
paste and find out.

**A note can be filed as an issue, and the comment left behind points at it.**
The composer's **Create issue** toggle, top right, sends the text to
`issues.create` instead of `comments.create`. The issue gets the text, a
permalink to the selected lines on a line of its own, and the review's own
address; the comment on the line then says `see #N`. GitHub cross-references
both mentions, so each end shows the other and nothing here has to remember the
pair. The card's link to the issue is held in memory and nowhere else — a reload
keeps `see #N` and drops the button, because finding the issue again would be a
search and the comment already names it.

The permalink is the part that has to be exact. GitHub embeds a snippet only for
a `blob` URL in the same repository, with a **full** sha and a `#L` anchor, and
a rendered document such as a README needs `?plain=1` as well —
`blobPermalinkUrl` in `src/lib/githubUrls.ts` builds all of that. The browser
holds a pull request number, a short sha or a branch, so `resolveSideCommit` in
`src/lib/server/commentIssue.ts` asks: the head for the new side, and for the
old side the commit the diff was taken against — a commit's first parent, or the
merge base of a pull request or range, never `base.sha`, which stops being the
merge base the moment the base branch moves. A note on removed lines of a
renamed file links the old name, which is why `ReviewFileEntry` carries
`previousPath`.

The toggle is offered on the three GitHub targets and only with a viewer, and
the App registration has to grant **Issues**. Without it GitHub answers 403
"Resource not accessible by integration", which names nothing, so the router
replaces that sentence with one that names the permission. A failed issue leaves
the typed text on the line, marked failed, the way a failed comment does.

**A file the reviewer has read is marked in its own header, and GitHub keeps
that mark.** `markFileAsViewed` and `unmarkFileAsViewed` are the two mutations,
`PullRequestChangedFile.viewerViewedState` reads it back, and all three are
GraphQL only — REST answers with the patch and the counts and says nothing about
who has read what. So a mark made here is the same mark github.com's own
**Viewed** box draws, and a reviewer can start in one and finish in the other.
The mark divides by target the way a comment does: a pull request's goes
upstream, and a commit's or a compare range's stays in this browser, because
GitHub holds no such state for either. Those two records never merge — a browser
mark is about a diff GitHub is not tracking, and the pull request's is GitHub's
own — so `useViewedFiles` reads one store and writes the same one.

`viewedFiles.list` is what fills the boxes on arrival, and it needs a token,
since the mark is the token's own user's. A caller with no token gets an empty
list rather than an error, the way `reviews.mine` gets no review, and its press
then fails with the sentence `requireToken` writes. A read that fails is
reported nowhere: an unread mark and no mark draw the same empty box, and a
press still lands, because `viewedFiles.set` names the file by its path alone.
That is also why the router resolves the pull request's node id itself on every
press rather than have the browser hold it — a browser that held it would have
nothing to send for a press that arrived before the list did.

`DISMISSED` is the third state and it counts as unread. GitHub writes it when a
file changed after the reviewer marked it, and GitHub's own screen takes the
tick off at that point: the mark was about lines that are no longer there.

The box is drawn and not an `<input type="checkbox">`, for the reason
`TaskMarker` draws its own: the browser paints a native one in the platform's
blue, which is the single colour this app never uses. It goes in
`renderHeaderMetadata`, which is the last child of the header's metadata row, so
it lands to the right of the file's own `-N +N` and takes that row's gap.

**A mark folds the file, and the fold is its own state.** That is what the mark
is for: a diff read from the top gets shorter as the reviewer goes down it, and
a review reopened tomorrow shows the files nobody has read yet. So the mark
folds, taking the mark back opens, and the marks the store reported on load fold
on arrival. But the two are not one value. A file read and then opened again
from its chevron is still read, and a file folded from the chevron alone was
never marked — so `ReviewScreen` holds `collapsedItemIds` beside the marks
rather than reading one off the other.

`CollapseFileButton` is the chevron, and `renderHeaderPrefix` is the only slot
drawn to the left of the change-type icon, which is where github.com puts the
same control. Its word comes from the browser's own `title` and not from
`Tooltip`: the library lays each file out in a container it contains, and
containment makes a stacking context, so a label drawn below that button is
painted over by the next file whatever its z-index. A folded file is one header
tall, and everything under it belongs to the file after it — which is exactly
when this control is pressed. `ExpandFileButton` beside the name is not drawn on
a folded file at all: there is nothing to reveal into.

**That chevron is the hunk separator's expand column, continued up into the
header.** A file with collapsed context draws the separator's own expand button
one row below, in the same glyph, for the same kind of press, so the two are
read as one column and have to be one column. The chevron therefore takes 32px
around a 16px glyph and not the 28 around 13 every other icon button in this app
takes, and `HEADER_PREFIX_PULL` gives back the 8px by which the header's 16px
padding overshoots the separator's own inline inset. Both figures are the
library's defaults, and neither is a custom property this app can read, so a
change to either has to be answered in `ReviewViewer`. Untouched, the two
chevrons sat six pixels and three pixels of glyph apart, which reads as one
column that failed to line up rather than as two controls.

`HEADER_METADATA_PULL` is the same idea at the other end of the row. A quiet
button's horizontal padding is its hover box and not its text, so `Viewed`
stopped short of the line the header's own padding draws, and its box sat
further from `+N` than `+N` sits from `-N`. The button gives both back, and its
hover box is then the only thing that reaches past either.

**A jump opens the file it lands on, and one file is spared the fold.** A scroll
to a folded file lands on a header and shows nothing, so the tree, the comment
list and the URL fragment all go through `openFile`. That call also names the
file in `openedByJumpRef`, and the fold seed leaves that one open: the address
is applied the moment the diff is on screen, while the marks are a request that
answers a moment later, so without it a link to a line in a file already read
would fold itself shut under the reviewer.

`CodeView` keys an item update off `id` and `version`, and this screen now
writes two things onto an item — its comments and its fold. So the version is
`comments.revision * 2 + (collapsed ? 1 : 0)`: doubling the revision leaves the
low bit for the fold, and neither input can hide a change in the other. Only the
items that carry something are rebuilt. The viewer relays out from the first
item whose version moved, so rebuilding all of them would relay out the whole
diff on every press.

**`CommentMetadata` is one interface, not a union.** `DiffLineAnnotation<T>`
resolves its metadata through a conditional type, so a union `T` distributes
into a union of annotation shapes the viewer rejects. `kind` discriminates
instead.

**Client hooks depend on strings, not on the target object.** The target comes
from the `/$` loader, so its identity changes on every re-run of that loader.
`useReviewComments` derives `storageKey`, `pullQuery`, and `pullRepo` and
depends on those.

**Bump the version when annotations change.** `CodeView` keys an item update off
`id` and `version`. `ReviewScreen` uses the comment revision as the version.

## Comment cards and bodies

**A comment card never changes height.** `@pierre/diffs` watches each annotation
with a `ResizeObserver` and relays out the virtualized list when one resizes, so
`src/lib/commentHeight.ts` picks a height from the text before the first paint
and the card keeps it. Reading a long comment happens in `CommentExpansion`, a
portaled fixed-position layer that grows from the card's own rectangle, so the
card in the diff is untouched. A clipped body is `overflow: hidden`, which also
makes a late-loading image harmless. Never let a card grow in place.

A reply is the one thing that re-measures a card, because it adds a message to
the thread the height was taken from. That is one relayout for one deliberate
act, and it is the same relayout posting the first comment on a line already
costs. Everything else stays fixed.

**A comment says who wrote it with a picture, and the picture fits the row it
lands in.** `src/components/AuthorAvatar.tsx` is that one square: round for a
person, `rounded-sm` for an app, whose logo is drawn to fill a square and loses
its corners to a circle. Its box is a `size` in pixels on the style attribute
rather than a class, so a picture that arrives late or never arrives at all
cannot resize what holds it. The three places it goes take three sizes for one
reason each. The card in the diff takes **16px**, which fits inside the 20px
line box the login already draws, so a card that has picked its height keeps it.
The open thread takes 20px, and the sidebar's list takes 20px against a row
already fixed at `ROW_HEIGHT`. The login sits beside every one of them, so the
picture is `aria-hidden` and adds nothing to a reader who cannot see it.

The panel's own heading carries none, and neither does the composer. That
heading says `4 comments` above four different authors, so one picture there
would name only the first of them.

A comment the reviewer has just written is shown before GitHub answers, so
`useReviewComments` takes `viewerAvatarUrl` alongside `viewerLogin` and puts it
on that optimistic message. Without it the message draws its initial and then
swaps to the picture a moment later, on the one comment the reviewer is watching
most closely.

**That layer is measured in the box it is about to have.** How tall a comment is
is a question about the column it is read in, and the panel opens two or three
times wider than the card. So `CommentExpansion` writes the target width and the
largest allowed height onto the panel, reads the height of the box that holds
the comments, and puts the panel back — all inside one layout effect, so the
browser paints none of it and the panel still travels from the card's rectangle.
Three things in that sequence are load-bearing. The panel's own transition is
turned off around it, or the box read back is the box it started from and the
answer is the card's tall wrap. The height goes on with the width, or the scroll
region carries a scrollbar it is about to lose and every paragraph wraps eight
pixels early. And what is measured is the padded box inside the scroll region,
never the region: the region is `h-full` of a panel still the height of the
card, so its `scrollHeight` can never report less than the card, which is what
used to leave a band of empty panel under the last line.

**A comment body is untrusted, and the schema is what makes it safe.**
`CommentBody` parses raw HTML with `rehype-raw` and then filters it with
`rehype-sanitize` on its **default** schema, which follows GitHub's own
sanitation: `img`, `details`, `kbd`, the table elements and the layout
attributes survive, `script`, `style`, `iframe`, every `on*` handler, and any
`src` or `href` outside http and https do not. GitHub's editor writes HTML into
bodies — an attached screenshot is an `<img>` with a width — so dropping it left
descriptions full of holes. Widening that schema means deciding a tag is safe
against a body any GitHub user can write, so do not widen it without saying here
why the addition cannot carry script or a navigation.

**A private attachment loads from the address GitHub signed, not the one the
body wrote.** `github.com/user-attachments/assets/<uuid>` answers only
github.com's own cookie, which a cross-site `<img>` never carries, so a private
description drew a broken picture. `pulls.get` asks for the `full` media type,
and `readSignedAttachments` in `src/lib/attachments.ts` reads `body_html` for
its `<img>` and `<video>` addresses — signed on
`private-user-images.githubusercontent.com`, keyed by the uuid both sides share.
The markdown is still what renders; `CommentBody` swaps a `src`, and turns a
bare attachment link into the `<video>` GitHub draws there. That player needs no
room in the schema: its `src` is GitHub's signed address, never text from the
body. A signature lasts five minutes and the card mounts only when opened, so a
signed file that fails once its signature is old asks `usePullDetails` to fetch
again; a young one never does, which is what keeps a real 404 from looping. The
age is measured from the answer's arrival against the token's own `exp - nbf`,
so no two clocks are compared.

Review comments take the same path with one difference. `comments.list` asks for
the same media type and each `CommentPayload` carries its own `attachments`, but
`useReviewComments` merges them into one map held **beside** the annotations and
never inside them, and `AttachmentsProvider` hands it to every thread card
through the viewer's portals. A renewal asks for the list again and replaces
that map alone: putting fresh addresses into the annotations would bump every
commented item's version, and the viewer would relayout the diff under a
reviewer who only scrolled a picture into view. The map is never written to
browser storage, because every address in it is dead within minutes.

**A task list's box is drawn, not a real checkbox.** A `- [x]` reaches
`CommentBody` as `<input type="checkbox" checked disabled>`, and a native
control is the wrong answer to it twice over: the browser paints one in the
platform's own blue, which is the single colour this app never uses, and it
offers a press that can change nothing — the body belongs to GitHub, and ghdiff
posts no edit of it. `disabled` settles the press alone and leaves the paint, so
`TaskMarker` draws the box instead, in the tones the rest of a body already
uses. It hangs in the bullet's own lane: the box is 1em wide with 0.4em after it
and -1.4em before it, so its advance is zero and the item's first line and every
wrapped line start on the list's own content edge. That pull is stated on the
`li` and not on the box, because a checkbox written as raw HTML outside a list
has no bullet lane to hang in, and the `li` drops its marker in the same breath
so an item carries one box and not a bullet as well. The box has no `<title>`:
one tooltip per box would follow the pointer down a whole checklist, and
`role="img"` with `aria-label` names the state and draws nothing.
