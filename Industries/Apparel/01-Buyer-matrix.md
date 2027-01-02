# I04.01 · Buyer matrix

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Freeze the accepted size breakdown. This is step 1 of the apparel process **Style production**.

## Evidence and screen

Present style, colour, size, ordered units together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized apparel source document and its effective policy.
2. Freeze the accepted size breakdown. Open a new buyer matrix record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not pool different buyer revisions.
4. Pass the accepted revision and unresolved quantities to [Cut bundles](02-Cut-bundles.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Merchandiser | Capture, correct a draft and submit buyer matrix evidence | Assigned scope only. Cannot approve own exception |
| Production manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M34.02 · Design revisions](../../Product-Lifecycle/Design-revisions.md) | `design_record`, `design_version` |
| [M03.04 · Products and variants](../../Master-Data/Products-and-variants.md) | `product`, `variant` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not pool different buyer revisions**. Show the unresolved item to the production manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
