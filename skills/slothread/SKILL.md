---
name: slothread
description: "slothread — targeted reads for coding agents: use when a task touches a large file or monolith where most of the file is irrelevant to the task (the ~400-line mark is a heuristic for mostly-irrelevant, not a trigger by itself), or verbose command output. File map + bounded reading + output discipline + proof packet + minimal diff. Experimental; small or already-cheap tasks take the named direct-row form, no map ceremony."
---

# slothread — Targeted reads for coding agents

Token discipline for large-file agent work: rules plus a
dispatcher-written file map, no proxy/hook. In cache-heavy setups
every extra turn re-bills the cached prefix, so prevent tokens
from entering up front instead of compressing output later.

## When to use / when not

- USE: single-file apps/dashboards, monoliths, tasks where
  exploration would read mostly-irrelevant regions, verbose
  test/build/log output. The ~400-line mark is a heuristic for
  "mostly irrelevant", not a trigger by itself: a 300-line file
  that is 90% fixture data counts; a 600-line file needed in full
  does not.
- SKIP full exploration, not the naming: small files, small bug
  fixes, already-cheap exploration take the direct row (below) —
  skill named, known path/anchor, exact proof, no map ceremony.
  Small output (<~50 lines) runs plain, no filtering ceremony.
  Do not build a map, plan, or index just to save tokens on a
  task that is already cheap.

## File map (dispatcher writes this in the brief)

Treat the map as a starting point, not an authority. Do not
rediscover from scratch, but if an anchor is stale or evidence
crosses an excluded region, make a targeted lookup and report
why. Verify behavior with the proof command, not the diff alone:

Default form is the direct row — a filled default, not a decision
turn. The dispatcher starts every brief with it and replaces it
with the full map only for genuinely unknown edges:

```text
Skill: slothread (direct) — <path> anchor: <fn/id>; intent:
<observable role>; proof: <exact compound command, see packet>
```

Full map, only when edges are unknown (starting point, not
authority; anchors lexical-exact):

```text
File map:
- <path> anchors: <fn/section ~line-range>; entry: <...>;
  intent: <observable role>; discriminator: <caller/id/state>
- DO NOT read: <paths/regions irrelevant to this task>
```

Either form, the builder may widen on an evidenced dependency;
staying direct across a real boundary is the failure mode, not
widening. No classification call, no omitted naming, no substitute
skill card.

## Context + output discipline (hard rules)

1. Start narrow, widen with a reason. Locate anchors first
   (`rg -n "function |const [A-Za-z]+ ?=|id=|<!--" <file>`), then
   read the owning block in ranges (default max ~200 lines AND
   ~8 KB per turn total, compound commands included — one fixture
   line can outweigh 200 lines of code, and merging reads into
   one command does not multiply the budget). Before editing, trace the
   dependency slice: follow the chain across blocks —
   element `id=` <-> CSS selector/override <-> event handler <->
   inline data/state — and list the slice anchors you read.
   Narrow reads miss distant overrides, second handlers, and
   shared state; the slice is what makes a narrow read safe.
   If the slice stays unresolved after targeted lookups, widen:
   read the whole block, then the whole file if needed, and
   report why. Bounded is the default, not a hard cap that
   truncates evidence. Never re-read unchanged content;
   reference `path:line`. After editing, use git diff hunks to
   inspect changes; verification is the proof packet, not the diff.
   Guarded exact-match edits: edit against the literal source
   already read; if the anchor matches zero or multiple places,
   reject the edit and refresh only that slice — never guess,
   never silently truncate a slice about to be edited.
   Stale-anchor recovery: briefs state anchor intent (observable
   role within the allowed owner, plus an unchanged discriminator:
   caller/id/state) whenever quoted text may have drifted. Quoted
   text absent: fetch the current owner region in one compound
   command and discriminate once. Edit the literal current text
   only if role, scope, and identity agree uniquely — that
   near-match is the intended target, not a scope contradiction.
   Uniqueness among similar strings, or inside a clipped window,
   is not uniqueness of behavior; a genuine scope conflict still
   stops. Otherwise escalate [NEEDS DECISION]. Report drift.
   Structural lookup (optional, when installed): `ast-grep -p
   '<pattern>' <path>` finds code by syntax, not text — call
   sites, handlers, function shapes — and parses inline JS
   inside single-file HTML. Prefer it over `rg` when the
   question is structural (every caller of X, every
   `addEventListener`) or `rg` hits drown in strings/comments;
   `rg` stays the default for lexical anchors (`id=`, text,
   CSS). Same output discipline: count first
   (`--json=compact` piped to a counter) when matches may
   flood, never dump whole matched bodies. Absent binary:
   fall back to `rg` silently — never install mid-task or
   block on it. Rewrite mode (`-r`/`--update-all`) is an edit,
   not a search: brief scope only, guarded exact-match rules
   still apply, proof packet verifies.
