# I56 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent delivery supervisor. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I56-01 | Reproduce the main calculation | Ten parcels at 1000 each with eight successful COD collections produce 8000. Remitting 7500 leaves 500 unremitted. |
| I56-02 | Independently calculate first-attempt delivery | Eight first-attempt deliveries among ten parcels give 80 percent. |
| I56-03 | Challenge the parcel acceptance rule | Prevent duplicate intake scans. Preserve the source evidence |
| I56-04 | Submit inconsistent attempt history evidence | Do not mark failed attempts as delivered. Show the conflict to the assigned reviewer |
| I56-05 | Exercise the cod remittance control | Exclude uncollected returns from seller payout. No unapproved change to the final record |
| I56-06 | Introduce a real-world exception | An offline confirmation arriving after a return scan requires investigation before remittance. |
| I56-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I56-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I56-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I56-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I56-11 | Return to sender. Multiple attempts fail and a parcel is returned to the sender. Obtain signed return evidence and resolve any recorded collection attempt. | No seller payout is due on uncollected COD. Keep any approved return-service fee on a separate service line. |

**Sign-off.** The depot coordinator demonstrates the normal route and the delivery supervisor checks the exception route. Reconcile first-attempt success, pending remittances with the same source population. These are proposed tests. No software result is implied.
