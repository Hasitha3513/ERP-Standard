# I55.02 · Occupancy events

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Capture daily occupancy by agreement. This is step 2 of the third-party warehousing process **Third-party storage**.

## Evidence and screen

Show pallet, check-in, check-out, movement side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Client custody](01-Client-custody.md) record and identify the lines still eligible for this step.
2. Capture daily occupancy by agreement. Compare the input to **Client custody**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Internal moves cannot create extra pallet-days.
4. Pass the accepted revision and unresolved quantities to [Storage statement](03-Storage-statement.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Warehouse clerk | Capture, correct a draft and submit occupancy events evidence | Assigned scope only. Cannot approve own exception |
| Contract manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M23.02 · Handling units and putaway](../../Warehouse/Handling-units-and-putaway.md) | `handling_unit`, `putaway_task` |
| [M23.03 · Bin replenishment](../../Warehouse/Bin-replenishment.md) | `bin_transfer`, `bin_move` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **internal moves cannot create extra pallet-days**. Show the unresolved item to the contract manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
