# I57.02 · Delivery evidence

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match independently confirmed delivery. This is step 2 of the media and advertising process **Advertising inventory**.

## Evidence and screen

Show placement, verified units, invalid units, cutoff side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Placement contract](01-Placement-contract.md) record and identify the lines still eligible for this step.
2. Match independently confirmed delivery. Compare the input to **Placement contract**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Remove repeated or rejected events.
4. Pass the accepted revision and unresolved quantities to [Makegood review](03-Makegood-review.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Campaign coordinator | Capture, correct a draft and submit delivery evidence evidence | Assigned scope only. Cannot approve own exception |
| Commercial manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) | `import_batch`, `import_row` |
| [M32.05 · Data lineage and quality](../../Reporting/Data-lineage-and-quality.md) | `lineage_review`, `lineage_check` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **remove repeated or rejected events**. Show the unresolved item to the commercial manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
