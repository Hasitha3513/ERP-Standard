# I54 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I54-1 · Does exposure remain within the customer limit?

**Inputs** — customer group, pack factor, quantity break, expiry · open debt, active holds, proposed value, ceiling · ordered units, accepted units, backorder, billable.

1. Convert cartons into base units.
2. Select the highest eligible break and multiply by agreed unit price.
3. Add existing debt and live commitments before checking the limit.

**Worked case** — Ten cartons of 12 at 100 per unit add 12000. Existing exposure 39000 produces 51000 against 50000, requiring review.

**Exception** — Partial delivery consumes existing exposure instead of reserving the full order again.

## ALG-I54-2 · Unit fill rate

**Method** — Base units accepted by promise date over eligible units ordered.

**Independent check** — 96 units accepted on time against 120 eligible give 80 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible trade terms evidence | Hold the affected case. Do not mix cartons and units |
| Conflict in credit reservation | Show current and previous values. Avoid concurrent use of remaining credit |
| Repeated or disputed bulk fulfilment | Compare original authority and confirmation. Do not reprice the remaining quantity without agreement |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
