Installed with `./install.sh --extras`, under WSL only.

The daily update of the tooling in WSL2: apt, nvm and Node, global npm packages,
Claude Code and its plugins, Playwright's Chromium, code-server.

It also reports outdated dependencies, without touching them, for the products
sclaude drives on this machine, the project you run it from (a feature's
worktree counts as its product) and any path listed in
`~/.config/sclaude/projects` (one per line, for projects the first two do not
find). A package nested in a project with a lockfile of its own — an
extension, a companion app — that is not one of the root's workspaces is
reported as its own block, `<project>/<folder>`; in a git checkout only a
package git tracks counts, and one never installed (no `node_modules`) is
listed as not installed rather than compared; its audit still runs where
it has a `package-lock.json` (npm audits no other lockfile). A version the project's `.github/dependabot.yml` ignores on purpose — a
major held back, in an npm entry for that package's folder — is marked
`held (dependabot ignore)` and does not count as waiting.

After the caches it frees disk space that regenerates by itself, and says how
much each part freed: Docker's dangling images and build cache older than 30
days (volumes and tagged images stay), the npm cache, the pnpm store and the uv
cache where those are installed, and apt's unneeded packages and downloads where
`sudo` asks no password. Each part but apt's has a time limit; the uv cache is
skipped when its prune does not finish in time, as while another uv runs (a
uvx MCP server, say). `~/.cache/huggingface` is never touched. Space freed
inside WSL does not shrink the Windows virtual disk; from Windows,
`wsl --manage <distribution> --set-sparse true` gives it back, and the run says
so when it freed something.

Local Supabase images are kept at the versions the Supabase CLI and production
use, and unused old ones are cleaned up. On the Windows side it only reports — a
newer WSL, applications `winget upgrade` lists — because updating those from
inside WSL would shut WSL down or need elevation.

A Node that does not start — a major that needs a system library WSL leaves
out, as Node 26 needs `libatomic1` — is named with the `sudo apt install` that
fixes it. When it is the node the run uses — the default follows `lts/*`,
which nvm moves to a new LTS as soon as it unpacks it — the steps that need
node are skipped rather than failing one by one. The fix is that package, not
the older version.
`sclaude doctor` names the same gap.

It runs every day at 10:00 (and catches up after a missed day). Logs are in
`~/.local/state/wsl-update/`.

```bash
wsl-update                                  # run it now, in the terminal
wsl-update free_disk report_projects        # only these steps (an unknown name lists them)
systemctl --user status wsl-update.timer
journalctl --user -u wsl-update.service
```

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
