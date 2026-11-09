**The branches are sorted out at every launch** — in the menu and in
`sclaude status`, before choosing what to do. Deletion is offered only for what
has nothing left to hold: a branch with a merged PR and a branch whose remote
copy is gone (GitHub removes it after the merge). Everything else is shown as a
list with no offer — unpushed commits, a PR closed without a merge, a feature
with a live worktree. A `fetch --prune` is done before the sorting, otherwise the
local `origin/*` outlives branches that have long been gone and the check lies.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
