# Session recovery prompt templates

Use these when a long OMP session freezes, drops its journal lease, or closes before saving its transcript.

## 1. Resuming from a `/dump all` archive

Run `/dump all` inside the wedged session before quitting, then open a fresh session in the feature worktree and paste:

```markdown
Resume the session context stored in <path-to-omp-dump.zip>.
1. Read the dump and recover all unresolved asks, decisions, and files in flight.
2. Compare what the current branch / PR implemented against my original request and every follow-up I gave.
3. List what is complete, what diverged, and what remains open before making any new edits.
```

## 2. Recovering a session whose `.jsonl` journal was never written

Your user prompts still live in `~/.omp/agent/history.db`, and plan artifacts, edit logs (`changes.jsonl`), and subagent transcripts still live under `~/.omp/agent/sessions/<project>/<session-id>/`. Start a fresh session in the feature worktree and paste:

```markdown
Continue PR <pr-url> (branch <branch-name>, this worktree). The previous session lost its main transcript. Read these first:
1. My prompts from that session:
   sqlite3 ~/.omp/agent/history.db "select datetime(created_at,'unixepoch','localtime'), prompt from history where session_id like '<session-id-prefix>%' order by created_at"
2. Surviving artifacts in ~/.omp/agent/sessions/<project>/<session-dir>/:
   - local/*.md (saved plans)
   - reviewer verdicts and subagent transcripts
   - changes.jsonl
3. The current PR diff and all open review comments.

Summarize where we left off and answer my last unresolved prompts. Make no edits yet.
```
