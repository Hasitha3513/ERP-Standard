# I19 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent independent controller. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I19-01 | Reproduce the main calculation | Core total 250000 versus settlement 245000 with 3000 confirmed timing leaves 2000 unexplained. |
| I19-02 | Independently calculate batch match rate | 48 of 50 references match, or 96 percent. Two require review regardless of aggregate balance. |
| I19-03 | Challenge the batch intake rule | Exclude customer credentials and raw account details. Preserve the source evidence |
| I19-04 | Submit inconsistent clearing comparison evidence | Do not net different currencies or dates. Show the conflict to the assigned reviewer |
| I19-05 | Exercise the suspense resolution control | Do not create balancing entries automatically. No unapproved change to the final record |
| I19-06 | Introduce a real-world exception | A duplicate settlement reference must not be counted twice or clear another branch. Core banking decisions remain external. |
| I19-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I19-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I19-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I19-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I19-11 | Unmatched reversal. An external reversal arrives before its original settlement batch. Hold the reference and request the missing original from the authorized record owner. | After matching, show the original and reversal separately at their value dates. Netting across unrelated customers or currencies is prohibited. |

**Sign-off.** The branch reconciler demonstrates the normal route and the independent controller checks the exception route. Reconcile suspense ageing, unmatched batches with the same source population. These are proposed tests. No software result is implied.
