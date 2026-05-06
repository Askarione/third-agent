# Decisions

> **Purpose**: Architecture Decision Record (ADR-lite) for this project. Every meaningful architectural decision lives here with reasoning and tradeoffs. Read before proposing changes that touch architectural concerns. Append when new decisions are made.
>
> Why this exists: decisions get re-litigated when the reasoning behind them is lost. Logging the decision and the tradeoffs prevents the same conversation from being had three times.

---

## Format

Each decision follows this format:

```
## D-NNN — [Short title]

**Date**: [YYYY-MM-DD]
**Status**: Accepted | Superseded by D-NNN | Deprecated

**Context**: [What was the situation that required a decision]

**Decision**: [What was decided]

**Reasoning**: [Why this option over the alternatives]

**Tradeoffs**: [What is given up by choosing this]

**Alternatives considered**: [What else was on the table]

**Tags**: [keywords for grepping]
```

---

## Example entry

## D-001 — Use Postgres over a NoSQL store for primary data

**Date**: 2026-04-15
**Status**: Accepted

**Context**: The project needs a primary datastore for user accounts, orders, and audit logs. Multiple options were considered.

**Decision**: Use Postgres (specifically Neon's hosted Postgres with Drizzle ORM) as the primary datastore.

**Reasoning**: The data model is relational. Most queries involve joins across users, orders, and audit logs. Postgres's transactional guarantees and SQL ergonomics outweigh the operational simplicity of a document store for this use case.

**Tradeoffs**: Slightly higher cognitive overhead for migrations versus a schemaless store. Slower iteration on schema changes during prototyping.

**Alternatives considered**: DynamoDB (rejected — relational queries become awkward), MongoDB (rejected — transactional guarantees insufficient for audit log integrity), SQLite (rejected — no usable hosted option for production).

**Tags**: database, schema, postgres, neon

---

## Decisions begin below this line

[Add new decisions sequentially. D-001, D-002, D-003. Newest at the top.]
