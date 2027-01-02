# I23.02 · Commitment control

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Encumber approved orders. This is step 2 of the government process **Public expenditure**.

## Evidence and screen

Show request, supplier award, reserved amount, expiry side by side with prior values. Mark the rows whose changes affect the outcome. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Appropriation](01-Appropriation.md) record and identify the lines still eligible for this step.
2. Encumber approved orders. Compare the input to **Appropriation**. Distinguish an additional event from a correction to the same event. Recalculate only the affected lines.
3. **Decision rule.** Preserve tender evidence and conflict review.
4. Pass the accepted revision and unresolved quantities to [Expenditure return](03-Expenditure-return.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Department requester | Capture, correct a draft and submit commitment control evidence | Assigned scope only. Cannot approve own exception |
| Appropriation controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M21.03 · Tenders and bid evaluation](../../Procurement/Tenders-and-bid-evaluation.md) | `tender`, `bid` |
| [M11.02 · Reservations and commitments](../../Budgeting/Reservations-and-commitments.md) | `commitment`, `commitment_event` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **preserve tender evidence and conflict review**. Show the unresolved item to the appropriation controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
