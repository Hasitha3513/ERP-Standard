# I54.02 · Credit reservation

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reserve exposure for confirmed orders. This is step 2 of the wholesale process **Bulk order pricing**.

## Evidence and screen

Show open debt, active holds, proposed value, ceiling side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Trade terms](01-Trade-terms.md) record and identify the lines still eligible for this step.
2. Reserve exposure for confirmed orders. Compare the input to **Trade terms**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Avoid concurrent use of remaining credit.
4. Pass the accepted revision and unresolved quantities to [Bulk fulfilment](03-Bulk-fulfilment.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Account executive | Capture, correct a draft and submit credit reservation evidence | Assigned scope only. Cannot approve own exception |
| Credit manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.03 · Credit control](../../Sales/Credit-control.md) | `credit_profile`, `credit_review` |
| [M18.04 · Orders and backorders](../../Sales/Orders-and-backorders.md) | `sales_order`, `sales_line`, `order_address` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **avoid concurrent use of remaining credit**. Show the unresolved item to the credit manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
