# I35.03 · Weight reconciliation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reconcile same-grade material before job closure. This is step 3 of the jewellery process **Precious material custody**.

## Evidence and screen

Include finished metal, recoverable scrap, residual, approval on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Artisan issue](02-Artisan-issue.md) record and identify the lines still eligible for this step.
2. Reconcile same-grade material before job closure. Compare with **Artisan issue** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Investigate unexplained differences.
4. Compare the approved outcome with **custody variance rate** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Workshop issuer | Capture, correct a draft and submit weight reconciliation evidence | Assigned scope only. Cannot approve own exception |
| Independent custodian | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) | `production_batch`, `production_output` |
| [M22.06 · Physical counts](../../Inventory/Physical-counts.md) | `stock_count`, `count_line`, `recount` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **investigate unexplained differences**. Show the unresolved item to the independent custodian, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
