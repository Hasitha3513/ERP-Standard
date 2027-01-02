# I53 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent transport controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I53-01 | Reproduce the main calculation | 100 km costing 5000 and 300 km costing 9000 give 14000 over 400 km or 35 per km. |
| I53-02 | Independently calculate fleet availability | 40 blocked out of 400 eligible hours leaves 90 percent available. |
| I53-03 | Challenge the vehicle availability rule | An unresolved blocking repair prevents dispatch. Preserve the source evidence |
| I53-04 | Submit inconsistent trip log evidence | Isolate meter replacements and missing distances. Show the conflict to the assigned reviewer |
| I53-05 | Exercise the cost comparison control | Exclude missing distance and disclose omitted trips. No unapproved change to the final record |
| I53-06 | Introduce a real-world exception | A zero-distance repair cost must remain visible in the full cost report even when excluded from trip rates. |
| I53-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I53-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I53-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I53-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I53-11 | Replacement vehicle. A driver transfers a route to another vehicle after a breakdown. End the first vehicle log and open the second with its own meter reading. | Sum the two valid distances. Do not subtract an odometer from a different vehicle or duplicate the route delivery. |

**Sign-off.** The fleet officer demonstrates the normal route and the transport controller checks the exception route. Reconcile cost per kilometre, excluded distance with the same source population. These are proposed tests. No software result is implied.
