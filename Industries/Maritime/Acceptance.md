# I29 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent freight controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I29-01 | Reproduce the main calculation | For an agreed 9 counted days with 5 free and 1 waived, 3 days at 2000 give 6000. |
| I29-02 | Independently calculate average container dwell | Stays of 3, 5 and 10 days average 6 days. Open stays require separate ageing. |
| I29-03 | Challenge the container custody rule | Preserve original terminal timestamps. Preserve the source evidence |
| I29-04 | Submit inconsistent free time evidence | Do not mix terminal and off-site charges. Show the conflict to the assigned reviewer |
| I29-05 | Exercise the delay billing control | Exclude waived days only once. No unapproved change to the final record |
| I29-06 | Introduce a real-world exception | Conflicting gate evidence keeps the disputed line on hold while other containers reconcile. |
| I29-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I29-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I29-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I29-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I29-11 | Free-time extension. A carrier approves two additional days after a preliminary detention statement. Verify effective container IDs, dates and existing waivers. | Apply only newly covered calendar days. A waiver already counted as a free day cannot reduce a second charge. |

**Sign-off.** The shipping coordinator demonstrates the normal route and the freight controller checks the exception route. Reconcile container dwell, disputed detention with the same source population. These are proposed tests. No software result is implied.
