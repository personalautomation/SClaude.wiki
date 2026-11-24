| what | for | where | in git | uploaded by a deploy |
|---|---|---|---|---|
| `.sclaude/config.json` | what the product is, and the settings it recommends | the product | yes | no harm if it is |
| `.sclaude/local/config.json` | the settings you chose in `sclaude config` or the bot, over the recommended ones | the product's main checkout | never | never |
| `.sclaude/team/`, `.sclaude/people/<name>/` | rules, prompt additions, deferred findings | the product | yes | no harm if it is |
| `.sclaude/local/feature/` | one feature's working state: the plan, logs, its database settings | the feature's worktree | never | never |
| `.sclaude/local/demo/` | the feature's recorded demos: videos, steps, the page | the feature's worktree | never | never |
| `.sclaude/local/terminal/` | terminal recordings the retrospective reads | the product's main checkout | never | never |
| `.sclaude/local/retro-declined.md` | the proposals you turned down at a retrospective, never offered again — written only on your word, one line each | the product's main checkout (a retrospective's copy in its feature's tree) | never | never |
| `.sclaude/local/dora/` | the product's DORA page and what it was built from | the product's main checkout | never | never |
| `.vercelignore` | keeps `.env*` and sclaude's files out of a deploy | each tree sclaude deploys | no, unless the product tracks its own | — |
| `~/.claude/sclaude/` | your cycle records, remembered choices, running dev servers | your home | never | — |
| `~/.config/sclaude/` | this machine's settings | your home | never | — |
| comments, labels, board moves, `Sclaude-Session` commit trailers | the feature's story where the team reads it | the product's GitHub and history | the trailers | — |

The cycle records are one JSON line per feature in `~/.claude/sclaude/cycles.jsonl`,
readable with `jq`:

```bash
jq -s '[.[] | select(.outcome == "done") | .steps.code.seconds] | add / length' \
  ~/.claude/sclaude/cycles.jsonl
```

---

*Generated from [`docs/sclaude-guide.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude-guide.md); edit it there, then rebuild with `wiki/build.py`.*
