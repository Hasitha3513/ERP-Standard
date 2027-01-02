# I55 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent contract manager. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I55-01 | Reproduce the main calculation | Daily counts 10, 12 and 8 give 30 pallet-days. At 50 per pallet-day the charge is 1500. |
| I55-02 | Independently calculate pallet capacity usage | 72 positions occupied out of 90 usable give 80 percent. |
| I55-03 | Challenge the client custody rule | Keep same-SKU inventory separated by owner. Preserve the source evidence |
| I55-04 | Submit inconsistent occupancy events evidence | Internal moves cannot create extra pallet-days. Show the conflict to the assigned reviewer |
| I55-05 | Exercise the storage statement control | Exclude another client from statements. No unapproved change to the final record |
| I55-06 | Introduce a real-world exception | An exit recorded after statement close requires evidence and a linked adjustment. |
| I55-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I55-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I55-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I55-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I55-11 | Pallet ownership change. A customer authorizes title transfer to another client while the pallet stays in the same bin. Verify both mandates and effective cutoff. | End one chargeable ownership interval before starting the next. Total client pallet-days must not exceed physical occupancy under the selected policy. |

**Sign-off.** The warehouse clerk demonstrates the normal route and the contract manager checks the exception route. Reconcile pallet-days, occupancy discrepancies with the same source population. These are proposed tests. No software result is implied.
