# PR description template

Keep PR descriptions short, direct, and user-facing. Apply `stop-slop` and `humanizer`.

Hard rules:
- Explain the user-facing change and only non-obvious architecture or invariants.
- For bug fixes, state both root causes (the defect and why the code allowed it) plus the evidence.
- Never narrate the diff file by file.
- Never add `Commits`, `Verification`, or `Cleanup` sections.
- Use clean HTML/SVG diagrams (rendered image or clean SVG asset) instead of Mermaid.
- For UI changes, include real screenshots at full size across light/dark and desktop/phone (390px).

```markdown
<2 to 3 plain sentences stating what changed for users (or the root cause and fix for a bug). Mention explicitly if backend/kernel contracts have zero changes.>

### Visuals (for UI changes)

| Desktop light | Desktop dark |
|---|---|
| <img width="520" alt="Desktop light view" src="..."> | <img width="520" alt="Desktop dark view" src="..."> |

| Phone (390px) | Key edge state |
|---|---|
| <img width="300" alt="Phone 390px view" src="..."> | <img width="520" alt="Edge state" src="..."> |

### Architecture (only when non-obvious)

<img width="760" alt="HTML/SVG architecture diagram" src="...">

### Key invariants

- **<Invariant 1>:** <One concrete sentence stating the guarantee and its single owner.>
- **<Invariant 2>:** <One concrete sentence stating the failure/boundary behavior.>
```
