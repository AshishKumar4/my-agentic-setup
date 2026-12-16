# Prompting playbook

This playbook distills how I actually prompt coding agents, grounded in 1,406 prompts across 65 sessions from 2026-08-19 to 2026-12-16 (median length: 96 characters; p75: 208 characters).

Because [AGENTS.md](../AGENTS.md) holds the baseline engineering, testing, review, and writing bar, my prompts stay short, blunt, and conversational. I use them to set direction, challenge bloat, demand measurements, paste raw external evidence, and push work across the finish line.

All examples below preserve my real phrasing and cadence with private repo names, internal URLs, and teammate names removed.

## 1. Open by grounding in reality, not assumptions

When starting a new track or returning to a project, I ask the agent to read the live codebase and prior art before proposing anything:

- `"Pull latest main and tell me where things stand today and what shipped in the last 3 to 4 weeks."`
- `"Here is a request from our PM (<path-to-spec.html>). Understand what he actually wants and give me a plan."`
- `"Clone oh-my-pi, Codex, and Hermes locally and compare how each solves this exact problem before proposing our design."`
- `"How does this compare to the other idea? Give me pros, cons, and a one-line verdict with a ranking."`

## 2. Re-ground fast when an agent drifts

When an agent overcomplicates a design, splits work into phases, or starts patching symptoms, I interrupt immediately with blunt steering (`Listen.`, `Wait,`, `No`):

- `"I do not want multiple PRs. I want a single clean PR."`
- `"You are overcomplicating this. Give me the exact thing I asked for."`
- `"Are these backend or kernel changes necessary? We want zero or minimal kernel changes."`
- `"Can we extend existing machinery instead of building a parallel system?"`
- `"The PR is large. Does it have to be that way? Cut what can be cut and make it cleaner."`
- `"Wait, every single turn is a separate file? That is unnecessary. Why not one file per compaction span?"`
- `"Are there any arbitrary caps or restrictions here? What do reference systems do?"`
- `"Our job is not to suppress errors or make alerts go away. They are there for a reason, to tell us things are broken."`

## 3. Demand real measurements and evidence

When an agent estimates, uses a local mock, or guesses at a root cause, I push back until it measures the real system:

- `"Why is this not measured? Run it against real requests and production-shaped history."`
- `"Why are we testing on a local emulator? Every PR gets a preview link, so test against a real deployed worker."`
- `"Is this a real concern? Does the issue this PR addresses occur in prod? Give me analytics."`
- `"Why is our memory-save eval at 0%?"`
- `"Why does the eval report say 'Avg $ cached'? I care about cache hit %, and any change to it."`
- `"I want us benchmarking the best candidate models ourselves on real inputs."`
- `"Wait, do we not have enough evidence to find the bug? What check settles it?"`
- `"What is the actual impact for users? Which wins have zero or positive impact on product experience?"`

## 4. Drive cross-model reviews and comment triage

Across 4 months, 512 of 1,469 subagent spawns (34.9%) were independent `reviewer` lanes running a different model family from the builder.

- Plan gate: `"Always have your plans reviewed by the reviewer agent, resolve valid findings, and present the concrete final plan."`
- Diff and rubric gate: `"Review the plan and PR against our local review rubric thoroughly and deeply, and make any fixes needed."`
- Automated and human PR comments: `"Check CI and address all automated and human reviewer comments on the PR. Resolve them once pushed."`
- Merge sanity check: `"Do you completely approve of this PR's design and implementation quality? Is everything aligned with my intent and free of unnecessary changes?"`

## 5. Paste raw context as evidence packets

I rarely rewrite a teammate's message, a bug report, or a design thread. I paste the raw quote or screenshot and ask one targeted question:

- Paste a colleague's design critique verbatim -> `"A teammate shared this worry about storing state in SQL instead of an RPC. What do you think?"`
- Paste a screenshot of live UI -> `"Look at this screenshot. 'Ran this, Ran that, Read this, Read that' is ugly and clunky. Redesign it so activity reads cleanly."`
- Paste a production error + reference ID -> `"Investigate this error on prod right now and trace what happened."`
- Paste a conflicting design question -> `"I do not want to ask him again. What do you think is the best approach?"`

## 6. Enforce visual, diagram, and PR description standards

I repeat three hard rules whenever a PR or proposal is drafted:

- `"Always use HTML/SVG diagrams instead of Mermaid. Never Mermaid."`
- `"Never put 'Commits', 'Verification', or 'Cleanup' sections in PR descriptions."`
- `"Build a proposal doc that is visual and light on text, with clean HTML/SVG diagrams and real numbers."`
- `"Just give me a localhost link so I can click through the demo."`
- `"Make sure it works in the new UI too, with desktop and phone screenshots in light and dark mode."`

When a model's prose still reads like AI output, I route the rewrite to the dedicated `CONTENT_WRITER` role:

- `"This PR description reads like AI slop. Rewrite it clean, direct, and straightforward, or run it through the CONTENT_WRITER role."`

## 7. Control delegation speed and go AFK cleanly

I switch between full multi-lane autonomy and zero-subagent speed depending on the task:

- Full autonomy: `"Looks good, go ahead and build everything and complete everything. Do not stop."`
- Going AFK: `"Implement the plan once finalized yourself. I am going AFK, keep working until everything is done and settled."`
- Urgent small fix: `"How much time? No subagents; make the worker-level redirect and raise the PR now."`
- Status and next step: `"Where are we right now? That stack merged, what is next?"`
- Rebase and stack hygiene: `"Build this PR stacked on top of the evals PR, rebase onto latest main, and resolve conflicts."`

## 8. Recover from lost or wedged sessions

- From an exported dump: `"Resume the session context in <dump.zip> and compare what the PR implemented against my original request."`
- From a lost transcript: point a fresh session in the feature worktree at `~/.omp/agent/history.db`, the surviving plan files, and the PR diff (see [session-recovery-prompt.md](../templates/session-recovery-prompt.md)).

## Theme distribution across 4 months (2026-08-19 to 2026-12-16)

Measured across `history.db` (one prompt can match more than one theme):

| Theme | Aug 19 to Oct 14 (n = 839) | Oct 15 to Dec 16 (n = 567) |
|---|---|---|
| Evals, benchmarks, metrics, and measurements | 157 (18.7%) | 61 (10.8%) |
| Reviews, cross-model reviewer lanes, and rubric triage | 124 (14.8%) | 73 (12.9%) |
| Scope, minimal kernel/backend diff, and anti-bloat pushback | 75 (8.9%) | 50 (8.8%) |
| Decision logs, proposal docs, writing style, and anti-slop | 57 (6.8%) | 55 (9.7%) |
| Live browser UI, screenshots, prototypes, and SVG diagrams | 33 (3.9%) | 40 (7.1%) |
| Stacked PRs, rebases, conflicts, and single-PR enforcement | 44 (5.2%) | 29 (5.1%) |
| Production debugging, logs, alerts, and root cause | 60 (7.2%) | 21 (3.7%) |
| Prior art and cloning reference open-source harnesses | 31 (3.7%) | 19 (3.4%) |
| Parallel worktrees, lanes, and delegation overrides | 19 (2.3%) | 15 (2.6%) |
| AFK autonomy and continuous execution | 9 (1.1%) | 8 (1.4%) |
