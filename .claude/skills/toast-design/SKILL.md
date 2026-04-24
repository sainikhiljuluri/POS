---
name: toast-design
description: Toast-inspired design system for this POS clone. Apply when editing any frontend UI file (.tsx, .jsx, .vue, .svelte, .css, tailwind.config.*), design-system primitives, theme tokens, a new screen or route, visual QA, or UI copy. Skip for pure business logic, DB schema, and API contracts.
allowed-tools: Read, Grep, Glob, Edit, Write
---

# Toast-inspired design system

Replicates Toast's operational, operator-first visual and interaction language
for our clone. Load this whenever you touch a UI file. Full token values are
in [tokens.md](./tokens.md); component recipes are in [components.md](./components.md);
per-surface rules are in [surfaces.md](./surfaces.md).

## Design principles

1. **Operator-first, not designer-first.** Every pixel earns its place by
   speeding up a real task. No decorative animation. No whitespace-for-its-own-sake.
2. **Warm + confident + unpretentious.** We move fast, we make money work,
   we don't apologize. Never corporate-sterile.
3. **Color-coded for recognition.** Menu categories, station routing, ticket
   age — all ride on a small palette of warm hues. Users learn the colors.
4. **Big numbers, small chrome.** Totals, order numbers, prep times get 2–4×
   the visual weight of everything else. Chrome (headers, borders) recedes.
5. **Touch is the default input.** Mouse/keyboard are tolerated on admin web.
   Everything else is designed for fingers, gloves, and speed.
6. **Density is a feature, not a bug.** A server shouldn't scroll to find a
   menu item; a cashier shouldn't scroll to close a sale. Pack carefully.
7. **Light theme everywhere except KDS.** KDS is dark, always, for kitchen
   ambient light and readability at distance.
8. **Accessibility is non-negotiable.** See §A11y below.

## Brand personality — 3 words

**Operational. Confident. Unpretentious.**

Every microcopy choice, every animation duration, every color saturation
should pass the 3-word test. If a button animation looks "delightful" but
wastes 150ms before the operator sees confirmation, delete it.

## Token summary (inline reference)

Full values in [tokens.md](./tokens.md). Quick lookups:

**Color families** (each has `-50` through `-900` scale — see tokens.md):

| Family | Role | Signature shade |
|---|---|---|
| `terracotta` | danger / destructive / critical KDS ticket | 500 is `#f07166` (fill), 700 is `#a83c33` (text+button bg) |
| `orange` | primary CTA / warning / late KDS ticket | 500 is `#f98c1f` (category tile), 700 is `#b45108` (primary button bg) |
| `grass` | success / paid / ready ticket | 500 is `#71b314` (fill), 700 is `#37570a` (button bg) |
| `sky` | info / selected state / delivery tag | 500 is `#77a5e4` (fill), 700 is `#2a456b` (text) |
| `yellow` | caution / in-progress ticket | 400 is `#e9b10c` (warning fill, use dark text) |
| `lavender` | secondary category / loyalty | 500 is `#b091d8` (fill), 700 is `#5e4691` (text) |
| `gray` | neutrals, chrome | full 50–950 scale |

**Light theme defaults**: `bg = white | fg = gray-900 | muted = gray-600 | border = gray-200 | primary = orange-700 | primary-fg = white`.
**KDS dark theme**: `bg = #0a0a0b | fg = white | ticket bg = age-coded (see KDS map in tokens.md)`.

**Type scale**: 12 / 14 / 16 / 18 / 24 / 32 / 48 / 64 (px).
**Fonts**: Inter (UI), JetBrains Mono (amounts, IDs, timers). Subset at build.
**Weights**: 400 / 500 / 600 / 700.
**Spacing**: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 (px). Base unit 4px.
**Radius**: 4 (controls) / 8 (cards) / 12 (modals) / 16 (top-level shells).
**Shadows**: `sm` raised controls; default cards; `md` popover; `lg` modal.
KDS uses **no shadows** — flat high-contrast tiles with thin borders.

