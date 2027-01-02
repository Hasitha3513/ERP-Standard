# I11.01 · Encounter registration

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Link outpatient or inpatient administrative episode. This is step 1 of the healthcare and hospitals process **Hospital administration**.

## Evidence and screen

Present encounter, payer reference, visit type, booking together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized healthcare and hospitals source document and its effective policy.
2. Link outpatient or inpatient administrative episode. Open a new encounter registration record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Keep clinical details in the authorized clinical system.
4. Pass the accepted revision and unresolved quantities to [Charge authorization](02-Charge-authorization.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Admissions officer | Capture, correct a draft and submit encounter registration evidence | Assigned scope only. Cannot approve own exception |
| Claims reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) | `ticket`, `ticket_event` |
| [M37.01 · Delegated access](../../Portals/Delegated-access.md) | `portal_mandate`, `portal_scope` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **keep clinical details in the authorized clinical system**. Show the unresolved item to the claims reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
