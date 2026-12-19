# Changelog

## Unreleased

- Structural lookup (optional): when `ast-grep` is installed,
  structural questions (callers, handlers, function shapes) may
  use `ast-grep -p`, which also parses inline JS inside
  single-file HTML; `rg` stays the default for lexical anchors.
  Count first (`--json=compact`) to avoid output floods, fall
  back to `rg` silently when the binary is absent, and treat
  rewrite mode as an edit under brief scope + proof packet.
  Field-checked 2026-12-19: 18 `addEventListener` matches in a
  2.3 MB single-file dashboard where `rg` counted 17 lines.
- Proof packet adopted (experimental): dispatcher owns proof, exact
  environment in the brief, one compound proof command after the
  last edit, no builder test-authoring/orientation/grep-log turns.
  Tested on Pi and Codex; proof tail fell to one inference in every
  completed run of the fat-tail retest. See benchmark reference.
- Exploration budget is now a checkpoint, not a hard stop
  (owner located -> targeted widening + report; A/B 4/4 vs 3/4).
- Stale-anchor recovery intent clause adopted (Codex 2/2 vs 0/4).
- Rejected with numbers: diff-index map replacement, instruction
  card, pre-dispatch gate, rendered-state probe as default.
- Field proof: real subtitle fix, 5 msgs / 69,381 tokens.
- Round-2 audit fixes (wording): proof compound command now saves
  required-check status before diagnostics (a trailing `| head`
  could mask failure with exit 0); template/snippet gain per-anchor
  intent + discriminator fields; budget checkpoint covers the
  owner-known/edge-unresolved middle case; packet pass is not
  dispatcher acceptance; `baseline: none` / `DIFFSTAT: unavailable`
  when there is no baseline.
- Batch-layer wording (screened, no savings claim): fetch the
  already-identified next dependency layer in the same turn; do
  not re-read your own edit to confirm it. Screen found at most
  1-2 removable turns on multi-part revisions, none on Rev34, so
  no standalone A/B was run.
- Direct-row template (compliance, no savings claim): every brief
  starts from a filled direct row (skill named, known path/anchor,
  exact proof); full file map only for genuinely unknown edges.
  SKIP now reads skip full exploration, not omit the naming,
  aligned across frontmatter, body, template, and snippet.
  Compliance effect not yet measured.
- Oracle challenge (screened, safety premium, no savings claim):
  paper screen found wrong behaviors passing every predicate of
  both pure proof packets tested (cutoff, subtitle). Acceptance
  must now reject one named boundary mutant and accept a
  known-good fixture, once per task family, off the builder path.
- Cut list applied (bloat, no savings claim, not ablated one by
  one): SKILL 12,813 -> ~10,800 bytes. Minimal-diff ladder
  compressed into scope inventory, output rules merged to one
  recovery pointer + one error signature with CLI recipes
  dropped, anchors deduped, proof history benchmark-only,
  brief-order discipline moved to the template. Safety/scope
  protections kept. Restore a cut only on evidence it caused
  churn, missed callers, or lost failure status.
- Screened and parked: total discovery-output bound and
  proof-environment routing (no surface / no examples in trace).
  Two narrow clauses adopted instead, preventive, no claim: the
  ~8 KB read cap applies per turn total including compound
  commands, and a check that cannot start is a failed
  precondition to report, never a reason to edit app code.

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
