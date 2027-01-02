# I16 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent authorized pharmacist. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I16-01 | Reproduce the main calculation | An approved inventory issue of 12 sealed packs with 7 already issued leaves 5 eligible. A request for 6 is held. |
| I16-02 | Independently calculate near-expiry stock | Of 40 units in the date window 8 are already quarantined. Report 32 available and 8 held. |
| I16-03 | Challenge the prescription intake rule | Only an authorized professional can clear a hold. Preserve the source evidence |
| I16-04 | Submit inconsistent batch issue evidence | Exclude expired and recalled stock. Show the conflict to the assigned reviewer |
| I16-05 | Exercise the partial fulfilment control | No automated substitutions or dosage decisions. No unapproved change to the final record |
| I16-06 | Introduce a real-world exception | Return disputed goods to quarantine and preserve the original authorization history. |
| I16-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I16-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I16-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I16-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I16-11 | Multiple collection visits. A verified issue is collected over two visits. Look up the same external authorization and prior issue record before accepting another collection. | A renewed external authorization must have its own reference. Neither the old unused balance nor a returned pack automatically grants new issue authority. |

**Sign-off.** The dispensing clerk demonstrates the normal route and the authorized pharmacist checks the exception route. Reconcile held requests, near-expiry stock with the same source population. These are proposed tests. No software result is implied.
