# Security Policy

## Reporting a vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Email `security@pos.local` (replace with real address once DNS is set)
with:

- A description of the issue
- Steps to reproduce
- Impact assessment
- Any suggested mitigation

You will receive an acknowledgement within 2 business days. We aim to
triage within 5 business days and fix critical issues within 30 days.

## Scope

In scope:

- Source code in this repository
- Deployed production environments under `*.pos.local`
- Authentication, authorization, and session flows
- Payment integration surfaces (adapter boundaries; we do not accept
  findings on PSP-side vulnerabilities — report those to the PSP)
- Data handling in the primary database and caches

Out of scope:

- Social engineering
- Physical attacks on merchant terminals
- Vulnerabilities in third-party dependencies already tracked by public
  CVE feeds
- Issues in end-of-life branches

## PCI-DSS posture

This application is operated under **SAQ-P2PE / SAQ-C-VT** scope. No
primary account number (PAN), track data, CVV, or PIN is ever accepted,
transmitted, stored, processed, or logged by our code, database, or
analytics pipeline. Card readers return only tokens, last-4, brand, and
entry method.

Any report indicating that raw card data has entered our scope is treated
as a **Sev-1 incident**.

## Safe harbor

We will not pursue legal action against researchers who:

- Report in good faith through the channel above
- Avoid privacy violations, data destruction, or service disruption
- Give us reasonable time to remediate before public disclosure

## Hall of fame

Researchers who responsibly report confirmed vulnerabilities will be
credited in the release notes of the fix (with permission).
