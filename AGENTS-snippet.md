# slothread — Targeted reads for coding agents (AGENTS.md snippet)

Fallback for harnesses without Agent Skills support. Paste this
into your project's `AGENTS.md` / `CLAUDE.md`. Full version with
benchmarks: https://github.com/aruchy/slothread

## Gate

Apply these rules only when most of a large file is irrelevant
to the task (~400 lines is a heuristic, not a trigger) or
output is verbose. Skip for small tasks — brief overhead can
cost more than it saves. Small output (<~50 lines) runs plain.

## File map

Task briefs for large files carry a map. It is a starting
point, not an authority: stale anchor or evidence crossing an
excluded region -> targeted lookup + report why.

```text
File map (anchors lexical-exact):
- <path> anchors: <fn/id ~line-range>; entry: <...>
- DO NOT read: <similar-looking regions by exact name>
```

## Hard rules

1. Start narrow, widen with a reason. Locate anchors first
   (`rg -n "function |const [A-Za-z]+ ?=|id=|<!--" <file>`), read
   only needed ranges (max ~200 lines and ~8 KB per read), trace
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
4. Batch independent searches into one turn. Exploration budget:
   max 6 reads/searches before first edit; cannot locate -> stop
   and report. Before changing a shared function, `rg` all
   occurrences and report the count (blast radius).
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
7. Report cap ~30 lines: STATUS / CHANGED (anchor+range) /
   DIFFSTAT / VERIFY (cmd -> exit -> tail <=5, full log path) /
   DECISIONS / BLOCKERS-NEXT. Escalate `[NEEDS DECISION]` /
   NOT_FOUND, never invent.
