# I20 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent claims supervisor. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I20-01 | Reproduce the main calculation | Approval 75000 less 20000 paid and 15000 pending leaves 40000 available for a new instruction. |
| I20-02 | Independently calculate pending payout exposure | 75000 approved less 20000 paid leaves 55000 total exposure including 15000 pending. |
| I20-03 | Challenge the policy snapshot rule | Never infer eligibility from current status alone. Preserve the source evidence |
| I20-04 | Submit inconsistent claim assessment evidence | Flag overlapping or duplicate incidents. Show the conflict to the assigned reviewer |
| I20-05 | Exercise the settlement control control | Exclude unconfirmed payments from new release capacity. No unapproved change to the final record |
| I20-06 | Introduce a real-world exception | A revised beneficiary invalidates release approval and needs verification before resubmission. |
| I20-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I20-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I20-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I20-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I20-11 | Supplementary claim. A second assessment is submitted after a partial payout. Distinguish a replacement authorized total from an additional approved amount. | When the revised total is 90000 and 75000 was paid, only 15000 remains before pending reservations. A replacement is never added as a fresh 90000. |

**Sign-off.** The claims handler demonstrates the normal route and the claims supervisor checks the exception route. Reconcile unpaid approved claims, duplicate flags with the same source population. These are proposed tests. No software result is implied.
