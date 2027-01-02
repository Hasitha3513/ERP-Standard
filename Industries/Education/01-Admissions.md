# I10.01 · Admissions

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Confirm place and authorized guardian. This is step 1 of the school education process **School administration**.

## Evidence and screen

Present student reference, guardian, cohort, year together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized school education source document and its effective policy.
2. Confirm place and authorized guardian. Open a new admissions record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Do not expose sibling records through shared contacts.
4. Pass the accepted revision and unresolved quantities to [Class and assessment](02-Class-and-assessment.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| School registrar | Capture, correct a draft and submit admissions evidence | Assigned scope only. Cannot approve own exception |
| Principal | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) | `party`, `party_address`, `party_role` |
| [M37.01 · Delegated access](../../Portals/Delegated-access.md) | `portal_mandate`, `portal_scope` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **do not expose sibling records through shared contacts**. Show the unresolved item to the principal, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
