# I46.03 · Herd census

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile individual and group totals. This is step 3 of the livestock process **Herd register**.

## Evidence and screen

Include opening, additions, exits, counted on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Group movement](02-Group-movement.md) record and identify the lines still eligible for this step.
2. Reconcile individual and group totals. Compare with **Group movement** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Record unexplained missing tags for review.
4. Compare the approved outcome with **census coverage** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Farm recorder | Capture, correct a draft and submit herd census evidence | Assigned scope only. Cannot approve own exception |
| Herd manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.06 · Physical counts](../../Inventory/Physical-counts.md) | `stock_count`, `count_line`, `recount` |
| [M32.01 · Metrics and models](../../Reporting/Metrics-and-models.md) | `metric`, `metric_source` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **record unexplained missing tags for review**. Show the unresolved item to the herd manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
