**sclaude takes the repository's issues one after another while you are away.**
Choose `auto mode` — the second row of the start picker, offered when there are
open issues — or run `sclaude auto`. sclaude reads the open issues and lays them
out in a queue: an issue blocked by another comes after it, an epic gives way to
its sub-issues, and an issue a feature in progress already works on is left to
it. Unless the issues are all yours or all nobody's, sclaude first asks whose it
takes — assigned to you, assigned to nobody, then each other assignee, several at
once (`1 2` takes yours and nobody's); an issue blocked by one left out this way
is left out too. A short session reads the rest and orders them by what builds on what, with
a reason beside each; it may leave out an issue that is not work to build, such
as a question, and says so. You see the queue once: Enter takes it, issue
numbers typed in an order of your own take those alone, `n` cancels.

Each issue then goes through the whole cycle — plan, code, pull request, review,
merge, production — and the next one starts from the new main. Nobody is asked
at the gates while auto mode drives a feature: the plan is taken as approved
once it is put up, step 2 ends without the Accept question (the regression still
decides), the review goes on by itself, and QA, the merge and the ship go on as
with `qa`, `merge` and `ship` set to `auto` (a project with `ship: off` still
never ships). The sessions decide what they would have asked you, and list
those decisions in the plan and in the report. An issue that only asks
something gets an answer in a comment and is closed; its author reopens it if
the answer is not enough. Anything auto mode does not
answer — a red regression past its fixes, a merge GitHub refuses — waits for
you, on the phone too.

**The trees stay until auto mode ends.** A finished feature's dev server and
database are put to sleep, and when auto mode ends — the queue done, or the run
ended with `sclaude auto end` — each feature it finished gets its retrospective
at once, then the removal of its tree, asked as `sclaude done` asks. Declined,
the tree waits for `sclaude done <name>`. A stop with issues still queued leaves
the finished features for that end; `sclaude done <name>` takes one sooner.

**Stopping it.** Between two features a pause of 30 seconds names the next
issue: Enter starts it at once, `s` stops auto mode, `r` makes the queue again
and shows it. At any other time, `sclaude auto stop` — from another terminal —
asks how:

- finish the feature at work, then stop (`sclaude auto stop feature`, `a`
  pressed twice in sclaude's tab while a session runs, or the `stop auto mode`
  row of `sclaude`'s menu in another terminal);
- stop before the feature's next session (`sclaude auto stop step`), as `N`
  does; the feature waits where it is;
- show the queue again once the feature at work is through
  (`sclaude auto stop rebuild`);
- take back a stop asked before (`sclaude auto stop none`).

Auto mode also stops by itself when the queue is done, when what is left waits
on its blockers, or when a feature does not reach its end. Then carry the
feature on with `sclaude <name>`, or let auto mode do it: while a stopped run has something
left — a feature at work, issues queued, trees to clean up — `sclaude`'s menu
shows an `auto mode` row under `new feature`, with what is left beside it, and
choosing it carries the run on from the feature it left. The cursor starts on
that row when the run stopped by itself; after a stop you asked for, or one
waiting on blockers, it stays at the top. `sclaude auto` offers the same,
after showing the queue. The `end auto mode` row under it, or
`sclaude auto end`, brings the stopped run to an end instead: a feature it
left at work goes on to its end first, then every feature it finished gets
its retrospective and the removal of its tree is asked, and the next
`sclaude auto` makes a new queue. If that
feature stops before its end, `sclaude auto end` again ends the run after
it; `auto mode` or `sclaude auto` carries the whole run on instead.
`sclaude auto status` shows the queue and the feature at work.

---

*Generated from [`docs/sclaude-guide.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude-guide.md); edit it there, then rebuild with `wiki/build.py`.*
