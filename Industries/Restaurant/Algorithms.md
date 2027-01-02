# I15 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I15-1 · Do seat totals equal the final check?

**Inputs** — table, seat, menu revision, modifier · ticket line, station, sent units, voids · seat, shared item, share, tender.

1. Calculate each seat subtotal from accepted lines.
2. Split shared amounts in minor units and assign remainder by seat order.
3. Subtract settled amounts before closing the table.

**Worked case** — A 1000 shared item splits 333.34, 333.33 and 333.33. A separate 200 order puts the first seat at 533.34.

**Exception** — A printer timeout must not resend a prepared dish as new demand.

## ALG-I15-2 · Kitchen waste rate

**Method** — Prepared portions discarded over total portions prepared for a menu item.

**Independent check** — Five discarded out of 125 give 4 percent. Exclude cancelled items never prepared.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible table order evidence | Hold the affected case. Do not merge different table sessions |
| Conflict in kitchen dispatch | Show current and previous values. Cancel prepared items through recorded waste review |
| Repeated or disputed split check | Compare original authority and confirmation. Prevent payment of an already closed share |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
