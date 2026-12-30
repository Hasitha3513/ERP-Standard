# M19 · Retail checkout

[ERP index](../README.md) · [Common requirements](../Design/Rules.md)

**Responsible roles** — Cashier / store manager

**Practical example** — [Till balancing](Field-Guide.md)

## Functional scope

Till opening, scanner, promotions, loyalty, vouchers, split tenders, refunds, offline queue and shift close.

## Main workflow

Open → scan → price → tender → issue receipt → sync → count and close.

## Data and interfaces

- Key business fields include register, device sale ID, price snapshot, tenders, drawer, receipt.
- Coordinate with [Sales](../Sales/README.md), [Treasury](../Treasury/README.md). These links describe integration points. Optional modules can be disabled.
- Reports and review queues include Till variance, voids, sales by hour, unsynced receipts.

## Acceptance scenario M19-01

Replaying an offline sale creates one stock issue and one payment. Queue conflicts for review.

<!-- submodule index -->
## Submodule specifications

[Database catalogue](../Design/Tables.md) · [Permission directory](../Design/Permissions.md)

| ID | Specification | Tables | Operator → reviewer |
|---|---|---|---|
| M19.01 | [Register shifts](Register-shifts.md) | `till_shift`, `cash_count` | Cashier → Store manager |
| M19.02 | [Scanning and checkout](Scanning-and-checkout.md) | `pos_sale`, `pos_item`, `pos_tax` | Cashier → Store manager |
| M19.03 | [Promotions and loyalty](Promotions-and-loyalty.md) | `promotion`, `reward_entry` | Promotions officer → Store manager |
| M19.04 | [Split tenders and vouchers](Split-tenders-and-vouchers.md) | `pos_payment`, `pos_tender`, `voucher_use` | Cashier → Store manager |
| M19.05 | [Refunds and voids](Refunds-and-voids.md) | `pos_refund`, `refund_item` | Cashier → Store manager |
| M19.06 | [Offline synchronization](Offline-synchronization.md) | `pos_device`, `sync_item` | Store operator → Store manager |
| M19.07 | [Gift cards and store credits](Gift-cards-and-store-credits.md) | `stored_value`, `value_movement` | Cashier → Store manager |
