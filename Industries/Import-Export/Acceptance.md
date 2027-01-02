# I14 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent cost controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I14-01 | Reproduce the main calculation | Freight of 12000 across 150 kg and 250 kg produces 4500 and 7500. Their sum must equal 12000. |
| I14-02 | Independently calculate landed unit cost | 20000 value and 4500 charges over 100 units give 245 per unit. |
| I14-03 | Challenge the shipment file rule | Retain original currency evidence. Preserve the source evidence |
| I14-04 | Submit inconsistent document review evidence | An internal correction is not clearance. Show the conflict to the assigned reviewer |
| I14-05 | Exercise the landed allocation control | Exclude duplicate charges and zero denominators. No unapproved change to the final record |
| I14-06 | Introduce a real-world exception | Late freight requires splitting the adjustment between sold and remaining quantities under reviewed policy. |
| I14-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I14-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I14-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I14-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I14-11 | One shipment in two receipts. A shipment arrives in two deliveries. Link the customs entry and charge pool to each actual receipt line, retaining provisional allocations. | On the second receipt reconcile the difference between provisional and final shares. Never apply the whole freight invoice to both receipts. |

**Sign-off.** The trade officer demonstrates the normal route and the cost controller checks the exception route. Reconcile unallocated charges, clearance delays with the same source population. These are proposed tests. No software result is implied.
