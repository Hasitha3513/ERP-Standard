# I43 · Rubber plantations

[Industry directory](../README.md) · [ERP Standard V3](../../V3/README.md) · [Sri Lanka review](../../Sri-Lanka/README.md)

## Rubber purchase settlement

**Decision to resolve** — Does each lot have a verified measurement?

Receiving clerk → Quality reviewer · [End-to-end workflow](Workflow.md) · [Calculations](Algorithms.md) · [Six diagrams](Diagrams.md) · [Acceptance exercises](Acceptance.md)

| Submodule | Business operation | Core specifications |
|---|---|---|
| [I43.01 · Grower receipt](01-Grower-receipt.md) | Record net delivered quantity | [M21.06 · Goods receipts](../../Procurement/Goods-receipts.md) · [M22.01 · Lots serials and expiry](../../Inventory/Lots-serials-and-expiry.md) |
| [I43.02 · Quality evidence](02-Quality-evidence.md) | Match an externally approved measurement | [M27.02 · Inspections](../../Quality/Inspections.md) · [M05.01 · Attachments and versions](../../Documents/Attachments-and-versions.md) |
| [I43.03 · Settlement weight](03-Settlement-weight.md) | Compute the contract-defined payable quantity | [M21.08 · Supplier bills and matching](../../Procurement/Supplier-bills-and-matching.md) · [M08.04 · Payables](../../Accounts/Payables.md) |

**Additional workflow** — [Regraded pooled lot](Workflow.md).

## Review with the business owner

- Request one redacted example each of **Grower receipt**, **Quality evidence** and **Settlement weight**. Confirm which source controls the decision and which other teams may only consume it.
- **Operational reports** — Equivalent mass, certificate gaps. Start with [Certificate completeness](Algorithms.md) and agree the cutoff, exclusions and authorized recipients.
- **Exception to demonstrate** — A replacement certificate requires a linked recalculation and independent review before settlement.
- **Related cross-module example** — [V2 journey 75](../../V2/75-Source-to-pay.md). Reuse its controls only where the industry policy agrees.

This is a proposed reference workflow. Verify the remaining sector obligations using the [scope checklist](../../V3/Scope.md).
