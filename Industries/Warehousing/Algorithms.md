# I55 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I55-1 · Are all billed pallet-days supported by custody?

**Inputs** — owner, pallet ID, bin, arrival · pallet, check-in, check-out, movement · client, period, chargeable days, rate.

1. Under daily cutoff policy count distinct eligible pallet IDs at each local cutoff per client.
2. Sum daily counts and multiply by contracted rate.
3. Treat same-day moves as one pallet.

**Worked case** — Daily counts 10, 12 and 8 give 30 pallet-days. At 50 per pallet-day the charge is 1500.

**Exception** — An exit recorded after statement close requires evidence and a linked adjustment.

## ALG-I55-2 · Pallet capacity usage

**Method** — Occupied pallet positions at cutoff over operational positions at that cutoff.

**Independent check** — 72 positions occupied out of 90 usable give 80 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible client custody evidence | Hold the affected case. Keep same-SKU inventory separated by owner |
| Conflict in occupancy events | Show current and previous values. Internal moves cannot create extra pallet-days |
| Repeated or disputed storage statement | Compare original authority and confirmation. Exclude another client from statements |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
