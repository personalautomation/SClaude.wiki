`/scontrib <n>` takes pull request `<n>` from someone outside the maintainers
to `main` without sending it back: what it lacks, we finish.

Nothing of the pull request runs on your machine before it is checked — not
even its git hooks: it is read from a fetched copy, not checked out. First it
says what the pull request brings, what it changes for what is
already supported, and whether it fits the repository's rules. Then it checks
it as code from someone not yet trusted, before running any of it: calls to
other services, what listens where, sudo and system files, hidden code,
the guards untouched, new dependencies, who wrote the commits, and whether
it was really reviewed. It stops there for your decision.

On your yes it checks the pull request out in a worktree beside the checkout,
merges `main` into it, lists any new coupling between files in `docs/couplings.md` with a
test, runs the suite and `/sreview` over the whole pull request. Before
anything is pushed it asks again; then it pushes the fixes to the
contributor's branch, approves the pull request from your account and
prepares a squash merge, which runs only on your word: the contributor stays
the commit's author, you are its `Reviewed-by`, and the pull request shows as
merged. Where `main` takes updates only from admins, it hands you the merge
command to run. After the
merge it rebuilds the wiki, tells sessions with unpushed commits to rebase,
and removes its worktree.

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
