# Per-surface adaptation matrix

Seven surfaces, each with distinct density, target size, theme, and
constraints. Don't copy a terminal pattern to a kiosk or vice versa.
Use this matrix before picking token sizes.

## Surface matrix

| Axis | Terminal | Handheld | KDS | Kiosk | CFD | Admin web | Guest web | Consumer app |
|---|---|---|---|---|---|---|---|---|
| **Form factor** | 14–15" landscape | 6.5" portrait | 22"+ landscape | 22–27" landscape | 8–10" landscape | desktop/laptop | responsive | mobile portrait |
| **Theme** | light | light | **dark only** | light | light | light (dark opt-in) | light | **light + dark** respect system |
| **Tap min** | 44px | 48px | 64px / bump bar | 64–80px | n/a | 40px | 48 mob / 40 desk | 48px thumb-zone |
| **Base body** | 16px | 14px | 16px | **24px** | 18–32px | 14px | 16px | 16px |
| **Density** | moderate | tight | very tight | spacious | spacious | dense | moderate | moderate |
| **Radius** | `lg` | `lg` | `lg` max | `2xl` | `lg` | `lg` | `lg`/`2xl` | `2xl` |
| **Shadows** | minimal | minimal | **none** | none (flat) | none | default | default | default |
| **Primary input** | touch | touch 1-handed | touch + bump bar | touch only | none | mouse+kbd | touch+mouse | touch |
| **Motion budget** | press + base | `fast` only | KDS flash only (capped) | `base` fade | `base` cross-fade | `base` | `base` + page | `base` spring |
| **Layout max-w** | full | full | full grid | full centered | full | 1440 content | 1200 content | device |
| **Navigation** | side-rail + status bar | bottom tabs | none (grid) | linear stepper | none | sidebar + top | top nav + footer | bottom tabs |
| **Destructive** | mgr PIN + modal | PIN + modal + hold | — | cashier escalation | — | modal | modal | modal |
| **Offline ind.** | status + banner | corner badge | banner top-right | full overlay | small badge | toast + banner | toast (cart saved) | corner badge |
| **Loading > 300ms** | skeleton; optimistic local | spinner during pay | skeleton grid | large skeleton | spinner + "Processing" | skeleton tables | skeleton menu | native spinner |
| **Empty** | "scan or tap" | "no recent orders" | "station clear" | "menu updating" | "order being prepared" | "no X yet — create first" | "no restaurants nearby" | "no favorites" |
| **Error** | "Card declined. Try another tender." | "Card declined." | (red crit tile) | "Payment failed. Tap for help." | "Cashier will assist." | red toast + code under Details | "Card declined." | "Payment failed. Tap to retry." |
| **A11y floor** | internal (AA) | internal (AA) | WCAG AA + color-blind pair | **ADA Title III** | passive | **WCAG 2.1 AA** | **WCAG 2.1 AA** | **WCAG 2.1 AA** |
| **Perf (gz)** | 300 KB | 280 KB | 260 KB | 250 KB | n/a | 400 KB shell | 180 KB first | native |

---

## Terminal (14–15" landscape)

**Layout** — three columns:

```
┌──────────────────────────────────────────────────────────────────────┐
│  status bar (h-12, fixed)                                            │
├──────────┬────────────────────────────────────┬─────────────────────┤
│  side-   │  menu grid (Open-View flattened)   │   cart / tender     │
│  rail    │  or category-step grid             │   panel (w-88)      │
│  (w-56)  │                                    │                     │
├──────────┴────────────────────────────────────┴─────────────────────┤
│  action strip (hold · stay · send · print · tender)  (h-16)         │
└──────────────────────────────────────────────────────────────────────┘
```

- Side-rail: category tabs + service-area switcher.
- Menu grid: 4×4 default on 14", 5×5 on 15". Open-View flattened by default
  (see components.md §Open-View menu).
- Cart panel always visible (right). Don't hide behind a tab.
- Action strip: the primary path to close a sale.

**Quirks**:
- Full-screen modals only for major dialogs (tender, void). Inline popovers
  for small interactions.
- Do not auto-scroll cart on add (operator needs visual continuity).
- Modifier sheet: right-anchored sheet, not centered modal.

---

## Handheld (6.5" portrait)

```
┌─────────────────────────────────┐
│  compact check header (h-12)    │
├─────────────────────────────────┤
│  content: menu grid 2-col       │
│  or cart list                   │
├─────────────────────────────────┤
│  bottom nav (h-16)              │
└─────────────────────────────────┘
```

