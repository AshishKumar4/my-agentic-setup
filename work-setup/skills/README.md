# Skills catalog

This folder archives the 9 public skills installed in `~/.agents/skills/` on my work machine (snapshot taken 2026-12-16) and connects them to my authored workflow skills in [AshishKumar4/skills](https://github.com/AshishKumar4/skills).

Load counts below come from `read` tool calls targeting `skill://<name>` or `~/.agents/skills/<name>` across 1,274 OMP transcripts (67 top-level sessions + 1,207 subagent transcripts) from 2026-08-19 through 2026-12-16.

## Archived skills in this folder

| Skill | Origin | Role in workflow | 4-month loads |
|---|---|---|---|
| [cloudflare-agent-platform-hardening](cloudflare-agent-platform-hardening/SKILL.md) | Custom authored (public version from [AshishKumar4/skills](https://github.com/AshishKumar4/skills)) | Production bug review for Workers, Durable Objects, R2, Containers, Sandbox, and agent runtimes | 707 |
| [stop-slop](stop-slop/SKILL.md) | [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (MIT) | Strip AI prose patterns from PR descriptions, docs, comments, and replies | 200 |
| [humanizer](humanizer/SKILL.md) | [blader/humanizer](https://github.com/blader/humanizer) (MIT) | Rewrite stiff or chatbot-patterned prose into direct technical English | 63 |
| [thermo-nuclear-code-quality-review](thermo-nuclear-code-quality-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins) | Strict architectural audit targeting duplication, giant files, and shallow abstractions | Slash-invoked |
| [install-anti-slop](install-anti-slop/SKILL.md) | [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) | Install Oxlint rules that reject unsafe TypeScript casts, module mocks, and type widening | Setup-time |
| [plannotator-annotate](plannotator-annotate/SKILL.md) | `@plannotator/pi-extension` | Open markdown, config, HTML, or URLs in Plannotator for browser annotations | Slash-invoked |
| [plannotator-last](plannotator-last/SKILL.md) | `@plannotator/pi-extension` | Annotate the latest assistant message in Plannotator | Slash-invoked |
| [plannotator-review](plannotator-review/SKILL.md) | `@plannotator/pi-extension` | Review the current worktree diff or a PR URL in Plannotator | Slash-invoked |
| [find-skills](find-skills/SKILL.md) | [vercel-labs/skills](https://github.com/vercel-labs/skills) | Search and vet third-party skills on skills.sh | On demand |

## My authored workflow skills (in `AshishKumar4/skills`)

Before consolidating universal rules into [AGENTS.md](../AGENTS.md) on 2026-10-27, I distilled 6 core workflow skills from my session transcripts. They live in [AshishKumar4/skills](https://github.com/AshishKumar4/skills) alongside `tdd` and the consolidated `no-ai-slop` prose skill:

| Skill | Link | What it encodes | 4-month loads |
|---|---|---|---|
| `code-quality-audit` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/code-quality-audit/SKILL.md) | DRY, module depth, deletion test, real seams/adapters, type safety, anti-bloat | 69 |
| `planning-review` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/planning-review/SKILL.md) | Hard no-code planning boundaries, smallest correct design, plan critique | 61 |
| `review-fix-loop` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/review-fix-loop/SKILL.md) | Agree/disagree/clarify PR comment triage, CI checks, git hygiene | 47 |
| `prompt-evaluation` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/prompt-evaluation/SKILL.md) | Prompt bloat control, tool/mode gating, raw request inspection, eval triage | 21 |
| `root-cause-debug` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/root-cause-debug/SKILL.md) | Artifact-first timelines, ranked falsifiable hypotheses, feedback loops, cleanup | 18 |
| `frontend-polish` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/frontend-polish/SKILL.md) | Design-system alignment, semantic previews, responsive visual verification | On demand |
| `tdd` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/tdd/SKILL.md) | Red-green-refactor behavioral tests at public interfaces (replaced `test-driven-development`, 11 loads) | 11 |
| `no-ai-slop` | [SKILL.md](https://github.com/AshishKumar4/skills/blob/main/skills/no-ai-slop/SKILL.md) | Single consolidated prose skill merging `humanizer` and `stop-slop` | 7 |

## Project-local skill patterns (excluded from this repo)

Private codebases also carry repository-local skills that stay out of this public archive. Three patterns delivered the biggest payoff (see [knowledge-base/mining-skills-and-rubrics.md](../knowledge-base/mining-skills-and-rubrics.md) for how to build them for your own team):

1. Senior-reviewer rubric skills: distill recurring PR review feedback from your toughest staff reviewer into a local checklist loaded before plans, PRs, and AI-comment triage.
2. Frontend and UI convention skills: keep design-system usage, layout rules, browser tests, and dark/light/mobile checks in one repo-local skill.
3. Subsystem and debugging playbooks: keep auth invariants, capability boundaries, and production log-inspection workflows in focused skills that load only when touching that subsystem.

## Rules for using skills

- Load a skill only when the task needs that workflow. Never preload every skill into every prompt.
- Keep `SKILL.md` short and put long checklists in sibling `references/` files so routine turns pay zero token tax.
- Explicit user requirements, bug lists, and screenshots override skill checklists.
