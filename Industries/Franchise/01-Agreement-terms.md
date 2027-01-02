# I40.01 · Agreement terms

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm agreement effective at sale time. This is step 1 of the franchise process **Franchise settlement**.

## Evidence and screen

Present outlet, brand, territory, rate version together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized franchise source document and its effective policy.
2. Confirm agreement effective at sale time. Open a new agreement terms record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not share unrestricted outlet data.
4. Pass the accepted revision and unresolved quantities to [Sales declaration](02-Sales-declaration.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Outlet accountant | Capture, correct a draft and submit agreement terms evidence | Assigned scope only. Cannot approve own exception |
| Franchise controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M18.02 · Sales agreements](../../Sales/Sales-agreements.md) | `sales_agreement`, `agreement_line` |
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not share unrestricted outlet data**. Show the unresolved item to the franchise controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
