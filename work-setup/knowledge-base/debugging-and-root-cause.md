# Debugging and root-cause playbook

Across 1,406 prompts from August to December 2026, my debugging rules tightened around one principle: never patch a symptom, and never speculate when evidence is reachable.

## The two root causes rule

Every bug has two root causes:

1. The immediate defect (the broken branch, race condition, stale state, or bad assumption).
2. Why the codebase allowed it to exist (a duplicated code path, shadow state, missing central check, or bypassed invariant).

Fix both in the same change, delete the duplicate path or wrapper, and name both root causes in the commit body. A patch applied only at the call site where the bug surfaced is not a fix.

## Never suppress errors to make alerts disappear

When investigating production errors or alerting noise, never swallow exceptions, catch-and-ignore, or silence telemetry just to make dashboards green:

> "Our job is not to suppress errors or make alerts go away. They are there for a reason, to tell us things are broken."

Every `catch` block must either rethrow with `cause` or handle a concrete named domain failure explicitly.

## The "$1000 bet" self-challenge

Before stating a root cause, declaring a bug fixed, approving a plan, or dismissing a reviewer finding, challenge the claim as if I asked:

> "Can you bet $1000 on this?"

If you cannot reach 100% confidence from direct evidence, revise or stop and separate three buckets clearly:

- Confirmed facts (backed by exact file:line, log line, timestamp, raw request/response, or reproduction)
- Open hypotheses (what could still explain the behavior)
- Missing evidence (the exact check or artifact that settles it)

Never present "likely" or "probably" as a conclusion, and correct your own mistakes openly the moment new evidence contradicts an earlier claim.

## Evidence-first investigation loop

Follow this order before editing any code (aligned with my `root-cause-debug` skill in [AshishKumar4/skills](https://github.com/AshishKumar4/skills)):

1. Collect raw artifacts first. Pull exact timestamps, IDs, logs, session transcripts, raw HTTP or model request and response bodies, HARs, Sentry traces, or screenshots. Never infer what a model or backend saw from UI rendering alone.
2. Build a timeline. Keep exact ordering across user actions, assistant turns, tool calls, background tasks, and platform events.
3. Compare regressions against last known good. Run `git log -S`, `git blame`, and recent commit diffs before reshaping code. Find out why the code exists before changing it.
4. Build a fast feedback loop. Create a failing behavioral test, replay script, CLI probe, or browser check that reproduces the exact user-reported failure. Wrong bug means wrong fix.
5. Rank 3 to 5 falsifiable hypotheses before testing one. Instrument one variable at a time at the boundaries that separate hypotheses, using a unique log tag for single-search cleanup.
6. Trace lifecycle seams. For distributed or durable systems (Workers, Durable Objects, containers, daemons, realtime clients), check hibernation/wake, reconnect, partial setup, cancellation, retries, and cleanup failure. Run `cloudflare-agent-platform-hardening` for production failure classes.
7. Prefer deterministic system fixes over prompt patches. If code, schema validation, or a mechanical invariant can prevent the bug, fix it in the system instead of adding another sentence to a prompt.
8. Prove red before, green after. Run the exact failing behavioral flow before the edit and again after the edit. Leave no debug instrumentation, scratch files, or orphan processes behind.

## When an agent stalls on a bug

When `main` or a dev lane gets stuck after tracing the obvious path:

- Spawn a read-only `task` or `reviewer` lane on a different model family for an independent second take.
- Validate every idea from that second take against the live code and logs before acting on it.
- Keep each fix area smaller or clearer than you found it. If a fix only adds lines, state why nothing could be deleted.
