# I28.01 · Segment inventory

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Load commercial capacity from authorized operations. This is step 1 of the airlines and aviation process **Passenger booking administration**.

## Evidence and screen

Present flight reference, date, cabin, approved seats together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized airlines and aviation source document and its effective policy.
2. Load commercial capacity from authorized operations. Open a new segment inventory record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** No dispatch or safety decisions.
4. Pass the accepted revision and unresolved quantities to [Booking hold](02-Booking-hold.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Reservations agent | Capture, correct a draft and submit segment inventory evidence | Assigned scope only. Cannot approve own exception |
| Commercial supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M33.01 · API clients and scopes](../../Integrations/API-clients-and-scopes.md) | `api_client`, `api_scope` |
| [M35.04 · Available to promise](../../Planning/Available-to-promise.md) | `promise_request`, `promise_slice` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **no dispatch or safety decisions**. Show the unresolved item to the commercial supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
