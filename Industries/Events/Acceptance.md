# I38 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent event controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I38-01 | Reproduce the main calculation | 500 sellable places less 430 issued and 25 held leave 45. Two scans of one ticket count once. |
| I38-02 | Independently calculate attendance conversion | 387 admissions from 430 tickets give 90 percent. |
| I38-03 | Challenge the seat plan rule | Exclude blocked capacity. Preserve the source evidence |
| I38-04 | Submit inconsistent ticket hold evidence | Prevent concurrent claims on a seat. Show the conflict to the assigned reviewer |
| I38-05 | Exercise the entry reconciliation control | Do not treat retries as additional attendance. No unapproved change to the final record |
| I38-06 | Introduce a real-world exception | Late payment for a released seat requires a fresh allocation or refund review. |
| I38-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I38-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I38-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I38-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I38-11 | Admission during network outage. Two gates record the same ticket while offline. Preserve gate, local time and scan IDs and send the conflicting pair for reconciliation. | Attendance counts one ticket unless an approved reentry exists. Flag possible double entry separately and preserve both scans. |

**Sign-off.** The box office agent demonstrates the normal route and the event controller checks the exception route. Reconcile unused seats, duplicate admissions with the same source population. These are proposed tests. No software result is implied.
