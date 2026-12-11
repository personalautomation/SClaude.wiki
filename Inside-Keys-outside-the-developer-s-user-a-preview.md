A product whose config names `secrets.via` keeps its keys in a vault or in
its GitHub Actions ([setup](Setup#keeping-a-products-keys-outside-your-user-a-preview)).
sclaude then asks for an operation of one table (`vault/operations.json`) by
name, through one seam, `core/secret_ops.py`, and never holds a value. Every
change on the user's side sits behind its one test, `has_via`: without `via`
the broker, `secrets_export` and doctor take the paths they always took.

**Why "check sclaude's hash, then let it read" cannot hold.** The design that
comes to mind first — compare the checkout with the repository and release
the keys on a match, or encrypt them under a key derived from the code's
hash — fails for reasons no hash fixes:

- *Who compares?* A check that runs as the developer's user is itself code
  the attacker can replace, and a key derived from the hash of public code
  can be derived by anybody.
- *What is compared is not what runs.* sclaude is bash and Python; between
  the check and the use stand `PATH`, `PYTHONPATH`, `LD_PRELOAD`, git's
  config and hooks, the shell's start-up files and `ptrace` — all the same
  user's. A verified file is not a verified process.
- *After release the value sits in a process of that user*, where every
  other process of that user can reach it.

Systems that do bind a secret to unmodified code rely on a measurer the
attacker cannot touch: the kernel checking a code signature, a TPM measuring
the boot, or plain privilege separation — the trusted code owned by root and
run as another user. With root trusted, the last is enough, so the part of
sclaude that touches values leaves the developer's user: a small program
owned by root and run as `sclaude-vault` (on this machine through `sudo`, on
a vault host through an ssh forced command), or the workflow on the
product's protected branch. Root's ownership, or the branch's protection,
keeps it unmodified; a signature that root checks at install time ties the
vault to this repository's releases (`.github/release.py` signs the archive,
`vault-admin install` verifies it and refuses an older version); a product's
workflow takes sclaude's code by a full commit sha (`SCLAUDE_REF`), every
action by its sha, and the Vercel CLI from the lockfile in
`vault/tools/vercel/` with no install script run. The rest of sclaude never
holds a value, so its integrity is no longer a condition of the keys' safety.
A local vault may still compare the checkout with `origin/main` and say what
differs — as evidence, never as the gate.

**What it guarantees.**

- *Values.* No process of the developer's user — a session, a package's
  install script, an edited sclaude — can read a key in the vault or in a
  GitHub environment.
- *Operations.* What that user can cause with the keys is a closed table:
  listed reads; writes within dev and preview; production only for what the
  protected branch holds, optionally behind a person's approval.

**What is not a boundary yet.** Which step may read and which may ship: a
session and the orchestrator are the same OS user, and the vault cannot tell
them apart. Those rights stay in the key broker, as protection against
accidents, until sessions run in a sandbox that reaches neither `sudo` nor
the ssh key. Also outside it: the product's own dev `.env.local`, a value a
provider prints back, and root.

**The two rules** both sides keep, and a review of either checks first:

- *Targets come from the trusted side* — the Vercel project and each
  environment's database come from the vault's policy or the environment's
  variables, never from a file in the tree (`.vercel/project.json` is not
  read for them).
- *A step that holds a key above its scope runs no product code.* A preview
  deploy uploads the feature's tree as data and runs none of its scripts:
  Vercel's token is per project, not per environment, so this rule is what
  keeps a preview from being a way to production.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
