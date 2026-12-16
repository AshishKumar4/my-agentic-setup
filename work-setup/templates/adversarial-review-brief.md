# Adversarial review and comment triage templates

Run plan and diff reviews on a different model family from the builder (for example OpenAI `reviewer` auditing Anthropic or Google work). For high-risk changes (security, auth, data loss, persisted schema, concurrency, lifecycle, architecture), run two independent reviewers.

## 1. Plan review brief (read-only, before editing)

```markdown
Review this plan adversarially against the actual codebase. Read-only: make no edits.
Load `skill://thermo-nuclear-code-quality-review` (and your project's local review rubric if present).

# Plan under review
<plan path or inline plan>

# Check these specifically
1. Is this the right user-facing feature and the smallest honest public API?
2. Are backend or kernel changes actually required, or can existing machinery be extended instead?
3. Does the plan leave any duplicated path, shadow state, arbitrary cap, or fragile shim?
4. Check every lifecycle seam: startup, failure, cancellation, restart, reconnect, cleanup, concurrency.
5. Check every assumption against the live code (`file:line`), not against the plan's summary.

# Output contract
- Findings first, ordered by severity (P0/P1 release blockers, P2 bugs/risks, P3 cleanup).
- For each finding: exact `file:line`, failure sequence, concrete impact, and smallest correct alternative.
- Apply the "$1000 bet" bar: separate confirmed code facts from unknowns; never guess.
```

## 2. Diff review brief (read-only, before push or merge)

```markdown
Review the actual diff on `<branch>` against `<base>` (`git diff <base>...<branch>`) plus surrounding code. Read-only.
Load `skill://thermo-nuclear-code-quality-review` and `skill://cloudflare-agent-platform-hardening` (if Cloudflare/durable runtime code is touched).

# Focus
- Correctness bugs, regressions, race conditions, resource leaks, and security/trust-boundary holes.
- Bloat, duplicate logic, shallow wrappers, unsafe casts (`any`/`unknown`/assertions), swallowed errors.
- Tests: do they prove the real behavioral flow, or do they pin strings, DOM structure, or mocks?
- Dead code, stale comments, and unrelated edits outside the task scope.

# Output contract
- Findings first by severity (P1 = release-blocking production defect; test-only gaps are P2 at most).
- Exact `file:line`, concrete failure path, and minimal fix.
- List any unverified paths or missing evidence.
```

## 3. Triage table for AI and human PR comments

Never apply reviewer comments blindly. Inspect the actual code and classify every item before editing:

| Finding / Comment | Classification | Evidence and action |
|---|---|---|
| `<comment summary + link>` | `agree` / `disagree` / `needs clarification` / `already fixed` / `intentionally deferred` | `<If agree: invariant + fix commit. If disagree: exact file:line showing wrong premise, existing mitigation, or disproportionate scope.>` |
