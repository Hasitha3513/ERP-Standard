# I56.02 · Attempt history

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record every delivery attempt. This is step 2 of the courier process **Parcel delivery**.

## Evidence and screen

Show parcel, attempt, delivery outcome, recipient proof side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Parcel acceptance](01-Parcel-acceptance.md) record and identify the lines still eligible for this step.
2. Record every delivery attempt. Compare the input to **Parcel acceptance**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not mark failed attempts as delivered.
4. Pass the accepted revision and unresolved quantities to [COD remittance](03-COD-remittance.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Depot coordinator | Capture, correct a draft and submit attempt history evidence | Assigned scope only. Cannot approve own exception |
| Delivery supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M24.05 · Proof of delivery](../../Transport/Proof-of-delivery.md) | `delivery_stop`, `delivery_detail` |
| [M33.05 · Retries and reconciliation](../../Integrations/Retries-and-reconciliation.md) | `integration_job`, `job_attempt`, `message_receipt` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not mark failed attempts as delivered**. Show the unresolved item to the delivery supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
