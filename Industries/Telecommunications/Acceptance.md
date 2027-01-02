# I25 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent billing controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I25-01 | Reproduce the main calculation | Usage 1250 with 1000 included and sample rate 2 produces 500 extra. Repeating a usage batch leaves 500. |
| I25-02 | Independently calculate unrated event rate | 12 events without a rule among 600 unique events give 2 percent. |
| I25-03 | Challenge the plan activation rule | Keep network provisioning separate from billing. Preserve the source evidence |
| I25-04 | Submit inconsistent usage mediation evidence | Reject duplicates and isolate late events. Show the conflict to the assigned reviewer |
| I25-05 | Exercise the allowance rating control | Preserve old tariff versions for corrections. No unapproved change to the final record |
| I25-06 | Introduce a real-world exception | An event received after invoice close enters a linked adjustment run. |
| I25-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I25-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I25-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I25-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I25-11 | Plan change during a session. A subscriber switches plans midway through a measured period. Determine whether verified usage can be split by event time under the contract. | If only an aggregate reading exists, seek an approved allocation method. Do not invent a timestamp or grant two full allowances. |

**Sign-off.** The service administrator demonstrates the normal route and the billing controller checks the exception route. Reconcile unrated usage, disputed charges with the same source population. These are proposed tests. No software result is implied.
