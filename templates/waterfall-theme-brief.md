# Waterfall theme brief (Main -> persistent expert lane)

Keep briefs short. Give the outcome, constraints, governing pointers, and output contract once. Leave implementation method to the expert.

---

**Lane:** `<LaneName>`  
**Worktree / Branch:** `<abs-path-to-worktree>` (`lane/<domain>`)  
**Base SHA:** `<current main SHA or pinned producer SHA>`  
**Theme:** `<T##>` (closing rows `<#id1, #id2, ...>`)

## Outcome

Deliver `<concrete observable user/system outcome>` in one complete waterfall theme. Close all listed rows through the real public API/CLI path, not just isolated internal helpers.

## Constraints and governing pointers

- Governing docs: `<path/to/BIBLE.md>`, `<path/to/PLAN.md>`, `<docs/design/spec.md>` (sections `<X, Y>`).
- Cross-seam decisions already settled: `<1 to 3 bullets, or "none; send a short plan for one round trip if a public API or cross-lane seam changes">`.
- Class-invariant rule: when fixing a defect, name the broken class invariant, collapse duplicated inline checks onto one shared helper, and sweep all sibling functions and repo-wide consumers in the same commit.
- Zero brittleness (P0): introduce no arbitrary static caps, error-string matching, silent fallbacks, or default-mode precision/perf taxes, and remove any encountered in touched files.
- Scope discipline: complete planning/design validation and code the whole theme upfront before entering CI/review; fold any known bugs in your files into this theme; keep work decoupled and touch no files owned by other lanes without coordinating with their owner.

## Verification and queueing

1. Run CI checks and persistent cross-model review in parallel for a few bounded diminishing rounds:
   - targeted red-on-parent / green-on-head node IDs (`<test_runner_cmd>`);
   - one fast direct-importer pass (`<= 60s`) plus `<composed_e2e_test>` if touching core shared modules;
   - persistent cross-model reviewer (`<ReviewerAgent>`, loading `skill://thermo-nuclear-code-quality-review`).
2. Fix **all P0s and most P1s** (confirm P0 fixes only). Move remaining minor P1s, P2s, and P3s into the backlog to batch inside future themes alongside similar work rather than stalling this theme.
3. Queue the final SHA (`<queue_add_cmd>`) and immediately start the next item in your `BACKLOG.md` without waiting on train CI.

## Return contract (plain and short)

- Final commit SHA and branch.
- Theme and closed row IDs with `file:line` summary.
- Net `src/` and `tests/` line deltas.
- Exact verification commands run and their outcomes.
- Any added refusal, retry, fallback, or `except` with its evidence.
- Reviewer verdict and disposition of each finding.
