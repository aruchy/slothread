# slothread benchmark + rationale

## Why this shape

Token mix on the originating setup: ~94% cache-read. One extra
turn rebills the whole cached prefix, so tools that compress
output but add turns lose. JetBrains' 86-task test: RTK +7.6%
cost, Caveman +11.6%, Ponytail −10.3% (the one that reduces work
itself). Mid-session pruning: token count down, dollars up
(deleting 25% of an 80k session = 5.7-8x next turn cost). slothread cuts
exploration and turns instead, preventing tokens from entering
up front.

## Task 1 — 771-line single-file app

A/B, identical seed, file map + rules vs none. Quality identical,
all tests green both runs, re-verified independently.

| Harness | Baseline | slothread | Delta |
|---|---:|---:|---:|
| Pi / DeepSeek V4.1 Flash | 290,799 | 128,397 | −55.8% |
| Codex / GPT-6.1 Terra | 92,496 | 54,862 | −40.7% |

Small parser task (Pi): 66,093 → 83,475 (+26.3%). Hence the
large-file heuristic gate. Confounds: B ran second (warmer provider
cache favors B), one run per cell.

## Task 2 — complex multi-change dashboard

Fresh 1,421-line single-file dashboard, 4 changes in different
regions (date-range filter, aggregation bug fix, CSV export,
shared formatter rename with 5 callers). Run order Pi A, Codex A,
Pi B, Codex B. All runs ALL PASS (18/18), re-verified.

| Run | Total | Non-cache | Cache-read | Output | Msgs | Dur |
|---|---:|---:|---:|---:|---:|---:|
| Pi A (no map) | 193,494 | 19,496 | 167,552 | 6,446 | 10 | 63s |
| Pi B (slothread) | 116,895 | 10,167 | 102,784 | 3,944 | 8 | 34s |
| Codex A (no map) | 85,821 | 21,461 | 62,592 | 1,768 | 5 | 48s |
| Codex B (slothread) | 112,476 | 17,695 | 92,672 | 2,109 | 7 | 64s |

Pi: total −39.6%, non-cache −47.9%. Codex: total +31.1% but
non-cache −17.5% — the Codex baseline already explored in 5 msgs;
slothread brief overhead + 2 extra turns rebilled the cached prefix.
Non-cache input fell in both Task 2 comparisons (the only ones
with a published breakdown); total is turn-count sensitive, and
+31.1% total tokens is not +31.1% cost — uncached input fell
while cheap cache-read rose. slothread paid off when baseline
exploration was wasteful, in these runs.

## Proof packet (tested, adopted experimental)

Trace screen of real builder runs found the post-edit verification
tail was 37% of paid inferences: builder-authored synthetic tests,
debugging the test itself, orientation and grep-the-log turns.
Proof packet moves proof ownership to the dispatcher: exact
environment + one compound proof command after the last edit.

First test (single-file seed task, thin tail): tail metric failed
its pre-registered kill criterion on both harnesses; total tokens
fell anyway (batching + no diffstat ceremony). Not adopted on that
evidence. Retest on a fat-tail dashboard revision task (brief with
builder-authored synthetic test in control), A-B-B-A per harness:

| Harness | Arm | Msgs | Total tokens | Proof tail |
|---|---|---:|---:|---:|
| Pi / DeepSeek | A avg | 27 | 687,639 | 19 |
| Pi / DeepSeek | B avg | 9 | 156,557 | 1 |
| Codex / Terra | A avg | 11.5 | 299,013 | 5.5 |
| Codex / Terra | B accepted avg | 4.7 | 96,294 | 1 |

One Codex B run failed acceptance without editing (stopped at the
exploration budget after reading four skill files); two same-brief
replications passed, success 3/4, cost per accepted task still
-65% vs control including the failure. Semantic correctness was
not independently verified in full; production use must pair the
packet with a real dispatcher-owned behavior check, not grep
alone. Adopted with an exploration-budget clarification (code
slices count, skill reads do not).

## Failed upgrades (tested, rejected)

- **Auto-generated file map** (deterministic scanner script):
  total higher than hand-written map on both seeds (771-line:
  80,528 vs 55,721; 1,480-line dashboard: 92,331 vs 77,411),
  turns did not drop. Kill criterion met → not adopted. Only
  refcount/blast-radius output kept, as raw material for writing
  the manual map faster.
- **Handover-then-fresh** (checkpoint + fresh session, revision
  round 2): 65,614 vs 41,465 resuming. Not adopted for round 2;
  candidate again at round 3+.
- **Scout/builder split**: 128,459 combined vs 79,781 single
  builder (+61%). Not adopted as a token saver; remaining value
  is orchestrator context isolation only.

## Confounds

- One run per cell. Same-variant (B/B) repeat on the 771-line
  task: 128,397 published vs 55,721 later, 2.3x spread —
  direction, not precision. Exploratory results; they do not
  establish expected savings or lower cost.
- B ran second in both tasks (warmer cache can favor B).
- Two harnesses, two models, one workflow. Not yet tested on
  Claude Code or Antigravity.
- Built with an AI agent, tested in a real workflow. Protocol for
  independent replication: see CONTRIBUTING.md in the repo root.

## Exploration budget checkpoint (13 Dec 2026)

Hard 6-slice budget caused needs-decision stops in 4 of 32 runs that
evening across both harnesses. Checkpoint wording (owner located ->
targeted widening + report; owner not located -> stop) tested A/B on
the Rev36 task, Pi + Codex: B succeeded 4/4, A 3/4; Pi B -11% total
tokens, Codex B costlier per accepted task (143,923 vs 114,349
including the A failure). Adopted: success first, token tradeoff
disclosed. Instruction card and diff-index-as-map-replacement were
rejected the same evening (split-harness and +14%/failure results).

## Astra queue closure (13 Dec 2026)

Gate (unique anchor, no map): rejected, +10% Pi / +8% Codex, all
passed. Recovery: plain rule failed on Codex (stale anchor read as
scope contradiction, 0/4); intent-clause form adopted (Codex B 2/2,
A 0/2 again). Rendered-state probe: rejected as default (+36% Pi,
-3% Codex, all passed); first probe round invalid because the seeded
bug never landed — verify seeds before dispatch. Final: adopted proof
packet, budget checkpoint, recovery intent clause; rejected
first-block, diff-index, instruction card, gate, probe-default.