- Bottom-nav: Menu · Cart · Tender · More.
- Primary actions in thumb-zone (lower 40%).
- Destructive actions → manager PIN OR hold-to-activate 1500ms.
- Landscape dock → KDS-like ticket view.

**Quirks**:
- No hover states.
- Barcode / card-reader events must not require focus on an input.
- Overscroll bounce off on iOS.

---

## KDS (22"+ landscape)

**Layout** — ticket grid:

```
┌──────────────────────────────────────────────────────────────────────┐
│  station bar (h-12, dark — station name · connection · shift)        │
├──────────────────────────────────────────────────────────────────────┤
│  course-fire bar (optional, per station)                             │
├──────────────────────────────────────────────────────────────────────┤
│  ticket grid — auto-column, 4–8 tickets visible                      │
│  each ticket age-coded: cool→hot as it ages                          │
│  bump bar: numbered 1–N (mirror in tile footer)                      │
└──────────────────────────────────────────────────────────────────────┘
```

- **Dark theme always** — no toggle.
- Tickets stay visible until bumped; oldest on left (reading order LTR;
  oldest on right in RTL).
- **Age coloring** per tokens.md KDS palette. Fresh = sky. Critical = terracotta.
  Never invert — operators rely on "red = late."
- Allergy items: `border-s-4 border-[--kds-allergy]` + icon + "ALLERGY" text.
- Bump bar keyboard shortcut: digit 1–9 picks ticket; double-press bumps.
- `animate-kds-flash` on critical tickets; **cap to 3 concurrent flashes** —
  4th+ uses solid border instead.

**Quirks**:
- No hover — operators 4 ft away.
- Audio alerts (debounce 500ms): new, ready, change.
- Body text never below `text-base` (16 px).
- Never show > 8 tickets simultaneously — paginate.

---

## Kiosk (22–27" landscape)

**Linear stepper** flow:

```
Attract loop → Order type (dine-in / to-go) → Category → Menu → Item detail
  → Modifiers → Cart review → Tip → Pay → Receipt option → Thank-you
```

- **Big text.** Default body 24px; buttons 28–32px.
- **Tap targets ≥ 64px**; category buttons ≥ 80px.
- **Back button always present**, top-start, `text-xl`.
- **Session timing** (WCAG 2.2.1):
  - 90s soft prompt: "Are you still there?" with **"Extend 90s" button**.
  - 120s total → reset to attract loop; offer 10s "Cancel?" prompt before clearing cart.
