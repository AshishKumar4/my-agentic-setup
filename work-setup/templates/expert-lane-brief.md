# Expert lane brief template

Use when spawning an `expert` lane (`agent: expert`) to own one independent vertical slice end to end. Lanes start blank with zero conversation history, so include every path, invariant, and acceptance check.

```markdown
# Goal
<One concrete sentence: the user-visible outcome this slice delivers.>

# Worktree and branch
- Worktree (absolute path, edit only under this directory): /path/to/repo-<slice>
- Base commit / integration branch: integration/<topic> (<sha>)
- Lane branch: lane/<slice>
- Verify `git -C /path/to/repo-<slice> status` shows your first edit.
- Commit locally on your branch. Do not push, open PRs, or edit outside your worktree.
- Ask main before touching any file outside `# Target`.

# Target and non-goals
- In scope:
  - <file or package 1>
  - <file or package 2>
- Non-goals (do not change):
  - <kernel/backend boundary or sibling lane files>

# Context and invariants
- Current behavior: <exact code path and file:line>
- Required invariants:
  1. <Single source of truth / ownership rule>
  2. <Lifecycle, concurrency, or trust-boundary invariant>
  3. <Extension-point rule: extend existing machinery; delete any duplicate path you replace>
- Settled decisions / reference docs: <paths to decision log, plan, or prior art>

# Acceptance criteria and verification
1. <Observable behavior 1> -> proved by: `<exact command or live check>`
2. <Observable behavior 2> -> proved by: `<exact command or live check>`
3. <Red-before-green regression test in the real behavioral flow>
4. Run scoped checks and typecheck/lint on touched packages before reporting.
5. Do not write tests that pin wording, CSS classes, sizes, or DOM structure.

# Output contract (report back to main)
- Branch name and commit SHAs
- Changed files (`path:line`) and what was deleted/simplified
- Exact verification commands run, tree/revision, and pass/fail results
- Review findings addressed and any open risks or coverage gaps
```
