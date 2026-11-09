sclaude's live checkout is read-only to every session it runs —
`sclaude_guard_args` in `steps.sh` hands `write-guard.py` `--readonly
$INSTRUMENTS` for the steps, the reviews and the epilogue alike — and no
session pushes it or a worktree of it (`OWN_CHECKOUT` in
`forbidden-commands.py`). Every other session runs from that checkout, and a
hook edited there changes all of them on their next call; the repository is
public, and a session works from a private product. Steps used to commit and
push its `main` themselves, and the review sessions could not touch it at all,
so a clear bug in a hook waited a month in a deferred file.

A program written in the line itself — a heredoc fed to `python3 -`, a
`node -e` — names no target the way `cp` does, so the guard reads the
program: one that holds a write (`PROGRAM_WRITES`) and runs in a read-only
place is refused, since a relative path there lands in it. One that only
reads passes, and so does one run elsewhere. A step's session once rewrote a file in the closed
workshop that way, while the Edit that would have put it back was refused.
A script in a file is still out of sight.

What the guard cannot name — rsync, patch, an unpacked archive — is caught
after a review session by the checkout's own state (`instruments_unchanged`):
commits alone over a clean tree are said quietly, anything else loudly. A
fast-forward to what origin/main has — sclaude's own, or a person's pull —
counts as commits; one to a branch of its own does not. A
maintainer's squash before a push counts as commits once it is on origin/main
and holds everything the reset dropped; a reset that threw unpublished
commits away stays loud. When
Claude processes have their working directory in the checkout itself
(`instruments_workers`), the loud warning lists them, by pid and directory,
after the session watched: a session that ran its own review loop there, committing and then
rebasing, was once blamed on the review watched, which cannot commit.

A session changes sclaude in its tree's workshop instead (`workshop.sh`): a
worktree of the checkout at `<tree>/.sclaude/local/instruments`, made from
`origin/main` by the first `sclaude core-open` and shared by every session of
the tree — a feature's, or a monthly review's. Inside the product's tree,
since the session may already write there without a prompt, and under
`.sclaude/local`, which git, the product's tools and every upload leave
alone. A maintainer's workshop is on a branch nobody sees (`workshop/<time>`),
since what reaches `main` is one squashed commit; anybody else's is the branch
its pull request comes from, `dev/<name>-<time>` — never named after the
feature, since the repository is public.

**Who may write there.** `.sclaude/local/instruments.json`, the record beside
it (`workshop.py`), lists the sessions in `approved`. `write-guard.py
--workshop DIR` treats the workshop as read-only for any other session, and
the record as read-only for all; a refusal there names the workshop, not
the live checkout (`CLOSED_REASON`). `sclaude core-open` adds the session that
runs it, which it knows by `SCLAUDE_SESSION` (`claude_launch` exports it).
`forbidden-commands.py` lets that call through only under `--step friction`
(the retrospective, the friction review, the monthly review), which all
start in plan mode, so the plan the person approved is the yes. A step's
session is refused it: what in sclaude got in its way goes to the friction
log — the refusal itself lands there — and the friction review after the
session changes sclaude. Only those sessions' prompts carry the workshop's
paragraph (`workshop_rules`, `prompts/_workshop.md`), and the process map
marks them W.

Every session's write guard reads leniently (`--lenient`): a target it cannot
tell — a loop's `"$f"`, a `$( … )`, a directory in a variable — is refused
only when the command names the checkout or the workshop at all, and the
refusal says that the target could not be told. Steps write through
variables all day, and a review now runs the workshop's tests in loops; the
strict reading refused those for naming nothing. A plain `git fetch` in the
checkout is allowed — no refspec, and only the flags that read
(`FETCH_READS`) — since it only reads origin into the remote-tracking refs. sreview's state in the
checkout's git directory stays writable (`--allow`), since reviewing a
workshop's change writes it.

