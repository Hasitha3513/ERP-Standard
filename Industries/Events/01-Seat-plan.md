# I38.01 · Seat plan

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Freeze the approved commercial seat plan. This is step 1 of the events process **Ticketed events**.

## Evidence and screen

Present venue, zone, event, sellable capacity together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized events source document and its effective policy.
2. Freeze the approved commercial seat plan. Open a new seat plan record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude blocked capacity.
4. Pass the accepted revision and unresolved quantities to [Ticket hold](02-Ticket-hold.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Box office agent | Capture, correct a draft and submit seat plan evidence | Assigned scope only. Cannot approve own exception |
| Event controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M20.01 · Online catalogue](../../E-Commerce/Online-catalogue.md) | `channel`, `listing` |
| [M35.04 · Available to promise](../../Planning/Available-to-promise.md) | `promise_request`, `promise_slice` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude blocked capacity**. Show the unresolved item to the event controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
