# oh-my-pi (OMP) setup

I use [oh-my-pi](https://github.com/can1357/oh-my-pi) (`omp`) as my main coding-agent harness at work. It runs as a prebuilt native binary installed at `~/.bun/bin/omp` with global configuration under `~/.omp/agent/`.

## Files in this folder

- [config.yml](config.yml): sanitized snapshot of `~/.omp/agent/config.yml`.
- [models.yml](models.yml): sanitized `modelOverrides` pattern for restoring real 1M context windows when a gateway reports a lower cap.
- [agents/expert.md](agents/expert.md): custom `expert` subagent definition placed in `~/.omp/agent/agents/expert.md`.

## Harness setup and version pinning

OMP updates itself in the background when `update.auto` is `true`. I track latest stable by default, and pin to a known-good release when a regression hits daily work.

As of 2026-12-16, I pinned to `v19.4.11` with `update.auto: false` to avoid a daemon-backed session-lease timeout bug introduced in `19.5.0` (tracked upstream in [can1357/oh-my-pi#22868](https://github.com/can1357/oh-my-pi/issues/22868) and [#22857](https://github.com/can1357/oh-my-pi/issues/22857)). To pin a release with signature verification:

```bash
PI_INSTALL_DIR="$HOME/.bun/bin" \
  curl -fsSL https://omp.sh/install | sh -s -- --binary --ref v19.4.11
```

Once an upstream fix lands, I run `omp update` and set `update.auto: true`.

## Model role design

I assign each role to a specific model class instead of using one model for everything:

| Role or override | Model class | Why |
|---|---|---|
| `default` | Frontier coding model (`gemini-4-neon` or `claude-fable-5-2:xhigh`) | Primary orchestration, long-horizon coding, and UI work |
| `smol` | Fast high-reasoning model (`claude-sonnet-5-5:xhigh`) | Read-only `scout` lanes that search codebases and compress findings |
| `task` | Frontier reasoning model (`claude-fable-5-2:xhigh`) | Deep diagnosis, validation, and independent checks |
| `advisor` / `slow` / `reviewer` / `security-reviewer` | Different model family (`gpt-6.3-astra:xhigh`) | Independent adversarial reviews and second opinions |
| `plan` | High-judgment reasoning model (`claude-opus-5-5`) | Architecture and design planning |
| `tiny` | Cheap small model (`glm-5.3`) | Background titles and bulk classification |

Two config choices matter in practice:

- `retry.modelFallback: false` stops OMP from switching a session to a weaker fallback model during transient errors without telling me. I keep `fallbackChains` configured for manual switching when needed.
- `defaultThinkingLevel: auto` lets OMP scale thinking effort per turn instead of burning maximum reasoning tokens on trivial steps.

## Context windows and compaction

1. Override gateway caps in `models.yml`. Some gateways declare 300K or 400K context limits for 1M-class models. OMP compacts at 85% of the declared window (capped at 690K for 1M windows), so a 400K declaration forces compaction at 340K. I override those limits in `~/.omp/agent/models.yml` and record the date and measured token count that proved the gateway accepts larger requests.
2. Order compaction as `shake, remote, snapcompact, soft, handoff`. Mechanical `shake` runs first to spill old verbose tool output to `local://` without a model call. Native `remote` compaction runs next for providers that support it (OpenAI Responses and Anthropic compaction beta). Vision-capable models without a native lane fall back to `snapcompact`, then `soft` and `handoff`.
3. Turn off idle compaction (`compaction.idleEnabled: false`). Starting in OMP 19.5.0, idle compaction defaults to `true` at 200K tokens on cold cache resumption. On 1M-context sessions, shaking context at 200K drops useful detail too early, so I turn it off and rely on the main 690K threshold.

## Custom dev lane (`agents/expert.md`)

OMP's built-in agents cover `scout`, `task`, `reviewer`, `security-reviewer`, and `sonic`. I add one custom agent at `~/.omp/agent/agents/expert.md`:

- Inherits `@default`, so switching the default model updates dev lanes at the same time.
- Spawns only `scout`, `task`, `reviewer`, and `security-reviewer`, never another dev lane.
- Owns one vertical slice end to end inside a dedicated git worktree, commits on its own local branch, and reports commits, changed lines, commands run, review dispositions, and open risks back to `main`.

## Global rules wiring

I symlink `~/.omp/agent/AGENTS.md` to my versioned rules file so edits stay under git control rather than drifting across harnesses.

## Companion tools

- Plannotator (`@plannotator/pi-extension`) opens a browser UI for annotating markdown plans, assistant replies, and git diffs via `/skill:plannotator-annotate`, `/skill:plannotator-last`, and `/skill:plannotator-review`. OMP 19.x dropped the legacy `@earendil-works/pi-tui` API, so check extension compatibility after major OMP upgrades.
- Git worktrees give every parallel dev lane its own sibling checkout instead of sharing the primary working tree or `git stash`.
- A terminal multiplexer (`cmux`) runs multiple long-lived OMP sessions side by side across worktrees.

## Session recovery habits

- When a running session stops saving its journal (for example after a daemon disconnect), run `/dump all` before quitting so the in-memory transcript is saved to a zip archive.
- If a session exits before writing its `.jsonl` transcript, your user prompts still survive in `~/.omp/agent/history.db`, and plan artifacts and subagent transcripts survive in `~/.omp/agent/sessions/<project>/<session-id>/`. You can seed a fresh session in the feature worktree with those prompts, plans, and the current git diff.
