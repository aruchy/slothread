---
name: slothread
description: "slothread — targeted reads for coding agents: use when a task touches a large file or monolith where most of the file is irrelevant to the task (the ~400-line mark is a heuristic for mostly-irrelevant, not a trigger by itself), or verbose command output. File map + bounded reading + output discipline + proof packet + minimal-diff ladder. Experimental; do NOT use for small tasks or already-cheap exploration, brief overhead can cost more than it saves."
---

# slothread — Targeted reads for coding agents

Token discipline for large-file agent work. Not a proxy, not a
hook: rules the agent follows plus a file map the dispatcher writes.
The mechanism: in cache-heavy setups every extra turn re-bills the
whole cached prefix, so cutting exploration and turns beats
compressing output. Prevent tokens from entering up front.

## When to use / when not

- USE: single-file apps/dashboards, monoliths, tasks where
  exploration would read mostly-irrelevant regions, verbose
  test/build/log output. The ~400-line mark is a heuristic for
  "mostly irrelevant", not a trigger by itself: a 300-line file
  that is 90% fixture data counts; a 600-line file needed in full
  does not.
- SKIP: small files, small bug fixes, tasks where exploration is
  already cheap — brief overhead can cost more than it saves.
  Small output (<~50 lines) runs plain, no filtering ceremony.
  For cheap, local work, use the direct path — even after this
  skill has loaded. Do not build a map, plan, or index just to
  save tokens on a task that is already cheap.

## File map (dispatcher writes this in the brief)

Treat the map as a starting point, not an authority. Do not
rediscover from scratch, but if an anchor is stale or evidence
crosses an excluded region, make a targeted lookup and report
why. Verify behavior with the proof command, not the diff alone:

```text
File map:
- <path> anchors: <fn/section ~line-range>; entry: <...>
- DO NOT read: <paths/regions irrelevant to this task>
```

## Context + output discipline (hard rules)

1. Start narrow, widen with a reason. Locate anchors first
   (`rg -n "function |const [A-Za-z]+ ?=|id=|<!--" <file>`), then
   read the owning block in ranges (default max ~200 lines/read
   AND ~8 KB/read — one fixture line can outweigh 200 lines of
   code; cap bytes as well as lines). Before editing, trace the
   dependency slice: follow the chain across blocks —
   element `id=` <-> CSS selector/override <-> event handler <->
   inline data/state — and list the slice anchors you read.
   Narrow reads miss distant overrides, second handlers, and
   shared state; the slice is what makes a narrow read safe.
   If the slice stays unresolved after targeted lookups, widen:
   read the whole block, then the whole file if needed, and
   report why. Bounded is the default, not a hard cap that
   truncates evidence. Never re-read unchanged content;
   reference `path:line`. After editing verify from git diff
   hunks only.
   Guarded exact-match edits: edit against the literal source
   already read; if the anchor matches zero or multiple places,
   reject the edit and refresh only that slice — never guess,
   never silently truncate a slice about to be edited.
   Stale-anchor recovery: when the brief declares dispatcher intent
   for an anchor (what it points at, not just its quoted text) and
   the quoted text is absent but a unique near-match sits at that
   anchor, that near-match is the intended target, not a scope
   contradiction — fetch the current region in one compound
   command, edit from that evidence, and report the stale anchor.
   Stop only when no unique near-match exists. Briefs should state
   anchor intent whenever quoted text may have drifted.
2. Never dump raw output >~60 lines. Redirect to file, print exit
   code, counts, failures with `file:line`, path+line count; read
   ranges later, never re-run to see what was cut.
   `cmd > /tmp/out.log 2>&1; echo "exit:$? lines:$(wc -l </tmp/out.log)"; grep -nE 'FAIL|ERROR|error:' /tmp/out.log | head -n 50; tail -n 20 /tmp/out.log`
3. Fix output at the source first: compact test reporter,
   scoped diff, per-section logs. A skill should not have to
   compensate for a tool that floods context by default — set
   the reporter once, keep raw output recoverable in a file.
   Then quiet flags (`pytest -q --tb=short`, `npm test --silent`).
   Tests = "N passed, M failed" + failure name/assertion/file:line.
   Git: `status --porcelain=v1 -b`, `log --oneline -n 20`,
   `diff --stat` first. `git show <rev>:<path>` and patch diffs:
   verbatim, never summarized, never written back from a summary.
4. Search/list capped: `rg -l` / `rg -n --max-count 5` first,
   `find | head` with count, `jq` field selection, never raw
   JSON/log/env dumps. Anchors sacred: paths, `file:line`, hashes,
   IDs, exit codes, counts never dropped/shortened; state
   truncation + where full text is.
