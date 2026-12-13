# slothread

**Targeted reads for coding agents.**

Stop your coding agent from reading the whole file. Read like a sloth: only the part
it needs, nothing else.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-black.svg)](skills/slothread/SKILL.md)
[![Experimental](https://img.shields.io/badge/status-experimental-orange.svg)](#benchmarks-with-the-ugly-parts)
[![GitHub stars](https://img.shields.io/github/stars/aruchy/slothread?style=social)](https://github.com/aruchy/slothread/stargazers)

My coding agent kept reading 700 lines of CSS to change one render function. So I made
this.

slothread is a skill file plus a brief template. No proxy, no hook, no daemon. The idea is
simple: tell the agent where things are before it starts, tell it what not to read, and
cap how much it explores, and hand it a proof packet so verification doesn't eat turns. That's it. Everything else is details.

I measured it on my own setup. Sometimes it wins big. Sometimes it loses. Both are in
the tables below.

**Contents:** [Numbers first](#numbers-first) ·
[Five-minute trial](#five-minute-trial-no-install) ·
[Install](#install) · [When to use it](#when-to-use-it-when-to-skip) ·
[Why turns are expensive](#why-turns-are-the-expensive-part) ·
[How it works](#how-it-works) ·
[Benchmarks](#benchmarks-with-the-ugly-parts) · [FAQ](#faq) ·
[Contributing](#contributing)

## Numbers first

> **Exploratory results, one run per condition. We observed wins and regressions;
> these runs don't establish expected savings or lower cost.** This is an experimental
> skill, not a demonstrated token saver. The runs compare an ordinary brief against a
> better-informed brief plus a bundle of rules — they don't isolate which part helped.

| Task | Harness | Without slothread | With slothread | Delta |
|---|---|---:|---:|---:|
| 771-line single-file app | Pi / DeepSeek V4.1 Flash | 290,799 | 128,397 | **−55.8%** |
| 771-line single-file app | Codex / GPT-6.1 Terra | 92,496 | 54,862 | **−40.7%** |
| 1,421-line dashboard, 4 changes | Pi / DeepSeek V4.1 Flash | 193,494 | 116,895 | **−39.6%** |
| 1,421-line dashboard, 4 changes | Codex / GPT-6.1 Terra | 85,821 | 112,476 | **+31.1%** |
| Small parser bug fix | Pi / DeepSeek V4.1 Flash | 66,093 | 83,475 | **+26.3%** |

Read the losses too, they matter. In the two Task 2 comparisons where I have the
breakdown, non-cache input went down both times. But if your agent already explores
cheap, the brief overhead and extra turns can cost more than you save. Note +31.1% is
total tokens, not cost — most of that rise was cheap cache-read. So: **large files
only**, as a heuristic, not a law.

## Five-minute trial, no install

You don't need to install anything to try the idea:

1. Pick a large file your agent keeps re-reading. Scan its anchors:
   `rg -n "function |const [A-Za-z]+ ?=|id=|<!--" yourfile.html`
   That scan finds names. It does not tell you what's safe to skip — you decide that
   from what you know about the file. That's the actual work of writing a map.
2. Copy [`templates/file-map-brief.md`](templates/file-map-brief.md), fill the map,
   objective, scope, and proof command for one real task.
3. Dispatch it to your agent as a normal brief. Compare turns and reads against how
   the same kind of task usually goes.

If it doesn't help on your setup, you've lost five minutes and learned something real.

## Install

It's a standard Agent Skill. Tested on Pi and Codex. The same folder format should
work on Claude Code and OpenCode, but I haven't run it there yet — format-compatible,
untested. The AGENTS.md snippet below is the manual fallback.

```bash
npx skills add aruchy/slothread
```

Or copy it manually:

```bash
git clone https://github.com/aruchy/slothread.git
cp -r slothread/skills/slothread ~/.claude/skills/slothread   # adjust path per harness
```

| Harness | Path | Status |
|---|---|---|
| Pi 1.9.0 | `~/.pi/agent/skills/slothread/` | tested |
| Codex models via Pi (`gpt-6.1-terra`, `gpt-6.2-sol`) | same Pi skills folder | tested |
| Claude Code | `~/.claude/skills/slothread/` | expected, untested |
| OpenCode | `~/.config/opencode/skills/slothread/` | expected, untested |
| Any harness with AGENTS.md | paste `AGENTS-snippet.md` | expected, untested |

"Tested" means I ran real tasks with it there. "Expected" means
the folder format matches and nothing more — no run, no numbers.
If you test an expected row, that is the most useful
contribution you can send.

No skills support in your harness? Paste [`AGENTS-snippet.md`](AGENTS-snippet.md) into
your `AGENTS.md` or `CLAUDE.md`. Same rules, you just lose on-demand loading.

Then dispatch a large-file task with a file map (template below). The skill description
carries its own gate, so it should stay out of small tasks:

```text
Use slothread. dashboard.html is 1,421 lines; the bug is in aggregateRows.
Map and DO NOT read list are in the brief. Proof: node verify.mjs.
```

## When to use it, when to skip

> **Use it:** single-file apps and dashboards, monoliths where
> most of the file is irrelevant to the task, verbose test or
> build output, builder agents that over-explore. The ~400-line
> mark is a heuristic for "mostly irrelevant", not a trigger by
> itself — a 300-line file that's 90% fixture data counts, a
> 600-line file you need all of doesn't.
>
> **Skip it:** small files, small bug fixes, output that's
> already short, agents that already read surgically.

I'm serious about the skip part. Small parser task: +26.3%. Already-efficient Codex
baseline: +31.1%. The skill description carries the anti-trigger so agents don't load it
for small work, but the gate is your job too.

## Why turns are the expensive part

In my setup about 94% of tokens are cache-read. That changes the math. Every extra turn
re-bills the whole cached prefix. So a tool that shrinks output but adds turns can make
the bill bigger.

This is not just my theory. JetBrains tested [RTK](https://github.com/rtk-ai/rtk) on 86
real coding tasks. RTK claims 60–90% savings from compressing terminal output. Measured
result: cost per task went **up 7.6%** at low effort, with 13.8% more turns
([source](https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings)).
Caveman-style compression measured +11.6%. The only clear winner was Ponytail at −10.3%,
and Ponytail works by reducing the work itself, not by compressing how it looks
([source](https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/)).

My bills mostly come from large single files. Dashboards, single-file HTML apps, that
kind of thing. The agent doesn't need cheaper output there. It needs to not read the
file.

## How it works

Five rules, all in [`skills/slothread/SKILL.md`](skills/slothread/SKILL.md):

- **File map in the brief.** I (or my orchestrator agent) do one
cheap anchor scan, then the brief says exactly where things are and what not to read.
- **Bounded reading.** Anchors first, read ranges only, max ~200
lines at a time, and trace the dependency slice before editing:
element id, CSS selector/override, event handler, inline data.
Start narrow, widen with a reason if the slice stays unresolved.
Never re-read unchanged stuff. Verify with the proof command, not the diff alone.
- **Output discipline.** Fix output at the source first — compact
test reporter, scoped diff, per-section logs — then quiet flags,
no giant dumps, and if something gets truncated it must say how
to fetch the rest.
- **Minimal diff.** Smallest change that actually works. No
abstraction nobody asked for.
- **Proof packet.** The dispatcher owns proof: exact environment,
one compound command after the last edit, no builder-authored synthetic
tests or orientation turns. Acceptance stays a real behavior check
after the report, not grep alone.
- **Budget checkpoint + stale-anchor recovery.** Exploration budget
is a checkpoint, not a hard stop: owner located means targeted
widening with a reason. Briefs state anchor intent, so a unique
near-match at a stale anchor is the intended target, not a scope
contradiction.
- **Cache-stable briefs.** Static parts first, volatile stuff
(dates, IDs) at the end, same boilerplate every dispatch. Corrections get appended, not
rewritten. Never prune mid-session to "save tokens" — token count goes down, bill goes
up.

### What a brief looks like

Without slothread, this is the whole brief:

```text
Fix the summary total bug in dashboard.html and add CSV export.
```

Then the agent reads 1,421 lines, greps around, reads the CSS, the fixture data, sibling
render functions it doesn't need. Eventually it finds the aggregation code. All those
reads ride along in every turn after that.

With slothread:

```text
Skill: slothread (file map + bounded reading + minimal-diff)

File map (starting point, not authority; anchors lexical-exact):
- dashboard.html anchors: renderSummary ~812-860,
  aggregateRows ~640-705, id=exportBtn ~214; entry: init ~1380
- DO NOT read: <style> block 1-380, FIXTURE_ROWS 420-610,
  renderChart/renderTable (siblings, not in scope)

Objective: fix summary total under filter; add CSV export.
Scope: dashboard.html only.
Effort cap: 6 code slices before first edit (checkpoint, not hard stop).
Anchor intent: baseDailySub = subtitle builder; unique near-match = target.
Proof packet: one compound command after last edit, then report.
Return format (hard cap ~30 lines):
STATUS / CHANGED / DIFFSTAT / VERIFY / DECISIONS / BLOCKERS-NEXT

Goal restated: summary total correct under filter, CSV export works.
```

Now it reads maybe 150 lines, edits, verifies, reports in 30 lines. The DO NOT read part
matters more than it looks — name the similar-looking functions explicitly. Distractors
hurt more than unrelated code.

Full template: [`templates/file-map-brief.md`](templates/file-map-brief.md). The map
itself is one scan:

```bash
rg -n "function |const [A-Za-z]+ ?=|id=|<!--" dashboard.html
```

## Benchmarks, with the ugly parts

Same seed both runs. A = normal brief, B = slothread brief. Tests green in every run, I re-ran
them myself. Raw detail in
[`skills/slothread/references/benchmark.md`](skills/slothread/references/benchmark.md).

**Task 1 — 771-line single-file app.** Pi 290,799 → 128,397
(−55.8%), Codex 92,496 → 54,862 (−40.7%). Small parser task on Pi: 66,093 → 83,475
(+26.3%). Hence the gate.

**Task 2 — harder.** 1,421-line dashboard, 4 changes in different
regions: date-range filter, aggregation bug, CSV export, rename a shared formatter with
5 callers. All runs passed 18/18 tests.

| Run | Total | Non-cache | Msgs | Duration |
|---|---:|---:|---:|---:|
| Pi A (no map) | 193,494 | 19,496 | 10 | 63s |
| Pi B (slothread) | **116,895** | **10,167** | 8 | 34s |
| Codex A (no map) | **85,821** | 21,461 | 5 | 48s |
| Codex B (slothread) | 112,476 | **17,695** | 7 | 64s |

Pi: total −39.6%, non-cache −47.9%. Codex: total +31.1% even though non-cache dropped
17.5%. Why? Codex baseline already did it in 5 messages. slothread added brief overhead plus 2
extra turns, and each extra turn re-bills the cache. Ate the savings.

So the pattern so far, in the comparisons where I have the breakdown: non-cache input
dropped both times in Task 2. That's two comparisons, not a law, and non-cache input
isn't a direct measure of exploration. Total depends on turn count. slothread won when
baseline exploration was wasteful. My DeepSeek builder is wasteful. Codex Terra on
that task wasn't. And +31.1% total tokens is not +31.1% cost: uncached input fell
while cheap cache-read rose. Your provider's prices decide the bill.

### Stuff I tested and threw away

These were supposed to be slothread upgrades. They failed their kill criteria. Writing them
down so you don't waste your own tokens re-running them:

- **Auto-generated file map.** I wrote a scanner script so I
wouldn't have to write maps by hand. Total tokens came out higher than the hand-written
map on both seeds (80,528 vs 55,721; 92,331 vs 77,411) and turns didn't drop. A prose
map that says "CSS filler, do not read" beats a region list. Only the
refcount/blast-radius output was worth keeping, as raw material for writing the manual
map faster.
- **Handover-then-fresh.** Checkpoint + fresh session for
revision round 2 instead of resuming: 65,614 vs 41,465. Resuming won. One round isn't
bloated enough, the checkpoint is just overhead. Maybe round 3+.
- **Diff-index as map replacement.** Last accepted diff hunks as the
candidate map: +14% on Pi, one budget failure on Codex. Previous diffs
don't cover markup/state/init the next task needs.
- **Instruction card.** Compact card in the brief instead of loading
the skill: +13% on Pi, cheaper on Codex but one run opened the skill
anyway. Split harness, rejected as universal replacement.
- **Pre-dispatch gate.** Unique anchor, no map: +10% Pi, +8% Codex.
The hand map is cheaper than rediscovering anchors.
- **Rendered-state probe as default.** +36% Pi, -3% Codex. Kept as an
optional dispatcher tool for ambiguous visual bugs only.
- **Scout/builder split.** Cheap scout finds anchors, builder
edits from the report: 128,459 combined vs 79,781 single builder. +61%. It still has
value for isolating the orchestrator's context. Not for saving tokens.

**Proof packet, budget checkpoint, recovery (13 Dec 2026).** On a
dashboard revision with a fat verification tail, proof packet cut
total tokens 65-77% per accepted task across Pi and Codex, tail
exactly one inference in every completed run. Budget checkpoint
wording: 4/4 success vs 3/4 hard-stop. Recovery intent clause:
Codex 2/2 vs 0/4 without it. Field proof on a real subtitle fix:
5 messages, 69,381 tokens, acceptance verified independently.
Still exploratory, same confounds below.

### Confounds, plainly

- One run per cell. The same B variant on the 771-line task
later used 55,721 tokens vs the published 128,397 — a same-variant (B/B) repeat with
2.3× spread, larger than some headline ratios. One unusually exploratory baseline
could create an apparent win. Direction, not precision.
- B ran second in both tasks. Warmer provider cache can favor B
on price and token categories.
- Two harnesses, two models, my workflow. **Not tested on Claude
Code or Antigravity yet.** If you run it there, I want to see the numbers, good or bad.
- Yes, this was built with an AI agent. Tested in my real
workflow, raw numbers above. If that bothers you, [`CONTRIBUTING.md`](CONTRIBUTING.md)
has the protocol to check every claim yourself.

## FAQ

**Isn't this just RTK with extra steps?**
No. RTK compresses tool output after the agent asks for it. slothread stops the agent from
asking for irrelevant regions at all. You can run both. In my cache-heavy setup,
preventing reads beat compressing them. JetBrains' numbers say similar.

**Do I need an orchestrator agent to write the map?**
No. If you write task briefs by hand, paste the map yourself. It's one `rg` command. It
works best with a dispatcher/builder split because the map gets written once and the
builder never re-derives it, but that's not required.

**Why not just tell the agent "be efficient"?**
I tried vague instructions. They don't survive a 1,400-line file. Exact anchors, a DO
NOT read list, an exploration budget, a capped report format — those are checkable. "Be
efficient" is a vibe.

**What if the map is wrong?**
The map is a starting point, not an authority. If an anchor is stale or evidence
crosses an excluded region, the agent makes a targeted lookup and reports why. Owner located but slice unresolved at the budget checkpoint? Widen targeted and report why. Owner not found? Stop, report what was searched, escalate
`[NEEDS DECISION]` or NOT_FOUND, never invent. Verify behavior with the proof command,
not the diff alone.

**Multi-file repos?**
The rules generalize. The map becomes a repo map: entry points, relevant modules, DO NOT
read subtrees. But my measured data is single-file. Repo-scale numbers are help-wanted,
not claimed.

## What's in this repo

```text
skills/slothread/SKILL.md              the skill itself
skills/slothread/references/benchmark.md  raw numbers, failures, confounds
templates/file-map-brief.md            copy-paste brief template
AGENTS-snippet.md                      fallback for harnesses without skills
CONTRIBUTING.md                        benchmark protocol
CHANGELOG.md                           what changed, per release
```

## Contributing

Best contribution: a benchmark on a harness I haven't tested. Claude Code and
Antigravity first. Protocol in [`CONTRIBUTING.md`](CONTRIBUTING.md) — identical seed,
A/B briefs, report total / non-cache / messages / quality / confounds. Negative results
welcome. Three of mine are right above.

## Attribution

Patterns adapted from public research and write-ups on agent
context engineering — observation masking, prompt-cache
append-only discipline, delegation contracts, progressive
disclosure, minimal-diff ladders — reworked for single-file
builder work. The measurements, failures, and wording are mine.

## License

MIT © Aruchy. See [LICENSE](LICENSE).
