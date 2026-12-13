# slothread — Targeted reads for coding agents (AGENTS.md snippet)

Fallback for harnesses without Agent Skills support. Paste this
into your project's `AGENTS.md` / `CLAUDE.md`. Full version with
benchmarks: https://github.com/aruchy/slothread

## Gate

Apply the full rules when most of a large file is irrelevant
to the task (~400 lines is a heuristic, not a trigger) or
output is verbose. Small or already-cheap tasks skip full
exploration, not the naming: they take the direct row below.
Small output (<~50 lines) runs plain.

## File map

Task briefs for large files carry a map. It is a starting
point, not an authority: stale anchor or evidence crossing an
excluded region -> targeted lookup + report why.

Default is the direct row — skill named, known path/anchor,
exact proof, no map ceremony. Full map only for unknown edges;
builder may widen on an evidenced dependency either way.

```text
Skill: slothread (direct) — <path> anchor: <fn/id>; intent:
<observable role>; proof: <exact compound command>

[Full map variant: anchors lexical-exact, intent +
discriminator per anchor, DO NOT read similar-looking regions
by exact name.]
```

## Hard rules

1. Start narrow, widen with a reason. Locate anchors first
   (`rg -n "function |const [A-Za-z]+ ?=|id=|<!--" <file>`), read
   only needed ranges (max ~200 lines and ~8 KB per turn total,
   compound commands included), trace
   the dependency slice (element id <-> CSS selector/override <->
   handler <-> inline data/state) before editing, and widen
   targeted if the slice stays unresolved — report why. Never
   re-read unchanged content; reference `path:line`. Verify with
   the proof command, not the diff alone. Guarded exact-match
   edits: zero or multiple anchor matches = reject, refresh that
   slice, never guess.
2. Never dump raw output >~60 lines. Redirect to file, print exit
   code, counts, failures with `file:line`; every truncation
   carries a re-fetch pointer (path + anchor + exact command).
3. Fix output at the source first (compact reporter, scoped
   diff), then quiet flags. Tests = "N passed, M failed" +
   failures. Git: `status --porcelain=v1 -b`, `log --oneline -n 20`,
   `diff --stat` first. Patch diffs verbatim, never summarized.
4. Batch independent searches into one turn. Once the owner is
   located, fetch the next dependency layer in the same turn when
   every sibling edge is already identified and needed regardless
   of the first result; no speculative prefetch, and do not
   re-read your own edit to confirm it. Exploration budget
   is a checkpoint, not a hard stop: max 6 distinct code regions
   or search questions before first edit (batched count too, skill
   reads do not); no owner -> NOT_FOUND + what you searched; owner
   known, edge unresolved -> follow that named edge + report why;
   slice sufficient -> edit now. Before changing a shared
   function, `rg` all occurrences and report the count (blast
   radius). Stale anchor: quote absent -> fetch owner region once,
   edit literal current text only if intent + discriminator agree
   uniquely, report drift; else [NEEDS DECISION].
5. Minimal diff: first option that fully works — skip if need not
   exist / reuse codebase / stdlib-platform / installed dependency
   / one readable line / minimum that works. No abstraction or
   "for later" code. Bug fix: grep every caller, fix root cause
   once. Never cut validation, data-loss handling, security,
   accessibility, or anything explicitly requested.
6. Brief order is cache discipline: static first, volatile last,
   boilerplate verbatim, corrections appended. Never
   prune/compress mid-session to "save tokens" — extra turns
   rebill the cached prefix.
7. Proof packet: dispatcher owns proof. Brief states environment
   exactly and one compound proof command to run once after the
   last edit; no builder test-authoring, orientation, or grep-log
   turns. Required checks first, status saved before diagnostics
   so a trailing `| head` never masks failure:
   `check1 && check2 && echo OK; s=$?; <diagnostics> | head; exit $s`
   Packet pass is not acceptance: acceptance after the report is
   a real behavior check, not grep alone. A check that cannot
   start is a failed precondition: report it, never edit app
   code to fix the packet. Challenge the oracle
   once per task family: one wrong behavior that passes syntax,
   anchors, and scope must fail acceptance, a known-good fixture
   must pass; reuse until the behavior contract changes.
8. Report cap ~30 lines: STATUS / CHANGED (anchor+range) /
   DIFFSTAT (or unavailable) / VERIFY (cmd -> exit -> tail <=5) /
   DECISIONS / BLOCKERS-NEXT. Escalate `[NEEDS DECISION]` /
   NOT_FOUND, never invent.
