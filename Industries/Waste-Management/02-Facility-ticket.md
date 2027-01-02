# I47.02 · Facility ticket

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Link verified facility receipts. This is step 2 of the waste management process **Collection accounting**.

## Evidence and screen

Show load, facility, inbound mass, rejected mass side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Collection manifest](01-Collection-manifest.md) record and identify the lines still eligible for this step.
2. Link verified facility receipts. Compare the input to **Collection manifest**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Exclude duplicate weighbridge tickets.
4. Pass the accepted revision and unresolved quantities to [Service reconciliation](03-Service-reconciliation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Route clerk | Capture, correct a draft and submit facility ticket evidence | Assigned scope only. Cannot approve own exception |
| Facility supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) | `delivery_stop`, `delivery_detail` |
| [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) | `import_batch`, `import_row` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude duplicate weighbridge tickets**. Show the unresolved item to the facility supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
