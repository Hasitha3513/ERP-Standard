# I18.02 · Reservation terms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reserve a unit against agreed evidence. This is step 2 of the real estate process **Property transactions**.

## Evidence and screen

Show buyer, booking expiry, deposit, version side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Unit availability](01-Unit-availability.md) record and identify the lines still eligible for this step.
2. Reserve a unit against agreed evidence. Compare the input to **Unit availability**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not recognize a deposit as final handover.
4. Pass the accepted revision and unresolved quantities to [Instalment ledger](03-Instalment-ledger.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Property officer | Capture, correct a draft and submit reservation terms evidence | Assigned scope only. Cannot approve own exception |
| Portfolio manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) | `sales_agreement`, `agreement_line` |
| [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) | `document`, `file_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not recognize a deposit as final handover**. Show the unresolved item to the portfolio manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
