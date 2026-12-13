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
Effort cap: exploration budget is a checkpoint, not a hard stop:
max 6 code slices/searches before first edit (skill reads do not
count); owner located -> targeted widening + report why; owner not
located -> stop and report. Anchor intent: <what each quoted anchor points at; unique near-match at that anchor = intended target, report stale text>. Escalate [NEEDS DECISION] / NOT_FOUND, never
invent. Batch independent reads/searches into one turn.
Proof packet (dispatcher owns proof; environment, do not
rediscover): work dir <...>, original tree <...>, acceptance
<where>, success = <exact output + exit 0>. After your last edit
run exactly ONE compound command, then report:
<check1> && <check2> && echo OK; rg -n <anchor> <files> | head;
diff -qr <orig> <dir> | head
No separate orientation/grep-log/diff/test-authoring turns. Only
on failure: read failing lines, fix, rerun the same command once.
State what remains unverified.
Return format (hard cap ~30 lines):
STATUS / CHANGED (anchor+range) / DIFFSTAT / VERIFY (cmd->exit->
tail<=5, full log path) / DECISIONS / BLOCKERS-NEXT

Goal restated: <objective + done-criteria>
Volatile: <date, rev, IDs — tail only>
```
