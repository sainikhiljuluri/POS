# POS

A Toast-parity restaurant operating system: POS + kitchen display +
digital ordering + payments + payroll + inventory + marketing + loyalty +
reservations + multi-location — across terminal, handheld, KDS, kiosk,
customer-facing display, operator admin web, guest ordering web, and a
consumer mobile app.

## Start here

- [docs/product/toast-clone-plan.md](./docs/product/toast-clone-plan.md) —
  authoritative feature surface, bounded-context map, data model, phased
  roadmap. **Read this before writing code.**
- [CLAUDE.md](./CLAUDE.md) — non-negotiable rules (money, tax, audit,
  fiscal, offline, security) that apply at every phase.
- [CONTRIBUTING.md](./CONTRIBUTING.md) — how to work in this repo.
- [SECURITY.md](./SECURITY.md) — vulnerability reporting and PCI posture.

## Status

Pre-implementation. The repository currently contains the plan, project
conventions, Claude Code configuration, governance, and safety guardrails.
The application itself has not yet started — Phase 0 (foundation) kicks
off when the stack for Phase 1 (café MVP) is chosen.

## Roadmap at a glance

0. Foundation — IaC, CI/CD, identity, catalog, money/tax/sale kernel
1. Café MVP — single-location coffee-shop POS (terminal, cash drawer, card, receipts, basic KDS, offline cash mode)
2. QSR + kiosk + online ordering + loyalty + gift cards
3. Casual + fine dining — tables, split checks, coursing, reservations
4. 3P delivery + consumer app + QR Order & Pay
5. Team management + payroll (heavy; see plan §12)
6. Inventory + AP automation (xtraCHEF equivalent)
7. Multi-location / enterprise / franchise
8. Reservations depth + catering + events
9. Marketing automation, loyalty tiers, reviews
10. Public API + partner marketplace
11. Capital / lending
12. International + fiscalization adapters

Each phase ends in a real venue using the product. Don't start the next
phase until the prior one is operating.

## Verticals we target

Coffee shop, QSR, casual dining, fine dining, bar & brewery, pizza,
catering, hotel F&B, food truck, ghost kitchen.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). All non-trivial work follows
Plan Mode → written plan → implementation with tests, per
[CLAUDE.md](./CLAUDE.md).

## License

[MIT](./LICENSE)
