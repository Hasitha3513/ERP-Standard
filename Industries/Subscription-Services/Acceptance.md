# I51 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent billing manager. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I51-01 | Reproduce the main calculation | A 3000 fee over 30 days with five distinct paused days becomes 2500. Twenty excess units at 2 add 40. |
| I51-02 | Independently calculate renewal rate | 18 renewed from 24 eligible agreements give 75 percent. |
| I51-03 | Challenge the service periods rule | Keep tenant fees separate from provider charges. Preserve the source evidence |
| I51-04 | Submit inconsistent pause accounting evidence | Do not subtract the same date twice. Show the conflict to the assigned reviewer |
| I51-05 | Exercise the charge run control | Do not charge an interval twice. No unapproved change to the final record |
| I51-06 | Introduce a real-world exception | Backdated cancellation after issue needs a linked credit rather than editing the issued bill. |
| I51-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I51-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I51-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I51-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I51-11 | Backdated service credit. A service pause is authorized after the invoice has been issued. Intersect it with the prior charged dates and subtract any credited days. | Issue a linked adjustment for the newly eligible days only. Keep the old invoice rendering and original service history. |

**Sign-off.** The contract officer demonstrates the normal route and the billing manager checks the exception route. Reconcile net recurring charges, paused accounts with the same source population. These are proposed tests. No software result is implied.