## Component summary

Full recipes in [components.md](./components.md). Required primitives:

- **Button** — 5 variants (primary / secondary / danger / success / ghost) × 5
  sizes (sm / md / lg / xl / kiosk). Solid fill on primary/danger/success,
  border on secondary, no fill on ghost. No gradients.
- **Input / Select / Textarea** — 44px on terminal, 40px admin, 48px handheld,
  64px kiosk. Labels above, not beside.
- **Card** — `bg-white` + `rounded-lg` + `shadow-sm` + `border-gray-200`.
- **Modal / Dialog** — **responsive by surface** (see `Dialog` recipe): centered
  on desktop, full-screen on terminal + kiosk, bottom-sheet on mobile. Focus
  trap mandatory.
- **Menu grid tile** — square or 3:2, **color rotated per category** (see
  `getCategoryColor(categoryId)` helper), label bottom-left, price bottom-right
  in mono.
- **Cart line** — name + qty + modifiers indented, mono price right-aligned;
  swipe-left reveals delete on handheld.
- **KDS ticket** — age-coded background (**cool when fresh, hot when late**),
  order-number XL mono, items listed with modifiers indented, allergy lines
  with token-backed border + icon + "ALLERGY" label, bump-bar-index bottom-right.
- **Keypad (manager PIN)** — 3×4 grid, 80px cells on terminal. Masked dots
  with `aria-live` dot-count announcement.
- **Status bar** — top strip: `{terminalId} · {cashier} · shift {shiftId}`
  on left, `{online|offline}` + clock on right. Degraded: `bg-yellow-50`.
- **Tab group** — underline-on-active (never pill); full ARIA tabpanel
  wiring, arrow-key nav, roving tabindex.
- **Toast (non-modal feedback)** — bottom-right on desktop, top-center on
  touch. Queue FIFO, max 5; always-dismissible errors show queue-count badge.
- **Skeleton** — Tailwind `animate-pulse` opacity pulse. `aria-busy="true"`.
- **Empty state** — icon + one sentence + one primary action. Never 3+ CTAs.
- **Error state** — plain language in our voice; raw codes behind `<details>`.
- **Data table** (admin) — virtualized, cursor-paginated, inline bulk actions.
- **Command palette** (admin, ⌘K / Ctrl+K) — fuzzy over every mutation.
- **Receipt** (ESC/POS 80mm) — mono-only, no color, big-total.

## Surface summary (inline reference)

Full matrix in [surfaces.md](./surfaces.md). Quick reference:

