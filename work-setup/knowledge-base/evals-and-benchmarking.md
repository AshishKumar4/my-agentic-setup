# Evals, benchmarking, and measurement

Measurement was my #1 prompt topic in August to October 2026 (157 of 839 prompts, 18.7%) and #2 in October to December (61 of 567, 10.8%). I do not trust estimates, mocks, or leaderboard tables when I can measure the real system.

## Core rules

1. Measure on the real platform. Local fakes miss real network latency, cold starts, durable-state hydration, memory caps, and gateway behavior.
   - `"Why are we testing on a local emulator? Every PR gets a preview link, so test against a real deployed worker."`
   - `"Why is this not measured? Run it on real requests with attachments and production-shaped history."`
2. Check whether the issue exists in production before building a fix.
   - `"Is this a real concern? Does the issue this PR addresses actually occur in prod? Pull analytics first."`
3. Track the metric that matches the actual product goal, not a vanity proxy.
   - `"Why does the eval report show 'Avg $ cached'? I care about cache hit %, and any change to it."`
4. Treat judge and eval outputs as signals, never truth. Inspect raw trajectories, failed runs, and denominators yourself before acting on an aggregate score.

## Behavioral evals over narrow unit tests

For agentic features (subagents, memory, compaction, tool calling, dynamic UI), unit tests that mock the model prove almost nothing. I pair features with general behavioral trajectory evals:

- Write tasks that mirror how real users and real harnesses actually use the capability (multi-step research, editing across files, recovering from errors, managing context).
- Borrow eval designs from open-source harnesses (for example comparing how OMP, Codex, or Hermes test memory or subagents) rather than inventing toy benchmarks.
- Stack the eval PR underneath the feature PR so CI proves the feature moves real trajectories: `"Does this eval actually capture the problem our stacked PRs solve? Why did the PR still not improve all subagent evals?"`
- Audit metric denominators whenever a score looks surprising (`"Why is our memory-save eval at 0%?"`). Confirm whether a zero or "unknown" comes from a real product failure or from missing telemetry, broken graders, or dropped labels.

## What tests to delete

I ban tests that pin a string, wording, pixel size, CSS class, DOM structure, or internal helper call. They break on valid refactors, freeze bugs in place, and slow CI without catching real regressions. When I touch code with brittle tests like those, I delete them and replace their coverage at the public behavioral interface.

## Benchmarking models and optimizations

When picking a model for a role (fast background model, subagent scout, icon generator, compaction, bulk classifier):

1. Shortlist candidates using public speed and quality data (such as Artificial Analysis scores) plus platform availability.
2. Benchmark the shortlisted models yourself on your actual prompts and inputs (`"I want us benchmarking the best candidates ourselves"`).
3. Record exact numbers, environment, date, and commit SHA in the project's decision log ([decision-log-entry.md](../templates/decision-log-entry.md)).
4. Separate infrastructure spend from frontier model spend:
   - Never skip a real deployment probe, memory profile, or worker benchmark to save cheap infrastructure cost.
   - Do not run large eval fan-outs or bulk judge sweeps on expensive frontier models without explicit sign-off; use cheap fast models for bulk classification.

## Optimization ranking discipline

When profiling memory, latency, or token overhead:

1. Measure the baseline on the real system first (for example 500K to 1M token context memory growth across turns and chats).
2. Ask for the biggest low-hanging wins first (`"What are the biggest wins, and which ones have zero or positive impact on product experience?"`).
3. Ship strictly better, non-controversial wins in clean PRs first; separate changes that need broader team debate (such as build pipeline changes).
4. Reject micro-optimizations that add complexity for tiny gains. Every optimization must justify its diff with a measured before/after number.
