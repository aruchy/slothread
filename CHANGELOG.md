# Changelog

## v0.1.0 — 2026-12-13

First public release. Experimental.

- `slothread` skill: file map in the brief, bounded reading with
  dependency-slice tracing and a widen-with-a-reason escape hatch,
  output discipline (fix output at the source first), minimal-diff
  ladder, cache-stable brief order, capped return format.
- Brief template (`templates/file-map-brief.md`) and AGENTS.md
  fallback snippet for harnesses without Agent Skills support.
- Benchmarks published with the losses: wins up to −55.8% total
  tokens on large single-file tasks, regressions of +26.3% (small
  task) and +31.1% (already-efficient baseline). One run per cell,
  exploratory — see `skills/slothread/references/benchmark.md`.
- Three tested-and-rejected upgrades documented: auto-generated
  file map, handover-then-fresh, scout/builder split.
- Tested on Pi 1.9.0 and Codex models via Pi. Claude Code and
  OpenCode: format-compatible, untested.
