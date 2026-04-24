# Component recipes

Reference for every primitive. All examples assume Tailwind 3+ and React,
but rules translate. Use token names — never raw hex.

## Preamble — what this skill assumes

- **Styling**: Tailwind 3.3+ (logical properties), config in `tokens.md`.
- **Primitives**: Radix UI (`@radix-ui/react-*`) wrapped in shadcn-style
  components under `@/components/ui/*`. Do not substitute Ark / Headless
  UI / Mantine — mixing primitives breaks focus-trap and theming invariants.
  Install: `npm i @radix-ui/react-dialog @radix-ui/react-tabs
  @radix-ui/react-select @radix-ui/react-tooltip @radix-ui/react-popover
  @radix-ui/react-scroll-area @radix-ui/react-focus-scope @radix-ui/react-toast`.
- **Icons**: `lucide-react`. We re-export under canonical names at
  `@/components/icons.tsx` so components import `<TrashIcon />` (actual
  lucide name `Trash2`), `<AllergyIcon />` (custom glyph), `<BackspaceIcon />`
  (lucide `Delete`), `<AlertIcon />` (lucide `AlertTriangle`), `<ScanIcon />`
  (lucide `ScanLine`), `<MenuIcon />` (lucide `Menu`), `<CloudOffIcon />`
  (lucide `CloudOff`), `<XIcon />` (lucide `X`).
- **`cn()`**: `@/lib/cn.ts` → `twMerge(clsx(...))`. Import as
  `import { cn } from '@/lib/cn'`.
- **Money**: `Money = { amount: bigint; currency: string; exponent: number }`
  from `@/domain/money`. Format via `formatMoney(m: Money, locale?): string`.
- **Motion gating**: Tailwind `motion-safe:` variant for all animation
  classes, AND the global reduced-motion stylesheet in tokens.md §Motion
  is the safety net.
- **Utilities assumed**: `useMediaQuery`, `useHoldToActivate`, `useIsMounted`
  at `@/lib/hooks`. If missing, build them before the first component that
  needs them.

---

## Button

**Variants**: primary · secondary · danger · success · ghost
**Sizes**: sm (36px, admin only) · md (44px, default) · lg (56px) · xl (72px) · kiosk (80px)

### Size classes

```ts
const BUTTON_SIZE = {
  sm:    'h-9 px-3 text-sm',
  md:    'min-h-tap     px-4 text-base',
  lg:    'min-h-tap-lg  px-5 text-base',
  xl:    'min-h-tap-xl  px-6 text-xl',
  kiosk: 'min-h-tap-kiosk px-8 text-2xl',
} as const;
```

### Variant classes (use -700 shades for bg + white fg → WCAG-safe)

```ts
const BUTTON_VARIANT = {
  primary:
    'bg-orange-700 text-white hover:bg-orange-800 active:bg-orange-900',
  secondary:
    'bg-white text-gray-900 border border-gray-200 hover:bg-gray-50',
  danger:
    'bg-terracotta-700 text-white hover:bg-terracotta-800',
  success:
    'bg-grass-700 text-white hover:bg-grass-800',
  ghost:
    'bg-transparent text-gray-900 hover:bg-gray-100',
} as const;
```

### Base (shared)

```ts
const BUTTON_BASE =
  'inline-flex items-center justify-center gap-2 rounded-lg font-medium ' +
  'transition-colors duration-fast ' +
  'motion-safe:active:scale-[0.98] ' +  // scale disabled under reduced-motion
  'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 ' +
  'focus-visible:ring-[var(--color-focus-ring)] ' +
  'disabled:opacity-50 disabled:pointer-events-none';
```

On warm backgrounds (e.g., a primary button nested in a colored tile),
set `--color-focus-ring: white` on the parent so the ring stays visible.

### Full component

```tsx
export function Button({ variant='primary', size='md', className, ...props }: ButtonProps) {
  return (
    <button
      className={cn(BUTTON_BASE, BUTTON_VARIANT[variant], BUTTON_SIZE[size], className)}
      type={props.type ?? 'button'}
      {...props}
    />
  );
}
```

### Icon-only button

