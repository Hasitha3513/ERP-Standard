# I48 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent club manager. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I48-01 | Reproduce the main calculation | A plan includes 10 visits. Eight completed plus one cancellation and one repeated scan leave two included visits. |
| I48-02 | Independently calculate court utilization | 300 occupied minutes in 480 available gives 62.5 percent. |
| I48-03 | Challenge the membership plan rule | Respect membership suspensions. Preserve the source evidence |
| I48-04 | Submit inconsistent court scheduling evidence | Reject conflicting exclusive bookings. Show the conflict to the assigned reviewer |
| I48-05 | Exercise the attendance credit control | Do not charge a cancelled eligible visit. No unapproved change to the final record |
| I48-06 | Introduce a real-world exception | A facility closure releases the reservation and restores any unused credit exactly once. |
| I48-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I48-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I48-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I48-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I48-11 | Membership freeze. A member freezes access after a future session is already reserved. Check freeze dates and entitlement rules before keeping or releasing the slot. | Restore eligible credits only once. Retain the original cancellation reason and distinguish it from a member no-show. |

**Sign-off.** The club coordinator demonstrates the normal route and the club manager checks the exception route. Reconcile court utilization, remaining visits with the same source population. These are proposed tests. No software result is implied.
