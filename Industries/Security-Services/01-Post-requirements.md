# I36.01 · Post requirements

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Define contract coverage by interval. This is step 1 of the security service providers process **Guard service contracts**.

## Evidence and screen

Present client site, shift, required count, qualification together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized security service providers source document and its effective policy.
2. Define contract coverage by interval. Open a new post requirements record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude expired qualifications.
4. Pass the accepted revision and unresolved quantities to [Duty attendance](02-Duty-attendance.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Roster planner | Capture, correct a draft and submit post requirements evidence | Assigned scope only. Cannot approve own exception |
| Operations manager | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M29.01 · Contracts and warranty](../../Service/Contracts-and-warranty.md) | `service_contract`, `covered_unit` |
| [M14.10 · Learning and certifications](../../HR/Learning-and-certifications.md) | `course`, `enrolment` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude expired qualifications**. Show the unresolved item to the operations manager, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