Same padding; `aria-label` required. Stable label + `aria-pressed` for
toggles (never both label-swap and aria-pressed):

```tsx
<button
  aria-label="Mute"
  aria-pressed={muted}
  className={cn(BUTTON_BASE, BUTTON_VARIANT.ghost, 'h-tap w-tap p-0 rounded-full')}
  onClick={toggle}
>
  {muted ? <VolumeXIcon className="h-5 w-5" /> : <Volume2Icon className="h-5 w-5" />}
</button>
```

### Hold-to-activate (destructive)

For void / refund / comp on terminal. Press-and-hold 1500ms with visual
progress ring.

```tsx
const { bind, progress, active } = useHoldToActivate(onVoid, 1500);
return (
  <button
    {...bind}
    aria-label="Void sale"
    aria-description="Press and hold for 1.5 seconds to confirm void"
    className={cn(BUTTON_BASE, BUTTON_VARIANT.danger, BUTTON_SIZE.lg, 'relative')}
  >
    Void (hold)
    <span
      aria-hidden
      className="absolute inset-0 rounded-lg ring-4 ring-white/60"
      style={{ clipPath: `inset(0 ${100 - progress * 100}% 0 0)` }}
    />
  </button>
);
```

Alternate single-activation path for motor-impaired users: same action
routed through a dialog with a plain confirm button, available from the
same spot via a menu (never hide it).

---

## Input / Select / Textarea

Label above, error below, `aria-invalid` wired up.

```tsx
<label className="block">
  <span className="block text-sm font-medium text-gray-900 mb-1">
    Email <span className="text-terracotta-700" aria-hidden>*</span>
    <span className="sr-only">required</span>
  </span>
  <input
    type="email"
    inputMode="email"
    className={cn(
      'block w-full rounded-lg px-3 min-h-tap text-base text-gray-900',
      'border border-gray-200 placeholder:text-gray-400',
      'focus:outline-none focus:ring-2 focus:ring-orange-700 focus:border-orange-700',
      'disabled:bg-gray-50 disabled:text-gray-500',
      'aria-[invalid=true]:border-terracotta-700 aria-[invalid=true]:ring-terracotta-700'
    )}
    aria-invalid={!!error}
    aria-describedby={error ? 'email-error' : undefined}
  />
  {error && <p id="email-error" className="mt-1 text-sm text-terracotta-700">{error}</p>}
</label>
```

Per-surface height: terminal `min-h-tap` (44px), handheld `min-h-tap-md`
(48px), kiosk `min-h-tap-kiosk` (80px), admin `h-9` (36px acceptable
under mouse).

**Numeric money entry**: `inputMode="decimal"`, `pattern="[0-9]*\.?[0-9]*"`,
mono font, right-align, fast-cash button row.

**Search input (INP-safe)**:
```tsx
const [q, setQ] = useState('');
const deferredQ = useDeferredValue(q);
// startTransition on list updates; debounce network 150ms
```

---

## Card

```tsx
<div className="rounded-lg bg-white border border-gray-200 shadow-sm p-4
                dark:bg-consumer-dark-surface dark:border-consumer-dark-border">
  {children}
</div>
```

Interactive: add `motion-safe:hover:shadow-md transition-shadow duration-fast cursor-pointer`.
KDS variant: no shadow, `border-[--kds-border]` on `bg-[--kds-surface]`.

---

## Dialog / Modal — responsive by surface

