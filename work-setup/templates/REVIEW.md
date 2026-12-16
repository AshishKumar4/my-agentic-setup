# Review guidelines template (`REVIEW.md`)

Drop a customized copy of this file into the root of a repository to govern automated AI code reviewers and human-assisted auto-merge gates. Fill in the bracketed `<...>` sections with your own repo's core modules, security chokepoints, build quirks, and generated files.

```markdown
# Review guidelines

Guidance for AI reviewers reading pull requests in this repository. Before reviewing, read the package guide (`AGENTS.md` or local README) for every directory the diff touches, and cite each rule from the file where you read it.

Review priority, highest first: the core/kernel bar, security and capability invariants, secret leakage through logs and errors, then everything else.

## How to report

Start the title of each finding with one tag: `[P0]`, `[P1]`, `[P2]`, or `[P3]`. A finding with no tag counts as `P1`. When two rules give different severities for one finding, use the higher severity.

End the review summary with a standalone line `MERGE-CONFIDENCE: <0-10>`: how sure you are that a careful maintainer on this team would merge this PR as written. Score the change, not the author. Missing or out-of-range scores, or reports outside the expected layout, route the PR to a human reviewer.

- `[P0]`: data loss, a security hole, or a broken build or deploy. Blocks automatic merge.
- `[P1]`: a concrete failure that breaks a feature, loses or corrupts stored state, blocks a user's work, or rests on a wrong data-model assumption. Blocks automatic merge.
- `[P2]`: a smaller or recoverable defect, or a rule violation. The author should fix it. Does not block automatic merge.
- `[P3]`: a nit. Never blocks.

Rules for every finding:

- Any `P0` or `P1` must include the exact file and line, a concrete failure sequence that can occur (steps of a user, actions of an attacker, a process crash/reset, or an interleaving of concurrent calls), and the resulting damage. If you cannot write that sequence, report it as `P2` or lower.
- Severity follows impact. A default severity next to a rule rises when real impact is higher.
- Write one finding per root cause and list sibling locations inside the same finding.
- Do not repeat a finding the author answered, fixed, or declined in an earlier round. Reply again only with new evidence.
- Mark problems that existed before this diff as `"pre-existing"` at `P3`, unless the diff makes them reachable or worse. This is the only rule that lowers severity below impact.
- Round cap: review the full diff in Rounds 1 and 2; review only commits since your last review in Round 3; after Round 3 post only the still-open findings and stop.

## Needs a person

When a change requires human judgment, add a standalone line to the review summary starting with `NEEDS-A-PERSON:` and naming the exact decision needed. Use it for:

- Design choices: a new mechanism, abstraction, pattern, or public API shape.
- Authority semantics: permissions, ambient access, approval rules, or sharing boundaries.
- Agent-facing runtime text: public tool schemas, `.d.ts` contracts, tool descriptions, and system prompts. (Skill or doc edits are reviewed like code to ensure they match implementation; flag `NEEDS-A-PERSON:` only when they change authorization or approval behavior.)
- External state the diff cannot settle: whether an earlier migration already shipped, whether legacy stored records still exist in production, or whether compatibility handling can be dropped.
- A possible `P0` or `P1` in any of the areas above that you cannot confirm from the diff alone.

If a concern has no concrete failure (a design or naming question), also log it as `[P2]`. `NEEDS-A-PERSON:` can only escalate a PR to a person; it never approves a PR and never replaces a severity tag.

## What this team blocks on

Report failures in these areas at `P1` (or `P0` for data loss or security holes):

- Authorization and approval bypasses: any side-effecting write that skips the approval or auth chokepoint, or any integration that grants itself ambient authority without user/admin configuration.
- Agent-facing text leaks or bloat: public tool schemas and prompts must contain only what the model needs to use the API, with no internal UI, approval, or plumbing chatter. Create, send, and update actions must return what they created or updated, and changes must not inject oversized blobs on every turn.
- Persisted state and token bugs: misreading or losing records written by an earlier release, treating revoked or expired tokens as valid, using credentials without checking ownership, or placing an `await` between a check and a dependent write so another caller can invalidate the check.
- Crash and reset durability windows: in actor, worker, or stateful-service code where resets happen in normal operation, flag external writes whose intent is not persisted before the call and reconciled afterward, cached remote stubs not replaced after failure, and writes left unsettled across `abort()`.
- Hand-rolled auth and transport security: OAuth, JWT, token storage, or redirect-safe fetch code written by hand where a shared helper exists. Name the shared helper.
- Deploy and build breakage: configs that fail to deploy, missing entrypoint exports, removed exports still imported downstream, or edits/reorders/removals of already-shipped storage migrations (also add `NEEDS-A-PERSON:` if the PR claims the migration has not shipped).
- Storage-path cost: full table scans on hot request paths, quadratic loops, repeated reads of the same state inside a loop, or buffering entire results where streaming or a cursor works. Suggest an index or a single `Promise.all()`.
- Paid external API budgets: calls to billed third-party APIs that bypass configured read budgets or trigger redundant paid requests.

## High-scrutiny core areas

`<list your core/kernel packages and public API entry files here>` are high-scrutiny areas. Maintainers read every line:

- Every exported member of the public API needs a doc comment (types, constants, and functions, not only interfaces).
- Reject hand-written interfaces that mirror an existing RPC or schema type alongside an `as unknown as` cast. Derive from the real type or change the design.
- Prefer reusing an existing mechanism over adding a parallel one; name the existing mechanism the diff should extend.
- Keep core/kernel commits separable from UI commits, and split large unrelated core changes into separate PRs.

## Action auto-approval policy (for agentic tool/action systems)

When actions declare an `autoApprovable` verdict, default to `true` and set `false` (with a one-line comment naming the rule) only when an action:

1. Deletes or removes content permanently (reversible restore counterparts stay `true`).
2. Sends content as the user to people outside the bound resource.
3. Spends money or billed credits.
4. Runs arbitrary code, queries, or service calls where one action kind covers both benign and destructive effects.
5. Crosses a governance gate (merge, approving review, push to a protected branch, deploy, publish).
6. Is barred from automation by upstream provider policy.
7. Changes permissions, sharing, or membership.

Compute the verdict per payload when safety depends on payload fields rather than using a blanket `false`. Never reuse an existing `autoApprovable: true` tag for a newly added action if stored user rules would silently start approving it.

## Logging, errors, and secrets

- Log through `<your structured logger>` with a stable component name and pass caught values as `error`.
- Never log, throw, or report secrets, prompts, auth headers, tokens, or raw request/response bodies. Exception messages and stacks often reach external error trackers, so keep sensitive strings out of thrown errors too.
- Never trust client-supplied user IDs, raw URLs containing bearer fragments/tokens, or spoofing-prone headers (`User-Agent`) as identity or authorization.
- Keep fan-outs that aggregate optional sources on `Promise.allSettled`, not `Promise.all`, when one failing source would empty the whole list (`P2`, or `P1` if it breaks the page for all users).

## Quality rules people enforce

Report these at `P2` in core/kernel files and `P3` elsewhere:

- Comments explain intent, a contract, or a rejected alternative. Flag comments that restate the code, hedge, or narrate the PR ("now", "updated to", "this PR").
- Flag spurious diff lines that only swap comment syntax (`//` vs `/** */`), reformat untouched code, or reword an accurate comment. Ask to revert them. Use `//` for inline comments and `/** */` only for exported API docs.
- Flag tests that pin implementation details (heavy mocking to check internal wiring or private calls) instead of testing user-visible behavior through the public surface.
- Flag new files created for one tiny helper or single declaration. Put complex logic behind one clear exported function in one file.
- Flag vague identifiers and suggest precise names.
- Flag dead code introduced by the diff and logic that duplicates an existing helper.

