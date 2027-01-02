# I14.02 · Document review

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Resolve count discrepancies. This is step 2 of the import export process **Shipment costing**.

## Evidence and screen

Show packing count, declared count, clearance evidence side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Shipment file](01-Shipment-file.md) record and identify the lines still eligible for this step.
2. Resolve count discrepancies. Compare the input to **Shipment file**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** An internal correction is not clearance.
4. Pass the accepted revision and unresolved quantities to [Landed allocation](03-Landed-allocation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Trade officer | Capture, correct a draft and submit document review evidence | Assigned scope only. Cannot approve own exception |
| Cost controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M30.03 · Customs and duties](../../Trade/Customs-and-duties.md) | `customs_entry`, `declaration_line` |
| [M30.05 · Document discrepancies](../../Trade/Document-discrepancies.md) | `trade_discrepancy`, `document_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **an internal correction is not clearance**. Show the unresolved item to the cost controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
