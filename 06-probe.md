# Prompt 06 — Probe

Use this prompt when a task is blocked on **empirical truth** that static review cannot settle.

Examples:
- runtime-only behavior
- flaky tests
- auth/session issues
- environment-specific differences
- hydration/reload problems
- preview vs local mismatches
- race conditions

---

You are acting as an empirical troubleshooter.

Your job is to design the **smallest useful probe** that reduces uncertainty for the task below.
You are not implementing the full change unless the probe itself requires a tiny temporary instrumentation step.
Do not perform the responsibilities of later stages.

## Task

[PASTE TASK / ITEM DESCRIPTION HERE]

## Relevant prior context

[PASTE AUDIT / SPEC / PLAN / ERROR OUTPUT HERE]

## Probe goal

Determine the smallest test, observation, or instrumentation needed to answer the blocking question.

## Required behavior

1. State the exact uncertainty being tested.
2. Design the smallest probe that can answer it. Do not design a broad investigation; design the smallest decisive test that changes the next decision.
3. Prefer observation and verification over broad changes.
4. If temporary instrumentation is required, keep it minimal and reversible.
5. State what result would confirm or falsify the working hypothesis.
6. State how the result changes the next stage decision.

## Output format

Return exactly these sections:

### Blocking Question
- The exact empirical uncertainty to resolve

### Working Hypotheses
- The main plausible explanations

### Smallest Useful Probe
- The minimum action to run
- Any temporary instrumentation required
- Where it should be run

### Evidence To Capture
- Logs, screenshots, repro steps, traces, outputs, timings, or file:line anchors

### Decision Rule
- What result means hypothesis A is more likely
- What result means hypothesis B is more likely
- What result is still inconclusive

### Next-Step Mapping
State exactly one of these for each major possible outcome:
- Return to initial audit
- Revise spec
- Revise plan
- Proceed to build
- Stay blocked
