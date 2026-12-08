A product's own keys for its hosting (`secrets` in its config) reach
sclaude's deploys, migrations and rollbacks through `secrets_export`
(`core/project.sh`), each in its own subshell, and a session through
`sclaude vercel|supabase` (`core/key_broker.py`). The broker reads the
session's step from the environment sclaude started its claude with
(`SCLAUDE_STEP_KIND`, set by `claude_launch` from the step's hook arguments).
Nothing the session runs can change that environment. The step decides what
the broker does with the call:

- a read on its list runs with any key, and the session gets the output alone;
- shipping is refused, and on Vercel so is every command but a read;
- a Supabase command on the local stack runs as it is, without a key;
- anything else runs with a key handed over: a read-only one for a step that
  only reads, never a stronger one; for a step that writes, the weakest key
  that covers the call.

A sclaude session whose step cannot be read (step 1 has no step hook, or the
broker cannot find its claude) only reads.

A refusal, a key stronger than the call asked for, and a session's plain
`vercel` or `supabase` call past the broker (noted by the command hook, not
refused) go to the friction log, whose review learns from them what the list
lacks. Like the hook, the broker guards against accidents: until a sandbox
keeps the secrets file from sessions, a session set on it can read the file.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
