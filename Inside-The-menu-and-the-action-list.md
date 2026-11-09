**The menu is driven with arrow keys, and a checkbox stands below the feature
list.** Cleared, Enter on a feature continues its current step, as it always
did. Set (with the space bar), Enter opens the list of everything that can be
done with that feature: the same commands as above, but without having to
remember their names.

That is how "drop the feature" left the top list. An action among features was
doubly out of place: first, it is not a feature; second, every subsequent action
would have to be added there too, and the menu would drown. The top list is now
features only, and everything else lives behind the checkbox.

The action list shows only what applies: "what is new in the PR" does not appear
while there is no PR, nor does "clean up after the merge" until the review has
been through. The hints next to the items carry gathered facts — how far the
branch has fallen behind `main`, how many entries are in the friction log, which
tree the dev server was started from — so the list answers questions rather than
asking them.

With no terminal there are no arrow keys either: from a phone the same list
arrives as buttons, one per item. The items' labels go into the question's
channel along with the form, and the bot draws them labelled rather than as the
digits "1 2 3": among the items there is sometimes "drop the feature", and there
is nothing to press blindly there. The numbered list above labelled buttons is
removed in doing so — it would repeat them — while the lines that explain the
question stay.

Started by a press on the phone, `sclaude` runs in a tab on the laptop (the
bot's `start_sclaude`) with `SCLAUDE_FROM_PHONE=1`: the tab is a terminal, but
the person is on the phone, so the lists and the branch name's edited line give
way to the numbered `ask` as they do with no terminal (`person_at_terminal`); a
question meant for the terminal alone (`ask` with no channel: a workshop list
too long for the phone) is unanswered there, as with no terminal, and the
machine's update question waits for a start typed at one. The tab does not
make the person present to the bot: a question from it always rings
(`from_phone` in keepawake/asks.py reads `SCLAUDE_FROM_PHONE` in the asker's
environment — a new tab's `atime` would read as typing), and `sclaude new`'s
questions go to the feature's new topic as from no terminal.

A question answered in words — "What is not working?" — waits on the channel
and the terminal at once, by turns of `ASK_POLL`, and a read with a time limit
has no line editing: readline drops what was typed when its time runs out.
So the wait takes only the first key, and the line is then read with readline,
that key already in it and no limit: the arrows move the cursor, and the
answer from the phone is no longer taken once somebody has begun to type at
the laptop. An arrow pressed before any text is dropped whole. The feature's
end is still watched while the line is typed, by a subshell beside readline:
a key pressed by someone who then left does not hold the process once the
feature is ended from the bot.

**The checkbox does not carry over into the chat: an inline keyboard has neither
a space bar nor a state that would survive a press.** What it does have is the
row's width, and the two purposes lay themselves out along it side by side with
no mode at all: in the feature list a feature's row is two buttons — the wide one
drives the step, the narrow one (⚙️) opens the list of actions on the same
feature.

```
┌───────────────────────┬───────────────────┐
│ 12-sample-one-and-…   │        ⚙️         │
└───────────────────────┴───────────────────┘
   └─ drives the step        └─ the action list
```

Buttons in a row always share its width evenly: the Bot API has no notion of a
button's width at all, and there is no making the cog narrow. Three cells instead
of two would give 2/3 and 1/3, but the feature's name would have to be cut in
half between two identical buttons — which would read as two different ones
leading to the same place. So it is split in half, and the name is trimmed to
forty characters so that half a row holds it.

Above the buttons is one line: the repository's name and the number of features.
There is deliberately no `sclaude status` table below it: a feature's name and
step stand on the buttons themselves, there is nothing on a phone to open a
worktree path with, and the branch breakdown is about branches without features,
that is about exactly what is not in this list.

The feature's card stopped being a stop along the way after that — but it has not
gone anywhere: both handlers end with it, showing the outcome, and it also stands
above the action list when that is opened with the cog. A link to the issue and
the PR, the step, the worktree, the session's state — all of it is needed exactly
where one chooses what to do with the feature.

The orchestrator cannot assemble the card: half of it — whether the step's
session is alive — is known to the bot rather than to it. So it does not assemble
but names: a `feature` field with the feature's name is put into the question,
and the bot builds the card from it. The mark lives until the next question and
is cleared with it — the following questions ("remove the worktree?", "merge main
in?") are not about the feature as a whole but about what the human is confirming
right now, and a card above them would be out of place.

In the terminal a line with the issue's and the PR's numbers is printed above the
same list: there is no card there, and half the list's items are about precisely
those.

---

*Generated from [`docs/sclaude.md`](https://github.com/personalautomation/SClaude/blob/main/docs/sclaude.md); edit it there, then rebuild with `wiki/build.py`.*
