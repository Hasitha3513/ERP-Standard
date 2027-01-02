# I15 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent shift lead. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I15-01 | Reproduce the main calculation | A 1000 shared item splits 333.34, 333.33 and 333.33. A separate 200 order puts the first seat at 533.34. |
| I15-02 | Independently calculate kitchen waste rate | Five discarded out of 125 give 4 percent. Exclude cancelled items never prepared. |
| I15-03 | Challenge the table order rule | Do not merge different table sessions. Preserve the source evidence |
| I15-04 | Submit inconsistent kitchen dispatch evidence | Cancel prepared items through recorded waste review. Show the conflict to the assigned reviewer |
| I15-05 | Exercise the split check control | Prevent payment of an already closed share. No unapproved change to the final record |
| I15-06 | Introduce a real-world exception | A printer timeout must not resend a prepared dish as new demand. |
| I15-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I15-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I15-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I15-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I15-11 | Kitchen cancellation after preparation. Compare a cancelled dish with the last acknowledged kitchen ticket. Separate unsent, accepted and already prepared quantities. | Unsent lines require no kitchen reversal. Prepared portions require a documented waste or alternative disposition before releasing the bill correction. |

**Sign-off.** The server demonstrates the normal route and the shift lead checks the exception route. Reconcile unpaid tables, kitchen voids with the same source population. These are proposed tests. No software result is implied.
