# I24.02 · Cost attribution

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Split shared expenses between approved grants. This is step 2 of the ngos and nonprofits process **Restricted grant delivery**.

## Evidence and screen

Show invoice, project, donor share, evidence side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Grant terms](01-Grant-terms.md) record and identify the lines still eligible for this step.
2. Split shared expenses between approved grants. Compare the input to **Grant terms**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Prevent reporting one cost twice.
4. Pass the accepted revision and unresolved quantities to [Donor report](03-Donor-report.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Programme officer | Capture, correct a draft and submit cost attribution evidence | Assigned scope only. Cannot approve own exception |
| Grant controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M13.02 · Receipts and mileage claims](../../Expenses/Receipts-and-mileage-claims.md) | `expense_claim`, `expense_item` |
| [M08.12 · Cost allocation and overheads](../../Accounts/Cost-allocation-and-overheads.md) | `allocation_run`, `allocation_share` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **prevent reporting one cost twice**. Show the unresolved item to the grant controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
