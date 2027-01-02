# I42.02 · Factory pooling

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Link input lots to output batches. This is step 2 of the tea plantations process **Estate leaf accounting**.

## Evidence and screen

Show delivery lot, batch, accepted kg, quality status side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Leaf intake](01-Leaf-intake.md) record and identify the lines still eligible for this step.
2. Link input lots to output batches. Compare the input to **Leaf intake**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Keep rejected inputs outside eligible weights.
4. Pass the accepted revision and unresolved quantities to [Grower statement](03-Grower-statement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Leaf receiving clerk | Capture, correct a draft and submit factory pooling evidence | Assigned scope only. Cannot approve own exception |
| Factory manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |
| [M26.05 · Outputs and scrap](../../Manufacturing/Outputs-and-scrap.md) | `production_batch`, `production_output` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep rejected inputs outside eligible weights**. Show the unresolved item to the factory manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
