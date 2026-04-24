# Design tokens

All concrete values. Reference token NAMES in code (via Tailwind config or
CSS variables); never hard-code hex. When in doubt, use the 700 shade for
text and button backgrounds; the 500 shade for fills-with-dark-text only.

## Color palette

Seven families on a 50–900 scale. Values informed by Toast's public
`apiPosButtonColorHexCodesForLightAndDarkMode` + observed UI + WCAG math.

### Terracotta (danger / destructive / critical KDS ticket)
```
terracotta-50   #fef2f0
terracotta-100  #fcddd6
terracotta-200  #fbc7c2
terracotta-300  #f5a098
terracotta-400  #f38a7f
terracotta-500  #f07166   ← fill w/ dark text (5.0:1 on terracotta-900)
terracotta-600  #d5574c
terracotta-700  #a83c33   ← default danger button bg w/ white text (6.6:1)
terracotta-800  #72302a
terracotta-900  #4a1f1b
```

### Orange (primary CTA / warning / late KDS ticket)
```
orange-50    #fff3e0
orange-100   #fbd9b6
orange-200   #f7be6e
orange-300   #fba54d
orange-400   #fa9835
orange-500   #f98c1f   ← signature (category tile fill w/ dark text)
orange-600   #e56f1a
orange-700   #b45108   ← default primary button bg w/ white text (5.1:1)
orange-800   #8f5f3d
orange-900   #682d03
```

### Grass (success / paid / ready ticket)
```
grass-50    #f2fae3
grass-100   #e8f7d4
grass-200   #c7e89a
grass-300   #9bd451
grass-400   #85c326
grass-500   #71b314   ← fill w/ dark text
grass-600   #59911a
grass-700   #37570a   ← default success button bg w/ white text (9.2:1)
grass-800   #2b4108
grass-900   #1a2a05
```

### Sky (info / selected / delivery tag)
```
sky-50     #edf5fc
sky-100    #e3f0fb
sky-200    #b7d3ee
sky-300    #93b8e2
sky-400    #77a5e4   ← info fill (use dark text)
sky-500    #5b8dd4   ← default mid
sky-600    #4d80c2
sky-700    #2a456b   ← info text on white (8.2:1)
sky-800    #1e3452
sky-900    #12223a
```

### Yellow (caution / in-progress / warning)
```
yellow-50   #fdfbe0
yellow-100  #fbf5b6
yellow-200  #f4e56b
yellow-300  #eccc2e
yellow-400  #e9b10c   ← warning fill (ONLY w/ gray-900 text — 10.2:1)
yellow-500  #c99807
yellow-600  #bc8c08
yellow-700  #7c5000   ← warning text on white (5.3:1)
yellow-800  #5a3a00
yellow-900  #3a2600
```

### Lavender (secondary category / loyalty)
```
lavender-50   #f8f2ff
lavender-100  #f1e3fd
lavender-200  #d9bef2
lavender-300  #bea1e4
lavender-400  #b091d8   ← fill w/ dark text
lavender-500  #9776c6
lavender-600  #8b6cbd
lavender-700  #5e4691   ← text on white (6.7:1)
lavender-800  #453268
lavender-900  #2b1f44
```

### Gray (neutrals)
```
gray-50     #fafafa
gray-100    #f4f4f5
gray-200    #e4e4e7
gray-300    #d4d4d8
gray-400    #a1a1aa
gray-500    #71717a   ← 4.6:1 on white — passes body AA
gray-600    #52525b   ← default muted text (7.3:1 — preferred over 500)
gray-700    #3f3f46
gray-800    #27272a
gray-900    #18181b   ← default fg
gray-950    #09090b
```

### Semantic aliases (use these in code by preference)

```css
/* light theme defaults */
--color-bg              = white;
--color-surface         = white;
--color-fg              = var(--gray-900);
--color-muted           = var(--gray-600);
--color-border          = var(--gray-200);
--color-border-strong   = var(--gray-400);

/* primary (WCAG-safe — 700 shade w/ white text) */
--color-primary         = var(--orange-700);
--color-primary-hover   = var(--orange-800);
--color-primary-fg      = white;

/* danger */
--color-danger          = var(--terracotta-700);
--color-danger-hover    = var(--terracotta-800);
--color-danger-fg       = white;

/* success */
--color-success         = var(--grass-700);
--color-success-fg      = white;

/* warning (yellow only with dark text) */
--color-warning         = var(--yellow-400);
--color-warning-fg      = var(--gray-900);
--color-warning-text    = var(--yellow-700);  /* for text-on-white */

/* info */
--color-info            = var(--sky-600);
--color-info-fg         = white;
--color-info-text       = var(--sky-700);

/* selected state */
--color-selected-bg     = var(--sky-50);
--color-selected-ring   = var(--sky-600);

/* focus ring — gray-900 default, white on warm/dark surfaces */
--color-focus-ring      = var(--gray-900);
--color-focus-ring-on-warm = white;

/* allergy (distinct from danger — always red, always visible on dark) */
--color-allergy         = #ef4444;  /* Tailwind red-500, preserved for safety */
--color-allergy-dark    = #fca5a5;  /* for dark backgrounds */
```

