# I20.02 · Claim assessment

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Record the authorized assessor outcome. This is step 2 of the insurance process **Claims administration**.

## Evidence and screen

Show claim, evidence, authorized amount, prior decision side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Policy snapshot](01-Policy-snapshot.md) record and identify the lines still eligible for this step.
2. Record the authorized assessor outcome. Compare the input to **Policy snapshot**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Flag overlapping or duplicate incidents.
4. Pass the accepted revision and unresolved quantities to [Settlement control](03-Settlement-control.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Claims handler | Capture, correct a draft and submit claim assessment evidence | Assigned scope only. Cannot approve own exception |
| Claims supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) | `ticket`, `ticket_event` |
| [M04.02 · Approval inbox](../../Workflow/Approval-inbox.md) | `approval_case`, `approval_task`, `approval_history` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **flag overlapping or duplicate incidents**. Show the unresolved item to the claims supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
