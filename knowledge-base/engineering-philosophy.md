# Engineering philosophy

Speed without architectural discipline produces 500,000 lines of unmaintainable code in a month. These nine principles govern how I design systems and review every change across full-stack products and large systems codebases.

## 1. Derive, do not declare

Hand-written lookup tables, static size caps, hardcoded device tables, and parallel hand-coded predictors always drift from reality and break on the next hardware generation or model shape.

- **Compute from facts at the source:** read hardware limits (shared memory, registers, tensor memory, clock, bandwidth), schemas, and ASTs dynamically instead of maintaining manual tables.
- **Delete predictors once the real oracle is fast:** in Dew, we deleted a 5,869-line hand-written memory predictor and ~30 hand-written kernel work formulas once we let XLA's own memory analysis judge fit and derived kernel work directly from emission.
- **Keep family bundles minimal:** declare only genuinely non-derivable hardware or domain invariants; derive everything else.

## 2. One path, one source of truth

Every bug investigation asks two questions before writing code: *did a duplicated path or redundant state cause this?* and *how did the code get here?*

- Fix the bug at its canonical owner and delete the duplicate in the same commit.
- Never apply a one-site band-aid. When a walker, barrier, dtype, or sharding check fails at one call site, sweep every sibling function in the module and collapse duplicated inline checks onto one shared helper.
- Run periodic **semantic duplicate sweeps** (`skill://dedup-audit`) to catch "one fact stated by two different pieces of code" that text-similarity linters miss (unfinished migrations, duplicated reader/writer schemas, restated dependency metadata).

## 3. Compose on framework primitives; fix the owning seam

Never build a parallel mini-interpreter, fetch shim, or shadow runtime beside a framework you already depend on.

- Use every SDK, compiler, and framework through its designed extension points (model interfaces, middleware stacks, compiler passes, structured custom calls). Code audits must ask *whether each framework is used as designed*, not only whether code is duplicated.
- Adopt first-party and upstream improvements aggressively: at every release cut, check upstream releases, adopt new capabilities, and delete local workarounds or patches they make obsolete. Keep vendored rule sets pinned with a manifest and drift test so local strengthenings remain strict supersets on every sync.
- When an upstream library has a genuine boundary defect (for example, a missing VJP rule, a 2 GiB protobuf serialization wall, or a broken layout rule), prefer three options in order: public APIs first, a clean upstream-style patch in a single unified fork, and import-time shims only with an exact version pin and deletion condition.
- Never keep a second legacy path beside a replacement. Delete superseded machinery immediately.

## 4. Fast by default, accurate one option away

Default execution must match or beat reference frameworks (PyTorch, JAX/Flax, MaxText, FlashAttention, CUTLASS) without paying hidden precision or safety taxes.

- Never pay IEEE-exact float division, compensated sums, `Precision.HIGHEST` over hardware TF32/mixed precision, or extra gradient-read passes in default mode when references do not pay them.
- Keep higher precision where hardware gives it for free (such as fp32 accumulation inside tensor cores) or behind an explicit opt-in `accurate` option where scientific or adversarial inputs genuinely require it.
- Do not write guards, branches, or tests for constructed synthetic inputs (`2^128` cancellation edges, artificial subnormals) that no real workload emits and no contract promises.

## 5. Zero brittleness (P0 at sight)

Brittleness compounds silently in agent-written codebases because agents love adding defensive safety nets when they feel uncertain. We ban them at P0:

- **No runtime error-string matching:** never branch on `"..." in str(error)` or regex-parse stderr prose. Return typed status payloads or error codes across boundaries.
- **No silent `except` fallbacks or degraded switches:** if an explicit user option cannot run, raise loudly or report the degradation where the operator reads it.
- **No static refusal walls (`WIDTH`, `MAX_*`):** replace arbitrary ceilings with resource-derived bounds.
- **No concrete allocations in abstract paths:** pricing, routing, lowering, and compile-only paths use abstract shapes only.
- **Be optimistic, not conservative:** switch defaults on evidence already held and fix forward when a real workload surfaces an edge case, rather than stacking speculative pre-deploy gates.

## 6. Deep modules and net-negative complexity

