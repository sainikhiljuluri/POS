# ESC/POS Printing — Adapter Spec

> **Status**: stub. Full content lands alongside Phase 1 receipt-printer work.
> **Referenced from**: [toast-clone-plan.md §9A.1](./toast-clone-plan.md#9a1-escpos-adapter).

## Scope

The `ReceiptPrinter` and `KitchenPrinter` capability adapters abstract over
ESC/POS-family printers (Epson, Star) plus thermal kitchen impact printers
(Epson TM-U220). This doc captures the per-vendor quirks that must be
handled inside the adapter, plus the test matrix a new printer model must
pass before we certify it.

## Outline

1. **Supported devices** — Epson TM-m30III (BT/LAN/USB), Epson TM-T88VII,
   Star TSP143III, Star mC-Print3, Epson TM-U220 (kitchen impact).
2. **Vendor differences** — font slots, graphics encoding (Star 24-bit
   vs Epson 1-bit fallback), barcode command syntax, cash-drawer kick
   timing, auto-cut vs partial-cut commands.
3. **Foreign-character support** — per-device code-page table; Thai
   font-slot-B; Chinese BIG5/UTF-8 toggle; Arabic right-to-left.
4. **Image / logo rendering** — scaling rules per device; PNG → raster
   conversion; expected print time per kB of image.
5. **Barcode printing** — code128 / EAN-13 / QR per vendor.
6. **Drawer-kick integration** — kick-on-open-command timing; Epson
   delays vs Star immediate.
7. **BLE handheld printer latency** — chunking strategy, observed
   per-line latency, reconnect storms.
8. **Test matrix** — checklist a new printer must pass (logo, receipt,
   barcode, drawer kick, foreign chars, auto-cut, BLE stability).
9. **Error modes** — paper out, cover open, cutter jam, network drop;
   how the adapter surfaces each.
