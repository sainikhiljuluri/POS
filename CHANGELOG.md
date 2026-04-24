# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Revised product plan** to close 87 gaps surfaced by parallel specialist
  critic agents (restaurant ops, platform/compliance/SRE, frontend/UX/perf/a11y).
  The plan now contains deep-dive sections for feature operations (§4A),
  surface-specific UX & accessibility (§6A), partner decisions (§8A), and
  hardware protocols (§9A); split NFRs into perf / reliability / security /
  compliance / accessibility / observability / i18n (§10.1–10.7); expanded
  risks + open questions (§13); added follow-up doc appendix (§15).
- **Strategic commits** locked into the plan:
  - **Finix API integration, sub-MoR model** for payments (§8A.1).
  - **Gusto / Check embedded payroll** (§8A.2) — payroll never built in-house.
  - **Google Cloud Platform** as the committed baseline cloud (§11, §13).
    Baseline regions: `us-central1` / `us-east4` (US), `europe-west3` /
    `europe-west1` (EU, co-located with Fiskaly). Compute on Cloud Run
    (+ GKE for stateful), data on Cloud SQL / AlloyDB (Spanner reserved
    for financial-ledger OQ), event bus on Pub/Sub + Cloud Tasks,
    storage on GCS, secrets in Secret Manager, per-tenant KEK in
    Cloud KMS CMEK.
- Seven stub follow-up docs reserved under `docs/product/` for deep topics
  (ESC/POS printing, payroll jurisdictions, fiscalization matrix, threat
  model, incident response, bar ops, i18n).
- Initial project plan: [docs/product/toast-clone-plan.md](./docs/product/toast-clone-plan.md)
  — Toast-parity feature surface, bounded-context map, data model, and
  12-phase roadmap.
- Claude Code configuration: hardened permissions, security-reviewer
  agent, `new-feature` / `run-tests` / `ship` skills.
- Governance: LICENSE, SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, README,
  CODEOWNERS, PR and issue templates.
- Safety: `.gitignore`, `.gitleaks.toml`, dependency-review and
  gitleaks CI workflows, dependabot.
- Project conventions: [CLAUDE.md](./CLAUDE.md) — non-negotiable rules
  (money, tax, audit, fiscal, offline, security) that apply at every
  phase and across every stack.