**Finished, and reviewed.** The session commits in the workshop, reviews its
change and runs `sclaude core-ready`, which refuses uncommitted work and
records the head as ready. For a maintainer of sclaude the review is sreview:
`core-ready` wants sreview's mark of a finished run at that head
(`$S/branches/<branch>.reviewed`, `workshop_sreview_mark`). For anybody else
it is whatever review they choose, named with `--review`, and the
maintainer's review of the pull request is the gate.

**The machine's say in the leak question.** `workshop_leaks` asks "Publish it
anyway?" by `sclaude.leaks` (`leaks_mode` in `developer.sh`): `ask`, also what
unset means, asks; `auto` shows the lines and goes on; `off` holds the change
(1, as a no). Under `sclaude core-send` an `off` asks instead: the person sent
it by name and is at the terminal.

**The machine's say in sending.** Before anything is pushed, after the leak
check and the tests, `workshop_consent` reads `sclaude.contribute`
(`contribute_mode` in `developer.sh`): `send` sends; `ask`, which is also what
unset means, shows the commits and `git diff --stat`, where they go and that it
is public, and sends only on a yes (a list too long for the phone is asked at
the terminal, as the leak question is; while the person is away, by
`review_go_on` — `[g]` as ticked by hand or by `sleep_mode` and the night — it waits and is asked when the tree is next opened); `off`
holds it. A no and `off` both hold the change at its head (`workshop_block`),
and `sclaude core-send` (`cmd_core_send`) sends a held change on the person's
word. Under `off` no session should have made one: `core-open` refuses, and
`workshop_rules` gives the sessions `_workshop-closed.md` in place of
`_workshop.md`. In the feature's history these are `declined`, `waits` and
`contribute-off`; the leak check's are `held` (the person's no), `leaks-off`
and `leaks-waits` (nobody answered: asked again at the next opening). A hold by the setting is written apart from a no, so the process
map plays it past the question nobody was asked.

**Publishing**, from `claude_launch` once the session exits
(`workshop_after_session`): with the head ready, `workshop_publish` fetches
`origin/main`; for a maintainer it rebases onto it (a conflict leaves the
change where it is, said), checks it for the product's details
(`workshop.py leaks`: the product's repository and folder names, the
feature's slug and branch, the package's name, `#12`-like numbers and
pull-request or issue references, and paths of the product's own files, in
the added lines and the commit messages; a hit is the person's to wave
through), squashes it into one commit (`squash-message`: the first commit
that is not a review round leads, the rest are listed, the trailers merged),
runs the tests the change touches in a clean environment, a line on the
terminal for each as it runs, each in a session of its own with no terminal (Ctrl-C and a closed tab are passed on to it,
`workshop_tests`; the output goes to `.sclaude/local/instruments-tests.log`
beside the workshop, one file per tree), and pushes
`HEAD:main`. Then, where `sclaude.update` is `auto`, the live checkout is fast-forwarded to it when nothing else
runs from it (`workshop_live_update`), so the next session runs the fix (elsewhere it says `sclaude update`); the
next sclaude start does it otherwise, and a checkout holding commits of its
own that origin lacks is told to bring them on top (`pull --rebase`). Anybody else's goes through the same
check and tests, unsquashed, to its branch and its one pull request
(`instruments_propose` from the workshop; a push that failed is not taken
for sent). The rebase and the squash leave the head ready, so a publication
stopped short — red tests, no gh or no login, no network, a refused push, a
conflict with main — is tried again, silently, whenever the tree is opened
(`workshop_pending`, also at the `done` step, before `sclaude done` clears the
tree, and for a monthly review's kept trees). The person's own "no" to the
product's details is the one stop that holds the change at its head
(`workshop_block`): asking again would not help, and a session's new commit,
marked ready, lifts it. A "yes" to the same question is kept for the lines it
was shown, so a retry does not ask it again, and a line not shown then does.
Red tests right after the session that made the change reopen that session,
unasked (`WORKSHOP_RED_WORD`, with the red files and the log): it still has
the change in mind, and a flaky test or one red on the base is as much its to
fix. Twice at most; still red after that, the change waits, ready, for the
next opening, as it does at once when the session sent back leaves the head
as it was.
In `sclaude done` the retry comes before the retrospective; when it moves
sclaude's code, the clean-up goes on in a fresh run, retrospective and all,
which sclaude starts itself (`done_fresh`); moved by the retrospective or
after it, the fresh run does not ask about the retrospective again. A feature on `done` whose pass
through production got to the clean-up for its pull request and the release
production still carries (`prod_pass.ended`) goes straight to the clean-up
when opened, without production and the epilogue again.
The retrospective's own change, stopped on the way (no network, a refused
push), gets one more try before the clean-up takes the workshop; one stopped
by its head — red tests, a conflict — would only stop again, and is kept on
its branch. The live checkout's state,
which the reviews compare before and after, leaves out what sending a
workshop's change records in the shared config: the `fork` remote and the
`dev/` and `workshop/` branches.

