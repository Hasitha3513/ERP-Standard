# I20 · Insurance

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Claims administration

**Decision to resolve** — Is the proposed payout within approved authority?

Claims handler → Claims supervisor · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I20.01 · Policy snapshot](01-Policy-snapshot.md) | Capture coverage evidence for review | [M03.03 · Parties and addresses](../../Master-Data/Parties-and-addresses.md) · [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) |
| [I20.02 · Claim assessment](02-Claim-assessment.md) | Record the authorized assessor outcome | [M29.02 · Tickets and SLAs](../../Service/Tickets-and-SLAs.md) · [M04.02 · Approval inbox](../../Workflow/Approval-inbox.md) |
| [I20.03 · Settlement control](03-Settlement-control.md) | Match approved settlement to disbursement | [M10.03 · Payment batches](../../Treasury/Payment-batches.md) · [M10.05 · Bank reconciliation](../../Treasury/Bank-reconciliation.md) |

**Additional workflow** — [Supplementary claim](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Policy snapshot**, **Claim assessment** and **Settlement control**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Unpaid approved claims, duplicate flags. Start with [Pending payout exposure](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A revised beneficiary invalidates release approval and needs verification before resubmission.
- **Related cross-module example** — [V2 journey 20](../../V2/20-Case-to-resolution.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
