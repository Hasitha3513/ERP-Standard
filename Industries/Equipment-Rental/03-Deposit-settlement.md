# I50.03 · Deposit settlement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Offset only authorized charges. This is step 3 of the equipment rental process **Plant hire**.

## Evidence and screen

Include deposit, usage fee, approved damage, refund on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Meter handover](02-Meter-handover.md) record and identify the lines still eligible for this step.
2. Offset only authorized charges. Compare with **Meter handover** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Do not release a failed asset from maintenance.
4. Compare the approved outcome with **hire utilization** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Rental agent | Capture, correct a draft and submit deposit settlement evidence | Assigned scope only. Cannot approve own exception |
| Fleet supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M36.04 · Return inspection and settlement](../../Rentals/Return-inspection-and-settlement.md) | `rental_return`, `rental_settlement` |
| [M25.04 · Work orders and spares](../../Maintenance/Work-orders-and-spares.md) | `repair_order`, `repair_cost` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not release a failed asset from maintenance**. Show the unresolved item to the fleet supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
