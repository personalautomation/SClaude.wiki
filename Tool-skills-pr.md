A Claude Code skill that finishes work through a pull request instead of a push
to `main`. Call it with `/pr`; sclaude's step 3 calls it too. Claude does not
run it on its own.

It works on a `feat/…` branch, checks that commits follow Conventional Commits,
runs the project's checks and opens the pull request. The description has
**Summary** — what changed; **Requested by the customer (for QA)** — what was
asked for, as observable behaviour, for QA to check; then **How to verify** and
any **Notes**. It also updates the product's manuals. It never merges or
deploys.

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
