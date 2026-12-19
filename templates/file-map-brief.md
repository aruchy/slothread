# Brief template — slothread dispatch

Order is cache discipline: static first, volatile last
(boilerplate verbatim -> stable project facts -> map/direct row
-> task -> date/rev/IDs at the tail), same section order every
dispatch; paraphrasing destroys the cached prefix. Corrections
and revision deltas append, never rewrite/resend the brief.
Fixed skill/tool set per session, max 3 skills per brief, no
toggling mid-run. Measure tokens-per-accepted-task and
cache-priced cost, not tokens per request. Default form is the direct row: skill named, known
path/anchor, exact proof — a filled default, not a decision turn.
Replace the direct row with the full file map only for genuinely
unknown edges (dispatcher fills it from a quick anchor scan:
`rg -n "function |const [A-Za-z]+ ?=|id=|<!--" file`). Naming is
never omitted; small tasks skip full exploration, not the skill.
Builder may widen on an evidenced dependency either way.

```text
Skill: slothread (direct) — <path> anchor: <fn/id>; intent:
<observable role>; discriminator: <caller/id/state>
<other stable project facts, verbatim across dispatches>

[Full-map variant, unknown edges only — replaces the direct row:
File map (starting point, not authority; anchors lexical-exact):
- <path> anchors: <fn/id ~line-range>; entry: <...>;
  intent: <observable role>; discriminator: <caller/id/state>
- DO NOT read: <similar-looking regions by exact name>]

Objective: <one sentence>
Scope: <files allowed to change; everything else read-only>
Effort cap: exploration budget is a checkpoint, not a hard stop:
max 6 distinct code regions/search questions before first edit
(batched count too, skill reads do not); no owner -> NOT_FOUND +
what you searched; owner known, edge unresolved -> follow that
named edge + report why; slice sufficient -> edit now. Stale
anchor: quote absent -> fetch owner region once, edit literal
current text only if intent+discriminator agree uniquely, report
drift; else [NEEDS DECISION]. Escalate [NEEDS DECISION] / NOT_FOUND, never
invent. Structural questions (callers/handlers) may use
ast-grep -p if installed; rg stays default for lexical anchors.
Batch independent reads/searches into one turn; once the
owner is located, fetch the already-identified next dependency
layer in the same turn, no speculative prefetch, do not re-read
your own edit to confirm it.
Proof packet (dispatcher owns proof; environment, do not
rediscover): work dir <...>, original tree <... or baseline: none>,
acceptance <where>, success = OK + exit 0. After your last edit
run exactly ONE compound command, then report. Required checks
first, status saved before diagnostics (a trailing | head must
never mask failure):
<check1> && <check2> && echo OK; s=$?; rg -n <anchor> <files> | head;
diff -qr <orig> <dir> | head; exit $s
No separate orientation/grep-log/diff/test-authoring turns. Only
on failure: read failing lines, fix, rerun the same command once.
Check cannot start (missing fixture/executable, wrong target) =
failed precondition: report it, never edit app code to fix the
packet.
State what remains unverified. Oracle challenge (dispatcher,
per task family): mutant <wrong behavior that passes syntax/
anchor/scope> must fail acceptance; known-good <fixture> must
pass; reuse until the behavior contract changes.
Return format (hard cap ~30 lines):
STATUS / CHANGED (anchor+range) / DIFFSTAT (or unavailable) /
VERIFY (cmd->exit->
tail<=5, full log path) / DECISIONS / BLOCKERS-NEXT

Goal restated: <objective + done-criteria>
Volatile: <date, rev, IDs — tail only>
```
