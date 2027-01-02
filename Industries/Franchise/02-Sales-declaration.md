# I40.02 · Sales declaration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match summarized outlet totals. This is step 2 of the franchise process **Franchise settlement**.

## Evidence and screen

Show outlet period, accepted sales, exclusions, returns side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Agreement terms](01-Agreement-terms.md) record and identify the lines still eligible for this step.
2. Match summarized outlet totals. Compare the input to **Agreement terms**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Remove duplicate reporting batches.
4. Pass the accepted revision and unresolved quantities to [Royalty statement](03-Royalty-statement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Outlet accountant | Capture, correct a draft and submit sales declaration evidence | Assigned scope only. Cannot approve own exception |
| Franchise controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) | `pos_sale`, `pos_item`, `pos_tax` |
| [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) | `lineage_review`, `lineage_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **remove duplicate reporting batches**. Show the unresolved item to the franchise controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
