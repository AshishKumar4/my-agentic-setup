# Session telemetry (2026-08-19 to 2026-12-16)

All numbers below were measured on 2026-12-16 from `~/.omp/agent/history.db` and all top-level and subagent `.jsonl` transcripts under `~/.omp/agent/sessions/` spanning 4 months (2026-08-19 through 2026-12-16).

Private repository names, file paths, and project-local skill names are omitted.

## Corpus size and monthly trend

| Metric | Measured value |
|---|---|
| Total prompts in `history.db` (2026-08-19 to 2026-12-16) | 1,406 |
| Distinct sessions in `history.db` | 65 |
| Top-level session `.jsonl` files | 67 |
| Subagent transcripts under those sessions | 1,207 |
| Total transcripts scanned | 1,274 |

Monthly prompt volume in `history.db`:

| Month | Prompts |
|---|---|
| 2026-08 (from Aug 19) | 243 |
| 2026-09 | 459 |
| 2026-10 | 409 |
| 2026-11 | 158 |
| 2026-12 (through Dec 16) | 137 |

Prompts per month dropped after the October `AGENTS.md` consolidation and `expert`-lane rollout because standing rules, worktree lanes, and reusable review skills replaced repetitive steering turns.

## Prompt length distribution (n = 1,406)

| Percentile | Length (characters) |
|---|---|
| p25 | 48 |
| p50 (median) | 96 |
| p75 | 208 |
| p90 | 494 |
| max | 22,349 |

Prompts stay short (median under 100 characters) while long tail prompts are raw evidence packets: pasted specs, production logs, review dumps, or colleague threads.

## Subagent orchestration (1,274 transcripts)

- 41 of 67 top-level sessions (61.2%) spawned subagents.
- In the recent two-month window (2026-10-15 to 2026-12-16), that rate rose to 22 of 31 top-level sessions (71.0%).
- Orchestrating sessions spawned a median of 9 subagents (max 114 in one session).
- Total subagent spawns across main and `expert` lanes: 1,469.

| Agent type | Spawns (4 months) | Share | Role |
|---|---|---|---|
| `scout` | 639 | 43.5% | Read-only exploration and compressed handoffs |
| `reviewer` | 512 | 34.9% | Independent cross-model plan and diff audits |
| `task` (named + default) | 215 | 14.6% | Deep diagnosis, validation, and second opinions |
| `security-reviewer` | 47 | 3.2% | Evidence-backed security and trust-boundary audits |
| `expert` | 44 | 3.0% | Worktree-isolated dev lanes (introduced 2026-10-27) |
| `librarian` | 10 | 0.7% | Reference lookups |
| `seance` / `sonic` | 2 | 0.1% | Rare specialized / mechanical calls |

Read-only research (`scout`) and independent review/diagnosis (`reviewer`, `security-reviewer`, `task`) account for 96.2% of all spawns. Write-capable `expert` lanes stay capped and focused on whole vertical slices.

## Top tool invocations (1,274 transcripts)

| Tool | Calls |
|---|---|
| `read` | 83,111 |
| `bash` | 37,634 |
| `grep` | 34,518 |
| `edit` | 8,046 |
| `eval` | 5,548 |
| `hub` | 3,516 |
| `glob` | 3,075 |
| `write` | 2,898 |
| `yield` | 2,592 |
| `todo` | 2,341 |
| `wait` | 1,943 |
| `web_search` | 887 |
| `task` | 714 |
| `lsp` | 662 |
| `advise` | 253 |
| `ask` | 125 |

Read and search operations (`read` + `grep` + `glob` + `lsp` = 121,366) outnumber file mutations (`edit` + `write` = 10,944) by 11 to 1.

## Public skill loads (1,274 transcripts)

Counted from `read` calls targeting `skill://<name>` or `~/.agents/skills/<name>` across all 4 months:

| Public skill | Loads | Notes |
|---|---|---|
| `cloudflare-agent-platform-hardening` | 707 | Production bug review (archived here and in `AshishKumar4/skills`) |
| `stop-slop` | 200 | AI prose removal (archived here) |
| `code-quality-audit` | 69 | Authored workflow skill (`AshishKumar4/skills`) |
| `humanizer` | 63 | Prose humanization (archived here) |
| `planning-review` | 61 | Authored workflow skill (`AshishKumar4/skills`) |
| `review-fix-loop` | 47 | Authored workflow skill (`AshishKumar4/skills`) |
| `prompt-evaluation` | 21 | Authored workflow skill (`AshishKumar4/skills`) |
| `root-cause-debug` | 18 | Authored workflow skill (`AshishKumar4/skills`) |
| `test-driven-development` | 11 | Authored workflow skill (consolidated into `tdd` in `AshishKumar4/skills`) |
| `no-ai-slop` | 7 | Consolidated prose skill (`AshishKumar4/skills`) |

Private repository-local skills (project conventions, integration playbooks, and a distilled senior-reviewer rubric) accounted for several hundred additional loads and are excluded from this public archive.

## Model-family distribution (assistant turns across top 15 models, 1,274 transcripts)

| Model family | Assistant turns | Primary use |
|---|---|---|
| Anthropic (`claude-opus-5-5`, `claude-fable-5-2`, `claude-opus-5`, `claude-sonnet-5-5`, `claude-fable-5-1`, `claude-haiku-5-5`) | 72,215 | Primary orchestration, dev lanes, fast scouts, cheap classification |
| OpenAI (`gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-6.2-sol`, `gpt-6.3-astra`) | 34,229 | Independent adversarial reviews, security audits, second opinions |
| Workers AI (`@cf/zai-org/glm-5.3-flash`, `@cf/moonshotai/kimi-k3`) | 4,392 | Fast/cheap auxiliary tasks and fallback testing |
| Google (`gemini-4-neon`) | 2,427 | Long-context coding, orchestration, and `CONTENT_WRITER` prose rewrites |

## Compaction distribution (1,274 transcripts)

| Compaction method | Count |
|---|---|
| `default` (native / default strategy prior to method tagging) | 295 |
| `snapcompact` | 130 |
| `soft` | 2 |

Total recorded compactions across 4 months: 427 (plus inline mechanical `shake` deltas).
