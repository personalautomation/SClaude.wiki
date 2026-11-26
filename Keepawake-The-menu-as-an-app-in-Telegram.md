**What the person starts is in the app; what the bot asks stays in the chat.**
With phone access on, "☰ Menu" (`setChatMenuButton`, set for the chat as well
as for the bot: the chat's own setting changes at once, the bot's only when a
chat is reopened) opens a Mini App served by the gate. The chat keeps the
bot's questions as buttons that become their answers, and a line, marked 📱,
of everything started from the app — in the feature's topic when it was about
a feature. What only showed something leaves nothing. With widgets on, the
chat's `/menu` gives the whole menu as a widget (above), phone access on or
off; with widgets off it gives the way to the app, or, without phone access,
what must work without it: the hold and turning access on. The command list
(`setMyCommands`) follows phone access.

**The page has no screens of its own** (`keepawake/webmenu.py`). A press is
handed to the chat's own `Handler.callback` as though it came from a menu
message with the id 0, and `PageBot` catches what the handler does to that
message: an edit becomes the page's next screen, a reply its note, a result
(`Handler.result`) both the screen and the chat's 📱 line. One handler for both,
so the app and the chat cannot disagree about what a button does. Where the two
must differ — a time typed into the page's own field instead of a second message
with a reply box, a docs section as a screen, a confirmation before access goes
off — `press` takes the action before the handler does, and `ON_PAGE` tells the
screens to leave out links that only work on the tailnet. Each screen has a line
under it saying what it is for (`HELP`).

**A screen that waits asks again by itself.** The bot's restart from the page
restarts another process than the gate that draws the page, and nothing tells
the page when it is done. So its answer names a `follow` action,
`restart_wait:<time pressed>`, which the page sends quietly every 1.5 s: the new
process takes `restart_page` off at start (`report_restart`), and the page then
shows "back online" with Settings under it; a minute without it (`RESTART_WAIT`)
says the bot is not back. A quiet call that hangs is given up after 8 s and one
that fails is tried again, up to twenty in a row — counted, since a page back
from the background has a stale clock — after which the page keeps the last
error and offers to check again. Any press cancels the wait.

**The gate** (`sclaude-proxy --gate`, on 127.0.0.1:3001 behind `tailscale
funnel` on :8443) lets in only the bot's owner. Every call of the menu carries
Telegram's signed `initData` and is checked by itself; a feature's page and
code-server (`/__code/`, its own paths under a prefix only the gate knows) are
reached with a cookie the gate signs once `initData` checked out. Telegram Web
shows a Mini App in a frame inside web.telegram.org, where a browser keeps no
`SameSite=Lax` cookie, so every cookie on the gate's way — its own and the
product's — is made `SameSite=None; Partitioned`: kept for that frame and keyed
to the site around it. What Lax did against a forged request the gate does
itself: a request another site made the browser send (`Sec-Fetch-Site`, or
`Origin` from an older browser) is refused, a plain link followed is not.

**The gate on new code.** The gate imports keepawake's menu and sclaude's
modules on first use, and the phone may keep the Mini App open for hours, so a
gate that lived through sclaude's update served the old menu beside modules
imported new. Started by its socket (`sclaude-gate.socket`), it looks every
`SCLAUDE_GATE_CODE_EVERY` seconds (30) at its own file, keepawake and
sclaude's library; once one changed, the new code compiles and imports in a
child, and no connection is open, it closes, and the socket starts it again on
the next connection, on the new code. The phone stays signed in: the cookie is
signed with the bot's token. On code that does not import it stays on the old
and says so; run by hand, with nothing to start it again, it never closes for
this. The main proxy, which loads neither, does not do it.

**Phone access waits for the address.** A funnel just turned on is not reachable
at once: while it was off its name left public DNS, and it comes back only after
minutes (five, once). A phone that asks too early is told the name does not
exist and keeps that answer five minutes more. So `gate_origin` counts the
funnel only once the name is published — asked of the zone's own nameserver,
which keeps no answer, with DNS over HTTPS when that fails, and the system's
resolver only when DNS over HTTPS cannot be reached at all (some networks
block every such service by name; asked otherwise, the network's resolver
would keep "no such name" for a phone on the same Wi-Fi; a tailnet address it
gives is left out, as it reaches the node and not the relay) — and until then
nothing offers the app. The bot says it is waiting (`phone_wait`) and turns that
message into "phone access is on" when it is ready; past fifteen minutes it
offers the app anyway and logs why. The loop (`check_phone`) notices every
change, made from the chat, the app (another process) or the terminal, and
redraws what offers the app: the Menu button, the commands, the menu screens
and the cards in the topics. The probe itself — DNS, then a TLS request through
the relay, up to some fifteen seconds — runs in a thread (`PROBE`), so presses
are not held behind it; the loop leaves its answer in the state
(`published`), where the gate, another process, reads it rather than keep a
first answer of its own for life. The fifteen minutes count from the wait the
chat showed, or, for access turned on from the terminal, from the loop's first
look that found the name unreachable.

**The page stands on a feature.** Opened from a topic (`?f=`), the app's
Sclaude, Chrome and Code-server are that feature's (`home_feature`); opened by
the Menu button, which is one for the whole chat and tells the page nothing of
the topic it was pressed in, it stands on nothing and asks which feature first
(`home_pick`): a guess — the feature sclaude worked on last — showed one
feature's card from another's topic. The feature's actions are sclaude's own question
(`sclaude actions`): the page shows it with its buttons and answers it through
the channel (`answer_page`), naming the question it answers so an answer cannot
land on the next one; options are grouped by where they lead (`ACT_*`). A
feature at work — a session in any state but idle, an orchestrator waiting on a
question, or sclaude running a regression for it, proved by the live sclaude
that runs it — its pid in the state, or the regression queue's holder note
(`feature_busy`, `regression_alive`; a guess by time alone, as the
card may show, stops nothing) — gets no second orchestrator from Continue or the
actions, in the chat or on the page.