| Surface | Theme | Tap target min | Base type | Density |
|---|---|---|---|---|
| **Terminal** (15" landscape) | light | 44px | 14/16px | moderate |
| **Handheld** (6.5" portrait) | light | 48px | 14/16px | tight |
| **KDS** (22"+ landscape) | **dark** | 64px / bump-bar | 16/18px | very tight |
| **Kiosk** (22–27" landscape) | light | **64–80px** | **24–32px** | spacious |
| **CFD** (8–10", passive) | light | n/a (display only) | 18–32px | spacious |
| **Admin web** (desktop) | light (opt-in dark) | 40px | 14px | dense |
| **Guest web** (responsive) | light | 48 mobile / 40 desk | 16px | moderate |
| **Consumer app** (mobile) | **light + dark** (respect system) | 48px thumb-zone | 16px | moderate |

Never use admin-web density (40px) on a touch surface. Never use kiosk
density on admin web. Never use KDS dark theme on any other surface.

## Voice & microcopy

Restaurant-operator language — warm, direct, time-pressured. Never corporate,
cute, or cold.

- **Speak to a cashier at 11am on a busy Saturday, not a designer.**
- **Imperatives over questions.** "Send to kitchen" not "Would you like to send?"
- **Short words.** "Void" not "Invalidate". "Ready" not "Completed".
- **No exclamation points** except in guest-facing success states.
- **Numbers are never spelled out.** "3 items", not "three items".
- **Errors name the action, not the fault.** "Try tapping again" not
  "Input event failed".

### Example microcopy (tagged by surface)

| Surface | Bad | Good |
|---|---|---|
| Terminal | "Your transaction was unsuccessful." | "Card declined. Try another tender." |
| Terminal | "Please confirm you would like to proceed." | "Void this sale?" |
| Terminal / admin | "Item could not be loaded at this time." | "Couldn't load menu. Retry." |
| Terminal | "The system is currently offline." | "Offline. Cash only." |
| Guest web | "Order placed successfully!" | "Order sent — ready in 4 min" |
| Kiosk | "Payment failed." | "Payment failed. Tap for help." |
| Admin | "No records match your query." | "No items yet — create your first." |

## Accessibility — non-negotiable

Every surface hits **WCAG 2.1 AA**. Kiosk additionally hits **ADA Title III**.
Automated axe-core + Lighthouse-CI are merge gates.

- **Color contrast** ≥ 4.5:1 body, ≥ 3:1 large text (18px+ or 14px+ bold).
  Token names already bake this in — use `--color-primary` (orange-700), not
  raw `orange-500` for backgrounds under white text. See tokens.md contrast
  contract table.
- **Primary / danger / success buttons** use the **-700 shade** for backgrounds
  with white text (≥ 4.5:1). The -500 shade is for **fills-with-dark-text**
  (category tiles, KDS ticket bg) only.
- **Never encode state in color alone.** Always icon + text + color. Allergy
  rows have red border AND icon AND "ALLERGY" text.
- **Focus-visible ring** on every interactive element. Default is 2px
  `ring-gray-900` + 2px offset. On warm/dark surfaces, token switches to
  `ring-white` + inset outline. Never remove without replacement.
- **Reduced motion**: every animation uses the `motion-safe:` Tailwind
  variant; under `prefers-reduced-motion: reduce` we fall back to instant
  state change + opacity-only cuts. Enforced at the CSS layer (see tokens.md).
- **`prefers-contrast: more`**: bump muted text from `gray-600` → `gray-900`,
  borders from `gray-200` → `gray-400`, focus ring 2px → 3px. See tokens.md.
- **Touch targets** per surface table above. 8px minimum gap between adjacent
  interactive elements on touch surfaces.
- **No `viewport` user-scalable=no** or `maximum-scale=1`. Violates WCAG 1.4.4.
- **Keyboard-operable** everywhere, including kiosk (earbud-jack tactile-arrow
  mapping — see surfaces.md §Kiosk keyboard map).
- **Screen reader labels** on every icon-only button. Icon-only toggles use
  `aria-pressed` with a stable action label (never both).
- **Live regions** labeled with `aria-live`. Status regions don't re-announce
  on cosmetic re-renders (see tokens.md §Live regions).
- **Kiosk extras** (ADA Title III, see surfaces.md §Kiosk):
  - Tab-order map for 7-button earbud-jack mode (up/down/left/right/select/back/help).
  - Screen-reader output via earbud jack (TTS-mapped aria-live).
  - 90s soft prompt with "Extend session" +90s button (WCAG 2.2.1).
  - Reach range: accessible mode restricts CTAs to lower 40% (15–48").
  - High-contrast toggle, multi-language, voice-input, braille on frame.
  - Attract-loop video: `prefers-reduced-motion` disables autoplay; captions
    for any narrative audio.

## Performance — non-negotiable

Per-surface bundle budgets (initial, gzipped) must not regress:

| Surface | Budget |
|---|---|
| Terminal PWA | ≤ 300 KB |
| Handheld | ≤ 280 KB |
| KDS | ≤ 260 KB (OTel + WebSocket + CRDT floor is ~75KB) |
| Kiosk | ≤ 250 KB |
| Guest web (first page) | ≤ 180 KB |
| Admin web (shell) | ≤ 400 KB |

Interaction budgets: tap → visual feedback < 50ms, add-to-cart < 100ms,
tender submit < 300ms, scanner → item added < 150ms.

CWV on guest mobile 4G: **LCP < 2.5s, INP < 200ms, CLS < 0.1.**
Guest hero image: `fetchpriority="high"`, `<link rel="preload" as="image">`
in head, AVIF → WebP → JPEG fallback.

Search inputs wrap list updates in `startTransition`, debounce network
requests 150ms, use `useDeferredValue` for filters over 100+ items.

KDS grid: 40 tickets at 30fps, 16ms p95 frame budget. Concurrent
`animate-kds-flash` capped at 3 tickets — beyond that, solid border only.

## Anti-patterns — do not ship any of these

1. **Gradients** on buttons, cards, or backgrounds. Solid fills only.
2. **Drop-shadow elevation > 1 layer** on terminal/KDS/kiosk.
3. **Skeuomorphic controls** (fake leather, fake paper, soft shadows).
4. **Decorative illustrations on transactional surfaces** (terminal/KDS/kiosk
   /handheld). Admin empty states may use restrained line illustrations.
5. **Pill-shaped tabs.** Toast uses underline tabs.
6. **Multi-step confirm-to-confirm dialogs.** One modal, one question, one
   primary action.
7. **`window.alert` / `window.confirm`** in app code. Use our `<Dialog>`
   primitive so we get focus trap + keyboard + theming.
8. **Color-only state** (red row = bad; pair with icon + label).
9. **Spinner-only loading > 300ms.** After 300ms use a skeleton with
   `aria-busy="true"`.
10. **Infinite-scroll with no count** on admin tables. Show the total.
11. **Hero-unit carousels** on guest web (kill LCP and CLS).
12. **Breakpoint-less responsive** (guest web must be mobile-first).
13. **Client-side routing without SSR** on guest web.
14. **New font loaded at runtime.** All fonts via `next/font` (Next) or
    `fontsource` + preload (non-Next) with subset.
15. **Raw error strings** shown to users. Wrap in our voice.
16. **`role="list"` on `<ul>`** or `role="listitem"` on `<li>`. Native
    semantics already work; roles can break some screen readers.
17. **Physical-layout-only responsiveness** (`ml`/`pl`). Use logical
    properties (`ms`/`ps`) so RTL locales flip cleanly.
18. **Menu tiles that are all the same color.** Rotate per category (see
    `getCategoryColor` in tokens.md).

## Signature Toast patterns we DO replicate

Beyond the basics, these are the patterns that make a screenshot unmistakably
Toast-flavored:

1. **Open-View menu**: flattened grid, all categories visible at once,
   color-coded columns with sticky category scroll-spy. See components.md
   §Open-View.
2. **Color-per-category tiles**, deterministic by category ID hash.
3. **KDS age-coded tickets** with cool-to-hot ramp (fresh = sky/gray,
   mid = yellow, late = orange, critical = terracotta + flash).
4. **Big bold mono totals** on every surface — the total is the largest
   element on screen at tender.
5. **Inline station-routing badges** on KDS tickets.
6. **Course-fire controls** on KDS (per-station "fire next course" action).
7. **Attract-loop** on kiosk — silent food-photography crossfade, 6–8s
   per image, reduced-motion safe.

## How to use this skill

When writing a new component or reviewing a PR:

1. **Read** [tokens.md](./tokens.md) first. Pick token names, never raw hex.
2. **Look up the component** in [components.md](./components.md). Follow the
   recipe. If the component doesn't exist, propose a new recipe in the same
   shape before writing it.
3. **Verify the surface** in [surfaces.md](./surfaces.md). Kiosk ≠ admin.
4. **Run the a11y checklist**: axe-core passes, focus ring visible, keyboard
   works, reduced-motion respected, color contrast verified with token.
5. **Check perf budget**: bundle size didn't regress; CWV on the affected
   surface is green in Lighthouse-CI; no new LCP blocker.
6. **Review microcopy** against §Voice. If it reads corporate, rewrite.
7. **Scan for anti-patterns** above. If you find one, remove it (don't
   defend it — we've already decided).
