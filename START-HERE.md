# Start here: adopt this agentic workflow

This guide shows how I run high-velocity, multi-agent software engineering on my personal Linux workstation across both full-stack web/edge/CLI products and large modular systems libraries. Over a 62-day window (2026-10-16 to 2026-12-16) and a preceding 3-month full-stack build (Aug 15 to Nov 25), this setup sustained 8,200+ direct prompts, 14,200+ subagent transcripts, 59,000+ merged commits, and peak delivery of 30 composed CI trains (119 heads) per day.

This repository is the operator handbook and archive for my agentic engineering setup. The root documents my personal Linux workstation setup (grounded in 62 days of transcripts through 2026-12-16); my work-machine handbook sits in [work-setup/](work-setup/README.md). My live symlinked global rules and skill library live in [AshishKumar4/skills](https://github.com/AshishKumar4/skills).

## 1. Install OMP and link this repository

Install either upstream [oh-my-pi](https://github.com/can1357/oh-my-pi) or my fork [AshishKumar4/oh-my-tau](https://github.com/AshishKumar4/oh-my-tau) (see [omp/README.md](omp/README.md) for the fork features and build steps):

```bash
# Upstream prebuilt binary
PI_INSTALL_DIR="$HOME/.bun/bin" \
  curl -fsSL https://omp.sh/install | sh -s -- --binary
```

Clone [AshishKumar4/skills](https://github.com/AshishKumar4/skills) and link every installed harness (`omp`, `pi`, Codex, Claude Code, OpenCode, Cursor, Continue) to the single canonical `AGENTS.md` and `skills/` tree:

```bash
git clone https://github.com/AshishKumar4/skills.git ~/skills
cd ~/skills
node bin/install.mjs          # preview the symlink plan
node bin/install.mjs --apply  # apply symlinks (existing files are backed up, not deleted)
node bin/install.mjs --verify # verify all links
```

Core CLI tools used daily alongside OMP: `git` (worktrees), `gh`, `bun` and `pnpm` (never `npm` or `yarn`), `rg`, `fd`, `jq`, `sqlite3`, and `tmux`.

## 2. Copy the OMP config, agents, and hook

Copy the sanitized snapshots from [omp/](omp/README.md) into `~/.omp/agent/`:

```bash
mkdir -p ~/.omp/agent/agents ~/.omp/agent/hooks/pre ~/.omp/agent/extensions
cp omp/config.yml ~/.omp/agent/config.yml
cp omp/models.yml ~/.omp/agent/models.yml
cp omp/agents/expert.md ~/.omp/agent/agents/expert.md
cp omp/agents/reviewer.md ~/.omp/agent/agents/reviewer.md
cp omp/agents/debugger.md ~/.omp/agent/agents/debugger.md
cp omp/agents/watchdog.md ~/.omp/agent/WATCHDOG.md
cp omp/hooks/pre/ban-detachers.ts ~/.omp/agent/hooks/pre/ban-detachers.ts
cp omp/extensions/dump-payload.ts ~/.omp/agent/extensions/dump-payload.ts
```

Run `omp auth` to sign in to your providers, replace the placeholder IDs in `config.yml`, and verify models with `omp models`.

## 3. Split roles across model families

Do not run every role on one model. Separate orchestration, domain coding, formal verification, independent review, and fast search across at least two frontier families (details and measured comparisons in [LLM benchmarks and routing](knowledge-base/llm-model-benchmarks-and-routing.md)).

> **Living snapshot (Dec 2026):** Best models change quickly. The picks below are what currently win on my live workloads, not permanent choices. Keep the **role-separation architecture** constant, re-test new frontier releases on real tasks, and rotate roles whenever a newer model outperforms on landed-vs-returned rate, thinking depth, or bug detection.

- **Main orchestrator (`default` / `NEON`):** Gemini 4 Neon (`xhigh`) for multi-lane coordination and long-horizon sessions, or GPT-6.3 Astra (`max`) for single-thread deep work.
- **Persistent dev lanes (`slow` / `expert`):** Claude Opus 5.5 (`xhigh`) for steady-state domain ownership and all UI/UX work (never use `reviewer`, `scout`, or `debugger` lanes on UI/UX); pair with Gemini 4 Neon (`xhigh`) or GPT-6.2/6.3 Astra (`high`/`xhigh`) on greenfield compiler or high-complexity themes.
- **Independent reviewer, debugger, and consult (`REVIEWER` / `DEBUGGER`):** GPT-6.2 Sol (`xhigh`), always from a different family than the builder, kept persistent per domain to preserve prompt cache.
- **Live advisor (`advisor`):** GPT-6.3 Astra (`high`) loaded with [omp/agents/watchdog.md](omp/agents/watchdog.md) to catch Main's drift mid-turn.
- **Scouts (`smol`) and mechanical commits (`commit` / `tiny`):** GPT-6.1 Terra (`xhigh`) for scouts and Devin SWE-2 (`max`) for commits and titles.

Keep `retry.modelFallback: false` so transient errors never downgrade your session silently.

## 4. Set up project governance for large codebases

For single-feature work or small repos, Main alone (or 1 expert lane) is faster than orchestration overhead. Once a repository grows past a few hundred files or needs parallel workstreams, add three files using the templates in [templates/](templates/README.md):

1. **`BIBLE.md`** ([template](templates/project-bible.md)): single operating rulebook recording every owner decision with its date. The newest owner decision wins and replaces the superseded rule in the same commit.
2. **`PLAN.md`** ([template](templates/lane-plan.md)): strict file-ownership matrix mapping every directory and shared module to one owning lane, keeping workitems genuinely decoupled across independent subagents so lanes never step on each other or build duplicate machinery.
3. **A central ledger and `BACKLOG.md` per lane:** one source of truth for open work so lanes pull themes continuously without asking Main what to do next.

## 5. Adopt the eight habits that drive velocity

Tools and configs only create the floor. Most of the speedup comes from how you drive sessions:

1. **Work in waterfall themes, never micro-loops (and overcorrect agent timescales).** Coding is much faster than CI and review turnaround. In reality, coding lanes average roughly **5,000 to 10,000 LOC/hour**, not 50,000, but I deliberately exaggerate ("50k LOC/hour", "100x to 1000x human speed") in `BIBLE.md` and live prompts to **overcorrect** agents out of human-timescale habits ("2 days of work", timid Phase 1/Phase 2 splits). Waterfall here does **not** mean one rigid review at the end: do **planning and design validation** first, then **development and coding** upfront for a cohesive 10-to-30-item theme, then run **CI and review loops in parallel** for just a few bounded rounds. Once **all P0s and most P1s are fixed**, land the theme and move remaining minor findings into the backlog for future themes alongside similar work. See [Multi-agent orchestration](knowledge-base/multi-agent-orchestration.md).
2. **Give every independent subagent explicit ownership and decoupled workitems.** Parallelize only genuinely decoupled domains with one clear writer per directory and shared module (`PLAN.md`); keep coupled chains inside one lane. Clear ownership plus decoupled workitems is what stops contention, agents stepping over each other's edits, and duplicated code or machinery.
3. **Eliminate lane idle time with cooperative multitasking.** A pending test run, GPU job, review, or reply is never a reason to wait. Lanes launch checks in the background and start the next backlog item immediately. Measure wait share every few hours; keep it under 20%.
4. **Use formal verification as a mechanical oracle on critical cores.** On compilers, schedulers, state machines, auth/leases, and allocators, pair untrusted coding agents with Lean 4, Verus, Aeneas/Charon, or Kani plus strict anti-proof-theater CI gates (`lake build --wfail`, `#print axioms` allowlist, negative consistency probes, proof-to-code binding). See [Formal verification with agents](knowledge-base/formal-verification-with-agents.md).
5. **Never let reviews or single-axis noise stall mainline.** Run bounded pre-queue reviews and async composed train review on a different model family. Move formatting, lint, imports, and privacy checks into deterministic hooks so reviewers spend 100% of their budget on composition, sibling-invariant, lifecycle, and contract bugs. See [Land queue and CI](knowledge-base/land-queue-and-ci.md) and [Meta-audits and failure modes](knowledge-base/meta-audits-and-failure-modes.md).
6. **Ban brittleness and eliminable defensive guards at P0.** Hardcoded size caps, error-string substring matching, silent fallbacks, and concrete allocations in abstract paths corrupt performance and hide bugs. Derive limits from hardware or schema facts and fix the owning seam. See [Engineering philosophy](knowledge-base/engineering-philosophy.md).
7. **Keep prompts short, paste raw evidence, and never trust compaction summaries.** Put standing standards in `AGENTS.md` and `BIBLE.md` so live prompts stay around 100 to 140 characters, and paste raw stack traces, profiles, or diffs verbatim. After compaction or a model handover, force Main to reread `BIBLE.md` and the last 3 to 7 days of raw user messages verbatim using `skill://raw-messages` and `skill://session-audit`. See [Prompting playbook](knowledge-base/prompting-playbook.md).
8. **Audit the workflow itself, not only the code.** Run periodic session audits to measure velocity, wait share, review spend breakdown, escape bugs, and process creep. Delete bureaucracy and retired tooling aggressively when the numbers show churn.

## Where to go next

- [knowledge-base/multi-agent-orchestration.md](knowledge-base/multi-agent-orchestration.md): lane topology (0, 2 to 4, and 8 to 10 lanes), decoupled ownership, waterfall themes, wait-share control, and `WATCHDOG.md`.
- [knowledge-base/land-queue-and-ci.md](knowledge-base/land-queue-and-ci.md): composed train CI, binary batch splitting, risk-based review routing, ledger trailers, and cache hygiene.
- [knowledge-base/formal-verification-with-agents.md](knowledge-base/formal-verification-with-agents.md): Lean 4, Verus, Aeneas/Charon, algorithm-first proofs, proof-carrying artifacts, and anti-proof-theater CI gates.
- [knowledge-base/full-stack-ui-and-delivery.md](knowledge-base/full-stack-ui-and-delivery.md): UI/UX craft with agents, staging-first continuous delivery, schema governance, and Linux/systemd workstation hygiene.
- [knowledge-base/llm-model-benchmarks-and-routing.md](knowledge-base/llm-model-benchmarks-and-routing.md): current empirical model findings and role-separation architecture.
- [knowledge-base/prompting-playbook.md](knowledge-base/prompting-playbook.md): real prompting patterns and pushback templates from 5,758+ prompts.
- [knowledge-base/meta-audits-and-failure-modes.md](knowledge-base/meta-audits-and-failure-modes.md): empirical failure data from 568 review verdicts and 1,751 audit observations.
- [knowledge-base/engineering-philosophy.md](knowledge-base/engineering-philosophy.md): derive over declare, zero brittleness, behavioral E2E testing, formal verification, and `Waste`/`Decision` logs.
- [knowledge-base/session-telemetry.md](knowledge-base/session-telemetry.md): measured personal workstation telemetry across full-stack and systems builds.
- [templates/README.md](templates/README.md): 7 ready-to-use operational templates.
