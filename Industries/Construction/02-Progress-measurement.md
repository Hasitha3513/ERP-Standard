# I06.02 · Progress measurement

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Compare measured work with authorized ceiling. This is step 2 of the construction process **Contract certification**.

## Evidence and screen

Show period, cumulative work, signed change side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Site baseline](01-Site-baseline.md) record and identify the lines still eligible for this step.
2. Compare measured work with authorized ceiling. Compare the input to **Site baseline**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Flag decreases for correction review.
4. Pass the accepted revision and unresolved quantities to [Retention release](03-Retention-release.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Quantity surveyor | Capture, correct a draft and submit progress measurement evidence | Assigned scope only. Cannot approve own exception |
| Contract manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M28.02 · Work breakdown and resources](../../Projects/Work-breakdown-and-resources.md) | `project_task`, `resource_booking`, `task_dependency` |
| [M28.04 · Variations](../../Projects/Variations.md) | `variation`, `variation_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **flag decreases for correction review**. Show the unresolved item to the contract manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
