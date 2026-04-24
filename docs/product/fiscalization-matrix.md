# Fiscalization Matrix — Per-Jurisdiction Adapter Spec

> **Status**: stub. Full content lands alongside Phase 12 international rollout.
> **Referenced from**: [toast-clone-plan.md §8A.3](./toast-clone-plan.md#8a3-fiscalization--per-region-partner),
> [§4.24](./toast-clone-plan.md#424-security-compliance-audit),
> [§10.4](./toast-clone-plan.md#104-compliance).

## Scope

Per-region fiscal-receipt adapters. Each jurisdiction is a pluggable
adapter that signs sales before receipt print. Sale is not "closed"
until the adapter returns. Rollback/correction semantics vary per region.

## Jurisdictions & partner preference

| Region | Regulation | Preferred partner | Archive retention |
|---|---|---|---|
| DE | KassenSichV + TSE | **Fiskaly** | 10 years |
| AT | RKSV | Fiskaly | 7 years |
| FR | NF525 | Addictic or Fiskaly FR | 6 years |
| IT | RT telematic send | Certified-printer + PAC | 10 years |
| PL | JPK file | Native adapter | 5 years |
| ES | TBAI | Regional integrator | 5 years |
| PT | SAF-T | Regional integrator | 10 years |
| QC | SRM + MEV | Revenu-Québec MEV | 6 years |
| MX | CFDI 4.0 | PAC partner | 5 years |
| BR | NFC-e | Per-state SAT | 5 years |
| KSA | ZATCA Phase 2 | ZATCA integrator | 6 years |
| IN | GST + IRN + e-Way | GSP partner | 8 years |

## Outline per adapter

Each adapter doc section covers:

1. **Regulation summary** — what is required, effective dates, fines.
2. **Receipt-numbering rules** — gap-free monotonic per terminal per
   fiscal year, or per calendar day, or other.
3. **Signature format** — TSE hash-chain, QR-code embedded, SAT digital
   signature, etc.
4. **Correction / rollback semantics** — reversal invoice vs compensating
   entry vs void receipt.
5. **Export / reporting** — DSFinV-K (DE), SAF-T (PT), monthly CFDI (MX),
   E-Way bill (IN).
6. **Archive retention** — years, medium, integrity proof.
7. **Partner integration** — API, SDK, webhooks, fallback if partner down.
8. **Test vectors** — sample signed receipts, audit-trail integrity checks.
