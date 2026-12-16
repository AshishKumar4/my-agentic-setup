# Session telemetry (2026-10-15 to 2026-12-16)

All numbers below were measured on 2026-12-16 from `~/.omp/agent/history.db` and the top-level and subagent `.jsonl` transcripts of my primary work project under `~/.omp/agent/sessions/` for the two-month window from 2026-10-15 through 2026-12-16.

Private repository names, file paths, and project-local skill names are omitted.

## Corpus size

| Metric | Measured value |
|---|---|
| Total prompts in `history.db` (2026-08-19 to 2026-12-16) | 1,396 |
| Prompts in recent window (2026-10-15 to 2026-12-16) | 557 |
| Prompts in last 30 days (2026-11-15 to 2026-12-16) | 198 |
| Top-level project session files (since 2026-10-15) | 31 |
| Subagent transcripts under those sessions | 440 |

## Prompt length distribution (n = 557, since 2026-10-15)

| Percentile | Length (characters) |
|---|---|
| p25 | 43 |
| p50 (median) | 85 |
| p75 | 187 |
| p90 | 407 |
| max | 10,536 |

Short prompts dominate because standing rules live in [AGENTS.md](../AGENTS.md) and long tail prompts are pasted specs, logs, or review threads treated as evidence packets.

## Subagent orchestration (31 top-level sessions + 440 subagent transcripts)

- 22 of 31 top-level sessions (71%) spawned subagents.
- Orchestrating sessions spawned a median of 7 subagents (max 110 in one session).
- Total subagent spawns across main and `expert` lanes: 676.

| Agent type | Spawns | Share |
|---|---|---|
| `scout` | 367 | 54.3% |
| `reviewer` | 154 | 22.8% |
| `task` (named + default) | 101 | 14.9% |
| `expert` | 33 | 4.9% |
| `security-reviewer` | 20 | 3.0% |
| `sonic` | 1 | 0.1% |

Read-only research (`scout`) and independent audit (`reviewer` + `security-reviewer` + `task`) account for 95% of spawns. Write-capable dev lanes (`expert`) stay capped and focused on whole vertical slices.

## Top tool invocations (same 471 transcripts)

| Tool | Calls |
|---|---|
| `read` | 29,978 |
| `bash` | 15,540 |
| `grep` | 11,333 |
| `edit` | 3,274 |
| `eval` | 2,451 |
| `write` | 1,324 |
| `wait` | 1,208 |
| `glob` | 1,082 |
| `todo` | 788 |
| `lsp` | 662 |
| `task` | 388 |
| `web_search` | 379 |
| `yield` | 220 |
| `ask` | 60 |
| `advise` | 43 |

Read and search calls (`read` + `grep` + `glob` + `lsp` = 43,055) outnumber file mutations (`edit` + `write` = 4,598) by more than 9 to 1.

## Public skill loads (same 471 transcripts)

Counted from `read` calls targeting `skill://<name>` or `~/.agents/skills/<name>`:

| Public skill | Loads |
|---|---|
| `cloudflare-agent-platform-hardening` | 326 |
| `stop-slop` | 104 |
| `humanizer` | 26 |

Repository-local skills (project conventions, integration guides, and a distilled reviewer rubric) were also heavily loaded in this window but are excluded from this public archive.

## Model-family distribution (assistant turns across same 471 transcripts)

| Model family | Assistant turns | Primary use |
|---|---|---|
| Anthropic (`claude-opus-5-5`, `claude-fable-5-2`, `claude-sonnet-5-5`, `claude-haiku-5-5`) | 31,955 | Primary orchestration, dev lanes, fast scouts, cheap classification |
| OpenAI (`gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.2-sol`, `gpt-6.3-astra`) | 7,544 | Independent adversarial reviews, security audits, second opinions |
| Google (`gemini-4-neon`) | 2,397 | Long-context coding, orchestration, and technical writing |

## Compaction behavior

30 recorded compactions ran across those transcripts, all using `snapcompact` because the active gateway routes did not expose native server-side compaction (and Gemini does not offer a server-side compaction endpoint). Mechanical `shake` deltas ran ahead of full compaction in the configured `methodOrder`.
