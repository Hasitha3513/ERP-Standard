# I10.02 · Class and assessment

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record attendance and moderated marks. This is step 2 of the school education process **School administration**.

## Evidence and screen

Show class, term, attendance, assessment side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Admissions](01-Admissions.md) record and identify the lines still eligible for this step.
2. Record attendance and moderated marks. Compare the input to **Admissions**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Missing marks must stay distinct from zero.
4. Pass the accepted revision and unresolved quantities to [Fee allocation](03-Fee-allocation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| School registrar | Capture, correct a draft and submit class and assessment evidence | Assigned scope only. Cannot approve own exception |
| Principal | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.06 · Calendars and holidays](../../Master-Data/Calendars-and-holidays.md) | `calendar`, `calendar_day`, `work_pattern` |
| [M05.02 · Print templates](../../Documents/Print-templates.md) | `print_template`, `template_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **missing marks must stay distinct from zero**. Show the unresolved item to the principal, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
