# Contributing

What I need most is benchmarks on harnesses I haven't tested.
Claude Code and Antigravity first. Multi-file repos, non-JS
stacks, all open. Negative results welcome — three of mine are
in the README, so no shame there.

## Benchmark protocol

So numbers stay comparable, run it like this:

1. **Identical seed.** Same starting files for A and B, reset
   between runs. Describe the seed: file(s), line count, task.
2. **A = baseline brief.** The task as you'd normally dispatch it,
   no file map, no slothread rules.
3. **B = slothread brief.** Same task plus file map and rules, using
   `templates/file-map-brief.md`. Note who wrote the map (human /
   orchestrator agent) and how long it took.
4. **Quality gate.** Same test suite both runs; report pass/fail.
   A token win with broken output is not a win.
5. **Report these numbers per run:**
   - total tokens
   - non-cache input tokens (the exploration slothread targets)
   - cache-read tokens, if your harness exposes them
   - output tokens
   - messages / turns
   - duration
   - harness + model + thinking/effort level
6. **State confounds.** Run order (B second = warmer cache),
   runs per cell, same-variant repeat variance if you measured it, anything that
   differed besides the brief.

One run per cell is fine for a first data point — that's what our
published numbers are — but say so. Three runs per cell with
medians is better.

## Stronger protocol (if you want to prove it)

The A/B above can't isolate which part helped. If you want a
claim that holds up:

- **Ablation arms.** A: your normal workflow. B: A + short-report
  rules only. C: A + full slothread. Then C minus bounded reading,
  C minus handoff contract. Each arm tells you what that piece
  earns.
- **Warm vs cold cache, separated.** Never compare a cold
  baseline against a warm candidate. Classify runs by cache state
  (provider telemetry if you can't isolate it) and report both.
- **Cost per successful task.** Count failed runs, retries, and
  rework in the cost. A cheap run that breaks the build is not
  cheap. Report p95 duration and rework rounds next to medians.
- **Pre-register kill criteria.** Write the pass/fail bar before
  running — e.g. quality non-inferior, cost per success down,
  p95 not worse. Decide first, measure second, no moving the bar.
- **Trap fixtures.** Include tasks that punish narrow reading: a
  CSS override far from the main block, a second event handler,
  state that only appears after reload. Benchmarks where every
  anchor is obvious flatter this skill.
- **Discovery overhead, three states.** Measure skill not
  installed vs installed-but-not-triggered vs triggered. Metadata
  is a tax on every session even when the skill never fires.
- **Trivial-task smoke test.** One small known-anchor edit with
  the skill installed. It should take the direct path and stay
  out of the way.

## Rule changes

If you want a rule changed, show me the failure: the brief, what
the agent did, what it cost. Every rule in slothread is there because
of a measurement or a specific failure. New ones should earn it
the same way.

## What not to send

- Compression proxies/hooks as core features. slothread's thesis is
  preventing reads, not shrinking them. Experiments are welcome
  as issues with data.
- Benchmark claims without raw numbers.
