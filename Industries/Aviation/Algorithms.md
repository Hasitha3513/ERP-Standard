# I28 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I28-1 · Is sufficient capacity available on every segment?

**Inputs** — flight reference, date, cabin, approved seats · passenger token, segment, party size, expiry · original ticket, new segment, credit, fare difference.

1. For each segment subtract confirmed seats and unexpired holds from approved sellable seats.
2. Accept the group only if the minimum remaining capacity covers the whole group.

**Worked case** — Two legs have 6 and 3 seats free. A group of 4 cannot be confirmed as one booking. No first-leg hold may remain indefinitely.

**Exception** — If payment arrives after expiry, verify capacity again or route the amount for resolution.

## ALG-I28-2 · Commercial seat utilization

**Method** — Confirmed passenger places over the supplied sellable allocation for one segment.

**Independent check** — 72 confirmed of 90 gives 80 percent. Unpaid holds stay separate.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible segment inventory evidence | Hold the affected case. No dispatch or safety decisions |
| Conflict in booking hold | Show current and previous values. Release incomplete multi-leg holds |
| Repeated or disputed ticket exchange | Compare original authority and confirmation. Preserve the original coupon history |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
