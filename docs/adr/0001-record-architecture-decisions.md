# 1. Record architecture decisions

- Status: accepted
- Date: 2026-04-24

## Context

We need a durable, low-ceremony place to record architecture decisions so
that contributors (human and AI) can understand *why* the system is
shaped the way it is, and so that auditors can trace non-obvious choices.

## Decision

We will use Architecture Decision Records (ADRs) as described by Michael
Nygard. Each ADR is a markdown file in `docs/adr/` with:

- Status (proposed | accepted | deprecated | superseded by #N)
- Context
- Decision
- Consequences

ADRs are numbered monotonically and never edited once accepted; they are
superseded by new ADRs.

## Consequences

- New architectural decisions require an ADR before merge.
- CLAUDE.md links here for the canonical decision history.