**Cards follow their session.** A topic's card is a message drawn once, so the
loop looks once a minute (`check_card_states`) at each card's session and
redraws the card when its state changed from the one it shows (`card_state` in
the record, written wherever a card is drawn), or where the feature stands did
(`card_place`, `feature_place`: the step, and past the steps the session after
them whose run is open). Past the steps the session is that open run's
(`after_open`), not the first conversation live in the worktree: the
epilogue's stays open beside the retrospective's; a regression's fix session
sclaude has open (`fix_open`) comes before the step's conversation left idle
beside it, and of two sessions live in the worktree the one at work. A session
idle within a minute of its run's start (`FRESH_START`) reads as working: its
first prompt is on its way. With no session at work, the card says what
sclaude itself does (`sclaude_busy`, "🔵 sclaude is working: …") instead of
"no session" or "idle": the caption of the process its widget shows while a
process that printed for it lives (`notes/process.json`), else a regression
running by the state while a live sclaude proves it (`regression_alive`: the
run's own pid, `regression.<stage>.pid`, or the regression queue's holder note
naming the feature and stage, its pid running sclaude), else the local review running by the state (believed three hours, as
the process map believes it), else a question the orchestrator asks. A demo's
recording (`demo_refresh`, a part's demo) has a session of its own in the
worktree, and while its run is open (`demo_open`) the card says "recording the
demo" rather than taking it for the step's conversation. Those words are part
of what the card is compared by (`card_status`), so the card changes when
that work starts and ends. One `claude agents` answer serves
the whole pass; when Claude Code does not answer, nothing is redrawn. The
minutes left of the session's prompt cache (`cache_left`, the status line's
reckoning) are on the page only, drawn at each press.

**A feature going is gone for the menus.** `stop_dev` marks the worktree
`closing` before git spends a minute deleting it; the menus leave such a
feature out (`CLOSING_MARK`). A question still waiting about a feature that
another process has ended sees the end mark (`ask_ended_mark`), withdraws and
ends its sclaude: an open question would keep the bot from deleting the topic.

**Off unless asked for.** Tailscale keeps a funnel across reboots, and a door to
the internet nobody remembers opening is one to close: at start the bot turns
phone access off if it was turned on before the machine started (`phone_on_at`
against the kernel's boot time). A restart of the bot alone leaves it as it was.

**A press starts `sclaude` in a tab on the laptop.** ✨ New feature, ▶️ and
⚙️ on a feature's card, and 🛠 Workshop in the menu (`sclaude workshop`, run
from sclaude's checkout: a session that changes sclaude) run `sclaude` as if
it were typed into the laptop's terminal: `start_sclaude` opens a tab of Windows Terminal that runs it and
stays on a shell when it ends. The service has no Windows directories on its
PATH and no WSL variables, so `wt.exe` is the signed-in user's, from the
`%LOCALAPPDATA%` that `cmd.exe` reports, and the distribution is named by
`wslpath -w /`; found once, that is kept for the bot's run. The tab counts as
opened when it has taken its script (the script's first line removes it),
within ten seconds, on a thread of its own so the chat's loop never waits for
it; the page waits for the question that follows (the actions list) that much
longer. The step has its terminal there, its
Claude session reaches the phone over Remote Control, and its questions come
to the chat as ever; `SCLAUDE_FROM_PHONE` turns the arrow-key lists into those
questions. Off WSL, with no Windows Terminal, or a tab that never took its
script, it starts in the background as before, where a step is refused for
want of a terminal.

**A new feature on the page is the terminal's picker.** Without a terminal
`sclaude new` asks only for a name, so the chat's "✨ New feature" starts it
at once. The page draws what `pick_start` draws instead — the open issues from
`issue_list.py`, one's own first, the blockers before the labels (the board
status the terminal shows after them is left out) — then the
issue with its blockers and the branch name it suggests in a field, or a name
with a tick for its issue, and starts `sclaude new --issue <n> --blocked-ok
<branch>` or `--create-issue`/`--no-issue <name>`: the answers go with the
command and the chat is asked nothing again. A name that sclaude would die on
(no Latin letter, a branch or directory that exists) is refused on the page.
The list is reused for two minutes, so the issue's screen and the start do not
wait for GitHub again.

**The project's config.** 🧩 on a repository's screen is `sclaude config`: the
sections of `.sclaude/config.json` with their summary and the explanation from
`config.example.json` (both through `config_menu.py`, as the terminal reads
them). The ones with choices are set through `sclaude config set`, so that what
a choice implies — `review_actions_sync` — happens as at the terminal; the rest
are shown. A choice is this machine's (`.sclaude/local/config.json`, outside
git, over the committed file — `effective` and `overrides` in
`config_menu.py`): 📌 marks one on the list, and its screen says what the
project recommends. It is in the chat's handler, so the chat and the page have it alike.

**A new feature has its topic from the start.** "✨ New feature" opens a topic
at once, so the questions about the name already go there (`new_feature_topic`);
when a worktree appears that is newer than the topic, the topic is that
feature's and is renamed for it. One left unclaimed for twelve hours is deleted.

---

*Generated from [`docs/keepawake.md`](https://github.com/personalautomation/SClaude/blob/main/docs/keepawake.md); edit it there, then rebuild with `wiki/build.py`.*
