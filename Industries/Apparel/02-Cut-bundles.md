# I04.02 · Cut bundles

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Trace fabric into sewing bundles. This is step 2 of the apparel process **Style production**.

## Evidence and screen

Show roll, shade, cut count, bundle side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Buyer matrix](01-Buyer-matrix.md) record and identify the lines still eligible for this step.
2. Trace fabric into sewing bundles. Compare the input to **Buyer matrix**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Keep incompatible shades separate.
4. Pass the accepted revision and unresolved quantities to [Ratio packing](03-Ratio-packing.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Merchandiser | Capture, correct a draft and submit cut bundles evidence | Assigned scope only. Cannot approve own exception |
| Production manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M26.02 · Bills of materials](../../Manufacturing/Bills-of-materials.md) | `bom`, `bom_item` |
| [M26.04 · Work orders and consumption](../../Manufacturing/Work-orders-and-consumption.md) | `production_order`, `production_input`, `operation_result` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep incompatible shades separate**. Show the unresolved item to the production manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
