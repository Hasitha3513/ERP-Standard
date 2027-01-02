# I42 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I42-1 · Do accepted weights reconcile with grower statements?

**Inputs** — estate, grower, ticket, net kg · delivery lot, batch, accepted kg, quality status · accepted kg, approved rate, advances, due.

1. Group verified accepted weights by grower and rate date.
2. Multiply by the approved rate per kilogram and subtract documented advance applications.

**Worked case** — 500 kg accepted at an example 120 per kg gives 60000. An advance of 10000 leaves 50000 payable.

**Exception** — A disputed ticket is isolated from settlement and retains original weighing evidence.

## ALG-I42-2 · Leaf acceptance

**Method** — Accepted leaf mass divided by verified delivered net mass.

**Independent check** — 450 kg accepted out of 500 kg delivered gives 90 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible leaf intake evidence | Hold the affected case. Deduct container weight once |
| Conflict in factory pooling | Show current and previous values. Keep rejected inputs outside eligible weights |
| Repeated or disputed grower statement | Compare original authority and confirmation. Apply each advance once |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
