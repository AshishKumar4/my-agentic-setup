# Operational templates

Copy-pasteable briefs, checklists, and prompt structures that put [AGENTS.md](../AGENTS.md) into practice.

| Template | When to use |
|---|---|
| [expert-lane-brief.md](expert-lane-brief.md) | Delegating a vertical slice to an `expert` dev lane in its own git worktree |
| [invariant-fix-brief.md](invariant-fix-brief.md) | Sending a bug or review finding back to a lane so it fixes the entire class, not one symptom |
| [adversarial-review-brief.md](adversarial-review-brief.md) | Running an independent cross-model plan review or diff review, plus triaging AI comments |
| [REVIEW.md](REVIEW.md) | Drop-in repo `REVIEW.md` template for AI reviewers and auto-merge gates (`[P0]`-`[P3]`, `MERGE-CONFIDENCE`, `NEEDS-A-PERSON`, "Do not flag") |
| [non-trivial-change-gate.md](non-trivial-change-gate.md) | Pre-edit working notes for architecture, concurrency, lifecycle, build, cache, or public API changes |
| [pr-description.md](pr-description.md) | Writing clean PR descriptions with real screenshots and SVG diagrams, zero boilerplate |
| [decision-log-entry.md](decision-log-entry.md) | Recording a measured architecture decision or reversing a prior logged decision |
| [session-recovery-prompt.md](session-recovery-prompt.md) | Resuming cleanly from `/dump all` or from a lost transcript using `history.db` and artifacts |
