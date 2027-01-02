# I17 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I17-1 · Are counted attempts eligible and complete?

**Inputs** — programme, course, prerequisite, credits · student, course, capacity, conflict · attempt, grade points, credits, status.

1. Select eligible attempts under the programme repeat rule.
2. Sum grade points times credits and divide by counted credits.
3. An empty denominator gives no calculated result.

**Worked case** — Three credits at 4 points and two at 3 give 18 weighted points across 5 credits and a sample GPA of 3.60.

**Exception** — An appeal creates a revised approved transcript and retains the original release.

## ALG-I17-2 · Credit completion

**Method** — Passed credits divided by eligible attempted credits under the selected repeat policy.

**Independent check** — 18 passed out of 24 attempted credits give 75 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible programme structure evidence | Hold the affected case. Do not apply a later curriculum retrospectively |
| Conflict in term enrolment | Show current and previous values. Protect reserved and waitlisted seats |
| Repeated or disputed results and progression | Compare original authority and confirmation. Exclude unresolved results under reviewed policy |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