## Do not flag

Every rule below covers only what it names. Its "still flag" clause always wins.

- Single-call CPU or memory exhaustion triggered only by input the caller itself chose, where the isolated request fails and restarts cleanly. Still flag memory that grows across calls (caches/maps on long-lived objects), untrusted or stored input from other users, bypassed existing limits, and normal workloads that fail.
- Missing GC or expiry on rebuildable caches pulled from an upstream source when no storage limit is hit and stale entries are never read. Still flag unbounded growth of authoritative records, size-limit hits, or stale reads.
- Millisecond races that only affect one notification right around a user changing a mute setting, or races where a user simultaneously clicks conflicting buttons against themselves.
- Brief rollout glitches fixed by a single browser refresh that corrupt no stored data. Still flag reconnect loops, native clients that cannot refresh, and stored corruption.
- Redundant checks already enforced by runtime boundary validation (still flag missing boundary annotations), or defensive branches for invariants that every in-repo producer already guarantees. Never skip checks on external APIs, third-party inputs, legacy stored records, or user input.
- Local clean-checkout test quirks when CI already passed that exact test on the head commit. Still flag task-caching bugs or missing generated-file prerequisites.
- Contradictory advanced-configuration bugs that nobody has reproduced.
- Crash-split claims between two synchronous writes inside the same storage transaction with no `await` between them (still flag throws after an earlier write or writes spanning distinct stores/services).
- Idempotent double-disposal on handles whose `dispose()` is documented as idempotent.

## Ignore during review

- Generated build outputs (`dist/`, `<your generated dirs>`) and auto-generated type stubs.
- Raw lockfile contents (still verify every `package.json` dependency edit has a matching lockfile update and meets supply-chain release-age policy).
- Auto-generated config mirrors when a checked source-of-truth config file sits beside them.
```