5. Batch independent searches/commands into one turn (parallel tool
   calls where the harness supports them). Exploration budget is a
   checkpoint, not a hard stop: max 6 code slices/searches before
   first edit (a slice is a distinct region; reading skill files does
   not count). At the budget, if the owner and dependency slice are
   located, continue with targeted widening and report why; stop and
   report what you searched only if the owner is not located.
6. Before renaming/changing a shared function, `rg` all
   occurrences and report the count (blast radius) before editing.

## Minimal-diff ladder

- Before writing: list every place the change must reach (callers,
  tests, fixtures, config, exports) and what it could break. That
  is scope. Extra features are not.
- First option that fully works: (1) need not exist -> skip, name
  it in one line. (2) already in codebase -> reuse. (3)
  stdlib/platform -> use it. (4) installed dependency -> use it;
  never add one for a few lines. (5) one line a reader gets at a
  glance. (6) minimum that works.
- No abstraction/wrapper/option/config/"for later" code nobody
  asked for. Deletion beats addition. Equal size: pick correct on
  edge cases.
- Bug fix: grep every caller first, fix root cause once in shared
  code.
- Non-trivial logic leaves one small test or assert self-check.
- Shortcut with known limit: comment
  `shortcut: <limit>, <when to upgrade>`.
- Never cut: trust-boundary validation, data-loss error handling,
  security, accessibility, anything explicitly requested.

## Brief order (cache discipline)

- Static first, volatile last: slothread boilerplate verbatim -> stable
  project facts -> file map -> task -> volatile values (date, rev,
  IDs) at the tail. Same section order every dispatch; paraphrasing
  the brief destroys the cached prefix.
- Append-only: corrections and revision deltas are appended, never
  rewrite/resend an edited brief or map. Never prune/compress
  mid-session to "save tokens" — in cache-heavy provider/session
  setups token count goes down while the bill goes up; qualify by
  your provider's cache pricing.
- Fixed skill/tool set per session, max 3 skills per brief; do not
  toggle skills mid-run.
- Measure tokens-per-task and cache-priced cost, plus cache-read %,
  not tokens per request.

## Anchors + truncation

- Map anchors are lexical-exact (fn name, `id=`, `file:line`),
  never descriptions ("the chart code").
- DO NOT read names similar-looking regions explicitly (sibling
  render functions, other tabs/modules) — distractors hurt more
  than unrelated code.
- Critical constraint at brief start AND restated at tail with
  goal + done-criteria (recency slot, zero extra turns).
- Every truncation carries a re-fetch pointer: path + anchor +
  exact `rg`/`sed` command to restore. Truncation without pointer
  is irreversible compression: forbidden.
- Keep error signature in context (command + exit + `file:line` +
  assertion, 1 line); full log to file with pointer. Re-dispatch
  brief lists tried -> failed. Never retry in a clean session
  hiding the failure.
- Verbatim class: code anchors, error text, IDs, numbers, any
  slice about to be edited. Compressible: logs, prose, prior
  reasoning.

## Proof packet (dispatcher owns proof)

Verification ceremony is where turns pile up after the last edit:
builder-authored synthetic tests, debugging the test itself,
orientation `ls`/`git` turns, grep-the-log turns. Move proof ownership
to the dispatcher. The brief carries a proof packet:

- Environment, stated exactly so nobody rediscovers it: work dir,
  original tree for diff, where the acceptance check lives, expected
  success output and exit code.
- One compound command for all deterministic proof, run once after
  the last edit, then report. Plain shell, portable across harnesses:
  `check1 && check2 && echo OK; rg -n <anchor> <files> | head; diff -qr <orig> <dir> | head`
- No separate orientation, grep-log, diff, or test-authoring turns.
  Only on failure: read the failing lines, fix, rerun the same
  compound command once.
- Do not ask for a diffstat where there is no git baseline; that
  request alone can cost a baseline-reconstruction ceremony.
- The packet moves proof, it does not delete it: acceptance after the
  report must be a real behavior check owned by the dispatcher, not
  grep alone. State explicitly what remains unverified.

Measured on a dashboard revision task, two harnesses: proof tail fell
to exactly one inference in every completed run (control tails 4-23),
total tokens -65% to -77% per accepted task. Experimental; see
`references/benchmark.md`.

## Return format (hard cap ~30 lines)

```text
STATUS: done|blocked|needs-decision
CHANGED: anchor + line range (no diff paste)
DIFFSTAT: files, +x/-y
VERIFY: cmd -> exit code -> tail <=5 lines (full log: path)
DECISIONS: 1 line each, or none
BLOCKERS/NEXT: ...
```

Brief must carry: one-sentence objective, anchor-only scope,
effort cap, proof packet, escalation `[NEEDS DECISION]`/NOT_FOUND,
return format above. Big artifacts/logs: write file, return path + grep pattern.

Benchmark + rationale: `references/benchmark.md`.
