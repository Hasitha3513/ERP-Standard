# I16 · Pharmacy

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Dispensing administration

**Decision to resolve** — Is the issue within the verified authorization?

Dispensing clerk → Authorized pharmacist · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I16.01 · Prescription intake](01-Prescription-intake.md) | Record the external authorization reference | [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) · [M31.02 · Policies and obligations](../../Compliance/Policies-and-obligations.md) |
| [I16.02 · Batch issue](02-Batch-issue.md) | Allocate only authorized quantities from eligible lots | [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) · [M22.03 · Reservations](../../Inventory/Reservations.md) |
| [I16.03 · Partial fulfilment](03-Partial-fulfilment.md) | Record actual issue and remaining permission | [M22.02 · Stock ledger](../../Inventory/Stock-ledger.md) · [M19.02 · Scanning and checkout](../../POS/Scanning-and-checkout.md) |

**Additional workflow** — [Multiple collection visits](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Prescription intake**, **Batch issue** and **Partial fulfilment**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Held requests, near-expiry stock. Start with [Near-expiry stock](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — Return disputed goods to quarantine and preserve the original authorization history.
- **Related cross-module example** — [V2 journey 60](../../V2/60-Inventory-to-deliver.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
