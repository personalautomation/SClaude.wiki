**The branches are sorted out at every launch** — in the menu and in
`sclaude status`, before choosing what to do. Deletion is offered only for what
has nothing left to hold: a branch with a merged PR, a branch whose remote
copy is gone (GitHub removes it after the merge), and a branch whose tip has
the very content of a commit on main — a squash-merged pull request opened
from a branch of another name, such as a contributor's fork fetched here
under a name of its own, which the branch's name alone does not find. Everything else is shown as a
list with no offer — unpushed commits, a PR closed without a merge, a feature
with a live worktree, and every branch of one built in parts, its own included
while the worktree is on a part's. While any worktree is missing (deleted, or
on a drive not mounted), an empty branch with no pull request is kept too: its
feature's state, which would say whose it is, cannot be read. A worktree opened by hand (no `.sclaude/local` in it)
is the exception: once main holds everything its branch carries through a
merged PR, a clean one is offered for deletion with its branch, the worktree
removed first, its ignored files (build caches, copied `.env` files) with it;
one with uncommitted changes, or one a process works in, is listed as such.
A worktree that is not there (deleted by hand, or on a drive not mounted) is
listed and never offered, since it may only be unmounted; once it is gone
for good, `git worktree remove <path>` drops it and the branch is offered. A `fetch --prune` is done before the sorting, otherwise the
local `origin/*` outlives branches that have long been gone and the check lies.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
