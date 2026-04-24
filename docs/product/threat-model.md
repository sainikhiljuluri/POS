# Threat Model — STRIDE

> **Status**: stub. Full content lands at Phase 0 completion.
> **Referenced from**: [toast-clone-plan.md §10.3](./toast-clone-plan.md#103-security).

## Scope

A STRIDE-oriented threat model covering every surface and integration.
Reviewed at least annually and at every major feature launch. Findings
feed the SIEM alert runbook and the pentest scope.

## Outline

1. **Assets** — sales data, payment tokens, guest PII, merchant PII,
   source code, infra secrets, audit log.
2. **Trust boundaries** — internet ↔ edge, edge ↔ API, API ↔ DB,
   terminal ↔ cloud, Finix API boundary, payroll partner boundary,
   aggregator boundaries, device ↔ peripheral.
3. **Threat actors** — external attacker, insider (employee, contractor),
   compromised merchant employee, supply-chain compromise, nation-state
   (unlikely but logged), automated-fraud actor.
4. **STRIDE categories** per surface:
   - **Terminal** — skimming (shimmers, tampered readers), session hijack,
     browser exploit, malicious MDM profile.
   - **Kiosk** — unattended access, physical tampering, screen-scraping.
   - **KDS** — low-value target but lateral entry.
   - **Admin web** — session hijack, privilege escalation, CSRF.
   - **Guest web / app** — enumeration, account takeover, BOLA, payment
     fraud.
   - **API** — auth bypass, IDOR, SSRF, rate-limit evasion, abuse.
   - **Integrations** — Finix token exfil, aggregator replay, payroll-partner
     impersonation.
   - **Infra** — cloud-account takeover, IAM misuse, CI/CD compromise.
5. **Mitigation mapping** — per finding, the control in §10.3 or the
   runbook that addresses it.
6. **Residual risks** — explicit list of accepted risks with sign-off.
7. **Review cadence** — annual full review, per-feature mini-review,
   post-incident revision.