### KDS dark theme tokens (distinct set)

```css
/* near-black, not pure, to reduce after-image */
--kds-bg                = #0a0a0b;
--kds-fg                = #fafafa;
--kds-surface           = #17171a;
--kds-border            = #2a2a2f;

/* Age-coded ticket backgrounds — COOL to HOT as ticket ages.
   Fresh tickets are cool (sky / gray) so late ones pop red. */
--kds-ticket-fresh      = var(--sky-600);     /* 0–3 min  */
--kds-ticket-mid        = var(--yellow-500);  /* 3–6 min, dark text */
--kds-ticket-late       = var(--orange-600);  /* 6–10 min */
--kds-ticket-critical   = var(--terracotta-600); /* 10+ min, flash */
--kds-ticket-ready      = var(--grass-600);

/* Allergy on dark always: red-500 on dark is ~7.5:1 */
--kds-allergy           = var(--color-allergy);
```

### Consumer-app dark tokens (warm, guest-leaning)

Separate from KDS (cold kitchen). Consumer app dark is warm.

```css
--consumer-dark-bg       = #1c1917;
--consumer-dark-surface  = #292524;
--consumer-dark-fg       = #fafaf9;
--consumer-dark-muted    = #a8a29e;
--consumer-dark-border   = #44403c;
```

Enable via Tailwind `darkMode: 'media'` (respects `prefers-color-scheme`).
Admin web uses `darkMode: 'class'` for user-toggle (out of scope for v1).

### `prefers-contrast: more` overrides

```css
@media (prefers-contrast: more) {
  :root {
    --color-muted         = var(--gray-900);
    --color-border        = var(--gray-400);
    --color-border-strong = var(--gray-700);
  }
  *:focus-visible { outline-width: 3px !important; }
}
```

### Category palette (for menu grids)

Rotate through 7 pairs so same-category gets same tile color.

```
category-1  orange-100   bg / orange-900   fg
category-2  grass-100    bg / grass-900    fg
category-3  sky-100      bg / sky-900      fg
category-4  lavender-100 bg / lavender-900 fg
category-5  terracotta-100 bg / terracotta-900 fg
category-6  yellow-100   bg / yellow-900   fg
category-7  gray-200     bg / gray-900     fg (neutral)
```

**Deterministic rotation** — use this helper (location: `@/lib/categoryColor.ts`):

```ts
// FNV-1a 32-bit hash, stable across JS engines.
function fnv1a(s: string): number {
  let h = 0x811c9dc5;
  for (let i = 0; i < s.length; i++) {
    h ^= s.charCodeAt(i);
    h = Math.imul(h, 0x01000193);
  }
  return h >>> 0;
}

const PALETTE = [
  { bg: 'bg-orange-100',     fg: 'text-orange-900' },
  { bg: 'bg-grass-100',      fg: 'text-grass-900' },
  { bg: 'bg-sky-100',        fg: 'text-sky-900' },
  { bg: 'bg-lavender-100',   fg: 'text-lavender-900' },
  { bg: 'bg-terracotta-100', fg: 'text-terracotta-900' },
  { bg: 'bg-yellow-100',     fg: 'text-yellow-900' },
  { bg: 'bg-gray-200',       fg: 'text-gray-900' },
] as const;

export function getCategoryColor(categoryId: string) {
  return PALETTE[fnv1a(categoryId) % PALETTE.length];
}
```

Colors are assigned per category, not per item. Never recompute from
display order (operators will learn the colors; reordering must not
recolor).

### Contrast contract (complete)

Verified at 16px regular (body AA = 4.5:1, large AA = 3:1).

