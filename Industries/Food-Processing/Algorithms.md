# I05 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I05-1 · Are all affected units traceable?

**Inputs** — lot, supplier, expiry, disposition · input lot, output lot, quantity, rework · affected units, consignee, recovered, held.

1. Traverse downstream lot links using a visited set.
2. Count each affected final unit once by current custody.
3. Reconcile on-site holds, recovered goods and outstanding deliveries.

**Worked case** — 100 affected units include 25 held before dispatch and 75 shipped. Recovering 60 leaves 15 outside custody.

**Exception** — Missing supplier lot evidence keeps affected stock on hold for the quality owner.

## ALG-I05-2 · Recall coverage

**Method** — Distinct affected units with verified containment over all affected units.

**Independent check** — 25 held and 60 recovered from 100 give 85 percent containment.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible material intake evidence | Hold the affected case. Blocked receipts cannot enter available stock |
| Conflict in batch genealogy | Show current and previous values. Preserve rework links between batches |
| Repeated or disputed recall accounting | Compare original authority and confirmation. Do not double count recovered goods |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
