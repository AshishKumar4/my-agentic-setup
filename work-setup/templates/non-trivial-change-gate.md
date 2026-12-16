# Non-trivial change gate (pre-edit working notes)

Fill this out in working notes before editing any non-trivial change (architecture, concurrency, lifecycle, build, cache, CI, security, or public API). Get two independent adversarial plan reviews on high-risk changes before touching code.

```markdown
# Problem and acceptance criteria
- User-visible problem:
- Current behavior (`file:line`):
- Desired user-visible behavior:
- Acceptance criteria (each paired with the command or live check that proves it):
  1. ...

# Execution matrix
Map every affected caller, entry path, mode, and lifecycle state:
- Callers / entry points: direct, indirect, CLI, UI, RPC, background
- Environments: local dev, CI, watch mode, build, test, production/preview
- Cache / state modes: cold/uncached, warm/cached, partial setup
- Lifecycle: startup, success, failure, cancellation, restart, reconnect, cleanup

# Ownership map (single source of truth)
| Concern (command, policy, artifact, state field, timeout, default) | Single owner (`file:symbol`) | Readers / writers |
|---|---|---|
| ... | ... | ... |

# Deletion test and rejected alternatives
- What existing utility, extension point, or first-party API can replace new code?
- What duplicate path, wrapper, or dead code will this change delete?
- Rejected alternatives and why:
  1. <Alternative A>: rejected because <concrete constraint or measurement>.
  2. <Alternative B>: rejected because <concrete constraint or measurement>.

# Expected diff
- Files modified / added / deleted (and what explicitly will NOT change):
- Backend / kernel diff justification (if non-zero):

# Verification plan
- Red-before-green behavioral test:
- Real-platform / preview / browser verification (light/dark, desktop/390px if UI):
- Concurrency or stress check (if timing or shared resources matter):
- Static gates: build, typecheck, lint, repo checks
```