```tsx
export function Dialog({
  surface, title, description, children, onClose,
}: DialogProps) {
  return (
    <RDialog.Root open onOpenChange={(o) => !o && onClose()}>
      <RDialog.Portal>
        <RDialog.Overlay
          className="fixed inset-0 z-overlay bg-black/40
                     motion-safe:data-[state=open]:animate-fade-in"
        />
        <RDialog.Content
          onOpenAutoFocus={(e) => {
            // Prefer first input > first primary button; skip Radix's default.
            e.preventDefault();
            const target = document.querySelector<HTMLElement>(
              '[data-autofocus], input, [data-primary-button]'
            );
            target?.focus();
          }}
          className={cn(
            'fixed z-modal bg-white focus:outline-none',
            'motion-safe:data-[state=open]:animate-fade-in',
            // surface-responsive panel:
            surface === 'kiosk' || surface === 'terminal'
              ? 'inset-0 w-screen h-screen rounded-none p-8'
              : surface === 'mobile'
              ? 'inset-x-0 bottom-0 rounded-t-2xl p-6 motion-safe:data-[state=open]:animate-slide-up'
              : 'left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 ' +
                'w-full max-w-lg rounded-xl shadow-lg p-6'
          )}
        >
          <RDialog.Title className="text-xl font-semibold">{title}</RDialog.Title>
          {description && (
            <RDialog.Description className="mt-2 text-gray-600">
              {description}
            </RDialog.Description>
          )}
          <div className="mt-6">{children}</div>
        </RDialog.Content>
      </RDialog.Portal>
    </RDialog.Root>
  );
}
```

Rules:
- Focus trap (Radix handles).
- ESC closes.
- Return focus to trigger on close (Radix handles).
- Backdrop click dismisses only for non-destructive.
- **Never** `window.confirm` / `window.alert`.

---

## Menu grid tile — color rotates per category

```tsx
import { getCategoryColor } from '@/lib/categoryColor';

export function MenuTile({ item, categoryId, onAdd, eighty_sixed }: Props) {
  const { bg, fg } = getCategoryColor(categoryId);
  return (
    <button
      onClick={() => !eighty_sixed && onAdd(item)}
      disabled={eighty_sixed}
      aria-label={`Add ${item.name}, ${formatMoney(item.price)}`}
      aria-disabled={eighty_sixed || undefined}
      className={cn(
        'group relative flex flex-col justify-between items-start',
        'aspect-square rounded-lg p-3 text-start',
        bg, fg,
        'motion-safe:transition-all motion-safe:duration-fast',
        'motion-safe:active:scale-[0.98]',
        'hover:brightness-95',
        'focus-visible:outline-none focus-visible:ring-2',
        'focus-visible:ring-gray-900 focus-visible:ring-offset-2',
        eighty_sixed && 'opacity-40 line-through pointer-events-none'
      )}
    >
      <span className="line-clamp-2 text-base font-medium">{item.name}</span>
      <span className="font-mono text-sm text-gray-700">{formatMoney(item.price)}</span>
      {eighty_sixed && (
        <span className="absolute top-2 end-2 text-[10px] font-bold bg-gray-900 text-white px-1 rounded"
              aria-hidden>86</span>
      )}
    </button>
  );
}
```

Image variant: replace colored bg with `<img>` + bottom gradient overlay
`bg-gradient-to-t from-black/60 to-transparent` for legible text.

---

## Open-View menu (signature Toast pattern)

Flattened grid, all categories visible at once, sticky category scroll-spy.

```tsx
<div className="grid grid-cols-[192px_1fr] h-full">
  {/* category rail — sticky scroll-spy */}
  <nav aria-label="Categories" className="border-e border-gray-200 overflow-y-auto">
    {categories.map((c) => (
      <button key={c.id}
        onClick={() => scrollTo(c.id)}
        className={cn(
          'w-full text-start px-4 min-h-tap text-sm font-medium',
          active === c.id
            ? 'bg-orange-100 text-orange-900 border-s-4 border-orange-700'
            : 'text-gray-700 hover:bg-gray-50'
        )}
      >
        {c.name}
      </button>
    ))}
  </nav>
  {/* menu grid — 4-col terminal, 5-col handheld landscape */}
  <div ref={gridRef} className="overflow-y-auto p-3">
    {categories.map((c) => (
      <section key={c.id} id={c.id} className="mb-6">
        <h2 className="text-lg font-semibold mb-3 sticky top-0 bg-white py-2">
          {c.name}
        </h2>
        <div className="grid grid-cols-4 gap-3">
          {c.items.map((i) => <MenuTile key={i.id} item={i} categoryId={c.id} onAdd={onAdd} />)}
        </div>
      </section>
    ))}
  </div>
</div>
```

---

## Cart line

