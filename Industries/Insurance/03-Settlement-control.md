# I20.03 · Settlement control

[Industry overview](README.md) · [Workflow](Workflow.md) · [Algorithms](Algorithms.md) · [Diagrams](Diagrams.md) · [Tests](Acceptance.md)

**Use case.** Match approved settlement to disbursement. This is step 3 of the insurance process **Claims administration**.

## Evidence and screen

Include beneficiary token, release, paid, pending on the reviewer view. Provide the source trail behind each total. Carry the tenant, legal company, location or assigned case, source reference, business date, revision and operator on the review trail. Apply [field and disclosure rules](../../V3/Architecture.md).

## Processing and handoff

1. Check the accepted [Claim assessment](02-Claim-assessment.md) record and identify the lines still eligible for this step.
2. Match approved settlement to disbursement. Compare with **Claim assessment** and previously confirmed outcomes. Require a linked adjustment when a prior period or statement is already finalized.
3. **Decision rule.** Exclude unconfirmed payments from new release capacity.
4. Compare the approved outcome with **pending payout exposure** and investigate any unexplained differences before period sign-off.

## Permissions

| Actor | Allowed | Boundary |
|---|---|---|
| Claims handler | Capture, correct a draft and submit settlement control evidence | Assigned scope only. Cannot approve own exception |
| Claims supervisor | Accept supported exceptions or return the affected revision | No silent changes to the source or independent core approval rights |
| Authorized auditor | Read the permitted revision and decision trail | No editing or unrestricted export |

## Reusable specifications

| Core capability | Logical record references |
|---|---|
| [M10.03 · Payment batches](../../Treasury/Payment-batches.md) | `payment_batch`, `payment_line` |
| [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) | `statement`, `statement_line`, `bank_match` |

Use these as design references. The industry fields above may require extensions. Each source module retains its own posting, approval and correction authority.

## Review exercise

Use the [worked figures](Algorithms.md). Withhold the evidence needed to apply this rule — **exclude unconfirmed payments from new release capacity**. Show the unresolved item to the claims supervisor, record the reason and prevent an unsupported final result. Restore the evidence, resubmit the revised item and verify a single accepted outcome.
