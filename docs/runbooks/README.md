# Runbooks

> **Purpose**: Reactive procedures for known failure modes. One file per failure mode. Each runbook tells any agent — operator, Claude.ai, or Claude Code — exactly what to do when a specific symptom appears, in the correct order, with no improvisation.
>
> **When to consult**: When an incident matches a runbook's symptom. The session-start protocol does not require reading individual runbooks — only this index. Open the specific runbook when the symptom matches.
>
> **When to write**: When a novel failure mode is encountered and resolved during a session, write the runbook before the session ends. Per Hard Rule 4 in `CLAUDE.md`.

---

## Index

| Runbook | Symptom | Last triggered |
|---|---|---|
| [example-runbook.md](./example-runbook.md) | [What you observe when you need this runbook] | [YYYY-MM-DD or "never"] |

---

## Runbook format

Each runbook follows this format:

```markdown
# Runbook — [Failure mode title]

**Symptom**: [What you observe — error message, behavior, dashboard signal]

**Root cause**: [What is actually happening underneath]

**Last triggered**: [YYYY-MM-DD or "never"]

**Confidence**: High | Medium | Low — [based on how many times this has been verified]

## Procedure

1. [First step — be specific. Include commands, paths, dashboard locations.]
2. [Second step]
3. [Continue numbered steps]

## Do NOT

- [Specific things that look like they should fix this but make it worse]
- [Common false-trail recoveries]

## Verification

[How to confirm the issue is resolved. Specific check, not a vague "make sure it works".]

## Related

- Lesson: [link to lessons.md entry if any]
- Decision: [link to decisions.md entry if any]
```

---

## Authoring guidelines

A runbook is worth writing when:

1. The failure has been seen at least once and resolved
2. The resolution path is non-obvious (otherwise it doesn't need a runbook)
3. The cost of re-debugging it from scratch is meaningful

A runbook is **not** a general troubleshooting guide. It is a specific procedure for a specific symptom. If you find yourself writing "if X then do A else do B," you probably have two runbooks.
