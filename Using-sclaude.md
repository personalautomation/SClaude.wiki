One command that knows every feature in progress, remembers which step each is
on, and launches `claude` with the right model, permissions and prompt for it.

```bash
sclaude                 # the menu: features in progress, chosen with arrow keys
                        # (none in progress: the issue list, with config last)
sclaude new [name]      # start a feature at step 1 (--issue <n>, --create-issue, --no-issue)
sclaude auto            # auto mode: the open issues one after another (stop, status, end)
sclaude <name>          # continue a feature from its current step
sclaude status          # every feature and its step
sclaude actions [name]  # everything you can do with one feature, in one list
sclaude doctor          # what this machine lacks, and how to fix it
sclaude config          # the product's settings, each one explained; set <key> <value>
sclaude dev [name]      # start a feature's dev server; --stop to stop it, --rebuild-db to build and fill its database again
sclaude sync <name>     # merge the latest main into a feature's branch
sclaude news <name>     # what has happened on the pull request
sclaude preview <name>  # deploy the branch to a preview
sclaude rollback <name> # put production back to the release before this feature
sclaude regression <name>       # run the checks steps 2 and 4 close on, by hand
sclaude regression <name> prod  # run the production tests again; green (or no production tests) lifts a hold
sclaude issue <name>    # open a GitHub issue for a feature that has none
sclaude checks [pr]     # after a push, wait until the review check has appeared and every check finished
sclaude replan <name>   # take a feature back to step 1 and plan it again
sclaude parts <name> stop  # a feature built in parts ships with the parts built so far
sclaude return <name> [reason]  # send a finished feature back to step 4
sclaude reset <name>    # start the current step over, forgetting its conversation
sclaude done <name>     # clean up after the merge: worktree and branches
sclaude drop <name>     # abandon a feature and remove its traces, here and on GitHub
sclaude epilogue [name] # write the status into the issue when the epilogue broke off; no name lists what waits
sclaude friction <name> # review what got in a step's way and fix sclaude (offered after each step)
sclaude deferred        # the monthly review of the friction put off (offered by itself)
sclaude review-report <name>  # the review's rounds, findings fixed or declined, and cost
sclaude audit <name>    # whether a feature's audit trail is intact, against its issue, and its entries
sclaude review-stats    # what review sessions cost in context, to tune when a round gets a fresh session
sclaude propose         # send your commits to sclaude as a pull request
sclaude workshop        # a session that changes sclaude with you, in a worktree of its own
sclaude update          # take sclaude's latest main (updates on notify or off)
sclaude core-send       # in a feature's tree: answer send to the workshop change's question
sclaude core-open       # run by a session: open the feature's workshop to change sclaude
sclaude core-ready      # run by a session: its change there is reviewed; publish it at the end
sclaude vercel …        # run by a session: Vercel with the product's own key, as its step allows (docs/config.md, secrets)
sclaude supabase …      # the same for Supabase; --write first for a command that changes something
sclaude vault status    # a product whose keys are in a vault (secrets.via, a preview); also audit, update, init, add
```

The tab sclaude runs in is named for the feature it is on, as its Telegram
topic is: `<slug> · <repo>`.

`sclaude --help` prints the same list. In the menu, tick "show actions after choosing" to
get every action for a feature in one list instead of remembering commands.

Before the menu, sclaude lists the branches in progress and offers to delete
the ones with nothing left to hold — their pull request merged, or their
content already on main under another branch's name. A worktree you
opened yourself, beside sclaude's, is among them once main holds its merged
pull request and nothing in it is uncommitted; deleting it takes its ignored
files (build caches, a copied `.env`) with it. One answer covers the whole
list: `n` keeps every branch on it. While a worktree is missing — deleted by
hand, or on a drive not mounted — empty branches with no pull request are not
offered, since one may belong to its feature; once the worktree is gone for
good, `git worktree remove <path>` clears its record.

## Pages

- [A feature, start to finish](Using-A-feature-start-to-finish)
- [Auto mode](Using-Auto-mode)
- [Environments and databases](Using-Environments-and-databases)
- [Switches](Using-Switches)
- [What sclaude writes, and where](Using-What-sclaude-writes-and-where)

---

*Generated from [`docs/sclaude-guide.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude-guide.md); edit it there, then rebuild with `wiki/build.py`.*
