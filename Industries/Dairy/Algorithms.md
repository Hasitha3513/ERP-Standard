# I58 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I58-1 · Does every paid litre have an accepted ticket?

**Inputs** — producer, route, collection ticket, litres · ticket, approved litres, rejected litres, grade · grade, rate version, deduction, amount.

1. Group accepted litres by supplier, grade and rate date.
2. Multiply each group by its approved price.
3. Deduct verified advances only after totaling the eligible deliveries.

**Worked case** — 80 litres at 150 and 20 at 120 give 14400. After an advance of 2000 the supplier amount is 12400.

**Exception** — A rejected ticket remains excluded even if another supplier in the same route is approved.

## ALG-I58-2 · Collection acceptance

**Method** — Accepted litres over verified received litres by producer and collection date.

**Independent check** — 100 accepted from 105 received gives 95.24 percent rounded.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible producer intake evidence | Hold the affected case. Protect supplier-specific results |
| Conflict in acceptance evidence | Show current and previous values. Do not infer product suitability from price |
| Repeated or disputed producer statement | Compare original authority and confirmation. Avoid double settlement of pooled deliveries |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
