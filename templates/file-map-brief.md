# Brief template — large-file task (slothread)

Order is cache discipline: static first, volatile last, same
section order every dispatch, boilerplate verbatim. Dispatcher
fills the file map from a quick anchor scan
(`rg -n "function |const [A-Za-z]+ ?=|id=|<!--" file`) before
dispatch. Max 3 skills per brief.

```text
Skill: slothread (file map + bounded reading + minimal-diff)
<other stable project facts, verbatim across dispatches>

File map (starting point, not authority; anchors lexical-exact):
- <path> anchors: <fn/id ~line-range>; entry: <...>
- DO NOT read: <similar-looking regions by exact name>

Objective: <one sentence>
Scope: <files allowed to change; everything else read-only>
Effort cap: max 6 reads/searches before first edit; cannot locate
-> stop and report. Escalate [NEEDS DECISION] / NOT_FOUND, never
invent.
Proof: <test command>, report "N passed, M failed" + failures
file:line; verify from git diff hunks; truncation carries
re-fetch pointer.
Return format (hard cap ~30 lines):
STATUS / CHANGED (anchor+range) / DIFFSTAT / VERIFY (cmd->exit->
tail<=5, full log path) / DECISIONS / BLOCKERS-NEXT

Goal restated: <objective + done-criteria>
Volatile: <date, rev, IDs — tail only>
```
