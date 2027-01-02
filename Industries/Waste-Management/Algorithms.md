# I47 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I47-1 · Is every billed collection evidenced?

**Inputs** — customer, route, material class, collection ID · load, facility, inbound mass, rejected mass · accepted quantity, fee basis, exceptions, invoice.

1. Join collection IDs to accepted facility records.
2. Subtract rejected weight under the example acceptance-based contract.
3. Multiply eligible mass by the agreed rate.

**Worked case** — 5000 kg received less 200 kg rejected gives 4800 kg billable. At 2 per kg the fee is 9600.

**Exception** — Unmatched facilities or missing transfer evidence remain in a review queue for the responsible operator.

## ALG-I47-2 · Acceptance rate

**Method** — Facility accepted mass over verified delivered mass.

**Independent check** — 4800 kg accepted out of 5000 kg delivered gives 96 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible collection manifest evidence | Hold the affected case. Do not combine incompatible billing units |
| Conflict in facility ticket | Show current and previous values. Exclude duplicate weighbridge tickets |
| Repeated or disputed service reconciliation | Compare original authority and confirmation. Separate facility charges from customer revenue |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
