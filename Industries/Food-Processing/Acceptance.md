# I05 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent quality lead. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I05-01 | Reproduce the main calculation | 100 affected units include 25 held before dispatch and 75 shipped. Recovering 60 leaves 15 outside custody. |
| I05-02 | Independently calculate recall coverage | 25 held and 60 recovered from 100 give 85 percent containment. |
| I05-03 | Challenge the material intake rule | Blocked receipts cannot enter available stock. Preserve the source evidence |
| I05-04 | Submit inconsistent batch genealogy evidence | Preserve rework links between batches. Show the conflict to the assigned reviewer |
| I05-05 | Exercise the recall accounting control | Do not double count recovered goods. No unapproved change to the final record |
| I05-06 | Introduce a real-world exception | Missing supplier lot evidence keeps affected stock on hold for the quality owner. |
| I05-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I05-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I05-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I05-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I05-11 | Split and recombined lots. One component lot enters batches A and B. Both contribute to rework C. Traverse both paths and retain references to the original holds. | Count final C once. Report any remaining A and B separately and verify that no intermediate quantity also appears as finished stock. |

**Sign-off.** The batch recorder demonstrates the normal route and the quality lead checks the exception route. Reconcile trace coverage, outstanding recall units with the same source population. These are proposed tests. No software result is implied.
