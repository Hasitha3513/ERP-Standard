# I45.01 · Landing receipt

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record verified landing weight. This is step 1 of the fisheries process **Landing and auction**.

## Evidence and screen

Present vessel reference, lot, net kg, owner together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized fisheries source document and its effective policy.
2. Record verified landing weight. Open a new landing receipt record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Preserve separate owner lots.
4. Pass the accepted revision and unresolved quantities to [Auction lots](02-Auction-lots.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Landing clerk | Capture, correct a draft and submit landing receipt evidence | Assigned scope only. Cannot approve own exception |
| Auction supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M22.08 · Consignment ownership](../../Inventory/Consignment-ownership.md) | `consignment`, `consignment_line` |
| [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) | `lot`, `serial` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve separate owner lots**. Show the unresolved item to the auction supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
