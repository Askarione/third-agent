# Current State

> **Purpose**: A living snapshot of what is true on this project right now. Subsystem status, in-flight work, known gaps. Read at every session start. Updated at every session end if anything material changed.
>
> **Last updated**: [YYYY-MM-DD by name or AI agent]

---

## Subsystem status

| Subsystem | Status | Notes |
|---|---|---|
| [Frontend] | ✅ Healthy | [Last deploy date, current version] |
| [Backend / API] | ✅ Healthy | [Last deploy date] |
| [Database] | ✅ Healthy | [Schema version, last migration] |
| [Auth] | ⚠️ Partial | [What's degraded and why] |
| [Payments] | ✅ Healthy | [Provider, last reconciliation] |
| [Email] | ✅ Healthy | [Provider, last send check] |
| [Third-party integrations] | ⚠️ Investigating | [Specific issue] |

Status legend:
- ✅ Healthy — working as intended
- ⚠️ Partial — degraded but functional
- 🔴 Down — not working
- 🚧 Under construction — actively being changed

---

## In flight

Work currently in progress. Each item should have an owner and a target.

- **[Feature or fix name]** — [one-line description]. Owner: [you or AI]. Target: [date or milestone]. Status: [where it is right now].
- **[Another item]** — [...]

---

## Known gaps

Things that should exist but don't yet. Things that are wrong but haven't been fixed. Things that the operator is aware of but has consciously deferred.

- [Gap 1] — [why it exists, when it might be addressed, what the workaround is]
- [Gap 2] — [...]

---

## Recent material changes

The last 5–10 changes that altered how the project works. Anything older rolls into `recent-incidents.md` or out of scope.

| Date | Change | Why |
|---|---|---|
| [YYYY-MM-DD] | [What changed] | [Why it changed] |
| [YYYY-MM-DD] | [...] | [...] |

---

## Active credentials and access

[Any credentials, API keys, or access notes that affect day-to-day operations. Do not log secrets here — log the existence and rotation schedule.]

- [Service]: rotated [date]. Stored in [location].
- [Service]: expires [date]. Renewal owner: [name].

---

## Notes

[Anything else that an AI agent or future-you needs to know about the current moment. Project-specific context that doesn't fit elsewhere.]
