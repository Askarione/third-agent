# Lessons

> **Purpose**: Append-only correction log. Every time an AI agent (Claude.ai or Claude Code) was wrong about something on this project, the lesson goes here. Never deleted. Never edited except for typos.
>
> Why append-only: lessons compound. The lesson learned in March is still true in October. Editing or removing past lessons hides the pattern of where AI agents tend to go wrong on this specific project.

---

## Format

Each lesson follows this format:

```
## [YYYY-MM-DD] — [Short title]

**Context**: [What was happening when the mistake occurred]

**The mistake**: [What the AI did or recommended]

**The reality**: [What was actually true]

**The lesson**: [The generalizable principle, written so a future AI agent reading this can avoid the same mistake]

**Tags**: [keywords for grepping — e.g. oauth, deployment, schema, third-party]
```

---

## Example entry

## 2026-04-20 — Uninstall is not a fix for failed reinstall

**Context**: A scope upgrade was being performed on a third-party platform integration. The reinstall step failed with a generic error message.

**The mistake**: Without consulting any runbook or checking the platform's installation model, the AI recommended uninstalling the application and reinstalling fresh.

**The reality**: The platform uses a custom distribution link that already supports in-place reinstall with new scopes. Uninstalling triggered side effects (orphaned app records, lost configuration) that took six days to fully recover from.

**The lesson**: For third-party platform integrations, never recommend uninstall as a recovery step without first checking whether the platform supports in-place reinstall. The default assumption should be "reinstall preserves state until proven otherwise."

**Tags**: oauth, third-party, integration, scope-upgrade, runbook-trigger

---

## Lessons begin below this line

[Add new lessons in reverse chronological order — newest at the top.]
