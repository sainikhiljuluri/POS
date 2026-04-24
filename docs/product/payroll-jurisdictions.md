# Payroll Jurisdictions — Rule Variants

> **Status**: stub. Full content lands alongside Phase 5 payroll integration.
> **Referenced from**: [toast-clone-plan.md §8A.2](./toast-clone-plan.md#8a2-payroll--gusto-or-check-embedded-payroll-api-committed)
> and [§10.4](./toast-clone-plan.md#104-compliance).

## Scope

The **tax-filing authority lives with our partner (Gusto or Check embedded)**.
This doc captures the compliance-flag surface — the state, local, and
federal rules our system must **detect and surface** so the partner can
file correctly. We never write tax-filing logic here.

## Outline

1. **Federal baseline** — FLSA overtime, 7(i) retail/service exemption,
   tip-credit rules, **80/20 tip-credit rule** (2021 DOL), new-hire reporting.
2. **State predictive-scheduling laws** — NYC (72h notice), Seattle,
   Oregon, California (Fair Workweek cities), Chicago. Premium-pay
   triggers when schedule changes late.
3. **State paid-sick-leave mandates** — 15+ states + municipalities:
   accrual rates, caps, carryover, usage triggers.
4. **State meal-break premiums** — California (1h premium per missed
   meal), Illinois ODRISA, others. Trigger logic.
5. **Local jurisdictions** — NYC, PA (RITA), OH (thousands of localities)
   — complexity here is why we partner.
6. **Garnishments** — child support, IRS levy, student loan; priority
   ordering; state-specific caps.
7. **Tip-pooling legality** — mandatory tip pools post-2018 FLSA; BOH
   (back-of-house) tip sharing rules; tip-credit-claiming employers
   cannot pool with non-tipped.
8. **E-Verify** — states mandating vs optional.
9. **Benefits** — ACA 1094/1095 thresholds, Form 5500 for ERISA plans.
10. **Data model** — which fields our system captures per employee per
    jurisdiction; what handed off to partner.
