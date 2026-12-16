# Decision log entry template

Every architecture or performance decision that settles a real tradeoff gets one dated entry tied to a measurement and a commit. Decisions without measurements are labeled `Hypothesis`.

## New decision entry

```markdown
## YYYY-MM-DD: <Short concrete decision title>

- **Status:** Settled (measured) | Hypothesis (unmeasured)
- **Commit / PR:** `<sha>` / `#<number>`
- **Decision:** <One concrete sentence stating what we chose and what we rejected.>
- **Measurement:**
  - Environment: <real deployment, hardware, model, or dataset>
  - Before / Option A: <exact numbers>
  - After / Option B: <exact numbers>
  - Command or harness: `<exact reproducible command>`
- **Invariants this decision relies on:** <What must stay true for this choice to hold.>
- **When to revisit:** <Concrete trigger that would invalidate the measurement.>
```

## Reversing a logged decision

Before landing a change that reverses an earlier entry:

1. Name the exact dated entry being reversed.
2. Rerun that entry's measurement under both the old shape and the proposed new shape on the current codebase.
3. Append a new entry recording the new numbers and superseding the old one.
4. Cite the new decision-log entry in the commit body.
