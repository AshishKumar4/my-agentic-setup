# Work setup

This folder is the complete handbook and archive of my daily coding-agent setup from my work machine (snapshot taken 2026-12-16, grounded in 1,406 prompts and 1,274 OMP session transcripts from 2026-08-19 to 2026-12-16).

New here and want to adopt this workflow? Begin with [START-HERE.md](START-HERE.md).

## Directory map

| Path | What it holds |
|---|---|
| [START-HERE.md](START-HERE.md) | 15-minute teammate onboarding guide (install, wire rules, map roles, first 5 habits) |
| [AGENTS.md](AGENTS.md) | Sanitized global rules loaded into every OMP session |
| [omp/README.md](omp/README.md) | OMP setup, version pinning, model role rationale, compaction tuning, and recovery |
| [omp/config.yml](omp/config.yml) | Sanitized model roles, compaction order, fallback settings, and reviewer overrides |
| [omp/models.yml](omp/models.yml) | Sanitized context-window override pattern backed by dated measurements |
| [omp/agents/expert.md](omp/agents/expert.md) | Custom `expert` dev-lane subagent definition |
| [templates/README.md](templates/README.md) | 8 copy-pasteable templates (lane briefs, fix briefs, reviews, `REVIEW.md` auto-merge contract, gates, PRs, decision logs, recovery) |
| [skills/README.md](skills/README.md) | Catalog of 9 archived public skills + links to my 6 authored workflow skills |
| [knowledge-base/end-to-end-build-playbook.md](knowledge-base/end-to-end-build-playbook.md) | How a task runs from spec or bug report to merged PR (worktrees, stacked PRs, AFK runs) |
| [knowledge-base/prompting-playbook.md](knowledge-base/prompting-playbook.md) | Authentic prompting patterns, pushback phrasing, and steering habits |
| [knowledge-base/multi-agent-architecture.md](knowledge-base/multi-agent-architecture.md) | Main + `expert`/`scout`/`reviewer`/`security-reviewer` lane topology and git integration flow |
| [knowledge-base/evals-and-benchmarking.md](knowledge-base/evals-and-benchmarking.md) | Behavioral trajectory evals, real-deployment measurement, and model benchmarking |
| [knowledge-base/debugging-and-root-cause.md](knowledge-base/debugging-and-root-cause.md) | Two-root-causes rule, "$1000 bet" self-challenge, and evidence-first debugging |
| [knowledge-base/ui-and-visual-craft.md](knowledge-base/ui-and-visual-craft.md) | Clickable real-component prototypes, full-size dark/light/phone inspection, HTML/SVG over Mermaid |
| [knowledge-base/writing-and-pr-standards.md](knowledge-base/writing-and-pr-standards.md) | ASD-STE100 + Zinsser + anti-slop prose, PR structure, commit messages, decision logs |
| [knowledge-base/principal-review-rubric.md](knowledge-base/principal-review-rubric.md) | Universal principal-engineer review rubric: architectural instincts, pushback triggers, AI-noise filtering, prompt/tool audit, and 10-point pre-submit gate |
| [knowledge-base/mining-skills-and-rubrics.md](knowledge-base/mining-skills-and-rubrics.md) | How I turn git history, staff-reviewer feedback, and prompt transcripts into skills and rules |
| [knowledge-base/session-telemetry.md](knowledge-base/session-telemetry.md) | Measured 4-month OMP usage across 1,406 prompts and 1,274 transcripts |

## Core principles behind this setup

1. Put standing standards in [AGENTS.md](AGENTS.md) so prompts stay short. Across 1,406 prompts over 4 months, my median prompt length was 96 characters.
2. Separate builders from reviewers across model families. I build with Anthropic or Google frontier models and run independent adversarial plan and diff reviews on OpenAI reasoning models (34.9% of all 1,469 subagent spawns were `reviewer` lanes).
3. Isolate parallel writers with git worktrees. Main orchestrates, plans, reviews, and merges; capped `expert` lanes own whole vertical slices in dedicated sibling worktrees.
4. Measure on the real runtime, never from guesses or mocks. Every root cause, optimization, eval claim, and context-window override requires direct evidence and survives the "$1000 bet" check.
5. Keep diffs small, whole, and boring. Build complete single PRs instead of phased MVPs, keep backend/kernel diffs minimal, delete duplicated paths, and compound lessons back into skills and rules.

## Companion library

My cross-harness symlinked skill library lives in [AshishKumar4/skills](https://github.com/AshishKumar4/skills). A copy of the work-machine global rules and `expert` agent definition also sits under [`work/`](https://github.com/AshishKumar4/skills/tree/main/work) in that repository.
