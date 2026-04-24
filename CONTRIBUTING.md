# Contributing

Thanks for contributing. This repo is a Toast-parity restaurant platform
under active design. Read these before touching anything:

1. [docs/product/toast-clone-plan.md](./docs/product/toast-clone-plan.md)
   — feature surface, bounded-context map, data model, and phased roadmap.
2. [CLAUDE.md](./CLAUDE.md) — non-negotiable rules (money, tax, audit,
   fiscal, offline, security) that apply at every phase and stack.
3. [SECURITY.md](./SECURITY.md) — vulnerability reporting and PCI posture.

## How phases work

Implementation is staged by phase (plan §12). Each phase ends in a real
venue operating on the product. We don't start phase N+1 until phase N
is running in production.

Tech stack is chosen **per phase** and pinned in that phase's entry in
the plan once decided. Until then, keep code stack-agnostic in the
contracts it exposes to adjacent modules (see CLAUDE.md § data/types).

## Workflow

1. Pick the phase's open issue or propose one.
2. If the change is non-trivial, start in **Plan Mode** — produce a
   written plan (files touched, tests, risks, rollback) and get sign-off
   before writing code. Reference the relevant plan section.
3. Implement with tests. TDD is the default for domain logic (money,
   tax, cart math, fiscalization, audit).
4. Verify: typecheck, lint, unit tests, integration tests (real
   ephemeral DB, no mocks), E2E on any surface the change touches.
5. Open a PR using the [PR template](./.github/pull_request_template.md).

## Review bar

- Every PR keeps CI green.
- Every PR touching `money`, `tax`, `payments`, `fiscal`, `audit`,
  `payroll`, or `inventory` paths requires the **security-reviewer**
  agent sign-off and a second human reviewer.
- Every PR touching `.claude/settings.json`, `.gitignore`, or `.mcp.json`
  requires two reviewers.
- `main` is protected: squash-merge, linear history, 1 review minimum
  (2 for the paths above).

## Branches and commits

- Branches: `feat/<slug>`, `fix/<slug>`, `refactor/<slug>`,
  `chore/<slug>`, `docs/<slug>`, `test/<slug>`.
- Commits: [Conventional Commits](https://www.conventionalcommits.org/).
  Once the phase-1 tooling lands, commitlint will enforce this.
- PR titles follow Conventional Commits. PR bodies describe **why**,
  not what — the diff shows what.

## Filing issues

- Bug: use the [Bug template](./.github/ISSUE_TEMPLATE/bug.yml). Include
  repro steps, expected, actual, and environment (terminal hardware,
  browser/OS, merchant vertical).
- Feature: use the [Feature template](./.github/ISSUE_TEMPLATE/feature.yml).
  Describe the merchant or guest problem and acceptance criteria.
  Link the relevant section of the plan.
- Security: do **not** file publicly — see [SECURITY.md](./SECURITY.md).

## Code of conduct

By participating you agree to uphold the
[Code of Conduct](./CODE_OF_CONDUCT.md).