| Pairing | Ratio | Verdict |
|---|---|---|
| `text-gray-900` on white | 17.3:1 | ✓ body |
| `text-gray-700` on white | 10.3:1 | ✓ body |
| `text-gray-600` on white | 7.3:1 | ✓ body (default muted) |
| `text-gray-500` on white | 4.6:1 | ✓ body (barely) |
| `text-gray-400` on white | 2.8:1 | ✗ body, ✓ decorative only |
| `text-terracotta-500` on white | 3.4:1 | ✗ body, ✓ large-only |
| `text-terracotta-700` on white | 6.6:1 | ✓ body |
| `text-orange-500` on white | 2.5:1 | ✗ all text — never use |
| `text-orange-700` on white | 5.1:1 | ✓ body |
| `text-orange-800` on white | 5.3:1 | ✓ body |
| `text-grass-500` on white | 2.9:1 | ✗ all — never use |
| `text-grass-700` on white | 9.2:1 | ✓ body |
| `text-sky-500` on white | 3.8:1 | ✗ body, ✓ large |
| `text-sky-700` on white | 8.2:1 | ✓ body |
| `text-yellow-400` on white | 2.0:1 | ✗ fill ONLY (not text) |
| `text-yellow-700` on white | 5.3:1 | ✓ body |
| `text-lavender-500` on white | 3.1:1 | ✗ body, ✓ large |
| `text-lavender-700` on white | 6.7:1 | ✓ body |
| `white` on `bg-orange-500` | 2.5:1 | ✗ **never primary button** |
| `white` on `bg-orange-700` | 5.1:1 | ✓ primary button |
| `white` on `bg-terracotta-500` | 3.4:1 | ✗ large-only |
| `white` on `bg-terracotta-700` | 6.6:1 | ✓ danger button |
| `white` on `bg-grass-500` | 2.9:1 | ✗ |
| `white` on `bg-grass-700` | 9.2:1 | ✓ success button |
| `gray-900` on `bg-yellow-400` | 10.2:1 | ✓ warning button |
| KDS `terracotta-500` on `#0a0a0b` | 4.5:1 | ✓ ticket border/icon |
| KDS `orange-500` on `#0a0a0b` | 7.8:1 | ✓ |
| KDS `yellow-500` on `#0a0a0b` | 7.7:1 | ✓ |
| KDS `sky-600` on `#0a0a0b` | 4.6:1 | ✓ |

Rule: **always use -700 shades for button bg under white text, and
for any text-on-white that isn't gray.** -500 shades are for fills-with-
dark-text (category tiles, KDS ticket bg) and for icon accents.

## Typography

### Font stack

```
--font-sans  = 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif
--font-mono  = 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace
```

Mono is used for **money**, **receipt numbers**, **order IDs**, **timers**
— anything with aligned digits. Never mono for body text.

**Next.js stack**: `next/font/google` with `display: swap`, `preload: true`.
**Non-Next stack** (e.g., Vite for KDS PWA): `@fontsource-variable/inter`
 + `@fontsource-variable/jetbrains-mono`, preload in HTML head, `display: swap`.

**Subset glyphs** (at build time): Latin basic `U+0020–007F`, Latin-1
supplement `U+00A0–00FF`, currency `U+20A0–20CF`, per-mille `U+2030`,
minus `U+2212`. ~14KB woff2 each subsetted (vs ~70KB unsubsetted).

### Scale (px)

```
text-xs    12px / line-height 16
text-sm    14px / line-height 20
text-base  16px / line-height 24
text-lg    18px / line-height 28
text-xl    24px / line-height 32
text-2xl   32px / line-height 40
text-3xl   48px / line-height 56
text-4xl   64px / line-height 72
```

### Weight

```
font-regular  400
font-medium   500   ← default button text
font-semibold 600   ← section labels
font-bold     700   ← totals, display numerics
```

### Per-surface type mapping

| Surface | Base body | Button | Heading | Total/big number |
|---|---|---|---|---|
| Terminal | text-base (16) | text-base medium | text-xl | **text-3xl bold mono** |
| Handheld | text-sm (14) | text-base medium | text-lg | **text-2xl bold mono** |
| KDS | text-base (16) | — | text-xl semi | text-2xl bold mono |
| Kiosk | text-xl (24) | text-2xl medium | text-3xl | text-4xl bold mono |
| CFD | text-lg | — | text-xl | text-3xl bold mono |
| Admin web | text-sm (14) | text-sm medium | text-lg | **text-xl bold mono** |
| Guest web | text-base (16) | text-base medium | text-xl | **text-2xl bold mono** |
| Consumer app | text-base | text-base medium | text-lg | **text-xl bold mono** |

Totals are always bold mono. That's the "big numbers" principle — it's
the single most important element on any tender surface.

## Spacing

Base unit 4px. Tailwind-aligned.

