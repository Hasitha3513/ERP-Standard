# I25 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I25-1 · Is every included event unique and eligible?

**Inputs** — subscriber token, plan revision, entitlement, activation time · source event, timestamp, units, service type · bucket, included units, overage, rate.

1. Group validated usage by service window and bucket.
2. Deduct allowance once per bucket.
3. Multiply positive excess by the agreed unit rate before applicable adjustments.

**Worked case** — Usage 1250 with 1000 included and sample rate 2 produces 500 extra. Repeating a usage batch leaves 500.

**Exception** — An event received after invoice close enters a linked adjustment run.

## ALG-I25-2 · Unrated event rate

**Method** — Valid unique events with no applicable rule over all valid unique events in the billing window.

**Independent check** — 12 events without a rule among 600 unique events give 2 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible plan activation evidence | Hold the affected case. Keep network provisioning separate from billing |
| Conflict in usage mediation | Show current and previous values. Reject duplicates and isolate late events |
| Repeated or disputed allowance rating | Compare original authority and confirmation. Preserve old tariff versions for corrections |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
