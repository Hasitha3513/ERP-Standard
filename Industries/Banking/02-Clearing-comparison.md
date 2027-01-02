# I19.02 · Clearing comparison

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match distinct clearing references. This is step 2 of the banking process **Branch settlement administration**.

## Evidence and screen

Show reference, signed amount, settlement date, status side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Batch intake](01-Batch-intake.md) record and identify the lines still eligible for this step.
2. Match distinct clearing references. Compare the input to **Batch intake**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not net different currencies or dates.
4. Pass the accepted revision and unresolved quantities to [Suspense resolution](03-Suspense-resolution.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Branch reconciler | Capture, correct a draft and submit clearing comparison evidence | Assigned scope only. Cannot approve own exception |
| Independent controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) | `statement`, `statement_line`, `bank_match` |
| [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) | `lineage_review`, `lineage_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not net different currencies or dates**. Show the unresolved item to the independent controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
