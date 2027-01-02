# I01 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I01-1 · Do confirmed tenders cover the basket?

**Inputs** — outlet, barcode, pack size, effective price · receipt, method, paid, change · original line, returned units, refund.

1. Extend each pack price by quantity and subtract eligible discounts.
2. Sum confirmed tenders less change.
3. Compare the result to the basket before issuing one receipt.

**Worked case** — Three packs at 600 less 100 discount cost 1700. Card 1200 and cash 600 less 100 change settle exactly.

**Exception** — An offline receipt replay must reference the same drawer movement and stock issue.

## ALG-I01-2 · Drawer difference

**Method** — Counted cash − (opening float + net cash sales + safe replenishments − verified payouts − safe drops).

**Independent check** — Opening 5000, net cash sales 9000, drop 8000 and counted 5900 produce a shortage of 100.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible price book evidence | Hold the affected case. Reject expired or overlapping exclusive offers |
| Conflict in tender split | Show current and previous values. Change cannot exceed cash tendered |
| Repeated or disputed exchange | Compare original authority and confirmation. Do not refund a previously returned unit |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