- **Deep module test:** before extracting a new file, interface, or wrapper, name the complexity it owns, the policy it hides, and what callers stop needing to know. If inlining the call sites reads clearer, delete the abstraction.
- **Seams only at real boundaries:** external APIs, SDKs, storage, network, UI/backend, trust, and FFI boundaries. Never insert adapter layers between tightly coupled internal helpers for tidiness.
- **Track code weight actively:** agents naturally grow codebases monotonically. Measure net `src/` and `tests/` line deltas on every landed theme, run explicit consolidation passes to delete 10% to 25% of redundant source lines and 50% to 70% of bloated test lines while preserving every real failure catch.

## 7. Behavioral end-to-end tests over single-axis unit tests

- Prove every fix and feature in the real composed end-to-end flow it lives in, checking many invariants together (forward, backward with nonzero gradients, sharding, eval, checkpoint save, resume, and public CLI/API entry).
- Ban narrow unit tests that pin a single symptom, string, wording, regex, source text, DOM structure, CSS class, or emitted order. They freeze bugs in place, slow CI, and miss 94% to 95% of real production defects. Delete them when you meet them.
- Mock only at real external seams. Never weaken a test assertion, add a lint suppression, or add an allowlist entry to turn a red gate green; a red quality gate is design feedback.

## 8. Formal verification as a mechanical oracle on critical cores

Formal verification is a core pillar of how I build reliable infrastructure with untrusted AI generators (full playbook in [Formal verification with agents](formal-verification-with-agents.md)). Whenever a subsystem is a compiler core, scheduler, memory allocator, distributed state machine, auth/lease policy, or simulator where subtle soundness bugs cost hours of compute or corrupt state:

- **Pick the right proof pattern:** verified Lean 4 core with proof-carrying compilation or traceability manifests for state machines and policies; `#![forbid(unsafe_code)]` safe Rust extracted via Aeneas/Charon into Lean 4 paired with Verus across an audited `unsafe` boundary for unbounded deductive compiler/runtime proofs; or algorithm-first Lean 4 proofs of safety and theoretical bounds before implementing schedulers and protocols.
- **Enforce anti-proof-theater gates mechanically:** `lake build --wfail`, `#print axioms` allowlisted strictly to Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`), negative consistency probes with a positive control and declared expected diagnostics (`check-no-false`), zero drifted handwritten twins, and live conformance checks at external platform boundaries.
- **Pair cross-model builders, provers, and soundness reviewers:** combine strong systems coding, relentless proof search, and an independent cross-model soundness reviewer attacking assumptions with counterexamples, while keeping formal proof effort focused strictly on high-value cores that gate shipped code.

## 9. Evidence-backed engineering memory (`Waste` logs, `Decision logs`, and measured gates)

Long-lived agent codebases repeat the same performance and architecture mistakes unless prior lessons carry concrete numbers and enforceable rules:

- **Maintain a dated `## Waste` log in project `AGENTS.md`.** Whenever an over-engineering defect or hidden performance tax is found and deleted, record the date, the exact before/after measurement (allocations, alarms, SQL statements, latency), and one reusable engineering rule. Patterns that paid off repeatedly across builds:
  - *Validate at trust boundaries only* (providers, clients, rows, RPCs), never re-validating an isolate's own typed in-process values.
  - *A retry names the state change that can make it succeed; a blind clock is not one.* Park definitive or credential refusals until config, code, or user input changes.
  - *Keep per-step history work flat in conversation length.* Extend what the last step built or walk in place; any per-step pass over full history makes long turns quadratic.
  - *Tearing a resource down ends its own retries and wakes first*, not only its current running instance.
  - *A yes-or-no question asks a yes-or-no read.* Never fetch and join hundreds of records only to check existence.
  - *Delete exploration probes the same week a design search closes*, citing the parent commit SHA in the decision log if the script is ever needed again.
- **Record subsystem `Decision logs` and enforce measured reversals.** A subsystem decision log holds settled design decisions alongside the date, commit, and measurement that proved each one (unmeasured entries are labeled hypotheses). Any change proposing to reverse a logged decision must name the entry and re-run its measurement under both shapes before landing.
- **Pin platform behavior only from dated real-platform measurements.** Any gate asserting what a runtime, SDK, or hosted service does must cite a dated measurement on the real platform in its header. Unmeasured gates and optimistic fakes routinely enforce the exact regression they were meant to prevent.
