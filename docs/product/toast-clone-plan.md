# POS Product Plan — Toast Parity Clone

> **Status**: plan only, no implementation yet. Nothing in this document is committed to being built; it is the full target surface so we can sequence it honestly.

> **Source**: public documentation and reviews of Toast (pos.toasttab.com, doc.toasttab.com, support.toasttab.com, third-party reviews), synthesized 2026-04-24. Citations at the bottom.

> **Revision 2026-04-24b**: three specialist critic agents (restaurant-ops, platform/compliance/SRE, frontend/UX/perf/a11y) surfaced 87 gaps against this plan. This revision folds every one in, adds §4A / §6A / §8A / §9A deep-dive sections, splits §10 into 10.1–10.7, and locks in two strategic commits: **Finix API integration (sub-MoR / PayFac-as-a-Service)** for payments, and **Gusto/Check embedded payroll**. Deep topics that would bloat this plan (ESC/POS quirks, payroll jurisdictions, fiscalization matrix, threat model, incident response, bar ops, i18n) are relegated to seven follow-up docs reserved in the appendix.

---

## Table of contents

1.  [Executive summary](#1-executive-summary)
2.  [Scope & non-scope](#2-scope--non-scope)
3.  [Vertical profiles we must serve](#3-vertical-profiles-we-must-serve)
4.  [Feature inventory (every Toast surface)](#4-feature-inventory)
4A. [Feature deep-dives](#4a-feature-deep-dives)
5.  [Bounded contexts & domain map](#5-bounded-contexts--domain-map)
6.  [Surfaces & channels](#6-surfaces--channels)
6A. [Surface-specific UX & accessibility](#6a-surface-specific-ux--accessibility)
7.  [Data model — key aggregates](#7-data-model--key-aggregates)
8.  [Integrations](#8-integrations)
8A. [Partner decisions & build-vs-buy](#8a-partner-decisions--build-vs-buy)
9.  [Hardware catalog](#9-hardware-catalog)
9A. [Hardware protocols & resilience](#9a-hardware-protocols--resilience)
10. [Non-functional requirements](#10-non-functional-requirements)
    - 10.1 [Performance](#101-performance)
    - 10.2 [Reliability & data](#102-reliability--data)
    - 10.3 [Security](#103-security)
    - 10.4 [Compliance](#104-compliance)
    - 10.5 [Accessibility](#105-accessibility)
    - 10.6 [Observability](#106-observability)
    - 10.7 [Internationalization & auditability](#107-internationalization--auditability)
11. [Tech-stack recommendation](#11-tech-stack-recommendation)
12. [Phased roadmap](#12-phased-roadmap)
13. [Risks & open questions](#13-risks--open-questions)
14. [Sources](#14-sources)
15. [Appendix: follow-up documents](#15-appendix-follow-up-documents)

---

## 1. Executive summary

Toast is not a POS. It is an **operating system for restaurants**: POS + kitchen display + digital ordering + payments + payroll + inventory + marketing + financing + reporting + reservations, delivered as a tightly-integrated multi-product platform across fixed terminals, handhelds, kiosks, web, and a consumer mobile app, with a marketplace of third-party integrations layered on top.

A parity clone is a **multi-year, multi-team product**. The core POS is 10–15% of the surface. The rest is:

- Two consumer-facing surfaces (guest web / app, operator admin web)
- Four merchant-facing device surfaces (terminal, handheld, kiosk, KDS)
- A payments platform with EMV, tokenization, settlement, tipping, and dispute workflows — we run as a **sub-MoR via Finix's PayFac infrastructure** (see §8A.1)
- A payroll + HR product — **embedded via Gusto or Check**, not built in-house (see §8A.2)
- A lending product (Phase 11, bank-of-record partnership)
- An AP automation + inventory product (xtraCHEF-equivalent)
- A reservations + floor-plan product (Toast Tables-equivalent)
- A marketing automation + loyalty + gift-card product
- A delivery-network product (aggregator integration, not own fleet)
- A developer platform (REST + webhooks + OAuth) for the integration marketplace

This document inventories everything and sequences it. Expect MVP in 4–6 months at the earliest for a **single vertical** (coffee shop or QSR). Full Toast parity is multi-year.

---

## 2. Scope & non-scope

### In scope (target state)

- All merchant device surfaces: terminal, handheld, KDS, self-order kiosk, customer-facing display
- All guest surfaces: online ordering web, consumer app, QR Order & Pay, email/SMS receipts
- Operator admin web (menu, reporting, team, inventory, marketing, guests)
- Payments via Finix sub-MoR integration (tokenized, EMV chip + tap + magstripe, Apple/Google Pay, digital tabs — see §8A.1)
- Payroll via Gusto/Check embedded (see §8A.2); scheduling, tip-pooling, earned-wage access
- Inventory + recipe costing + AP automation
- Reservations + floor-plan + waitlist
- Marketing (email + SMS), loyalty, gift cards
- Reporting + analytics (location + enterprise rollup)
- Multi-location / franchise governance
- Offline mode on terminals and handhelds
- Partner API + webhook platform
- Lending (only after payments volume exists, Phase 11)
- **Pricing model transparency**: interchange-plus by default; flat-rate available on request. Merchants see their effective rate broken out.

### Explicit non-scope (out of the clone)

- **Direct acquirer relationships / full PayFac registration** — deferred. We integrate Finix's API and operate as a sub-MoR. Graduation revisited post-Phase-11 when volume justifies ~$75K registration + 9–12-month certification.
- **Proprietary payments processor** — Finix handles acquirer rails.
- **Payroll tax-filing logic** — Gusto/Check owns this. We surface compliance flags but never write tax-filing code ourselves.
- **Delivery driver fleet** — integrate DoorDash Drive / Uber Direct.
- **Hardware manufacturing** — certify on commodity (Elo, Star, Epson, Honeywell, Zebra, iPad, Finix-certified readers).
- **Accounting general-ledger** — push to QuickBooks / Xero / Sage / NetSuite.
- **Benefits broker / 401k custodian** — partner via API.

---

## 3. Vertical profiles we must serve

Each vertical has a distinct optimal workflow. We serve them via **configurable flows**, not separate products.

| Vertical | Defining workflow features |
|---|---|
| **Coffee shop / café** | Fast-tap grid, quick-serve ticket, loyalty tap-in, tip-screen |
| **Quick-service (QSR)** | Combo pricing, kiosk, drive-thru routing to KDS, expeditor, online orders prominent |
| **Casual dining** | Course fire, split checks, table management, open tabs |
| **Fine dining** | Coursing, seat-based ordering, sommelier notes, wine pairings, host stand + reservations |
| **Bar & brewery** | Digital tabs, pre-auth, happy hour, age verification (ID scan), fast re-order |
| **Pizza** | Modifier-heavy half-and-half pricing, delivery zones, driver dispatch |
| **Catering** | Event calendar, deposits, contracts, invoicing, BEO printing |
| **Hotel F&B** | Room charge, folio push, cover-charge rules |
| **Food truck** | Offline-first, low-bandwidth sync, single-terminal |
| **Ghost kitchen** | Multi-brand menu on one terminal, aggregator routing |

---

## 4. Feature inventory

Every feature grouped by surface area. "★" = table-stakes MVP. "E" = enterprise tier. Everything else is standard. For the ops-level depth behind these bullets (split-check allocation, comp/void reason codes, tabs, drive-thru stacking, etc.), see **§4A**.

### 4.1 Point of sale (terminal + handheld)

- ★ Order entry: grid menu, search, barcode scan, recent items
- ★ Quantity adjust, modifiers, required modifiers, sub-modifiers
- ★ Line discount, order discount, reason code *(see §4A.3)*
- ★ Split check: by item, by seat, evenly, by custom $ *(see §4A.1)*
- ★ Tender types: cash, credit, gift card, store credit, split tender
- ★ Cash drawer: open, pay-in, pay-out, no-sale, drops *(see §4A.4)*
- ★ Tipping: pre-set %, custom, no-tip, post-tender adjust
- ★ Receipt: print, email, SMS, none; reprint last receipt
- ★ Void vs refund (distinct); partial refund; refund to original tender *(see §4A.2, §4A.3)*
- ★ Open tabs (bar); hold order; transfer table/tab *(see §4A.6, §4A.2)*
- ★ Manager PIN override (price override, comp, void, drawer) *(see §4A.3)*
- Guest count, seat assignment
- Course firing (fine dining) *(see §4A.8)*
- Coursing + fire-by-seat
- Send/hold/fire kitchen routing
- Split by seat with shared items *(see §4A.1)*
- Item-level notes (allergy, cook temp) *(see §4A.8)*
- Comps / promos / employee meal
- Price override with reason
- Tax exemption with certificate capture
- Loyalty lookup (phone, email, card)
- Gift card lookup/balance
- Age verification (ID scan) for bar *(see §4A.9)*
- Age-restricted item flagging
- Quick-tab naming (bar)
- Pre-authorization hold on tabs *(see §4A.6)*
- Transfer check to another server / table
- Merge checks
- Re-open closed check (manager) *(see §4A.2)*
- Tip-share entry at clock-out
- Clock in/out from terminal
- End-of-shift cash drop + reconciliation *(see §4A.4)*
- Receipt-printer integration (cashier + remote/kitchen)
- Customer-facing display (CFD) mirror
- Tap-to-pay (Apple Pay, Google Pay)
- Digital receipts with follow-up ask (loyalty sign-up, review)
- Order hand-off alert (food ready)
- Barcode / QR scanner as global HID *(see §6A.1)*
- Offline mode: queued sales, reconciliation, skew handling *(see §10.2)*
- Partial offline: cash-only when disconnected
- Ticket printing station routing
- Tableside ordering (handheld) *(see §6A.2)*
- Tableside payment (handheld)
- EMV chip insert + tap + magstripe fallback
- Signature on screen (for amounts > floor) *(see §4A.14)*
- Manager dashboard widget on terminal
- **E** Multi-terminal session consistency (same cart, different device)
- **E** Role-based action visibility per vertical

### 4.2 Kitchen display system (KDS)

- ★ Ticket rail: new, in-prep, ready, done
- ★ Grid view with pagination (high-volume) *(see §6A.3 for perf budget)*
- ★ Bump ticket / recall *(see §4A.8)*
- ★ Station routing (grill, sauté, fry, expo, bar, coffee)
- ★ Item-level bump (for expediter station) *(see §4A.8)*
- Ticket age color coding
- Audio + visual alerts: new, ready, changed, voided
- "Fire on next" preview tickets
- Course-based fire, auto-fire on prior-course complete *(see §4A.8)*
- All-day counts ("we have 18 burgers in flight")
- Recipe/build card per item
- Modifier highlighting
- Special-instruction highlighting, allergy-red mandatory *(see §4A.8)*
- Throwout/86'd items pushed to POS automatically
- Prep time tracking (target vs actual), per-item timer + grill-timer API *(see §4A.8)*
- Multi-language kitchen labels
- KDS-to-KDS routing (grill → expo)
- Customer name & pickup ETA display
- Dine-in vs togo vs delivery tag
- Print fallback when KDS offline
- **E** Load-based auto-throttle on kiosk/online orders when kitchen backed up *(see §4A.11)*

### 4.3 Self-order kiosk

- ★ Menu browse, categories, item detail with modifiers
- ★ Dine-in vs takeout selection
- ★ Payment (card + optional cash redirect to cashier)
- ★ Receipt: email / SMS / none
- Promo code entry
- Loyalty enrollment + redemption
- Order-ready paging (buzzer, SMS, display board)
- Accessibility: ADA Title III compliant *(see §6A.4)*
- Multi-language
- Upsell prompts (Popular Additions)
- Combo builder with substitution
- Age gate for alcohol *(see §6A.4)*
- Attract loop / idle screen
- Tip prompt
- Cash drawer integration for cashier escalation
- Kiosk remote kill-switch from admin
- **E** Computer-vision menu navigation for accessibility

### 4.4 Online ordering & consumer apps

- ★ Web storefront per location with branded theme *(see §6A.7)*
- ★ Menu with real-time availability & hours
- ★ Guest checkout + registered account
- ★ Schedule-ahead ordering
- ★ Tip, promo code, loyalty redemption
- ★ Order status page (preparing / ready / on the way)
- Delivery quoting (radius, fee, ETA) — load-aware *(see §4A.11)*
- First-party delivery via partner (DoorDash Drive / Uber Direct)
- Curbside hand-off flow with "I'm here" ping + parked-spot field
- Subscription / pre-paid packages
- Catering lead form + BEO link *(see §4A.10)*
- Reorder from history
- Group ordering (one cart, many payers)
- Consumer mobile app: browse nearby, order, saved cards, loyalty *(see §6A.8)*
- Native wallets: Apple Pay, Google Pay, PayPal
- Accessibility (WCAG 2.1 AA)
- SEO: schema.org Menu, OpeningHours, sitemap, geo-SEO *(see §6A.7)*
- **E** Multi-brand storefront (one merchant, many concepts)

### 4.5 Mobile Order & Pay (QR at table)

- ★ Table QR → menu, order, pay from phone
- ★ Join tab: existing check scan-and-add
- ★ Pay your share vs whole check
- ★ Tip on phone
- Split by item with visual picker *(see §4A.1)*
- Loyalty / gift-card redemption
- Receipt emailed on close
- Dine-in guest-count accuracy via QR joins
- Works offline on server side via queued delivery
- Restricted items (alcohol) flagged for server confirmation

### 4.6 Third-party delivery aggregation

- Marketplace integrations: DoorDash, Uber Eats, Grubhub *(see §4A.11)*
- Menu push + sync (single source of truth in our system)
- Item availability sync (86 item propagates everywhere, with pending-order re-quote or refund) *(see §4A.11)*
- Order ingest → KDS
- Auto-print / auto-confirm rules
- Quote delivery time based on kitchen load; suppression under overload
- Auto-pause on 86 or shutdown
- Commission / fee reconciliation report; refund routing policy *(see §4A.11)*
- Driver handoff flow
- Multi-brand ghost-kitchen: per-brand routing & KDS color coding *(see §4A.11)*

### 4.7 Menu management

- ★ Menus → Groups → Items → Modifier groups → Modifiers (recursive)
- ★ Item: name, price, tax rate, category, tags, image, description, SKU, barcode
- ★ Modifier groups with min/max picks
- ★ Required modifiers
- ★ Scheduled menus (breakfast / lunch / happy hour) *(see §4A.9)*
- Substitution pricing (removed default credited to upgrade)
- Sequence / size pricing (small/med/large with override)
- Pick-list types: Normal, Substitution, Upsell
- "No charge" modifier flag
- Combo discounts (combo item sets priced as a bundle)
- Prix fixe menus
- Half-and-half / split pricing (pizza)
- Menu-item availability (by location, channel, time)
- 86-ing with propagation to all channels instantly *(see §4A.11)*
- Print/kitchen name separate from guest-facing name
- Inventory-linked auto-86
- Image + thumbnail + alt text *(see §6A.9)*
- Allergen tags — required for hot-allergen items (see §4A.8)
- Nutritional info
- Kitchen station assignment; modifier-level route override *(see §4A.14)*
- Recipe link (to inventory module)
- Tax category + alcohol flag + age-restriction flag
- Channel visibility flags (in-store, kiosk, online, delivery, catering)
- **E** Menu versioning + scheduled publish
- **E** A/B menu trials per store

### 4.8 Pricing & discounts

- Fixed / percentage / BOGO / combo / cash-discount / surcharge *(see §6A.9 for promo-code edge cases)*
- Promo codes (single-use, first-time-only, expiry, usage caps)
- Auto-apply based on cart conditions
- Loyalty points as tender (eligibility rules per tender type) *(see §4A.14)*
- Gift card tender (digital + physical)
- Tax-inclusive vs tax-exclusive per price
- Tax rules data-driven, per jurisdiction
- Line-level vs invoice-level rounding per rules
- Tip guidelines (pre-tax or post-tax configurable)
- Service-charge auto-gratuity (large party); catering auto-service-charge *(see §4A.10)*
- Cash-discount program (4% off cash)
- Card-surcharge program (opposite direction)
- Happy-hour pricing via scheduled menu, order-time price lock *(see §4A.9)*
- Employee meal / comp rules

### 4.9 Payments

> **Payment settlement runs through Finix's API (sub-MoR model). See §8A.1 for the full integration spec.**

- Finix API adapter for authorize / capture / void / refund / tip-adjust
- EMV chip, contactless tap, magstripe fallback, manual entry (MOTO where permitted)
- PIN entry on PIN pad (on Finix-certified readers)
- Apple Pay / Google Pay / PayPal
- Tokenized card-on-file via Finix token vault; network tokens (VTS/MDES) *(see §10.4)*
- Account-updater (VAU/AMS) for expired cards
- Batch close / settlement via Finix
- Tip adjustment post-settlement (within batch window)
- Refunds (full, partial, void)
- Chargeback / dispute workflow via Finix API *(see §10.4)*
- 3DS2 for CNP (online) + 3RI for recurring *(see §10.4)*
- Digital tabs with pre-auth hold *(see §4A.6)*
- Split tender (cash + card + gift)
- Currency handling (per-merchant base currency, rare multi-currency)
- Offline store-and-forward (where acquirer/Finix approves, with floor limit)
- PCI DSS v4.0 SAQ A-EP / P2PE target (inherited from Finix validated posture)
- Hash-chained payment event log *(see §7)*

### 4.10 Payroll

> **Payroll runs on Gusto or Check Embedded Payroll API (committed). See §8A.2. Our system feeds hours + tips; partner runs all tax-filing logic.**

- Hours sync from time clock → partner API
- Overtime, breaks, double-time, holiday pay rules flagged to partner
- Role-based pay rates; multi-role employees
- Tip pooling: auto-calc, rules (hours, points, roles), distribution, reports (our domain, not partner's)
- Tip share vs tip pool distinction
- Direct deposit, paper check, Pay Card (via partner)
- **Pay Card equivalent**: earned-wage access via partner's PayCard product
- 1099 / W-2 generation (partner files)
- I-9, W-4 capture at onboarding (partner's onboarding UX or ours with handoff)
- Tax filings — **partner-owned, full stop**
- New-hire reporting, quarterly/annual filings, garnishments — partner
- Benefits deductions (medical, 401k) — via partner or direct broker
- PTO accrual + balances + requests (our domain)
- Retro pay, bonus, commission (our domain → partner)
- Expense reimbursement

### 4.11 Team management

- Employees: profile, role(s), pay rate(s), permissions
- Roles: cashier, server, bartender, host, expo, kitchen, manager, HQ admin, support — RBAC
- Onboarding flow (digital, docs capture, e-sign)
- Clock in/out (with photo option to prevent buddy-punching)
- Break enforcement with legal compliance (partner handles state rules) *(see §10.4)*
- Missed punch correction with approval
- Scheduling: builder, templates, auto-fill, publish
- Shift swap / pickup / release flow
- Availability + time-off requests
- Labor-cost forecast vs actual
- Communication: announcement board, shift notes
- Employee mobile app equivalent to MyToast
- Performance metrics (sales per labor hour, void rate)
- **E** Forecast-based scheduling (sales → labor demand)

### 4.12 Inventory & recipe costing (xtraCHEF-equivalent)

- Inventory items with unit conversions (case → each → oz)
- Vendors & supplier catalog
- Purchase orders
- Receiving (invoice capture via photo/OCR)
- Par levels
- Physical count workflow (handheld-friendly)
- Recipe (BOM) linking menu item → ingredients
- Recipe costing → plate cost
- Theoretical vs actual usage (variance)
- Menu engineering (stars/plowhorses/puzzles/dogs)
- Multi-location transfers
- Vendor price-change alerts
- Cost-of-goods reports
- Auto-86 from stockout *(see §4A.11)*
- Expiration tracking
- Shrink / waste logging
- Draft-beer line/keg tracking (see `docs/product/bar-ops.md`)
- **E** AP automation: invoice photo → coded GL entry → sync to accounting

### 4.13 Reservations & floor plan

- Reservation booking (internal + external widget)
- Waitlist with SMS notify
- Floor plan editor: tables, bar seats, patio, sections
- Server sections & rotation
- Cover counts & turn times
- Table status (seated, ordered, appetizer, entrée, paying, paid, bussing)
- Walk-in vs reservation
- Server-pacing view with historical prediction *(see §4A.13)*
- Quote-time predictions
- Guest notes (birthday, VIP, allergy) — surface on seat *(see §4A.13)*
- Reservation modifications & cancellations
- Deposits for large parties
- No-show tracking
- Integration to POS: table → check
- **E** Demand-based table pricing (experimental)

### 4.14 Reporting & analytics

- Dashboards: today, yesterday, week, month, custom
- Sales: gross, net, by channel, by day-part, by category, by item
- Labor: hours, cost, %, by role
- Cost of goods: by category, by item, vs target
- Guest: covers, spend per head, average ticket, tip %
- Menu engineering
- Discount & comp usage; comp-reason anomaly report *(see §4A.3)*
- Void & refund report with reason codes; void-rate-anomaly alert
- Tender mix
- Delivery-provider reconciliation
- Gift-card float; revenue-recognition report *(see §4A.12)*
- Loyalty program KPIs; loyalty rev-rec *(see §4A.12)*
- Inventory variance
- Custom report builder
- Scheduled exports (CSV, PDF) — streamed, size-capped, PII-gated *(see §6A.6)*
- Push to BI (Looker/Metabase) via data share
- Multi-location rollup with drilldown
- **E** Anomaly detection (spike in voids, unusual discount)
- **E** Executive dashboard with benchmarks

### 4.15 Marketing & CRM

- Guest database: unified identity across web, app, in-store, loyalty, gift, delivery *(see §10.4)*
- PII and consent handling (GDPR/CCPA right-to-erasure) *(see §10.4)*
- Segments by behavior (frequency, spend, recency, last-visit)
- Email campaign builder + templates
- SMS campaigns (with TCPA compliance)
- Automated triggers: welcome, birthday, winback, post-visit review ask
- Campaign performance (open, click, attributed revenue)
- Unsubscribe, consent ledger (append-only, auditable)
- Review-funnel: prompt happy guests to Google/Yelp, route unhappy to private feedback
- Guest surveys tied to receipt
- Cohort retention analysis
- **E** Predictive churn & next-visit models

### 4.16 Loyalty

- Points program (points per $, bonus items, visit-based)
- Multi-channel earn (POS, kiosk, online, app, phone number)
- Rewards: % off, $ off, free item, unlock upgrade
- Tier program (silver, gold, platinum)
- Enrollment: phone, email, card-link
- Dual-function cards (loyalty + gift)
- Rewards redemption in cart at any channel; tender-eligibility rules *(see §4A.14)*
- Points expiration policy
- Refer-a-friend
- Birthday reward
- Revenue recognition: deferred liability on earn, recognized on redemption *(see §4A.12)*
- **E** Personalized offers based on segment

### 4.17 Gift cards

- Digital + physical, branded
- Variable amounts
- Activate / redeem / reload
- Balance lookup
- Transfer between cards
- Corporate bulk order
- eGift: send via email with scheduled delivery
- Dual-function with loyalty
- Fraud: velocity limits, CVV on redemption
- State-specific unused-balance regulations (escheat)
- Revenue recognition on redemption, not on sale

### 4.18 Catering & events

- Catering menu (separate from dine-in)
- Event calendar
- Lead capture form + tasting appointment scheduling *(see §4A.10)*
- Quote → contract → deposit → final → payment
- Multi-stage BEO approval (event coordinator → chef → director) *(see §4A.10)*
- BEO (Banquet Event Order) PDF
- Staffing and cost estimate
- Multi-stop delivery routing with per-stop confirmation
- Customer billing + net-terms invoicing
- Calendar integration (Google, Outlook)
- Auto service-charge gratuity (18–22% configurable per event size)
- **E** Event pipeline CRM

### 4.19 Invoicing (non-catering B2B)

- Standing accounts (office, hotel, corporate)
- Net-30/60 terms
- PO number per order
- Monthly statement
- Accepted payment methods: ACH, card, check
- Dunning / past-due reminders
- Tax exemption certificate on file
- Export to accounting

### 4.20 Lending (Toast Capital equivalent)

- Bank-of-record partner (e.g., Cross River Bank) holds the receivable — true-lender posture
- Offer eligibility based on ≥6 months of payments volume
- Loan sizing from $1K to $300K
- Single fixed cost, no compounding
- Repayment as % of daily card sales (automatic hold from Finix settlement)
- 90 / 180 / 270 / 360 day targets
- No personal guarantee
- Offer placement in admin UI
- Status tracking
- 1099-INT generation where applicable
- Reg B/ECOA adverse-action notices; Reg Z if presented as loan
- State lending-license audit per state; UCC-1 filings
- **CFPB Section 1071 reporting** (Tier 1 effective Jul 2026) — loan-app form captures NAICS, applicant revenue, purpose, credit decision, APR; pipeline to CFPB by Q2 2027 *(see §10.4)*
- OFAC screening

### 4.21 Multi-location / enterprise

- Location hierarchy: Brand → Region → Location → Terminal
- Central menu with per-location overrides (availability, price, tax)
- Central employees with per-location scheduling & permissions
- Cross-location reporting rollup
- Central settings (tax, payments, hardware profiles) with overrides
- Franchise template clone-new-location — explicit data-scope matrix (menu yes, employees no, tax rules conditional, hardware no); conflict resolution; audit trail of cloning
- Per-location branding (receipt header, online storefront theme)
- Permissions matrix (role × location × feature)
- SSO / SAML for HQ users
- Audit log per-location + enterprise
- Data residency per region (US/EU separation) *(see §10.4)*

### 4.22 Admin / operator web app

- Dashboard home
- Menus, inventory, team, schedule, reports, marketing, guests, loyalty
- Settings: hardware, payments, integrations, users/roles, taxes, printers, devices
- Terminal management: device pairing, remote reboot, config push
- Release/deploy of menu changes
- Audit log viewer *(see §6A.6)*
- Notifications center
- Help center + in-app contextual help
- At-scale patterns: virtualized tables, bulk edit, compare-across-locations, command palette *(see §6A.6)*

### 4.23 Platform & developer

- REST API: OAuth2 client credentials
- Webhook events: order.*, payment.*, inventory.*, guest.*, employee.*
- Rate limits, idempotency keys, cursor pagination
- API versioning strategy + sunset policy + deprecation changelog
- Webhook signing + replay protection + retry policy
- Sandbox environment (parity with prod)
- Partner portal with app submission
- SDK: JS/TS, Python, Go
- Data share / warehouse sync (daily / hourly)
- Public catalog of published integrations
- App permissions & scopes
- Contract testing (pact) for partner connectors

### 4.24 Security, compliance, audit

> Consolidated in §10.3 (Security), §10.4 (Compliance), §10.5 (Accessibility). Cross-reference index:

- PCI DSS v4.0 SAQ A-EP / P2PE (inherited from Finix) — §10.4
- EMV Level 1–3 via Finix's certified readers — §9A.2
- P2PE tokenization via Finix — §10.4
- 3DS2, network tokens, account updater — §10.4
- GDPR + CCPA, DSAR playbook — §10.4
- SOC 2 Type II — §10.3
- Fiscalization adapters — §10.4, §8A.3, `fiscalization-matrix.md`
- Immutable hash-chained audit log — §7 + §10.2
- Manager-override PIN capture, destructive-action matrix — §10.3
- Per-device certificate pinning — §10.3
- Session security + force-logout — §10.3
- Secret scanning, dependency review, CodeQL, Semgrep — §10.3
- Threat model — §10.3, `threat-model.md`
- Incident response — §10.2, `incident-response.md`

---

## 4A. Feature deep-dives

Ops-level detail for the subsections of §4 that warrant more than a bullet. Each subsection reads standalone and is 8–20 lines.

### 4A.1 Split-check & shared-item allocation

Four split modes (item / seat / evenly / custom-$) plus a **shared-item** path that does not force splitting: a line that applies to ≥2 seats is held as a single line with per-seat weight (e.g., wine bottle assigned 50/50 to seats 1 and 2). On split-and-pay the system distributes the dollar-weighted amount to each seat's check without creating phantom lines. Drag-to-allocate UI lets the server re-weight in $ (not %) to resolve uneven portions ("2 seats split this $75 platter, seat A owes $50 of it"). Rounding defers to the invoice-level rule per jurisdiction (§10.4). Comp of a shared item routes to one payer only with reason + manager PIN.

### 4A.2 Check lifecycle

Explicit states: `open → tendering → authorizing → authorized → capturing → captured → posted → settled`, plus terminal `voided` and `refunded`. Restaurant-specific parallel states run on dine-in checks: `seated → ordering → fired → served → paying`. **Check reopen** after close requires manager PIN + reason code + creates a new audit event chained to the original (`reopen_of: <receiptNumber>`). **Check transfer** between servers/tables carries audit (`transferred_from: serverId, reason, at`); tip attribution follows the receiving server unless pre-split. **Merge** creates a `parent_check_id` link on the absorbed check and closes it with a merge-event. **Void vs refund**: void is pre-settlement same-business-day cancellation, no money moved; refund is post-settlement reversal with its own receipt number and audit entry.

### 4A.3 Comp & void reason codes + thresholds

Every comp and void requires a reason code drawn from a per-brand code set (default: spillage, guest complaint, kitchen error, employee meal, manager promo, training). Threshold escalation: comps ≤ $20 any server; $20–$50 manager PIN; $50–$200 manager PIN + written note; > $200 corporate approval flag (blocks close until resolved). All thresholds configurable per location. Void anomaly report: flags servers whose void rate > 10% per shift, or whose comp $ exceeds 3σ over trailing 30-day median. Dashboards surface these in §10.6. Reason-code taxonomy versioned — changes are additive, never rename, to preserve reporting history.

### 4A.4 Cash-handling

**Float transfer on shift relief**: outgoing cashier counts down; incoming cashier counts up; system records `{ outgoing, incoming, declared_amount, variance, manager_verified }` as a paired event. **Drawer over/short** at close: breakdown by tender type (cash vs checks vs gift cards), variance tolerance configurable (default ±$5 auto-accept, $5–$25 manager review, >$25 incident). **Recount** allowed once; second count stands. Attribution: variance logged against the cashier who closed; pooled-variance policies per merchant (deduct vs absorb). All drawer events (open, pay-in, pay-out, drop, no-sale) are first-class audit records with reason and manager PIN where policy requires. Cash-drop workflow: drop requires two-person sign-off for amounts > threshold.

### 4A.5 Business-day cutoff

Configurable close-out hour per timezone (default 04:00 local). All reports, Z-reports, and reconciliation roll up to the business-day boundary, not calendar midnight. Sales at 01:30 at a 24-hour bar count to "yesterday" until 04:00. Per-location setting. Fiscal systems that require per-calendar-day reporting (some EU regimes) override with a daily-plus-rollup dual accounting — the fiscal adapter owns its boundary; the operator dashboard uses the business-day cutoff.

### 4A.6 Digital tabs

Pre-auth cap configurable per tender type (default $300 card, $100 debit); tab cannot exceed cap without re-auth. Idle-close timeout default 240 minutes — tab auto-settles to card-on-file and notifies server. Auto-gratuity configurable per party-size threshold (e.g., 18% at ≥6 guests). Transfer tab between bartenders: bartender A initiates, B confirms via PIN. Tab-to-card-on-swipe flow: swipe pre-authorizes a hold, stores a `tab_id` keyed to card token, subsequent rounds add to tab with no additional reader tap.

### 4A.7 Drive-thru

Vehicle-ID capture (operator-typed or license-plate OCR) on order entry; order slot tracked in queue (lane-1-car-3). KDS surfaces slot per order; expo station pages the specific slot when ready ("car 3"). Car-stacking display shows the whole queue to ops. Double-lane operations supported (order-ahead lane vs present-lane) with cross-lane merge rules. ETA feedback to guest optional via confirmation-display screen.

### 4A.8 KDS operations

**Per-item prep timer**: target prep time on menu item; KDS shows countdown; audio alert at target miss + 30s. Grill-timer hardware integration via adapter API (write `{ item, targetSeconds }`, read `{ remainingSeconds }`). **Allergy highlighting**: any line with an allergy flag renders with red border + icon; required "allergy noted" confirmation before bump. **Expediter item-level bump**: expo screen bumps individual items on a ticket (partial-ready); recall with one-tap undo reverses the last bump within 30s. **Course auto-fire**: menu item configures `fire_after: <priorCourseCondition>`; when last item of prior course is bumped (or when expo sends a manual "fire course"), the next course's tickets release. **Load-based throttle**: KDS aggregate wait time exceeds threshold → online-ordering quote expands + kiosk optionally disabled until queue drains.

### 4A.9 Bar operations

**Happy-hour order-time price lock**: price locked to order-created timestamp, not tender timestamp (prevents 6:59pm-order-7:01pm-tender drift). **Draft-beer line management**: each tap maps to a keg + line; pours tracked against keg volume; keg-change workflow (weight-in, weight-out, loss). Pouring-cost tracking via recipe system. Detail in `docs/product/bar-ops.md`. **Sommelier pairings**: wine items carry pairing-suggestion references to other menu items; server view shows "suggested with [beef dish]" when beef is ordered. **Age verification via ID scan**: ID scanner adapter returns `{ dob, expires, jurisdiction, verified }`; alcohol items blocked until a successful verify.

### 4A.10 Catering operations

**Auto service-charge gratuity**: 18% default, configurable per event size brackets (e.g., 15% @ 10–30 guests, 18% @ 31–99, 22% @ 100+). Applied at quote-time; visible on BEO and final invoice. **Multi-stop delivery routing**: BEO lists N delivery addresses; dispatch builds a route; each stop has a `delivered_at` + photo-of-proof field. **Tasting appointment**: separate booking flow with chef availability, dietary notes, sample-menu builder. **Multi-stage BEO approval**: states `draft → coordinator_approved → chef_approved → director_approved → contract_sent → signed → deposit_collected → final → delivered → closed`. Each transition logged; director approval required for > $10K events (configurable).

### 4A.11 Aggregator operations

**Menu sync**: our menu is the single source of truth; item create/update/delete/86 fires a webhook to DoorDash, Uber Eats, Grubhub. Conflict detection on sync errors surfaces in admin. **OOS → auto-86 → re-quote**: when kitchen 86s, all aggregator menus update within 30s; pending aggregator orders with the OOS item trigger a re-quote (guest sees "item unavailable, choose replacement or refund") or auto-refund with notification. **Refund routing policy**: per-merchant matrix of `{ reason, who_pays }` — full-order refund splits commission between us and aggregator per contract; item-level refund typically absorbs fee. **Quote-time suppression**: KDS load > threshold → our API tells aggregators "quote +N min" (capped). Some aggregators don't accept dynamic quotes — fallback: auto-pause store acceptance. **Multi-brand ghost-kitchen routing**: order arrives tagged by brand; KDS filters by brand; station routing uses brand-context (brand-A burger → grill-1; brand-B burger → grill-2). KDS tiles color-code by brand.

### 4A.12 Revenue recognition

**Loyalty**: points earned create a deferred-revenue liability (unit: redemption-fair-value). Revenue recognized only on redemption. Breakage (expiration) reverses the liability and recognizes revenue per GAAP breakage rules. **Gift cards**: sold gift cards are deferred revenue; recognition on redemption. State-specific escheat rules handled via `giftcard_state_policy` data. Reports expose float (outstanding liability) and breakage. **Tips**: not our revenue — flow through to employees via payroll partner; reported to IRS by partner.

### 4A.13 Server pacing & reservation dietary handoff

**Server-pacing view**: dashboard shows each server's table count, avg turn time (trailing 30 days, same day-part), cover count, and pacing score. Hosts use this to balance seating. **Historical turn-time prediction**: quote times for walk-ins estimated from server × section × day-part historical data. **Reservation dietary handoff**: notes from Resy/OpenTable/native reservations (VIP, birthday, allergy, dietary preference) sync to table on seat via `table_id` bind; server sees them on first order-entry screen. Notes are editable with audit trail.

### 4A.14 Tableside signature, loyalty-tender eligibility, modifier route override

**Tableside signature**: handheld captures signature as `{ image_bytes, hash, signed_at, device_id, txn_id }`; hash binds signature to transaction. Retrievable in dispute workflow. **Loyalty-tender eligibility**: per-tender rules (e.g., loyalty points ineligible when a gift-card tender is already applied; loyalty ineligible on cash-discount items). Rules live in pricing engine. **Modifier route override**: modifier can specify `station_route: <override>` (e.g., "no cook" → expo-only) or `skip_station: <station>` (e.g., gluten-free → bypass bun station). KDS routing respects the override.

---

## 5. Bounded contexts & domain map

Domain-driven breakdown. Each bounded context is a candidate service when we cross scaling thresholds; early on they coexist in a modular monolith.

```
┌───────────────────────────────────────────────────────────────────────┐
│                      Identity & Access                                │
│   tenants · brands · locations · users · roles · permissions · SSO    │
└───────────────────────────────────────────────────────────────────────┘
┌────────────┬────────────┬─────────────┬──────────────┬──────────────┐
│ Catalog    │ Pricing    │ Cart /Order │ Tender/Pay   │ Fiscal/Audit │
│ & Menu     │ & Promo    │ /Sale       │ /Settlement  │              │
└────────────┴────────────┴─────────────┴──────────────┴──────────────┘
┌────────────┬─────────────┬──────────────┬──────────────┬────────────┐
│ Kitchen    │ Inventory   │ Delivery &   │ Reservations │ Guests     │
│ (KDS/route)│ (incl.AP)   │ Channels     │ (Tables)     │ (CRM)      │
└────────────┴─────────────┴──────────────┴──────────────┴────────────┘
┌────────────┬─────────────┬──────────────┬──────────────┬────────────┐
│ Loyalty &  │ Gift cards  │ Marketing    │ Reporting &  │ Team / HR  │
│ Rewards    │             │ (email/SMS)  │ Analytics    │ / Payroll  │
└────────────┴─────────────┴──────────────┴──────────────┴────────────┘
┌────────────┬─────────────┬──────────────┬──────────────┬────────────┐
│ Catering   │ Invoicing   │ Capital      │ Partners /   │ Hardware   │
│ & Events   │ (B2B)       │ (Lending)    │ Developer    │ Registry   │
└────────────┴─────────────┴──────────────┴──────────────┴────────────┘
```

### Responsibility sketches

- **Identity & Access** — tenants, brand/location hierarchy, users, roles, permission matrix, SAML/SSO, device certificates.
- **Catalog & Menu** — menus, groups, items, modifiers, tags, schedules, versioning, 86 status, channel visibility. Publishes `MenuChanged` events.
- **Pricing & Promo** — pricing engine (inclusive/exclusive, modifiers, substitution, combo, prix fixe, loyalty-tender eligibility), promo codes, auto-apply rules, rounding rules, cash-discount/surcharge. Pure functions; no IO.
- **Cart / Order / Sale** — cart math, state machine (§7), idempotency, split check (incl. shared-item), seat, course, transfers, merges, reopens.
- **Tender / Pay / Settlement** — **Finix adapter** (§8A.1), EMV, tokenization, batch close, tip adjustment, refund, void, dispute reference.
- **Fiscal / Audit** — per-jurisdiction adapters (§8A.3), immutable hash-chained event log, receipt numbering (gap-free monotonic per terminal/fiscal year), correction/reversal semantics per region.
- **Kitchen** — KDS state, station routing, course fire, 86 propagation, prep-time tracking, item-level bump, load-throttle signal.
- **Inventory (+ AP)** — items, vendors, POs, receiving, recipes, variance, AP invoice OCR, draft-beer lines, auto-86.
- **Delivery & Channels** — 3P aggregator connectors, first-party delivery orchestration, multi-brand routing, quote & ETA, refund routing.
- **Reservations (Tables)** — floor plan, reservations, waitlist, server sections, server-pacing prediction.
- **Guests (CRM)** — unified guest identity + dedup, consent ledger, PII redaction/tombstone, attribution.
- **Loyalty & Rewards** — points, tiers, redemption, refer-a-friend, deferred-revenue accounting.
- **Gift cards** — issue, redeem, reload, dual-function, revenue recognition, state escheat.
- **Marketing** — segments, campaigns (email/SMS), triggers, attribution, consent enforcement.
- **Reporting & Analytics** — event → warehouse → reports, custom report builder, scheduled exports (streamed), BI share, anomaly detection.
- **Team / HR / Payroll** — employees, scheduling, time clock, tip pool (ours), payroll run (via Gusto/Check — §8A.2).
- **Catering & Events** — event pipeline, BEO, deposit/contract, multi-stop delivery.
- **Invoicing (B2B)** — standing accounts, PO/net-terms invoices.
- **Capital** — offer engine (data from Finix settlement), loan servicing via bank-of-record (§8A.4), repayment hook on settlement, CFPB 1071 pipeline.
- **Partners / Developer** — OAuth app registration, webhook fanout, API gateway, sandbox.
- **Hardware Registry** — device pairing, certificate issuance, config push, telemetry, remote command.

---

## 6. Surfaces & channels

| Surface | Platform | Notes | Deep-dive |
|---|---|---|---|
| **Terminal** | Web (PWA, kiosk-locked) on Android/iPad/Windows panel | Offline-capable. 14"–15" touch. | §6A.1 |
| **Handheld** | Native or PWA on Android/iOS (rugged) | BLE to Finix-certified card reader. | §6A.2 |
| **KDS** | Web (PWA) on Android/all-in-one displays | Keyboard & bump-bar support. | §6A.3 |
| **Self-order kiosk** | Web (PWA) on Elo / Android kiosk | Locked-down, attract loop, ADA. | §6A.4 |
| **Customer-facing display** | Web mirror of active terminal | 1-way. | §6A.5 |
| **Operator admin web** | Next.js RSC | Desktop-first, at-scale patterns. | §6A.6 |
| **Guest web (ordering)** | Next.js RSC, SEO | Per-location subdomain or path. | §6A.7 |
| **Consumer app** | React Native + Expo | iOS + Android. | §6A.8 |
| **Public API** | HTTP+JSON, OAuth2 | Partner developer platform. | §4.23 |

---

## 6A. Surface-specific UX & accessibility

### 6A.1 Terminal

**Fitts-law zoning**: destructive actions (void, refund, cancel) in far corners (hardest to hit accidentally); frequent actions (add-to-cart, tender) in thumb-zone (lower third of right side for right-handed default, mirrored setting for left). Minimum 48×48 CSS px tap target; actual hit region extended 4px beyond visual bounds. **Glove / wet-hand resilience**: 15mm capacitive padding minimum on primary actions; palm-rejection on grid menu (multi-touch within 80ms of another touch is suppressed). **Long-press vs short-press**: 500ms threshold (configurable); consistent across all surfaces. **Double-tap debounce**: 250ms on qty+/- and repeat-item. **Barcode handling**: HID scanner listener ignores events inside editable targets (`<input>, <textarea>, [contenteditable]`); inter-char <20ms marks scanner vs typing. Invalid barcode → inline search with the raw code; ambiguous barcode (matches >1 item) → disambiguation popover.

### 6A.2 Handheld

Portrait-lock by default. Bottom-nav only (top-nav buttons forbidden — server's hand grips the top). Primary actions in thumb-sweep zone (40–60% from bottom). Minimum 48×48 targets enforced regardless of density. Landscape fallback when docked in a stand (kitchen-view mode with larger type). Dynamic Island / notch safe-area respected (iOS). BLE card-reader pairing: handheld retains last paired reader across restart; reconnect backoff 1s/2s/5s/10s. Offline-first: draft orders persist to local storage; sync on reconnect with conflict UI.

### 6A.3 KDS

**40 in-flight tickets at 30fps**, 16ms p95 frame budget. Virtual scroll activated at > 24 tickets. Ticket re-render throttled to once per second for age updates (no per-frame repaint). Audio + visual alert dedup: debounce 500ms per event type per ticket. Bump-bar input debounce 100ms (hardware can bounce). **Event ordering** guaranteed: each channel carries a monotonic sequence; client applies in-order; out-of-order events buffered. **Replay on reconnect**: client sends `last_seq`; server replays from last+1 with dedup by `event_id` (client keeps 1000-event seen-set). **Backpressure**: client sends `ack` with buffered count; server pauses emission when client backlog > 50. **Presence**: per-ticket and per-table (who's looking / who has it open). **Cross-tab sync**: `BroadcastChannel` for same-device tabs; server for cross-device. **Dark mode** with high-contrast mode for prep-area ambient light.

### 6A.4 Kiosk

**ADA Title III baseline** (Domino's v. Robles precedent): keyboard-only operation, screen reader, high-contrast mode. **Orbit-style access mode**: earbud-jack + tactile navigation buttons; audio describes each item; 5-direction arrow controller for menu traversal. **Wheelchair low-reach mode**: kiosk UI reflows all primary actions to lower 40% of screen. **Cognitive time-extension**: default 5-min idle timeout → 20-min in accessibility mode. **Allergen filter**: multi-select checkboxes at menu entry; items containing allergen hidden (or marked + gated by confirmation). **Dietary filter**: vegan, vegetarian, gluten-free, kosher, halal. **Age-gate**: camera-scan ID → manual birthdate → cashier-escalation fallback (per-item policy). **Abandon-cart timer**: visual countdown + audio tick + haptic pulse. **Voice ordering**: optional path (speech-to-intent to menu selection). **Braille** on physical frame (top-level navigation). **Tap-to-pay a11y**: screen-reader label ("Double-tap to pay with Apple Pay"), haptic confirmation on wallet selection, biometric timeout 5s with fallback to manual PIN.

### 6A.5 CFD (customer-facing display)

Mirror of active terminal's cart. Contrast-optimized for viewing angle. No interactivity. Privacy: card-input frames blank the CFD.

### 6A.6 Admin web at scale

Targets 100k menu items, 10k employees, 1M guests, 1000 locations per tenant. **Virtualized tables** via tanstack/react-virtual. **Cursor pagination** — never offset. **Saved filters** persist per user per view. **Bulk edit** with dry-run preview (shows affected rows + before/after) + undo (5-min window). **Compare-across-locations**: item-by-location matrix with delta highlighting. **Audit-log viewer** with filter + search over 10M+ events (indexed on actor, resource, time). **Report export**: streaming (chunked to avoid OOM); file-size cap 100MB per export; background-job queue with progress UI; export retention 7 days on S3; export with PII requires elevated role + is audit-logged. **Command palette** (⌘K / Ctrl+K): all mutations + navigation accessible by keyword. **CSV import** with dry-run preview + row-level error report.

### 6A.7 Guest web (ordering)

**CWV on mobile 4G**: LCP < 2.5s, INP < 200ms, CLS < 0.1. Bundle budget ≤ 180KB gzipped initial. **Image strategy**: AVIF + WebP with JPEG fallback, responsive srcset (320/640/1024/1536w), `sizes` per breakpoint, `decoding="async"`, LCP-candidate `fetchpriority="high"`. **Font strategy**: WOFF2 subset preload, `font-display: swap`. **Geo-SEO**: Google Business Profile sync, schema.org `Restaurant` + `Menu` + `OpeningHours` + `AggregateRating` + `PostalAddress`, local pack readiness. **Delivery-radius SSR**: zip entry checked server-side before first paint (no client-side "unavailable" flash). **First-party analytics only**, budget ≤ 20KB; no GTM; server-side session replay via Vercel / Cloudflare analytics.

### 6A.8 Consumer mobile app

**Push** via FCM + APNs; PII-safe routing (notifications reference a guest token, not name/phone). **Deep linking**: universal links on iOS + app links on Android; branded short links via Branch or native. **Background location** for curbside: iOS CLLocationManager significant-change; Android foreground service with permission-revoked fallback. **BLE tap-in** at bar: beacon proximity → pre-filled cart. **Widgets**: iOS home-screen reorder widget, Android app-shortcuts for last 3 orders. **Apple Wallet + Google Wallet** passes for loyalty and gift cards. **Offline draft orders** persisted locally; sync on reconnect. **Biometric unlock** (Face ID / Touch ID / Android biometric) for saved-card use. **App Store compliance**: meal-pass subscriptions via IAP where required.

### 6A.9 Cross-surface concerns

**Internationalization UX**: RTL layout mirror for Arabic/Hebrew (logical-properties CSS + dir="rtl" + icon mirroring). CJK line-breaking (no break between Han). CLDR plural rules (library: formatjs). Multi-script in same menu (per-item script tag; appropriate font-face stack). Number + currency formatting per locale. Translation QA: no placeholder leakage (`{{itemName}}` check in CI); branded-term glossary. Detail in `docs/product/i18n.md`.

**Design system & tokens**: single source of truth (Figma tokens → code via Style Dictionary). Per-surface density tokens (compact-KDS vs touch-kiosk). Type scale, color, motion tokens. **Dark mode** per surface; reduced-motion support mandatory. Print-receipt token set for ESC/POS (no color, 58mm/80mm widths). Email-receipt HTML + plaintext templates with dark-mode media queries.

**Error / loading / empty / zero states**: canonical system with 4 states × 7 surfaces = 28 designs. Skeleton patterns for loading. Optimistic UI with rollback animation (150ms) on failure. Error taxonomy: toast for transient, inline for form, full-page for fatal. Retry affordances explicit. Offline-specific copy ("will sync when online"). Zero-state CTAs ("Create your first menu item"). Copy standards doc referenced from Figma tokens.

**UX telemetry**: rage clicks (≥5 taps in 1s), dead clicks (tap with no state change), error-toast counts, abandon rates, time-on-task, scroll depth. Collector is first-party (no GTM); PII redaction at collector; retention 30 days for rage/dead, 90 days for aggregates. Zero guest identifiers.

**Menu images**: format (AVIF → WebP → JPEG); responsive srcset; alt-text mandatory (accessibility + SEO); lazy-load below fold, eager LCP candidate; kiosk preloads above-fold; CDN cache; 72dpi web, separate 203dpi for print-receipt logos.

**Promo code redemption**: stacking rules (exclusive flag, last-one-wins default), quantity-based (BOGO requires 2 in cart — guidance shown when 1), expiry with client-side countdown, single-use tracked by guest identity, combination with loyalty (configurable). Errors: "Promo expired", "Promo requires 2+ items", "Promo not valid with gift card".

**Destructive-action matrix**: `{ action, pattern }` — void/refund → manager PIN + confirm; delete menu item → type-item-name confirm; comp drawer → manager PIN; session timeout → 3min warning banner + 30s countdown; force-logout → localStorage flush + toast + redirect-to-login with reason. Undo windows: 5min for admin CRUD; none for money mutations (compensating entry only).

---

## 7. Data model — key aggregates

Not an ERD; a list of aggregates and their most salient facts. Full schema lives in migrations.

- `Tenant` — top-level org.
- `Brand` → has many `Location`.
- `Location` → has many `Terminal`; has many `Employee`; has a `MenuProfile`.
- `Menu`, `MenuGroup`, `MenuItem`, `ModifierGroup`, `Modifier`, `MenuSchedule`, `MenuVersion`.
- `TaxRule`, `TaxJurisdiction`, `RoundingPolicy`.
- `Cart` (transient) → `Sale` (persisted, state machine).
- `Sale` → has many `Line`, `Tender`, `FiscalReceipt`, `AuditEvent`.
- `Line` → `Modifier[]`, `Discount[]`, `Tax[]`, `Seat`, `Course`, optional `shared_weight`.
- `Tender` → `TenderType`, `Amount`, `IdempotencyKey`, `FinixRef`, `Last4`, `Brand`, `AuthAmount`, `CaptureAmount`.
- `Shift` → `Terminal`, `Cashier`, `OpenAt`, `CloseAt`, `ZReport`.
- `DrawerEvent` — non-sale cash movement.
- `KdsTicket` → `Sale`, `Station`, `States[]`, `CourseIndex`.
- `InventoryItem`, `Recipe`, `PurchaseOrder`, `Receipt`, `Vendor`, `APInvoice`, `BeerLine`.
- `Reservation`, `Waitlist`, `Table`, `FloorPlan`, `ServerSection`.
- `Guest` (unified identity) → `GuestIdentity[]` (emails/phones/loyalty numbers/device IDs/external IDs).
- `ConsentLedger` → append-only `{ guestId, scope, granted, source, at }`.
- `LoyaltyAccount`, `LoyaltyTransaction`, `Reward`.
- `GiftCard`, `GiftCardTransaction`.
- `Campaign`, `Segment`, `Consent`.
- `Employee`, `Role`, `Permission`, `PayRate`, `Shift`, `TimePunch`, `TipPool`.
- `PayrollRun`, `PayStub`, `TaxFiling` (partner-owned refs), `PayCardAccount` (partner-owned refs).
- `Event` (CRM marketing event), `CateringLead`, `BEO`.
- `CustomerInvoice` (B2B).
- `LoanOffer`, `Loan`, `RepaymentSchedule`, `CfpbReport`.
- `Device`, `DeviceCertificate`, `DeviceCommand`, `Telemetry`.

### Invariants worth calling out

- `Sale` posted → immutable. Correction is a new compensating entry.
- `AuditEvent` is hash-chained; `hash(n) = H(hash(n-1) || event(n))`; daily Merkle root signed and exported.
- Receipt number gap-free monotonic per `(terminalId, fiscalYear)`.
- `Tender` carries idempotency key; retries never double-charge. **Partial approvals**: both `authAmount` and `captureAmount` are keyed; reconciliation uses both.
- Every `Line` carries `taxInclusive` explicitly.
- Money on every row: `amount bigint` + `currency char(3)` + `exponent smallint`.
- **`ConsentLedger` is append-only**. Revocation is a new row with `granted=false`. Effective state is the latest row for `(guestId, scope)`.
- **Inventory CRDT**: keyed by `(sku, locationId)`; per-terminal signed-delta counter streams; reconciled server-side to an aggregate. See §10.2.
- Every money mutation carries `{ userId, shiftId, terminalId, locationId }`.

---

## 8. Integrations

See §8A for locked-in partner decisions and build-vs-buy rationale.

### First-party

- **Payments: Finix API** (sub-MoR / PayFac-as-a-Service) — §8A.1
- **Payroll: Gusto or Check Embedded** — §8A.2
- Email: SendGrid / Postmark / SES
- SMS: Twilio / MessageBird (TCPA-compliant flows)
- Push: FCM / APNs
- OCR (AP invoice): textract / veryfi / manual fallback
- Address: Google Maps / Mapbox
- Identity: (optional) Clerk / Auth0 for SSO; otherwise home-grown SAML — §8A.6
- Search: Typesense / Meilisearch for menu + guest search

### Accounting

- QuickBooks Online, QuickBooks Desktop (via Shogo-style middleware)
- Xero
- Sage Intacct, Sage Business Cloud
- Oracle NetSuite

### 3P delivery

- DoorDash (marketplace + Drive)
- Uber Eats (marketplace + Direct)
- Grubhub
- Regional: ezCater (catering), Caviar, Postmates-equivalents

### Scheduling / HR

- Sling, 7shifts, HotSchedules (partner option) — §8A.5
- Gusto/Check handle payroll (§8A.2)

### Reservations / waitlist

- OpenTable (inbound reservations)
- Resy
- Google Reserve
- Yelp Waitlist

### Marketing

- Google Business Profile
- Mailchimp / Klaviyo (alt to native)
- Meta Pixel / TikTok Pixel

### Fiscal

- Per-jurisdiction certified signature adapters — §8A.3 and `fiscalization-matrix.md`

### Partner marketplace / developer

- OAuth2 app store for 3P
- Webhook delivery with signed payloads + replay protection

---

## 8A. Partner decisions & build-vs-buy

### 8A.1 Payments — Finix API integration, sub-MoR model (COMMITTED)

**Finix is the PayFac of record; we are a sub-MoR platform** that integrates Finix's REST API.

- **Onboarding**: Finix `Identity` → `Merchant` → `PaymentInstrument` flow. We capture KYB (business tax ID, beneficial owners, EIN, MCC) and submit via Finix API; Finix underwrites. We render the UX; Finix holds the legal relationship with networks and acquirer.
- **Processing**: authorize, capture, void, refund, partial-capture, tip-adjust — all via Finix Transfers / Authorizations API.
- **Card-present**: Finix-certified readers (BBPOS WisePad 3, Dejavoo QD4, Ingenico Lane/3000 family) paired via Finix's device management API. EMV L3 + P2PE-validated posture inherited from Finix.
- **Disputes/chargebacks**: `Dispute` webhook + evidence upload via Finix API. Our reporting layer (§4.14) aggregates outcomes.
- **Settlement & funding**: Finix `Settlement` + `Transfer` to sub-merchant disbursement accounts. We see the funding flow via webhook; reconciliation report per sub-merchant.
- **Tokens / card-on-file**: Finix token vault; network tokens (VTS/MDES) routed through Finix. Account-updater (VAU/AMS) for card-on-file expiry.
- **Reason for sub-MoR (not full PayFac registration)**: avoids ~$75K network registration + 9–12-month certification; accelerates Phase 1 GA by ~9 months. Graduation to full PayFac registration revisited post-Phase-11 once payments volume justifies direct economics.
- **Adapter abstraction**: all Finix calls go through a `PaymentsPlatformAdapter` interface so later migration (to another PayFac infra or to full-PayFac registration) is a contained refactor.
- **Open sub-question**: final card-reader SKU (see §13).

### 8A.2 Payroll — Gusto or Check Embedded Payroll API (COMMITTED)

**Do NOT build payroll in-house.** Use Gusto Embedded Payroll API (or Check — pick during Phase 5 discovery).

- **Rationale**: state-tax filing correctness is a company-ending risk class. Federal + 50 states + thousands of local jurisdictions + new-hire reporting + garnishments + state predictive-scheduling + tip-credit 80/20 FLSA + state paid-sick-leave — each bug is a potential fine or audit. Embedded partners hold the filing liability.
- **What's ours**: hours source (time clock), tip pool (auto-calc, rules), schedule, employee profile UX, role permissions, PTO accrual balances, paycheck preview display.
- **What's theirs**: payroll run, tax calculation, direct deposit rails, 1099/W-2 filing, tax forms, garnishment orders, new-hire reporting, Pay Card product (earned-wage access), state compliance rule updates.
- **Integration**: REST API + webhooks. Our employee record carries `partner_employee_id`; payroll-run call sends hours + tips; partner responds with net-pay + taxes + receipt.
- Detail on state-by-state rules in `docs/product/payroll-jurisdictions.md` (stub).

### 8A.3 Fiscalization — per-region partner

Phase 12 per-jurisdiction. **Preferred model**: partner per region rather than in-house build.

- **DE (KassenSichV) / AT (RKSV)**: Fiskaly SDK. TSE module certification, DSFinV-K export, RKSV hash-chain.
- **FR (NF525)**: certified signature provider (e.g., Addictic / Fiskaly FR).
- **IT (RT)**: certified printer + telematic send.
- **ES (TBAI) / PT (SAF-T)**: regional partners.
- **MX (CFDI 4.0)**: PAC partner.
- **BR (NFC-e)**: per-state SAT adapter.
- **KSA (ZATCA Phase 2)**: ZATCA integrator.
- **QC (SRM + MEV)**: Revenu Québec certified MEV.
- **IN (GST + IRN + e-Way)**: GSP partner.

Per-region partner choice remains an open question until a real customer lands in that region. Maintenance: each jurisdiction requires dedicated BAU ownership; regulations change (ZATCA Phase 3 2026+, DSFinV-K updates annually).

### 8A.4 Bank-of-record for Capital

Phase 11. Partner with a **bank-of-record** (e.g., Cross River Bank) to hold the actual loan receivable. Preserves true-lender-doctrine posture — essential in CA (SB 1235/33) and NY DFS states. Our role: offer engine + application UX + repayment orchestration via Finix settlement hold. Partner's role: originate, hold, service, 1099-INT file, state lender licensing, Reg B/Z disclosures.

### 8A.5 Scheduling — partner option

Native build vs embed Sling or 7shifts. **Open question** — decision depends on phase-1 customer demand. Sling has Toast partnership baked in; integrating via API is a fraction of building native.

### 8A.6 Identity / SSO

Home-grown SAML vs Clerk/Auth0. Clerk for phase 1 speed; migrate to home-grown once multi-tenant complexity exceeds Clerk's envelope. **Open question.**

### 8A.7 Hardware

No manufacturing. Certify on commodity — Elo, Star, Epson, Honeywell, Zebra, iPad. Card readers certified by Finix (§8A.1 / §9A.2). Mid-flight device replacement (vendor EOL) handled by capability-interface abstraction (§9).

---

## 9. Hardware catalog

### Certified on
- **Terminals**: Elo 15" / 22", Star SP700, Android Flex-equivalent, iPad 10.9/12.9, Windows panel PCs
- **Handhelds**: Sunmi V2 / P2, Zebra TC22/TC27, iPad Mini
- **KDS**: Elo 22"/27", LG all-in-one, Android HDMI stick+TV
- **Kiosks**: Elo 22" kiosk, Samsung KM-series
- **Printers**: Epson TM-m30III (BT/LAN/USB), Star TSP143III, Epson TM-U220 (kitchen impact)
- **Cash drawers**: APG Vasario, MMF
- **Card readers (Finix-certified)**: BBPOS WisePad 3, Dejavoo QD4, Ingenico Lane/3000 family — SKU pick in Phase 1
- **Scanners**: Honeywell 1900/1902, Zebra DS2208
- **Scales**: Brecknell 6710U (NTEP-certified, legal-for-trade only)
- **PIN pads**: integrated in the card reader (required for debit)
- **Customer-facing displays**: 10" Android tablet, Elo 10" CFD

### Capability interfaces (adapters)
`ReceiptPrinter`, `KitchenPrinter`, `CashDrawer`, `BarcodeScanner`, `WeightScale`, `CardReader`, `PinPad`, `CustomerDisplay`, `KioskFrame`, `IdScanner`, `RFIDReader`, `BumpBar`.

---

## 9A. Hardware protocols & resilience

### 9A.1 ESC/POS adapter

Star vs Epson differ on font slot selection, image scaling (Star supports 24-bit, Epson limits to 1-bit with fallback), barcode command syntax, cash-drawer kick timing (Epson delays drawer-pulse relative to print end; Star fires immediately). Foreign-character support via device code-pages (Thai needs font-slot-B, Chinese via BIG5/UTF-8 toggle). Auto-cut vs hand-tear per device; remote kitchen printers typically hand-tear. Handheld BLE printer latency adds 50–200ms per line — chunking strategy matters. Full per-printer quirk matrix in `docs/product/printing-escpos.md`.

### 9A.2 Card-reader certification timeline

Finix's certified readers (WisePad 3, Dejavoo QD4, Ingenico) inherit EMV L1/L2/L3 certs via Finix's platform certification. Our responsibility: SKU pick, pairing UX, firmware version tracking, secure boot verification on pair. Start hardware discovery at **Phase 1 kickoff**, not 9 months prior (the Finix integration absorbs the cert lead time). Supply-chain risk remains: WisePad 3 has had allocation constraints. Dual-SKU fallback (WisePad 3 primary, Dejavoo secondary) hedges.

### 9A.3 Offline / failover behavior per device class

- **Receipt printer offline**: sale completes; receipt queued locally; server sees "receipt not printed" warning; reprint-last-receipt flow available; no sale blocked.
- **Card reader disconnected**: card tenders blocked; cash-only mode auto-engaged; operator banner. Do not silently fail to cash — require confirmation.
- **Cash drawer unresponsive**: sale completes; drawer-kick failure logged; operator prompted for manual kick with override PIN.
- **Scanner unplugged**: manual SKU entry enabled; barcode search via typed code; operator informed inline.
- **KDS offline**: print fallback to kitchen impact printer (configured per station); automated failover on heartbeat loss > 30s.

---

## 10. Non-functional requirements

### 10.1 Performance

**Per-surface bundle-size budgets (initial, gzipped):**

| Surface | Budget |
|---|---|
| Terminal PWA | ≤ 300 KB |
| Kiosk | ≤ 250 KB |
| Guest web (first page) | ≤ 180 KB |
| Admin web (shell) | ≤ 400 KB |
| Handheld | ≤ 280 KB |
| KDS | ≤ 220 KB |

**CWV targets** (guest web on mobile 4G): LCP < 2.5s, INP < 200ms, CLS < 0.1. **Terminal interaction p95**: tap → feedback < 50ms, add-to-cart < 100ms, tender submit → local confirm < 300ms, scanner input → item added < 150ms, receipt print < 2s. **KDS** render: 40 in-flight tickets at 30fps, 16ms frame budget p95. **Long-session memory**: no drift > 50MB over 16h shift (CI gate via synthetic test). Enforce via Lighthouse-CI + bundle-analyzer + a memory-regression test in CI.

### 10.2 Reliability & data

**SLOs**:
- Sale-post success = (authorized ∧ posted) / submitted ≥ **99.9%**; per-quarter error budget ≈ 45 min. Alert at 80% burn.
- PSP approval rate ≥ 99.5% (Finix dependency — observed, not controlled).
- KDS new-ticket latency p95 < 500ms.
- Offline sync-queue drain < 10 min on reconnect.

**Availability**: Terminal 99.95% (offline mode masks most); Cloud API 99.9% per region, multi-AZ; Payments 99.99% target including Finix (degraded: cash-only).

**Scale targets**: 100k locations, 1M devices, 5–10k orders/s realistic burst, 10M MAU guests, 100TB/yr warehouse.

**RPO / RTO per data class:**

| Class | RPO | RTO |
|---|---|---|
| Financial / fiscal | 15 min | 4 h (full-region), 15 min (single-service) |
| Orders in-flight | 0 (CRDT + offline queue covers) | 15 min |
| Guests / CRM | 24 h | 4 h |
| Inventory | 1 h | 15 min |
| Analytics / warehouse | 24 h | 24 h |

**Dependency-failure matrix**:

| Dependency | Degrade mode | RTO | Operator comm |
|---|---|---|---|
| Finix | Cash-only per terminal | 15 min local, 1h cloud | Banner + SMS |
| 3P aggregator | Inbound orders paused | 30 min | In-admin banner |
| Fiscal adapter | Sale held in "pending-fiscal" | varies per jurisdiction | Operator can retry manually |
| Notification provider (email/SMS) | Receipts queued | 1 h | Silent retry |
| Search | Fallback to SQL LIKE | 0 | Silent |

**Offline data model:**

| Dataset | TTL / freshness | Conflict | Quota |
|---|---|---|---|
| Menu | 24 h (soft), indefinite (hard) | Server wins on reconnect | ~5 MB |
| Tax rules | Same-day (force reload at business-day cutoff) | Server wins | <100 KB |
| Guests (recent) | 7 d | Last-write-wins + audit | ~10 MB |
| Loyalty balances | 30 d | Deferred sync, server authoritative | <1 MB |
| Orders in-flight | Indefinite | CRDT merge | 50 MB |

IndexedDB quota soft 50MB, eviction LRU on non-mutating datasets. **Schema migration** versioning: on version bump, run migration script or clear-and-refetch; fatal error path falls back to online-only. **Encryption at rest on device**: SubtleCrypto AES-GCM with device-scoped key stored in OS keychain (where available). **Anti-tamper**: on app boot, if IDB version mismatches or keychain key absent, force re-auth.

**Inventory CRDT — concrete example**: Terminals A and B both see stock = 10. Offline, A decrements by 2 (emits `delta: -2, lamport: A.1`); B decrements by 3 (emits `delta: -3, lamport: B.1`). On reconnect, server applies both deltas → stock = 5. No LWW race. If a third offline terminal C had *read* 10 and sold 4 more (`delta: -4, lamport: C.1`), reconciliation yields stock = 1 (potential oversell surfaced in a shortage report, not silently hidden).

**Real-time event bus**: per-channel monotonic sequence; replay on reconnect from `last_seq + 1`; dedup by `event_id` in a 1000-event client ring-buffer; backpressure via `ack`-windowing (server pauses at client backlog > 50); presence per table + terminal; cross-device sync via server; cross-tab via BroadcastChannel.

**Chaos program**: monthly chaos game-day (kill DB, partition network, fail Finix cascade); quarterly full-region failover drill; chaos tests in CI for critical paths.

**Incident command**: SEV1 > 10% merchants impacted; SEV2 single-merchant fully down; SEV3 degraded. IC rotation, escalation chart, blameless post-mortem. Detail in `docs/product/incident-response.md`.

**Multi-jurisdiction rollback semantics**: per-region rule set (Italy reversal invoice, France void receipt + marker, Germany TSE correction event, etc.). Encoded in fiscal adapter state machine.

### 10.3 Security

**Threat model (STRIDE)**: terminal skimming, insider threats, supply-chain, aggregator compromise, tenant isolation. Detail in `docs/product/threat-model.md`.

**Secure SDLC**: threat modeling per major feature; code-review checklist (crypto, input validation, authz); dependency scanning in CI (Dependabot + CodeQL + Semgrep); dynamic testing for web surfaces (ZAP). OWASP ASVS L2 as baseline.

**Per-tenant encryption**: envelope encryption with per-tenant KEK in Cloud KMS (CMEK). Rotation policy: annual + on-event (breach indicator, employee departure at privileged level). DB-level encryption-at-rest always on (CMEK on Cloud SQL / AlloyDB / GCS).

**Noisy-neighbor isolation**: per-tenant API rate limits (default 1000 req/min, override per contract); queue-depth caps; DB-connection budgets (per-tenant pool); runaway-query kill (pg_cancel_backend after 30s).

**Fraud / abuse detection**: velocity checks (refund-rate per server > threshold, void-rate per shift, gift-card balance-probe rate), anomaly scoring (trailing 30-day z-score on voids and comps), rule-based blocks → manager review.

**SIEM + alert runbook**: 10+ suspicious-activity rules (failed-auth spike, unusual refund, void-pattern anomaly, velocity spike, data-exfil pattern, schema-change outside change window). **VPT program**: HackerOne bug bounty, annual external pentest, 48h responsible-disclosure SLA.

**Destructive-action matrix** (§6A.9) + session timeout (3min warning, 30s countdown) + force-logout flow.

### 10.4 Compliance

**PCI DSS v4.0** (mandatory since Apr 2024; not v3.2.1). Target SAQ A-EP / P2PE — inherited from Finix's PCI-validated P2PE posture. Finix absorbs most scope; we remain in-scope for: web surfaces that redirect to card entry, tokenization flows, and receipt handling.

**EMV L3 certification** — via Finix certified-reader ecosystem (§9A.2), not our direct burden.

**Tokenization**: prefer **network tokens** (Visa VTS, Mastercard MDES) over PSP-only tokens. Account-updater (VAU / AMS) for card-on-file expiry.

**3DS2** for CNP (online) + 3RI for recurring + SCA for EEA merchants.

**Chargeback workflow**: dispute ingest via Finix `Dispute` webhook → evidence auto-gather (receipt, signature, refund log, delivery confirmation) → representment builder (operator-reviewed) → outcome tracking → reporting.

**Sub-MoR compliance** (we operate atop Finix): we collect KYB at onboarding (tax ID, beneficial owners, MCC) and submit via Finix API. Finix underwrites and holds network registration. Our operational obligations narrow to: accurate KYB capture, MCC accuracy, sub-merchant change notifications to Finix, fraud/abuse signal relay, 1099-K data feed to Finix (Finix files). Settlement reserves, OFAC screening, high-risk MCC gating sit with Finix by default; we surface them in merchant UI.

**Archive retention vs GDPR tension**: PII-tombstone with decrypt-key escrow for tax-audit access only. Per-jurisdiction retention schedule (7–10y financial; 24 months marketing data default; right-to-erasure never deletes fiscal records — PII redacted, transaction preserved).

**DSAR / tenant offboarding playbook**: end-of-contract data export (guest list, order history, settlement ledger) + cascading delete across 15+ domains. Fiscal records retained under legal basis. Tested quarterly.

**Payroll compliance** — handled by Gusto/Check per §8A.2. Our system surfaces flags (tip-credit 80/20 FLSA, state paid-sick-leave accrual, predictive-scheduling premiums, meal-break premiums) but does not own tax-filing logic. State-by-state variants in `docs/product/payroll-jurisdictions.md`.

**CFPB Section 1071** (Tier 1 effective Jul 2026; first filing Jun 2027): loan-application form collects NAICS, applicant revenue, purpose, credit decision, APR. Reporting pipeline to CFPB by Q2 2027. Non-compliance = CFPB enforcement action. Handled in Phase 11.

**Reg B / ECOA**: adverse-action notices on loan denials. **Reg Z**: APR disclosure if product is presented as a loan.

**TCPA**: SMS campaigns require explicit opt-in, immediate opt-out honoring, consent ledger (§7). Express-written-consent for marketing.

**SOC 2 Type II**: program started at Phase 0; first audit by end of Phase 1.

**GDPR + CCPA**: right-to-erasure, data portability export, consent ledger. Data residency: EU data stays in EU region from Phase 12.

### 10.5 Accessibility

**WCAG 2.1 AA** baseline on every surface; WCAG 2.2 aspirational. **Kiosk specifically** must meet ADA Title III — see §6A.4.

**Automated gate**: axe-core + Lighthouse-CI in CI; regressions block merge.

**Manual testing**: monthly keyboard-only sweeps per surface; quarterly screen-reader passes (VoiceOver on iOS, NVDA on Windows, TalkBack on Android); annual disabled-user testing panels (blind, low-vision, motor, cognitive).

**Accessibility audit contractor** on annual retainer. Findings tracked in a public-ish a11y backlog.

### 10.6 Observability

Structured JSON logs with correlation IDs per request and per business transaction. **Retention** 90 days for app logs, 7 years for audit events. **Sampling** 1% on non-error paths + adaptive (up to 100%) on error paths. **PII redaction at collector** (drop fields: name, email, phone, card PAN, CVV, DOB, address).

Distributed traces (OpenTelemetry); trace-every-error + 0.1% of success.

RED (requests, errors, duration) + USE (utilization, saturation, errors) metrics per service.

Error tracking: Sentry (with PII scrubbing).

**Business dashboards**: merchant-visible (today's sales, active devices, payment failures, unsynced-event count, sync-queue depth); per-tenant + per-location; system health exposed to operators via public-ish status page.

**Alert runbook** for 10+ suspicious-activity rules (§10.3 — failed-auth spike, unusual refund, void-pattern anomaly, velocity spike, etc.).

**Public status page** (component-level: API, Payments, KDS, Online Ordering, Kiosk, Delivery integrations); incidents auto-posted from monitoring alerts.

### 10.7 Internationalization & auditability

**I18n**: currency + exponent per merchant; locale-aware formatting; multi-language content (menu names, receipts); tax & fiscal per jurisdiction; address formats per country; timezone per location (not per tenant). Detail in `docs/product/i18n.md`.

**Auditability**: append-only `audit_event` table, hash-chained, daily Merkle-root signed. Every money mutation carries cashier + shift + terminal + location attribution. 7-year retention on financial records (jurisdiction-dependent; DE 10y).

---

## 11. Tech-stack recommendation

Narrow, opinionated, low-risk. Everything here is a default that can be revisited per context.

### Server-side

- **Runtime**: Node.js 20 LTS (aligns with Next.js; payroll/lending services may use separate Go/Python if perf demands).
- **Framework**: Next.js 15 App Router for merchant web + guest web (RSC defaults; Server Actions where sensible).
- **API**: REST + Webhooks at the edge; tRPC internally between Next app and services.
- **DB**: PostgreSQL 16 on **Cloud SQL** (HA, regional) as the baseline primary; **AlloyDB** as the upgrade path for read-replica perf and columnar acceleration; **Spanner** reserved for workloads that need strong multi-region consistency (evaluate for financial/ledger tables at scale — §13 OQ). Per-region clusters with logical replication to BigQuery. RLS for tenant isolation; per-tenant KEK (Cloud KMS CMEK) for PII columns.
- **ORM**: Drizzle.
- **Cache**: **Memorystore (Redis)** per region for session, quote ETAs, hot menu.
- **Queue**: Postgres-based (pg-boss) at low scale; **Cloud Pub/Sub** + **Cloud Tasks** at scale (Pub/Sub for fan-out/events, Cloud Tasks for guaranteed-once HTTP workers).
- **Warehouse**: **BigQuery**; dbt for modeling; scheduled transfers from Cloud SQL via Datastream.
- **Search**: Typesense (menu, guest, inventory) on GKE, or Vertex AI Search for guest discovery (evaluate).
- **Files**: **Cloud Storage (GCS)** with signed URLs and object-level CMEK (receipts, invoices, BEOs, product images).
- **Background**: dedicated workers on **Cloud Run** (jobs + services) for payroll sync, AP OCR, marketing sends, fiscal adapters; GKE reserved for stateful/long-lived workloads.
- **Real-time**: native WebSocket on Cloud Run (WebSockets supported, 1h connection cap) at low scale; **Pub/Sub** + **Firestore listeners** for push fan-out; Pusher/Ably at 1M-device scale (open question).

### Client

- **Web (all merchant + guest surfaces)**: Next.js + React 19 + TypeScript strict; hosted on **Cloud Run** behind **Cloud Load Balancing** + **Cloud CDN**.
- **Styling**: Tailwind + shadcn-style primitives; Style Dictionary for tokens. Visual language governed by the `toast-design` skill at [.claude/skills/toast-design/](../../.claude/skills/toast-design/).
- **State**: Zustand for client stores; RSC for data; React Query only where needed.
- **Offline**: Service Worker + IndexedDB; Yjs for inventory CRDT; BroadcastChannel for cross-tab.
- **Native mobile (consumer + handheld)**: React Native + Expo; **Firebase Cloud Messaging (FCM)** for push; **Firebase Auth** evaluated for guest identity.
- **Testing**: Vitest (unit), Playwright (E2E), Lighthouse-CI (perf budget), axe-core (a11y gate).

### Infra

- **Cloud**: **Google Cloud Platform (committed)**. Baseline regions: `us-central1` (US primary), `us-east4` (US DR), `europe-west3` (EU primary — Frankfurt, co-located with Fiskaly), `europe-west1` (EU DR). Residency enforced per-tenant via region-pinned project/VPC. Cloudflare retained optionally for origin protection + guest-web edge caching.
- **Compute**: Cloud Run for stateless services + workers; GKE Autopilot for stateful/long-lived workloads (Typesense, durable WebSocket fleets, chaos-target workloads); Compute Engine only where neither fits.
- **Deploy**: Terraform + GitHub Actions via **Workload Identity Federation** (OIDC, no static keys). **Artifact Registry** for container images; **Cloud Build** + **Cloud Deploy** for pipelines.
- **Containers**: distroless Node images, multi-stage; SLSA L3 provenance on release tags.
- **Secrets**: **Secret Manager**; per-tenant KEK in **Cloud KMS** (CMEK, HSM-backed for fiscal/financial tables).
- **Network**: VPC Service Controls around fiscal/financial projects; Private Service Connect for DB access; **Cloud Armor** (WAF) in front of public surfaces; **Identity-Aware Proxy (IAP)** for admin tooling.
- **Feature flags**: Flagsmith or LaunchDarkly (per-tenant targeting).
- **CDN**: **Cloud CDN** (primary) for web + static assets; Cloudflare optional in front for additional L7 protection / zero-trust posture.
- **Observability** (anchors to §10.6): **Cloud Logging**, **Cloud Monitoring**, **Cloud Trace**, **Error Reporting**, with OpenTelemetry SDKs emitting into Cloud Operations. Uptime Checks back the public status page.

### Compliance tooling

- gitleaks, trufflehog (pre-commit + CI)
- CodeQL, Semgrep (SAST), ZAP (DAST)
- Dependabot + Snyk or socket.dev
- Vanta / Drata for SOC 2 automation

---

## 12. Phased roadmap

Each phase is a "demonstrable product." Don't start the next phase until the prior one is operable in a real venue.

### Phase 0 — Foundation (6–8 weeks)

- Repo, CI/CD, deploy pipeline, IaC, environments (dev/stage/prod)
- Identity & access, tenant/brand/location hierarchy, RBAC
- Base admin web app (menu CRUD, user mgmt)
- Domain kernel: **Money**, **Tax**, **Sale state machine**, **Audit log**, **Catalog**
- Postgres + Drizzle schema for kernel; RLS multi-tenant scaffold
- Observability foundation (logs, traces, metrics) + public-ish status page scaffold
- Security foundation (CSP, secrets vault, scanning)
- **Design-system tokens scaffolded**
- **SLO doc + error-budget policy** published
- **DR/BCP doc** (RPO/RTO per data class) drafted
- **Threat model v1**, incident-command structure (§10.2)
- **a11y CI gates** (axe-core + Lighthouse-CI)
- **Finix sandbox integration** — identity/merchant onboarding working end-to-end

**Exit**: internal UI can define a menu, open a sale, add lines, compute totals, post sale, see it in an audit log. Finix sandbox accepts a test charge via our adapter.

### Phase 1 — MVP Café POS (10–12 weeks)

Target vertical: **coffee shop** (single location, 1–3 terminals).

- Terminal web app: grid menu, cart, tender (cash + card via Finix production), tip, receipt
- Cash drawer, receipt printer, Finix-certified card reader adapters (SKU picked)
- Shift open/close, X/Z reports, cash drop, float transfer
- Basic KDS: single-station, new/in-prep/ready; grid perf budget enforced
- Offline mode: cash-only with sync on reconnect; CRDT scaffold tested via chaos game-day
- Basic reporting (today's sales, tender mix, void report with reason codes)
- Manager PIN override + destructive-action matrix
- Email receipts + basic guest identity + consent ledger
- Comp/void reason codes + thresholds
- Business-day cutoff
- **Gusto/Check sandbox integration** (read-only for now)
- **Public status page** live

**Exit**: a real café runs a full day on this, closes out correctly, Z-report reconciles.

### Phase 2 — QSR + kiosk + online ordering (10–14 weeks)

- Self-order kiosk surface (ADA Title III compliant — §6A.4)
- Online ordering web + guest accounts + loyalty
- Combo pricing + promo codes (with stacking rules)
- Multi-station KDS with routing, allergy highlighting, course auto-fire, expediter screen, item-level bump/recall
- Loyalty v1 (points + redemption with tender-eligibility rules)
- Gift cards v1 (digital + physical, POS issue + redeem; revenue-rec ledger)
- SMS receipts
- Basic marketing (email broadcast to opted-in guests; TCPA-compliant)
- **Admin-at-scale UX** (virtualization, bulk edit)
- **Menu images** (AVIF/WebP, srcset)

**Exit**: a QSR runs dine-in + kiosk + online + delivery-pickup, accepts loyalty, issues gift cards.

### Phase 3 — Casual + fine dining workflows (10–12 weeks)

- Table management, floor plan, sections
- Open tabs (pre-auth caps, idle-close), split check (by item / seat / evenly / custom / shared-item drag allocation)
- Course fire, seat assignment, tableside handhelds
- Reservations + waitlist v1 (Toast Tables equivalent); dietary-preference handoff
- Basic catering (separate menu, lead form, auto-gratuity)
- Guest notes + VIP flags
- Batch tip adjustment

**Exit**: a full-service restaurant runs lunch + dinner; a fine-dining venue runs a coursed tasting.

### Phase 4 — 3P delivery + consumer app + drive-thru (8–10 weeks)

- DoorDash / Uber Eats / Grubhub connectors (menu sync, OOS auto-86, re-quote, refund routing)
- Delivery quoting via DoorDash Drive; kitchen-load suppression
- Consumer mobile app v1 (React Native): menu, order, saved cards, loyalty, receipts, wallet passes, offline drafts
- QR Order & Pay at table
- Curbside hand-off + "I'm here" flow
- Drive-thru vehicle-ID + car-stacking

### Phase 5 — Team management + embedded payroll (16–20 weeks)

- **Gusto/Check embedded integration signed before kickoff**
- Scheduling (builder, publish, swap, time-off)
- Time clock with break enforcement
- Tip pooling engine (ours) sitting atop partner API
- Payroll run via partner
- Direct deposit, Pay Card (partner), paper checks
- Onboarding / I-9 / W-4 via partner UX
- Employee mobile app

### Phase 6 — Inventory + AP automation (12–14 weeks)

- Inventory items + vendors + POs + receiving
- Recipe & plate cost
- Physical count (handheld)
- AP invoice capture + OCR
- Sync to QuickBooks / Xero / Sage / NetSuite
- Variance reporting, menu engineering
- Draft-beer line tracking (bar ops)

### Phase 7 — Multi-location / enterprise / franchise (10–12 weeks)

- Location hierarchy, central menu with overrides
- Enterprise reporting rollup
- Per-location data residency scaffolding
- SAML SSO for HQ
- Audit viewer at enterprise scope
- Template-based new-location provisioning with explicit data-scope matrix
- Per-tenant KEK rollout
- RLS performance benchmarks at 100k-tenant scale

### Phase 8 — Reservations + events + catering deep (10 weeks)

- Toast Tables v2 (server sections, turn-time prediction, reservation dietary handoff)
- Catering pipeline (lead → BEO multi-stage approval → deposit → final → multi-stop delivery)
- Events calendar + invoicing

### Phase 9 — Marketing automation, advanced loyalty, reviews (8–10 weeks)

- Segments + triggers (welcome/birthday/winback)
- SMS campaigns (TCPA)
- Loyalty tiers + referrals
- Review funnel

### Phase 10 — Platform + marketplace (12–14 weeks)

- Public REST API + webhooks + OAuth apps
- Partner portal, app submission & review
- SDKs (JS/TS, Python, Go)
- Data share / warehouse sync
- API versioning + sunset policy

### Phase 11 — Capital / lending (20+ weeks, heavy compliance)

- **Bank-of-record partnership signed** (Cross River or similar)
- Offer engine (eligibility from Finix settlement data)
- Loan servicing integration
- Repayment hook in Finix settlement
- State licensing + UCC filings
- **CFPB Section 1071 reporting pipeline from day 1** (Tier 1 deadline Jul 2026; first filing Jun 2027)
- 1099-INT where applicable
- Reg B/Z compliance

### Phase 12 — International + fiscalization (ongoing per jurisdiction)

- **DE (Fiskaly TSE + KassenSichV)** first jurisdiction; 10-year receipt-archive retention
- Per-jurisdiction fiscalization adapters (each 4–8 weeks + per-region partner)
- Regional data residency (EU)
- Multi-currency pricing
- RTL / CJK / CLDR i18n UX rollout
- Locale + language packs

---

## 13. Risks & open questions

### Risks (14)

1. **Capital regulation** — true-lender doctrine, bank-of-record, state lending licensing, **CFPB 1071** (Tier 1 Jul 2026). Defer to Phase 11; engage counsel early.
2. **Payroll correctness** — **committed to Gusto/Check embedded per §8A.2.** Build-in-house is explicitly off the table. Liability shifts to partner.
3. **Payments model** — **Finix API, sub-MoR (committed per §8A.1).** Dependency on Finix uptime, pricing, API stability is the trade-off. Mitigated by `PaymentsPlatformAdapter` abstraction so a later switch (another PayFac infra, or full-PayFac registration) is a bounded refactor.
4. **EMV L3 + P2PE-validated** — mitigated by Finix's certified terminals + validated P2PE posture. Still need to pick reader SKU and validate firmware supply chain. Start hardware discovery at Phase 1 kickoff.
5. **Fiscalization partner-vs-build per region** — DE/AT via Fiskaly likely; each region becomes indefinite BAU commitment once entered. Enter a new country only on real customer demand.
6. **Offline ↔ online consistency + CRDT bounds** — hardest correctness problem in the system. Inventory CRDT, Lamport clocks, and strict store-and-forward floor limits are non-negotiable. Oversell surfacing in shortage reports (not silent loss) is the acceptance criterion.
7. **3P delivery menu drift** — menu mismatches cause customer refunds. Single-source-of-truth sync with conflict detection is mandatory from day one of the connector.
8. **Hardware supply-chain** — card-reader allocation (WisePad 3 historically constrained); dual-SKU fallback hedges. Maintain cert on ≥ 2 SKUs.
9. **Guest identity + consent ledger** — cuts across every product. Dedup + consent immutability + right-to-erasure must be designed into data model day one (§7). A botched DSAR is a GDPR fine.
10. **Multi-tenant isolation** — a cross-tenant leak is a bet-the-company event. RLS + per-tenant KEK + runaway-query kill are all required. Benchmarks at 100k tenants before GA.
11. **Scale economics** — Finix reduces payments margin; we own sub-merchant economics but not the full spread. Capital (Phase 11) is the margin recovery mechanism.
12. **Multi-jurisdiction rollback semantics** — per-region correction rules vary; encoded in fiscal adapter state machine. A universal "void" doesn't exist.
13. **Noisy-neighbor at 100k-tenant scale** — per-tenant rate limits, queue caps, DB connection budgets. RLS query-plan pathologies are a latent risk — benchmark before Phase 7 GA.
14. **Cloud-provider dependency (GCP)** — baseline cloud is **committed to GCP** (§11). Concentration risk on Google pricing, regional outages, and service deprecations is the trade-off. Mitigated by (a) keeping the persistence layer on portable Postgres (Cloud SQL / AlloyDB) rather than Spanner-only until the OQ is resolved, (b) OpenTelemetry for observability instead of GCP-proprietary SDKs, (c) Terraform-only IaC (no Deployment Manager), (d) container-first compute (Cloud Run / GKE) to preserve lift-to-another-cloud optionality for the control plane. Fiscal archives (10y retention) stay dual-homed: GCS primary + offline cold backup to a non-GCP target.

### Open questions (13)

- **Tenancy model on GCP**: one **Cloud SQL** Postgres cluster per region with RLS (recommend for Phase 1–7; cheapest and most portable) vs **AlloyDB** per region (same wire protocol, better read perf + columnar) vs **Spanner** for financial/ledger tables only (strong multi-region consistency, different query shape, higher cost). Decision driver: RLS perf benchmark at 100k tenants (§13 risk #10). Benchmark before Phase 7 GA.
- **Card-reader SKU** on Finix: BBPOS WisePad 3 vs Dejavoo QD4 vs Ingenico Lane — pick Phase 1.
- **Consumer app** — single multi-merchant app vs per-merchant-branded.
- **Scheduling** — Sling / 7shifts embed vs native build.
- **KDS hardware bundle** — ship our own vs commodity-only.
- **Marketplace** — API-first vs curated reference integrations.
- **Branding** — white-label / ISV play vs named product.
- **Payroll partner pick** (Check vs Gusto) — decide by Phase 5 kickoff.
- **Bank-of-record** partner for Capital (Cross River, Blue Ridge, others).
- **Per-region fiscalization partner** (Fiskaly for DE/AT confirmed; FR/IT/ES/MX/BR/KSA/IN TBD).
- **Ghost-kitchen multi-brand routing** — per-brand KDS vs virtual-brand tag.
- **Design-token source of truth** — Figma variables vs code-first tokens.
- **Real-time event bus on GCP**: **Pub/Sub** + **Cloud Run WebSocket fleet** (1h cap per connection, force-reconnect + replay) vs **Firestore real-time listeners** (SDK-native, no WS plumbing, higher per-op cost) vs third-party (**Pusher / Ably / Ably on GCP Marketplace**) at 1M-device scale. Benchmark event fan-out at Phase 4 kickoff when delivery aggregator webhook volume lands.

### Resolved (previously open)

- ~~MoR vs PayFac~~ → **sub-MoR via Finix API** (§8A.1)
- ~~PSP choice Phase 1 (Stripe Terminal vs Adyen)~~ → **Finix** (§8A.1)
- ~~Payroll build-vs-buy~~ → **Gusto/Check embedded** (§8A.2)
- ~~Cloud provider (AWS vs GCP vs Azure)~~ → **GCP committed** (§11). Residency: `us-central1` / `us-east4` (US), `europe-west3` / `europe-west1` (EU).

---

## 14. Sources

### Toast (product research)

- [Toast POS — Products overview](https://pos.toasttab.com/)
- [Toast Flex terminal](https://pos.toasttab.com/hardware/toast-flex)
- [Toast KDS hardware](https://pos.toasttab.com/hardware/kitchen-display-system)
- [Toast KDS Grid View overview](https://support.toasttab.com/en/article/Grid-KDS-Overview)
- [Toast KDS platform guide](https://doc.toasttab.com/doc/platformguide/platformKDSOverview.html)
- [Toast KDS course pacing](https://doc.toasttab.com/doc/platformguide/platformKDSWorkflowUsingCoursePacing.html)
- [Toast Automated & Expediter Course Firing](https://support.toasttab.com/en/article/Automated-and-Expediter-Course-Firing)
- [Toast Redisplaying tickets with recall & unfulfill](https://doc.toasttab.com/doc/platformguide/adminRedisplayingTickets.html)
- [Toast Using a KDS expediter screen](https://doc.toasttab.com/doc/platformguide/adminUsingExpo.html)
- [Toast Mobile Order & Pay](https://pos.toasttab.com/products/mobile-order-and-pay)
- [Toast Self-Ordering Kiosks](https://pos.toasttab.com/hardware/restaurant-kiosk)
- [Toast Kiosk — place orders and make payments](https://support.toasttab.com/en/article/Kiosk-Placing-Orders-Making-Payments-and-Tipping)
- [Toast Drive-Thru](https://pos.toasttab.com/restaurant-pos/drive-thru)
- [Toast Unified Drive-Thru Launch (Apr 2026)](https://www.businesswire.com/news/home/20260414359751/en/Toast-Launches-Unified-Drive-Thru-Solution-to-Modernize-Enterprise-Quick-Service-Restaurant-Operations)
- [ToastGo and Toast KDS announcement](https://pos.toasttab.com/news/toastgo-toastkds)
- [Toast Payroll & Team Management](https://pos.toasttab.com/products/payroll)
- [Toast Pay Card and PayOut](https://pos.toasttab.com/products/toast-pay-card-and-pay-out)
- [Toast Employee Management Tools](https://pos.toasttab.com/solutions/restaurant-employee-tools)
- [xtraCHEF by Toast](https://pos.toasttab.com/products/xtrachef)
- [Toast Inventory Management](https://pos.toasttab.com/products/restaurant-inventory-management-software)
- [Toast Loyalty FAQ](https://support.toasttab.com/en/article/Toast-Loyalty-FAQ-1492794694913)
- [Toast Loyalty program](https://pos.toasttab.com/products/loyalty)
- [Toast Tables (reservations/waitlist/table mgmt)](https://pos.toasttab.com/products/toast-tables)
- [Toast Capital](https://pos.toasttab.com/products/capital)
- [Toast Capital — loan FAQ](https://support.toasttab.com/en/article/Toast-Capital-FAQ)
- [Toast for Fine Dining](https://pos.toasttab.com/restaurant-pos/fine-dining)
- [Toast integrations directory](https://pos.toasttab.com/integrations/)
- [Toast Split Checks on POS](https://support.toasttab.com/en/article/Splitting-Checks-by-Item-1492811097734)
- [Toast Order by Seat](https://support.toasttab.com/en/article/Order-by-Seat)
- [Toast Voiding checks](https://doc.toasttab.com/doc/platformguide/adminVoidingOrders.html)
- [Toast Reopening closed checks](https://doc.toasttab.com/doc/platformguide/platformOrdersReopening.html)
- [Toast Close Out Day / Z-Report / Auto-Capture](https://central.toasttab.com/s/article/Close-Out-Day,-Z-Report,-and-Auto-Capture)
- [Toast Best Practices for 24-Hour Operations](https://support.toasttab.com/en/article/Best-Practices-for-24-Hour-Operations)
- [Toast Card Pre-Authorization config](https://support.toasttab.com/en/article/Card-Pre-Authorization-Configuration-Device-Setup)
- [Toast How Do Bar Tabs Work?](https://pos.toasttab.com/blog/on-the-line/how-do-bar-tabs-work)
- [Toast Stock API (developer)](https://doc.toasttab.com/doc/devguide/apiStock.html)
- [Toast Allergy Guide](https://pos.toasttab.com/blog/on-the-line/restaurant-allergy-guide)
- [Toast Delivery Services FAQ](https://support.toasttab.com/en/article/Toast-Delivery-Services-Troubleshooting-FAQ)
- [Toast modifier pricing](https://doc.toasttab.com/doc/platformguide/adminPricingModifierOptions.html)
- [Toast combo discounts](https://doc.toasttab.com/doc/platformguide/adminDiscountsConfigureCombo.html)
- [Toast POS review — Merchant Maverick](https://www.merchantmaverick.com/reviews/toast-pos-review/)
- [Toast POS review 2026 — NerdWallet](https://www.nerdwallet.com/business/software/reviews/toast-pos)

### Payments, compliance, engineering

- [Finix API reference](https://finix.com/docs)
- [PCI DSS v4.0](https://www.pcisecuritystandards.org/)
- [PCI SSC — P2PE Validated Solutions](https://www.pcisecuritystandards.org/standards/point-to-point-encryption-p2pe/)
- [Visa Token Service (VTS)](https://developer.visa.com/capabilities/vts)
- [Mastercard Digital Enablement Service (MDES)](https://developer.mastercard.com/mdes-digital-enablement-service/)
- [Fiskaly (TSE / KassenSichV)](https://www.fiskaly.com/)
- [Gusto Embedded Payroll API](https://embedded.gusto.com/)
- [Check Embedded Payroll](https://checkhq.com/)
- [CFPB Section 1071 Small Business Lending Rule](https://www.consumerfinance.gov/1071-rule/)
- [NACHA rules (ACH)](https://www.nacha.org/rules)
- [Cross River Bank (bank-of-record)](https://www.crossriver.com/)
- [web.dev — Core Web Vitals](https://web.dev/vitals/)
- [web.dev — INP guidance](https://web.dev/inp/)
- [WCAG 2.2 quick reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [ADA Title III on kiosks (Domino's v. Robles)](https://www.supremecourt.gov/DocketPDF/18/18-1539/)
- [Google SRE — Error Budget Policy](https://sre.google/workbook/error-budget-policy/)
- [Google Cloud Architecture Framework — Reliability](https://cloud.google.com/architecture/framework/reliability)
- [Google Cloud — VPC Service Controls](https://cloud.google.com/vpc-service-controls)
- [Google Cloud — Customer-Managed Encryption Keys (CMEK)](https://cloud.google.com/kms/docs/cmek)
- [Google Cloud — Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- [OWASP ASVS L2](https://owasp.org/www-project-application-security-verification-standard/)
- [CRDTs — Yjs](https://github.com/yjs/yjs)
- [FormatJS / ICU MessageFormat](https://formatjs.io/)

---

## 15. Appendix: follow-up documents

The following topics are too deep to inline without bloating this plan. Each gets a dedicated doc under `docs/product/`. Stubs are created alongside this revision; full content lands as the corresponding phases warm up.

| File | Scope |
|---|---|
| `printing-escpos.md` | ESC/POS adapter quirks: Star vs Epson, foreign-character code-pages, barcode commands, drawer-kick timing, BLE printer latency. |
| `payroll-jurisdictions.md` | State + local payroll rule variants: predictive scheduling (NYC, OR, Seattle, CA), tip-credit 80/20 FLSA, paid-sick-leave (>15 states), meal-break premiums, E-Verify parity. Referenced by Gusto/Check integration (§8A.2). |
| `fiscalization-matrix.md` | Per-jurisdiction adapter spec (DE, FR, IT, PT, ES, AT, QC, MX, BR, KSA, IN) with rollback/correction semantics and archive retention. |
| `threat-model.md` | STRIDE threat model: terminal skimming, insider threats, supply-chain, aggregator compromise, tenant isolation. |
| `incident-response.md` | SEV definitions, IC rotation, escalation chart, blameless post-mortem template, game-day cadence. |
| `bar-ops.md` | Digital tabs depth, draft-beer line management, pouring-cost tracking, liquor-license compliance, age-gate flows. |
| `i18n.md` | RTL, CJK line-breaking, CLDR plural/number/currency rules, multi-script menus, translation QA workflow, branded-term glossary. |
