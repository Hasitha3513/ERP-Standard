# User acceptance exercise pack

[Reference library](README.md) · [Test record template](Templates.md) · [Existing release register](../Delivery/README.md)

These are proposed exercises. No software test has been run. Use fictional tenant A with branches Colombo and Galle, tenant B with its own Colombo branch, and independent operator and reviewer roles. Repeat key cases with each relevant language.

| Case | Action | Expected evidence |
|---|---|---|
| U01 · Tenant boundary | Use invoice 001 in both tenants and switch the active organization | Only the selected tenant's customer, totals, files and recent history are visible |
| U02 · Branch cover | End temporary Galle cover while a report is queued | No Galle rows or totals are delivered after authorization expires |
| U03 · Revised approval | Change the beneficiary after a payment was approved | Old release authority is invalid. New verification and approval are visible |
| U04 · Partial receipt | Accept eight units against ten and receive a bill for ten | Two remain open. The variance is visible under the agreed hold policy |
| U05 · Stock conflict | Two users each request four units with five free | Under strict all-or-nothing allocation one succeeds, one waits, one unit remains free |
| U06 · Delivery evidence | Synchronize the same signed stop twice | One acceptance, one stock effect and one billable event |
| U07 · Pricing error | Grant a price-only correction without a return | Customer balance changes and physical stock does not |
| U08 · Payroll exception | One bank line fails after others settle | Only the failed line requires follow-up. Confirmed wages are unchanged |
| U09 · Closed month | Discover a prior-period error after the close | Original report remains retrievable and a controlled correction path is visible |
| U10 · Lost connection | Lose connectivity immediately after confirming payment | The original reference and uncertain outcome remain visible. No duplicate collection |
| U11 · Reprint | Change company address and print a previously issued invoice | The issued customer copy retains the original address and revision |
| U12 · Reporting | Run the two-order example in the metric guide | Unit fill rate 90.91% and order-level on-time in-full 50% |

## Review procedure

For each case capture the starting state, actor, action, outcome, resulting balances, visible audit evidence and the next team's view. Repeat rejected actions with an eligible role to show that legitimate work remains possible. Treat a missing outcome as unverified. Record failed and blocked cases separately. Keep a link to the correction and subsequent retest.

Release reviewers should explicitly resolve any cross-tenant visibility, duplicate payment, unexplained financial imbalance or lost record before accepting the affected workflow.
