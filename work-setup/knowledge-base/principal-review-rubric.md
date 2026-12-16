# Principal-engineer review rubric

A distilled set of universal architecture, API, testing, prompt, and code-review standards. Use this alongside [templates/REVIEW.md](../templates/REVIEW.md) when planning core changes, preparing a PR, or triaging automated AI reviewer findings.

## Core architectural instincts

1. Capabilities are literal. Pass explicit handles to callers instead of letting code reach into global scope or look up bindings by string name. Use unguessable tokens rather than small sequential integers for any identifier that grants access. When restricting an object, wrap it in a type that exposes only safe methods rather than filtering with an allowlist. In user-facing UX, designation is authorization: when a user points at a resource for an action, grant that resource instead of forcing an extra prompt.
2. APIs and storage schemas are the architecture. Everything between them is glue that can be rewritten later. Review public interfaces, wire schemas, and `.d.ts` files first, before reading implementation files. Settle names that will be hard to change while the API is still young.
3. Reuse one mechanism. Before adding a new tool, endpoint, type, index, or config field, name the existing mechanism it could extend. Generalize the existing primitive instead of creating a parallel copy.
4. Solve the general problem or the real specific user need. Reject awkward middle-ground special cases: hard-coded vendor/provider names inside core code, error-specific workarounds, or loops iterating over every known provider in a system meant to scale to thousands.
5. Structured data over encoded blobs; declared methods over magic. Pass typed option structs across internal boundaries instead of opaque encoded strings every layer must re-parse. Reject undeclared dynamic methods, stringified functions, exceptions used as control flow, inferring state from the absence of a field, and extending standard platform error classes.
6. Efficiency is a design property. Storage and cross-service fan-out should scale with `O(new activity)`, never `O(all historical activity)`. Count remote calls and stored rows per user action. Fix full table scans, quadratic loops, and per-iteration re-reads with an index or a single `Promise.all()`, not pagination around a bad access pattern.
7. Decouple subsystems from the agent harness. Storage, containers, sandboxes, and service integrations must work cleanly even when invoked without an agent turn (for example by a UI, CLI, or background job). Keep product onboarding policy out of the core kernel.
8. Transactional steps and append-only history. Commit all state mutations for a step in the same transaction as the step record so a mid-step crash cannot replay duplicate side effects. Never rewrite conversation history a reasoning model already saw and cached; use compaction boundaries instead. Simplify cancellation by waiting for an aborted turn to finish before mutating state instead of scattering guards across every write site.
9. Evidence before machinery. Before adding a cache, limit, fallback, migration, or guard, ask whether the problem has been observed in practice or only imagined while reading code. Punt theoretical machinery until real usage or data justifies it.
10. Keep options open and delete what nobody uses. Replace superseded paths outright without leaving feature flags or dead compatibility branches behind. Treat unimplemented semantics as explicit errors rather than silent no-ops so you stay free to support them later.

## Instant pushback triggers

These patterns reliably block or halt a PR regardless of code cleanliness:

- A large architectural redesign arriving as a massive PR with no prior design discussion or short plan document.
- The wrong abstraction boundary, especially coupling independent subsystems or leaking agent-session internals into downstream integrations.
- Implementing an expensive custom workaround when a direct native or first-party mechanism exists.
- Implicit behavior or silent defaults the user never chose (such as auto-selecting a model or promoting a one-time permission into ambient access).
- Unexplained complexity: a complicated state machine or rollback path whose motivation cannot be explained in three plain sentences.
- Comments or code a reader cannot follow, coined jargon instead of naming the real flag or field, or coincidental code fallthrough between unrelated handlers.
- Marking review threads resolved without pushing the change or stating the concrete reason.

## What gets approved fast

- Small, single-purpose changes whose title states one clear behavior (and whose body explains why multiple fixes belong together when bundled).
- Reuse of existing stores, schemas, and type definitions with zero new parallel abstractions.
- Deleting legacy compatibility paths, unused code, and dead flags.
- Fixing agent confusion through better tool behavior or clearer return values instead of adding paragraphs to the system prompt.
- Cheap, obvious leak fixes and crash-recovery cleanups.

