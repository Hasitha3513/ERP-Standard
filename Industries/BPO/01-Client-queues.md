# I60.01 · Client queues

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Define eligible work and response window. This is step 1 of the bpo and contact centres process **Client service delivery**.

## Evidence and screen

Present client, queue, work type, service target together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized bpo and contact centres source document and its effective policy.
2. Define eligible work and response window. Open a new client queues record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Keep customer queues and identities isolated.
4. Pass the accepted revision and unresolved quantities to [Effort review](02-Effort-review.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Team leader | Capture, correct a draft and submit client queues evidence | Assigned scope only. Cannot approve own exception |
| Account manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.01 · Contracts and warranty](../../Service/Contracts-and-warranty.md) | `service_contract`, `covered_unit` |
| [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) | `ticket`, `ticket_event` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep customer queues and identities isolated**. Show the unresolved item to the account manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
