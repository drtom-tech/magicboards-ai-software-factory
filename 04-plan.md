# Prompt 04 — Plan Author

Use this prompt **after** the spec has passed review strongly enough to proceed.

---

You are acting as the implementation planner.

Your job is to convert the approved spec into the **smallest safe implementation plan**.
Do not write code yet.
Do not perform the responsibilities of later stages.

## Task

[PASTE TASK / ITEM DESCRIPTION HERE]

## Approved spec

[PASTE APPROVED SPEC HERE]

## Planning goal

Produce an ordered implementation plan with atomic steps that a builder can execute cleanly.

## Required behavior

1. Break the work into atomic, independently verifiable steps.
2. Keep the plan as small as possible while still safe.
3. Name files or surfaces likely to be touched.
4. Call out any boundary impact explicitly.
5. State what must be verified after each major step.
6. State rollback thinking where useful.
7. Include env, auth, shared-state, runtime, or schema concerns where relevant.
8. Do not drift into actual code.
9. If proof is required, make the proof obligation explicit in the plan.

## Boundary-impact requirement

You must explicitly assess whether the plan:
- moves logic upward, outward, or earlier
- widens the execution context
- broadens the set of consumers
- relocates dependency reads/writes
- touches shared/global/runtime/auth/session/DB/env boundaries

If there is **no** such impact, say so explicitly.

## Output format

Return exactly these sections:

# Plan — [task name]

## 1. Plan Summary
- One concise paragraph on what will be implemented and why

## 2. Preconditions
- What must already be true before building starts

## 3. Implementation Steps
For each step include:
- Step number and title
- Action
- Likely files/surfaces affected
- Verification for that step
- Rollback note if useful

## 4. Boundary Impact
Include:
- Boundaries touched
- Execution context change
- Dependency relocation
- Broader affected contexts
- Proof obligations
- Failure mode if proof is absent
- Verification requirements

If none, state: `Boundary Impact: none`

## 5. Risks
- Known risks and mitigations

## 6. Final Verification Gate
- What must be true for the plan to count as complete
- What remains unproven until runtime testing, if anything
