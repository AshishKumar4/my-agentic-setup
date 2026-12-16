# Invariant-driven fix brief template

Never send a lane a shallow "fix these 3 review bullets" message. Name the broken invariant, require a scan for every sibling instance across the codebase, and require an adversarial self-audit before returning.

```markdown
# Broken invariant
<State the rule that must hold everywhere, not just at the one line where the bug surfaced.>
Example: "When workspace state is restricted, no preview surface may render above or beside the verbatim request fields."

# Reported instance
- Where it failed: <file:line or reproduction steps>
- Two root causes to fix:
  1. The defect itself.
  2. Why the code allowed it (duplicated path, redundant state, missing central guard). Delete the duplicate or enforce it at one owner.

# Required sweep
1. Search the codebase for every other caller, branch, or sibling surface that shares this invariant.
2. Fix all instances in one coherent change in your worktree (`/path/to/repo-<slice>`).
3. Prove the fix red before your change and green after in the real behavioral flow (not a narrow mock test).
4. Leave the area smaller or clearer. If your diff only adds lines, explain why nothing could be cut.

# Adversarial self-audit before reporting
Challenge your own fix as if I asked "can you bet $1000 on this?":
- What edge case, race, reconnect, or error path still breaks this invariant?
- Did this change introduce duplicate state, a fallback shim, or an unsafe cast?
- Run verification on the actual runtime/flow and report exact commands, revision, and residual risk.
```
