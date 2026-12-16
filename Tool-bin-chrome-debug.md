Starts Chrome (Playwright's build) with the debugging port Claude Code's
chrome-devtools tools connect to. Under WSLg it also puts the window back on
the right monitor.

```bash
chrome-debug                     # bring the window forward, opening it if needed
chrome-debug http://localhost:3000/some/page   # the same, and go to that page
chrome-debug --stop              # close it
chrome-debug --keep              # skip the restart a misplaced window would need
chrome-debug --tab http://a.localhost:3000/   # open a background tab, leave the window alone
chrome-debug --window URL...     # a new window with cookies of its own, the URLs as its tabs; prints its id
chrome-debug --close-window ID   # close such a window, its cookies with it
```

`CHROME_DEBUG_PORT` (9222) and `CHROME_DEBUG_PROFILE` change the port and the
profile. The log is at `~/.cache/chrome-devtools-mcp/chrome.log`.

On a kernel that keeps unprivileged user namespaces from programs without an
AppArmor profile (Ubuntu 23.10 and later), Chrome exits at once with "No usable
sandbox". `chrome-debug` says so and names the two fixes, both the machine's: an
AppArmor profile for that Chrome, which it prints ready to save, with the
command that loads it (for Playwright's Chrome it trusts whatever runs from
that path, which your own user can write to), or `sudo sysctl -w
kernel.apparmor_restrict_unprivileged_userns=0`, which lifts the restriction for
every program on the machine. It never starts Chrome with `--no-sandbox`.

You rarely need it by hand: sclaude opens the feature in a background tab before
each step, without pulling the window in front of whatever you are looking at.
When it has to start Chrome and `chrome-debug` fails, sclaude's terminal (and
the feature's topic) shows what `chrome-debug` said — the sandbox's two fixes,
or that no browser is installed — before the step starts without a browser.

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
