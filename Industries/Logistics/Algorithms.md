# I03 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I03-1 · Does every leg fit the booked vehicle?

**Inputs** — shipper, destination, packages, weight · trip, leg, pickup, delivery · proof, charge basis, fee, invoice.

1. Order stops by scheduled sequence.
2. Subtract deliveries then add pickups at each stop.
3. Compare peak onboard mass and volume with limits.
4. Allocate trip fees by the agreed weight basis.

**Worked case** — Start 800 kg, deliver 300 and pick up 400. Peak is 900 kg. A limit of 850 blocks departure on that plan.

**Exception** — Split the pickup and preserve the unassigned balance on its original waybill.

## ALG-I03-2 · On-time consignments

**Method** — Distinct consignments fully accepted within the promised window over eligible consignments.

**Independent check** — Four timely consignments out of five give 80 percent even if all five shared one vehicle.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible waybill evidence | Hold the affected case. Retain individual waybills on shared trips |
| Conflict in load consolidation | Show current and previous values. Check volume and mass independently |
| Repeated or disputed carrier settlement | Compare original authority and confirmation. Reject duplicate freight bills |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
