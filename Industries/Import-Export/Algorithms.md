# I14 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I14-1 · Are clearance and allocation evidence complete?

**Inputs** — entry, shipment, invoice, currency · packing count, declared count, clearance evidence · receipt, driver weight, freight, allocated cost.

1. Translate the eligible charge once using the approved rate.
2. Allocate by receipt weight over total weight.
3. Assign residual minor units by largest fraction and stable receipt ID.

**Worked case** — Freight of 12000 across 150 kg and 250 kg produces 4500 and 7500. Their sum must equal 12000.

**Exception** — Late freight requires splitting the adjustment between sold and remaining quantities under reviewed policy.

## ALG-I14-2 · Landed unit cost

**Method** — Receipt purchase value plus eligible allocated charges divided by accepted base units.

**Independent check** — 20000 value and 4500 charges over 100 units give 245 per unit.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible shipment file evidence | Hold the affected case. Retain original currency evidence |
| Conflict in document review | Show current and previous values. An internal correction is not clearance |
| Repeated or disputed landed allocation | Compare original authority and confirmation. Exclude duplicate charges and zero denominators |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
