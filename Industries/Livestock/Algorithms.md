# I46 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I46-1 · Does verified headcount balance?

**Inputs** — tag, group, owner, arrival date · tag, origin, destination, event date · opening, additions, exits, counted.

1. Add confirmed entries to opening headcount and subtract approved exits.
2. Count distinct active tags at the cutoff and match internal transfers in both groups.

**Worked case** — Opening 80 plus 6 entries less 3 exits gives 83. A transfer of five between pens changes neither total nor ownership.

**Exception** — A missing tag prompts a recount and owner review instead of automatic disposal.

## ALG-I46-2 · Census coverage

**Method** — Distinct expected tags observed over expected active tags at cutoff.

**Independent check** — 80 of 83 expected tags seen gives 96.39 percent rounded. Unknown tags stay separate.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible animal register evidence | Hold the affected case. Block duplicate active tags |
| Conflict in group movement | Show current and previous values. An internal transfer cannot change total headcount |
| Repeated or disputed herd census | Compare original authority and confirmation. Record unexplained missing tags for review |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