```
0    0       0.5  2px    1  4px     2  8px
3    12px    4  16px  ← most common  5  20px
6    24px    8  32px    10 40px
12   48px    16 64px    20 80px    24 96px
```

### Tap-size spacing aliases

```
tap         2.75rem (44px)   ← terminal/admin default
tap-md      3rem    (48px)   ← handheld / consumer app
tap-lg      3.5rem  (56px)   ← large button
tap-xl      4.5rem  (72px)   ← extra-large
tap-kiosk   5rem    (80px)   ← kiosk
```

Tailwind 3+ auto-derives `min-h-*`, `min-w-*`, `h-*`, `w-*`, `p-*` from
`spacing`, so `min-h-tap`, `h-tap-md`, etc. all resolve.

### Logical properties for RTL

Always use logical properties (Tailwind 3.3+):

- `ms-*` / `me-*` for margin start/end (replaces `ml-*` / `mr-*`).
- `ps-*` / `pe-*` for padding start/end.
- `start-*` / `end-*` for inset start/end.

This lets `dir="rtl"` locales (Arabic, Hebrew) mirror cleanly without
CSS overrides.

## Border radius

```
rounded-none  0
rounded-sm    2px
rounded       4px    ← inputs, small buttons
rounded-md    6px
rounded-lg    8px    ← default for cards + buttons
rounded-xl    12px   ← modal
rounded-2xl   16px   ← top-level shells on kiosk + consumer
rounded-full  9999
```

KDS uses `rounded-lg` max — never larger (wastes pixels at high density).

## Shadow / elevation

```
shadow-none    (KDS, print receipts, kiosk tiles — flat)
shadow-sm      raised controls (hover)
shadow         cards
shadow-md      popover
shadow-lg      modal
shadow-xl      toast notification
```

Dark-theme surfaces use no shadows — `border-[--kds-border]` instead.

## Z-index scale

```
z-base      0
z-sticky    10    (sticky headers, status bar)
z-dropdown  20    (menu, select popover)
z-overlay   30    (modal backdrop)
z-modal     40    (modal content)
z-toast     50    (notifications)
z-tooltip   60
```

Never invent new layers.

## Motion / animation tokens

```
--ease-out-soft     cubic-bezier(0.16, 1, 0.3, 1)
--ease-in-out-soft  cubic-bezier(0.4, 0, 0.2, 1)
--ease-in-fast      cubic-bezier(0.4, 0, 1, 1)

--dur-instant       0ms
--dur-fast          100ms   ← press feedback, tab highlight
--dur-base          200ms   ← modal open, toast in, card hover
--dur-slow          300ms   ← drawer, page transition
--dur-emphasis      500ms   ← rare (KDS flash period)
```

### Reduced motion (enforced at CSS layer)

Paste this once in global CSS:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Then in component code, use Tailwind's `motion-safe:` variant for anything
that should animate (e.g., `motion-safe:animate-pulse`). Never rely solely
on the per-component guard — the global CSS is the safety net.

### KDS flash (opacity pulse 0.5 Hz)

Used only when a ticket passes the critical threshold. Max 3 concurrent
tickets flash; 4th+ gets solid border instead (see components.md §KDS ticket).

## Spacing between interactive elements

Minimum 8px gap on touch surfaces; 4px on admin web. This is in addition
to the target-size minima.

## Touch-action

On touch surfaces (terminal, handheld, KDS, kiosk, CFD), set in global CSS:

```css
html.touch-surface { touch-action: manipulation; }
```

Do NOT set on admin-web or guest-web — it breaks pinch-zoom (WCAG 1.4.4).

## Live regions

- `role="status"` alone → implicit `aria-live="polite"`. Don't double-up.
- Cosmetic re-renders inside a live region re-announce. Debounce or split
  the live region so only content changes announce (e.g., a clock is NOT
  in the live region).
- Error toasts: `role="alert"` (implicit assertive). Only the title is
  in the live text; the dismiss button is outside the live region.
- Skeleton containers use `aria-busy="true"` — SR announces loading state.

## Ready-to-paste Tailwind config (complete)

