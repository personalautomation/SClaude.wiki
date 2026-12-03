A feature too big to build and show in one go is split at step 1, at the
person's word, into parts built one by one, and stays one issue, one plan,
one pull request and one QA (`sclaude/lib/tree/parts.sh`,
`sclaude/lib/cycle/plan_parts.py`). The parts are for building and showing:
each is shown as soon as it is built, and the person accepts the whole once.
The review reads the finished feature, cut into blocks of its own (below,
"Review blocks"): the parts' lines were drawn before the code, and the same
central files run through all of them. (Until 2026-11 each part had a pull
request of its own into the feature's branch, reviewed and merged there one
by one — a part's review then saw its neighbours as they were before the
later parts, and the later parts lagged behind what its review decided;
before that, each part was built, reviewed and merged in turn inside step 2;
before that, the later parts were filed as issues.)

**The plan is the record.** `## Parts` with a `### Part <n> — <title>` per part,
numbered from 1, and `[part <n>]` after a criterion's identifier
(`plan_parts.py list`, `criterion_part`). One part alone, parts out of order,
or the section inside a fence is no split. `parts_capture` puts the count, the
titles and the common branch into the state (`parts.*`) when `run_step`
enters step 2 of a feature with no pull request yet — so a plan split after
step 2 began is taken up too, and a feature further on is never split under
it — and again on a replan while part 1 is being built. Such a replan that no
longer splits the feature undoes it (`parts_uncapture`): part 1's branch is
fast-forwarded back into the feature's branch. A conversation opened for part
1 (`parts.1.session`, `parts_opened`) gives way to a new one for the whole
feature; one that was the whole feature's before the split carries on. The
gate comes off either way: a part's marker is no word on the whole. While
step 2's session is open elsewhere, nothing is undone.

**Three phases, told apart by the state.** `parts_building` — `parts.built`
not yet true: step 2, one part at a time (`parts.current`). `parts_whole` —
built, `parts.accepted` not yet true: step 2 once more, over the whole.
`parts_joining` — accepted, `parts.done` not yet true: the parts become one
branch (`parts_join`). `parts.done`: the feature is one like any other. The
sessions and gates are the ones every feature has; `step_label` and
`position` name the part while it is built (`2/7 development · part 2/3`,
the `p_*` places of the map's "A feature built in parts"). `branch` names the
branch at work — the part's, `<umbrella>-<n>` — and `parts.umbrella` the
feature's.

**Building** (`parts_enter`, before a part's session): the part's branch made
off the part before it (part 1 off the common branch, which stays where it
left main), or switched to. Work made on the common branch before the split
becomes part 1, and the common branch goes back to where it left main — only
while GitHub does not have it past that point. Never over uncommitted work or
a merge under way. Main is not merged into a part (`sync_branch` is skipped)
until the parts are joined: main there would read as the part's work in its
demo and in the review's cut. A part's step 2 (`<if:in-parts>` in `code.md`) has
its diff read by a fresh subagent before it closes — design the next parts
build on, bugs the tests miss, a criterion not met — and fixes what it agrees
with, up to three rounds; a request the person makes goes where the session
puts it, now or into a later part of the plan. It asks nobody whether it
works and ends on its marker (`<if:part-alone>`), unless `partAccept` is
`each` (`project_part_accept`): then its demo and the Accept question, as any
step 2 (`<if:asks-accept>`). The marker sets `steps.code.gate` as the session
ends, with who took the work in `accept_by` (`code_taken`), once the part has a commit of its own (`parts_committed`); without it —
`/exit`, or nothing committed — `after_step` asks whether to take the part as
built. A marker is no Accept: a gate it set is asked about too once
`partAccept` has become `each`, and a no, or a remark typed after no answer,
takes the gate off. Its no-change end is skipped. When its
regression is green, `after_step` hands over to `parts_built`: the step's
record kept under `parts.<n>.steps`, step 2 afresh for the next part — or,
after the last, `parts.built` and step 2 on the last part's branch.

**The part's demo** (`demo_part` in `ship/demo.sh`), between a part and the
next, in the same tree so that it plays the part's own code — once the state
has moved on to the next part, so that a recording cut off leaves that part
to start, its run named as part N's by `SCLAUDE_ABOUT_PART` (`session_runs`)
and in the issue's sessions table and on the map as `part demo · part N`
(its run's `about`, `demo_name` in `core/state_file.py`): a headless
session with the sdemo skill, as `demo_refresh` starts one (`demo_session`),
records what the part added — a delta with `SCLAUDE_DEMO_PART` and
`SCLAUDE_DEMO_BASE` (where the part began), which `demo.py` keeps in the
history as the entry's `part` — held, then published to the feature's topic
(`🧩 Part N`) and printed with the feature's demo page — said to be in the
topic only when its messages came back (`demo_refresh.py sent`, from the
history's `messages`; otherwise the reason publish kept there, `unsent`), its progress said
as it records (`demo_progress`, which names it by the part); the history gets
a `parts demo` row. On the map it is told in the gate's words (`p_built`), as
the other recordings are in the blocks they happen in. Not after the last
part, with `demo: off`, or with `partAccept: each`, whose part sessions show
their own. The next part's session is told remarks on it may come
(`<if:part-alone>`), and the whole's (`<if:parts-built>`, `<if:demo>`) writes
the full demo from `demo.py parts`, the parts' scripts.

**The whole** (`<if:parts-built>`): the feature checked as one, the demo,
Accept; its fixes are commits on the last part's branch. On Accept,
`after_step` sets `parts.accepted` and joins the parts.

**Joining** (`parts_join`): the parts are stacked, so the last part's branch
carries them all, and the feature's branch is moved to it — the tree with
it — and step 3 opens the feature's one pull request (`<if:parts-done>` in
`pr.md`, listing the parts). Each part's commits are kept first as
`parts.<n>.range`, `<from>..<tip>`: the review's cut reads which part changed
what. Where the feature's branch took commits since the parts left it — main
synced there — it is merged into the last part (`parts_merge_in`: a plain
merge, else the sync session with `SYNC_FROM` the feature's branch). A run cut off
half-way finds `parts_joining` true and comes back (`run_step`). `sclaude
done` deletes the parts' branches with the feature's (`parts_branches`).

**Ending early** (`cmd_parts <slug> stop`, `sclaude parts <name> stop`): only
while the parts are built, with at least one part built. `parts.dropped` names
the first part left out (the count stays the plan's; `parts_last` is the one
before it, and the join takes it as the last); the tree goes onto
the last part kept, and step 2 checks the whole there; its session
(`<if:parts-dropped>` in `code.md`) strikes the left-out criteria, files them
as an issue and takes them off the issue's list. Once the whole is accepted,
leaving a part out is a replan's.

**The history names the part.** For a feature built in parts every row
`history_add` and `session_runs` write carries `part` — the part's number
while it is built, `whole` while the whole is checked and after the parts
are joined — with `part_branch` while a part is at work (`parts_about`,
`state_file.part_about`), and each new entry of `steps.<step>.runs` its
`part`; the played history (`_part_of`, `_parts_way`) and the costs place a
row by it: each part one pass of the parts map, the whole and the join on the
last part's pass; the feature's pull request and review on the detailed map.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
