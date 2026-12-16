# My agentic setup

This repository is the archive and operator handbook of how I configure coding agents, orchestrate multi-agent lanes, prompt, debug, evaluate, and ship production code.

All files here are sanitized for public sharing. Credentials, internal hostnames, private repositories, employer-specific skills, colleague names, and personal filesystem paths are excluded.

## Personal workstation setup (root)

New here and want to adopt how I build with agents? Start with [START-HERE.md](START-HERE.md).

The files at the repository root document my personal Linux workstation setup across both full-stack web/edge/CLI product builds and large modular systems libraries (grounded in 62 days of raw OMP transcripts from 2026-10-16 to 2026-12-16: 5,758 human prompts, 739 `ask` answers, 9,825 subagent transcripts, and 46,683 commits on Dew `main`, plus a preceding 3-month full-stack build with 12,693 commits, ~2,470 prompts, and 4,413 subagents).

| Path | What it holds |
|---|---|
| [START-HERE.md](START-HERE.md) | 15-minute onboarding guide and the eight habits behind this setup's velocity |
| [AGENTS.md](AGENTS.md) | Sanitized snapshot of my personal global rules (live symlinked copy lives in [AshishKumar4/skills](https://github.com/AshishKumar4/skills)) |
| [omp/README.md](omp/README.md) | Personal OMP fork overview, model role split, compaction safety, hooks, and build steps |
| [omp/config.yml](omp/config.yml) | Sanitized model roles, fallback chains, compaction order, memory backend, and tool flags |
| [omp/models.yml](omp/models.yml) | Sanitized 1.05M context-window overrides and custom gateway model pattern |
| [omp/agents/expert.md](omp/agents/expert.md) | Persistent waterfall dev-lane agent (`@slow`, worktree isolation, cooperative multitasking, zero-brittleness rules) |
| [omp/agents/reviewer.md](omp/agents/reviewer.md) | Two-axis correctness + design reviewer (`@REVIEWER`, 8-point P0 anti-pattern hunt, cross-boundary sweep) |
| [omp/agents/debugger.md](omp/agents/debugger.md) | Root-cause diagnosis agent (`@DEBUGGER`, minimal repro loop, evidence contract, never ships fixes) |
| [omp/agents/watchdog.md](omp/agents/watchdog.md) | Live advisor prompt catching Main's recurring orchestration drift mid-turn |
| [omp/hooks/pre/ban-detachers.ts](omp/hooks/pre/ban-detachers.ts) | Pre-tool hook blocking `setsid`, `nohup`, and `disown` so background jobs always wake `wait` |
| [omp/extensions/dump-payload.ts](omp/extensions/dump-payload.ts) | Opt-in wire-payload dumper for verifying prompt-cache breakpoints |
| [templates/README.md](templates/README.md) | 7 copy-pasteable templates (`BIBLE.md`, `PLAN.md`, waterfall briefs, composed reviews, twice-daily audits, handovers, session audits) |
| [knowledge-base/multi-agent-orchestration.md](knowledge-base/multi-agent-orchestration.md) | Persistent domain lanes (0, 2 to 4, and 8 to 10 lanes), decoupled ownership, waterfall themes, cooperative multitasking, `agent://` actor messaging, and live advisor watchdogs |
| [knowledge-base/land-queue-and-ci.md](knowledge-base/land-queue-and-ci.md) | Composed train CI (peaking at 30 trains and 119 heads/day), binary batch splitting, risk-based review routing, ledger trailers, and cache hygiene |
| [knowledge-base/formal-verification-with-agents.md](knowledge-base/formal-verification-with-agents.md) | Formal verification with Lean 4, Verus, Aeneas/Charon, and Kani: verified cores, unbounded Rust proofs, algorithm-first proofs, and anti-proof-theater CI gates |
| [knowledge-base/full-stack-ui-and-delivery.md](knowledge-base/full-stack-ui-and-delivery.md) | UI/UX craft with coding agents, staging-first continuous delivery, schema governance, and Linux/systemd workstation hygiene |
| [knowledge-base/llm-model-benchmarks-and-routing.md](knowledge-base/llm-model-benchmarks-and-routing.md) | Living December 2026 model snapshot and durable role-separation architecture across Opus, Neon, Astra, Sol, Fable, Sonnet, Terra, and SWE-2 |
| [knowledge-base/prompting-playbook.md](knowledge-base/prompting-playbook.md) | Real prompting style, blunt steering, raw evidence packets, anti-bureaucracy pushback, and compaction recovery |
| [knowledge-base/meta-audits-and-failure-modes.md](knowledge-base/meta-audits-and-failure-modes.md) | The 95% escape-bug audit, 568-verdict reviewer spend breakdown, 32-P0 brittleness audit, 85% layered-review proof, and Main's 12 failure modes |
| [knowledge-base/engineering-philosophy.md](knowledge-base/engineering-philosophy.md) | Derive over declare, zero brittleness, fast by default, deep modules, behavioral E2E testing, formal verification, and `Waste`/`Decision` logs |
| [knowledge-base/session-telemetry.md](knowledge-base/session-telemetry.md) | Measured personal workstation telemetry across full-stack and systems builds |

## Work-machine setup (`work-setup/`)

- [work-setup/START-HERE.md](work-setup/START-HERE.md): 15-minute setup and adoption guide for teammates.
- [work-setup/README.md](work-setup/README.md): full index covering sanitized [oh-my-pi](https://github.com/can1357/oh-my-pi) (OMP) configs, global rules (`AGENTS.md`), custom `expert` dev lane, 8 copy-pasteable templates (including an auto-merge `REVIEW.md` contract), 9 archived public skills, 10 deep workflow playbooks (including a principal-engineer review rubric), and 4-month measured telemetry (1,406 prompts and 1,274 transcripts through 2026-12-16).

## Related repositories

- [AshishKumar4/skills](https://github.com/AshishKumar4/skills): my cross-harness global instructions and symlinked skill library (`omp`, `pi`, Codex, Claude Code, OpenCode, Cursor, Continue), including my authored workflow skills (`code-quality-audit`, `planning-review`, `review-fix-loop`, `root-cause-debug`, `frontend-polish`, `prompt-evaluation`, `no-ai-slop`, `thermo-nuclear-code-quality-review`, `raw-messages`, `session-audit`, `dedup-audit`, `session-cost`, `launch-video`). The work-machine rules snapshot also sits under [`work/`](https://github.com/AshishKumar4/skills/tree/main/work) in that repository.
- [AshishKumar4/oh-my-tau](https://github.com/AshishKumar4/oh-my-tau): my OMP fork with native Antigravity CLI state synchronization, Codex CLI wire parity, multi-account credential pools with per-family holds, prefix-bound compaction safety, live mid-turn advisor steering, and giant-session performance fixes.