- **Food images prominent** on item detail; AVIF → WebP → JPEG fallback.
- **Age gate** (alcohol): camera ID scan → manual DOB → cashier escalation.
- **Accessibility panel** toggle (top corner): enlarges type, raises contrast,
  switches to **low-reach layout** (wheelchair — all CTAs in lower 40% of
  screen, within 15–48" reach per ADA §309.3).

**Quirks**:
- Never an unexpected modal (breaks linear flow).
- **ADA Title III** compliance is legally required.
- Attract-loop autoplay **disabled** under `prefers-reduced-motion`;
  replaced with static poster. Captions for any narrative audio.
- Idle reset must cancel any cart in progress with 10s confirmation.

### Kiosk keyboard map (earbud-jack tactile mode)

7-button interface mapped to standard KeyboardEvent codes:

| Button | Key | Action |
|---|---|---|
| Up    | `ArrowUp`    | Previous item / tab up |
| Down  | `ArrowDown`  | Next item / tab down |
| Left  | `ArrowLeft`  | Previous category / back step |
| Right | `ArrowRight` | Next category / forward step |
| Select | `Enter` / `Space` | Activate focused control |
| Back  | `Escape`     | Back one step |
| Help  | `F1` / `?`   | Opens voice-guided help with "Restart", "Speak to staff" |

Voice output: every action triggers a TTS read of the focused element's
accessible name via earbud jack. Implemented with Web Speech API or an
external JAWS-for-Kiosk-compatible layer.

---

## Customer-facing display (CFD, 8–10")

Passive. Mirrors the active terminal's cart. Never interactive.

```
┌─────────────────────────────────┐
│  Restaurant logo / name         │
├─────────────────────────────────┤
│  Items list                     │
│   - espresso        $3.50       │
│   - latte           $4.75       │
├─────────────────────────────────┤
│  Subtotal           $8.25       │
│  Tax                $0.68       │
│  Total            $ 8.93        │  ← big mono
├─────────────────────────────────┤
│  "Insert card to pay"           │
└─────────────────────────────────┘
```

- Total is the focal point — `text-3xl` bold mono.
- Privacy: card-entry frames blank the CFD (never show card digits).
- `<main role="status" aria-live="polite">` so it's discoverable; only the
  total + status line are live — items list updates do not announce (too chatty).

---

## Admin web (desktop)

**Layout** — sidebar + content:

```
┌────────┬─────────────────────────────────────────────────────────┐
│  logo  │  page header: title + actions                            │
│  nav   ├─────────────────────────────────────────────────────────┤
│  (w-64)│  content: dense tables / forms / dashboards             │
└────────┴─────────────────────────────────────────────────────────┘
```

- Content max-width 1440px centered on wide screens.
- Tables: virtualized, cursor-paginated, inline bulk actions.
- Forms: labels above; save button sticky at bottom on long forms.
- Modals for create/edit; side-drawer for quick-view.
- **Command palette** (⌘K / Ctrl+K): every mutation accessible.
- **Keyboard shortcuts**: `?` shows map; `n` new, `/` search, `g d` go dashboard.
- **Dark mode** is a user toggle (`darkMode: 'class'`), not default.

**Quirks**:
- Never use kiosk-sized type here. Dense on purpose.
- Bulk-edit requires dry-run preview + 5-min undo.
- Empty states on admin may use restrained line illustrations.

---

## Guest web (responsive, mobile-first)

**Breakpoints** (token `screens` in tokens.md):

```
(base)   < 480px   phone portrait (mobile-first default)
xs       480px     phone landscape
sm       640px     small tablet
md       768px     tablet portrait
lg       1024px    desktop
xl       1280px    wide desktop
```

**Patterns**:
- Hero section per location (name, hours, address, order-now CTA).
- Menu: category chip row + grid of item cards.
- Item-detail: bottom-sheet on mobile, centered modal on desktop.
- Checkout: one-page with sticky summary on desktop; stepper on mobile.
- Order status: auto-refreshing progress tracker + SMS option.

**Perf rules**:
- LCP candidate is hero location image or menu-grid hero — prioritize:
  ```html
  <link rel="preload" as="image" href="…" fetchpriority="high"
        imagesrcset="… 320w, … 640w, … 1024w">
  <img fetchpriority="high" decoding="async" sizes="…">
  ```
- Fonts via `next/font`, preload, swap, subset.
- First-party analytics only, ≤ 20 KB.
- No carousels on first paint (CLS killer).
- AVIF → WebP → JPEG via `<picture>` or Next `Image` component.

---

## Consumer app (native mobile)

**Layout** — bottom tabs:

```
┌─────────────────────────────────┐
│  sticky header (safe-area)      │
├─────────────────────────────────┤
│  screen content                 │
├─────────────────────────────────┤
│  tab bar                        │
│  Home · Orders · Account · Scan │
└─────────────────────────────────┘
```

- **Respect OS theme** (`prefers-color-scheme`); dark mode mandatory using
  consumer-dark tokens from tokens.md.
- Thumb-zone: primary actions lower 40%.
- Haptic feedback on tender confirm, order received. Suppressed under
  reduced-motion.
- Apple Wallet / Google Wallet for loyalty and gift cards.
- Push: PII-safe (reference token, not guest name).
- Offline drafts persist locally; sync on reconnect with conflict UI.
- Biometric unlock for saved-card transactions.

**Quirks**:
- No nested full-screen modals.
- iOS safe-areas honored (notch, home indicator).
- Android back-button: back in history, not close app.

---

## Right-to-left (RTL)

The guest web, consumer app, kiosk, and CFD must flip under `dir="rtl"`
for Arabic, Hebrew, Farsi, Urdu locales.

Terminal, handheld, KDS, and admin web may ship LTR-only for v1 but
component primitives must use logical properties (`ms-*`, `ps-*`,
`start-*`, `end-*`) so the later flip is a theme change, not a refactor.

Icon-only buttons whose glyphs imply direction (arrows, chevrons, back/
forward) need an RTL-aware variant (flip horizontally or swap).

---

## Cross-surface: when in doubt

1. **Check the tap-min and base-body in the matrix above.** Most common mistake.
2. **Is this the only surface?** No — someone will port this.
3. **Dark mode required?** KDS always, consumer app respect-system. Others: light.
4. **Focus management?** Always. Modal traps, menus close on ESC, toasts
   don't steal focus.
5. **Keyboard-operable alone?** If not, not shippable.
6. **Logical properties?** `ms-*` / `ps-*`, not `ml-*` / `pl-*`.
7. **Motion-safe variants?** Every animation needs `motion-safe:` gate.
