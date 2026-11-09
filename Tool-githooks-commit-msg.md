Refuses a commit whose `Requirement:` footers would not survive as git
trailers. Git only treats the last paragraph of a message as trailers, and only
if every line in it is one; a stray blank line, or a missing one, silently drops
them — and with them the QA section of the pull request the `pr` skill builds.
The hook asks git itself what it will see, and compares.

`install.sh` points this repository at it through `core.hooksPath`.

---

*Generated from [`docs/tools.md`](https://github.com/personalautomation/SClaude/blob/main/docs/tools.md); edit it there, then rebuild with `wiki/build.py`.*
