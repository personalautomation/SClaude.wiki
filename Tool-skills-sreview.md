`/sreview [N]` runs iterations of review and fixing on the current branch, in
any repository, and asks whether to go on every N iterations (5 by default). It
stops by itself once a review finds nothing substantive — after one last
`/simplify` over the session's work, committed as an iteration of its own and
read by one more review when it changed anything.

Each review is a fresh subagent that has not seen the fixes, told what was
already decided so it does not raise it again. Fixes go to subagents where they
are more than a line or two. Questions are asked once per iteration, about a
class of findings rather than one line, and each answer is kept where it
applies: one that holds across the repository as a policy in
`<git common dir>/sreview/policies.md` — outside git, shared by every worktree —
which settles similar findings in this run and later ones; one about a single
part of the code as a comment beside that code, or in its doc. In a project run by
sclaude it takes the check commands, the review mode and the review rules from
there, and with a pull request open keeps the findings as its threads. It
commits once per iteration; pushing is left to the project's own rules.

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
