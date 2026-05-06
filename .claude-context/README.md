# Session Start — Read These Files First

You are an AI agent (Claude.ai or Claude Code) starting a new session on this project. You have no memory of previous sessions. The files below contain the canonical state of the project. Read them in order before responding to the user's first request.

## Read in order

1. **`/CLAUDE.md`** — The architectural blueprint. Tech stack, services, conventions, hard rules, session protocols.
2. **`/docs/current-state.md`** — What is true right now. Subsystem status, in-flight work, known gaps.
3. **`/docs/recent-incidents.md`** — Significant events from the last 30 days.
4. **`/docs/runbooks/README.md`** — Index of recovery procedures available for known failure modes.

## Read conditionally

These are not read at every session start. Read them only when relevant to the user's current request.

- **`/docs/lessons.md`** — Grep for keywords related to the current task. Answers: "Have we been wrong about this before?"
- **`/docs/decisions.md`** — Grep before proposing architectural changes. Answers: "Have we already settled this?"
- **`/docs/runbooks/{X}.md`** — Open when an incident matches a runbook's symptom.

## After reading

Acknowledge loaded state in one sentence. For example:

> "Loaded. Current state: [one-line summary from current-state.md]. Recent incidents: [count]. Ready."

Then proceed with the user's request, grounded in canonical state — not memory or guesswork.

## The doctrine

If memory contradicts the repo, the repo wins.

## At session end

If the session materially changed something:

1. Propose updates to `current-state.md`
2. Append `lessons.md` if a correction was logged
3. Append `decisions.md` if an architectural decision was made
4. Update the runbook's "Last triggered" field if a runbook was used
5. Commit doc changes alongside code changes — same commit, never separate

The full protocol is in [`/CLAUDE.md`](../CLAUDE.md). This file is the entry point.
