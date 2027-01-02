# I59 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I59-1 · Do meter-based sales and receipts agree?

**Inputs** — outlet, dispenser reference, opening, closing · product, metered units, approved non-sale, receipt units · cash, card, fleet account, verified drop.

1. Subtract opening reading and verified non-sale volumes from closing reading.
2. Compare eligible volume to unique receipt units by product.
3. Reconcile actual cash independently.

**Worked case** — Meter rises from 1000 to 1600 with 10 approved non-sale units. Receipts cover 585 units, leaving 5 unexplained.

**Exception** — Missing commercial readings keep the comparison provisional and require authorized review.

## ALG-I59-2 · Cash drawer difference

**Method** — Counted cash − (opening float + cash sales before refunds − authorized drops − cash refunds).

**Independent check** — Opening 2000, sales 14000, drop 12000 and count 3900 leave a 100 shortage.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible shift register evidence | Hold the affected case. Handle resets separately |
| Conflict in sales allocation | Show current and previous values. Separate non-sale movements from customer receipts |
| Repeated or disputed tender handover | Compare original authority and confirmation. Account sales must not increase cash due |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
