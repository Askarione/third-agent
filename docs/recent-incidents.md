# Recent Incidents

> **Purpose**: Rolling 30-day summary of significant events on this project. Distills lessons + decisions + runbook triggers into one short read. Read at every session start.
>
> **Maintenance**: Entries older than 30 days roll off and the relevant detail lives on in `lessons.md`, `decisions.md`, or the runbook itself. This file stays short by design.
>
> **Last updated**: [YYYY-MM-DD]

---

## Format

Each entry follows this format:

```
## [YYYY-MM-DD] — [Short title]

**What happened**: [One paragraph summary]

**Resolved by**: [Lesson logged | Decision logged | Runbook followed | Runbook written]

**Time cost**: [Minutes / hours / days]

**Linked**: [lessons.md entry | decisions.md entry | runbook path]
```

---

## Example entry

## 2026-04-20 — Third-party scope upgrade cascade

**What happened**: A scope upgrade on a third-party platform integration triggered a seven-day debugging cascade. Root cause: AI-recommended uninstall as a recovery step for a failed reinstall, without consulting any runbook or checking the platform's installation model. Fix was a thirty-second action once the correct path was identified.

**Resolved by**: Lesson logged + runbook written

**Time cost**: 7 days, ~12 hours of active debugging

**Linked**: `lessons.md` (2026-04-20), `runbooks/third-party-scope-upgrade.md`

---

## Incidents begin below this line

[Newest at the top. Roll off entries older than 30 days.]
