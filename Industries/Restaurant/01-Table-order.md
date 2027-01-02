# I15.01 · Table order

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Open a ticket and confirm item modifiers. This is step 1 of the restaurant process **Kitchen and table service**.

## Evidence and screen

Present table, seat, menu revision, modifier together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized restaurant source document and its effective policy.
2. Open a ticket and confirm item modifiers. Open a new table order record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not merge different table sessions.
4. Pass the accepted revision and unresolved quantities to [Kitchen dispatch](02-Kitchen-dispatch.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Server | Capture, correct a draft and submit table order evidence | Assigned scope only. Cannot approve own exception |
| Shift lead | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.01 · Register shifts](../../POS/Register-shifts.md) | `till_shift`, `cash_count` |
| [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) | `pos_sale`, `pos_item`, `pos_tax` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not merge different table sessions**. Show the unresolved item to the shift lead, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
