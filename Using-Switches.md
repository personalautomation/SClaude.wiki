| variable | effect |
|---|---|
| `SCLAUDE_ENV` | the environment to use, instead of the remembered answer |
| `SCLAUDE_DEV` | your name, instead of `sclaude.developer` or the one from your git email |
| `SCLAUDE_NO_SYNC=1` | do not pull the latest sclaude before a command |
| `SCLAUDE_NO_RELOAD=1` | do not switch to newer sclaude code after a long session |
| `SCLAUDE_PANE=off` | run a session in the terminal you are in, never in a new tab |
| `SCLAUDE_PANE_FOCUS=follow` | let a session's new tab take the focus; by default it stays on the tab you were in |
| `SCLAUDE_PANE_WAIT` | how long to wait for a session's new tab to start before running it in place, in seconds (20) |
| `SCLAUDE_TERM=off` | do not record the terminal (recordings are kept 60 days) |
| `SCLAUDE_RETRO=off` | skip the retrospective |
| `SCLAUDE_FRICTION_ASK=on` | ask before putting proposed CLAUDE.md rules off to the monthly review (not asked when a change to sclaude is among them) |
| `SCLAUDE_FRICTION_CLASSIFY=off` | put proposed rules off as they come, without matching them to the classes already there and to CLAUDE.md |
| `SCLAUDE_DEV_IDLE` | how long an unused feature keeps running |
| `SCLAUDE_DOCKER_START=off` | never start Docker |
| `SCLAUDE_DOCKER_WAIT` | how long to wait for Docker to come up, in seconds (120) |
| `SCLAUDE_DOCKER_DESKTOP` | where Docker Desktop is, when it is somewhere unusual |
| `SCLAUDE_DB_WAIT` | how long a feature's own database may take to answer after its start reported a failure, in seconds (120) |
| `SCLAUDE_DB_LOCK_WAIT` | how long a feature's start waits for another start of the same feature to finish restarting, resetting or filling its database, in seconds (900) |
| `SCLAUDE_CHECKS_PERIOD` | how often `sclaude checks` reads the pull request's checks, in seconds (15) |
| `SCLAUDE_CLASSIFY_MODEL` | the model that matches proposed rules to the ones already put off (`haiku`) |
| `SCLAUDE_DEV_LOGIN_FILE` | the file whose first line is the address one-click sign-in uses, instead of `~/.claude/sclaude/dev-login` |

---

*Generated from [`docs/sclaude-guide.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude-guide.md); edit it there, then rebuild with `wiki/build.py`.*
