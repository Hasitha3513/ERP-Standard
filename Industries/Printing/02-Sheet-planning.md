# I33.02 · Sheet planning

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Estimate whole sheets needed. This is step 2 of the printing and packaging process **Print production**.

## Evidence and screen

Show finished units, impressions per sheet, setup sheets, stock side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Artwork control](01-Artwork-control.md) record and identify the lines still eligible for this step.
2. Estimate whole sheets needed. Compare the input to **Artwork control**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Use the approved layout only.
4. Pass the accepted revision and unresolved quantities to [Finishing count](03-Finishing-count.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Estimator | Capture, correct a draft and submit sheet planning evidence | Assigned scope only. Cannot approve own exception |
| Production lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.01 · Demand and MRP](../../Manufacturing/Demand-and-MRP.md) | `mrp_run`, `mrp_need` |
| [M26.08 · Finite scheduling and sequencing](../../Manufacturing/Finite-scheduling-and-sequencing.md) | `production_schedule`, `operation_slot` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **use the approved layout only**. Show the unresolved item to the production lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
