A pull request too big for one review is read in blocks
(`sclaude/lib/review/review_blocks.sh`, `review_blocks.py`). Past a few
thousand changed lines a review pass reads part of the diff and calls the rest
clean — one of ~9,700 lines was covered a third — so step 4 cuts such a pull
request once, as it starts, and reads the blocks one after another. It is
about size, not parts: a big feature built in one go is cut too, and a split
one whose diff is small is read whole.

**The cut** (`blocks_ensure`, from the review gate before the mode is
decided): nothing while `blocks.total` is set (0 when the pull request is
read whole) or the project has no review; read whole at or under
`reviewBlocks.from` changed lines (5000; `size` in `review_blocks.py`, which
leaves generated files out — lock files, snapshots, files marked
`@generated`). Past it a headless, read-only session (`blocks_cut_session`,
the review's model) is handed the changed files, their sizes, whether a tool
wrote them and which parts changed them, and the plan, and answers with the
cut's JSON (`take` reads it from around a fence): each block a group of the
plan's criteria with the files that carry them — by behaviour, not by layer,
since a rule's bugs are where the database, the server and the screen meet;
tests with their code; manuals last; `rules` for criteria every behaviour
follows (permissions, errors, notifications). `validate` checks every changed
file in exactly one block, every criterion in one block or rule, no block
past `reviewBlocks.size` changed lines (3000) unless it is one file; a second
try is told what the first got wrong. Two refusals fall back to `draft`, the
parts as blocks — each file owned by the part whose range changed most of it,
each criterion by its tag — and, for a feature not built in parts, to a single
read. Fewer than two blocks is a single read. The cut is
`review-blocks.json`; the state keeps `blocks.total` (the blocks and the
seams) and `blocks.current`. The person is told the blocks in
the topic and the terminal, and the review does not wait for them. The pull
request takes the `no-review` label (`blocks.label_before` keeps whether
GitHub said it carried one already: the seams leave on only a label that
plainly was there — one nobody could tell about comes off, a review too many
being better than none): while `review-blocks.json` is there
`project_review_mode` and `review_mode` in `pr_context.py` answer `local` over
a GitHub answer, as a review in Actions reads the whole and cannot be held
to a block — and, under `github` or under `github-local` with no move here
(a move for Actions minutes or a runner keeps its own rule), `in_blocks` and
`project_review_in_blocks` keep the project's CI in the verdict, as for a
review moved here for Claude's limit. `blocks.pr` names the first pull request
seen since the node was emptied, decided or not: it owns the cut, and another one — after a merged one was reopened — empties
the node, the cut on disk with it, and is decided afresh.

**A block's first read** (`local_review_run`, `blocks_scope`): its criteria
quoted from the plan, the rules, its own files to read whole at HEAD with
`git diff <base>..<head> -- <files>`, its contracts, and the other blocks by
name — opened only to follow its criteria end to end or check a contract. A
changed file no block owns (a fix of an earlier block added it) goes to the
block read now. The journal tags every run with `block` and `read`
(`SCLAUDE_REVIEW_BLOCK`, `SCLAUDE_REVIEW_READ`, `tag` in `local_review.py`):
`first` asks whether the block's first read is still to come, `round` and
`cached` count the block's runs, and `since` stays the pull request's last
head. **Its rounds** read the new commits across the whole pull request, with
the closed blocks' files they touched and the criteria each answers for
(`blocks_touched`): a fix made for one block may break another's rule, and
the diff alone does not say which. A block whose own files, with those no
block owns, changed by `reviewBlocks.size` lines or more since its last whole
read (`whole` in `local_review.py` names that head, `stale` in
`review_blocks.py` counts, generated files left out) — a rework at the
person's word, a large fix — is read whole again on the next pass, so that no
line of it is left to a diff too long to read well.

**Closing a block** (`blocks_next`, from `after_step`): a block changed past
`reviewBlocks.size` lines since its last whole read (`blocks_stale`, the
branch's own commits only, merges left out) is not closed before it is read
whole: its next pass reads it whole (`local_review_run`, past the cache of a
head already read as a diff), and the gate runs a pass before every close
of a review read here; `local_review_done` answers "not done" meanwhile, so
that pass is reported like any. With the search ended the pass only checks
the fixes, and a block closing still stale — the search ended, or the head
let go unreviewed — says in the terminal and the topic that its change was
not read whole. A review step that
closed with nothing open closes the block instead while it is not the last —
the head kept in the cut's `closed`, step 4's record begun again with its
conversations kept and the old one under `blocks.<k>`, so the block's rounds,
its `[s]` and the `[g]` ceiling count afresh — and step 4 runs again on the
next block. The last block is **the seams** (`seams` in `review_blocks.py`):
the behaviours together, what changed in each closed block's files since it
closed, the rules across the feature, the criteria against the whole. After
it the cut is taken off — the review goes back to where the project runs it,
for a return from QA, the `no-review` label off again where that is GitHub —
and step 4 closes as any other.
`step_label` says `4/7 review · block 2/5`; `review.md` tells the fixing
session which block it is in (`<if:in-blocks>`, `<block>`, `<blocks>`,
`<block-title>`).

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
