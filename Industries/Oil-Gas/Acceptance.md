# I31 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent inventory controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I31-01 | Reproduce the main calculation | Opening 50000 plus 12000 received less 8000 issued predicts 54000. Verified closing 53950 leaves a 50-unit shortage. |
| I31-02 | Independently calculate book-to-measurement gap | 49900 measured against 50000 expected gives negative 0.2 percent. |
| I31-03 | Challenge the storage register rule | Keep third-party holdings separate. Preserve the source evidence |
| I31-04 | Submit inconsistent movement documents evidence | Require matching measurement basis. Show the conflict to the assigned reviewer |
| I31-05 | Exercise the period balance control | Do not infer technical causes from a variance. No unapproved change to the final record |
| I31-06 | Introduce a real-world exception | Quarantine incompatible measurements for specialist review. This model covers commercial records only. |
| I31-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I31-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I31-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I31-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I31-11 | Transfer in transit. Dispatch and receipt occur in different reporting windows. Record the same transfer ID and the authorized measurement basis on both sides. | Keep the outstanding quantity in transit until matched. A pending transfer is neither a confirmed loss nor a second receipt. |

**Sign-off.** The terminal clerk demonstrates the normal route and the inventory controller checks the exception route. Reconcile custody variance, unmatched transfers with the same source population. These are proposed tests. No software result is implied.
