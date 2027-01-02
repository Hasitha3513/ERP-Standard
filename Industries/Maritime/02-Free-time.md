# I29.02 · Free time

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Select the applicable agreed counting rule. This is step 2 of the maritime process **Container turnaround**.

## Evidence and screen

Show agreement, start date, included days, calendar side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Container custody](01-Container-custody.md) record and identify the lines still eligible for this step.
2. Select the applicable agreed counting rule. Compare the input to **Container custody**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Do not mix terminal and off-site charges.
4. Pass the accepted revision and unresolved quantities to [Delay billing](03-Delay-billing.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Shipping coordinator | Capture, correct a draft and submit free time evidence | Assigned scope only. Cannot approve own exception |
| Freight controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) | `sales_agreement`, `agreement_line` |
| [M03.06 · Calendars and holidays](../../Master-Data/Calendars-and-holidays.md) | `calendar`, `calendar_day`, `work_pattern` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not mix terminal and off-site charges**. Show the unresolved item to the freight controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