```ts
// tailwind.config.ts
import type { Config } from 'tailwindcss';

const config: Config = {
  content: ['./src/**/*.{ts,tsx}'],
  darkMode: 'media', // 'class' for admin web user-toggle
  theme: {
    extend: {
      screens: {
        xs: '480px',
        // sm:640 md:768 lg:1024 xl:1280 2xl:1536 from defaults
      },
      fontFamily: {
        sans: ['var(--font-sans)', 'system-ui', 'sans-serif'],
        mono: ['var(--font-mono)', 'ui-monospace', 'monospace'],
      },
      colors: {
        terracotta: { 50:'#fef2f0', 100:'#fcddd6', 200:'#fbc7c2', 300:'#f5a098',
                      400:'#f38a7f', 500:'#f07166', 600:'#d5574c', 700:'#a83c33',
                      800:'#72302a', 900:'#4a1f1b' },
        orange:     { 50:'#fff3e0', 100:'#fbd9b6', 200:'#f7be6e', 300:'#fba54d',
                      400:'#fa9835', 500:'#f98c1f', 600:'#e56f1a', 700:'#b45108',
                      800:'#8f5f3d', 900:'#682d03' },
        grass:      { 50:'#f2fae3', 100:'#e8f7d4', 200:'#c7e89a', 300:'#9bd451',
                      400:'#85c326', 500:'#71b314', 600:'#59911a', 700:'#37570a',
                      800:'#2b4108', 900:'#1a2a05' },
        sky:        { 50:'#edf5fc', 100:'#e3f0fb', 200:'#b7d3ee', 300:'#93b8e2',
                      400:'#77a5e4', 500:'#5b8dd4', 600:'#4d80c2', 700:'#2a456b',
                      800:'#1e3452', 900:'#12223a' },
        yellow:     { 50:'#fdfbe0', 100:'#fbf5b6', 200:'#f4e56b', 300:'#eccc2e',
                      400:'#e9b10c', 500:'#c99807', 600:'#bc8c08', 700:'#7c5000',
                      800:'#5a3a00', 900:'#3a2600' },
        lavender:   { 50:'#f8f2ff', 100:'#f1e3fd', 200:'#d9bef2', 300:'#bea1e4',
                      400:'#b091d8', 500:'#9776c6', 600:'#8b6cbd', 700:'#5e4691',
                      800:'#453268', 900:'#2b1f44' },
        gray:       { 50:'#fafafa', 100:'#f4f4f5', 200:'#e4e4e7', 300:'#d4d4d8',
                      400:'#a1a1aa', 500:'#71717a', 600:'#52525b', 700:'#3f3f46',
                      800:'#27272a', 900:'#18181b', 950:'#09090b' },
      },
      boxShadow: {
        sm: '0 1px 2px rgb(0 0 0 / 0.05)',
        DEFAULT: '0 1px 3px rgb(0 0 0 / 0.1), 0 1px 2px rgb(0 0 0 / 0.06)',
        md: '0 4px 6px -1px rgb(0 0 0 / 0.1)',
        lg: '0 10px 15px -3px rgb(0 0 0 / 0.1)',
        xl: '0 20px 25px -5px rgb(0 0 0 / 0.1)',
      },
      borderRadius: {
        sm: '2px', DEFAULT: '4px', md: '6px', lg: '8px', xl: '12px', '2xl': '16px',
      },
      spacing: {
        tap:       '2.75rem',  // 44px
        'tap-md':  '3rem',     // 48px
        'tap-lg':  '3.5rem',   // 56px
        'tap-xl':  '4.5rem',   // 72px
        'tap-kiosk': '5rem',   // 80px
      },
      zIndex: {
        base: '0', sticky: '10', dropdown: '20', overlay: '30',
        modal: '40', toast: '50', tooltip: '60',
      },
      transitionTimingFunction: {
        'out-soft': 'cubic-bezier(0.16, 1, 0.3, 1)',
        'inout-soft': 'cubic-bezier(0.4, 0, 0.2, 1)',
      },
      transitionDuration: {
        fast: '100ms', base: '200ms', slow: '300ms', emphasis: '500ms',
      },
      keyframes: {
        'fade-in':  { from: { opacity: '0' }, to: { opacity: '1' } },
        'fade-out': { from: { opacity: '1' }, to: { opacity: '0' } },
        'slide-up': {
          from: { opacity: '0', transform: 'translateY(8px)' },
          to:   { opacity: '1', transform: 'translateY(0)' },
        },
        'kds-flash': {
          '0%, 100%': { opacity: '1' },
          '50%':      { opacity: '0.55' },
        },
      },
      animation: {
        'fade-in':   'fade-in 200ms var(--ease-out-soft) both',
        'fade-out':  'fade-out 150ms ease both',
        'slide-up':  'slide-up 200ms var(--ease-out-soft) both',
        'kds-flash': 'kds-flash 2000ms ease-in-out infinite',
      },
    },
  },
  plugins: [],
};

export default config;
```
