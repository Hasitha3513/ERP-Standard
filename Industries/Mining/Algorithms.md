# I30 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I30-1 · Is the paired weight valid and available?

**Inputs** — vehicle, source zone, material grade, ticket · ticket, loaded mass, tare, unit · stockpile, net tonnes, consignee, delivery.

1. Normalize both masses to kilograms.
2. Subtract verified tare from loaded mass and divide by 1000 for tonnes.
3. Check against eligible stock before dispatch.

**Worked case** — Loaded 18500 kg and tare 7500 kg give 11 tonnes. A 60 tonne opening pile leaves 49 tonnes before other movements.

**Exception** — A reused ticket cannot trigger another stock issue or invoice.

## ALG-I30-2 · Scale discrepancy

**Method** — Verified destination mass minus verified origin mass in the same unit.

**Independent check** — 10.95 tonnes received against 11 dispatched gives a negative difference of 0.05 tonnes.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible haul register evidence | Hold the affected case. Do not combine different material grades |
| Conflict in weighbridge pair | Show current and previous values. Reject stale or incompatible tare evidence |
| Repeated or disputed stockpile issue | Compare original authority and confirmation. Require documented differences between scales |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
