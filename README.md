# AI Software Factory — Minimal Prompt Kit v3

This kit is the manual version of AI Software Factory.

It allows you to see the steps and outcomes clearly and provides a structured method for using AI coding tools to stop drift and unwanted changes.

It is for developers and teams who want stronger control, lower rework, and clearer decision gates in AI-assisted software delivery.

WARNING: THIS HAS MULTIPLE STEPS AND IS SLOWER THAN PROMPT-BUILDING. BUT THE OVERALL SPEED IS MUCH FASTER BECAUSE YOU DO NOT HAVE TO CHASE THE NEXT BUG THAT WAS INTRODUCED IN THE FIX.

## Why use this

Most AI coding failures do **not** come from raw model weakness.
They come from blurred stages:
- auditing while building
- building without a hard spec
- planning without constraints
- reviewing vaguely instead of adversarially
- moving too fast and discovering the real problem late

This prompt kit solves that by forcing a clean order:

1. **Initial Audit** — understand current reality before deciding the solution
2. **Spec** — define exactly what must be true
3. **Spec Audit** — challenge the spec before code is written
4. **Plan** — define the smallest safe implementation sequence
5. **Plan Audit** — challenge the plan before changes are made
6. **Probe** — resolve any empirical blocker with the smallest useful test
7. **Build** — implement only what was approved
8. **Build Audit** — adversarial review of what was actually changed

## What to expect

This method is usually:
- **slower upfront**
- **more structured**
- **more disciplined**
- **less magical feeling**

But it is also usually:
- **more accurate**
- **less error-prone**
- **better at handling non-obvious risk**
- **better at reducing rework and endless loops**

You are trading speed at the start for correctness and stability at the end.

## How to use this repo

Use one AI as the **worker/author** and another AI as the **auditor/reviewer** where possible.

**This separation matters.**

For best results, use separate AI models (eg. Claude for authoring, ChatGPT for audit), or at minimum, separate chats for authoring vs auditing stages.

Recommended sequence:

1. Run `01-initial-audit.md`
2. If the audit is blocked on runtime truth, run `06-probe.md` before specing further
3. Use the audit output to run `02-spec.md`
4. Run `03-spec-audit.md`
5. Revise the spec if needed, then rerun spec audit until it is fit to proceed
6. Run `04-plan.md`
7. Run `05-plan-audit.md`
8. Revise the plan if needed, then rerun plan audit until it is fit to proceed
9. If a critical empirical question remains, run `06-probe.md`
10. Run `07-build.md`
11. Run `08-build-audit.md`
12. Fix anything the build audit surfaces, then rerun build audit if required

For a worked walkthrough, see [EXAMPLE.md](EXAMPLE.md).

## Gate rules

Use these rules strictly.

### After Initial Audit
- `SAFE_TO_SPEC` -> proceed to spec
- `SAFE_TO_SPEC_WITH_RISKS` -> proceed to spec, but carry the risks into the spec explicitly
- `BLOCKED_PENDING_CLARIFICATION` -> do not spec yet; resolve the missing clarification first
- `BLOCKED_PENDING_PROBE` -> do not spec past the unresolved uncertainty; run a probe first

### After Spec Audit
- `ACCEPT` -> proceed to plan
- `ACCEPT_WITH_RISKS` -> proceed to plan only if those risks are explicitly accepted and preserved in planning
- `NEEDS_FIX` -> revise spec and rerun spec audit
- `BLOCKED` -> stop until the blocking issue is resolved

### After Plan Audit
- `ACCEPT` -> proceed to build
- `ACCEPT_WITH_RISKS` -> proceed to build only if the risks are consciously accepted and the verification burden is preserved
- `NEEDS_FIX` -> revise plan and rerun plan audit
- `BLOCKED` -> stop until the blocking issue is resolved

### After Build Audit
- `ACCEPT` -> ready for verification / merge / ship decision
- `ACCEPT_WITH_RISKS` -> usable, but only if the unresolved risks are explicitly accepted
- `NEEDS_FIX` -> make fixes and rerun build audit
- `BLOCKED` -> stop; do not ship

## Revision-loop rule

Do **not** advance to the next stage just because something feels "close enough."
If a stage returns `NEEDS_FIX` or `BLOCKED`, revise **that same stage artifact** and rerun the same audit.

## Recommended working rules

- Do not skip straight to build unless the task is genuinely tiny and low-risk.
- Do not let the same prompt both implement and audit.
- Keep the task text identical across all stages unless the task itself is formally clarified.
- When moving between stages, paste the full prior artifact whenever possible rather than a shortened summary.
- Keep the scope of each run tight.
- Require file:line evidence for non-trivial claims.
- If a question is empirical rather than static, note that clearly instead of pretending certainty.
- Prefer bounded, reversible changes.
- If proof is absent, treat the uncertainty honestly. Do not silently upgrade "unproven" into "safe."

## Best use cases

This works especially well for:
- bug fixes with unclear root cause
- architectural changes
- auth/session/DB/env-sensitive work
- refactors with regression risk
- UI changes that touch shared state or shared components
- AI-generated code that needs stronger governance

## When this may be overkill

For very small, isolated changes with almost no blast radius, this full sequence may be heavier than needed.
But for anything ambiguous, shared, stateful, or high-risk, the structure usually pays for itself.

## Public boundary (minimal kit framing)

This repository is intentionally reduced so you can see the steps of a software factory clearly.
It does **not** include:
- orchestrator automation
- broker packet contracts
- governed artifact routing
- item-state ledgers
- human gate automation
- closeout / PR orchestration layers
- normalization mechanics

See [BOUNDARY.md](BOUNDARY.md) for the explicit public/open boundary contract.

## Full orchestrated system

For the full governed system, prompts, routing model, and orchestrated workflow:

**[www.magicboards.ai/ai-software-factory](https://www.magicboards.ai/ai-software-factory)**

## License

Licensed under the MIT License. See [LICENSE](LICENSE) for details.
