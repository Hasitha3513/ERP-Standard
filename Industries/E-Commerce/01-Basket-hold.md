# I49.01 · Basket hold

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Reserve eligible catalogue quantities. This is step 1 of the e commerce process **Online order settlement**.

## Evidence and screen

Present channel, cart, reserved units, expiry together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized e commerce source document and its effective policy.
2. Reserve eligible catalogue quantities. Open a new basket hold record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** An expired hold cannot guarantee stock.
4. Pass the accepted revision and unresolved quantities to [Gateway event](02-Gateway-event.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Channel operator | Capture, correct a draft and submit basket hold evidence | Assigned scope only. Cannot approve own exception |
| Settlement reviewer | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M20.01 · Online catalogue](../../E-Commerce/Online-catalogue.md) | `channel`, `listing` |
| [M20.02 · Cart and checkout](../../E-Commerce/Cart-and-checkout.md) | `cart`, `cart_item` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **an expired hold cannot guarantee stock**. Show the unresolved item to the settlement reviewer, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