**Unfinished.** A change uncommitted, or not marked ready at its head, is not
published. The session is offered back at once — the same conversation, with
`WORKSHOP_RESUME` in place of its prompt (`claude_again_args`), and the
question and that prompt both name what is missing (`workshop_missing`):
uncommitted work, sreview's mark at the head, or `core-ready` not run (a
sreview the person stopped with "stop" marks the head too: a review they
called enough is finished, and without the mark the session was sent back
to review again and again). A "no" to that
question records the session's launch in the record's `pending`, which `workshop_pending` offers
again when the feature is next opened (and the monthly review on its next run
that day: its tree is kept while its workshop holds anything unpublished).
The record stays while the session is sent back, and goes when its
change is finished or held, or when the session cannot be sent back (where
it ran is gone), which is said once: cleared before the launch, it was lost to a run
cut off after the session. An unfinished workshop with no session recorded
is still said on every opening, with what is missing. While one is pending, what later sessions make waits behind it.
When the tree goes, `workshop_remove` takes the workshop with it: work never
published is committed as it was left and kept on its branch in the checkout,
and named.

The reviews' own refusals no longer reach the step's friction log
(`_friction.py` skips `--step friction`): a retrospective's refused push sat
there until the next step's review read it as that step's friction.

**The workshop opened by hand.** `sclaude workshop` (`improve/workbench.sh`),
which the bot's 🛠 button runs in a tab on the laptop, belongs to no tree and
no product: the person wants something of sclaude and a session does it with
them, answered over Remote Control. The script only makes the place — a
worktree of the checkout from origin's `main`, beside it as
`sclaude-workshop-<time>` (not under a name that begins with the checkout's
path, which write-guard would read as naming the checkout), on
`workshop/<time>` — and starts the session in plan mode, with the live
checkout read-only and sreview's folder allowed (`sclaude_guard_args`),
leniently, as a step's guard. A machine with `sclaude.contribute` off gets
none.
Everything else is the session's, by its prompt (`prompts/workbench.md`):
asking what to change, following `CLAUDE.md`, the tests, `/sreview` for a
maintainer, and publishing on the person's word — squashed onto `main`, or a
pull request from `dev/<name>-…` for anybody else. None of the tree
workshop's machinery (`core-open`, `core-ready`, the publication when the
session ends) is involved. When the session ends the worktree goes if what it
holds is proven on `main`: nothing uncommitted, and both its head and the
branch it was made on either there themselves or such that a merge into main
would change nothing (after a rebase or squash merge, committed and reverted,
a merge's own edits counted). Otherwise — or while git cannot tell — it
stays, with `claude --resume` on the conversation the session went on in
(`session_latest`; `workbench_published`, `workbench_close`). Never by
patch-id, which once took a change differing only in indentation for the
workshop's: a pull request whose lines main has edited since no longer
merges cleanly, and is kept for the person to remove. Each press also removes the
earlier workshops that are on `main` by now and that no session still works
in (`workbench_busy`).

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
