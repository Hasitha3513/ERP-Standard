# I37.02 · Supplier allotment

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Check every component before confirmation. This is step 2 of the travel process **Tour packages**.

## Evidence and screen

Show hotel rooms, transport seats, release date, reference side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Itinerary](01-Itinerary.md) record and identify the lines still eligible for this step.
2. Check every component before confirmation. Compare the input to **Itinerary**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Release provisional holds on failure.
4. Pass the accepted revision and unresolved quantities to [Departure costing](03-Departure-costing.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Travel consultant | Capture, correct a draft and submit supplier allotment evidence | Assigned scope only. Cannot approve own exception |
| Tour manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M21.04 · Purchase agreements](../../Procurement/Purchase-agreements.md) | `purchase_agreement`, `purchase_rate` |
| [M35.04 · Available to promise](../../Planning/Available-to-promise.md) | `promise_request`, `promise_slice` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **release provisional holds on failure**. Show the unresolved item to the tour manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
