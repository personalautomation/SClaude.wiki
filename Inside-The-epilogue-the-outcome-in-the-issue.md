**The last thing the cycle does is write the outcome into the issue — and into
all of its parents.** A closed sub-issue changes an epic's state, but the epic
says nothing about it: to understand where it stands, the children had to be
opened one by one. Now every level of the chain has a `Current status` comment
headed by `<!-- sclaude:status -->`, and a separate session writes it — "where this epic stands now" is a judgement, not a
substitution. The chain is walked upwards up to ten levels, with protection
against a loop: `parent` comes from GitHub rather than from our own state.

The same comment may carry a second section, `Current behaviour`: how the
product actually behaves where that is no longer what the description says.
`Current status` is the management view, `Current behaviour` the product one,
and a description is never edited, so this section is the only place its drift
is recorded. On the feature itself it is written when the build left the
description behind — through the `User request` comment, a QA hand-back, a
review decision — and for that the feature's discussion goes into the session
along with the chain, and so do the findings the review fixed, one line each
(`pr_context.py --fixed`, the `review-fixed` block): a session told only to
read the pull request for itself did not, and what the review changed went
unsaid. On a parent it is written when the feature is a change
request to it: a child that renames or regroups the fields the parent
describes. A child that only adds — more detail, a field more — leaves the
parent without one, and the rewrite climbs the chain only as far as the
contradiction reaches. An existing section is read and rewritten, never
started over, so what earlier children established in it stays; and it
describes what is on `main`, which the session checks with `git grep` and
`git show` against `origin/main` rather than by touching the working tree.

The `deployed-preview` and `deployed-prod` labels appear alongside — the script
sets them itself, by how the preview and prod blocks ended, and sets them on the
whole chain. By how they *ended*, which means the regression and not the upload.

The two stages are not symmetrical, and the asymmetry is the point. A preview
that deployed and then failed its suite gets **no** `deployed-preview`: it would
be read as "it is there and it works", and the fixing session that follows a red
run pushes again, so the label would name a commit that is already leaving. A
production that failed its suite keeps `deployed-prod`, because that label claims
only that the code reached production — and it did, which stays true whatever the
suite then found.

What says a stage is broken is a mark of its own: `preview-regression-red` and
`prod-regression-red`. These are the only labels here that come off again — the
regression gate removes the stage's mark the next time that stage passes, from
the whole chain it went on to. They can, where `deployed-*` cannot, because
nobody writes them by hand: the script sets them from a suite result and clears
them from a suite result. A mark saying "broken" that could never be cleared
would be sitting on the epic a year after the fix shipped.

`deployed-preview` follows what is true rather than what happened today: a
preview already on hosting from an earlier run, with a suite that has passed,
carries the label even though nothing was deployed this time. It used to be read
off "did we deploy in this run", which cost the label outright whenever a red run
was followed by a redeploy by hand.

The section says the rest in words, which is the one place a qualifier fits — and
it names the deployed commit, so that a claim outlives the worktree that recorded
it. The labels are created on demand if the repository does not have
them yet. If prod is postponed there will be no `deployed-prod` label, and the
section will say the feature is not in production: a section that cannot be
trusted is worse than none. While the merge is waited for, or after a pull
request closed without one, no session writes it — the pull request's own
state says that — and sclaude puts the labels on by itself (`STATUS_LABELS_ONLY`). A red preview's status is
not left standing that long, though: when the preview goes green after it,
the status is written again (`status.preview_red`, set by every red run that
got to its session and cleared only by a green session that said its words are
written), tried on each green pass until it is. `deployed-locally` is deliberately absent: it would
be true of every issue while `next dev` is alive and false the moment the laptop
is closed — and besides, nobody but the machine's owner can open such a
deployment.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
