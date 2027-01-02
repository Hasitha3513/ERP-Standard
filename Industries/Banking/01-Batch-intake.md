# I19.01 · Batch intake

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Import authorized core-system summaries. This is step 1 of the banking process **Branch settlement administration**.

## Evidence and screen

Present branch, external batch, value date, currency together so the operator can identify the correct source. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Use the authorized banking source document and its effective policy.
2. Import authorized core-system summaries. Open a new batch intake record only after checking for a previous reference. Correct existing drafts by revision.
3. **Decision rule.** Exclude customer credentials and raw account details.
4. Pass the accepted revision and unresolved quantities to [Clearing comparison](02-Clearing-comparison.md). Retain rejected lines with their own reason.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Branch reconciler | Capture, correct a draft and submit batch intake evidence | Assigned scope only. Cannot approve own exception |
| Independent controller | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M33.04 · Bank and clock adapters](../../Integrations/Bank-and-clock-adapters.md) | `adapter`, `adapter_run` |
| [M31.06 · Audit trail and evidence](../../Compliance/Audit-trail-and-evidence.md) | `audit_stream`, `audit_event` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude customer credentials and raw account details**. Show the unresolved item to the independent controller, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
