# I49 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent settlement reviewer. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I49-01 | Reproduce the main calculation | Captures 25000 less refunds 2000 and fees 750 predict 22250. A 22000 deposit leaves 250 unexplained. |
| I49-02 | Independently calculate payout realization | 22000 received against 22250 expected gives 98.88 percent rounded. |
| I49-03 | Challenge the basket hold rule | An expired hold cannot guarantee stock. Preserve the source evidence |
| I49-04 | Submit inconsistent gateway event evidence | Never treat authorization alone as capture. Show the conflict to the assigned reviewer |
| I49-05 | Exercise the payout match control | Do not post a second receipt for a payout. No unapproved change to the final record |
| I49-06 | Introduce a real-world exception | Late capture after hold expiry requires replacement allocation or a reviewed refund. |
| I49-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I49-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I49-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I49-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I49-11 | Chargeback after refund. A buyer disputes the full capture after an earlier partial refund. Compare the provider claim to every confirmed repayment. | Submit the existing refund evidence for the overlapping portion. Keep any disputed settlement fee separate from the customer refund. |

**Sign-off.** The channel operator demonstrates the normal route and the settlement reviewer checks the exception route. Reconcile settlement variance, paid unfulfilled orders with the same source population. These are proposed tests. No software result is implied.
