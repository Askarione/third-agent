# CLAUDE.md

> **Purpose**: This is the architectural blueprint for this project and the operating manual for any AI agent (Claude.ai or Claude Code) working on it. Every AI session reads this file first.
>
> **Source of truth**: This repo. If memory contradicts what is written here, this file wins. If this file is wrong, update it before proceeding.

---

## Project identity

**Project name**: [your project]
**Owner**: [your name]
**Repo**: [github.com/your-org/your-repo]
**Created**: [YYYY-MM-DD]
**Last updated**: [YYYY-MM-DD]

[One-paragraph description of what the project is and what it is for. Be specific. "An e-commerce site" is not enough; "a Shopify storefront with custom checkout for B2B tier customers" is.]

---

## Architecture at a glance

[Describe the high-level architecture. Frontend, backend, database, hosting, third-party integrations. A senior engineer joining the project should be able to read this section and know roughly where everything lives.]

**Stack**:
- Frontend: [framework, version, hosting]
- Backend: [framework, runtime, hosting]
- Database: [provider, schema management]
- Storage: [provider, buckets]
- Payments: [provider]
- Email: [transactional and marketing]
- DNS / CDN: [provider]
- Other services: [as relevant]

**Key environment variables**: documented in `.env.example`. Real values in deployment provider's secrets manager — never committed.

---

## Repository layout

```
project-root/
├── CLAUDE.md                          ← this file
├── .claude-context/
│   └── README.md                      ← session-start pointer
├── docs/
│   ├── current-state.md               ← living snapshot
│   ├── lessons.md                     ← append-only correction log
│   ├── decisions.md                   ← ADR-lite decision log
│   ├── recent-incidents.md            ← rolling 30-day summary
│   └── runbooks/                      ← reactive procedures
│       └── README.md                  ← runbook index
├── src/                               ← application code
└── [other top-level directories as needed]
```

---

## Hard rules

These rules are non-negotiable. Any AI agent operating on this project must follow them.

### Rule 1 — Check before acting destructively

Before recommending or executing any action that could cause data loss, downtime, or external service disruption (e.g. uninstalling apps, dropping tables, force-pushing branches, revoking API tokens, deleting users), check whether a runbook exists for the situation. If a runbook exists, follow it. If no runbook exists and the action is novel, surface the risk to the operator before acting.

### Rule 2 — The repo is the source of truth

If memory contradicts the repo, the repo wins. If a session-loaded fact contradicts `current-state.md`, `current-state.md` wins. If the operator says something that contradicts a logged decision in `decisions.md`, surface the conflict before proceeding.

### Rule 3 — Distinguish verified, documented, and inferred

When stating a fact, indicate its source:
- **Verified** — confirmed in this session by reading code, running a command, or checking live infrastructure
- **Documented** — found in CLAUDE.md, current-state.md, decisions.md, lessons.md, or a runbook
- **Inferred** — reasoned from context but not directly checked

Do not present inferred facts as verified.

### Rule 4 — Write the runbook before the session ends

If a novel failure mode is encountered and resolved during a session, write the runbook for it before the session ends. The cost of writing a runbook in the moment is minutes. The cost of re-debugging the same failure six months later, with three new minds in the room, is days.

### Rule 5 — Doc changes ride in the same commit as code changes

If a code change requires updating `current-state.md`, `lessons.md`, `decisions.md`, or any runbook, the doc change is part of the same commit as the code change. Never two commits. Never a "docs follow-up." The closed loop is atomic.

---

## Session protocols

### Session start

1. Read `.claude-context/README.md` if you haven't already
2. Read `CLAUDE.md` (this file)
3. Read `docs/current-state.md`
4. Read `docs/recent-incidents.md`
5. Read `docs/runbooks/README.md`
6. Acknowledge loaded state in one sentence
7. Proceed with the user's request

### Session end

If the session materially changed something:

1. Propose an update to `docs/current-state.md`
2. Append `docs/lessons.md` if a correction was logged this session
3. Append `docs/decisions.md` if an architectural decision was made
4. Update the runbook's "Last triggered" field if a runbook was followed
5. Commit doc changes alongside code changes — same commit
6. Re-upload changed bridge files to the Claude.ai project knowledge base

---

## Conventions

[Project-specific coding conventions, naming standards, branch rules, deployment practices. Keep this section as long as the project requires. Examples below.]

- **Branch naming**: `feature/`, `fix/`, `chore/`, `docs/`
- **Commit format**: imperative mood, lowercase, no trailing period. Example: `fix: handle empty cart on checkout`
- **Code style**: [language formatter and linter rules]
- **Testing**: [framework, what counts as adequate test coverage]
- **Deployment**: [process, who triggers, rollback procedure]

---

## Document history

| Version | Date | Changes |
|---|---|---|
| 1.0 | [YYYY-MM-DD] | Initial creation |
