# I17.01 · Programme structure

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Publish the approved curriculum revision. This is step 1 of the university process **Academic credits**.

## Evidence and screen

Present programme, course, prerequisite, credits together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized university source document and its effective policy.
2. Publish the approved curriculum revision. Open a new programme structure record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not apply a later curriculum retrospectively.
4. Pass the accepted revision and unresolved quantities to [Term enrolment](02-Term-enrolment.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Faculty administrator | Capture, correct a draft and submit programme structure evidence | Assigned scope only. Cannot approve own exception |
| Academic registrar | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.06 · Calendars and holidays](../../Master-Data/Calendars-and-holidays.md) | `calendar`, `calendar_day`, `work_pattern` |
| [M05.02 · Print templates](../../Documents/Print-templates.md) | `print_template`, `template_revision` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not apply a later curriculum retrospectively**. Show the unresolved item to the academic registrar, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
