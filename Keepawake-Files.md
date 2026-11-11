| File | What is in it |
| --- | --- |
| `bin/keepawake` | the holder detector, `status`, manual extension |
| `keepawake/state.py` | the state under `flock`, atomic writes, the "should we hold" decision |
| `keepawake/telegramd.py` | the bot's process: the environment, the loop, the periodic checks; when its own code or sclaude's library changes and the new code imports, it runs itself again in place (the sclaude runs it started live on) |
| `keepawake/botapi.py` | Telegram's Bot API client with its retries, and the bot's profile |
| `keepawake/handling.py` | what the person sends: commands, typed text, button presses |
| `keepawake/menus.py` | the menu in the chat, its keyboards and the anchor message |
| `keepawake/holding.py` | the awake screen: extending and releasing the hold |
| `keepawake/status_report.py` | the status screen: what holds the machine and why |
| `keepawake/sleep_warning.py` | the warning before sleep, forgotten hard holders, the phone after a boot |
| `keepawake/processes.py` | a process sclaude runs as a widget in its feature's topic: its lines go into it, one message when it ends |
| `keepawake/widgets.py`, `keepawake/widget_html/` | HTML widgets (Bot API 10.4): the templates, their state within Telegram's 1024 bytes, the switch between them and plain messages |
| `keepawake/asks.py` | sclaude's questions on the phone and what becomes of their messages |
| `keepawake/topics.py` | a topic per feature: its record, naming it, deleting it with the feature |
| `keepawake/card_view.py` | the feature's card in its topic |
| `keepawake/sessions.py` | the steps' sessions: which claude runs where, the list of features |
| `keepawake/repos.py` | the repositories the bot knows and their features |
| `keepawake/project_config.py` | the project's config on the phone |
| `keepawake/phone_access.py` | the phone's way in: tailscale serve and funnel, the gate |
| `keepawake/services.py` | Chrome's debugging port, code-server, the features' dev servers |
| `keepawake/shell.py` | running commands: the PATH a unit lacks, the one wrapper |
| `keepawake/i18n.py` | the bot's strings in Russian and English |
| `keepawake/docs.py` | the docs the bot prints on a button |
| `bin/code-server-start` | opens the repository chosen in the bot |
| `bin/code-server-proxy` | the localhost forward, address from code-server's config |
| `windows/KeepAwake.ps1` | `SetThreadExecutionState` and the polling loop on the Windows side |
| `windows/KeepAwake.vbs` | a hidden manual start, should it be needed |
| `bin/keepawake-windows` | starts and stops the Windows side from WSL |
| `systemd/keepawake.timer` | the minute-by-minute polling of holders |
| `systemd/keepawake-telegram.service` | the bot's daemon |
| `systemd/code-server.service` | VS Code in the browser, tailnet only, on demand |
| `systemd/code-server-local.socket` | the same server for the Windows browser |

---

*Generated from [`docs/keepawake.md`](https://github.com/personalautomation/SClaude/blob/main/docs/keepawake.md); edit it there, then rebuild with `wiki/build.py`.*
