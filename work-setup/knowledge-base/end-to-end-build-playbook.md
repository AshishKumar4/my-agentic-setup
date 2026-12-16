# End-to-end build playbook

This is how a task actually moves on my machine from an initial message, spec, or bug report to a merged PR. I run 4 to 8 long-lived OMP sessions concurrently inside `cmux`, each anchored to its own sibling git worktree (I keep dozens of feature worktrees beside the main checkout rather than switching branches in one directory).

## Stage 1: ground in current code and prior art

Never design from memory or from an agent's guess about how the repo works.

- Start on latest `main`: `"Checkout latest main and tell me where things stand today."`
- Read existing machinery first. Before adding any new subsystem, assume a mechanism already exists and locate it.
- Clone prior art locally when designing an unfamiliar capability. For agentic features (subagents, memory, compaction, steering), I tell the agent: `"Clone oh-my-pi, Codex, and Hermes locally and compare how each one solves this exact problem before proposing our design."`
- Treat external inputs (PM specs, design threads, screenshots, teammate comments) as raw evidence packets. Paste them verbatim so the agent reasons from the primary source.

## Stage 2: design once, review adversarially, cut bloat

For anything non-trivial, I stay read-only until the architecture settles.

1. Fill out the [non-trivial change gate](../templates/non-trivial-change-gate.md): user-visible behavior, execution matrix, single-owner map, deletion test, rejected alternatives, expected diff, and verification plan.
2. Push back hard on scope and backend churn:
   - `"Are these backend or kernel changes necessary? We want zero or minimal kernel diff."`
   - `"Can we extend existing machinery instead of building a parallel system?"`
   - `"I do not want multiple PRs or phases. Give me one clean, complete PR."`
   - `"What is the cleanest, simplest solution? Compare options with pros, cons, and a one-line recommendation."`
3. Run an adversarial plan review on a different model family ([adversarial-review-brief.md](../templates/adversarial-review-brief.md)):
   - `"Have the plan reviewed by the reviewer agent, resolve valid findings, and give me the concrete final plan."`
   - For high-risk areas (architecture, security, auth, persisted schema, concurrency, lifecycle, build/CI), run two independent plan reviews before writing code.
4. Keep the plan short and concrete. If a probe or benchmark is needed to settle an open design question, run the probe before coding.

## Stage 3: implement whole, isolate writers

Once the plan is settled, I switch from exploration to full autonomous execution:

- `"Looks good, go ahead and implement everything. Do not stop."`
- `"Implement the plan once finalized yourself. I am going AFK, keep working until everything is done and settled."`

How execution splits depends on size and urgency:

- Small or urgent fixes stay inline in `main`. When speed matters, override delegation directly: `"No subagents; make the worker-level redirect and raise the PR now."`
- Large vertical features split independent slices across at most 3 `expert` lanes, each in its own sibling git worktree ([expert-lane-brief.md](../templates/expert-lane-brief.md)). Never use `git stash` because worktrees share one stash table.
- Dependent chains keep follow-ups and review fixes in the same `expert` lane so its context stays warm.

## Stage 4: verify on the real surface, then review

Before opening or updating a PR:

1. Run mechanical pre-review checks: old symbols deleted, single call site, red-before-green behavioral test per invariant, no stray debug logs, no unsafe casts (`any`, `unknown`, assertions).
2. Run typecheck, lint, build, and the tests that exercise the changed behavioral flow.
3. Verify the real runtime surface: live browser for UI (dark/light, desktop/390px phone), real deployed preview or API call for backend/platform code.
4. Run a cross-model diff review (and a second independent review for high-risk PRs or shared repos) plus your project's local review rubric skill if one exists.
5. For fixes, send an [invariant-driven fix brief](../templates/invariant-fix-brief.md) so the lane fixes the entire bug class rather than patching one line.

## Stage 5: ship clean PRs and stack cleanly

- Write the PR description with [pr-description.md](../templates/pr-description.md): user-facing behavior, non-obvious architecture, HTML/SVG diagrams (never Mermaid), real screenshots, and no `Commits`, `Verification`, or `Cleanup` boilerplate.
- If the agent's prose still reads like AI output, route it through `CONTENT_WRITER` (configured on a prose-strong model) with `stop-slop` and `humanizer`.
- When work naturally layers (for example an eval PR underneath a feature PR that moves that eval), stack PRs cleanly and rebase onto latest `main` as lower PRs merge: `"Build the feature PR stacked on top of the evals PR, and eliminate any redundant diffs."`

## Stage 6: review-fix loops until merge

After pushing, I drive the review-fix loop to completion:

- `"Check CI and address any new automated or human reviewer comments on the PR."`
- Classify every finding before editing: `agree`, `disagree` (with exact `file:line` evidence), `needs clarification`, `already fixed`, or `intentionally deferred`. Never obey a reviewer comment blindly.
- Resolve threads only after fixes are verified and pushed.
- If a PR turns out to solve a non-issue after checking production data, close it without hesitation (`"Close the PR for now"`).
- After merge, check status and move to the next slice (`"That stack merged. Where are we and what is next?"`) and remove finished worktrees by exact path (`git worktree remove <path>`).