```tsx
<li className="flex items-start gap-3 border-b border-gray-100
               px-4 py-3 hover:bg-gray-50">
  <div className="flex-1 min-w-0">
    <div className="font-medium text-gray-900 truncate">{line.name}</div>
    {line.modifiers.length > 0 && (
      <div className="ms-3 text-sm text-gray-600">
        {line.modifiers.map((m) => m.label).join(' · ')}
      </div>
    )}
    <div className="text-sm text-gray-500">{line.qty} × {formatMoney(line.unitPrice)}</div>
  </div>
  <div className="font-mono tabular-nums text-gray-900">{formatMoney(line.total)}</div>
  <button aria-label={`Remove ${line.name}`}
          className={cn(
            'ms-1 p-2 rounded-md text-gray-500 hover:text-terracotta-700',
            'hover:bg-terracotta-50 min-h-tap-md min-w-tap-md',
            'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-terracotta-700'
          )}>
    <TrashIcon className="h-4 w-4" aria-hidden />
  </button>
</li>
```

Handheld requires `min-h-tap-md` (48px), not `min-h-tap` (44px).
Swipe-left reveal on handheld: deliberate swipe + tap, never single-tap.

---

## KDS ticket — age-coded (cool → hot)

```tsx
const AGE_CLASS: Record<TicketState, string> = {
  fresh:    'bg-sky-600 text-white',           // 0–3 min
  mid:      'bg-yellow-500 text-gray-900',     // 3–6 min (dark text!)
  late:     'bg-orange-600 text-white',        // 6–10 min
  critical: 'bg-terracotta-600 text-white ' +  // 10+ min
            'motion-safe:animate-kds-flash',
  ready:    'bg-grass-600 text-white',
};

// Cap concurrent flashing: 4th+ critical ticket shows solid border instead.
function ticketClass(state: TicketState, flashingIndex: number | null) {
  if (state !== 'critical' || flashingIndex === null) return AGE_CLASS[state];
  return flashingIndex < 3
    ? AGE_CLASS.critical
    : 'bg-terracotta-600 text-white border-4 border-white';
}

export function KdsTicket({ ticket, flashingIndex }: Props) {
  return (
    <article
      aria-label={`Order ${ticket.orderNum}, ${ticket.minutes} minutes old, station ${ticket.station}`}
      className={cn(
        'rounded-lg p-3 flex flex-col gap-2 min-h-[180px]',
        'border border-transparent shadow-none',
        ticketClass(ticket.state, flashingIndex)
      )}
    >
      <header className="flex items-baseline justify-between">
        <span className="font-mono text-2xl font-bold tabular-nums">#{ticket.orderNum}</span>
        <span className="font-mono text-sm tabular-nums opacity-80">{ticket.minutes}m</span>
      </header>
      <span className="text-xs uppercase tracking-wide opacity-80">
        {ticket.station} · {ticket.channel}
      </span>
      <ul className="text-base leading-tight">
        {ticket.items.map((it) => (
          <li key={it.id}
              className={cn(it.allergen && 'border-s-4 border-[--kds-allergy] ps-2')}>
            <div className="flex items-center gap-2">
              {it.allergen && <AllergyIcon className="h-4 w-4" aria-hidden />}
              <span className="font-medium">{it.qty}× {it.name}</span>
              {it.allergen && <span className="text-xs font-bold">ALLERGY</span>}
            </div>
            {it.mods.length > 0 && (
              <div className="ms-4 text-sm opacity-90">{it.mods.join(' · ')}</div>
            )}
          </li>
        ))}
      </ul>
      <footer className="mt-auto text-sm font-mono opacity-80 self-end">
        bump {ticket.bumpIndex}
      </footer>
    </article>
  );
}
```

- **Allergy** uses `border-[--kds-allergy]` token (never raw `border-red-500`).
- **Flashing** respects reduced-motion (global CSS disables animation).
- **Concurrent flash cap** of 3 — 4th+ critical is solid-border.

---

## Course-fire bar (KDS signature Toast pattern)

Per-station strip at top of KDS showing courses in flight, with fire buttons.

