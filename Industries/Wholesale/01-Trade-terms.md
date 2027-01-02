# I54.01 · Trade terms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Select active wholesale terms. This is step 1 of the wholesale process **Bulk order pricing**.

## Evidence and screen

Present customer group, pack factor, quantity break, expiry together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized wholesale source document and its effective policy.
2. Select active wholesale terms. Open a new trade terms record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not mix cartons and units.
4. Pass the accepted revision and unresolved quantities to [Credit reservation](02-Credit-reservation.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Account executive | Capture, correct a draft and submit trade terms evidence | Assigned scope only. Cannot approve own exception |
| Credit manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.05 · Units and conversions](../../Master-Data/Units-and-conversions.md) | `unit`, `conversion` |
| [M03.07 · Pricing and currencies](../../Master-Data/Pricing-and-currencies.md) | `price_list`, `price_band` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not mix cartons and units**. Show the unresolved item to the credit manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
