# I31 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I31-1 · Are all quantities comparable and supported?

**Inputs** — tank reference, product, owner, agreed unit · transfer reference, accepted receipt, issue, cutoff · opening, movements, closing, approved adjustments.

1. Use approved standardized quantities from the measurement owner.
2. Add receipts and authorized adjustments to opening and subtract issues and transfers out.
3. Compare with independently reported closing.

**Worked case** — Opening 50000 plus 12000 received less 8000 issued predicts 54000. Verified closing 53950 leaves a 50-unit shortage.

**Exception** — Quarantine incompatible measurements for specialist review. This model covers commercial records only.

## ALG-I31-2 · Book-to-measurement gap

**Method** — Closing measured quantity minus expected book quantity, divided by book quantity for a signed rate.

**Independent check** — 49900 measured against 50000 expected gives negative 0.2 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible storage register evidence | Hold the affected case. Keep third-party holdings separate |
| Conflict in movement documents | Show current and previous values. Require matching measurement basis |
| Repeated or disputed period balance | Compare original authority and confirmation. Do not infer technical causes from a variance |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
