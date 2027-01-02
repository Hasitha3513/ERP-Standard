# I27.03 · District variance

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Compare accounted use and supply. This is step 3 of the water process **District water accounting**.

## Evidence and screen

Include inflow, billed, authorized unbilled, storage change on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Consumption aggregation](02-Consumption-aggregation.md) record and identify the lines still eligible for this step.
2. Compare accounted use and supply. Compare with **Consumption aggregation** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Variance alone cannot prove physical leakage.
4. Compare the approved outcome with **unexplained inflow share** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Meter analyst | Capture, correct a draft and submit district variance evidence | Assigned scope only. Cannot approve own exception |
| District manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) | `metric`, `metric_source` |
| [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) | `lineage_review`, `lineage_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **variance alone cannot prove physical leakage**. Show the unresolved item to the district manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
