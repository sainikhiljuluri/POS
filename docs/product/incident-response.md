# Incident Response

> **Status**: stub. Full content lands at Phase 0 completion.
> **Referenced from**: [toast-clone-plan.md §10.2](./toast-clone-plan.md#102-reliability--data).

## Scope

How we detect, respond to, and learn from incidents. Covers severity
definitions, on-call structure, escalation, communications, and
post-mortems. Applies across the whole platform.

## Outline

1. **Severity definitions**
   - **SEV-1** — > 10% of merchants impacted, payments down, data loss,
     security breach, safety incident. Always page IC + exec.
   - **SEV-2** — single merchant fully down, fiscal adapter stuck,
     major feature degraded. IC + on-call.
   - **SEV-3** — degraded performance, non-critical feature broken,
     customer-visible workaround available. On-call only.
2. **Incident Commander role** — one person per incident, even if
   single-person on-call. Responsibilities: coordinate, not execute.
3. **On-call rotation** — primary, secondary, deep-expert per domain.
   Paging tool + escalation ladder.
4. **Communications** — internal channel, status-page update cadence,
   merchant-facing SMS/email template, exec briefing template.
5. **Escalation chart** — IC → domain expert → engineering lead →
   CTO → CEO. When to jump levels.
6. **Runbooks** — SEV-1 response, payment outage, data-loss suspicion,
   security-incident triage, third-party-dependency outage.
7. **Post-mortem template** — blameless, structured (what, when, impact,
   detection, response, root cause, contributing factors, action items,
   prevention). Published internally.
8. **Game-day cadence** — monthly chaos exercise + quarterly full-region
   failover drill. Results feed runbook updates.
9. **Metrics** — MTTD, MTTR, error-budget burn, action-item completion
   rate.
