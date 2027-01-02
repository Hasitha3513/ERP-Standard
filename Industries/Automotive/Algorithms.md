# I12 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I12-1 · Does installed quantity match approved work?

**Inputs** — vehicle, odometer, customer concern, estimate · technician, labour hours, issued parts, returned parts · covered lines, customer lines, claim, handover.

1. Subtract returned and separately documented damaged items from parts issued.
2. Compare to installation confirmation.
3. Sum approved uncovered parts and labour.

**Worked case** — Four parts issued and one returned leave three installed. At 1500 each plus 2000 uncovered labour, customer charge is 6500.

**Exception** — A failed repair visit stays linked to the original warranty claim.

## ALG-I12-2 · Repeat repair rate

**Method** — Jobs returning for the same fault within an agreed review window over completed jobs with a full observation window.

**Independent check** — Three returns from 60 eligible repairs give 5 percent.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible vehicle intake evidence | Hold the affected case. Require new consent for extra work |
| Conflict in job card | Show current and previous values. Do not bill unused stock |
| Repeated or disputed warranty split | Compare original authority and confirmation. Do not collect the same line twice |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
