# I17.02 · Term enrolment

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Check prerequisites and overlapping sessions. This is step 2 of the university process **Academic credits**.

## Evidence and screen

Show student, course, capacity, conflict side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Programme structure](01-Programme-structure.md) record and identify the lines still eligible for this step.
2. Check prerequisites and overlapping sessions. Compare the input to **Programme structure**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Protect reserved and waitlisted seats.
4. Pass the accepted revision and unresolved quantities to [Results and progression](03-Results-and-progression.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Faculty administrator | Capture, correct a draft and submit term enrolment evidence | Assigned scope only. Cannot approve own exception |
| Academic registrar | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M37.01 · Delegated access](../../Portals/Delegated-access.md) | `portal_mandate`, `portal_scope` |
| [M04.02 · Approval inbox](../../Workflow/Approval-inbox.md) | `approval_case`, `approval_task`, `approval_history` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **protect reserved and waitlisted seats**. Show the unresolved item to the academic registrar, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
