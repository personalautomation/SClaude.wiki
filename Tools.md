The reference for the developer installing and running them. The
repository holds machine-level Claude Code helper scripts and skills, not tied
to any project: they live here, symlinked into `~/.local/bin` and
`~/.claude/skills`.

| tool | what it is for |
|---|---|
| [`sclaude`](Using-sclaude) | runs a feature from issue to production with Claude doing the work and a person making the decisions |
| [`skills/pr`](Tool-skills-pr) | a `/pr` skill: opens a pull request the way the team does it |
| [`skills/sreview`](Tool-skills-sreview) | a `/sreview` skill: review and fix in iterations until the review finds nothing substantive |
| [`skills/scontrib`](Tool-skills-scontrib) | a `/scontrib` skill: an outside contributor's pull request checked, finished, reviewed and merged with them as its author |
| [`skills/sdemo`](Tool-skills-sdemo) | a `/sdemo` skill: a recorded demo of a feature — clicked through as its users, with captions on what to look at, a step to take over from — or `live` in chrome-debug, or plain signed-in links; `/sdemo ac` by its acceptance criteria |
| [`skills/isleep`](Tool-skills-isleep) | an `/isleep` skill: night mode — Claude carries on alone, decides instead of asking, and reports in the morning |
| [`vault`](Setup#keeping-a-products-keys-outside-your-user-a-preview) | a preview: a product's hosting and database keys kept by a user of their own — on this machine or a vault host — or in its GitHub Actions, out of reach of anything that runs as you |
| [`sclaude-proxy`](Tool-bin-sclaude-proxy) | one address per feature: `http://<feature>.localhost:3000` |
| [`chrome-debug`](Tool-bin-chrome-debug) | the Chrome that Claude drives to check its work |
| [`wsl-update`](Tool-bin-wsl-update) | the daily update of the tooling in WSL |
| [`keepawake`](Tool-bin-keepawake) | keeps the laptop awake while work goes on, and a Telegram bot to drive it all from a phone |
| [`statusline.py`](Tool-statusline-py) | Claude Code's status line |
| [`githooks/commit-msg`](Tool-githooks-commit-msg) | refuses a commit whose requirement footers would be lost |

How the parts work inside, and why they were built that way, is in
[`docs/sclaude.md`](Inside-sclaude) and [`docs/keepawake.md`](Inside-keepawake).
sclaude's cycle drawn as BPMN — every lane, every way back, every command and
where it leads, interactive and printable — is
[`docs/presentations/bpmn_diagrams.html`](https://sclaude.dev/presentations/bpmn_diagrams.html),
one page, [on GitHub Pages](https://sclaude.dev/presentations/bpmn_diagrams.html) or from a checkout.

## Pages

- [skills/pr](Tool-skills-pr)
- [skills/sreview](Tool-skills-sreview)
- [skills/scontrib](Tool-skills-scontrib)
- [skills/sdemo](Tool-skills-sdemo)
- [skills/isleep](Tool-skills-isleep)
- [bin/sclaude-proxy](Tool-bin-sclaude-proxy)
- [bin/chrome-debug](Tool-bin-chrome-debug)
- [bin/wsl-update](Tool-bin-wsl-update)
- [bin/keepawake](Tool-bin-keepawake)
- [statusline.py](Tool-statusline-py)
- [githooks/commit-msg](Tool-githooks-commit-msg)

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
