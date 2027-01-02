# I11 · Acceptance exercises

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

Use separate synthetic tenants with the same reference number, two assigned operators and an independent claims reviewer. Record observed results in the [review template](../../V3/Assurance.md).

| ID | Exercise | Expected evidence |
|---|---|---|
| I11-01 | Reproduce the main calculation | For an 8000 charge with 5000 confirmed payer share and 3000 agreed patient share the split balances. A 4500 remittance leaves 500 for review. |
| I11-02 | Independently calculate remittance completion | 4500 received against 5000 approved gives 90 percent and leaves 500 under review. |
| I11-03 | Challenge the encounter registration rule | Keep clinical details in the authorized clinical system. Preserve the source evidence |
| I11-04 | Submit inconsistent charge authorization evidence | Do not infer clinical necessity or approval. Show the conflict to the assigned reviewer |
| I11-05 | Exercise the claim remittance control | Disputed charges stay in review. No unapproved change to the final record |
| I11-06 | Introduce a real-world exception | A rejected claim must not generate a duplicate patient invoice or publish restricted encounter details. |
| I11-07 | Replay a confirmed operation twice | Same acknowledgement and one business outcome |
| I11-08 | Submit different changes against one revision simultaneously | Only one current revision. The second writer reviews the conflict |
| I11-09 | Request another tenant's matching reference through search, report and export | No record, files or aggregate disclosure |
| I11-10 | Withdraw approval after changing the evidence | The prior review cannot authorize the revised outcome |
| I11-11 | Overlapping payer replies. Two payer messages reference the same administrative service. Match each to the authorized responsibility order before any patient statement is issued. | A corrected payer reply supersedes its earlier version. A separate secondary payer may apply only to the unresolved portion under approved evidence. |

**Sign-off.** The admissions officer demonstrates the normal route and the claims reviewer checks the exception route. Reconcile unmatched remittances, disputed claims with the same source population. These are proposed tests. No software result is implied.
