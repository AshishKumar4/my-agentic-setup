# Skills catalog

This folder archives the public skills installed in `~/.agents/skills/` on my work machine (snapshot taken 2026-12-16). Each skill lives in its own directory with `SKILL.md` as the entrypoint.

## Archived skills

| Skill | Origin | Role in workflow | Measured loads (2026-10-15 to 2026-12-16) |
|---|---|---|---|
| [cloudflare-agent-platform-hardening](cloudflare-agent-platform-hardening/SKILL.md) | Custom authored (public version from [AshishKumar4/skills](https://github.com/AshishKumar4/skills)) | Production bug review for Workers, Durable Objects, R2, Containers, Sandbox, and agent runtimes | 326 |
| [stop-slop](stop-slop/SKILL.md) | [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) (MIT) | Strip AI prose patterns from PR descriptions, docs, comments, and replies | 104 |
| [humanizer](humanizer/SKILL.md) | [blader/humanizer](https://github.com/blader/humanizer) (MIT) | Rewrite stiff or chatbot-patterned prose into direct technical English | 26 |
| [thermo-nuclear-code-quality-review](thermo-nuclear-code-quality-review/SKILL.md) | [cursor/plugins](https://github.com/cursor/plugins) | Strict architectural audit targeting duplication, giant files, and shallow abstractions | 0 (loaded via slash command or personal library) |
| [install-anti-slop](install-anti-slop/SKILL.md) | [dmmulroy/anti-slop](https://github.com/dmmulroy/anti-slop) | Install Oxlint rules that reject unsafe TypeScript casts, module mocks, and type widening | 0 in this window (setup-time skill) |
| [plannotator-annotate](plannotator-annotate/SKILL.md) | `@plannotator/pi-extension` | Open markdown, config, HTML, or URLs in Plannotator for browser annotations | Slash-invoked |
| [plannotator-last](plannotator-last/SKILL.md) | `@plannotator/pi-extension` | Annotate the latest assistant message in Plannotator | Slash-invoked |
| [plannotator-review](plannotator-review/SKILL.md) | `@plannotator/pi-extension` | Review the current worktree diff or a PR URL in Plannotator | Slash-invoked |
| [find-skills](find-skills/SKILL.md) | [vercel-labs/skills](https://github.com/vercel-labs/skills) | Search and vet third-party skills on skills.sh | 0 in this window |

Load counts above come from `read` tool calls targeting `skill://<name>` or `~/.agents/skills/<name>` across 31 top-level sessions and 440 subagent transcripts from 2026-10-15 to 2026-12-16.

Note on prose skills: my cross-harness library in [AshishKumar4/skills](https://github.com/AshishKumar4/skills) consolidated `humanizer` and `stop-slop` into a single `no-ai-slop` skill to avoid competing triggers. My work machine kept both installed separately during this window, so both appear here as archived.

## Project-local skill patterns (excluded from this repo)

In day-to-day work I also rely on repository-local skills that belong to private codebases and stay out of this public archive. Three patterns gave the highest return:

1. Senior-reviewer rubric skills. When a principal engineer or maintainer leaves recurring architectural feedback across dozens of PRs, extract the durable principles and concrete red flags into a local review skill. Load it before opening a PR, writing a plan, or triaging automated review comments. This cuts repeat review cycles far more than generic lint rules.
2. Frontend and UI convention skills. Keep component-library usage, layout rules, browser-test recipes, and visual verification steps in one repo-local skill so agents stop reinventing UI primitives or skipping dark-mode and mobile checks.
3. Integration and debugging playbooks. Store auth handoff invariants, capability boundaries, and production log-inspection workflows in focused skills that load only when an agent touches that subsystem.

## Rules for using skills

- Load a skill only when the task needs that workflow. Never preload every skill into every prompt.
- Keep `SKILL.md` short and route long checklists into `references/` files so routine turns pay zero token tax.
- Explicit user requirements, bug lists, and screenshots override skill checklists.
