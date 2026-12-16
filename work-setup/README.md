# Work setup

This folder captures my daily agentic development setup from my work machine (snapshot taken 2026-12-16). I run [oh-my-pi](https://github.com/can1357/oh-my-pi) (OMP) as the primary coding harness, paired with multi-model subagent lanes, git worktrees, and a small set of review and writing skills.

## Directory map

| Path | What it holds |
|---|---|
| [AGENTS.md](AGENTS.md) | Sanitized global rules loaded into every OMP session |
| [omp/README.md](omp/README.md) | OMP installation, version pinning, config rationale, and recovery habits |
| [omp/config.yml](omp/config.yml) | Sanitized model roles, compaction order, fallback settings, and reviewer overrides |
| [omp/models.yml](omp/models.yml) | Sanitized context-window override pattern backed by dated measurements |
| [omp/agents/expert.md](omp/agents/expert.md) | Custom `expert` dev-lane subagent definition |
| [skills/README.md](skills/README.md) | Skill catalog, upstream provenance, measured load counts, and local-skill patterns |
| [knowledge-base/prompting-playbook.md](knowledge-base/prompting-playbook.md) | Recurring prompting patterns distilled from recent OMP sessions |
| [knowledge-base/multi-agent-architecture.md](knowledge-base/multi-agent-architecture.md) | Lane topology, worktree integration flow, and risk-scaled review gates |
| [knowledge-base/writing-and-pr-standards.md](knowledge-base/writing-and-pr-standards.md) | Prose style, diagram preferences, PR structure, and decision logs |
| [knowledge-base/session-telemetry.md](knowledge-base/session-telemetry.md) | Measured OMP usage across 2026-10-15 to 2026-12-16 |

## Core principles behind this setup

1. Keep global rules explicit so prompts can stay short. Across 557 prompts from 2026-10-15 to 2026-12-16, my median prompt length was 85 characters because the baseline engineering bar lives in [AGENTS.md](AGENTS.md).
2. Separate builders from reviewers across model families. I write code with Anthropic or Google frontier models and run adversarial plan and diff reviews on OpenAI reasoning models.
3. Isolate parallel writers with git worktrees. Main orchestrates, plans, reviews, and merges; `expert` lanes own complete vertical slices in their own worktrees.
4. Demand direct evidence. Claims about bugs, performance, context limits, or fixes require real logs, code traces, live browser inspection, or measurements on the real runtime.
5. Keep diffs small and boring. Extend existing abstractions, delete dead or duplicated paths, and avoid unrequested backend or kernel changes.

## Companion library

My cross-harness symlinked skill library lives in [AshishKumar4/skills](https://github.com/AshishKumar4/skills). A copy of the work-machine global rules and `expert` agent definition also sits under [`work/`](https://github.com/AshishKumar4/skills/tree/main/work) in that repository.
