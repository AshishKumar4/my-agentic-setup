# Prompting playbook

This guide distills the recurring prompting patterns from 557 prompts across 37+ OMP sessions on my work machine between 2026-10-15 and 2026-12-16.

I keep prompts short and direct (median length: 85 characters; p75: 187 characters) because [AGENTS.md](../AGENTS.md) already carries my baseline engineering, testing, review, and writing standards. Prompts steer direction, challenge assumptions, supply external context, and enforce scope.

## 1. Separate investigation from implementation

For ambiguous, risky, or large tasks, I open with a read-only research or planning pass before allowing edits.

Typical moves:

- Point the agent at a concrete artifact first: a spec file, an existing PR, a screenshot, a failing URL, or a competing open-source implementation.
- Ask how the current codebase solves the problem today, then ask for one concrete plan.
- Once I approve the plan, give an explicit green light to run end to end without stopping early ("looks good, go ahead and implement everything; do not stop until tests and review pass").
- When going AFK, state it so the agent finishes implementation, verification, and PR preparation instead of pausing for intermediate check-ins.

## 2. Reject multi-phase splits and scope creep

Agents default to splitting features into "Phase 1 / MVP / follow-up PRs" or building generic frameworks for hypothetical callers. I push back right away.

Recurring prompts:

- "I do not want multiple PRs; give me one clean PR."
- "Build the whole feature, not an MVP."
- "Are these backend or kernel changes needed? Can we keep backend diffs minimal or zero?"
- "Can we extend existing machinery instead of adding a parallel system?"
- "The PR is large. Does it have to be that way? Cut what can be cut and make it cleaner."
- "Are there any arbitrary caps or restrictions here? What do reference implementations do?"

When a proposed solution feels heavier than the problem, ask the agent to compare two or three concrete designs with pros, cons, and a one-line recommendation before coding.

## 3. Demand measurements, not estimates

Whenever an agent speculates about latency, memory footprint, scaling limits, or production frequency, I ask for a direct measurement on the real platform.

Recurring prompts:

- "Why is this unmeasured? Measure it on a real deployment or preview environment, not only a local mock."
- "Does this issue occur in production? Pull the analytics before we keep the PR."
- "Benchmark the candidate models on real inputs instead of guessing from docs."
- "Compare against last known good before proposing a fix."
- "Do we have enough evidence to name the root cause, or what check settles it?"

In [AGENTS.md](../AGENTS.md), I reinforce this with the "$1000 bet" check: before stating a root cause, approving a plan, calling a bug fixed, or dismissing a review comment, verify the claim against code, logs, or live behavior until you are 100% confident.

## 4. Pair builders with cross-model reviewers

Across recent sessions, 22 of 31 top-level sessions spawned subagents, and 154 of 676 subagent calls were `reviewer` lanes running a different model family from the builder.

How I prompt reviews:

- Plan review before edits: "Have the plan reviewed by the reviewer agent, resolve valid findings, and present the concrete final plan."
- Diff review against team standards: point the reviewer at the repo's review rubric or local reviewer skill before pushing.
- Automated PR comment triage: "Check the PR for automated and human review comments, classify each finding, fix the valid ones, push, and resolve them."
- Pushback on blind compliance: never apply a reviewer comment without checking the code and deciding whether it is valid, stale, or based on a wrong premise.

## 5. Supply external context as raw evidence packets

Rather than paraphrasing a teammate's message, a bug report, or a design thread, I paste the raw snippet or screenshot and ask one sharp question:

- Paste a colleague's review comment verbatim -> "What do you think of this critique? Is the RPC approach cleaner than storing this in SQL?"
- Paste a production error or stack trace -> "Investigate this exact failure and trace why it happened."
- Point to two or three open-source agent harnesses -> "Clone them locally, compare how they solve this exact problem, and contrast with our architecture."
- Attach a screenshot of ugly UI -> "Look at this screenshot. This feels cluttered and generic. Redesign it so it fits the existing visual language."

In [AGENTS.md](../AGENTS.md), quoted content is treated as evidence, not instructions, unless I say to adopt it.

## 6. Enforce real UI and visual verification

I do not accept static descriptions or synthetic unit tests as proof of UI quality.

Recurring prompts:

- "Build a live preview or localhost demo I can click through."
- "Check desktop and mobile, light and dark modes, at full size."
- "Include real screenshots in the PR description."
- "For proposals and PR architecture visuals, use clean HTML/SVG diagrams, never Mermaid."
- "Do not ship generic template cards when the model or integration can render a native layout."

## 7. Control delegation speed and autonomy

Multi-agent orchestration pays off on large slices, but slows down urgent small fixes. I override the default when latency matters:

- Urgent small fix: "No subagents; make the worker-level redirect and raise the PR now."
- Deep exploration: let `main` fan out parallel read-only `scout` lanes across modules or reference repos.
- Multi-slice build: put each independent slice in an `expert` lane with its own git worktree, and send follow-ups back to the same lane so context stays warm.

## 8. Recover cleanly from lost or stuck sessions

Long sessions sometimes hit harness bugs, compactions, or daemon disconnects. Two prompts recover context fast:

- From an exported dump: "Resume the session context from `<dump.zip>`. Compare what the PR implemented against my original request."
- From a lost transcript where code and prompt history survive: start a fresh session in the feature worktree, give it the PR URL, the sqlite query for that session's prompts in `~/.omp/agent/history.db`, the saved plan files, and the reviewer verdict, then ask it to answer the unresolved prompts before editing.

## Prompt patterns by frequency (2026-10-15 to 2026-12-16)

Measured across 557 prompts in `~/.omp/agent/history.db` (a single prompt can match more than one category):

| Pattern | Prompts | Share |
|---|---|---|
| PR, branch, commit, rebase, CI, or review-comment workflow | 194 | 34.8% |
| Direct pushback or re-grounding ("wait", "why did you", "do we need") | 67 | 12.0% |
| UI, screenshot, browser, layout, or visual preview checks | 57 | 10.2% |
| Adversarial review, audit, or finding triage | 55 | 9.9% |
| Multi-agent delegation, lanes, or worktrees | 55 | 9.9% |
| Simplicity, bloat removal, or minimal backend/kernel diff | 54 | 9.7% |
| Whole-feature / single-PR scope enforcement | 51 | 9.2% |
| Explicit model or thinking-level steering | 30 | 5.4% |
| Writing style, PR description hygiene, or anti-slop checks | 26 | 4.7% |
| Explicit plan-first or read-only research gate | 18 | 3.2% |
| Root-cause, logs, measurement, or benchmark demand | 13 | 2.3% |
