# Start here: adopt this setup in 15 minutes

This guide walks you through installing the same coding-agent setup I use daily, then adopting the habits that drive most of the output quality.

You do not need my exact employer gateway or model provider. Swap `<provider>` for whatever gives you access to at least two frontier model families (for example Anthropic or Google for building, and OpenAI for independent review).

## Step 1: install OMP and companion tools

Install the prebuilt [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`) binary:

```bash
PI_INSTALL_DIR="$HOME/.bun/bin" \
  curl -fsSL https://omp.sh/install | sh -s -- --binary
```

If an upstream release introduces a regression, pin a known-good tag with `--ref v<version>` and set `update.auto: false` in `~/.omp/agent/config.yml` until the fix ships (see [omp/README.md](omp/README.md)).

Recommended local CLI tools used throughout this workflow:

- `git` (for sibling worktrees per parallel task)
- `gh` (GitHub CLI for PRs, CI checks, and review threads)
- `bun` and `pnpm` (never `npm` or `yarn`)
- `rg`, `jq`, and `fd`
- A terminal multiplexer such as `cmux` or `tmux` to run 4 to 8 worktree sessions side by side
- Optional: `plannotator` for browser annotation of markdown plans and git diffs

## Step 2: wire global rules and the `expert` dev lane

Copy (or symlink from your own git-tracked copy) the global rules and custom dev-lane agent:

```bash
mkdir -p ~/.omp/agent/agents
cp work-setup/AGENTS.md ~/.omp/agent/AGENTS.md
cp work-setup/omp/agents/expert.md ~/.omp/agent/agents/expert.md
```

I symlink `~/.omp/agent/AGENTS.md` to a git repository so every rule change stays versioned and propagates across harnesses. If you use multiple harnesses (OMP, Codex, Claude Code, OpenCode, Cursor), see the symlink installer in [AshishKumar4/skills](https://github.com/AshishKumar4/skills).

## Step 3: configure `config.yml` and `models.yml`

1. Copy [omp/config.yml](omp/config.yml) to `~/.omp/agent/config.yml`.
2. Replace `<provider>` with your registered provider IDs (`omp auth` to authenticate, `omp models` to list available IDs).
3. Keep builders and reviewers on different model families:
   - `default` and `task`: your strongest coding model (for example Anthropic or Google frontier).
   - `smol`: a fast, strong model for read-only `scout` searches.
   - `advisor`, `reviewer`, and `security-reviewer`: a different frontier family (for example OpenAI reasoning) so reviews catch blind spots the builder missed.
   - `CONTENT_WRITER`: a prose-strong model used when rewriting docs or PR descriptions that still read like AI output.
   - `tiny`: a cheap small model for background titles and bulk classification.
4. Keep `retry.modelFallback: false` (no silent downgrade to weak models) and `compaction.idleEnabled: false` (no 200K idle shake cutting 1M-window sessions).
5. If your gateway caps a 1M model at 300K or 400K, copy the override pattern in [omp/models.yml](omp/models.yml) to `~/.omp/agent/models.yml` after measuring a request above the cap.

## Step 4: install core skills

Copy the skills you want into `~/.agents/skills/`:

```bash
mkdir -p ~/.agents/skills
cp -R work-setup/skills/stop-slop ~/.agents/skills/
cp -R work-setup/skills/humanizer ~/.agents/skills/
cp -R work-setup/skills/thermo-nuclear-code-quality-review ~/.agents/skills/
cp -R work-setup/skills/install-anti-slop ~/.agents/skills/
cp -R work-setup/skills/cloudflare-agent-platform-hardening ~/.agents/skills/
```

For the consolidated cross-harness skill set (including `no-ai-slop` and my 6 authored workflow skills: `code-quality-audit`, `planning-review`, `review-fix-loop`, `root-cause-debug`, `frontend-polish`, and `prompt-evaluation`), install from [AshishKumar4/skills](https://github.com/AshishKumar4/skills).

## Step 5: adopt the five habits that matter most

Configs only take you halfway. Most of the leverage comes from how you drive sessions:

1. Plan first on risky work, then execute whole. Start ambiguous or large tasks read-only (`plan first`), have a different-family `reviewer` critique the plan, then tell the agent to build the entire feature in one clean PR ("no phases, no MVP, build everything and do not stop").
2. Push back early on scope and bloat. Ask "are these backend or kernel changes needed?", "can we extend existing machinery instead of adding a parallel system?", and "what is the simplest clean design?" before accepting a large diff.
3. Demand measurements on the real runtime. Never accept guesses or local-mock claims when a real preview deployment, staging endpoint, or production log exists. Ask "why not measured?" and apply the "$1000 bet" check to every root cause and fix claim.
4. Keep one worktree per active feature. Open a sibling worktree (`git worktree add ../repo-feature -b feat/feature main`) and run a dedicated OMP session there. Never use `git stash` across worktrees.
5. Inspect UI and PRs yourself. Require live clickable demos, full-size dark/light and desktop/phone screenshots, HTML/SVG diagrams (never Mermaid), and PR descriptions free of boilerplate `Commits`, `Verification`, and `Cleanup` sections.

## What to customize for your team

Keep `AGENTS.md`, `expert.md`, the cross-model reviewer split, worktree integration rules, and the templates in [templates/](templates/README.md) as-is.

Customize your repository by adding repo-local skills under `<repo>/.agents/skills/` for your UI component conventions, domain invariants, and a distilled review rubric from your team's toughest reviewers (see [knowledge-base/mining-skills-and-rubrics.md](knowledge-base/mining-skills-and-rubrics.md)).

## Where to go next

- Ready-to-paste prompts and lane briefs: [templates/README.md](templates/README.md)
- How a task runs start to finish: [knowledge-base/end-to-end-build-playbook.md](knowledge-base/end-to-end-build-playbook.md)
- How I actually phrase prompts and pushback: [knowledge-base/prompting-playbook.md](knowledge-base/prompting-playbook.md)
- Debugging, evals, and UI craft: [knowledge-base/debugging-and-root-cause.md](knowledge-base/debugging-and-root-cause.md), [knowledge-base/evals-and-benchmarking.md](knowledge-base/evals-and-benchmarking.md), [knowledge-base/ui-and-visual-craft.md](knowledge-base/ui-and-visual-craft.md)
