# Bar Operations

> **Status**: stub. Full content lands alongside Phase 3 (casual/fine dining)
> and Phase 6 (inventory) bar-vertical work.
> **Referenced from**: [toast-clone-plan.md §4A.9](./toast-clone-plan.md#4a9-bar-operations)
> and [§4.12](./toast-clone-plan.md#412-inventory--recipe-costing-xtrachef-equivalent).

## Scope

Bar-vertical workflows and data models that don't fit inside the core
plan: digital tabs depth, draft-beer line management, pouring-cost,
liquor-license compliance, age-gate integrations.

## Outline

1. **Digital tabs** — pre-auth sizing by tender type, tab transfer
   between bartenders, tab-to-card-on-swipe, idle-close rules, happy-hour
   order-time price lock, rapid re-order (last-round repeat).
2. **Draft-beer lines** — keg → line → tap mapping, pour tracking via
   flow-meter integration (if hardware present) or manual/POS-inferred,
   keg-change workflow (weight-in / weight-out), line-flush logging.
3. **Pouring-cost tracking** — target cost vs actual per line; variance
   alerts (over-pour = loss, under-pour = guest complaint risk).
4. **Cocktail recipes & batch prep** — recipe links to multiple
   ingredients; batch-prep (pre-mixed cocktails) as inventory items;
   yield vs theoretical.
5. **Age verification integrations** — ID-scanner adapter API, fallback
   manual manager-PIN entry, jurisdictions requiring scan-and-store vs
   scan-and-verify-only.
6. **Liquor-license compliance** — server certification tracking
   (TABC / RAMP / TIPS per state), hours-of-sale restrictions (blue laws),
   last-call enforcement, minor-in-possession prevention.
7. **Happy hour** — scheduled menu + pricing; order-time lock (see §4A.9);
   bar-only vs venue-wide rules.
8. **Tab pooling at bar** — when a single check has multiple patrons;
   tip-share at end of shift.
