# I27.02 · Consumption aggregation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Normalize verified consumption to one unit. This is step 2 of the water process **District water accounting**.

## Evidence and screen

Show connection, verified volume, adjustment, unit side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Zone register](01-Zone-register.md) record and identify the lines still eligible for this step.
2. Normalize verified consumption to one unit. Compare the input to **Zone register**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Separate estimates from actual reads.
4. Pass the accepted revision and unresolved quantities to [District variance](03-District-variance.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Meter analyst | Capture, correct a draft and submit consumption aggregation evidence | Assigned scope only. Cannot approve own exception |
| District manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M38.02 · Usage and allowances](../../Contract-Billing/Usage-and-allowances.md) | `usage_period`, `usage_reading` |
| [M33.03 · CSV imports and mapping](../../Integrations/CSV-imports-and-mapping.md) | `import_batch`, `import_row` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **separate estimates from actual reads**. Show the unresolved item to the district manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
