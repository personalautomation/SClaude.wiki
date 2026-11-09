The order is **preview → QA → merge → prod → the outcome into the issue →
retrospective → clean-up**, with the check against main (step 5) before the
preview, after QA's yes and during the merge wait, and none of it is arbitrary. The preview and its regression come
first because they are what make the branch worth merging at all; offering the
merge before them would be offering to merge something nobody has checked. QA
comes next and before the merge, because a verdict given after the merge can no
longer hold anything back. The merge is the human's step, so it is offered
rather than taken, and only once QA has passed the issue and GitHub says the way
is clear. Production follows the merge because `vercel --prod` ships what is in
main.

Step 4 used to close only on a merged pull request, and that ran this order
backwards: the preview and "In QA" live after step 4, so the branch was merged
first and QA looked at main afterwards. Step 4 now closes on a green local
regression with the pull request open — the preview and its regression come
after it, and a red preview puts the cycle back on step 4 — and sclaude waits in two stages, each saying which
event it is waiting for:

- **Waiting for QA** (`qa_wait`, every `QA_POLL` seconds). QA checks the
  acceptance criteria in the issue and moves it to `Done`. `Done` moves on to
  the merge. `In progress` or `Backlog` is a hand-back: QA's comments are
  collected and the review session opens with them, in the same run. Any other
  column is unexpected, and sclaude asks for the status to be set properly and
  keeps waiting. Unticked criteria do not block `Done` (GitHub Projects cannot
  refuse a status change); sclaude names them, and the merge question names
  them again.
- **Waiting for the merge** (`merge_wait`, every `MERGE_POLL` seconds), after
  the merge question was declined or GitHub named something in the way.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
