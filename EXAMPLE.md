# Example — How to use these prompt templates

The numbered stage files in this repo (`01-initial-audit.md` through `08-build-audit.md`) are prompt templates. Each stage file contains paste markers — clearly labelled placeholders such as `PASTE TASK / ITEM DESCRIPTION HERE` — where you substitute your own task context before sending the prompt to an AI model.

Every paste marker must be replaced with your actual content before use. The prompts are designed to work with any software task — bug fix, refactor, new feature, or architectural change.

---

## Example — Bug Fix: Login session expires too early on mobile

Below is a demonstration of how to fill in `01-initial-audit.md` for a real task.

The `## Task` section in that template contains a paste marker. After substitution, the prompt sent to the AI model would read:

```
## Task

Bug: Login session expires too early on mobile devices.

Users on iOS and Android are being logged out after approximately 10 minutes
of inactivity, even though the session timeout is configured to 60 minutes
server-side. Desktop browsers are not affected.

Relevant context:
- Auth is handled in src/auth/session.ts
- Session expiry is set in config/auth.yml (SESSION_TTL: 3600)
- The mobile client uses a background refresh token mechanism in
  src/mobile/auth/refresh.ts
- This regression was introduced sometime after the v2.4.0 release
- No changes were made to session.ts in that release, but the mobile
  background refresh logic was refactored
```

The rest of the `01-initial-audit.md` prompt — the required behavior, review posture, and output format sections — is sent unchanged. Only the paste marker is replaced with your task description.

---

## Stages that require substitution

Each stage file has its own paste markers:

- `01-initial-audit.md` — paste the task or item description
- `02-spec.md` — paste the task description and audit output
- `03-spec-audit.md` — paste the task description and the spec
- `04-plan.md` — paste the task description, audit, and accepted spec
- `05-plan-audit.md` — paste the task description and the plan
- `06-probe.md` — paste the empirical question and relevant context
- `07-build.md` — paste the task description, accepted spec, and accepted plan
- `08-build-audit.md` — paste the task description and the build diff or output

Follow the stage sequence in [00-README.md](00-README.md). Use a separate AI chat or model for auditing stages where possible.
