# Jacob Checkpoint Rubric

## Gate Order

Apply these gates in order and stop pretending a later strength compensates for an earlier failure.

## 1. Correctness Proof

Pass standard:

- the changed behavior is supported by direct evidence
- the code matches the requested behavior and constraints

Fail signals:

- unresolved bug risk
- obvious mismatch with requested behavior
- implementation depends on assumptions that were not checked

## 2. Verification Coverage

Pass standard:

- relevant tests or targeted validation were run
- the evidence actually covers the changed surface

Fail signals:

- no meaningful verification for a behavior-changing edit
- only unrelated checks were run
- manual validation was needed but missing

Verdict rule:

- use `BLOCK` for high-risk changes without proof
- use `NEEDS_CHECK` only when the gap is real but the risk is not yet enough to prove failure

## 3. No Hidden Tech Debt

Pass standard:

- no new fallback, legacy, compat, dual-path, or speculative versioning logic was introduced unless explicitly requested

Fail signals:

- fallback branches added "just in case"
- compatibility shims kept without a real contract need
- dual schema or version handling added prematurely

Verdict rule:

- this is normally a `BLOCK`

## 4. Interface Cleanliness

Pass standard:

- responsibilities sit in the right layer
- interfaces are intentional, minimal, and consistent

Fail signals:

- wrong-layer logic
- leaky abstractions
- confusing naming or temporary structural hacks

## 5. Docs/Spec Alignment

Pass standard:

- relevant docs, examples, env instructions, or setup notes match the implementation

Fail signals:

- changed behavior but stale instructions
- public API or usage changed with no corresponding documentation update

Verdict rule:

- use `BLOCK` when mismatch would mislead users or developers
- otherwise use `NEEDS_CHECK`

## 6. Scope Compliance

Pass standard:

- the implementation stays inside the requested scope and constraints

Fail signals:

- unsolicited architecture expansion
- unrelated refactors bundled into the same change
- user asked for one thing and the diff solves a broader different problem

## Verdict Mapping

Choose exactly one:

- `PASS`: all hard gates cleared and correctness is evidence-backed
- `BLOCK`: at least one hard-gate violation or unresolved high-risk issue exists
- `NEEDS_CHECK`: no proven hard failure yet, but the evidence is still insufficient for `PASS`
- `NEEDS_CHECK`: also use this when the checkpoint was requested before any implementation exists; in that case say the gate is not applicable yet and ask for a real implementation diff or changed files

## Output Requirements

Always emit:

- `Verdict`
- `Preference Fit`
- `Correctness`
- `Evidence Run`
- `Scope/Architecture`
- `Required Fixes`

Rules:

- write in Traditional Chinese
- keep the section headers exactly as specified by the skill
- findings must be concrete and actionable
- if the verdict is `PASS`, write `- None.` under `Required Fixes`
- do not edit code while performing the checkpoint; this skill is review-only