```tsx
<div className="flex items-center gap-2 p-2 bg-[--kds-surface] border-b border-[--kds-border]">
  {courses.map((c) => (
    <button
      key={c.name}
      onClick={() => fireCourse(c.name)}
      disabled={!c.canFire}
      className={cn(
        'min-h-tap-md px-4 rounded-lg font-semibold text-base',
        c.canFire
          ? 'bg-grass-600 text-white hover:bg-grass-700'
          : 'bg-[--kds-surface] text-gray-500 border border-[--kds-border]',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white'
      )}
    >
      Fire {c.name} ({c.pending})
    </button>
  ))}
</div>
```

---

## Manager PIN keypad — ARIA-aware

```tsx
<Dialog surface={surface} title="Manager PIN">
  {/* dots */}
  <div className="flex justify-center gap-2 mb-6 h-10 items-center"
       aria-live="polite" aria-label={`${pin.length} of 4 digits entered`}>
    {[0,1,2,3].map((i) => (
      <span key={i} aria-hidden
            className={cn('block h-3 w-3 rounded-full',
                          i < pin.length ? 'bg-gray-900' : 'bg-gray-200')} />
    ))}
  </div>
  {/* keypad */}
  <div className="grid grid-cols-3 gap-2" role="group" aria-label="PIN digits">
    {[1,2,3,4,5,6,7,8,9].map((n) => (
      <Button key={n} variant="secondary" size="xl"
              onClick={() => appendDigit(n)}
              className="h-20 text-2xl font-mono">{n}</Button>
    ))}
    <div />
    <Button variant="secondary" size="xl"
            onClick={() => appendDigit(0)}
            className="h-20 text-2xl font-mono">0</Button>
    <Button variant="ghost" size="xl"
            aria-label="Delete last digit"
            onClick={backspace}
            className="h-20"><BackspaceIcon /></Button>
  </div>
</Dialog>
```

Never log PIN. Never show PIN plaintext. Lockout after N failures (default 5).

---

## Status bar

```tsx
<header role="banner" aria-label="Terminal status"
  className={cn(
    'flex h-12 items-center justify-between px-4 text-sm',
    'border-b border-gray-200 bg-white',
    degraded && 'bg-yellow-50'
  )}>
  {/* Static info — NOT in a live region */}
  <div className="flex items-center gap-3">
    <span className="font-medium">{terminalId}</span>
    <span className="text-gray-400">·</span>
    <span>{cashier}</span>
    <span className="text-gray-400">·</span>
    <span className="text-gray-500">shift {shiftId}</span>
  </div>
  <div className="flex items-center gap-3">
    <UnsyncedBadge count={unsyncedCount} />
    <OnlineBadge online={online} />
    <Clock />
  </div>
</header>
```

`UnsyncedBadge`: announces on threshold-crossings only, not every change.
`OnlineBadge`: announces only on transition (diff in `useEffect`).
`Clock`: purely visible, no live region.

---

## Tab group — complete ARIA + arrow-key nav

Prefer Radix Tabs. Hand-rolled fallback:

```tsx
function Tabs({ tabs, active, onChange }: Props) {
  const tabRefs = useRef<(HTMLButtonElement | null)[]>([]);
  const onKey = (e: React.KeyboardEvent, idx: number) => {
    if (e.key === 'ArrowRight') tabRefs.current[(idx + 1) % tabs.length]?.focus();
    if (e.key === 'ArrowLeft')  tabRefs.current[(idx - 1 + tabs.length) % tabs.length]?.focus();
    if (e.key === 'Home') tabRefs.current[0]?.focus();
    if (e.key === 'End')  tabRefs.current[tabs.length - 1]?.focus();
  };
  return (
    <>
      <div role="tablist" className="flex gap-6 border-b border-gray-200 overflow-x-auto">
        {tabs.map((t, i) => (
          <button key={t.id}
            ref={(el) => (tabRefs.current[i] = el)}
            role="tab"
            id={`tab-${t.id}`}
            aria-selected={t.id === active}
            aria-controls={`panel-${t.id}`}
            tabIndex={t.id === active ? 0 : -1}
            onClick={() => onChange(t.id)}
            onKeyDown={(e) => onKey(e, i)}
            className={cn(
              'relative pb-3 pt-2 text-base font-medium whitespace-nowrap',
              'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900',
              t.id === active ? 'text-gray-900' : 'text-gray-600 hover:text-gray-900'
            )}>
            {t.label}
            {t.id === active && (
              <span aria-hidden
                    className="absolute inset-x-0 -bottom-px h-0.5 bg-orange-700" />
            )}
          </button>
        ))}
      </div>
      {tabs.map((t) => (
        <div key={t.id}
             role="tabpanel"
             id={`panel-${t.id}`}
             aria-labelledby={`tab-${t.id}`}
             tabIndex={0}
             hidden={t.id !== active}
             className="focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-gray-900">
          {t.content}
        </div>
      ))}
    </>
  );
}
```

