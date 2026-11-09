The state lives in `.sclaude/local/feature/state.json` in the feature's worktree. Vercel's CLI
never reads `.gitignore`, so before every deploy (a preview from the worktree,
production from the main repository) sclaude makes sure that tree's
`.vercelignore` names `.env`, `.env.*` and everything sclaude writes into the
project: `.sclaude/local/feature`, `.vercelignore` itself, and `.sclaude`, where the terminal
recordings are kept. It only appends what is missing, and a `.vercelignore`
the project tracks itself is left to the project, with a warning for what it
lacks; `sclaude doctor` checks the same in advance. One list in
`sclaude/lib/core/scratch.sh` serves git and Vercel both, and there is nothing to
configure. These are the script's internal files: they do not outlive the
feature and have no business in the repository — the script hides them through
`.git/info/exclude`, which is machine-local and shared by every worktree, rather
than through a rule in `.gitignore` that would have to go through a PR. They are
not shown in the clean-up: the question "there are uncommitted changes in the
worktree" must mean you are losing work rather than that the script left its own
rubbish.

The directory goes away with the worktree on `sclaude done`, which checks the
fact of the merge with GitHub and asks before every deletion.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
