# I41.02 · Trading record

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Summarize qualifying net activity. This is step 2 of the cooperative process **Member patronage**.

## Evidence and screen

Show member, transaction, eligible value, return side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Member register](01-Member-register.md) record and identify the lines still eligible for this step.
2. Summarize qualifying net activity. Compare the input to **Member register**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Keep member shares separate from trade.
4. Pass the accepted revision and unresolved quantities to [Approved allocation](03-Approved-allocation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Member registrar | Capture, correct a draft and submit trading record evidence | Assigned scope only. Cannot approve own exception |
| Committee reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) | `pos_sale`, `pos_item`, `pos_tax` |
| [M18.07 · Returns and credit notes](../../Sales/Returns-and-credit-notes.md) | `sales_return`, `return_line`, `credit_note` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep member shares separate from trade**. Show the unresolved item to the committee reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