Underline only — never pill tabs.

---

## Toast notification — queue spec

Use Radix Toast. Wrap with a queue to enforce "max 1 error visible at a time".

```
Rules:
- Errors never auto-dismiss; info auto-dismisses 4s.
- Queue FIFO, max depth 5. New error when queue full → replace oldest queued.
- While an error toast is visible, a "+N more" badge appears on its
  dismiss button if the queue is non-empty.
- On dismiss, next queued toast slides in within 100ms.
- If the same errorKey appears twice, collapse to a single toast with a count.
- Outer toast: role="alert" (errors) or role="status" (info).
  Only the title text is in the live region; the dismiss button is a
  sibling so SR doesn't re-announce on focus changes.
```

```tsx
<RToast.Root role={severity === 'error' ? 'alert' : 'status'}
             className={cn(
               'flex items-start gap-3 rounded-lg shadow-xl p-4 max-w-sm',
               'bg-white border border-gray-200',
               'motion-safe:data-[state=open]:animate-slide-up',
               severity === 'error' && 'border-terracotta-300 bg-terracotta-50'
             )}>
  <Icon severity={severity} />
  <div className="flex-1">
    <RToast.Title className="font-medium text-gray-900">{title}</RToast.Title>
    {body && <RToast.Description className="text-sm text-gray-600 mt-1">{body}</RToast.Description>}
  </div>
  <RToast.Close aria-label={queued > 0 ? `Dismiss (${queued} more)` : 'Dismiss'}
                className="text-gray-400 hover:text-gray-900">
    <XIcon className="h-4 w-4" />
    {queued > 0 && (
      <span className="ms-1 text-xs font-semibold text-terracotta-700">+{queued}</span>
    )}
  </RToast.Close>
</RToast.Root>
```

---

## Skeleton

```tsx
<div className="motion-safe:animate-pulse space-y-2" aria-busy="true">
  <div className="h-6 w-1/2 rounded bg-gray-200" />
  <div className="h-4 w-full rounded bg-gray-200" />
  <div className="h-4 w-2/3 rounded bg-gray-200" />
</div>
```

**Size-match** the final content within 1px (CLS discipline). Prefer
`aspect-ratio` + fixed width. Reduced-motion: Tailwind global CSS
suppresses the pulse.

---

## Empty state

```tsx
<div className="flex flex-col items-center gap-4 py-12 text-center">
  <ScanIcon className="h-10 w-10 text-gray-400" aria-hidden />
  <p className="text-gray-700">Scan or tap to start a sale.</p>
</div>
```

Admin zero-state with first-time setup friction:

```tsx
<div className="flex flex-col items-center gap-4 py-12 text-center max-w-md mx-auto">
  <MenuIcon className="h-10 w-10 text-gray-400" aria-hidden />
  <p className="text-lg font-medium">No menu items yet</p>
  <p className="text-gray-600">Start with a category and a few items.</p>
  <Button variant="primary" onClick={create}>Create first menu item</Button>
</div>
```

---

## Error state

```tsx
<div className="flex flex-col items-center gap-4 py-12 text-center max-w-md mx-auto">
  <AlertIcon className="h-10 w-10 text-terracotta-700" aria-hidden />
  <p className="text-lg font-medium text-gray-900">Couldn't load menu</p>
  <p className="text-gray-600">Check the connection and try again.</p>
  <Button variant="primary" onClick={retry}>Retry</Button>
  <details className="text-sm text-gray-500 mt-2">
    <summary className="cursor-pointer">Details</summary>
    <pre className="mt-2 font-mono text-xs bg-gray-50 p-2 rounded">{error?.code ?? 'unknown'}</pre>
  </details>
</div>
```

