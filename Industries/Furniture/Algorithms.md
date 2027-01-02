# I34 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I34-1 · Does the cut plan fit eligible stock?

**Inputs** — room, dimensions, finish, accepted drawing · component, required length, trim, stock piece · job, delivered pieces, defects, signoff.

1. Sort required lengths descending.
2. Place each into a compatible remaining piece that leaves the least nonnegative waste after cut allowance.
3. Open another piece if needed.
4. This heuristic does not prove optimality.

**Worked case** — With zero allowance, lengths 120, 100 and 80 fit two 200-unit pieces. The first takes 120 and 80 and the second takes 100.

**Exception** — A revised room measurement triggers review of already cut components before releasing replacements.

## ALG-I34-2 · Offcut ratio

**Method** — Unused compatible length over original stock length issued for the same material.

**Independent check** — 100 unused out of 400 issued gives 25 percent before recovery.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible customer specification evidence | Hold the affected case. Use one unit system per calculation |
| Conflict in cut list | Show current and previous values. Respect material and grain restrictions |
| Repeated or disputed installation | Compare original authority and confirmation. Keep incomplete punch-list items open |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
