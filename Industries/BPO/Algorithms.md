# I60 · Decision algorithms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

## ALG-I60-1 · Is the eligible case cohort reconciled?

**Inputs** — client, queue, work type, service target · case, approved minutes, nonbillable time, disposition · accepted cases, timely cases, excluded cases, charges.

1. Deduplicate cases by client and agreed event.
2. Remove documented exclusions before dividing timely cases by eligible cases.
3. Report an unavailable result for an empty cohort.

**Worked case** — Of 110 received cases, 10 are valid exclusions. Of 100 eligible, 94 are timely. Attainment is 94 percent, below an illustrative 95 percent target.

**Exception** — A reopened case follows the agreed counting policy and cannot earn two fees for the same resolution.

## ALG-I60-2 · Chargeable utilization

**Method** — Approved customer effort divided by available agent time under the agreed exclusion policy.

**Independent check** — 350 eligible minutes out of 420 available give 83.33 percent rounded.

Use the same tenant, reporting unit and time window for all terms. Deduplicate correction and retry references before aggregation. For ratios, show an unavailable result when the denominator is zero. Preserve exact intermediate values and round only at the agreed boundary.

## Boundary decisions

| Condition | Response |
|---|---|
| Missing or incompatible client queues evidence | Hold the affected case. Keep customer queues and identities isolated |
| Conflict in effort review | Show current and previous values. Do not charge internal training to the client |
| Repeated or disputed service statement | Compare original authority and confirmation. Apply only approved service credits |

Numbers illustrate a candidate policy. Money defaults to LKR unless an example uses another unit. Confirm applicable rates, calendars and policies independently. See [shared allocation, date and retry methods](../../V2/Controls.md).