---

## Data table (admin web) — virtualized, cursor-paginated

Skeleton recipe; implement with `@tanstack/react-table` + `@tanstack/react-virtual`.

```tsx
// Outline only — full impl lives at @/components/admin/DataTable.tsx
<div className="border border-gray-200 rounded-lg overflow-hidden">
  <table className="w-full text-sm">
    <thead className="bg-gray-50 text-gray-700 text-left">
      <tr>
        {columns.map((c) => <th key={c.id} className="px-3 py-2 font-medium">{c.header}</th>)}
      </tr>
    </thead>
    <tbody>
      {rows.map((r) => (
        <tr key={r.id} className="border-t border-gray-100 hover:bg-gray-50">
          {columns.map((c) => <td key={c.id} className="px-3 py-2">{c.cell(r)}</td>)}
        </tr>
      ))}
    </tbody>
  </table>
  {/* pager */}
  <div className="flex items-center justify-between px-3 py-2 border-t border-gray-200">
    <span className="text-sm text-gray-600">{rowCountLabel}</span>
    <div className="flex gap-2">
      <Button variant="secondary" size="sm" disabled={!prevCursor} onClick={prev}>Previous</Button>
      <Button variant="secondary" size="sm" disabled={!nextCursor} onClick={next}>Next</Button>
    </div>
  </div>
</div>
```

Rules: cursor pagination, virtualize > 100 rows, bulk-actions via sticky
top toolbar when rows selected. Bulk edit shows dry-run preview with
before/after, confirm → apply, 5-min undo window.

---

## Command palette (⌘K / Ctrl+K)

Admin web only. Fuzzy over every mutation the current user can perform.

```tsx
// implementation: cmdk or radix + fuzzy lib
<CommandDialog open={open} onOpenChange={setOpen}>
  <CommandInput placeholder="Type a command or search…" />
  <CommandList>
    <CommandGroup heading="Navigation">
      <CommandItem onSelect={() => nav('/dashboard')}>Go to dashboard</CommandItem>
    </CommandGroup>
    <CommandGroup heading="Create">
      <CommandItem onSelect={() => nav('/menu/new')}>Create menu item</CommandItem>
    </CommandGroup>
  </CommandList>
</CommandDialog>
```

---

## Receipt (ESC/POS 80mm)

Print-only. No Tailwind, no color. Mono throughout. Centered header, two-
column for lines and prices. Serialize to ESC/POS bytes via adapter.

```
         <RESTAURANT NAME>
          123 Main St.
         555-555-5555
─────────────────────────
Order #000145        2026-04-24 11:42
Cashier: Sam S.       Terminal T-01
─────────────────────────
 1  Espresso                  $3.50
 2  Latte                     $9.50
 1  Croissant                 $3.75
─────────────────────────
Subtotal                     $16.75
Tax (8.25%)                   $1.38
─────────────────────────
TOTAL                        $18.13
Visa ****1234                $18.13
─────────────────────────
     Thanks — see you soon.
```

Rules: no logo on cashier print (fast), guest-facing big total, cut at end.
80mm width = 384 dots at 203 dpi. Detail in `docs/product/printing-escpos.md`.

---

## Required primitives

Verify these exist before building features:

- `<Button />`, `<IconButton />`
- `<Dialog />` (responsive by surface), `<BottomSheet />`, `<SideDrawer />`
- `<Toast />` queue (Radix + queue wrapper)
- `<Tabs />` (Radix)
- `<Tooltip />`, `<Popover />`, `<Select />`, `<ScrollArea />` (Radix)
- `<Switch />`, `<Checkbox />`, `<RadioGroup />` (Radix)
- `<DataTable />`, `<CommandPalette />` (admin)
- `<Stepper />` (kiosk flow)
- `<LoadingBar />` (route transitions)
- `<ErrorBoundary />`

If any is missing when starting a feature, build/install it first — do
not hand-roll one-off popovers, modals, or selects.
