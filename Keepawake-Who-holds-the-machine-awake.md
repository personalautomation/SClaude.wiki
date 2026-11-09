**Holders come in two kinds, and the difference is what they prove.**

*Hard* ones mean a person is at the machine right now: a live SSH session, an
open code-server tab, traffic going through the tailnet. Sleep does not come at
all, the timer is not counted with them, and no questions are asked.

*Soft* ones mean work is going on but there may be nobody around: a busy
`claude`, a running dev server, a running code-server service. They give an hour,
and half an hour before the end the bot asks whether to extend.

**Soft ones divide in two again, and that is not a formality.** `claude`,
`sclaude` and VS Code prove work: the transcript, the step's state and the edit
journal grow because somebody — a person or an agent — is doing something. The
dev server and the code-server service prove only their own existence: the dev
server's log grows from the requests of a forgotten open tab (an HMR reconnect,
the page polling its own API), and the service is alive simply because it was
switched on once. Their sign never goes out, so the deadline moved an hour
forward every minute: the laptop did not sleep for days, the "it will sleep in
half an hour" warning never had time to reach the threshold, and the question
about forgotten holders is asked only about hard ones. Such holders now hold only
when there is somebody alive at the machine — recent input in a terminal or a
code-server tab, or noticeable load. This does not lose the person: at the laptop
itself Windows does not sleep because of the mouse and keyboard, while from a
phone the hard holders hold — tailnet traffic, an SSH session, a code-server tab.
Tailnet traffic is a peer Tailscale reports Active, funnel's ingress relays
(`tag:ingress`) excepted: they carry the menu app and the bot's own checks, and
counted they held the laptop for as long as the app was open anywhere.

With nobody there, Windows sleeps by its own settings.

Extending does not accumulate: while a single holder is alive, the deadline is
always "an hour from now". Otherwise three short connections would leave the
laptop awake for three hours after all of them had closed.

Once an hour, if hard holders are holding while there are no traces of work — an
hour without a single keystroke and an unoccupied machine — the bot asks whether
a session has been forgotten and offers to stop the services or to sleep.

**"An hour without a single keystroke" is counted by both of a terminal's
stamps.** A tty has two, and neither can be trusted on its own: `mtime` is moved
by a program's **output**, so a forgotten tab with `tail -f` or a dev server
prints into the void and looks like work — because of which the question about a
forgotten session was never asked at all, in exactly the case it was created for.
`atime` is moved by reading from the terminal, that is by what a person typed,
but an automaton feeding input into a pty moves it too. So the smaller of the
stamps is taken: nobody is there only when both are silent. This does not lose a
live session — what is typed moves `atime`, and the shell's echo immediately
moves `mtime`, so for a person at work both are fresh at once. The rule does not
extend to code-server's heartbeat: that is an ordinary file, and `mtime` there
means exactly what it says.

---

*Generated from [`docs/keepawake.md`](https://github.com/personalautomation/SClaude/blob/main/docs/keepawake.md); edit it there, then rebuild with `wiki/build.py`.*
