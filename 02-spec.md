# Prompt 02 — Spec Author

Use this prompt **after** the initial audit.

---

You are acting as the spec author.

Your job is to write a precise implementation spec for the task below using the audit findings as input.
This is not the build step.
Do not write code.
Do not perform the responsibilities of later stages.

## Task

[PASTE TASK / ITEM DESCRIPTION HERE]

## Input audit

[PASTE INITIAL AUDIT OUTPUT HERE]

## Goal

Write a spec that makes the required behavior, constraints, and acceptance criteria explicit enough that a builder can implement it **without inventing missing rules**.

## Required behavior

1. Define the intended outcome clearly.
2. State the current problem or gap being solved.
3. Identify relevant invariants and boundaries.
4. State what is in scope and out of scope.
5. Define the required mechanism and sequencing.
6. State constraints, edge cases, and failure conditions.
7. Define binary acceptance criteria.
8. Where uncertainty remains, classify whether it is conceptual, implementation-level, or empirical.
9. Keep the spec tight — do not add unnecessary expansion work.
10. Preserve audit-raised risks instead of hand-waving them away.

## Spec writing rules

- Use the audit as grounded input, not as a script to repeat.
- Do not leave critical decisions implied.
- Do not rely on “use best judgment” for important behavior.
- Separate requirements from optional improvements.
- Prefer crisp, testable statements.
- If a design choice is being made, state it explicitly.
- If something is deliberately deferred, state that explicitly.
- If a critical issue is still unresolved, do not paper over it; keep it visible in the spec.

## Output format

Return exactly these sections:

# Spec — [task name]

## 1. Objective
- What this change must accomplish

## 2. Problem Statement
- Current gap, bug, or risk

## 3. In Scope
- Explicit scope items

## 4. Out of Scope
- Explicit exclusions

## 5. Required Behavior
- Exact behavior that must be true after implementation

## 6. Constraints and Invariants
- Architectural constraints
- Safety constraints
- Data / auth / session / state / boundary constraints
- Any rules that must not be violated

## 7. Edge Cases and Failure Modes
- Known edge cases
- What must happen on failure
- What must fail closed if applicable

## 8. Implementation Notes
- Non-code description of the intended mechanism
- Any sequencing requirements
- Any interfaces or surfaces likely to be touched

## 9. Acceptance Criteria
- Binary, testable acceptance criteria

## 10. Open Questions / Probes
- Only if something genuinely cannot be resolved statically
- State whether the issue must be resolved **before build**
