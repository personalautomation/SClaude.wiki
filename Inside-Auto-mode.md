`sclaude auto` (`sclaude/lib/commands/auto_run.sh`) runs the issues one after
another in the process it was started in: each feature goes through `cmd_new`
and the whole cycle as if typed, and the loop takes the next issue when the
cycle returns. Its record, `.git/sclaude/auto.json`, holds the queue, the
feature at work, the features finished and waiting for the clean-up, and the
stop asked for; it names the process by its pid and start time, so a sclaude
run inside one of the sessions — another process — is not the run, and a code
reload (`exec`, same pid) still is.

**The queue** (`sclaude/lib/github/auto_queue.py`): the formal links are law —
`blockedBy` orders, open sub-issues make an epic that is not taken, an issue a
feature in progress works on or one blocked by an issue nobody here takes is
left out. A headless `claude -p` session reads the rest and answers
`{"order": [...], "skip": [...]}`; the answer is mended against the links
(`mend`: at each place the first wanted issue whose blockers are placed), a
skip takes its dependants with it, and with no answer the order is one's own
first, then the oldest. Before each issue the queue is read against GitHub
again: a closed issue or one still blocked is passed.

**The gates** answer themselves while `auto_gates` is true — this process is
the run and a feature is at work, not while the clean-up runs:
`project_ship_mode` (`ask` → `auto`), `project_flow_mode` (`qa`, `merge` →
`auto`), `review_go_on`, `friction_hold` at every step. Step 1's plan is taken
by the session's watcher (`session_watch_start`): `session_end.py plan-open`
says a plan put up since the launch waits in its dialog, and the watcher writes
`next-auto`, the word [n] writes as `next`; `session_ended` reads it as auto
mode's approval and `capture_plan` takes the open call. Claude Code gives no
hook that answers the plan dialog — a `PermissionRequest` or `PreToolUse`
`allow` on `ExitPlanMode` still shows it — so the plan is taken as the key
takes it. Step 2's prompt gets `<if:auto-run>` with `<if:asks-accept>` off and
ends on its marker; `session_ended` marks the work taken by sclaude ("auto
mode") and `after_step` goes on to the regression.

**The end of a cycle** goes through `cycle_end_done`: `cmd_done` outside auto
mode, and inside it `auto_finished` — the feature into the record, its server
and database stopped, the tree kept. `auto_end` offers their clean-up once.

**The stops**: `feature` and `rebuild` are read by the loop between features;
`step` by `stop_asked`, the same place [N] stops, which marks it `stepped` so
the run ends saying so; [a] in sclaude's tab asks `feature` when no stop is
asked, and takes back any stop asked, its own or another terminal's. A read
and a write of the stop that another writer must not come between go through
`aq rec … cas`.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
