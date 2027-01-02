# I59 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent station manager. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I59-01 | Reproduce the main calculation | Meter rises from 1000 to 1600 with 10 approved non-sale units. Receipts cover 585 units, leaving 5 unexplained. |
| I59-02 | Independently calculate cash drawer difference | Opening 2000, sales 14000, drop 12000 and count 3900 leave a 100 shortage. |
| I59-03 | Challenge the shift register rule | Handle resets separately. Preserve the source evidence |
| I59-04 | Submit inconsistent sales allocation evidence | Separate non-sale movements from customer receipts. Show the conflict to the assigned reviewer |
| I59-05 | Exercise the tender handover control | Account sales must not increase cash due. No unapproved change to the final record |
| I59-06 | Introduce a real-world exception | Missing commercial readings keep the comparison provisional and require authorized review. |
| I59-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I59-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I59-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I59-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I59-11 | Shift boundary. A sale starts before drawer close but payment is confirmed later. Retain the meter interval, transaction reference and both shift identifiers. | Apply the documented cutoff once. Show any timing difference separately until the next shift reconciliation confirms it. |

**Sign-off.** The shift cashier demonstrates the normal route and the station manager checks the exception route. Reconcile volume discrepancy, drawer variance with the same source population. These are proposed tests. No software result is implied.
