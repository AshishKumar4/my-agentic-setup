# Mining history into skills, rubrics, and rules

The biggest compounding habit in my setup is turning repeated engineering pain, production bug history, and code-review feedback into durable skills and compact global rules. Every few weeks, I mine my own history so agents stop making the same mistakes twice.

## 1. Mine production git history into a hardening skill

My most loaded skill (`cloudflare-agent-platform-hardening`, 707 loads across 4 months) came from mining thousands of production bug-fix commits:

1. Scan commit history and post-incident fixes for defects that slipped past ordinary unit tests (lost durable work, stale async writes, unsafe container replacement, credential boundary leaks, unbounded scans, reconnect drift).
2. Extract the underlying failure mechanism and its observable preconditions, stripping every project-specific file path, hostname, commit SHA, and internal identifier.
3. Structure the skill in two layers:
   - A short `SKILL.md` that forces the agent to read active code and form repo-specific hypotheses first (preventing confirmation bias).
   - Focused `references/*.md` files (grouped by surface: storage, containers, security, deployment, realtime clients) loaded only when preconditions match.
4. Validate the finished skill against a separate codebase to confirm it catches real bugs without false-positive noise.

## 2. Distill a senior reviewer's feedback into a local review rubric

On any team with a strong staff engineer or maintainer, the same architectural comments appear across dozens of PRs: keeping kernel/core diffs small, deleting parallel mechanisms, questioning unnecessary config flags, demanding crisp comments, and checking security boundaries.

How to build a team-local review skill (keep it private in `~/.agents/skills/` or `<repo>/.agents/skills/` if it quotes internal PRs):

1. Collect 100+ of that reviewer's PR comments, review summaries, and design-doc feedback (plus repo `REVIEW.md` and `AGENTS.md`).
2. Cluster the feedback into concrete, actionable rules: what gets approved quickly, what triggers pushback, exact anti-patterns, and examples of minimal vs bloated diffs.
3. Write a compact `SKILL.md` summary (under ~10 KB) with a deeper reference doc beside it for edge cases.
4. Load the skill at three moments:
   - Before finalizing a non-trivial plan
   - Before pushing a PR and writing its description
   - When triaging automated review comments to decide what is actually worth fixing vs pushing back on

This single pattern was loaded 168 times in 4 months on my work machine and eliminated entire rounds of avoidable PR rework.

## 3. Mine your own prompt history to tighten `AGENTS.md`

Every time you catch yourself repeating the same frustration across sessions ("no phases", "why not measured?", "no Mermaid", "fix both root causes", "do not suppress alerts"), that friction belongs in `AGENTS.md` or a focused skill rather than your next prompt.

How I ran this loop in October 2026:

1. Query `~/.omp/agent/history.db` (and earlier harness transcripts) for recurring corrections, pushback phrases, and wasted turns.
2. Promote universal engineering standards into `AGENTS.md` and move specialized multi-step workflows into skills (`code-quality-audit`, `planning-review`, `review-fix-loop`, `root-cause-debug`, `frontend-polish`, `prompt-evaluation`).
3. Keep `AGENTS.md` ruthless and concrete. Comparing my `AGENTS.md` before and after the 2026-10-27 rewrite (136 lines -> 207 lines) shows every added rule came from a concrete failure mode:
   - Agents skipping recorded facts -> added rule precedence and "read decision logs and transcripts before proposing."
   - Agents shipping half-done "Phase 1" PRs -> added "design whole, build whole; no phases or MVP."
   - Parallel agents stepping on each other's working trees -> added dedicated `expert` worktrees, `integration/<topic>`, `git merge-tree` conflict checks, and a `git stash` ban.
   - Agents writing brittle tests that broke on copy edits -> banned tests pinning strings, wording, CSS classes, sizes, or DOM structure.
   - Agents sending shallow "fix these 3 bullets" briefs -> mandated invariant-based fix briefs with a full codebase sweep and adversarial self-audit.
   - Agents delegating UI checks to blind text-only reviewers -> kept UI verification in the building lane + `main` at full size.
4. Prune and consolidate periodically so instructions do not bloat. In [AshishKumar4/skills](https://github.com/AshishKumar4/skills), I later merged competing writing skills (`humanizer` + `stop-slop`) into one `no-ai-slop` skill and added `check-library.py` to enforce frontmatter, link health, and retired-skill cleanup automatically.

## 4. Skill authoring rules

- The frontmatter `description` is the trigger surface: state what the skill does and the exact situations that invoke it.
- Keep `SKILL.md` short and operational; move long checklists behind explicit pointers in `references/`.
- Bundle small scripts for repeated deterministic checks (validation, extraction, linting) instead of asking the model to do mechanical counting by hand.
- Avoid time-sensitive claims and duplicate coaching across skills.
- Decide the right home for every new rule: universal every-turn rule -> `AGENTS.md`; repeatable multi-step workflow -> `skills/<name>/SKILL.md`; project-specific architecture or convention -> `<repo>/AGENTS.md` or `<repo>/.agents/skills/`.
