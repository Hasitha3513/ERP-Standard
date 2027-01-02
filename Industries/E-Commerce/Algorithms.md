# I49 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I49-1 · Do captured payments and payout adjustments reconcile?

**Inputs** — channel, cart, reserved units, expiry · provider, event ID, order, amount · payout, captured amount, refund, fees.

1. Group unique settled captures by payout window.
2. Subtract confirmed refunds, fees and approved adjustments.
3. Compare expected deposit with actual transfer.

**Worked case** — Captures 25000 less refunds 2000 and fees 750 predict 22250. A 22000 deposit leaves 250 unexplained.

**Exception** — Late capture after hold expiry requires replacement allocation or a reviewed refund.

## ALG-I49-2 · Payout realization

**Method** — Actual matched bank deposit over expected payout for a single settlement window.

**Independent check** — 22000 received against 22250 expected gives 98.88 percent rounded.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible basket hold evidence | Hold the affected case. An expired hold cannot guarantee stock |
| Conflict in gateway event | Show current and previous values. Never treat authorization alone as capture |
| Repeated or disputed payout match | Compare original authority and confirmation. Do not post a second receipt for a payout |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
