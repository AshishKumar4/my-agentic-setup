# Multi-agent architecture and worktree flow

I run OMP as a hub-and-spoke system. The main session owns planning, briefing, git integration, conflict resolution, deploys, and communication with me. Subagents own bounded research, isolated implementation slices, or independent audits.

## Lane roles

| Lane | Agent type | Model role / override | Can edit files? | Allowed children | Primary job |
|---|---|---|---|---|---|
| Main | Top-level session | `default` | Yes (small fixes, integration, UI review) | Any lane | Orchestrate, plan, brief, merge, verify, talk to user |
| Dev lane | `expert` ([expert.md](../omp/agents/expert.md)) | `@default` | Yes, inside its own git worktree only | `scout`, `task`, `reviewer`, `security-reviewer` | Own one vertical slice end to end: design, code, tests, local commits |
| Research lane | `scout` | `smol` (`claude-sonnet-5-5:xhigh`) | No | None | Fast read-only codebase search, git archaeology, compressed handoffs |
| Review lane | `reviewer` | `gpt-6.3-astra` (different model family) | No | None | Adversarial plan and diff review, bugs, regressions, bloat, type holes |
| Security lane | `security-reviewer` | `gpt-6.3-astra` | No | None | Evidence-backed vulnerability and trust-boundary audit |
| Diagnosis lane | `task` | `task` (`claude-fable-5-2:xhigh`) | No (by global rule) | None | Deep debugging, second opinions when stuck, validation |
| Mechanical lane | `sonic` | `smol` | Mechanical only | None | Strictly mechanical transforms or data collection (rarely used: 1 of 676 spawns) |

## Concurrency and delegation rules

1. Cap `expert` lanes at three in parallel. Spawn them only for independent slices whose files do not collide.
2. Keep dependent chains in one lane. Send review fixes and follow-ups back to the `expert` lane that built the slice in a single batch so its context accumulates.
3. Fan out `scout` lanes freely for broad read-only exploration, but keep one- or two-call lookups inline in `main`.
4. Never give dev work to `task`, `reviewer`, or `sonic`, and never let an `expert` spawn another `expert`.
5. Keep UI and UX work out of `scout`, `reviewer`, and `task` lanes. The `expert` lane that builds a UI inspects it at full size, and `main` performs the required review by viewing the rendered surface before I see it.
6. Brief every lane as if it starts blank. Include full context, exact target worktree/files, acceptance criteria, and an output contract (commits, `file:line`, commands run, review findings, open risks).
7. Brief fix passes by naming the invariant, asking the lane to find every instance of that bug class, and requiring an adversarial self-audit. Never send a shallow "fix these 3 bullets" brief.
8. Verify lane claims before merging. A subagent report is a claim, not proof. Main reads the diff, runs mechanical checks (old symbol removed, single call site, red-first test), and runs final verification after integration.

## Git worktree and integration protocol

Parallel writers never share a checkout and never use `git stash` (all worktrees of a repo share one stash table).

```text
main (user's branch)
  └── integration/<topic>        (local branch owned by Main)
        ├── lane/slice-a         (worktree ../repo-slice-a, owned by Expert A)
        ├── lane/slice-b         (worktree ../repo-slice-b, owned by Expert B)
        └── lane/slice-c         (worktree ../repo-slice-c, owned by Expert C)
```

Workflow:

1. Main creates a local `integration/<topic>` branch from the current branch.
2. Each `expert` lane gets one dedicated sibling worktree (absolute paths for every edit) and reuses it across batches by cutting a fresh branch from the integration tip.
3. Lanes commit locally inside their own worktrees. They never push, open PRs, or deploy.
4. Before a lane edits a file in another lane's area, it asks `main`.
5. After each batch, `main` dry-runs `git merge-tree` between every active lane tip and `integration/<topic>` (and between lane pairs), sending predicted conflicts back to both lanes early.
6. Main merges verified lane commits into `integration/<topic>` and confirms landing with `git merge-base --is-ancestor <lane-sha> integration/<topic>`.
7. After a batch merges, active lanes finish their current commit and merge the new integration tip so no lane falls more than one batch behind.
8. When a lane finishes, it removes only the worktree it created using `git worktree remove <exact-path>` (never `--force`).
9. Moving integrated work onto the user's branch, pushing, opening PRs, and deploying happen only on explicit request.

## Risk-scaled review matrix

Review depth scales with blast radius (from [AGENTS.md](../AGENTS.md)):

| Change type | Required review |
|---|---|
| Mechanical edit under ~30 lines, or applying a reviewer's own finding | None |
| Non-gating workflow tooling (reports, ops helpers) | None; fix forward |
| Dedupes, tests, docs, tools, CI | One reviewer |
| General product code | One reviewer; `main` approves public API changes |
| New CI or lint gate that can block landing | One reviewer; `main` approves |
| Security, auth, data loss, persisted schema, concurrency, lifecycle, architecture | Two independent reviewers on different models (plan review before edits, diff review before push) |

Review runs in one pass: the owning lane resolves every valid finding and lands. A confirm pass runs only for P1 (release-blocking production defect). Test-only gaps are P2 at most.