2. Output discipline, stated once: fix flooding at the source
   (compact reporter, scoped diff, quiet flags), cap search/list
   output, never dump raw output >~60 lines or raw JSON/log/env.
   Redirect to a file; print exit code, counts, and failures.
   Every truncation carries one re-fetch pointer (path + anchor +
   exact command to restore) — truncation without a pointer is
   forbidden. Keep one error signature in context (command + exit
   + `file:line` + assertion); full log stays in the file. Tests
   report "N passed, M failed" + failure name/assertion. Anchors
   are sacred: paths, `file:line`, hashes, IDs, exit codes, and
   counts are never dropped or shortened; patch diffs are
   verbatim, never summarized or written back from a summary.
3. Batch independent searches/commands into one turn (parallel tool
   calls where the harness supports them). Once the owner is
   located, fetch the next dependency layer in the same turn when
   every sibling edge is already identified and needed regardless
   of the first result; unknown callers wait for the
   result-dependent turn. No minimum batch size, no speculative
   prefetch. Do not re-read your own edit to confirm it — the
   guarded edit text is the evidence, the proof packet verifies.
   Exploration budget is a
   checkpoint, not a hard stop: max 6 distinct code regions or
   search questions before first edit (batched ones count too;
   reading skill files does not). At the budget: no owner -> stop,
   report NOT_FOUND and what you searched. Owner known, one edge
   (caller/override) unresolved -> follow that named edge within
   scope and report why; no new evidence or effort cap reached ->
   report the missing edge. Slice sufficient -> edit now. No edit
   required by the task -> do not force one.
## Minimal diff

- Before writing, inventory every place the change must reach —
  callers (rg all occurrences of a shared function, or an
  ast-grep call-site pattern when installed; report the
  blast-radius count), tests, fixtures, config, exports — and
  what it could break. That is scope; extra features are not.
  Bug fix: fix the root cause once in shared code.
- First option that fully works: skip if it need not exist, reuse
  the codebase, stdlib/platform, installed dependency (never add
  one for a few lines), then the minimum that works. No
  abstraction/wrapper/option/"for later" code nobody asked for;
  deletion beats addition; equal size, pick correct on edge cases.
- Non-trivial logic leaves one small test or assert self-check.
  A regression test requested as a deliverable stays in scope;
  do not invent a second acceptance harness (proof packet owns
  proof).
- Never cut: trust-boundary validation, data-loss error handling,
  security, accessibility, anything explicitly requested.

## Anchors

- Anchors are lexical-exact (fn name, `id=`, `file:line`), never
  descriptions ("the chart code"). DO NOT read names
  similar-looking regions by exact name — distractors hurt more
  than unrelated code.
- Critical constraint at brief start AND restated at the tail
  with goal + done-criteria. Corrections append, never rewrite
  the brief or prune mid-session to "save tokens" (cache re-bill
  can exceed the saving; brief order lives in the template).
- Verbatim class: code anchors, error text, IDs, numbers, any
  slice about to be edited. Compressible: logs, prose, prior
  reasoning. A re-dispatch brief lists tried -> failed; never
  retry in a clean session hiding the failure.

## Proof packet (dispatcher owns proof)

Verification ceremony is where turns pile up after the last edit:
builder-authored synthetic tests, debugging the test itself,
orientation `ls`/`git` turns, grep-the-log turns. Move proof ownership
to the dispatcher. The brief carries a proof packet:

- Environment, stated exactly so nobody rediscovers it: work dir,
  original tree for diff, where the acceptance check lives, expected
  success output and exit code.
- One compound command for all deterministic proof, run once after
  the last edit, then report. Plain shell, portable across harnesses.
  Mark each check REQUIRED or diagnostic: required checks run
  against the edited tree and their status is saved before any
  diagnostic prints, so a trailing `| head` can never mask a
  failure with exit 0. `OK` prints only after every required
  predicate passes; the command exits with the saved status:
  `check1 && check2 && echo OK; s=$?; rg -n <anchor> <files> | head; diff -qr <orig> <dir> | head; exit $s`
  A tree diff returns 1 for expected differences, so it is
  diagnostic only; a scope check compares changed paths against
  the allowed set, not the raw diff exit code. No baseline:
  brief says `baseline: none`, report `DIFFSTAT: unavailable`.
- No separate orientation, grep-log, diff, or test-authoring turns.
  Only on failure: read the failing lines, fix, rerun the same
  compound command once. A check that cannot start (missing
  fixture, unavailable executable, wrong target) is a failed
  precondition: report it to its owner, never edit app code to
  fix the packet. Unknown cause: report evidence, do not guess.
- Do not ask for a diffstat where there is no git baseline; that
  request alone can cost a baseline-reconstruction ceremony.
- The packet moves proof, it does not delete it: packet pass is
  not dispatcher acceptance. Acceptance after the report must be
  a real behavior check owned by the dispatcher, not grep alone.
  State explicitly what remains unverified.
- Challenge the oracle once per task family, off the builder
  path: before dispatch, name one wrong behavior that keeps the
  right syntax, anchors, and scope but flips the requested
  behavior at its boundary. Acceptance must reject that mutant
  and accept a known-good fixture; reuse both until the behavior
  contract changes. No such mutant exists -> state why. Ambiguous
  semantics escalate [NEEDS DECISION]; a fixture must not guess
  the interpretation. This is a safety premium paid in dispatcher
  preparation, not a token saving.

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
