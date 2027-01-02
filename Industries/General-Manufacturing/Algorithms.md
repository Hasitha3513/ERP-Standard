# I13 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I13-1 · Can all material and output quantities reconcile?

**Inputs** — item, revision, target, routing · component, demand, free stock, inbound · actual issues, output, conversion cost, scrap.

1. Multiply required output by component usage.
2. Subtract eligible free stock and confirmed inbound once.
3. Round purchases to pack multiples.
4. Divide eligible job costs by accepted output only when positive.

**Worked case** — Ten outputs need twenty components. With twelve free and no inbound buy eight. Total cost 2500 over ten good units gives 250 per unit.

**Exception** — Zero accepted output keeps the job in exception review for cost disposition.

## ALG-I13-2 · First-pass yield

**Method** — Distinct units passing their first inspection divided by units inspected for the first time.

**Independent check** — 45 of 50 passed immediately. Reworking three later does not change the original 90 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible production baseline evidence | Hold the affected case. Preserve released revisions |
| Conflict in material netting | Show current and previous values. Do not deduct the same stock twice |
| Repeated or disputed job close | Compare original authority and confirmation. Block closure with unexplained consumption |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
