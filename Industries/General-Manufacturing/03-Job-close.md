# I13.03 · Job close

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile work in progress. This is step 3 of the general manufacturing process **Discrete production**.

## Evidence and screen

Include actual issues, output, conversion cost, scrap on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Material netting](02-Material-netting.md) record and identify the lines still eligible for this step.
2. Reconcile work in progress. Compare with **Material netting** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Block closure with unexplained consumption.
4. Compare the approved outcome with **first-pass yield** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Production planner | Capture, correct a draft and submit job close evidence | Assigned scope only. Cannot approve own exception |
| Plant manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) | `production_batch`, `production_output` |
| [M26.07 · WIP and production costing](../../Manufacturing/WIP-and-production-costing.md) | `job_cost`, `cost_element` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **block closure with unexplained consumption**. Show the unresolved item to the plant manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