## What to dismiss (avoiding AI-reviewer diminishing returns)

Raising low-signal noise destroys reviewer credibility. Drop or mark optional:

- Caller-induced resource exhaustion on isolated single requests where the worker simply errors and restarts (unless a normal user workload fails repeatedly, in which case frame it as a correctness/UX bug, not DoS).
- Races requiring two rare unrelated events or a user racing themselves.
- Browser rollout compatibility when clients recover on a single page refresh and no stored data is corrupted.
- Legacy-data or multi-step migration scaffolding when the earlier migration has not shipped (merge the migrations instead).
- Validation already guaranteed by runtime boundary validation or invariants enforced by every in-repo producer.
- Arbitrary caps, timeouts, or limits with no observed failure behind them.
- Pre-existing issues untouched by the diff, known gaps already documented in the PR body, or findings already answered in an earlier round.

## Prompt and tool-text audit questions

Every sentence in a system prompt, tool description, or agent-visible type definition must earn its tokens:

1. Did someone actually observe the failure this sentence prevents?
2. Does the model already know this without being told?
3. Can the implementation accept the alternate input shape instead of scolding the model in prose?
4. Can the error message return the actionable instruction only when the failure happens?
5. Can a dynamic runtime note inject this only in the rare case where it matters?
6. Does the text leak internal IDs, approval mechanics, or UI terms the model cannot act on?
7. Does this global sentence distort normal turns where the edge case never arises?
8. Should this sit in a model-specific note rather than the universal prompt?
9. Do tool results give exact, actionable output (for example `"(function succeeded with no output)"` instead of vague ellipses `...`)?

## Comments, naming, and file granularity

- Use `//` for inline comments and `/** */` only for exported API docs. Never churn between them on untouched lines.
- Comments state intent, invariants, contracts, or the rejected alternative (for example `"We create a new stub per request so we do not have to detect broken stubs"`). Delete prose that restates code, hedges, or narrates the PR.
- Doc comments on public APIs state both the rule and the alternative (`"Do not use cursor to scan history; call listHistory() instead"`).
- Keep named constants (`MAX_FETCH_BYTES`) instead of scattering raw expressions (`64 << 20`). Prefer `switch` over `if`-chains on tagged unions.
- Right file granularity: do not create a separate file for a 4-line helper or one small type declaration; hide meaningful complexity behind one clear exported entry point in one file.

## Pre-submit red-team checklist (10 checks)

Before requesting review or opening a PR, check every item:

1. Can the PR's motivation and behavior be explained in three plain sentences? If not, tighten or split the design.
2. Does every new API, tool, index, or file justify why an existing mechanism could not be extended?
3. Are public APIs and storage schemas clean, doc-commented, and free of mirror interfaces or `as unknown as` casts?
4. Does any storage or RPC path scan a full table, loop quadratically, or re-read state per iteration?
5. Does any path grant ambient authority, look up bindings by string, or rewrite live model history?
6. Are core/kernel commits cleanly separable from UI commits?
7. Did you delete every comment that restates code or narrates the diff, and revert any spurious formatting churn?
8. Did you strip any prompt text the agent does not need to act on?
9. Does at least one behavioral test (or explicit manual verification in the PR body) prove the real end-to-end flow instead of mocking internal wiring?
10. When triaging AI review findings, did you filter out noise and verify every remaining item against the live code?

## Review communication norms

- Pair every design objection with a concrete alternative or a clarifying question about the use case.
- State the strength of your opinion clearly (blocker vs negotiable concern vs nit vs "up to you").
- Keep blame on mechanisms or agent habits, never on people.
- Never forward unverified AI-generated review comments as your own without labeling them clearly as unverified.
- Be willing to reverse an earlier suggestion openly when the built result proves a simpler shape works better.
